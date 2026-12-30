# Kết quả bài tập — Lời giao review dùng lại được cho cả nhóm

## 1. Bộ review và lời giao một câu

- **Tệp checklist dùng chung:** `docs/reviews/review-checklist.md` (hiện tại là bản `v1.1` sau khi cập nhật lỗi bỏ sót; có đủ 4 phần: Phạm vi, Checklist, Mẫu báo cáo, Điều không được làm; không bắt buộc công cụ trả phí).
- **Lời giao một câu cho cả nhóm:**
  > Hãy review dự án hiện tại theo đúng phạm vi, checklist, mẫu báo cáo và các điều không được làm trong `docs/reviews/review-checklist.md`, chỉ báo cáo các phát hiện có bằng chứng trong mã nguồn hoặc chạy thử và để trống cột Phân loại cho người kiểm.

## 2. Kết quả chạy ở hội thoại mới trên hai nhánh

Cùng một lời giao một câu được chạy ở hai hội thoại độc lập hoàn toàn với checklist `v1.0`:

| Nhánh | Mô tả | Tệp báo cáo | Số phát hiện | Cột `Phân loại` | Có cách tái hiện |
|---|---|---|---|---|---|
| `main` | `starter-booking-app` nguyên bản | `docs/reviews/report-v1-main.md` | 5 | Để trống đúng quy định | 5/5 |
| `feature/room-search` | Nhánh mở rộng thêm bộ lọc tên phòng (`q`) và sức chứa tối thiểu (`minCapacity`) | `docs/reviews/report-v1-feature.md` | 7 | Để trống đúng quy định | 7/7 |

Cả hai báo cáo dùng chung đúng 1 cấu trúc bảng, cùng mã mục checklist (`A1`, `B2`, `B3`, `C2`, `D2`) nên có thể so sánh trực tiếp giữa các nhánh: 5 phát hiện nền tảng lặp lại nhất quán trên cả hai nhánh, và nhánh `feature/room-search` phát hiện thêm 2 vấn đề mới thuộc phần tính năng lọc phòng (`minCapacity=abc` im lặng trả `200 []`, và thiếu trạng thái rỗng/test cho bộ lọc mới).

## 3. Kiểm chứng phát hiện và tính tỉ lệ đúng (7 phát hiện)

Đã tự kiểm chứng **7 phát hiện** (5 phát hiện từ `main` và 2 phát hiện đặc thù từ `feature/room-search`) bằng cách chạy thử trực tiếp trên server (`evidence/verify-findings.txt`) và đối chiếu mã nguồn:

| # | Nguồn (nhánh) | Phát hiện (tóm tắt) | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | `main` & `feature/room-search` | Không giới hạn kích thước request body (`for await (const chunk of request) raw += chunk`) | Cao | Gửi payload 5 MB tới `POST /api/bookings` (`evidence/verify-findings.txt`) -> server đọc hết 5 MB rồi mới trả `400` thay vì ngắt sớm `413` | đã xác nhận | Đúng hoàn toàn |
| 2 | `main` & `feature/room-search` | `POST /api/bookings` lưu `owner` và `title` chưa `.trim()` vào CSDL | Trung bình | Gửi `owner: " Nam "`, `title: "  Hop tuan  "` -> trả `201`, nhưng `GET /api/bookings?owner=Nam` không thấy bản ghi (`evidence/verify-findings.txt`) | đã xác nhận | Đúng hoàn toàn |
| 3 | `main` & `feature/room-search` | `PATCH /api/bookings/:id/reschedule` không kiểm tra giờ bắt đầu mới (`startTime`) đã qua hay chưa | Trung bình | Tạo lịch `23:00–23:30` hôm nay (`2026-12-30`), đổi giờ về `00:00–00:30` lúc `14:45` -> server trả `200` (`evidence/verify-findings.txt`) | đã xác nhận | Đúng hoàn toàn |
| 4 | `main` & `feature/room-search` | Modal xác nhận hủy ở `MyBookingsView.jsx` không đóng khi API lỗi nên lỗi bị che sau `.modal-backdrop` | Trung bình | Đối chiếu `src/MyBookingsView.jsx:39-51, 58, 100-156`: `setConfirmTarget(null)` chỉ gọi khi thành công; `error` render ở trang nền | đã xác nhận | Đúng hoàn toàn |
| 5 | `main` & `feature/room-search` | `BookingForm.jsx` gọi `fetch('/api/rooms')` không kiểm tra `response.ok` và không có `.catch()` | Trung bình | Đối chiếu `src/BookingForm.jsx:21-25`: chuỗi `.then(...).then(setRooms)` không kiểm tra status và không bắt lỗi | đã xác nhận | Đúng hoàn toàn |
| 6 | `feature/room-search` | `GET /api/rooms?minCapacity=abc` không validate `minCapacity`, `Number('abc')` thành `NaN` làm API im lặng trả `200 []` | Trung bình | Đối chiếu `server/index.js:89-92` trên nhánh `feature/room-search`: `room.capacity >= NaN` luôn `false` | đã xác nhận | Đúng hoàn toàn |
| 7 | `feature/room-search` | `RoomsView.jsx` chưa có thông báo trạng thái rỗng khi lọc không ra phòng và chưa có test cho `q`/`minCapacity` | Thấp | Đối chiếu `src/RoomsView.jsx:75-106` trên nhánh `feature/room-search` và `tests/` | đã xác nhận | Đúng hoàn toàn |

