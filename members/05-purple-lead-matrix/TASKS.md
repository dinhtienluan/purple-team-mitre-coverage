# Nhiệm vụ Thành viên 05: Purple Lead & Coverage Matrix

* **Phạm vi chính:** Điều phối nhóm, ánh xạ MITRE ATT&CK, chấm điểm độ phủ (0–3), xuất Navigator Heatmap và tổng hợp báo cáo.
* **Thư mục sở hữu:** `members/05-purple-lead-matrix/`, `scenarios/`, `coverage-matrix/`, `docs/`
* **Nhánh Git gợi ý:** `feat/05-purple-sprint1`, `feat/05-purple-sprint2`, `feat/05-purple-sprint3`

---

## Sprint 1: Chuẩn hóa Test Matrix & Rubric (Tuần 1)
- [ ] Rà soát `scenarios/TEST_MATRIX.md` cùng Red 1, Red 2, Blue để thống nhất từng mã kỹ thuật MITRE ATT&CK và dữ liệu kỳ vọng.
- [ ] Thống nhất thang chấm điểm 0–3 trong `scoring-rubric.md` với cả nhóm.
- [ ] Tạo lịch chạy đồng bộ Vòng 1 đầu Sprint 2 và kiểm tra các thành viên đẩy PR Sprint 1 đúng hạn.

## Sprint 2: Chấm điểm Vòng 1 & Xuất Heatmap Baseline (Tuần 2)
- [ ] Điều phối buổi chạy Vòng 1, ghi nhận kết quả thực tế vào `coverage-matrix/round1-baseline.csv`.
- [ ] Tính toán chỉ số Baseline (bao nhiêu % có Telemetry, bao nhiêu % có Alert).
- [ ] Mở **MITRE ATT&CK Navigator** (`https://mitre-attack.github.io/attack-navigator/`), tạo Layer Vòng 1 theo bảng màu quy định và xuất file JSON + ảnh PNG lưu vào `coverage-matrix/navigator-layers/`.
- [ ] Lập danh sách **Detection Gaps** ưu tiên gửi Thành viên 04 xử lý.

## Sprint 3: Chấm điểm Vòng 2, So sánh & Tổng hợp Báo cáo (Tuần 3)
- [ ] Điều phối buổi Re-test Vòng 2 và điền kết quả vào `coverage-matrix/round2-improved.csv`.
- [ ] Xuất Layer Vòng 2 trên MITRE ATT&CK Navigator (JSON + PNG) và làm bảng/biểu đồ so sánh **Before vs After**.
- [ ] Tổng hợp nội dung của 5 thành viên theo khung `docs/REPORT_OUTLINE.md`.
- [ ] Hoàn thiện Slide thuyết trình và phân công phần nói cho buổi bảo vệ (mỗi người trình bày đúng phần mình đã làm).
