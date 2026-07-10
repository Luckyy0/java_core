```yaml
Difficulty: Hard
Prerequisites:
  - 419-javac-Compiler
  - 420-AST
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: Medium (Kiến thức nền của các công cụ Refactoring)
Java Version:
  - All versions
```

# 421 - Cuốn Từ Điển Của Compiler (Symbol Table & Scope) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Cây Cú Pháp (AST - Bài 420) cho trình biên dịch biết CẤU TRÚC của chương trình. Nhưng chỉ có AST thôi thì không đủ.

Ví dụ: Bạn viết `count = count + 1;`
AST chỉ cho biết có cái biến tên là "count" ở bên trái và bên phải dấu `=`.
Nhưng "count" là kiểu `int` hay `String`? Nó là biến cục bộ (Local variable) hay biến của Class (Field)? Nếu nó là `String`, phép cộng `+ 1` sẽ có ý nghĩa hoàn toàn khác so với kiểu `int`.

Để trả lời các câu hỏi về Định danh (Identity) và Kiểu (Type) này, `javac` sử dụng một cấu trúc dữ liệu khổng lồ thứ hai chạy song song với AST: **Symbol Table (Bảng Ký Hiệu)**.

Kết thúc bài học, bạn sẽ hiểu cách `javac` phân giải tên biến, cơ chế ẩn danh (Shadowing) hoạt động ra sao ở mức compiler, và tại sao IntelliJ IDEA có thể đổi tên biến của bạn mà không nhầm lẫn.

---

## 2. Symbol Table Là Gì?

**Symbol Table** là một cuốn từ điển nội bộ của trình biên dịch. Nó ánh xạ (Mapping) từ một cái Tên (Identifier - Chuỗi text) sang các Thuộc tính ngữ nghĩa (Semantics).

Khi `javac` đi vào Bước 2 (Enter Phase - Bài 419), nó nhặt tất cả các khai báo ra và điền vào bảng.
Ví dụ đoạn code sau:
```java
public class User {
    private int age;
    public void setAge(int age) {
        this.age = age;
    }
}
```

Bảng Ký Hiệu sẽ ghi lại như sau:
| Tên (Name) | Loại Ký Hiệu (Symbol Type) | Kiểu Dữ Liệu (Data Type) | Phạm Vi Khả Kiến (Scope/Access) |
| :--- | :--- | :--- | :--- |
| `User` | ClassSymbol | `User` | `public`, package `com.lucky` |
| `age` (1) | VarSymbol (Field) | `int` | `private`, thuộc về class `User` |
| `setAge` | MethodSymbol | `(int)void` (Nhận int, trả void) | `public`, thuộc về class `User` |
| `age` (2) | VarSymbol (Param) | `int` | Cục bộ, thuộc về hàm `setAge` |

Notice: Chữ `age` xuất hiện 2 lần ở 2 hàng khác nhau! Dù chúng có cùng tên gọi (chuỗi "age"), nhưng trong bụng compiler, chúng là 2 đối tượng `VarSymbol` có ID bộ nhớ hoàn toàn khác biệt.

---

## 3. Name Resolution (Phân Giải Tên) & Scope (Phạm Vi)

Khi compiler đi đến Bước 4 (Analyze Phase), nó sẽ đọc thân hàm `setAge`:
Lệnh: `this.age = age;`
Nó phải thực hiện quá trình **Name Resolution (Phân giải tên)** để trả lời câu hỏi: Chữ `age` đứng một mình kia trỏ vào cái Symbol nào trong bảng?

Nó hoạt động dựa trên các lớp vỏ Hành tây (Scopes) xếp lồng vào nhau:
- Lớp 1 (Trong cùng): Khối lệnh `{ ... }` hiện tại.
- Lớp 2: Tham số của Hàm (Method Scope).
- Lớp 3: Các biến Field của Class (Class Scope).
- Lớp 4: Các Class chung Package (Package Scope).
- Lớp 5 (Ngoài cùng): Các class được `import`.

