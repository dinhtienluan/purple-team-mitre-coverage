# FORM CẤU TRÚC BÁO CÁO HOÀN CHỈNH
# Purple Teaming Lab: Mapping Test Scenarios to MITRE ATT&CK & Building a Detection Coverage Matrix

> **Cách dùng form này:** Điền vào các chỗ `[ ... ]`, giữ lại các bảng và thay ảnh minh họa bằng ảnh thật của nhóm. Mỗi ảnh đưa vào báo cáo phải có mã hình, chú thích, thời điểm chụp và liên kết tới Test ID tương ứng. Không đưa mật khẩu, khóa bí mật, file VM hoặc pcap nặng vào báo cáo/repo.

> **Lưu ý phân công:** README trong repo hiện ghi Person 02 là Nguyễn Đức Mạnh và Person 03 là Vũ Nhật Cường. Nhóm cần cập nhật lại họ tên theo phân công thực tế trước khi nộp; trong form này, phần Red Team 1 + Windows Victim phụ trách TS-01 đến TS-04, Red Team 2 + Linux Web/Mail Victim phụ trách TS-05 đến TS-07.

---

## TRANG BÌA

**[Tên trường]**  
**[Khoa/Bộ môn]**  
**[Tên môn học]**  

# BÁO CÁO ĐỒ ÁN
## Purple Teaming Lab: Mapping Test Scenarios to MITRE ATT&CK & Building a Detection Coverage Matrix

| Thông tin | Nội dung |
|---|---|
| Lớp | `[ ]` |
| Nhóm | `[ ]` |
| Giảng viên hướng dẫn | `[ ]` |
| Thời gian thực hiện | `[Ngày bắt đầu] – [Ngày kết thúc]` |
| Repo GitHub | https://github.com/dinhtienluan/purple-team-mitre-coverage |
| Phiên bản báo cáo | `[v1.0]` |
| Ngày nộp | `[ ]` |

### Danh sách thành viên

| Person | Họ và tên | MSSV | Vai trò | Phần phụ trách chính |
|---|---|---|---|---|
| 01 | `[ ]` | `[ ]` | Blue Team, Wazuh SIEM & SOAR Lead | Wazuh, custom rules, Active Response, điều tra alert, kiểm thử FP |
| 02 | `[ ]` | `[ ]` | Red Team 1 + Windows Victim | Windows Victim, TS-01 đến TS-04 |
| 03 | `[ ]` | `[ ]` | Red Team 2 + Linux Web/Mail Victim | DVWA, MailHog, Suricata, TS-05 đến TS-07 |
| 04 | `[ ]` | `[ ]` | Purple Playbook & Forensics Analyst | Test Matrix, L1/L2 Checks, TP/FP/BP, containment, forensics |
| 05 | `[ ]` | `[ ]` | Coverage Matrix & Presentation Lead | Chấm điểm 0–3, Navigator heatmap, tổng hợp báo cáo, slide/demo |

---

## LỜI CAM ĐOAN / XÁC NHẬN ĐÓNG GÓP

- [ ] Báo cáo do nhóm tự thực hiện trong môi trường lab được cấp phép.
- [ ] Các kịch bản chỉ chạy trên hệ thống lab của nhóm, không tấn công hệ thống bên ngoài.
- [ ] Số liệu, timestamp, ảnh chụp và kết quả trong báo cáo lấy từ lần chạy thực tế.
- [ ] Phần đóng góp của từng thành viên được ghi tại mục **Bảng phân công và đóng góp**.

| Person | Họ và tên | Chữ ký/xác nhận | Ngày |
|---|---|---|---|
| 01 | `[ ]` | `[ ]` | `[ ]` |
| 02 | `[ ]` | `[ ]` | `[ ]` |
| 03 | `[ ]` | `[ ]` | `[ ]` |
| 04 | `[ ]` | `[ ]` | `[ ]` |
| 05 | `[ ]` | `[ ]` | `[ ]` |

---

## MỤC LỤC

1. Chương 1. Giới thiệu và mục tiêu
2. Chương 2. Kiến trúc lab và telemetry
3. Chương 3. Ánh xạ kịch bản và thực thi Red Team
4. Chương 4. Đánh giá baseline, Detection Engineering và SOAR
5. Chương 5. Kết quả re-test vòng 2 và so sánh Coverage Matrix
6. Chương 6. Kết luận, hạn chế và hướng phát triển
7. Tài liệu tham khảo
8. Phụ lục

---

## DANH MỤC HÌNH ẢNH CẦN CÓ

| Mã hình | Nội dung ảnh | Chương/mục sử dụng | Trạng thái |
|---|---|---|---|
| Hình 2.1 | Sơ đồ kiến trúc mạng lab | 2.1 | `[ ]` |
| Hình 2.2 | Wazuh Dashboard, hai agent ở trạng thái Active | 2.3 | `[ ]` |
| Hình 2.3 | Smoke test Sysmon Event 1 và PowerShell 4104 trên Wazuh Discover | 2.4 | `[ ]` |
| Hình 2.4 | Log Suricata `eve.json` và log web về Wazuh Discover | 2.4 | `[ ]` |
| Hình 3.1 | GoPhish campaign và email trong MailHog, TS-01 | 3.3 | `[ ]` |
| Hình 3.2 | Landing page giả và kết quả submit test credential, TS-01 | 3.3 | `[ ]` |
| Hình 3.3 | Lệnh PowerShell encoded và kết quả thực thi, TS-02 | 3.4 | `[ ]` |
| Hình 3.4 | Sliver listener, implant và session/beacon, TS-03 | 3.5 | `[ ]` |
| Hình 3.5 | Named pipe `msagent_*` và HTTP beacon loop, TS-04 | 3.6 | `[ ]` |
| Hình 3.6 | Upload PHP web shell và kết quả RCE trên DVWA, TS-05 | 3.7 | `[ ]` |
| Hình 3.7 | dnscat2 server/client và truy vấn DNS tunnel, TS-06 | 3.8 | `[ ]` |
| Hình 3.8 | Chisel/Socat tunnel qua cổng lạ, TS-07 | 3.9 | `[ ]` |
| Hình 4.1 | Heatmap hoặc bảng điểm baseline vòng 1 | 4.1 | `[ ]` |
| Hình 4.2 | Kết quả kiểm tra cú pháp Wazuh rules bằng `wazuh-logtest` | 4.3 | `[ ]` |
| Hình 4.3 | Kết quả kiểm tra Suricata rules bằng `suricata -T` | 4.3 | `[ ]` |
| Hình 4.4 | Kiểm thử thao tác sạch, không phát sinh alert FP | 4.4 | `[ ]` |
| Hình 4.5 | Cấu hình Wazuh Active Response `firewall-drop` | 4.5 | `[ ]` |
| Hình 5.1 | Alert vòng 2 của từng TS, thấy Rule ID và MITRE ID | 5.2 | `[ ]` |
| Hình 5.2 | SOAR tự động chặn IP/kết nối tấn công | 5.3 | `[ ]` |
| Hình 5.3 | MITRE ATT&CK Navigator heatmap vòng 1 | 5.4 | `[ ]` |
| Hình 5.4 | MITRE ATT&CK Navigator heatmap vòng 2 | 5.4 | `[ ]` |
| Hình 5.5 | Biểu đồ so sánh điểm Before và After | 5.4 | `[ ]` |

