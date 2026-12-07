```yaml
Difficulty: Advanced
Prerequisites:
  - 97-Wildcards
Estimated Reading Time: 35 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Nguyên lý thiết kế Generic API chuẩn mực nhất trong Java)
Production Importance: High (Bắt buộc khi viết hàm thư viện, Service API, Stream/Comparator)
Java Version:
  - Java 5+
```

# 98 - Nguyên lý PECS (Producer Extends, Consumer Super) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Khi đọc mã nguồn của JDK (`Collections`, `Stream`, `CompletableFuture`, `Comparator`), bạn sẽ thường xuyên gặp các chữ ký như `Function<? super T, ? extends R>` hoặc `List<? super T> dest, List<? extends T> src`. Để lựa chọn chính xác khi nào dùng `extends` và khi nào dùng `super` mà không phải đoán mò, Joshua Bloch (tác giả *Effective Java*, Item 31) đã đúc kết quy tắc kinh điển **PECS: Producer Extends, Consumer Super**.

Kết thúc bài học này, bạn sẽ nắm vững quy tắc PECS cho tham số đầu vào, quy tắc **không dùng bounded wildcard làm kiểu trả về**, và cách áp dụng thực tế qua các API chuẩn của JDK hiện đại.

---

## 2. Phát biểu nguyên lý PECS

Quy tắc PECS áp dụng cho **tham số truyền vào (input parameters)** của phương thức/constructor:

1. **Producer `Extends` (`? extends T`):** Nếu tham số đóng vai trò **nhà cung cấp dữ liệu (Producer)** — tức phương thức của bạn chỉ **đọc (lấy)** dữ liệu kiểu `T` từ nó — hãy dùng `? extends T`.
2. **Consumer `Super` (`? super T`):** Nếu tham số đóng vai trò **bên tiếp nhận dữ liệu (Consumer)** — tức phương thức của bạn chỉ **ghi (đẩy)** dữ liệu kiểu `T` vào nó — hãy dùng `? super T`.
3. **Vừa Producer vừa Consumer:** Nếu tham số vừa đọc ra `T` vừa ghi vào `T`, **không dùng wildcard** — hãy dùng kiểu chính xác `T`.

---

## 3. Phân tích Producer & Consumer qua ví dụ

### 3.1. Producer (`? extends T`)
```java
// producerList chỉ cung cấp các phần tử Number để đọc ra tính tổng
public static double sum(List<? extends Number> producerList) {
    double total = 0.0;
    for (Number n : producerList) {
        total += n.doubleValue();
    }
    // producerList.add(10); // Bị chặn lúc compile để bảo vệ an toàn kiểu
    return total;
}
```
Nhờ `? extends Number`, hàm chấp nhận `List<Integer>`, `List<Double>`, `List<BigDecimal>`, mở rộng tối đa tính linh hoạt cho người gọi.

### 3.2. Consumer (`? super T`)
```java
// consumerList tiếp nhận các số Integer được ghi vào
public static void addNumbers(List<? super Integer> consumerList) {
    for (int i = 0; i < 5; i++) {
        consumerList.add(i); // Autoboxing thành Integer.valueOf(i) — tránh dùng new Integer()
    }
    Object first = consumerList.get(0); // Đọc ra chỉ đảm bảo ở mức Object
}
```
Nhờ `? super Integer`, người gọi có thể truyền vào `List<Integer>`, `List<Number>`, hoặc `List<Object>`.

---

## 4. Các ứng dụng kinh điển trong JDK chuẩn

### 4.1. `Collections.copy` (Cặp đôi Producer + Consumer kinh điển)
```java
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    // src là Producer (đọc ra T hoặc con của T)
    // dest là Consumer (nhận vào T hoặc cha của T)
}

List<Integer> intList = List.of(1, 2, 3);
List<Number> numList = new ArrayList<>(Arrays.asList(0, 0, 0));
Collections.copy(numList, intList); // Hợp lệ: copy từ List<Integer> sang List<Number>
```

### 4.2. Trong Java 8+ Functional / Stream / Async API
Hầu hết các hàm nhận callback `Function`, `Predicate`, `Consumer` trong JDK đều áp dụng PECS chặt chẽ:
- **`Stream.map`:** `<R> Stream<R> map(Function<? super T, ? extends R> mapper)`
  - Tham số đầu vào của `mapper` **nhận (consume)** phần tử `T` -> dùng `? super T` (cho phép dùng lại một `Function<Object, String>` hoặc `Function<Number, String>` cho `Stream<Integer>`!).
  - Kết quả trả ra của `mapper` **cung cấp (produce)** phần tử `R` -> dùng `? extends R`.
