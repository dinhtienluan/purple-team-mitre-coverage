# Hướng Dẫn Nối Mạng Từ Xa Bằng ZeroTier (Cho Cả 3 Máy Ảo)

Vì **01 (Luân)**, **02 (Cường)** và **03 (Mạnh)** ở 3 mạng Wi-Fi khác nhau, cả nhóm dùng **ZeroTier** cài **bên trong 3 máy ảo** (card mạng VirtualBox/VMware giữ nguyên **`NAT`** mặc định).

> **Không dùng Radmin VPN** vì không hỗ trợ Linux (Ubuntu Server & Kali Linux).

---

## Bước 1: Person 01 (Đinh Tiến Luân) tạo phòng mạng ZeroTier
1. Truy cập `https://my.zerotier.com/` → đăng ký/đăng nhập miễn phí.
2. Bấm **Create A Network**.
3. Copy mã **Network ID** (16 ký tự) và gửi vào nhóm cho **Cường (02)** & **Mạnh (03)**.

---

## Bước 2: Cài & Join Network ID bên trong từng máy ảo

### 1. Person 01 — Đinh Tiến Luân (Ubuntu Server VM — Wazuh)
```bash
curl -s https://install.zerotier.com | sudo bash
sudo systemctl enable --now zerotier-one
sudo zerotier-cli join <NETWORK_ID>
```

### 2. Person 02 — Vũ Nhật Cường (Windows 10/11 Victim VM)
1. Tải & cài **ZeroTier One** cho Windows tại `https://www.zerotier.com/download/`.
2. Chuột phải biểu tượng ZeroTier ở góc dưới bên phải → **Join New Network...** → dán `<NETWORK_ID>` → bấm **Join**.
3. *(Cho phép `ping` từ máy khác mà vẫn giữ Windows Firewall BẬT cho SOAR)* — mở PowerShell **Administrator** chạy:
   ```powershell
   Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
   ```

### 3. Person 03 — Nguyễn Đức Mạnh (Kali Linux VM)
```bash
curl -s https://install.zerotier.com | sudo bash
sudo systemctl enable --now zerotier-one
sudo zerotier-cli join <NETWORK_ID>
```

---

## Bước 3: Duyệt máy & Ghi lại 3 IP ZeroTier
1. **Luân (01)** mở lại `my.zerotier.com` → mục **Members** → tick ô **Auth?** cho cả 3 máy.
2. Đặt tên ghi chú cho dễ phân biệt: `Wazuh-Luan`, `WinVictim-Cuong`, `Kali-Manh`.
3. Chờ ~30 giây để ZeroTier cấp dải IP ảo chung (ví dụ `10.147.20.x`) rồi điền vào bảng dưới *(chỉ ghi IP nội bộ ảo, không ghi mật khẩu)*:

| Máy | Phụ trách | IP ZeroTier (`Managed IPs`) |
| :--- | :--- | :--- |
| **Wazuh SIEM Server** | 01 — Đinh Tiến Luân | `10.x.x.x` |
| **Windows 10/11 Victim** | 02 — Vũ Nhật Cường | `10.x.x.x` |
| **Kali Linux Attacker** | 03 — Nguyễn Đức Mạnh | `10.x.x.x` |

---

## Bước 4: Kiểm tra thông mạng & Port
* Ping chéo: `ping <IP_ZeroTier_may_kia>`
* Kiểm tra port từ máy **Cường (`02`)** sang **Luân (`01`)** sau khi Wazuh chạy:
  ```powershell
  Test-NetConnection <IP_ZeroTier_Wazuh> -Port 1515
  Test-NetConnection <IP_ZeroTier_Wazuh> -Port 1514
  Test-NetConnection <IP_ZeroTier_Wazuh> -Port 443
  ```
* Kiểm tra port từ máy **Cường (`02`)** sang **Mạnh (`03`)** khi bật Sliver HTTPS listener:
  ```powershell
  Test-NetConnection <IP_ZeroTier_Kali> -Port 443
  ```
