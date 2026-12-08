# Ai Tattoo for Android

Site giới thiệu Ai Tattoo trên Google Play. Mở `index.html` trong trình duyệt để xem. Site dùng HTML, CSS và ảnh WebP cục bộ.

- **Cloudflare Pages** · Kết nối repo trong Workers & Pages. Chọn preset **None**, để trống build command và đặt output directory là `/`. Gắn tên miền ở Custom domains.
- **Vercel** · Import repo, chọn preset **Other**, để trống build command và đặt output directory là `.`. Gắn tên miền trong Settings → Domains.
- **Google Play** · Khai báo website nhà phát triển trên tên miền đã gắn. Kiểm tra tệp ở `https://<tên-miền>/app-ads.txt` và khai báo URL chính sách quyền riêng tư là `https://<tên-miền>/policies.html`.
- **Google Play Data safety** · Dùng `https://<tên-miền>/policies.html#delete-data` cho đường dẫn yêu cầu xoá dữ liệu.
