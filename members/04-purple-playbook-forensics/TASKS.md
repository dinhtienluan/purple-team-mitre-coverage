# Nhiệm vụ Person 04 — Lương Thị Phượng: Purple Playbook & Forensics Analyst

* **Phạm vi chính (Phương án B):** Quản lý `TEST_MATRIX.md`, điều phối buổi chạy Vòng 1 & Vòng 2, đối chiếu quy trình điều tra **L1/L2 Checks, TP/FP/BP, Containment, Forensics** từ tài liệu *SOC Investigation Playbook* cho 5 bước trên Windows, và viết phần Thực nghiệm trong Báo cáo.
* **Thư mục sở hữu:** `members/04-purple-playbook-forensics/` và `scenarios/`
* **Nhánh Git gợi ý:** `feat/04-playbook-sprint1`, `feat/04-playbook-sprint2`, `feat/04-playbook-sprint3`

---

## Sprint 1: Chuẩn hóa Test Plan & Playbook Tham chiếu (Tuần 1)
- [ ] Rà soát và chốt `scenarios/TEST_MATRIX.md` cùng **01 (Luân), 02 (Cường), 03 (Mạnh)**.
- [ ] Trích xuất bảng **L1 Checks, L2 Checks, TP/FP/BP Signals, Containment, Forensics** từ PDF *SOC Investigation Playbook* cho các mục `#174, #215, #216, #179/#187`.
- [ ] Lên lịch họp chạy đồng bộ Vòng 1 cho cả 5 người.

## Sprint 2: Điều phối Vòng 1 & Tổng hợp Phân tích Gap (Tuần 2)
- [ ] Ghi chép diễn biến buổi chạy Vòng 1 (kiểm tra **03 Mạnh** ghi đủ timestamp, **02 Cường** ghi đủ thao tác sạch, **01 Luân** ghi đủ tình trạng log).
- [ ] Phối hợp **01 (Luân)** hoàn thiện phân loại **TP / FP / BP** và phương án **Containment** cho 5 bước `TS-01 .. TS-05`.
- [ ] Review và hỗ trợ merge các Pull Request Sprint 1–2 lên nhánh `main`.

## Sprint 3: Thu thập Bằng chứng Forensics & Viết Chương 3–4 Báo cáo (Tuần 3)
- [ ] Tổng hợp ảnh chụp bằng chứng từ **01 (Luân — Alert/SOAR), 02 (Cường — Firewall/Agent log), 03 (Mạnh — Kali C2)** vào bộ hồ sơ dự án.
- [ ] Viết hoàn chỉnh Chương 3 & Chương 4 trong Báo cáo theo [docs/REPORT_OUTLINE.md](../../docs/REPORT_OUTLINE.md).
