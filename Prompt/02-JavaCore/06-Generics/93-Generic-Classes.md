```yaml
Difficulty: Basic
Prerequisites:
  - 92-Generics
  - 32-Classes
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - Java 5 (Generic Classes)
  - Java 9 (Diamond trên Anonymous Classes)
  - Java 16+ (Generic Records)
```

# 93 - Lớp tổng quát (Generic Classes) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Sau khi làm quen với cách dùng các lớp Generic có sẵn như `ArrayList<String>`, bước tiếp theo là tự thiết kế các **Lớp tổng quát (Generic Classes)** cho mã nguồn của chính bạn. Thay vì viết cứng kiểu dữ liệu cho thuộc tính và phương thức, bạn khai báo một hoặc nhiều **Tham số kiểu (Type Parameters)** như `<T>`, `<K, V>` để lớp có thể tái sử dụng an toàn cho nhiều loại dữ liệu khác nhau.

Kết thúc bài học này, bạn sẽ nắm vững cách thiết kế Generic Class (và **Generic Record** từ Java 16+), các ràng buộc quan trọng của trình biên dịch (cấm `static T`, `new T()`, `new T[]`), chi phí bytecode (không bị Code Bloat như C++), và cách lồng ghép các kiểu Generic (composition).

---

## 2. Cú pháp & Thiết kế Generic Class và Generic Record

### 2.1. Generic Class một tham số kiểu
```java
// Tham số kiểu <T> đặt ngay sau tên Class
public class Box<T> {
    private T item;

    public void set(T item) { this.item = item; }
    public T get() { return this.item; }
}
```
Thay vì phải viết trùng lặp `StringBox`, `IntegerBox`, `UserBox`, bạn chỉ cần duy nhất một lớp `Box<T>` nhưng vẫn giữ nguyên kiểm tra kiểu tĩnh lúc biên dịch.

### 2.2. Nhiều tham số kiểu (Multiple Type Parameters)
Một lớp có thể nhận nhiều tham số kiểu phân cách bởi dấu phẩy (điển hình là cặp khóa–giá trị `K, V`):
```java
public class KeyValuePair<K, V> {
    private final K key;
    private final V value;

    public KeyValuePair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() { return key; }
    public V getValue() { return value; }
}

KeyValuePair<String, Integer> score = new KeyValuePair<>("Alice", 95);
```

### 2.3. `[Java 16+]` Generic Records & Anonymous Diamond (Java 9+)
Từ Java 16, **`record`** cũng hỗ trợ đầy đủ Generics để tạo các DTO / Value Object / Wrapper bất biến cực kỳ ngắn gọn:
```java
public record ApiResponse<T>(boolean success, T payload, String errorCode) {}
```
*(Và từ **Java 9**, khi khởi tạo anonymous inner class kế thừa một generic class/interface, bạn có thể viết gọn `Box<String> special = new Box<>() { ... };` mà không cần lặp lại `<String>`.)*

---

## 3. Các giới hạn bắt buộc khi thiết kế Generic Class

Do Type Erasure xóa tham số kiểu thành `Object` (hoặc chặn trên), Java áp đặt một số quy tắc chặt chẽ:

### Quy tắc 1: Thành viên `static` không được tham chiếu tới `<T>` của Class
```java
public class Box<T> {
    // Lỗi Compile: non-static type variable T cannot be referenced from a static context
    // private static T globalItem;
}
```
*Lý do:* Biến `static` thuộc về bản thân lớp và dùng chung cho mọi instance (`Box<String>`, `Box<Integer>`), nên không thể mang một kiểu `T` riêng biệt theo từng instance. *(Lưu ý: một phương thức `static` có thể tự khai báo tham số kiểu riêng như `public static <E> Box<E> of(E val)`.)*

### Quy tắc 2: Không thể khởi tạo trực tiếp `new T()`
```java
public class Factory<T> {
    public T create() {
        // return new T(); // Lỗi Compile: không biết class cụ thể để gọi constructor
        return null;
    }
}
```
*Giải pháp:* Truyền vào một `Supplier<T>` (từ Java 8, ví dụ `Factory<>(User::new)`) hoặc `Class<T>` (`clazz.getDeclaredConstructor().newInstance()`).

### Quy tắc 3: Không thể tạo mảng `new T[]` trực tiếp
```java
public class MyArray<T> {
    // private T[] array = new T[10]; // Lỗi Compile: generic array creation
    @SuppressWarnings("unchecked")
    private final T[] array = (T[]) new Object[10]; // Workaround nội bộ (đảm bảo mảng không lọt ra ngoài)
}
```
*(Nếu cần an toàn hơn và linh hoạt kích thước, hãy dùng `List<T>` thay cho `T[]`, hoặc `Array.newInstance(Class<T>, int)` khi buộc phải trả về mảng kiểu `T[]` ra bên ngoài).*

