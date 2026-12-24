# Sprint Board Tổng Hợp — Phương Án B (5 Thành Viên)

Cập nhật trạng thái sau mỗi buổi họp nhanh của nhóm:
* `[ ]` Chưa làm (To Do)
* `[~]` Đang làm (In Progress)
* `[x]` Đã xong & đã merge PR lên GitHub (Done)

---

## Sprint 1: Dựng Lab 3 Máy, Telemetry & Test Plan (Tuần 1) — HOÀN THÀNH

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S1-01** | Dựng Wazuh SIEM (Ubuntu VirtualBox + ZeroTier) & kiểm tra Dashboard | 01 - Đinh Tiến Luân | `[x]` | `https://localhost:8443` đăng nhập OK |
| **S1-02** | Dựng Windows 10 Victim: Sysmon + PS `4104` + Audit `4698` + Agent | 02 - Vũ Nhật Cường | `[x]` | Agent `Windows-Victim-Cuong-02` Active |
| **S1-03** | Smoke Test thông luồng: `whoami` & `schtasks` đổ đủ log về Wazuh | 01 (Luân) + 02 (Cường) | `[x]` | Log EID `1, 3, 17, 18, 4104, 4698` OK |
| **S1-04** | Dựng Kali + Sliver C2 + chuẩn bị script 5 bước `TS-01..05` | 03 - Nguyễn Đức Mạnh | `[x]` | Kết nối Kali `10.115.187.33` ↔ Win Victim OK |
| **S1-05** | Hoàn thiện `TEST_MATRIX.md` & trích bảng L1/L2 Checks từ PDF | 04 - Lương Thị Phượng | `[x]` | `scenarios/TEST_MATRIX.md` |
| **S1-06** | Chuẩn bị thang điểm `0–3`, CSV Baseline & lịch chạy Vòng 1 | 05 - Vũ Hoàng Anh | `[x]` | `coverage-matrix/round1-baseline.csv` |

---

## Sprint 2: Chạy Baseline (Vòng 1) & Blue Team Detection Engineering (Tuần 2) — HOÀN THÀNH

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S2-01** | Chạy Vòng 1 tuần tự 5 bước `TS-01..05` + ghi nhận telemetry | 03 - Nguyễn Đức Mạnh | `[x]` | Đủ log thô 5/5 kịch bản (`TS-01..05`) |
| **S2-02** | Chạy các thao tác quản trị sạch trên Windows để test False Positive | 02 - Vũ Nhật Cường | `[x]` | `Get-Date`, `Get-Service`, `whoami`, `ipconfig` |
| **S2-03** | Soi log thô Vòng 1 trên Wazuh (`archives.json`), phân tích Gaps | 01 - Đinh Tiến Luân | `[x]` | `coverage-matrix/round1-baseline.csv` |
| **S2-04** | Viết 6 Custom Wazuh Rules (`100101`–`100106`) gắn thẻ MITRE | 01 - Đinh Tiến Luân | `[x]` | `detection-rules/wazuh/local_rules.xml` |
| **S2-05** | Kiểm chứng rule chạy thật & xác nhận False Positive = 0 | 01 (Luân) + 02 (Cường) | `[x]` | FP = 0 đã xác nhận trên Dashboard |
| **S2-06** | Đối chiếu L1/L2 Checks, TP/FP/BP & Containment theo PDF cho 5 bước | 04 - Lương Thị Phượng | `[~]` | `members/04-purple-playbook-forensics/` |
| **S2-07** | Chấm điểm Vòng 1 & xuất Heatmap Vòng 1 trên MITRE Navigator | 05 - Vũ Hoàng Anh | `[x]` | `coverage-matrix/navigator-layers/round1-baseline-layer.json` |

---

## Sprint 3: Re-test (Vòng 2), Coverage Matrix & Báo Cáo (Tuần 3)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S3-01** | Nạp `local_rules.xml` (`100101`–`100106`) lên Wazuh Manager *(SOAR Active Response: tùy chọn bổ sung sau báo cáo)* | 01 - Đinh Tiến Luân | `[x]` | `detection-rules/wazuh/local_rules.xml` |
| **S3-02** | Chuẩn bị môi trường Windows Victim cho Vòng 2 | 02 - Vũ Nhật Cường | `[x]` | Agent `Windows-Victim-Cuong-02` sẵn sàng |
| **S3-03** | Chạy lại Vòng 2 chuỗi `TS-01..05` | 03 - Nguyễn Đức Mạnh | `[x]` | Thực thi đủ 5/5 bước ngày 24/12/2026 |
| **S3-04** | Xác nhận & chụp bằng chứng 6/6 Custom Rules nổ đúng MITRE ở Vòng 2 | 01 - Đinh Tiến Luân | `[x]` | 5/5 kịch bản đạt 3/3 (100% High-Fidelity) |
| **S3-05** | Tổng hợp bằng chứng Forensics/Timeline & viết Chương 3–4 Báo cáo | 04 - Lương Thị Phượng | `[~]` | Bản nháp Chương 3–4 |
| **S3-06** | Chấm điểm Vòng 2, xuất Heatmap Before vs After & hoàn thiện Báo cáo/Slide | 05 - Vũ Hoàng Anh | `[~]` | `round2-improved.csv`, `COVERAGE_SUMMARY.md`, Báo cáo + Slide |
| **S3-07** | Tổng duyệt Demo / Thuyết trình (Dry-run toàn đội) | Cả 5 thành viên | `[ ]` | Kịch bản thuyết trình 10–15 phút |
