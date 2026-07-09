# 04 - Tính kế thừa (Inheritance)

## 1. Purpose

Chương này giải thích cơ chế **Kế thừa (Inheritance)** - cách để tái sử dụng mã nguồn và thiết lập mối quan hệ phân cấp (Hierarchy) giữa các đối tượng. 
Tuy nhiên, trong môi trường Enterprise hiện đại, kế thừa thường bị lạm dụng gây ra kiến trúc phần mềm cứng nhắc và khó bảo trì. Mục tiêu của chương này không chỉ là dạy bạn cách dùng từ khóa `extends`, mà còn giúp bạn nhận thức được các rủi ro, bài toán "Kim cương", và các giới hạn cốt lõi của tính Kế thừa trong Java.

## 2. Prerequisite

- Đã nắm vững `02-Constructor` và `03-Encapsulation`.
- Hiểu rõ ý nghĩa của Access Modifier `protected`.

## 3. Overview

Kế thừa cho phép một Class mới (Lớp con / Subclass) kế thừa các thuộc tính và phương thức từ một Class đã tồn tại (Lớp cha / Superclass).
Mối quan hệ Kế thừa luôn được mô tả bằng từ khóa **IS-A (Là một)**.
Ví dụ: Trưởng phòng (Manager) **LÀ MỘT** Nhân viên (Employee). Con chó (Dog) **LÀ MỘT** Động vật (Animal).

Trong Java, chúng ta sử dụng từ khóa `extends` để thiết lập mối quan hệ này. Kế thừa giúp bạn không phải viết lại (copy-paste) những đoạn code mà lớp cha đã có sẵn.

## 4. Core Concept

### 4.1. Những gì được và không được kế thừa?
Khi Lớp B `extends` Lớp A:
- **Được kế thừa:** Toàn bộ thuộc tính và phương thức mang quyền truy cập `public` hoặc `protected` (và cả `default` nếu chung package).
- **Không được kế thừa:** 
  - Thuộc tính/Phương thức `private` (Mặc dù chúng vẫn tồn tại trong bộ nhớ của Object lớp con, nhưng lớp con bị cấm chạm tay trực tiếp vào).
  - Các hàm Khởi tạo (Constructors) của lớp cha.

### 4.2. Ghi đè phương thức (Method Overriding)
Lớp con thừa hưởng tài sản của cha, nhưng nó hoàn toàn có quyền "cải tiến" tài sản đó theo cách riêng của mình. Hành động này gọi là **Ghi đè (Override)**.
- Khi Override, tên hàm, kiểu trả về và danh sách tham số phải **khớp chính xác 100%** với hàm của lớp cha.
- Luôn đặt Annotation `@Override` lên trên hàm để nhờ Trình biên dịch kiểm tra lỗi gõ sai chữ.

### 4.3. Từ khóa `super`
- `super` đại diện cho đối tượng Lớp Cha.
- `super.methodName()`: Gọi một phương thức bị che khuất của lớp cha.
- `super(...)`: Dùng trong Constructor của lớp con để gọi Constructor của lớp cha.

## 5. Internal Mechanism

### 5.1. Tổ tiên tối cao: `java.lang.Object`
Trong Java, mọi Class bạn viết ra (dù bạn không dùng từ khóa `extends`) đều ngầm định kế thừa từ một class tối cao tên là `Object`. Đây là lý do tại sao mọi class của bạn tự nhiên lại có sẵn các hàm như `toString()`, `equals()`, `hashCode()`. 
Dưới góc độ JVM, hệ thống Class giống như một cái cây khổng lồ (Class Tree) mà `Object` chính là cái gốc.

### 5.2. Tại sao Java cấm Đa kế thừa (Multiple Inheritance) đối với Class?
Ngôn ngữ C++ cho phép Lớp C kế thừa cùng lúc Lớp A và Lớp B. Java cấm tuyệt đối điều này để tránh **Bài toán Kim cương (Diamond Problem)**.
Giả sử: A và B đều có hàm tên là `print()`. Nếu C kế thừa cả A và B, và C gọi lệnh `print()`, Trình biên dịch (và cả JVM lúc runtime) sẽ bị "lú lẫn" không biết nên chạy hàm `print()` của A hay của B. Để ngôn ngữ an toàn và đơn giản, Java ra bộ luật: **Một Class chỉ được phép có DUY NHẤT một Class cha (Single Inheritance).**

## 6. Example

Dưới đây là mô hình hệ thống quản lý Nhân sự cơ bản:

```java
// Lớp Cha
public class Employee {
    protected String name; // protected để Manager nhìn thấy
    protected double baseSalary;

    public Employee(String name, double baseSalary) {
        this.name = name;
        this.baseSalary = baseSalary;
    }

    public double calculatePay() {
        return baseSalary;
    }
}

// Lớp Con
public class Manager extends Employee {
    private double bonus; // Thuộc tính riêng của quản lý

    public Manager(String name, double baseSalary, double bonus) {
        // BẮT BUỘC gọi Constructor của Cha ở dòng ĐẦU TIÊN
        super(name, baseSalary); 
        this.bonus = bonus;
    }

    // GHI ĐÈ hàm tính lương
    @Override
    public double calculatePay() {
        // Trưởng phòng = Lương cơ bản (gọi từ cha) + Thưởng
        return super.calculatePay() + this.bonus; 
    }
}
```

## 7. Common Mistakes

- **Nhầm lẫn giữa Overloading và Overriding:**
  - *Overloading (Nạp chồng):* Cùng tên hàm, nhưng KHÁC tham số (thường xảy ra trong CÙNG một class).
  - *Overriding (Ghi đè):* Cùng tên hàm, GIỐNG HỆT tham số (chỉ xảy ra giữa Class cha - Class con).
