# VolunteerConnect

Website kết nối tình nguyện viên với các tổ chức cần người. Tổ chức đăng hoạt động và duyệt đơn, tình nguyện viên tìm hoạt động gần mình rồi ghi lại số giờ tham gia.

## Chức năng

- **Tình nguyện viên:** tìm hoạt động theo từ khóa, danh mục hoặc bản đồ, nộp đơn, lưu hoạt động yêu thích, xem lịch sử
- **Tổ chức:** đăng hoạt động, duyệt đơn, xác nhận giờ tham gia, xem thống kê
- **Cộng đồng:** bài viết, bình luận, kết bạn, đánh giá, nhắn tin và gọi video
- **Quyên góp:** tạo chiến dịch và thanh toán qua MoMo
- **Quản trị:** xác minh tổ chức, kiểm duyệt nội dung, quản lý người dùng, xuất báo cáo Excel

## Công nghệ

- PHP 8.2, Laravel 12, Blade, Inertia với React 19
- Pusher cho tin nhắn, Agora cho gọi video
- Đăng nhập Google và Facebook qua Socialite

## Chạy trên máy

Cần PHP 8.2, Composer và Node.js. Cấu hình mẫu dùng SQLite.

```bash
git clone https://github.com/QDat18/VolunteerConnect.git
cd VolunteerConnect
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
composer dev
```

Lệnh `composer dev` chạy cùng lúc máy chủ, hàng đợi và Vite. Muốn dùng nhắn tin, gọi video, thanh toán hoặc đăng nhập mạng xã hội thì cần khóa riêng của từng dịch vụ.

## Nhóm thực hiện

[QDat18](https://github.com/QDat18) và [KhiemHG](https://github.com/KhiemHG).
