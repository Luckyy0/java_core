```yaml
Difficulty: Extreme
Prerequisites:
  - 99-Bounded-Type-Parameters
  - 21-Enums
Estimated Reading Time: 40 min
Estimated Practice Time: 40 min
Interview Frequency: Medium (Phỏng vấn Senior/Architect về thiết kế API Fluent & Enum)
Production Importance: High (Builder Pattern có kế thừa, Self-Type, `java.lang.Enum`)
Java Version:
  - Java 5+
```

# 100 - Ràng buộc kiểu đệ quy (Recursive Type Bounds) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Khi đọc mã nguồn của `java.lang.Enum`, bạn sẽ bắt gặp khai báo `public abstract class Enum<E extends Enum<E>> implements Comparable<E>`. Khai báo tham số kiểu tự tham chiếu tới chính lớp chứa nó như vậy được gọi là **Recursive Type Bounds (Ràng buộc kiểu đệ quy)** — hay còn gọi trong cộng đồng lập trình hướng đối tượng là **F-Bounded Polymorphism** hoặc **CRTP (Curiously Recurring Template Pattern)**.

Kết thúc bài học này, bạn sẽ hiểu rõ cơ chế hoạt động của `T extends Base<T>`, cách nó giải quyết **Self-Type Problem** cho Builder Pattern có kế thừa (kèm phương thức `abstract T self()` để tránh ép kiểu sai), và lý do thiết kế đằng sau `Enum<E extends Enum<E>>`.

---

## 2. Cấu trúc khai báo Recursive Type Bounds

```java
// Tham số kiểu T được ràng buộc bởi một kiểu tham số hóa có chứa chính T
public abstract class BaseBuilder<T extends BaseBuilder<T>> {
    protected abstract T self();
}
```

**Ý nghĩa:** Lớp cha định nghĩa một giao ước rằng bất kỳ lớp con nào kế thừa nó đều phải truyền **chính kiểu của lớp con đó** vào làm tham số `T`, cho phép các phương thức của lớp cha trả về đúng kiểu cụ thể `T` thay vì chỉ trả về `BaseBuilder`.

---

## 3. Bài toán thực tế: Builder Pattern có kế thừa (Self-Type Problem)

### 3.1. Vấn đề khi không dùng Recursive Type Bounds
```java
class VehicleBuilder {
    public VehicleBuilder setColor(String color) { return this; }
}

class CarBuilder extends VehicleBuilder {
    public CarBuilder setEngine(String engine) { return this; }
}

// Khi gọi chuỗi fluent API:
// new CarBuilder().setColor("Red").setEngine("V8");
// Lỗi Compile: setColor() trả về VehicleBuilder, nên không tìm thấy hàm setEngine()!
```

### 3.2. Giải quyết chuẩn mực bằng Recursive Generics + `self()`
Thay vì ép kiểu `(T) this` (dễ gây cảnh báo unchecked cast và tiềm ẩn lỗ hổng nếu ai đó khai báo sai lớp con), Joshua Bloch khuyên dùng phương thức trừu tượng `protected abstract T self()` (Simulated Self-Type idiom):

```java
public abstract class VehicleBuilder<T extends VehicleBuilder<T>> {
    private String color;

    // Lớp con bắt buộc trả về chính `this` với kiểu T chính xác
    protected abstract T self();

    public T setColor(String color) {
        this.color = color;
        return self();
    }
}

public class CarBuilder extends VehicleBuilder<CarBuilder> {
    private String engine;

    @Override
    protected CarBuilder self() {
        return this; // Không cần ép kiểu (T) this!
    }

    public CarBuilder setEngine(String engine) {
        this.engine = engine;
        return this;
    }
}

// Sử dụng mượt mà:
CarBuilder builder = new CarBuilder()
    .setColor("Red")   // Trả về kiểu CarBuilder
    .setEngine("V8");  // Hoàn toàn hợp lệ!
```

---

## 4. Phân tích `java.lang.Enum<E extends Enum<E>>` trong JDK

Mọi `enum` trong Java đều ngầm định kế thừa lớp trừu tượng `java.lang.Enum`:
```java
public abstract class Enum<E extends Enum<E>> implements Comparable<E>, Serializable {
    public final int compareTo(E o) { ... }
    public final Class<E> getDeclaringClass() { ... }
}
```

Nếu JDK chỉ viết `class Enum implements Comparable<Enum>`, bạn có thể gọi `Color.RED.compareTo(Day.MONDAY)` và bị `ClassCastException` lúc chạy. Nhờ **`E extends Enum<E>`**:
- `enum Color { RED, GREEN }` được trình biên dịch sinh thành `final class Color extends Enum<Color>`.
- Phương thức `compareTo(E o)` chỉ chấp nhận đúng kiểu `Color`, nên `Color.RED.compareTo(Day.MONDAY)` bị chặn ngay tại thời điểm biên dịch.

