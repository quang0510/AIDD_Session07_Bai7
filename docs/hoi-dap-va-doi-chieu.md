# Hỏi đáp, đối chiếu spec và tính tay kiểm chứng (`ex07`)

Tài liệu liên quan:
- Yêu cầu gốc: [`request.md`](./request.md)
- Spec hoàn chỉnh: [`specs/weekly-quota.md`](./specs/weekly-quota.md)
- Dữ liệu mẫu kiểm chứng: [`starter-booking-app/server/db.js`](../../starter-booking-app/server/db.js)

## 1. Bảng hỏi đáp từng câu với agent ở hội thoại mới

> Hội thoại hỏi đáp chạy ở subagent độc lập (`830d33d5`), hỏi từng câu một qua 8 lượt; người dùng quyết định toàn bộ, chưa viết code.

| Câu hỏi của agent | Khuyên | Bạn chọn | Lý do |
|---|---|---|---|
| **1.** Mỗi người được đặt tối đa bao nhiêu giờ mỗi tuần, áp dụng chung theo `owner` hay có ngoại lệ, và lịch thời lượng lẻ tính theo phút hay làm tròn? | Đặt **5 giờ/tuần**, áp dụng chung theo `owner`, tính chính xác theo **phút** (300 phút/tuần) để khớp lịch `14:00–15:30` và tránh sai số làm tròn. | **4 giờ/tuần (240 phút/tuần)**, áp dụng chung theo `owner`, tính theo phút *(chọn khác lời khuyên 5 giờ)* | Với dữ liệu mẫu tuần `14/12` Nam đang có 2,5 giờ (150 phút), chọn ngưỡng 4 giờ giúp bấm thử được ngay cả ca đặt thêm 1 giờ hợp lệ (3,5 giờ) lẫn ca đặt thêm 2 giờ vượt ngưỡng (4,5 giờ). |
| **2.** Một "tuần" được tính theo tuần lịch Thứ Hai–Chủ Nhật, Chủ Nhật–Thứ Bảy, hay cửa sổ trượt 7 ngày? | Tính theo **tuần lịch từ Thứ Hai đến hết Chủ Nhật** theo `date` (`YYYY-MM-DD`). | **Tuần lịch từ Thứ Hai đến hết Chủ Nhật** *(đồng ý)* | Khớp thói quen làm việc tại Việt Nam, dữ liệu mẫu `db.js` bắt đầu đúng Thứ Hai `2026-12-14`, người dùng dễ tự nhẩm quỹ giờ tuần. |
| **3.** Lịch đã hủy (`cancelled_at IS NOT NULL`, kể cả dòng cũ khi đổi giờ) có loại trừ khỏi tổng giờ tuần không? | **Loại trừ hoàn toàn**, chỉ tính lịch `cancelled_at IS NULL`. | **Loại trừ hoàn toàn**, chỉ tính lịch `cancelled_at IS NULL` *(đồng ý)* | Nhất quán với quy ước trong `AGENTS.md` ("Lịch đã hủy không hiện và không giữ chỗ"), hủy xong được trả lại quỹ giờ. |
| **4.** Khi đổi giờ (`PATCH /api/bookings/:id/reschedule`), nhất là làm dài thêm, kiểm tra hạn mức thế nào? | Tính tổng phút các lịch còn hiệu lực khác cùng tuần (`id != :id`) + thời lượng mới; vượt `240` phút thì từ chối và giữ nguyên lịch cũ. | **Từ chối nếu làm dài thêm khiến tổng mới > 240 phút**, giữ nguyên lịch cũ; giữ nguyên/rút ngắn thời lượng thì cho phép *(đồng ý có làm rõ ca rút ngắn)* | Chặn lách luật bằng cách đặt lịch ngắn rồi nới dài, đồng thời không chặn người dùng thu gọn lịch của mình. |
| **5.** Với người đã vượt hạn mức từ trước (dữ liệu cũ > 240 phút), xử lý đặt mới, hủy và đổi giờ thế nào? | Giữ nguyên lịch cũ; từ chối đặt mới; luôn cho phép hủy; đổi giờ chỉ chặn khi `newDuration > oldDuration` và tổng mới > 240, còn `newDuration <= oldDuration` vẫn cho phép. | **Áp dụng đúng theo lời khuyên** *(đồng ý)* | Không xóa nhầm lịch hợp lệ cũ và không làm tình trạng vượt hạn mức nặng thêm, nhưng vẫn cho phép dời giờ hoặc rút ngắn để giảm tải. |
| **6.** Kiểm tra hạn mức ở đâu (API hay UI), mã lỗi HTTP nào, lời báo ra sao và UI có hiện bộ đếm giờ không? | Kiểm tra ở backend, trả **HTTP `400`** với câu chung, UI tùy chọn hiện dòng đếm giờ còn lại. | Trả **HTTP `409`** kèm câu báo **ghi rõ số giờ đã dùng và còn lại**; giao diện chỉ hiện lỗi từ API, **không thêm** bộ đếm giờ trên form *(chọn khác lời khuyên)* | `409` nhất quán với nhóm xung đột nghiệp vụ trong `server/index.js`; ghi rõ đã dùng/còn lại giúp người dùng biết đặt lại bao nhiêu giờ cho vừa, còn bỏ bộ đếm trên UI giúp phạm vi gọn cho bản đầu. |
| **7.** Nếu một yêu cầu vừa trùng phòng vừa vượt hạn mức tuần thì kiểm tra và báo lỗi nào trước? | Kiểm tra **trùng phòng trước**, rồi mới kiểm tra **hạn mức tuần** (sau validate `400`). | **Kiểm tra trùng phòng trước, hạn mức sau** *(đồng ý)* | Giữ nguyên thứ tự hiện có trong `server/index.js`; phòng đã có người đặt thì báo bận ngay cho tự nhiên. |
| **8.** Có làm cơ chế ngoại lệ cho quản lý/cuộc họp khẩn cấp trong phiên bản này không? | Chưa nên làm ngoại lệ, áp dụng chung 4 giờ/tuần và ghi chú để hỏi thêm chị Linh. | **Chưa biết, cần hỏi chị Linh** (tạm chưa làm ngoại lệ trong phiên bản này, đưa vào mục Không làm) *(ghi nhận mở chờ chị Linh)* | Tránh tự đoán quyền/quy trình duyệt ngoại lệ khi hệ thống chưa có bảng người dùng hay phân quyền. |

