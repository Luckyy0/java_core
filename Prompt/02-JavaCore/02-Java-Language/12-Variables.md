# 06 - Biến và Kiểu dữ liệu (Variables and Data Types)

## 1. Purpose

Chương này đi sâu vào cách Java lưu trữ và xử lý dữ liệu trong bộ nhớ. Java là một ngôn ngữ có kiểu tĩnh chặt chẽ (Strongly & Statically typed), nghĩa là mọi biến phải được khai báo rõ ràng kiểu của nó trước khi sử dụng. 

Mục tiêu cốt lõi là giúp bạn phân biệt rõ ràng ranh giới giữa **Kiểu nguyên thủy (Primitive Types)** và **Kiểu tham chiếu (Reference Types)**. Hiểu được sự khác biệt này là chìa khóa để xử lý các lỗi logic phức tạp (như thay đổi dữ liệu ngoài ý muốn do truyền tham chiếu) và giải quyết các bài toán tối ưu hóa bộ nhớ sau này.

## 2. Prerequisite

- Đã đọc chương `05-Java-Program-Structure`.
- Hiểu khái niệm cơ bản về biến (variable) như một "chiếc hộp" lưu trữ giá trị trong bộ nhớ RAM.

## 3. Overview

Trong Java, dữ liệu được chia làm hai thế giới hoàn toàn tách biệt:
1. **Kiểu nguyên thủy (Primitives):** Gồm 8 kiểu (byte, short, int, long, float, double, char, boolean). Chúng là những giá trị thô, thuần túy toán học hoặc logic, được JVM xử lý cực kỳ nhanh gọn.
2. **Kiểu tham chiếu (References):** Gồm Classes (như `String`, `Scanner`), Arrays (mảng), và Interfaces. Chúng là những đối tượng (Objects) phức tạp. Chiếc hộp (biến) lúc này không chứa dữ liệu thật, mà chỉ chứa "địa chỉ thẻ từ" (reference) trỏ tới nơi lưu trữ dữ liệu thật trên bộ nhớ.

*Lưu ý từ Java 10:* Bạn có thể dùng từ khóa `var` để khai báo biến mà không cần ghi rõ kiểu, nhưng bản chất Java vẫn là Statically typed (trình biên dịch sẽ tự động nội suy ra kiểu dữ liệu cố định ngay lúc compile).

## 4. Core Concept

### 4.1. 8 Kiểu dữ liệu nguyên thủy (Primitives)
Đặc điểm lớn nhất của Primitives trong Java là **kích thước cố định (fixed size)** bất kể bạn chạy trên hệ điều hành 32-bit hay 64-bit (Đúng với triết lý WORA).
- **Số nguyên (Integer):**
  - `byte` (8-bit): -128 đến 127
  - `short` (16-bit): -32,768 đến 32,767
  - `int` (32-bit): Khoảng -2 tỷ đến 2 tỷ (Mặc định cho số nguyên)
  - `long` (64-bit): Dùng cho số siêu lớn (cần hậu tố `L`, vd: `10000000000L`)
- **Số thực (Floating-point):**
  - `float` (32-bit): Cần hậu tố `f` (vd: `3.14f`)
  - `double` (64-bit): Độ chính xác cao hơn (Mặc định cho số thực thập phân)
- **Ký tự (Character):**
  - `char` (16-bit): Lưu một ký tự Unicode duy nhất, bọc bởi nháy đơn (vd: `'A'`, `'ự'`)
- **Logic:**
  - `boolean` (Không xác định kích thước cụ thể trong chuẩn JVM, thường là 1 byte): Chỉ có 2 giá trị `true` hoặc `false`.

### 4.2. Kiểu tham chiếu (References)
Bất kỳ thứ gì không thuộc 8 kiểu trên đều là Reference type. Khởi tạo đối tượng bằng từ khóa `new` (trừ một số trường hợp đặc biệt như String hay Array literal).
Giá trị mặc định của mọi biến tham chiếu (nếu không khởi tạo) là `null` (không trỏ đi đâu cả).

## 5. Internal Mechanism

