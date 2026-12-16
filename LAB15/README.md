# LAB 6 (Nộp mục LAB 15): An toàn mạng và Giám sát hệ thống

* **Họ và tên:** Phạm Gia Bảo
* **MSSV:** 1150080043
* **Lớp:** 11_DH_CNPM1
* **Học phần:** Thực hành Bảo mật thông tin nâng cao
* **Ngày thực hành:** 16/12/2026
* **Kho lưu trữ:** https://github.com/GBboiz/LAB_AT_BMHTTT/tree/main/LAB15
* **Video minh chứng:** https://youtu.be/kz28P93DxD8

---

## 1. Môi trường thực hành

* **Hệ điều hành:** Linux Mint (Kernel `7.0.0-43-generic`)
* **Ngôn ngữ & Môi trường ảo:** Python `3.12.3` (`.venv`)
* **Công cụ lập trình:** Visual Studio Code
* **Thư viện phụ thuộc:** `scapy 2.8.0`, `requests 2.34.2`, `psutil 7.2.2`, `python-telegram-bot 22.8`, `tkinter`
* **Giao diện mạng kiểm thử:** `lo` (Loopback), `eno1` (LAN cục bộ)

---

## 2. Cấu trúc thư mục nộp bài

* `LAB15/`
  * `README.md` — Tài liệu mô tả và báo cáo tóm tắt bài thực hành
  * `requirements.txt` — Danh sách các thư viện Python cần thiết
  * `hello.py` — Chương trình kiểm tra nhập/xuất cơ bản
  * `python_co_ban.py` — Ôn tập biến, cấu trúc rẽ nhánh, vòng lặp, hàm, từ điển và ngoại lệ
  * `kiem_tra_moi_truong.py` — Kiểm tra phiên bản Python, thư viện và giao diện loopback `lo`
  * `webserver/` — **Bài 01:** Xây dựng HTTP Web Server qua 3 bậc (`webserver_b1.py`, `webserver_b1_loi.py`, `webserver.py`, `webserver-html.py`, `index.html`, `admin.html`)
  * `netscanner/` — **Bài 02:** Truy vấn ARP xác định địa chỉ MAC của Gateway (`network_scanner.py`)
  * `netcapture/` — **Bài 03:** Bắt gói tin TCP trên giao diện loopback `lo` (`network_capture.py`)
  * `portscanner/` — **Bài 04:** Kiểm tra trạng thái mở/đóng của cổng mạng (`port_scanner.py`)
  * `icmp/` — **Bài 05:** Lắng nghe gói ICMP từ lệnh ping và chỉnh sửa bản sao ngoại tuyến (`icmp_listen.py`, `icmp_change.py`)
  * `monitor/` — **Bài 06:** Thu thập tài nguyên hệ thống, ghi log và tạo thông báo giám sát (`monitor_b1.py`, `monitor.py`, `get_chat_id.py`, `send_test.py`, `monitor-bot.py`, `monitor-bot-offline.py`, `monitor-bot-offline-disk.py`)
  * `mo_rong/` — **Bài tập mở rộng:** Giao diện đồ họa Tkinter kiểm tra trạng thái cổng (`port_gui.py`)

---

## 3. Chi tiết kết quả thực hiện từng bài

### Bài 01: Tạo Web Server qua ba bậc và xử lý lỗi thụt lề
* **Bậc 1 (`webserver/webserver_b1.py`):** Khởi tạo `HTTPServer` lắng nghe tại `http://127.0.0.1:8080`, trả về mã `200` với kiểu nội dung `text/plain; charset=utf-8` và chuỗi `"Hello, this is a simple web server!"`.
* **Thử nghiệm lỗi thụt lề (`webserver/webserver_b1_loi.py`):** Khi đẩy dòng `body` thẳng hàng với `def do_GET(self):`, Python báo lỗi `IndentationError: expected an indented block after function definition on line 8`. Sau khi thụt lề lại đúng 4 dấu cách, dịch vụ khởi chạy bình thường.
* **Bậc 2 (`webserver/webserver.py`):** Phân nhánh phản hồi theo `self.path` kèm header `Content-Length`: đường dẫn `/` và `/admin` trả mã `200`, đường dẫn `/missing` trả mã `404` (`Page not found`).
* **Bậc 3 (`webserver/webserver-html.py`):** Đọc tệp `index.html` và `admin.html` từ ổ đĩa với kiểu `text/html; charset=utf-8`, hiển thị tiếng Việt có dấu đầy đủ và cập nhật nội dung ngay khi chỉnh sửa thẻ `<h1>`.

