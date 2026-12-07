```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 96-Type-Erasure
Estimated Reading Time: 40 min
Estimated Practice Time: 25 min
Interview Frequency: Medium
Production Importance: High (Xử lý warning unchecked, varargs an toàn và bẫy Generics với Exceptions)
Java Version:
  - Java 5 (Generics & Varargs)
  - Java 7 (`@SafeVarargs` cho static/final/constructor)
  - Java 9+ (`@SafeVarargs` mở rộng cho phương thức `private` instance)
```

# 102 - Ô nhiễm Heap (Heap Pollution) & Generics với Exceptions

## 1. Learning Objective (Mục tiêu học tập)

Mặc dù Generics mang lại sự an toàn kiểu tĩnh lúc biên dịch, sự thỏa hiệp **Type Erasure** kết hợp tính tương thích ngược (**Raw Types**) và cấu trúc **Varargs (`T...`)** vẫn để lại một lỗ hổng gọi là **Heap Pollution (Ô nhiễm Heap)**: một biến mang kiểu tham số hóa (như `List<String>`) lại thực sự trỏ tới một tập hợp chứa đối tượng không hợp lệ (như `Integer`), khiến lỗi không phát sinh lúc ghi mà phát nổ muộn với `ClassCastException` lúc đọc.

Kết thúc bài học này, bạn sẽ hiểu rõ nguyên nhân gây Heap Pollution, cách dùng đúng **`@SafeVarargs` (Java 7 & mở rộng cho `private` methods ở Java 9+)**, các biện pháp phòng tránh (`Collections.checkedList`), và quy tắc quan trọng về **Generics kết hợp Ngoại lệ (`Exceptions`)** (tại sao không được kế thừa `Throwable` bằng tham số kiểu nhưng lại dùng được `throws T` trong kỹ thuật *Sneaky Throws*).

---

## 2. Định nghĩa và cơ chế phát sinh Heap Pollution

Theo Đặc tả Ngôn ngữ Java (JLS §4.12.2), **Heap Pollution** xảy ra khi một biến thuộc kiểu tham số hóa (Parameterized Type) tham chiếu tới một đối tượng không thuộc kiểu tham số hóa đó.

### Nguyên nhân 1: Sử dụng Raw Types
```java
List<String> stringList = new ArrayList<>();

// Trộn Raw Type -> Compiler chỉ cảnh báo "unchecked assignment", vẫn cho biên dịch
List rawList = stringList;

// Ghi phần tử Integer vào danh sách vốn dành cho String -> Compiler cảnh báo "unchecked call"
rawList.add(99); // KHÔNG lỗi ở bước ghi vì runtime List chỉ giữ Object!

// Lỗi phát nổ muộn tại bước đọc do lệnh checkcast (String) mà compiler chèn sẵn:
String s = stringList.get(0); // Runtime Crash: ClassCastException!
```

### Nguyên nhân 2: Kết hợp Varargs (`...`) với Generics (Non-Reifiable Varargs)
Cú pháp Varargs (`List<String>... lists`) bên dưới thực chất tạo ra một **mảng** `List<String>[]` (mà mảng Generics thuộc loại non-reifiable!). Do Type Erasure và tính Covariant của mảng, trình biên dịch tạo ra mảng và phát cảnh báo: *"Possible heap pollution from parameterized vararg type"*:

```java
public static void badVarargs(List<String>... stringLists) {
    Object[] array = stringLists;        // Hợp lệ vì mảng mang tính Covariant
    array[0] = List.of(42);              // Ghi List<Integer> vào mảng Object[] -> KHÔNG báo ArrayStoreException vì erasure!
    String s = stringLists[0].get(0);    // ClassCastException khi đọc ra!
}
```
*(Tại sao `array[0] = List.of(42)` không ném `ArrayStoreException`? Vì lúc runtime mảng `stringLists` có kiểu `List[]`, không phân biệt `List<String>` và `List<Integer>`!)*

---

## 3. Cách phòng tránh & Annotation `@SafeVarargs` (Java 7 -> Java 9+)

