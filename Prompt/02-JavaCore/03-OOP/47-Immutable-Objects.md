# 47 - Đối tượng Bất biến (Immutable Objects)

## 1. Purpose

Có một câu nói nổi tiếng trong giới Lập trình: *"Sự thay đổi trạng thái chính là cội nguồn của mọi tội lỗi (Bugs)"*. 
Giả sử bạn truyền một đối tượng `User` cho 5 hàm khác nhau xử lý. Đột nhiên một hàm nào đó táy máy gọi `user.setRole("Admin")`. Lập tức 4 hàm còn lại văng lỗi bảo mật. Rất khó để truy vết xem đứa nào đã sửa dữ liệu của mình!
Giải pháp hoàn hảo nhất: Thiết kế đối tượng ở dạng **Bất biến (Immutable)**. Sinh ra như thế nào thì chết đi y hệt như vậy, KHÔNG AI CÓ THỂ SỬA ĐƯỢC. Chương này giúp bạn nắm vững nghệ thuật tạo ra các Immutable Objects - kỹ năng của các Senior Developers.

## 2. Prerequisite

- Đã đọc `38-Encapsulation.md` (Hiểu về Đóng gói và Access modifiers).
- Đã đọc `46-Clone.md` (Hiểu về Rủi ro khi chia sẻ tham chiếu bộ nhớ).

## 3. Overview

**Lợi ích khổng lồ của sự Bất biến:**
1. **Thread-safe (An toàn đa luồng):** Vì không thể sửa, nên 100 luồng (Threads) có xài chung một Object thì cũng không bao giờ xảy ra hiện tượng "Giành giật, dẫm chân lên nhau" (Race condition). Không cần dùng lệnh khóa (Lock) rườm rà.
2. **An toàn bảo mật:** Truyền Object đi khắp hệ thống mà không sợ bị hàm khác lén lút sửa đổi dữ liệu.
3. Cực kỳ lý tưởng để làm Khóa (Key) trong `HashMap` hoặc `HashSet`. (Như đã học ở Bài 45, nếu Key bị đổi giá trị, mã Hash bị đổi, Map sẽ bị hỏng).

Đó là lý do các Class kinh điển nhất của Java như `String`, `Integer`, `Double`, `LocalDate` đều được Oracle thiết kế thành Bất biến 100%.

## 4. Core Concept

**5 BƯỚC THẦN THÁNH ĐỂ TẠO IMMUTABLE CLASS:**
1. Đánh dấu Class là `final` (Để không thằng nào có thể kế thừa và thay đổi hành vi).
2. Đánh dấu TẤT CẢ các thuộc tính là `private final` (Bảo mật tuyệt đối, gán 1 lần là khóa).
3. KHÔNG BAO GIỜ viết các hàm `Setter` (Không cho phép đổi giá trị).
4. Ép buộc truyền tất cả giá trị thông qua `Constructor` (Hàm khởi tạo).
5. **(Quan trọng nhất):** Thực hiện "Sao chép phòng thủ" (Defensive Copy) đối với các biến Tham chiếu có khả năng biến đổi (Ví dụ: `Date`, `ArrayList`).

## 5. Internal Mechanism

Bất biến không có nghĩa là giá trị không bao giờ thay đổi được ở góc độ phần mềm. Bất biến nghĩa là: **Nếu bạn muốn có một giá trị mới, bạn PHẢI ĐẬP BỎ Object cũ và XÂY LÊN một Object MỚI HOÀN TOÀN.**
Ví dụ về String: `String s = "Hello"; s = s + " World";`
Bản chất chữ "Hello" trên thanh RAM không bao giờ biến thành "Hello World". JVM đi tạo một chữ "Hello World" mới tinh trên Heap, sau đó nối sợi dây tham chiếu `s` trỏ vào cái mới, và bỏ mặc chữ "Hello" cũ làm rác.

## 6. Example

**Thiết kế một Immutable Class chuẩn mực:**

```java
import java.util.ArrayList;
import java.util.List;

// Bước 1: Class final
public final class ImmutableStudent {
    // Bước 2: Thuộc tính private final
    private final String name;
    private final List<String> subjects; // Cạm bẫy nằm ở cái List này!

    // Bước 4: Khởi tạo qua Constructor
    public ImmutableStudent(String name, List<String> subjects) {
        this.name = name;
        
        // Bước 5a: Sao chép phòng thủ ĐẦU VÀO
        // Cực kỳ quan trọng: Phải tự tạo List mới và copy dữ liệu vào.
        // Đừng bao giờ viết this.subjects = subjects; vì người ngoài có thể giữ remote của cái List đó!
        this.subjects = new ArrayList<>(subjects);
    }

    // Bước 3: Chỉ có Getter, tuyệt đối KHÔNG có Setter
    public String getName() {
        return name;
    }

    public List<String> getSubjects() {
        // Bước 5b: Sao chép phòng thủ ĐẦU RA
        // Đừng bao giờ return this.subjects; 
        // Phải trả về một bản copy mới để không ai chọc được vào List thật bên trong.
        return new ArrayList<>(this.subjects);
    }
}
```