### Bài 02: Đối chiếu IP và MAC của Gateway
* Thực thi `netscanner/network_scanner.py` với quyền `sudo` trên giao diện `eno1` (IP máy cục bộ `172.29.141.203`).
* Gói tin quảng bá `Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst="172.29.141.1")` nhận được phản hồi xác nhận địa chỉ MAC của Gateway `172.29.141.1` là `00:00:0c:9f:f0:8d` (hãng sản xuất `Cisco Systems, Inc`).
* Đối chiếu với bảng láng giềng hệ thống qua lệnh `ip neigh show` ghi nhận dòng `172.29.141.1 dev eno1 lladdr 00:00:0c:9f:f0:8d REACHABLE` trùng khớp hoàn toàn.

### Bài 03: Bắt gói TCP trên giao diện Loopback
* Chạy `netcapture/network_capture.py` lắng nghe trên card `lo` với bộ lọc `tcp and port 8080 and host 127.0.0.1` khi truy cập `http://127.0.0.1:8080/admin`.
* Ghi nhận đầy đủ quá trình bắt tay 3 bước TCP trên cặp cổng `50218 <-> 8080`:
  * **Bước 1 (`SYN`):** `127.0.0.1:50218 -> 127.0.0.1:8080 Flags=S Len=74`
  * **Bước 2 (`SYN+ACK`):** `127.0.0.1:8080 -> 127.0.0.1:50218 Flags=SA Len=74`
  * **Bước 3 (`ACK`):** `127.0.0.1:50218 -> 127.0.0.1:8080 Flags=A Len=66`
  * Tiếp theo là các gói truyền dữ liệu HTTP (`Flags=PA`) và đóng kết nối (`Flags=FA`).

### Bài 04: Kiểm tra trạng thái cổng trước và sau khi dừng Server
* Chạy `portscanner/port_scanner.py` kiểm tra kết nối TCP tới 3 cổng `[80, 443, 8080]` trên `127.0.0.1`:
  * **Khi Web Server đang bật:** Cổng `80` và `443` báo `CLOSED (refused)`, cổng `8080` báo `OPEN`.
  * **Sau khi dừng Web Server (`Ctrl + C`):** Cổng `8080` chuyển sang trạng thái `CLOSED (refused)`.

### Bài 05: Quan sát Ping và chỉnh sửa bản sao ICMP ngoại tuyến
* **Bắt gói thật (`icmp/icmp_listen.py`):** Lắng nghe trên card `lo` khi chạy `ping -c 3 127.0.0.1`, thu được gói `Echo Request` (`Type=8`, `Code=0`, `ID=56414`, `Seq=1`) và lưu vào `icmp_original.pcap`.
* **Chỉnh sửa bản sao (`icmp/icmp_change.py`):** Thay đổi payload 56 byte mặc định thành `b'LAB6_MODIFIED'` (13 byte) hoàn toàn ngoại tuyến. Sau khi xóa trường `len` và hai trường `chksum` cũ để Scapy tính lại, gói tin mới có độ dài IPv4 `len = 41` byte, `chksum = 0xed15` (lớp IP) và `chksum = 0x80b` (lớp ICMP), xuất ra `icmp_modified.pcap (not transmitted)`.

### Bài 06 và Bài tập mở rộng: Giám sát hệ thống
* **Ghi nhật ký (`monitor/monitor.py`):** Thu thập 3 mẫu thông số tài nguyên cách nhau 10 giây vào tệp `system_monitor.log` cùng 5 tiến trình đầu tiên (`systemd`, `kthreadd`, `pool_workqueue_release`, `kworker/R-rcu_gp`, `kworker/R-sync_wq`).
* **Mở rộng chỉ số ổ đĩa (`monitor/monitor-bot-offline-disk.py`):** Bổ sung chỉ số sử dụng ổ đĩa (`Disk: 15.7%`) vào định dạng bản tin giám sát cục bộ định kỳ.

