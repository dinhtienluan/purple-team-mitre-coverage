# Nhiệm vụ Person 02 — Nguyễn Đức Mạnh: Red Team 1 + Windows Victim

* **Kịch bản phụ trách:** `TS-01 (#1 Credential Phishing)`, `TS-02 (#174 PowerShell Abuse)`, `TS-03 (#216 Sliver C2)`, `TS-04 (#215 Cobalt Strike TTP Sim)`
* **Thư mục sở hữu:** `members/02-red-team-endpoint/`
* **Nhánh Git gợi ý:** `feat/02-red1-sprint1`, `feat/02-red1-sprint2`, `feat/02-red1-sprint3`

---

## Sprint 1: Dựng Windows Victim & Cài Công cụ Red (Tuần 1)
- [ ] Dựng máy **Windows 10/11 Victim**:
  - [ ] Cài **Sysmon** (`Sysmon64.exe -accepteula -i sysmonconfig-export.xml`).
  - [ ] Bật **PowerShell Script Block Logging (Event ID 4104)** trong `gpedit.msc`.
  - [ ] Cài **Wazuh Agent** trỏ về IP Wazuh Server của **01 (Đinh Tiến Luân)**, dán Phần 1 của `ossec-snippets.xml` vào `ossec.conf` và restart service.
- [ ] Trên **Kali Linux**:
  - [ ] **TS-01 (`#1`):** Cài **GoPhish**, kết nối SMTP tới MailHog của **03 (Vũ Nhật Cường)** (`<IP_Linux>:1025`), tạo email + landing page giả.
  - [ ] **TS-02 (`#174`):** Tạo lệnh `powershell.exe -nop -w hidden -EncodedCommand ...`.
  - [ ] **TS-03 (`#216`):** Cài **Sliver C2**, tạo HTTPS listener và generate implant `.exe` test thử beacon về Kali.
  - [ ] **TS-04 (`#215-sim`):** Viết script PowerShell tạo Named Pipe `\\.\pipe\msagent_demo` + HTTP beacon loop.

## Sprint 2: Chạy Vòng 1 & Test Thao tác Sạch (Tuần 2)
- [ ] Chạy tuần tự `TS-01` → `TS-04` (cách nhau 2–3 phút), ghi `Start Time` / `End Time` chuẩn đến giây vào `evidence/execution-timeline-r1.md`.
- [ ] Phối hợp với **01 (Luân)** chạy thử 1–2 lệnh PowerShell admin sạch để test False Positive.

## Sprint 3: Snapshot & Re-test Vòng 2 (Tuần 3)
- [ ] Revert snapshot máy Windows Victim về trạng thái sạch trước khi chạy Vòng 2.
- [ ] Chạy lại `TS-01 .. TS-04`, ghi timeline Vòng 2 và chụp ảnh GoPhish / Sliver session cho Slide.
