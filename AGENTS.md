# Quy ước starter-booking-app

> Bản quy ước thực tế được áp dụng tại `starter-booking-app/AGENTS.md`. Chép nguyên văn để đối chiếu.

- Giữ React và Vite; kiểm tra `package.json` trước khi đổi nền tảng.
- Màu chính là `#b3121b`; dùng nhất quán với token/CSS hiện có.
- Khi hủy lịch, giữ dòng dữ liệu và ghi `cancelled_at`; không xóa cứng lịch.
- Hiển thị ngày theo mẫu “Thứ Hai, 14/12”.
- Không dùng `confirm()`; dùng xác nhận trong giao diện.
- API chạy cổng `5191`; web chạy cổng `5190`. Kiểm tra cấu hình trước khi đổi cổng.
- Lịch cùng phòng, cùng ngày có giờ giao nhau phải bị từ chối với HTTP `409`.
- Không xóa phòng đã từng có lịch; kiểm tra lịch sử trước khi xóa.
