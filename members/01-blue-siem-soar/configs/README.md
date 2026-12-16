# Thư mục Configs Hạ tầng & Blue Team (Person 01)

* [SETUP_GUIDE.md](SETUP_GUIDE.md): Hướng dẫn tự tay dựng Wazuh SIEM, hướng dẫn cho 02 & 03 nối Agent, kiểm tra Smoke Test, dùng `wazuh-logtest` và bật SOAR Active Response.
* [docker-compose-targets.yml](docker-compose-targets.yml): Dựng DVWA (port `8080`) + MailHog (SMTP `1025`, UI `8025`) cho Person 03.
* [ossec-snippets.xml](ossec-snippets.xml): Đoạn cấu hình cho Windows Agent, Linux Agent và Wazuh Manager Active Response (SOAR).