- **Lỗi `Implicit super constructor is undefined`:**
  Khi bạn viết Constructor cho lớp con, JVM tự động chèn ngầm lệnh `super();` vào dòng đầu tiên để khởi tạo lớp cha. Tuy nhiên, nếu lớp cha không có Default Constructor (vì bạn đã viết Constructor có tham số), JVM sẽ báo lỗi đỏ rực. Giải pháp: Bạn phải chủ động gõ lệnh `super(các_tham_số)` vào dòng đầu tiên của Constructor lớp con.

## 8. Edge Cases

- **Chặn kế thừa bằng `final`:**
  Nếu bạn thiết kế một Class cực kỳ quan trọng và không muốn bất kỳ ai khác kế thừa (sợ bị ghi đè làm hỏng logic), hãy thêm từ khóa `final` vào trước Class.
  Ví dụ: `public final class String`. Nhờ đó, class `String` của Java không thể bị kế thừa.
  Tương tự, thêm `final` vào trước hàm (Method) sẽ cấm class con Override hàm đó.
- **Mở rộng quyền truy cập khi Override:**
  Khi Override, lớp con KHÔNG ĐƯỢC PHÉP thu hẹp (restrict) quyền của cha. Nếu cha khai báo hàm `protected`, con có thể giữ nguyên `protected` hoặc mở rộng thành `public`. Nhưng con tuyệt đối không được bóp nghẹt thành `private` (sẽ lỗi compile).

## 9. Performance Consideration

- **Cây kế thừa quá sâu (Deep Inheritance Tree):**
  Nếu bạn thiết kế `A -> B -> C -> ... -> Z` (Sâu 20 tầng). Khi Z gọi một hàm kế thừa từ A, JVM (quá trình Dynamic Dispatch) phải mất thời gian duyệt ngược lên qua 20 tầng để tìm thấy địa chỉ thực sự của hàm đó. Dù JIT Compiler có tối ưu, thiết kế này làm tăng độ phức tạp bộ nhớ, gây khó khăn cho Garbage Collector và khiến hệ thống khó nâng cấp.

## 10. Best Practices

- **Liskov Substitution Principle (LSP):**
  Chữ L trong SOLID. Nguyên tắc này dạy rằng: **Đối tượng của lớp con phải CÓ THỂ thay thế hoàn toàn cho đối tượng của lớp cha mà không làm hệ thống chạy sai.** 
  Ví dụ: Bạn có class `Chim` với hàm `bay()`. Nếu bạn tạo class `ChimCánhCụt` extends `Chim`, nhưng trong hàm `bay()` của chim cánh cụt bạn lại ném ra lỗi `UnsupportedOperationException`, bạn đã vi phạm LSP. (Cách giải quyết: Đừng cho Chim Cánh Cụt kế thừa từ Chim biết bay).
- **Đừng lạm dụng Kế thừa chỉ để dùng chung vài dòng code!**
  Nếu Class A có hàm in hóa đơn, Class B cũng muốn in hóa đơn. Đừng bắt B kế thừa A nếu B không thực sự LÀ MỘT (`IS-A`) A. 
  *(Chúng ta sẽ học giải pháp cho vấn đề này ở chương 08 - Composition vs Inheritance).*

## 11. Interview Questions

1. **Tại sao ngôn ngữ Java không hỗ trợ Đa kế thừa (Multiple Inheritance) ở cấp độ Class?**
   *Gợi ý:* Để ngăn chặn Bài toán Kim cương (Diamond Problem), tránh xung đột khi 2 lớp cha có các phương thức trùng tên và cấu trúc.
2. **Annotation `@Override` có tác dụng gì? Chuyện gì xảy ra nếu tôi không dùng nó?**
   *Gợi ý:* Không dùng nó chương trình vẫn chạy. Tuy nhiên, `@Override` chỉ định Trình biên dịch kiểm tra giúp bạn. Nếu bạn gõ sai chính tả tên hàm của lớp cha (ví dụ cha là `run()`, bạn gõ `runn()`), nếu không có `@Override`, nó sẽ tạo ra một hàm mới tĩnh lặng, gây bug ẩn (logic lỗi). Có `@Override`, trình biên dịch sẽ bóc phốt lỗi đó ngay lập tức.
3. **Thuộc tính `private` của lớp cha có được lớp con kế thừa không?**
   *Gợi ý:* KHÔNG. Lớp con không có quyền truy cập trực tiếp. Tuy nhiên, thuộc tính đó vẫn nằm trong vùng nhớ của lớp con khi khởi tạo, và chỉ có thể truy xuất thông qua các hàm `public/protected` (Getters/Setters) kế thừa từ lớp cha.

## 12. Exercises

**Bài tập phát hiện lỗi biên dịch:**
Hãy tạo một dự án thực hành:
1. Tạo class `Vehicle` có thuộc tính `private int speed` và constructor `public Vehicle(int speed)`.
2. Tạo class `Car extends Vehicle`. Cố gắng truy cập biến `speed` trực tiếp từ trong `Car`. Quan sát lỗi IDE báo.
3. Trong `Car`, hãy tạo một constructor trống `public Car() {}`. Quan sát lỗi báo vắng mặt `super()`. Sửa lỗi đó.

## 13. References

- [JLS - Chapter 8.1.4: Superclasses and Subclasses](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.1.4)
- [The Diamond Problem in Java](https://www.baeldung.com/java-diamond-problem)
