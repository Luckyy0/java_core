```yaml
Difficulty: Medium
Prerequisites:
  - Cơ bản về Địa lý (Múi giờ)
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: High (Câu hỏi kinh điển về xử lý Global System)
Production Importance: Extreme (Rất dễ dính bug hiển thị sai giờ trên Server)
Java Version:
  - Khái niệm áp dụng cho mọi bản Java
```

# 371 - Lưới Nhện Toàn Cầu (TimeZone & ZoneId) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Hệ thống của bạn có Server đặt tại Mỹ (AWS us-east-1). Người dùng tạo một bài viết lúc 10h sáng ở Việt Nam. Khách hàng ở Nhật Bản mở app lên xem bài viết.
Hệ thống phải hiển thị bài viết được đăng lúc mấy giờ? Nếu bạn không nắm vững khái niệm TimeZone (Múi giờ), ứng dụng của bạn sẽ lập tức trở thành một mớ hỗn độn lệch giờ.

Kết thúc bài học, bạn sẽ phân biệt được 2 định dạng Múi giờ kinh điển: Múi giờ Offset (Vd: `GMT+7`) và Múi giờ Vùng (Vd: `Asia/Ho_Chi_Minh`). Kèm theo đó là quy tắc "Lưu DB dùng cái gì, In ra UI dùng cái gì".

---

## 2. GMT+7 vs Asia/Ho_Chi_Minh (Offset vs Region)

Nhiều lập trình viên nghĩ rằng `GMT+7` và `Asia/Ho_Chi_Minh` là một. **Đó là SAI LẦM chết người.**

**1. Múi giờ theo Độ lệch (Offset-based): `GMT+7`, `UTC-5`**
- Đây là loại múi giờ TĨNH. Nó đơn thuần chỉ là một công thức toán học: Lấy giờ chuẩn Greenwich (0) cộng thêm 7 tiếng.
- Nó KHÔNG hiểu khái niệm **Mùa Hè / Mùa Đông (Daylight Saving Time - DST)**.
- *Ví dụ:* Nước Mỹ có giờ Mùa Đông là `UTC-5`. Nhưng đến mùa Hè, họ đổi đồng hồ sang `UTC-4`. Nếu bạn lưu múi giờ khách Mỹ là `UTC-5` cứng ngắc, đến Mùa Hè, ứng dụng của bạn sẽ báo sai lệch 1 tiếng.

**2. Múi giờ theo Vùng Địa lý (Region-based): `Asia/Ho_Chi_Minh`, `America/New_York`**
- Đây là loại múi giờ THÔNG MINH. Nó được cung cấp bởi bộ Cơ sở dữ liệu Múi giờ toàn cầu (IANA Time Zone Database - TZDB).
- Nếu bạn thiết lập `America/New_York`. JVM sẽ TỰ ĐỘNG biết rằng: "À, hôm nay là mùa Hè, ta phải cộng 4. Ngày mai sang mùa Đông, ta tự động trừ 5". Thậm chí nó còn chứa cả lịch sử (Ví dụ: Năm 1975 Việt Nam dùng múi giờ khác năm 2026).
- **Rule of Thumb:** Luôn luôn sử dụng Múi giờ Vùng (`Asia/Ho_Chi_Minh`) trong mã nguồn, tuyệt đối không hardcode `GMT+7`.

---

## 3. Quản Lý Múi Giờ Trong Code Java (Cũ vs Mới)

**API Cổ Đại (Java 7 trở xuống): `java.util.TimeZone`**
```java
TimeZone vnZone = TimeZone.getTimeZone("Asia/Ho_Chi_Minh");
```
Class này tuy lưu Múi giờ nhưng lại kế thừa sự lằng nhằng của Calendar.

**API Hiện Đại (Java 8+): `java.time.ZoneId` và `ZoneOffset`**
Java 8 chia khái niệm Múi giờ thành 2 class riêng biệt cho rõ ràng:
- `ZoneId`: Dành cho Múi giờ Vùng (Có khả năng đổi theo mùa).
- `ZoneOffset`: Kế thừa từ ZoneId, nhưng Đóng Băng tĩnh (Chỉ lưu +7, -5).

