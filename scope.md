# StayHub: MVP Scope

## 1. Mục tiêu

Nền tảng đặt phòng khách sạn mini. Trọng tâm kỹ thuật: tính phòng trống
theo khoảng ngày, chống overbooking, giữ chỗ tạm thời.

## 2. Vai trò người dùng

- Guest (khách hàng): tìm kiếm, đặt phòng, xem lịch sử, hủy phòng, đánh giá
- Owner (chủ khách sạn): quản lý khách sạn, loại phòng, giá, tồn kho, xem đơn đặt
- Admin (quản trị viên): quản lý người dùng, duyệt khách sạn

## 3. Tính năng

### Must have (bắt buộc)

- [ ] Đăng ký / đăng nhập (JWT), phân quyền 3 vai trò
- [ ] Tìm kiếm theo điểm đến + ngày + số khách
- [ ] Lọc (giá, tiện nghi) + sắp xếp + phân trang
- [ ] Trang chi tiết khách sạn + các loại phòng còn trống
- [ ] Đặt phòng không overbooking (transaction + lock)
- [ ] Lịch sử đặt phòng, hủy phòng theo chính sách
- [ ] Trang quản lý cho Owner (khách sạn, phòng, giá, đơn đặt)

### Should have (nếu kịp)

- [ ] Giữ chỗ tạm 10-15 phút, hết hạn tự nhả phòng
- [ ] Review (chỉ khách đã ở xong)
- [ ] Email xác nhận đặt phòng
- [ ] Thanh toán sandbox

### Later (để sau)

Bản đồ, wishlist, đa ngôn ngữ, gợi ý khách sạn, chat

## 4. Ngoài phạm vi (không làm)

- Ứng dụng mobile
- Thanh toán thật
- Hệ thống giảm giá / voucher phức tạp
- Đa tiền tệ

## 5. Tiêu chí hoàn thành

- Chạy toàn bộ bằng `docker compose up`
- Có link demo đã deploy
- Có test chứng minh 2 request đồng thời không gây overbooking
- README có ERD + giải thích cách chống overbooking + screenshot

## 6. Stack đã chốt

React + TypeScript + Tailwind | NestJS + TypeScript | MySQL | Redis | Docker
