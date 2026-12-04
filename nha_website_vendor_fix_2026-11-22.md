# Yêu cầu chỉnh sửa website ngochoanganh.com.vn (gửi i-web)

Ngày: 22/11/2026 (bản dựng lại 04/12/2026)
Website: https://ngochoanganh.com.vn/

> Lưu ý: bản này dựng lại theo tin nhắn của bạn Linh (i-web). Nếu có mục khác ngoài 2 mục dưới, bổ sung vào cuối.

## 1. robots.txt và X-Robots-Tag cho trang quản trị

**Hiện trạng:** trang quản trị nằm ở `/i-web/`, nhưng robots.txt đang ghi `/iweb/` (sai đường dẫn).

**Cần làm:**
1. Sửa robots.txt đúng đường dẫn:
   ```
   User-agent: *
   Disallow: /i-web/
   Sitemap: https://ngochoanganh.com.vn/sitemap.xml
   ```
2. Đặt header `X-Robots-Tag: noindex, nofollow` cho toàn bộ `/i-web/*`, kể cả trang đăng nhập.
   - Apache (.htaccess): `<IfModule mod_headers.c>` + `Header set X-Robots-Tag "noindex, nofollow"` đặt trong thư mục `/i-web/`.
   - Nginx: `location /i-web/ { add_header X-Robots-Tag "noindex, nofollow" always; }`
3. Các trang công khai vẫn phải được lập chỉ mục bình thường (không đặt noindex toàn site).

**Kiểm tra:**
- `curl -sI https://ngochoanganh.com.vn/i-web/` có dòng `X-Robots-Tag: noindex, nofollow`.
- `curl -s https://ngochoanganh.com.vn/robots.txt` có `Disallow: /i-web/`.
- `curl -sI https://ngochoanganh.com.vn/` không có noindex.

## 2. Sitemap: lastmod

**Hiện trạng:** `lastmod` của một số bài không cập nhật theo lần sửa nội dung gần nhất.

**Cần làm:**
- Sửa cơ chế tạo sitemap để `lastmod` của từng URL lấy theo ngày sửa nội dung gần nhất của chính URL đó (không dùng ngày tạo sitemap, không dùng một ngày chung cho mọi URL).
- Định dạng W3C: `2026-11-22` hoặc `2026-11-22T10:00:00+07:00`.

**Kiểm tra:** sửa một bài, tải lại `https://ngochoanganh.com.vn/sitemap.xml`, `lastmod` của bài đó đổi theo.

## 3. llms.txt

Đặt file `llms.txt` tại `https://ngochoanganh.com.vn/llms.txt` (nội dung trong file `nha_llms_2026-11-22.txt`, anh Quin xác nhận các mục [XÁC NHẬN] trước khi đăng). Thêm đường dẫn này vào sitemap.

## Báo lại khi xong
Gửi anh Quin kết quả 3 lệnh kiểm tra ở mục 1 và ảnh chụp sitemap sau khi sửa.
