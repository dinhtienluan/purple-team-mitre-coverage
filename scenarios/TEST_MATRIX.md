# Bảng Ánh Xạ Kịch Bản Kiểm Thử Sang MITRE ATT&CK (Test Matrix)

Bảng dùng chung cho toàn bộ 5 thành viên. Nguồn kịch bản tham chiếu từ tài liệu `SOC Investigation Playbook`.

| Test ID | PDF # & Tên kịch bản | Mức độ (PDF) | Red Owner | Tactic (MITRE ATT&CK) | Technique ID & Tên | Công cụ / Lệnh mô phỏng | Telemetry / Nguồn log kỳ vọng |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **TS-01** | `#1 Credential Phishing` | High | 02 - Nguyễn Đức Mạnh | Initial Access (`TA0001`) | `T1566.002` Spearphishing Link | GoPhish → MailHog + Fake Login Page | MailHog SMTP log, GoPhish/Web landing access log, Browser/DNS logs |
| **TS-02** | `#174 PowerShell Abuse (Encoded)` | High | 02 - Nguyễn Đức Mạnh | Execution (`TA0002`) | `T1059.001` PowerShell | `powershell.exe -nop -w hidden -EncodedCommand ...` | Sysmon Event 1 (Process Create), Windows PowerShell Event **4104** |
| **TS-03** | `#216 Sliver C2` | Critical | 02 - Nguyễn Đức Mạnh | Command & Control (`TA0011`) | `T1071.001` Web Protocols & `T1573.002` Encrypted Channel | Sliver HTTPS Beacon (`sliver-implant.exe`) | Sysmon Event 3 (Network), Suricata/Zeek TLS/JA3 & periodic beacon flow |
| **TS-04** | `#215 Cobalt Strike Beacon` *(Sim)* | Critical | 02 - Nguyễn Đức Mạnh | Command & Control (`TA0011`) / Defense Evasion (`TA0005`) | `T1090.001` Internal Proxy / `T1071.001` Web Protocols | Atomic Red Team / PS tạo Named Pipe `\\.\pipe\msagent_*` + HTTP beacon loop | Sysmon Event **17 & 18** (Pipe Created/Connected), Sysmon Event 3 |
| **TS-05** | `#217 Web Shell C2` | Critical | 03 - Vũ Nhật Cường | Persistence (`TA0003`) & Execution (`TA0002`) | `T1505.003` Web Shell & `T1059.004` Unix Shell | Upload PHP Web Shell lên DVWA/Apache, RCE via HTTP POST | Apache/Nginx Access Log, Wazuh FIM (`.php` mới), Linux Auditd/Sysmon (`www-data` → `sh`/`bash`) |
| **TS-06** | `#218 DNS Tunnelling C2` | High | 03 - Vũ Nhật Cường | Command & Control (`TA0011`) | `T1071.004` DNS | `dnscat2` (Kali ↔ Victim qua UDP/53) | Suricata DNS log (`eve.json`), Sysmon Event **22** (DNS Query) |
| **TS-07** | `#220 Encrypted Outbound Tunnel` | High | 03 - Vũ Nhật Cường | Command & Control (`TA0011`) | `T1572` Protocol Tunneling | `chisel` / `socat` TLS tunnel qua port lạ (`8443` / `4444`) | Suricata TLS/flow logs, Sysmon Event 3 (outbound non-standard port) |

---

## Quy ước phối hợp khi chạy Test
1. Trước mỗi buổi chạy (Vòng 1 & Vòng 2), đồng bộ đồng hồ giữa Kali, Victim và Wazuh Server (`NTP` / `timedatectl`, múi giờ `UTC+7`).
2. Mỗi `TS-0x` chạy cách nhau **tối thiểu 2–3 phút** để tránh log chồng chéo.
3. Red Team điền ngay `Start Time` / `End Time` vào file timeline; Blue Team (Person 01 - Đinh Tiến Luân) dựa vào khung giờ đó để truy vết.
