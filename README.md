# Purple Teaming Lab: Mapping Test Scenarios to MITRE ATT&CK & Building a Detection Coverage Matrix

Dự án môn học xây dựng môi trường giả lập tấn công – phòng thủ (**Purple Teaming**) dựa trên bộ kịch bản từ *SOC Investigation Playbook*, ánh xạ sang chuẩn **MITRE ATT&CK**, đo lường độ phủ phát hiện của hệ thống SOC (**Wazuh SIEM + Suricata + Sysmon**), viết Custom Rules + **SOAR (Active Response)** để lấp khoảng trống (*Detection Gaps*) và xuất **Detection Coverage Matrix** trước – sau cải tiến.

---

## 1. Kiến trúc Lab & Tech Stack

| Thành phần | Công cụ đề xuất | Mục đích |
| :--- | :--- | :--- |
| **SIEM + SOAR** | **Wazuh** (Manager + Indexer + Dashboard + Active Response) | Thu thập log tập trung, viết rule, phản ứng tự động (SOAR) & MITRE Dashboard |
| **Network IDS** | **Suricata** | Giám sát DNS tunneling, TLS/JA3, traffic tunnel qua port lạ |
| **Victim Endpoint (Windows)** | Windows 10/11 + **Sysmon** + **Wazuh Agent** | Ghi nhận Process (EID 1), Network (EID 3), Named Pipe (EID 17/18), DNS (EID 22), PowerShell (4104) |
| **Victim Web & Mail (Linux/Docker)** | **DVWA** + **MailHog** + **Wazuh Agent** | Môi trường mục tiêu cho Web Shell C2 và nhận email Phishing nội bộ |
| **Attacker Machine** | **Kali Linux** (GoPhish, Sliver, dnscat2, Chisel, Atomic Red Team) | Thực thi các kịch bản kiểm thử Red Team |
| **Visualization** | **MITRE ATT&CK Navigator** | Xuất bản đồ nhiệt độ phủ (Before vs After) |

---

## 2. Bộ 7 Bài Kiểm thử (Từ 6 Nhóm Kịch bản Đã Chốt)

Chi tiết xem tại [scenarios/TEST_MATRIX.md](scenarios/TEST_MATRIX.md).

1. **TS-01** (`#1 Credential Phishing`) — GoPhish + MailHog (`T1566.002`)
2. **TS-02** (`#174 PowerShell Abuse`) — Encoded PowerShell payload (`T1059.001`)
3. **TS-03** (`#216 Sliver C2`) — HTTPS Beacon (`T1071.001`, `T1573.002`)
4. **TS-04** (`#215 Cobalt Strike TTP Sim`) — Named Pipe `\\.\pipe\msagent_*` & Beacon Cadence (`T1090.001`, `T1071.001`)
5. **TS-05** (`#217 Web Shell C2`) — PHP Web Shell RCE (`T1505.003`, `T1059.004`)
6. **TS-06** (`#218 DNS Tunnelling C2`) — `dnscat2` (`T1071.004`)
7. **TS-07** (`#220 Encrypted Outbound Tunnel`) — `Chisel` / `Socat TLS` port lạ (`T1572`)

---

## 3. Phân công 5 Thành viên (Person 1 nắm toàn bộ Blue Team + SIEM/SOAR)

| Person | Họ và tên | Vai trò | Nhiệm vụ cốt lõi | Thư mục làm việc |
| :---: | :--- | :--- | :--- | :--- |
| **01** | **Đinh Tiến Luân** | **Blue Team, Wazuh SIEM & SOAR Lead** | Dựng Wazuh SIEM + cấu hình nhận log, viết toàn bộ Custom Rules (Wazuh & Suricata), bật SOAR Active Response, điều tra Alert & test FP. | `members/01-blue-siem-soar/` & `detection-rules/` |
| **02** | **Nguyễn Đức Mạnh** | **Red Team 1 + Windows Victim** | Chuẩn bị Windows Victim (Sysmon + PS 4104 + Agent trỏ về Luân) và chạy `TS-01..04` + test thao tác sạch. | `members/02-red-team-endpoint/` |
| **03** | **Vũ Nhật Cường** | **Red Team 2 + Linux Web/Mail Victim** | Chạy Docker DVWA + MailHog (+ Suricata/Agent trỏ về Luân) và chạy `TS-05..07` + test thao tác sạch. | `members/03-red-team-network-web/` |
| **04** | **Lương Thị Phượng** | **Purple Playbook & Forensics Analyst** | Điều phối lịch test, quản lý `TEST_MATRIX.md`, đối chiếu L1/L2 Checks, TP/FP/BP & Containment theo PDF *SOC Playbook*, viết phần Thực nghiệm trong Báo cáo. | `members/04-purple-playbook-forensics/` & `scenarios/` |
| **05** | **Vũ Hoàng Anh** | **Coverage Matrix & Presentation Lead** | Chấm điểm độ phủ `0–3` Vòng 1 & Vòng 2, xuất 2 Heatmap trên MITRE ATT&CK Navigator, tổng hợp Báo cáo & làm Slide/Demo. | `members/05-coverage-matrix-report/`, `coverage-matrix/`, `docs/` |

---

## 4. Lộ trình Sprint (3 Tuần)

* **Sprint 1 (Tuần 1):** Dựng Lab & Telemetry, chuẩn bị công cụ Red Team, chốt Test Matrix → [sprints/sprint-1-lab-and-baseline.md](sprints/sprint-1-lab-and-baseline.md)
* **Sprint 2 (Tuần 2):** Chạy tấn công Vòng 1 (Baseline), tìm Gap, Person 01 (Đinh Tiến Luân) viết Custom Rules & test FP → [sprints/sprint-2-attack-and-detection.md](sprints/sprint-2-attack-and-detection.md)
* **Sprint 3 (Tuần 3):** Bật SOAR Active Response, Re-test Vòng 2, xuất Coverage Matrix (Before vs After), hoàn thiện báo cáo & demo → [sprints/sprint-3-matrix-and-report.md](sprints/sprint-3-matrix-and-report.md)

Bảng theo dõi tổng hợp: [sprints/SPRINT_BOARD.md](sprints/SPRINT_BOARD.md)

---

## 5. Quy tắc Git cho Nhóm 5 Người (Tránh Conflict)

1. **Không push thẳng lên `main`.** Mỗi người làm việc trên nhánh riêng theo vai trò/sprint (`feat/01-blue-sprint1`, `feat/02-red1-sprint1`, ...).
2. **Luôn kéo code mới nhất trước khi làm:** `git checkout main && git pull origin main && git checkout -b feat/<ten-nhanh>`
3. **Mỗi thành viên chỉ sửa trong thư mục `members/<ten-minh>/`** và các thư mục đầu ra được giao.
4. Push nhánh lên GitHub → tạo **Pull Request (PR)** → review rồi merge vào `main`.
5. **Tuyệt đối không push file VM (`.ova`, `.vmdk`), `.pcap` nặng hay khóa bí mật.**
