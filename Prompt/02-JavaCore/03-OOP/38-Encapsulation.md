# 03 - Tính đóng gói (Encapsulation)

## 1. Purpose

Chương này đi sâu vào **Tính đóng gói (Encapsulation)** - một trong bốn trụ cột nền tảng của Lập trình Hướng đối tượng. 
Mục tiêu là hiểu tại sao chúng ta phải "giấu" dữ liệu đi thay vì để phơi bày ra ngoài, và cách kiểm soát quyền truy cập thông qua Access Modifiers. Trong hệ thống Enterprise, nếu không có Encapsulation, dữ liệu của bạn sẽ bị sửa đổi vô tội vạ từ khắp nơi trong dự án, dẫn đến hàng loạt bug cực kỳ khó truy vết (tracebug).

## 2. Prerequisite

- Nắm vững khái niệm Class, Object, và Constructor.
- Đã từng tự tay tạo các biến cục bộ và biến instance.

## 3. Overview

**Tính đóng gói (Encapsulation) = Giấu dữ liệu (Data Hiding) + Cổng giao tiếp an toàn (Methods).**

Tưởng tượng một chiếc máy ATM. Ngân hàng không bao giờ phơi bày cọc tiền (Data) ra ngoài để bạn tự lấy. Họ "đóng gói" tiền vào trong một két sắt bọc thép, và chỉ cung cấp cho bạn một cái Bàn phím / Khe rút tiền (Phương thức - Methods). Bạn phải nhập đúng mã PIN (Kiểm tra tính hợp lệ), nhập số tiền cần rút, rồi máy mới nhả tiền ra.

Trong Java, chúng ta dùng từ khóa `private` để bọc két sắt (ẩn dữ liệu), và dùng các phương thức `public` (thường là Getter/Setter) để làm khe rút tiền.

## 4. Core Concept

### 4.1. Access Modifiers (Quyền truy cập)
Java cung cấp 4 mức độ bảo vệ từ nghiêm ngặt nhất đến lỏng lẻo nhất:
1. **`private`:** Chỉ có thể truy cập được **bên trong chính Class đó**. Đây là lá chắn mạnh nhất.
2. **`default` (Không viết gì cả):** Còn gọi là Package-private. Các Class nằm **cùng chung một Package** mới có thể nhìn thấy nhau.
3. **`protected`:** Giống như `default` (cùng package thì thấy), nhưng cho phép cả **các Class con (Sub-classes)** ở package khác được quyền truy cập. (Sẽ nói sâu ở phần Kế thừa).
4. **`public`:** Mở cửa tự do. Bất kỳ Class nào ở bất kỳ đâu cũng truy cập được.

### 4.2. Getter và Setter
- **Getter (Accessor):** Phương thức dùng để *đọc* giá trị của một thuộc tính private.
- **Setter (Mutator):** Phương thức dùng để *ghi* (thay đổi) giá trị của một thuộc tính private, cho phép chèn thêm logic kiểm tra (Validation) trước khi ghi.

## 5. Internal Mechanism

Tính đóng gói hoạt động như thế nào ở tầng dưới cùng?
- **Tại lúc biên dịch (Compile-time):** Trình biên dịch `javac` là người gác cổng đầu tiên. Nếu file `Main.java` cố gắng gọi `user.password` (vốn đang là private), `javac` sẽ ném lỗi ngay: `password has private access in User`, và từ chối sinh ra file `.class`.
- **Tại lúc chạy (Run-time):** Khi mã nguồn được dịch ra Bytecode, mỗi phương thức và thuộc tính đều được dán nhãn (Access Flags) như `ACC_PRIVATE` hoặc `ACC_PUBLIC`. Máy ảo JVM khi chạy sẽ kiểm tra các Flag này. Kể cả khi ai đó cố tình dùng mã trung gian để chọc vào, JVM vẫn sẽ chặn lại (ngoại trừ kỹ thuật Reflection).

## 6. Example

Hãy xem một ví dụ về bảo vệ dữ liệu trong class `BankAccount`:

```java
public class BankAccount {
    // 1. DATA HIDING: Giấu kín số dư
    private double balance;

    public BankAccount(double initialBalance) {
        if (initialBalance >= 0) {
            this.balance = initialBalance;
        }
    }

    // 2. GETTER: Cổng đọc dữ liệu (Chỉ cho xem, không cho sửa)
    public double getBalance() {
        return this.balance;
    }

    // 3. SETTER / BUSINESS METHOD: Cổng giao tiếp an toàn
    public void deposit(double amount) {
        // Kiểm tra tính hợp lệ trước khi cho phép thay đổi State
        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền nạp phải lớn hơn 0");
        }
        this.balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > this.balance) {
            throw new IllegalArgumentException("Số dư không đủ!");
        }
        this.balance -= amount;
    }
}
```
Nhờ có Encapsulation, biến `balance` sẽ không bao giờ bị âm do ai đó cố tình gán `account.balance = -1000;`.

## 7. Common Mistakes

