```yaml
Difficulty: Hard
Prerequisites:
  - 371-TimeZone
  - 375-LocalDateTime
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: High (Xử lý đa quốc gia)
Production Importance: Extreme (Dùng cho ứng dụng Global)
Java Version:
  - Java 8+
```

# 376 - Công Dân Toàn Cầu (ZonedDateTime) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sự nguy hiểm của `LocalDateTime` là nó MÙ Múi giờ. Nếu bạn tổ chức một cuộc họp Online Toàn Cầu qua Zoom, bạn không thể gửi thư mời ghi là `LocalDateTime.of(2026, 10, 1, 9, 0)`. Khách ở Việt Nam sẽ vào Zoom lúc 9h sáng, khách ở Mỹ sẽ vào Zoom lúc 9h tối (Lệch nhau 12 tiếng).

Để chốt một khoảnh khắc TUYỆT ĐỐI trên toàn cầu, bạn phải đính kèm Múi Giờ vào lịch hẹn. Đó là sự ra đời của **`ZonedDateTime`**.
Công thức: **ZonedDateTime = LocalDateTime + ZoneId**

Kết thúc bài học, bạn sẽ biết cách khởi tạo, chuyển đổi múi giờ, và sự kỳ diệu của ZonedDateTime khi tự động xử lý Mùa Hè / Mùa Đông (Daylight Saving Time).

---

## 2. Khởi Tạo Và Chuyển Đổi Múi Giờ

Mục đích lớn nhất của ZonedDateTime là để Trả lời câu hỏi: *"Lúc 9h sáng ở Mỹ, thì ở Việt Nam là mấy giờ?"*.

```java
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class ZonedDateTimeExample {
    public static void main(String[] args) {
        // 1. Tạo một LocalDateTime (Lịch hẹn 9h sáng)
        LocalDateTime meetingTime = LocalDateTime.of(2026, 10, 1, 9, 0);

        // 2. Gắn Múi giờ Mỹ (New York) vào lịch hẹn đó
        ZoneId nyZone = ZoneId.of("America/New_York");
        ZonedDateTime nyMeeting = ZonedDateTime.of(meetingTime, nyZone);
        System.out.println("Giờ Mỹ: " + nyMeeting); 
        // Output: 2026-10-01T09:00-04:00[America/New_York]

        // 3. Quy đổi (Convert) sang giờ Việt Nam
        ZoneId vnZone = ZoneId.of("Asia/Ho_Chi_Minh");
        ZonedDateTime vnMeeting = nyMeeting.withZoneSameInstant(vnZone);
        
        System.out.println("Giờ Việt Nam: " + vnMeeting);
        // Output: 2026-10-01T20:00+07:00[Asia/Ho_Chi_Minh]
        // (Tự động cộng thêm 11 tiếng chênh lệch)
    }
}
```
**Cực kỳ chú ý:** Dùng hàm `withZoneSameInstant()`. Nếu bạn dùng nhầm hàm `withZoneSameLocal()`, thời gian sẽ không được quy đổi, nó chỉ đổi cái tên Múi giờ (9h Mỹ sẽ biến thành 9h Việt Nam - Hoàn toàn sai logic).

---

## 3. Ma Thuật Mùa Hè (Daylight Saving Time - DST)

Ở Mỹ và Châu Âu, vào mùa Hè, họ sẽ **Vặn đồng hồ chạy nhanh lên 1 tiếng** (Để tiết kiệm ánh sáng mặt trời). Mùa Đông họ vặn ngược lại.
Sự kiện vặn đồng hồ này tạo ra những "Lỗ hổng không gian": Có những giờ KHÔNG BAO GIỜ TỒN TẠI (Đang 2h sáng đột nhiên nhảy lên 3h sáng), hoặc BỊ LẶP LẠI 2 LẦN.

Nếu bạn dùng Múi giờ Vùng (Ví dụ `America/New_York`), `ZonedDateTime` sẽ tự động vá các lỗ hổng này.
- Nếu bạn tạo một lịch hẹn vào đúng cái giờ "Bị nhảy cóc mất". ZonedDateTime sẽ tự động đẩy lịch hẹn của bạn lên 1 tiếng cho hợp lệ.
- Khi bạn làm phép tính `zonedDateTime.plusDays(1)`. JVM sẽ tự động kiểm tra xem ngày hôm sau có phải là ngày Vặn Đồng Hồ hay không, để quyết định 1 ngày đó dài 24 tiếng, 23 tiếng hay 25 tiếng. Bạn không cần phải code bất kỳ IF-ELSE nào cả!

---

## 4. Định Dạng ISO-8601 Nâng Cao

Khi in ra màn hình, ZonedDateTime có cấu trúc phức tạp nhất:
`2026-10-01T09:00:00-04:00[America/New_York]`

Nó bao gồm:
1. `2026-10-01T09:00:00`: Phần LocalDateTime.
2. `-04:00`: Phần ZoneOffset (Cho biết ngay lúc này đang cách UTC bao nhiêu tiếng).
3. `[America/New_York]`: Phần ZoneId (Chứa logic để biết khi nào thì đổi sang -05:00).

---

## 5. Interview Questions

**1. [Kiến Trúc] Khi lưu một sự kiện giao dịch chuyển tiền quốc tế vào Database, tôi nên lưu bằng cột kiểu `DATETIME` hay `TIMESTAMP` (Trong MySQL)? Tôi nên map nó với Class `LocalDateTime` hay `ZonedDateTime` trong Java?**
- **Giải thích**: 
Tuyệt đối KHÔNG DÙNG `DATETIME` + `LocalDateTime`. Khách Mỹ sẽ bị nhầm giờ với Khách Việt Nam.
Giải pháp tối ưu nhất là chuẩn hóa về chung 1 hệ quy chiếu: **Giờ Hệ Mặt Trời (UTC)**.
- **Dưới Database:** Chọn kiểu cột là `TIMESTAMP`. Khi MySQL nhận dữ liệu kiểu TIMESTAMP, nó sẽ tự động lấy thời gian bạn truyền vào, convert về múi giờ UTC+0 để lưu xuống đĩa cứng.
- **Trong Java:** Bạn nên map bằng class **`java.time.Instant`** (Sẽ học ở bài 377 - Vì Instant MẶC ĐỊNH LUÔN LÀ UTC+0). 
- Chỉ khi nào cần TÍNH TOÁN LÃI SUẤT (Tính xem qua ngày mới chưa) hoặc HIỂN THỊ cho khách hàng xem, bạn mới lấy cái `Instant` đó, Bơm thêm cái `ZoneId` của Khách hàng vào để biến nó thành `ZonedDateTime`.

---

## 6. References & Cross References
- **See Also**: [371-TimeZone.md](371-TimeZone.md), [375-LocalDateTime.md](375-LocalDateTime.md), [377-Instant.md](377-Instant.md).
- **Concept**: ZonedDateTime, Daylight Saving Time, DST Transition, ZoneId, Offset.
