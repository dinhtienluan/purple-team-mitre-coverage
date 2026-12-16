# Nhiệm vụ Person 01 — Đinh Tiến Luân: Blue Team, Wazuh SIEM & SOAR Lead

* **Phạm vi chính:** Nắm trọn toàn bộ mảng phòng thủ — dựng **Wazuh SIEM**, cấu hình thu thập log (**Sysmon / 4104 / Web / Suricata**), săn dấu vết Vòng 1, viết toàn bộ **Custom Rules (Wazuh & Suricata)**, kiểm thử **False Positive**, và triển khai **SOAR (Wazuh Active Response)**.
* **Thư mục sở hữu:** `members/01-blue-siem-soar/` và `detection-rules/`
* **Nhánh Git gợi ý:** `feat/01-blue-sprint1`, `feat/01-blue-sprint2`, `feat/01-blue-sprint3`

---

## Sprint 1: Dựng Wazuh SIEM & Khai thông Telemetry (Tuần 1)
*(Làm theo hướng dẫn từng bước tại [configs/SETUP_GUIDE.md](configs/SETUP_GUIDE.md))*
- [ ] Dựng **Wazuh Server** (Manager + Indexer + Dashboard) bằng Docker Single-node trên máy Ubuntu (khuyên cấp 6–8GB RAM).
- [ ] Gửi IP Wazuh Server và đoạn config trong [configs/ossec-snippets.xml](configs/ossec-snippets.xml) cho **02 (Nguyễn Đức Mạnh)** & **03 (Vũ Nhật Cường)** kết nối Agent.
- [ ] **Smoke Test bắt buộc:**
  - [ ] Cả 2 Agent (`Windows-Victim` và `Linux-Victim`) hiện **Active** (chấm xanh) trên Wazuh Dashboard.
  - [ ] Gõ `powershell -c "whoami"` trên Windows → thấy Sysmon Event 1 & PowerShell Event 4104 trên Wazuh Discover.
  - [ ] Thấy log `suricata` (`eve.json`) và log web đổ về Wazuh Discover.
- [ ] Nắm trước cấu trúc rule tại `detection-rules/` và chuẩn bị bảng điều tra tại [triage-notes-template.md](triage-notes-template.md) *(chưa sửa rule mặc định để giữ nguyên hiện trạng Baseline cho Vòng 1)*.

## Sprint 2: Soi Log Vòng 1, Viết Custom Rules & Test Chống Báo Giả (Tuần 2)
- [ ] Trong buổi chạy Vòng 1 cùng nhóm, lọc Wazuh Discover theo `timestamp` của **02 (Mạnh)** & **03 (Cường)** cho cả 7 kịch bản `TS-01 .. TS-07`.
- [ ] Xuất mẫu log JSON thô cho các bài bị điểm `0` hoặc `1` (*Detection Gaps*).
- [ ] Hoàn thiện **Wazuh Custom Rules (`detection-rules/wazuh/local_rules.xml`)**:
  - [ ] `100101`: PowerShell `-EncodedCommand` / `-w hidden` (`TS-02`, gắn `<mitre><id>T1059.001</id></mitre>`).
  - [ ] `100102`: Sysmon Event 17/18 Named Pipe `msagent_*` (`TS-04`, gắn `T1090.001`, `T1071.001`).
  - [ ] `100103`: Web user (`www-data`/`apache`) spawn shell hoặc FIM `.php` mới (`TS-05`, gắn `T1505.003`, `T1059.004`).
  - [ ] `100104`: Tunnel tool `chisel`/`socat` (`TS-07`, gắn `T1572`).
- [ ] Hoàn thiện **Suricata Custom Rules (`detection-rules/suricata/custom_c2.rules`)**:
  - [ ] `2000005`: HTTP POST PHP Web Shell (`TS-05`).
  - [ ] `2000010 / 2000011`: DNS Tunnelling `dnscat2` (`TS-06`, `T1071.004`).
  - [ ] `2000020`: Outbound TLS port lạ `8443/4444` (`TS-07`, `T1572`).
- [ ] Test cú pháp bằng `/var/ossec/bin/wazuh-logtest` & `suricata -T`.
- [ ] Phối hợp **02 (Mạnh) & 03 (Cường)** chạy các **thao tác sạch** (PowerShell thường, upload `.png`, DNS `google.com`) để kiểm chứng **False Positive = 0**.

## Sprint 3: Cấu hình SOAR (Active Response) & Re-test Vòng 2 (Tuần 3)
- [ ] Nạp `local_rules.xml` vào Wazuh Manager và gửi `custom_c2.rules` cho **03 (Cường)** nạp vào Suricata.
- [ ] Cấu hình **SOAR — Wazuh Active Response (`firewall-drop`)** trong `ossec.conf` của Wazuh Manager (nhớ thêm `<white_list>` cho IP quản trị).
- [ ] *(Tùy chọn)* Cấu hình Wazuh `<integration>` gửi cảnh báo sang Webhook Discord/Telegram nhóm.
- [ ] Chụp màn hình rõ nét các Alert Vòng 2 (đủ Rule ID, MITRE ID, CommandLine/IP) + bằng chứng SOAR tự chặn IP Kali bàn giao cho **04 (Lương Thị Phượng)** và **05 (Vũ Hoàng Anh)**.
