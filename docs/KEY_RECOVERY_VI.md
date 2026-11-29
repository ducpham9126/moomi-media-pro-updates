# Khóa phát hành Moomi Media Pro

Từ 1.1.16 build 40, Moomi dùng một khóa Sparkle cố định cho feed `appcast-v3.xml`.
Các bản dùng khóa cũ cần cài thủ công bản chuyển tiếp này một lần. Build ở máy
khác không cần đổi khóa; máy phát hành khôi phục lại đúng khóa đã có.

## Những gì cần giữ

- Bản cài hoặc source đầy đủ từ 1.1.16 trở lên: có bản sao khóa **đã mã hóa**.
- Mật khẩu sao lưu do chủ ứng dụng tự đặt: giữ riêng trong trình quản lý mật
  khẩu hoặc nơi an toàn. Mật khẩu không nằm trong bản cài, source hay GitHub.

Giữ một bản cài đã tải ở nơi khác với máy build. Bản cài cũng được phát hành
trên GitHub. Chỉ có bản mã hóa thì không khôi phục được nếu quên mật khẩu.

## Khôi phục từ source trên máy mới

1. Cài Xcode Command Line Tools; giải nén source đầy đủ.
2. Mở `Khoi phuc khoa ky.command` và tự nhập mật khẩu sao lưu trong hộp thoại.
3. Chạy `Kiem tra khoa ky.command`. Kết quả phải là PASS.
4. Cấp các cấu hình runtime riêng theo README; build và phát hành như bình thường.

Khôi phục nhập khóa vào Keychain của tài khoản macOS đang dùng. Công cụ kiểm tra
public key trước/sau khi nhập và từ chối thay thế một khóa khác đang tồn tại.
Khóa giải mã chỉ được xử lý trong bộ nhớ và tệp tạm có quyền 600 trong thư mục
700 khi làm việc với công cụ Sparkle; tệp tạm được xóa khi thao tác kết thúc.

## Khôi phục chỉ từ bản cài

1. Giải nén app. Trong Finder, bấm phải `Moomi Media Pro.app`, chọn
   **Show Package Contents / Hiển thị nội dung gói**.
2. Vào `Contents/Resources/ReleaseRecovery`.
3. Mở `Khoi phuc khoa ky.command` rồi tự nhập mật khẩu sao lưu.
4. Sau khi có source, chạy `Kiem tra khoa ky.command` để kiểm tra trước phát hành.

Máy khôi phục cần Command Line Tools để biên dịch tiện ích nhỏ đi kèm. Công cụ
Sparkle `generate_keys` đã có sẵn trong bộ khôi phục của bản cài; không cần lấy
khóa từ máy cũ.

## Build và phát hành

`Build Native App.command` dùng public key đã theo source và kiểm tra bản sao
đã mã hóa; không cần private key nếu chỉ biên dịch app. `Build Sparkle Update
Release.command` kiểm tra private key trong Keychain khớp public key cùng bản
sao đã kiểm tra, rồi mới build, ký ZIP và tạo appcast. `Publish Sparkle Release
to GitHub.command` phát hành ZIP và cập nhật `docs/appcast-v3.xml`.

Không tạo lại khóa khi đổi máy. Không sửa/xóa `Sparkle_PUBLIC_KEY.txt`,
`Sparkle_KEYCHAIN_ACCOUNT.txt` hoặc chuyển về feed v2. Nếu thiếu khóa, dùng
lệnh khôi phục; các lệnh build không tự sinh khóa thay thế.

## Định dạng bản sao

`Moomi-signing-key.moomikey`: AES-256-GCM, PBKDF2-HMAC-SHA256 với 600.000 vòng,
salt ngẫu nhiên 32 byte. Tài khoản và public key được xác thực cùng nội dung.
`BackupReceipt.json` ghi hash bản mã hóa và kết quả giải mã/nhập thử sang tài
khoản Keychain riêng. Biên nhận không chứa khóa bí mật hay mật khẩu.

`Sao luu khoa ky.command` dùng cho lần thiết lập đầu; từ chối ghi đè bản sao
đang có. Mật khẩu ít nhất 20 ký tự, nên dùng một cụm từ dài, khó đoán và duy nhất.
Khóa bí mật chỉ lưu trong Keychain và bản mã hóa; không đặt bản rõ trong source.
