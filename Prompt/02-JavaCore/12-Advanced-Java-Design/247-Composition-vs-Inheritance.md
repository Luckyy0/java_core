# 08 - Tập hợp vs Kế thừa (Composition vs Inheritance)

## 1. Purpose

Chương này giải thích một trong những nguyên tắc thiết kế quan trọng nhất trong Enterprise Java (được đúc kết trong cuốn sách huyền thoại *Effective Java*): **"Favor Composition over Inheritance"** (Hãy ưu tiên Tập hợp thay vì Kế thừa). 
Mục tiêu là giúp bạn nhận ra những giới hạn và sự "cứng nhắc" của Kế thừa, từ đó biết cách sử dụng Composition kết hợp với Interface để tạo ra một kiến trúc phần mềm linh hoạt, dễ bảo trì và dễ mở rộng.

## 2. Prerequisite

- Đã nắm vững `04-Inheritance` và `07-Interface`.
- Hiểu rõ sự khác biệt giữa Class (bản vẽ) và Object (thực thể trên Heap).

## 3. Overview

Trong OOP, có hai cách chính để thiết lập mối quan hệ và tái sử dụng mã nguồn giữa các Class:

1. **Inheritance (Kế thừa):** Đại diện cho mối quan hệ **IS-A (Là một)**. 
   - Ví dụ: `Car extends Vehicle` (Xe hơi LÀ MỘT phương tiện).
2. **Composition (Tập hợp/Bao gộp):** Đại diện cho mối quan hệ **HAS-A (Có một)**. 
   - Ví dụ: Thay vì nói Xe hơi LÀ MỘT Động cơ (Vô lý), ta thiết kế Xe hơi CÓ MỘT Động cơ: `class Car { private Engine engine; }`.

Kế thừa tạo ra mối liên kết **Tĩnh (Static/Compile-time)** rất chặt chẽ. Composition tạo ra mối liên kết **Động (Dynamic/Runtime)** lỏng lẻo hơn rất nhiều.

## 4. Core Concept

### Vấn đề của Kế thừa (The Fragile Base Class Problem)
Kế thừa phá vỡ tính Đóng gói (Encapsulation). Lớp con phụ thuộc hoàn toàn vào chi tiết triển khai (implementation details) của Lớp cha. 
Nếu Lớp cha thay đổi logic của một hàm (thậm chí chỉ thêm một hàm mới), nó có thể làm "vỡ" (break) toàn bộ hệ thống các Lớp con bên dưới một cách thầm lặng. Hơn nữa, vì Java không cho đa kế thừa (Multiple Inheritance), nếu bạn dùng hết 1 "vé" `extends` duy nhất, class của bạn sẽ bị "khóa chết" trong cây gia phả đó.

### Giải pháp của Composition
Thay vì *kế thừa* Lớp A, Lớp B chỉ cần *khai báo một biến tham chiếu* trỏ tới Lớp A, và **Ủy quyền (Delegate)** công việc cho Lớp A.
Lúc này, B không phải là con của A, B không bị ảnh hưởng bởi những thay đổi nội bộ của A. B chỉ giao tiếp với A thông qua các hàm `public` (Cổng giao tiếp an toàn).

## 5. Internal Mechanism

Sự khác biệt cốt lõi nằm ở cách JVM xử lý bộ nhớ:
- **Inheritance:** Khi `new B()`, JVM tạo ra một khối nhớ duy nhất trên Heap chứa trộn lẫn cả dữ liệu của A và B. Bạn không bao giờ có thể "tách" A ra khỏi B lúc đang chạy.
- **Composition:** Khi `new B()`, JVM tạo Object B. Sau đó B chứa một con trỏ (Reference pointer) trỏ sang một Object A hoàn toàn độc lập nằm đâu đó trên Heap. Bất cứ lúc nào (lúc đang chạy - Runtime), bạn có thể dễ dàng thay đổi con trỏ đó để trỏ sang một Object A' khác (nhờ Setter). Sự linh hoạt tuyệt đối này gọi là **Dynamic Binding**.

## 6. Example

