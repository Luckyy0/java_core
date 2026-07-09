# 05 - Tính đa hình (Polymorphism)

## 1. Purpose

Chương này giải mã **Đa hình (Polymorphism)** - được mệnh danh là "Linh hồn" của Lập trình Hướng đối tượng. 
Kế thừa (Inheritance) chỉ là bước đệm để thiết lập quan hệ. Đa hình mới là công cụ thực sự giúp các hệ thống Enterprise đạt được tính mở rộng (Scalability) và linh hoạt. Mục tiêu là giúp bạn hiểu cách một biến tham chiếu có thể "đóng vai" nhiều kiểu đối tượng khác nhau và cách JVM tự động chọn đúng hành vi để thực thi ngay trong lúc chạy (Runtime).

## 2. Prerequisite

- Đã nắm vững chương `04-Inheritance`.
- Hiểu rõ sự khác biệt giữa Khai báo biến (Reference Variable) trên Stack và Khởi tạo đối tượng (Object) trên Heap.

## 3. Overview

**Polymorphism** xuất phát từ tiếng Hy Lạp: *Poly* (Nhiều) và *Morph* (Hình thái). 
Trong Java, Đa hình có nghĩa là: **Một thao tác (Method call) có thể có nhiều hành vi khác nhau tùy thuộc vào đối tượng thực sự đang thực hiện thao tác đó.**

Hãy tưởng tượng bạn ra lệnh: `"Hát đi!"`. 
Nếu người nhận lệnh là một ca sĩ Opera, họ sẽ hát giọng cao. Nếu là một Rapper, họ sẽ đọc Rap. Cùng một lệnh gọi (Hát), nhưng hành vi (cách hát) thay đổi linh hoạt tùy theo đối tượng thực tế.

Đa hình chia làm 2 loại:
1. **Compile-time Polymorphism (Đa hình lúc biên dịch):** Đạt được thông qua Nạp chồng phương thức (Method Overloading).
2. **Runtime Polymorphism (Đa hình lúc chạy):** Đạt được thông qua Ghi đè phương thức (Method Overriding) kết hợp với Ép kiểu lên (Upcasting). Đây là loại chúng ta tập trung trong chương này.

## 4. Core Concept

### 4.1. Upcasting (Ép kiểu lên)
Đây là chìa khóa của Đa hình. Bạn có thể dùng một **Biến tham chiếu kiểu LỚP CHA** để trỏ tới một **Đối tượng LỚP CON**.
```java
// Ép kiểu lên (Upcasting) - An toàn 100%
Animal myPet = new Dog(); 
```
Lúc này, `myPet` (kiểu Animal) bị giới hạn tầm nhìn: Nó chỉ có thể gọi được các hàm mà class `Animal` đã định nghĩa. Nó không thể gọi các hàm riêng của `Dog` (như `fetchBall()`).

### 4.2. Runtime Polymorphism (Dynamic Binding)
Mặc dù biến `myPet` thuộc kiểu `Animal`, nhưng nếu bạn gọi `myPet.makeSound()`, và `Dog` có Ghi đè (Override) hàm này, Java sẽ **bỏ qua hàm của Animal và chạy hàm của Dog**.
Hành vi được quyết định bởi Đối tượng thật sự trên Heap (`new Dog()`), chứ không phải kiểu của biến trên Stack (`Animal`).

### 4.3. Downcasting (Ép kiểu xuống)
Nếu bạn thực sự muốn gọi hàm `fetchBall()` của chó, bạn phải ép kiểu biến `myPet` trở về lại thành chó.
```java
Dog myDog = (Dog) myPet; // Downcasting
myDog.fetchBall();
```

## 5. Internal Mechanism

### Bí mật của `invokevirtual` và V-Table
Khi trình biên dịch `javac` dịch dòng code `myPet.makeSound()`, nó nhìn thấy `myPet` là kiểu `Animal`. Nhưng nó **không hề biết** chắc chắn lúc chạy `myPet` sẽ trỏ tới con chó, con mèo hay con bò. Nó chỉ ghi chú vào Bytecode một lệnh là: `invokevirtual Animal.makeSound()`.

