# shop.luuvantuan.com

Trang bán hàng của Lưu Văn Tuấn: HTML, CSS, JS thuần, không cần bước dựng. Sửa thẳng ở đây, tăng số `?v=` trong index.html rồi đẩy `main`.
Máy chủ (hàm SQL td_shop_xem, td_shop_dat) nằm ở repo riêng tu-dong.
Kho này công khai: không để khoá, token, dữ liệu khách.
Logo: icon "Shop LVT" (mái hiên + LVT trên nền xanh #1f5a3a), cùng hình với nút Shop ở trang học. Nằm trong index.html (`#logo`), `logo.svg`, `icon.svg`, `icon-180.png`, `chia-se.png` (ảnh hiện khi gửi link). Đổi logo thì đổi cả năm chỗ.
Bản thử: thêm `?thu=<khoá>` vào link. Khoá nằm trong bảng `td_shop_thu` trên Supabase, KHÔNG ghi vào kho này. Bản thử hiện thêm hàng mẫu (slug `mau-…`, ảnh ở `mau/`), không nạp GTM hay pixel.