### 3.1. Không dùng Raw Types & dùng `Collections.checkedList` khi giao tiếp code cũ
- Luôn dùng wildcard `List<?>` thay vì `List` trần khi không biết kiểu cụ thể (vì `List<?>` khóa thao tác `add()`).
- Khi phải truyền `List<String>` vào thư viện legacy nhận raw `List`, hãy bọc bằng `Collections.checkedList(list, String.class)` để phát hiện dữ liệu sai kiểu ngay tại thời điểm ghi (`add()`) thay vì đợi tới lúc đọc.

### 3.2. Sử dụng `@SafeVarargs` đúng nguyên tắc
Nếu phương thức nhận varargs generic (như `List.of`, `Arrays.asList`) **chỉ đọc phần tử trong mảng varargs**, không ghi đè vào mảng đó và không để tham chiếu mảng thoát ra ngoài (không truyền/trả mảng `a` cho hàm khác như `Object[]`), bạn có thể gắn `@SafeVarargs` để xác nhận an toàn và tắt cảnh báo `unchecked` ở cả hàm lẫn các nơi gọi hàm:

```java
@SafeVarargs
public static <T> List<T> safeListOf(T... elements) {
    // Chỉ duyệt đọc các phần tử để thêm vào List mới, không mutate mảng elements và không leak tham chiếu mảng ra ngoài
    return List.of(elements);
}
```

**Giới hạn vị trí đặt `@SafeVarargs` (vì không cho phép lớp con override sai quy tắc an toàn):**
- Constructor
- Phương thức `static`
- Phương thức `final` instance
- **`[Java 9+]` Phương thức `private` instance** (bổ sung ở Java 9 vì `private` cũng không thể bị override!).

---

## 4. Generics và Ngoại lệ (`Exceptions`)

Một chủ đề quan trọng liên quan trực tiếp đến Type Erasure là tương tác giữa Generics và `Throwable`:

1. **Cấm tạo lớp ngoại lệ mang tham số kiểu:**
   ```java
   // Lỗi Compile: a generic class may not extend java.lang.Throwable
   // public class GenericException<T> extends Exception {}
   ```
   *Lý do:* Khi chạy khối `try { ... } catch (GenericException<String> e) { ... } catch (GenericException<Integer> e) { ... }`, ở runtime thông tin `<String>` và `<Integer>` bị xóa hết; JVM không thể phân biệt hai khối `catch` này!

2. **Cho phép tham số kiểu trong mệnh đề `throws T` (Kỹ thuật *Sneaky Throws*):**
   Mặc dù không thể *catch* kiểu `T`, từ Java 5 trở đi bạn **hoàn toàn được phép** dùng `<T extends Throwable>` trong mệnh đề `throws`:
   ```java
   public interface ThrowingSupplier<R, E extends Throwable> {
       R get() throws E;
   }

   // Kỹ thuật Sneaky Throws: ném Checked Exception mà không cần khai báo throws ở caller
   @SuppressWarnings("unchecked")
   public static <E extends Throwable> RuntimeException sneakyThrow(Throwable e) throws E {
       throw (E) e; // Tại bytecode, E bị xóa thành Throwable -> hợp lệ ở JVM!
   }
   ```
   *(Lưu ý: Trong code nghiệp vụ thông thường không nên lạm dụng `sneakyThrow` vì phá vỡ kiểm tra checked exception; nhưng mẫu `<R, E extends Throwable> R execute(...) throws E` lại cực kỳ hữu ích khi viết các wrapper/retry helper giữ nguyên checked exception gốc của caller).*

---

## 5. Time, Space & Thread Safety

- **Runtime Overhead:** Kiểm tra Raw Type / Varargs diễn ra ở bước biên dịch (`O(1)` lúc chạy). Dùng `Collections.checkedList` tốn thêm `O(1)` kiểm tra `type.isInstance(obj)` ở mỗi lần ghi.
- **Thread Safety:** Heap Pollution là lỗi an toàn kiểu (Type Safety), không liên quan đến đồng bộ hóa đa luồng.

---

## 6. Interview Questions

