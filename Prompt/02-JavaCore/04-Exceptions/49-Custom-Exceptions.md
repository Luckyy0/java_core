# 49 - Ngoại lệ Tự định nghĩa (Custom Exceptions)

## 1. Purpose

Trong hệ thống của Java, có hàng trăm loại Ngoại lệ được dựng sẵn: `NullPointerException`, `FileNotFoundException`... Tuy nhiên, nếu bạn xây dựng phần mềm Ngân hàng và khách hàng cố tình rút 1 tỷ trong khi tài khoản chỉ có 10 nghìn đồng, bạn không thể tìm thấy cái lỗi nào của Java có tên là "KhôngĐủTiền".
Lúc này, bạn phải Tự chế tạo ra một quả bom Ngoại lệ mang đậm tính Nghiệp vụ (Business Logic) của riêng bạn. Chương này sẽ hướng dẫn bạn cách trở thành một "Chuyên gia chế tạo bom" (Custom Exceptions) và làm thế nào để ném quả bom đó vào hệ thống.

## 2. Prerequisite

- Đã đọc `48-Exceptions.md` (Hiểu về Checked và Unchecked Exceptions).
- Đã đọc `35-Inheritance.md` (Kế thừa Class).

## 3. Overview

**Hai từ khóa sinh tử:**
Để sử dụng Ngoại lệ do mình tự chế, bạn phải phân biệt được 2 từ khóa:
- **`throw` (Động từ Ném - Không có 's'):** Dùng ĐỂ KÍCH NỔ quả bom ngay tại dòng code đó. (Ví dụ: `throw new Exception();`). Lệnh này sẽ lập tức cắt đứt luồng chạy hiện tại.
- **`throws` (Khai báo - Có chữ 's'):** Dùng CẮM BIỂN CẢNH BÁO ở ngay tên hàm. Nó báo cho những người gọi hàm này biết rằng: *"Cẩn thận, hàm này có thể văng ra quả bom loại X đấy, lo mà giăng lưới try-catch đi"*.

## 4. Core Concept

**Làm sao để tự tạo một Custom Exception?**
Rất đơn giản, bạn chỉ cần tạo một Class bình thường và cho nó kế thừa (extends) từ một trong hai tổ tiên:
1. `extends Exception`: Bạn sẽ tạo ra một **Checked Exception**. Người dùng hàm của bạn BẮT BUỘC phải viết `try-catch`.
2. `extends RuntimeException`: Bạn sẽ tạo ra một **Unchecked Exception**. Người dùng hàm được tự do, không bị ép phải viết `try-catch`. (Đây là xu hướng hiện đại).

## 5. Internal Mechanism

Bản chất của một Custom Exception chỉ là một Class truyền tải thông điệp (Message). Khi bạn gọi lệnh `throw`, JVM sẽ cấp phát bộ nhớ cho Object đó, ghim vào đó thông tin Lịch sử gọi hàm (Stack Trace), và bắt đầu quá trình Cuộn ngược Stack (Stack Unwinding) y hệt như các lỗi có sẵn của Java.

## 6. Example

**Xây dựng Ngoại lệ Không Đủ Tiền (Unchecked Exception):**

```java
// 1. Tạo Class lỗi riêng
// Kế thừa RuntimeException để không ép người khác phải try-catch mệt mỏi
class InsufficientFundsException extends RuntimeException {
    
    // Hàm khởi tạo nhận vào lời nhắn báo lỗi
    public InsufficientFundsException(String message) {
        // Chuyền lời nhắn lên cho Lớp cha (RuntimeException) quản lý
        super(message);
    }
}

class BankAccount {
    private double balance = 50000;

    // 2. Cắm biển cảnh báo "throws" trên hàm
    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            // 3. KÍCH NỔ BOM bằng "throw"
            throw new InsufficientFundsException("Số dư không đủ! Bạn chỉ còn: " + balance);
            // CODE SAU LỆNH THROW SẼ KHÔNG BAO GIỜ ĐƯỢC CHẠY
        }
        balance -= amount;
        System.out.println("Rút thành công: " + amount);
    }
}

public class CustomExceptionDemo {
    public static void main(String[] args) {
        BankAccount myAcc = new BankAccount();
        
        try {
            myAcc.withdraw(1000000); // Cố tình rút 1 triệu
        } catch (InsufficientFundsException e) {
            // Hứng bom và in ra màn hình
            System.out.println("Lỗi nghiệp vụ: " + e.getMessage());
        }
    }
}
```

## 7. Common Mistakes

