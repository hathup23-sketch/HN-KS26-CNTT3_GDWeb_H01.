# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**Phạm Thị Thu Hà
- **Lớp:**CNTT3
- **Link repository:**https://github.com/hathup23-sketch/HN-KS26-CNTT3_GDWeb_H01..git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/sFQnmedG1Zcm

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x ] Ảnh co giãn
- [ x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [ x] Header xếp dọc dưới 768px, một hàng từ 768px
- [ x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | img { width: 100%; height: 300px; }|Ở mọi bề rộng (đặc biệt trên điện thoại 390px và màn hình lớn 1280px), ảnh bị kéo giãn và ép cứng chiều cao 300px, làm méo/vỡ tỉ lệ ảnh (vi phạm yêu cầu giữ tỉ lệ). | img { max-width: 100%; height: auto; }|
| 2 | @media (min-width: 1024px) đặt trước @media (min-width: 768px)|Sai thứ tự mobile-first (truy vấn nhỏ phải đặt trước). Khi màn hình từ 1024px trở lên, cả hai điều kiện đều đúng nên quy tắc 768px viết sau sẽ ghi đè lên 1024px, khiến khối thẻ chỉ còn 2 thẻ/hàng (flex-basis: 48%) thay vì 4 thẻ/hàng. | Đưa khối @media (min-width: 768px) lên trước @media (min-width: 1024px)|
| 3 |@media (min-width: 768)|Thiếu đơn vị px nên trình duyệt bỏ qua toàn bộ khối @media này. Hậu quả là từ 768px trở lên, header và khối .stats vẫn xếp dọc, thẻ vẫn chỉ có 1 thẻ/hàng như trên điện thoạ | Thêm đơn vị px:@media (min-width: 768px)   |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 |Khoảng 390px (bằng 100% khung chứa; nếu có padding/border của .container thì sẽ nhỏ hơn tương ứng)| Không|
| 768px |2 |Khoảng 368px (tức 48% của 768px) |Không |
| 1280px |3 | Khoảng 294px (tức 23% của 1280px)|Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
