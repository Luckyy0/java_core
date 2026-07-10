```yaml
Difficulty: Medium
Prerequisites:
  - 02-OOP-Concepts
  - 254-Java-Design-Principles
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Extreme (Câu hỏi kinh điển, chắc chắn 100% bị hỏi khi phỏng vấn Mid/Senior)
Production Importance: Extreme (Xương sống của Object-Oriented Design)
Java Version:
  - All versions
```

# 255 - Bộ Ngũ Kinh OOP (SOLID Principles) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

S.O.L.I.D là viết tắt của 5 nguyên tắc thiết kế hướng đối tượng được giới thiệu bởi Robert C. Martin (Uncle Bob). Nó là "tôn chỉ" để tạo ra phần mềm dễ đọc, dễ mở rộng và dễ bảo trì.

Nếu bạn chỉ thuộc lòng định nghĩa để đối phó phỏng vấn, bạn sẽ quên ngay ngày hôm sau. Bí quyết để làm chủ SOLID là **nhận diện được "mùi code thối" (code smells)** khi vi phạm chúng, và biết cách dùng tính năng của Java (Interface, Abstract Class) để sửa chữa.

Kết thúc bài học, bạn có thể tự tin áp dụng 5 nguyên tắc này vào thực tế và trả lời phỏng vấn ở mức độ Senior.

---

## 2. [S] Single Responsibility Principle (SRP)
*Nguyên tắc Đơn Trách Nhiệm: Một lớp (class) chỉ nên có DUY NHẤT một lý do để thay đổi.*

**Dấu hiệu vi phạm (Code Smell):**
Class `Employee` chứa 3 hàm: `calculatePay()`, `saveToDb()`, `generateReport()`.
- Kế toán yêu cầu đổi công thức tính lương → Sửa class `Employee`.
- DBA yêu cầu đổi sang MongoDB → Sửa class `Employee`.
- Nhân sự yêu cầu đổi format báo cáo → Sửa class `Employee`.
→ Class này có tới 3 lý do để thay đổi! Chạm vào 1 chỗ có thể làm hỏng 2 chỗ kia.

**Cách Fix (Java):**
Tách ra thành các class chuyên biệt (Phân chia mối quan tâm - SoC):
```java
class Employee { 
    // Chỉ chứa trạng thái dữ liệu (Data)
} 
class PayCalculator {
    public Money calculatePay(Employee e) { ... }
}
class EmployeeRepository {
    public void save(Employee e) { ... }
}
class EmployeeReporter {
    public void generateReport(Employee e) { ... }
}
```

---

## 3. [O] Open/Closed Principle (OCP)
*Nguyên tắc Đóng/Mở: Phần mềm nên MỞ để mở rộng (Open for extension), nhưng ĐÓNG để sửa đổi (Closed for modification).*

Nghĩa là khi có yêu cầu thêm tính năng mới, bạn KHÔNG ĐƯỢC PHÉP sửa code cũ đang chạy ổn định. Bạn chỉ được viết thêm code mới.

**Dấu hiệu vi phạm:**
Dùng câu lệnh `if/else` hoặc `switch/case` tràn lan để kiểm tra Type.
```java
public class DiscountService {
    // VI PHẠM: Thêm khách hàng VIP, bạn phải sửa trực tiếp hàm này!
    public double applyDiscount(Customer c, double price) {
        if (c.getType() == REGULAR) return price * 0.9;
        else if (c.getType() == PREMIUM) return price * 0.8;
        return price;
    }
}
```

**Cách Fix (Java):**
Dùng tính **Đa hình (Polymorphism)** hoặc mẫu thiết kế **Strategy**.
```java
// Hợp đồng
interface DiscountStrategy { double apply(double price); }

// MỞ ĐỂ MỞ RỘNG (Viết class mới thoải mái không sợ hỏng code cũ)
class RegularDiscount implements DiscountStrategy { ... }
class PremiumDiscount implements DiscountStrategy { ... }
class VipDiscount implements DiscountStrategy { ... } // Tính năng mới!

// ĐÓNG ĐỂ SỬA ĐỔI (Code này vĩnh viễn không cần sửa thêm if-else nào nữa)
public class DiscountService {
    public double applyDiscount(DiscountStrategy strategy, double price) {
        return strategy.apply(price);
    }
}
```

