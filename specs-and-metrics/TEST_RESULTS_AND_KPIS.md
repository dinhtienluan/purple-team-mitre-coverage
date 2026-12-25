# Tổng Hợp Thông Số Kết Quả Kiểm Thử & KPIs (Vòng 1 vs Vòng 2)

- **Ngày xác nhận Vòng 2:** `2026-12-24` (UTC+7)
- **Agent kiểm thử:** `Windows-Victim-Cuong-02` (ID `001`, IP `10.115.187.4`)
- **Phiên bản SIEM:** Wazuh `4.14.12`

---

## 1. Thang Điểm Đánh Giá (0–3 Coverage Rubric)

| Điểm | Mức độ | Ý nghĩa |
| :---: | :--- | :--- |
| **0** | Blind Spot | Không có log thô, không có cảnh báo. |
| **1** | Logged Only | Có log thô trong `archives.json` nhưng Wazuh **không** tạo cảnh báo trên Dashboard. |
| **2** | Generic / Low-Fidelity | Có cảnh báo mặc định nhưng mức thấp (`Level 3–4`) hoặc chung chung, dễ lẫn thao tác thường. |
| **3** | High-Fidelity Alert | Cảnh báo mức cao (`Level >= 10`), gắn đúng MITRE ATT&CK, đã kiểm chứng `FP = 0`. |

---

## 2. Bảng Thông Số Chi Tiết Từng Kịch Bản (`TS-01` → `TS-05`)

| Test ID | MITRE Tactic | Technique ID | Log thô V1 (`archives.json`) | Vòng 1 (Rule mặc định) | Điểm V1 | Vòng 2 (Custom Rules) | Thời gian nổ thật (24/12/2026) | Điểm V2 | Mức tăng |
| :---: | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| **TS-01** | Execution | `T1059.001` | `8` events | Rule `92057` (Lv 12) | **3** | Rule **`100101`** (Lv 12) | `17:18:13` | **3** | Duy trì |
| **TS-02** | Command & Control | `T1071.001`, `T1573.002` | `458` events | *Không có alert* (Logged only) | **1** | Rule **`100102`** (Lv 12) | `17:19:33` | **3** | **+2** |
| **TS-03** | Command & Control | `T1090.001`, `T1071.001` | `2` events | *Không có alert* (Logged only) | **1** | Rule **`100103`** (Sysmon Lv 12) + **`100106`** (PS 4104 Lv 12) | `17:34:19` | **3** | **+2** (2 lớp) |
| **TS-04** | Discovery | `T1082` | `32` events | Rule `92031` (Lv 3 — chung chung) | **2** | Rule **`100104`** (Lv 10) | `17:20:43` | **3** | **+1** |
| **TS-05** | Persistence | `T1053.005` | `9` events | Rule `60228` (Lv 4 — chung chung) | **2** | Rule **`100105`** (Lv 12) | `16:49:38` | **3** | **+1** |

---

## 3. Thông Số KPI Tổng Hợp (Before vs After)

| Chỉ số KPI | Vòng 1 (Baseline) | Vòng 2 (Sau Custom Rules) | Chênh lệch |
| :--- | :---: | :---: | :---: |
| **Độ phủ Telemetry (Raw Logs)** | `100%` (5/5) | `100%` (5/5) | `0%` |
| **Tổng điểm Coverage (thang 15)** | **`9 / 15`** | **`15 / 15`** | **`+6` (+66.7%)** |
| **Điểm trung bình (thang 3.0)** | **`1.8 / 3.0`** | **`3.0 / 3.0`** | **`+1.2`** |
| **Tỷ lệ có Alert bất kỳ (Điểm ≥ 2)** | **`60%`** (3/5) | **`100%`** (5/5) | **`+40%`** |
| **Tỷ lệ High-Fidelity Alert (Điểm = 3)** | **`20%`** (1/5) | **`100%`** (5/5) | **`+80%`** |
| **Số Custom Rules hoạt động** | `0` | **`6`** (`100101`–`100106`) | **`+6`** |
| **False Positive Rate (FP)** | — | **`0%` (`FP = 0`)** | Đạt chuẩn |

---

## 4. Thông Số Kiểm Thử False Positive (Ngày 24/12/2026)

| Thời gian | Thao tác quản trị sạch trên `Windows-Victim-Cuong-02` | Rule kiểm tra | Kết quả Alert |
| :---: | :--- | :--- | :---: |
| `16:14` | PowerShell: `Get-Date`, `Get-Service \| Select-Object -First 5` | `100101` (Encoded/Hidden PS) | **0 cảnh báo (FP = 0)** |
| `16:15` | CMD bình thường: `whoami`, `ipconfig` | `100104` (C2 Discovery) | **0 cảnh báo (FP = 0)** |
| `16:34` | Kiểm tra chi tiết log `100102` | `100102` (Outbound C2) | **100% True Positive** (`sliver-implant (3).exe` → `10.115.187.33:8443`) |
