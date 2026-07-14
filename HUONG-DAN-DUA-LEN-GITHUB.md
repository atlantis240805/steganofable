# Đưa app SteganoFable lên GitHub Pages

App chỉ gồm **1 file duy nhất**: `index.html`. Không cần cài đặt gì, chỉ cần tải file này
lên GitHub và bật Pages. Làm theo 7 bước bằng chuột trên web (không cần gõ lệnh):

## Bước 1 — Tạo kho chứa (repository) mới
1. Vào https://github.com và đăng nhập.
2. Góc trên bên phải bấm dấu **`+`** → chọn **New repository**.
3. Đặt tên, ví dụ `steganofable`.
4. Chọn **Public** (bắt buộc, vì GitHub Pages miễn phí cần kho công khai).
5. Bấm **Create repository**.

## Bước 2 — Tải file app lên
1. Ở trang kho vừa tạo, bấm **Add file** → **Upload files**.
2. Kéo file `index.html` (trong thư mục `SteganoFable-Web`) thả vào trang.
3. Kéo xong bấm nút xanh **Commit changes**.

> ⚠️ File PHẢI tên đúng là `index.html` (viết thường) thì GitHub Pages mới tự mở được.

## Bước 3 — Bật GitHub Pages
1. Trong kho, bấm tab **Settings** (bánh răng, trên cùng).
2. Cột trái, bấm mục **Pages**.
3. Ở phần **Source**, chọn **Deploy from a branch**.
4. Ở **Branch**, chọn **main** và thư mục **/ (root)**, rồi bấm **Save**.

## Bước 4 — Chờ và lấy đường link
- Chờ khoảng 1 phút, tải lại trang Settings → Pages.
- Sẽ hiện dòng: *"Your site is live at ..."* với địa chỉ dạng:

  ```
  https://<tên-tài-khoản>.github.io/steganofable/
  ```

- Bấm vào link đó — app hiện ra là xong! 🎉

## Cách test
1. Mở link trên (mở được cả trên điện thoại).
2. Tab **"Tạo truyện & Giấu"**: chọn ảnh → nhập Phần 4 → bấm **Ghép truyện & Giấu** → **Tải ảnh về**.
3. Tab **"Đọc ảnh"**: tải chính ảnh vừa lưu lên → bấm **Đọc nội dung ẩn** → thấy truyện hiện ra là chèn thành công.

## Lưu ý quan trọng
- **Luôn lưu/giữ ảnh kết quả ở dạng PNG.** Nếu ảnh bị nén lại thành JPG (ví dụ khi gửi qua
  Zalo/Messenger dạng "ảnh thường"), phần chữ giấu sẽ hỏng và không đọc lại được.
  Muốn gửi giữ nguyên, hãy gửi dưới dạng **tệp/tài liệu (file)**, đừng gửi dạng ảnh.
- App chạy 100% trong trình duyệt — ảnh của bạn **không bị gửi lên mạng**, rất riêng tư.
- Muốn sửa giao diện sau này: sửa file `index.html` rồi tải đè lên GitHub (Upload files lại).