---

## 4. Bảng tổng hợp kết quả kiểm thử

| Bài / Module | Dữ liệu & Tham số đầu vào | Kết quả đầu ra ghi nhận thực tế | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Môi trường (`kiem_tra_moi_truong.py`)** | Python `3.12.3` (`.venv`), Linux Mint | 4 thư viện `[OK]`, nhận diện card loopback `lo` | **PASS** |
| **Bài 01: Web Server (3 bậc)** | `127.0.0.1:8080` (`/`, `/admin`, `/missing`) | Trả đúng mã HTTP `200`, `404`, sửa thẻ `<h1>`, xử lý `IndentationError` | **PASS** |
| **Bài 02: ARP Gateway (`network_scanner.py`)** | Card `eno1`, Gateway `172.29.141.1` | MAC `00:00:0c:9f:f0:8d` (`Cisco Systems, Inc`), khớp `ip neigh show` | **PASS** |
| **Bài 03: Bắt gói TCP (`network_capture.py`)** | Card `lo`, cổng `50218 <-> 8080` | Bắt đủ bắt tay 3 bước `Flags=S`, `Flags=SA`, `Flags=A` và gói HTTP | **PASS** |
| **Bài 04: Quét cổng (`port_scanner.py`)** | `127.0.0.1` cổng `[80, 443, 8080]` | Cổng `8080` chuyển từ `OPEN` sang `CLOSED (refused)` khi dừng server | **PASS** |
| **Bài 05: ICMP PCAP (`icmp_listen / change`)** | `ping -c 3 127.0.0.1`, payload `LAB6_MODIFIED` | Bắt gói `Type=8`, sửa bản sao `len=41`, tính lại `chksum` (`0xed15`/`0x80b`) | **PASS** |
| **Bài 06 & Mở rộng (`monitor.py` / `disk`)** | Thu thập 3 mẫu tài nguyên trên Linux Mint | Ghi đủ 3 mẫu vào `system_monitor.log`, xuất bản tin kèm `Disk: 15.7%` | **PASS** |

---

## 5. Dữ liệu 3 mẫu giám sát ghi nhận từ `system_monitor.log`

| Mẫu giám sát | Thời gian | CPU | Memory | Disk | Network Sent (bytes) | Network Recv (bytes) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Sample 1** | `2026-12-16 14:24:40` | `23.8%` | `77.6%` | `15.7%` | `76,457,617` | `746,435,341` |
| **Sample 2** | `2026-12-16 14:24:51` | `16.3%` | `72.0%` | `15.7%` | `76,539,924` | `746,506,078` |
| **Sample 3** | `2026-12-16 14:25:02` | `8.3%` | `71.3%` | `15.7%` | `76,650,838` | `746,544,393` |

---

## 6. Hướng dẫn khởi chạy trên Linux Mint

* **Bước 1 — Thiết lập môi trường ảo và cài thư viện:**
  * `python3 -m venv .venv`
  * `./.venv/bin/pip install -r requirements.txt`
  * `./.venv/bin/python kiem_tra_moi_truong.py`
* **Bước 2 — Khởi chạy Web Server (Bậc 3):**
  * `./.venv/bin/python webserver/webserver-html.py`
* **Bước 3 — Chạy các công cụ phân tích mạng (sử dụng `sudo` cho raw socket):**
  * `sudo ./.venv/bin/python netscanner/network_scanner.py`
  * `sudo ./.venv/bin/python netcapture/network_capture.py`
  * `sudo ./.venv/bin/python icmp/icmp_listen.py`
  * `./.venv/bin/python icmp/icmp_change.py`
* **Bước 4 — Chạy giám sát hệ thống và giao diện quét cổng:**
  * `./.venv/bin/python monitor/monitor.py`
  * `./.venv/bin/python monitor/monitor-bot-offline-disk.py`
  * `./.venv/bin/python mo_rong/port_gui.py`

> **Lưu ý bảo mật:** Không đưa tệp nhật ký (`.log`), tệp bắt gói (`.pcap`), token bot Telegram hoặc Chat ID cá nhân lên kho lưu trữ công khai.
