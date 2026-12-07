```yaml
Difficulty: Basic
Prerequisites:
  - 31-OOP-Concepts
  - 36-Polymorphism
  - 54-Collections-Overview
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Nền tảng bắt buộc về Type Safety và Invariance)
Production Importance: Extreme (Sử dụng trong hầu hết mọi API và Collection của Java hiện đại)
Java Version:
  - Java 5 (Ra mắt Generics)
  - Java 7 (Diamond Operator `<>`)
  - Java 8–10 (Target Type Inference, Type-Use Annotations, `var` + Diamond)
  - Java 16–21 (Generic Records, Sealed Interfaces, Generic Record Patterns)
  - Tương lai (Project Valhalla: Value Classes & Null-Restricted Types)
```

# 92 - Tổng quan về Generics trong Java (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Trước năm 2004 (Java 1.4 trở về trước), lập trình viên Java phải làm việc với các `Collection` chỉ lưu trữ `Object`. Mỗi khi lấy phần tử ra, bạn buộc phải tự tay ép kiểu (explicit cast) và đối mặt nguy cơ sập ứng dụng lúc chạy với `ClassCastException` nếu có ai đó vô tình đưa nhầm kiểu dữ liệu vào tập hợp.

Sự ra đời của **Generics (Kiểu dữ liệu tham số hóa)** trong Java 5 đã giải quyết triệt để vấn đề này bằng kiểm tra kiểu tĩnh tại thời điểm biên dịch (compile-time type safety). Kết thúc bài học này, bạn sẽ nắm vững động lực thiết kế của Generics, quy ước đặt tên chuẩn (`<T>`, `<E>`, `<K>`, `<V>`), lý do không hỗ trợ kiểu nguyên thủy (và bài toán bố cục bộ nhớ thực tế của HotSpot 64-bit), cũng như lộ trình tiến hóa của Generics từ Java 5 đến Java 21–25 LTS và Project Valhalla.

---

## 2. Cấu trúc khai báo & Mục đích của Generics

**Cú pháp cơ bản với toán tử kim cương (Diamond Operator `<>` từ Java 7):**
```java
// Từ Java 7, trình biên dịch tự suy luận kiểu ở vế phải dựa vào khai báo bên trái
List<String> names = new ArrayList<>();
```

Generics được tạo ra cho 3 mục tiêu chính:
1. **An toàn kiểu lúc biên dịch (Compile-time Type Safety):** Phát hiện sai kiểu dữ liệu ngay khi gõ code hoặc compile, thay vì để xảy ra `ClassCastException` trên production.
2. **Loại bỏ ép kiểu thủ công (Elimination of Casts):** Không còn phải viết `(String) list.get(0)` lặp đi lặp lại.
3. **Tái sử dụng thuật toán tổng quát (Generic Algorithms):** Viết một thuật toán duy nhất (như `Collections.sort()`, `List<T>`, `Optional<T>`) áp dụng an toàn cho nhiều kiểu dữ liệu khác nhau.

---

## 3. Core Concept: So sánh trước và sau khi có Generics

**Thời kỳ Pre-Generics (Java 1.4):**
```java
List oldList = new ArrayList(); // Raw type: thực chất chứa Object[]
oldList.add("Hello");
oldList.add(99); // Biên dịch hợp lệ dù vô tình trộn kiểu

String s1 = (String) oldList.get(0); // Hợp lệ
String s2 = (String) oldList.get(1); // Runtime Crash: ClassCastException (Integer -> String)
```

**Với Generics (Java 5+):**
```java
List<String> modernList = new ArrayList<>();
modernList.add("Hello");
// modernList.add(99); // Lỗi Compile ngay lập tức! Không thể biên dịch

String s = modernList.get(0); // An toàn tuyệt đối, không cần ép kiểu thủ công
```

---

## 4. Quy ước đặt tên tham số kiểu (Type Parameter Naming Conventions)

Đây không phải từ khóa bắt buộc của trình biên dịch, nhưng là quy ước tiêu chuẩn toàn bộ JDK và cộng đồng Java tuân thủ để giữ mã nguồn dễ đọc:

