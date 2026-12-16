# Thang Chấm Điểm Độ Phủ (Detection Scoring Rubric) & Quy ước Màu Navigator

## 1. Thang điểm Coverage (0 – 3)

| Điểm | Mức độ | Ý nghĩa kỹ thuật trên Lab SOC | Màu trên MITRE ATT&CK Navigator | Mã màu Hex gợi ý |
| :---: | :--- | :--- | :--- | :---: |
| **0** | **None (Mù hoàn toàn)** | Không có log thô ở endpoint/network, hoặc log không về được SIEM. | Đỏ | `#e74c3c` |
| **1** | **Telemetry Only (Chỉ có Log)** | Log thô đã có trên Wazuh Discover/Suricata (có thể truy vết tay), nhưng **không tự động bật Alert**. | Vàng | `#f1c40f` |
| **2** | **Alerted (Cảnh báo chung)** | SIEM có bật Alert nhưng rule quá chung chung, severity thấp hoặc **chưa gắn đúng mã MITRE ATT&CK**. | Xanh nhạt | `#82e0aa` |
| **3** | **High-Fidelity Alert (Cảnh báo chuẩn)** | SIEM bật Alert chính xác, giàu ngữ cảnh (CommandLine / Parent / IP / Port), **gắn đúng MITRE ATT&CK ID** và ít False Positive. | Xanh đậm | `#27ae60` |

---

## 2. Cách tạo Heatmap trên MITRE ATT&CK Navigator

1. Truy cập công cụ chính thức: `https://mitre-attack.github.io/attack-navigator/`
2. Chọn **Create New Layer** → **Enterprise**.
3. Với mỗi Technique ID trong `round1-baseline.csv` (và sau đó là `round2-improved.csv`):
   * Tìm mã kỹ thuật (VD: `T1059.001`, `T1071.004`, `T1505.003`...).
   * Bấm **Assign Score** (nhập `0`, `1`, `2`, hoặc `3`) và ghi chú tên kịch bản vào phần **Comment** (VD: `TS-02: Encoded PowerShell - Alerted by Wazuh Rule 100101`).
4. Thiết lập **Color Setup** trong thanh công cụ trên cùng:
   * Low value = `0` (`#e74c3c`), Mid = `1` (`#f1c40f`), High = `3` (`#27ae60`).
5. Xuất kết quả:
   * Bấm **Download Layer as JSON** → lưu vào `coverage-matrix/navigator-layers/round1-layer.json` và `round2-layer.json`.
   * Bấm **Export to SVG/Screenshot** → lưu ảnh để chèn vào Báo cáo & Slide.
