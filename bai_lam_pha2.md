# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:**ĐỖ Trung Kiên
- **Lớp:**CNTT2
- **Link repository:**https://github.com/kiend4622-coder/HN-K26--CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px
link cuộc nói chuyện: https://share.gemini.google/U07kKBPU585n
## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Mọi bề rộng (`320px–1400px`): ảnh bị ép cứng chiều cao `300px`, méo hoặc cắt/bóp tỉ lệ thay vì co giãn giữ tỉ lệ. | Đổi thành `img { max-width: 100%; height: auto; }`. |
| 2 | `@media (min-width: 768) { .card { flex-basis: 48%; } }` | Từ `768px` trở lên (đặc biệt `768px–1023px` và `>= 1200px`): thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối, `.card` không áp dụng `flex-basis: 48%`. | Đổi thành `@media (min-width: 768px)` (và bổ sung quy tắc gốc/flex cho `.cards`/`.card` nếu cần). |
| 3 | `.layout { flex-direction: row; }` và `@media (min-width: 1024px) { .layout { flex-direction: column; } }` | Ngược mobile-first ở mọi mốc: dưới `1024px` dễ bị xếp ngang/tràn cuộn ngang; từ `1024px` trở lên lại xếp dọc thay vì cùng hàng với `.sidebar` rộng `280px`. | Đặt quy tắc gốc `.layout { flex-direction: column; }` (và `.sidebar { width: 100%; }`), rồi ở `@media (min-width: 1024px)` đặt `.layout { flex-direction: row; }` và `.sidebar { width: 280px; }`. |
link cuộc nói chuyện: https://share.gemini.google/ubY92BZUDCXB

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 1 | 691 | Không |
| 1280px | 1 | 713 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Từ `768px` và `1280px` chỉ có **1 thẻ/hàng** (thay vì 2 thẻ với `flex-basis: 48%`) vì `@media (min-width: 768)` thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối quy tắc cho `.card`. Ngoài ra, bố cục `.layout` cũng lệch so với Mục 4.7 do quy tắc gốc và `@media (min-width: 1024px)` đảo hướng `flex-direction` (và thiếu `display: flex` / `flex-wrap` ở bản CSS lỗi).
link cuộc nói chuyện: https://share.gemini.google/ubY92BZUDCXB