- **Nhầm lẫn tai hại giữa `throw` và `throws`:** Rất nhiều bạn viết `throws new Exception()` hoặc `public void do() throw Exception`. Đây là lỗi cú pháp cơ bản nhất. Hãy nhớ: `throws` nằm ở chữ ký hàm (Method signature), `throw` nằm trong thân hàm.
- **Kế thừa `Exception` (Checked) một cách vô tội vạ:** Nếu bạn tạo một lỗi là Checked Exception, thì cứ ai gọi hàm của bạn là phải viết `try-catch`. Hệ quả là code của cả một dự án sẽ tràn ngập hàng ngàn chữ `try-catch` lồng nhau. Đọc code vô cùng nhức mắt (Gọi là hội chứng Boilerplate Code).

## 8. Edge Cases

**Chaining Exceptions (Ném lỗi dây chuyền):**
Đôi khi bạn bắt được một Lỗi hệ thống (Ví dụ `SQLException` - Lỗi kết nối DB), nhưng bạn KHÔNG MUỐN ném cái lỗi khô khan đó cho người dùng (Khách hàng) đọc. Bạn muốn ném một Lỗi nghiệp vụ (Custom Exception). 
Bạn sẽ gói cái lỗi gốc (cause) vào trong quả bom mới và ném đi.
```java
try {
    // connect DB
} catch (SQLException e) {
    // Ném lỗi mới, nhưng vẫn nhét thằng 'e' (lỗi cũ) vào làm tham số thứ 2
    throw new DatabaseConnectionException("Không thể kết nối máy chủ", e);
}
```
Nhờ giữ lại `e`, sau này bạn đọc Log sẽ biết chính xác Mầm mống (Root Cause) gây ra lỗi là do đâu.

## 9. Performance Consideration

(Như đã nhắc ở Bài 48).
Một khi bạn dùng chữ `throw`, hệ thống phải tạm dừng để thu thập thông tin Lịch sử gọi hàm (Stack trace). Nó rất tốn tài nguyên. 
Nhiều bạn lợi dụng Custom Exception để làm điều hướng Logic. 
Ví dụ: Kiểm tra mật khẩu dài 8 ký tự. Lẽ ra chỉ cần `if (pass.length < 8) return false;` thì lại đi viết `throw new PasswordTooShortException()`. Việc này làm ứng dụng bị chậm đi vô ích. Tuyệt đối chỉ dùng Exception cho những luồng "Bất thường" chứ không dùng cho luồng "Xác thực dữ liệu" (Validation) thông thường.

## 10. Best Practices

- **LỜI KHUYÊN TỪ SPRING FRAMEWORK:** Trong các dự án Java hiện đại, 99% Custom Exceptions nên được kế thừa từ **`RuntimeException`** (Unchecked Exception). 
Tại sao? Vì nó giải phóng lập trình viên khỏi việc phải viết `try-catch` liên tục. Thay vào đó, trong một ứng dụng Web, người ta chỉ viết ĐÚNG 1 CÁI `try-catch` to đùng ở lớp ngoài cùng (Global Exception Handler) để chụp tất cả các bom quăng ra và biến chúng thành mã JSON báo lỗi trả về cho Khách hàng. Code của bạn sẽ cực kỳ sạch đẹp.

## 11. Interview Questions

1. **Phân biệt `throw` và `throws`?**
   *Gợi ý:* `throw` để ném 1 đối tượng ngoại lệ cụ thể từ trong code. `throws` dùng trên khai báo hàm để chỉ định những ngoại lệ mà hàm này có khả năng sẽ ném ra (ép người gọi phải xử lý nếu đó là Checked Exception).
2. **Trong dự án thực tế, bạn sẽ ưu tiên tạo Custom Exception kế thừa từ `Exception` hay `RuntimeException`? Tại sao?**
   *Gợi ý:* Ưu tiên `RuntimeException` (Unchecked). Vì nó giúp code sạch hơn, tránh bị ép buộc phải `try-catch` lan truyền qua hàng chục lớp khác nhau làm rối mã nguồn, phù hợp với kiến trúc xử lý lỗi tập trung (Global Exception Handling).

## 12. Exercises

1. Viết một Custom Exception mang tên `InvalidAgeException` (Kế thừa RuntimeException).
2. Viết một hàm `void register(int age)`. Bên trong kiểm tra, nếu `age < 18`, kích nổ quả bom `InvalidAgeException` kèm lời nhắn "Bạn chưa đủ 18 tuổi".
3. Gọi hàm `register(15)` trong hàm main (không cần try-catch). Chạy chương trình và xem Console in ra dòng chữ đỏ do chính bạn tạo ra.

## 13. References

- [Baeldung - Custom Exceptions in Java](https://www.baeldung.com/java-new-custom-exception)
