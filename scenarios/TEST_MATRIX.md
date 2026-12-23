# Bảng Ánh Xạ Kịch Bản Kiểm Thử Sang MITRE ATT&CK — Phương Án B (Test Matrix)

Toàn bộ nhóm thực hiện **1 kịch bản liên hoàn duy nhất gồm 5 bước (`TS-01` → `TS-05`)** trên **Windows Victim**, tham chiếu từ tài liệu `SOC Investigation Playbook`. Hướng dẫn lệnh copy-paste chi tiết xem tại **[RUNBOOK_5_STEPS.md](RUNBOOK_5_STEPS.md)**.

| Test ID | PDF # & Tên bước | Mức độ (PDF) | Tactic (MITRE ATT&CK) | Technique ID & Tên | Hành động của Red Team (03 - Nguyễn Đức Mạnh) | Telemetry / Nguồn log cần có trên Windows (02 - Cường) |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **TS-01** | `#174 PowerShell Abuse (Encoded)` | High | Execution (`TA0002`) | `T1059.001` PowerShell | Chạy `powershell.exe -nop -w hidden -EncodedCommand <base64>` | **Sysmon EID 1** (Process Create) + **PowerShell EID 4104** (Script Block) |
| **TS-02** | `#216 Sliver C2 (HTTPS Beacon)` | Critical | Command & Control (`TA0011`) | `T1071.001` Web Protocols & `T1573.002` Encrypted Channel | Chạy `sliver-implant.exe` kết nối HTTPS Beacon về Kali | **Sysmon EID 1** + **Sysmon EID 3** (Network Connection tới IP Kali) |
| **TS-03** | `#215 Cobalt Strike Beacon` *(Sim)* | Critical | Command & Control (`TA0011`) / Defense Evasion (`TA0005`) | `T1090.001` Internal Proxy / `T1071.001` | Chạy script PowerShell tạo Named Pipe `\\.\pipe\msagent_demo` + HTTP beacon loop | **Sysmon EID 17 & 18** (Pipe Created / Connected) + **Sysmon EID 3** |
| **TS-04** | `System Info Discovery via C2` | Medium | Discovery (`TA0007`) | `T1082` System Information Discovery | Từ phiên Sliver C2 gõ `whoami /all`, `systeminfo`, `ipconfig`, `net user` | **Sysmon EID 1** (Parent process là `sliver-implant.exe` / hidden PS gọi `whoami.exe`, `systeminfo.exe`) |
| **TS-05** | `#179 / #187 Scheduled Task Persistence` | High | Persistence (`TA0003`) | `T1053.005` Scheduled Task | Chạy `schtasks /create /tn "WindowsUpdater" /tr "..." /sc onlogon` | **Sysmon EID 1** (`schtasks.exe`) + **Windows Security EID 4698** (Task Created) |

---

## Quy ước phối hợp khi chạy Test
1. Đồng bộ đồng hồ giữa Wazuh Server (Luân), Windows Victim (Cường) và Kali (Mạnh) theo múi giờ **`UTC+7`**.
2. Mỗi bước `TS-01 .. TS-05` chạy cách nhau **tối thiểu 2 phút** để log tách bạch rõ ràng trên SIEM.
3. Mạnh (`03`) ghi ngay `Start Time` / `End Time` vào file timeline; Luân (`01`) dựa vào khung giờ đó để soi log trên Wazuh Discover.
