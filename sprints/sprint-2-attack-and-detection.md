# Sprint 2: Chạy Baseline (Vòng 1) & Blue Team Detection Engineering (Tuần 2)

## Mục tiêu Sprint 2 (Gate 2 & Gate 3)
1. Hoàn thành buổi chạy **Vòng 1 (Baseline)** cho toàn bộ `TS-01 .. TS-07` với timestamp chính xác.
2. Hoàn thành chấm điểm **Vòng 1** (`round1-baseline.csv`) và xuất **Heatmap Vòng 1**.
3. **Person 01 (Đinh Tiến Luân)** viết xong Custom Wazuh Rules + Suricata Rules để lấp các **Detection Gaps** và kiểm thử **False Positive = 0**.

---

## Phân công chi tiết Sprint 2

### Bước A — Chạy Vòng 1 (Ngày 1–2 của Sprint 2)
* **Person 02 (Nguyễn Đức Mạnh) & Person 03 (Vũ Nhật Cường):** Chạy tuần tự `TS-01` → `TS-07` (cách nhau 2–3 phút), ghi `Start Time` / `End Time` vào `execution-timeline-r1.md`.
* **Person 01 (Đinh Tiến Luân — Blue Team):** Đứng trên Wazuh Dashboard kiểm tra từng mốc giờ: có log thô không, có Alert mặc định nổ không, xuất mẫu log JSON thô của từng bài.
* **Person 04 (Lương Thị Phượng) & Person 05 (Vũ Hoàng Anh):** Ghi nhận kết quả Vòng 1 vào `round1-baseline.csv`; **05 (Hoàng Anh)** xuất **Heatmap Vòng 1** trên MITRE ATT&CK Navigator và chốt danh sách Gaps giao cho **01 (Luân)**.

### Bước B — Detection Engineering (Ngày 3–7 của Sprint 2)
* **Person 01 (Đinh Tiến Luân — Blue Team):**
  - [ ] Viết **Wazuh Custom Rules (`local_rules.xml`)** cho `TS-02, TS-04, TS-05, TS-07` (gắn đầy đủ thẻ `<mitre><id>Txxxx</id></mitre>`).
  - [ ] Viết **Suricata Rules (`custom_c2.rules`)** cho `TS-05, TS-06, TS-07`.
  - [ ] Test khớp rule bằng `/var/ossec/bin/wazuh-logtest` và `suricata -T`.
  - [ ] Nhờ **02 (Mạnh) & 03 (Cường)** chạy thao tác sạch (PowerShell thường, upload ảnh `.png`, DNS `google.com`) để kiểm chứng **False Positive = 0**.
* **Person 04 (Lương Thị Phượng — Playbook & Forensics):** Đối chiếu kết quả với checklist L1/L2, TP/FP/BP và phương án Containment từ PDF *SOC Investigation Playbook*.
