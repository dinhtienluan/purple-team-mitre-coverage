# Sprint 1: Dựng Lab, Telemetry & Test Plan (Tuần 1)

## Mục tiêu Sprint 1 (Definition of Done)
Cuối Tuần 1, cả nhóm phải đạt được trạng thái **"Sẵn sàng khai hỏa"**:
1. Wazuh SIEM nhận được log từ cả **Windows Victim** (Sysmon + Event 4104) và **Linux Web/Mail Victim**.
2. Suricata nhìn thấy traffic giữa **Kali** và các máy **Victim**.
3. Tất cả 7 kịch bản `TS-01 .. TS-07` đã được test thử riêng lẻ ở mức kỹ thuật (chưa cần chấm điểm).
4. File `scenarios/TEST_MATRIX.md` đã được chốt 100%.

---

## Phân công chi tiết Sprint 1

### 01 - Infra & Telemetry Lead
- [ ] Dựng VM/Docker cho **Wazuh Server** (Manager + Indexer + Dashboard).
- [ ] Cài **Wazuh Agent** trên Windows Victim và cấu hình **Sysmon** (SwiftOnSecurity hoặc Olaf Hartong config), đảm bảo bật các Event ID: `1, 3, 17, 18, 22`.
- [ ] Bật **Windows PowerShell Script Block Logging (Event ID 4104)** qua Group Policy / Registry.
- [ ] Dựng container **DVWA / PHP Web** + **MailHog** (SMTP port `1025`, Web UI `8025`) và cài **Wazuh Agent** + theo dõi `/var/log/nginx|apache2/access.log`.
- [ ] Cài **Suricata** ở interface mạng nội bộ của lab và cấu hình đẩy `eve.json` về Wazuh.
- [ ] **Smoke Test:** Tạo thử 1 file/chạy `whoami` trên Victim và xác nhận log hiện lên Wazuh Dashboard trong vòng < 30 giây.

### 02 - Red Team 1 (Endpoint & Framework C2)
- [ ] Cài **GoPhish** trên Kali, cấu hình Sending Profile trỏ về **MailHog** của 01 (`SMTP:1025`).
- [ ] Tạo 1 email template + 1 landing page giả lập cho `TS-01` (`#1 Credential Phishing`).
- [ ] Soạn câu lệnh `powershell.exe -EncodedCommand ...` cho `TS-02` (`#174`).
- [ ] Cài **Sliver C2** server/client trên Kali, generate beacon HTTPS cho Windows (`TS-03`, `#216`).
- [ ] Chuẩn bị script PowerShell hoặc Atomic Red Team mô phỏng tạo Named Pipe `\\.\pipe\msagent_test` và HTTP beacon cho `TS-04` (`#215-sim`).

### 03 - Red Team 2 (Web Shell & Covert C2)
- [ ] Phối hợp với 01 kiểm tra trang upload/lỗ hổng trên PHP/DVWA để chạy được Web Shell (`TS-05`, `#217`).
- [ ] Chuẩn bị file PHP shell đơn giản (hoặc Weevely) mô phỏng China Chopper (`<?php @eval($_POST['cmd']);?>`).
- [ ] Cài và test thử **dnscat2** server trên Kali + client trên Victim (`TS-06`, `#218`).
- [ ] Tải và test thử **Chisel** (hoặc `socat` + TLS cert tự ký) chạy qua port lạ như `8443`/`4444` (`TS-07`, `#220`).

### 04 - Blue Team / Detection Engineer
- [ ] Đọc kỹ file `SOC Investigation Playbook` cho 6 mục: `#1, #174, #215, #216, #217, #218, #220`.
- [ ] Liệt kê trước các dấu hiệu cần tìm (**L1 Checks, L2 Checks, Forensics**) vào `members/04-blue-team-detection/triage-notes-template.md`.
- [ ] Kiểm tra xem Wazuh & Suricata cài sẵn có những rule mặc định nào liên quan đến PowerShell, Web Shell, DNS hay Sliver chưa (chưa sửa gì ở Sprint 1 để giữ đúng hiện trạng Baseline).

### 05 - Purple Lead & Coverage Matrix
- [ ] Rà soát và hoàn thiện bảng `scenarios/TEST_MATRIX.md`.
- [ ] Chuẩn bị sẵn file CSV chấm điểm `coverage-matrix/round1-baseline.csv`.
- [ ] Lập lịch buổi chạy **Tấn công Vòng 1 (Baseline)** vào đầu Sprint 2 để cả nhóm ngồi cùng nhau (hoặc share màn hình) ghi timestamp chuẩn.
