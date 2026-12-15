# HLPTT – Website bán thực phẩm sạch

Đồ án Thực tập cơ sở ngành – Nhóm 5 – Lớp 20261IT6040001 – Đại học Công nghiệp Hà Nội.
GVHD: ThS. Nguyễn Xuân Hoàng.

Website thương mại điện tử cho cửa hàng thực phẩm sạch HLPTT: khách hàng xem và tìm kiếm sản phẩm, thêm giỏ hàng, đặt hàng, thanh toán (COD hoặc VNPay), đánh giá sản phẩm; quản trị viên quản lý sản phẩm, danh mục, mã giảm giá, đơn hàng, người dùng và xem thống kê.

## Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Frontend | HTML, CSS, JavaScript thuần (gọi REST API bằng `fetch`) |
| Backend | Java 17, Spring Boot 3.5, Spring Security (JWT), Spring Data JPA |
| Cơ sở dữ liệu | MySQL 8, quản lý phiên bản schema bằng Flyway |
| Dịch vụ ngoài | VNPay (sandbox), Cloudinary (lưu ảnh), Gmail SMTP (gửi OTP) |

## Cấu trúc thư mục

```
TTCSN.NHOM5/
├── Frontend/          # Giao diện (TrangChu, SanPham, GioHang, Checkout, DashBoard, ...)
├── HLPTT/             # Backend Spring Boot
│   ├── src/main/java/com/hlptt/
│   │   ├── controller/   # Nhận request, trả JSON
│   │   ├── service/      # Xử lý nghiệp vụ
│   │   ├── repository/   # Truy vấn CSDL (Spring Data JPA)
│   │   ├── entity/ dto/  # Thực thể và đối tượng truyền dữ liệu
│   │   ├── config/       # Bảo mật, JWT filter, VNPay, Cloudinary
│   │   └── exception/    # Xử lý lỗi tập trung
│   ├── src/main/resources/db/migration/   # Script Flyway V1..V8
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── .env.example
└── README.md
```

## Cách 1: Chạy bằng Docker (khuyến nghị)

Yêu cầu: Docker Desktop (hoặc Docker Engine + Compose v2).

```bash
cd HLPTT
cp .env.example .env        # Windows: copy .env.example .env
# Mở .env và điền: MYSQL_ROOT_PASSWORD, JWT_SECRET_KEY, ADMIN_PASSWORD
# (MAIL_*, CLOUDINARY_*, VNPAY_* chỉ cần khi dùng chức năng tương ứng)
docker compose up --build
```

Sau khi các container chạy xong:

| Dịch vụ | Địa chỉ |
|---|---|
| Frontend – trang chủ | http://localhost:5500/Frontend/TrangChu/trangchu.html |
| Backend API | http://localhost:8081/api |
| MySQL (từ máy host) | localhost:3307 |

Schema và dữ liệu mẫu được tạo tự động bởi Flyway ở lần chạy đầu tiên.

## Cách 2: Chạy thủ công

Yêu cầu: JDK 17, Maven 3.9+ (hoặc dùng IDE), MySQL 8, VS Code + extension Live Server (hoặc bất kỳ web server tĩnh nào).

1. **Cơ sở dữ liệu.** Chạy MySQL, có thể dùng nhanh bằng Docker:
   ```bash
   docker run -d --name hlptt-db -p 3307:3306 -e MYSQL_ROOT_PASSWORD=<mat_khau> -e MYSQL_DATABASE=HLPTT mysql:8.0 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
   ```
   Hoặc dùng MySQL cài sẵn và đổi `DB_URL` cho đúng cổng.
2. **Cấu hình.** Đặt các biến môi trường (xem danh sách đầy đủ ở `HLPTT/.env.example`). Tối thiểu cần `DB_PASSWORD`, `JWT_SECRET_KEY` (≥ 32 ký tự) và `ADMIN_PASSWORD`.
   ```bash
   # Linux / macOS
   export DB_PASSWORD=<mat_khau> JWT_SECRET_KEY=<chuoi_ngau_nhien_dai> ADMIN_PASSWORD=<mat_khau_admin>
   # Windows PowerShell
   $env:DB_PASSWORD="<mat_khau>"; $env:JWT_SECRET_KEY="<chuoi_ngau_nhien_dai>"; $env:ADMIN_PASSWORD="<mat_khau_admin>"
   ```
3. **Chạy backend.**
   ```bash
   cd HLPTT
   mvn spring-boot:run
   ```
   Backend lắng nghe ở cổng 8081. Flyway tự tạo bảng và dữ liệu mẫu.
4. **Chạy frontend.** Mở **thư mục gốc của repo** (thư mục chứa `Frontend/`) bằng VS Code, chuột phải `Frontend/TrangChu/trangchu.html` → *Open with Live Server*. Cổng mặc định 5500 phải khớp với `APP_FRONTEND_URL`.

## Tài khoản

