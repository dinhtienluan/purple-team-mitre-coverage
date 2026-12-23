# Purple Teaming Lab: Mapping Test Scenarios to MITRE ATT&CK & Building a Detection Coverage Matrix

Dự án môn học xây dựng môi trường giả lập tấn công – phòng thủ (**Purple Teaming — Phương án B: Windows Endpoint → PowerShell → C2**) dựa trên *SOC Investigation Playbook*, ánh xạ sang chuẩn **MITRE ATT&CK**, đo lường độ phủ phát hiện của hệ thống SOC (**Wazuh SIEM + Sysmon + Windows Event Log**), viết Custom Rules + **SOAR (Active Response)** để lấp khoảng trống (*Detection Gaps*) và xuất **Detection Coverage Matrix** trước – sau cải tiến.

---

## 1. Kiến trúc Lab Tối Giản (Đúng 3 Máy)

| Máy | Phụ trách | Công cụ cài đặt | Mục đích |
| :--- | :--- | :--- | :--- |
| **1. Wazuh SIEM Server** *(Ubuntu Server VM)* | **01 — Đinh Tiến Luân** | **Wazuh** (Manager + Indexer + Dashboard + Active Response) | Thu thập log tập trung, viết Custom Rules (`local_rules.xml`), bật SOAR & xem MITRE Dashboard |
| **2. Windows Victim** *(Windows 10/11 VM)* | **02 — Vũ Nhật Cường** | **Sysmon** + **PowerShell Logging (4104)** + **Security Audit (4698)** + **Wazuh Agent** | Máy mục tiêu giả lập bị xâm nhập & gửi telemetry đầy đủ về Wazuh |
| **3. Attacker Machine** *(Kali Linux VM)* | **03 — Nguyễn Đức Mạnh** | **Sliver C2** (hoặc Reverse Shell) + Script PowerShell/Named Pipe | Thực thi 5 bước tấn công liên hoàn (`TS-01 .. TS-05`) |
| **Visualization** *(Web)* | **05 — Vũ Hoàng Anh** | **MITRE ATT&CK Navigator** | Xuất bản đồ nhiệt độ phủ (Before vs After) |

---

## 2. Kịch bản Tấn công Hợp nhất (5 Bước Liên hoàn trên Windows)

Chi tiết ánh xạ xem tại [scenarios/TEST_MATRIX.md](scenarios/TEST_MATRIX.md) — **Lệnh copy-paste chạy 5 bước cho Cường & Mạnh:** [scenarios/RUNBOOK_5_STEPS.md](scenarios/RUNBOOK_5_STEPS.md).

1. **TS-01** (`#174 PowerShell Abuse`) — Chạy lệnh ẩn `-EncodedCommand` (`T1059.001`)
2. **TS-02** (`#216 Sliver C2`) — HTTPS Beacon kết nối điều khiển về Kali (`T1071.001`, `T1573.002`)
3. **TS-03** (`#215 Cobalt Strike TTP Sim`) — Tạo Named Pipe `\\.\pipe\msagent_demo` + HTTP beacon (`T1090.001`)
4. **TS-04** (`System Discovery via C2`) — Chạy `whoami`, `systeminfo`, `ipconfig`, `net user` từ phiên C2 (`T1082`)
5. **TS-05** (`#187 Scheduled Task Persistence`) — Tạo tác vụ `schtasks /create` bám trụ (`T1053.005`)

---

## 3. Phân công 5 Thành viên

| Person | Họ và tên | Vai trò | Nhiệm vụ cốt lõi | Thư mục làm việc |
| :---: | :--- | :--- | :--- | :--- |
| **01** | **Đinh Tiến Luân** | **Blue Team, Wazuh SIEM & SOAR Lead** | Dựng Wazuh SIEM trên Ubuntu VM, soi log Vòng 1, viết toàn bộ Custom Rules (`local_rules.xml`), test FP & bật SOAR Active Response. | `members/01-blue-siem-soar/` & `detection-rules/` |
| **02** | **Vũ Nhật Cường** | **Windows Victim & Telemetry Lead** | Dựng Windows 10/11 Victim (Sysmon + PS 4104 + 4698 + Wazuh Agent trỏ về Luân), snapshot sạch, chạy thao tác sạch test False Positive. | `members/02-windows-victim-telemetry/` |
| **03** | **Nguyễn Đức Mạnh** | **Red Team Attacker (Kali)** | Dựng Kali Linux + Sliver C2, thực thi chuỗi 5 bước `TS-01..05` ở Vòng 1 & Vòng 2, ghi timestamp chính xác. | `members/03-red-team-kali/` |
| **04** | **Lương Thị Phượng** | **Purple Playbook & Forensics Analyst** | Quản lý `TEST_MATRIX.md`, điều phối buổi chạy, đối chiếu L1/L2 Checks, TP/FP/BP & Containment theo PDF *SOC Playbook*, viết Chương 3–4 Báo cáo. | `members/04-purple-playbook-forensics/` & `scenarios/` |
| **05** | **Vũ Hoàng Anh** | **Coverage Matrix & Presentation Lead** | Chấm điểm độ phủ `0–3` Vòng 1 & Vòng 2, xuất 2 Heatmap trên MITRE ATT&CK Navigator, tổng hợp Báo cáo & Slide/Demo. | `members/05-coverage-matrix-report/`, `coverage-matrix/`, `docs/` |

---

## 4. Lộ trình Sprint (3 Tuần)

* **Sprint 1 (Tuần 1):** Dựng 3 máy Lab (Wazuh, Windows Victim, Kali) + nối mạng từ xa bằng [ZeroTier](members/01-blue-siem-soar/configs/ZEROTIER_GUIDE.md), Smoke Test log Sysmon/4104/4698 thông suốt → [sprints/sprint-1-lab-and-baseline.md](sprints/sprint-1-lab-and-baseline.md)
* **Sprint 2 (Tuần 2):** Chạy chuỗi tấn công Vòng 1 (Baseline), tìm Gap, Luân viết Custom Wazuh Rules & test FP → [sprints/sprint-2-attack-and-detection.md](sprints/sprint-2-attack-and-detection.md)
* **Sprint 3 (Tuần 3):** Bật SOAR Active Response trên Windows, Re-test Vòng 2, xuất Coverage Matrix (Before vs After), hoàn thiện Báo cáo & Demo → [sprints/sprint-3-matrix-and-report.md](sprints/sprint-3-matrix-and-report.md)

Bảng theo dõi tổng hợp: [sprints/SPRINT_BOARD.md](sprints/SPRINT_BOARD.md)

---

## 5. Quy tắc Git cho Nhóm 5 Người (Tránh Conflict)

1. **Không push thẳng lên `main`.** Mỗi người làm việc trên nhánh riêng (`feat/01-blue-sprint1`, `feat/02-victim-sprint1`, `feat/03-red-sprint1`, ...).
2. **Luôn kéo code mới nhất trước khi làm:** `git checkout main && git pull origin main && git checkout -b feat/<ten-nhanh>`
3. **Mỗi thành viên chỉ sửa trong thư mục `members/<ten-minh>/`** và các thư mục đầu ra được giao.
4. Push nhánh lên GitHub → tạo **Pull Request (PR)** → review rồi merge vào `main`.
5. **Tuyệt đối không push file VM (`.ova`, `.vmdk`), `.exe`, `.pcap` nặng hay khóa bí mật.**
