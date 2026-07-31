# SteganoFable — Giấu chữ trong ảnh

Giấu một đoạn văn bản vào bên trong tấm ảnh bằng kỹ thuật LSB (least significant
bit): thay đổi bit cuối của từng điểm ảnh để nhét nội dung vào mà mắt thường không
thấy khác biệt. Người nhận mở đúng app này lên là trích lại được chữ. Toàn bộ chạy
trong trình duyệt, ảnh không rời khỏi máy.

Cả app gói gọn trong **một file `index.html` duy nhất** — không cần cài đặt, mở
bằng trình duyệt là dùng được.

## Cách dùng

- **Giấu:** chọn ảnh, gõ nội dung cần giấu, app tạo ra ảnh mới trông y hệt nhưng
  đã chứa chữ bên trong. Tải ảnh đó về.
- **Trích:** mở ảnh đã giấu bằng app, app đọc ngược ra đoạn chữ.
- Nội dung lưu theo UTF-8 nên tiếng Việt có dấu vẫn đúng. Có dấu kết thúc riêng để
  biết chỗ nào hết chữ.

Lưu ý: ảnh nên xuất ra định dạng không nén mất dữ liệu (PNG). Nếu ảnh bị nén lại
(ví dụ tải qua mạng xã hội) thì phần chữ giấu có thể hỏng.

## Chạy

Mở thẳng `index.html` bằng trình duyệt, hoặc đưa lên GitHub Pages để dùng qua web.

## Liên hệ

- Facebook: https://www.facebook.com/thien.phuc.450676/
- Telegram: https://t.me/Benedetta24k
