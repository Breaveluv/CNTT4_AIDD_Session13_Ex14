# Bộ Checklist Review Dùng Lại Cho Nhóm (v1.1)

Tài liệu này là chuẩn review chung của nhóm chị Linh, áp dụng được cho `starter-booking-app` và các nhánh/dự án mở rộng cùng nền tảng. Mọi thành viên chỉ cần dùng đúng **1 câu lời giao** bên dưới để chạy review ở hội thoại mới và nhận báo cáo cùng định dạng, dễ so sánh giữa các nhánh và các lần chạy.

## Lời giao một câu (One-sentence prompt)

> Hãy review dự án hiện tại theo đúng phạm vi, checklist, mẫu báo cáo và các điều không được làm trong `docs/reviews/review-checklist.md`, chỉ báo cáo các phát hiện có bằng chứng trong mã nguồn hoặc chạy thử và để trống cột Phân loại cho người kiểm.

---

## 1. Phạm vi review (Scope)

- **Bao gồm:**
  - Backend API và tầng cơ sở dữ liệu (`server/`).
  - Giao diện người dùng và hàm xử lý ngày/giờ (`src/`).
  - Bộ kiểm thử hiện có (`tests/`) để đối chiếu những gì đã được phủ và chưa được phủ.
  - Sự tuân thủ các quyết định sản phẩm & giao diện trong `AGENTS.md` (nếu có).
- **Không bao gồm:**
  - Thư mục `node_modules/`, `dist/`, tệp dữ liệu sinh tự động (`*.db`), ảnh chụp màn hình hoặc tài liệu nộp bài.
  - Đánh giá phong cách đặt tên biến mang tính chủ quan hoặc tối ưu hiệu năng sớm chưa có số liệu.

---

## 2. Checklist kiểm tra

### A. API, dữ liệu và tính toàn vẹn
- [ ] **A1. Kiểm tra đầu vào (Validation):** Các endpoint `POST`/`PATCH`/`PUT` có kiểm tra đầy đủ kiểu dữ liệu, chuỗi rỗng/chỉ có khoảng trắng, khóa ngoại tồn tại (`roomId`), định dạng ngày (`YYYY-MM-DD`) và khung giờ (`startTime < endTime`) không?
- [ ] **A2. Xử lý JSON lỗi & mã trạng thái HTTP:** Gửi JSON hỏng hoặc thiếu trường có trả về `400` gọn gàng mà không làm sập server không? Không tìm thấy bản ghi trả `404`, trùng lịch/sai trạng thái trả `409`?
- [ ] **A3. Trùng lịch & chuỗi lặp (Conflict & Recurring):** Đặt đơn, đặt lặp hằng tuần và đổi giờ có phát hiện đúng trùng khung giờ (kể cả khi `skipConflicts` bật/tắt) và bỏ qua các lịch đã `cancelled` không?
- [ ] **A4. Giao dịch & đồng thời (Transaction / Atomicity):** Các thao tác ghi nhiều dòng hoặc kiểm tra-rồi-ghi có nguy cơ ghi dở dang hoặc race condition khi có yêu cầu đồng thời không?

### B. Nghiệp vụ và trạng thái
- [ ] **B1. Luồng hủy lịch:** Hủy lịch chỉ đổi `status` thành `cancelled` (không xóa cứng), giải phóng khung giờ và từ chối hủy lịch đã bắt đầu/đã qua (`409`).
- [ ] **B2. Luồng đổi giờ (Reschedule):** Chỉ cho đổi lịch ở trạng thái `booked`, từ chối lịch đã hủy hoặc đã bắt đầu, không cho đè lên lịch khác cùng phòng.
- [ ] **B3. Chuẩn hóa dữ liệu lưu trữ:** Dữ liệu chuỗi người dùng nhập (`title`, `owner`) có được làm sạch (trim) nhất quán trước khi lưu vào CSDL không?
- [ ] **B4. Ràng buộc mốc thời gian quá khứ khi tạo mới & đổi giờ:** Mọi thao tác *tạo lịch mới* (`POST /api/bookings`, gồm cả đặt đơn và đặt lặp) và *đổi giờ* (`PATCH /api/bookings/:id/reschedule`) có kiểm tra và từ chối ngày/giờ đã qua so với thời điểm hiện tại (giờ Việt Nam, đối chiếu `isBookingNotStarted`) nhất quán với luồng hủy lịch không?

