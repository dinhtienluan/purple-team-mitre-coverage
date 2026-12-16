# Đề Cương Báo Cáo Đồ Án (Purple Teaming & Coverage Matrix)

## Chương 1: Giới thiệu & Mục tiêu
* Bài toán thực tế của SOC: chạy tool phát hiện mà không đo lường được mình đang "mù" ở đâu.
* Giới thiệu phương pháp **Purple Teaming** và khung **MITRE ATT&CK**.
* Phạm vi 7 kịch bản kiểm thử (`TS-01 .. TS-07`) trích từ *SOC Investigation Playbook*.

## Chương 2: Kiến trúc Lab & Telemetry (Người 01 phụ trách viết)
* Sơ đồ mạng Lab (Attacker Kali, Victim Windows, Victim Docker Web/Mail, SOC Wazuh + Suricata).
* Cấu hình thu thập log (Sysmon Event 1, 3, 17/18, 22; PowerShell 4104; Nginx/Apache log; Suricata `eve.json`).

## Chương 3: Ánh xạ Kịch bản & Thiết kế Thực nghiệm (Người 05 + 02 + 03)
* Bảng ánh xạ `TEST_MATRIX.md` sang MITRE ATT&CK Tactics & Techniques.
* Quy trình thực thi 2 vòng (Baseline vs Re-test) và thang chấm điểm `0–3`.
* Chi tiết từng kịch bản tấn công (cách Red Team thực hiện + timestamp).

## Chương 4: Đánh giá Baseline (Vòng 1) & Detection Engineering (Người 04 + 05)
* Kết quả Vòng 1 (`round1-baseline.csv`) và Heatmap Vòng 1.
* Phân tích các **Detection Gaps** (vì sao Wazuh/Suricata mặc định bỏ lọt).
* Chi tiết Custom Rules đã viết (`local_rules.xml`, `custom_c2.rules`) + kết quả kiểm thử **TP / FP / BP** và **L1/L2 Checks**.

## Chương 5: Kết quả Re-test (Vòng 2) & So sánh Ma trận Độ phủ (Người 05 + 04)
* Bảng & biểu đồ so sánh **Before vs After** (tỷ lệ % có Telemetry, tỷ lệ % có High-Fidelity Alert).
* Đặt cạnh 2 ảnh Heatmap từ MITRE ATT&CK Navigator để thấy sự chuyển màu từ Đỏ/Vàng sang Xanh.
* Bằng chứng Alert thực tế chụp từ Wazuh Dashboard.

## Chương 6: Kết luận, Hạn chế & Hướng phát triển
* Đánh giá ưu/nhược điểm của lab (VD: chưa test các kỹ thuật evasion nâng cao như obfuscation sâu hoặc domain fronting qua CDN thật).
* Đề xuất cải tiến (tự động hóa bằng Atomic Red Team / Caldera, tích hợp Sigma rules, SOAR tự động cô lập).
