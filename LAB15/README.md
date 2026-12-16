
# LAB 6 (Nộp mục LAB 15): An toàn mạng và Giám sát hệ thống

- **Họ và tên:** Phạm Gia Bảo
- **MSSV:** 1150080043
- **Lớp:** 11_DH_CNPM1
- **Học phần:** Thực hành Bảo mật thông tin nâng cao
- **Ngày thực hành:** 16/12/2026
- **Video demo:** https://youtu.be/kz28P93DxD8

---

## 1. Môi trường thực hành

- **Hệ điều hành:** Linux Mint (Kernel `7.0.0-43-generic`)
- **Ngôn ngữ & Môi trường ảo:** Python `3.12.3` (`.venv`)
- **Thư viện sử dụng:** `scapy 2.8.0`, `requests 2.34.2`, `psutil 7.2.2`, `python-telegram-bot 22.8`, `tkinter`
- **Giao diện mạng kiểm thử:** `lo` (Loopback), `eno1` (LAN cục bộ)

---

## 2. Cấu trúc thư mục nộp bài

```text
LAB15/
├── README.md
├── requirements.txt
├── hello.py
├── python_co_ban.py
├── kiem_tra_moi_truong.py
├── webserver/
│   ├── webserver_b1.py
│   ├── webserver_b1_loi.py
│   ├── webserver.py
│   ├── webserver-html.py
│   ├── index.html
│   └── admin.html
├── netscanner/
│   └── network_scanner.py
├── netcapture/
│   └── network_capture.py
├── portscanner/
│   └── port_scanner.py
├── icmp/
│   ├── icmp_listen.py
│   └── icmp_change.py
├── monitor/
│   ├── monitor_b1.py
│   ├── monitor.py
│   ├── get_chat_id.py
│   ├── send_test.py
│   ├── monitor-bot.py
│   ├── monitor-bot-offline.py
│   └── monitor-bot-offline-disk.py
└── mo_rong/
    └── port_gui.py
