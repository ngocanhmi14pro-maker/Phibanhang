# Tính phí sàn

Ứng dụng Android tính phí sàn, tiền nhận về, tiền lãi và giá bán tối thiểu.
Chạy hoàn toàn offline (không xin quyền Internet), tự lưu số đã nhập.

## Công thức
- Phí sàn = giá bán × % phí
- Tiền nhận về = giá bán − phí sàn
- Tiền lãi = tiền nhận về − giá nhập
- Giá bán tối thiểu = (giá nhập + lãi mong muốn) ÷ (1 − % phí), làm tròn lên

## Build APK
Mỗi lần đẩy code lên nhánh `main`, GitHub Actions tự build.
Vào tab **Actions** → chọn lần chạy mới nhất → mục **Artifacts** → tải `TinhPhiSan-APK`.

## Sửa giao diện
Toàn bộ giao diện nằm trong `app/src/main/assets/index.html` (HTML + CSS + JavaScript).