**Yêu cầu chung đối với ảnh chứng minh:**

- Ảnh phải rõ chữ, không bị cắt mất timestamp, hostname/agent, Rule ID, MITRE ID hoặc trường log quan trọng.
- Chú thích ảnh ghi rõ Test ID, vòng chạy, thời điểm và điều ảnh chứng minh.
- Không chụp hoặc để lộ mật khẩu thật, token, khóa bí mật, thông tin cá nhân không liên quan.
- Tên file ảnh nên theo mẫu: `TS02_R2_alert_100101_YYYYMMDD-HHMMSS.png`.
- Ảnh alert phải đối chiếu được với Start Time/End Time trong timeline của Red Team.

---

## DANH MỤC BẢNG CẦN CÓ

| Mã bảng | Nội dung | Chương/mục |
|---|---|---|
| Bảng 1.1 | Mục tiêu, câu hỏi nghiên cứu và tiêu chí hoàn thành | 1.3 |
| Bảng 2.1 | Thành phần lab, công cụ, phiên bản và vai trò | 2.2 |
| Bảng 2.2 | Địa chỉ IP/hostname và quan hệ kết nối | 2.2 |
| Bảng 2.3 | Nguồn telemetry và sự kiện thu thập | 2.4 |
| Bảng 3.1 | Ánh xạ 7 kịch bản sang MITRE ATT&CK | 3.1 |
| Bảng 3.2 | Quy trình chạy vòng 1 và vòng 2 | 3.2 |
| Bảng 3.3 | Timeline thực thi vòng 1 | 3.10 |
| Bảng 3.4 | Timeline thực thi vòng 2 | 3.10 |
| Bảng 4.1 | Kết quả baseline và Detection Gaps | 4.1 |
| Bảng 4.2 | L1/L2 Checks, TP/FP/BP và containment | 4.2 |
| Bảng 4.3 | Danh sách custom rules Wazuh và Suricata | 4.3 |
| Bảng 4.4 | Kết quả kiểm thử False Positive | 4.4 |
| Bảng 5.1 | So sánh điểm vòng 1 và vòng 2 | 5.1 |
| Bảng 5.2 | Chỉ số tổng hợp Before và After | 5.4 |
| Bảng 6.1 | Hạn chế và hướng cải tiến | 6.2 |

---

## DANH MỤC TỪ VIẾT TẮT

| Từ viết tắt | Nghĩa |
|---|---|
| ATT&CK | Adversarial Tactics, Techniques, and Common Knowledge |
| BP | Benign Positive |
| C2 | Command and Control |
| DVWA | Damn Vulnerable Web Application |
| FIM | File Integrity Monitoring |
| FP | False Positive |
| IDS | Intrusion Detection System |
| MITRE | MITRE Corporation |
| RCE | Remote Code Execution |
| SIEM | Security Information and Event Management |
| SOAR | Security Orchestration, Automation and Response |
| SOC | Security Operations Center |
| TP | True Positive |

---

# CHƯƠNG 1. GIỚI THIỆU VÀ MỤC TIÊU

## 1.1. Bối cảnh và bài toán

**Thông tin cần viết:**

- SOC thường có nhiều công cụ phát hiện nhưng chưa đo được hệ thống đang “mù” ở kỹ thuật tấn công nào.
- Sự khác nhau giữa có log, có alert và có alert chất lượng cao.
- Lý do cần kiểm thử có kiểm soát thay vì chỉ dựa vào rule mặc định.
- Bối cảnh sử dụng *SOC Investigation Playbook* làm nguồn kịch bản.

**Đoạn viết mẫu để điền:**

> Trong vận hành SOC, việc triển khai SIEM, IDS và agent thu thập log chưa đủ để khẳng định hệ thống có thể phát hiện một kỹ thuật tấn công cụ thể. Một kỹ thuật có thể đã tạo log nhưng không tạo alert, hoặc tạo alert quá chung chung, thiếu ngữ cảnh và không gắn đúng MITRE ATT&CK. Vì vậy, nhóm xây dựng môi trường Purple Teaming để Red Team thực thi các kịch bản có kiểm soát, Blue Team kiểm tra telemetry và alert thực tế, từ đó đo độ phủ phát hiện trước và sau khi bổ sung custom rules cùng SOAR.

## 1.2. Phương pháp Purple Teaming và MITRE ATT&CK

**Thông tin cần viết:**

- Vai trò Red Team, Blue Team và Purple Team.
- MITRE ATT&CK dùng để chuẩn hóa tactic/technique.
- Coverage Matrix dùng để so sánh trạng thái trước và sau cải tiến.
- Vòng 1 là baseline với rule hiện trạng; vòng 2 là re-test sau custom rules và SOAR.

## 1.3. Mục tiêu và tiêu chí hoàn thành

| Mục tiêu | Câu hỏi cần trả lời | Tiêu chí hoàn thành | Bằng chứng |
|---|---|---|---|
| Dựng lab Purple Teaming | Các thành phần có kết nối và gửi log về SIEM không? | Hai agent Active, log endpoint/web/network về Wazuh | Hình 2.2–2.4 |
| Ánh xạ kịch bản | Mỗi TS thuộc tactic/technique nào? | Đủ TS-01 đến TS-07 trong Test Matrix | Bảng 3.1 |
| Đo baseline | Rule hiện trạng phát hiện được gì? | Chấm điểm 0–3 cho đủ 7 TS ở vòng 1 | Bảng 4.1, Hình 4.1 |
| Lấp Detection Gaps | Custom rule nào xử lý gap nào? | Rule có ID, điều kiện, MITRE ID và kết quả test | Bảng 4.3 |
| Kiểm soát FP | Thao tác sạch có bị báo giả không? | Ghi kết quả từng mẫu sạch | Bảng 4.4 |
| Tự động phản ứng | SOAR có chặn được kết nối/IP tấn công không? | Có alert và bằng chứng firewall-drop | Hình 5.2 |
| Đo cải tiến | Độ phủ tăng bao nhiêu sau vòng 2? | Có điểm vòng 2, heatmap và biểu đồ Before/After | Bảng 5.1–5.2, Hình 5.3–5.5 |

## 1.4. Phạm vi thực hiện

**Trong phạm vi:**

- 7 kịch bản TS-01 đến TS-07.
- Wazuh SIEM, Suricata, Sysmon, PowerShell 4104, DVWA, MailHog, Kali.
- Hai vòng chạy: baseline và re-test.
- Custom rules Wazuh/Suricata, kiểm thử FP, Wazuh Active Response.
- MITRE ATT&CK Navigator heatmap trước và sau.

