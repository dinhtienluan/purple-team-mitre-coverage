# Nhiệm vụ Person 02 — Vũ Nhật Cường: Windows Victim & Telemetry Lead

* **Phạm vi chính (Phương án B):** Dựng máy nạn nhân **Windows 10/11 Victim**, cài đầy đủ nguồn log (**Sysmon + PowerShell 4104 + Audit 4698 + Wazuh Agent** trỏ về máy của Luân `01`), giữ snapshot sạch và chạy thao tác người dùng bình thường để test False Positive.
* **Thư mục sở hữu:** `members/02-windows-victim-telemetry/`
* **Nhánh Git gợi ý:** `feat/02-victim-sprint1`, `feat/02-victim-sprint2`, `feat/02-victim-sprint3`

---

## Sprint 1: Dựng Windows Victim & Nối Agent (Tuần 1)
- [ ] Tạo máy ảo **Windows 10/11** (khuyên cấp 4GB RAM, cài **ZeroTier** nối cùng mạng ảo với Luân `01` và Mạnh `03` theo [ZEROTIER_GUIDE.md](../01-blue-siem-soar/configs/ZEROTIER_GUIDE.md)).
- [ ] Cài **Sysmon** với cấu hình SwiftOnSecurity (`Sysmon64.exe -accepteula -i sysmonconfig-export.xml`).
- [ ] Bật **PowerShell Script Block Logging (Event ID 4104)** qua `gpedit.msc`.
- [ ] Bật **Audit Scheduled Task Creation (Event ID 4698)** bằng lệnh Admin: `auditpol /set /subcategory:"Other Object Access Events" /success:enable /failure:enable`.
- [ ] Cài **Wazuh Agent** trỏ về IP Wazuh Server của **Luân (`01`)**, dán Phần 1 của `ossec-snippets.xml` vào `ossec.conf` và chạy `Restart-Service WazuhSvc`.
- [ ] Phối hợp với **Luân (`01`)** chạy **Smoke Test** thấy Agent `Active` và log `1, 4104` lên Dashboard.
- [ ] Tạo **Snapshot sạch** (`Windows-Clean-Base`) trên VM để chuẩn bị cho Vòng 1 & Vòng 2.

## Sprint 2: Hỗ trợ Vòng 1 & Chạy Thao tác Sạch Test False Positive (Tuần 2)
- [ ] Mở máy Windows Victim cho **Mạnh (`03`)** thực hiện Vòng 1 (`TS-01 .. TS-05`) theo đúng hướng dẫn tại [RUNBOOK_5_STEPS.md](../../scenarios/RUNBOOK_5_STEPS.md).
- [ ] Thực hiện 3–4 thao tác quản trị/người dùng hợp lệ (mở PowerShell gõ `Get-Date`, mở CMD gõ `whoami`, duyệt web HTTPS, kiểm tra Task Scheduler) và ghi mốc giờ vào `benign-activity-log.md` để Luân test **False Positive = 0**.

## Sprint 3: Revert Snapshot & Xác nhận SOAR ở Vòng 2 (Tuần 3)
- [ ] Revert về snapshot sạch trước khi chạy Vòng 2.
- [ ] Sau khi **Mạnh (`03`)** chạy Vòng 2 và SOAR kích hoạt, chụp ảnh file `C:\Program Files (x86)\ossec-agent\active-response\active-responses.log` hoặc Windows Firewall/Route Table chứng minh đã chặn IP Kali.
