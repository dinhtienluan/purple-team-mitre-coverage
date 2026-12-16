# Sprint 3: SOAR Active Response, Re-test (Vòng 2) & Báo Cáo (Tuần 3)

## Mục tiêu Sprint 3 (Gate 4 & Gate 5)
1. Bật **SOAR (Wazuh Active Response)** tự động phản ứng chặn IP khi phát hiện tấn công.
2. Chạy lại **Vòng 2 (Re-test)** cho `TS-01 .. TS-07`, chứng minh độ phủ tăng từ Đỏ/Vàng sang Xanh.
3. Xuất **Heatmap Before vs After**, hoàn thiện Báo cáo & diễn tập Demo.

---

## Phân công chi tiết Sprint 3

### Person 01 — Đinh Tiến Luân (Blue Team, Wazuh SIEM & SOAR Lead)
- [ ] Nạp hoàn chỉnh `local_rules.xml` & `custom_c2.rules`, restart dịch vụ sạch lỗi.
- [ ] Cấu hình **Wazuh Active Response (`firewall-drop`)** tự động chặn IP Kali trong 120s khi nổ Alert Web Shell / C2 (có `<white_list>` IP quản trị).
- [ ] *(Tùy chọn)* Cấu hình `<integration>` bắn cảnh báo về Discord/Telegram.
- [ ] Chụp màn hình rõ nét toàn bộ Alert mới (Rule ID, MITRE ID, CommandLine/IP) và cảnh SOAR tự chặn ở Vòng 2.

### Person 02 (Nguyễn Đức Mạnh) & Person 03 (Vũ Nhật Cường) — Red Team 1 & 2
- [ ] Revert snapshot sạch cho Windows & Linux Victim.
- [ ] Chạy lại đúng 7 kịch bản `TS-01 .. TS-07` ở **Vòng 2**, ghi timeline Vòng 2 và chụp ảnh chứng minh lúc bị SOAR Active Response cắt kết nối.

### Person 04 — Lương Thị Phượng (Purple Playbook & Forensics Analyst)
- [ ] Tổng hợp đầy đủ bằng chứng Forensics, bảng phân tích TP/FP/BP và viết Chương 3–4 trong Báo cáo theo `docs/REPORT_OUTLINE.md`.

### Person 05 — Vũ Hoàng Anh (Coverage Matrix & Presentation Lead)
- [ ] Chấm điểm Vòng 2 vào `coverage-matrix/round2-improved.csv`, tính % cải thiện độ phủ.
- [ ] Xuất **Heatmap Vòng 2** trên MITRE ATT&CK Navigator (Before vs After).
- [ ] Hoàn thiện toàn bộ Báo cáo, Slide thuyết trình và điều phối buổi **Demo tổng duyệt 10–15 phút** cho 5 người.
