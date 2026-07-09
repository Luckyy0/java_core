# 16 - Phương thức (Methods)

## 1. Purpose

Nếu Biến (Variables) dùng để lưu trữ dữ liệu, thì Phương thức (Methods - hay còn gọi là Hàm) dùng để **xử lý dữ liệu**. Chương này hướng dẫn bạn cách đóng gói một khối lệnh (Block of code) thành một đơn vị độc lập có thể tái sử dụng nhiều lần. Việc nắm vững cách viết hàm chuẩn mực là bước đầu tiên để chuyển từ việc "viết code chạy được" sang "viết code sạch" (Clean Code).

## 2. Prerequisite

- Đã đọc `12-Variables.md` và `13-Data-Types.md`.
- Hiểu cấu trúc của bộ nhớ Stack (đã học ở `08-Memory-Model.md`).

## 3. Overview

Thử tưởng tượng bạn phải viết code để kiểm tra tính hợp lệ của số điện thoại tại 5 màn hình khác nhau trong ứng dụng. Nếu copy-paste đoạn code đó 5 lần, đến khi luật đổi (thêm đầu số mới), bạn phải sửa ở 5 chỗ. Khả năng cao bạn sẽ quên và tạo ra Bug.
Giải pháp: Đóng gói đoạn code đó vào một Hàm tên là `isValidPhoneNumber()`. Ở 5 màn hình kia, bạn chỉ cần GỌI tên hàm ra là xong.
**Cấu trúc cơ bản của một Hàm:**
```java
[Phạm vi truy cập] [static/non-static] [Kiểu trả về] [Tên hàm] ([Danh sách tham số]) {
    // Thân hàm
    return [Kết quả];
}
```

## 4. Core Concept

**Các thành phần của Hàm:**
1. **Phạm vi truy cập (Access Modifiers):** Xác định ai được quyền gọi hàm này (`public`, `private`, `protected`). Sẽ học sâu ở phần OOP.
2. **Kiểu trả về (Return Type):** Hàm tính toán xong sẽ trả lại cho bạn cái gì? (Ví dụ: `int`, `String`, `boolean`). Nếu hàm chỉ làm nhiệm vụ (như in ra màn hình) mà không trả về kết quả gì, dùng từ khóa `void`.
3. **Tên hàm (Method Name):** Phải viết theo quy tắc `camelCase` và luôn bắt đầu bằng một **Động từ** (Ví dụ: `calculateSalary`, `printReport`).
4. **Tham số (Parameters):** Những nguyên liệu đầu vào mà hàm cần để thực thi (ví dụ: cần 2 số nguyên để tính tổng).
5. **Lệnh `return`:** Lệnh bắt buộc (nếu kiểu trả về khác `void`) để kết thúc hàm và phóng giá trị ra ngoài.

## 5. Internal Mechanism

**Điều gì xảy ra trong RAM (Stack) khi gọi Hàm?**
Như đã học ở bài `08-Memory-Model`, mỗi Luồng (Thread) có một ngăn xếp (Stack).
1. Khi bạn gọi hàm `A()`, JVM tạo ra một cái khung gọi là **Stack Frame** và đặt lên đỉnh Stack. Trong khung này chứa toàn bộ tham số và biến cục bộ của hàm `A`.
2. Nếu hàm `A()` gọi tiếp hàm `B()`, một Stack Frame mới cho `B` lại được xếp đè lên trên `A`.
3. Khi hàm `B()` gặp lệnh `return` (kết thúc), Stack Frame của `B` **bị phá hủy hoàn toàn**. Bộ nhớ của nó được giải phóng tức thì. Dữ liệu kết quả được ném ngược về cho `A` ở dưới. (Đó là lý do các biến cục bộ trong hàm biến mất sau khi hàm kết thúc).

## 6. Example

**Ví dụ định nghĩa và gọi hàm:**

```java
public class MethodDemo {
    
    // 1. Hàm KHÔNG trả về giá trị (dùng void)
    public static void sayHello(String name) {
        System.out.println("Xin chào, " + name + "!");
        // Lệnh return ở đây là tùy chọn, chỉ dùng nếu muốn kết thúc hàm sớm.
    }

    // 2. Hàm CÓ trả về giá trị (dùng int)
    public static int addNumbers(int a, int b) {
        int sum = a + b;
        return sum; // Phóng kết quả ra ngoài
        // System.out.println("Không được viết code ở đây!"); -> Lỗi Unreachable code
    }

    // Hàm main (Điểm bắt đầu của ứng dụng)
    public static void main(String[] args) {
        // Gọi hàm void
        sayHello("Java Developer");
        
        // Gọi hàm có return và hứng kết quả vào biến
        int total = addNumbers(5, 7);
        System.out.println("Tổng là: " + total);
    }
}
```