*(Trong nhiều API tổng quát khác, bạn cũng thường gặp dạng rút gọn phổ biến `<T extends Comparable<T>>` hoặc chuẩn PECS `<T extends Comparable<? super T>>` — đảm bảo phần tử `T` có thể so sánh với các phần tử cùng kiểu hoặc kiểu cha của nó.)*

---

## 5. Execution Flow, Complexity & Thread Safety

- **Type Erasure:** Khi biên dịch `VehicleBuilder<T extends VehicleBuilder<T>>`, trình biên dịch kiểm tra tính hợp lệ của kế thừa đệ quy (`CarBuilder extends VehicleBuilder<CarBuilder>`), rồi xóa `T` thành `VehicleBuilder` và chèn lệnh cast `(CarBuilder)` tại nơi gọi `setColor(...)` nếu cần.
- **Time & Space Overhead:** `O(1)` tại runtime (không phát sinh chi phí phụ ngoài 1 lời gọi ảo `self()` thường được JIT inline hoàn toàn).
- **Thread Safety:** Thuộc tính hệ thống kiểu tĩnh, không liên quan tới đồng bộ đa luồng.

---

## 6. Interview Questions

**1. [Design] Khai báo `class Enum<E extends Enum<E>>` trong JDK có ý nghĩa gì và giải quyết vấn đề gì?**
- **Mục đích của câu hỏi:** Đánh giá khả năng đọc hiểu chữ ký Generics phức tạp trong lõi JDK.
- **Giải thích / Trả lời:** Khai báo này ép mọi lớp con của `Enum` phải truyền chính tên kiểu của nó làm tham số `E`, từ đó `Enum` có thể triển khai `Comparable<E>` và `getDeclaringClass()` trả về `Class<E>` với đúng kiểu cụ thể của từng enum. Nhờ vậy, trình biên dịch ngăn chặn việc so sánh hai loại enum khác nhau (như `Color.RED.compareTo(Day.MONDAY)`) ngay lúc compile.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `Enum<E extends Enum<E>>` là đệ quy vô tận khiến trình biên dịch phân tích lặp mãi không dừng.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới tính chất tương tự ở phương thức `getDeclaringClass()` (trả về `Class<E>`) giúp `EnumSet.allOf(Color.class)` và `EnumMap<Color, V>` giữ được an toàn kiểu chặt chẽ.

**2. [Architecture] Self-Type Problem trong Builder Pattern kế thừa là gì và Simulated Self-Type (`self()`) giải quyết thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra ứng dụng thực chiến của Recursive Type Bounds trong OOP (*Effective Java Item 2*).
- **Giải thích / Trả lời:** Khi `CarBuilder` kế thừa `VehicleBuilder`, nếu các phương thức setter của lớp cha trả về kiểu `VehicleBuilder` (tức `this`), chuỗi fluent method chaining sẽ bị gãy khi gọi tiếp phương thức riêng của lớp con (`new CarBuilder().setColor("Red").setEngine("V8")`). Dùng `<T extends VehicleBuilder<T>>` kèm phương thức `protected abstract T self()` buộc mỗi lớp con cụ thể trả về chính `this` với kiểu `T` chính xác (covariantly), giữ nguyên chuỗi fluent chaining qua nhiều tầng kế thừa.
- **Sai lầm hay gặp (Điểm trừ):** Trả về `(T) this` ở lớp cha thay vì dùng `abstract T self()` — gây cảnh báo `unchecked cast` và có thể lỗi nếu ai đó khai báo lớp con truyền nhầm kiểu khác.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra trường hợp có tầng kế thừa thứ 3 (`ElectricCarBuilder extends CarBuilder`): để `ElectricCarBuilder` không bị gãy chain lại tại `setEngine()`, `CarBuilder` bản thân nó cũng phải được tham số hóa thành `abstract class CarBuilder<T extends CarBuilder<T>> extends VehicleBuilder<T>` kèm một `ConcreteCarBuilder` lá!

