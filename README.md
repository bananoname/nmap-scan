# Nmap Labs

Bốn bài lab Docker để luyện quét cổng và nhận diện dịch vụ bằng Nmap.

| Lab | Nội dung | Cổng trên máy host |
|---|---|---|
| `nmap-lab` | Dịch vụ cơ bản: FTP, SSH, DVWA, MySQL | 21, 21100–21110, 2222, 8080, 3306 |
| `nmap-lab2` | Dịch vụ có CVE: vsftpd 2.3.4 (CVE-2011-2523), Shellshock (CVE-2014-6271), DVWA | 2121, 6200, 8081, 8080 |
| `nmap-lab3` | vsftpd 2.3.4, DVWA, WebGoat, SSH | 2121, 8080, 8081, 2222 |
| `nmap-lab4` | Nhiều flag giả, chỉ một flag thật. Xem [hướng dẫn riêng](nmap-lab4/README.md) | nhiều cổng, tự quét để tìm |

`zip/nmap-scan.tar.gz` là bản đóng gói của các lab.

## Chạy

```bash
cd nmap-lab            # hoặc nmap-lab2, nmap-lab3, nmap-lab4
docker compose up -d
nmap -sV -sC -p- 127.0.0.1
docker compose down
```

Các lab dùng trùng cổng, nên chạy **từng lab một**.

> Các container cố ý có lỗ hổng và mật khẩu yếu. Chỉ chạy trên máy lab, không mở ra Internet.