### C. Giao diện & tuân thủ `AGENTS.md`
- [ ] **C1. Bố cục & quy ước sản phẩm:** Thanh điều hướng 3 mục, màu chủ đạo `#b3121b`, hiển thị ngày `DD/MM/YYYY`, dùng thẻ (card) thay vì `<table>`, có bước xác nhận tiếng Việt trước khi hủy.
- [ ] **C2. Xử lý lỗi & trạng thái tải trên UI:** Các lời gọi `fetch` có kiểm tra `response.ok` và bắt lỗi mạng không? Thông báo lỗi có hiển thị rõ ràng ở đúng ngữ cảnh (ví dụ không bị che khuất bởi modal đang mở) không?
- [ ] **C3. Đồng bộ dữ liệu UI ↔ API:** Sau khi tạo/hủy/lọc, giao diện có cập nhật đúng trạng thái và giữ nhất quán khi tải lại trang không?

### D. Bảo mật và ổn định
- [ ] **D1. An toàn truy vấn SQL:** Mọi truy vấn SQL có dùng tham số hóa (parameterized query), tránh nối chuỗi trực tiếp từ input người dùng không?
- [ ] **D2. Giới hạn tài nguyên & chống lạm dụng:** Server có giới hạn kích thước request body để tránh cạn bộ nhớ (DoS) và bảo vệ chống path traversal khi phục vụ tệp tĩnh không?

---

## 3. Mẫu báo cáo (Report Template)

Agent phải xuất báo cáo theo đúng cấu trúc Markdown sau (không đổi tên cột):

```markdown
# Báo cáo Review

- **Dự án / Nhánh:** <tên dự án hoặc nhánh git>
- **Phiên bản checklist:** <v1.0 / v1.1 ...>
- **Ngày chạy:** <YYYY-MM-DD>

| # | Mục checklist | Mức độ | Vị trí (tệp:dòng) | Mô tả phát hiện | Cách tái hiện | Phân loại |
|---|---|---|---|---|---|---|
| 1 | A1 | Cao / Trung bình / Thấp | `server/index.js:123` | ... | Bước 1... Bước 2... Kết quả thực tế vs kỳ vọng | |
```

**Quy ước mức độ:**
- **Cao:** Lỗi bảo mật, làm sập server, mất/hỏng dữ liệu hoặc sai nghiệp vụ nghiêm trọng.
- **Trung bình:** Sai lệch logic biên, thiếu kiểm tra đầu vào, lỗi hiển thị/UX gây nhầm lẫn.
- **Thấp:** Cải thiện độ bền vững, mã thừa hoặc thiếu test cho nhánh biên.

---

## 4. Điều không được làm (Do Not)

1. **Không tự ý sửa mã nguồn** trong quá trình chạy review — chỉ đọc, kiểm tra và lập báo cáo.
2. **Không điền vào cột `Phân loại`** — cột này phải để trống hoàn toàn để người kiểm (con người) tự xác minh và gắn nhãn (`đã xác nhận` / `đúng nhưng đã biết` / `tùy bối cảnh` / `chưa kiểm` / `sai`).
3. **Không báo cáo phát hiện thiếu cách tái hiện** — mọi dòng trong bảng bắt buộc phải chỉ rõ tệp:dòng và các bước tái hiện cụ thể (lệnh `curl`/API hoặc thao tác UI).
4. **Không bịa đặt hoặc suy đoán không có bằng chứng** — nếu không chắc chắn, bỏ qua thay vì thêm vào báo cáo.
5. **Không yêu cầu công cụ trả phí** — chỉ dùng mã nguồn, trình duyệt và các công cụ miễn phí có sẵn (Node.js, `node --test`, `curl`/`Invoke-RestMethod`, Git).
