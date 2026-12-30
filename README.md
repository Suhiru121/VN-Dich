Công cụ biên tập và đóng gói bản dịch Visual Novel cho Windows x64.

[**Tải bản Windows mới nhất**](https://github.com/Suhiru121/VN-Dich/releases/latest) · [Báo lỗi](https://github.com/Suhiru121/VN-Dich/issues)

## Cài đặt

1. Trong mục **Assets** của cùng một bản phát hành, tải `VN-Dich-v1.0.0-Windows-x64.zip` và `checksums.txt`. Chọn gói Windows thay vì mục Source code.
2. Mở PowerShell tại thư mục tải về và chạy `Get-FileHash .\VN-Dich-v1.0.0-Windows-x64.zip -Algorithm SHA256`. So sánh mã với dòng tương ứng trong `checksums.txt`. Nếu khác, dừng và tải lại.
3. Giải nén toàn bộ ZIP vào thư mục riêng có quyền ghi, bên ngoài thư viện game. Giữ nguyên thư mục `dist` cạnh **VN Dịch.exe**. Mở **VN Dịch.exe**. Ứng dụng đã bao gồm các thành phần cần thiết.

## Bắt đầu dịch

- Mở thư mục game hoặc chọn từ thư viện Steam. Ứng dụng hỗ trợ một số định dạng của Light.vn, Ren’Py, RPG Maker MV/MZ, TyranoScript, KiriKiri/KAG, NScripter và Unity. Khả năng đọc và xuất patch phụ thuộc vào định dạng, phiên bản và cách đóng gói từng game.
- Trong **Biên tập**, lọc thoại hoặc **Nút bấm / UI**. Dùng Ctrl+S để lưu, Ctrl+Z để hoàn tác và biểu tượng đồng hồ để khôi phục bản dịch. Dùng **Từ điển** để thống nhất tên và thuật ngữ.
- Muốn nhờ AI dịch, chọn **Đóng gói** để xuất TXT rồi nạp bản đã dịch. Chỉ chia sẻ nội dung bạn được phép gửi.
- Chạy **QA Check** trước khi xuất ZIP. Xem chẩn đoán cuối trang **Đóng gói** nếu gặp lỗi. Ưu tiên thử patch trên bản sao và giữ gói hoàn tác.

## Cập nhật và sao lưu

Trong **Cài đặt**, chọn **Kiểm tra cập nhật** hoặc bật **Tự kiểm tra cập nhật khi mở app**. Khi có phiên bản mới, đọc ghi chú rồi chọn **Cập nhật ngay** hoặc **Để sau**.

Đóng ứng dụng trước khi sao lưu `data`, `exports` và `.local`. Kiểm tra cả thư mục xuất trong Cài đặt, mặc định là Downloads. Khi cập nhật thủ công, giải nén gói đã xác minh vào vị trí riêng rồi chỉ thay **VN Dịch.exe** và **dist/VN Dịch**. Giữ nguyên các thư mục dữ liệu cá nhân.

## Báo lỗi

Khi tạo Issue, nêu phiên bản ứng dụng, engine, thao tác tái hiện và thông báo lỗi. Che thông tin cá nhân trên ảnh chụp. Không đăng khóa, cơ sở dữ liệu, tệp game hoặc nội dung riêng tư.