- **`<T>` (Type):** Kiểu dữ liệu bất kỳ (phổ biến nhất cho class và method tổng quát, ví dụ `Box<T>`).
- **`<E>` (Element):** Phần tử trong Collection (`List<E>`, `Set<E>`).
- **`<K, V>` (Key, Value):** Cặp khóa – giá trị (`Map<K, V>`).
- **`<N>` (Number):** Kiểu dữ liệu số.
- **`<R>` (Result / Return):** Kiểu trả về trong Functional Interfaces (`Function<T, R>`).
- **`<S, U, V, ...>`:** Dùng cho tham số kiểu thứ 2, 3, 4 khi cần nhiều tham số kiểu liên tiếp.

---

## 5. Tiến hóa của Generics (Java 5 -> Java 21–25 & Project Valhalla)

Generics tiếp tục được mở rộng qua nhiều phiên bản JDK để giảm rườm rà và tăng tính biểu đạt:

- **Java 7 (Diamond Operator `<>`):** Cho phép rút gọn `new ArrayList<String>()` thành `new ArrayList<>()`.
- **Java 8 (Target Type Inference & Type-Use Annotations):** Cải thiện khả năng suy luận kiểu qua ngữ cảnh đích (nhờ đó `Collections.emptyList()` truyền thẳng vào hàm nhận `List<String>` mà không cần chỉ định type witness) và hỗ trợ gắn annotation trực tiếp lên tham số kiểu (`List<@NonNull String>`).
- **Java 9 (Diamond trên Anonymous Inner Classes):** Cho phép dùng `<>` với lớp ẩn danh (miễn kiểu suy luận được là biểu diễn hợp lệ trong classfile), ví dụ `new TypeReference<>() {}`.
- **Java 10 (Bẫy `var` + `<>`):** Khi kết hợp local variable type inference `var` với `<>`:
  ```java
  var list = new ArrayList<>();        // Suy luận thành ArrayList<Object> — DỄ MẤT AN TOÀN KIỂU!
  var names = new ArrayList<String>(); // ĐÚNG: luôn ghi rõ kiểu ở vế phải khi dùng var
  ```
- **Java 16–21 LTS (Generic Records, Sealed Interfaces & Record Patterns):** Kết hợp mượt mà Generics với Algebraic Data Types (`sealed interface Result<T> permits Success<T>, Failure<T>`) và giải cấu trúc trực tiếp trong Pattern Matching (`if (res instanceof Success<String>(var data))`).
- **Tương lai — Project Valhalla:** Vì Type Erasure xóa `<T>` thành `Object`, Java hiện tại chưa hỗ trợ `List<int>` (generic specialization trên primitive/value types). **Project Valhalla** (đang phát triển qua các JEP thử nghiệm như Value Classes and Objects và Null-Restricted Types) hướng tới cho phép tạo các Value Class không cần Object Header/Identity trên Heap, đặt nền móng cho Generic Specialization hiệu năng cao trong các bản JDK tương lai.

---

## 6. Time, Space & Memory Impact (Bố cục bộ nhớ HotSpot 64-bit)

- **Time & Space Overhead:** Nhờ **Type Erasure** (Bài 96), Generics không tốn thêm bộ nhớ metadata cho mỗi instance lúc runtime và không sinh ra nhiều file `.class` khác nhau như C++ Templates (`O(1)` overhead).
- **Giới hạn kiểu nguyên thủy (Primitive Limitation):** Vì `<T>` bị xóa thành `Object` (kiểu tham chiếu), Java hiện tại **không cho phép** viết `List<int>`, mà phải dùng wrapper `List<Integer>`.
  - **Chi phí bộ nhớ thực tế trên HotSpot JVM 64-bit (căn lề 8-byte alignment):**
    - Với **CompressedOops bật (mặc định với Heap < 32GB):** Một đối tượng `Integer` gồm **12 bytes Object Header** + **4 bytes `int value`** = **16 bytes** (cộng thêm **4 bytes con trỏ** nằm trong mảng `Object[]` của `ArrayList`, tổng cộng ~20 bytes cho mỗi phần tử trong `ArrayList<Integer>`!).
    - Khi **tắt CompressedOops (Heap >= 32GB hoặc ZGC cổ điển):** **16 bytes Header** + **4 bytes `int`** + **4 bytes padding** = **24 bytes** cho riêng đối tượng `Integer` (cộng thêm 8 bytes con trỏ trong mảng = 32 bytes/phần tử).
    - Trong khi đó, mảng `int[]` nguyên thủy chỉ tốn đúng **4 bytes/phần tử** liên tiếp trong RAM (tốt cho CPU cache gấp nhiều lần). Vì vậy với dữ liệu số lượng lớn, hãy cân nhắc `int[]`, `IntStream`, hoặc các thư viện primitive collections (Eclipse Collections, Agrona).

