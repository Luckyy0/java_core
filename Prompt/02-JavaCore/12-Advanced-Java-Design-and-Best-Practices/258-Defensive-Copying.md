```yaml
Difficulty: Medium
Prerequisites:
  - 257-Immutability
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường nằm trong chuỗi câu hỏi về Immutability)
Production Importance: High (Ngăn chặn lỗi bảo mật TOCTOU và Data Leakage)
Java Version:
  - All versions
```

# 258 - Lá Chắn Phòng Thủ (Defensive Copying) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

"Hãy coi mọi Client (người gọi code của bạn) đều là hacker muốn phá hoại hệ thống của bạn". 
Đó là tư duy cốt lõi của **Defensive Programming (Lập trình phòng thủ)**.

Trong Java, kể cả khi bạn đánh dấu một biến là `private final`, nếu biến đó trỏ đến một đối tượng có thể thay đổi trạng thái (Mutable - như `Date`, `ArrayList`, `int[]`), hacker bên ngoài vẫn có thể can thiệp và bóp méo dữ liệu bên trong lớp của bạn. 

Kết thúc bài học, bạn sẽ hiểu cơ chế phòng thủ bằng **Defensive Copying (Sao chép phòng thủ)**, phân biệt Deep Copy và Shallow Copy, và cách chống lại lỗ hổng bảo mật kinh điển TOCTOU.

---

## 2. Kẻ Xâm Nhập: Truyền Tham Chiếu (Pass by Reference Value)

Xét lớp `Period` lưu trữ khoảng thời gian.
```java
public final class Period {
    private final Date start;
    private final Date end;
    
    public Period(Date start, Date end) {
        if (start.after(end)) throw new IllegalArgumentException("Start > End");
        this.start = start;
        this.end = end;
    }
    
    public Date getStart() { return start; }
    public Date getEnd() { return end; }
}
```
Trông có vẻ bất biến? KHÔNG HỀ! Lớp `java.util.Date` là một lớp **Mutable (Có thể thay đổi)**.

**Hacker tấn công qua Constructor:**
```java
Date start = new Date();
Date end = new Date();
Period p = new Period(start, end);

// Bypass validation: Thay đổi Date SAU KHI đã đưa vào Period
end.setYear(78); // Lỗi logic: Lúc này Start lại > End bên trong đối tượng p!
```

**Hacker tấn công qua Getter:**
```java
Period p = new Period(new Date(), new Date());
// Lấy cái reference nội bộ ra, rồi sửa nó!
p.getEnd().setYear(78); 
```

---

## 3. Lên Kế Hoạch Phòng Thủ: Defensive Copying

Quy tắc sinh tồn: **Nếu class của bạn chứa đối tượng Mutable, hãy COPY nó ở 2 cửa ra-vào.**

### Cửa số 1: Constructor (Đầu vào)
Đừng bao giờ lưu trực tiếp tham chiếu từ Client truyền vào. Hãy `clone` hoặc tạo `new` để tạo ra một bản sao (Copy) không dính dáng gì tới bản gốc.

```java
public Period(Date start, Date end) {
    // 1. SAO CHÉP PHÒNG THỦ NGAY LẬP TỨC
    this.start = new Date(start.getTime());
    this.end = new Date(end.getTime());
    
    // 2. Validate trên BẢN SAO (Cực kì quan trọng để chống TOCTOU)
    if (this.start.after(this.end)) {
        throw new IllegalArgumentException();
    }
}
```

### Cửa số 2: Getters (Đầu ra)
Đừng bao giờ trả về tham chiếu nội bộ. Hãy trả về bản sao.
```java
public Date getStart() {
    return new Date(start.getTime()); // Trả về bản sao
}
```

**Mẹo Java hiện đại:**
Hãy vứt class `Date` cũ kĩ vào sọt rác. Từ Java 8, hãy dùng `Instant`, `LocalDateTime`, `ZonedDateTime`. Chúng đều là **Immutable**. Nếu bạn dùng `Instant`, bạn KHÔNG CẦN phải Defensive Copy nữa!

---

## 4. Lỗ Hổng Bảo Mật TOCTOU (Time-Of-Check To Time-Of-Use)

