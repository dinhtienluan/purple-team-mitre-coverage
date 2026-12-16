# Nhiệm vụ Thành viên 01: Infra & Telemetry Lead

* **Phạm vi chính:** Dựng hạ tầng SIEM, mạng giám sát, máy Victim và đảm bảo luồng log thông suốt.
* **Thư mục sở hữu:** `members/01-infra-telemetry-lead/`
* **Nhánh Git gợi ý:** `feat/01-infra-sprint1`, `feat/01-infra-sprint2`, `feat/01-infra-sprint3`

---

## Sprint 1: Dựng Lab & Telemetry (Tuần 1)
- [ ] Dựng **Wazuh SIEM** (Manager + Indexer + Dashboard) bằng Docker Compose hoặc OVA.
- [ ] Dựng máy **Windows 10/11 Victim**:
  - [ ] Cài **Wazuh Agent** kết nối về Wazuh Manager.
  - [ ] Cài **Sysmon** với cấu hình chuẩn (SwiftOnSecurity hoặc Olaf Hartong), kiểm tra chắc chắn đã bật **Event ID 1** (Process), **3** (Network), **17/18** (Pipe), **22** (DNS Query).
  - [ ] Bật **PowerShell Script Block Logging (Event ID 4104)** trong Local Group Policy / Registry.
- [ ] Dựng môi trường **Linux Web & Mail Victim (Docker)**:
  - [ ] Container **DVWA / PHP App** (mở port 80 nội bộ cho `TS-05`) + cấu hình Wazuh Agent đọc Apache/Nginx access log & bật File Integrity Monitoring (FIM) trên thư mục web root.
  - [ ] Container **MailHog** (SMTP port `1025`, Web UI `8025` cho `TS-01`).
- [ ] Cài **Suricata** (hoặc Zeek) trên interface lắng nghe traffic giữa Kali và Victim, đẩy `eve.json` về Wazuh.
- [ ] Lưu lại file cấu hình sạch (đã xóa password/token) vào `members/01-infra-telemetry-lead/configs/` (gồm `docker-compose.yml`, `sysmon-config.xml`, `ossec.conf` mẫu).
- [ ] **Smoke Test:** Chạy thử lệnh đơn giản trên Windows & Linux Victim, xác nhận log xuất hiện trên Wazuh Dashboard.

## Sprint 2: Hỗ trợ Vòng 1 & Tối ưu Log (Tuần 2)
- [ ] Giám sát tài nguyên CPU/RAM và tình trạng kết nối Agent trong buổi chạy Vòng 1.
- [ ] Nếu Blue Team (04) báo kỹ thuật bị **Mức 0 (Không có log)** do thiếu cấu hình telemetry, bổ sung Event ID hoặc đường dẫn log tương ứng.

## Sprint 3: Triển khai Rule & Chuẩn bị Demo (Tuần 3)
- [ ] Nhận `local_rules.xml` và `custom_c2.rules` từ Thành viên 04, kiểm tra syntax (`wazuh-logtest`, `suricata -T`) và deploy lên lab.
- [ ] Snapshot máy Victim sạch trước khi chạy Vòng 2.
- [ ] Vẽ sơ đồ kiến trúc mạng & luồng thu thập log (Telemetry Flow) cho phần Báo cáo của nhóm.
