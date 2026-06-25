# GitHub Pages static build - Bieudovang BTMH

Bản static chuyển từ HTML gốc của trang Giá vàng Bảo Tín Mạnh Hải (BTMH).

## File chính
- `index.html`

## Các lỗi đã fix
- Xóa Cloudflare Rocket Loader/Beacon và `/cdn-cgi` gây lỗi trên GitHub Pages.
- Xóa dependency JS động như jQuery/lazyload/chart runtime bên ngoài.
- Chuyển `data-src` ảnh thành `src` để ảnh hiển thị ngay.
- Giữ nguyên SEO meta, canonical, OpenGraph, Twitter Card và JSON-LD.
- Dựng lại biểu đồ bằng SVG static từ dữ liệu nhúng trong source.
- Giữ mobile menu, FAQ accordion, lọc bảng, modal chart, nút xem thêm nội dung SEO.

## Dữ liệu biểu đồ
- Số điểm dữ liệu: 320
- Slug biểu đồ: `btmh-vang-kim-gia-bao-tu-quy-24k-999-9`
- Time range mặc định: `30d`
