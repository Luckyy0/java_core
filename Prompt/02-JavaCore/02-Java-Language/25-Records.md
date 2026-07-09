# 05 - Lớp bản ghi (Record)

## 1. Purpose

Chương này giới thiệu `record` - một tính năng mang tính cách mạng được giới thiệu từ Java 14. 
Mục tiêu là giúp bạn rũ bỏ nỗi ám ảnh Boilerplate code (Code rườm rà) khi tạo các Data Transfer Object (DTO). Bạn sẽ học cách định nghĩa một DTO hoàn chỉnh, an toàn và bất biến (Immutable) chỉ bằng **đúng một dòng code**, đồng thời hiểu sâu về cơ chế dịch ngầm của trình biên dịch đối với từ khóa này.

## 2. Prerequisite

- Đã nắm vững các khái niệm cơ bản về Class: Getter, Setter, Constructors.
- Hiểu ý nghĩa của 3 hàm thần thánh trong `java.lang.Object`: `equals()`, `hashCode()`, và `toString()`.

## 3. Overview

Trong Java cổ điển (trước 14), nếu bạn muốn tạo một Class đơn giản chỉ để mang dữ liệu từ nơi này sang nơi khác (Data Transfer Object - DTO), ví dụ một `UserDto` chứa `name` và `age`, bạn sẽ phải gõ một đống code rác:
- Khai báo các thuộc tính `private`.
- Sinh ra Constructor.
- Sinh ra các hàm `get()`, `set()`.
- Tự tay Override các hàm `equals()`, `hashCode()`, `toString()` để phục vụ việc so sánh và log dữ liệu.
Tổng cộng mất khoảng 40 dòng code cho một class "ngớ ngẩn". Mặc dù có thư viện Lombok (`@Data`, `@Value`) cứu cánh, nhưng nó vẫn là thư viện bên thứ 3.
Và rồi, Java 14 tung ra **`record`**. Nó biến 40 dòng code đó thành đúng 1 dòng duy nhất!

## 4. Core Concept

### Cú pháp thần thánh
Khai báo một Record cực kỳ đơn giản:
```java
public record UserDto(String name, int age) {}
```
Chỉ với cú pháp trên, Trình biên dịch (Compiler) tự động tặng cho bạn:
1. Các thuộc tính (fields) được đánh dấu là `private final`.
2. Một Constructor nhận đầy đủ tham số (All-args constructor).
3. Các hàm Getter (Lưu ý: Getter của Record KHÔNG CÓ chữ `get`. Hàm tên là `name()` và `age()`).
4. **Không có hàm Setter**. (Vì mọi thứ là `final`). Record là Bất biến (Immutable) 100%.
5. Cài đặt chuẩn xác và tối ưu nhất cho 3 hàm `equals()`, `hashCode()`, `toString()`.

## 5. Internal Mechanism

Dưới gầm xe, từ khóa `record` không phải là một cấu trúc dữ liệu gì ma thuật hay xa lạ ở tầng JVM.
Giống như `enum`, khi trình biên dịch thấy từ khóa `record`, nó sẽ tự động biên dịch đoạn code của bạn thành một Class thông thường, được đóng dấu `final`, và kế thừa ngầm từ lớp trừu tượng `java.lang.Record`.
Việc kế thừa ngầm này giải thích 2 điều:
- Bạn **KHÔNG THỂ** cho Record `extends` một Class khác (Vì nó đã extends lớp `Record`).
- Tuy nhiên, Record hoàn toàn có thể `implements` các Interface bình thường.

## 6. Example

Sức mạnh của **Compact Constructor** (Hàm khởi tạo rút gọn):
Dù Record đã tự sinh Constructor, đôi khi bạn cần Validate (kiểm tra) dữ liệu đầu vào. Record hỗ trợ cú pháp Compact Constructor không cần viết lại danh sách tham số.

```java
public record ProductDto(String id, String name, double price) {
    
    // Compact Constructor: Rất gọn gàng
    public ProductDto {
        if (price < 0) {
            throw new IllegalArgumentException("Giá sản phẩm không được âm!");
        }
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Tên sản phẩm không được rỗng!");
        }
        // Ở cuối hàm này, Trình biên dịch sẽ tự động chèn thêm đoạn code:
        // this.id = id; this.name = name; this.price = price;
    }
    
    // Bạn vẫn có thể thêm các hàm logic phụ trợ
    public String getDisplayName() {
        return id + " - " + name;
    }
}
```

## 7. Common Mistakes

