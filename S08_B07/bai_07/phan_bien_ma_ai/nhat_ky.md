# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: ...
Lớp: ...

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ 20rem tính cả đệm và viền | Script mục `css_reset`; ngăn Computed ghi `box-sizing: border-box` |
| `body { font-size: 1rem; line-height: 1.6; color: #1f2a30; background-color: #f4f8f9; }` (`css/style.css`, dòng 8 đến 14) | Giữ | Khớp phông, cỡ, dòng cao, chữ và nền trang trong bảng thiết kế | Ngăn Computed ghi `font-size: 16px`, `line-height: 25.6px`, `color: rgb(31, 42, 48)`, `background-color: rgb(244, 248, 249)` |
| `.site-header { position: sticky; top: 0; z-index: 10; ... }` (`css/style.css`, dòng 17 đến 24) | Sửa | Cần neo đúng vào mép trên khi cuộn và đứng trên thẻ; thiếu `top: 0` làm chiều năng sticky không đủ rõ | Đo sau khi cuộn ở 390 px: `position: sticky`, `top: 0px`, `z-index: 10`; phần đầu trang luôn nằm trên và không che phần đầu khi mới mở |
| `.intro { padding: 1.5rem 1.25rem; border-radius: 12px; background-color: #e1f0f2; }` (`css/style.css`, dòng 45 đến 49) | Giữ | Đệm, bo góc và nền phần giới thiệu khớp bảng màu/thành phần | Ngăn Computed/hình hộp ghi đệm 24px theo chiều dọc, 20px theo chiều ngang, nền `rgb(225, 240, 242)` |
| `.product-card { position: relative; width: 20rem; ... }` (`css/style.css`, dòng 59 đến 68) | Sửa | Đổi thẻ thành điểm neo cho nhãn và bỏ chiều cao cố định để nội dung cốc/sản phẩm không bị tràn hoặc che | Hình hộp thẻ rộng 320px ở 390 px; `height: auto` và `position: relative`; không còn `height: 352px` ép nội dung |
| `.badge { position: absolute; top: 0.75rem; right: 0.75rem; ... }` (`css/style.css`, dòng 96 đến 106) | Sửa | Nhãn phải neo trong từng thẻ; neo tuyệt đối theo thẻ thay vì theo danh sách tránh hai nhãn chồng sai vị trí | Ngăn Computed ghi `position: absolute`, `top: 12px`, `right: 12px` cho hai thẻ có nhãn; số đo hai thẻ ở 390 px không chồng nhãn |
| `.product-name { font-size: 1.125rem; color: #11606b; }` (`css/style.css`, dòng 70 đến 74) | Giữ | Cỡ và màu tên sản phẩm khớp yêu cầu | Script mục `co_chu_rem`/`mau_hex` đạt; Computed ghi `font-size: 18px`, `color: rgb(17, 96, 107)` |
| `.price-old`, `.price`, `.product-desc` (`css/style.css`, dòng 76 đến 94) | Giữ | Gạch ngang giá gốc, màu chữ phụ và giá cam đất/đậm đúng bảng thiết kế | Ngăn Computed ghi `text-decoration-line: line-through`, `font-size: 15px/18px`, màu `rgb(79, 93, 99)` và `rgb(194, 65, 12)` |
| `footer { width: 90%; margin: 2rem auto 0; ... }` (`css/style.css`, dòng 108 đến 114) | Giữ | Chân trang rộng 90%, giữa và có màu chữ phụ/cỡ chữ yêu cầu | Hình hộp chân trang rộng 90% viewport tương ứng ở 390 px và 1280 px; Computed ghi `font-size: 14px`, màu `rgb(79, 93, 99)` |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| Nguồn neo nhãn sai: `.badge` và `.product-card` (`css/style.css`, dòng 59 đến 68, 96 đến 106) | Không thấy; script không đo vị trí tuyệt đối theo thẻ | Không thấy; mã CSS/HTML hợp lệ | Thấy: trước sửa badge neo theo `.product-list`; sau sửa đã neo theo `.product-card` | Thấy: hai nhãn SALE phải nằm trong từng thẻ ở cả hai chế độ, sau sửa đã không chồng |
| Chiều cao thẻ cố định và khả năng tràn: `.product-card` (`css/style.css`, dòng 59 đến 68) | Không thấy; script không đo nội dung thực tế | Không thấy; không phải lỗi cú pháp | Thấy: quy tắc `height: 22rem` tạo giới hạn; sau sửa bỏ quy tắc để dùng `height: auto` | Thấy: có cuộn hết trang ở 390 px và 1280 px; mô tả cốc phải không bị che |
| Thiếu `top: 0` cho phần đầu sticky (`css/style.css`, dòng 17 đến 24) | Không thấy rõ; script không kiểm vị trí thật khi cuộn | Không thấy; không phải cảnh báo HTML/CSS | Thấy và đã sửa: `position: sticky` nhưng thiếu neo dọc | Thấy: sau sửa phần đầu có thể ghim tại mép trên và đứng trên thẻ khi cuộn |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: ...
- Đề xuất tôi giữ, và cách tôi kiểm chứng: ...
- Đề xuất tôi loại, và vì sao: ...
