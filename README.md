# Thiệp cưới Ngọc Tâm & Gia Bình

Thiệp cưới online một trang: phong bì đóng dấu sáp, chạm để mở thiệp và bật nhạc nền, lời mời, cô dâu & chú rể, lịch và đồng hồ đếm ngược, địa điểm, album ảnh.

## Các file

- `index.html`: toàn bộ trang (HTML, CSS, JavaScript)
- `music.mp3`: nhạc nền
- `img/`: ảnh. Mỗi ảnh có các bản `-s`, `-m`, `-l` để trình duyệt chọn cỡ hợp với màn hình.

## Đưa lên GitHub Pages

1. Tạo một repository mới ở chế độ **Public**.
2. Bấm **Add file → Upload files** (với repo mới tinh thì bấm dòng *uploading an existing file*). Kéo thả `index.html`, `music.mp3`, `README.md` và cả thư mục `img`, rồi bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi bấm **Save**.
4. Sau 1–2 phút trang sẽ chạy tại `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

## Sửa nhanh

- Mốc đếm ngược: tìm `Date.UTC(2027, 0, 23, 4, 0, 0)` trong `index.html`. Giờ ghi theo UTC, 04:00 UTC là 11:00 giờ Việt Nam.
- Link chỉ đường: tìm `maps.app.goo.gl` trong `index.html`.