- **Cố gắng thay đổi (mutate) dữ liệu bên trong Record:**
  ```java
  ProductDto p = new ProductDto("P01", "Laptop", 1000);
  p.price = 2000; // LỖI COMPILE! Field là final.
  p.setPrice(2000); // LỖI COMPILE! Record không sinh ra Setter.
  ```
  *Bản chất:* Record sinh ra để làm Data Carrier (Kẻ mang dữ liệu). Dữ liệu này chỉ đọc (Read-only). Nếu muốn đổi giá, bạn bắt buộc phải `new` một Record mới.

## 8. Edge Cases

- **Local Record (Record cục bộ):**
  Một tính năng rất ngầu của Record là bạn có thể khai báo nó "bên trong lòng" của một Hàm (Method) để tạo ra các cấu trúc dữ liệu dùng một lần (Throwaway data structures) cực kỳ nhanh chóng.
  ```java
  public void processScores(List<Student> students) {
      // Khai báo ngay trong hàm!
      record TopStudent(String name, int score) {} 
      
      List<TopStudent> tops = students.stream()
          .filter(s -> s.getScore() > 90)
          .map(s -> new TopStudent(s.getName(), s.getScore()))
          .toList();
  }
  ```

## 9. Performance Consideration

Có thể bạn nghĩ dùng Lombok (`@Data` / `@Value`) cũng gọn ngang ngửa Record, tại sao phải đổi?
Xét về hiệu năng, mã Bytecode do Record sinh ra (đặc biệt là các hàm `equals` và `hashCode`) sử dụng lệnh `InvokeDynamic` - một kỹ thuật tối ưu hóa siêu việt ở mức JVM. Nhờ vậy, `equals` và `hashCode` của Record chạy mượt mà và nhanh hơn đáng kể so với mã Bytecode cồng kềnh do Lombok hay IDE tự động sinh (generate) ra.

## 10. Best Practices

- **Dùng Record cho DTO và Response:** Ở các dự án Java 17+, hãy mạnh dạn loại bỏ `@Data` của Lombok ở các class Response API và thay bằng `record`. Mã nguồn sẽ chuẩn mực và an toàn tuyệt đối.
- **TUYỆT ĐỐI KHÔNG dùng Record cho JPA Entity (Hibernate):** 
  Các Framework ORM như Hibernate thiết kế dựa trên nguyên lý: Dùng Reflection gọi No-Args Constructor (Constructor rỗng) để tạo Object, sau đó gọi các hàm Setter để nhét dữ liệu từ Database vào. Record không có Setter và mọi field đều final, do đó nó xung đột hoàn toàn với kiến trúc của JPA/Hibernate Entity.

## 11. Interview Questions

1. **Sự khác biệt cốt lõi giữa `record` và `class` thông thường trong Java?**
   *Gợi ý:* `record` là lớp bất biến (immutable), mọi thuộc tính mặc định là `private final`. Nó tự động sinh Constructor, Getter (không có chữ get), equals, hashCode, toString. Kế thừa từ `java.lang.Record`.
2. **Compact Constructor trong Record khác gì với Constructor thông thường?**
   *Gợi ý:* Nó không yêu cầu khai báo lại danh sách tham số. Mục đích chính của nó là để chèn thêm các đoạn code Validation (kiểm tra tính hợp lệ) trước khi các thuộc tính thực sự được gán giá trị ở cuối hàm.
3. **Tại sao không thể dùng `record` để định nghĩa các Entity trong Hibernate?**
   *Gợi ý:* Vì Hibernate (JPA specification) bắt buộc một Entity phải có Constructor không tham số (No-args constructor) và các thuộc tính phải thay đổi được (Mutable / Có Setter) để Framework có thể Reflection và ánh xạ dữ liệu. Record bất biến nên không thỏa mãn.

## 12. Exercises

**Làm quen với Record:**
1. Hãy tạo một `record Point(int x, int y) {}`.
2. Khởi tạo hai điểm: `Point p1 = new Point(10, 20);` và `Point p2 = new Point(10, 20);`.
3. In ra màn hình hàm `p1.toString()`. Hãy xem kết quả nó tự định dạng đẹp đẽ như thế nào.
4. In ra màn hình kết quả của phép so sánh `p1.equals(p2)`. Kết quả sẽ là `true` mặc dù bạn chưa hề viết bất kỳ dòng code so sánh nào! Đó là phép màu của Record.

## 13. References

- [JEP 395: Records](https://openjdk.org/jeps/395)
- [Baeldung - Java 14 Record Keyword](https://www.baeldung.com/java-record-keyword)
