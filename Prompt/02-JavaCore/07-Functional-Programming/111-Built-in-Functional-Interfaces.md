```yaml
Difficulty: Basic
Prerequisites:
  - 106-Functional-Interfaces
  - 107-Lambda-Expressions
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High (Bắt buộc phải thuộc lòng 4 Interface Cốt lõi)
Production Importance: Extreme (Toàn bộ Stream API đều dùng cái này)
Java Version:
  - Java 8
```

# 111 - Giao Diện Hàm Có Sẵn (Built-in Functional Interfaces) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước Java 8, mỗi khi muốn truyền một hàm, các Lập trình viên lại tự tay đẻ ra hàng chục cái Interface rác kiểu `MyAction`, `DoSomething`, `StringProcessor`. Nó biến hệ sinh thái mã nguồn mở thành một bãi chiến trường không ai tương thích với ai.
Để chấm dứt sự hỗn loạn này, Java 8 đã tung ra Gói Tiêu Chuẩn `java.util.function` chứa sẵn 43 Functional Interfaces. 
Dù con số là 43, nhưng 95% thời gian bạn chỉ xài đi xài lại **Bộ Tứ Quyền Lực (The Big Four)**. Kết thúc bài học này, bạn sẽ thuộc nằm lòng Bộ Tứ, hiểu cách biến tấu chúng thành các phiên bản `Bi-` (2 tham số) hoặc `Primitive` (Tránh tốn RAM ép kiểu), và tuyệt kỹ Nối Hàm (Method Composition) siêu ngầu của Lập trình Hàm.

## 2. Core Concept (Bộ Tứ Quyền Lực - The Big Four)

Gần như tất cả mọi hành động trên đời đều có thể quy về 1 trong 4 loại sau:

### 1. Kẻ Tiêu Thụ - Consumer `<T>`
- **Mục đích:** Nhận một cái gì đó, làm một hành động (in ra màn hình, lưu DB), và KHÔNG TRẢ VỀ GÌ CẢ (Chỉ ăn, không nhả).
- **Hàm trừu tượng:** `void accept(T t);`
- **Ví dụ Lambda:** `Consumer<String> printer = s -> System.out.println(s);`
- **Ứng dụng phổ biến:** `list.forEach(Consumer c)`

### 2. Nhà Cung Cấp - Supplier `<T>`
- **Mục đích:** Không nhận vào cái gì cả, tự sinh ra dữ liệu và Trả về một đối tượng T. (Không cần ăn, tự đẻ ra).
- **Hàm trừu tượng:** `T get();`
- **Ví dụ Lambda:** `Supplier<Double> random = () -> Math.random();`
- **Ứng dụng phổ biến:** Khởi tạo lazy, Cấp dữ liệu giả, Exception Maker (ví dụ `Optional.orElseThrow(Supplier s)`).

### 3. Người Kiểm Duyệt - Predicate `<T>`
- **Mục đích:** Nhận vào một vật T, kiểm tra điều kiện, Trả về True/False.
- **Hàm trừu tượng:** `boolean test(T t);`
- **Ví dụ Lambda:** `Predicate<Integer> isEven = n -> n % 2 == 0;`
- **Ứng dụng phổ biến:** Lọc dữ liệu `stream.filter(Predicate p)`, Xóa dữ liệu `list.removeIf(Predicate p)`.

### 4. Nhà Máy Biến Đổi - Function `<T, R>`
- **Mục đích:** Nhận vào dữ liệu thô kiểu T, biến hình, và Trả về dữ liệu mới kiểu R.
- **Hàm trừu tượng:** `R apply(T t);`
- **Ví dụ Lambda:** `Function<String, Integer> stringLength = s -> s.length();`
- **Ứng dụng phổ biến:** Ánh xạ dữ liệu `stream.map(Function f)`. (Ví dụ map từ User sang String ID).

## 3. Các Biến Thể 2 Tham Số (The "Bi-" Variants)

Nếu bạn có 2 biến đầu vào thì sao? Java đã cung cấp sẵn các phiên bản `Bi-`.

