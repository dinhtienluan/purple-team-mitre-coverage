# Nhiệm vụ Person 01 — Đinh Tiến Luân: Blue Team, Wazuh SIEM & SOAR Lead

* **Phạm vi chính (Phương án B):** Dựng **Wazuh SIEM** trên Ubuntu Server VirtualBox, tiếp nhận log **Windows + Sysmon** từ máy của Cường (`02`), soi log Vòng 1, viết **5 Custom Wazuh Rules (`local_rules.xml`)**, test **False Positive = 0**, và triển khai **SOAR (Wazuh Active Response trên Windows)**.
* **Thư mục sở hữu:** `members/01-blue-siem-soar/` và `detection-rules/`
* **Nhánh Git gợi ý:** `feat/01-blue-sprint1`, `feat/01-blue-sprint2`, `feat/01-blue-sprint3`

---

## Sprint 1: Dựng Wazuh SIEM & Khai thông Telemetry Windows (Tuần 1)
*(Làm theo hướng dẫn từng bước tại [configs/SETUP_GUIDE.md](configs/SETUP_GUIDE.md))*
- [ ] Dựng **Wazuh Server** (Manager + Indexer + Dashboard) bằng Docker Single-node trên máy ảo Ubuntu Server VirtualBox (cấp 6–8GB RAM).
- [ ] Gửi IP Wazuh Server và cấu hình Phần 1 trong [configs/ossec-snippets.xml](configs/ossec-snippets.xml) cho **02 (Vũ Nhật Cường)** nối Windows Agent về.
- [ ] **Smoke Test bắt buộc cùng Cường (02):**
  - [ ] Agent `Windows-Victim` hiện **Active** (chấm xanh) trên Wazuh Dashboard.
  - [ ] Thử gõ `powershell -c "whoami"` và tạo thử 1 task test trên Windows → thấy Sysmon Event `1` và PowerShell `4104` trên Wazuh Discover.
- [ ] Nắm trước cấu trúc rule tại [local_rules_template.xml](../../detection-rules/wazuh/local_rules_template.xml) và chuẩn bị bảng điều tra tại [triage-notes-template.md](triage-notes-template.md) *(chưa sửa rule mặc định để giữ nguyên hiện trạng Baseline cho Vòng 1)*.

## Sprint 2: Soi Log Vòng 1, Viết 5 Wazuh Rules & Test Chống Báo Giả (Tuần 2)
- [ ] Trong buổi chạy Vòng 1 cùng nhóm, lọc Wazuh Discover theo `timestamp` của **03 (Nguyễn Đức Mạnh)** cho cả 5 bước `TS-01 .. TS-05`.
- [ ] Xuất mẫu log JSON thô cho các bước bị điểm `0` hoặc `1` (*Detection Gaps*).
- [ ] Hoàn thiện **5 Custom Wazuh Rules (`detection-rules/wazuh/local_rules.xml`)**:
  - [ ] `100101`: PowerShell `-EncodedCommand` / `-w hidden` (`TS-01`, gắn `T1059.001`).
  - [ ] `100102`: Outbound C2 Connection từ tiến trình trong `Users\...` (`TS-02`, gắn `T1071.001`, `T1573.002`).
  - [ ] `100103`: Sysmon Event 17/18 Named Pipe `msagent_*` (`TS-03`, gắn `T1090.001`, `T1071.001`).
  - [ ] `100104`: Công cụ Discovery (`whoami`, `systeminfo`, `net`) bị gọi từ tiến trình cha bất thường (`TS-04`, gắn `T1082`).
  - [ ] `100105`: Tạo Scheduled Task qua `schtasks /create` (`TS-05`, gắn `T1053.005`).
- [ ] Kiểm thử khớp rule bằng `/var/ossec/bin/wazuh-logtest`.
- [ ] Phối hợp **02 (Cường)** chạy các **thao tác sạch** (PowerShell thường `Get-Date`, gõ `whoami` từ CMD, duyệt web HTTPS) để kiểm chứng **False Positive = 0**.

## Sprint 3: Cấu hình SOAR (Active Response) & Re-test Vòng 2 (Tuần 3)
- [ ] Nạp `local_rules.xml` vào `/var/ossec/etc/rules/local_rules.xml` trên Wazuh Manager và restart Manager.
- [ ] Cấu hình **SOAR — Wazuh Active Response cho Windows** trong `ossec.conf` (sử dụng command có sẵn của Wazuh như `netsh` hoặc `win_route-null` để chặn IP Kali khi nổ Rule `100102` hoặc `100105`; nhớ thêm `<white_list>` cho IP Wazuh/Admin).
- [ ] *(Tùy chọn)* Cấu hình `<integration>` gửi cảnh báo sang Webhook Discord/Telegram nhóm.
- [ ] Chụp màn hình rõ nét toàn bộ Alert Vòng 2 (đủ Rule ID, MITRE ID, CommandLine/ParentImage/IP) + bằng chứng SOAR tự chặn kết nối C2 bàn giao cho **04 (Phượng)** và **05 (Hoàng Anh)**.
