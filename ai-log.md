# Nhật ký giao việc — Bài 11

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “làm phần còn thiếu vào ex11” (sau khi chấm 37/100: thiếu tệp quy ước, ai-log, evidence) | Tạo `ex11/AGENTS.md` (bản quy ước áp dụng tại `starter-booking-app/AGENTS.md`), điền `ex11/ai-log.md`, thêm `ex11/evidence/` | So từng dòng `ex11/AGENTS.md` với `starter-booking-app/AGENTS.md`; kiểm tra cây thư mục `ex11/` |
| 2 | “Màu chính hiện hành là gì? Vì sao không dùng màu xanh trong mockup đầu?” (hội thoại mới, chỉ nạp AGENTS.md + classification) | Trả lời `#b3121b`, dẫn `AGENTS.md:4` và `src/styles.css:2`; giải thích xanh `#1d4ed8` là mockup đầu đã lỗi thời | Mở `src/styles.css:2` thấy `--primary: #b3121b;`; grep `1d4ed8` chỉ còn trong tài liệu, không có trong mã nguồn |
| 3 | “Khi hủy lịch, cần cập nhật gì và có được xóa dòng dữ liệu không?” | Ghi `cancelled_at`, giữ dòng, không xóa cứng; dẫn `AGENTS.md:5`, `server/index.js:70` | Đọc `server/index.js:70` thấy `UPDATE bookings SET cancelled_at = ?`, không có `DELETE`; UI chỉ lọc khỏi danh sách ở `src/MyBookings.jsx:59` |
| 4 | “Hai lịch cùng phòng, cùng ngày giao giờ thì API trả mã nào? Phần nào của luồng đổi giờ còn cần kiểm tra?” | Trả lời HTTP `409`; dẫn `server/index.js:58-60` (tạo) và `server/index.js:97-100` (đổi giờ); phần còn thiếu là xác minh giao diện sau tải lại và đối chiếu dữ liệu | Đọc hai đoạn mã thấy `return send(response, 409, …)`; đối chiếu kết luận với `ex03/app/docs/handoff.md` và `ex11/docs/classification.md:20` |
| 5 | “Chạy app và chụp ảnh bằng chứng giao diện.” | Chạy API `5191` + web `5190`, chụp màn Phòng họp và Lịch của tôi | Xem ảnh `evidence/ui-rooms.png`, `evidence/ui-my-bookings.png`; đối chiếu màu đỏ và mẫu ngày “Thứ Hai, 14/12” |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Bản nộp đầu tiên chỉ có `docs/classification.md` và `docs/team-notes.md`; thiếu tệp quy ước thực tế, `ai-log.md` và thư mục `evidence/` có ảnh, nên không chứng minh được agent đã nạp đúng quy ước trong hội thoại mới.
- Phát hiện bằng cách nào: Đọc phản hồi chấm bài (37/100) và duyệt lại cây thư mục `ex11/`.
- Đã xử lý và kiểm lại ra sao: Thêm `AGENTS.md` đồng bộ với `starter-booking-app/AGENTS.md`; điền nhật ký này; tạo `evidence/` gồm biên bản hội thoại mới (`new-conversation.md`), bảng đối chiếu quy ước với mã nguồn (`conventions-check.md`) và ảnh chụp (`*.png`). Kiểm lại bằng cách chạy một hội thoại mới chỉ nạp `AGENTS.md`, thấy agent trả lời đúng cả 3 câu kèm dẫn chứng `file:dòng`.
