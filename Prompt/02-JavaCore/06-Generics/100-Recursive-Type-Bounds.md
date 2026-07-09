```yaml
Difficulty: Extreme
Prerequisites:
  - 99-Bounded-Type-Parameters
  - 24-Enums
Estimated Reading Time: 45 min
Estimated Practice Time: 45 min
Interview Frequency: Low (Chủ yếu dành cho Senior/Architect)
Production Importance: High (Mẫu thiết kế Builder, Generic Enums)
Java Version:
  - Java 5
```

# 100 - Ràng Buộc Kiểu Đệ Quy (Recursive Type Bounds) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Lần đầu tiên nhìn thấy dòng chữ `class Enum<E extends Enum<E>>` trong mã nguồn JDK, 99% lập trình viên Java đều cảm thấy "lú lẫn" và chóng mặt. Làm thế nào một chữ `E` lại có thể kế thừa chính bản thân một cái Lớp đang chứa nó?
Đó chính là tuyệt kỹ **Recursive Type Bounds (Ràng Buộc Kiểu Đệ Quy)**.
Kết thúc bài này, bạn sẽ giải mã được cấu trúc Hack não nhất của Java Generics, hiểu được lý do tại sao nó lại được dùng để bảo vệ Lớp Enum, và cách ứng dụng nó để viết Mẫu thiết kế Builder (Builder Pattern) cực mượt mà cho các Lớp có tính Kế thừa (Inheritance).

## 2. Anatomy of Recursive Type Bounds (Giải Phẫu Cú Pháp)

**Cú pháp khai báo:**
```java
// Tham số T bị ràng buộc bởi một Biểu thức có chứa chính chữ T đó!
public abstract class MyBaseClass<T extends MyBaseClass<T>> {
    // ...
}
```

**Dịch nghĩa:** 
"Tôi định nghĩa một Lớp cơ sở (Base). Bất cứ ai muốn kế thừa Lớp cơ sở này, HỌ PHẢI TRUYỀN CHÍNH TÊN CLASS CỦA HỌ VÀO LÀM THAM SỐ `T`".
Nó tạo ra một lời thề huyết thống: Lớp con sẽ bị khóa chặt vào đúng hệ gen của nó, không được lai tạp.

## 3. Core Concept (Bài Toán Builder Pattern Kế Thừa)

Để hiểu Đệ Quy Kiểu, ta hãy xem xét một thảm họa khi Dùng Builder Pattern có Kế Thừa (Inheritance) mà KHÔNG có Đệ Quy.

**Bài toán:** Ta có `VehicleBuilder` và lớp con `CarBuilder`.
```java
// Lớp Cha (Không dùng Đệ quy Generics)
class VehicleBuilder {
    public VehicleBuilder setColor(String color) { return this; }
}

// Lớp Con
class CarBuilder extends VehicleBuilder {
    public CarBuilder setEngine(String engine) { return this; }
}

// LÚC SỬ DỤNG:
CarBuilder builder = new CarBuilder();
// 💥 LỖI COMPILE NGAY BƯỚC NÀY!
builder.setColor("Red").setEngine("V8"); 
```
*Tại sao lỗi?* Vì hàm `setColor` của Lớp Cha trả về kiểu `VehicleBuilder`. Bạn gọi tiếp hàm `setEngine` trên `VehicleBuilder` thì Compiler báo "Không tìm thấy hàm setEngine". Bạn bị đứt xích (Fluent Chain broken)!

## 4. Giải Quyết Bằng Recursive Generics

Bây giờ ta "Yểm bùa" đệ quy cho Lớp Cha. 
Lớp Cha sẽ không trả về `VehicleBuilder` nữa, mà nó trả về Đứa Con Đang Gọi Nó (`T`).

```java
// BƯỚC 1: Lớp Cha đệ quy
abstract class VehicleBuilder<T extends VehicleBuilder<T>> {
    
    // Yêu cầu Lớp con tự cung cấp con trỏ this của nó
    protected abstract T self(); 

    public T setColor(String color) { 
        System.out.println("Set color: " + color);
        return self(); // Trả về T (Tức là Đứa Con)
    }
}

// BƯỚC 2: Lớp Con truyền chính tên nó vào T
class CarBuilder extends VehicleBuilder<CarBuilder> {
    
    @Override
    protected CarBuilder self() { return this; } // Cung cấp this

    public CarBuilder setEngine(String engine) { 
        System.out.println("Set engine: " + engine);
        return this; 
    }
}

// LÚC SỬ DỤNG (KỲ DIỆU CHƯA):
CarBuilder builder = new CarBuilder();
// ✅ CHẠY MƯỢT MÀ! setColor giờ đây trả về CarBuilder, nên ta gọi setEngine được.
builder.setColor("Red").setEngine("V8"); 
```

