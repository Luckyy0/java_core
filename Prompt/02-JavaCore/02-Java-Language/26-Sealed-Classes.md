# 26 - Lớp Niêm phong (Sealed Classes)

## 1. Purpose

Một trong những vấn đề đau đầu nhất của tính Kế thừa (Inheritance) trong Java xưa nay là sự "Dễ dãi". Mặc định, bất kỳ ai cũng có thể `extends` (kế thừa) class của bạn, trừ khi bạn đặt nó là `final` (nhưng `final` thì lại khóa hoàn toàn 100%, không ai kế thừa được cả).
**Sealed Classes** (ra mắt chính thức ở Java 17) mang đến một giải pháp hoàn hảo: Trạng thái "Mở hé cửa". Bạn có quyền chỉ định ĐÍCH DANH những class nào được phép kế thừa mình, và chặn đứng mọi kẻ lạ mặt khác. Tính năng này đóng vai trò sống còn trong việc thiết kế Kiến trúc phần mềm (Domain-Driven Design) an toàn.

## 2. Prerequisite

- Sẽ tốt hơn nếu bạn đã đọc Phần 3 (Object-Oriented Programming) để hiểu rõ Kế thừa (`extends`) là gì. 
*(Ghi chú: Nếu bạn đang học lần đầu theo thứ tự, hãy lướt nhanh bài này và quay lại đọc kỹ sau khi đã học xong Phần 3).*

## 3. Overview

Trước Java 17, để kiểm soát kế thừa, bạn chỉ có 2 lựa chọn cực đoan:
1. Cho phép bất cứ ai kế thừa.
2. Từ chối tất cả (bằng từ khóa `final`).

Với Sealed Classes, bạn có quyền lực của một người "Bảo vệ cổng":
- Bạn gắn mác `sealed` lên lớp của mình.
- Bạn dùng từ khóa `permits` (cấp phép) để lập ra một "Danh sách khách mời (VIP)". Chỉ những class nằm trong danh sách này mới được phép `extends` lớp của bạn.

## 4. Core Concept

**Cú pháp khai báo:**
Dùng từ khóa `sealed` trước `class` và `permits` sau tên class.

```java
// Lớp Hình (Shape) chỉ cho phép Hình Tròn (Circle) và Hình Vuông (Square) kế thừa.
public sealed class Shape permits Circle, Square {
}
```

**Bộ 3 quy tắc bắt buộc cho "Khách mời" (Lớp con):**
Bất cứ lớp con nào (ví dụ `Circle`) đã nằm trong danh sách `permits`, nó BẮT BUỘC phải khai báo 1 trong 3 trạng thái sau đây để xác định xem thế hệ thứ 3 (cháu chắt) sẽ như thế nào:
1. `final`: Cấm tuyệt đối đẻ con nữa. Kế thừa chấm dứt tại đây.
2. `sealed`: Tiếp tục đóng cửa bảo vệ, chỉ cho phép một số "khách mời" của riêng nó.
3. `non-sealed`: Tuyên bố từ bỏ chế độ bảo vệ. Các thế hệ cháu chắt sau này lại được tự do kế thừa thoải mái.

## 5. Internal Mechanism

Tính năng này được bảo vệ chặt chẽ ở cấp độ **Trình biên dịch (Compiler)**. 
Khi bạn ấn nút Compile, Trình biên dịch sẽ đi kiểm tra danh sách `permits`. Nếu có một lớp lạ tên là `Triangle` cố tình viết lệnh `extends Shape`, Java sẽ bắn ra lỗi đỏ chót ngay lập tức (Compile-time error), không cho phép chương trình chạy. Điều này giúp phát hiện lỗi sai thiết kế cực sớm.

## 6. Example

```java
// 1. Lớp cha: Cấp quyền cho Dog và Cat
public sealed class Animal permits Dog, Cat {
    public void eat() { System.out.println("Ăn..."); }
}

// 2. Lớp con thứ nhất (Dog): Quyết định triệt sản (final)
public final class Dog extends Animal {
    // Không ai trên đời được extends Dog nữa
}

// 3. Lớp con thứ hai (Cat): Quyết định mở cửa tự do (non-sealed)
public non-sealed class Cat extends Animal {
    // Bây giờ thì Mèo Mướp, Mèo Xiêm... có thể tự do extends Cat
}

// Một class lạ cố tình đột nhập:
// public class Bird extends Animal { } -> LỖI NGAY LẬP TỨC! Vì Bird không có trong giấy phép (permits).
```

