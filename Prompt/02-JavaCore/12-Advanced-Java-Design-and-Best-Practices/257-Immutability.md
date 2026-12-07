```yaml
Difficulty: Medium
Prerequisites:
  - 178-Thread-Safety-Issues
  - 02-OOP-Concepts
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: High (Tại sao String lại immutable? Làm sao tạo class immutable?)
Production Importance: High (Chìa khóa để viết code Concurrency không bị bug)
Java Version:
  - All versions
```

# 257 - Lời Thề Bất Biến (Immutability) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong thế giới lập trình đa luồng (Multi-threading), trạng thái có thể thay đổi (Mutable State) là cội nguồn của mọi tội lỗi (Race Condition, Deadlock).

**Immutability (Tính bất biến)** là một kỹ thuật thiết kế mà ở đó: Khi một đối tượng đã được sinh ra, trạng thái (dữ liệu) của nó **VĨNH VIỄN KHÔNG THỂ BỊ THAY ĐỔI**. Bất kỳ thao tác nào muốn thay đổi dữ liệu đều phải tạo ra một đối tượng hoàn toàn mới.

Kết thúc bài học, bạn sẽ hiểu tại sao `String` trong Java lại thiết kế bất biến, lợi ích to lớn của Immutability, và 5 quy tắc vàng để tự thiết kế một lớp Bất biến chuẩn mực.

---

## 2. Quyền Năng Của Sự Bất Biến

Tại sao phải cực khổ tạo ra các đối tượng không thể thay đổi?
1. **Thread-Safe mặc định:** Hàng trăm Thread có thể cùng đọc một đối tượng Immutable mà không bao giờ cần dùng `synchronized` hay `Lock`. Không có ai sửa nó thì làm gì có xung đột (Race Condition)?
2. **Bảo mật & An toàn:** Nếu bạn truyền một object vào hàm của thư viện bên thứ 3, bạn không sợ họ lén sửa dữ liệu của bạn (Pass by value of reference).
3. **Hoàn hảo để làm Key cho HashMap:** Key của `HashMap` dựa vào hàm `hashCode()`. Nếu object bị đổi dữ liệu sau khi đưa vào Map, `hashCode` đổi theo → Object đó vĩnh viễn bị kẹt (lost) trong Map!
4. **Dễ dàng Cache (Flyweight Pattern):** Vì không thể thay đổi, JVM có thể tái sử dụng chúng thoải mái (Ví dụ: String Pool, Integer Cache).

*Ví dụ kinh điển:* Lớp `String`, lớp `Integer`, `BigDecimal`, `LocalDate`.

---

## 3. 5 Quy Tắc Vàng Để Thiết Kế Lớp Bất Biến

Đừng nghĩ chỉ cần bỏ hết các hàm `setter` là class của bạn đã Immutable! Hãy tuân theo 5 quy tắc chặt chẽ từ sách Effective Java:

**Quy tắc 1: Không cung cấp bất kỳ phương thức nào có thể thay đổi trạng thái (Mutators/Setters).**
Thay vì `obj.setX(10)`, hãy viết `obj = obj.withX(10)` (trả về đối tượng mới).

**Quy tắc 2: Đảm bảo lớp không thể bị kế thừa (Dùng từ khóa `final` cho class).**
Nếu cho phép kế thừa, lớp con ác ý có thể Override các getter và trả về giá trị thay đổi ngẫu nhiên, phá vỡ tính bất biến.

**Quy tắc 3: Làm cho TẤT CẢ các trường (fields) thành `final`.**
Ép buộc dữ liệu phải được khởi tạo duy nhất 1 lần trong Constructor và JVM sẽ đảm bảo tính hiển thị (Visibility) an toàn cho Multi-threading.

**Quy tắc 4: Làm cho TẤT CẢ các trường thành `private`.**
Ngăn chặn client bên ngoài truy cập trực tiếp.

**Quy tắc 5: Đảm bảo quyền truy cập độc quyền vào các thành phần có thể thay đổi (Mutable components).**
Nếu class của bạn chứa một biến mảng (`int[]`) hoặc `Date` (bản chất là mutable), bạn **KHÔNG ĐƯỢC** trả về trực tiếp mảng/Date đó trong getter. Phải trả về bản sao (Defensive Copy - Chi tiết bài 258).

