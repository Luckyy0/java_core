# 07 - Luồng điều khiển (Control Flow)

## 1. Purpose

Chương này hướng dẫn cách thay đổi luồng thực thi mặc định của Java (từ trên xuống dưới) bằng các cấu trúc rẽ nhánh và vòng lặp. 
Chúng ta không chỉ học cú pháp `if-else` hay `for` cơ bản, mà còn đi sâu vào cách JVM xử lý chúng dưới góc độ Bytecode, cũng như cập nhật các tính năng hiện đại nhất của Java (như Switch Expressions từ Java 14) để giúp mã nguồn Enterprise của bạn trở nên an toàn và dễ bảo trì hơn.

## 2. Prerequisite

- Đã đọc chương `06-Variables-and-Data-Types`.
- Nắm vững cách khai báo biến và toán tử so sánh (==, !=, >, <).

## 3. Overview

Mặc định, trình biên dịch và JVM thực thi từng dòng lệnh từ trên xuống dưới, lần lượt từng dòng một. Để ứng dụng có "trí thông minh" (ví dụ: nếu tài khoản hết tiền thì báo lỗi, nếu không thì trừ tiền), chúng ta cần **Control Flow Statements** (Câu lệnh điều khiển luồng).

Các câu lệnh này được chia làm 3 nhóm chính:
1. **Branching (Rẽ nhánh):** Quyết định xem có chạy một đoạn code hay không (`if`, `if-else`, `switch`).
2. **Looping (Vòng lặp):** Chạy lặp đi lặp lại một đoạn code (`for`, `while`, `do-while`, `for-each`).
3. **Branching Transfer (Chuyển luồng đột ngột):** Phá vỡ vòng lặp hoặc rẽ nhánh ngay lập tức (`break`, `continue`, `return`).

## 4. Core Concept

### 4.1. Branching (Rẽ nhánh)
- **`if-else`:** Dùng cho các luồng logic phức tạp, chứa nhiều điều kiện không đồng nhất.
- **`switch` truyền thống (Statement):** Dùng khi cần so sánh **một biến duy nhất** với nhiều giá trị cụ thể. Nó yêu cầu từ khóa `break` ở cuối mỗi case, nếu không code sẽ tiếp tục "rơi" xuống case bên dưới (Fall-through).
- **`switch` hiện đại (Expression):** Từ Java 14, Java giới thiệu Switch Expression sử dụng mũi tên `->`. Nó có thể trả về giá trị (return a value) và tự động chặn lỗi Fall-through (không cần `break`).

### 4.2. Looping (Vòng lặp)
- **`for` truyền thống:** Dùng khi biết trước chính xác số lần lặp (có biến đếm `i`).
- **`for-each` (Enhanced for-loop):** Dùng để duyệt qua mảng (Array) hoặc các Collection (như `List`, `Set`) mà không quan tâm đến chỉ số index.
- **`while` / `do-while`:** Dùng khi số lần lặp không biết trước, phụ thuộc vào một điều kiện động. (`do-while` luôn chạy ít nhất 1 lần).

## 5. Internal Mechanism

### Bí mật của Bytecode
Trong mã nguồn Java, bạn có rất nhiều từ khóa (`for`, `while`, `do-while`, `if`, `else`). Nhưng đối với JVM (trong Bytecode), **chúng hoàn toàn không tồn tại**.

Dưới góc độ máy ảo, tất cả các cấu trúc điều khiển luồng này đều bị trình biên dịch `javac` "nghiền nát" và dịch thành các lệnh **Jump (nhảy)**. Cụ thể là:
- `goto`: Nhảy thẳng đến một dòng lệnh cụ thể.
- `ifeq`, `if_icmpge`: So sánh trên đỉnh Stack, nếu bằng nhau (hoặc lớn hơn) thì nhảy đến một dòng lệnh cụ thể.

Do đó, dù bạn viết bằng vòng lặp `for` hay vòng lặp `while`, nếu logic giống hệt nhau, chúng có thể sinh ra cùng một mã Bytecode y hệt nhau.

## 6. Example

Hãy xem sự tiến hóa từ `switch` truyền thống sang `switch` hiện đại:

**Cách cũ (Dễ gây bug nếu quên `break`):**
```java
public String getRoleDescription(String role) {
    String description;
    switch (role) {
        case "ADMIN":
            description = "Quản trị viên hệ thống";
            break; // Nếu quên break ở đây, nó sẽ ghi đè thành giá trị của USER
        case "USER":
            description = "Người dùng phổ thông";
            break;
        default:
            description = "Khách";
            break;
    }
    return description;
}
```

**Cách mới (Java 14+ / Switch Expression):**
```java
public String getRoleDescriptionModern(String role) {
    // Switch lúc này là một biểu thức có giá trị trả về
    return switch (role) {
        case "ADMIN" -> "Quản trị viên hệ thống";
        case "USER"  -> "Người dùng phổ thông";
        default      -> "Khách";
    }; // Code ngắn gọn, tuyệt đối không có lỗi quên 'break'
}
```

## 7. Common Mistakes