- **`Collections.sort` / `List.sort`:** `void sort(Comparator<? super E> c)` -> `Comparator` là consumer tiêu thụ 2 đối tượng `E` để so sánh (cho phép dùng `Comparator<Animal>` để sort `List<Dog>`).
- **`CompletableFuture.thenApply`:** `<U> CompletableFuture<U> thenApply(Function<? super T, ? extends U> fn)`.

---

## 5. Quy tắc quan trọng: Không dùng Bounded Wildcard làm Kiểu Trả Về

Theo *Effective Java Item 31*: **Không bao giờ dùng wildcard types làm return type của phương thức** (ví dụ tránh `public List<? extends Number> getItems()`).

- **Lý do:** Thay vì tăng tính linh hoạt cho API, việc trả về wildcard ép mọi caller phía ngoài đều phải viết dấu chấm hỏi `List<? extends Number>` trong biến hứng và không thể gọi `.add()` hay dùng thuận tiện như `List<Number>`.
- **Cách viết đúng:** Hãy trả về kiểu tường minh (như `List<Number>` hoặc `List<T>`). Wildcard chỉ nên xuất hiện ở **tham số đầu vào**. *(Thậm chí người dùng nhận được `List<Integer>` vẫn có thể truyền vào mọi hàm khác đang nhận `List<? extends Number>` một cách tự nhiên!).*

---

## 6. Time, Space & Thread Safety

- **Runtime Overhead:** Không phát sinh chi phí lúc chạy (`O(1)`). PECS là quy tắc kiểm tra kiểu tại compile-time; các wildcard bị xóa qua Type Erasure.
- **Thread Safety:** PECS bảo vệ Type Safety, không bảo vệ Concurrency.

---

## 7. Interview Questions

**1. [Architecture] Giải thích nguyên lý PECS trong Java Generics và lý do tồn tại của nó?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về thiết kế API mềm dẻo và type-safe.
- **Giải thích / Trả lời:** PECS là viết tắt của **Producer Extends, Consumer Super** (Joshua Bloch, *Effective Java*). Khi một tham số collection chỉ cung cấp dữ liệu `T` để hàm đọc (Producer), khai báo `? extends T` để nhận được cả collection chứa các lớp con của `T`. Khi tham số nhận dữ liệu `T` mà hàm ghi vào (Consumer), khai báo `? super T` để nhận được cả collection chứa các lớp cha của `T`. Khi vừa đọc vừa ghi, dùng kiểu cố định `T`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ viết `List<T>` cho mọi tham số thư viện khiến người dùng không truyền được `List<SubType>` vào hàm đọc `List<BaseType>`, hoặc nhầm lẫn dùng `extends` khi cần ghi.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra vai trò của nguyên lý **Contravariance / Covariance** trong lý thuyết kiểu (Type Theory): trong signature hàm `Function<A, B>`, tham số đầu vào là *contravariant* (`? super A`) còn đầu ra là *covariant* (`? extends B`).

**2. [Real JDK] Tại sao chữ ký của `Stream.map` lại là `<R> Stream<R> map(Function<? super T, ? extends R> mapper)`?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng vận dụng PECS ngoài phạm vi Collection sang Functional Interface.
- **Giải thích / Trả lời:** Đối với hàm `mapper`: đầu vào kiểu `T` được **đưa vào** `mapper.apply(t)` nên tham số đầu vào đóng vai trò **Consumer -> dùng `? super T`** (ví dụ: có `Stream<Integer>` nhưng truyền `Function<Number, String>` vào vẫn chạy tốt!). Ngược lại, giá trị trả về của `mapper` được **lấy ra** đưa vào stream kết quả nên đóng vai trò **Producer -> dùng `? extends R`**.
- **Sai lầm hay gặp (Điểm trừ):** Ngược lại viết `Function<? extends T, ? super R>` vì tưởng "input của Stream là Producer".
- **Điểm cộng (Bonus / How to impress):** Nhắc tới tính hợp nhất tự nhiên trên tất cả Functional APIs của JDK (`Predicate<? super T>`, `Consumer<? super T>`, `Comparator<? super T>`).

**3. [Best Practice] Có nên thiết kế phương thức trả về `List<? extends Number>` để thể hiện "danh sách chứa bất kỳ loại số nào" không?**
- **Mục đích của câu hỏi:** Kiểm tra quy tắc *Effective Java Item 31* về return type.
- **Giải thích / Trả lời:** **Không nên!** Wildcard ở kiểu trả về không làm API linh hoạt hơn mà đẩy sự rắc rối của dấu chấm hỏi lên toàn bộ code gọi hàm (buộc caller khai báo biến kiểu `List<? extends Number>` thay vì `List<Number>`, khóa quyền chỉnh sửa trên biến trả về, và gây vướng khi truyền vào các API khác yêu cầu `List<Number>`). Hãy trả về kiểu cụ thể `List<Number>` hoặc kiểu tham số `<T extends Number> List<T>`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng trả về `Set<? extends Number>` giúp bảo vệ không cho caller gọi `add()` (muốn bất biến thực sự phải trả về `Set<Number>` tạo bởi `Set.copyOf()` hoặc `Collections.unmodifiableSet()`, không phải dùng wildcard ở return type!).
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng khi gọi một phương thức nhận `List<T>` và có Type Inference với wildcard return type, đôi khi người gọi thậm chí phải dùng explicit type witness mới biên dịch được — càng chứng tỏ không nên trả về wildcard.

