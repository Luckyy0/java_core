```yaml
Difficulty: Medium
Prerequisites:
  - 93-Generic-Classes
  - 16-Methods
Estimated Reading Time: 35 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: High (Phổ biến trong Utility classes, Factory methods, Streams)
Java Version:
  - Java 5 (Generic Methods & Type Witness)
  - Java 8+ (Target Type Inference cải tiến)
```

# 94 - Phương thức tổng quát (Generic Methods) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Không phải lúc nào bạn cũng cần gắn tham số kiểu `<T>` lên toàn bộ Class. Nhiều khi chỉ một phương thức đơn lẻ — đặc biệt là các phương thức tiện ích `static` (utility methods) hoặc factory methods — cần xử lý tổng quát trên nhiều kiểu dữ liệu khác nhau.

**Phương thức tổng quát (Generic Methods)** cho phép khai báo tham số kiểu riêng ở cấp độ phương thức, độc lập hoàn toàn với tham số kiểu của Class chứa nó. Kết thúc bài này, bạn sẽ nắm vững cú pháp đặt `<T>` trước kiểu trả về, cơ chế **Type Inference** (cùng cải tiến **Target Typing** từ Java 8), cú pháp **Type Witness**, và bẫy **Type Shadowing**.

---

## 2. Cấu trúc khai báo Generic Method

```java
public class ArrayPrinter {
    // Tham số kiểu <T> bắt buộc đứng TRƯỚC kiểu trả về (void)
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.println(element);
        }
    }
}
```

- **Vị trí `<T>`:** Đặt ngay sau access modifiers (`public`, `static`, ...) và **trước kiểu trả về** (`void`, `T`, `List<T>`, ...). Điều này giúp trình biên dịch nhận diện `T` là một Type Parameter chứ không phải tên một class cụ thể.
- **Phạm vi (Scope):** Tham số kiểu `<T>` chỉ có hiệu lực trong phạm vi phần khai báo và thân của chính phương thức đó.

---

## 3. Type Inference & Target Typing (Java 5 -> Java 8+)

Khi gọi Generic Method, bạn thường **không** cần truyền tường minh kiểu dữ liệu trong ngoặc nhọn `<...>`. Trình biên dịch tự động suy luận thông qua **Type Inference**:

### 3.1. Suy luận từ đối số truyền vào
```java
String[] names = {"Alice", "Bob"};
ArrayPrinter.printArray(names); // Compiler suy luận T = String

Integer[] numbers = {1, 2, 3};
ArrayPrinter.printArray(numbers); // Compiler suy luận T = Integer
```

### 3.2. Target Typing (Từ Java 8+)
Trước Java 8, những lệnh gọi không có đối số (như `Collections.emptyList()`) truyền vào tham số hàm khác thường bị lỗi suy luận kiểu thành `Object`, buộc phải viết Type Witness `Collections.<String>emptyList()`. Từ **Java 8 (Generalized Target-Type Inference)**, trình biên dịch phân tích được cả kiểu mong đợi ở đích nhận (target context):
```java
void processNames(List<String> names) { /* ... */ }

// Java 8+: suy luận T = String từ tham số của processNames!
processNames(Collections.emptyList());
```

### 3.3. Type Witness (Chỉ định kiểu tường minh)
Khi gặp chuỗi lời gọi phức tạp (hoặc Java chưa suy luận được kiểu mong muốn khi dùng `var` hay `Builder.build()`), bạn có thể chỉ định tường minh `<T>` ngay trước tên hàm:
```java
// Cú pháp Type Witness: bắt buộc phải đặt sau dấu chấm (this. hoặc ClassName.)
List<String> empty = Collections.<String>emptyList();
var explicitList = Collections.<Integer>emptyList(); // Tránh bị suy luận thành List<Object>
```

---

## 4. Phương thức `static` và khả năng dùng chung với Generic Class

Như đã học ở Bài 93, phương thức `static` không thể sử dụng tham số kiểu `<T>` của Class. Vì vậy, mọi static factory hay utility method (như `List.of`, `Arrays.asList`, `Collections.sort`) đều phải tự khai báo tham số kiểu riêng ngay trước kiểu trả về:

```java
public final class ArrayUtil {
    private ArrayUtil() {}

    public static <T> void swap(T[] array, int i, int j) {
        T temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
}
```

Ngoài ra, một lớp Generic `Box<T>` vẫn có thể chứa phương thức instance khai báo thêm tham số kiểu riêng (nên dùng tên khác như `<E>` hoặc `<R>`, tránh đặt trùng `<T>`):
```java
public class Box<T> {
    private T item;
    public void set(T item) { this.item = item; }

    public <R> Box<R> map(Function<? super T, ? extends R> mapper) {
        Box<R> next = new Box<>();
        if (this.item != null) {
            next.set(mapper.apply(this.item));
        }
        return next;
    }
}
```