**Ngoài phạm vi:**

- `[Ví dụ: không tấn công hệ thống thật; không kiểm thử domain fronting qua CDN thật; không đánh giá toàn bộ MITRE ATT&CK; không triển khai SOAR thương mại.]`

## 1.5. Phân công và đóng góp

| Person | Họ và tên | Công việc đã thực hiện | Sản phẩm/bằng chứng | Tỷ lệ đóng góp |
|---|---|---|---|---|
| 01 | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |
| 02 | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |
| 03 | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |
| 04 | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |
| 05 | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |

---

# CHƯƠNG 2. KIẾN TRÚC LAB VÀ TELEMETRY

## 2.1. Sơ đồ kiến trúc tổng thể

**Ảnh cần có:** Hình 2.1 — Sơ đồ kiến trúc mạng lab.

Sơ đồ phải thể hiện:

- Kali Attacker.
- Windows Victim.
- Linux Victim chạy DVWA, MailHog và Suricata.
- Wazuh Manager, Indexer, Dashboard và Active Response.
- Luồng tấn công của TS-01 đến TS-07.
- Luồng log từ agent/Suricata về Wazuh.
- Luồng SOAR chặn IP/kết nối.
- Địa chỉ IP hoặc dải mạng lab của từng thành phần.

**Chú thích mẫu:**

> Hình 2.1. Kiến trúc Purple Teaming Lab gồm Kali Attacker, Windows Victim, Linux Web/Mail Victim, Suricata và Wazuh SIEM/SOAR. Mũi tên đỏ thể hiện luồng tấn công, mũi tên xanh thể hiện luồng telemetry và mũi tên cam thể hiện hành động Active Response.

## 2.2. Thành phần, công cụ và cấu hình mạng

| Thành phần | Hệ điều hành/nền tảng | Công cụ | Phiên bản | IP/hostname | Vai trò |
|---|---|---|---|---|---|
| Wazuh Server | `[ ]` | Manager, Indexer, Dashboard | `[ ]` | `[ ]` | SIEM, rule, SOAR |
| Windows Victim | `[ ]` | Sysmon, Wazuh Agent, PowerShell | `[ ]` | `[ ]` | Mục tiêu TS-01 đến TS-04 |
| Linux Victim | `[ ]` | Docker, DVWA, MailHog, Suricata, Wazuh Agent | `[ ]` | `[ ]` | Mục tiêu TS-05 đến TS-07 |
| Kali Attacker | `[ ]` | GoPhish, Sliver, dnscat2, Chisel/Socat | `[ ]` | `[ ]` | Thực thi kịch bản Red Team |
| MITRE Navigator | Web | ATT&CK Navigator | `[ ]` | `[ ]` | Heatmap độ phủ |

**Thông tin cần ghi thêm:**

- CPU, RAM, dung lượng đĩa cấp cho từng máy/VM/container.
- Chế độ mạng: `[NAT/Bridged/Host-only/VPN lab/khác]`.
- Dải IP lab: `[ ]`.
- Cách đồng bộ thời gian và múi giờ: `[NTP/thủ công]`, `UTC+7`.
- Snapshot sạch được tạo lúc: `[ ]`, người giữ snapshot: `[ ]`.
- Cách khôi phục trạng thái sạch trước vòng 2: `[ ]`.

## 2.3. Triển khai Wazuh SIEM và agent

**Thông tin cần viết:**

- Cách dựng Wazuh single-node.
- Cách đăng ký Windows Agent và Linux Agent.
- Tên agent hiển thị trên Dashboard.
- Cấu hình `ossec.conf` đã bổ sung cho Windows và Linux.
- Cách kiểm tra agent Active.

**Ảnh cần có:** Hình 2.2 — Wazuh Dashboard thể hiện hai agent Active, thấy tên agent, IP, hệ điều hành và trạng thái.

## 2.4. Nguồn telemetry

| Nguồn | Sự kiện/trường quan trọng | Kịch bản liên quan | Cách kiểm tra đã có log |
|---|---|---|---|
| Sysmon Event 1 | Process Create, Image, CommandLine, ParentImage | TS-02, TS-03, TS-04, TS-07 | `[ ]` |
| Sysmon Event 3 | Network Connection, Destination IP/Port, Image | TS-03, TS-04, TS-07 | `[ ]` |
| Sysmon Event 17/18 | Pipe Created/Connected, PipeName | TS-04 | `[ ]` |
| Sysmon Event 22 | DNS Query, QueryName | TS-06 | `[ ]` |
| PowerShell Event 4104 | Script Block Text | TS-02, TS-04 | `[ ]` |
| MailHog/GoPhish log | Sender, recipient, click, submit | TS-01 | `[ ]` |
| Apache/DVWA log | Method, URI, status, user agent, source IP | TS-05 | `[ ]` |
| Wazuh FIM | File `.php` mới, đường dẫn, hash nếu có | TS-05 | `[ ]` |
| Linux Auditd/Sysmon | `www-data`/`apache` spawn `sh`/`bash` | TS-05 | `[ ]` |
| Suricata `eve.json` | DNS, TLS, flow, alert, JA3 nếu có | TS-03, TS-05, TS-06, TS-07 | `[ ]` |

**Ảnh cần có:**

- Hình 2.3: Smoke test `powershell -c "whoami"` cho thấy Sysmon Event 1 và PowerShell 4104 trên Wazuh Discover.
- Hình 2.4: Log Suricata và log web đổ về Wazuh Discover.

## 2.5. Kiểm tra sẵn sàng trước khi chạy baseline

| Hạng mục kiểm tra | Kết quả | Bằng chứng |
|---|---|---|
| Đồng hồ Kali, Victim và Wazuh cùng múi giờ UTC+7 | `[Đạt/Không đạt]` | `[ ]` |
| Windows Agent Active | `[ ]` | `[ ]` |
| Linux Agent Active | `[ ]` | `[ ]` |
| Sysmon Event 1, 3, 17/18, 22 về SIEM | `[ ]` | `[ ]` |
| PowerShell 4104 về SIEM | `[ ]` | `[ ]` |
| DVWA truy cập được | `[ ]` | `[ ]` |
| MailHog SMTP/UI truy cập được | `[ ]` | `[ ]` |
| Suricata ghi `eve.json` | `[ ]` | `[ ]` |
| Snapshot sạch đã tạo | `[ ]` | `[ ]` |
| Chưa nạp custom rules trước vòng 1 | `[ ]` | `[ ]` |

---

# CHƯƠNG 3. ÁNH XẠ KỊCH BẢN VÀ THỰC THI RED TEAM

## 3.1. Bảng ánh xạ MITRE ATT&CK

