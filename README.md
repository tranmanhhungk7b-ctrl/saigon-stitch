# SAIGON STITCH – website (V3)

Xưởng thêu theo yêu cầu tại Itami, Hyogo. Website 3 ngôn ngữ (日本語 / Tiếng Việt / English) với studio thiết kế thêu.

## Sửa giá
Mở `index.html`, tìm `window.SS_CONFIG` → mục `prices`:
- `tierYen`: tiền thêu theo kích thước (đang là giá mẫu)
- `tierSample` / `logoSample`: đổi thành `false` khi đã có giá thật
- `logoDesignYen`: phí thiết kế logo
- `products.jeans.bodyYen`: giá quần jean (null = cần báo giá)

Mỗi lần lưu thay đổi lên GitHub, Netlify sẽ tự cập nhật website.