## 2. Đối chiếu spec với từng câu đã chốt & chỗ đã sửa

Sau khi agent viết nháp [`specs/weekly-quota.md`](./specs/weekly-quota.md), đã đối chiếu từng dòng với 8 câu trả lời và sửa 3 chỗ lệch/thiếu trực tiếp trong spec (không viết code):

| Điểm đối chiếu | Chỗ lệch/thiếu phát hiện khi đọc lại spec | Đã sửa thế nào trong `specs/weekly-quota.md` |
|---|---|---|
| Câu 1 (tính theo phút & lời báo ở Câu 6) | Spec chưa quy định cách hiển thị khi phút lẻ không phải bội số 30 phút (như `20 phút`), dễ sinh số thập phân dài (`0.333333... giờ`). | Bổ sung vào mục `## Hành vi`: khi hiển thị trong thông báo lỗi, quy đổi `phút / 60` làm tròn tối đa 2 chữ số thập phân, bỏ số 0 dư và dùng dấu phẩy (ví dụ `150 phút` → `2,5 giờ`, `20 phút` → `0,33 giờ`). |
| Câu 2 (tuần Thứ Hai–Chủ Nhật từ `YYYY-MM-DD`) | Spec chưa cảnh báo tránh parse chuỗi `YYYY-MM-DD` theo UTC thô (`new Date('2026-12-14')`), dễ lệch thứ khi múi giờ âm/nửa đêm. | Bổ sung vào mục `## Hành vi`: xác định Thứ Hai–Chủ Nhật theo lịch thuần túy (tách `year, month, day` từ `YYYY-MM-DD` hoặc giờ địa phương). |
| Câu 8 & Tiêu chí 3 | Mục Không làm dòng 16 ghi hẹp là `"đổi ngưỡng hạn mức theo từng người"`; Tiêu chí 3 chưa ghi rõ thời lượng đặt thử vào Chủ Nhật `20/12` vs Thứ Hai `21/12`. | Chỉnh lại mục Không làm thành `"Màn quản trị để cấu hình hay đổi hạn mức"`, và bổ sung cụ thể đặt **1 giờ** vào Chủ Nhật `2026-12-20` (bị `409`) so với đặt **1 giờ** vào Thứ Hai `2026-12-21` (thành công `201`). |

