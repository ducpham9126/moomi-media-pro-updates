# Moomi Media Pro

Phiên bản **1.1.51 · build 95**, 18/12/2026.
[GitHub Release](https://github.com/ducpham9126/moomi-media-pro-updates/releases/tag/v1.1.51).

- [App Universal](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.51/Moomi_Media_Pro_v1.1.51_build95.zip)
- [Source đầy đủ](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.51/Moomi_Media_Pro_1.1.51_build95_FULL_SOURCE.zip)
- [SHA-256](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.51/SHA256SUMS.txt)

## Mới ở 1.1.51 · build 95

- Sửa lỗi “Thông tin chuyển màu JPEG không hợp lệ” trong Xoá thông tin. Ảnh JPEG có khối màu Adobe mở rộng được xử lý và giữ nguyên hình ảnh, màu sắc, hướng hiển thị và tên tệp.
- Bấm **Cập nhật ứng dụng** ở góc trên bên phải Moomi Media Pro để nhận bản mới.

## Lịch sử 1.1.50 · build 94

- Tăng tốc Moomi Face bằng CPU tối đa 8 luồng và CoreML trên Apple Silicon khi kiểm tra tương thích đạt; tự chuyển CPU khi lỗi. Mẫu thử nhanh khoảng 2,4 lần, không phải cam kết cho mọi máy hoặc toàn album.
- Bỏ trần 32.000 lượt khuôn mặt, lưu vector xuống tệp và gom nhóm theo ngân sách bộ nhớ. Dùng lại cache cũ; lượt quét toàn bộ từ cache không mở mô hình AI.
- Hiện riêng nhóm rõ/chưa rõ và lưu thời gian từng bước trên Mac quản trị. CoreML dùng thêm RAM và cache model dùng chung, không làm tăng gói Face trên website.

- Tích hợp Moomi Face thử nghiệm trong Album Drive: quét JPEG trên Mac, nhóm khuôn mặt và tạo gói moomi_face để album đọc từ Drive. Công cụ và model chuẩn bị tự động ở lần đầu sử dụng.
- Hỗ trợ nhiều nguồn Drive, tránh quét trùng cùng Drive ID, bỏ qua RAW/video và dùng lại cache cho ảnh không đổi.
- Khi gặp ảnh JPEG hỏng, app báo đúng tên và có nút Bỏ qua ảnh lỗi và tiếp tục. Kết quả tách rõ số ảnh đã quét và đã bỏ qua; ảnh gốc trên Drive được giữ nguyên. Nếu nội dung ảnh được thay đổi, lần quét sau sẽ kiểm tra lại.
- Bảng quét có thể thu gọn, mở rộng và dừng; giữ tác vụ hoặc kết quả trên thẻ nhỏ. Máy không tự ngủ trong lúc xử lý, màn hình vẫn có thể tắt.
- Giữ các phần Lịch nội bộ, Moomi Lucky, Tài liệu mật và công cụ xử lý file hiện có.

## Lịch sử 1.1.44 · build 69

- Thiết kế lại Xoá thông tin đồng bộ với Lọc danh sách, hỗ trợ kéo thả ảnh hoặc thư mục nguồn và thư mục lưu.
- Giữ nguyên tên file ảnh và thư mục con; bỏ hậu tố “- sạch” và thư mục kết quả có mã ngẫu nhiên.
- Không chọn nơi lưu thì mặc định **lưu đè file gốc**. Có thể tích tạo thư mục **DaXoaThongTin** trong nguồn hoặc chọn nơi lưu riêng.
- Mỗi ảnh hiển thị đầy đủ các nhóm thông tin thực tế đã xoá. Ảnh không cần xoá và ảnh gặp lỗi có trạng thái riêng; thử lại cập nhật đúng bản ghi của ảnh đó.
- Có thể xuất báo cáo CSV gồm nguồn, kết quả, cách lưu, nhóm thông tin đã xoá, dung lượng, thời điểm và lỗi. Báo cáo chỉ được lưu khi bạn chọn xuất.
- Công cụ xử lý JPEG/PNG, giữ nguyên hình ảnh và màu sắc. Tên đích bị trùng được báo rõ, không tự đổi tên ảnh hoặc ghi đè một bản sao có sẵn.

## Lịch sử 1.1.43 · build 67

Nội dung dưới đây mô tả bản 1.1.43 khi phát hành; phiên bản hiện tại là 1.1.51/build 95.

Phiên bản **1.1.43 · build 67**, 13/12/2026.
[GitHub Release](https://github.com/ducpham9126/moomi-media-pro-updates/releases/tag/v1.1.43).

- [App Universal](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.43/Moomi_Media_Pro_v1.1.43_build67.zip)
- [Source đầy đủ](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.43/Moomi_Media_Pro_1.1.43_build67_FULL_SOURCE.zip)
- [SHA-256](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.43/SHA256SUMS.txt)

## Mới ở 1.1.43 · build 67

- Giữ đúng tên khách hàng và nhân sự như Nan, Nguyễn Nan và tên có dấu gạch nối khi hiển thị hoặc lưu trong Lịch nội bộ; không xóa nhầm văn bản hợp lệ.
- Giữ nguyên giao diện, bảng chọn tháng/ngày/giờ, nhập PDF, dữ liệu lịch và quyền truy cập. Lucky, Album và 63 tệp Swift giữ nguyên bản 1.1.42.
- Gói source giải nén riêng chạy offline đạt **656/656 kiểm tra trong chín bộ Booking**. Đây là chạy lại các ca mô phỏng hiện có, không cộng thành tình huống mới và không thay thế thao tác lưu thật trên hệ thống.

SHA-256 của ba tệp phát hành ở trên:

```text
9afdd3f3e51eede13c35930c24a93052eaa8d9e7df31bf90ff21c7ffb2deacb9  Moomi_Media_Pro_v1.1.43_build67.zip
80c5ce0fcc268710f0099085ff29c8ecca24a65e2f529cd491ac0f49fa422dfc  Moomi_Media_Pro_1.1.43_build67_FULL_SOURCE.zip
9a348901e14ee205e687224f23d3545dbc959ab66cbf300a2f9344c2dd0ae556  SHA256SUMS.txt
```

## Mới ở 1.1.42 · build 66

- Sửa bảng chọn tháng của Lịch nội bộ: nền, viền và nội dung nằm trong cùng một khung, tránh khung trắng hoặc phần ngày/tháng bị tách khi mở.
- Bảng chọn tháng, ngày chụp, hạn trả ảnh và giờ chụp tự giới hạn theo vùng hiển thị; nội dung có thể cuộn khi cửa sổ thấp. Giữ thao tác chuyển năm, chọn ngày/giờ, đóng bằng Escape hoặc bấm ngoài và bản nháp đang nhập.
- Phần lịch trên web dùng cùng cách trình bày bảng chọn. Bố cục Lucky và cách thể hiện đồng bộ Album của bản 1.1.41 được giữ.
- Bộ Booking chạy offline đạt **528/528 kiểm tra trong tám bộ**, gồm 74 kiểm tra luồng dùng tài nguyên thực, 55 kiểm tra peer về hành vi/vùng hiển thị và 399 kiểm tra hồi quy. Dùng dữ liệu giả, không ghi dữ liệu khách; đây không phải 528 thao tác trên hệ thống sản xuất.

## Lịch sử phát hành 1.1.41

Nội dung dưới đây ghi nhận đợt 1.1.41 khi phát hành; các trạng thái “mới nhất” và kiểm tra cập nhật trong phần lịch sử thuộc thời điểm đó.

Bản công khai mới nhất: **1.1.41 · build 65**, 13/12/2026.
[GitHub Release](https://github.com/ducpham9126/moomi-media-pro-updates/releases/tag/v1.1.41).

- [App Universal](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.41/Moomi_Media_Pro_v1.1.41_build65.zip)
- [Source đầy đủ](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.41/Moomi_Media_Pro_1.1.41_build65_FULL_SOURCE.zip)
- [SHA-256](https://github.com/ducpham9126/moomi-media-pro-updates/releases/download/v1.1.41/SHA256SUMS.txt)

## Mới ở 1.1.41 · build 65

- Khách chưa trúng vẫn có trạng thái Chưa liên hệ hoặc Đã liên hệ. Nhãn Chưa trúng thưởng nằm ở vị trí trạng thái voucher trong hàng nút, không lặp lại trong nội dung.
- Đầu thẻ và hàng nút Lucky giữ một dòng. Tên dài vẫn xem được đầy đủ; hồ sơ nhiều voucher có ô chọn mã để thao tác đúng quà và giữ đủ mã trong nội dung.
- Album Drive bỏ nhãn Đang đồng bộ Drive phía trên thẻ. Biểu tượng đồng bộ ở hàng nút đổi màu và quay trong khi đang gửi yêu cầu hoặc chờ Drive; trạng thái được đọc lại có giới hạn khi workspace đang hoạt động, giữ trang, từ khóa, vị trí cuộn và bản nháp.
- Tài khoản chỉ xem vẫn thấy chỉ báo đồng bộ thụ động, không có thêm quyền ghi. Giữ chẩn đoán lỗi Drive và thao tác thử lại.
- Toàn bộ 63 tệp Swift giữ nguyên bản 1.1.40. Thay đổi runtime nằm trong JS/CSS của Lucky và Album; khóa ký Sparkle và nguồn cập nhật v3 giữ nguyên.

## Lịch sử 1.1.40 · build 64

Nội dung dưới đây mô tả bản 1.1.40 khi phát hành. Ở bản 1.1.41, Lucky bổ sung liên hệ cho khách chưa trúng và Album thay cách hiển thị đồng bộ như mô tả phía trên.


- Đầu thẻ Lucky nằm trên một dòng gồm tên khách, ngày quay và số lượt. Tên dài hiển thị dấu ba chấm và vẫn xem được tên đầy đủ.
- Nội dung liên hệ, phần quà và mã voucher được trình bày ngắn gọn; mã voucher vẫn hiển thị đủ.
- Bỏ các nút sao chép trên thẻ. Giữ trạng thái voucher, đánh dấu liên hệ, thùng rác, quyền thao tác, tìm kiếm, bộ lọc, phân trang và CSV.
- Lưới Lucky và Album Drive giữ nguyên bản 1.1.39; toàn bộ 63 tệp Swift và Album Drive không đổi trong bản 1.1.40.

## Lịch sử 1.1.37 · build 61

Nội dung dưới đây mô tả bản 1.1.37 khi phát hành. Các nút sao chép trên thẻ Lucky đã được bỏ ở bản 1.1.40.

Lucky thu gọn ô tìm kiếm và bộ lọc, bo tròn nút và cập nhật biểu tượng đồng bộ. Trạng thái voucher dùng chung một nhãn Chưa dùng, Hết hạn hoặc Đã dùng; mã chưa đủ thông tin hạn dùng được ghi Chưa rõ hạn. Bộ đếm và bộ lọc cập nhật khi mã hết hạn, kể cả hồ sơ đang ở trang khác hoặc bị ẩn.

Ẩn dòng ngày hết hạn riêng, bỏ nút sửa tên và phần chọn nhiều hồ sơ để xóa hàng loạt. Giữ thao tác từng mã, đánh dấu liên hệ, sao chép, CSV, phân trang, thùng rác và Xóa hết thùng rác độc lập.

## Thay đổi ở 1.1.34

Khắc phục các tình huống mở Studio bị trắng hoặc chờ nội dung quá lâu. Có trạng thái mở lại rõ ràng; nội dung đang phản hồi chậm không tự tải lại làm mất biểu mẫu đang nhập.

Bảo vệ lịch vừa lưu khỏi phản hồi danh sách cũ đến muộn. Nếu mất phản hồi khi lưu, giữ bản nháp và mã yêu cầu để thử lại an toàn; thông báo rõ lịch ở tháng/năm khác hoặc đang bị bộ lọc ẩn. Máy chủ Booking được cập nhật cùng đợt để kiểm tra kết quả lưu, xoá và đồng bộ; không tự khôi phục lịch người dùng đã xoá hay tự đẩy các lịch cũ chưa xác minh lên Google.

Củng cố sao chép, di chuyển, hoàn tác, giải nén ZIP, xuất ảnh và dọn metadata; giữ ảnh gốc khi không xác minh được kết quả. Bổ sung kiểm tra quyền tài khoản, dữ liệu lưu tạm, phản hồi mạng và ảnh gửi AI. Nâng Sparkle lên 2.10.1, giữ khóa ký và nguồn cập nhật v3 hiện có.

Giữ các chức năng Album Drive, Moomi Lucky, Tài liệu mật và công cụ xử lý ảnh/file. Bản Universal cho Apple Silicon và Intel, macOS 13 trở lên.

## Cập nhật và khôi phục khóa

Bản từ 1.1.16 nhận bản mới qua nút cập nhật trong app, dùng feed v3 và khóa Sparkle cố định. App kiểm tra chữ ký feed và gói tải trước khi giải nén. Các bản dùng khóa cũ hơn cần cài thủ công một lần.

Bản cài và source chứa bộ khôi phục khóa đã mã hóa. Mật khẩu do chủ ứng dụng giữ riêng, không nằm trong app/source/GitHub. Trên máy mới dùng `Khoi phuc khoa ky.command`, rồi `Kiem tra khoa ky.command`. Nếu chỉ còn bản cài, bộ khôi phục nằm ở `Contents/Resources/ReleaseRecovery`. Xem [Hướng dẫn khôi phục](docs/KEY_RECOVERY_VI.md).

## Source và kiểm tra

Bản 1.1.41 đã qua audit archive **927 kiểm tra tệp/hash/quyền/cấu trúc, 0 lỗi**. Source công khai giải nén riêng chạy offline **Lucky 347/347**, **Album 163/163**; **185/195 tệp Tests** giữ nguyên, loại đúng chín helper vận hành riêng và một harness updater cũ. Các tổng đã bao gồm 35 kiểm tra peer Lucky và 20 kiểm tra Album sync. Policy gói **69/69** và guard feed cũ **32/32** cũng đạt với phạm vi riêng. Các lần chạy lại không cộng thành tình huống mới.

Bản 1.1.40 đã qua audit archive **921 kiểm tra tệp/hash/quyền/cấu trúc, 0 lỗi**. Source công khai giải nén riêng chạy **Lucky 312/312**, **Album 143/143**, policy gói **69/69** và guard feed cũ **32/32** với phụ thuộc đã khóa, cài từ cache bằng `npm ci --offline`. Các nhóm có phạm vi riêng; kết quả chạy lại không cộng vào tổng thành tình huống mới.

Gói source hiện tại gồm 69 tệp Swift, tài nguyên native, kiểm thử và công cụ build/phát hành với Sparkle 2.10.1. Bốn gateway AI dùng biến môi trường với mặc định công khai để trống. Gói công khai loại cấu hình Google runtime riêng, dữ liệu khách, phiên đăng nhập, khóa ký dạng rõ, backend triển khai và báo cáo QA nội bộ; giữ bộ khôi phục khóa đã mã hóa. Xem README trong gói source để build và khôi phục.

Bản 1.1.34 đã qua 36 kiểm tra khởi động/lifecycle có mục tiêu, 3.089 kiểm tra native tích hợp và 1.243 kiểm tra frontend. Máy chủ Booking có 294 kiểm tra của nhóm sửa và 30 kiểm tra peer độc lập; các nhóm được báo cáo riêng, không cộng thành số tình huống duy nhất. Đã quan sát mở Booking, Lucky, Album Drive, nén ảnh và giữ biểu mẫu chưa lưu trên ứng dụng thật; gói Universal cùng chữ ký feed/gói tải đã được xác minh. Các fixture dùng dữ liệu giả không thay thế kiểm thử mọi nhánh trên Google/MySQL thật; không khẳng định ứng dụng hết mọi lỗi hay đã rà soát thủ công toàn bộ mã thư viện bên thứ ba.

App hiện ký ad-hoc, chưa Developer ID/notarize. Khóa Sparkle xác thực cập nhật, không thay thế Apple Developer ID.
