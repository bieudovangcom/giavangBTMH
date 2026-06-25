# Static GitHub Pages - Giá vàng Phú Quý

Bộ code static được tạo từ HTML nguồn Biểu Đồ Vàng, đã tối ưu để chạy trên GitHub Pages.

## File chính
- `index.html`

## Các phần đã fix
- Loại bỏ Cloudflare Rocket Loader, beacon, email decode và script động không cần thiết.
- Chuyển lazy image `data-src` sang `src` để ảnh hiển thị ngay trên GitHub Pages.
- Giữ SEO title, meta description, canonical, Open Graph, Twitter Card và JSON-LD schema.
- Giữ bố cục header, menu mobile, bảng giá vàng Phú Quý, biểu đồ, lịch sử giá, FAQ, tin tức và footer.
- Thêm JS tĩnh cho filter bảng, accordion FAQ, menu mobile, modal chart và biểu đồ SVG.

## Cách dùng
Upload toàn bộ nội dung thư mục này lên root repo GitHub Pages. File `index.html` phải nằm ở thư mục gốc.
