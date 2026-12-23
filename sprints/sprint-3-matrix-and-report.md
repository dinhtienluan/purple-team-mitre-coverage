# Sprint 3: SOAR Active Response, Re-test (Vòng 2) & Báo Cáo (Tuần 3)

## Mục tiêu Sprint 3 (Gate 4 & Gate 5)
1. Bật **SOAR (Wazuh Active Response trên Windows)** tự động chặn IP máy Kali khi phát hiện C2/Persistence.
2. Chạy lại **Vòng 2 (Re-test)** cho `TS-01 .. TS-05`, chứng minh độ phủ tăng từ Đỏ/Vàng sang Xanh.
3. Xuất **Heatmap Before vs After**, hoàn thiện Báo cáo & diễn tập Demo.

---

## Phân công chi tiết Sprint 3

### Person 01 — Đinh Tiến Luân (Blue Team, Wazuh SIEM & SOAR Lead)
- [ ] Nạp `local_rules.xml` lên Wazuh Manager (`/var/ossec/etc/rules/local_rules.xml`), restart sạch lỗi.
- [ ] Cấu hình **SOAR — Wazuh Active Response** cho Windows Agent (sử dụng `netsh` hoặc `route-null` có sẵn trong Wazuh để tự động chặn IP Kali khi nổ Rule C2 `TS-02` hoặc Persistence `TS-05`; nhớ thêm `<white_list>` IP Wazuh/Admin).
- [ ] Chụp màn hình rõ nét toàn bộ Alert mới ở Vòng 2 (đủ Rule ID, MITRE ID, CommandLine/ParentImage/IP) và cảnh SOAR chặn kết nối C2.

### Person 02 — Nguyễn Đức Mạnh (Windows Victim & Telemetry Lead)
- [ ] Revert snapshot máy Windows Victim về trạng thái sạch trước khi chạy Vòng 2.
- [ ] Kiểm tra trạng thái Windows Firewall sau khi SOAR kích hoạt ở Vòng 2 (chụp ảnh rule chặn IP Kali hoặc log `active-responses.log`).

### Person 03 — Vũ Nhật Cường (Red Team Attacker — Kali)
- [ ] Chạy lại đúng 5 bước `TS-01 .. TS-05` ở **Vòng 2**, ghi timeline Vòng 2.
- [ ] Chụp ảnh màn hình Kali lúc phiên Sliver C2 bị ngắt kết nối ngay sau khi SOAR của Luân kích hoạt.

### Person 04 — Lương Thị Phượng (Purple Playbook & Forensics Analyst)
- [ ] Tổng hợp đầy đủ bằng chứng Forensics, bảng phân tích TP/FP/BP và viết Chương 3–4 trong Báo cáo theo `docs/REPORT_OUTLINE.md`.

### Person 05 — Vũ Hoàng Anh (Coverage Matrix & Presentation Lead)
- [ ] Chấm điểm Vòng 2 vào `coverage-matrix/round2-improved.csv`, tính % cải thiện độ phủ.
- [ ] Xuất **Heatmap Vòng 2** trên MITRE ATT&CK Navigator (Before vs After).
- [ ] Hoàn thiện toàn bộ Báo cáo, Slide thuyết trình và điều phối buổi **Demo tổng duyệt 10–15 phút** cho 5 người.