## 3. Tính tay hai tiêu chí bằng dữ liệu mẫu (tuần `14/12/2026`) để chắc bấm thử được

Kiểm tra từ dữ liệu khởi tạo trong [`starter-booking-app/server/db.js`](../../starter-booking-app/server/db.js):
- Các bản ghi mẫu (`cancelled_at` đều `NULL`):
  1. `id = 1`: Phòng Sen (`room_id = 1`), `owner = 'Nam'`, `'Họp nhóm tuần'`, `date = '2026-12-14'` (**Thứ Hai**), `09:00–10:00` → **60 phút (1 giờ)**.
  2. `id = 2`: Phòng Mai (`room_id = 3`), `owner = 'Nam'`, `'Demo cho khách'`, `date = '2026-12-15'` (**Thứ Ba**), `14:00–15:30` → **90 phút (1,5 giờ)**.
  3. `id = 3`: Phòng Trúc (`room_id = 2`), `owner = 'Hà'`, `'Phỏng vấn'`, `date = '2026-12-14'`, `13:30–14:30` → **60 phút** của `'Hà'` (không cộng vào Nam).
- **Tổng số giờ Nam đang có trong tuần `14/12/2026 – 20/12/2026`:**
  `60 + 90 = 150 phút = 2,5 giờ`.
- **Quỹ giờ còn lại của Nam trong tuần (hạn mức 240 phút = 4 giờ):**
  `240 - 150 = 90 phút = 1,5 giờ`.

### Tính tay Tiêu chí 1 (Đặt thêm hợp lệ trong hạn mức)
- **Thao tác bấm thử trên màn `Đặt phòng`:** Giữ nguyên dữ liệu mặc định trên form (`Phòng Sen`, `date = 2026-12-16` — Thứ Tư, `09:00` → `10:00`, nhập `Nội dung = "Họp thử 1"`).
- **Kiểm tra điều kiện xung đột trước:** Ngày `2026-12-16` chưa có lịch nào ở Phòng Sen trong dữ liệu mẫu → **không trùng phòng**.
- **Tính tay hạn mức:** Thời lượng mới = `60 phút` (`1 giờ`). Tổng mới của Nam = `150 + 60 = 210 phút = 3,5 giờ <= 240 phút` (hoặc nếu chọn `09:00` → `10:30` là `90 phút`, tổng = `150 + 90 = 240 phút = 4 giờ <= 240 phút`).
- **Kết quả kỳ vọng khi bấm thử:** Máy chủ trả `201`, giao diện hiện `"Đã đặt phòng"`, lịch xuất hiện trong `Lịch của tôi`.

### Tính tay Tiêu chí 2 (Đặt vượt hạn mức bị từ chối `409`)
- **Thao tác bấm thử trên màn `Đặt phòng` (với DB ban đầu nơi Nam đang có 2,5 giờ):** Chọn `Phòng Sen`, `date = 2026-12-16` (Thứ Tư cùng tuần `14/12–20/12`), `09:00` → `11:00`, nhập `Nội dung = "Họp thử quá hạn mức"`.
- **Kiểm tra điều kiện xung đột trước:** Phòng Sen trống vào sáng `2026-12-16` → qua bước kiểm tra trùng phòng để chắc chắn chạm đúng quy tắc hạn mức.
- **Tính tay hạn mức:** Thời lượng mới = `120 phút` (`2 giờ`). Tổng mới của Nam = `150 + 120 = 270 phút = 4,5 giờ > 240 phút`.
- **Kết quả kỳ vọng khi bấm thử:** Máy chủ trả HTTP `409`, không ghi vào DB, giao diện hiện lời báo tiếng Việt ghi rõ đã dùng `2,5 giờ`, còn lại `1,5 giờ`.
