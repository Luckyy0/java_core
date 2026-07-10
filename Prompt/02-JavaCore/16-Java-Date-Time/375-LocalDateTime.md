```yaml
Difficulty: Easy
Prerequisites:
  - 373-LocalDate
  - 374-LocalTime
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: High
Java Version:
  - Java 8+
```

# 375 - Lịch Trình Tương Lai (LocalDateTime) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu bạn gộp `LocalDate` (Chỉ có Ngày) và `LocalTime` (Chỉ có Giờ) lại với nhau, bạn sẽ thu được sự kết hợp hoàn hảo: **`LocalDateTime`**.

Đúng như tiền tố "Local" (Đại phương) trong tên gọi, lớp này **KHÔNG CÓ MÚI GIỜ (Time-zone agnostic)**. Nó chứa ngày, tháng, năm, giờ, phút, giây, nhưng không biết nó đang đứng ở Việt Nam hay ở Mỹ.

Kết thúc bài học, bạn sẽ biết cách sử dụng LocalDateTime để mô hình hóa các sự kiện xảy ra ở tương lai, và cách tách/gộp nó một cách linh hoạt.

---

## 2. Khi Nào Nên Dùng LocalDateTime?

Nhiều người lạm dụng `LocalDateTime` để lưu Thời điểm tạo bài viết (`created_at`) vào CSDL. Điều này tiềm ẩn rủi ro nếu sau này ứng dụng mở rộng ra toàn cầu (Nên dùng `Instant` hoặc `ZonedDateTime` thay thế).

**Chỗ đứng thực sự của LocalDateTime là các sự kiện "Cố định ở Địa phương" (Local Event).**
- Ví dụ: Ứng dụng đặt Lịch Khám Bệnh. Bạn đặt lịch khám là "08:00 sáng ngày 01/10/2026 tại Bệnh viện Bạch Mai".
- Bệnh viện đó xây cố định ở Hà Nội. Dù khách hàng có đang đi du lịch ở Pháp, thì họ cũng hiểu rằng 08:00 sáng đó là 08:00 theo giờ của cái Bệnh viện đó. Khái niệm Múi giờ ở đây bị Triệt Tiêu hoàn toàn.
- Hoặc một Ví dụ khác: Ngày bầu cử Tổng thống, Giờ tàu điện ngầm chạy.

---

## 3. Khởi Tạo Và Lắp Ráp

Bạn có thể tạo ra nó từ con số 0, hoặc lắp ráp (Ghép) nó từ các khối Ngày/Giờ riêng lẻ.

```java
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.LocalDateTime;
import java.time.Month;

public class LocalDateTimeExample {
    public static void main(String[] args) {
        // 1. Lấy ngày giờ hiện tại
        LocalDateTime now = LocalDateTime.now();
        System.out.println("Bây giờ: " + now); // Output: 2026-10-01T14:30:15.123

        // 2. Tạo một mốc cụ thể
        LocalDateTime meeting = LocalDateTime.of(2026, Month.DECEMBER, 25, 14, 30);
        
        // 3. Lắp ráp (Combine) từ LocalDate và LocalTime
        LocalDate date = LocalDate.of(2026, 10, 1);
        LocalTime time = LocalTime.of(8, 0);
        
        LocalDateTime appointment = LocalDateTime.of(date, time);
        // Hoặc dùng Fluent API
        LocalDateTime appointment2 = date.atTime(time);
        LocalDateTime appointment3 = time.atDate(date);
        
        // 4. Tách (Extract) ngược lại
        LocalDate pureDate = appointment.toLocalDate();
        LocalTime pureTime = appointment.toLocalTime();
    }
}
```

---

## 4. Chữ "T" Trong Định Dạng ISO-8601

Khi in `LocalDateTime` bằng hàm `toString()`, bạn sẽ thấy một chữ **`T`** kẹp ở giữa:
`2026-10-01T14:30:00`

Đây là quy chuẩn quốc tế **ISO-8601**. Chữ T viết tắt của **Time**. Nó đóng vai trò như một bức tường ranh giới, bên trái chữ T là Ngày, bên phải chữ T là Giờ. Nhờ chữ T này, các Trình duyệt (JavaScript) và các Ngôn ngữ lập trình khác (Python, C#) có thể trao đổi chuỗi JSON với Java mà không bao giờ bị lỗi Parse sai định dạng.

*(Lưu ý: Không có chữ `Z` ở cuối chuỗi. Vì chữ `Z` (Zulu) mang nghĩa là Múi giờ UTC+0. LocalDateTime không có múi giờ nên không được phép thêm chữ Z).*

---

## 5. Interview Questions

**1. [Kiến trúc API] Tại sao `LocalDateTime` không được khuyến khích dùng làm cột `created_at` (Lưu lịch sử Audit log) trong thiết kế Database của các ứng dụng Microservices lớn?**
- **Giải thích**: 
Bởi vì cột `created_at` thường dùng để sắp xếp (Sort) xem bài viết nào tạo trước, bài nào tạo sau. 
Nếu dùng `LocalDateTime`, nó KHÔNG chứa thông tin Múi Giờ. 
- Giả sử Server A (Đặt ở Mỹ) ghi xuống DB bài viết lúc 08:00 (Sáng của Mỹ).
- Server B (Đặt ở VN) ghi xuống DB bài viết lúc 09:00 (Sáng của VN).
Nếu sắp xếp, DB tưởng VN đăng SAU Mỹ (09:00 > 08:00). 
Nhưng thực tế, 08:00 Mỹ tương đương tận 19:00 tối ở VN. Bài viết ở Mỹ được tạo SAU RẤT LÂU so với bài ở VN.
Do đó, các cột Audit Log LUÔN PHẢI lưu dạng Thời gian Máy móc (Tuyệt đối theo UTC - `Instant`), hoặc Lưu kèm Múi giờ (`ZonedDateTime`).

---

## 6. References & Cross References
- **See Also**: [373-LocalDate.md](373-LocalDate.md), [374-LocalTime.md](374-LocalTime.md), [376-ZonedDateTime.md](376-ZonedDateTime.md).
- **Concept**: LocalDateTime, Local Events, ISO-8601, 'T' separator.
