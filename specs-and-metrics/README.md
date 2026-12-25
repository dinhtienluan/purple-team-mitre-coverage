# Thư Mục Tổng Hợp Thông Số & Số Liệu Thực Nghiệm (`specs-and-metrics`)

Thư mục này gom toàn bộ **thông số cấu hình hạ tầng, mạng, telemetry, mã rule, số liệu đo đạc Vòng 1 / Vòng 2, KPI và file MITRE Navigator** vào một chỗ duy nhất để cả nhóm tra cứu nhanh khi viết Báo cáo & làm Slide.

## Danh sách file trong thư mục

| File / Thư mục | Nội dung |
| :--- | :--- |
| `LAB_AND_NETWORK_SPECS.md` | Thông số hạ tầng 3 máy ảo, mạng ZeroTier, IP, Port, phiên bản Wazuh/Agent, và các Event ID telemetry Windows. |
| `TEST_RESULTS_AND_KPIS.md` | Toàn bộ số liệu Vòng 1 vs Vòng 2, số lượng log thô `archives.json`, Rule ID, mốc thời gian nổ thật (24/12/2026), kết quả test `FP = 0` và bảng KPI tổng hợp. |
| `BEFORE_AFTER_EVIDENCE.md` | Bằng chứng đối chiếu trực tiếp Trước (Before — log thô Vòng 1 & Gaps) vs Sau (After — 6 Custom Rules & kiểm thử `FP = 0`). |
| `round1-baseline.csv` | Dữ liệu chấm điểm Vòng 1 (Baseline — Wazuh mặc định). |
| `round2-improved.csv` | Dữ liệu chấm điểm Vòng 2 (Sau khi nạp 6 Custom Rules). |
| `local_rules.xml` | 6 Custom Wazuh Rules (`100101`–`100106`) đã triển khai và kiểm chứng chạy thật. |
| `round1-baseline-layer.json` | File JSON nhập vào MITRE ATT&CK Navigator để xuất Heatmap Vòng 1. |
| `round2-improved-layer.json` | File JSON nhập vào MITRE ATT&CK Navigator để xuất Heatmap Vòng 2. |
| `evidence/` | 4 ảnh chụp màn hình Alert Vòng 2 thật từ Wazuh Dashboard (`100101`–`100106`). |
