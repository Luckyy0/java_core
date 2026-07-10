```yaml
Difficulty: Easy
Prerequisites:
  - Cơ bản về OOP
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Medium (Hỏi vì sao Java 8 lại phải đẻ ra thư viện thời gian mới)
Production Importance: High (Giúp bạn không bị "lú" khi đọc code dự án cũ)
Java Version:
  - Lịch sử từ Java 1.0 đến Java 8
```

# 368 - Lịch Sử Đau Thương Của Thời Gian (Date & Time History) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Xử lý Thời gian (Ngày, tháng, năm, múi giờ, năm nhuận, giây nhuận) là một trong những bài toán khó nhằn nhất trong Khoa học máy tính. Mọi quốc gia, mọi tôn giáo lại có một hệ quy chiếu lịch khác nhau.

Trong suốt 20 năm đầu tiên (Từ 1995 đến 2014), Java đã mang tiếng xấu là ngôn ngữ có thư viện xử lý thời gian **TỆ NHẤT THẾ GIỚI**. Nó tệ đến mức cộng đồng Lập trình viên phải phẫn nộ và tự viết ra một thư viện bên thứ 3 (Joda-Time) để dùng thay thế. Mãi đến Java 8, Oracle mới chịu "đập đi xây lại" hoàn toàn.

Kết thúc bài học, bạn sẽ hiểu được hành trình tiến hóa đẫm nước mắt này, và lý do vì sao ngày nay bạn tuyệt đối KHÔNG ĐƯỢC DÙNG `java.util.Date` nữa.

---

## 2. Kỷ Nguyên Đen Tối: `java.util.Date` (Java 1.0)

Khi Java 1.0 ra mắt năm 1995, họ giới thiệu class `java.util.Date`. Nó là một thảm họa thiết kế API.
- **Tên lừa tình:** Đặt tên là `Date` (Ngày), nhưng thực chất nó không đại diện cho 1 Ngày (như 01/01/2026), mà nó đại diện cho một **Khoảnh khắc (Instant)** tính bằng Mili-giây tính từ Kỷ nguyên Unix (01/01/1970 00:00:00 GMT).
- **Index thảm họa:** 
  - Đếm tháng bắt đầu từ `0` (Tháng 1 là số `0`, Tháng 12 là số `11`).
  - Đếm ngày trong tháng bắt đầu từ `1`.
  - Đếm năm bắt đầu từ `1900` (Năm 2026 trừ đi 1900 = 126. Nếu bạn gọi hàm `getYear()` năm 2026, nó sẽ trả về số `126`!).
- **Mutable (Có thể thay đổi):** Bạn có thể vô tình làm hỏng dữ liệu nếu truyền Object Date vào 1 hàm khác, và hàm đó gọi `date.setYear(2000)`. Rất nguy hiểm trong môi trường Đa luồng.

---

## 3. Bản Vá Lỗi Chắp Vá: `java.util.Calendar` (Java 1.1)

Nhận ra sự ngu ngốc của `Date`, ngay ở bản cập nhật Java 1.1 (1997), Sun Microsystems đã gạch bỏ (Deprecated) gần hết các hàm của `Date` và đẻ ra `java.util.Calendar`.

Tuy nhiên, `Calendar` lại là một cú trượt dài khác:
- **Quá cồng kềnh:** Để cộng thêm 1 ngày, bạn phải viết 1 đống code lằng nhằng: `calendar.add(Calendar.DAY_OF_MONTH, 1);`.
- **Vẫn bị dính lời nguyền Index:** Tháng vẫn bắt đầu từ `0`. Lập trình viên liên tục tạo ra Bug sập Server vì nhập số `12` để khởi tạo Tháng 12 (Nhưng thực ra `12` lại bị cuộn sang Tháng 1 năm sau).
- **Vẫn Mutable:** Bệnh cũ không đổi. Không an toàn cho Thread.
- **Formatter tệ hại:** Class dùng để Format chuỗi là `SimpleDateFormat` cũng CỰC KỲ KHÔNG AN TOÀN TRONG ĐA LUỒNG (Thread-unsafe). 

---

## 4. Ánh Sáng Nơi Cuối Đường Hầm: Joda-Time & Java 8

Vì quá uất ức, Stephen Colebourne đã tạo ra thư viện **Joda-Time**. Nó thiết kế chuẩn chỉ: Mọi thứ đều Bất biến (Immutable), tháng bắt đầu từ 1, có định dạng rõ ràng giữa Ngày (LocalDate), Giờ (LocalTime), Khoảnh khắc (Instant).
Joda-Time trở thành tiêu chuẩn vàng không chính thức của giới Java suốt 10 năm.

Đến Java 8 (Năm 2014), Oracle thừa nhận thất bại. Họ mời chính tác giả Stephen Colebourne của Joda-Time vào thiết kế tiêu chuẩn **JSR-310 (Date and Time API)** mới toanh.
Gói `java.time.*` ra đời. Kể từ đây, mọi đau khổ chấm dứt.

---

## 5. Interview Questions

**1. [Lịch sử / Clean Code] Tại sao người ta lại nói `java.util.Date` vi phạm nghiêm trọng nguyên tắc "Bất biến" (Immutability)? Hậu quả của nó trong môi trường Đa luồng (Multi-threading) là gì?**
- **Giải thích**: 
Bất biến nghĩa là khi khởi tạo xong, dữ liệu không bao giờ thay đổi. 
`java.util.Date` chứa hàng loạt hàm Setter như `setYear()`, `setMonth()`.
Trong ứng dụng Web, giả sử bạn có một biến `public static final Date START_DATE = new Date(126, 0, 1);` (01/01/2026) lưu cấu hình ngày bắt đầu khuyến mãi.
Vì biến này là `static`, nhiều Thread sẽ cùng đọc nó. Nếu một Thread xui xẻo gọi nhầm `START_DATE.setYear(127);`, toàn bộ các Thread khác trên hệ thống sẽ NGAY LẬP TỨC bị sai lệch năm thành 2027. Điều này cực kỳ nguy hiểm.
Java 8 khắc phục bằng cách thiết kế toàn bộ `java.time.LocalDate`, `LocalTime` là Immutable. Bất kỳ phép cộng trừ ngày tháng nào cũng không sửa đổi Object cũ, mà Trả về một Object mới tinh.

---

## 6. References & Cross References
- **See Also**: [369-Date.md](369-Date.md), [372-java.time-Overview.md](372-java.time-Overview.md).
- **Concept**: Date & Time History, Immutability, Joda-Time, JSR-310.
