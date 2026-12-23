# Sổ tay Điều tra SOC & Phân tích TP / FP / BP (Person 01 — Đinh Tiến Luân)

Tham chiếu từ `SOC Investigation Playbook` cho chuỗi 5 bước Phương án B trên Windows.

| Test ID | PDF # | L1 / L2 Checks đã thực hiện trên SIEM | Log thô tìm thấy (Vòng 1) | Rule ID mới viết (Vòng 2) | Kết quả Test False Positive (FP) | Phân loại & Hành động Containment / SOAR |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- |
| **TS-01** | `#174` | Check `-EncodedCommand`, decode Base64, Event 4104 | `[ ]` | `100101` | Test script PS admin bình thường (`Get-Date`) | `TP / BP / FP` — Disable PSv2, bật CLM + AMSI |
| **TS-02** | `#216` | Check outbound HTTPS cadence, tiến trình lạ trong `Users\` | `[ ]` | `100102` | Test trình duyệt truy cập HTTPS | `TP / BP / FP` — SOAR chặn IP Kali + isolate host |
| **TS-03** | `#215-sim` | Check Sysmon EID 17/18 pipe `msagent_*`, beacon | `[ ]` | `100103` | Kiểm tra pipe hợp lệ Windows | `TP / BP / FP` — Isolate host, memory dump |
| **TS-04** | Discovery | Check parent process (`sliver`/`powershell`) → `whoami`/`net` | `[ ]` | `100104` | Test `whoami` chạy trực tiếp từ CMD | `TP / BP / FP` — Kill process cây tiến trình |
| **TS-05** | `#179/#187` | Check `schtasks /create`, Security EID 4698, path payload | `[ ]` | `100105` | Kiểm tra Scheduled Task hợp lệ của Windows | `TP / BP / FP` — SOAR chặn IP + xóa Scheduled Task |
