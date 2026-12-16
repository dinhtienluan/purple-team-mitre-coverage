# Sprint 3: Re-test (Vòng 2), Coverage Matrix & Báo Cáo (Tuần 3)

## Mục tiêu Sprint 3 (Definition of Done)
1. Triển khai toàn bộ Custom Rules mới lên hệ thống SOC và chạy lại **Vòng 2 (Re-test)** cho `TS-01 .. TS-07`.
2. Chứng minh bằng dữ liệu thực tế tỷ lệ phát hiện (**Detection Coverage**) đã tăng rõ rệt từ Vòng 1 sang Vòng 2.
3. Xuất **Heatmap Before vs After**, hoàn thiện báo cáo đồ án và slide thuyết trình.

---

## Phân công chi tiết Sprint 3

### 01 - Infra Lead
- [ ] Nạp file `local_rules.xml` và `custom_c2.rules` từ nhánh của `04-Blue` vào Wazuh Manager & Suricata.
- [ ] Kiểm tra cú pháp (`wazuh-logtest` / `suricata -T`) không báo lỗi, khởi động lại dịch vụ.
- [ ] Đảm bảo máy Victim sạch sẽ (revert snapshot nếu cần) trước khi Red chạy Vòng 2.

### 02 - Red Team 1 & 03 - Red Team 2
- [ ] Chạy lại đúng các kịch bản `TS-01 .. TS-07` ở **Vòng 2** (giống Vòng 1 để so sánh công bằng).
- [ ] Ghi lại timestamp Vòng 2 và xác nhận các biến thể thử bypass nhẹ (nếu có) trong file evidence.
- [ ] Hỗ trợ quay video / chụp ảnh màn hình thao tác tấn công đẹp để đưa vào slide.

### 04 - Blue Team
- [ ] Xác nhận tất cả Alert mới đã nổ trên Wazuh Dashboard ở Vòng 2, đúng Rule ID và đúng **MITRE ATT&CK ID**.
- [ ] Chụp màn hình rõ nét từng Alert (thấy được CommandLine, ParentImage, Source/Dest IP, MITRE tag) lưu làm bằng chứng.
- [ ] Hoàn thiện phần **Containment & Forensics** khuyến nghị cho từng kịch bản dựa trên PDF.

### 05 - Purple Lead & Cả nhóm
- [ ] Chấm điểm **Vòng 2** vào `coverage-matrix/round2-improved.csv`.
- [ ] Tính toán chỉ số cải tiến (VD: số kỹ thuật đạt mức 2–3 tăng từ `X/7` lên `Y/7`, tỷ lệ % độ phủ tăng từ `A%` lên `B%`).
- [ ] Xuất **Heatmap Vòng 2** từ MITRE ATT&CK Navigator và đặt cạnh Heatmap Vòng 1.
- [ ] Tổng hợp bài viết từ 5 thành viên theo khung `docs/REPORT_OUTLINE.md`, làm slide và tổ chức **1 buổi chạy thử Demo 10–15 phút** trước ngày nộp.