---

## 4. Time, Space & Memory Impact (Tránh Code Bloat)

- Trong **C++ Templates**, mỗi lần dùng `Box<int>` và `Box<std::string>`, trình biên dịch sinh ra hai bản mã máy tách biệt, có thể gây phình dung lượng file nhị phân (Code Bloat).
- Trong **Java**, nhờ Type Erasure, dù bạn khởi tạo `Box<String>`, `Box<Integer>`, `Box<Order>`, JVM chỉ nạp **duy nhất 1 class `Box.class`** vào bộ nhớ Metaspace. Mọi `T` không ràng buộc đều được biên dịch thành `Object` ở tầng bytecode, giúp kích thước ứng dụng nhỏ gọn và thời gian nạp lớp nhanh.

---

## 5. Thread Safety

Việc khai báo `<T>` hoàn toàn không làm lớp trở nên thread-safe. Nếu hai luồng cùng gọi `box.set(...)` trên một instance `Box<String>`, ứng dụng vẫn gặp race condition nếu thiếu đồng bộ hóa (hoặc nếu không thiết kế bất biến như `record` với dữ liệu immutable).

---

## 6. Code Example: Lồng ghép Generic Class (Composition)

```java
import java.util.ArrayList;
import java.util.List;

public class ShippingContainer<T> {
    private final List<Box<T>> boxes = new ArrayList<>();

    public void addBox(Box<T> box) {
        boxes.add(box);
    }

    public int count() {
        return boxes.size();
    }

    public static void main(String[] args) {
        ShippingContainer<String> textContainer = new ShippingContainer<>();
        Box<String> b1 = new Box<>();
        b1.set("Book");
        textContainer.addBox(b1);

        // textContainer.addBox(new Box<Integer>()); // Lỗi Compile: khác tham số kiểu
        System.out.println("Số hộp trong container: " + textContainer.count());
    }
}
```

---

## 7. Interview Questions

**1. [Architecture] Nếu ở bytecode mọi `<T>` đều biến thành `Object`, tại sao không viết thẳng `class Box { private Object item; }` mà phải dùng `class Box<T>`?**
- **Mục đích của câu hỏi:** Phân biệt giá trị của kiểm tra kiểu tĩnh so với biểu diễn runtime.
- **Giải thích / Trả lời:** Dù cấu trúc field sau Type Erasure giống nhau, `Box<T>` cho phép trình biên dịch kiểm soát chặt chẽ đầu vào theo từng instance (`Box<String>` chỉ nhận `String`), đồng thời tự động chèn lệnh ép kiểu an toàn ở nơi đọc `get()`. Với `Object`, mọi kiểu đều bị trộn lẫn và lập trình viên phải tự ép kiểu thủ công, dễ dẫn tới `ClassCastException` lúc chạy.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `Box<String>` ở Java thực sự sinh ra một class mới trong JVM có trường `private String item`.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới việc file `.class` của `Box<T>` vẫn lưu thuộc tính `Signature` (`<T:Ljava/lang/Object;>`) để các công cụ/compiler và Reflection (`TypeVariable`) nhận biết class này là generic khi biên dịch module khác hoặc phân tích metadata.

**2. [Gotcha] Tại sao không được khai báo biến `private static T instance;` bên trong `class Singleton<T>`?**
- **Mục đích của câu hỏi:** Kiểm tra sự phân biệt vòng đời class-level (`static`) và instance-level (`<T>`).
- **Giải thích / Trả lời:** Biến `static` tồn tại ở cấp độ lớp và được chia sẻ chung giữa tất cả các thể hiện của lớp đó trong cùng một ClassLoader. Trong khi đó, tham số kiểu `<T>` chỉ mang ý nghĩa cụ thể cho từng biến hoặc instance (`Box<String>` vs `Box<Integer>`). Nếu cho phép `static T`, hai biến khác kiểu sẽ dùng chung một trường tĩnh mâu thuẫn kiểu dữ liệu với nhau.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn rằng `static method` cũng không được dùng Generics (thực tế static method hoàn toàn dùng được nếu khai báo `<E>` riêng cho chính method đó).
- **Điểm cộng (Bonus / How to impress):** Giải thích cách lách khi cần một hằng số dùng chung rỗng an toàn kiểu (như `Collections.emptyList()`): khai báo `private static final Box<?> EMPTY = new Box<>();` và cung cấp static generic factory `@SuppressWarnings("unchecked") public static <T> Box<T> empty() { return (Box<T>) EMPTY; }` khi instance hoàn toàn bất biến/rỗng.

