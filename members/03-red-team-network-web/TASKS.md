# Nhiệm vụ Person 03 — Vũ Nhật Cường: Red Team 2 + Linux Web/Mail Victim

* **Kịch bản phụ trách:** `TS-05 (#217 Web Shell C2)`, `TS-06 (#218 DNS Tunnelling C2)`, `TS-07 (#220 Encrypted Outbound Tunnel)`
* **Thư mục sở hữu:** `members/03-red-team-network-web/`
* **Nhánh Git gợi ý:** `feat/03-red2-sprint1`, `feat/03-red2-sprint2`, `feat/03-red2-sprint3`

---

## Sprint 1: Dựng Linux Victim (DVWA + MailHog + Suricata) & Tool Red 2 (Tuần 1)
- [ ] Trên **Ubuntu Victim**:
  - [ ] Chạy `docker compose -f docker-compose-targets.yml up -d` (mở DVWA `:8080` & MailHog `:1025`, `:8025`).
  - [ ] Cài **Suricata** (`sudo apt install suricata && sudo suricata-update`) lắng nghe interface mạng lab.
  - [ ] Cài **Wazuh Agent** trỏ về IP Wazuh Server của **01 (Đinh Tiến Luân)**, dán Phần 2 của `ossec-snippets.xml` vào `/var/ossec/etc/ossec.conf`.
- [ ] Trên **Kali Linux**:
  - [ ] **TS-05 (`#217`):** Chuẩn bị PHP Web Shell đơn giản (kiểu China Chopper) và thử upload + RCE (`whoami`, `id`) lên DVWA.
  - [ ] **TS-06 (`#218`):** Cài **dnscat2** server trên Kali + client trên Victim, test query qua domain nội bộ `c2.lab.local`.
  - [ ] **TS-07 (`#220`):** Chuẩn bị **Chisel** (hoặc `socat` TLS) mở tunnel outbound qua port lạ (`8443`/`4444`).

## Sprint 2: Chạy Vòng 1 & Test Thao tác Sạch (Tuần 2)
- [ ] Chạy tuần tự `TS-05` → `TS-07` (cách nhau 2–3 phút), ghi `Start Time` / `End Time` chuẩn đến giây vào `evidence/execution-timeline-r1.md`.
- [ ] Phối hợp với **01 (Luân)** chạy thao tác sạch (upload ảnh `.png`, query DNS `google.com`) để kiểm chứng False Positive = 0.

## Sprint 3: Nạp Suricata Rules, Snapshot & Re-test Vòng 2 (Tuần 3)
- [ ] Nhận file `custom_c2.rules` từ **01 (Luân)**, nạp vào Suricata trên Linux Victim (`suricata -T` kiểm tra lỗi trước khi restart).
- [ ] Revert snapshot sạch và chạy lại `TS-05 .. TS-07` ở Vòng 2; chụp bằng chứng lúc **SOAR Active Response** tự động ngắt kết nối Web Shell của Kali.
