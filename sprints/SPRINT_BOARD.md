# Sprint Board Tổng Hợp (5 Thành Viên)

Cập nhật trạng thái sau mỗi buổi họp nhanh (Standup 10 phút) của nhóm:
* `[ ]` Chưa làm (To Do)
* `[~]` Đang làm (In Progress)
* `[x]` Đã xong & đã merge PR lên GitHub (Done)

---

## Sprint 1: Dựng Lab, Telemetry & Test Plan (Tuần 1)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S1-01** | Dựng Wazuh SIEM (Manager + Indexer + Dashboard) & test `wazuh-logtest` | 01 - Blue/SIEM Lead | `[ ]` | `https://<IP_Wazuh>` đăng nhập OK |
| **S1-02** | Kiểm tra & chuẩn bị khung rules Wazuh/Suricata + Playbook L1/L2 | 01 - Blue/SIEM Lead | `[ ]` | `members/01-blue-siem-soar/` |
| **S1-03** | Dựng Windows Victim (Sysmon + PS 4104 + Agent) & cài GoPhish, Sliver trên Kali | 02 - Red 1 + Win Victim | `[ ]` | Agent Windows `Active` + Test `TS-01..04` |
| **S1-04** | Dựng Docker DVWA + MailHog + Suricata + Agent & cài Web Shell, `dnscat2`, `Chisel` | 03 - Red 2 + Linux Victim | `[ ]` | Agent Linux `Active` + Test `TS-05..07` |
| **S1-05** | Hoàn thiện `TEST_MATRIX.md` & khung bảng đối chiếu L1/L2 từ PDF | 04 - Playbook/Forensics | `[ ]` | `scenarios/TEST_MATRIX.md` |
| **S1-06** | Chuẩn bị thang điểm `0–3`, file CSV Baseline & lịch chạy Vòng 1 | 05 - Coverage/Report | `[ ]` | `coverage-matrix/round1-baseline.csv` |

---

## Sprint 2: Chạy Baseline (Vòng 1) & Blue Team Detection Engineering (Tuần 2)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S2-01** | Chạy Vòng 1 cho `TS-01..04` + chạy mẫu thao tác sạch test FP | 02 - Red 1 | `[ ]` | `members/02-red-team-endpoint/evidence/` |
| **S2-02** | Chạy Vòng 1 cho `TS-05..07` + chạy mẫu thao tác sạch test FP | 03 - Red 2 | `[ ]` | `members/03-red-team-network-web/evidence/` |
| **S2-03** | Soi log thô Vòng 1 trên Wazuh Discover, tìm Detection Gaps | 01 - Blue/SIEM Lead | `[ ]` | `members/01-blue-siem-soar/triage-notes.md` |
| **S2-04** | Viết Custom Wazuh Rules (`local_rules.xml`) & Suricata Rules (`custom_c2.rules`) | 01 - Blue/SIEM Lead | `[ ]` | `detection-rules/wazuh/` & `suricata/` |
| **S2-05** | Kiểm thử False Positive (FP = 0) & ghi nhận bằng chứng `wazuh-logtest` | 01 - Blue + 02 + 03 | `[ ]` | Log kiểm thử FP sạch |
| **S2-06** | Đối chiếu L1/L2 Checks, TP/FP/BP & Containment theo PDF cho từng bài | 04 - Playbook/Forensics | `[ ]` | `members/04-purple-playbook-forensics/` |
| **S2-07** | Chấm điểm Vòng 1 & xuất Heatmap Vòng 1 trên MITRE ATT&CK Navigator | 05 - Coverage/Report | `[ ]` | `coverage-matrix/navigator-layers/` |

---

## Sprint 3: SOAR Active Response, Re-test (Vòng 2) & Báo Cáo (Tuần 3)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S3-01** | Nạp Custom Rules, bật **SOAR Active Response (`firewall-drop`)** & test không lỗi | 01 - Blue/SIEM Lead | `[ ]` | Config `ossec.conf` + `local_rules.xml` |
| **S3-02** | Snapshot sạch & chạy lại Vòng 2 các bài `TS-01..04` | 02 - Red 1 | `[ ]` | Log timestamp Vòng 2 |
| **S3-03** | Snapshot sạch & chạy lại Vòng 2 các bài `TS-05..07` | 03 - Red 2 | `[ ]` | Log timestamp Vòng 2 |
| **S3-04** | Chụp bằng chứng Alert nổ đúng MITRE + SOAR chặn IP thành công ở Vòng 2 | 01 - Blue/SIEM Lead | `[ ]` | Screenshot Alert + Firewall Drop |
| **S3-05** | Tổng hợp bằng chứng Forensics/Timeline & viết Chương 3–4 Báo cáo | 04 - Playbook/Forensics | `[ ]` | Bản nháp Chương 3–4 |
| **S3-06** | Chấm điểm Vòng 2, xuất Heatmap Before vs After & hoàn thiện Báo cáo/Slide | 05 - Coverage/Report | `[ ]` | `round2-improved.csv` + Báo cáo + Slide |
| **S3-07** | Tổng duyệt Demo trực tiếp (Dry-run toàn đội) | Cả 5 thành viên | `[ ]` | Kịch bản demo 10–15 phút chạy mượt |
