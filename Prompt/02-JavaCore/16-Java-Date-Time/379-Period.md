```yaml
Difficulty: Easy
Prerequisites:
  - 373-LocalDate
  - 378-Duration
Estimated Reading Time: 5 min
Estimated Practice Time: 5 min
Interview Frequency: Low
Production Importance: High (Tính tuổi, Tính thời hạn Hợp đồng)
Java Version:
  - Java 8+
```

# 379 - Thước Đo Vĩ Mô (Period) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `Duration` (Bài 378) là thước đo Vi mô dành cho Đồng hồ (Giờ, Phút, Giây). Thì **`Period`** là thước đo Vĩ mô dành cho Lịch treo tường (Năm, Tháng, Ngày).

Ví dụ: 
- Ứng dụng Quản lý Nhân sự cần tính Tuổi của nhân viên: "Bạn này sinh năm 1995, hôm nay là 2026, vậy bạn này được 31 Tuổi 5 Tháng 10 Ngày".
- Hợp đồng vay vốn có thời hạn: "3 Năm 6 Tháng".
Kết thúc bài học, bạn sẽ biết cách sử dụng lớp `Period` để xử lý các bài toán đếm ngày tháng khổng lồ này một cách cực kỳ chuẩn xác.

---

## 2. Tính Khoảng Cách (Between)

Đây là chức năng mạnh nhất của `Period` dùng để tính Tuổi hoặc Tuổi thọ của hợp đồng.

```java
import java.time.LocalDate;
import java.time.Period;

public class PeriodExample {
    public static void main(String[] args) {
        // 1. Khai báo ngày sinh và ngày hôm nay
        LocalDate birthDate = LocalDate.of(1995, 1, 25);
        LocalDate today = LocalDate.of(2026, 10, 1);
        
        // 2. Tính khoảng cách
        Period age = Period.between(birthDate, today);
        
        // 3. Trích xuất từng phần (Rất tự nhiên giống ngôn ngữ người)
        System.out.printf("Bạn đã sống %d Năm, %d Tháng, và %d Ngày.%n", 
                          age.getYears(), age.getMonths(), age.getDays());
        // Output: Bạn đã sống 31 Năm, 8 Tháng, và 6 Ngày.
    }
}
```

*Lưu ý:* `Period` CẦN khái niệm về Ngày, Tháng, Năm. Nên nó chỉ làm việc được với `LocalDate`, `LocalDateTime`, `ZonedDateTime`. Cấm tuyệt đối không đưa `LocalTime` hoặc `Instant` vào hàm `between()`.

---

## 3. Khởi Tạo Cấu Hình (Cộng Trừ Thời Gian)

Bạn có thể tự tạo ra một `Period` để làm một mốc "Thời hạn" (Duration time) cộng dồn vào một ngày khác.

```java
import java.time.LocalDate;
import java.time.Period;

public class ContractExample {
    public static void main(String[] args) {
        LocalDate signDate = LocalDate.of(2026, 1, 1);
        
        // Tạo thời hạn hợp đồng: 1 năm 6 tháng
        Period contractLength = Period.of(1, 6, 0); 
        // Hoặc dùng Fluent API
        Period contractLength2 = Period.ofYears(1).plusMonths(6);
        
        // Tính ngày hết hạn hợp đồng
        LocalDate expireDate = signDate.plus(contractLength);
        System.out.println("Ngày hết hạn: " + expireDate);
        // Output: 2027-07-01
    }
}
```

---

## 4. Đặc Trưng Của Chuỗi In Ấn (ISO-8601)

Giống hệt `Duration`. Chuỗi In ấn của `Period` có dạng: **`P1Y6M15D`**
- Chữ **P** (Period) đứng đầu.
- **1Y**: 1 Year.
- **6M**: 6 Months.
- **15D**: 15 Days.

Nếu bạn viết `Period.parse("P3Y")`, hệ thống sẽ tự động hiểu bạn đang khởi tạo một khoảng thời gian 3 năm.

---

## 5. Interview Questions

**1. [Logic] Nếu tôi muốn tính xem "Từ hôm nay đến Tết Nguyên Đán còn bao nhiêu NGÀY (Tổng số ngày, ví dụ 150 ngày)". Tôi có nên dùng hàm `Period.between().getDays()` không?**
- **Giải thích**: 
Hoàn toàn KHÔNG THỂ DÙNG `getDays()` của `Period`.
- Hàm `Period.between(A, B)` sẽ phân tách kết quả theo logic Lịch: Nó bẻ nhỏ ra thành Từng Năm, sau đó Từng Tháng chẵn, rồi số Ngày DƯ RA.
- Ví dụ cách nhau 1 năm 1 tháng 5 ngày. Lệnh `getDays()` CHỈ TRẢ VỀ SỐ 5 (Phần dư ngày). Nó không gom 1 năm và 1 tháng kia thành ngày.
- **Để giải bài toán đếm TỔNG SỐ NGÀY:** Bạn PHẢI DÙNG Lớp Tiện Ích **`ChronoUnit.DAYS`**.
Cú pháp đúng: `long totalDays = ChronoUnit.DAYS.between(today, tetHoliday);` (Sẽ trả về 150 ngày).

---

## 6. References & Cross References
- **See Also**: [378-Duration.md](378-Duration.md), [373-LocalDate.md](373-LocalDate.md).
- **Concept**: Period, Date-based amount of time, ChronoUnit, Age calculation.
