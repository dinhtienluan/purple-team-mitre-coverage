# Đề Cương Báo Cáo Đồ Án (Purple Teaming & Coverage Matrix)

## Chương 1: Giới thiệu & Mục tiêu (Person 05 - Vũ Hoàng Anh)
* Bài toán thực tế của SOC: chạy tool phát hiện mà không đo lường được mình đang "mù" ở đâu.
* Giới thiệu phương pháp **Purple Teaming** và khung **MITRE ATT&CK**.
* Phạm vi 7 kịch bản kiểm thử (`TS-01 .. TS-07`) trích từ *SOC Investigation Playbook*.

## Chương 2: Kiến trúc Lab & Telemetry (Person 01 Luân + 02 Mạnh + 03 Cường)
* Sơ đồ mạng Lab (Wazuh SIEM, Windows Victim, Linux Docker DVWA/MailHog + Suricata, Kali Attacker).
* Cấu hình thu thập log (Sysmon Event 1, 3, 17/18, 22; PowerShell 4104; DVWA/Web log; Suricata `eve.json`).

## Chương 3: Ánh xạ Kịch bản & Thực thi Red Team (Person 04 Phượng + 02 Mạnh + 03 Cường)
* Bảng ánh xạ `TEST_MATRIX.md` sang MITRE ATT&CK Tactics & Techniques.
* Quy trình thực thi 2 vòng (Baseline vs Re-test) và thang chấm điểm `0–3`.
* Chi tiết từng kịch bản tấn công (cách Red Team thực hiện + timestamp).

## Chương 4: Đánh giá Baseline, Detection Engineering & SOAR (Person 01 Luân + 04 Phượng)
* Kết quả Vòng 1 (`round1-baseline.csv`) và phân tích các **Detection Gaps**.
* Chi tiết Custom Rules đã viết (`local_rules.xml`, `custom_c2.rules`) + kiểm thử **TP / FP / BP** và **L1/L2 Checks**.
* Triển khai **SOAR (Wazuh Active Response `firewall-drop`)** tự động cô lập/chặn IP tấn công.

## Chương 5: Kết quả Re-test (Vòng 2) & So sánh Ma trận Độ phủ (Person 05 Hoàng Anh + 01 Luân)
* Bảng & biểu đồ so sánh **Before vs After** (tỷ lệ % có Telemetry, tỷ lệ % có High-Fidelity Alert).
* Đặt cạnh 2 ảnh Heatmap từ MITRE ATT&CK Navigator để thấy sự chuyển màu từ Đỏ/Vàng sang Xanh.
* Bằng chứng Alert & SOAR thực tế chụp từ Wazuh Dashboard.

## Chương 6: Kết luận, Hạn chế & Hướng phát triển (Cả nhóm)
* Đánh giá ưu/nhược điểm của lab (VD: chưa test obfuscation nâng cao hoặc domain fronting qua CDN thật).
* Đề xuất cải tiến (tích hợp Sigma rules, Shuffle SOAR, Atomic Red Team tự động hóa định kỳ).
