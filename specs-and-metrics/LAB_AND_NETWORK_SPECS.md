# Thông Số Hạ Tầng Lab, Mạng & Telemetry

## 1. Thông Số Mạng ZeroTier (Private Mesh LAN)

| Thông số | Giá trị |
| :--- | :--- |
| **ZeroTier Network ID** | `a581878f7d748cdb` |
| **Tên mạng** | `luancuonggay` (Private) |
| **Dải mạng (Subnet)** | `10.115.187.0/24` |
| **Múi giờ đồng bộ (Timezone)** | `Asia/Ho_Chi_Minh` (`UTC+7`) |

---

## 2. Thông Số 3 Máy Ảo (Virtual Machines)

| Máy ảo | Vai trò & Phụ trách | Hệ điều hành / Phần mềm chính | IP ZeroTier | Cổng dịch vụ (Ports) |
| :--- | :--- | :--- | :--- | :--- |
| **Wazuh SIEM Server** | Blue Team & SIEM (`01` — Đinh Tiến Luân) | Ubuntu Desktop (VirtualBox, `7.2 GiB` RAM, `80 GB` disk), Docker Compose, **Wazuh `v4.14.12`** (`manager`, `indexer`, `dashboard`) | `10.115.187.30` | `1514/TCP` (Agent events), `1515/TCP` (Enrollment), `9200/TCP` (Indexer), `443/TCP` (Dashboard, NAT forward → `localhost:8443`) |
| **Windows Victim** | Victim & Telemetry (`02` — Vũ Nhật Cường) | Windows 10 Enterprise (`Sec560Student.hiboxy.com`, user `SEC560STUDENT\sec560`), **Wazuh Agent `v4.14.12`** (Agent ID `001`, tên `Windows-Victim-Cuong-02`) | `10.115.187.4` | Outbound → `10.115.187.30:1514`, Outbound C2 → `10.115.187.33:8443` |
| **Kali Linux Attacker** | Red Team (`03` — Nguyễn Đức Mạnh) | Kali Linux (`atk`), **Sliver C2 Framework**, Python3 HTTP Server | `10.115.187.33` | `8443/TCP` (Sliver HTTPS C2 Listener), `8088/TCP` (HTTP Payload Hosting) |

---

## 3. Thông Số Nguồn Log Telemetry Trên Windows Victim

Thu thập qua Wazuh Agent (`eventchannel`) và lưu log thô bằng `<logall_json>yes</logall_json>` trong Vòng 1 tại `/var/ossec/logs/archives/archives.json`:

| Kênh Log Windows (`Channel`) | Event ID | Hành vi ghi nhận | Ánh xạ kịch bản |
| :--- | :---: | :--- | :--- |
| `Microsoft-Windows-Sysmon/Operational` | **`1`** | Process Creation (Image, CommandLine, ParentImage, Hashes) | `TS-01`, `TS-02`, `TS-04`, `TS-05` |
| `Microsoft-Windows-Sysmon/Operational` | **`3`** | Network Connection (Source/Destination IP, Port, Initiated, Image) | `TS-02` |
| `Microsoft-Windows-Sysmon/Operational` | **`17`, `18`** | PipeEvent — Named Pipe Created / Connected (`PipeName`) | `TS-03` |
| `Microsoft-Windows-PowerShell/Operational` | **`4104`** | Script Block Logging (nội dung lệnh PowerShell giải mã trong RAM) | `TS-01`, `TS-03` |
| `Security` | **`4698`, `4699`** | Audit Other Object Access — Scheduled Task Created / Deleted | `TS-05` |
