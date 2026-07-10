```yaml
Difficulty: Easy
Prerequisites:
  - 373-LocalDate
Estimated Reading Time: 5 min
Estimated Practice Time: 5 min
Interview Frequency: Low
Production Importance: High
Java Version:
  - Java 8+
```

# 374 - Chiếc Đồng Hồ Treo Tường (LocalTime) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Tương tự như `LocalDate` (chỉ quan tâm đến Ngày), `LocalTime` đại diện cho MỘT CHIẾC ĐỒNG HỒ treo trên tường nhà bạn.
Nó chỉ quan tâm đến **Giờ, Phút, Giây và Nano-giây**. Nó không cần biết hôm nay là ngày mấy, tháng mấy, và hoàn toàn MÙ Múi giờ.

Ví dụ thực tế: Cấu hình "Giờ mở cửa siêu thị lúc 08:00:00", "Báo thức reo lúc 06:30:00".
Kết thúc bài học, bạn sẽ nắm được cách khởi tạo và cắt gọt (Truncate) thời gian thừa.

---

## 2. Khởi Tạo LocalTime

Cú pháp giống hệt LocalDate. Dùng các hàm Factory tĩnh:

```java
import java.time.LocalTime;

public class LocalTimeExample {
    public static void main(String[] args) {
        // 1. Lấy giờ hiện tại (Có mili-giây/nano-giây đính kèm)
        LocalTime now = LocalTime.now();
        System.out.println("Bây giờ là: " + now); // Output: 14:30:15.123456789

        // 2. Tạo một giờ cụ thể (Giờ, Phút, Giây)
        LocalTime openingHour = LocalTime.of(8, 0, 0); // 08:00:00
        
        // 3. Phân tích từ một chuỗi (ISO-8601: HH:mm:ss)
        LocalTime parsedTime = LocalTime.parse("17:45:30");
        
        // 4. Các Hằng số được cung cấp sẵn cực kỳ tiện lợi
        System.out.println("Nửa đêm: " + LocalTime.MIDNIGHT); // 00:00
        System.out.println("Giữa trưa: " + LocalTime.NOON);     // 12:00
        System.out.println("Max Time: " + LocalTime.MAX);       // 23:59:59.999999999
    }
}
```

---

## 3. Kỹ Thuật Truncation (Cắt Gọt Độ Chính Xác)

Khi bạn gọi `LocalTime.now()`, OS (Hệ điều hành) sẽ trả về cho bạn đến tận Micro-giây hoặc Nano-giây.
Khi bạn lưu biến này xuống CSDL MySQL (Cột kiểu `TIME`), đôi khi MySQL không hỗ trợ lưu phần Nano-giây, dẫn đến lỗi hoặc làm tròn sai. Hoặc khi bạn trả API cho Frontend, bạn chỉ muốn hiện "14:30:15" cho gọn.

Java 8 cung cấp tính năng **Truncated (Cắt tỉa/Làm tròn lùi)** cực kỳ mạnh mẽ qua hàm `truncatedTo()`:

```java
import java.time.LocalTime;
import java.time.temporal.ChronoUnit;

public class TruncateTime {
    public static void main(String[] args) {
        LocalTime preciseTime = LocalTime.parse("14:30:15.123456");

        // 1. Cắt sạch phần Mili/Nano giây (Làm tròn tới SECONDS)
        LocalTime secOnly = preciseTime.truncatedTo(ChronoUnit.SECONDS);
        System.out.println(secOnly); // Output: 14:30:15

        // 2. Cắt sạch phần Giây, chỉ giữ Giờ và Phút
        LocalTime minOnly = preciseTime.truncatedTo(ChronoUnit.MINUTES);
        System.out.println(minOnly); // Output: 14:30
    }
}
```

---

## 4. Interview Questions

**1. [Kiến Trúc] Lớp `java.sql.Time` khác gì với `java.time.LocalTime`? Tại sao nên map cột `TIME` của MySQL với `LocalTime`?**
- **Giải thích**: 
Giống như cặp bài trùng Date. 
- `java.sql.Time` là cổ vật di tích kế thừa từ `java.util.Date`. Nó chứa một con số Milliseconds ẩn bên trong, nhưng nó ÉP MẶT NẠ giả vờ như nó chỉ chứa Giờ (Bằng cách set Ngày/Tháng/Năm về chung 1 ngày mặc định là 01/01/1970). Việc này gây lãng phí bộ nhớ và tiềm ẩn nguy hiểm nếu bạn gọi nhầm các hàm Get Day trên cái mặt nạ đó.
- `LocalTime` thì chỉ lưu ĐÚNG 4 biến Integer: `hour`, `minute`, `second`, `nano`. Rất nhẹ, sạch sẽ và an toàn. Trình điều khiển JDBC hiện đại (JPA/Hibernate) map thẳng cột `TIME` sang `LocalTime` một cách hoàn hảo.

---

## 5. References & Cross References
- **See Also**: [373-LocalDate.md](373-LocalDate.md), [375-LocalDateTime.md](375-LocalDateTime.md).
- **Concept**: LocalTime, Time Truncation, ChronoUnit, ISO-8601.
