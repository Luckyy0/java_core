# 30 - Khớp mẫu (Pattern Matching)

## 1. Purpose

Một trong những "Nghi thức" nhàm chán nhất của lập trình viên Java trong suốt 25 năm qua là: Kiểm tra kiểu dữ liệu của một Object (bằng `instanceof`), sau đó phải tự tay viết thêm một dòng code **Ép kiểu (Casting)** để sử dụng Object đó.
Từ **Java 16** (cho `instanceof`) và **Java 21** (cho `switch`), tính năng **Pattern Matching** (Khớp mẫu) ra đời, giúp kết hợp 2 bước "Kiểm tra" và "Ép kiểu" làm một. Nó loại bỏ hoàn toàn các dòng lệnh casting dư thừa, giúp mã nguồn trở nên thanh thoát hơn bao giờ hết.

## 2. Prerequisite

- Đã đọc `20-Type-Casting.md` (Hiểu về ép kiểu tường minh `(String) obj`).
- Đã đọc `29-Switch-Expression.md`.

## 3. Overview

**Nỗi đau cũ:**
```java
if (obj instanceof String) {
    // Phải tốn 1 dòng để ép kiểu. Chữ String lặp lại 3 lần!
    String s = (String) obj; 
    System.out.println(s.toUpperCase());
}
```

**Sự thanh lịch mới (Pattern Matching for `instanceof`):**
```java
if (obj instanceof String s) { // Khai báo luôn biến 's' ở đây
    System.out.println(s.toUpperCase()); // Sẵn sàng sử dụng 's'
}
```

## 4. Core Concept

**1. Khớp mẫu cho `instanceof` (Java 16):**
Cú pháp: `if (variable instanceof Type patternVar)`. 
Nếu `variable` đúng là kiểu `Type`, Java sẽ tự động ép kiểu và gán thẳng nó vào biến `patternVar`. Bạn có thể lấy biến `patternVar` ra xài ngay lập tức.

**2. Khớp mẫu cho `switch` (Java 21):**
Đây là cuộc cách mạng thực sự. Lệnh `switch` ngày xưa CHỈ cho phép so sánh giá trị (chữ, số). Lệnh `switch` mới cho phép so sánh **KIỂU DỮ LIỆU (Type)**.

```java
// Hàm nhận vào một Object bất kỳ
String formatter(Object obj) {
    return switch (obj) {
        case Integer i -> String.format("Số nguyên: %d", i);
        case Long l    -> String.format("Số Long: %d", l);
        case String s  -> String.format("Chuỗi dài: %d ký tự", s.length());
        case null      -> "Giá trị rỗng"; // Switch mới cho phép check luôn null!
        default        -> obj.toString();
    };
}
```

**3. Record Patterns — Giải cấu trúc Record (Java 21 — JEP 440):**
Khi kết hợp với `record`, Pattern Matching cho phép **giải cấu trúc (deconstruct)** trực tiếp các thành phần bên trong Record (kể cả lồng nhau nhiều cấp):
```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

void printLine(Object obj) {
    if (obj instanceof Line(Point(int x1, int y1), Point(int x2, int y2))) {
        System.out.printf("Đoạn thẳng từ (%d,%d) đến (%d,%d)%n", x1, y1, x2, y2);
    }
}
```

**4. Unnamed Patterns & Variables `_` (Java 22 — JEP 456):**
Khi giải cấu trúc một Record nhưng không cần dùng tới một số thành phần, bạn có thể thay bằng dấu gạch dưới `_` (biến ẩn danh) để code sạch hơn và tránh cảnh báo biến thừa:
```java
if (obj instanceof Line(Point(int x1, _), _)) {
    System.out.println("Hoành độ điểm đầu: " + x1);
}
```

**5. Pattern Matching với Generics & Primitive Types (Java 21–25):**
- **Với Generics:** Theo JLS, bạn có thể dùng tham số generic cụ thể trong `instanceof` hoặc Record Pattern nếu kiểu tĩnh (static type) đảm bảo tính tương thích an toàn mà không cần ép kiểu bất hợp pháp — ví dụ `record Box<T>(T value) {}` và với biến `Box<String> b` có thể viết `if (b instanceof Box<String>(var s))`. Ngược lại, nếu biến gốc chỉ là `Object`, bạn phải dùng wildcard `if (obj instanceof Box<?>(var val))`.
- **Primitive Types in Patterns (JEP 455/488/507 — Preview ở JDK 23–25):** Mở rộng `instanceof` và `switch` hỗ trợ kiểu nguyên thủy (ví dụ `case int i when i > 0 -> ...`, tự kiểm tra chuyển đổi không mất mát dữ liệu khi khớp `long`/`double` sang `int`).

## 5. Internal Mechanism

**Cơ chế Flow Scoping (Tính toán phạm vi dòng chảy)**
Câu hỏi đặt ra là: Biến `s` (trong câu lệnh `if (obj instanceof String s)`) sẽ tồn tại ở đâu? 
Java Compiler sử dụng một thuật toán cực kỳ thông minh gọi là **Flow Scoping**. Biến `s` CHỈ TỒN TẠI (In scope) ở những nơi mà Trình biên dịch chắc chắn 100% rằng điều kiện đã là TRUE.
- Bên trong khối lệnh `{}` của lệnh `if` -> Chắc chắn `s` tồn tại.
- Ngay sau lệnh `if` -> Biến `s` lập tức bốc hơi (Out of scope).
- Đặc biệt: `if (obj instanceof String s && s.length() > 5)` -> Dùng `s` ngay trong điều kiện `&&` thứ hai là hoàn toàn HỢP LỆ, vì nếu code chạy được tới vế `&&`, nghĩa là vế đầu chắc chắn đã TRUE.