### 5.1. Bộ nhớ: Stack và Heap
- Khi bạn chạy một hàm, JVM tạo ra một **Stack Frame** (khung ngăn xếp) lưu các biến cục bộ (local variables).
- Nếu biến là **Primitive** (ví dụ: `int a = 5;`), con số `5` được cất trực tiếp vào Stack. Truy xuất cực nhanh.
- Nếu biến là **Reference** (ví dụ: `User u = new User();`), đối tượng `User` to lớn được tạo ra trên khu vực bộ nhớ rộng lớn tên là **Heap**. Biến `u` nằm trên Stack, nhưng nó chỉ chứa một con số (địa chỉ bộ nhớ, vd `0x1A2B`) trỏ tới đối tượng trên Heap. Khi hàm kết thúc, `u` bị xóa khỏi Stack, đối tượng `User` trên Heap không ai trỏ tới sẽ bị Garbage Collector (Người gom rác) dọn dẹp.

### 5.2. Truyền tham trị (Pass-by-value)
Java **chỉ hỗ trợ truyền tham trị (Pass-by-value)**. Khi truyền một biến vào hàm, Java copy giá trị trong "chiếc hộp" của biến đó:
- Với Primitives: Nó copy chính con số (vd số `5`).
- Với References: Nó **copy địa chỉ bộ nhớ** (vd `0x1A2B`). Do đó, nếu trong hàm bạn dùng địa chỉ này để vào nhà thay đổi đồ đạc (`u.setName("Bob")`), thì đối tượng bên ngoài cũng bị thay đổi (vì cả 2 biến cùng giữ chung 1 chìa khóa nhà). Nhưng nếu trong hàm bạn thay ổ khóa (`u = new User()`), thì biến bên ngoài không bị ảnh hưởng.

## 6. Example

```java
public class VariablesDemo {
    public static void main(String[] args) {
        // Primitive
        int age = 25;
        long bankBalance = 5_000_000_000L; // Dấu gạch dưới (underscore) để dễ đọc số

        // Reference
        String name = "Alice";
        
        // Dùng 'var' (Từ Java 10)
        var salary = 2000.50; // Trình biên dịch tự hiểu đây là 'double'

        // Chứng minh Pass-by-value với Reference
        User myUser = new User();
        myUser.name = "Alice";
        
        changeName(myUser);
        System.out.println(myUser.name); // In ra "Bob" (Bị thay đổi)
        
        reassignObject(myUser);
        System.out.println(myUser.name); // Vẫn in ra "Bob" (Không bị gán thành "Charlie")
    }

    static void changeName(User u) {
        u.name = "Bob"; // Đổi đồ đạc trong nhà
    }

    static void reassignObject(User u) {
        u = new User(); // Trỏ sang nhà khác
        u.name = "Charlie"; 
    }
}
class User { String name; }
```

## 7. Common Mistakes

- **Sử dụng `==` để so sánh đối tượng (Object):** Nếu bạn viết `String a = new String("Hi"); String b = new String("Hi"); if(a == b)`, kết quả sẽ là `false`. Phép `==` trên kiểu tham chiếu chỉ so sánh *địa chỉ bộ nhớ* chứ không so sánh *nội dung*. Luôn dùng `a.equals(b)` cho các kiểu tham chiếu.
- **Tính toán tiền tệ bằng `float` hoặc `double`:** Dưới góc độ hệ nhị phân, máy tính không thể biểu diễn chính xác các số thập phân như `0.1`. Viết `System.out.println(0.1 + 0.2);` sẽ ra `0.30000000000000004`. Trong các phần mềm ngân hàng, lỗi này gây hậu quả nghiêm trọng.
- **Sử dụng biến cục bộ khi chưa khởi tạo:** Khác với biến toàn cục (Class fields) được gán mặc định (0, false, null), trình biên dịch `javac` sẽ báo lỗi ngay lập tức nếu bạn khai báo `int x;` bên trong một hàm và dùng nó (vd: `System.out.println(x);`) mà chưa gán giá trị khởi tạo.

## 8. Edge Cases

