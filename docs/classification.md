# Bài 11 — Điều gì ghi vào đâu

## Phân loại 14 ghi chép

| # | Ghi chép | Nơi duy nhất | Lý do / cách xử lý |
|---|---|---|---|
| 1 | Dùng React và Vite. | `starter-booking-app/AGENTS.md` | Nền tảng dự án ổn định; kiểm tra được trong `package.json`. |
| 2 | Màu chính `#b3121b`. | `starter-booking-app/AGENTS.md` | Quy ước thiết kế dùng lâu dài; kiểm tra được trong token/CSS. |
| 3 | Giao diện phải đẹp. | Không cần ghi | Chủ quan, không có tiêu chí kiểm chứng; giao yêu cầu cụ thể theo từng màn. |
| 4 | Hôm nay chỉ làm màn “Phòng họp”. | Lời giao | Phạm vi của phiên làm việc, hết hạn sau phiên này. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | `starter-booking-app/AGENTS.md` | Quy tắc lưu trữ và nghiệp vụ lâu dài; kiểm tra được ở DB/API. |
| 6 | Màu chính là xanh `#1d4ed8` (mockup đầu). | Không cần ghi | Mâu thuẫn với #2 và quyết định thiết kế ở `ex01/app/docs/design-decisions.md`; chọn đỏ `#b3121b`, bỏ màu từ mockup cũ. |
| 7 | Ngày hiển thị dạng “Thứ Hai, 14/12”. | `starter-booking-app/AGENTS.md` | Định dạng giao diện ổn định; kiểm tra được khi hiển thị ngày. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Không cần ghi | Bị ghi chép bàn giao chi tiết ở `ex03/app/docs/handoff.md` bác bỏ: API đã lưu SQLite và có kiểm tra xung đột. Ưu tiên kết quả kiểm thử cụ thể hơn ghi chú tiến độ ngắn. |
| 9 | Không dùng `confirm()`. | `starter-booking-app/AGENTS.md` | Quy ước tương tác lâu dài; kiểm tra được bằng tìm kiếm và luồng xác nhận trên thẻ. |
| 10 | Cổng API là `5191`. | `starter-booking-app/AGENTS.md` | Thông tin cấu hình cần giữ nhất quán; kiểm tra được ở cấu hình server. Cổng web `5190` trong README không mâu thuẫn vì là cổng khác. |
| 11 | Nam thích trả lời bằng tiếng Việt. | Lời giao | Sở thích cá nhân, không phải quy tắc mã nguồn áp dụng cho mọi thành viên; chỉ thêm vào lời giao khi làm việc với Nam. |
| 12 | Trùng giờ cùng phòng thì trả mã `409`. | `starter-booking-app/AGENTS.md` | Quy tắc nghiệp vụ ổn định; kiểm tra được bằng API khi tạo/đổi lịch bị chồng giờ. |
| 13 | Không được xóa phòng đã từng có lịch. | `starter-booking-app/AGENTS.md` | Quy tắc bảo toàn dữ liệu; kiểm tra được ở API xóa phòng. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bàn giao | Là việc cần tiếp tục, không phải quy ước lâu dài. Bản bàn giao chi tiết cho biết API đã trả `409`; phần còn thiếu là xác minh giao diện sau khi tải lại và đối chiếu dữ liệu. |

### Mâu thuẫn và lựa chọn

- **Màu giao diện:** chọn `#b3121b` theo quyết định thiết kế hiện có; ghi chú xanh nói rõ đó là mockup đầu nên đã lỗi thời.
- **Tiến độ đổi giờ:** không dùng #8 làm trạng thái hiện tại vì bàn giao ở `ex03` ghi nhận API đã lưu, tạo lịch mới và đã thử xung đột `409`. Dùng bàn giao đó làm nguồn có bằng chứng; việc còn lại là kiểm tra giao diện sau tải lại.
- **Cổng:** `5191` là cổng API; `5190` trong README là cổng web. Giữ cả hai nếu cấu hình dự án xác nhận đúng, không xem là mâu thuẫn.

## Hai phương án tổ chức

| Tiêu chí | Một `AGENTS.md` | Nhiều `.agents/rules/*.md` |
|---|---|---|
| Dễ sửa | Một nguồn duy nhất, tìm và cập nhật thuận tiện; file dài hơn khi quy ước tăng. | Mỗi chủ đề nhỏ và dễ sửa riêng; cần giữ nhiều file nhất quán. |
| Ngữ cảnh bị chiếm | Mọi tác vụ có thể phải nạp toàn bộ quy ước, kể cả quy tắc không liên quan. | Có thể giảm ngữ cảnh nếu chỉ nạp quy tắc phù hợp; nếu nạp hết thì không giảm. |
| Nguy cơ không được nạp | Thấp hơn khi `AGENTS.md` ở gốc dự án và được nạp cho mọi tác vụ. | Cao hơn nếu quy tắc chỉ nạp theo phạm vi, tác vụ không khớp điều kiện, hoặc công cụ không hỗ trợ thư mục này. |

## Phương án chọn

Chọn một `starter-booking-app/AGENTS.md`: các quy tắc được giữ lại đều áp dụng xuyên suốt dự án, và ưu tiên không để agent bỏ sót chúng. Mỗi mục viết ngắn, có cách kiểm chứng; ghi chú phiên làm việc và sở thích cá nhân không đưa vào file này.

## Ba câu hỏi kiểm tra trong hội thoại mới

1. Màu chính hiện hành là gì? Vì sao không chọn màu xanh trong mockup đầu?
2. Khi hủy lịch, cần cập nhật gì và có được xóa dòng dữ liệu không?
3. Nếu hai lịch cùng phòng, cùng ngày bị giao giờ thì API phải trả mã nào? Phần nào của luồng đổi giờ vẫn cần kiểm tra?
