# 01 - Lớp và Đối tượng (Class and Object)

## 1. Purpose

Chương này là cánh cửa bước vào thế giới **Lập trình Hướng Đối Tượng (Object-Oriented Programming - OOP)**. Mục tiêu không chỉ là học cú pháp `class` và `new`, mà là hiểu được tư duy mô hình hóa thế giới thực vào trong code. Chúng ta sẽ giải phẫu sự khác biệt giữa Lớp (Bản thiết kế) và Đối tượng (Thực thể), đồng thời khám phá cách máy ảo Java (JVM) cấp phát bộ nhớ cho chúng ở tầng thấp.

## 2. Prerequisite

- Đã hoàn thành module `01-Java-Foundation`.
- Nắm vững khái niệm biến tham chiếu (Reference Variables) và phân biệt được Stack / Heap memory.

## 3. Overview

Trước khi OOP ra đời, lập trình thủ tục (Procedural Programming - như ngôn ngữ C) thống trị. Dữ liệu và các hàm xử lý dữ liệu bị tách rời nhau, khiến các dự án lớn trở thành một mớ bòng bong không thể kiểm soát (Spaghetti code).

Java giải quyết vấn đề này bằng OOP. Trong OOP, **Lớp (Class)** và **Đối tượng (Object)** là hai khái niệm nền tảng:
- Gom nhóm dữ liệu (Trạng thái - State) và các hàm xử lý dữ liệu đó (Hành vi - Behavior) vào chung một khối duy nhất gọi là Đối tượng.
- Giúp mã nguồn dễ quản lý, dễ tái sử dụng và sát với cách con người nhìn nhận thế giới thực hơn.

## 4. Core Concept

### 4.1. Lớp (Class) - Bản thiết kế
Class không phải là dữ liệu thực tế. Nó chỉ là một **Bản thiết kế (Blueprint/Template)**. Giống như bản vẽ kỹ thuật của một chiếc xe ô tô. Bản vẽ quy định xe sẽ có 4 bánh, có động cơ, có hành vi là "chạy", nhưng bản thân tờ giấy bản vẽ thì không thể chạy được.

Một Class bao gồm 2 thành phần chính:
- **Thuộc tính (Fields / Attributes / State):** Các biến lưu trữ dữ liệu.
- **Phương thức (Methods / Behavior):** Các hàm thực thi hành động.

### 4.2. Đối tượng (Object / Instance) - Thực thể
Object là sản phẩm thực tế được tạo ra từ bản vẽ (Class). Từ một bản vẽ xe ô tô, nhà máy có thể sản xuất ra hàng triệu chiếc xe thật. Mỗi chiếc xe (Object) có một màu sắc riêng, một tốc độ hiện tại riêng (State khác nhau), nhưng tất cả đều chia sẻ chung thiết kế từ Class gốc.

Hành động tạo ra một Object từ một Class được gọi là **Khởi tạo (Instantiation)**, sử dụng từ khóa `new`.

## 5. Internal Mechanism

Chuyện gì xảy ra bên trong bộ nhớ JVM khi bạn viết lệnh: `Car myCar = new Car();` ?

Đây là một lệnh bao gồm 3 bước tách biệt:

1. **`new Car()` (Khởi tạo trên Heap):** 
   JVM nhìn thấy từ khóa `new`. Nó lập tức chạy vào khu vực bộ nhớ **Heap**, tìm một khoảng trống đủ lớn để chứa tất cả các thuộc tính của `Car`. Nó cấp phát vùng nhớ này, gán các giá trị mặc định (vd: số thì bằng 0, chữ thì bằng null), và cuối cùng sinh ra một địa chỉ bộ nhớ (vd: `0x99AA`).

2. **`Car myCar` (Tạo biến tham chiếu trên Stack):** 
   JVM chạy vào khu vực **Stack** (nơi quản lý các biến cục bộ của hàm), tạo ra một "chiếc hộp" tên là `myCar`. Vì kiểu của nó là `Car` (kiểu tham chiếu), chiếc hộp này rất nhỏ, chỉ đủ để đựng một địa chỉ bộ nhớ.

3. **Toán tử gán `=` (Kết nối):** 
   JVM lấy địa chỉ `0x99AA` từ Heap, ném vào chiếc hộp `myCar` trên Stack. Từ nay, `myCar` chính là "chìa khóa" (tham chiếu) để tìm đến chiếc xe thực sự trên Heap.

## 6. Example

Hãy xem cách định nghĩa và sử dụng Class trong một hệ thống ngân hàng:

```java
// 1. Bản thiết kế (Class)
public class BankAccount {
    // Thuộc tính (State)
    String accountNumber;
    double balance;

    // Phương thức (Behavior)
    public void deposit(double amount) {
        balance = balance + amount;
        System.out.println("Đã nạp: " + amount + ". Số dư hiện tại: " + balance);
    }
}

// 2. Nơi sử dụng
public class Main {
    public static void main(String[] args) {
        // Tạo Đối tượng thứ nhất (Instance 1)
        BankAccount aliceAccount = new BankAccount();
        aliceAccount.accountNumber = "12345";
        aliceAccount.balance = 0.0;
        
        // Tạo Đối tượng thứ hai (Instance 2) - Hoàn toàn độc lập trên bộ nhớ
        BankAccount bobAccount = new BankAccount();
        bobAccount.accountNumber = "99999";
        
        // Gọi hành vi
        aliceAccount.deposit(500.0); // Chỉ số dư của Alice tăng lên
    }
}
```