| Test ID | Kịch bản | Mức độ | Red Owner | Tactic | Technique ID | Công cụ/mô phỏng | Telemetry kỳ vọng |
|---|---|---|---|---|---|---|---|
| TS-01 | #1 Credential Phishing | High | Person 02 | Initial Access `TA0001` | `T1566.002` Spearphishing Link | GoPhish, MailHog, fake login page | MailHog SMTP log, landing access log, browser/DNS log |
| TS-02 | #174 PowerShell Abuse | High | Person 02 | Execution `TA0002` | `T1059.001` PowerShell | PowerShell `-EncodedCommand` | Sysmon 1, PowerShell 4104 |
| TS-03 | #216 Sliver C2 | Critical | Person 02 | Command and Control `TA0011` | `T1071.001`, `T1573.002` | Sliver HTTPS beacon | Sysmon 3, Suricata TLS/flow/JA3 |
| TS-04 | #215 Cobalt Strike TTP Sim | Critical | Person 02 | C2 `TA0011`, Defense Evasion `TA0005` | `T1090.001`, `T1071.001` | Named pipe `msagent_*`, HTTP beacon | Sysmon 17/18, Sysmon 3 |
| TS-05 | #217 Web Shell C2 | Critical | Person 03 | Persistence `TA0003`, Execution `TA0002` | `T1505.003`, `T1059.004` | PHP web shell trên DVWA | Web log, FIM, Auditd/Sysmon |
| TS-06 | #218 DNS Tunnelling C2 | High | Person 03 | Command and Control `TA0011` | `T1071.004` | dnscat2 qua UDP/53 | Suricata DNS, Sysmon 22 |
| TS-07 | #220 Encrypted Outbound Tunnel | High | Person 03 | Command and Control `TA0011` | `T1572` | Chisel/Socat TLS qua cổng lạ | Suricata TLS/flow, Sysmon 3 |

## 3.2. Quy trình chạy hai vòng

| Bước | Vòng 1 — Baseline | Vòng 2 — Re-test |
|---|---|---|
| Trạng thái hệ thống | Rule hiện trạng, chưa nạp custom rules | Đã nạp custom rules và bật SOAR |
| Snapshot | `[ ]` | Revert snapshot sạch trước khi chạy |
| Thứ tự chạy | TS-01 đến TS-07 | TS-01 đến TS-07, cùng thứ tự vòng 1 |
| Khoảng cách giữa các TS | Tối thiểu 2–3 phút | Tối thiểu 2–3 phút |
| Ghi thời gian | Start/End Time đến giây | Start/End Time đến giây |
| Thu thập phía Red | Ảnh, lệnh, kết quả thực thi | Ảnh, lệnh, kết quả thực thi |
| Thu thập phía Blue | Log thô, alert nếu có, điểm 0–3 | Alert, Rule ID, MITRE ID, SOAR |
| Kiểm thử FP | Mẫu thao tác sạch sau baseline | Mẫu thao tác sạch sau khi nạp rule |

## 3.3. TS-01 — Credential Phishing

**Thông tin cần viết:**

- Mục tiêu kiểm thử.
- Cấu hình GoPhish, SMTP tới MailHog, landing page.
- Người dùng/máy victim nhận email, click link và submit credential thử nghiệm.
- Start Time, End Time, IP Kali, IP Windows Victim, IP MailHog.
- Kết quả phía Red: email đã gửi, đã click, đã submit hay chưa.
- Telemetry kỳ vọng và telemetry thực tế tìm thấy.

**Ảnh chứng minh cần có:**

1. GoPhish campaign, template hoặc sending profile, che thông tin nhạy cảm.
2. Email phishing trong MailHog.
3. Landing page giả trên Windows Victim.
4. Kết quả click/submit trên GoPhish.
5. Log tương ứng trên Wazuh Discover nếu có.

## 3.4. TS-02 — PowerShell Abuse

**Thông tin cần viết:**

- Nội dung lệnh lành tính trước khi mã hóa.
- Lệnh PowerShell encoded đã chạy, che phần không cần thiết nếu quá dài.
- User, hostname, parent process, thời gian chạy.
- Kết quả thực thi phía Red.
- Sysmon Event 1 và PowerShell 4104 kỳ vọng.

**Ảnh chứng minh cần có:**

1. Terminal/lệnh PowerShell encoded.
2. Kết quả lệnh sau khi giải mã/thực thi.
3. Sysmon Event 1 trên Wazuh Discover, thấy Image và CommandLine.
4. PowerShell Event 4104, thấy Script Block Text.

## 3.5. TS-03 — Sliver C2 HTTPS Beacon

**Thông tin cần viết:**

- Cấu hình HTTPS listener trên Kali.
- Cách tạo implant dùng trong lab.
- Thời điểm implant chạy trên Windows Victim.
- Chu kỳ beacon quan sát được.
- IP/cổng đích, process tạo kết nối.
- Kết quả session phía Red.

**Ảnh chứng minh cần có:**

1. Sliver listener đang hoạt động.
2. Implant/session beacon về Kali.
3. Sysmon Event 3 thể hiện process, IP và cổng đích.
4. Suricata TLS/flow log nếu có.

## 3.6. TS-04 — Cobalt Strike TTP Simulation

**Thông tin cần viết:**

- Cách tạo named pipe `\\.\pipe\msagent_*`.
- Cách tạo HTTP beacon loop.
- Tên pipe chính xác đã dùng.
- Thời gian bắt đầu/kết thúc, chu kỳ beacon.
- Kết quả phía Red.

**Ảnh chứng minh cần có:**

1. Script/terminal tạo named pipe và beacon.
2. Sysmon Event 17 Pipe Created.
3. Sysmon Event 18 Pipe Connected nếu có.
4. Sysmon Event 3 thể hiện kết nối HTTP beacon.

## 3.7. TS-05 — Web Shell C2

**Thông tin cần viết:**

- Điểm yếu/chức năng upload của DVWA được sử dụng.
- Tên file web shell, đường dẫn sau upload.
- Lệnh RCE thử nghiệm như `whoami`, `id`.
- User thực thi lệnh, ví dụ `www-data` hoặc `apache`.
- Thời gian upload và thời gian gọi shell.

**Ảnh chứng minh cần có:**

1. DVWA trước/sau upload.
2. Web shell trả kết quả `whoami`/`id`.
3. Apache access log thể hiện request tới file `.php`.
4. Wazuh FIM phát hiện file `.php` mới nếu có.
5. Log process `www-data`/`apache` spawn shell nếu có.

## 3.8. TS-06 — DNS Tunnelling C2

**Thông tin cần viết:**

- Domain lab sử dụng, ví dụ `c2.lab.local`.
- Cấu hình dnscat2 server/client.
- Loại DNS record và đặc điểm subdomain truy vấn.
- Thời gian chạy, số lượng truy vấn quan sát được.
- Kết quả phiên tunnel phía Red.

**Ảnh chứng minh cần có:**

1. dnscat2 server trên Kali.
2. dnscat2 client/session trên Victim.
3. Suricata DNS log trong `eve.json` hoặc Wazuh Discover.
4. Sysmon Event 22 nếu kịch bản chạy trên Windows, hoặc DNS log tương ứng trên Linux.

## 3.9. TS-07 — Encrypted Outbound Tunnel

**Thông tin cần viết:**

