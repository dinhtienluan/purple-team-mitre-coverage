# Đề Cương Báo Cáo Đồ Án — Phương Án B (Purple Teaming & Coverage Matrix)

## Chương 1: Giới thiệu & Mục tiêu (Person 05 — Vũ Hoàng Anh)
* Bài toán thực tế của SOC: chạy công cụ giám sát mà không đo lường được mình đang "mù" ở đâu.
* Giới thiệu phương pháp **Purple Teaming** và khung **MITRE ATT&CK**.
* Phạm vi kịch bản 5 bước trên Windows Endpoint (`TS-01 .. TS-05`) tham chiếu *SOC Investigation Playbook*.

## Chương 2: Kiến trúc Lab 3 Máy & Telemetry Windows (Person 01 Luân + 02 Mạnh)
* Sơ đồ mạng Lab 3 máy (Wazuh SIEM Ubuntu VM, Windows 10/11 Victim, Kali Linux Attacker).
* Cấu hình thu thập log endpoint (Sysmon Event `1, 3, 17, 18`; PowerShell `4104`; Windows Security `4698`).

## Chương 3: Ánh xạ Kịch bản & Thực thi Red Team (Person 04 Phượng + 03 Cường)
* Bảng ánh xạ `TEST_MATRIX.md` sang 4 Tactics MITRE ATT&CK (*Execution, Command & Control, Discovery, Persistence*).
* Quy trình thực thi 2 vòng (Baseline vs Re-test) và thang chấm điểm `0–3`.
* Chi tiết diễn biến 5 bước tấn công + timestamp thực thi của Red Team.

## Chương 4: Đánh giá Baseline, Detection Engineering & SOAR (Person 01 Luân + 04 Phượng)
* Kết quả Vòng 1 (`round1-baseline.csv`) và phân tích các **Detection Gaps**.
* Chi tiết 5 Custom Rules trong `local_rules.xml` + kết quả kiểm thử `wazuh-logtest` và **False Positive (FP = 0)**.
* Quy trình điều tra **L1/L2 Checks, TP/FP/BP & Containment** theo *SOC Investigation Playbook*.
* Triển khai **SOAR (Wazuh Active Response trên Windows)** tự động chặn IP máy Kali khi nổ Alert C2/Persistence.

## Chương 5: Kết quả Re-test (Vòng 2) & So sánh Ma trận Độ phủ (Person 05 Hoàng Anh + 01 Luân)
* Bảng & biểu đồ so sánh **Before vs After** (tỷ lệ % có Telemetry, tỷ lệ % có High-Fidelity Alert).
* Đặt cạnh 2 ảnh Heatmap từ MITRE ATT&CK Navigator để thấy sự chuyển màu từ Đỏ/Vàng sang Xanh.
* Bằng chứng Alert & SOAR thực tế chụp từ Wazuh Dashboard và Windows Firewall.

## Chương 6: Kết luận, Hạn chế & Hướng phát triển (Cả nhóm)
* Đánh giá ưu/nhược điểm của lab (VD: mở rộng thêm Network IDS Suricata hoặc đa máy trạm Active Directory).
* Đề xuất cải tiến (tích hợp Sigma rules, Shuffle SOAR, Atomic Red Team tự động hóa định kỳ).