---

## 4. Hiện Thực Bằng Java Code

### Code Vi Phạm Tính Bất Biến (Lỗi Nghiệp Dư)
```java
// Tưởng là Immutable nhưng không phải!
public final class Student {
    private final String name;
    private final List<String> subjects; // List là mutable!
    
    public Student(String name, List<String> subjects) {
        this.name = name;
        this.subjects = subjects;
    }
    
    public List<String> getSubjects() {
        return subjects; // RÒ RỈ!
    }
}

// Hacker khai thác:
List<String> list = new ArrayList<>();
list.add("Math");
Student s = new Student("Bob", list);

list.add("Hack!"); // Trạng thái của s BỊ ĐỔI!
s.getSubjects().add("Hack 2!"); // Trạng thái của s LẠI BỊ ĐỔI!
```

### Code Tuân Thủ Chuẩn Mực (Deep Copy)
```java
public final class Student {
    private final String name;
    private final List<String> subjects;
    
    public Student(String name, List<String> subjects) {
        this.name = name;
        // 1. Phải copy danh sách đầu vào
        this.subjects = new ArrayList<>(subjects); 
    }
    
    public List<String> getSubjects() {
        // 2. Phải trả về danh sách không thể sửa đổi (Unmodifiable)
        return Collections.unmodifiableList(subjects); 
    }
    
    // Hàm thay đổi trạng thái sẽ TRẢ VỀ ĐỐI TƯỢNG MỚI
    public Student withNewSubject(String subject) {
        List<String> newSubjects = new ArrayList<>(this.subjects);
        newSubjects.add(subject);
        return new Student(this.name, newSubjects);
    }
}
```

---

## 5. Interview Questions

**1. [Lý Thuyết] Tại sao trong Java, các lớp Wrapper như `Integer`, `Double` và lớp `String` lại được thiết kế là Bất biến (Immutable)?**
- **Giải thích**: Có 3 lý do cốt lõi: 
  (1) **Bảo mật**: String thường được dùng để lưu trữ Password, Database URL, Network port. Nếu nó có thể bị thay đổi sau khi vượt qua hàm kiểm tra bảo mật (validation), hệ thống sẽ bị hack. 
  (2) **Đa luồng**: Các dữ liệu nguyên thủy (primitive) được dùng chung khắp nơi trong ứng dụng đa luồng. Tính bất biến giúp chúng an toàn tuyệt đối mà không cần đồng bộ hóa (synchronization).
  (3) **Hiệu năng & Pooling**: Nhờ bất biến, JVM có thể tự tin tái sử dụng chúng (String Pool, Integer Cache -128 đến 127) giúp tiết kiệm cực nhiều RAM thay vì phải liên tục tạo object mới.

**2. [Mã Nguồn] Bạn định nghĩa một class Bất biến, các trường đều là `private final`. Vậy tại sao quy tắc số 2 lại bắt buộc phải thêm chữ `final` vào khóa khai báo Class (`public final class`)?**
- **Giải thích**: Nếu không đánh dấu Class là `final`, người khác có thể tạo một lớp con (Subclass) kế thừa từ lớp của bạn. Mặc dù họ không thể sửa các biến `private final` của lớp cha, nhưng họ có thể **Override các hàm Getter**. 
Ví dụ: Lớp con override `public int getBalance() { return new Random().nextInt(); }`. Lúc này, nếu ai đó truyền đối tượng lớp con vào một hàm đang mong đợi đối tượng lớp cha (Tính đa hình), tính bất biến đã bị phá vỡ hoàn toàn trong mắt client sử dụng, gây lỗi logic nghiêm trọng. Việc `final` class đảm bảo hành vi của class là "không thể bị làm giả".

---

## 6. References & Cross References
- **See Also**: [258-Defensive-Copying.md](258-Defensive-Copying.md), [135-String-Pool.md](../02-Java-Language/18-Strings.md)
- **Concept**: Thread-Safety, Effective Java Item 17.