---

## 4. [L] Liskov Substitution Principle (LSP)
*Nguyên tắc Thay thế Liskov: Lớp con (Subtype) phải có thể thay thế hoàn toàn lớp cha (Supertype) mà không làm hỏng tính đúng đắn của chương trình.*

**Dấu hiệu vi phạm:**
- Lớp con `throw UnsupportedOperationException` cho một hàm của lớp cha.
- Lớp con thay đổi hoàn toàn hành vi mong đợi của lớp cha.
- Rõ nhất là bài toán Hình Chữ Nhật - Hình Vuông kinh điển.

```java
class Rectangle {
    protected int width, height;
    public void setWidth(int w) { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int getArea() { return width * height; }
}

// Hình Vuông "is-a" Hình Chữ Nhật? Theo toán học thì ĐÚNG, theo Liskov thì SAI!
class Square extends Rectangle {
    @Override
    public void setWidth(int w) {
        this.width = w; this.height = w; // Phải giữ cạnh bằng nhau
    }
    @Override
    public void setHeight(int h) {
        this.width = h; this.height = h;
    }
}

// Chạy thử:
void testArea(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    // Kì vọng diện tích = 20. Nếu r là Square, diện tích sẽ = 16! (Phá vỡ kì vọng)
}
```

**Cách Fix (Java):**
Đừng ép chúng kế thừa nhau nếu chúng có hành vi thay đổi trạng thái (mutability) khác nhau. Rút ra một interface chung `Shape` có hàm `getArea()`.

---

## 5. [I] Interface Segregation Principle (ISP)
*Nguyên tắc Phân tách Giao diện: Không nên ép các Client phải phụ thuộc vào những phương thức mà chúng không sử dụng.*

**Dấu hiệu vi phạm:**
Tạo ra một Interface "Béo" (Fat Interface) ôm đồm quá nhiều việc.

```java
interface MultiFunctionMachine {
    void print();
    void scan();
    void fax();
}

// Máy in cùi bắp, không có tính năng fax và scan
class BasicPrinter implements MultiFunctionMachine {
    public void print() { /* In... */ }
    
    // Bị ÉP BUỘC phải override dù không dùng
    public void scan() { throw new UnsupportedOperationException(); }
    public void fax() { throw new UnsupportedOperationException(); }
}
```

**Cách Fix (Java):**
Tách nhỏ interface. Một interface béo chia thành nhiều interface nhỏ.
```java
interface Printer { void print(); }
interface Scanner { void scan(); }
interface Fax { void fax(); }

class BasicPrinter implements Printer {
    public void print() { /* In... */ }
}

class SuperMachine implements Printer, Scanner, Fax {
    // Implement cả 3
}
```

---

## 6. [D] Dependency Inversion Principle (DIP)
*Nguyên tắc Đảo ngược Phụ thuộc:*
*1. Các module cấp cao không nên phụ thuộc vào các module cấp thấp. Cả hai nên phụ thuộc vào Abstractions (Interfaces).*
*2. Abstractions không nên phụ thuộc vào chi tiết. Chi tiết nên phụ thuộc vào Abstractions.*

**Dấu hiệu vi phạm:**
Class Bật đèn (Bậc cao - Chứa logic nghiệp vụ) gọi trực tiếp class Bóng đèn sợi đốt (Bậc thấp - Chi tiết công nghệ).

```java
class LightBulb { public void turnOn() {} }

// Nút bấm bị "trói chết" vào loại bóng đèn sợi đốt
class Switch {
    private LightBulb bulb = new LightBulb(); 
    public void operate() { bulb.turnOn(); }
}
```
Ngày mai muốn dùng nút bấm này cho Quạt trần? Không thể! Bạn phải sửa code class `Switch`. Vi phạm DIP và kéo theo vi phạm cả OCP.

**Cách Fix (Java):**
Đảo ngược lại! Không để Switch gọi thẳng LightBulb. Bắt chúng nó giao tiếp qua một "hợp đồng" (Interface).

