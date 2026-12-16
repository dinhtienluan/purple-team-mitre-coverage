# Purple Teaming Lab: Mapping Test Scenarios to MITRE ATT&CK & Building a Detection Coverage Matrix

Dự án môn học xây dựng môi trường giả lập tấn công – phòng thủ (**Purple Teaming**) dựa trên bộ kịch bản từ *SOC Investigation Playbook*, ánh xạ sang chuẩn **MITRE ATT&CK**, đo lường độ phủ phát hiện của hệ thống SOC (**Wazuh + Suricata + Sysmon**), viết Custom Rules để lấp khoảng trống (*Detection Gaps*) và xuất **Detection Coverage Matrix** trước – sau cải tiến.

---

## 1. Kiến trúc Lab & Tech Stack

| Thành phần | Công cụ đề xuất | Mục đích |
| :--- | :--- | :--- |
| **SIEM Trung tâm** | **Wazuh** (Manager + Dashboard) | Thu thập log tập trung, phân tích rule, dashboard MITRE ATT&CK |
| **Network IDS/Monitoring** | **Suricata** hoặc **Zeek** | Giám sát DNS tunneling, TLS/JA3, traffic tunnel qua port lạ |
| **Victim Endpoint (Windows)** | Windows 10/11 + **Sysmon** + **Wazuh Agent** | Ghi nhận Process (EID 1), Network (EID 3), Named Pipe (EID 17/18), DNS (EID 22), PowerShell (4104) |
| **Victim Web & Mail (Linux/Docker)** | **DVWA / PHP App** + **MailHog** + **Wazuh Agent** | Môi trường mục tiêu cho Web Shell C2 và nhận email Phishing nội bộ |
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

## 3. Phân công 5 Thành viên

| Mã | Vai trò | Thư mục làm việc |
| :---: | :--- | :--- |
| **01** | **Infra & Telemetry Lead** | `members/01-infra-telemetry-lead/` |
| **02** | **Red Team 1 (Phishing → Endpoint C2)** | `members/02-red-team-endpoint/` |
| **03** | **Red Team 2 (Web Shell & Covert C2)** | `members/03-red-team-network-web/` |
| **04** | **Blue Team / Detection Engineer** | `members/04-blue-team-detection/` & `detection-rules/` |
| **05** | **Purple Lead & Coverage Matrix** | `members/05-purple-lead-matrix/`, `coverage-matrix/`, `docs/` |

---

## 4. Lộ trình Sprint (3 Tuần)

* **Sprint 1 (Tuần 1):** Dựng Lab, cấu hình Telemetry/Sysmon, chuẩn bị công cụ Red Team, chốt Test Matrix → [sprints/sprint-1-lab-and-baseline.md](sprints/sprint-1-lab-and-baseline.md)
* **Sprint 2 (Tuần 2):** Chạy tấn công Vòng 1 (Baseline), phân tích Gap, viết Custom Wazuh/Suricata Rules, test TP/FP/BP → [sprints/sprint-2-attack-and-detection.md](sprints/sprint-2-attack-and-detection.md)
* **Sprint 3 (Tuần 3):** Re-test Vòng 2, xuất Coverage Matrix (Before vs After), hoàn thiện báo cáo & diễn tập demo → [sprints/sprint-3-matrix-and-report.md](sprints/sprint-3-matrix-and-report.md)

Bảng theo dõi tổng hợp: [sprints/SPRINT_BOARD.md](sprints/SPRINT_BOARD.md)

---

## 5. Quy tắc Git cho Nhóm 5 Người (Tránh Conflict)

1. **Không push thẳng lên `main`.** Mỗi người làm việc trên nhánh riêng theo tên vai trò/sprint:
   * `feat/01-infra-sprint1`
   * `feat/02-red1-sprint1`
   * `feat/03-red2-sprint1`
   * `feat/04-blue-sprint2`
   * `feat/05-purple-sprint3`
2. **Luôn kéo code mới nhất trước khi làm:**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/<ten-nhanh>
   ```
3. **Mỗi thành viên chỉ sửa trong thư mục `members/<ten-minh>/`** và các thư mục đầu ra được giao (`detection-rules/` cho người 04, `coverage-matrix/` + `docs/` cho người 05).
4. Làm xong thì push nhánh lên GitHub và tạo **Pull Request (PR)** để Purple Lead (05) hoặc cả nhóm review rồi merge vào `main`.
5. **Tuyệt đối không push file VM (`.ova`, `.vmdk`), `.pcap` nặng hay khóa bí mật.**
