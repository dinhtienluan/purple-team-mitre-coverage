# Nhật ký Thực thi Tấn công — Red Team 1 (Vòng [1/2])

* **Người thực hiện:** Thành viên 02
* **Ngày chạy:** `YYYY-MM-DD`
* **Múi giờ đồng bộ với SIEM:** `UTC+7`
* **IP Attacker (Kali):** `192.168.x.x` | **IP Victim (Windows):** `192.168.x.y`

| Test ID | PDF # | Kỹ thuật MITRE | Start Time | End Time | Lệnh / Hành động đã chạy | Kết quả phía Red |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **TS-01** | `#1` | `T1566.002` | `HH:MM:SS` | `HH:MM:SS` | Gửi campaign GoPhish → MailHog, click link & submit test creds | `[Thành công / Thất bại]` |
| **TS-02** | `#174` | `T1059.001` | `HH:MM:SS` | `HH:MM:SS` | `powershell.exe -nop -w hidden -EncodedCommand ...` | `[Thành công / Thất bại]` |
| **TS-03** | `#216` | `T1071.001` | `HH:MM:SS` | `HH:MM:SS` | Chạy `sliver_implant.exe` → nhận HTTPS beacon trên Kali | `[Thành công / Thất bại]` |
| **TS-04** | `#215-sim` | `T1090.001` | `HH:MM:SS` | `HH:MM:SS` | Tạo Named Pipe `\\.\pipe\msagent_demo` + HTTP beacon loop | `[Thành công / Thất bại]` |

## Ghi chú & Biến thể đã thử (nếu có)
* ...
