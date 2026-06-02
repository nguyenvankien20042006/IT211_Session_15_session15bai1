# Phần 1 - Phân tích logic

## Tại sao tài khoản `user` vẫn truy cập được `/admin/orders`?

Nguyên nhân là do cấu hình Spring Security hiện tại chỉ kiểm tra người dùng đã **đăng nhập thành công** hay chưa, mà chưa kiểm tra **vai trò (role)** của người dùng.

Cấu hình hiện tại:

```java
.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)
```

### Phân tích

- `requestMatchers("/").permitAll()`
    - Cho phép mọi người truy cập vào trang chủ `/` mà không cần đăng nhập.

- `anyRequest().authenticated()`
    - Yêu cầu tất cả các request còn lại phải đăng nhập.
    - Không kiểm tra người dùng có quyền gì hay vai trò gì.

Do đó, khi người dùng đăng nhập thành công bằng tài khoản `user`, Spring Security chỉ xác nhận rằng người dùng đã được **Authentication (Xác thực)** thành công.

Khi truy cập:

```text
/admin/orders
```

request này sẽ được xử lý bởi:

```java
.anyRequest().authenticated()
```

và được cho phép truy cập vì người dùng đã đăng nhập.

### Nguyên nhân gốc rễ

Hệ thống hiện tại chỉ thực hiện:

- Authentication (Xác thực): Xác định người dùng là ai.
- Chưa thực hiện Authorization (Phân quyền): Xác định người dùng được phép làm gì.

Do thiếu cấu hình phân quyền:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

nên Spring Security không thể phân biệt:

- User có role `USER`
- User có role `ADMIN`

Kết quả là mọi tài khoản đã đăng nhập đều có thể truy cập các đường dẫn quản trị.

## Kết luận

Lỗ hổng bảo mật xuất phát từ việc cấu hình `SecurityFilterChain` chưa khai báo quy tắc phân quyền cho nhóm URL `/admin/**`.

Để khắc phục cần bổ sung:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

Nhờ đó chỉ những người dùng có role `ADMIN` mới được phép truy cập các chức năng quản trị như:

```text
/admin/orders
```

Trong khi người dùng thông thường (`USER`) sẽ bị từ chối truy cập và nhận mã lỗi `403 Forbidden`.