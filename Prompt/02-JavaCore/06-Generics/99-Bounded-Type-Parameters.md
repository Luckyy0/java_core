```yaml
Difficulty: Medium
Prerequisites:
  - 93-Generic-Classes
  - 96-Type-Erasure
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium
Production Importance: High (Bắt buộc cho các thuật toán so sánh, toán học và ràng buộc đa giao diện)
Java Version:
  - Java 5+ (Single & Intersection Type Bounds)
```

# 99 - Tham số kiểu có ràng buộc (Bounded Type Parameters) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Khi khai báo `class Box<T>`, tham số `T` mặc định hoàn toàn tự do (`T extends Object`): người dùng có thể truyền vào bất kỳ kiểu tham chiếu nào, và bên trong thân lớp bạn chỉ gọi được các phương thức của `Object` (`toString`, `equals`, `hashCode`). Tuy nhiên, nếu bạn viết thuật toán toán học hoặc sắp xếp, bạn cần ép kiểu `T` phải thuộc một nhóm kiểu nhất định để gọi được các phương thức chuyên biệt của nhóm đó.

**Bounded Type Parameters (Tham số kiểu có ràng buộc)** giới hạn miền giá trị hợp lệ của `<T>` ngay tại vị trí **khai báo** Class, Interface hoặc Method. Kết thúc bài này, bạn sẽ nắm vững cú pháp ràng buộc đơn (`<T extends Number>`), **Đa ràng buộc / Intersection Types** (`<T extends BaseClass & Interface1 & Interface2>`), quy tắc sắp xếp thứ tự class/interface, và cơ chế Type Erasure đặc biệt lên cận đầu tiên bên trái.

---

## 2. Ràng buộc đơn (Single Upper Bound: `<T extends X>`)

Lưu ý rằng trong khai báo tham số kiểu, từ khóa `extends` mang nghĩa chung là **"là subtype của"** — áp dụng cho **cả kế thừa `Class` lẫn triển khai `Interface`**:

```java
// T bắt buộc phải là Number hoặc lớp con của Number (Integer, Double, BigDecimal...)
public class MathBox<T extends Number> {
    private final T value;

    public MathBox(T value) {
        this.value = value;
    }

    public double asDouble() {
        // Nhờ bound Number, trình biên dịch cho phép gọi phương thức của Number trực tiếp
        return value.doubleValue();
    }
}
```

**Hai lợi ích chính:**
1. **Kiểm soát đầu vào:** Chặn `new MathBox<String>("abc")` ngay từ lúc biên dịch.
2. **Mở rộng tập phương thức khả dụng trên `T`:** Có thể gọi toàn bộ phương thức công khai của kiểu cận trên (ví dụ `doubleValue()`, `intValue()`).

---

## 3. Đa ràng buộc — Intersection Types (`<T extends Class & Interface1 & Interface2>`)

Đôi khi một tham số kiểu cần đồng thời thỏa mãn nhiều điều kiện — ví dụ vừa là `Number`, vừa phải hỗ trợ so sánh `Comparable<T>`, lại vừa `Serializable`:

```java
public class ComparableMathBox<T extends Number & Comparable<T> & java.io.Serializable> {
    private final T first;
    private final T second;

    public ComparableMathBox(T first, T second) {
        this.first = first;
        this.second = second;
    }

    public T max() {
        return first.compareTo(second) >= 0 ? first : second;
    }

    public double sumAsDouble() {
        return first.doubleValue() + second.doubleValue();
    }
}
```

### Quy tắc bắt buộc của Đa ràng buộc (Multiple Bounds):
1. **Tối đa chỉ được có 1 Class** trong danh sách ràng buộc (vì Java là ngôn ngữ đơn kế thừa class). Các thành phần còn lại đều phải là **Interface**.
2. **Class (nếu có) bắt buộc phải đứng ĐẦU TIÊN** ngay sau `extends`:
   - Đúng: `<T extends Number & Comparable<T>>`
   - Sai (Compile Error): `<T extends Comparable<T> & Number>`
