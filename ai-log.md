# Nhật ký giao việc (`ex07`)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đọc request.md, AGENTS.md, server/db.js, server/index.js. Người dùng quyết định, bạn chỉ hỏi và khuyên. Hỏi từng câu một kèm Khuyên rồi chờ trả lời; chưa viết code và chưa viết spec.` *(8 lượt hỏi đáp qua subagent `830d33d5`)* | Agent lần lượt hỏi đủ 8 câu (hạn mức/phút, đầu tuần, lịch đã hủy, đổi giờ dài thêm, vượt từ trước, điểm kiểm tra & lời báo, thứ tự kiểm tra với trùng phòng, ngoại lệ) kèm Khuyên từng câu. | Trả lời từng câu theo đúng nhu cầu (chọn khác lời khuyên ở Câu 1: `4 giờ` thay vì `5 giờ` và Câu 6: `HTTP 409 + chi tiết giờ + không thêm đếm giờ UI`; ghi `"Chưa biết, cần hỏi chị Linh"` ở Câu 8). |
| 2 | `Viết duy nhất tệp ex07/docs/specs/weekly-quota.md đủ 5 phần bám sát 8 câu đã chốt. Tuyệt đối không viết hay sửa code.` | Tạo `docs/specs/weekly-quota.md` (57 dòng) gồm đủ 5 phần `Vấn đề`, `Phạm vi`, `Hành vi`, `Trường hợp biên`, `Tiêu chí nghiệm thu`. | Đọc từng dòng đối chiếu với 8 câu đã chốt trong `docs/hoi-dap-va-doi-chieu.md`, phát hiện 3 chỗ lệch/thiếu nhỏ (định dạng phút lẻ khi chia 60, tính tuần lịch tránh UTC, diễn đạt Tiêu chí 3 & Không làm) và sửa lại trực tiếp trong `weekly-quota.md`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Ngưỡng hạn mức và đơn vị tính | `4 giờ/tuần` (`240 phút`), tính theo phút, dùng tuần Thứ Hai–Chủ Nhật | Với 2,5 giờ dữ liệu mẫu của Nam trong tuần `14/12`, ngưỡng 4 giờ dễ bấm thử cả ca hợp lệ (+1h) lẫn ca vượt (+2h). |
| Xử lý người vượt hạn mức từ trước & đổi giờ | Giữ lịch cũ; chặn đặt mới; cho phép hủy và đổi giờ giữ nguyên/rút ngắn; chặn đổi giờ kéo dài vượt `240` phút | Không phá lịch hợp lệ cũ và không làm vượt thêm, đồng thời vẫn cho thu gọn/dời giờ họp. |
| Mã lỗi & thông báo khi vượt hạn mức | HTTP `409` ghi rõ đã dùng/còn lại; không thêm bộ đếm giờ trên UI | Khớp lỗi xung đột nghiệp vụ (`409`), thông báo rõ số giờ giúp người dùng biết đặt lại bao lâu cho vừa. |
| Ngoại lệ quản lý / cuộc họp khẩn cấp | `Chưa biết, cần hỏi chị Linh` (tạm chưa làm ở bản này) | Chưa có phân quyền/bảng người dùng, không tự đoán để tránh lách luật. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Sau khi viết `docs/specs/weekly-quota.md`, dù đã bám sát 8 câu chốt, bản nháp của agent vẫn thiếu quy tắc làm tròn hiển thị khi số phút lẻ không phải bội số 30 (như `20 phút` sẽ bị `0.3333... giờ`), thiếu ghi chú tách `YYYY-MM-DD` theo lịch thuần túy để tránh lệch thứ vì UTC, và Tiêu chí 3 chưa ghi rõ thời lượng đặt thử (`1 giờ`) vào `20/12` vs `21/12`.
- **Phát hiện bằng cách nào:** Đối chiếu từng dòng `weekly-quota.md` với 8 câu chốt, mã `db.js` / `MyBookings.jsx` và tính tay hai tiêu chí trên dữ liệu mẫu tuần `14/12`.
- **Đã xử lý và kiểm lại ra sao:** Đã chỉnh lại 3 chỗ trên trong `docs/specs/weekly-quota.md`, tính tay kiểm chứng 2 tiêu chí (`150 + 60 = 210 <= 240` và `150 + 120 = 270 > 240`), xác nhận không có bất kỳ tệp code nào bị sửa.
