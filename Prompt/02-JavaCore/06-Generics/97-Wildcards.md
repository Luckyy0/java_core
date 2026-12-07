```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 35-Inheritance
Estimated Reading Time: 40 min
Estimated Practice Time: 30 min
Interview Frequency: High (Cốt lõi để hiểu API Collections, Streams và PECS)
Production Importance: High (Bắt buộc khi thiết kế thư viện và API dùng chung linh hoạt)
Java Version:
  - Java 5+
```

# 97 - Ký tự đại diện trong Generics (Wildcards) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Một trong những điểm quan trọng nhất khi học Java Generics là **tính bất biến (Invariance)**: mặc dù `String` kế thừa `Object`, nhưng `List<String>` **không phải** là lớp con của `List<Object>`. Vì vậy, một phương thức nhận tham số `List<Object>` sẽ từ chối `List<String>`, gây khó khăn khi viết các hàm xử lý tổng quát cho nhiều kiểu dữ liệu.

Java giải quyết bài toán này bằng **Wildcard (`?`)** — đại diện cho một kiểu dữ liệu chưa xác định (unknown type). Kết thúc bài học này, bạn sẽ làm chủ cả 3 dạng Wildcard (`<?>`, `<? extends T>`, `<? super T>`), hiểu rõ giới hạn quyền Đọc và Ghi của từng dạng, và biết áp dụng kỹ thuật nâng cao **Wildcard Capture Helper Pattern** (`capture#1-of ?`) để sửa đổi trực tiếp trên `List<?>`.

---

## 2. Ba hình thái của Wildcard (`?`)

1. **Unbounded Wildcard (`<?>`):** Chấp nhận bất kỳ kiểu tham số nào (`List<?>` nghĩa là "một List chứa phần tử thuộc một kiểu nào đó chưa biết").
2. **Upper Bounded Wildcard (`<? extends T>`):** Chấp nhận kiểu `T` hoặc bất kỳ lớp con/interface triển khai nào của `T` (ví dụ `List<? extends Number>` nhận `List<Integer>`, `List<Double>`, `List<Number>`).
3. **Lower Bounded Wildcard (`<? super T>`):** Chấp nhận kiểu `T` hoặc bất kỳ lớp cha/interface tổ tiên nào của `T` (ví dụ `List<? super Integer>` nhận `List<Integer>`, `List<Number>`, `List<Object>`).

---

## 3. Khắc phục Invariance bằng Wildcards

```java
// CÁCH SAI (Quá cứng nhắc vì Generics là Invariant):
// public static void printList(List<Object> list) { ... }
// printList(List.of("A", "B")); // Lỗi Compile!

// CÁCH ĐÚNG (Dùng Unbounded Wildcard):
public static void printList(List<?> list) {
    for (Object obj : list) { // Mọi kiểu đều là con của Object
        System.out.println(obj);
    }
}

printList(List.of("A", "B")); // Hợp lệ!
printList(List.of(1, 2, 3));  // Hợp lệ!
```

---

## 4. Giới hạn quyền Đọc (Read) và Ghi (Write)

Mở rộng tính đa hình với Wildcard đi kèm ràng buộc an toàn kiểu rất chặt chẽ:

### 4.1. Upper Bounded (`<? extends Fruit>`)
- **Đọc:** Trả về chắc chắn ít nhất là kiểu `Fruit` (`Fruit f = list.get(0);` hoàn toàn hợp lệ).
- **Ghi:** **Không được phép `add(...)`** (ngoại trừ `null`). Lý do: trình biên dịch không biết biến `list` tại runtime thực chất là `List<Apple>` hay `List<Orange>`. Nếu là `List<Apple>` mà cho phép `list.add(new Orange())` thì dữ liệu sẽ bị ô nhiễm ngay lập tức.

