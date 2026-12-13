# NaKa Fast

PWA hỗ trợ tính toán điện giải, offline-first, lưu dữ liệu cục bộ bằng JSON/localStorage.

## Chạy thử trên Windows
Cần Python 3 hoặc Node.js. Mở terminal tại thư mục chứa `index.html`:
```bash
python -m http.server 8000
```
hoặc
```bash
npx http-server -p 8000
```
Mở http://localhost:8000

## Đưa lên GitHub Pages
1. Tạo repository GitHub mới, ví dụ `naka-fast`.
2. Upload toàn bộ nội dung thư mục này (index.html, app.js, styles.css, manifest.webmanifest, sw.js, README.md).
3. Vào Settings → Pages → Deploy from a branch → chọn `main` và `/ (root)` → Save.
4. Chờ GitHub Pages publish, mở URL được cung cấp.

## Phạm vi và an toàn
Bản nền tảng 0.1.0 chỉ có một số phép tính ước tính. Chưa triển khai liều/tốc độ KCl, phác đồ NaCl 3%, y lệnh, hoặc thuật toán nhi khoa/sơ sinh/thai kỳ. Không dùng kết quả như y lệnh. Mọi phác đồ điều trị cần được thẩm định bởi chuyên gia và gắn nguồn, phiên bản, phạm vi áp dụng, giới hạn và cảnh báo.

## Dữ liệu
Dữ liệu lưu trong localStorage riêng của từng trình duyệt/thiết bị. Không có đồng bộ tự động. Xuất/nhập JSON thủ công. Vai trò Admin/Viewer trong bản nền tảng chỉ là lớp giao diện cục bộ, không phải cơ chế bảo mật thực sự. Không dùng dữ liệu định danh bệnh nhân thật trên bản thử nghiệm.