Đến lúc chạy (Runtime), JVM duy trì một bảng gọi là **Virtual Method Table (vtable)** cho mỗi class. 
Khi gặp lệnh `invokevirtual`, JVM sẽ làm 2 bước:
1. Nhìn vào Heap xem `myPet` thực chất là cái gì? (À, nó là Object của class `Dog`).
2. Mở bảng `vtable` của class `Dog` ra. Tra cứu xem địa chỉ thực sự của hàm `makeSound` nằm ở đâu trong bộ nhớ, rồi mới nhảy tới đó để chạy.
Cơ chế "Quyết định muộn" này gọi là **Dynamic Method Dispatch (Điều hướng phương thức động)**.

## 6. Example

Hệ thống xử lý thanh toán (Payment System) trong Enterprise:

```java
// 1. Lớp Cha
public class PaymentMethod {
    public void pay(double amount) {
        System.out.println("Thanh toán " + amount + " bằng phương thức mặc định.");
    }
}

// 2. Các Lớp Con
public class CreditCard extends PaymentMethod {
    @Override
    public void pay(double amount) {
        System.out.println("Tính phí quẹt thẻ 2%. Đã thanh toán " + amount + " qua Visa/Mastercard.");
    }
}

public class EWallet extends PaymentMethod {
    @Override
    public void pay(double amount) {
        System.out.println("Miễn phí giao dịch. Đã thanh toán " + amount + " qua Ví điện tử Momo.");
    }
}

// 3. Class Xử lý (Sức mạnh của Đa hình)
public class CheckoutService {
    // Hàm này CHỈ NHẬN MỘT THAM SỐ LỚP CHA duy nhất
    public void processOrder(PaymentMethod method, double amount) {
        // ĐA HÌNH: JVM tự biết gọi pay() của thẻ hay của ví tùy vào Object truyền vào
        method.pay(amount); 
    }
}

public class Main {
    public static void main(String[] args) {
        CheckoutService service = new CheckoutService();
        
        // Upcasting lúc truyền tham số
        service.processOrder(new CreditCard(), 500); // In ra dòng của CreditCard
        service.processOrder(new EWallet(), 500);    // In ra dòng của EWallet
    }
}
```
*Lợi ích:* Ngày mai công ty thêm thanh toán bằng Crypto. Hàm `processOrder` KHÔNG CẦN SỬA MỘT DÒNG CODE NÀO. Chỉ cần tạo class `Crypto` extends `PaymentMethod`. Đây chính là kiến trúc sạch!

## 7. Common Mistakes

- **"Đa hình Thuộc tính" (Field Polymorphism):** 
  Rất nhiều người bị lừa ở điểm này. Đa hình **CHỈ áp dụng cho Phương thức (Methods)**. KHÔNG áp dụng cho Biến (Fields).
  Nếu cả Lớp Cha và Lớp Con đều khai báo `int x = 10` (cha) và `int x = 20` (con).
  Khi bạn viết `Cha obj = new Con(); System.out.println(obj.x);`, kết quả luôn là `10`. Biến được quyết định bởi kiểu tham chiếu lúc compile (Static binding), không phải Object lúc runtime.
- **Lỗi `ClassCastException` do Downcasting mù quáng:**
  ```java
  Animal a = new Cat();
  Dog d = (Dog) a; // Lỗi RUNTIME CRASH ngay lập tức vì Mèo không thể ép thành Chó.
  ```

## 8. Edge Cases

- **Pattern Matching cho `instanceof` (Java 16+):**
  Để tránh lỗi `ClassCastException`, chúng ta thường dùng `instanceof` để kiểm tra kiểu trước khi Downcasting. Từ Java 16, mã nguồn trở nên siêu gọn:
  ```java
  // Cách cũ (Java 15 trở xuống)
  if (animal instanceof Dog) {
      Dog d = (Dog) animal;
      d.bark();
  }
  
  // Cách mới (Java 16+)
  if (animal instanceof Dog d) {
      d.bark(); // 'd' tự động được ép kiểu thành Dog và sẵn sàng sử dụng
  }
  ```
