# Nhiệm vụ Thành viên 02: Red Team 1 (Phishing → Endpoint C2)

* **Kịch bản phụ trách:** `TS-01 (#1 Credential Phishing)`, `TS-02 (#174 PowerShell Abuse)`, `TS-03 (#216 Sliver C2)`, `TS-04 (#215 Cobalt Strike TTP Sim)`
* **Thư mục sở hữu:** `members/02-red-team-endpoint/`
* **Nhánh Git gợi ý:** `feat/02-red1-sprint1`, `feat/02-red1-sprint2`, `feat/02-red1-sprint3`

---

## Sprint 1: Cài Công cụ & Chuẩn bị Payload (Tuần 1)
- [ ] **TS-01 (`#1`):** Cài **GoPhish** trên Kali; kết nối SMTP tới **MailHog** (`<IP_Docker>:1025`); tạo 1 email template + 1 landing page giả mạo trang đăng nhập.
- [ ] **TS-02 (`#174`):** Tạo lệnh PowerShell mã hóa Base64 (`powershell.exe -nop -w hidden -EncodedCommand ...`) để tải/chạy script an toàn trong lab.
- [ ] **TS-03 (`#216`):** Cài **Sliver C2** trên Kali; tạo HTTPS listener và generate implant `.exe` chạy trên Windows Victim; kiểm tra session beacon kết nối về Kali ổn định.
- [ ] **TS-04 (`#215-sim`):** Viết script PowerShell (hoặc dùng Atomic Red Team) mô phỏng 2 dấu hiệu đặc trưng của Cobalt Strike trong PDF trang 69:
  - [ ] Tạo Named Pipe `\\.\pipe\msagent_demo`.
  - [ ] Gửi HTTP request định kỳ (beacon cadence cố định mỗi 10s–30s).
- [ ] Viết file hướng dẫn tái lập lệnh (`playbook-red1.md`) nhưng **không push file `.exe` hay database nhạy cảm** lên Git.

## Sprint 2: Chạy Vòng 1 (Baseline) (Tuần 2)
- [ ] Chạy tuần tự `TS-01` → `TS-02` → `TS-03` → `TS-04` theo đúng lịch với cả nhóm (mỗi bài cách nhau 2–3 phút).
- [ ] Ghi chính xác từng mốc **Start Time / End Time (theo giờ hệ thống của SIEM)**, IP nguồn/đích, lệnh thực thi vào `evidence/execution-timeline-r1.md`.
- [ ] Phối hợp với Blue Team (04) chạy thử 1–2 lệnh PowerShell sạch (admin bình thường) để kiểm tra False Positive.

## Sprint 3: Re-test Vòng 2 & Hoàn thiện Bằng chứng (Tuần 3)
- [ ] Chạy lại đúng 4 kịch bản `TS-01 .. TS-04` sau khi Blue Team bật rule mới.
- [ ] Ghi nhật ký Vòng 2 vào `evidence/execution-timeline-r2.md`.
- [ ] Chụp screenshot màn hình Kali (GoPhish dashboard, Sliver session beacon) cho Slide & Báo cáo.