```java
// Khuyên dùng: Thông minh, có DST
ZoneId tokyoZone = ZoneId.of("Asia/Tokyo"); 

// Dành cho hệ thống cùi bắp chỉ nhận số cố định
ZoneOffset offset = ZoneOffset.of("+07:00"); 
```

---

## 4. Nguy Cơ Tềm Ẩn: Múi Giờ Mặc Định (Default TimeZone)

Mỗi JVM khi khởi động sẽ tự động hỏi Hệ điều hành (Windows, Linux, Docker Container): *"Anh ơi, máy này đang đặt múi giờ nào?"*.
Hàm `TimeZone.getDefault()` hay `ZoneId.systemDefault()` sẽ trả về kết quả đó.

**Thảm họa xảy ra khi:**
Bạn code trên Laptop (Múi giờ Việt Nam), bạn in ra 10h sáng. 
Bạn Deploy ứng dụng lên Docker chạy trên AWS (Bên Mỹ). Hệ điều hành mặc định của Docker là `UTC` (GMT+0). Đột nhiên ứng dụng in ra 3h sáng. Toàn bộ logic báo cáo doanh thu bị lệch mất 7 tiếng!

**Cách khắc phục:**
1. **Ép JVM trên Server:** Luôn truyền cờ `-Duser.timezone=UTC` (Hoặc múi giờ mong muốn) khi chạy file Jar.
2. **Best Practice Lưu Database:** BẤT KỂ người dùng ở đâu, BẤT KỂ Server đặt ở đâu. **Trong Database luôn luôn lưu dữ liệu dưới dạng UTC (GMT+0) hoặc Milliseconds**. Chỉ khi nào hiển thị ra giao diện cho người dùng Việt Nam xem, mới cộng 7 tiếng. Hiển thị cho người Nhật xem, mới cộng 9 tiếng. (UTC là chân lý tuyệt đối).

---

## 5. Interview Questions

**1. [Thiết Kế Hệ Thống] Tôi có một hệ thống Chat đa quốc gia. Lập trình viên thiết kế Database lưu cột `created_at` bằng kiểu DATETIME và sử dụng múi giờ mặc định của Server (GMT+7). Khách hàng Mỹ gửi tin nhắn vào lúc 8h tối (Giờ Mỹ), thì hiển thị ra màn hình bị sai bét. Bạn hãy nêu giải pháp giải quyết triệt để vấn đề này.**
- **Giải thích**: 
Kiểu `DATETIME` trong Database (MySQL/SQL Server) thường MÙ Múi Giờ (Nó chỉ lưu dãy số 2026-10-01 10:00:00, không có chữ GMT+7 dính kèm).
**Giải pháp chuẩn mực:**
- **Bước 1 (Lưu trữ):** Chuyển kiểu cột trong DB sang `TIMESTAMP` hoặc `DATETIME UTC`. Mọi thời gian đẩy từ Java xuống DB bắt buộc phải Quy đổi về UTC (Giờ Greenwich). Khách Mỹ nhắn lúc 8h tối (GMT-5) -> Quy ra UTC là 1h sáng ngày hôm sau -> Lưu vào DB số 1h sáng.
- **Bước 2 (Giao tiếp):** API Backend viết bằng Java trả JSON về cho Frontend (React/Angular) LUÔN LUÔN ở định dạng ISO-8601 đuôi chữ Z (Ví dụ: `2026-10-02T01:00:00Z`). Chữ Z biểu thị là UTC.
- **Bước 3 (Hiển thị):** Code JavaScript trên Trình duyệt của Frontend sẽ tự động đọc cái chuỗi chữ Z đó, lấy Múi giờ của Laptop Khách hàng, tính toán và hiển thị đúng 8h tối. Backend KHÔNG BAO GIỜ lo việc chuyển múi giờ hiển thị.

---

## 6. References & Cross References
- **See Also**: [369-Date.md](369-Date.md), [376-ZonedDateTime.md](376-ZonedDateTime.md).
- **Concept**: TimeZone, ZoneId, Offset, UTC, Daylight Saving Time (DST).
