# Thư mục Configs Hạ tầng (Thành viên 01)

Đặt các file cấu hình sạch (đã loại bỏ thông tin nhạy cảm/mật khẩu thật) vào đây để nhóm tái lập lab khi cần:
* `docker-compose.yml` (Wazuh / DVWA / MailHog)
* `sysmon-config.xml` (cấu hình Sysmon cho Windows Victim)
* `ossec-agent-windows.conf` & `ossec-agent-linux.conf` (cấu hình đọc log 4104, Sysmon, Nginx/Apache access log, FIM)
* `suricata.yaml` (phần cấu hình interface & `eve.json`)
* `lab-architecture.png` (sơ đồ IP & luồng log)
