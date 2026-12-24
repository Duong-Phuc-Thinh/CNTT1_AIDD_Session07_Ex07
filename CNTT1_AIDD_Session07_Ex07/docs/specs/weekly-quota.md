# Spec: Hạn mức đặt phòng hàng tuần

## 1. Mục tiêu
Giới hạn tổng thời gian đặt phòng của mỗi người dùng trong một tuần để đảm bảo công bằng.

## 2. Phạm vi
Áp dụng cho tất cả người dùng hệ thống. Tuần được tính từ Thứ Hai đến Chủ Nhật.

## 3. Quy tắc nghiệp vụ
- Hạn mức tối đa: 10 giờ/người/tuần.
- Chỉ tính các lịch đặt có `cancelled_at` là NULL.
- Khi đổi giờ (reschedule), hệ thống tính lại tổng thời gian dựa trên giờ mới.

## 4. Xử lý ngoại lệ
- Nếu người dùng đã vượt hạn mức từ trước (do thay đổi chính sách), hệ thống sẽ tạm thời cho phép đặt nhưng cần thông báo cho quản trị viên (chị Linh) để xử lý.
- Lịch đã hủy không được tính vào tổng giờ.

## 5. Tính toán
- Tổng giờ = Tổng (End_time - Start_time) của tất cả các booking hợp lệ trong tuần hiện tại.