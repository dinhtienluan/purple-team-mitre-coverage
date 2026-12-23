# Nhiệm vụ Person 03 — Nguyễn Đức Mạnh: Red Team Attacker (Kali)

* **Phạm vi chính (Phương án B):** Dựng **Kali Linux**, cài **Sliver C2** và chuẩn bị trọn bộ 5 bước tấn công liên hoàn (`TS-01 .. TS-05`) đánh vào máy Windows Victim của **Cường (`02`)**, ghi lại timestamp chính xác ở Vòng 1 & Vòng 2.
* **Thư mục sở hữu:** `members/03-red-team-kali/`
* **Nhánh Git gợi ý:** `feat/03-red-sprint1`, `feat/03-red-sprint2`, `feat/03-red-sprint3`

---

## Sprint 1: Dựng Kali & Chuẩn bị Chuỗi 5 Bước `TS-01 .. TS-05` (Tuần 1)
- [ ] Dựng máy **Kali Linux**, cài **ZeroTier** nối cùng mạng ảo với Windows Victim của Cường (`02`) và Wazuh của Luân (`01`) theo [ZEROTIER_GUIDE.md](../01-blue-siem-soar/configs/ZEROTIER_GUIDE.md).
- [ ] Chuẩn bị kịch bản cho đủ 5 bước (không push file `.exe` hay payload nhị phân lên Git):
  - [ ] **TS-01 (`#174`):** Tạo câu lệnh `powershell.exe -nop -w hidden -EncodedCommand <base64>` để tải/chạy payload từ Kali.
  - [ ] **TS-02 (`#216`):** Cài **Sliver C2** trên Kali, tạo HTTPS listener và generate file `sliver-implant.exe` (test kết nối session từ Windows Victim về Kali ổn định).
  - [ ] **TS-03 (`#215-sim`):** Chuẩn bị lệnh PowerShell tạo Named Pipe `\\.\pipe\msagent_demo` + HTTP beacon loop.
  - [ ] **TS-04 (`Discovery`):** Chuẩn bị bộ lệnh trinh sát chạy trong phiên Sliver C2 (`whoami /all`, `systeminfo`, `ipconfig /all`, `net user`).
  - [ ] **TS-05 (`#187`):** Chuẩn bị lệnh tạo Scheduled Task bám trụ (`schtasks /create /tn "WindowsUpdater" /tr "..." /sc onlogon`).

## Sprint 2: Chạy Vòng 1 (Baseline) & Ghi Timeline Chuẩn (Tuần 2)
- [ ] Chạy tuần tự từ `TS-01` → `TS-05` theo lịch họp nhóm (mỗi bước cách nhau **2 phút**).
- [ ] Ghi `Start Time` / `End Time` chính xác đến từng giây (múi giờ `UTC+7`) vào `evidence/execution-timeline-r1.md` (dựa theo [execution-timeline-template.md](evidence/execution-timeline-template.md)).

## Sprint 3: Re-test Vòng 2 & Chụp Bằng chứng Bị SOAR Chặn (Tuần 3)
- [ ] Đợi **Cường (`02`)** revert snapshot sạch máy Windows Victim.
- [ ] Chạy lại đúng 5 bước `TS-01 .. TS-05` ở Vòng 2, ghi timeline Vòng 2 vào `evidence/execution-timeline-r2.md`.
- [ ] Chụp màn hình Kali khi phiên Sliver C2 bị đứt kết nối do **SOAR Active Response** của **Luân (`01`)** chặn IP thành công.
