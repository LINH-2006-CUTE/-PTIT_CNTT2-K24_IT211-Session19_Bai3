Phần 1 - Phân tích logic: Tối ưu hóa Refresh Token đa thiết bị
* 1.1 Phân tích các phương thức hiện có trong RefreshTokenService và 

Trong hệ thống JWT thông thường, RefreshTokenService thường có các chức năng:
Tạo Refresh Token khi người dùng đăng nhập.
Tìm Refresh Token trong cơ sở dữ liệu.
Kiểm tra thời hạn của Refresh Token.
Cấp lại Access Token mới từ Refresh Token.
Xóa Refresh Token khi người dùng đăng xuất.
Ví dụ các phương thức phổ biến:
createRefreshToken()
findByToken()
verifyExpiration()
deleteByToken()
RefreshTokenRepository thường cung cấp các phương thức:
findByToken()
save()
delete()
deleteByUser()
Chức năng chính là lưu trữ, tìm kiếm và xóa Refresh Token trong cơ sở dữ liệu.

* 1.2 Đánh giá cơ chế thu hồi token hiện tại
Hiện tại hệ thống chỉ xóa một Refresh Token cụ thể khi người dùng đăng xuất.
Ví dụ:
Người dùng đăng nhập trên điện thoại.
Người dùng đăng nhập trên máy tính bảng.
Hệ thống tạo 2 Refresh Token khác nhau.
Khi người dùng đăng xuất khỏi điện thoại:
deleteByToken(phoneToken)
Chỉ token của điện thoại bị xóa.
Token trên máy tính bảng vẫn còn hiệu lực và có thể tiếp tục tạo Access Token mới.
Đánh giá
  - Ưu điểm:
  Đơn giản.
  Dễ triển khai.
  Không ảnh hưởng đến các thiết bị khác.
  - Nhược điểm:
  Không đảm bảo bảo mật khi thiết bị bị mất.
  Không có tùy chọn đăng xuất toàn bộ thiết bị.
  Người dùng khó kiểm soát các phiên đăng nhập của mình

* 1.3 Các hạn chế hiện có của hệ thống
Hạn chế:  Không hỗ trợ đăng xuất tất cả thiết bị
Hiện tại: deleteByToken(token) là chỉ xóa một token.
Hệ thống không hỗ trợ:
deleteAllByUser(userId)
Khi phát hiện tài khoản bị xâm nhập, người dùng không thể đăng xuất toàn bộ các thiết bị.


* 1.4 Đề xuất phương án cải tiến
 Hỗ trợ đăng xuất tất cả thiết bị
Thêm phương thức: deleteAllByUserId(Long userId)
Khi người dùng chọn Đăng xuất khỏi tất cả thiết bị thì hệ thống sẽ xóa toàn bộ Refresh Token của tài khoản.
Điều này rất hữu ích khi:
Nghi ngờ tài khoản bị đánh cắp.
Đổi mật khẩu.