- Công cụ sử dụng: Chisel hoặc Socat.
- Cổng đích lạ, ví dụ `8443` hoặc `4444`.
- Hướng tunnel và dịch vụ được chuyển qua tunnel.
- Process tạo kết nối, IP/cổng đích.
- Thời gian duy trì tunnel.

**Ảnh chứng minh cần có:**

1. Terminal Chisel/Socat phía Kali và Victim.
2. Kết nối tunnel thành công.
3. Sysmon Event 3 thể hiện outbound tới cổng lạ.
4. Suricata TLS/flow log thể hiện kết nối.

## 3.10. Timeline thực thi

### Vòng 1 — Baseline

| Test ID | Ngày | Start Time | End Time | Người chạy | IP Attacker | IP Victim | Hành động chính | Kết quả Red |
|---|---|---|---|---|---|---|---|---|
| TS-01 | `[ ]` | `[HH:MM:SS]` | `[HH:MM:SS]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-02 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-03 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-04 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-05 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-06 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-07 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

### Vòng 2 — Re-test

| Test ID | Ngày | Start Time | End Time | Người chạy | IP Attacker | IP Victim | Hành động chính | Kết quả Red |
|---|---|---|---|---|---|---|---|---|
| TS-01 | `[ ]` | `[HH:MM:SS]` | `[HH:MM:SS]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-02 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-03 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-04 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-05 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-06 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-07 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

---

# CHƯƠNG 4. ĐÁNH GIÁ BASELINE, DETECTION ENGINEERING VÀ SOAR

## 4.1. Kết quả vòng 1 và Detection Gaps

### Thang điểm độ phủ 0–3

| Điểm | Mức độ | Ý nghĩa | Màu Navigator |
|---|---|---|---|
| 0 | None | Không có log thô hoặc log không về SIEM | Đỏ `#e74c3c` |
| 1 | Telemetry Only | Có log thô để truy vết tay nhưng không tự động alert | Vàng `#f1c40f` |
| 2 | Alerted | Có alert nhưng chung chung, severity thấp hoặc chưa gắn đúng MITRE | Xanh nhạt `#82e0aa` |
| 3 | High-Fidelity Alert | Alert chính xác, giàu ngữ cảnh, gắn đúng MITRE, ít FP | Xanh đậm `#27ae60` |

### Bảng kết quả baseline

| Test ID | Nguồn log đã kiểm tra | Có telemetry? | Có alert? | Rule ID vòng 1 | Điểm vòng 1 | Detection Gap | Ảnh/log chứng minh |
|---|---|---|---|---|---|---|---|
| TS-01 | MailHog, landing log, DNS/browser | `[Có/Không]` | `[Có/Không]` | `[ ]` | `[0–3]` | `[ ]` | `[ ]` |
| TS-02 | Sysmon 1, PowerShell 4104 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-03 | Sysmon 3, Suricata TLS/flow | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-04 | Sysmon 17/18, Sysmon 3 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-05 | Web log, FIM, Auditd/Sysmon | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-06 | Suricata DNS, Sysmon 22 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-07 | Suricata TLS/flow, Sysmon 3 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

**Ảnh cần có:** Hình 4.1 — Heatmap hoặc bảng điểm baseline vòng 1. Nếu một TS bị điểm 0 hoặc 1, cần kèm mẫu log JSON thô hoặc ảnh Wazuh Discover trong khung thời gian chạy để chứng minh kết luận.

## 4.2. Điều tra L1/L2, phân loại TP/FP/BP và containment

| Test ID | L1 Checks | L2 Checks | Log thô tìm thấy | Phân loại TP/FP/BP | Containment đề xuất/thực hiện |
|---|---|---|---|---|---|
| TS-01 | Kiểm tra sender, landing URL, clicker IP | `[ ]` | `[ ]` | `[ ]` | Block sender/URL, reset password thử nghiệm |
| TS-02 | Kiểm tra `-EncodedCommand`, decode Base64, Event 4104 | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-03 | Kiểm tra HTTPS cadence, JA3, process tree | `[ ]` | `[ ]` | `[ ]` | Isolate host, block C2 IP |
| TS-04 | Kiểm tra Sysmon 17/18, pipe `msagent_*`, beacon | `[ ]` | `[ ]` | `[ ]` | Isolate host, thu thập bằng chứng |
| TS-05 | Kiểm tra file `.php` mới, `www-data` spawn shell | `[ ]` | `[ ]` | `[ ]` | Xóa shell, SOAR `firewall-drop` |
| TS-06 | Kiểm tra DNS TXT/NULL, subdomain dài/ngẫu nhiên | `[ ]` | `[ ]` | `[ ]` | Chặn domain, ép internal DNS |
| TS-07 | Kiểm tra outbound encrypted qua cổng lạ | `[ ]` | `[ ]` | `[ ]` | Block IP/cổng, kill process |

**Thông tin cần viết cho từng TS:**

- Dấu hiệu nào xác nhận đây là TP, FP hoặc BP.
- Trường log nào là bằng chứng quyết định.
- Hành động containment nào phù hợp trong môi trường lab.
- Rủi ro nếu áp dụng containment trong môi trường thật.

## 4.3. Custom Detection Rules

| Rule ID | Hệ thống | Test ID | Điều kiện phát hiện | MITRE ID | Severity | Kết quả test |
|---|---|---|---|---|---|---|
| 100101 | Wazuh | TS-02 | PowerShell `-EncodedCommand` hoặc `-w hidden` | `T1059.001` | `[ ]` | `[ ]` |
| 100102 | Wazuh | TS-04 | Sysmon 17/18, named pipe `msagent_*` | `T1090.001`, `T1071.001` | `[ ]` | `[ ]` |
| 100103 | Wazuh | TS-05 | Web user spawn shell hoặc FIM phát hiện `.php` mới | `T1505.003`, `T1059.004` | `[ ]` | `[ ]` |
| 100104 | Wazuh | TS-07 | Process/tool tunnel Chisel/Socat | `T1572` | `[ ]` | `[ ]` |
| 2000005 | Suricata | TS-05 | HTTP POST tới PHP web shell | `T1505.003` | `[ ]` | `[ ]` |
| 2000010/2000011 | Suricata | TS-06 | DNS tunnelling dnscat2 | `T1071.004` | `[ ]` | `[ ]` |
| 2000020 | Suricata | TS-07 | Outbound TLS tới cổng lạ 8443/4444 | `T1572` | `[ ]` | `[ ]` |
| `[ ]` | `[Wazuh/Suricata]` | TS-01/TS-03 | `[Bổ sung nếu nhóm viết rule cho phishing/Sliver]` | `[ ]` | `[ ]` | `[ ]` |

**Với mỗi rule, cần trình bày:**

1. Gap vòng 1 mà rule xử lý.
2. Nguồn log và trường dữ liệu rule sử dụng.
3. Logic điều kiện của rule.
4. MITRE ID và severity.
5. Ví dụ log đầu vào.
6. Kết quả `wazuh-logtest` hoặc `suricata -T`.
7. Khả năng FP và cách giảm FP.
8. Nội dung rule đầy đủ đưa vào phụ lục, không chỉ chụp ảnh một phần.