- **Tràn số (Integer Overflow):** Kiểu `int` lớn nhất là 2,147,483,647. Nếu bạn viết `int max = 2147483647; max = max + 1;`, Java sẽ không quăng lỗi, mà âm thầm quay vòng (wrap around) biến `max` thành số âm `-2147483648`. Giải pháp là dùng `long` hoặc ném ngoại lệ (exception) bằng `Math.addExact()`.
- **Ép kiểu ngầm định (Implicit casting) vs Tường minh (Explicit casting / Narrowing):** Bạn có thể gán `int a = 5; long b = a;` (mở rộng an toàn). Nhưng nếu làm ngược lại `long b = 5; int a = (int) b;` bạn phải ép kiểu bằng tay `(int)`. Nếu `b` chứa số tỷ tỷ (vượt mức `int`), việc ép kiểu này sẽ cắt xén bit, gây mất mát dữ liệu (Data loss) vĩnh viễn mà không báo lỗi.

## 9. Performance Consideration

- Primitives cực kỳ rẻ về chi phí bộ nhớ và hiệu năng.
- Wrapper classes (Ví dụ: Dùng `Integer` thay cho `int`, `Double` thay cho `double`) tốn chi phí rất lớn. Một số `int` chỉ tốn 4 bytes, nhưng đối tượng `Integer` tốn thêm 12 bytes tiền (Object Header) cộng với 4 bytes dữ liệu, và tạo gánh nặng cho Garbage Collector. Hãy hạn chế Autoboxing/Unboxing (chuyển đổi tự động giữa `int` và `Integer`) trong các vòng lặp lớn.

## 10. Best Practices

- **Dùng `BigDecimal` cho mọi tính toán liên quan đến tiền bạc (Currency/Finance).** Dù nó chậm hơn và dài dòng hơn `double`, nó đảm bảo độ chính xác tuyệt đối.
- Ưu tiên sử dụng Kiểu nguyên thủy (Primitives) bất cứ khi nào có thể, trừ khi bạn cần dùng chúng trong các thư viện Collections (như `List<Integer>`, vì Collections trong Java không hỗ trợ Primitives).
- Luôn cẩn trọng với các phép nhân số lớn. Ví dụ: `long result = 1_000_000 * 1_000_000;`. Dù biến hứng kết quả là `long`, hai số nhân nhau mặc định là `int`, dẫn đến tràn số trước khi kịp gán vào `long`. Hãy viết đúng: `long result = 1_000_000L * 1_000_000L;`.

## 11. Interview Questions

1. **Java truyền tham trị (Pass-by-value) hay truyền tham chiếu (Pass-by-reference)?**
   *Gợi ý:* Java hoàn toàn là Pass-by-value. Đối với biến tham chiếu (Reference types), giá trị được truyền đi chính là bản copy của địa chỉ bộ nhớ.
2. **Sự khác biệt giữa biến Primitives và biến References lưu trong bộ nhớ là gì?**
   *Gợi ý:* Local Primitives lưu giá trị trực tiếp trên Stack. Local References lưu địa chỉ trên Stack, còn đối tượng thực tế (data) nằm trên Heap.
3. **Tại sao phép tính `0.1 + 0.2` không bằng `0.3` trong Java? Cách giải quyết trong hệ thống ngân hàng?**
   *Gợi ý:* Do chuẩn IEEE 754 biểu diễn số thập phân dấu phẩy động (floating-point) bằng hệ nhị phân không thể chính xác tuyệt đối. Giải pháp bắt buộc là sử dụng class `BigDecimal`.

## 12. Exercises

**Bài tập gỡ lỗi (Debugging):**
1. Viết một đoạn code khai báo `int a = 2000000000; int b = 2000000000; int sum = a + b;`. In ra `sum`. Kết quả là âm hay dương? Hãy sửa code để `sum` chứa đúng kết quả bằng cách thay đổi kiểu dữ liệu.

**Bài tập thiết kế (Best Practice):**
2. Viết một hàm tính tiền lãi: `public static void calculateInterest()`. Bạn có gốc là `100.00` đô la, lãi suất `0.05` (5%). Hãy viết logic bằng `double` và sau đó viết lại bằng `BigDecimal`. So sánh xem có sự khác biệt (sai số) nào xuất hiện khi nhân hoặc cộng dồn nhiều lần không.

## 13. References

- [JLS - Chapter 4: Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html)
- [Why 0.1 + 0.2 = 0.30000000000000004](https://0.30000000000000004.com/) (Trang web kinh điển giải thích lỗi floating-point cho mọi ngôn ngữ lập trình).