Giả sử bạn lập trình một Game có các loại Vịt (Duck).
Ban đầu dùng Kế thừa:
`class Duck { void quack() {} void swim() {} }`
Tạo con vịt thật: `class MallardDuck extends Duck { void fly() {} }`
Sau đó sếp yêu cầu thêm con Vịt Cao Su (Rubber Duck). Bạn cho nó `extends Duck`. Nhưng vịt cao su KHÔNG BIẾT BAY, và kêu "bíp bíp" chứ không kêu "quạc quạc". Nếu dùng kế thừa, bạn phải liên tục Override để sửa lỗi, dẫn đến mã nguồn rối rắm.

**Giải quyết bằng Composition (Mẫu thiết kế Strategy Pattern):**

```java
// 1. Tách các Hành vi ra thành Interface độc lập
interface FlyBehavior { void fly(); }
interface QuackBehavior { void quack(); }

// 2. Các class thực thi hành vi cụ thể
class FlyWithWings implements FlyBehavior {
    public void fly() { System.out.println("Đang vỗ cánh bay..."); }
}
class NoFly implements FlyBehavior {
    public void fly() { System.out.println("Tôi không biết bay!"); }
}

// 3. Class Vịt dùng COMPOSITION (HAS-A) để "chứa" hành vi
public class Duck {
    // Composition: Vịt "CÓ" khả năng bay và khả năng kêu
    private FlyBehavior flyBehavior;
    private QuackBehavior quackBehavior;

    // Constructor để tiêm hành vi (Dependency Injection)
    public Duck(FlyBehavior fb, QuackBehavior qb) {
        this.flyBehavior = fb;
        this.quackBehavior = qb;
    }

    // Setter cho phép THAY ĐỔI HÀNH VI LÚC ĐANG CHẠY (Dynamic)
    public void setFlyBehavior(FlyBehavior fb) {
        this.flyBehavior = fb;
    }

    // Ủy quyền (Delegation)
    public void performFly() {
        flyBehavior.fly(); 
    }
}

// 4. Lúc chạy (Runtime)
public class Main {
    public static void main(String[] args) {
        // Tạo Vịt Cao Su: Không bay được
        Duck rubberDuck = new Duck(new NoFly(), new Squeak());
        rubberDuck.performFly(); // In ra: "Tôi không biết bay!"

        // ĐỘNG: Gắn tên lửa cho vịt cao su lúc đang chơi game!
        rubberDuck.setFlyBehavior(new FlyWithRocket());
        rubberDuck.performFly(); // In ra: "Đang bay bằng tên lửa!"
    }
}
```
Nhờ Composition, ta có thể thay đổi hành vi của Object **ngay lúc Runtime**, điều mà Kế thừa (Inheritance) vĩnh viễn không làm được.

## 7. Common Mistakes

- **Lạm dụng kế thừa chỉ để dùng ké code:**
  Lỗi kinh điển: Bạn cần tạo một Class `EmployeeTeam`. Bạn thấy class `ArrayList` có sẵn hàm `add()`, `remove()`. Thế là bạn gõ: `class EmployeeTeam extends ArrayList`.
  Lỗi logic chết người: Đội nhân viên **KHÔNG LÀ MỘT (IS-A)** Danh sách. Nó chỉ **CÓ (HAS-A)** một Danh sách. Việc kế thừa `ArrayList` sẽ phơi bày toàn bộ 100+ hàm của List ra ngoài, phá vỡ Encapsulation.
  *Cách sửa chuẩn Composition:* 
  ```java
  class EmployeeTeam {
      private List<Employee> members = new ArrayList<>(); // Composition
      public void addEmployee(Employee e) { members.add(e); } // Delegation
  }
  ```

## 8. Edge Cases

- **Khi nào BUỘC PHẢI dùng Inheritance?**
  1. Khi mối quan hệ IS-A thực sự rõ ràng và tuân thủ tuyệt đối **Liskov Substitution Principle (LSP)** (Xem chương 04).
  2. Khi bạn đang sử dụng các Framework yêu cầu phải kế thừa (Ví dụ: `extends HttpServlet` trong Java Web cũ).
  3. Khi các lớp con chia sẻ chung một Trạng thái (State/Fields) rất phức tạp và cần dùng chung logic cốt lõi (Template Method). Khi đó, hãy dùng Abstract Class.

