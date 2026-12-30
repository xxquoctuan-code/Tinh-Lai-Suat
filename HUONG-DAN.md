# Tạo file APK bằng GitHub (nên làm trên máy tính)
1. Giải nén file zip.
2. Tạo tài khoản tại github.com, bấm New repository.
3. Chọn "uploading an existing file", kéo toàn bộ nội dung BÊN TRONG thư mục LaiSuat vào, bấm Commit changes.
4. Thư mục .github là thư mục ẩn, dễ bị bỏ sót. Nếu không thấy nó trên GitHub: bấm Add file > Create new file,
   đặt tên .github/workflows/build.yml, dán nội dung file build.yml vào rồi Commit.
5. Mở tab Actions, chờ "Build APK" có dấu xanh (nếu chưa chạy: chọn Build APK > Run workflow).
6. Bấm vào lần chạy đó, tải LaiSuat-apk ở mục Artifacts, giải nén được app-debug.apk.
7. Chép sang điện thoại Android, mở file và cho phép cài ứng dụng từ nguồn này.

Lưu ý: đây là bản debug để dùng cá nhân, không đưa lên Google Play được. Khi cài bản build mới,
có thể phải gỡ bản cũ trước.
