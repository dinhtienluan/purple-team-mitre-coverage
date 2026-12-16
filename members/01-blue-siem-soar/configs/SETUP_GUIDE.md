# Hướng Dẫn Tự Tay Dựng Wazuh SIEM, Telemetry & SOAR (Person 01 — Đinh Tiến Luân)

Tài liệu này chia làm 5 chặng nhỏ. Làm xong chặng nào kiểm tra sống ngay chặng đó.

---

## Chặng 1: Dựng Wazuh Server (Single-Node Docker) — Bạn tự làm

### Yêu cầu máy ảo Ubuntu Server (22.04 hoặc 24.04)
* **RAM tối thiểu:** `6 GB` (khuyên dùng `8 GB` để OpenSearch/Wazuh Indexer không bị crash).
* **Ổ cứng:** `40–50 GB`.
* **Mạng:** Đặt chế độ **Bridged** (nếu làm cùng mạng LAN) hoặc dùng **NAT Network / ZeroTier** sao cho các máy của **02 (Mạnh)** và **03 (Cường)** ping được tới IP máy này.

### Các bước chạy trên Ubuntu Server
1. **Cài Docker & Docker Compose** (nếu chưa có), kiểm tra bằng `docker compose version`.
2. **Tăng `vm.max_map_count` (bắt buộc cho Wazuh Indexer):**
   ```bash
   sudo sysctl -w vm.max_map_count=262144
   echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
   ```
3. **Clone repo chính thức của Wazuh** (kiểm tra tag mới nhất ổn định dòng 4.x trên GitHub `wazuh/wazuh-docker`):
   ```bash
   git clone https://github.com/wazuh/wazuh-docker.git
   cd wazuh-docker
   git tag | grep "^v4\." | sort -V | tail -n 5
   # Chọn tag ổn định mới nhất (VD: git checkout v4.x.y)
   cd single-node
   ```
4. **Tạo chứng chỉ SSL nội bộ và khởi chạy:**
   ```bash
   docker compose -f generate-indexer-certs.yml run --rm generator
   docker compose up -d
   ```
5. **Kiểm tra:** Đợi 2–3 phút cho các container lên hết (`docker compose ps`), rồi mở trình duyệt vào `https://<IP_Wazuh>` (tài khoản mặc định trong `docker-compose.yml` thường là `admin` / `SecretPassword` — nhớ kiểm tra trong file đó).
   * ✅ **Đạt chặng 1:** Đăng nhập thành công vào giao diện **Wazuh Dashboard**.

---

## Chặng 2: Hướng dẫn Person 02 (Nguyễn Đức Mạnh) & Person 03 (Vũ Nhật Cường) nối Agent về Wazuh của bạn

Gửi **IP Wazuh Server** của bạn cho **02 (Mạnh)** và **03 (Cường)**, kèm hướng dẫn nhanh:

### Cho Person 02 — Nguyễn Đức Mạnh (Windows 10/11 Victim)
1. Tải **Sysmon** (Sysinternals) và file config **SwiftOnSecurity** (`sysmonconfig-export.xml`), chạy PowerShell **Administrator**:
   ```powershell
   .\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
   ```
2. Bật **PowerShell Script Block Logging (Event ID 4104)**:
   * Mở `gpedit.msc` → *Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell* → bật **Turn on PowerShell Script Block Logging**.
3. Trên Wazuh Dashboard của bạn, vào **Agents → Deploy new agent**, chọn Windows MSI → gửi lệnh cài cho **Mạnh** chạy trên Windows Victim.
4. **Mạnh** copy **Phần 1** trong [ossec-snippets.xml](ossec-snippets.xml) dán vào cuối khối `<ossec_config>` của `C:\Program Files (x86)\ossec-agent\ossec.conf`, rồi chạy `Restart-Service WazuhSvc`.

### Cho Person 03 — Vũ Nhật Cường (Ubuntu Victim: DVWA + MailHog + Suricata)
1. Chạy DVWA + MailHog bằng file [docker-compose-targets.yml](docker-compose-targets.yml):
   ```bash
   docker compose -f docker-compose-targets.yml up -d
   ```
2. Cài Suricata và cập nhật rule mặc định:
   ```bash
   sudo apt update && sudo apt install -y suricata
   sudo suricata-update
   # Kiểm tra interface mạng đúng trong /etc/suricata/suricata.yaml (mục af-packet) rồi bật:
   sudo systemctl enable --now suricata
   ```
3. Cài **Wazuh Agent** (theo hướng dẫn từ **Deploy new agent** trên Dashboard) + dán **Phần 2** trong [ossec-snippets.xml](ossec-snippets.xml) vào `/var/ossec/etc/ossec.conf` → `sudo systemctl restart wazuh-agent`.

---

## Chặng 3: Smoke Test Thông Luồng (Gate 1 — Bắt buộc Pass)

Bạn kiểm tra 3 thứ trên Wazuh Dashboard:
1. **Endpoints Summary:** Thấy cả 2 Agent (`Windows-Victim`, `Linux-Victim`) hiện **Active** (xanh).
2. **Test Endpoint Windows:** Nhờ **02 (Mạnh)** mở PowerShell gõ `whoami` → vào **Discover** tìm `data.win.system.eventID: 1` và `4104` thấy log hiện lên trong < 30 giây.
3. **Test Mạng/Web:** Nhờ **03 (Cường)** thử `curl http://<IP_Linux>:8080` → thấy log Suricata hoặc log hệ thống đổ về Wazuh Discover.

---

## Chặng 4: Cách Viết & Test Custom Rules trên Wazuh (Sprint 2)

1. Khi có mẫu log thô của Vòng 1, mở shell vào container Wazuh Manager:
   ```bash
   docker exec -it single-node-wazuh.manager-1 bash
   ```
2. Sửa file `/var/ossec/etc/rules/local_rules.xml` (tham khảo mẫu tại `detection-rules/wazuh/local_rules_template.xml`).
3. Dùng công cụ **`/var/ossec/bin/wazuh-logtest`** để dán dòng log JSON/text vào kiểm tra xem có khớp đúng `Rule ID` mới và hiện đúng `MITRE ID` chưa.
4. Nếu có dùng **Suricata Custom Rules**, kiểm tra cú pháp trước khi chạy bằng `sudo suricata -T -c /etc/suricata/suricata.yaml`.
5. Khởi động lại Manager để áp dụng rule mới:
   ```bash
   /var/ossec/bin/wazuh-control restart
   ```

---

## Chặng 5: Bật SOAR — Wazuh Active Response (Sprint 3)

Để Wazuh tự động chặn IP máy Kali khi phát hiện tấn công (VD: Rule `100103` Web Shell):
1. Vào `/var/ossec/etc/ossec.conf` bên trong **Wazuh Manager**, kiểm tra khối `<command>` có tên `firewall-drop` (mặc định Wazuh đã khai báo sẵn).
2. Thêm IP quản trị/máy thật của bạn vào `<white_list>` và dán đoạn `<active-response>` ở **Phần 3** của [ossec-snippets.xml](ossec-snippets.xml).
3. Restart Wazuh Manager → khi Red Team chạy Vòng 2 bài `TS-05`, kiểm tra `/var/ossec/logs/active-responses.log` trên Victim Linux và xác nhận máy Kali bị rớt kết nối trong `120` giây!
