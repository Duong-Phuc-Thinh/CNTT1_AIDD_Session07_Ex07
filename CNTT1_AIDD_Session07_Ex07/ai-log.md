# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tuần tính từ thứ mấy? | Thứ Hai | Kiểm tra logic ngày tháng. |
| 2 | Lịch đã hủy có tính vào hạn mức không? | Không | Kiểm tra logic SQL `cancelled_at IS NULL`. |
| 3 | Nếu đổi giờ làm dài thêm thì sao? | Tính theo giờ mới | Kiểm tra logic cập nhật booking. |
| 4 | Người đã vượt hạn mức từ trước thì sao? | Chặn đặt mới | Đánh dấu cần hỏi chị Linh. |
| 5 | Hạn mức là bao nhiêu giờ/tuần? | 10 giờ | Xác nhận con số. |
| 6 | Nếu đặt trùng ngày nhưng khác phòng? | Vẫn tính tổng | Kiểm tra logic cộng dồn theo `owner`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Người vượt hạn mức | Chưa biết, cần hỏi chị Linh | Cần chính sách nhân sự rõ ràng. |
| Hạn mức | 10 giờ/tuần | Đủ cho nhu cầu họp nhóm. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent tự ý đề xuất chặn đặt ngay lập tức cho người vượt hạn mức.
- Phát hiện bằng cách nào: Đọc kỹ đề bài yêu cầu làm rõ chính sách.
- Đã xử lý và kiểm lại ra sao: Đã ghi chú lại là cần hỏi chị Linh thay vì áp đặt logic chặn.