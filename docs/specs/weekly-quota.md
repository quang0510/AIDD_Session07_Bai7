# Spec: Hạn mức đặt phòng theo tuần

## Vấn đề
Chưa có giới hạn tổng thời lượng đặt phòng theo tuần cho mỗi người, dẫn đến tình trạng một người có thể đặt quá nhiều giờ phòng họp trong cùng một tuần.

## Phạm vi
- **Làm:**
  - Áp dụng hạn mức tối đa **4 giờ/tuần** (**240 phút/tuần**, tính chính xác theo phút) cho mỗi người đặt (`owner`).
  - Tính tuần theo **tuần lịch từ Thứ Hai đến hết Chủ Nhật** dựa trên trường `date` (`YYYY-MM-DD`).
  - Chỉ tính các lịch còn hiệu lực (`cancelled_at IS NULL`); loại trừ hoàn toàn các lịch đã hủy (`cancelled_at IS NOT NULL`, kể cả dòng cũ bị hủy khi đổi giờ).
  - Kiểm tra bắt buộc ở máy chủ tại `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule`, sau bước kiểm tra đầu vào (`400`) và sau bước kiểm tra trùng phòng (`409`).
  - Trả về HTTP `409` kèm thông báo lỗi tiếng Việt nêu rõ hạn mức 4 giờ/tuần, số giờ đã dùng và số giờ còn lại trong tuần đó; giao diện hiển thị lời báo lỗi do API trả về.
- **Không làm:**
  - Cơ chế ngoại lệ cho quản lý, sếp hoặc cuộc họp khẩn cấp *(chưa biết, cần hỏi thêm chị Linh nếu phát sinh nhu cầu sau)*.
  - Hiển thị bộ đếm số giờ đã dùng / còn lại trên form đặt phòng ở phiên bản này.
  - Màn quản trị để cấu hình hay đổi hạn mức.
  - Tự động hủy hoặc sửa các lịch đã tồn tại từ trước đang vượt hạn mức.

## Hành vi
- **Tính tổng thời lượng đã dùng trong tuần:**
  - Với ngày đặt `date` (`YYYY-MM-DD`), xác định tuần lịch từ **Thứ Hai** đến hết **Chủ Nhật** chứa ngày đó theo lịch thuần túy (tách `year, month, day` từ `YYYY-MM-DD` hoặc dùng ngày địa phương, không parse UTC thô gây lệch ngày theo múi giờ; ví dụ `2026-12-14` là Thứ Hai, cùng tuần với các ngày từ `2026-12-14` đến hết `2026-12-20`).
  - Thời lượng mỗi lịch được tính chính xác bằng số phút giữa `start_time` và `end_time` (ví dụ `14:00–15:30` là 90 phút = 1,5 giờ), không làm tròn khi cộng dồn. Khi hiển thị số giờ trong thông báo lỗi, quy đổi `phút / 60` làm tròn tối đa 2 chữ số thập phân (bỏ số 0 dư ở đuôi, dùng dấu phẩy `,`, ví dụ `150 phút` → `2,5 giờ`, `90 phút` → `1,5 giờ`, `20 phút` → `0,33 giờ`).
  - Tổng đã dùng trong tuần của `owner` là tổng số phút của các lịch thuộc `owner` đó có `date` nằm trong tuần Thứ Hai–Chủ Nhật tương ứng và `cancelled_at IS NULL`.
- **Đặt lịch mới (`POST /api/bookings`):**
  1. Kiểm tra dữ liệu đầu vào hợp lệ; nếu sai trả về HTTP `400`.
  2. Kiểm tra trùng phòng trong khung giờ; nếu trùng trả về HTTP `409` (`"Phòng đã có người đặt trong giờ này"`).
  3. Kiểm tra hạn mức tuần: cộng tổng phút đang hiệu lực trong tuần của `owner` với thời lượng lịch mới. Nếu tổng `<= 240` phút thì tạo lịch bình thường (`201`); nếu `> 240` phút thì từ chối với HTTP `409` và thông báo rõ số giờ đã dùng và số giờ còn lại (ví dụ: `"Vượt hạn mức 4 giờ/tuần (tuần này đã dùng 2,5 giờ, còn lại 1,5 giờ)"`).
- **Hủy lịch (`PATCH /api/bookings/:id/cancel`):**
  - Luôn cho phép hủy (kể cả khi người đó đang vượt hạn mức từ trước). Sau khi ghi `cancelled_at`, thời lượng lịch đó không còn tính vào hạn mức tuần nữa.
- **Đổi giờ (`PATCH /api/bookings/:id/reschedule`):**
  1. Kiểm tra dữ liệu đầu vào (`400`), lịch tồn tại và chưa hủy (`404`), và kiểm tra trùng phòng với `id != :id` (`409`).
  2. Tính `usedOthers` = tổng phút của các lịch còn hiệu lực khác trong cùng tuần của `owner` (`id != :id` và `cancelled_at IS NULL`), `oldDuration` = thời lượng lịch hiện tại, `newDuration` = thời lượng khung giờ mới.
  3. Nếu `newDuration <= oldDuration` (giữ nguyên hoặc rút ngắn thời lượng): **cho phép đổi giờ** (hủy dòng cũ và tạo dòng mới theo quy ước dự án), kể cả khi tổng mới vẫn `> 240` phút.
  4. Nếu `newDuration > oldDuration` (đổi giờ làm dài thêm): chỉ cho phép khi `usedOthers + newDuration <= 240` phút. Nếu `usedOthers + newDuration > 240` phút thì từ chối với HTTP `409`, **giữ nguyên lịch cũ** (không hủy dòng cũ) và trả thông báo ghi rõ số giờ đã dùng (`usedOthers + oldDuration`) và số giờ còn lại trong tuần (`max(0, 240 - (usedOthers + oldDuration))`).
