# Phần 1 - Phân tích logic

Nguyên nhân tài khoản USER vẫn truy cập được /admin/orders là do cấu hình SecurityFilterChain hiện tại chỉ kiểm tra người dùng đã đăng nhập hay chưa.

Cấu hình:


.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)

Giải thích:

"/" được truy cập công khai.
Mọi request còn lại chỉ yêu cầu authenticated().
authenticated() chỉ kiểm tra đăng nhập thành công.
Không có quy tắc kiểm tra vai trò ADMIN.

Vì vậy:

User có role USER đăng nhập thành công.
Truy cập /admin/orders.
Spring Security thấy request đã authenticated.
Cho phép truy cập.

Đây là lỗ hổng phân quyền vì hệ thống chưa sử dụng hasRole("ADMIN") cho đường dẫn /admin/**.