---

## 5. Time, Space & Bytecode Analysis

- **Time & Space Overhead:** Quá trình Type Inference diễn ra hoàn toàn ở thời điểm biên dịch. Tại runtime, phương thức không phát sinh thêm chi phí bộ nhớ hay vòng lặp kiểm tra phụ.
- **Giảm kích thước Bytecode so với Overloading:** Thay vì phải viết nhiều bản overload `print(Integer[])`, `print(String[])`, `print(Double[])`, một Generic Method chỉ tạo ra **duy nhất 1 phương thức** trong `.class` (`printArray(Object[])` sau Type Erasure), giúp tiết kiệm bộ nhớ Metaspace.
- **Ví dụ Type Erasure ở nơi gọi:**
  ```java
  public static <T> T getFirst(T[] array) { return array[0]; }
  // Sau khi biên dịch:
  // public static Object getFirst(Object[] array) { return array[0]; }
  // Tại nơi gọi: String first = (String) getFirst(stringArray);
  ```

---

## 6. Thread Safety

Một Generic Method `static` thuần túy (stateless — chỉ thao tác trên tham số đầu vào và biến cục bộ, không sửa shared mutable state) là thread-safe tự nhiên. Tuy nhiên, nếu tham số truyền vào là mảng hoặc collection đang được luồng khác thay đổi đồng thời (ví dụ hai luồng cùng gọi `swap(sharedArray, ...)`), người gọi vẫn phải tự đảm bảo đồng bộ hóa.

---

## 7. Interview Questions

**1. [Syntax] Tại sao tham số kiểu `<T>` trong Generic Method bắt buộc phải đặt trước kiểu trả về?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về cú pháp phân tích từ trái sang phải của trình biên dịch Java.
- **Giải thích / Trả lời:** Phần `<T>` đứng trước kiểu trả về đóng vai trò **khai báo** tham số kiểu mới cho phương thức. Nếu đặt sau kiểu trả về (ví dụ `public T <T> get()`), khi đọc tới chữ `T` đầu tiên, trình biên dịch sẽ báo lỗi không tìm thấy lớp `T`. Việc khai báo `<T>` ở đầu chữ ký hàm cho phép dùng `T` làm cả kiểu trả về lẫn kiểu tham số phía sau.
- **Sai lầm hay gặp (Điểm trừ):** Viết `public static T swap(T[] arr)` (thiếu phần khai báo `<T>` trước `T`) rồi không hiểu vì sao báo lỗi "cannot find symbol class T".
- **Điểm cộng (Bonus / How to impress):** Chỉ ra cách gọi Type Witness `ClassName.<Type>method(...)` bắt buộc phải có tiền tố `this.` hoặc `ClassName.` (hoặc `obj.`) đứng trước `<Type>`, không được viết trần `<Type>method(...)` vì dễ nhầm lẫn với toán tử so sánh nhỏ hơn `<` trong ngữ pháp parser của Java.

**2. [Gotcha] Chuyện gì xảy ra nếu `class Utils<T>` có phương thức `public <T> void process(T arg)`?**
- **Mục đích của câu hỏi:** Nhận diện bẫy **Type Shadowing** (che khuất tham số kiểu).
- **Giải thích / Trả lời:** Code vẫn biên dịch thành công nhưng là một anti-pattern nguy hiểm. Tham số `<T>` khai báo trên phương thức `process` hoàn toàn **che khuất (shadow)** và độc lập với `<T>` của lớp `Utils`. Do đó một biến `Utils<String>` vẫn có thể gọi `utils.process(123)` với `T` của hàm là `Integer`, gây hiểu nhầm nghiêm trọng cho người đọc code. Luôn đặt tên khác như `<U>` hoặc `<E>`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng `<T>` trong `public <T> void process(T arg)` chỉ là cú pháp nhắc lại `<T>` của class `Utils<T>`.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra công cụ kiểm tra tĩnh (IDE IntelliJ / SonarQube rule `S4977`) sẽ cảnh báo trực tiếp lỗi `"Rename type parameter T to avoid shadowing the type parameter of enclosing class"`.