- **Hàm `static`, `private`, `final` không hỗ trợ Đa hình:**
  Vì các hàm này không thể bị Ghi đè (Override), JVM sẽ dùng cơ chế Static Binding (quyết định ngay lúc biên dịch) thay vì tra cứu vtable. 

## 9. Performance Consideration

- **Overhead của Dynamic Dispatch (`invokevirtual`):**
  Việc tra cứu vtable ở Runtime đương nhiên tốn CPU hơn so với việc gọi thẳng địa chỉ hàm. Tuy nhiên, JIT Compiler của JVM có các kỹ thuật tối ưu hóa siêu phàm như **Monomorphic/Bimorphic Inline Caching**. Nếu nó thấy một hàm đa hình thực tế chỉ gọi đến một đối tượng `Dog` lặp đi lặp lại hàng triệu lần trong vòng lặp, nó sẽ gỡ bỏ quá trình tra cứu và gọi trực tiếp. Do đó, đừng bao giờ lo lắng về hiệu suất của Đa hình. Hãy ưu tiên thiết kế mã nguồn đẹp.

## 10. Best Practices

- **Code to an Interface / Superclass:**
  Trong các hàm, tham số truyền vào hoặc kiểu trả về nên để là Lớp cha hoặc Giao diện (Interface) chung nhất có thể (Ví dụ dùng `List` thay vì `ArrayList`). Nó giúp mã nguồn mềm dẻo, tuân thủ nguyên lý **Open/Closed Principle (OCP - Mở rộng thì dễ, Sửa đổi thì đóng)**.
- **Hạn chế dùng `instanceof`:**
  Nếu bạn thấy code của mình có một dãy dài `if (obj instanceof A) ... else if (obj instanceof B) ...`, đó là dấu hiệu của "Code thối" (Code smell). Hãy xem xét việc để Class A và B tự Override phương thức để giải quyết bài toán bằng Đa hình tự nhiên.

## 11. Interview Questions

1. **Sự khác biệt giữa Đa hình Compile-time (Static) và Đa hình Runtime (Dynamic) là gì?**
   *Gợi ý:* Compile-time được thực hiện bằng Overloading (JVM quyết định gọi hàm nào dựa vào tham số truyền vào lúc biên dịch). Runtime được thực hiện bằng Overriding (JVM quyết định gọi hàm nào dựa vào Object thực sự trên Heap lúc chạy).
2. **Liệu Java có Đa hình dành cho Thuộc tính (Variables) không?**
   *Gợi ý:* Không. Field hiding (che khuất biến) sử dụng Static binding. Thuộc tính được quyết định bởi kiểu của biến tham chiếu, không phải kiểu của Object.
3. **Từ khóa `instanceof` dùng để làm gì và tính năng Pattern Matching (Java 16) cải thiện nó ra sao?**
   *Gợi ý:* Dùng để kiểm tra kiểu đối tượng thực sự trước khi Downcasting. Pattern matching giúp gộp bước kiểm tra và khởi tạo biến ép kiểu vào làm một.

## 12. Exercises

**Bài tập Thiết kế hệ thống Đa hình:**
1. Tạo một lớp cha `Shape` có phương thức `public void draw()`.
2. Tạo 2 lớp con `Circle` và `Square` kế thừa từ `Shape`, Override hàm `draw()` để in ra cách vẽ tương ứng.
3. Trong hàm `main`, tạo một mảng chứa các hình: `Shape[] shapes = { new Circle(), new Square(), new Circle() };`.
4. Dùng một vòng lặp `for-each` duyệt qua mảng `shapes` và gọi `shape.draw()`. Bạn sẽ thấy sức mạnh của Đa hình khi 1 lệnh duy nhất tự động phân nhánh ra nhiều kết quả.

## 13. References

- [JLS - Chapter 15.12: Method Invocation Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12)
- [JEP 394: Pattern Matching for instanceof](https://openjdk.org/jeps/394)