- **`BiConsumer<T, U>`:** Nhận 2 tham số, không trả gì. (Rất hay dùng với `Map.forEach((key, value) -> ...)`).
- **`BiPredicate<T, U>`:** Nhận 2 tham số, trả về Boolean. (Ví dụ kiểm tra User với Password).
- **`BiFunction<T, U, R>`:** Nhận 2 tham số T, U, biến đổi và trả về R. (Ví dụ cộng 2 số).
*(Ghi chú: KHÔNG CÓ `BiSupplier`, vì Supplier sinh ra đằng nào cũng chỉ sinh được 1 Object, nếu muốn đẻ 2 Object thì bạn phải bọc chúng vào 1 cái mảng hoặc Pair Class).*

## 4. Biến Thể Cùng Kiểu Dữ Liệu (Operator)

Đôi lúc Nhà Máy Biến Đổi `Function<T, R>` nhận vào cái gì thì trả ra y hệt kiểu đó (Ví dụ nhận String, trả ra String bôi hoa). Java có từ khóa viết tắt:
- Thay vì gõ `Function<String, String>`, hãy gõ **`UnaryOperator<String>`** (Toán tử 1 ngôi).
- Thay vì gõ `BiFunction<Integer, Integer, Integer>`, hãy gõ **`BinaryOperator<Integer>`** (Toán tử 2 ngôi).

## 5. Memory Impact (Cuộc Chiến Chống Boxing: Biến Thể Primitive)

**Kịch bản độc hại:** Bạn dùng `Predicate<Integer> isEven = n -> n % 2 == 0;` trong vòng lặp 1 tỷ lần. 
Vì Generic KHÔNG nhận kiểu nguyên thủy (`int`), tham số truyền vào bắt buộc phải là `Integer`. Máy ảo JVM sẽ phải cấp phát (new Object) 1 tỷ cái hộp `Integer` trên Heap (Quá trình Auto-Boxing) và cởi trói chúng ra (Unboxing) chỉ để kiểm tra % 2. Máy dọn rác (GC) sẽ khóc thét!

**Giải pháp của Java:**
Java sinh ra một loạt các Interface không Generic, được Hard-code sẵn cho kiểu Nguyên Thủy (int, long, double). Bằng cách dùng chúng, bạn không tốn 1 byte RAM nào cho Hộp (Wrapper Object).

- Dùng **`IntPredicate`** (hàm `test(int value)`) thay cho `Predicate<Integer>`.
- Dùng **`DoubleConsumer`** (hàm `accept(double value)`) thay cho `Consumer<Double>`.
- Dùng **`ToIntFunction<T>`** (hàm `int applyAsInt(T value)`) thay cho `Function<T, Integer>`.

## 6. Execution Flow (Quyền Năng Nối Hàm - Method Composition)

Sức mạnh thực sự của FP là lắp ráp các hàm nhỏ thành 1 hàm lớn. Mọi Interface có sẵn đều mang theo các Hàm Default (Default Methods) để nối (Chain) chúng lại với nhau.

**1. Nối Predicate (Logic AND, OR, NOT):**
```java
Predicate<String> isNotNull = s -> s != null;
Predicate<String> isNotEmpty = s -> !s.isEmpty();

// NỐI 2 ĐIỀU KIỆN (And)
Predicate<String> isValid = isNotNull.and(isNotEmpty); 

// ĐẢO NGƯỢC ĐIỀU KIỆN (Not)
Predicate<String> isInvalid = isValid.negate();
```

**2. Nối Function (Pipeline):**
```java
Function<String, String> trim = String::trim;
Function<String, String> upper = String::toUpperCase;

// Thực hiện trim XONG RỒI MỚI upper
Function<String, String> format = trim.andThen(upper);

// Thực hiện upper TRƯỚC KHI trim (compose đi ngược từ sau ra trước)
Function<String, String> format2 = trim.compose(upper); 
```

## 7. Time & Space Complexity
- Cấp phát các Interface có sẵn tiêu tốn `O(1)` memory. 
- Việc nối hàm (Composition) bằng `.and()` hay `.andThen()` sẽ tạo ra 1 Object (Lambda tổng) bao bọc 2 Lambda con bên trong. Khá nhẹ nhàng và được JVM tối ưu hóa cao độ. Luôn ưu tiên dùng nó thay vì viết 1 Lambda khổng lồ hàng chục dòng.

## 8. Interview Questions

**1. [Kiến Trúc] Hãy kể tên 4 Functional Interface cốt lõi nhất của Java 8 và ý nghĩa của chúng?**
- **Mục đích:** Sàng lọc Developer cơ bản.
- **Giải thích / Trả lời:** `Consumer<T>` (Nhận 1, Trả 0, dùng để Thực thi hành động). `Supplier<T>` (Nhận 0, Trả 1, dùng để Cấp dữ liệu). `Predicate<T>` (Nhận 1, Trả Boolean, dùng để Kiểm tra/Lọc). `Function<T, R>` (Nhận 1, Trả 1 loại khác, dùng để Biến đổi/Ánh xạ).