## 5. Bí Ẩn Của Enum (Giải Mã Mã Nguồn JDK)

Ví dụ kinh điển nhất của Đệ quy là Lớp tổ tiên `java.lang.Enum` của mọi Enums trong Java.

```java
// Mã nguồn gốc của Java
public abstract class Enum<E extends Enum<E>> implements Comparable<E> { ... }
```

**Tại sao phải làm vậy?**
Vì mọi Enum đều có hàm so sánh (Comparable). 
Nếu Sun Microsystems chỉ viết: `class Enum implements Comparable<Enum>`
Thì Hậu Quả Là: Bạn có thể lấy Enum `Color.RED` đi so sánh với Enum `Day.MONDAY`!!! (Vì cả hai đều là con của Enum). Vô nghĩa và nổ Runtime!

Nhờ có: `class Enum<E extends Enum<E>> implements Comparable<E>`
Nghĩa là: "Mỗi class con (E) chỉ được phép so sánh với CHÍNH CLASS CON ĐÓ (E)".
```java
enum Color { RED, GREEN } // Compiler tự dịch thành: class Color extends Enum<Color>
enum Day { MONDAY, TUESDAY } // Dịch thành: class Day extends Enum<Day>

Color.RED.compareTo(Color.GREEN); // ✅ OK! (Cùng là Color)
Color.RED.compareTo(Day.MONDAY);  // ❌ LỖI COMPILE NGAY LẬP TỨC!
```
Sự an toàn tuyệt đối lúc Compile được xác lập.

## 6. Time & Space Complexity
Giống như mọi phép toán Generics, Recursive Type Bounds tốn `O(1)` overhead. Mọi chuyện được trình biên dịch (Compiler) kiểm tra và bốc hơi bằng Type Erasure khi chạy.

## 7. Execution Flow (Kiểm tra của Compiler)

Khi Compiler gặp khai báo `class CarBuilder extends VehicleBuilder<CarBuilder>`:
1. Nó kiểm tra xem chữ `CarBuilder` truyền vào có thỏa mãn điều kiện `<T extends VehicleBuilder<T>>` không?
2. Có! Vì `CarBuilder` đúng là đang kế thừa `VehicleBuilder<CarBuilder>`.
3. Khi biên dịch mã máy, Type Erasure sẽ xóa `T` thành `VehicleBuilder`.

## 8. Thread Safety (Không Liên Quan)
Đây là kiến trúc cú pháp để giải quyết vấn đề Trả về Kiểu Con (Self-Type) trong Hướng Đối Tượng, không liên quan đến Thread-Safety.

## 9. Interview Questions

**1. [Kiến Trúc] Cú pháp `T extends Comparable<T>` có ý nghĩa gì? Tại sao không dùng `T extends Comparable`?**
- **Mục đích:** Đánh giá hiểu biết thiết kế API căn bản.
- **Giải thích / Trả lời:** `T extends Comparable<T>` mang ý nghĩa: Lớp T bắt buộc phải có khả năng TỰ SO SÁNH với những Đối tượng Cùng Lớp với nó. Nếu chỉ dùng `T extends Comparable` (Raw Type), thì bạn có thể so sánh T với bất cứ Object nào trên đời (Vì hàm compareTo sẽ nhận tham số là Object), dẫn đến rủi ro sập ứng dụng (ClassCastException) lúc chạy.

**2. [Mã Nguồn] Giải thích lời nguyền `class Enum<E extends Enum<E>>`?**
- **Mục đích:** Nắm bắt tuyệt kỹ khó nhất của Generics.
- **Giải thích / Trả lời:** Lời khai báo này ép buộc một Lớp Con khi kế thừa `Enum` BẮT BUỘC phải truyền chính Class Name của nó lên cho Cha. Mục đích tối thượng là giúp Lớp Cha (`Enum`) có thể định nghĩa hàm `compareTo(E o)`. Nhờ đó, một Enum chỉ có thể so sánh với những giá trị cùng loại với nó (Ví dụ Color với Color), chặn đứng việc so sánh Color với Month ngay từ lúc Compile.

