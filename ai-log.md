# Nhật ký giao việc — Bài 12: Yêu cầu mâu thuẫn và phạm vi bản đầu

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đề bài / Yêu cầu [Phân tích] Yêu cầu mâu thuẫn và phạm vi bản đầu ... Lập bảng mâu thuẫn và câu cần hỏi lại... Để agent hỏi từng câu, so câu hỏi của agent với bảng của bạn: bên nào sót gì. Đưa ra hai phương án phạm vi (gọn và đầy đủ), ước lượng bằng số task và số file đụng tới. Chọn một, viết docs/specs/waiting-list.md và docs/plans/waiting-list.md. Không viết code.` | Agent đọc `ex12/docs/messages.md` và mã nguồn `starter-booking-app`, lập bảng mâu thuẫn 5 ý, đặt 9 câu hỏi cần chị Linh chốt, đề xuất 2 phương án phạm vi (5 task / 5 file và 8 task / 7 file) và dừng lại chờ chốt. | Đối chiếu đủ 4 tin nhắn trong `ex12/docs/messages.md` (Chị Linh, Hà, Nam, Lễ tân), kiểm tra bảng ước lượng khớp cấu trúc file thực tế của `starter-booking-app`. |
| 2 | `bạn tự làm cho tôi, không cần hỏi ý tôi, làm bài này trước` | Agent đóng vai chốt các câu hỏi theo nguyên tắc bản đầu gọn của chị Linh và viết xong `ex12/docs/specs/waiting-list.md` cùng `ex12/docs/plans/waiting-list.md`, không viết code. | Mở đọc lại hai file `docs/specs/waiting-list.md` và `docs/plans/waiting-list.md`, kiểm tra mục Làm / Không làm và các tiêu chí nghiệm thu gắn với dữ liệu seed trong `server/db.js`. |
| 3 | `check xem bài này đã hoàn thnahf chưua, nếu nộ thì cần nộ những cái nào lên git` -> `làm đầy đủ các phần còn thiếu` | Agent đối chiếu với yêu cầu nộp bài, phát hiện còn thiếu file lưu bảng phân tích + so sánh câu hỏi (`docs/analysis.md`), `ai-log.md` theo mẫu và thư mục `evidence/`, rồi bổ sung đầy đủ tài liệu còn thiếu. | Rà soát danh sách file trong `ex12/` so với checklist mục 4 & mục 5 của đề bài; xác nhận không có dòng code nào bị sửa. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Tự đặt hay chỉ báo khi có người hủy (Hà vs Nam) | Chỉ báo trạng thái **Phòng đã trống** trên web kèm nút **"Đặt ngay"** (theo Nam) | Tránh giữ phòng ảo khi người chờ không còn nhu cầu, giữ luồng đơn giản cho bản đầu. |
| Khách VIP chen lên đầu hàng (Lễ tân vs Chị Linh) | Xếp hàng thuần FIFO theo thời gian đăng ký; **Không làm** VIP | Chị Linh yêu cầu ai đăng ký trước được trước và dữ liệu hiện tại không có bảng người dùng hay cờ VIP. |
| Gửi email nhắc trước giờ họp 15 phút (Lễ tân) | Loại khỏi phạm vi bản đầu (**Không làm**) | Đây là tính năng nhắc lịch trá hình, không thuộc bài toán xếp hàng chờ và vi phạm quy tắc không gửi email/tin nhắn thật. |
| Báo khi chỉ trống một nửa giờ (Hà) | Không báo nửa giờ; chỉ báo khi **toàn bộ khung giờ chờ** trống hoàn toàn | Khớp câu trước của Hà (*"Chờ theo đúng khung giờ đó thôi"*) và yêu cầu làm gọn của chị Linh. |
| Giới hạn "mỗi người chờ tối đa vài chỗ" (Chị Linh) | Chốt tối đa **3 lượt chờ đang hoạt động / người** | Cần con số cụ thể để kiểm tra trên API/DB; lượt đã hủy hoặc đã đặt xong không tính vào hạn mức. |
| Phạm vi bản đầu (Gọn vs Đầy đủ) | Chọn **Phương án 1 — Bản Gọn** (5 task, 5 file) | Đủ giải quyết nhu cầu cốt lõi trong một buổi, không phát sinh giữ chỗ độc quyền theo đồng hồ đếm ngược hay banner toàn cục. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch / thiếu gì:**
  1. Ở lượt 2, agent chỉ tạo `docs/specs/waiting-list.md` và `docs/plans/waiting-list.md`, chưa lưu bảng mâu thuẫn, phần đối chiếu sót câu hỏi và 2 phương án phạm vi thành file trong `ex12/docs/`, đồng thời chưa tạo `ai-log.md` theo mẫu và thư mục `evidence/`.
  2. Do người dùng giao tự quyết hết, agent tự chốt một số chi tiết biên (con số giới hạn `3 lượt chờ`, báo trống ngay ở màn **Lịch của tôi** thay vì banner, và kích hoạt báo trống cả khi **Đổi giờ** làm trống khung giờ cũ).
- **Phát hiện bằng cách nào:** Kiểm tra lại thư mục `ex12/` so với đầy đủ mục 4 và mục 5 của đề bài (hồ sơ nộp gồm sản phẩm, `ai-log.md` theo `templates/ai-log.md`, và `evidence/`).
- **Đã xử lý và kiểm lại ra sao:** Bổ sung `ex12/docs/analysis.md` (ghi đầy đủ bảng mâu thuẫn, câu hỏi, đối chiếu điểm sót và 2 phương án phạm vi), `ex12/ai-log.md` theo đúng mẫu, và tạo sẵn `ex12/evidence/` (kèm hướng dẫn ảnh cần chụp). Kiểm tra lại toàn bộ `ex12/` xác nhận không có code nào được viết.

