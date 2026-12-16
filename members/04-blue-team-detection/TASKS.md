# Nhiệm vụ Thành viên 04: Blue Team / Detection Engineer

* **Phạm vi chính:** Điều tra log Vòng 1, tìm Detection Gaps, viết Custom Wazuh & Suricata Rules, kiểm thử TP/FP/BP.
* **Thư mục sở hữu:** `members/04-blue-team-detection/` và `detection-rules/`
* **Nhánh Git gợi ý:** `feat/04-blue-sprint1`, `feat/04-blue-sprint2`, `feat/04-blue-sprint3`

---

## Sprint 1: Chuẩn bị Triển khai Giám sát & Playbook (Tuần 1)
- [ ] Đối chiếu file PDF *SOC Investigation Playbook* (`#1, #174, #215, #216, #217, #218, #220`) để nắm rõ **L1 Checks, L2 Checks, TP/FP/BP Signals, Containment, Forensics** của từng kịch bản.
- [ ] Điền trước bảng chuẩn bị điều tra vào `triage-notes.md` (dựa trên `triage-notes-template.md`).
- [ ] Kiểm tra log mặc định trên Wazuh Dashboard xem các nguồn Sysmon, 4104, Web log, Suricata đã tìm kiếm dễ dàng chưa.

## Sprint 2: Phân tích Vòng 1 & Viết Custom Rules (Tuần 2)
- [ ] Theo timestamp Red Team cung cấp ở Vòng 1, kiểm tra toàn bộ `TS-01 .. TS-07` trên Wazuh Discover/Dashboard.
- [ ] Xác định các bài **chỉ có log thô (Mức 1)** hoặc **mù hoàn toàn (Mức 0)** để đưa vào danh sách viết rule.
- [ ] Hoàn thiện `detection-rules/wazuh/local_rules.xml` (tham khảo `local_rules_template.xml`):
  - [ ] Rule bắt PowerShell `-EncodedCommand` / `-enc` (`TS-02`, gắn `<mitre><id>T1059.001</id></mitre>`).
  - [ ] Rule bắt Sysmon Event 17/18 tạo Named Pipe `msagent_*` (`TS-04`).
  - [ ] Rule bắt Web user (`www-data`/`apache2`/`nginx`) spawn shell (`sh`/`bash`/`whoami`) và/hoặc FIM phát hiện `.php` lạ trong web root (`TS-05`, gắn `T1505.003`).
  - [ ] Rule bắt tiến trình bất thường kết nối outbound port lạ hoặc kết nối ra ngoài từ `chisel` / `sliver` (`TS-03`, `TS-07`).
- [ ] Hoàn thiện `detection-rules/suricata/custom_c2.rules` (tham khảo `custom_c2_template.rules`):
  - [ ] Rule bắt truy vấn DNS TXT bất thường / độ dài QNAME dài (`TS-06`, `T1071.004`).
  - [ ] Rule bắt HTTP POST Web Shell hoặc traffic TLS/port lạ (`TS-05`, `TS-07`).
- [ ] **Kiểm thử False Positive:** Xác nhận rule không kích hoạt nhầm với hành vi bình thường của user/admin.

## Sprint 3: Xác minh Vòng 2 & Bằng chứng SOC (Tuần 3)
- [ ] Phối hợp với 01 nạp rule và xác nhận alert nổ đầy đủ khi Red Team chạy Vòng 2.
- [ ] Lưu ảnh chụp màn hình Alert trên Wazuh (thể hiện rõ `rule.id`, `rule.mitre.id`, `data.win.eventdata.commandLine` hoặc `srcip/dstip`).
- [ ] Hoàn thiện cột **L1/L2 Investigation, TP/FP/BP & Containment** trong báo cáo kỹ thuật.