## 7. Common Mistakes

**Ảo tưởng sức mạnh với `final`:**
Lập trình viên thường nghĩ: *"Tôi dùng biến `private final List<String> roles;` và chỉ có hàm `getRoles()`, thế là bất biến rồi!"*
```java
// CODE BỊ RÒ RỈ:
public List<String> getRoles() { return this.roles; }
```
SỰ THẬT: Chữ `final` trên cái List chỉ có nghĩa là: Bạn không được quyền thay thế bằng một cái List khác (`roles = new ArrayList()`). Nhưng bạn HOÀN TOÀN CÓ THỂ chêm thêm phần tử vào List đó!
Người dùng gọi: `student.getRoles().add("HACKER");`. 
Vậy là cái List bên trong của bạn đã bị sửa (Mutated)! Tính đóng gói và bất biến bị phá vỡ nát bét. BẮT BUỘC phải dùng Defensive Copy (Mục 5) để trả về một bản Copy, hoặc dùng `Collections.unmodifiableList()`.

## 8. Edge Cases

- **Kỷ nguyên mới với Java `Record`:**
  Từ Java 14, Oracle thấu hiểu nỗi khổ của lập trình viên khi phải gõ hàng chục dòng code Boilerplate (như Constructor, Getter, Copy, Equals, HashCode) chỉ để tạo ra một đối tượng lưu trữ dữ liệu.
  Java tung ra vũ khí **`record`**. Chỉ với 1 dòng code, Trình biên dịch tự động sinh ra một Immutable Class hoàn hảo phía sau hậu trường.
  `public record Student(String name, int age) {}`
  Tuy nhiên, `record` mặc định KHÔNG thực hiện Defensive Copy cho các mảng hay danh sách. Bạn vẫn phải tự định nghĩa lại Constructor của Record nếu bên trong chứa List.

## 9. Performance Consideration

(Đã phân tích ở Mục 5).
Ưu điểm: Zero chi phí đồng bộ luồng (Thread synchronization).
Nhược điểm chí mạng: Tạo ra rác vô tội vạ. 
Ví dụ kinh điển: Viết vòng lặp 10,000 lần để nối chuỗi (`str += "a"`). Vì String bất biến, nó sinh ra 10,000 cái String rác trên RAM, ép Garbage Collector chạy kiệt sức. 
*Giải pháp:* Trong những tình huống cần thao tác đổi dữ liệu liên tục, HÃY DÙNG CÁC LỚP KHÔNG BẤT BIẾN (Mutable Classes) như `StringBuilder` (đối với chuỗi) thay vì dùng Immutable.

## 10. Best Practices

- Luôn coi việc biến mọi class chứa dữ liệu (DTO/Model) thành Immutable là **MẶC ĐỊNH**. Chỉ mở tính năng chỉnh sửa (Thêm Setter) khi thực sự có yêu cầu bắt buộc phải sửa đổi dữ liệu (như các lớp Entity ánh xạ vào Database trong Hibernate). Hệ thống của bạn sẽ giảm được 99% bugs về tranh chấp dữ liệu ngầm.

## 11. Interview Questions

1. **Chuỗi (`String`) trong Java có phải là đối tượng bất biến không? Tại sao Java lại thiết kế String như vậy?**
   *Gợi ý:* CÓ. Để String an toàn trong đa luồng, dùng làm Key chuẩn xác cho HashMap, và cho phép kỹ thuật "String Pool" hoạt động (tái sử dụng các chuỗi giống nhau để tiết kiệm RAM). Nếu String đổi được giá trị, String Pool sẽ hỗn loạn.
2. **Làm thế nào để xây dựng một Immutable Class chứa một thuộc tính là đối tượng `Date`?**
   *Gợi ý:* Phải khai báo `Date` là `private final`. Ở Constructor, phải clone (hoặc dùng `new Date(date.getTime())`) biến đầu vào. Ở Getter, phải clone biến `Date` gốc để ném ra một bản sao. Tuyệt đối không trả tham chiếu thật. (Lưu ý: Trong Java mới, hãy dùng `LocalDate` vì nó mặc định là Immutable, không cần phải sao chép phòng thủ nữa).

## 12. Exercises

1. Hãy tự viết một Immutable Class `Address` (Chứa `street`, `city`).
2. Viết Immutable Class `Person` chứa tên và một đối tượng `Address` ở trên.
3. Ở class `Main`, tạo `Address`, truyền vào `Person`. Sau đó cố tình dùng biến `Address` ban đầu để sửa tên thành phố (Bằng hàm setter của Address). Kiểm tra xem thành phố bên trong `Person` có bị đổi theo không? (Nếu bạn làm đúng kỹ thuật Copy, Person sẽ vẫn an toàn).

## 13. References

- [Effective Java by Joshua Bloch - Item 17: Minimize mutability](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Baeldung - Immutable Objects in Java](https://www.baeldung.com/java-immutable-object)