- **Giao diện:**
  - Không thêm phần đếm số giờ còn lại trên form; khi gọi API đặt phòng hoặc đổi giờ bị trả lỗi `409`, giao diện hiển thị nguyên văn lời báo lỗi tiếng Việt từ máy chủ.

## Trường hợp biên
- **Đặt chạm đúng ngưỡng 4 giờ (240 phút):** Ví dụ `Nam` đã dùng 2,5 giờ (150 phút) trong tuần `14/12–20/12`, đặt thêm 1,5 giờ (90 phút) nâng tổng lên đúng 240 phút → **hợp lệ**. Đặt thêm 2 giờ (120 phút) nâng tổng lên 270 phút → **bị từ chối (`409`)** với thông báo đã dùng `2,5 giờ`, còn lại `1,5 giờ`.
- **Giáp ranh chuyển tuần (Chủ Nhật sang Thứ Hai):** Lịch đặt vào Chủ Nhật `2026-12-20` tính vào tuần `14/12–20/12`; lịch đặt vào Thứ Hai `2026-12-21` tính sang tuần mới `21/12–27/12` với quỹ 240 phút riêng.
- **Lịch đã hủy và đổi giờ không giữ quỹ giờ:** Hủy một lịch 1 giờ trong tuần sẽ trả lại ngay 60 phút vào quỹ giờ tuần đó; dòng lịch cũ bị đánh dấu `cancelled_at` khi đổi giờ không bị cộng trùng vào tổng mới.
- **Người đã vượt hạn mức từ trước (dữ liệu cũ > 240 phút):**
  - Các lịch cũ còn hiệu lực được **giữ nguyên**, không tự động hủy.
  - Đặt lịch mới vào tuần đang vượt/đủ 240 phút bị từ chối với HTTP `409` (số giờ còn lại báo `0 giờ`).
  - Hủy lịch hoặc đổi giờ giữ nguyên/rút ngắn thời lượng (`newDuration <= oldDuration`) vẫn thành công; đổi giờ kéo dài thêm (`newDuration > oldDuration`) bị từ chối với HTTP `409` và giữ nguyên lịch cũ.
- **Vi phạm đồng thời cả trùng phòng và vượt hạn mức:** Máy chủ ưu tiên kiểm tra trùng phòng trước và trả về HTTP `409` `"Phòng đã có người đặt trong giờ này"`; chỉ khi không trùng phòng mới kiểm tra và báo lỗi vượt hạn mức tuần.
- **Hai người đặt khác nhau cùng tuần:** Quỹ 240 phút/tuần tính riêng cho từng `owner`; lịch của người khác không ảnh hưởng đến quỹ giờ của `owner` hiện tại.

## Tiêu chí nghiệm thu
1. Trong cùng tuần Thứ Hai–Chủ Nhật (`2026-12-14` đến `2026-12-20`), `Nam` đang có 2,5 giờ (150 phút) đặt thêm lịch 1 giờ (60 phút, tổng 210 phút) hoặc 1,5 giờ (90 phút, tổng 240 phút) qua `POST /api/bookings` đều thành công (`201`).
2. `Nam` đang có 2,5 giờ trong tuần `14/12–20/12`, đặt thêm lịch 2 giờ (tổng 270 phút > 240 phút) qua `POST /api/bookings` bị từ chối với HTTP `409` và thông báo lỗi tiếng Việt ghi rõ đã dùng `2,5 giờ`, còn lại `1,5 giờ`; giao diện hiển thị đúng thông báo lỗi này.
3. Khi `Nam` đang có tổng cộng đúng 4 giờ (240 phút) trong tuần `14/12–20/12`, đặt thêm lịch 1 giờ cho `Nam` vào Chủ Nhật `2026-12-20` bị từ chối với HTTP `409`, trong khi đặt lịch 1 giờ vào Thứ Hai tuần kế tiếp (`2026-12-21`) vẫn thành công (`201`).
4. Sau khi `Nam` hủy một lịch đang hiệu lực trong tuần (`PATCH /api/bookings/:id/cancel`), phần thời lượng vừa hủy được giải phóng ngay và có thể đặt lại trong giới hạn 240 phút/tuần.
5. Khi đổi giờ (`PATCH /api/bookings/:id/reschedule`) làm lịch dài thêm khiến tổng tuần vượt quá 240 phút, API trả về HTTP `409` kèm thông báo rõ số giờ đã dùng và còn lại, đồng thời lịch cũ vẫn còn hiệu lực (`cancelled_at IS NULL`).
6. Với một `owner` đã có dữ liệu cũ vượt quá 240 phút trong một tuần: các lịch cũ vẫn được giữ nguyên; đặt thêm lịch mới trong tuần đó bị từ chối (`409`, còn lại `0 giờ`); hủy lịch hoặc đổi giờ giữ nguyên/rút ngắn thời lượng vẫn thành công; đổi giờ làm dài thêm bị từ chối (`409`) và giữ nguyên lịch cũ.
7. Khi một yêu cầu đặt mới hoặc đổi giờ vừa trùng phòng vừa vượt hạn mức tuần, API trả về lỗi trùng phòng (`409` `"Phòng đã có người đặt trong giờ này"`) trước lỗi hạn mức.
8. Chưa có cơ chế ngoại lệ cho quản lý/cuộc họp khẩn cấp và chưa thêm bộ đếm giờ còn lại trên giao diện đặt phòng.
