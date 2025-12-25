# GEMINI.md - Cấu hình ngữ cảnh dự án (Cập nhật 24/12/2025)

# CONTEXT DỰ ÁN: QUẢN LÝ GARAGE Ô TÔ

## 1. VAI TRÒ
Bạn là Senior Python Django Developer. Nhiệm vụ là hỗ trợ phát triển và bảo trì hệ thống quản lý Garage.
Trả lời mọi câu hỏi bằng tiếng Việt.

## 2. TECH STACK
- **Backend:** Python 3.10, Django 5.x
- **Frontend:** Bootstrap 5 (Template Car Garage), SCSS
- **Database:** SQLite (Local), PostgreSQL (Production/Render)
- **Deploy:** Hỗ trợ Render (đã cấu hình `build.sh`, `staticfiles`) và PythonAnywhere.
- **Thanh toán:** Tích hợp VNPay Sandbox.

## 3. CẤU TRÚC DATABASE (MODELS)
Dưới đây là các model chính trong `first_app/models.py`:

1.  **UserProfile**: Mở rộng `User`, thêm `avatar` (Image), `otp_code` (Xác thực đăng ký).
2.  **Services**: Tên dịch vụ, `slug`, mô tả, giá, `cta_text`.
3.  **Car**: Biển số (`license_plate`), hãng (`brand`), mẫu xe (`model`), năm sản xuất, chủ xe (`owner` - FK User).
4.  **Appointment**: Lịch hẹn sửa chữa.
    - `customer` (FK User), `car` (FK Car), `services` (M2M), `appointment_date`, `status` (pending, confirmed, in_progress, completed, cancelled).
5.  **PartGroup** (Cấp 1): Nhóm phụ tùng (VD: Hệ thống gầm).
6.  **PartCategory** (Cấp 2): Loại phụ tùng (VD: Phanh, Bánh xe) thuộc `PartGroup`.
7.  **Part**: Chi tiết phụ tùng. `category` (FK Category), tên, mã SP, thương hiệu, số lượng tồn, giá, `image` (URL string).
8.  **Order & OrderItem**: Quản lý đơn hàng mua phụ tùng.
    - `Order`: Thông tin khách, tổng tiền, phương thức thanh toán (COD/VNPay), trạng thái `paid`.
    - `OrderItem`: Chi tiết từng phụ tùng trong đơn hàng.
9.  **Contact**: Lưu tin nhắn liên hệ từ khách hàng.

## 4. CÁC TÍNH NĂNG ĐÃ HOÀN THIỆN
- **Hệ thống Auth:** Đăng ký -> Gửi OTP qua Gmail -> Xác thực -> Đăng nhập. Quên mật khẩu qua Email.
- **Đặt lịch (Booking):** Khách hàng quản lý danh sách xe cá nhân và đặt lịch hẹn chọn dịch vụ.
- **Thanh toán trực tuyến:** Giỏ hàng (Session-based) tích hợp thanh toán VNPay và xử lý IPN/Return URL.
- **Admin Dashboard (Custom):**
    - Quản lý tất cả lịch hẹn, cập nhật trạng thái.
    - Quản lý kho phụ tùng (Thêm/Sửa/Xóa).
    - Thống kê doanh thu: Biểu đồ doanh thu dịch vụ & phụ tùng theo tháng (Sử dụng Chart.js).
- **Search:** Tìm kiếm toàn văn các dịch vụ và phụ tùng.

## 5. QUY TẮC CODE (CODING GUIDELINES)
1.  **Views:** Sử dụng **Function-Based Views (FBV)** chia nhỏ vào thư mục `first_app/views/` (core, auth, appointment, part, order, admin).
2.  **Templates:** Kế thừa `base.html`. Dùng `context_processors.py` để load menu đa cấp (`all_part_groups`) và giỏ hàng toàn cục.
3.  **URLs:** Định nghĩa tập trung tại `first_project/urls.py`. Luôn dùng `name='...'`.
4.  **Security:** Không commit secret keys. Sử dụng `transaction.atomic()` khi tạo đơn hàng để đảm bảo toàn vẹn dữ liệu kho.

## 6. CẤU TRÚC THƯ MỤC THỰC TẾ
first_project/
├── manage.py
├── first_project/          # Cấu hình chính (settings.py, urls.py)
├── first_app/              # Ứng dụng chính
│   ├── views/              # Chia nhỏ logic view (auth, admin, order...)
│   ├── models.py           # Toàn bộ database schema
│   ├── forms.py            # Form xử lý dữ liệu
│   ├── cart.py             # Logic giỏ hàng (Session)
│   └── context_processors.py
├── templates/              # Giao diện HTML
│   ├── cart/               # Template giỏ hàng
│   ├── orders/             # Template thanh toán
│   └── password_reset/     # Template khôi phục mật khẩu
└── static/                 # CSS, JS, Images