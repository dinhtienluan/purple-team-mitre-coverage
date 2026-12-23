# Sprint 2: Chạy Baseline (Vòng 1) & Blue Team Detection Engineering (Tuần 2)

## Mục tiêu Sprint 2 (Gate 2 & Gate 3)
1. Hoàn thành buổi chạy **Vòng 1 (Baseline)** cho toàn bộ 5 bước `TS-01 .. TS-05` với timestamp chính xác.
2. Hoàn thành chấm điểm **Vòng 1** (`round1-baseline.csv`) và xuất **Heatmap Vòng 1**.
3. **Person 01 (Đinh Tiến Luân)** viết xong 5 Custom Wazuh Rules (`local_rules.xml`) lấp các **Detection Gaps** và kiểm thử **False Positive = 0**.

---

## Phân công chi tiết Sprint 2

### Bước A — Chạy Vòng 1 (Ngày 1–2 của Sprint 2)
* **Person 03 (Nguyễn Đức Mạnh):** Chạy tuần tự `TS-01` → `TS-05` lên máy Windows Victim của Cường (mỗi bước cách nhau 2–3 phút), ghi `Start Time` / `End Time` chuẩn đến giây vào `execution-timeline-r1.md`.
* **Person 02 (Vũ Nhật Cường):** Giám sát máy Windows Victim ổn định, đồng thời chạy 2–3 thao tác sạch của người dùng/admin bình thường (chạy `Get-Date`, gõ `whoami` từ CMD, tạo task hợp lệ hoặc duyệt web HTTPS) để làm dữ liệu test False Positive.
* **Person 01 (Đinh Tiến Luân):** Đứng trên Wazuh Dashboard kiểm tra từng mốc giờ: có log thô Sysmon/4104/4698 không, có Alert mặc định nổ không, xuất mẫu log JSON thô của từng bước.
* **Person 04 (Lương Thị Phượng) & Person 05 (Vũ Hoàng Anh):** Ghi nhận kết quả Vòng 1 vào `round1-baseline.csv`; **05 (Hoàng Anh)** xuất **Heatmap Vòng 1** trên MITRE ATT&CK Navigator và chốt danh sách Gaps giao cho **01 (Luân)**.

### Bước B — Detection Engineering (Ngày 3–7 của Sprint 2)
* **Person 01 (Đinh Tiến Luân):**
  - [ ] Viết **5 Custom Wazuh Rules** trong `detection-rules/wazuh/local_rules.xml` cho `TS-01 .. TS-05` (gắn đầy đủ thẻ `<mitre><id>Txxxx</id></mitre>`).
  - [ ] Test khớp rule bằng `/var/ossec/bin/wazuh-logtest` trên Wazuh Manager.
  - [ ] Chạy thử log thao tác sạch của **02 (Cường)** qua rule mới để kiểm chứng **False Positive = 0**.
* **Person 04 (Lương Thị Phượng):** Đối chiếu kết quả điều tra với checklist L1/L2, TP/FP/BP và phương án Containment từ PDF *SOC Investigation Playbook*.