**3. [Runtime] Có thể viết `if (obj instanceof T)` hoặc `new T()` trong một Generic Class không?**
- **Mục đích của câu hỏi:** Nắm rõ giới hạn runtime do Type Erasure.
- **Giải thích / Trả lời:** Cả hai đều bị cấm ở mức compile error. Tại thời điểm chạy, thông tin kiểu thực tế ứng với `T` không tồn tại trên instance nên JVM không biết cần kiểm tra `instanceof` với class nào, cũng như không biết kích thước vùng nhớ hay constructor nào để gọi `new T()`. Thay vào đó, hãy truyền `Supplier<T>` để tạo đối tượng hoặc `Class<T>` để gọi `clazz.isInstance(obj)`.
- **Sai lầm hay gặp (Điểm trừ):** Đề xuất dùng `Class.newInstance()` đã deprecated từ Java 9 thay vì `clazz.getDeclaredConstructor().newInstance()` hoặc `Supplier<T>`.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng `Supplier<T>` (`User::new`) an toàn hơn Reflection vì được kiểm tra sự tồn tại của constructor không tham số ngay tại compile-time!

**4. [Language Design] So sánh ưu/nhược điểm giữa cách làm của Java (Type Erasure) và C++ Templates / C# Reified Generics?**
- **Mục đích của câu hỏi:** Đánh giá tư duy trade-off ở cấp độ thiết kế ngôn ngữ.
- **Giải thích / Trả lời:** C++ Templates sinh mã riêng cho từng kiểu cụ thể (tốc độ cao, hỗ trợ primitive, không boxing) nhưng gây Code Bloat và tăng thời gian biên dịch. C# lưu thông tin kiểu vào CLR metadata và JIT tạo mã chuyên biệt (hỗ trợ cả value type lẫn `typeof(T)` runtime). Java chọn Type Erasure chủ yếu để bảo đảm **tương thích nhị phân ngược (binary backward compatibility)** với hàng triệu dòng code pre-Java 5 và giữ kích thước `.class` tối thiểu trong Metaspace, đánh đổi bằng việc không hỗ trợ primitive trực tiếp trong `<T>` và mất kiểu tại runtime trên instance.
- **Sai lầm hay gặp (Điểm trừ):** Kết luận đơn giản rằng Type Erasure là "thiết kế lỗi thời" mà không giải thích bối cảnh di chuyển cả hệ sinh thái Java 1.4 lên Java 5 không cần recompile thư viện cũ.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới giải pháp lâu dài của hệ sinh thái JVM: **Project Valhalla** nhằm bổ sung Value Classes & Generic Specialization mà vẫn bảo toàn tương thích ngược.

**5. [Modern Java] Lợi thế khi dùng `record Result<T>(...)` (Java 16+) so với viết `class Result<T>` truyền thống là gì?**
- **Mục đích của câu hỏi:** Kết hợp Generics với các tính năng Java 16–21+ hiện đại.
- **Giải thích / Trả lời:** `Generic Record` loại bỏ toàn bộ boilerplate (`private final` fields, constructor, getters, `equals`, `hashCode`, `toString`), đảm bảo tính **bất biến nông (shallow immutability)** mặc định (rất an toàn khi truyền qua đa luồng), và tích hợp trực tiếp với **Record Patterns** (Java 21) trong `if` / `switch` để giải cấu trúc giá trị `T` ra dùng gọn gàng.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `record` không thể có tham số kiểu `<T>` hoặc không thể implements `Generic Interface`.
- **Điểm cộng (Bonus / How to impress):** Đưa ra ví dụ `public sealed interface Result<T> permits Success<T>, Failure<T>` kết hợp `record Success<T>(T value) implements Result<T> {}` để mô hình hóa Algebraic Data Types thay thế exception cho luồng nghiệp vụ.

---

## 8. Exercises

- **Basic:** Tạo một `record Triple<A, B, C>(A first, B second, C third) {}` và khởi tạo một instance `<String, Integer, Boolean>` trong `main`.
- **Implementation:** Viết lớp `GenericStack<E>` tự quản lý một `ArrayList<E>` nội bộ với các phương thức `push(E)`, `E pop()`, `E peek()`, `boolean isEmpty()`, và `int size()`. Xử lý ngoại lệ `EmptyStackException` hoặc `NoSuchElementException` khi stack rỗng.
- **Refactoring:** Viết lại lớp `Factory<T>` sao cho không dùng `new T()` mà nhận một `Supplier<T>` trong constructor (ví dụ `new Factory<>(ArrayList::new)`).

---

## 9. References & Cross References

- **See Also:** [94-Generic-Methods.md](94-Generic-Methods.md), [95-Generic-Interfaces.md](95-Generic-Interfaces.md), [25-Records.md](../02-Java-Language/25-Records.md).
- **Prerequisites:** [92-Generics.md](92-Generics.md), [32-Classes.md](../03-OOP/32-Classes.md).
- **Official Documentation:** [Generic Types (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/types.html)