**1. [Architecture] Heap Pollution là gì và nguyên nhân gốc rễ nào dẫn đến tình trạng này trong Java?**
- **Mục đích của câu hỏi:** Hiểu bản chất lỗ hổng khi kết hợp Type Erasure và Raw Types/Varargs.
- **Giải thích / Trả lời:** Heap Pollution là tình trạng một biến có kiểu tham số hóa (như `List<String>`) lại trỏ tới tập hợp chứa dữ liệu sai kiểu thực tế (như `Integer`). Nguyên nhân gốc là do Java vừa áp dụng Type Erasure lúc runtime vừa cho phép giữ Raw Types để tương thích ngược, hoặc dùng mảng ngầm của Varargs generic (`T...`), dẫn tới việc ghi dữ liệu sai kiểu không bị ngăn ở runtime mà chỉ nổ `ClassCastException` khi đọc ra.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ Heap Pollution là lỗi rò rỉ bộ nhớ (Memory Leak) làm tràn Heap `OutOfMemoryError`! *(Heap Pollution không gây tràn bộ nhớ mà là "ô nhiễm kiểu" trên vùng nhớ Heap).*
- **Điểm cộng (Bonus / How to impress):** Nhắc tới `Collections.checkedList(list, clazz)` để biến lỗi nổ trễ thành fail-fast ngay lúc `add()`.

**2. [Deep] Tại sao mảng `String[]` (reified) lại không bị trộn `Integer` vào, trong khi `List<String>... varargs` lại có thể bị đầu độc bởi `Object[]`?**
- **Mục đích của câu hỏi:** Phân biệt mảng đơn thuần vs mảng tham số hóa (Non-Reifiable Varargs).
- **Giải thích / Trả lời:** Mảng thông thường `String[]` mang tính **Reified** (biết chính xác kiểu phần tử là `String` ở runtime) và **Covariant** (`String[]` gán được cho `Object[]`), nên khi ghi `Integer` vào `Object[]` đang trỏ tới `String[]`, JVM ném ngay `ArrayStoreException`. Ngược lại, `List<String>...` tạo ra mảng `List[]` sau Type Erasure (mất `<String>`): nếu gán cho `Object[]` rồi ghi `List<Integer>` vào, runtime kiểm tra `List<Integer> instanceof List` vẫn đúng hoàn toàn nên `ArrayStoreException` **không kích hoạt** — gây ra Heap Pollution ngầm!
- **Sai lầm hay gặp (Điểm trừ):** Gọi nhầm mảng là "Bất biến (Invariant)" hoặc nghĩ rằng `ArrayStoreException` luôn bắt được mọi trường hợp gán sai vào mảng `Object[]`.
- **Điểm cộng (Bonus / How to impress):** Giải thích rõ cặp khái niệm **Non-Reifiable Type**: một kiểu gọi là *non-reifiable* nếu biểu diễn runtime của nó chứa ít thông tin hơn biểu diễn compile-time (như `List<String>`, `T`), và varargs tạo mảng của non-reifiable type là nguồn cảnh báo phổ biến nhất.

**3. [Java 7–9+] `@SafeVarargs` hoạt động như thế nào và chỉ được gắn lên những loại phương thức nào?**
- **Mục đích của câu hỏi:** Nắm rõ quy tắc và sự thay đổi qua các bản JDK của `@SafeVarargs`.
- **Giải thích / Trả lời:** `@SafeVarargs` là cam kết của tác giả phương thức rằng thân hàm không ghi đè dữ liệu sai kiểu vào mảng varargs và không để lộ tham chiếu mảng ra bên ngoài, qua đó tắt cảnh báo `unchecked` ở cả nơi khai báo lẫn mọi nơi gọi hàm. Nó chỉ được gắn lên Constructor, `static` method, `final` instance method, và từ **Java 9+ là `private` instance method** — vì tất cả các dạng này đều **không thể bị override** bởi lớp con (nếu cho gắn lên hàm `public` không `final`, lớp con có thể override và phá vỡ cam kết an toàn!).
- **Sai lầm hay gặp (Điểm trừ):** Dùng `@SuppressWarnings("unchecked")` thay cho `@SafeVarargs` trên hàm thư viện public (làm bên *gọi hàm* vẫn bị warning!), hoặc không biết Java 9 đã mở rộng cho `private` method.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng người dùng `Arrays.asList(...)` hoặc `Object[] obj = args` vẫn phải tự kiểm tra xem tham chiếu `T[]` có vô tình bị lộ ra ngoài qua return hay callback không!