## 9. Performance Consideration

Có nhiều người lo ngại Composition (Tạo biến tham chiếu `engine` trong class `Car` rồi ủy quyền `engine.start()`) sẽ tốn RAM và CPU hơn là Kế thừa thẳng.
Sự thật: Có tốn hơn. Composition tốn thêm 4-8 bytes (cho con trỏ Reference) và tốn thêm 1 bước gọi hàm gián tiếp (Delegation call). **TUY NHIÊN**, chi phí này là cực kỳ, cực kỳ nhỏ. Lợi ích khổng lồ về mặt kiến trúc (Dễ test, Dễ bảo trì, Không bị dính chặt) vượt xa hàng vạn lần chi phí nano-giây đó. Trong Enterprise, ưu tiên **Kiến trúc sạch (Clean Architecture)** luôn đặt lên trên Tối ưu vi mô (Micro-optimization).

## 10. Best Practices

- **Effective Java - Item 18: Favor Composition over Inheritance.** (Ưu tiên tập hợp hơn kế thừa). Đây là quy tắc vàng cho mọi lập trình viên Java.
- **Dependency Injection (Tiêm phụ thuộc):**
  Trong ví dụ Con Vịt ở mục 6, hàm Constructor `Duck(FlyBehavior fb)` nhận vào một Interface. Đây chính là cốt lõi của kỹ thuật DI (Dependency Injection) được sử dụng rộng rãi trong Spring Framework. Thay vì Object tự tạo phụ thuộc bằng `new`, nó yêu cầu tiêm phụ thuộc từ bên ngoài vào. Nhờ đó, ta dễ dàng truyền Mock Object vào để viết Unit Test.

## 11. Interview Questions

1. **Trình bày sự khác biệt giữa quan hệ IS-A và HAS-A?**
   *Gợi ý:* IS-A biểu diễn Kế thừa (`extends`). Phù hợp khi Lớp con là một phiên bản đặc biệt của Lớp cha. HAS-A biểu diễn Composition (chứa biến instance). Phù hợp khi Lớp chứa sử dụng một phần chức năng của Lớp bị chứa.
2. **Tại sao Kế thừa lại phá vỡ tính Đóng gói (Encapsulation)?**
   *Gợi ý:* Lớp con có quyền truy cập vào các thành phần `protected` của lớp cha. Nếu Lớp cha thay đổi chi tiết triển khai nội bộ của nó, Lớp con có thể bị ảnh hưởng trực tiếp (Fragile Base Class).
3. **Làm thế nào Composition hỗ trợ việc thay đổi hành vi lúc Runtime?**
   *Gợi ý:* Vì Composition sử dụng biến tham chiếu (Reference variable). Ta có thể dùng Setter để thay đổi đối tượng mà biến đó trỏ tới (ví dụ đổi từ `MySQLDatabase` sang `OracleDatabase`) trong khi chương trình vẫn đang chạy. Kế thừa không thể làm được việc này.

## 12. Exercises

**Bài tập Refactoring (Tái cấu trúc mã nguồn):**
1. Một Lập trình viên mới vào nghề viết code sau để quản lý Log:
   ```java
   class FileLogger extends FileWriter {
       public FileLogger(String path) { super(path); }
       public void log(String message) { 
           this.write("[LOG] " + message); 
       }
   }
   ```
2. Phân tích tại sao việc `extends FileWriter` lại là một thiết kế tồi. (Gợi ý: Nó phơi bày tất cả các hàm của `FileWriter` ra ngoài, ai dùng `FileLogger` cũng có thể gọi hàm `delete()`, `close()` gây lỗi).
3. Hãy thiết kế lại class `FileLogger` bằng cách sử dụng nguyên lý Composition. Bọc `FileWriter` vào bên trong như một biến `private` và chỉ cung cấp hàm `log()`.

## 13. References

- [Effective Java - Item 18: Favor composition over inheritance](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/)
- [Head First Design Patterns - Chapter 1 (Strategy Pattern)](https://www.oreilly.com/library/view/head-first-design/0596007124/)