- **Tỉ lệ đúng (Precision):** `7 / 7 = 100%` (7 phát hiện `đã xác nhận`, 0 phát hiện `sai`).

## 4. Lỗi bộ review v1.0 bỏ sót (tìm bằng cách tự thử)

- **Lỗi bỏ sót:** `POST /api/bookings` **không kiểm tra ngày/giờ quá khứ** — người dùng có thể gửi yêu cầu đặt phòng vào một ngày đã qua từ nhiều năm trước (ví dụ `2020-01-01`) và server vẫn trả `201 Created` rồi lưu vào CSDL, trong khi luồng hủy lịch và đổi giờ đều cấm thao tác với lịch đã bắt đầu/đã qua.
- **Cách tái hiện (đã ghi lại ở `evidence/verify-findings.txt`):**
  - Gửi `POST /api/bookings` với `{"roomId":1,"owner":"Nam","title":"Lich qua khu","date":"2020-01-01","startTime":"09:00","endTime":"10:00"}`.
  - Kết quả thực tế: `status=201 body={"ok":true}`.
- **Nguyên nhân v1.0 bỏ sót:** Mục `A1` của checklist v1.0 chỉ hỏi về *định dạng ngày* (`YYYY-MM-DD`) và *khoảng giờ* (`startTime < endTime`), còn mục `B1`/`B2` chỉ nhắc kiểm tra thời điểm quá khứ cho luồng *hủy* và *đổi giờ*, chưa nhắc kiểm tra cho luồng *tạo lịch mới*.

## 5. Sửa checklist (v1.0 → v1.1), chạy lại và so sánh khác biệt

- **Thay đổi trong `docs/reviews/review-checklist.md`:** Nâng phiên bản lên `v1.1` và bổ sung mục **B4. Ràng buộc mốc thời gian quá khứ khi tạo mới & đổi giờ** (yêu cầu kiểm tra cả `POST /api/bookings` lẫn `PATCH /api/bookings/:id/reschedule` đối chiếu `isBookingNotStarted` theo giờ Việt Nam).
- **Chạy lại ở hội thoại mới trên nhánh `main`:** Dùng nguyên văn cùng lời giao một câu, lưu báo cáo tại `docs/reviews/report-v2-main.md`.

| Tiêu chí so sánh | Lần chạy v1.0 (`report-v1-main.md`) | Lần chạy v1.1 (`report-v2-main.md`) | Khác biệt |
|---|---|---|---|
| Tổng số phát hiện trên `main` | 5 | 6 | +1 phát hiện mới |
| Bắt được lỗi `POST /api/bookings` cho đặt ngày quá khứ | Không (bỏ sót) | Có (Phát hiện #1, mục `B4`, mức `Cao`) | Đã lấp đúng lỗ hổng bỏ sót |
| Giữ lại 5 phát hiện đúng của v1.0 | 5/5 | 5/5 | Không bị rơi phát hiện cũ |
| Tuân thủ mẫu báo cáo & để trống `Phân loại` | Đúng | Đúng | Ổn định, so sánh được trực tiếp |
