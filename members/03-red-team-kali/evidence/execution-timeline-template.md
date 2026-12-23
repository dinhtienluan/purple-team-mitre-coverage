# Nhật ký Thực thi Chuỗi Tấn công — Person 03 (Nguyễn Đức Mạnh) — Vòng [1/2]

* **Ngày chạy:** `YYYY-MM-DD` | **Múi giờ đồng bộ:** `UTC+7`
* **IP Attacker (Kali):** `192.168.x.x` | **IP Windows Victim (Cường):** `192.168.x.y`

| Test ID | PDF # | Kỹ thuật MITRE | Start Time | End Time | Lệnh / Hành động đã chạy | Kết quả phía Red |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **TS-01** | `#174` | `T1059.001` | `HH:MM:SS` | `HH:MM:SS` | `powershell.exe -nop -w hidden -EncodedCommand ...` | `[Thành công / Bị chặn]` |
| **TS-02** | `#216` | `T1071.001` | `HH:MM:SS` | `HH:MM:SS` | Chạy `sliver-implant.exe` → nhận HTTPS beacon trên Kali | `[Thành công / Bị chặn]` |
| **TS-03** | `#215-sim` | `T1090.001` | `HH:MM:SS` | `HH:MM:SS` | Tạo Named Pipe `\\.\pipe\msagent_demo` + HTTP beacon loop | `[Thành công / Bị chặn]` |
| **TS-04** | Discovery | `T1082` | `HH:MM:SS` | `HH:MM:SS` | Chạy `whoami /all`, `systeminfo`, `ipconfig`, `net user` từ C2 | `[Thành công / Bị chặn]` |
| **TS-05** | `#179/#187` | `T1053.005` | `HH:MM:SS` | `HH:MM:SS` | `schtasks /create /tn "WindowsUpdater" /tr "..." /sc onlogon` | `[Thành công / Bị chặn]` |