### 4.2. Lower Bounded (`<? super Apple>`)
- **Đọc:** Khi gọi `list.get(0)`, trình biên dịch không biết phần tử là `Apple`, `Fruit`, hay `Object`, nên kiểu an toàn duy nhất trả ra là **`Object`**.
- **Ghi:** Được phép thêm `Apple` hoặc lớp con của `Apple` (ví dụ `new Apple()`, `new GreenApple()`), vì bất kể thực tế là `List<Apple>`, `List<Fruit>` hay `List<Object>` thì chúng đều chứa được `Apple`!

*(Nguyên lý tổng hợp chọn giữa `extends` và `super` sẽ được trình bày chi tiết trong Bài 98 — PECS).*

---

## 5. Kỹ thuật nâng cao: Wildcard Capture & Capture Helper Pattern

Khi nhận vào một `List<?>`, bạn **không thể gọi trực tiếp `list.set(...)`** vì vế trái và vế phải có thể gặp lỗi *Wildcard Capture*:

```java
public static void swapBroken(List<?> list, int i, int j) {
    // list.set(i, list.get(j));
    // Lỗi Compile: method List.set(int, CAP#1) is not applicable
    // (argument mismatch; Object cannot be converted to CAP#1)
}
```
Dù `list.get(j)` và `list.set(i, ...)` thao tác trên **cùng một đối tượng `list`**, trình biên dịch coi `CAP#1` (wildcard capture `capture#1-of ?`) là một kiểu ẩn danh không gán ngược lại từ `Object` được.

**Giải pháp chuẩn — Wildcard Capture Helper Pattern:** Viết một hàm `private` generic `<T>` để trình biên dịch "bắt" (capture) kiểu `?` thành một tham số kiểu có tên `T`:
```java
public static void swap(List<?> list, int i, int j) {
    swapHelper(list, i, j); // Compiler tự động suy luận T = capture#1-of ?
}

private static <T> void swapHelper(List<T> list, int i, int j) {
    T temp = list.get(i);
    list.set(i, list.get(j));
    list.set(j, temp); // Hợp lệ hoàn toàn vì temp và phần tử trong list đều có cùng kiểu T!
}
```
Đây là kỹ thuật chính thức được dùng bên trong `java.util.Collections.swap()` và `Collections.reverse()` của JDK.

---

## 6. Time, Space & Execution Flow

- **Runtime Cost:** Toàn bộ Wildcard (`?`, `? extends T`, `? super T`) chỉ dùng để kiểm tra tĩnh tại compile-time; ở bytecode sau Type Erasure, chúng trở thành `Object` hoặc cận trên `T` nên không tốn bất kỳ chi phí CPU hay RAM nào lúc chạy (`O(1)` overhead).
- **Thread Safety:** Wildcards chỉ đảm bảo type-safety, không đảm bảo thread-safety.

---

## 7. Interview Questions

**1. [Basic] Điểm khác biệt giữa tham số kiểu `<T>` (Type Parameter) và ký tự đại diện `<?>` (Wildcard) là gì?**
- **Mục đích của câu hỏi:** Phân biệt rạch ròi vai trò khai báo vs sử dụng trong thiết kế API.
- **Giải thích / Trả lời:** `<T>` dùng để **đặt tên và định nghĩa** một kiểu cụ thể trên Class, Interface hoặc Method để bạn có thể tham chiếu lặp lại nhiều lần (làm kiểu trả về, tạo biến cục bộ `T temp`, ràng buộc hai tham số phải cùng một kiểu `T`). `<?>` dùng tại **nơi sử dụng** (tham số hàm, kiểu biến) khi không cần đặt tên kiểu hoặc muốn chấp nhận sự đa dạng kiểu theo variance (`extends`/`super`), và bạn không thể viết `? x = ...`.
- **Sai lầm hay gặp (Điểm trừ):** Cố khai báo tên lớp như `class Box<? extends Number>` (không hợp lệ — định nghĩa class phải dùng `<T extends Number>`).
- **Điểm cộng (Bonus / How to impress):** Chỉ ra mối liên hệ trong thiết kế hàm nhận một tham số duy nhất: `void printAll(List<?>)` gọn và đúng chuẩn hơn `<T> void printAll(List<T>)` vì tên `T` không được dùng lại ở bất kỳ đâu khác trong chữ ký hàm!