---

## 7. Thread Safety

Generics là tính năng kiểm tra kiểu ở **thời điểm biên dịch (compile-time)**. Nó hoàn toàn **không** mang lại tính an toàn đa luồng (thread-safety). Một `List<String>` tạo từ `new ArrayList<>()` vẫn sẽ bị hỏng dữ liệu hoặc ném `ConcurrentModificationException` khi bị nhiều luồng ghi/đọc đồng thời.

---

## 8. Execution Flow & Code Example

Khi bạn viết:
```java
public class Box<T> {
    private T item;
    public void pack(T item) { this.item = item; }
    public T open() { return this.item; }

    public static void main(String[] args) {
        Box<String> stringBox = new Box<>();
        stringBox.pack("Secret Message");
        String msg = stringBox.open(); // Không cần ép kiểu thủ công
    }
}
```
Ở tầng bytecode (sau khi `javac` thực hiện Type Erasure), mã máy tương đương:
```java
Box stringBox = new Box();
stringBox.pack("Secret Message");
String msg = (String) stringBox.open(); // Trình biên dịch tự chèn lệnh checkcast
```

---

## 9. Interview Questions

**1. [Basic] Mục đích chính của Generics trong Java là gì?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức nền tảng về an toàn kiểu tĩnh.
- **Giải thích / Trả lời:** Generics giải quyết 3 vấn đề: (1) cung cấp compile-time type safety để phát hiện lỗi sai kiểu sớm trước khi chạy; (2) loại bỏ ép kiểu thủ công dễ gây lỗi; (3) cho phép viết các cấu trúc dữ liệu và thuật toán tổng quát có khả năng tái sử dụng cao.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn rằng Generics giúp chương trình chạy nhanh hơn hoặc giúp Collection tự động thread-safe.
- **Điểm cộng (Bonus / How to impress):** Giải thích rõ thực tế runtime bytecode gần như không đổi do Type Erasure — thậm chí về bản chất `List<Integer>` vẫn chịu chi phí autoboxing/unboxing và object indirection nếu so với `int[]`.

**2. [Syntax] Ký hiệu `<>` trong `List<String> list = new ArrayList<>();` là gì và khi kết hợp với `var` cần tránh bẫy nào?**
- **Mục đích của câu hỏi:** Kiểm tra sự nắm vững về Type Inference từ Java 7 đến Java 10+.
- **Giải thích / Trả lời:** `<>` là **Diamond Operator** (ra đời ở Java 7), giúp trình biên dịch suy luận tham số kiểu ở vế phải từ kiểu khai báo ở vế trái. Tuy nhiên từ **Java 10**, nếu viết `var list = new ArrayList<>();` thì vế trái không còn cung cấp kiểu đích `<String>` nữa nên trình biên dịch suy luận thành **`ArrayList<Object>`**! Phải viết đầy đủ `var list = new ArrayList<String>();`.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `var list = new ArrayList<>();` là lỗi biên dịch hoặc tự động suy luận kiểu dựa trên dòng `list.add("abc")` ở phía sau (Java không suy luận ngược từ lời gọi sau như Rust/TypeScript).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới cải tiến Java 9 cho phép dùng Diamond `<>` ngay cả trên Anonymous Inner Classes miễn kiểu suy luận là denotable type.

