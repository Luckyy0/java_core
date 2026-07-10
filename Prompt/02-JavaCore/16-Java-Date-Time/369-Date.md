```yaml
Difficulty: Easy
Prerequisites:
  - 368-Date-Time-History
Estimated Reading Time: 10 min
Estimated Practice Time: 5 min
Interview Frequency: Low
Production Importance: Medium (Vì vẫn còn rất nhiều API cũ dùng Date)
Java Version:
  - Java 1.0+
```

# 369 - Cổ Vật (java.util.Date) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mặc dù `java.util.Date` đã bị ruồng bỏ bởi Java 8, nhưng trong hệ sinh thái khổng lồ của Java (JDBC Database Drivers, các thư viện Legacy như Apache POI, hay bản thân các thư viện J2EE cũ), bạn vẫn phải đối mặt với nó hàng ngày.

Kết thúc bài học, bạn sẽ biết được cấu trúc cốt lõi ẩn bên trong `Date` (Thực chất nó chỉ là một con số Long), và cách "Tẩy rửa" cổ vật này sang Chuẩn Java 8 hiện đại an toàn nhất.

---

## 2. Bản Chất Thực Sự Của `Date`

Nếu bạn mở Source code của class `java.util.Date`, bạn sẽ bất ngờ khi thấy nó KHÔNG HỀ lưu ngày, tháng, hay năm nào cả. 
Tất cả những gì nó lưu là một biến duy nhất:
```java
private transient long fastTime;
```

Con số `long` này đại diện cho cái gì?
Nó chính là **Số mili-giây trôi qua kể từ Cột Mốc Kỷ Nguyên Unix (Unix Epoch): `01/01/1970 00:00:00 GMT`**.

Khi bạn gõ lệnh `System.out.println(new Date());`, hàm `toString()` của nó sẽ tự động lấy cái con số `long` đó, đối chiếu với Múi Giờ mặc định của Hệ Điều Hành (Ví dụ: GMT+7 Việt Nam), tính toán cộng trừ nhân chia lòi bản họng để in ra chuỗi có chữ Ngày, Tháng, Năm cho bạn xem.
Nghĩa là: Bản thân thằng `Date` KHÔNG BIẾT NÓ Ở MÚI GIỜ NÀO! Nó chỉ biết số mili-giây. Mọi sự khác biệt về hiển thị đều là do hàm in ấn sinh ra.

---

## 3. Các Hàm Gây Lú (Đã bị Deprecated)

Như đã đề cập ở Bài 368, các hàm của `Date` đã bị vạch mặt là thảm họa. Bạn KHÔNG ĐƯỢC PHÉP DÙNG các hàm sau, dù IDE vẫn gợi ý:
- `getYear()`: Không trả về 2026, mà trả về 126 (Do lấy 2026 - 1900).
- `getMonth()`: Không trả về Tháng 1, mà trả về số 0.
- `getDate()`: Trả về ngày trong tháng.
- `getDay()`: Trả về ngày trong tuần (Chủ nhật là 0, Thứ 2 là 1). Rất dễ nhầm với `getDate()`.

Vậy dùng `Date` để làm gì? Chỉ dùng nó làm **"Vật chứa trung gian"** (Container) chứa số Mili-giây để chuyền tay giữa các thư viện cũ.

---

## 4. Phép Cầu Hồn (Chuyển Đổi Sang Java 8)

Nếu bạn lấy được 1 Object `Date` từ thư viện Database cũ (Ví dụ: `ResultSet.getDate()`), HÃY LẬP TỨC chuyển nó sang API Java 8 (`Instant` hoặc `LocalDateTime`) để xử lý an toàn.

**Cách chuyển đổi vạn năng:**
Java 8 đã bí mật vá thêm một hàm tên là `toInstant()` vào class `Date` cũ kỹ.

```java
import java.util.Date;
import java.time.Instant;
import java.time.ZoneId;
import java.time.LocalDateTime;

public class DateLegacyConvert {
    public static void main(String[] args) {
        // 1. Nhận Date từ thư viện cổ đại
        Date oldDate = new Date(); 
        
        // 2. Chuyển thành Instant (Chuẩn Java 8 - Không phụ thuộc múi giờ)
        Instant instant = oldDate.toInstant();
        
        // 3. Đắp thêm Múi Giờ Việt Nam vào để ra Ngày Giờ Cụ Thể
        LocalDateTime modernDateTime = LocalDateTime.ofInstant(
                instant, 
                ZoneId.of("Asia/Ho_Chi_Minh") // Bắt buộc phải cung cấp Múi giờ
        );
        
        System.out.println("Cổ vật Date: " + oldDate);
        System.out.println("Khối Instant: " + instant);
        System.out.println("Hiện đại LocalDateTime: " + modernDateTime);
    }
}
```

---

## 5. Interview Questions

**1. [Bản chất] Khi lưu ngày tháng vào Database MySQL (Kiểu cột là DATETIME), Database lưu giá trị gì? Khi gọi hàm `ResultSet.getDate()`, chuyện gì xảy ra dưới nền?**
- **Giải thích**: 
Tùy vào chuẩn của CSDL. Thông thường CSDL lưu Timestamp (Chính là con số Milliseconds từ 1970). 
Khi Java kết nối bằng JDBC Driver, Driver sẽ lôi con số Milliseconds đó lên, và khởi tạo một Object `java.util.Date` (Hoặc `java.sql.Date`) bằng Constructor có chứa con số đó: `new Date(milliseconds)`. 
Bản chất của mọi phép biến đổi qua lại giữa Hệ thống A và Hệ thống B về thời gian ĐỀU NẰM Ở VIỆC chuyền tay nhau con số Milliseconds (Hoặc Unix Time tính bằng giây). Con số này là sự thật tuyệt đối không bị ảnh hưởng bởi Múi giờ, Mùa Hè/Mùa Đông (Daylight Saving Time), hay Năm nhuận.

---

## 6. References & Cross References
- **See Also**: [368-Date-Time-History.md](368-Date-Time-History.md), [377-Instant.md](377-Instant.md).
- **Concept**: java.util.Date, Unix Epoch, Milliseconds Time, Legacy Migration.
