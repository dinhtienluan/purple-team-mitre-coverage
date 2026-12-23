# Nhật ký Thao tác Sạch (Test False Positive) — Person 02 (Nguyễn Đức Mạnh)

Dùng ở Sprint 2 để phối hợp với **01 (Đinh Tiến Luân)** chứng minh các Custom Rules mới **không báo động giả (False Positive = 0)** khi người dùng làm việc bình thường.

| Thời gian (UTC+7) | Thao tác sạch đã thực hiện trên Windows Victim | Mục đích test cho Rule nào | Kết quả trên Wazuh (Luân xác nhận) |
| :--- | :--- | :--- | :--- |
| `HH:MM:SS` | Mở PowerShell gõ `Get-Date; Get-Service` | Rule `100101` (TS-01) | `[Không nổ Alert giả]` |
| `HH:MM:SS` | Mở trình duyệt truy cập HTTPS bình thường | Rule `100102` (TS-02) | `[Không nổ Alert giả]` |
| `HH:MM:SS` | Mở CMD gõ `whoami` và `ipconfig` | Rule `100104` (TS-04) | `[Không nổ Alert giả]` |