**3. [Gotcha] Với `abstract class Person<T extends Person<T>>`, tại sao `class Manager extends Person<Employee>` (với `Employee extends Person<Employee>`) lại vẫn biên dịch được?**
- **Mục đích của câu hỏi:** Kiểm tra giới hạn thực tế của Recursive Type Bounds trong hệ thống kiểu Java.
- **Giải thích / Trả lời:** Recursive Type Bounds trong Java chỉ kiểm tra rằng đối số `Employee` truyền vào thỏa mãn `Employee extends Person<Employee>` — điều kiện này **đúng**, nên trình biên dịch chấp nhận `class Manager extends Person<Employee>` dù `Manager` không truyền chính tên mình! Chính vì lỗ hổng này mà nếu ở lớp cha `Person` ta viết ép kiểu mù `(T) this`, gọi hàm trên `Manager` sẽ ném `ClassCastException` khi ép `Manager` thành `Employee`! Dùng phương thức `protected abstract T self()` buộc `Manager` phải override `protected Employee self()` và trình biên dịch sẽ phát hiện lỗi ngay nếu viết `return this;`.
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng `<T extends Base<T>>` đảm bảo 100% lớp con luôn tự truyền chính tên mình ở Java.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra đây là sự khác biệt rõ rệt giữa Simulated Self-Type của Java với kiểu `Self` bản địa (first-class `Self` type) trong Rust hoặc Swift.

**4. [Comparison] Tại sao nên viết `<T extends Comparable<? super T>>` thay vì chỉ viết `<T extends Comparable<T>>` trong các thư viện chuẩn?**
- **Mục đích của câu hỏi:** Kết hợp Recursive Type Bounds với nguyên lý PECS.
- **Giải thích / Trả lời:** Nếu chỉ dùng `<T extends Comparable<T>>`, một lớp con kế thừa từ lớp cha đã implement `Comparable<Parent>` (ví dụ `ScheduledFuture<V>` kế thừa `Delayed` vốn implements `Comparable<Delayed>`, hay `Dog extends Animal` với `Animal implements Comparable<Animal>`) sẽ **không** implement `Comparable<Dog>` trực tiếp mà implement `Comparable<Animal>` (`Comparable<? super Dog>`), nên bị hàm `<T extends Comparable<T>>` từ chối! Viết `<T extends Comparable<? super T>>` theo chuẩn PECS giúp hỗ trợ cả kế thừa lớp cài đặt `Comparable`.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định `Dog` kế thừa `Animal implements Comparable<Animal>` thì tự động là `Comparable<Dog>`.
- **Điểm cộng (Bonus / How to impress):** Kiểm chứng bằng chữ ký chính thức của `Collections.sort` và `Collections.max` trong JDK: đều dùng `<T extends Comparable<? super T>>`.

**5. [Design] Khai báo `class MyClass<T extends MyClass<T>>` có gây đệ quy vô hạn lúc biên dịch không?**
- **Mục đích của câu hỏi:** Hiểu cách trình biên dịch biểu diễn đồ thị ràng buộc kiểu.
- **Giải thích / Trả lời:** Không. Đây là một khai báo ràng buộc cấu trúc (F-bounded constraint) chứ không phải mở rộng template đệ quy sinh mã vô hạn. Khi bạn kiểm tra một kiểu cụ thể `Foo extends MyClass<Foo>`, trình biên dịch chỉ kiểm tra quan hệ phân lớp hữu hạn một bước: `Foo` có phải subtype của `MyClass<Foo>` hay không.
- **Sai lầm hay gặp (Điểm trừ):** Lo ngại hiệu năng compile hoặc stack overflow của `javac` khi định nghĩa type bound tự tham chiếu.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng dù không gây đệ quy vô hạn lúc compile, vẫn có thể gặp các chuỗi generic lồng sâu quá mức (recursive wildcards) khi suy luận kiểu phức tạp — cần giữ thiết kế API đơn giản tối đa (KISS).

---

## 7. Exercises

- **Basic:** Tạo chuỗi Builder 2 tầng `Pizza.Builder<T extends Pizza.Builder<T>>` và `NyPizza.Builder extends Pizza.Builder<NyPizza.Builder>` (theo mẫu *Effective Java Item 2*), không dùng ép kiểu `(T) this` mà dùng `abstract T self()`.
- **Implementation:** Tạo interface `Copyable<T extends Copyable<T>>` với phương thức `T deepCopy()`, cài đặt lớp `Document implements Copyable<Document>` trả về bản sao độc lập.
- **Debug (Bẫy `Manager extends Person<Employee>`):** Thử khai báo `class Manager extends Person<Employee>` trong một ví dụ có dùng `(T) this` và chứng kiến `ClassCastException`, sau đó thay bằng `protected abstract T self()` để thấy trình biên dịch chặn ngay lỗi thiết kế.

---

## 8. References & Cross References

- **See Also:** [99-Bounded-Type-Parameters.md](99-Bounded-Type-Parameters.md), [21-Enums.md](../02-Java-Language/21-Enums.md), [262-Builder-Pattern.md](../12-Advanced-Java-Design-and-Best-Practices/262-Builder-Pattern.md).
- **Prerequisites:** [99-Bounded-Type-Parameters.md](99-Bounded-Type-Parameters.md).
- **Official Documentation:** *Effective Java (3rd Edition)* — Joshua Bloch, Item 2 & Item 30; [java.lang.Enum (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html).
