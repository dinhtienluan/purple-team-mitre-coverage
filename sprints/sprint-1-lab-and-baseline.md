# Sprint 1: Dựng Lab, Telemetry & Test Plan (Tuần 1)

## Mục tiêu Sprint 1 (Gate 1 — Smoke Test Pass)
1. **Person 01 (Đinh Tiến Luân):** Wazuh Server chạy ổn định, mở Dashboard thành công.
2. **Person 02 (Nguyễn Đức Mạnh) & Person 03 (Vũ Nhật Cường):** Máy Windows Victim (Sysmon + PS 4104) và Linux Victim (DVWA + MailHog + Suricata) kết nối Agent về Wazuh của Luân ở trạng thái `Active`.
3. Tất cả 7 kịch bản `TS-01 .. TS-07` được test thử riêng lẻ ở mức kỹ thuật.
4. **Person 04 (Lương Thị Phượng) & Person 05 (Vũ Hoàng Anh):** Chốt `TEST_MATRIX.md` và bảng chấm điểm Baseline.

---

## Phân công chi tiết Sprint 1

### Person 01 — Đinh Tiến Luân (Blue Team, Wazuh SIEM & SOAR Lead)
- [ ] Dựng **Wazuh Server** (Manager + Indexer + Dashboard) bằng Docker Single-node.
- [ ] Cung cấp IP Wazuh Server + hướng dẫn kết nối Agent cho `02` (Mạnh) và `03` (Cường).
- [ ] **Smoke Test cùng 02, 03:** Xác nhận nhận đủ log Sysmon (`1, 3, 17, 18, 22`), PowerShell `4104`, Web/FIM và Suricata `eve.json` trên Wazuh Discover.
- [ ] Nghiên cứu trước cú pháp `local_rules.xml`, `wazuh-logtest` và `<active-response>` (chưa sửa rule mặc định để giữ nguyên hiện trạng Baseline cho Vòng 1).

### Person 02 — Nguyễn Đức Mạnh (Red Team 1 + Windows Victim)
- [ ] Dựng máy **Windows 10/11 Victim**: cài Sysmon (`sysmonconfig-export.xml`), bật PowerShell Script Block Logging (`4104`), cài Wazuh Agent trỏ về IP của `01` (Luân).
- [ ] Trên **Kali**: cài GoPhish (trỏ SMTP về MailHog của `03` - Cường), Sliver C2 (tạo HTTPS beacon), soạn lệnh PowerShell `-EncodedCommand` (`TS-02`) và script Named Pipe `msagent_*` (`TS-04`).

### Person 03 — Vũ Nhật Cường (Red Team 2 + Linux Web/Mail Victim)
- [ ] Trên **Ubuntu Victim**: chạy `docker compose -f docker-compose-targets.yml up -d` (lên **DVWA:8080** và **MailHog:1025/8025**).
- [ ] Cài **Suricata** (`suricata-update`) + **Wazuh Agent** trên Ubuntu Victim trỏ về IP của `01` (Luân) (đọc `/var/log/suricata/eve.json` và log web).
- [ ] Trên **Kali**: chuẩn bị PHP Web Shell (`TS-05`), `dnscat2` (`TS-06`), `Chisel` (`TS-07`).

### Person 04 — Lương Thị Phượng (Purple Playbook & Forensics Analyst)
- [ ] Hoàn thiện `scenarios/TEST_MATRIX.md` và kiểm tra khớp thông số với `01, 02, 03`.
- [ ] Trích xuất sẵn các cột **L1 Checks, L2 Checks, TP/FP/BP Signals, Containment, Forensics** từ file PDF *SOC Investigation Playbook* vào sổ tay tổng hợp của nhóm.

### Person 05 — Vũ Hoàng Anh (Coverage Matrix & Presentation Lead)
- [ ] Thống nhất thang chấm điểm `0–3` và bảng màu Navigator (`scoring-rubric.md`).
- [ ] Chuẩn bị `coverage-matrix/round1-baseline.csv` và chốt lịch họp buổi chạy **Vòng 1 (Baseline)**.
