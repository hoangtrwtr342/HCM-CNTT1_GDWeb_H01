# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:** Bùi Minh Hoàng
- **Lớp:** HCM-CNTT1
- **Link repository:** [Dán link GitHub repo của bạn vào đây]
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  [Dán link share cuộc trò chuyện vào đây]

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5: `img { width: 100%; height: 300px; }` | Ở mọi bề rộng màn hình (320px–1400px), ảnh bị ép kéo hết 100% chiều ngang và cố định chiều cao 300px nên bị méo, sai tỉ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` để ảnh không vượt khung chứa và giữ đúng tỉ lệ. |
| 2 | Dòng 22: `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ truy vấn này. Từ `768px` trở lên, header và khối `.stats` vẫn xếp dọc như điện thoại; riêng trong khoảng `768px–1023px`, khối thẻ vẫn chỉ hiện 1 thẻ/hàng thay vì 2 thẻ/hàng. | Thêm đơn vị `px` thành `@media (min-width: 768px)`. |
| 3 | Dòng 16 và dòng 22: `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Sai thứ tự mobile-first. Khi màn hình từ `1024px` trở lên, cả hai điều kiện đều đúng nhưng khối `768px` nằm sau sẽ ghi đè `.card { flex-basis: 23%; }` thành `48%`, khiến màn hình desktop chỉ hiện 2 thẻ/hàng thay vì 4 thẻ/hàng. | Đưa toàn bộ khối `@media (min-width: 768px)` lên trước khối `@media (min-width: 1024px)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358.8px | Không |
| 768px | 2 | 339.15px | Không |
| 1280px | 4 | 270.85px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo ở cả 3 mức bề rộng (390px, 768px, 1280px) đều khớp với yêu cầu Mục 4.7 về số thẻ mỗi hàng và không xuất hiện thanh cuộn ngang.