**Ảnh cần có:**

- Hình 4.2: Kết quả `wazuh-logtest` cho rule Wazuh.
- Hình 4.3: Kết quả `suricata -T` không lỗi cú pháp.

## 4.4. Kiểm thử False Positive bằng thao tác sạch

| Mẫu thao tác sạch | TS liên quan | Thời gian chạy | Rule có thể bị kích hoạt | Có alert FP? | Kết luận |
|---|---|---|---|---|---|
| PowerShell admin bình thường | TS-02 | `[ ]` | 100101 | `[Có/Không]` | `[ ]` |
| Trình duyệt truy cập HTTPS hợp lệ | TS-03 | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| Named pipe hợp lệ của Windows | TS-04 | `[ ]` | 100102 | `[ ]` | `[ ]` |
| Upload ảnh `.png` hợp lệ lên DVWA | TS-05 | `[ ]` | 100103, 2000005 | `[ ]` | `[ ]` |
| Truy vấn DNS `google.com` | TS-06 | `[ ]` | 2000010/2000011 | `[ ]` | `[ ]` |
| HTTPS qua cổng 443 chuẩn | TS-07 | `[ ]` | 100104, 2000020 | `[ ]` | `[ ]` |
| Truy cập web hợp lệ | TS-01 | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

**Ảnh cần có:** Hình 4.4 — Màn hình Wazuh/Suricata trong khung thời gian chạy thao tác sạch, thể hiện không có alert FP tương ứng; hoặc ảnh alert FP nếu thực tế có phát sinh, kèm cách chỉnh rule.

## 4.5. SOAR — Wazuh Active Response

**Thông tin cần viết:**

- Rule nào kích hoạt Active Response.
- Lệnh phản ứng sử dụng, ví dụ `firewall-drop`.
- Agent/máy nào thực thi hành động chặn.
- IP được chặn, thời gian chặn, thời gian tự gỡ chặn nếu có.
- Danh sách `white_list` để tránh chặn IP quản trị.
- Cách kiểm tra kết nối sau khi SOAR hoạt động.
- Rủi ro chặn nhầm và biện pháp an toàn.

**Ảnh cần có:**

- Hình 4.5: Cấu hình Active Response trong `ossec.conf`, che thông tin nhạy cảm.
- Ảnh alert kích hoạt SOAR.
- Ảnh log Active Response.
- Ảnh kiểm tra IP/kết nối đã bị chặn, ví dụ ping/curl/session bị ngắt trong lab.

---

# CHƯƠNG 5. KẾT QUẢ RE-TEST VÒNG 2 VÀ SO SÁNH COVERAGE MATRIX

## 5.1. Bảng so sánh điểm vòng 1 và vòng 2

| Test ID | Technique ID | Điểm vòng 1 | Điểm vòng 2 | Mức tăng | Custom Rule ID | FP đã test? | Ảnh alert vòng 2 | Nhận xét |
|---|---|---:|---:|---:|---|---|---|---|
| TS-01 | `T1566.002` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-02 | `T1059.001` | `[ ]` | `[ ]` | `[ ]` | 100101 | `[ ]` | `[ ]` | `[ ]` |
| TS-03 | `T1071.001`, `T1573.002` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| TS-04 | `T1090.001`, `T1071.001` | `[ ]` | `[ ]` | `[ ]` | 100102 | `[ ]` | `[ ]` | `[ ]` |
| TS-05 | `T1505.003`, `T1059.004` | `[ ]` | `[ ]` | `[ ]` | 100103, 2000005 | `[ ]` | `[ ]` | `[ ]` |
| TS-06 | `T1071.004` | `[ ]` | `[ ]` | `[ ]` | 2000010/2000011 | `[ ]` | `[ ]` | `[ ]` |
| TS-07 | `T1572` | `[ ]` | `[ ]` | `[ ]` | 100104, 2000020 | `[ ]` | `[ ]` | `[ ]` |

## 5.2. Bằng chứng alert vòng 2 theo từng kịch bản

Với mỗi TS, trình bày theo cùng một mẫu:

### TS-0x — `[Tên kịch bản]`

- **Thời gian chạy vòng 2:** `[Start Time] – [End Time]`
- **Hành động Red Team:** `[ ]`
- **Telemetry thu được:** `[ ]`
- **Alert phát sinh lúc:** `[ ]`
- **Rule ID:** `[ ]`
- **MITRE ID trên alert:** `[ ]`
- **Trường ngữ cảnh quan trọng:** `[CommandLine/ParentImage/IP/Port/PipeName/DNS query/URI]`
- **Độ trễ phát hiện:** `[Thời điểm alert] – [Start Time] = [ ] giây`
- **Phân loại:** `[TP/FP/BP]`
- **Điểm vòng 1 → vòng 2:** `[ ] → [ ]`
- **Ảnh chứng minh:** `[Mã hình, tên file]`
- **Nhận xét:** `[ ]`

**Yêu cầu ảnh alert vòng 2:**

- Thấy rõ timestamp.
- Thấy tên agent/hostname.
- Thấy Rule ID và mô tả rule.
- Thấy MITRE ATT&CK ID.
- Thấy trường ngữ cảnh quyết định như CommandLine, IP/cổng, pipe name, DNS query hoặc URI.
- Ảnh phải nằm trong hoặc ngay sau khung thời gian Red Team đã ghi.

## 5.3. Bằng chứng SOAR

| Nội dung | Thông tin thực tế |
|---|---|
| Kịch bản kích hoạt SOAR | `[TS- ]` |
| Alert Rule ID | `[ ]` |
| Thời điểm alert | `[ ]` |
| Thời điểm Active Response thực thi | `[ ]` |
| IP/kết nối bị chặn | `[ ]` |
| Agent thực thi chặn | `[ ]` |
| Kết quả kiểm tra sau chặn | `[ ]` |
| Thời điểm gỡ chặn | `[ ]` |
| Ảnh chứng minh | `[ ]` |

**Ảnh cần có:** Hình 5.2 — SOAR tự động chặn IP/kết nối, kèm ảnh hoặc log cho thấy kết nối của Kali/web shell/beacon bị ngắt sau khi rule kích hoạt.

## 5.4. Chỉ số tổng hợp và MITRE ATT&CK Navigator

### Công thức tính

- **Tỷ lệ có telemetry** = Số TS có điểm từ 1 trở lên / 7 × 100%.
- **Tỷ lệ có alert** = Số TS có điểm từ 2 trở lên / 7 × 100%.
- **Tỷ lệ High-Fidelity Alert** = Số TS đạt điểm 3 / 7 × 100%.
- **Điểm trung bình** = Tổng điểm của 7 TS / 7.
- **Mức cải thiện điểm trung bình** = Điểm trung bình vòng 2 − Điểm trung bình vòng 1.

