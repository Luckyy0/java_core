```yaml
Difficulty: Easy
Prerequisites:
  - 377-Instant
  - 374-LocalTime
Estimated Reading Time: 5 min
Estimated Practice Time: 5 min
Interview Frequency: Low
Production Importance: High (Đo lường thời gian chạy hàm, tính toán Timeout)
Java Version:
  - Java 8+
```

# 378 - Thước Đo Vi Mô (Duration) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong lập trình Backend, bạn rất hay phải làm bài toán đong đếm khoảng cách thời gian. 
Ví dụ: "Hàm này chạy mất bao nhiêu mili-giây?", "Token này còn bao nhiêu phút nữa thì hết hạn?", "API gọi sang bên thứ 3 quá 5 giây chưa để còn ngắt kết nối (Timeout)?".

Để đo lường khoảng cách thời gian theo HỆ ĐƠN VỊ SIÊU NHỎ (Giờ, Phút, Giây, Mili, Nano), Java 8 giới thiệu lớp **`Duration`**.
Kết thúc bài học, bạn sẽ biết cách tính khoảng cách giữa 2 mốc thời gian và cách lấy kết quả ra một cách chính xác.

---

## 2. Đo Lường Khoảng Cách (Between)

Đây là chức năng được dùng nhiều nhất của `Duration` để đo hiệu năng (Benchmarking) của một đoạn code.

```java
import java.time.Instant;
import java.time.Duration;

public class DurationExample {
    public static void main(String[] args) throws InterruptedException {
        // 1. Chốt mốc thời gian bắt đầu
        Instant start = Instant.now();
        
        // --- Ứng dụng xử lý logic nặng ---
        Thread.sleep(1500); // Giả lập mất 1.5 giây
        
        // 2. Chốt mốc kết thúc
        Instant end = Instant.now();
        
        // 3. Tính khoảng cách
        Duration timeElapsed = Duration.between(start, end);
        
        // 4. Lấy kết quả ra
        System.out.println("Tốn bao nhiêu mili-giây? " + timeElapsed.toMillis());
        // Output: ~ 1500 (Phụ thuộc vào độ nhạy của Hệ điều hành)
    }
}
```

*Lưu ý:* `Duration` chỉ làm việc với những đối tượng có chứa Giờ/Phút/Giây (Như `LocalTime`, `LocalDateTime`, `Instant`). Nó KHÔNG THỂ làm việc với `LocalDate` (Vì LocalDate không có Giờ, làm sao đo được khoảng cách Giây?).

---

## 3. Khởi Tạo Duration Cố Định

Thay vì đo khoảng cách, đôi khi bạn cần nạp một con số cấu hình cứng (Ví dụ: Timeout = 5 phút).
Bạn có thể khởi tạo nhanh qua các hàm `of`:

```java
Duration fiveMinutes = Duration.ofMinutes(5);
Duration tenSeconds = Duration.ofSeconds(10);
Duration custom = Duration.of(3, ChronoUnit.HOURS); // 3 giờ

System.out.println("5 phút bằng bao nhiêu giây? " + fiveMinutes.getSeconds()); // 300
```

---

## 4. Định Dạng ISO-8601 Của Duration

Nếu bạn in thẳng một Object Duration ra màn hình (Gọi hàm `toString()`), bạn sẽ thấy một chuỗi ký tự khá kỳ dị:
`PT5M` hoặc `PT1H30M`.

**Giải mã:**
Đây là định dạng ISO-8601 dành riêng cho Khoảng thời gian (Period/Duration).
- Chữ **P** (Period) luôn đứng đầu.
- Chữ **T** (Time) dùng để phân cách Ngày và Giờ.
- Các chữ cái: `H` (Giờ), `M` (Phút), `S` (Giây).
Ví dụ: `PT1H30M` nghĩa là 1 Hour 30 Minutes. 
Định dạng này cực kỳ hữu ích nếu bạn muốn lưu cấu hình Caching Timeout vào file `application.properties` của Spring Boot (Spring có thể tự động parse chuỗi `PT15M` thành Object Duration 15 phút).

---

## 5. Interview Questions

**1. [Logic] Giả sử tôi dùng `Duration.between()` để đo khoảng cách giữa 09:00 sáng và 10:00 sáng. Kết quả trả về là 1 Giờ. Nhờ Múi giờ thay đổi sang Mùa Hè (Daylight Saving Time), đồng hồ bị vặn ngược lại 1 tiếng. `Duration` có tính toán ra kết quả khác đi không?**
- **Giải thích**: 
CÓ, NẾU BẠN DÙNG ĐÚNG CLASS.
- Nếu bạn đo khoảng cách giữa 2 `LocalTime` hoặc 2 `LocalDateTime`: `Duration` chỉ làm một phép toán trừ ngu ngốc (10 trừ 9 bằng 1). Nó KHÔNG BIẾT có chuyện đổi giờ mùa Hè xảy ra. 
- Nếu bạn đo khoảng cách giữa 2 `ZonedDateTime` (Hoặc 2 `Instant`): ZonedDateTime sẽ quy đổi khoảng cách này về số Unix Milliseconds (Thước đo vũ trụ) rồi mới làm phép trừ. Lúc này nó nhận ra là do đổi múi giờ, 9h sáng và 10h sáng thực chất CÙNG LÀ MỘT KHOẢNH KHẮC VŨ TRỤ. Nó sẽ trả về kết quả là 0 Giây. 

---

## 6. References & Cross References
- **See Also**: [377-Instant.md](377-Instant.md), [379-Period.md](379-Period.md).
- **Concept**: Duration, Time Elapsed, Performance Measurement, PT format.
