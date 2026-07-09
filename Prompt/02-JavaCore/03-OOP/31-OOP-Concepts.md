# 07 - Phạm vi truy cập (Access Modifiers)

## 1. Purpose

Chào mừng đến với chương cuối cùng của Module 05. Chương này sẽ hệ thống hóa 4 loại Access Modifiers trong Java: `private`, `default`, `protected`, `public`. 
Mục tiêu là giúp bạn hiểu lý do sống còn của việc "Che giấu thông tin" (Encapsulation) trong các hệ thống phần mềm lớn, đồng thời xóa bỏ những lầm tưởng cực kỳ phổ biến về từ khóa `protected`.

## 2. Prerequisite

- Đã hiểu các khái niệm cơ bản về Hướng đối tượng (Class, Object).
- Nắm được khái niệm Kế thừa (Inheritance) và Gói (Package) trong Java.

## 3. Overview

Khi xây dựng một tòa nhà, bạn sẽ có phòng khách mở cửa đón mọi người (Public), và phòng ngủ khóa kín (Private).
Trong Java, Tính đóng gói (Encapsulation / Information Hiding) là nguyên tắc cốt lõi của OOP. Nếu bạn cho mọi biến và mọi hàm thành `public`, thì hàng ngàn Lập trình viên khác trong dự án sẽ vô tư gọi lung tung vào Class của bạn. Chỉ cần một người sửa đổi một biến, cả hệ thống sẽ vỡ vụn. 
Access Modifiers sinh ra để xây các bức tường bảo vệ đó.

## 4. Core Concept

Java cung cấp 4 cấp độ bảo vệ, sắp xếp theo mức độ chặt chẽ từ cao xuống thấp:

1. **`private` (Riêng tư - Ích kỷ nhất):**
   - Chỉ được phép truy cập từ **bên trong chính Class đó** (Giữa cặp ngoặc nhọn `{}`).
   - *Quy tắc:* Luôn luôn dùng cái này cho toàn bộ thuộc tính (Fields) của bạn.
2. **`default` (Package-Private - Không ghi gì cả):**
   - Tinh thần đồng đội. Nếu bạn không ghi chữ gì cả, Java mặc định các Class nằm **cùng một thư mục (Package)** được phép chọc vào nhau thoải mái. Ngoài Package thì cấm.
3. **`protected` (Tình cảm gia đình):**
   - Bao gồm toàn bộ quyền của `default` (Cùng Package thì gọi thoải mái).
   - *Đặc quyền:* Dành cho hệ tư tưởng Kế thừa. Một Class con dù nằm ở Tận cùng Thế giới (khác Package) vẫn có quyền truy cập hàm `protected` của Class cha thông qua cơ chế thừa kế (chữ `super`).
4. **`public` (Công khai - Phóng khoáng nhất):**
   - Bất kỳ ai ở bất kỳ đâu cũng có thể gọi. Dùng để mở cổng API cho thế giới bên ngoài.

## 5. Internal Mechanism

Trình biên dịch (Javac) là Cảnh sát kiểm soát nghiêm ngặt các Access Flags này. Nó sẽ tát một gáo nước lạnh (Lỗi Compile) ngay khi bạn gõ sai.
Tuy nhiên, Tính đóng gói này KHÔNG PHẢI là tuyệt đối!
Ở thời Runtime, với sức mạnh của công nghệ **Reflection**, một Lập trình viên hoàn toàn có thể vô hiệu hóa lá chắn `private` bằng lệnh `method.setAccessible(true)` để ép buộc JVM cho phép thực thi hàm. 
*(Ghi chú: Bắt đầu từ Java 9, Module System - Jigsaw đã được ra mắt để lấp hoàn toàn lỗ hổng Reflection này, bảo vệ tính đóng gói tuyệt đối ở cấp độ Module).*

## 6. Example

Kịch bản sử dụng `protected` hoàn hảo nhất: **Template Method Pattern**.

```java
package com.framework;

public abstract class GameServer {
    // PUBLIC: Cho phép mọi Client bên ngoài gọi để bật Server.
    public final void startServer() {
        System.out.println("Bật điện...");
        loadConfigurations(); // Gọi hàm protected
        System.out.println("Server đã sẵn sàng!");
    }

    // PROTECTED: Khung xương cho các Class con tùy biến.
    // Client bên ngoài KHÔNG ĐƯỢC PHÉP gọi trực tiếp hàm này.
    protected abstract void loadConfigurations();
}

package com.mygame;
import com.framework.GameServer;

public class MinecraftServer extends GameServer {
    @Override
    protected void loadConfigurations() {
        System.out.println("Đang load thế giới Khối vuông Minecraft...");
    }
}
```

## 7. Common Mistakes