### Bảng chỉ số Before và After

| Chỉ số | Vòng 1 | Vòng 2 | Thay đổi |
|---|---:|---:|---:|
| Số TS có telemetry | `[ ]/7` | `[ ]/7` | `[ ]` |
| Tỷ lệ có telemetry | `[ ]%` | `[ ]%` | `[ ] điểm phần trăm` |
| Số TS có alert | `[ ]/7` | `[ ]/7` | `[ ]` |
| Tỷ lệ có alert | `[ ]%` | `[ ]%` | `[ ] điểm phần trăm` |
| Số TS đạt High-Fidelity Alert | `[ ]/7` | `[ ]/7` | `[ ]` |
| Tỷ lệ High-Fidelity Alert | `[ ]%` | `[ ]%` | `[ ] điểm phần trăm` |
| Tổng điểm | `[ ]/21` | `[ ]/21` | `[ ]` |
| Điểm trung bình | `[ ]/3` | `[ ]/3` | `[ ]` |
| Số mẫu sạch gây FP | `[ ]` | `[ ]` | `[ ]` |

**Ảnh cần có:**

- Hình 5.3: Heatmap vòng 1, chú thích rõ màu và điểm của từng technique.
- Hình 5.4: Heatmap vòng 2, dùng cùng thang màu với vòng 1.
- Hình 5.5: Biểu đồ cột so sánh điểm từng TS hoặc chỉ số tổng hợp Before/After.

**File cần lưu kèm repo:**

- `coverage-matrix/round1-baseline.csv`
- `coverage-matrix/round2-improved.csv`
- `coverage-matrix/navigator-layers/round1-layer.json`
- `coverage-matrix/navigator-layers/round1-heatmap.png`
- `coverage-matrix/navigator-layers/round2-layer.json`
- `coverage-matrix/navigator-layers/round2-heatmap.png`

## 5.5. Phân tích kết quả

**Thông tin cần viết:**

- TS nào cải thiện nhiều nhất và vì sao.
- TS nào vẫn còn gap sau vòng 2.
- Rule nào hiệu quả, rule nào còn chung chung hoặc dễ FP.
- Telemetry nào quyết định chất lượng alert.
- SOAR rút ngắn thời gian phản ứng như thế nào trong lab.
- Kết quả có lặp lại ổn định giữa các lần chạy hay không.
- Yếu tố nào có thể làm sai lệch kết quả: lệch đồng hồ, snapshot, cache, rule nạp chậm, log đến muộn, khác biệt cấu hình giữa hai vòng.

---

# CHƯƠNG 6. KẾT LUẬN, HẠN CHẾ VÀ HƯỚNG PHÁT TRIỂN

## 6.1. Kết luận

**Thông tin cần viết:**

- Lab đã dựng được những thành phần nào.
- Baseline vòng 1 cho thấy gap chính nào.
- Custom rules và SOAR đã cải thiện độ phủ ra sao bằng số liệu thật.
- Bài học rút ra về telemetry, alert quality và FP.
- Mức độ đạt mục tiêu ban đầu.

**Đoạn kết luận mẫu để điền số liệu thật:**

> Nhóm đã xây dựng môi trường Purple Teaming gồm Wazuh SIEM/SOAR, Suricata, Windows Victim, Linux Web/Mail Victim và Kali Attacker, đồng thời thực thi 7 kịch bản ánh xạ sang MITRE ATT&CK trong hai vòng. Ở vòng baseline, tỷ lệ có telemetry là `[ ]%`, tỷ lệ có alert là `[ ]%` và tỷ lệ High-Fidelity Alert là `[ ]%`. Sau khi bổ sung custom rules, kiểm thử thao tác sạch và bật Active Response, các tỷ lệ tương ứng ở vòng 2 là `[ ]%`, `[ ]%` và `[ ]%`. Kết quả cho thấy `[kết luận chính dựa trên số liệu thật]`.

## 6.2. Hạn chế

| Hạn chế | Ảnh hưởng tới kết quả | Cách giảm thiểu đã làm | Việc còn tồn tại |
|---|---|---|---|
| Chỉ kiểm thử 7 kịch bản | Chưa đại diện toàn bộ MITRE ATT&CK | Chọn kịch bản từ SOC Playbook | `[ ]` |
| Một số kịch bản là mô phỏng | Chưa phản ánh đầy đủ kỹ thuật thật | Ghi rõ phần mô phỏng, ví dụ TS-04 | `[ ]` |
| Chưa test obfuscation nâng cao | Rule có thể bị né tránh | `[ ]` | `[ ]` |
| Chưa test domain fronting qua CDN thật | Chưa đánh giá C2 qua hạ tầng hợp pháp | `[ ]` | `[ ]` |
| Môi trường lab nhỏ | Chưa phản ánh lưu lượng và FP của SOC thật | Dùng mẫu thao tác sạch | `[ ]` |
| Số lần chạy lặp lại còn ít | Chưa đo độ ổn định thống kê | Dùng cùng thứ tự và snapshot sạch | `[ ]` |
| `[Hạn chế khác]` | `[ ]` | `[ ]` | `[ ]` |

## 6.3. Hướng phát triển

- Tích hợp Sigma rules và quy trình chuyển đổi rule sang Wazuh/Suricata.
- Tự động hóa Atomic Red Team theo lịch để kiểm thử hồi quy.
- Tích hợp Shuffle SOAR hoặc webhook cảnh báo.
- Mở rộng thêm technique thuộc Initial Access, Persistence, Privilege Escalation, Defense Evasion và Exfiltration.
- Đo thêm Mean Time to Detect và Mean Time to Respond.
- Kiểm thử obfuscation, living-off-the-land binaries và C2 qua dịch vụ hợp pháp trong lab được phép.
- Xây dựng dashboard theo dõi Coverage Matrix theo thời gian.

---

# TÀI LIỆU THAM KHẢO

> Chỉ liệt kê tài liệu nhóm thực sự sử dụng. Ghi rõ phiên bản/ngày truy cập đối với tài liệu web.

1. MITRE ATT&CK, `[Tên trang/technique]`, `[URL]`, truy cập ngày `[ ]`.
2. Wazuh Documentation, `[Tên mục]`, `[URL]`, truy cập ngày `[ ]`.
3. Suricata Documentation, `[Tên mục]`, `[URL]`, truy cập ngày `[ ]`.
4. Microsoft Sysmon Documentation, `[Tên mục]`, `[URL]`, truy cập ngày `[ ]`.
5. *SOC Investigation Playbook*, `[Phiên bản/nguồn tài liệu nhóm sử dụng]`.
6. GoPhish Documentation, `[URL]`, truy cập ngày `[ ]`.
7. Sliver Documentation, `[URL]`, truy cập ngày `[ ]`.
8. dnscat2 Documentation, `[URL]`, truy cập ngày `[ ]`.
9. Chisel Documentation, `[URL]`, truy cập ngày `[ ]`.
10. Repo của nhóm: https://github.com/dinhtienluan/purple-team-mitre-coverage

