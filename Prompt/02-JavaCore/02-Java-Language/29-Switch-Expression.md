# 29 - Biểu thức Switch (Switch Expressions)

## 1. Purpose

Lệnh `switch-case` kiểu cũ của Java (vay mượn từ ngôn ngữ C) bị giới lập trình viên phàn nàn suốt 20 năm vì 2 nhược điểm chí mạng:
1. Phải viết từ khóa `break` liên tục. Quên 1 cái là xảy ra lỗi trôi dạt (Fall-through), chạy luôn vào case bên dưới một cách thảm họa.
2. Nó chỉ là một Câu lệnh (Statement) để thực thi hành động, chứ không thể trả về giá trị (Expression) để gán cho biến.

Từ **Java 14**, Oracle đã tung ra tính năng **Switch Expressions**. Sử dụng toán tử mũi tên `->`, nó giải quyết triệt để 2 nhược điểm trên, giúp code ngắn đi một nửa và an toàn tuyệt đối.

## 2. Prerequisite

- Đã đọc bài `15-Control-Flow.md` (Hiểu về if-else và lệnh `switch` truyền thống).

## 3. Overview

**Hai cải tiến cốt lõi của Switch mới:**
- Thay thế dấu hai chấm `:` bằng dấu mũi tên `->`. Bất cứ thứ gì nằm bên phải mũi tên sẽ được thực thi. Sau khi chạy xong, nó **tự động ngắt (break)**, không bao giờ có chuyện trôi tuột xuống nhánh bên dưới.
- Lệnh `switch` bây giờ có thể được gán thẳng vào một biến. Ví dụ: `int result = switch (x) { ... };`

## 4. Core Concept

**So sánh sự khác biệt:**

*Cũ (Switch Statement - Lắm chữ và Nguy hiểm):*
```java
String type;
switch (day) {
    case "MONDAY":
    case "TUESDAY":
    case "WEDNESDAY":
        type = "Ngày đi làm";
        break; // Tối kỵ quên cái này
    case "SUNDAY":
        type = "Ngày nghỉ";
        break;
    default:
        type = "Không xác định";
}
```

*Mới (Switch Expression - Thanh lịch và An toàn):*
```java
// Dùng dấu phẩy để gộp nhiều case lại với nhau
String type = switch (day) {
    case "MONDAY", "TUESDAY", "WEDNESDAY" -> "Ngày đi làm";
    case "SUNDAY" -> "Ngày nghỉ";
    default -> "Không xác định";
}; // Nhớ có dấu chấm phẩy ở cuối lệnh gán
```

## 5. Internal Mechanism

**Kiểm tra cạn kiệt (Exhaustiveness checking):**
Khi bạn dùng `switch` để gán vào một biến, Trình biên dịch (Compiler) sẽ vung cây gậy kỷ luật lên. Nó ép bạn BẮT BUỘC phải "Vét cạn" mọi trường hợp có thể xảy ra ở đời.
Nếu biến `day` ở trên là một String, trên đời có hàng tỷ String khác nhau. Do đó, bạn BẮT BUỘC phải viết nhánh `default`. Nếu bạn quên nhánh `default`, code sẽ báo lỗi màu đỏ (Compile error). Điều này giúp không bao giờ có chuyện biến `type` bị nhận giá trị `null` vô lý.

## 6. Example

**Từ khóa `yield` (Trả về giá trị trong khối lệnh phức tạp):**
Nếu bên phải dấu mũi tên `->` không phải là một giá trị đơn giản, mà là một đống logic tính toán dài 5 dòng, bạn phải bọc nó vào cặp ngoặc nhọn `{}`. Và để ném kết quả cuối cùng ra ngoài, KHÔNG ĐƯỢC dùng từ khóa `return`, mà phải dùng từ khóa mới có tên là **`yield`**.

```java
public class SwitchDemo {
    public static void main(String[] args) {
        String month = "Feb";
        int year = 2024;

        int daysInMonth = switch (month) {
            case "Jan", "Mar", "May" -> 31;
            case "Apr", "Jun" -> 30;
            case "Feb" -> {
                // Nhánh phức tạp cần ngoặc nhọn
                if (year % 4 == 0) {
                    System.out.println("Năm nhuận!");
                    yield 29; // Trả về 29 cho biến daysInMonth
                } else {
                    yield 28;
                }
            }
            default -> throw new IllegalArgumentException("Tháng không hợp lệ!");
        };
        
        System.out.println(daysInMonth);
    }
}
```

