# Đối chiếu quy ước với mã nguồn

Mỗi quy ước giữ lại trong `AGENTS.md` đều kiểm chứng được bằng một vị trí cụ thể trong dự án.

| # | Quy ước (AGENTS.md) | Bằng chứng trong mã nguồn | Cách kiểm |
|---|---|---|---|
| 1 | Giữ React + Vite | `package.json` có `react`, `react-dom`, `vite`, `@vitejs/plugin-react` | Đọc `package.json` |
| 2 | Màu chính `#b3121b` | `src/styles.css:2` → `--primary: #b3121b;` | `grep b3121b src/` |
| 3 | Hủy lịch ghi `cancelled_at`, không xóa dòng | `server/index.js:70` → `UPDATE bookings SET cancelled_at = ?`; `server/index.js:40` lọc `cancelled_at IS NULL` | Không có `DELETE` trong `src/` và `server/` |
| 4 | Ngày dạng “Thứ Hai, 14/12” | `src/MyBookings.jsx:3-12` → `formatDate` trả `` `${weekday}, ${dd}/${mm}` `` | Đọc hàm `formatDate` |
| 5 | Không dùng `confirm()` | Không có `confirm(` trong `src/`; xác nhận nằm trên thẻ ở `src/MyBookings.jsx:147-165` | `grep confirm\( src/ server/` = 0 |
| 6 | API `5191`, web `5190` | `server/index.js:125` → `.listen(5191, …)`; `package.json` → `vite --port 5190`; `vite.config.js:4` proxy `/api → 5191` | Đọc 3 tệp cấu hình |
| 7 | Trùng giờ → HTTP `409` | `server/index.js:60` (tạo) và `server/index.js:100` (đổi giờ) | Đọc 2 nhánh API |
| 8 | Không xóa phòng đã từng có lịch | Không có endpoint xóa phòng; chỉ có phòng/lịch đọc và hủy mềm | `grep DELETE server/` = 0 |

## Kết quả lệnh kiểm tra (chạy 12/12/2026)

```text
$ grep -R "confirm(" starter-booking-app/src starter-booking-app/server
(không có kết quả)

$ grep -R "DELETE" starter-booking-app/src starter-booking-app/server
(không có kết quả)

$ grep -R "1d4ed8" starter-booking-app/src
(không có kết quả — màu xanh chỉ còn trong tài liệu mockup cũ)

$ grep -n "cancelled_at" starter-booking-app/server/index.js
40: WHERE b.cancelled_at IS NULL
58: ... AND cancelled_at IS NULL AND start_time < ? AND end_time > ?
70: UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL
97: ... AND cancelled_at IS NULL AND id != ? ...
106: UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL

$ grep -n "409" starter-booking-app/server/index.js
60: if (clash) return send(response, 409, {error: 'Phòng đã có người đặt trong giờ này'});
100: return send(response, 409, {error: 'Phòng đã có người đặt trong giờ này'});
```

> Ghi chú: nếu chạy `grep -R` trên Windows bằng PowerShell, dùng `Select-String` thay thế; kết quả tương đương.
