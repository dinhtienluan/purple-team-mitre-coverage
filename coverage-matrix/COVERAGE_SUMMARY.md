# Tổng Kết Detection Coverage Matrix — Vòng 1 vs Vòng 2

Tài liệu đối chiếu nhanh giữa kết quả thực nghiệm **Wazuh SIEM (`Windows-Victim-Cuong-02`)** và **MITRE ATT&CK Detection Coverage Matrix** (dùng để Luân & Hoàng Anh đối soát trước khi đưa vào Báo cáo & Slide).

---

## 1. Bảng So Sánh Chi Tiết (Before vs After)

| Kịch bản | MITRE Tactic | Technique ID | Vòng 1 (Baseline) | Điểm V1 | Vòng 2 (Sau Custom Rules) | Thời gian xác nhận (24/12/2026) | Điểm V2 | Cải thiện |
| :---: | :--- | :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **TS-01** | Execution | `T1059.001` | Rule `92057` (Lv 12) | **3** | Rule **`100101`** (Lv 12) | `17:18:13` | **3** | Duy trì (chuẩn hóa tag) |
| **TS-02** | Command & Control | `T1071.001`, `T1573.002` | Logged only (Sysmon EID 3) | **1** | Rule **`100102`** (Lv 12) | `17:19:33` | **3** | **+2** (Đóng Gap) |
| **TS-03** | Command & Control | `T1090.001`, `T1071.001` | Logged only (Sysmon + PS 4104) | **1** | Rule **`100103`** (Sysmon Lv 12) **+** **`100106`** (PS 4104 Lv 12) | `17:34:19` | **3** | **+2** (Defense-in-Depth) |
| **TS-04** | Discovery | `T1082` | Rule `92031` (Lv 3 — chung chung) | **2** | Rule **`100104`** (Lv 10 — bắt đúng Parent C2) | `17:20:43` | **3** | **+1** (Tăng Fidelity) |
| **TS-05** | Persistence | `T1053.005` | Rule `60228` (Lv 4 — chung chung) | **2** | Rule **`100105`** (Lv 12) | `16:49:38` | **3** | **+1** (Tăng Fidelity) |

---

## 2. Chỉ Số Tổng Quan (KPIs cho Slide)

| Chỉ số | Vòng 1 (Baseline) | Vòng 2 (Sau Custom Rules) | Mức tăng |
| :--- | :---: | :---: | :---: |
| **Tổng điểm Coverage (thang 15)** | **9 / 15** | **15 / 15** | **+6 điểm (+66.7%)** |
| **Điểm trung bình (thang 3.0)** | **1.8 / 3.0** | **3.0 / 3.0** | **+1.2 điểm** |
| **Tỷ lệ có cảnh báo bất kỳ (Điểm ≥ 2)** | **60%** (3/5) | **100%** (5/5) | **+40%** |
| **Tỷ lệ High-Fidelity Alert (Điểm = 3)** | **20%** (1/5) | **100%** (5/5) | **+80%** |
| **False Positive Rate (Kiểm thử hành vi sạch)** | — | **0%** (FP = 0) | Sạch hoàn toàn |

---

## 3. Hướng Dẫn Xuất 2 Ảnh Heatmap Trên MITRE ATT&CK Navigator (10 giây)

Hoàng Anh (`05`) chỉ cần làm đúng 3 bước sau:
1. Mở trình duyệt vào: **https://mitre-attack.github.io/attack-navigator/**
2. Chọn **Open Existing Layer** → **Upload from local** → chọn lần lượt 2 file:
   - `coverage-matrix/navigator-layers/round1-baseline-layer.json` (Heatmap Vòng 1 — cam/vàng/xanh)
   - `coverage-matrix/navigator-layers/round2-improved-layer.json` (Heatmap Vòng 2 — xanh lá 100%)
3. Nhấn biểu tượng **Máy ảnh (Render layer to SVG)** trên thanh công cụ để tải ảnh Heatmap sắc nét đưa vào Báo cáo & Slide.
