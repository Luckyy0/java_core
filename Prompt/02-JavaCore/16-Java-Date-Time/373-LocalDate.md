```yaml
Difficulty: Easy
Prerequisites:
  - 372-java.time-Overview
Estimated Reading Time: 5 min
Estimated Practice Time: 10 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - Java 8+
```

# 373 - Chỉ Là Một Ngày Bình Thường (LocalDate) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong kinh doanh, có rất nhiều khái niệm thời gian KHÔNG CẦN đến Múi giờ hay Giờ phút giây. 
Ví dụ: Ngày sinh nhật của bạn (Dù bạn bay sang Mỹ, sinh nhật của bạn trên Hộ chiếu vẫn không đổi), Ngày Quốc khánh, Ngày hết hạn Thẻ tín dụng, Ngày phát hành báo.

Để biểu diễn những khái niệm tĩnh này, Java 8 cung cấp class `LocalDate`.
Kết thúc bài học, bạn sẽ biết cách khởi tạo, cộng trừ ngày tháng, và kiểm tra năm nhuận chỉ bằng 1 dòng code mượt mà.

---

## 2. Khởi Tạo LocalDate

Vì là Immutable, bạn không dùng từ khóa `new`. Hãy dùng các hàm Factory tĩnh (Static Factory Methods):

```java
import java.time.LocalDate;
import java.time.Month;

public class LocalDateExample {
    public static void main(String[] args) {
        // 1. Lấy ngày hôm nay (Dựa trên đồng hồ hệ điều hành)
        LocalDate today = LocalDate.now();
        System.out.println("Hôm nay: " + today); // Output dạng ISO: 2026-10-01

        // 2. Tạo một ngày cụ thể (Dùng số) - LƯU Ý: THÁNG BẮT ĐẦU TỪ 1
        LocalDate birthday = LocalDate.of(1995, 1, 25);
        
        // 3. Tạo một ngày cụ thể (Dùng Enum Month cho an toàn tuyệt đối)
        LocalDate christmas = LocalDate.of(2026, Month.DECEMBER, 25);

        // 4. Phân tích từ một chuỗi (Mặc định phải chuẩn ISO-8601: yyyy-MM-dd)
        LocalDate parsedDate = LocalDate.parse("2026-10-01");
    }
}
```

---

## 3. Thao Tác Trơn Tru (Fluent API)

Mọi phép biến đổi đều trả về một `LocalDate` MỚI (Immutability). Bạn có thể nối tiếp các hàm (Method Chaining) cực kỳ dễ đọc:

```java
LocalDate today = LocalDate.of(2026, 1, 1);

// Cộng 5 ngày, trừ 1 tháng
LocalDate invoiceDueDate = today.plusDays(5).minusMonths(1);

// Sửa lại thành năm 2030 (Thay thế năm)
LocalDate year2030 = today.withYear(2030);

// Sửa lại thành "Ngày đầu tiên của tháng"
import java.time.temporal.TemporalAdjusters;
LocalDate firstDay = today.with(TemporalAdjusters.firstDayOfMonth());
```

---

## 4. Các Hàm Kiểm Tra (Boolean Checks)

Không cần phải tự viết hàm tính Năm nhuận (chia hết cho 4 hay 400). Mọi thứ đã có sẵn:

```java
LocalDate date1 = LocalDate.of(2026, 1, 1);
LocalDate date2 = LocalDate.of(2026, 12, 31);

boolean isBefore = date1.isBefore(date2); // true
boolean isAfter = date1.isAfter(date2);   // false

// Lấy thứ trong tuần (Trả về Enum: MONDAY, TUESDAY...)
System.out.println(date1.getDayOfWeek()); 

// Kiểm tra năm nhuận
System.out.println(date1.isLeapYear()); // false (2026 không nhuận)
```

---

## 5. Interview Questions

**1. [Kiến Trúc] Trong CSDL MySQL có kiểu dữ liệu là `DATE` (chỉ lưu yyyy-MM-dd). Khi query bằng JDBC/Hibernate/JPA lên Java, tôi nên map cột này với Class nào của Java để chuẩn nhất?**
- **Giải thích**: 
Trước Java 8, lập trình viên buộc phải map nó với `java.sql.Date`. (Cực kỳ tồi tệ vì nó kế thừa `java.util.Date`).
Từ JPA 2.2 và Hibernate 5+ trở đi, HÃY LUÔN LUÔN map kiểu cột `DATE` của MySQL với class **`java.time.LocalDate`**. JDBC Driver mới nhất sẽ tự động convert trực tiếp (Direct mapping) mà không bị sai lệch múi giờ, vì bản chất cả cột DATE trong MySQL và LocalDate trong Java đều vô cảm với Múi giờ.

---

## 6. References & Cross References
- **See Also**: [372-java.time-Overview.md](372-java.time-Overview.md), [374-LocalTime.md](374-LocalTime.md).
- **Concept**: LocalDate, Immutable, Static Factory Method, ISO-8601.