**2. [Gotcha] Đoạn code `List<?> list = new ArrayList<String>(); list.add("Hello");` có biên dịch được không?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về khóa quyền ghi trên `List<?>`.
- **Giải thích / Trả lời:** **Lỗi Compile tại dòng `list.add("Hello")`!** Vì biến tham chiếu là `List<?>`, trình biên dịch không biết chắc danh sách thực tế bên dưới chứa kiểu gì (`List<String>` hay `List<Integer>`), nên nó chặn mọi thao tác `add()` (chỉ ngoại lệ duy nhất là `list.add(null)`).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng vì vế phải là `new ArrayList<String>()` nên dòng dưới có thể thêm `"Hello"`.
- **Điểm cộng (Bonus / How to impress):** Phân biệt nhanh với các thao tác **không phụ thuộc vào kiểu `T`** trên `List<?>`: vẫn hoàn toàn gọi được `size()`, `clear()`, `remove(int index)`, `isEmpty()`, và `iterator()`.

**3. [Comparison] Sự khác nhau giữa `List<Object>`, `List` (raw type) và `List<?>` khi làm tham số của một phương thức?**
- **Mục đích của câu hỏi:** So sánh 3 mức độ chặt chẽ trong hệ thống kiểu Java.
- **Giải thích / Trả lời:**
  - `void fn(List<Object> list)`: Chặt nhất theo kiểu bất biến — **chỉ nhận đúng `List<Object>`**, từ chối `List<String>` hay `List<Integer>`.
  - `void fn(List<?> list)`: Nhận mọi loại `List<...>`, nhưng **an toàn kiểu** vì khóa không cho phép thêm phần tử linh tinh vào.
  - `void fn(List list)` (Raw type): Cũng nhận mọi loại `List<...>`, nhưng **nguy hiểm** vì mất bảo vệ của trình biên dịch, cho phép ghi dữ liệu sai kiểu gây Heap Pollution.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `List<Object>` với kỳ vọng hàm nhận được cả `List<String>` giống như `Object[]` nhận được `String[]`.
- **Điểm cộng (Bonus / How to impress):** Bổ sung thêm so sánh với `List<? extends Object>`: về mặt thực tế nhận tham số thì `List<?>` và `List<? extends Object>` tương đương, nhưng viết `List<?>` chuẩn xác, ngắn gọn hơn và theo JLS `List<?>` là một **reifiable type** (có thể dùng trong `obj instanceof List<?>`), còn `List<? extends Object>` thì không!

**4. [Deep] Tại sao `? extends T` cho phép đọc ra `T` nhưng cấm ghi vào, còn `? super T` lại cho phép ghi `T` vào nhưng chỉ đọc ra được `Object`?**
- **Mục đích của câu hỏi:** Kiểm tra sự thấu hiểu bản chất covariant vs contravariant của hệ thống kiểu.
- **Giải thích / Trả lời:** Với `? extends T`, ta chỉ biết tập hợp chứa một kiểu con cụ thể nào đó của `T` (từ `T` trở xuống): mọi phần tử lấy ra đều chắc chắn là một `T` (đa hình an toàn), nhưng khi ghi vào ta không biết đúng lớp con bên dưới là lớp nào nên bị cấm. Ngược lại, với `? super T`, tập hợp chứa một lớp cha từ `T` trở lên (`T`, `SuperT`, `Object`): mọi giá trị kiểu `T` đều hợp lệ để đưa vào tập hợp cha đó, nhưng khi đọc ra trình biên dịch không biết đó là kiểu gì giữa `T` và `Object`, nên buộc phải trả kiểu tổng quát nhất là `Object`.
- **Sai lầm hay gặp (Điểm trừ):** Nhớ máy móc "extends là đọc, super là ghi" mà không giải thích được tại sao `List<? super Integer>` lại bị cấm gọi `add(Double)`.
- **Điểm cộng (Bonus / How to impress):** Lấy ví dụ cụ thể với `List<? super Integer> nums = new ArrayList<Number>();`: dù `ArrayList<Number>` chứa được `Double`, qua lăng kính `List<? super Integer>` trình biên dịch chỉ cam kết danh sách nhận được `Integer` (chứ không chắc là `Number` — vì lỡ nó trỏ tới `ArrayList<Integer>` thì sao!), nên `nums.add(10.5)` bị chặn ngay!