Trong đoạn code Constructor sửa lỗi ở trên, tại sao lại phải **Copy TRƯỚC, Validate SAU**?

Hãy xem kịch bản nếu bạn làm ngược lại (Validate trước, Copy sau):
```java
public Period(Date start, Date end) {
    if (start.after(end)) throw new Exception(); // LỖI BẢO MẬT Ở ĐÂY
    this.start = new Date(start.getTime());
    this.end = new Date(end.getTime());
}
```

Trong môi trường Đa luồng (Multi-threading):
- Luồng 1 (Valid) truyền tham số vào `if (start.after(end))` -> Hợp lệ, đi tiếp.
- ***CONTEXT SWITCH (CPU chuyển luồng)***
- Luồng 2 (Hacker) từ bên ngoài gọi hàm `end.setYear(...)` biến nó thành KHÔNG HỢP LỆ.
- Luồng 1 lấy lại quyền chạy CPU, thực hiện lệnh `new Date(end.getTime())`. Lúc này nó đã copy một giá trị ĐÃ BỊ HACK (Không hợp lệ).

Lỗ hổng này gọi là **TOCTOU (Time-Of-Check To Time-Of-Use)**. Thời điểm Kiểm tra (Check) và Thời điểm Sử dụng (Use) lệch nhau một phần nghìn giây, đủ để hacker chen ngang.
-> Quy tắc bất di bất dịch: **Copy trước (chuyển nó thành tài sản an toàn của riêng mình), rồi mới Validate trên bản copy đó.**

---

## 5. Defensive Copying Cho Collection (List, Set, Map)

Nếu class của bạn trả về một `List`, làm sao để copy?
```java
// Java 9 trở xuống
public List<String> getTags() {
    // Trả về một vỏ bọc (Wrapper) ngăn chặn gọi hàm add()/remove()
    return Collections.unmodifiableList(this.tags);
}

// Java 10 trở lên (Khuyên dùng)
public List<String> getTags() {
    // Trả về một Unmodifiable List thực sự, clone dữ liệu
    return List.copyOf(this.tags); 
}
```

---

## 6. Interview Questions

**1. [Thực chiến] Bạn dùng Defensive Copying bằng cách gọi hàm `clone()` của đối tượng được truyền vào thông qua tham số. Điều này có an toàn không? Tại sao sách Effective Java lại cấm việc dùng `clone()` trên đối số (parameter) của các class mà bạn không tin tưởng?**
- **Giải thích**: KHÔNG AN TOÀN. Nếu đối số đó là một lớp `T` có thể bị kế thừa (non-final), hacker có thể tạo một lớp con ác ý `HackerT extends T`, và Override hàm `clone()`. Hàm `clone()` ác ý này không chịu trả về một bản copy hoàn toàn mới, mà nó chỉ giả vờ copy và bí mật lưu lại cái tham chiếu nội bộ đó vào một mảng tĩnh (static array) để hacker gọi ra sửa đổi sau này. Vì vậy, để sao chép tham số từ bên ngoài truyền vào, hãy luôn gọi **Constructor (ví dụ `new Date(d.getTime())`) hoặc các phương thức Factory tĩnh** thay vì tin tưởng hàm `clone()` của đối tượng đó.

**2. [Mã Nguồn] Tại sao lớp `String` không cần đến cơ chế Defensive Copying khi truyền qua lại giữa các hàm?**
- **Giải thích**: Bởi vì `String` trong Java là lớp **Immutable (Bất biến)** hoàn toàn và được đánh dấu là `final` (Không thể kế thừa để tạo lớp con mạo danh). Do trạng thái bên trong của nó không bao giờ có thể bị sửa đổi, việc chia sẻ cùng một tham chiếu `String` cho hàng trăm Client hay hàng nghìn Thread là hoàn toàn an toàn (Thread-safe by default). Do đó, không cần lãng phí bộ nhớ để tạo bản sao.

---

## 7. References & Cross References
- **See Also**: [257-Immutability.md](257-Immutability.md)
- **Books**: Effective Java (Item 50: Make defensive copies when needed).
