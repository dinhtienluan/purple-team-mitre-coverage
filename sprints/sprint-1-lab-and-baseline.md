# Sprint 1: Dựng Lab 3 Máy, Telemetry & Test Plan (Tuần 1)

## Mục tiêu Sprint 1 (Gate 1 — Smoke Test Pass)
1. **Person 01 (Đinh Tiến Luân):** Wazuh Server chạy ổn định trên Ubuntu Server VirtualBox, mở Dashboard thành công.
2. **Person 02 (Vũ Nhật Cường):** Windows 10/11 Victim cài đủ Sysmon, PowerShell 4104, Audit Task 4698 và kết nối Agent về Wazuh của Luân ở trạng thái `Active`.
3. **Person 03 (Nguyễn Đức Mạnh):** Kali Linux cài Sliver C2 & chuẩn bị sẵn 5 bước tấn công `TS-01 .. TS-05`, test kỹ thuật chạy được.
4. **Person 04 (Lương Thị Phượng) & Person 05 (Vũ Hoàng Anh):** Chốt `TEST_MATRIX.md` và bảng chấm điểm Baseline.

---

## Phân công chi tiết Sprint 1

### Person 01 — Đinh Tiến Luân (Blue Team, Wazuh SIEM & SOAR Lead)
- [ ] Dựng **Wazuh Server** (Manager + Indexer + Dashboard) bằng Docker Single-node trên Ubuntu Server VirtualBox.
- [ ] Gửi IP Wazuh Server + hướng dẫn nối Agent cho **02 (Cường)**.
- [ ] **Smoke Test cùng 02 (Cường):** Xác nhận nhận đủ log Sysmon (`1, 3, 17, 18`), PowerShell `4104` và Security `4698` trên Wazuh Discover.
- [ ] Nghiên cứu trước cú pháp `local_rules.xml`, `wazuh-logtest` và Windows `<active-response>` *(chưa sửa rule mặc định để giữ nguyên hiện trạng Baseline cho Vòng 1)*.

### Person 02 — Vũ Nhật Cường (Windows Victim & Telemetry Lead)
- [ ] Dựng máy **Windows 10/11 Victim** (VM).
- [ ] Cài **Sysmon** với config SwiftOnSecurity (`sysmonconfig-export.xml`) đảm bảo bật Event ID `1, 3, 17, 18`.
- [ ] Bật **PowerShell Script Block Logging (`4104`)** và **Audit Scheduled Task Creation (`4698`)** trong Local Security Policy / `gpedit.msc`.
- [ ] Cài **Wazuh Agent** trỏ về IP của Luân (`01`), dán cấu hình trong `ossec-snippets.xml` vào `ossec.conf` và restart service.
- [ ] Tạo **Snapshot sạch** cho Windows Victim ngay sau khi Smoke Test thành công.

### Person 03 — Nguyễn Đức Mạnh (Red Team Attacker — Kali)
- [ ] Dựng máy **Kali Linux** nối cùng mạng Lab với Windows Victim của Cường (`02`).
- [ ] Cài **Sliver C2**, tạo HTTPS listener và generate implant `.exe` (hoặc PowerShell reverse shell dự phòng).
- [ ] Chuẩn bị sẵn câu lệnh cho đủ 5 bước `TS-01 .. TS-05` (Encoded PowerShell, Sliver Beacon, script Named Pipe `msagent_demo`, lệnh Discovery, lệnh `schtasks /create`).

### Person 04 — Lương Thị Phượng (Purple Playbook & Forensics Analyst)
- [ ] Rà soát và chốt `scenarios/TEST_MATRIX.md` cùng `01, 02, 03`.
- [ ] Trích xuất các mục **L1 Checks, L2 Checks, TP/FP/BP Signals, Containment, Forensics** từ PDF *SOC Investigation Playbook* cho các mã `#174, #215, #216, #179/#187`.

### Person 05 — Vũ Hoàng Anh (Coverage Matrix & Presentation Lead)
- [ ] Thống nhất thang chấm điểm `0–3` và bảng màu Navigator (`scoring-rubric.md`).
- [ ] Chuẩn bị `coverage-matrix/round1-baseline.csv` và chốt lịch họp buổi chạy **Vòng 1 (Baseline)**.
