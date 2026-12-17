# Phân tích yêu cầu mâu thuẫn & Chọn phạm vi bản đầu — Xếp hàng chờ (`waiting-list`)

Tài liệu phân tích dựa trên đầu vào [messages.md](./messages.md) và hiện trạng dự án `starter-booking-app`. Chị Linh là người quyết cuối; bản đầu phải làm được trong một buổi, dùng dữ liệu hiện có, không gửi email hay tin nhắn thật.

---

## 1. Bảng mâu thuẫn và đề xuất trình chị Linh

| Ý | Ai nói | Trái với ý nào | Phương án | Bạn đề xuất |
|---|---|---|---|---|
| Có người hủy thì web **tự đặt luôn** cho người đầu hàng, khỏi phải vào bấm | Hà | **Nam:** Đừng tự đặt (nhiều khi hết cần rồi, phòng lại bị giữ), **chỉ báo** cho họ thôi để họ tự đặt | **A.** Tự đặt luôn cho người đầu hàng<br>**B.** Chỉ báo trên web, người dùng tự bấm đặt | **Chọn B (theo Nam):** Không tự đặt ngầm; chỉ báo trạng thái phòng đã trống trên web kèm nút **"Đặt ngay"** để người chờ tự xác nhận đặt. |
| Khách **VIP được chen lên đầu** | Lễ tân | **Chị Linh:** "Ai đăng ký trước được trước. Làm gọn thôi." + Dữ liệu hiện có (`rooms`, `bookings`) không có bảng người dùng hay cờ VIP | **A.** Xếp hàng thuần FIFO theo thứ tự đăng ký<br>**B.** Thêm phân loại/cờ VIP để chen hàng | **Chọn A (theo chị Linh):** Xếp theo thứ tự đăng ký trước–sau (FIFO). Đưa VIP vào mục **Không làm**. |
| Thêm **gửi email nhắc trước giờ họp 15 phút** | Lễ tân | **Bối cảnh bài toán** (đây là tính năng nhắc lịch trá hình, không thuộc xếp hàng chờ) & **Quy tắc nghiệp vụ** (làm trong một buổi, không gửi email/tin nhắn thật) | **A.** Bỏ hẳn khỏi phạm vi bản đầu<br>**B.** Làm nhắc lịch giả lập trên web | **Chọn A:** Loại khỏi bản đầu, ghi rõ vào mục **Không làm**. |
| Nếu chỉ **trống một nửa giờ** thì cũng nên báo | Hà | **Hà (câu trước):** "Chờ theo đúng khung giờ đó thôi" + **Chị Linh:** "Làm gọn thôi" | **A.** Chỉ báo khi toàn bộ khung giờ chờ trống hoàn toàn<br>**B.** Báo cả khi chỉ trống một phần giờ | **Chọn A:** Chỉ chuyển sang **Phòng đã trống** khi toàn bộ `[startTime, endTime]` đã đăng ký không còn lịch nào trùng. |
| Mỗi người chờ **tối đa vài chỗ**, không là loạn | Chị Linh | Mơ hồ, chưa chốt con số cụ thể và cách đếm (chỉ tính lượt đang chờ hay tính cả lượt đã hủy/đã đặt) | **A.** Chốt số cụ thể (3 lượt chờ đang hoạt động/người)<br>**B.** Không giới hạn ở bản đầu | **Chọn A:** Chốt **tối đa 3 lượt chờ đang hoạt động** cho mỗi người (không tính lượt đã hủy hoặc đã đặt xong). |

---

## 2. Bộ câu hỏi cần hỏi lại & So sánh điểm dễ sót

### A. 9 câu hỏi chốt nghiệp vụ (dự kiến hỏi chị Linh)
1. **Tự đặt hay chỉ báo?** Chốt theo Nam (chỉ báo trên web để người dùng tự bấm đặt) hay theo Hà (tự đặt luôn)?
2. **Có làm ưu tiên VIP không?** Chốt theo nguyên tắc ai đăng ký trước được trước (FIFO) và loại VIP khỏi bản đầu đúng không?
3. **Email nhắc trước 15 phút:** Có đồng ý loại hoàn toàn khỏi bản đầu (đưa vào mục *Không làm*) không?
4. **Trống một nửa giờ:** Chỉ báo khi trống trọn vẹn khung giờ đã đăng ký chờ, không báo khi trống một phần đúng không?
5. **Giới hạn "vài chỗ":** Con số chính xác là bao nhiêu (đề xuất: **3 lượt chờ đang hoạt động/người**)? Lượt đã hủy hoặc đã đặt thành công không tính vào hạn mức đúng không?
6. **Kênh "báo" trong app (khi không gửi email/tin nhắn thật):** Hiển thị thẻ và nhãn **"Phòng đã trống"** kèm nút **"Đặt ngay"** ngay tại màn **Lịch của tôi** có đủ cho bản đầu không?
7. **Quy tắc chuyển lượt khi người đầu hàng chưa đặt:** Bản đầu mở nút **"Đặt ngay"** ngay khi khung giờ trống (kèm hiển thị vị trí `#1, #2`), hay phải khóa riêng cho người `#1` kèm bộ đếm thời gian / nút "Bỏ qua"?
8. **Hành động nào giải phóng chỗ cho hàng chờ:** Ngoài **Hủy lịch** (`cancel`), khi chủ lịch **Đổi giờ** (`reschedule`) làm trống khung giờ cũ thì có báo trống cho người đang chờ không?
9. **Chặn đăng ký chờ trùng & chờ khi phòng đang trống:** Chỉ cho đăng ký chờ khi đặt bị trùng (`409`) và chặn một người đăng ký chờ 2 lần cho cùng phòng + ngày + khung giờ đúng không?