## 6. Example

**Kết hợp Switch Pattern Matching và Mệnh đề Guard (`when`):**
Giả sử bạn muốn kiểm tra: Nếu là Chuỗi thì in ra bình thường, nhưng nếu là Chuỗi-mà-dài-hơn-10-ký-tự thì in ra thông báo khác. Ở Java 21, bạn dùng từ khóa **`when`** (Mệnh đề bảo vệ - Guard clause).

```java
public class PatternDemo {
    public static void printSpecialInfo(Object obj) {
        switch (obj) {
            // Kiểm tra kiểu String VÀ điều kiện phụ s.length() > 10
            case String s when s.length() > 10 -> System.out.println("Chuỗi rất dài: " + s);
            
            // Nếu là String nhưng ngắn hơn 10 ký tự, nó sẽ rớt xuống case này
            case String s -> System.out.println("Chuỗi ngắn: " + s);
            
            case Integer i -> System.out.println("Số nguyên: " + (i * 2));
            
            default -> System.out.println("Không rõ kiểu");
        }
    }
}
```

## 7. Common Mistakes

- **Lỗi Flow Scoping với toán tử `||`:**
  *Sai:* `if (obj instanceof String s || s.length() > 0)` -> Compiler BÁO LỖI!
  Tại sao? Vì toán tử `||` (HOẶC) nghĩa là nếu vế đầu bị FALSE (obj không phải là String), mã vẫn tiếp tục chạy vế sau. Lúc đó biến `s` không tồn tại, lấy gì mà gọi hàm `.length()`? Trình biên dịch của Java chặn đứng lỗi này để bảo vệ bạn.
- **Che khuất biến (Shadowing):** Nếu ngoài phạm vi `if` bạn đã có một biến tên là `s`, và bạn viết `if (obj instanceof String s)`, biến `s` cục bộ này sẽ che khuất biến `s` bên ngoài. Rất dễ gây nhầm lẫn khi đọc code.

## 8. Edge Cases

**Mảnh ghép hoàn hảo với Sealed Classes:**
Nhớ lại Bài 26, lớp `Shape` chỉ cho phép `Circle` và `Square` kế thừa. 
Khi bạn dùng **Switch Pattern Matching** cho biến `shape`, bạn chỉ cần viết 2 case `case Circle c` và `case Square s`. Bạn **KHÔNG CẦN VIẾT nhánh `default`**. 
Vì Java biết chắc chắn rằng trên đời này không có bất kỳ loại Hình nào khác ngoài 2 hình đó. Code của bạn vừa ngắn gọn, vừa an toàn 100% (Type-safe). Khái niệm này gọi là Kiểu dữ liệu Đại số (Algebraic Data Types).

## 9. Performance Consideration

Pattern Matching hoàn toàn không mang đến cơ chế nặng nề làm chậm hệ thống. Dưới nắp capo (Bytecode), Compiler vẫn chèn các lệnh `checkcast` y hệt như khi bạn tự tay ép kiểu ở Java cũ. Thậm chí đối với Switch Pattern, JVM (từ Java 21) còn tối ưu hóa nó bằng các bảng tra cứu kiểu (Type Lookup / `invokedynamic` bootstrap), giúp nó chạy nhanh hơn việc dùng hàng chục câu lệnh `if (instanceof)` lồng nhau.

## 10. Best Practices

- Xóa sổ hoàn toàn thói quen tự tay ép kiểu `(Type) obj` sau khi kiểm tra `instanceof`. Bắt buộc phải dùng Pattern Matching từ bây giờ để code trở thành chuẩn mực Clean Code.
- Đừng lạm dụng mệnh đề Guard (`when`) với những biểu thức logic dài 10 dòng. Nếu điều kiện `when` quá dài, hãy ném nó vào một hàm boolean riêng để giữ cho lệnh Switch được thanh lịch.

## 11. Interview Questions

1. **Khái niệm "Flow Scoping" trong Pattern matching của Java là gì?**
   *Gợi ý:* Là thuật toán của Compiler quyết định tuổi thọ (scope) của biến mẫu (pattern variable). Biến mẫu chỉ tồn tại ở những luồng mã mà Trình biên dịch có thể khẳng định chắc chắn 100% rằng việc khớp mẫu đã thành công (Ví dụ: bên trong khối lệnh `if`, hoặc vế sau của phép `&&`).
2. **Từ khóa `when` dùng để làm gì trong Switch Pattern Matching?**
   *Gợi ý:* Dùng để thêm điều kiện phụ (Guard condition). Nó cho phép chúng ta chia một kiểu dữ liệu thành nhiều case khác nhau dựa trên giá trị của nó.

## 12. Exercises

1. Mở IDE, viết một hàm `void processEvent(Object event)`.
2. Dùng Switch Pattern Matching.
   - Nếu `event` là `String`, in ra nội dung và chuyển thành chữ in hoa.
   - Nếu `event` là `Integer`, in ra giá trị nhân 10.
   - Nếu `event` là `List`, in ra kích thước của danh sách (Dùng `List l`).
3. Khai báo hàm `main` và truyền thử các Object khác nhau vào hàm đó.

## 13. References

- [Oracle Tutorials - Pattern Matching for instanceof](https://docs.oracle.com/en/java/javase/16/language/pattern-matching-instanceof.html)
- [Baeldung - Pattern Matching for switch](https://www.baeldung.com/java-switch-pattern-matching)
