```yaml
Difficulty: Medium
Prerequisites:
  - 369-Date
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min (Luyện tập đổi Calendar sang LocalDate)
Interview Frequency: Low
Production Importance: Medium (Gặp nhiều ở các dự án Java 6/7)
Java Version:
  - Java 1.1 đến Java 7
```

# 370 - Chiếc Lịch Cồng Kềnh (java.util.Calendar) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi rút cạn sinh lực của `java.util.Date` (Bài 369), Oracle nhận ra họ cần một Class mới thông minh hơn, biết tính toán Ngày, Tháng, Năm thực sự thay vì chỉ ôm khư khư con số Milliseconds.
Thế là `java.util.Calendar` ra đời từ phiên bản Java 1.1.

Kết thúc bài học, bạn sẽ hiểu vì sao `Calendar` được coi là một bước tiến lớn so với `Date`, nhưng lại là một bước lùi thảm hại về trải nghiệm người dùng (Developer Experience). Bạn cũng sẽ học cách trích xuất dữ liệu từ nó an toàn nhất.

---

## 2. Thiết Kế Hướng Dòng Dõi (Factory Pattern)

`Calendar` là một Lớp trừu tượng (Abstract Class). Bạn KHÔNG THỂ khởi tạo nó bằng cú pháp `new Calendar()`.
Tùy vào Hệ quy chiếu lịch (Lịch Gregorian của Phương Tây, Lịch Phật Giáo, Lịch Nhật Bản), JVM sẽ trả về một thể hiện (Instance) cụ thể.
Tuy nhiên, 99.9% thời gian trên thế giới dùng Lịch Gregorian, nên bạn khởi tạo nó qua Factory Method sau:

```java
Calendar calendar = Calendar.getInstance(); 
// Mặc định nó sẽ lấy Giờ Hiện Tại của Hệ Thống, và Múi giờ mặc định của Server.
```

---

## 3. Quái Vật Cồng Kềnh Trong Việc Thao Tác

So với `java.time` hiện đại (Chỉ cần `LocalDate.now().plusDays(1)`). Để cộng thêm 1 ngày trong `Calendar`, bạn phải gọi những dòng code cực kỳ nặng nề và khó đọc.

**1. Lấy Thông Tin (Get)**
Calendar dùng một loạt Hằng Số (Constants) để định vị mảng. Đừng bao giờ gõ số trực tiếp!
```java
Calendar cal = Calendar.getInstance();
int year = cal.get(Calendar.YEAR);
// CẢNH BÁO: THÁNG BẮT ĐẦU TỪ 0 (Tháng 1 là 0, Tháng 12 là 11)
int month = cal.get(Calendar.MONTH); 
int day = cal.get(Calendar.DAY_OF_MONTH);
```

**2. Thay Đổi Thông Tin (Set & Add)**
```java
// Ép Lịch chuyển về Ngày 1, Tháng 10, Năm 2026
// Dùng hằng số Calendar.OCTOBER thay vì tự gõ số 9 để khỏi bị nhầm.
cal.set(2026, Calendar.OCTOBER, 1);

// Cộng thêm 5 Ngày
cal.add(Calendar.DAY_OF_MONTH, 5);

// Trừ đi 2 Tháng
cal.add(Calendar.MONTH, -2);
```

**Nhược điểm chí mạng:**
- Lỗi thiết kế Mutable: Hàm `add()` SỬA TRỰC TIẾP lên Object `cal`. Nếu 2 Thread cùng dùng chung Object này, dữ liệu sẽ nổ tung.
- Lỗi thiết kế Index: Tháng bắt đầu từ 0 vẫn là một trò hề.

---

## 4. Chuyển Đổi Sang Java 8

Giống như `Date`, nếu bạn đang làm việc với dự án cũ và vớ phải một Object `Calendar`, việc đầu tiên là HÃY CHUYỂN NÓ SANG JAVA 8 (ZonedDateTime hoặc LocalDateTime).

**Công thức cầu hồn:**
```java
import java.util.Calendar;
import java.time.ZonedDateTime;
import java.time.LocalDateTime;

public class CalendarLegacyConvert {
    public static void main(String[] args) {
        Calendar cal = Calendar.getInstance();
        
        // CÁCH CHUẨN: Chuyển thẳng sang ZonedDateTime (Vì Calendar CÓ chứa thông tin Múi giờ)
        ZonedDateTime zdt = cal.toInstant().atZone(cal.getTimeZone().toZoneId());
        
        // Nếu bạn không quan tâm Múi giờ, chỉ muốn Ngày Giờ đơn thuần:
        LocalDateTime ldt = zdt.toLocalDateTime();
        
        System.out.println("Lịch cũ: " + cal.getTime()); // Phải dùng getTime() để ra Date in cho đẹp
        System.out.println("ZonedDateTime mới: " + zdt);
    }
}
```

---

## 5. Interview Questions

**1. [Kiến Trúc] Tại sao Lớp `Calendar` lại có hàm `getTime()` trả về một `java.util.Date`? Và ngược lại `setTime(Date)`? Mối quan hệ giữa chúng là gì?**
- **Giải thích**: 
Mối quan hệ là "Nội dung" và "Bộ giải mã".
- `Date` chỉ là chứa cái Nội dung nguyên thủy (Con số Milliseconds tính từ 1970). Nó mù tịt về khái niệm Tháng, Năm Nhuận, Ngày trong tuần.
- `Calendar` là "Bộ giải mã" (Dựa trên Lịch Gregorian). Nó chứa Logic tính toán phức tạp: Năm nào có 366 ngày, tháng nào có 28 ngày. 
- Khi bạn gọi `cal.getTime()`, Calendar chỉ việc lấy con số Milliseconds ẩn bên trong nó, bọc vào class Date và trả ra. Trái lại, khi bạn `cal.setTime(date)`, bạn nạp cục Milliseconds vào cho Calendar, và Calendar sẽ dùng Logic Lịch của nó để tự động phân tích ra các biến Year, Month, Day phục vụ cho bạn gọi hàm `get(Calendar.YEAR)`.

---

## 6. References & Cross References
- **See Also**: [369-Date.md](369-Date.md), [376-ZonedDateTime.md](376-ZonedDateTime.md).
- **Concept**: java.util.Calendar, Mutable Dates, Legacy Migration, GregorianCalendar.