3. Nếu chỉ có các Interface (`<T extends Serializable & Comparable<T>>`), thứ tự ảnh hưởng trực tiếp tới **kết quả Type Erasure**.

---

## 4. Phân biệt `<T extends X>` (Type Parameter Bound) vs `<? extends X>` (Wildcard)

- **`<T extends Number>`:** Dùng tại **nơi định nghĩa** Class, Interface hoặc Method để tạo ra một tên kiểu `T` có thể dùng lặp lại (làm kiểu trả về `T`, ràng buộc 2 tham số cùng kiểu `T`, hay kết hợp nhiều bound với `&`).
- **`<? extends Number>`:** Dùng tại **nơi sử dụng** (kiểu tham số, kiểu biến) khi không cần đặt tên `T`. Lưu ý **Wildcard không hỗ trợ Multiple Bounds** (không viết được `<? extends Number & Comparable>`).

---

## 5. Internal Mechanism: Type Erasure trên Bounded & Multiple Bounds

Bounded Type tác động trực tiếp tới mã bytecode do `javac` tạo ra:

- `<T>` (không ràng buộc) $\rightarrow$ erase thành **`Object`**.
- `<T extends Number>` $\rightarrow$ erase thành **`Number`** (giảm số lần ép kiểu khi gọi phương thức của `Number`).
- **Với Multiple Bounds `<T extends FirstBound & SecondBound & ThirdBound>`:**
  Trình biên dịch luôn **xóa `T` về `FirstBound` (cận ĐẦU TIÊN nằm ngoài cùng bên trái)**!
  - Nếu `T extends Number & Comparable<T>`: trường/tham số trong bytecode có kiểu **`Number`**. Mỗi khi mã nguồn gọi `first.compareTo(second)`, trình biên dịch tự động chèn một lệnh ép kiểu tổng hợp **`((Comparable) first).compareTo(second)`** trong bytecode!
  - Đây cũng là lý do tối ưu hiệu năng/tương thích nhị phân: khi thêm interface thứ hai vào bound của thư viện công khai, việc giữ `FirstBound` cũ không đổi sẽ giúp chữ ký bytecode (erased method descriptor) của thư viện **không bị phá vỡ tương thích nhị phân**!

---

## 6. Ví dụ kinh điển: Hàm `findMax` trên mảng tổng quát

```java
public final class Algorithms {
    private Algorithms() {}

    // T phải có khả năng tự so sánh với kiểu cùng loại (hoặc lớp cha qua ? super T)
    public static <T extends Comparable<? super T>> T findMax(T[] array) {
        if (array == null || array.length == 0) {
            return null;
        }
        T max = array[0];
        for (int i = 1; i < array.length; i++) {
            if (array[i].compareTo(max) > 0) {
                max = array[i];
            }
        }
        return max;
    }

    public static void main(String[] args) {
        Integer[] nums = {10, 5, 20};
        System.out.println(findMax(nums)); // 20

        String[] names = {"Alice", "Zack", "Bob"};
        System.out.println(findMax(names)); // Zack
    }
}
```

---

## 7. Time & Space Complexity

- **Runtime Overhead:** Mọi kiểm tra ràng buộc hoàn tất tại thời điểm biên dịch (`O(1)` runtime overhead). Trường hợp dùng Multiple Bounds với interface đứng sau cận thứ nhất chỉ tốn thêm chi phí cực nhỏ từ lệnh ép kiểu `checkcast` cho interface tương ứng.
- **Thread Safety:** Ràng buộc kiểu là kiểm tra tĩnh lúc compile, không cung cấp đồng bộ hóa đa luồng.

---

## 8. Interview Questions

