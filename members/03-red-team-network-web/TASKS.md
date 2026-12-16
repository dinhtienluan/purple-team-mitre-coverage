# Nhiệm vụ Thành viên 03: Red Team 2 (Web Shell & Covert C2)

* **Kịch bản phụ trách:** `TS-05 (#217 Web Shell C2)`, `TS-06 (#218 DNS Tunnelling C2)`, `TS-07 (#220 Encrypted Outbound Tunnel)`
* **Thư mục sở hữu:** `members/03-red-team-network-web/`
* **Nhánh Git gợi ý:** `feat/03-red2-sprint1`, `feat/03-red2-sprint2`, `feat/03-red2-sprint3`

---

## Sprint 1: Chuẩn bị Web Shell & Covert Channels (Tuần 1)
- [ ] **TS-05 (`#217`):** Chuẩn bị PHP Web Shell đơn giản (kiểu China Chopper / Weevely) và thử upload + thực thi lệnh (`whoami`, `id`, `cat /etc/passwd`) lên DVWA/PHP target.
- [ ] **TS-06 (`#218`):** Cài **dnscat2** server trên Kali + client trên Victim; cấu hình domain test (e.g. `c2.lab.local`) chạy thông qua UDP port `53` nội bộ.
- [ ] **TS-07 (`#220`):** Chuẩn bị **Chisel** (hoặc `socat` kết hợp TLS cert tự ký) tạo encrypted tunnel outbound từ Victim về Kali trên port không chuẩn (e.g. `8443` hoặc `4444`).
- [ ] Ghi lại các lệnh mẫu và yêu cầu mạng (port cần mở) gửi 01 kiểm tra trước.

## Sprint 2: Chạy Vòng 1 (Baseline) (Tuần 2)
- [ ] Chạy tuần tự `TS-05` → `TS-06` → `TS-07` theo lịch cùng nhóm (cách nhau 2–3 phút).
- [ ] Ghi chính xác **Start Time / End Time**, payload, domain DNS tunnel và port kết nối vào `evidence/execution-timeline-r1.md`.
- [ ] Cung cấp 1 mẫu truy vấn sạch (e.g. upload file ảnh `.png` bình thường, query DNS `google.com`) nếu Blue Team cần test False Positive.

## Sprint 3: Re-test Vòng 2 & Hoàn thiện Bằng chứng (Tuần 3)
- [ ] Chạy lại đúng 3 kịch bản `TS-05 .. TS-07` ở Vòng 2 để xác minh rule Suricata + Wazuh hoạt động.
- [ ] Ghi nhật ký Vòng 2 vào `evidence/execution-timeline-r2.md`.
- [ ] Chụp màn hình quá trình RCE Web Shell, phiên `dnscat2` và tunnel `Chisel` phục vụ Báo cáo & Demo.