- **Quản trị:** email lấy từ `ADMIN_EMAIL` (mặc định `admin@hlptt.com`), mật khẩu là `ADMIN_PASSWORD` bạn đặt. Tài khoản được tạo/ghi đè mỗi lần backend khởi động. Đăng nhập trang quản trị tại `Frontend/DashBoard/Login/login.html`.
- **Khách hàng:** đăng ký ở trang đăng ký; hệ thống gửi mã OTP qua email nên cần cấu hình `MAIL_USERNAME`, `MAIL_PASSWORD` (Gmail App Password).

## Các biến môi trường

| Biến | Bắt buộc | Ý nghĩa |
|---|---|---|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Có | Kết nối MySQL |
| `JWT_SECRET_KEY` | Có | Khóa ký JWT, tối thiểu 32 ký tự |
| `ADMIN_PASSWORD` | Có | Mật khẩu tài khoản admin mặc định |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | Khi đăng ký/quên mật khẩu | Gmail SMTP |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Khi tải ảnh lên | Cloudinary |
| `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`, `VNPAY_RETURN_URL` | Khi thanh toán VNPay | VNPay sandbox |
| `APP_FRONTEND_URL` | Không | Mặc định `http://localhost:5500` |

## Danh sách API chính

Tiền tố `http://localhost:8081`. Các API yêu cầu đăng nhập gửi kèm header `Authorization: Bearer <token>`.

| Nhóm | Phương thức và đường dẫn | Mô tả |
|---|---|---|
| Xác thực | `POST /api/auth/register`, `/verify-otp`, `/login` | Đăng ký, xác thực OTP, đăng nhập (trả về JWT) |
| | `GET /api/auth/me`; `POST /api/auth/forgot-password`, `/reset-password` | Thông tin tài khoản, quên và đặt lại mật khẩu |
| Sản phẩm | `GET /api/products`, `/featured`, `/flash-sale`, `/{id}` | Danh sách, nổi bật, khuyến mãi, chi tiết |
| | `POST/PUT/DELETE /api/products[/{id}]`, `POST /{id}/upload-image` | Quản lý sản phẩm (admin) |
| Danh mục, thương hiệu | `GET/POST/PUT/DELETE /api/categories`, `/api/brands` | Quản lý danh mục, thương hiệu |
| Giỏ hàng | `GET /api/cart`; `POST /add`; `PUT /update`; `DELETE /remove` | Giỏ hàng của người dùng |
| Đơn hàng | `POST /api/orders/create`; `GET /api/orders/my-orders`, `/{id}` | Đặt hàng, xem đơn của tôi |
| | `PUT /api/orders/{id}/cancel`, `/complete`, `/status` | Hủy, hoàn tất, cập nhật trạng thái |
| Thanh toán | `GET /api/payment/create_payment?amount=`, `/vnpay_return` | Tạo URL VNPay và nhận kết quả trả về |
| Mã giảm giá | `GET/POST/PUT/DELETE /api/coupons`, `POST /api/coupons/validate` | Quản lý và kiểm tra mã |
| Đánh giá | `POST /api/reviews`, `GET /api/reviews/product/{productId}` | Đánh giá sản phẩm |
| Người dùng | `GET/POST/PUT/DELETE /api/users`; `/api/user/profile`, `/change-password`, `/update-profile`, `/update-avatar` | Quản lý người dùng, hồ sơ cá nhân |
| Thống kê | `GET /api/dashboard/stats`, `/revenue-by-month`, `/top-products`, `/low-stock`, ... | Số liệu cho trang quản trị |

## Thanh toán VNPay (sandbox)

Dùng thẻ thử của VNPay sandbox (xem tài liệu tại https://sandbox.vnpayment.vn/apis/docs/). Không dùng thẻ thật. Sau thanh toán VNPay chuyển về `/api/payment/vnpay_return`, backend chuyển tiếp tới `Frontend/Payment/PaymentResult.html`.

## Lưu ý bảo mật

- Không commit file `.env` hay bất kỳ khóa nào lên GitHub (đã có trong `.gitignore`).
- Các khóa từng nằm trong `application.properties` ở các commit cũ (mật khẩu email, Cloudinary, VNPay, JWT) phải coi là đã lộ: cần **đổi/thu hồi** và tạo khóa mới, vì xóa khỏi file không xóa khỏi lịch sử Git.

## Thành viên nhóm

| MSV | Họ tên | Nhiệm vụ |
|---|---|---|
| 2024602589 | Nguyễn Việt Lâm | Nhóm trưởng + Thư ký, làm BE, viết báo cáo |
| 2024602737 | Vũ Thị Hoài | Database, hỗ trợ FE, viết báo cáo |
| 2024602480 | Lê Hữu Trần Phong | Làm BE, kiểm thử |
| 2024601466 | Nguyễn Thị Cẩm Trang | Làm FE, kiểm thử |
| 2024601667 | Nguyễn Hữu Trọng | Làm BE, kiểm thử |