---

# PHỤ LỤC A. CẤU HÌNH LAB

## A.1. Cấu hình Wazuh Agent trên Windows

```xml
[Dán phần cấu hình ossec.conf đã dùng, bỏ thông tin nhạy cảm]
```

## A.2. Cấu hình Wazuh Agent trên Linux

```xml
[Dán phần cấu hình ossec.conf đã dùng, bỏ thông tin nhạy cảm]
```

## A.3. Cấu hình Sysmon và PowerShell 4104

- File cấu hình Sysmon: `[Tên file, nguồn, phiên bản]`
- Cách bật Script Block Logging: `[ ]`
- Ảnh hoặc lệnh kiểm tra: `[ ]`

## A.4. Cấu hình DVWA, MailHog và Suricata

- Docker Compose targets: `[ ]`
- Interface Suricata lắng nghe: `[ ]`
- Đường dẫn `eve.json`: `[ ]`
- Cổng DVWA: `[ ]`
- Cổng MailHog SMTP/UI: `[ ]`

---

# PHỤ LỤC B. CUSTOM RULES

## B.1. Wazuh `local_rules.xml`

```xml
[Dán toàn bộ custom rules Wazuh đã nạp ở vòng 2]
```

## B.2. Suricata `custom_c2.rules`

```text
[Dán toàn bộ custom rules Suricata đã nạp ở vòng 2]
```

## B.3. Cấu hình Active Response

```xml
[Dán cấu hình Active Response đã dùng, bỏ thông tin nhạy cảm]
```

---

# PHỤ LỤC C. LOG VÀ ALERT MẪU

Với mỗi TS, đính kèm tối thiểu một mẫu log/alert đã rút gọn:

| Test ID | Vòng | Timestamp | Agent/host | Rule ID | MITRE ID | Trường quyết định | Tên file log/ảnh |
|---|---|---|---|---|---|---|---|
| TS-01 | `[1/2]` | `[ ]` | `[ ]` | `[ ]` | `T1566.002` | `[ ]` | `[ ]` |
| TS-02 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `T1059.001` | `[ ]` | `[ ]` |
| TS-03 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `T1071.001` | `[ ]` | `[ ]` |
| TS-04 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `T1090.001` | `[ ]` | `[ ]` |
| TS-05 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `T1505.003` | `[ ]` | `[ ]` |
| TS-06 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `T1071.004` | `[ ]` | `[ ]` |
| TS-07 | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `T1572` | `[ ]` | `[ ]` |

---

# PHỤ LỤC D. TIMELINE VÀ BIÊN BẢN CHẠY LAB

## D.1. Thông tin buổi chạy vòng 1

| Nội dung | Thông tin |
|---|---|
| Ngày chạy | `[ ]` |
| Giờ bắt đầu/kết thúc | `[ ]` |
| Người điều phối | `[ ]` |
| Người chạy Red Team 1 | `[ ]` |
| Người chạy Red Team 2 | `[ ]` |
| Người theo dõi Blue Team | `[ ]` |
| Sự cố phát sinh | `[ ]` |
| Cách xử lý sự cố | `[ ]` |

## D.2. Thông tin buổi chạy vòng 2

| Nội dung | Thông tin |
|---|---|
| Ngày chạy | `[ ]` |
| Giờ bắt đầu/kết thúc | `[ ]` |
| Snapshot đã revert | `[Có/Không, thời điểm]` |
| Custom rules đã nạp | `[Có/Không, thời điểm]` |
| SOAR đã bật | `[Có/Không, thời điểm]` |
| Sự cố phát sinh | `[ ]` |
| Cách xử lý sự cố | `[ ]` |

---

# PHỤ LỤC E. CHECKLIST KIỂM TRA TRƯỚC KHI NỘP

## E.1. Nội dung báo cáo

- [ ] Trang bìa đủ trường, lớp, môn học, giảng viên, thành viên và MSSV.
- [ ] Phân công trong báo cáo khớp phân công thực tế, không còn tên cũ trong README.
- [ ] Đủ 6 chương theo đề cương.
- [ ] Đủ TS-01 đến TS-07, không thiếu kịch bản.
- [ ] Mỗi TS có mục tiêu, cách chạy, timeline, kết quả Red, telemetry, alert và nhận xét.
- [ ] Điểm vòng 1 và vòng 2 khớp CSV và heatmap.
- [ ] Số liệu phần trăm khớp công thức và bảng điểm.
- [ ] Custom rules trong báo cáo khớp file đã nạp thực tế.
- [ ] Kết quả FP ghi đúng thực tế, kể cả khi có FP.
- [ ] Hạn chế và phần mô phỏng được ghi rõ, không trình bày như kết quả thật ngoài lab.

## E.2. Ảnh chứng minh

- [ ] Có sơ đồ kiến trúc lab.
- [ ] Có ảnh hai Wazuh agent Active.
- [ ] Có smoke test Sysmon 1, PowerShell 4104, Suricata/web log.
- [ ] Mỗi TS có ảnh phía Red chứng minh đã thực thi.
- [ ] Mỗi TS có ảnh log hoặc alert phía Blue ở vòng 1 và vòng 2.
- [ ] Ảnh alert vòng 2 thấy Rule ID, MITRE ID, timestamp và trường ngữ cảnh.
- [ ] Có ảnh kiểm tra cú pháp rule.
- [ ] Có ảnh kiểm thử thao tác sạch/FP.
- [ ] Có ảnh cấu hình và kết quả SOAR chặn IP/kết nối.
- [ ] Có heatmap vòng 1, heatmap vòng 2 và biểu đồ Before/After.
- [ ] Mọi ảnh có mã hình, chú thích và được nhắc tới trong nội dung.
- [ ] Ảnh không lộ mật khẩu, token hoặc khóa bí mật.

## E.3. File và repo

- [ ] `round1-baseline.csv` đã điền đủ.
- [ ] `round2-improved.csv` đã điền đủ.
- [ ] Có `round1-layer.json` và `round1-heatmap.png`.
- [ ] Có `round2-layer.json` và `round2-heatmap.png`.
- [ ] Timeline vòng 1 và vòng 2 đã lưu trong thư mục evidence.
- [ ] Triage notes L1/L2, TP/FP/BP đã hoàn thiện.
- [ ] Custom rules đã lưu đúng thư mục `detection-rules/`.
- [ ] Không push file VM, pcap nặng hoặc khóa bí mật.
- [ ] Các nhánh đã tạo Pull Request, review và merge vào `main`.
- [ ] Link repo trong báo cáo mở được.

## E.4. Demo

- [ ] Kịch bản demo 10–15 phút đã tổng duyệt.
- [ ] Phân công người nói từng phần.
- [ ] Có phương án dùng ảnh/video dự phòng nếu lab lỗi khi demo.
- [ ] Demo thể hiện được ít nhất một luồng đầy đủ: Red thực thi → telemetry → alert đúng MITRE → SOAR phản ứng → Coverage Matrix thay đổi.