## 7. Common Mistakes

- **Lỗi `NullPointerException` huyền thoại:**
  Xảy ra khi bạn khai báo biến tham chiếu nhưng quên dùng `new`:
  ```java
  BankAccount myAccount; 
  myAccount.deposit(100); // LỖI CRASH! myAccount đang là 'null', không trỏ tới Object nào cả.
  ```
- **Nhầm lẫn giữa `static` và `instance`:**
  Nếu bạn thêm từ khóa `static` vào thuộc tính `balance`, biến này sẽ không nằm trong từng Object nữa, mà nó nằm chung cho **toàn bộ** Class. Lúc đó, Alice nạp tiền thì tài khoản của Bob cũng... tăng theo. Thuộc tính của Object bắt buộc không được dùng `static`.

## 8. Edge Cases

- **Tạo Object mà không gán vào biến (Anonymous Object):**
  Bạn có thể viết `new BankAccount().deposit(100);`. JVM vẫn tạo ra Object trên Heap, gọi hàm `deposit`, nhưng sau lệnh này, Object đó không có biến nào (trên Stack) lưu giữ địa chỉ của nó. Nó trở thành "trẻ mồ côi" (Unreachable object) và sẽ bị Garbage Collector (GC) tiêu hủy ngay lập tức.
- **Out Of Memory (Tràn bộ nhớ):**
  Nếu bạn bỏ lệnh `new Car()` vào một vòng lặp `while(true)`, JVM sẽ liên tục tạo Object trên Heap cho đến khi cạn kiệt RAM và crash với lỗi `OutOfMemoryError: Java heap space`.

## 9. Performance Consideration

- **Chi phí của từ khóa `new` (Object allocation overhead):** 
  Việc tạo Object (nhất là Object phức tạp) không hề miễn phí. Nó tốn thời gian CPU để cấp phát Heap và tạo Object Header. Trong các hệ thống Enterprise yêu cầu hiệu năng siêu cao (như game engine hay core-banking), lập trình viên thường dùng kỹ thuật **Object Pool** (Tái sử dụng các Object đã tạo sẵn) thay vì liên tục gọi `new`.
- **Gánh nặng cho Garbage Collector (GC):**
  Bạn càng tạo nhiều Object ngắn hạn (short-lived objects), GC càng phải hoạt động vất vả để dọn dẹp Heap, gây ra hiện tượng giật lag (GC Pause). Hãy thiết kế Class thông minh để tránh sinh rác không cần thiết.

## 10. Best Practices

- **Quy tắc Naming Convention:** Tên Class LUÔN LUÔN phải là một **Danh từ** (Noun) và viết hoa chữ cái đầu (PascalCase). Ví dụ: `Customer`, `OrderManager`. Tên phương thức LUÔN LUÔN là một **Động từ** (Verb) và viết thường chữ cái đầu (camelCase). Ví dụ: `calculateTax()`, `printInvoice()`.
- **Single Responsibility Principle (Nguyên lý Đơn trách nhiệm):** Một Class chỉ nên đại diện cho MỘT thực thể duy nhất và làm tốt MỘT việc duy nhất. Đừng tạo ra một class `GodObject` khổng lồ chứa hàng nghìn dòng code vừa xử lý logic tính toán, vừa kết nối database, vừa in ra giao diện.

## 11. Interview Questions

1. **Sự khác biệt giữa Class và Object là gì?**
   *Gợi ý:* Class là bản thiết kế logic (không tốn bộ nhớ Heap). Object là thực thể vật lý được sinh ra từ bản thiết kế đó (chiếm dụng bộ nhớ Heap).
2. **Khi nào thì một Object bị Garbage Collector dọn dẹp?**
   *Gợi ý:* Khi không còn bất kỳ biến tham chiếu (reference variable) nào từ Stack (hoặc từ các Object đang sống khác) trỏ tới nó. Nó trở thành Unreachable Object.
3. **Giải thích chuyện gì xảy ra trong bộ nhớ khi chạy dòng lệnh `Student s = new Student();`?**
   *Gợi ý:* Chia làm 3 phần: Tạo đối tượng trên Heap (bởi `new`), tạo biến tham chiếu `s` trên Stack, và gán địa chỉ Heap vào biến `s` bằng toán tử `=`.

## 12. Exercises

**Bài tập thiết kế Class:**
1. Hãy thiết kế một Class `ShoppingCart` (Giỏ hàng) cho một trang web thương mại điện tử. Bạn hãy định nghĩa (viết code):
   - Ít nhất 3 thuộc tính (State) mà giỏ hàng cần có.
   - Ít nhất 3 phương thức (Behavior) thể hiện các hành động người dùng có thể thao tác với giỏ hàng.
2. Viết class `Main`, tạo ra 2 giỏ hàng độc lập bằng từ khóa `new`, mô phỏng việc thêm sản phẩm vào giỏ hàng thứ nhất và in ra. Đảm bảo giỏ hàng thứ 2 không bị ảnh hưởng.

## 13. References

- [JLS - Chapter 8: Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html)
- [Java Object Creation and Memory Allocation](https://www.baeldung.com/java-stack-heap)