- **"Đóng gói nửa mùa":** 
  Rất nhiều Lập trình viên có thói quen khai báo toàn bộ biến là `private`, sau đó dùng IDE (như IntelliJ / Eclipse) để **tự động sinh (auto-generate) Getter và Setter cho TẤT CẢ các biến**.
  Ví dụ, nếu class `User` có `private String password;`, mà bạn lại cung cấp `public void setPassword(String p) { this.password = p; }` mà không có logic mã hóa nào bên trong, thì việc đặt `private` không còn ý nghĩa gì về mặt bảo mật. Nó chẳng khác nào đặt `public`.
- **Quên Access Modifier (Mặc định là Default):**
  Viết `String name;` thay vì `private String name;`. Hậu quả là mọi class nằm cùng thư mục (package) đều có thể sửa trực tiếp biến `name` mà không thông qua Setter.

## 8. Edge Cases

- **Reflection API - Kẻ phá vỡ Đóng gói:**
  Trong Java, Encapsulation không phải là bảo mật tuyệt đối. Bằng cách sử dụng một tính năng tên là **Reflection**, lập trình viên có thể lấy được thuộc tính private và ép nó mở cửa bằng lệnh `field.setAccessible(true)`. Các framework như Spring hay Hibernate thường dùng chiêu này để tự động gán dữ liệu vào Object. 
  *(Tuy nhiên, từ Java 9 trở đi với Module System, JVM đã siết chặt quản lý, việc dùng Reflection chọc vào các thư viện lõi sẽ bị chặn đứng - gọi là Strong Encapsulation).*

## 9. Performance Consideration

- **Overhead của việc gọi hàm Getter/Setter:**
  Có một lầm tưởng phổ biến rằng: Gọi trực tiếp `user.age` sẽ nhanh hơn gọi hàm `user.getAge()` vì gọi hàm tốn chi phí đẩy vào Stack. 
  **Sự thật:** Trình biên dịch JIT (Just-In-Time) của JVM cực kỳ thông minh. Nó áp dụng một kỹ thuật gọi là **Method Inlining (Chèn mã nội tuyến)**. Lúc Runtime, JIT sẽ bê nguyên code bên trong Getter chèn thẳng vào vị trí gọi hàm. Vì vậy, hiệu năng của `user.getAge()` và `user.age` là HOÀN TOÀN NHƯ NHAU. Đừng vì lo lắng hiệu năng mà phá vỡ tính đóng gói!

## 10. Best Practices

- **Nguyên tắc "Tell, Don't Ask" (Bảo làm, đừng hỏi):**
  Đừng lấy dữ liệu ra khỏi Object để tự tính toán, hãy bảo Object tự làm việc đó.
  *Code tồi (Vi phạm Encapsulation):* 
  `if (user.getAge() > 18) { ... }` 
  *Code sạch (Clean Code):* 
  `if (user.isAdult()) { ... }` (Giấu logic kiểm tra tuổi >= 18 vào trong chính class User).
- **Immutability (Tính bất biến):** Mức độ cao nhất của đóng gói là không cho phép thay đổi dữ liệu sau khi khởi tạo. Đánh dấu biến là `private final` và CHỈ cung cấp Getter, hoàn toàn loại bỏ Setter. Đây là tiêu chuẩn thiết kế cực kỳ quan trọng cho môi trường Đa luồng (Multi-threading).

## 11. Interview Questions

1. **Sự khác biệt giữa quyền truy cập `default` (package-private) và `protected`?**
   *Gợi ý:* Cả hai đều cho phép truy cập cùng package. Nhưng `protected` đi xa hơn: Nó cho phép một class nằm ở package KHÁC truy cập được, với điều kiện class đó phải kế thừa (extends) nó.
2. **Liệu Java Encapsulation có đảm bảo tính bảo mật dữ liệu tuyệt đối (không thể hack) không?**
   *Gợi ý:* Không. Lập trình viên vẫn có thể chọc thủng lá chắn `private` bằng cách sử dụng Java Reflection (`setAccessible(true)`).
3. **Tại sao việc dùng IDE để Generate Getter/Setter tự động cho toàn bộ thuộc tính lại bị coi là Bad Practice?**
   *Gợi ý:* Vì nó phá vỡ triết lý của Encapsulation. Một số thuộc tính nhạy cảm (như Id, Password, CreationDate) không nên có Setter, hoặc Setter cần phải chứa logic nghiệp vụ (mã hóa, ghi log) chứ không đơn thuần chỉ là phép gán `=`.

## 12. Exercises

**Bài tập thiết kế bảo mật:**
1. Tạo một class `User` với 3 thuộc tính: `username`, `password`, `isLocked`.
2. Biến tất cả thành `private`.
3. Chỉ viết Getter cho `username`.
4. Với `password`, không viết Getter. Viết một phương thức `public boolean verifyPassword(String input)` để kiểm tra xem mật khẩu nhập vào có khớp không.
5. Với `isLocked`, chỉ cho phép nó bị khóa nếu nhập sai mật khẩu quá 3 lần thông qua hàm `verifyPassword`.
*Yêu cầu:* Tự kiểm tra xem bạn đã giấu hoàn toàn dữ liệu bên trong và chỉ phơi bày ra các cổng giao tiếp hợp lý chưa?

## 13. References

- [JLS - Chapter 6.6: Access Control](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6)
- [Martin Fowler - TellDontAsk Principle](https://martinfowler.com/bliki/TellDontAsk.html)