**3. [Architecture] Tại sao Java hiện tại không hỗ trợ kiểu nguyên thủy trong Generics (như `List<int>`)?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về Type Erasure và thiết kế đối tượng trong JVM.
- **Giải thích / Trả lời:** Do cơ chế **Type Erasure**: lúc biên dịch, `<T>` không ràng buộc bị xóa về `java.lang.Object`. Vì `Object` là lớp cơ sở cho các kiểu tham chiếu (reference types) trên Heap chứ không bao gồm 8 kiểu nguyên thủy (`int`, `double`, ...), nên tham số kiểu không thể nhận `int` trực tiếp. Bắt buộc phải dùng lớp bao bọc (`Integer`, `Double`).
- **Sai lầm hay gặp (Điểm trừ):** Trả lời đơn thuần "vì Java thuần hướng đối tượng nên không có primitive trong generic" mà không nhắc tới Type Erasure về `Object`.
- **Điểm cộng (Bonus / How to impress):** Phân tích chi phí RAM thực tế trên HotSpot 64-bit (16B cho `Integer` object + 4B tham chiếu trong `Object[]` với CompressedOops, so với 4B của `int[]`) và nhắc tới **Project Valhalla** đang giải quyết bài toán Value Classes & Generic Specialization.

**4. [Gotcha] Đoạn code `List<Object> list = new ArrayList<String>();` có biên dịch được không? Tại sao?**
- **Mục đích của câu hỏi:** Kiểm tra khái niệm Invariance (Bất biến) của Generics.
- **Giải thích / Trả lời:** **Lỗi Compile!** Mặc dù `String` là lớp con của `Object`, `List<String>` **không** phải lớp con của `List<Object>`. Generics trong Java có tính **bất biến (invariant)**. Nếu gán này hợp lệ, bạn có thể gọi `list.add(Integer.valueOf(5))` thông qua biến `List<Object>`, làm hỏng tập dữ liệu `ArrayList<String>` gốc ở runtime.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `List<String>` kế thừa `List<Object>` giống như mảng `Object[] arr = new String[10]` (mảng là covariant, còn Generics là invariant).
- **Điểm cộng (Bonus / How to impress):** Chỉ ra cách sửa đúng nếu chỉ cần đọc phần tử như `Object`: dùng `List<?>`, hoặc `List<? extends Object>` (Wildcards / Covariance có kiểm soát).

**5. [Best Practice] Điều gì xảy ra nếu gán một Raw Type `List oldList = new ArrayList();` cho `List<String> newList = oldList;`?**
- **Mục đích của câu hỏi:** Hiểu về di sản tương thích ngược và nguy cơ Heap Pollution.
- **Giải thích / Trả lời:** Code vẫn biên dịch và chạy được (vì Java giữ tương thích ngược với mã trước Java 5), nhưng trình biên dịch phát cảnh báo `unchecked assignment`. Nếu `oldList` từng bị thêm phần tử không phải `String` (ví dụ `Integer`), lỗi sẽ không xảy ra tại dòng gán mà phát nổ trễ với `ClassCastException` tại thời điểm bạn đọc phần tử từ `newList`.
- **Sai lầm hay gặp (Điểm trừ):** Phớt lờ cảnh báo `unchecked` hoặc gắn `@SuppressWarnings("unchecked")` bừa bãi lên cả file.
- **Điểm cộng (Bonus / How to impress):** Liên hệ tới khái niệm **Heap Pollution** và nhắc mẹo dùng `Collections.checkedList(rawList, String.class)` khi phải tương tác với thư viện legacy để bắt lỗi fail-fast ngay lúc `add()`.

---

## 10. Exercises

- **Basic:** Tạo class `Pair<K, V>` bất biến (hoặc dùng `record Pair<K, V>(K key, V value) {}` từ Java 16) đại diện cho cặp khóa–giá trị. Khởi tạo trong `main` với `<String, Integer>` cho tên và điểm số.
- **Debug (`Raw Type` & `var` Trap):**
  1. Tạo một `List` raw type, thêm `"Hello"` và `10`, rồi duyệt bằng `for (String s : list)` để quan sát `ClassCastException`.
  2. Thử khai báo `var items = new ArrayList<>();` và kiểm chứng với `items.add("A"); items.add(123);` rằng `items` thực chất mang kiểu `ArrayList<Object>`.

---

## 11. References & Cross References

- **See Also:** [93-Generic-Classes.md](93-Generic-Classes.md), [96-Type-Erasure.md](96-Type-Erasure.md), [97-Wildcards.md](97-Wildcards.md), [104-Generic-Best-Practices.md](104-Generic-Best-Practices.md).
- **Prerequisites:** [36-Polymorphism.md](../03-OOP/36-Polymorphism.md), [54-Collections-Overview.md](../05-Collections-Framework/54-Collections-Overview.md).
- **Official Documentation:** [Generics Lesson (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/index.html)