## 7. Common Mistakes

- **Lỗi bỏ quên từ khóa ở lớp con:** Khi lớp cha là `sealed`, lập trình viên hay quên khai báo 1 trong 3 từ khóa (`final`, `sealed`, `non-sealed`) ở lớp con. Java sẽ không tha thứ, nó báo lỗi "sealed, non-sealed or final modifiers expected".
- **Lớp con nằm ở Package khác:** Theo quy định, lớp cha (Sealed) và lớp con (Được cấp phép) BẮT BUỘC phải nằm trong cùng một Module. Hoặc nếu bạn không dùng hệ thống Module, chúng BẮT BUỘC phải nằm trong **cùng một Package**. Bạn không thể cấp phép cho một lớp con nằm ở package xa lạ.

## 8. Edge Cases

**Đặc quyền "Cùng chung một nhà" (Same File):**
Nếu bạn định nghĩa lớp cha `sealed` và các lớp con bên trong CÙNG MỘT FILE `.java`, Java cực kỳ thông minh: Nó sẽ tự động ngầm hiểu những lớp con đó là hợp lệ mà bạn **KHÔNG CẦN** phải gõ từ khóa `permits`.

```java
// File: Shape.java
public sealed class Shape { } // Không cần gõ permits
final class Circle extends Shape { }
final class Square extends Shape { }
```

## 9. Performance Consideration

(Tính năng này chỉ ảnh hưởng đến giai đoạn Compile để kiểm tra tính đúng đắn của Kiến trúc. Hoàn toàn không tác động đến Performance lúc Runtime).

## 10. Best Practices

- **Kết hợp với Pattern Matching (Switch thế hệ mới - Học ở Bài 30):**
  Lý do lớn nhất Sealed Classes ra đời là để dọn đường cho lệnh `switch`. Khi bạn dùng `switch` để kiểm tra kiểu đối tượng của `Shape`, vì Java biết chắc chắn trên thế giới này `Shape` CHỈ CÓ THỂ LÀ `Circle` hoặc `Square` (không thể có thằng thứ 3), bạn sẽ không bao giờ phải viết thêm nhánh `default` dư thừa nữa. Code sẽ vô cùng thanh lịch.
- **Bảo vệ API (Core Libraries):** Nếu bạn viết thư viện (Framework) và có một số Lớp cốt lõi, hãy dùng `sealed` để ngăn cản người dùng thư viện (Library users) extends bậy bạ làm hỏng logic của bạn.

## 11. Interview Questions

1. **Sự khác biệt giữa lớp `final` và lớp `sealed` là gì?**
   *Gợi ý:* Lớp `final` cấm hoàn toàn việc kế thừa (0 lớp con). Lớp `sealed` cấm kế thừa ngoại trừ những lớp được khai báo đích danh trong danh sách `permits`.
2. **Nếu một lớp con kế thừa từ lớp `sealed`, nó phải tuân thủ quy tắc nào?**
   *Gợi ý:* Nó bắt buộc phải khai báo 1 trong 3 từ khóa: `final` (đóng hoàn toàn), `sealed` (tiếp tục kiểm soát), hoặc `non-sealed` (mở cửa hoàn toàn cho các thế hệ sau).

## 12. Exercises

1. Mở IDE, viết một `sealed class Vehicle permits Car, Bike`.
2. Viết class `Car extends Vehicle` nhưng quên không viết từ khóa `final`. Quan sát lỗi IDE báo. Sửa lại cho đúng.
3. Thử tạo thêm một class `Truck extends Vehicle`. Quan sát lỗi và giải thích tại sao.

## 13. References

- [Oracle Docs - Sealed Classes](https://docs.oracle.com/en/java/javase/17/language/sealed-classes.html)
- [Baeldung - Java 17 Sealed Classes](https://www.baeldung.com/java-sealed-classes-interfaces)