**4. [Language Design] Tại sao Java cấm khai báo `class MyError<T> extends Exception {}`, nhưng lại cho phép `public <T extends Throwable> void handle() throws T`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về Type Erasure trong cơ chế ngoại lệ (`try-catch` vs `throws`).
- **Giải thích / Trả lời:** Khối `try-catch` kiểm tra kiểu ngoại lệ **tại thời điểm chạy (runtime)** dựa vào bảng exception handler của JVM. Nếu cho phép `class MyError<T> extends Exception`, hai nhánh `catch (MyError<String> e)` và `catch (MyError<Integer> e)` sau Type Erasure sẽ giống hệt nhau là `catch (MyError e)`, khiến JVM không thể phân biệt. Ngược lại, `throws T` chỉ dùng cho **kiểm tra tĩnh lúc biên dịch** xem phương thức có ném checked exception hay không; lúc runtime bytecode thậm chí không ràng buộc chặt theo danh sách `throws`, nên `<T extends Throwable> ... throws T` hoàn toàn hợp lệ.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định Generics không bao giờ được dùng cùng với `Throwable` hay `Exception` ở bất kỳ vị trí nào.
- **Điểm cộng (Bonus / How to impress):** Nêu ứng dụng thực tế sạch sẽ của `<E extends Throwable>` trong việc thiết kế `ThrowingFunction<T, R, E extends Throwable>` cho helper retry/transaction mà không nuốt checked exception.

**5. [Gotcha] Đoạn code `List<?> list = new ArrayList<String>(); list.add(null);` có gây Heap Pollution không? Còn `javac -Xlint:unchecked` dùng để làm gì?**
- **Mục đích của câu hỏi:** Hiểu về kiểm tra cảnh báo compiler và giới hạn của `null`.
- **Giải thích / Trả lời:** Không gây Heap Pollution vì `List<?>` khóa toàn bộ thao tác `add` mọi giá trị khác ngoài `null`, mà `null` là giá trị hợp lệ cho mọi kiểu tham chiếu nên không bao giờ làm sai lệch kiểu phần tử khi đọc ra. Cờ **`javac -Xlint:unchecked`** bật cảnh báo chi tiết cho tất cả các vị trí tương tác mất an toàn giữa Raw Types, ép kiểu `(T)`, và non-reifiable varargs (vì mặc định `javac` chỉ in một dòng tóm tắt `uses unchecked or unsafe operations`).
- **Sai lầm hay gặp (Điểm trừ):** Bỏ qua cảnh báo `Recompile with -Xlint:unchecked for details` khi build dự án.
- **Điểm cộng (Bonus / How to impress):** Đề xuất kết hợp `-Xlint:unchecked -Werror` trong pipeline CI của dự án mới để chặn tuyệt đối mã nguồn có cảnh báo unsafe generic lọt vào main branch.

---

## 7. Exercises

- **Basic (`Heap Pollution` & `checkedList`):** Viết code gán `List<Double>` qua raw `List` rồi thêm một `"Hack"` vào, quan sát `ClassCastException` khi đọc bằng `for (Double d : doubles)`. Sau đó sửa bằng `Collections.checkedList(new ArrayList<Double>(), Double.class)` để thấy lỗi nổ ngay lập tức tại dòng `raw.add("Hack")`.
- **Implementation (`@SafeVarargs`):** Viết một hàm `private` instance sử dụng `@SafeVarargs` (Java 9+) nhận `List<T>... lists` để hợp nhất nhiều danh sách thành một `List<T>` mới.
- **Research (`Generics + Exception`):** Viết một functional interface `ThrowingSupplier<R, E extends Throwable> { R get() throws E; }` và hàm `static <R, E extends Throwable> R retry(int times, ThrowingSupplier<R, E> task) throws E`, thử truyền vào cả lambda ném `IOException` (checked) lẫn lambda ném `RuntimeException`.

---

## 8. References & Cross References

- **See Also:** [92-Generics.md](92-Generics.md), [96-Type-Erasure.md](96-Type-Erasure.md), [17-Arrays.md](../02-Java-Language/17-Arrays.md), [48-Exceptions.md](../04-Exceptions/48-Exceptions.md).
- **Prerequisites:** [96-Type-Erasure.md](96-Type-Erasure.md).
- **Official Documentation:** [Non-Reifiable Types (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/nonReifiableVarargsType.html)