**Thuật toán tìm kiếm:** Compiler quét từ Lớp 1 tỏa ra ngoài. Gặp cái `age` nào ĐẦU TIÊN, nó chốt luôn cái đó và dừng tìm kiếm.
- Khi tìm chữ `age` đứng một mình: Nó không thấy ở Lớp 1. Lên Lớp 2 (Tham số hàm), Á HA, thấy 1 `VarSymbol` tên là `age`. Chốt! Chữ `age` này chính là tham số. (Sự việc này che khuất luôn cái Field `age` ở Lớp 3. Đây gọi là hiện tượng **Variable Shadowing**).
- Khi tìm chữ `this.age`: Từ khóa `this` bắt buộc compiler BỎ QUA Lớp 1 và Lớp 2, nhảy thẳng ra Lớp 3 (Class Scope) để tìm. Nó sẽ chốt được `VarSymbol` là cái Field.

Nhờ việc ánh xạ chính xác mỗi cái tên trong AST trỏ tới đúng một `Symbol` trong bảng, compiler bắt đầu kiểm tra được Kiểu dữ liệu. Nó thấy `this.age` là `int`, `age` cũng là `int`. Suy ra lệnh gán `=` hoàn toàn hợp lệ.

---

## 4. Phép Thuật Refactoring Của IDE

Bây giờ bạn đã hiểu tại sao IntelliJ / Eclipse lại thông minh đến vậy.

Giả sử bạn có 10 file Java đều gọi biến `age`. Nhưng có file gọi `age` của `User`, có file gọi `age` của `Dog`.
Nếu bạn dùng lệnh "Find and Replace" đơn thuần của Notepad++ (Text-based), việc đổi chữ "age" thành "tuoi" sẽ làm hỏng toàn bộ code, biến tuổi chó thành tuổi người.

Nhưng khi bạn dùng tính năng **Refactor -> Rename** (Shift+F6) trên IntelliJ, nó sẽ không đổi theo Text.
Nó đổi tên theo cái **Symbol ID**.
1. Bạn trỏ con chuột vào biến `age` của `User` và bấm Rename.
2. IDE tra cứu ngược lên Symbol Table, lấy ra cái `VarSymbol` có ID = 12345 (Tượng trưng cho Field `age` của `User`).
3. IDE duyệt qua TẤT CẢ các AST của toàn bộ Project. Nó tìm xem những Node nào đang có đường dẫn trỏ (Reference) tới chính xác cái `VarSymbol` ID = 12345 này.
4. Gặp Node nào khớp, nó đổi text ở Node đó. Những Node trỏ tới ID khác (của `Dog`) bị lờ đi.

Đó là lý do Refactoring trong Java an toàn và mạnh mẽ hơn bất kỳ ngôn ngữ dynamic typing nào (như JavaScript hay Python - nơi compiler không thể xây dựng Symbol Table chính xác lúc code chưa chạy).

---

## 5. Interview Questions

**1. [Ngôn Ngữ] Trình biên dịch báo lỗi `Cannot resolve symbol 'MyClass'`. Lỗi này xảy ra ở giai đoạn nào của quá trình biên dịch (Parse AST hay Symbol Resolution)? Tại sao?**
- **Giải thích**: 
Lỗi này xảy ra ở giai đoạn **Symbol Resolution (Phân giải Ký hiệu)**, tức là Bước 4 (Analyze Phase) của `javac`.
Nó KHÔNG xảy ra ở bước Parse AST. Bởi vì khi bạn viết `MyClass obj = new MyClass();`, về mặt ngữ pháp (Syntax), câu văn này hoàn toàn đúng (Gồm Type, Identifier, Dấu bằng, từ khóa new, Constructor call). Bước Parse vẫn xây dựng AST thành công.
Tuy nhiên, khi đến bước Name Resolution, Compiler cầm chữ "MyClass" đi tra từ điển (Symbol Table) từ trong ra ngoài (từ Scope cục bộ, ra Scope của Class, ra Scope của Package, rồi tìm trong các lệnh `import`). Nó tìm không thấy cái tên nào khớp với "MyClass". 
Vì không tìm thấy, nó không biết `MyClass` là cái quái gì, do đó nó văng lỗi `Cannot resolve symbol` (Không thể phân giải/tìm thấy ký hiệu này). Lỗi này thường do bạn quên import, sai chính tả, hoặc thiếu thư viện trong Classpath.

---

## 6. References & Cross References
- **See Also**: [419-javac-Compiler.md](419-javac-Compiler.md), [420-AST.md](420-AST.md).
- **Concept**: Symbol Table, Name Resolution, Variable Shadowing, Scope (Lexical Scoping), IDE Refactoring.
