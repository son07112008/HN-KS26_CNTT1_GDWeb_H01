# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:*Hoàng Ngọc Sơn*
- **Lớp:*CNTT1*
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):*ChatGPT*
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [*] Ảnh co giãn
- [*] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [*] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file `ai_goi_y.css`)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 3: `height: 300px` | Ảnh có tỉ lệ gốc khác tỉ lệ khung 300px sẽ bị kéo méo ở cả mobile và desktop. | Dùng `height: auto`; nếu cần ảnh đồng đều thì dùng `aspect-ratio` kết hợp `object-fit: cover`. |
| 2 | Dòng 12: `.card { flex-basis: 25%; }` trong breakpoint 1024px | Bốn thẻ chiếm đủ 100% chiều rộng trước khi tính khoảng cách `gap`; cộng thêm gap khiến thẻ bị đẩy xuống hàng, có thể chỉ còn 3 thẻ ở hàng đầu. | Tính cả gap: `flex-basis: calc((100% - 3rem) / 4)`. |
| 3 | Dòng 6: `.header-inner { flex-direction: column; }` | `flex-direction` không có tác dụng nếu `.header-inner` chưa được khai báo `display: flex` trong CSS chính; header có thể không xếp dọc như mong muốn. | Khai báo `display: flex` trong `.header-inner`, sau đó đặt `flex-direction: column` mặc định và đổi thành `row` từ 768px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | 2 | 171 | Không |
| 768px | 3 | 234.67 | Không |
| 1280px | 4 | 263 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch ở ba kích thước kiểm tra: CSS dùng `calc()` để trừ khoảng cách `gap` trước khi chia chiều rộng cho số cột, đồng thời ảnh co giãn theo khung chứa nên không tạo cuộn ngang.
