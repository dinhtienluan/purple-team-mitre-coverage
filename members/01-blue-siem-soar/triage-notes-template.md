# Sổ tay Điều tra SOC & Phân tích TP / FP / BP (Person 01 — Đinh Tiến Luân)

Tham chiếu trực tiếp từ `SOC Investigation Playbook` cho 7 bài kiểm thử.

| Test ID | PDF # | L1 / L2 Checks đã thực hiện trên SIEM | Log thô tìm thấy (Vòng 1) | Rule ID mới viết (Vòng 2) | Kết quả Test False Positive (FP) | Phân loại & Hành động Containment / SOAR |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- |
| **TS-01** | `#1` | Check sender, landing URL, clicker IP | `[ ]` | `Rule ID` | Test truy cập web hợp lệ | `TP / BP / FP` — Block sender/URL, reset pass |
| **TS-02** | `#174` | Check `-EncodedCommand`, decode Base64, Event 4104 | `[ ]` | `100101` | Test script PS admin bình thường | `TP / BP / FP` — Disable PSv2, bật CLM + AMSI |
| **TS-03** | `#216` | Check outbound HTTPS cadence, JA3, process tree | `[ ]` | `Rule ID` | Test trình duyệt truy cập HTTPS | `TP / BP / FP` — Isolate host, block C2 IP |
| **TS-04** | `#215-sim` | Check Sysmon EID 17/18 pipe `msagent_*`, beacon | `[ ]` | `100102` | Kiểm tra pipe hợp lệ Windows | `TP / BP / FP` — Isolate host, memory dump |
| **TS-05** | `#217` | Check file `.php` mới, `www-data` → `bash/whoami` | `[ ]` | `100103` | Test request GET trang chủ/upload PNG | `TP / BP / FP` — SOAR `firewall-drop` + xóa shell |
| **TS-06** | `#218` | Check DNS TXT/NULL spike, subdomain dài ngẫu nhiên | `[ ]` | `2000010` | Test query DNS bình thường | `TP / BP / FP` — Chặn domain, ép internal DNS |
| **TS-07** | `#220` | Check outbound encrypted port lạ (`8443`/`4444`) | `[ ]` | `2000020` | Test HTTPS port 443 chuẩn | `TP / BP / FP` — SOAR block port/IP, kill process |
