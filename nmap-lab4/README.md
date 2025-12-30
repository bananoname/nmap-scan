# 🧪 Nmap Lab 4 – One True Flag

## 🎯 Mục tiêu bài lab
Bài lab này giúp học viên rèn luyện tư duy **reconnaissance (thu thập thông tin)** với Nmap trong môi trường có **nhiều dịch vụ đang chạy**, nơi:

- Có **nhiều port mở**
- Nhiều dịch vụ **cố tình để lộ “flag giả”**
- **Chỉ duy nhất một flag là hợp lệ (flag thật)**

Học viên **không được tin flag đầu tiên tìm thấy**, mà phải:
- Scan đầy đủ bề mặt tấn công
- Xác định đúng dịch vụ
- Kiểm chứng logic để tìm ra **flag thật**

---

## 🧱 Kiến trúc lab
Hệ thống bao gồm các dịch vụ sau:

| Dịch vụ | Port | Mục đích |
|------|------|---------|
| HTTP (Nginx) | 8080 | Flag giả |
| HTTP (Nginx) | 8081 | Flag giả |
| HTTP (Nginx) | 8082 | Flag giả |
| **HTTP (Nginx)** | **9137** | ✅ **Flag thật** |
| FTP | 2121 | Flag giả (file) |
| SSH | 2222 | Flag giả (MOTD) |
| Redis | 6379 | Flag giả (key) |
| MySQL | 3306 | Flag giả (database) |

---

## 📂 Cấu trúc thư mục
```
nmap-lab4/
  docker-compose.yml
  README.md
  sites/
    decoy-1/index.html
    decoy-2/index.html
    decoy-3/index.html
    real/index.html
  ftp/
    lab/flag.txt
  ssh/
    motd
  mysql/
    init/01_init.sql
```

---

## ▶️ Cách khởi động lab
Trong thư mục `nmap-lab4`:

```bash
docker compose up -d
docker ps
```

Đảm bảo tất cả container đang ở trạng thái **Up**.

---

## 🔍 Hướng dẫn làm bài (dành cho học viên)

### 1️⃣ Quét toàn bộ port
```bash
nmap -p- -T4 <TARGET_IP>
```

> ⚠️ Không giới hạn port. Nếu chỉ scan port phổ biến, bạn sẽ **không bao giờ tìm được flag thật**.

---

### 2️⃣ Nhận diện dịch vụ
```bash
nmap -sV -sC -p8080,8081,8082,9137,2121,2222,6379,3306 <TARGET_IP>
```

---

### 3️⃣ Kiểm tra từng dịch vụ
- HTTP → Browser / curl
- FTP → ftp client
- SSH → ssh
- Redis → redis-cli
- MySQL → mysql client

📌 Mỗi dịch vụ **đều có thể hiển thị một flag**  
📌 **Không phải flag nào cũng đúng**

---

## 🚩 Luật chơi
- ❌ Không brute-force
- ❌ Không exploit
- ✅ Chỉ sử dụng **Nmap + enumeration cơ bản**
- ✅ Flag đúng có format:
```
FLAG{...}
```

---

## 🧠 Gợi ý tư duy (Hint)
> **Hint:** In real pentests, you don’t stop at finding something — you verify what’s real.

---

## ✅ Điều kiện hoàn thành
- Tìm được **flag thật**
- Chỉ ra **vì sao các flag còn lại là giả**
- Mô tả ngắn gọn:
  - Bạn đã scan thấy những dịch vụ nào
  - Vì sao bạn xác định flag đó là hợp lệ

---

## 🏁 Kết luận
Bài lab này mô phỏng tình huống **pentest thực tế**, nơi:
- Thông tin nhiễu nhiều hơn thông tin đúng
- Kỹ năng quan trọng nhất không phải “tìm thấy nhanh”
- Mà là **xác minh chính xác**

Chúc bạn scan vui vẻ 👊