**3. [Deep] Trình biên dịch suy luận `T` là kiểu gì khi gọi `pick("Hello", 99)` với chữ ký `public static <T> T pick(T a, T b)`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về suy luận kiểu cha chung gần nhất (Least Upper Bound / LUB).
- **Giải thích / Trả lời:** Do `"Hello"` là `String` và `99` được autobox thành `Integer`, trình biên dịch tìm các kiểu cha chung của `String` và `Integer` (chúng đều implements `Serializable` và `Comparable`, và cùng kế thừa `Object`). Kết quả kiểu suy luận `T` là một **intersection type** `Serializable & Comparable<?>` (hoặc `Object` nếu gán cho biến `Object`), làm mất tính chặt chẽ ban đầu nếu bạn kỳ vọng chúng phải cùng một kiểu cụ thể.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `pick("Hello", 99)` chắc chắn gây lỗi biên dịch, hoặc nghĩ kiểu trả về luôn đơn giản là `Object`.
- **Điểm cộng (Bonus / How to impress):** Giải thích khái niệm **Least Upper Bound (LUB)** trong JLS §4.10.4 và cách lợi dụng `var res = pick("Hello", 99);` để quan sát kiểu intersection hoặc dùng Type Witness `ArrayUtil.<String>pick(...)` để ép kiểm tra chặt cùng kiểu lúc gọi!

**4. [API Design] Khi nào nên viết Generic Method thay vì biến cả Class thành Generic Class (Effective Java Item 30)?**
- **Mục đích của câu hỏi:** Đánh giá tư duy thiết kế API sạch và tiện dụng cho người dùng.
- **Giải thích / Trả lời:** Nếu lớp không duy trì trường dữ liệu trạng thái nào phụ thuộc kiểu `T` (như các lớp tiện ích, helper, mapper thuần hàm), hãy giữ lớp là non-generic và gắn `<T>` trực tiếp lên từng static/instance method. Nhờ Type Inference, người dùng gọi trực tiếp `Utils.swap(arr, 0, 1)` gọn gàng hơn nhiều so với `new Utils<String>().swap(...)`.
- **Sai lầm hay gặp (Điểm trừ):** Đưa `<T>` lên cấp độ class `class CollectionUtils<T>` dù mọi hàm đều có thể viết là `static <T>`.
- **Điểm cộng (Bonus / How to impress):** Lấy dẫn chứng `java.util.Collections` và `java.util.Objects` trong JDK — toàn bộ lớp là non-generic final class nhưng chứa hàng loạt static generic methods tối ưu với Type Inference.

**5. [Java 8+] Target Typing của Java 8 thay đổi trải nghiệm dùng Generic Methods như thế nào và khi nào vẫn cần Type Witness?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm xử lý lỗi inference trong code thực tế với `Stream`, `Optional`, `var`.
- **Giải thích / Trả lời:** Java 8 cho phép trình biên dịch sử dụng kiểu mong đợi ở nơi nhận (target type — như kiểu biến gán bên trái hoặc tham số hàm bao ngoài) để suy luận `<T>`, giúp viết gọn `process(Collections.emptyList())` hay `Stream.empty()`. Tuy nhiên, khi kết hợp **`var`** (`var list = Collections.emptyList();` -> suy luận `List<Object>`) hoặc chuỗi builder phức tạp (`Optional.empty().map(...)` hoặc chaining nhiều bước), target type không đủ thông tin nên vẫn cần dùng Type Witness `Collections.<String>emptyList()` hoặc `Optional.<String>empty()`.
- **Sai lầm hay gặp (Điểm trừ):** Gặp lỗi inference với `var` hoặc `Builder.builder().build()` nhưng chỉ biết ép kiểu kết quả `(List<String>)` gây cảnh báo unchecked thay vì dùng Type Witness an toàn kiểu.
- **Điểm cộng (Bonus / How to impress):** Đưa ví dụ thực tế quen thuộc của Lombok/Guava: `ImmutableList.<String>builder().add("a").build()` hoặc `Stream.<String>builder()`.

---

## 8. Exercises

- **Basic:** Tạo lớp `CollectionTools` chứa một phương thức `public static <T> List<T> toList(T first, T second)` và kiểm thử với cả `Integer` lẫn `String`.
- **Implementation:** Viết phương thức `public static <T> void reverseList(List<T> list)` để đảo ngược thứ tự phần tử tại chỗ (in-place) bằng cách hoán đổi đối xứng từ hai đầu vào giữa.
- **Type Inference & Witness Lab:** Thử gán `var empty = Collections.emptyList();` và gọi `empty.add(...)` (lưu ý tính immutable lẫn kiểu suy luận `List<Object>`), sau đó sửa bằng Type Witness `var emptyStrings = Collections.<String>emptyList();` để kiểm chứng compiler chặn thêm số nguyên.

---

## 9. References & Cross References

- **See Also:** [95-Generic-Interfaces.md](95-Generic-Interfaces.md), [96-Type-Erasure.md](96-Type-Erasure.md), [104-Generic-Best-Practices.md](104-Generic-Best-Practices.md).
- **Prerequisites:** [93-Generic-Classes.md](93-Generic-Classes.md), [16-Methods.md](../02-Java-Language/16-Methods.md).
- **Official Documentation:** [Generic Methods (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/methods.html)