### B. So sánh câu hỏi của Agent với Bảng mâu thuẫn: bên nào sót gì?
- **Phần bảng mâu thuẫn dễ sót nếu chỉ bám 5 dòng trong `messages.md`:**
  1. **Nơi hiển thị thông báo khi không gửi email/tin nhắn thật (Câu 6):** Tin nhắn nói *"chỉ báo cho họ thôi"* nhưng chưa chốt báo ở màn hình nào trên web (`Lịch của tôi` hay banner toàn app).
  2. **Tác động của hành động Đổi giờ (`reschedule`) (Câu 8):** Tin nhắn chỉ nhắc *"có người hủy"*, dễ sót trường hợp chủ lịch đổi sang giờ khác cũng làm trống khung giờ cũ.
  3. **Điều kiện chặn đăng ký chờ trùng lặp hoặc chờ lúc phòng còn trống (Câu 9):** Không có trong tin nhắn nhưng cần thiết để tránh tạo rác dữ liệu và vượt hạn mức 3 chỗ giả.
- **Phần Agent dễ tự đoán sai nếu không được người dùng/chị Linh chốt trước:**
  1. **Con số cụ thể của "vài chỗ" (Câu 5):** Chị Linh chỉ nói *"vài chỗ"*, nên agent phải tự đề xuất một con số cụ thể (ở đây chốt là `3`) nếu không được hỏi lại.
  2. **Cơ chế khóa lượt `#1` (Câu 7):** Nếu không chốt bản gọn hay bản đầy đủ, agent dễ tự làm thêm bộ đếm hết hạn (timeout) hoặc cơ chế nhường lượt phức tạp vượt quá phạm vi một buổi.

---

## 3. Hai phương án phạm vi bản đầu

### Phương án 1 — Bản Gọn *(Được chọn)*
- **Làm:**
  - Thêm bảng `waitlist` vào SQLite (`server/db.js`).
  - Ở màn **Đặt phòng** (`src/BookingForm.jsx`), khi đặt phòng bị báo trùng (`409`), cho phép bấm **"Đăng ký chờ"** đúng phòng, ngày, khung giờ, nội dung.
  - Xếp FIFO theo thời gian đăng ký, giới hạn tối đa **3 lượt chờ đang hoạt động/người**, chặn đăng ký trùng cùng phòng + ngày + khung giờ.
  - Ở màn **Lịch của tôi** (`src/MyBookings.jsx`), hiển thị danh sách chờ bằng thẻ; chỉ chuyển trạng thái sang **"Phòng đã trống"** khi **toàn bộ khung giờ chờ** không còn lịch chưa hủy nào trùng (do hủy lịch hoặc đổi giờ), kèm nút **"Đặt ngay"** và **"Hủy chờ"**.
- **Không làm:** Tự động đặt hộ, khách VIP chen hàng, gửi email/tin nhắn thật, nhắc lịch trước 15 phút, báo trống một nửa giờ, giữ chỗ độc quyền có đồng hồ đếm ngược / chuyển lượt tự động.
- **Ước lượng:** **5 task**, **5 file** đụng tới (`server/db.js`, `server/index.js`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css`).

### Phương án 2 — Bản Đầy Đủ hơn
- **Làm:** Bao gồm toàn bộ Phương án 1, cộng thêm:
  - Cơ chế cấp quyền đặt tuần tự cho đúng người `#1` kèm nút **"Bỏ qua"** để đẩy lượt sang người `#2` (khóa tạm trong lúc `#1` chưa phản hồi).
  - Hiển thị số người đang chờ ngay trên form đặt phòng (`src/BookingForm.jsx`).
  - Banner nhắc ở đầu mọi màn hình (`src/main.jsx`) khi người dùng có lượt chờ đến tay.
- **Không làm:** Vẫn không gửi email/tin nhắn thật, không làm nhắc họp 15 phút, không làm VIP chen hàng, không báo trống nửa giờ, không chạy cron tự hết hạn.
- **Ước lượng:** **8 task**, **7 file** đụng tới (`server/db.js`, `server/index.js`, `src/main.jsx`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/Waitlist.jsx` mới, `src/styles.css`).

---

## 4. Kết quả lựa chọn
- **Chọn:** **Phương án 1 — Bản Gọn** để đảm bảo hoàn thành trong một buổi, bám sát yêu cầu *"Làm gọn thôi"* của chị Linh và không phát sinh tính năng trá hình.
- **Tài liệu đầu ra (chưa viết code):**
  - Spec: [docs/specs/waiting-list.md](./specs/waiting-list.md)
  - Plan: [docs/plans/waiting-list.md](./plans/waiting-list.md)

