# Hướng Dẫn Tự Tay Dựng Wazuh SIEM, Telemetry Windows & SOAR (Person 01 — Đinh Tiến Luân)

Áp dụng cho **Phương án B (3 máy: Wazuh Ubuntu VM + Windows Victim + Kali Attacker)**. Làm xong chặng nào kiểm tra sống ngay chặng đó.

---

## Chặng 1: Dựng Wazuh Server (Ubuntu Server VirtualBox) — Luân (01) tự làm

### Cấu hình máy ảo VirtualBox
* **RAM tối thiểu:** `6 GB` (`6144 MB`) — khuyên dùng **`8 GB` (`8192 MB`)** để OpenSearch/Wazuh Indexer chạy ổn định.
* **CPU & Ổ cứng:** `2–4 vCPU`, trống `35–40 GB`.
* **Mạng:** Chọn **`NAT`** + cài **ZeroTier** theo hướng dẫn tại [ZEROTIER_GUIDE.md](ZEROTIER_GUIDE.md) *(khuyên dùng vì 3 bạn ở khác mạng Wi-Fi)*. Nếu ngồi chung 1 Wi-Fi/LAN thì có thể chọn `Bridged Adapter`.

### Các bước chạy trong Ubuntu Server
```bash
# 1. Cài curl, git và Docker + Docker Compose v2
sudo apt update && sudo apt install -y curl git ca-certificates
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker
docker compose version

# 2. Tăng vm.max_map_count (bắt buộc cho Wazuh Indexer)
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf

# 3. Clone wazuh-docker & checkout tag v4 ổn định mới nhất
git clone https://github.com/wazuh/wazuh-docker.git
cd wazuh-docker
git tag | grep "^v4\." | sort -V | tail -n 5
# Chạy checkout theo tag mới nhất vừa hiện ra ở trên, ví dụ: git checkout <TAG_MOI_NHAT>
cd single-node

# 4. Tạo chứng chỉ SSL & chạy Wazuh
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```
* Nếu bật UFW (`sudo ufw status` là active), mở các port: `22/tcp`, `443/tcp`, `1514/tcp`, `1515/tcp`.
* Đợi 2–3 phút kiểm tra `docker compose ps` thấy cả 3 container `Up`, rồi trên Windows 11 mở trình duyệt vào `https://<IP_Ubuntu_Server>` (tài khoản mặc định xem trong `docker-compose.yml`, thường là `admin` / `SecretPassword`).
* **Mẹo:** Đăng nhập xong hãy chụp ngay **1 Snapshot VirtualBox** tên `Wazuh-Clean-Base`.

---

## Chặng 2: Hướng dẫn Person 02 (Vũ Nhật Cường) nối Windows Victim về Wazuh

Gửi **IP Wazuh Server** của bạn cho **Cường (02)** làm trên máy ảo **Windows 10/11 Victim**:
1. Tải **Sysmon** (Microsoft Sysinternals) và file cấu hình **SwiftOnSecurity** (`sysmonconfig-export.xml`), mở PowerShell quyền **Administrator** chạy:
   ```powershell
   .\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
   ```
2. Bật **PowerShell Script Block Logging (Event ID 4104)**:
   * Mở `gpedit.msc` → *Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell* → bật **Turn on PowerShell Script Block Logging**.
3. Bật **Audit Scheduled Task Creation (Event ID 4698)**:
   * Mở Command Prompt (Administrator) chạy:
     ```cmd
     auditpol /set /subcategory:"Other Object Access Events" /success:enable /failure:enable
     ```
4. Trên **Wazuh Dashboard** của Luân, vào **Agents → Deploy new agent**, chọn Windows MSI → gửi lệnh cài cho **Cường** chạy trên Windows Victim.
5. **Cường** copy **Phần 1** trong [ossec-snippets.xml](ossec-snippets.xml) dán vào cuối khối `<ossec_config>` của `C:\Program Files (x86)\ossec-agent\ossec.conf`, rồi chạy `Restart-Service WazuhSvc`.

---

## Chặng 3: Smoke Test Thông Luồng (Gate 1 — Bắt buộc Pass)

Luân kiểm tra 3 thứ trên Wazuh Dashboard trước khi cho Mạnh (03) chạy tấn công:
1. **Endpoints Summary:** Thấy Agent `Windows-Victim` hiện **Active** (màu xanh).
2. **Test Sysmon & PowerShell 4104:** Nhờ Cường mở PowerShell gõ `powershell -c "whoami"` → vào **Discover** tìm `data.win.system.eventID: 1` và `4104` thấy log hiện trong < 30 giây.
3. **Test Named Pipe & Scheduled Task (tùy chọn nhanh):** Tạo thử 1 task test hoặc kiểm tra Security Event `4698` đã về SIEM.

---

## Chặng 4: Cách Viết & Test Custom Rules trên Wazuh (Sprint 2)

1. Mở shell vào container Wazuh Manager:
   ```bash
   docker exec -it single-node-wazuh.manager-1 bash
   ```
2. Mở/sửa file `/var/ossec/etc/rules/local_rules.xml` dựa theo mẫu tại `detection-rules/wazuh/local_rules_template.xml`.
3. Chạy **`/var/ossec/bin/wazuh-logtest`** và dán dòng log thô (lấy từ Wazuh Discover ở Vòng 1) vào kiểm tra khớp đúng `Rule ID` (`100101`..`100105`) và `MITRE ID`.
4. Khởi động lại Wazuh Manager để áp dụng rule mới:
   ```bash
   /var/ossec/bin/wazuh-control restart
   ```

---

## Chặng 5: Bật SOAR — Wazuh Active Response trên Windows (Sprint 3)

1. Trong container Wazuh Manager, mở `/var/ossec/etc/ossec.conf` và tìm các khối `<command>` có sẵn cho Windows (như `win_route-null` hoặc `netsh`).
2. Thêm IP quản trị/Wazuh vào `<white_list>` và dán đoạn `<active-response>` ở **Phần 2** của [ossec-snippets.xml](ossec-snippets.xml).
3. Restart Wazuh Manager → khi **Mạnh (03)** chạy lại Vòng 2, kiểm tra `C:\Program Files (x86)\ossec-agent\active-response\active-responses.log` trên máy Windows của **Cường (02)** để thấy SOAR đã tự động chặn kết nối tới Kali!