**4. [Gotcha] Với `Comparator<? super T>`, tại sao lại dùng `super` dù `Comparator` chỉ "đọc" thuộc tính của `T` để so sánh chứ không ghi phần tử vào Collection nào cả?**
- **Mục đích của câu hỏi:** Xóa bỏ hiểu lầm "Producer = đọc object, Consumer = ghi vào List".
- **Giải thích / Trả lời:** Khái niệm Producer/Consumer trong PECS xét trên **dòng chảy của giá trị kiểu `T` qua thành phần đó**. `Comparator` **tiêu thụ (nhận vào)** các đối tượng kiểu `T` qua `compare(T o1, T o2)` để tính ra `int`! Do đó nếu bạn có `List<Manager>` (con của `Employee`), một `Comparator<Employee>` biết cách so sánh hai `Employee` theo `id` hoặc `salary` hoàn toàn có thể nhận hai `Manager` để so sánh — tức `Comparator<? super Manager>` chấp nhận cả `Comparator<Employee>` và `Comparator<Object>`!
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ "Comparator chỉ đọc dữ liệu để so sánh nên phải dùng `Comparator<? extends T>`".
- **Điểm cộng (Bonus / How to impress):** Liên hệ tới `Comparable<T>`: trong `class Employee implements Comparable<Employee>`, lớp con `Manager` tự nhiên là một `Comparable<Employee>` (tức `Comparable<? super Manager>`), giải thích vì sao các thuật toán sort chuẩn luôn viết `<T extends Comparable<? super T>>` chứ không chỉ `<T extends Comparable<T>>`!

**5. [Design] Trong phương thức `public static <T> void addAllAndPrint(List<T> target, ...)` vừa đọc phần tử từ `target` vừa thêm phần tử mới vào `target`, ta dùng PECS như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra ranh giới khi một đối tượng vừa là Producer vừa là Consumer.
- **Giải thích / Trả lời:** Khi một tham số vừa đóng vai trò Producer (đọc ra `T`) vừa đóng vai trò Consumer (ghi vào `T`), ta **không sử dụng bất kỳ wildcard nào** mà dùng kiểu chính xác **`List<T>`** (Invariant). Vì `? extends T` sẽ khóa quyền ghi, còn `? super T` sẽ làm mất kiểu `T` khi đọc.
- **Sai lầm hay gặp (Điểm trừ):** Cố ghép `List<? extends T & super T>` (cú pháp không tồn tại trong Java).
- **Điểm cộng (Bonus / How to impress):** Nếu có thể tách thành hai tham số riêng biệt (ví dụ nguồn đọc `src` và đích ghi `dest` như `Collections.copy`), thiết kế tách đôi sẽ cho phép áp dụng PECS riêng cho từng tham số để tăng tối đa tính mềm dẻo của API.

---

## 8. Exercises

- **Basic:** Tạo hệ thống phân cấp `Animal` -> `Dog`, `Cat`. Viết hàm `void feedAll(List<? extends Animal> animals)` gọi `a.eat()` và kiểm thử bằng cách truyền vào `List<Dog>`.
- **Implementation (`merge` theo PECS):** Viết phương thức `public static <T> void merge(List<? super T> dest, List<? extends T> src1, List<? extends T> src2)` gộp phần tử từ `src1` và `src2` vào `dest`. Kiểm thử bằng cách đặt `dest` là `List<Number>`, `src1` là `List<Integer>`, và `src2` là `List<Double>`.
- **API Refactoring:** Viết một hàm tính tổng bình phương `double sumSquares(List<Number> list)`, sau đó sửa chữ ký hàm theo chuẩn PECS (`? extends Number`) và loại bỏ mọi wildcard ở kiểu trả về nếu có.

---

## 9. References & Cross References

- **See Also:** [97-Wildcards.md](97-Wildcards.md), [104-Generic-Best-Practices.md](104-Generic-Best-Practices.md), [113-Stream-API.md](../07-Functional-Programming/113-Stream-API.md).
- **Prerequisites:** [97-Wildcards.md](97-Wildcards.md).
- **Official Documentation:**
  - *Effective Java (3rd Edition)* — Joshua Bloch, Item 31: *Use bounded wildcards to increase API flexibility*.
  - [Wildcards Guidelines (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/wildcardGuidelines.html)