- **Hiểu sai lệch về `protected`:**
  Nhiều Lập trình viên chuyển từ C# hay C++ sang lầm tưởng rằng `protected` CHỈ DÀNH cho Class con.
  Sự thật phũ phàng: Trong Java, `protected` cho phép **TẤT CẢ CÁC CLASS CÙNG PACKAGE** (Dù chả có họ hàng kế thừa gì) truy cập thoải mái! Nó rộng hơn `default` một chút.
- **Dư thừa từ khóa trong Interface:**
  Trong một Interface, mọi hàm (Method) đều Mặc định là `public abstract`. Mọi biến (Field) đều Mặc định là `public static final`.
  Việc bạn cứ viết `public` vào trong Interface là một sự thừa thãi gây nhiễu code. Trình phân tích SonarLint sẽ trừ điểm bạn ngay lập tức.

## 8. Edge Cases

- **Access Modifier cho Top-Level Class (Lớp ngoài cùng):**
  Một file `.java` chứa một Class. Bạn chỉ được phép dùng đúng 2 loại Modifier cho cái Class ngoài cùng đó: `public` hoặc `default`. 
  Bạn **KHÔNG THỂ** khai báo một Class ngoài cùng là `private` hay `protected`! (Nếu muốn private, nó phải là Nested Class - xem lại Chương 06).

## 9. Performance Consideration

Một câu hỏi phỏng vấn kinh điển: *"Dùng hàm `public` có chạy chậm hơn hàm `private` không?"*
**Đáp án: KHÔNG HỀ CÓ CHÚT ẢNH HƯỞNG NÀO TỚI TỐC ĐỘ RUNTIME.**
Access Modifier chỉ là Cờ báo (Flag) để Trình biên dịch (Compiler) chặn lỗi sai ngữ pháp lúc viết code. Khi đã dịch xong ra Bytecode và chạy trên JVM, máy ảo gọi hàm không quan tâm nó là public hay private (Ngoại trừ việc JIT Compiler dễ dàng Tối ưu Inline cho các hàm private hơn vì chúng không thể bị Override).
Do đó, ĐỪNG TIẾC RẺ TỪ KHÓA `private`. Hãy dùng nó mọi lúc mọi nơi!

## 10. Best Practices

- **Nguyên lý Đóng gói Tối đa (Maximum Encapsulation):**
  Luôn luôn bắt đầu với quy tắc: "Biến mọi thứ thành `private`". Bất kỳ thuộc tính (Field) nào trong Class cũng phải là private. 
  Chỉ từ từ mở dần quyền (`default` -> `protected` -> `public`) khi thực sự có Lớp khác yêu cầu truy cập hợp lý.
  Một hệ thống chứa quá nhiều hàm `public` là một hệ thống cực kỳ giòn (Fragile) và gần như không thể Tái cấu trúc (Refactor), vì bạn không bao giờ biết được hàm public đó đang bị ai gọi ở phương trời nào.

## 11. Interview Questions

1. **Sắp xếp 4 loại Access Modifiers trong Java theo mức độ Bảo mật giảm dần?**
   *Đáp án:* `private` (kín nhất) -> `default` (gói) -> `protected` (gói + con) -> `public` (thoải mái).
2. **Sự khác biệt lớn nhất giữa `default` và `protected` là gì?**
   *Đáp án:* Cả hai đều cho phép truy cập cùng Package. Nhưng `protected` vượt rào cản Package, cho phép các Lớp con (thông qua kế thừa) ở các Package khác truy cập, trong khi `default` thì tuyệt đối cấm truy cập khác Package.
3. **Tại sao không thể khai báo một Top-level Class là `private`?**
   *Đáp án:* Nếu một lớp ngoài cùng là `private`, thì chả có bất kỳ ai trên thế giới này có thể nhìn thấy và sử dụng nó. Một lớp không ai dùng được thì sinh ra để làm gì? Do đó Trình biên dịch cấm việc này.

## 12. Exercises

**Kiểm chứng sức mạnh của Compiler:**
1. Tạo 2 package: `com.system` và `com.client`.
2. Ở `com.system`, tạo class `Engine` có 1 hàm `protected void ignite()`.
3. Ở `com.client`, tạo class `SportCar extends Engine`.
4. Viết hàm `main` trong `SportCar`. Khởi tạo `SportCar car = new SportCar();` và gọi `car.ignite();`. Bạn sẽ thấy code chạy bình thường vì tính chất kế thừa.
5. Ngay tại hàm `main` đó, hãy thử tạo trực tiếp đối tượng của cha: `Engine eng = new Engine();` rồi gọi `eng.ignite();`. Bạn sẽ bị Trình biên dịch tát ngay lập tức: Lỗi đỏ lòm! Mặc dù `SportCar` là con của `Engine`, nhưng việc gọi hàm protected trên con trỏ cha ở một package khác là Bị Cấm. Đó là sự tinh tế của OOP Java.

## 13. References

- [Java Language Specification - 6.6. Access Control](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6)
- [Baeldung - Access Modifiers in Java](https://www.baeldung.com/java-access-modifiers)
