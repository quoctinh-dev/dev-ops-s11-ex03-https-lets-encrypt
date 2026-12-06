# Bài 3: Bảo mật bằng HTTPS với Let's Encrypt

## 1. Cài đặt Certbot và plugin Nginx trên Ubuntu
```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx

## 2. Cấp phát SSL tự động cho api.my-ecommerce.com
Bash
sudo certbot --nginx -d api.my-ecommerce.com

## 3. Cấu hình HTTPS (Port 443) và Redirect HTTP sang HTTPS
Xem chi tiết tại file api-ecommerce-https.conf. Hai chỉ thị khai báo chứng chỉ và khóa riêng tư trên cổng 443:

ssl_certificate /etc/letsencrypt/live/api.my-ecommerce.com/fullchain.pem;

ssl_certificate_key /etc/letsencrypt/live/api.my-ecommerce.com/privkey.pem;

## 4. Tự động gia hạn chứng chỉ (hạn 90 ngày)
Kiểm tra systemd timer mặc định và chạy thử gia hạn:

Bash
sudo systemctl status certbot.timer
sudo certbot renew --dry-run
Hoặc thêm cronjob (sudo crontab -e) để kiểm tra gia hạn hằng ngày lúc 02:30 và reload Nginx khi có cập nhật:

Đoạn mã
30 2 * * * /usr/bin/certbot renew --quiet --deploy-hook "systemctl reload nginx"

