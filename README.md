# Zalo Bot Console — Bản phát hành

Ứng dụng Windows quản lý bot Zalo: đăng nhập QR, điều khiển kết nối, tạm dừng, log trực tiếp và chỉnh hồ sơ/ví/khoản vay.

Repo này chỉ chứa bộ cài, mã SHA-256 và ghi chú phiên bản. Không chứa mã nguồn ứng dụng, tài khoản, cookie, session hoặc dữ liệu bot.

## Tải và cập nhật

Tải bộ Windows x64 tại [Releases](https://github.com/Jin01524/zalo-bot-console-releases/releases/latest).

- Cài lần đầu: giải nén toàn bộ ZIP vào thư mục có quyền ghi, mở `ZaloBotConsole.exe`.
- Đang dùng 0.1.0/0.1.1: thoát hoàn toàn client cũ, thay các file chương trình bằng bản mới trong cùng thư mục. Giữ nguyên `data` để dùng lại dữ liệu và phiên đăng nhập.
- Từ 0.1.2: vào **Thiết lập → Cập nhật ứng dụng**, tải phiên bản mới rồi chọn **Cập nhật và khởi động lại**.

Bộ cập nhật kiểm tra SHA-256, sao lưu chương trình/session/ví cục bộ và giữ nguyên đường dẫn dữ liệu. Phiên Zalo được dùng lại nếu vẫn còn hợp lệ.

Không tải `data`, `.update-backups`, `session.json`, `wallets.json` hoặc log của bạn lên repo này. Chúng có thể chứa thông tin riêng tư.
