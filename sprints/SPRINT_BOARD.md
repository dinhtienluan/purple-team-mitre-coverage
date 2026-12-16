# Sprint Board Tổng Hợp (5 Thành Viên)

Cập nhật trạng thái sau mỗi buổi họp nhanh (Standup 10 phút) của nhóm:
* `[ ]` Chưa làm (To Do)
* `[~]` Đang làm (In Progress)
* `[x]` Đã xong & đã merge PR lên GitHub (Done)

---

## Sprint 1: Dựng Lab, Telemetry & Test Plan (Tuần 1)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S1-01** | Dựng Wazuh SIEM + tích hợp Suricata | 01 - Infra Lead | `[ ]` | `members/01-infra-telemetry-lead/configs/` |
| **S1-02** | Dựng Victim Windows + Sysmon + PS Logging (4104) | 01 - Infra Lead | `[ ]` | Screenshot Wazuh thấy Agent Windows |
| **S1-03** | Dựng Docker DVWA/PHP + MailHog + Wazuh Agent | 01 - Infra Lead | `[ ]` | File `docker-compose.yml` + ảnh Agent Linux |
| **S1-04** | Cài GoPhish, Sliver C2, Atomic Red Team trên Kali | 02 - Red Team 1 | `[ ]` | Chạy thử `TS-01..04` nội bộ thành công |
| **S1-05** | Chuẩn bị Web Shell PHP, `dnscat2`, `Chisel` trên Kali | 03 - Red Team 2 | `[ ]` | Chạy thử `TS-05..07` nội bộ thành công |
| **S1-06** | Kiểm tra bộ rule mặc định Wazuh + Suricata | 04 - Blue Team | `[ ]` | Ghi chú khả năng mặc định trước test |
| **S1-07** | Hoàn thiện `TEST_MATRIX.md` & thang chấm điểm 0–3 | 05 - Purple Lead | `[ ]` | `scenarios/TEST_MATRIX.md` |

---

## Sprint 2: Chạy Baseline (Vòng 1) & Detection Engineering (Tuần 2)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S2-01** | Giám sát ổn định hệ thống log trong lúc Red chạy Vòng 1 | 01 - Infra Lead | `[ ]` | Kiểm tra không mất gói/nghẽn log |
| **S2-02** | Chạy Vòng 1 cho `TS-01, TS-02, TS-03, TS-04` + ghi timestamp | 02 - Red Team 1 | `[ ]` | `members/02-red-team-endpoint/evidence/` |
| **S2-03** | Chạy Vòng 1 cho `TS-05, TS-06, TS-07` + ghi timestamp | 03 - Red Team 2 | `[ ]` | `members/03-red-team-network-web/evidence/` |
| **S2-04** | Soi log thô Vòng 1, xác định các kỹ thuật bị Mù (Gap) | 04 - Blue + 05 - Purple | `[ ]` | `coverage-matrix/round1-baseline.csv` |
| **S2-05** | Viết Custom Wazuh Rules (`local_rules.xml`) cho Gaps | 04 - Blue Team | `[ ]` | `detection-rules/wazuh/` |
| **S2-06** | Viết Custom Suricata Rules cho DNS Tunnel / C2 / Port lạ | 04 - Blue Team | `[ ]` | `detection-rules/suricata/` |
| **S2-07** | Test False Positive (chạy thao tác sạch) & lập bảng L1/L2, TP/FP/BP | 04 - Blue Team | `[ ]` | `members/04-blue-team-detection/triage-notes.md` |
| **S2-08** | Xuất Heatmap Vòng 1 trên MITRE ATT&CK Navigator | 05 - Purple Lead | `[ ]` | `coverage-matrix/navigator-layers/` |

---

## Sprint 3: Re-test (Vòng 2), Coverage Matrix & Báo Cáo (Tuần 3)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S3-01** | Nạp rule mới từ `04-Blue`, restart Wazuh/Suricata & backup config | 01 - Infra Lead | `[ ]` | Snapshot hệ thống sạch trước Re-test |
| **S3-02** | Re-test Vòng 2 các bài `TS-01..04` | 02 - Red Team 1 | `[ ]` | Log timestamp Vòng 2 |
| **S3-03** | Re-test Vòng 2 các bài `TS-05..07` | 03 - Red Team 2 | `[ ]` | Log timestamp Vòng 2 |
| **S3-04** | Chụp bằng chứng Alert nổ đúng & khớp mã MITRE ở Vòng 2 | 04 - Blue Team | `[ ]` | Screenshot Alert Wazuh/Suricata |
| **S3-05** | Chấm điểm Vòng 2 & xuất Heatmap So sánh Before vs After | 05 - Purple Lead | `[ ]` | `round2-improved.csv` + Ảnh Heatmap |
| **S3-06** | Viết hoàn chỉnh Báo cáo đồ án & Slide bảo vệ | Cả nhóm (05 tổng hợp) | `[ ]` | `docs/REPORT.md` / `.pdf` & Slide |
| **S3-07** | Tổng duyệt Demo trực tiếp (Dry-run toàn đội) | Cả 5 thành viên | `[ ]` | Kịch bản demo 10–15 phút chạy mượt |
