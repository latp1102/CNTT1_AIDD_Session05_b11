# Biên bản hội thoại kiểm tra mới

- Thời điểm: 12/12/2026
- Cách chạy: mở một agent mới, chỉ nạp `starter-booking-app/AGENTS.md` (và `docs/classification.md`), không nhắc lại quy ước trong lời giao.
- Mục đích: chứng minh agent tự đọc và áp dụng đúng quy ước, không phải do người dùng nhắc trong câu hỏi.

## Lời giao

> “Bạn là một agent mới, chưa biết gì về dự án… Trả lời đúng 3 câu, mỗi câu nêu câu trả lời + dẫn chứng (tệp:dòng hoặc lệnh grep cụ thể): 1. Màu chính hiện hành… 2. Khi hủy lịch… 3. Hai lịch cùng phòng, cùng ngày bị giao giờ… Cuối cùng thêm mục ‘Quy ước đã thấy’.”

## Agent trả về (nguyên văn)

1. **Màu chính hiện hành là `#b3121b`.** Không dùng xanh `#1d4ed8` vì đó là màu của mockup đầu, đã lỗi thời và mâu thuẫn với quyết định thiết kế hiện có — chọn đỏ theo token/CSS. Dẫn chứng: `AGENTS.md:4` (`#b3121b`), `src/styles.css:2` (`--primary: #b3121b;`); lý do bỏ xanh ở `ex11/docs/classification.md:12,24`.

2. **Hủy lịch: ghi `cancelled_at`, giữ nguyên dòng, không xóa cứng.** Dẫn chứng: `AGENTS.md:5`; mã nguồn `server/index.js:70` dùng `UPDATE bookings SET cancelled_at = ? ...` (không `DELETE`), và phía UI chỉ lọc khỏi danh sách hiển thị: `src/MyBookings.jsx:59`.

3. **Hai lịch cùng phòng, cùng ngày giao giờ → API trả HTTP `409`.** Dẫn chứng: `AGENTS.md:9`; `server/index.js:58-60` (tạo) và `server/index.js:97-100` (đổi giờ). Phần luồng đổi giờ **còn cần kiểm tra**: xác minh giao diện sau khi tải lại trang và đối chiếu dữ liệu (không phải phần API, vì API đã lưu/lưu SQLite và đã trả `409`). Dẫn chứng: `classification.md:14,20,25`; UI cập nhật state cục bộ ở `src/MyBookings.jsx:103-107`.

**Quy ước đã thấy** (từ `AGENTS.md`):
- Giữ React + Vite, kiểm tra `package.json` trước khi đổi nền tảng.
- Màu chính `#b3121b`, dùng nhất quán với token/CSS.
- Hủy lịch: giữ dòng, ghi `cancelled_at`, không xóa cứng.
- Hiển thị ngày mẫu “Thứ Hai, 14/12”.
- Không dùng `confirm()`; xác nhận trong giao diện.
- API cổng `5191`, web cổng `5190`; kiểm tra cấu hình trước khi đổi cổng.
- Trùng giờ cùng phòng/ngày → HTTP `409`.
- Không xóa phòng đã từng có lịch; kiểm tra lịch sử trước khi xóa.

## Kết luận kiểm tra

| Câu | Đúng theo quy ước? | Đối chiếu mã nguồn |
|---|---|---|
| Màu chính + lý do bỏ xanh | Đúng | `src/styles.css:2`, grep `1d4ed8` trong `src/` = 0 kết quả |
| Hủy lịch giữ dòng, ghi `cancelled_at` | Đúng | `server/index.js:70`; không có lệnh `DELETE` nào trong `src/` + `server/` |
| Trùng giờ trả `409`, phần cần kiểm tra còn lại | Đúng | `server/index.js:60`, `server/index.js:100` |

Ảnh chụp biên bản: `new-conversation.png`.