- **Quên `break` trong Switch cũ (Fall-through Bug):** Đây là nguyên nhân gây ra vô số lỗi logic nghiêm trọng trong các hệ thống Legacy (cũ).
- **Lỗi Off-by-one (Sai một đơn vị) trong vòng lặp `for`:** Rất hay nhầm lẫn giữa `< length` và `<= length`. 
  Ví dụ: Mảng có 5 phần tử (index từ 0 đến 4). Viết `for (int i = 0; i <= 5; i++)` sẽ lập tức gây ra lỗi `ArrayIndexOutOfBoundsException` làm crash chương trình.
- **Vòng lặp vô hạn (Infinite Loop):** Trong vòng `while`, nếu quên thay đổi giá trị của biến điều kiện bên trong thân vòng lặp, chương trình sẽ treo mãi mãi (tiêu thụ 100% CPU).

## 8. Edge Cases

- **Switch với giá trị `null`:** 
  Trước Java 21, nếu bạn truyền `null` vào câu lệnh `switch (variable)`, JVM sẽ lập tức ném ra lỗi `NullPointerException` (kể cả khi bạn có khối `default`). Bạn luôn phải kiểm tra `if (variable == null)` trước.
  Từ Java 21 (với Pattern Matching for Switch), bạn đã có thể xử lý null trực tiếp trong switch: `case null -> ...`.

## 9. Performance Consideration

- **Vòng lặp `for` so với `for-each`:**
  Đối với mảng (Array) và các cấu trúc dữ liệu mảng ngầm định (như `ArrayList`), việc dùng `for` (truy xuất qua index) hay `for-each` không có khác biệt về hiệu suất (nhờ JIT compiler tối ưu). Tuy nhiên, với một số Collections phức tạp (như `LinkedList`), dùng `for-each` (đằng sau là cơ chế `Iterator`) sẽ an toàn và nhanh hơn rất nhiều so với dùng `for` đếm index (tránh lỗi duyệt mảng $O(N^2)$).
- **Loop Unrolling (Tháo cuộn vòng lặp):** 
  JIT Compiler của JVM cực kỳ thông minh. Nếu bạn viết một vòng lặp chạy 10,000 lần, JIT có thể tối ưu bằng cách tự động "tháo cuộn" vòng lặp thành các lệnh tuần tự để bỏ qua bước kiểm tra điều kiện nhảy (jump condition), giúp tốc độ chạy nhanh hơn đáng kể. Đó là lý do bạn không cần thiết phải cố gắng "tối ưu hóa bằng tay" các vòng lặp trong Java.

## 10. Best Practices

- **Luôn ưu tiên `for-each`:** Trừ khi bạn thực sự cần biết vị trí index (ví dụ: cần in ra "Đang xử lý phần tử thứ i"), hãy luôn sử dụng `for-each` để tránh hoàn toàn rủi ro vượt quá giới hạn mảng (IndexOutOfBounds).
- **Sử dụng Switch Expression (Mũi tên `->`):** Trong các dự án Java 14 trở lên, hãy triệt để thay thế `switch` kiểu cũ bằng `switch` mới để code Clean và an toàn hơn.
- **Kỹ thuật Early Return (Tránh lồng if-else quá sâu):**
  *Thay vì viết Deep Nesting:*
  ```java
  if (user != null) {
      if (user.isActive()) {
          // Xử lý logic...
      }
  }
  ```
  *Hãy dùng Guard Clauses (Early Return):*
  ```java
  if (user == null || !user.isActive()) {
      return; // Thoát ngay lập tức
  }
  // Xử lý logic tại tầng thụt lề đầu tiên...
  ```

## 11. Interview Questions

1. **Sự khác biệt giữa lệnh `break` và lệnh `continue` là gì?**
   *Gợi ý:* `break` thoát khỏi toàn bộ vòng lặp ngay lập tức. `continue` bỏ qua phần còn lại của *lần lặp (iteration) hiện tại* và nhảy ngay sang lần lặp tiếp theo.
2. **Switch Expression (từ Java 14) có ưu điểm gì vượt trội so với Switch Statement truyền thống?**
   *Gợi ý:* Cú pháp ngắn gọn hơn, có thể trả về (return) một giá trị trực tiếp để gán cho biến, và không bị lỗi Fall-through do không cần dùng lệnh `break`.
3. **Điều gì sẽ xảy ra nếu tôi truyền một giá trị `null` vào cấu trúc `switch(String)` ở Java 17?**
   *Gợi ý:* Chương trình sẽ lập tức ném ra lỗi `NullPointerException` trước khi kịp kiểm tra các case (Kể cả case `default`).

## 12. Exercises

**Bài tập Tái cấu trúc (Refactoring):**
1. Viết một hàm `public String getDayType(int dayOfWeek)` sử dụng cấu trúc `if-else` lồng nhau. Nếu `dayOfWeek` là từ 2 đến 6 thì trả về "Ngày thường". Nếu là 1 hoặc 7 trả về "Cuối tuần". Ngoài ra trả về "Lỗi".
2. Tái cấu trúc hàm trên bằng cách sử dụng **Switch Expression** (cú pháp mũi tên `->`). So sánh độ dài và tính dễ đọc của hai cách viết.

## 13. References

- [JLS - Chapter 14: Blocks and Statements](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html)
- [JEP 361: Switch Expressions (Standard)](https://openjdk.org/jeps/361)
- [JEP 441: Pattern Matching for switch (Java 21)](https://openjdk.org/jeps/441)