## 7. Common Mistakes

- **Lỗi Unreachable Code:** Viết code ngay bên dưới dòng lệnh `return`. Java sẽ báo lỗi vì dòng `return` đã đuổi luồng thực thi ra khỏi hàm rồi, code phía dưới vĩnh viễn không bao giờ được chạy tới.
- **Lỗi "Missing return statement":** Bạn khai báo hàm trả về `boolean`, bạn viết lệnh `if` có `return true;`, nhưng bạn quên viết `return false;` ở ngoài cùng. Java sẽ báo lỗi vì trình biên dịch sợ rằng nếu điều kiện `if` sai, hàm sẽ không có kết quả để trả về.
- **Nhầm lẫn giữa Tham số (Parameters) và Đối số (Arguments):**
  - **Parameter:** Các biến được khai báo *khi định nghĩa hàm* (Ví dụ `int a, int b` trong `addNumbers`).
  - **Argument:** Các giá trị thực tế truyền vào *khi gọi hàm* (Ví dụ `5, 7`).

## 8. Edge Cases

- **Gọi hàm non-static từ hàm static:**
  Hàm `main` có chữ `static`. Nếu bạn tạo một hàm `public void calculate()` (không có chữ static) và gọi nó trực tiếp trong hàm `main`, Java sẽ chửi bạn bằng lỗi kinh điển: *“Non-static method cannot be referenced from a static context”*. 
  *(Lý do vì sao sẽ được giải thích kỹ ở phần OOP: Hàm static thuộc về tập thể Class, hàm non-static thuộc về cá nhân Object. Tập thể thì không thể biết cá nhân nào để gọi, trừ khi bạn phải dùng chữ `new` để tạo cá nhân đó ra).*

## 9. Performance Consideration

(Không có vấn đề hiệu năng đáng kể ở mức cơ bản, ngoại trừ việc nếu bạn đệ quy vô tận thì bị lỗi `StackOverflowError` như đã học ở Bài 08).

## 10. Best Practices

Đây là các quy tắc VÀNG của Clean Code (Code sạch) dành cho Hàm:
1. **Quy tắc 1 nhiệm vụ (Single Responsibility):** Một hàm CHỈ NÊN LÀM 1 VIỆC DUY NHẤT. Nếu hàm có tên là `validateEmail()` thì nó chỉ kiểm tra email đúng sai, tuyệt đối KHÔNG ĐƯỢC ngầm định gửi email đi trong hàm đó.
2. **Kích thước:** Hàm lý tưởng chỉ nên dài từ **10 đến 30 dòng code**. Nếu hàm của bạn dài đến 100 dòng, hãy chia nhỏ nó ra thành nhiều hàm con (Kỹ thuật Extract Method).
3. **Số lượng tham số:** Tốt nhất là 0-2 tham số. 3 tham số là tạm chấp nhận. Từ 4 tham số trở lên, bạn nên gom chúng lại thành một Object truyền vào. Viết hàm có 10 tham số là một tội ác.

## 11. Interview Questions

1. **Từ khóa `void` có ý nghĩa gì trong khai báo hàm?**
   *Gợi ý:* Cho biết hàm này thực thi công việc nhưng không ném trả về bất kỳ kết quả dữ liệu nào cho người gọi nó.
2. **Điều gì sẽ xảy ra nếu một hàm đệ quy không có điểm dừng (base case)?**
   *Gợi ý:* Mỗi lần gọi hàm, một Stack Frame mới được đè lên Stack. Khi đệ quy vô tận, Stack bị lấp đầy và gây ra lỗi tràn bộ nhớ `StackOverflowError` làm sập chương trình.
3. **Tại sao nên viết các hàm thật ngắn gọn thay vì viết tất cả vào trong 1 hàm duy nhất?**
   *Gợi ý:* Để tái sử dụng code (Reusability), dễ dàng viết mã kiểm thử (Unit test), và tăng tính dễ hiểu (Readability) khi đọc lại code.

## 12. Exercises

1. Viết một hàm tên là `calculateFactorial` nhận vào một số nguyên `n` và trả về kết quả kiểu `long` (Giai thừa của n).
2. Gọi hàm đó bên trong hàm `main` và in kết quả của 5! ra màn hình.

## 13. References

- [Oracle Java Tutorials - Defining Methods](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)
- [Clean Code by Robert C. Martin - Chapter 3: Functions](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