**5. [Advanced] Wildcard Capture error (`capture#1-of ?`) xảy ra khi nào và khắc phục bằng mẫu thiết kế gì?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm giải quyết lỗi biên dịch thực tế khi làm việc với API dùng Wildcard.
- **Giải thích / Trả lời:** Xảy ra khi đọc giá trị từ một `List<?>` (hoặc `Box<?>`) rồi cố đưa ngược lại vào một phương thức của chính đối tượng đó (ví dụ `list.set(i, list.get(j))`). Trình biên dịch không cho phép gán từ kiểu capture ẩn danh hay `Object` vào `CAP#1`. Cách khắc phục chuẩn là dùng **Wildcard Capture Helper Pattern**: tách phần xử lý ra một hàm `private static <T> void helper(List<T> list, ...)` và gọi từ hàm public nhận `List<?>`, giúp trình biên dịch bind wildcard thành biến kiểu `T` duy nhất.
- **Sai lầm hay gặp (Điểm trừ):** Dùng raw type `(List) list` hoặc `@SuppressWarnings("unchecked")` ép kiểu thô để né lỗi capture thay vì dùng helper method an toàn kiểu tuyệt đối.
- **Điểm cộng (Bonus / How to impress):** Trích dẫn trực tiếp `Collections.swap(List<?> list, int i, int j)` trong OpenJDK hoặc phân tích trường hợp ngoại lệ không capture được (khi có hai tham số độc lập `List<?> a, List<?> b` — lúc đó `?` thứ nhất và `?` thứ hai là hai kiểu khác nhau nên helper `<T> void copy(List<T> a, List<T> b)` không chấp nhận!).

---

## 8. Exercises

- **Basic:** Viết phương thức `static double sumOfList(List<? extends Number> list)` duyệt phần tử cộng dồn `n.doubleValue()`, kiểm thử với `List<Integer>` và `List<Double>`, đồng thời kiểm chứng `List<String>` bị chặn lúc compile.
- **Implementation (`Wildcard Capture Helper`):** Tự cài đặt hàm `public static void reverse(List<?> list)` không dùng `Collections.reverse()`, sử dụng kỹ thuật Capture Helper `private static <T> void reverseHelper(List<T> list)`.
- **Debug (`Lower Bound`):** Khai báo `List<? super Integer> list = new ArrayList<Number>();`. Thử `list.add(10);` (hợp lệ) rồi thử `list.add(10.5);` và `Integer x = list.get(0);` để quan sát hai lỗi biên dịch đặc trưng của `? super T`.

---

## 9. References & Cross References

- **See Also:** [98-PECS.md](98-PECS.md), [99-Bounded-Type-Parameters.md](99-Bounded-Type-Parameters.md), [104-Generic-Best-Practices.md](104-Generic-Best-Practices.md).
- **Prerequisites:** [92-Generics.md](92-Generics.md), [35-Inheritance.md](../03-OOP/35-Inheritance.md).
- **Official Documentation:**
  - [Wildcards (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html)
  - [Wildcard Capture and Helper Methods (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/capture.html)
