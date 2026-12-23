# Sprint Board Tổng Hợp — Phương Án B (5 Thành Viên)

Cập nhật trạng thái sau mỗi buổi họp nhanh của nhóm:
* `[ ]` Chưa làm (To Do)
* `[~]` Đang làm (In Progress)
* `[x]` Đã xong & đã merge PR lên GitHub (Done)

---

## Sprint 1: Dựng Lab 3 Máy, Telemetry & Test Plan (Tuần 1)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S1-01** | Dựng Wazuh SIEM (Ubuntu Server VirtualBox) & kiểm tra Dashboard | 01 - Đinh Tiến Luân | `[ ]` | `https://<IP_Wazuh>` đăng nhập OK |
| **S1-02** | Dựng Windows 10/11 Victim: Sysmon + PS `4104` + Audit `4698` + Agent | 02 - Vũ Nhật Cường | `[ ]` | Agent Windows `Active` trên Wazuh |
| **S1-03** | Smoke Test thông luồng: `whoami` & `schtasks` đổ đủ log về Wazuh | 01 (Luân) + 02 (Cường) | `[ ]` | Log EID `1, 3, 17, 18, 4104, 4698` |
| **S1-04** | Dựng Kali + Sliver C2 + chuẩn bị script 5 bước `TS-01..05` | 03 - Nguyễn Đức Mạnh | `[ ]` | Test kết nối Kali ↔ Win Victim OK |
| **S1-05** | Hoàn thiện `TEST_MATRIX.md` & trích bảng L1/L2 Checks từ PDF | 04 - Lương Thị Phượng | `[ ]` | `scenarios/TEST_MATRIX.md` |
| **S1-06** | Chuẩn bị thang điểm `0–3`, CSV Baseline & lịch chạy Vòng 1 | 05 - Vũ Hoàng Anh | `[ ]` | `coverage-matrix/round1-baseline.csv` |

---

## Sprint 2: Chạy Baseline (Vòng 1) & Blue Team Detection Engineering (Tuần 2)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S2-01** | Chạy Vòng 1 tuần tự 5 bước `TS-01..05` + ghi timestamp chuẩn | 03 - Nguyễn Đức Mạnh | `[ ]` | `members/03-red-team-kali/evidence/` |
| **S2-02** | Chạy các thao tác quản trị sạch trên Windows để test False Positive | 02 - Vũ Nhật Cường | `[ ]` | Nhật ký thao tác sạch |
| **S2-03** | Soi log thô Vòng 1 trên Wazuh Discover, xuất JSON & tìm Gaps | 01 - Đinh Tiến Luân | `[ ]` | `members/01-blue-siem-soar/triage-notes.md` |
| **S2-04** | Viết 5 Custom Wazuh Rules (`local_rules.xml`) gắn thẻ MITRE | 01 - Đinh Tiến Luân | `[ ]` | `detection-rules/wazuh/local_rules.xml` |
| **S2-05** | Test khớp rule bằng `wazuh-logtest` & kiểm chứng False Positive = 0 | 01 (Luân) + 02 (Cường) | `[ ]` | Log `wazuh-logtest` & FP sạch |
| **S2-06** | Đối chiếu L1/L2 Checks, TP/FP/BP & Containment theo PDF cho 5 bước | 04 - Lương Thị Phượng | `[ ]` | `members/04-purple-playbook-forensics/` |
| **S2-07** | Chấm điểm Vòng 1 & xuất Heatmap Vòng 1 trên MITRE Navigator | 05 - Vũ Hoàng Anh | `[ ]` | `coverage-matrix/navigator-layers/` |

---

## Sprint 3: SOAR Active Response, Re-test (Vòng 2) & Báo Cáo (Tuần 3)

| Task ID | Nội dung công việc | Người phụ trách | Trạng thái | Đầu ra (File/Evidence) |
| :---: | :--- | :--- | :---: | :--- |
| **S3-01** | Nạp `local_rules.xml` + bật **SOAR Active Response** chặn IP Kali | 01 - Đinh Tiến Luân | `[ ]` | Config `ossec.conf` + `local_rules.xml` |
| **S3-02** | Revert snapshot sạch Windows Victim trước khi chạy Vòng 2 | 02 - Vũ Nhật Cường | `[ ]` | Máy Windows Victim sạch |
| **S3-03** | Chạy lại Vòng 2 chuỗi `TS-01..05` & ghi nhận lúc bị SOAR ngắt kết nối | 03 - Nguyễn Đức Mạnh | `[ ]` | Timeline Vòng 2 + Screenshot C2 ngắt |
| **S3-04** | Chụp bằng chứng Alert nổ đúng MITRE + SOAR chặn thành công ở Vòng 2 | 01 - Đinh Tiến Luân | `[ ]` | Screenshot Alert + Active Response log |
| **S3-05** | Tổng hợp bằng chứng Forensics/Timeline & viết Chương 3–4 Báo cáo | 04 - Lương Thị Phượng | `[ ]` | Bản nháp Chương 3–4 |
| **S3-06** | Chấm điểm Vòng 2, xuất Heatmap Before vs After & hoàn thiện Báo cáo/Slide | 05 - Vũ Hoàng Anh | `[ ]` | `round2-improved.csv` + Báo cáo + Slide |
| **S3-07** | Tổng duyệt Demo trực tiếp (Dry-run toàn đội) | Cả 5 thành viên | `[ ]` | Kịch bản demo 10–15 phút chạy mượt |