**1. [Design] Tại sao Java chỉ hỗ trợ `<T extends X>` (Upper Bound) khi định nghĩa Type Parameter mà không có `<T super X>` (Lower Bound)?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy thiết kế ngôn ngữ giữa Bounded Type Parameter và Wildcards.
- **Giải thích / Trả lời:** Từ khóa `super` chỉ dùng được với Wildcards (`<? super X>`). Ở cấp độ khai báo tham số kiểu `<T>`, nếu cho phép `<T super Integer>`, tập các kiểu cha hợp lệ bao gồm `Integer`, `Number`, `Object` — trình biên dịch chỉ biết giới hạn trên chung duy nhất là `Object`, nên bên trong class/method bạn cũng chẳng gọi được phương thức hữu ích nào ngoài các hàm của `Object`. Do đó `<T super X>` tại nơi định nghĩa không mang lại giá trị gọi API nào (người ta dùng `? super T` ở phía caller/wildcard để làm Consumer).
- **Sai lầm hay gặp (Điểm trừ):** Trả lời đơn thuần "vì cú pháp Java quy định thế" mà không phân tích lý do không gọi được phương thức lớp cha nào ngoài `Object`.
- **Điểm cộng (Bonus / How to impress):** Nhấn mạnh rằng việc thiếu `<T super X>` đôi khi gây bất tiện nhỏ trong lập trình functional nâng cao (nhưng vẫn xử lý được bằng wildcard `? super T` ở tham số).

**2. [Gotcha] Khai báo `<T extends ClassA & ClassB>` hay `<T extends Comparable<T> & Number>` đều bị lỗi biên dịch. Vì sao?**
- **Mục đích của câu hỏi:** Kiểm tra 2 luật sắt của Multiple Bounds.
- **Giải thích / Trả lời:** Thứ nhất, Java không cho phép đa kế thừa lớp, nên không thể tồn tại kiểu `T` vừa kế thừa `ClassA` vừa kế thừa `ClassB` -> tối đa chỉ có 1 class trong cụm `&`, còn lại phải là interfaces. Thứ hai, nếu có class, **class bắt buộc phải đứng ở vị trí đầu tiên** ngay sau `extends` (vì thế `<T extends Comparable<T> & Number>` sai vì đặt interface trước class `Number`).
- **Sai lầm hay gặp (Điểm trừ):** Nhầm rằng mọi thành phần trong Multiple Bounds đều có thể xếp theo thứ tự tùy ý.
- **Điểm cộng (Bonus / How to impress):** Giải thích quy luật đặt class đầu tiên liên kết trực tiếp với Type Erasure (erased type là cận đầu tiên, khớp hoàn toàn với đẳng cấp kế thừa class đơn trong JVM).

**3. [Internal] Với khai báo `public static <T extends Number & Runnable> void runIfPositive(T target)`, Type Erasure sẽ biến `T` thành kiểu gì trong bytecode và điều gì xảy ra khi gọi `target.run()`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về cơ chế Type Erasure trên Intersection Types.
- **Giải thích / Trả lời:** Type Erasure luôn lấy **cận đầu tiên bên trái**, do đó trong chữ ký bytecode phương thức trở thành `runIfPositive(Ljava/lang/Number;)V`. Khi bên trong thân hàm gọi `target.doubleValue()`, JVM gọi thẳng trên `Number` mà không cần cast; nhưng khi gọi `target.run()`, trình biên dịch tự động chèn lệnh **`checkcast java/lang/Runnable`** (ép kiểu ngầm `((Runnable) target).run()`) trước khi `invokeinterface`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ JVM hỗ trợ kiểu giao (Intersection Type) trực tiếp trong descriptor của bytecode.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra ứng dụng thực tế về **Binary Compatibility**: khi nâng cấp thư viện Java, nếu muốn thêm một interface ràng buộc mới như `& AutoCloseable` hoặc `& Serializable` vào tham số `<T extends MyBase>` đã publish mà không làm hỏng mã bytecode đã biên dịch của client cũ, hãy đặt interface mới **vào phía sau** bound đầu tiên (hoặc đặt `Object` lên đầu như trong `Collections.max` cho legacy binary compatibility!).