## 7. Common Mistakes

- **Lỗi dùng `return` thay vì `yield`:** Bên trong khối ngoặc nhọn `{}` của nhánh Switch, nếu bạn dùng `return`, Java sẽ bối rối vì `return` là lệnh để thoát hẳn ra khỏi cái **Hàm (Method)** đang chạy. Trong khi ý đồ của bạn chỉ là trả giá trị cho cái **Biểu thức Switch**. Bắt buộc phải dùng `yield`.
- **Quên dấu chấm phẩy `;` ở cuối lệnh:** Khi dùng Switch như một biểu thức để gán `int a = switch(x){};`, nó là một câu lệnh gán trọn vẹn, nên bắt buộc phải kết thúc bằng dấu `;` sau dấu ngoặc nhọn cuối cùng.

## 8. Edge Cases

**Khi nào Switch Expression KHÔNG CẦN nhánh `default`?**
Nếu bạn `switch` trên một kiểu `Enum` (Kiểu liệt kê) hoặc một `Sealed Class` (Lớp niêm phong), Trình biên dịch biết CHÍNH XÁC có bao nhiêu trường hợp trên đời. Nếu bạn đã viết đủ số nhánh cho tất cả các Enum đó, Trình biên dịch sẽ cho phép bạn bỏ qua nhánh `default`. Đây là sự kết hợp kiến trúc tuyệt hảo của Java hiện đại!

## 9. Performance Consideration

Về mặt hiệu năng, Switch Expression (`->`) hoàn toàn tương đương với Switch Statement (`:`).
Cả hai đều được JVM biên dịch thành bảng tra cứu (`tableswitch` hoặc `lookupswitch` ở mức Bytecode). Do đó, tốc độ của nó là `O(1)`, **nhanh hơn rất nhiều** so với một chuỗi các câu lệnh `if-else` lồng nhau (tốc độ `O(n)`).

## 10. Best Practices

- Kể từ Java 14 trở đi, BẤT CỨ KHI NÀO có thể, hãy luôn sử dụng Mũi tên `->` thay cho Dấu hai chấm `:`. Nó loại bỏ rủi ro quên lệnh `break`.
- Nếu có 3 nhánh `if-else if` trở lên chỉ để kiểm tra bằng nhau (`==` hoặc `.equals()`), hãy lập tức tái cấu trúc (Refactor) nó thành Switch Expression để code gọn gàng, chạy nhanh hơn và dễ đọc hơn 10 lần.

## 11. Interview Questions

1. **Sự khác biệt cốt lõi giữa Switch Statement (cũ) và Switch Expression (mới) là gì?**
   *Gợi ý:* 
   - Cũ: Không thể gán vào biến, dùng dấu `:`, phải có chữ `break` nếu không sẽ bị fall-through. 
   - Mới: Dùng như biểu thức để gán giá trị, dùng dấu mũi tên `->`, tự động break ngầm, bắt buộc phải vét cạn các case (exhaustiveness).
2. **Từ khóa `yield` trong switch dùng để làm gì?**
   *Gợi ý:* Dùng để ném (trả về) giá trị ra cho biểu thức Switch khi logic của một nhánh cần phải viết thành nhiều dòng bên trong cặp ngoặc nhọn `{}`.

## 12. Exercises

1. Mở IDE, viết một biến `int dayOfWeek = 3;`.
2. Sử dụng Switch Expression, gán kết quả kiểm tra vào biến `String dayType`. Nếu là số từ 1 đến 5 thì trả về "Weekday". Nếu là 6 hoặc 7 thì trả về "Weekend".
3. Cố tình xóa nhánh `default` và nhìn IDE gạch đít đỏ báo lỗi.

## 13. References

- [Oracle Tutorials - Switch Expressions](https://docs.oracle.com/en/java/javase/14/language/switch-expressions.html)
- [Baeldung - Java 14 Switch Expressions](https://www.baeldung.com/java-switch-pattern-matching)
