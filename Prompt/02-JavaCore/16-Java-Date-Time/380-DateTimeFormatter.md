```yaml
Difficulty: Medium
Prerequisites:
  - 373-LocalDate
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: High (Hỏi về an toàn Đa luồng)
Production Importance: Extreme (Lỗi parse ngày tháng sai rất hay xảy ra)
Java Version:
  - Java 8+
```

# 380 - Kẻ Trưng Diện (DateTimeFormatter) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi tính toán xong xuôi, bước cuối cùng luôn là hiển thị ngày tháng ra Trình duyệt cho Khách hàng xem. Khách hàng Việt Nam thích đọc `01/10/2026`, khách hàng Mỹ thích đọc `Oct 01, 2026`.

Bạn cần một công cụ (Formatter) để:
- Parse (Phân tích): Biến chuỗi String người dùng nhập vào thành Object `LocalDate`.
- Format (Định dạng): Biến Object `LocalDate` thành chuỗi String để in ra màn hình.

Để làm việc này, Java 8 đẻ ra **`DateTimeFormatter`**. Đây là Kẻ kết liễu tàn nhẫn đối với `SimpleDateFormat` (Tội đồ của Java đời cũ).
Kết thúc bài học, bạn sẽ hiểu tại sao không bao giờ được dùng `SimpleDateFormat` nữa.

---

## 2. Vì Sao Chữ "Thread-Safe" Lại Cứu Sống Cả Hệ Thống?

Trước Java 8, người ta dùng `SimpleDateFormat`. Class này bị vướng một lỗi thiết kế kinh khủng: Nó chứa Tình Trạng Bên Trong (Internal State).
Rất nhiều Lập trình viên có thói quen tạo ra một biến static dùng chung:
`public static final SimpleDateFormat FORMATTER = new SimpleDateFormat("dd/MM/yyyy");`

Khi hàng ngàn Request dội vào Server (Đa luồng), chúng cùng truy cập vào cái biến `FORMATTER` tĩnh này. Lúc này, nội tạng của hàm bị ghi đè lẫn lộn. Khách hàng nhập sinh nhật là `1995` nhưng vào Database lại thành `1980` của khách hàng khác. Lỗi này là Cơn ác mộng Khét tiếng nhất thế kỷ 20.

**Java 8 tung ra `DateTimeFormatter`**. Lớp này hoàn toàn **IMMUTABLE (Bất biến) VÀ THREAD-SAFE (An toàn trong đa luồng)**. Bạn tha hồ vứt nó vào biến `static final` và xài chung cho toàn bộ hàng triệu Request mà không bao giờ bị sai số.

---

## 3. Các Formatter Được Cung Cấp Sẵn (Pre-defined)

Đừng vội tạo Formatter mới nếu nhu cầu của bạn chỉ là In theo chuẩn quốc tế. Java đã thiết kế sẵn hàng chục Hằng số (Constants):

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class BuiltInFormatter {
    public static void main(String[] args) {
        LocalDateTime now = LocalDateTime.now();
        
        // Chuẩn ISO (Phổ biến nhất, hay dùng giao tiếp JSON)
        String iso = now.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME);
        // Output: 2026-10-01T14:30:15.123
        
        String basic = now.format(DateTimeFormatter.BASIC_ISO_DATE);
        // Output: 20261001
    }
}
```

---

## 4. Tự Tạo Định Dạng Riêng (Custom Patterns)

Khi cần làm chiều lòng Khách hàng Việt Nam (`dd/MM/yyyy`), bạn có thể dùng hàm `ofPattern()`:

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class CustomFormatter {
    public static void main(String[] args) {
        // 1. Khai báo biến static dùng chung cho toàn dự án (An toàn)
        DateTimeFormatter VN_FORMATTER = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        
        // 2. Định dạng (Từ Object -> String)
        LocalDate date = LocalDate.of(2026, 10, 1);
        String text = date.format(VN_FORMATTER); 
        System.out.println("Ngày sinh in ra UI: " + text); // 01/10/2026
        
        // 3. Phân tích (Từ String nhập vào -> Object)
        String userInput = "25/12/2026";
        LocalDate parsedDate = LocalDate.parse(userInput, VN_FORMATTER);
        System.out.println("Lưu vào CSDL: " + parsedDate); // 2026-12-25
    }
}
```

**Bảng Chữ Cái Thần Chú (Patterns):**
- `y`: Năm (`yyyy` = 2026, `yy` = 26)
- `M`: Tháng (`MM` = 01, `MMM` = Jan, `MMMM` = January)
- `d`: Ngày trong tháng (`dd` = 05)
- `H`: Giờ hệ 24h (`HH` = 15)
- `h`: Giờ hệ 12h (`hh` = 03) đi kèm `a` (AM/PM)
- `m`: Phút (`mm` = 30)
- `s`: Giây (`ss` = 45)

---

## 5. Interview Questions

**1. [Clean Code] Tại sao việc dùng thư viện `SimpleDateFormat` được coi là một "Mùi Code Khó Chịu" (Code Smell) trong các dự án dùng Java 8 trở lên? Nếu dự án bắt buộc phải dùng nó (vì hàm nhận vào là java.util.Date), làm sao để khắc phục lỗi Thread-safety?**
- **Giải thích**: 
Nó bị coi là Code Smell vì `DateTimeFormatter` đã ra đời để thay thế hoàn toàn những yếu điểm của nó. Nếu một Dev Java 8 vẫn dùng `SimpleDateFormat` thì chứng tỏ người đó chưa cập nhật kiến thức.
Trong trường hợp KHÔNG THỂ THAY THẾ, để chống lại lỗi mất an toàn Đa luồng, có 2 cách:
- **Cách Tồi (Nhưng hay gặp):** Tạo hàm `new SimpleDateFormat()` bên trong Local Method. Mỗi lần có 1 Request vào thì `new` ra một Object mới. Điều này làm ngập lụt Rác (Garbage) và tốn tài nguyên rác rưởi.
- **Cách Chuẩn:** Bọc cái `SimpleDateFormat` tĩnh đó vào trong một cái áo giáp **`ThreadLocal`**. Cấu hình để mỗi Thread trong Server chỉ sở hữu ĐÚNG MỘT BẢN SAO của Formatter đó. Các Thread sẽ không giẫm chân lên nhau.

---

## 6. References & Cross References
- **See Also**: [372-java.time-Overview.md](372-java.time-Overview.md), [199-ThreadLocal.md](../10-Concurrency-Multithreading/199-ThreadLocal.md).
- **Concept**: DateTimeFormatter, SimpleDateFormat Thread Safety, ISO-8601, Pattern matching.
