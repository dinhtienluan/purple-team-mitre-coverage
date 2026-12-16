# Sprint 2: Chạy Baseline (Vòng 1) & Detection Engineering (Tuần 2)

## Mục tiêu Sprint 2 (Definition of Done)
1. Hoàn thành buổi diễn tập **Vòng 1 (Baseline)** cho toàn bộ `TS-01 .. TS-07` với **timestamp chính xác đến giây**.
2. Hoàn thành chấm điểm độ phủ **Vòng 1** (`round1-baseline.csv`) và xuất **Heatmap Vòng 1**.
3. Blue Team viết xong **Custom Rules** (Wazuh XML + Suricata Rules) để vá toàn bộ các kỹ thuật bị điểm `0` hoặc `1`.
4. Kiểm tra **False Positive (FP)** cho các rule mới viết.

---

## Phân công chi tiết Sprint 2

### Bước A — Chạy Vòng 1 (Ngày 1–2 của Sprint 2)
* **02 (Red 1) & 03 (Red 2):**
  - [ ] Thực thi lần lượt `TS-01` đến `TS-07` (cách nhau **2–3 phút** mỗi bài để dễ lọc log trên SIEM).
  - [ ] Điền đầy đủ thời gian bắt đầu – kết thúc, IP nguồn/đích, lệnh đã chạy vào `execution-timeline.md`.
* **01 (Infra Lead):**
  - [ ] Giám sát sức khỏe Wazuh & Suricata trong lúc chạy, không để rớt agent hoặc đầy ổ đĩa.
* **04 (Blue Team) & 05 (Purple Lead):**
  - [ ] Tra cứu log tương ứng theo timestamp Red cung cấp.
  - [ ] Ghi nhận với mỗi `TS-0x`: Có log thô không? (Sysmon / Web / Suricata / MailHog) và Wazuh có bật Alert mặc định không?

### Bước B — Đánh giá Gap & Viết Rule (Ngày 3–7 của Sprint 2)
* **05 (Purple Lead):**
  - [ ] Chốt điểm **Vòng 1** theo thang `0 (None) – 1 (Telemetry) – 2 (Alerted) – 3 (High-Fidelity)`.
  - [ ] Xuất file JSON + ảnh PNG **Heatmap Vòng 1** từ MITRE ATT&CK Navigator.
  - [ ] Liệt kê danh sách **Detection Gaps** giao cho Blue Team (04) xử lý.
* **04 (Blue Team):**
  - [ ] Viết **Wazuh Custom Rules** (`detection-rules/wazuh/local_rules.xml`) cho các điểm mù ở Endpoint/Web (nhớ gắn thẻ `<mitre><id>Txxxx</id></mitre>`). Gợi ý các rule ưu tiên:
    - Rule bắt `powershell.exe` chứa `-enc` / `-EncodedCommand` (`TS-02`).
    - Rule bắt Sysmon Event 17/18 tạo Named Pipe `\\.\pipe\msagent_*` (`TS-04`).
    - Rule bắt `www-data` / `apache2` / `php` spawn `sh`, `bash`, `whoami`, `id` (`TS-05`).
  - [ ] Viết **Suricata Rules** (`detection-rules/suricata/custom_c2.rules`) cho mạng:
    - Rule bắt truy vấn DNS `TXT`/`NULL` bất thường hoặc độ dài subdomain dài (`TS-06`).
    - Rule bắt kết nối outbound TLS/HTTP đều đặn hoặc port lạ từ tiến trình bất thường (`TS-03`, `TS-07`).
  - [ ] **Kiểm thử False Positive (FP) & Benign Positive (BP):** Chạy thử lệnh quản trị bình thường (e.g., PowerShell thường, truy vấn DNS bình thường, upload ảnh PNG lên web) để chắc chắn rule mới **không báo động giả**.
  - [ ] Điền bảng phân tích **L1/L2 Checks & TP/FP/BP** theo chuẩn `SOC Investigation Playbook`.