**2. [Mã Nguồn] Trong Java Stream, hàm `filter()` và hàm `map()` lần lượt nhận tham số là Interface nào?**
- **Mục đích:** Áp dụng vào thực tế.
- **Giải thích / Trả lời:** `filter()` sinh ra để Lọc, nên nó nhận `Predicate<T>`. `map()` sinh ra để Biến đổi, nên nó nhận `Function<T, R>`.

**3. [Hiệu Năng] `IntConsumer` khác gì với `Consumer<Integer>`? Khi nào nên dùng cái nào?**
- **Mục đích:** Hiểu về Auto-Boxing và Memory Impact.
- **Giải thích / Trả lời:** `Consumer<Integer>` xài Generics, ép đầu vào phải là một Đối tượng trên Heap (Object Wrapper). Việc này sinh ra quá trình Auto-boxing (Gói số int vào Object Integer) cực kỳ tốn chi phí RAM nếu lặp hàng triệu lần. `IntConsumer` là Interface được thiết kế riêng, tham số hàm nhận thẳng kiểu nguyên thủy `int` (nằm trên Stack). Nên dùng `IntConsumer` (hoặc IntStream) khi xử lý khối lượng lớn Số liệu thô để tối ưu tốc độ và bộ nhớ.

**4. [Thực Chiến] Bạn có 1 Map `Map<String, User> users`. Bạn dùng hàm `users.forEach(...)` để duyệt. Bạn phải truyền vào loại Lambda của Interface nào?**
- **Mục đích:** Khảo sát các biến thể Bi-.
- **Giải thích / Trả lời:** Hàm `forEach` của Map yêu cầu xử lý trên một cặp Key-Value. Do đó nó cần 2 tham số đầu vào và không trả về gì. Đó chính là `BiConsumer<K, V>`. Code sẽ là: `users.forEach((key, user) -> System.out.println(key));`.

**5. [Khái Niệm] Hàm `andThen` và `compose` của Interface `Function` khác nhau ra sao?**
- **Mục đích:** Hiểu về Flow Control của Method Composition.
- **Giải thích / Trả lời:** Cả 2 đều dùng để ghép 2 hàm f1 và f2 thành 1 chuỗi.
- `f1.andThen(f2)`: Chạy f1 trước, lấy kết quả của f1 ném vào f2. Chạy từ trái qua phải.
- `f1.compose(f2)`: Chạy f2 trước, lấy kết quả của f2 ném vào f1. Chạy từ trong ra ngoài (giống hàm toán học f(g(x))).

## 9. Exercises

- **Basic 1:** Bằng cách khai báo biến Lambda rõ ràng, hãy tạo 1 biến `Predicate<String>` kiểm tra chẵn lẻ của ĐỘ DÀI chuỗi. Sau đó dùng biến này ném vào hàm `Stream.of("A", "BB", "CCC").filter(biến_predicate).forEach(System.out::println)`.
- **Implementation:** Viết một hàm Method Composition. Bạn có `Function<String, Integer> parseInt` và `Function<Integer, Double> calculateTax` (Nhân 10%). Hãy dùng lệnh `andThen` để nối chúng lại thành 1 biến duy nhất `Function<String, Double> parseAndTax`. Chạy thử bằng `parseAndTax.apply("100")`.
- **Memory Check:** Hãy thử viết vòng lặp `for(1 triệu lần)`, trong đó gọi hàm `Consumer<Integer> c = i -> {}` và so sánh thời gian chạy (bằng `System.currentTimeMillis()`) với vòng lặp sử dụng `IntConsumer c = i -> {}`. Ghi nhận sự khác biệt tốc độ (Nếu bạn chạy lên tận 1 tỷ lần).

## 10. References & Cross References
- **See Also:** [113-Stream-API.md](113-Stream-API.md), [114-Intermediate-Operations.md](114-Intermediate-Operations.md).
- **Prerequisites:** [106-Functional-Interfaces.md](106-Functional-Interfaces.md), [107-Lambda-Expressions.md](107-Lambda-Expressions.md).
- **Official Documentation:** [Package java.util.function (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html).
