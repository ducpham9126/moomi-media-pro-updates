# Moomi Media Pro

Bản mới nhất: **1.1.18 · build 42**, 30/11/2026.
[GitHub Release](https://github.com/ducpham9126/moomi-media-pro-updates/releases/tag/v1.1.18).

- [App Universal](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.18/Moomi_Media_Pro_v1.1.18_build42.zip)
- [Source đầy đủ](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.18/Moomi_Media_Pro_1.1.18_build42_FULL_SOURCE.zip)
- [SHA-256](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.18/SHA256SUMS.txt)

## Album Drive

Bộ lọc gọn trong nút **Trạng thái**: Tất cả, Chưa sửa, Đang sửa, Hoàn thành.
Menu đồng bộ với app và trượt nhẹ. Header ẩn khi cuộn xuống, hiện khi cuộn lên.

Kính lúp mở ô tìm ngay trên header nếu đủ chỗ; cửa sổ hẹp dùng bảng nổi gọn
dưới vạch ngăn, bo bốn góc, viền nét đứt mảnh và không đẩy nội dung album.
Cuộn chuột/trackpad sẽ ẩn bảng nổi, kể cả lúc ô đang được chọn. Mở lại giữ từ
khóa; đổi kích thước giữ nội dung và vị trí nhập. Kính lúp giữ nguyên khi mở.
Tải kết quả khi gõ không làm ô nhập biến mất.

Giữ thiết kế màu trạng thái nhẹ, thao tác đổi trạng thái tại chỗ và các thông
báo có số ngày thực tế cùng ngày/giờ Việt Nam cụ thể.

## Cập nhật và khôi phục khóa

Bản từ 1.1.16 nhận bản mới qua nút cập nhật trong app, dùng feed v3 và khóa
Sparkle cố định. App kiểm tra chữ ký feed và gói tải trước khi giải nén.
Các bản dùng khóa cũ hơn cần cài thủ công một lần.

Bản cài và source chứa bộ khôi phục khóa đã mã hóa. Mật khẩu do chủ ứng dụng
giữ riêng, không nằm trong app/source/GitHub. Trên máy mới dùng
`Khoi phuc khoa ky.command`, rồi `Kiem tra khoa ky.command`. Nếu chỉ còn bản cài,
bộ khôi phục nằm ở `Contents/Resources/ReleaseRecovery`.
Xem [Hướng dẫn khôi phục](docs/KEY_RECOVERY_VI.md).

## Source và kiểm tra

Gói source gồm 57 tệp Swift, tài nguyên, kiểm thử, lệnh build/phát hành và
Sparkle 2.9.3. Không có dữ liệu khách, phiên đăng nhập, cấu hình Google runtime
riêng hay khóa ký dạng rõ. Bốn mặc định gateway dùng biến môi trường rỗng như
các bản source trước. Xem README trong gói source để build và khôi phục.

Giao diện đã duyệt đạt 468 kiểm tra WebKit về lọc/tìm kiếm/header, 475 kiểm
tra về thông báo/tìm kiếm và 124 kiểm tra vị trí/focus/màu; có kiểm tra sáng/tối
và nhiều kích thước. Đã kiểm tra trực tiếp trên app trước phát hành.

App Universal **arm64 + x86_64**, macOS 13+. Bản cài hiện ký ad-hoc, chưa có
Developer ID/notarize; khóa Sparkle dùng để xác thực bản cập nhật.
