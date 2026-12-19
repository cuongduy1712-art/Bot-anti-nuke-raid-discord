# lfucker-anti

Bot Discord viết bằng Python 3 xử lý anti-nuke, anti-raid và anti-spam.

## Cấu trúc thư mục

- `main.py` — điểm khởi chạy bot
- `cogs/anti_nuke.py` — module chống phá hoại cấu hình/quyền/tài nguyên máy chủ
- `cogs/anti_guard.py` — module bảo vệ/giám sát bổ sung (ví dụ raid hoặc kiểm soát truy cập)
- `cogs/anti_spam.py` — module lọc spam
- `cogs/setup_commands.py` — lệnh cấu hình bot
- `utils/json_manager.py` — đọc/ghi dữ liệu cấu hình JSON
- `utils/helpers.py` — các hàm tiện ích dùng chung
- `requirements.txt` — danh sách gói Python cần cài
- `.env.example` — mẫu biến môi trường[cite: 1]

## Cài đặt

```bash
git clone <url-repo>
cd lfucker-anti

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