**3. [Thực Chiến] Self-Type Problem (Vấn đề kiểu bản thân) là gì? Recursive Type Bounds giải quyết nó thế nào?**
- **Mục đích:** Hiểu sâu về Hướng đối tượng và Builder Pattern.
- **Giải thích / Trả lời:** Self-Type Problem xảy ra khi một Lớp Cha muốn trả về "Chính Kiểu của Lớp Con" (`this`) để phục vụ việc Chaining Method (Gọi hàm liên hoàn). Nếu Cha trả về Lớp Cha, thì chuỗi chaining bị gãy ở Lớp Con. Bằng cách dùng Recursive Type Bounds `<T extends Base<T>>`, Lớp Cha ép Lớp Con truyền tên của nó vào, sau đó Lớp Cha dùng chính chữ `T` đó làm kiểu trả về.

**4. [Gotcha] Đoạn code `class MyClass<T extends MyClass<T>>` có gây vô tận (Infinite Recursion) lúc biên dịch không?**
- **Mục đích:** Hiểu về Compile-time.
- **Giải thích / Trả lời:** Không hề. Đây chỉ là một Khai báo Cấu Trúc (Structural Declaration). Trình biên dịch không nội suy vô hạn (kiểu MyClass của MyClass của MyClass...). Nó chỉ đơn giản dùng một biểu thức Đại Số để kiểm tra chéo (Cross-check) khi bạn GỌI Lớp này.

**5. [Thiết Kế] Tại sao Java không hỗ trợ một từ khóa `self` thay vì bắt viết Đệ Quy Generics dài dòng?**
- **Mục đích:** Bức tranh toàn cảnh về ngôn ngữ.
- **Giải thích / Trả lời:** Một số ngôn ngữ hiện đại (như Rust, Swift) có hỗ trợ kiểu dữ liệu `Self` trỏ về lớp hiện tại. Java không có tính năng này từ đầu (ra mắt năm 1995), và việc thêm nó vào sau này quá tốn kém và phá vỡ Tương Thích Ngược. Do đó, các Kiến trúc sư của Java đã lợi dụng cú pháp Generics Đệ Quy như một thủ thuật (Workaround) để giả lập tính năng `Self` type.

## 10. Exercises

- **Basic:** Tạo class `Person<T extends Person<T>>`. Viết hàm `T setName(String name)` trả về `(T) this`. Kế thừa nó bằng class `Employee extends Person<Employee>` và thêm hàm `Employee setSalary(double salary)`. Viết hàm main thực hiện chuỗi: `new Employee().setName("John").setSalary(1000);` để thấy Self-Type hoạt động.
- **Implementation:** Viết một interface `CloneableGeneric<T extends CloneableGeneric<T>>` chứa hàm `T cloneMe()`. Viết 1 class `Sheep implements CloneableGeneric<Sheep>` và triển khai hàm `cloneMe()` trả về một con cừu mới.
- **Debug:** Trong bài Basic ở trên, hãy thử cố tình viết sai Lớp con: `class Manager extends Person<Employee>`. Quan sát xem Compiler có báo lỗi ở khai báo class không? (Đáng ngạc nhiên là Không Lỗi! Lý do: Trình biên dịch chỉ kiểm tra `Employee` có extends `Person` không - Có! Đây là một lỗ hổng của Recursive Type Bounds, nó không thể 100% bắt bạn truyền ĐÚNG bản thân bạn, mà nó chỉ bắt bạn truyền một lớp con HỢP LỆ. Để phòng ngừa, người ta phải kết hợp hàm abstract `protected abstract T self()`).

## 11. References & Cross References
- **See Also:** [99-Bounded-Type-Parameters.md](99-Bounded-Type-Parameters.md), [262-Builder-Pattern.md](../12-Advanced-Java-Design/262-Builder-Pattern.md).
- **Prerequisites:** [99-Bounded-Type-Parameters.md](99-Bounded-Type-Parameters.md).
- **Official Documentation:** "Effective Java" book by Joshua Bloch (Item 30: Favor generic methods).