```java
// Abstraction (Hợp đồng)
interface Switchable { void turnOn(); }

// Chi tiết (Low-level module) nay phải tuân theo Hợp đồng
class LightBulb implements Switchable { public void turnOn() {} }
class Fan implements Switchable { public void turnOn() {} }

// Module bậc cao nay chỉ phụ thuộc vào Hợp đồng
class Switch {
    private Switchable device;
    public Switch(Switchable device) { // Dependency Injection
        this.device = device;
    }
    public void operate() { device.turnOn(); }
}
```

---

## 7. Interview Questions

**1. [Lý thuyết] Giải thích nguyên lý LSP (Liskov Substitution Principle). Việc vi phạm LSP thường dẫn đến việc vi phạm nguyên lý nào khác trong SOLID?**
- **Giải thích**: LSP quy định rằng object của lớp con phải có khả năng thay thế object của lớp cha ở mọi nơi mà không làm thay đổi tính đúng đắn của ứng dụng. Khi vi phạm LSP (ví dụ lớp con throw `UnsupportedOperationException`), code của client sử dụng lớp cha thường phải thêm vào các lệnh `if (obj instanceof SubClass)` để xử lý ngoại lệ riêng cho lớp con đó. Việc phải thêm hàng loạt lệnh `if-else` kiểm tra Type này chính là sự vi phạm trực tiếp nguyên lý **OCP (Open/Closed Principle)**, vì mỗi lần có lớp con mới, ta lại phải sửa code của client để thêm `if-else`.

**2. [Thực chiến] Trong Java, làm sao để thực thi nguyên lý DIP (Dependency Inversion Principle) một cách hiệu quả trong một ứng dụng lớn (ví dụ hàng trăm classes)?**
- **Giải thích**: Nguyên lý DIP khuyên chúng ta nên phụ thuộc vào Interface thay vì Implementation. Tuy nhiên, ở đâu đó trong ứng dụng, chúng ta vẫn phải dùng từ khóa `new` để khởi tạo Implementation truyền vào. Nếu làm thủ công sẽ cực kì vất vả (gọi là Boilerplate setup). Trong các ứng dụng lớn, để áp dụng DIP hiệu quả, người ta sử dụng các **IoC Container (Inversion of Control) / DI Frameworks** như Spring Framework (Java) hoặc Guice. Các framework này sẽ tự động đọc cấu hình, tự động dùng từ khóa `new` khởi tạo các Dependencies (Dưới dạng Beans) và "tiêm" (Inject) chúng vào các module cấp cao, giúp dev tập trung 100% vào việc code dựa trên Interface.

**3. [Kiến Trúc] Có ý kiến cho rằng Interface Segregation Principle (ISP) và Single Responsibility Principle (SRP) là giống hệt nhau, chỉ khác tên gọi. Bạn nghĩ sao?**
- **Giải thích**: Cả hai đều hướng tới mục tiêu chia nhỏ mọi thứ (Cohesion), nhưng **Góc độ áp dụng (Perspective)** hoàn toàn khác nhau. 
  - **SRP** đứng ở góc độ người thiết kế Class: "Lớp của tôi chỉ nên làm một việc, chỉ có một lý do để thay đổi".
  - **ISP** đứng ở góc độ của Client (người sử dụng Interface): "Tôi là Client, xin đừng ép tôi phải nhìn thấy và phụ thuộc vào những hàm mà tôi không bao giờ gọi". 
Một class có thể tuân thủ SRP (Ví dụ class `AtmMachine` xử lý nghiệp vụ máy ATM) nhưng nó có thể implements một Interface rất béo chứa cả `deposit()`, `withdraw()`, `changePin()`. Đối với Client là "Phần mềm thay đổi mã PIN", nó bị ép phải phụ thuộc vào interface chứa hàm `withdraw()` - đây là vi phạm ISP.

---

## 8. References & Cross References
- **See Also**: [254-Java-Design-Principles.md](254-Java-Design-Principles.md), [260-Dependency-Injection-Concept.md](260-Dependency-Injection-Concept.md), [264-Strategy-Pattern.md](264-Strategy-Pattern.md)
- **Books**: Clean Architecture (Robert C. Martin), Head First Design Patterns.
