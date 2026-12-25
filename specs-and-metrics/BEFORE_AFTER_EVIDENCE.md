# Bằng Chứng Thực Nghiệm Trước & Sau Khi Dùng Custom Rules (`Before vs After Evidence`)

Tài liệu này tổng hợp toàn bộ **bằng chứng log thô (Vòng 1 — Before)**, **bằng chứng kiểm thử False Positive (`FP = 0`)**, và **bằng chứng Alert thật trên Wazuh Dashboard (Vòng 2 — After)** cho cả 5 kịch bản `TS-01` → `TS-05` trên agent `Windows-Victim-Cuong-02` (`10.115.187.4`).

---

## 1. BEFORE — Trước Khi Có Custom Rules (Vòng 1 Baseline, ngày 23/12/2026)

### 1.1 Bằng chứng log thô đã về đủ SIEM (`/var/ossec/logs/archives/archives.json`)
Kết quả đếm log thô trên container `single-node-wazuh.manager-1` (bản lưu tại `/tmp/r1_archives.json`):
```text
=== TS-01 (Encoded PowerShell) ===        8 events
=== TS-02 (Sliver C2 / 10.115.187.33) === 458 events
=== TS-03 (Named Pipe msagent) ===        2 events
=== TS-04 (Discovery whoami/systeminfo) = 32 events
=== TS-05 (Scheduled Task / EID 4698) === 9 events
```

### 1.2 Trích dẫn log thô chứng minh lỗ hổng (Gap) ở Vòng 1
- **TS-02 (Score 1/3 — Logged Only, KHÔNG có Alert C2 mặc định):**
  - Timestamp: `2026-12-23T13:03:25.892+0000` | Channel: `Microsoft-Windows-Sysmon/Operational` | **Event ID `3`** (`Network connection detected`) | Kết nối tới `10.115.187.33` → có trong `archives.json` nhưng **Wazuh Dashboard mặc định không nổ cảnh báo C2**.
- **TS-03 (Score 1/3 — Logged Only, KHÔNG có Alert mặc định):**
  - Timestamp: `2026-12-23T13:54:11.593+0000` | Channel: `Microsoft-Windows-PowerShell/Operational` | **Event ID `4104`** | ScriptBlock:
    `$pipe = New-Object System.IO.Pipes.NamedPipeServerStream("msagent_demo", [System.IO.Pipes.PipeDirection]::InOut); Start-Sleep -Seconds 3; $pipe.Dispose()`
  - Có đầy đủ trong `archives.json` nhưng **Wazuh mặc định bỏ sót hoàn toàn (0 alert)**.
- **TS-04 (Score 2/3 — Cảnh báo chung chung mức thấp):**
  - Timestamp: `2026-12-23T13:56:34.992+0000` | Sysmon **Event ID `1`** (`C:\Windows\System32\whoami.exe`) → chỉ nổ Rule mặc định **`92031`** (*Level 3 — Discovery activity executed*), không phân biệt được do người dùng chạy hay do C2 implant gọi.
- **TS-05 (Score 2/3 — Cảnh báo chung chung mức thấp):**
  - Timestamp: `2026-12-23T11:52:30.033+0000` | Security **Event ID `4698`** → chỉ nổ Rule mặc định **`60228`** (*Level 4 — A scheduled task was created*, `T1053`), chưa gắn sub-technique `T1053.005`.
- **TS-01 (Score 3/3 — Mặc định đã bắt tốt):**
  - Nổ Rule mặc định **`92057`** (*Level 12*, `T1059.001`).

> **Tổng kết BEFORE (Vòng 1):** Điểm trung bình **`1.8 / 3.0`** (`9/15`) — High-Fidelity Alert chỉ đạt **`20%`** (1/5).

---

## 2. KIỂM THỬ KHÔNG BÁO GIẢ — False Positive Validation (`FP = 0`, ngày 24/12/2026)

Sau khi nạp 6 Custom Rules (`100101`–`100106`) trong `local_rules.xml`, Vũ Nhật Cường (`02`) chạy các thao tác quản trị bình thường trên `Windows-Victim-Cuong-02`:
- **`16:14`** — PowerShell sạch: `Get-Date`, `Get-Service | Select-Object -First 5` (ảnh: `evidence/fp_test_powershell_benign.jpg`) → **0 cảnh báo trên Rule `100101` (`FP = 0`)**.
- **`16:15`** — CMD bình thường: `whoami`, `ipconfig` (ảnh: `evidence/fp_test_cmd_benign.png`) → **0 cảnh báo trên Rule `100104` (`FP = 0`)**.
- **`16:34:35`** — Kiểm tra chi tiết JSON của Rule **`100102`**:
  - `data.win.eventdata.image`: `C:\Users\sec560\Downloads\sliver-implant (3).exe` (`PID: 4396`)
  - `data.win.eventdata.sourceIp`: `10.115.187.4:9413` → `destinationIp`: `10.115.187.33:8443` (`tcp`)
  - `rule.id`: **`100102`** | `rule.level`: **`12`** | `rule.mitre.id`: `T1071.001`, `T1573.002` | `rule.firedtimes`: `272` → **100% True Positive**.

---

## 3. AFTER — Sau Khi Dùng 6 Custom Rules (Vòng 2 Re-Test, ngày 24/12/2026)

Toàn bộ **5/5 kịch bản** và **6/6 Custom Rules (`100101`–`100106`)** nổ cảnh báo trực tiếp trên Wazuh Threat Hunting Dashboard:

| Kịch bản | Trước (Before — Vòng 1) | Sau (After — Vòng 2) | Thời gian nổ (24/12/2026) | File ảnh bằng chứng |
| :---: | :--- | :--- | :---: | :--- |
| **TS-01** | Rule `92057` (Lv 12) — Score **3** | Rule **`100101`** (Lv 12): *PurpleTeam [TS-01]: Suspicious Encoded or Hidden PowerShell Execution* — Score **3** | `17:18:13` | `evidence/ts01_ts02_100101_100102.png` |
| **TS-02** | **0 Alert** (Logged only) — Score **1** | Rule **`100102`** (Lv 12): *PurpleTeam [TS-02]: Outbound C2 Connection from User-Writable Binary (Sliver/RAT)* — Score **3** | `17:19:33` | `evidence/ts01_ts02_100101_100102.png` |
| **TS-03** | **0 Alert** (Logged only) — Score **1** | **2 lớp (Defense-in-Depth):** Rule **`100103`** (Sysmon, Lv 12) + Rule **`100106`** (PS 4104, Lv 12) — Score **3** | `17:34:19` | `evidence/ts03_100103_100106.png` |
| **TS-04** | Rule `92031` (Lv 3 generic) — Score **2** | Rule **`100104`** (Lv 10): *PurpleTeam [TS-04]: System Discovery Command Spawned by C2 Implant* — Score **3** | `17:20:43` | `evidence/ts04_100104.png` |
| **TS-05** | Rule `60228` (Lv 4 generic) — Score **2** | Rule **`100105`** (Lv 12): *PurpleTeam [TS-05]: Suspicious Scheduled Task Creation via schtasks.exe* — Score **3** | `16:49:38` | `evidence/ts05_100105.png` |

> **Tổng kết AFTER (Vòng 2):** Điểm trung bình **`3.0 / 3.0`** (`15/15`, tăng `+66.7%`) — High-Fidelity Alert tăng từ **`20% → 100%`** — **`FP = 0%`**.
