# Moomi Media Pro

Bản mới nhất: **1.1.31 · build 55**, 05/12/2026.
[GitHub Release](https://github.com/ducpham9126/moomi-media-pro-updates/releases/tag/v1.1.31).

- [App Universal](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.31/Moomi_Media_Pro_v1.1.31_build55.zip)
- [Source đầy đủ](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.31/Moomi_Media_Pro_1.1.31_build55_FULL_SOURCE.zip)
- [SHA-256](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.31/SHA256SUMS.txt)

## Thay đổi

Sửa cuộn vượt mép trong vùng nội dung và hộp thoại của Lucky/Album Drive. Tài liệu mật dùng khung cuộn AppKit có giới hạn ở đầu/cuối. Bỏ viền và lớp bo góc HTML chồng nhau; ba mục dùng một khung nền đặc, viền rõ. Nội dung vẫn cuộn bình thường.

Bao gồm giao diện Booking mới nhất: menu trên có tìm kiếm, menu dưới gọn, nút Thêm lịch và đường khoét đã duyệt; dropdown, bảng chọn ngày/giờ và thông báo kiểm tra được đồng bộ. Giữ cấu hình gói chụp, sản phẩm in hiện hành. Không kèm thử nghiệm hợp đồng.

Giữ các chức năng Album Drive, Moomi Lucky, Tài liệu mật và công cụ xử lý ảnh/file. Bản Universal cho Apple Silicon và Intel, macOS 13 trở lên.

## Cập nhật và khôi phục khóa

Bản từ 1.1.16 nhận bản mới qua nút cập nhật trong app, dùng feed v3 và khóa Sparkle cố định. App kiểm tra chữ ký feed và gói tải trước khi giải nén. Các bản dùng khóa cũ hơn cần cài thủ công một lần.

Bản cài và source chứa bộ khôi phục khóa đã mã hóa. Mật khẩu do chủ ứng dụng giữ riêng, không nằm trong app/source/GitHub. Trên máy mới dùng `Khoi phuc khoa ky.command`, rồi `Kiem tra khoa ky.command`. Nếu chỉ còn bản cài, bộ khôi phục nằm ở `Contents/Resources/ReleaseRecovery`. Xem [Hướng dẫn khôi phục](docs/KEY_RECOVERY_VI.md).

## Source và kiểm tra

Gói source gồm 58 tệp Swift, tài nguyên native, kiểm thử và công cụ build/phát hành Sparkle 2.9.3. Không có dữ liệu khách, phiên đăng nhập, cấu hình Google runtime riêng hoặc khóa ký dạng rõ. Bốn mặc định gateway dùng biến môi trường rỗng như các bản source trước. Xem README trong gói source để build và khôi phục.

Bản 1.1.31 đã qua 116 kiểm tra CSS thật và khung cuộn native, ở 390/944/1512 px và sáng/tối. Lucky và Album được kiểm tra tới cuối danh sách thật. Tài liệu dùng 200 dòng thử vì nguồn Google ở tài khoản kiểm tra hiện báo HTTP 400. Gói Universal và chữ ký cập nhật được xác minh; không thay đổi dữ liệu khách.

App hiện ký ad-hoc, chưa Developer ID/notarize. Khóa Sparkle xác thực cập nhật, không thay thế Apple Developer ID.
