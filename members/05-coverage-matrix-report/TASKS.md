# Nhiệm vụ Person 05 — Vũ Hoàng Anh: Coverage Matrix & Presentation Lead

* **Phạm vi chính (Phương án B):** Chấm điểm độ phủ `0–3` cho 5 kỹ thuật `TS-01 .. TS-05` (Vòng 1 & Vòng 2), dựng **2 bản đồ nhiệt MITRE ATT&CK Navigator (Before vs After)**, tổng hợp hoàn chỉnh **Báo cáo cuối kỳ**, làm **Slide** và điều phối **Demo**.
* **Thư mục sở hữu:** `members/05-coverage-matrix-report/`, `coverage-matrix/`, `docs/`
* **Nhánh Git gợi ý:** `feat/05-matrix-sprint1`, `feat/05-matrix-sprint2`, `feat/05-matrix-sprint3`

---

## Sprint 1: Chuẩn hóa Rubric & File Chấm điểm (Tuần 1)
- [ ] Thống nhất thang chấm điểm `0–3` và bảng màu trong [scoring-rubric.md](scoring-rubric.md) với cả nhóm.
- [ ] Kiểm tra cấu trúc bảng `coverage-matrix/round1-baseline.csv` và `round2-improved.csv` (đủ 5 bước `TS-01 .. TS-05`).

## Sprint 2: Chấm điểm Vòng 1 & Xuất Heatmap Baseline (Tuần 2)
- [ ] Nhận kết quả log/alert Vòng 1 từ **01 (Đinh Tiến Luân)**, điền điểm `0–3` vào `coverage-matrix/round1-baseline.csv`.
- [ ] Tính toán % độ phủ ban đầu (Baseline).
- [ ] Nhập số liệu lên **MITRE ATT&CK Navigator**, xuất `round1-layer.json` & `round1-heatmap.png` vào `coverage-matrix/navigator-layers/`.

## Sprint 3: Chấm điểm Vòng 2, So sánh Before vs After & Hoàn thiện Báo cáo/Slide (Tuần 3)
- [ ] Nhận kết quả Alert Vòng 2 từ **01 (Luân)**, hoàn thiện `coverage-matrix/round2-improved.csv`.
- [ ] Xuất `round2-layer.json` & `round2-heatmap.png`, tạo bảng/biểu đồ so sánh **Before vs After**.
- [ ] Ghép phần viết của **01 (Luân), 02 (Cường), 03 (Mạnh), 04 (Phượng)** thành Báo cáo hoàn chỉnh theo `docs/REPORT_OUTLINE.md`.
- [ ] Thiết kế Slide thuyết trình và phân công phần nói cho buổi **Demo tổng duyệt 10–15 phút**.