**4. [Basic] `<T extends Object>` khác gì so với `<T>`?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức nền tảng và đọc hiểu mã nguồn JDK.
- **Giải thích / Trả lời:** Về ngữ nghĩa hệ thống kiểu và Type Erasure, cả hai đều xóa về `java.lang.Object`. Tuy nhiên một số hàm cổ trong `java.util.Collections` (như `public static <T extends Object & Comparable<? super T>> T max(Collection<? extends T> coll)`) cố tình đặt `Object` lên đầu cụm Multiple Bounds để giữ chữ ký erasure của hàm trong bytecode vẫn là `Object` (tương thích ngược với Java 1.4), trong khi vẫn ép ràng buộc `Comparable` lúc compile!
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `<T extends Object & Comparable<...>>` trong mã nguồn `Collections.max()` của OpenJDK là code thừa do lập trình viên JDK quên xóa chữ `Object`.
- **Điểm cộng (Bonus / How to impress):** Trích dẫn chính xác ví dụ `Collections.min` / `Collections.max` trong OpenJDK — minh họa xuất sắc cho hiệu ứng "erase về bound đầu tiên" để giữ binary compatibility với Java 1.4.

**5. [Type Inference] Cho hàm `static <T extends Number> void printValue(T num)`. Nếu gọi `printValue(5)`, biến `T` được suy luận là kiểu gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự phối hợp giữa Autoboxing, Type Inference và Bounded Type Parameters.
- **Giải thích / Trả lời:** Hằng số nguyên thủy `5` được trình biên dịch autobox thành `Integer` (dùng `Integer.valueOf(5)` — lưu ý tránh viết `new Integer(5)` đã deprecated từ Java 9). Type Inference suy luận `T = Integer`, kiểm tra thấy `Integer extends Number` thỏa mãn ràng buộc nên biên dịch thành công.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `printValue(5)` lỗi vì `5` là kiểu nguyên thủy `int` chứ không phải `Number`.
- **Điểm cộng (Bonus / How to impress):** Giải thích thêm trường hợp truyền 2 đối số khác kiểu như `printBoth(5, 3.14)` (`<T extends Number> void printBoth(T a, T b)`): Type Inference tính Least Upper Bound của `Integer` và `Double` cho ra intersection type `Number & Comparable<?> & Constable & ConstantDesc` (từ Java 12+ với `Constable`/`ConstantDesc`), khớp đúng với `<T extends Number>`!

---

## 9. Exercises

- **Basic:** Tạo interface `Engine` và hai lớp `Car`, `Bike` cùng triển khai `Engine`. Tạo lớp `Garage<T extends Engine>` và thử khởi tạo `Garage<Car>`, `Garage<Bike>`, rồi thử `Garage<String>` để kiểm chứng lỗi biên dịch.
- **Implementation (`Multiple Bounds`):** Tạo hai interface `Identifiable { Long getId(); }` và `Auditable { String getCreatedBy(); }`, một class cha `BaseEntity`, và viết lớp `UserEntity extends BaseEntity implements Identifiable, Auditable`. Viết phương thức `public static <T extends BaseEntity & Identifiable & Auditable> void auditLog(T entity)` sử dụng được phương thức của cả class lẫn 2 interface.
- **Bytecode Exploration:** Biên dịch class có hàm `<T extends Number & Runnable> void runBox(T x)` rồi chạy `javap -c -p` để tận mắt nhìn thấy descriptor chỉ nhận `java/lang/Number` và lệnh `checkcast java/lang/Runnable` do compiler chèn vào.

---

## 10. References & Cross References

- **See Also:** [100-Recursive-Type-Bounds.md](100-Recursive-Type-Bounds.md), [97-Wildcards.md](97-Wildcards.md), [96-Type-Erasure.md](96-Type-Erasure.md).
- **Prerequisites:** [93-Generic-Classes.md](93-Generic-Classes.md).
- **Official Documentation:** [Bounded Type Parameters (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/bounded.html)
