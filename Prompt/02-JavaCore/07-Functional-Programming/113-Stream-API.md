```yaml
Difficulty: Medium
Prerequisites:
  - 105-Functional-Programming-Introduction
  - 107-Lambda-Expressions
  - 111-Built-in-Functional-Interfaces
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Câu hỏi kinh điển về Java 8+ Stream Pipeline)
Production Importance: Extreme (Chuẩn xử lý dữ liệu tập hợp trong Java hiện đại)
Java Version:
  - Java 8 (Ra mắt Stream API)
  - Java 9 (takeWhile, dropWhile, ofNullable, iterate 3 tham số)
  - Java 12 (Collectors.teeing)
  - Java 16 (Stream.toList(), mapMulti())
  - Java 24 / Java 25 LTS (Stream Gatherers - JEP 485)
```

# 113 - Stream API trong Java (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Trước Java 8, việc lọc, sắp xếp và trích xuất dữ liệu từ một `Collection` thường đòi hỏi nhiều vòng lặp `for`, biến tạm và câu lệnh `if` lồng nhau (imperative style). **Stream API** ra đời để thay thế lối viết dài dòng đó bằng chuỗi xử lý khai báo (declarative pipeline), ngắn gọn và dễ mở rộng sang xử lý song song.

Tuy nhiên, Stream **không phải là một cấu trúc dữ liệu**. Rất nhiều lập trình viên nhầm lẫn giữa Stream với `List` hoặc `Set`. Kết thúc bài học này, bạn sẽ nắm vững kiến trúc pipeline 3 giai đoạn (Source - Intermediate - Terminal), cơ chế thực thi lười (lazy evaluation), vòng đời chỉ dùng một lần (consumable), cùng toàn bộ các tính năng tiến hóa của Stream từ Java 8 cho đến **Stream Gatherers (JEP 485)** ở Java 24/25 LTS.

---

## 2. Anatomy of a Stream Pipeline (Cấu trúc đường ống Stream)

Stream API vận hành giống như một dây chuyền xử lý dữ liệu theo 3 giai đoạn nối tiếp nhau:

```text
Nguồn (Source)  ----->  Các thao tác trung gian (Intermediate)  ----->  1 thao tác kết thúc (Terminal)
```

1. **Nguồn dữ liệu (Source):** Đưa dữ liệu đầu vào vào pipeline (từ `Collection`, mảng, file I/O, hoặc hàm sinh dữ liệu).
2. **Thao tác trung gian (Intermediate Operations):** Các bước biến đổi hoặc lọc dữ liệu (`filter`, `map`, `sorted`, `gather`). Đặc điểm chung là nhận đầu vào và trả về một `Stream` mới để nối chuỗi (chaining).
3. **Thao tác kết thúc (Terminal Operation):** Kích hoạt toàn bộ pipeline thực thi và trả về kết quả cuối cùng (`List`, `Optional`, giá trị nguyên thủy, hoặc thực hiện hành động `forEach`). Sau khi terminal operation chạy xong, stream bị đóng lại.

---

## 3. Core Concept (Sự khác biệt giữa Stream và Collection)

Dù thường được khởi tạo từ `List` hoặc `Set`, Stream và Collection khác nhau hoàn toàn về bản chất:

- **Collection (như `List`, `Set`):** Là cấu trúc lưu trữ (storage). Mục tiêu chính là quản lý và lưu giữ phần tử trong bộ nhớ (RAM).
- **Stream:** Là đường ống tính toán (computation pipeline). Stream **không lưu trữ dữ liệu**, mà lấy dữ liệu từ nguồn, đi qua các phép biến đổi theo nhu cầu (on-demand) và trả ra kết quả.
- **Không làm thay đổi nguồn gốc (Non-mutating):** Các thao tác trên Stream không tự ý sửa đổi cấu trúc dữ liệu của `Collection` nguồn, mà tạo ra kết quả mới (trừ khi bạn cố tình mutate đối tượng bên trong lambda — điều không được khuyến khích).
- **Lặp nội bộ (Internal Iteration):** Với `Collection`, bạn tự điều khiển vòng lặp `for` ở bên ngoài (external iteration). Với Stream, thư viện tự quản lý việc duyệt phần tử ở bên trong (internal iteration), giúp JVM dễ dàng tối ưu hoặc chia nhỏ dữ liệu chạy đa luồng (`parallelStream()`).

---

## 4. Lazy Evaluation (Thực thi lười biếng)

Các thao tác trung gian (như `filter()`, `map()`) đều có tính chất **lazy (chưa thực thi ngay)**. Khi gọi chúng, JVM chỉ ghi nhận cấu trúc pipeline (tạo các stage liên kết với nhau) chứ chưa xử lý bất kỳ phần tử nào.

Pipeline chỉ thực sự chạy khi gặp một **thao tác kết thúc (terminal operation)** như `count()`, `toList()`, hoặc `findFirst()`:

```java
Stream<String> stream = list.stream().filter(s -> {
    System.out.println("Đang lọc: " + s);
    return s.startsWith("A");
});
// Tại dòng này, chưa có dòng log nào được in ra vì chưa có terminal operation.

long count = stream.count();
// Chỉ khi gọi count(), pipeline mới bắt đầu kéo từng phần tử qua bộ lọc filter.
```

Nhờ lazy evaluation, JVM có thể tối ưu theo chiều dọc (loop fusion) và dừng sớm ngay khi thỏa điều kiện ngắt mạch (short-circuiting), không lãng phí CPU xử lý các phần tử dư thừa.

---

## 5. Chỉ được tiêu thụ một lần (Consumable)

Một `Stream` chỉ được sử dụng cho **duy nhất một lần kích hoạt terminal operation**. Sau khi terminal operation hoàn tất (hoặc ngay cả khi một intermediate operation đã gắn vào nhánh trước đó), stream cũ được xem là đã đóng.

```java
Stream<String> stream = list.stream();

// Lần 1: hợp lệ
stream.forEach(System.out::println);

// Lần 2: tái sử dụng biến stream đã đóng -> ném IllegalStateException
long size = stream.count(); // Lỗi: "stream has already been operated upon or closed"
```

Khi cần duyệt lại dữ liệu với các phép tính khác, bạn phải khởi tạo lại stream mới từ nguồn dữ liệu gốc (ví dụ `list.stream()`).

---

## 6. Các cách khởi tạo Stream (Source Generation)

Ngoài `collection.stream()`, JDK cung cấp nhiều nguồn khởi tạo linh hoạt:

- **Từ mảng tĩnh:** `Arrays.stream(myArray)`
- **Từ các phần tử rời rạc:** `Stream.of("A", "B", "C")`, hoặc `Stream.ofNullable(nullableObj)` (Java 9 — tránh phải check null thủ công trước khi tạo stream).
- **Stream vô hạn (Infinite Stream):**
  - `Stream.generate(Math::random)` (dùng `Supplier`).
  - `Stream.iterate(1, n -> n + 1)` (dùng `UnaryOperator`).
  - `[Java 9]` `Stream.iterate(1, n -> n < 100, n -> n + 2)` (tích hợp điều kiện dừng giống vòng lặp `for`, an toàn hơn bản 2 tham số).
  - *(Lưu ý: Với stream không giới hạn, luôn kết hợp thao tác ngắt mạch như `.limit(n)` để tránh vòng lặp vô tận hoặc tràn bộ nhớ).*
- **Primitive Stream:** Luôn ưu tiên `IntStream.range(1, 100)`, `LongStream`, `DoubleStream` khi làm việc với số nguyên thủy để tránh chi phí autoboxing/unboxing của `Stream<Integer>`.

---

## 7. Tiến hóa của Stream API (Java 9 đến Java 24 / 25 LTS)

Stream API không dừng lại ở Java 8 mà liên tục được hoàn thiện qua các phiên bản LTS:

| Phiên bản | Tính năng nổi bật | Ý nghĩa thực tế |
| :--- | :--- | :--- |
| **Java 9** | `takeWhile`, `dropWhile`, `ofNullable`, `iterate(seed, hasNext, next)` | Cắt dữ liệu theo điều kiện trên nguồn có thứ tự; xử lý `null` gọn gàng. |
| **Java 12** | `Collectors.teeing(c1, c2, merger)` | Chạy 2 collector song song trong 1 lần duyệt duy nhất rồi gộp kết quả. |
| **Java 16** | `Stream.toList()`, `mapMulti()` | `toList()` ngắn gọn, trả về `List` bất biến; `mapMulti()` giảm cấp phát `Stream` con so với `flatMap`. |
| **Java 24 / 25 LTS** | **Stream Gatherers (`Stream.gather(Gatherer)`, JEP 485)** | Cho phép mở rộng thao tác **trung gian** tùy biến (custom intermediate operations) thay vì bị giới hạn ở các hàm có sẵn. |

### Điểm nhấn Java 24/25 LTS: Stream Gatherers (JEP 485)
Trước JDK 24, bạn có thể tự viết thao tác kết thúc bằng `Collector`, nhưng **không có API chuẩn để tự viết thao tác trung gian** (ví dụ: chia cửa sổ trượt 3 phần tử, nhóm batch cố định, tính tổng tích lũy theo trạng thái). Từ **Java 24 (chính thức ở JEP 485, có mặt đầy đủ trên Java 25 LTS)**, phương thức `Stream.gather(Gatherer)` cùng lớp tiện ích `java.util.stream.Gatherers` giải quyết triệt để khoảng trống này:

```java
import java.util.List;
import java.util.stream.Gatherers;
import java.util.stream.Stream;

// Chia luồng dữ liệu thành các batch cố định kích thước 3
List<List<Integer>> batches = Stream.of(1, 2, 3, 4, 5, 6, 7)
    .gather(Gatherers.windowFixed(3))
    .toList();
// Kết quả: [[1, 2, 3], [4, 5, 6], [7]]

// Cửa sổ trượt (sliding window) kích thước 2: [[1, 2], [2, 3], [3, 4]]
List<List<Integer>> windows = Stream.of(1, 2, 3, 4)
    .gather(Gatherers.windowSliding(2))
    .toList();
```

Ngoài `windowFixed` và `windowSliding`, `Gatherers` còn có sẵn `fold`, `scan`, và `mapConcurrent(maxConcurrency, mapper)` (xử lý song song có kiểm soát bằng Virtual Threads).

---

## 8. Time & Space Complexity (Stream vs For-loop)

- **Time Complexity:**
  - Với tập dữ liệu nhỏ (vài trăm đến vài nghìn phần tử) và logic tính toán rất nhẹ, vòng lặp `for` truyền thống thường nhanh hơn Stream tuần tự khoảng 1.5–3 lần do Stream có chi phí khởi tạo các node trong pipeline và gọi hàm qua `invokedynamic`/lambda.
  - Với tập dữ liệu rất lớn và tác vụ CPU-bound nặng, `parallelStream()` có thể cải thiện đáng kể thời gian chạy trên CPU đa nhân (nhưng phải cân nhắc chi phí chia tách dữ liệu qua `Spliterator` và đồng bộ `ForkJoinPool.commonPool()`).
- **Space Complexity:**
  - Các thao tác stateless (`filter`, `map`) chỉ cần `O(1)` bộ nhớ trung gian.
  - Các thao tác stateful (`sorted`, `distinct`) cần `O(N)` bộ nhớ đệm.
  - Trong các vòng lặp cực nhạy về độ trễ (hot-path low-latency hoặc game loop 60 FPS), hạn chế tạo nhiều pipeline object mỗi khung hình để giảm áp lực cho Garbage Collector.

---

## 9. Interview Questions

**1. [Basic] Trong Java, Stream là gì và khác biệt cơ bản nào giữa Stream với Collections (`List`, `Set`)?**
- **Mục đích của câu hỏi:** Kiểm tra sự phân biệt rạch ròi giữa cấu trúc lưu trữ dữ liệu và đường ống tính toán.
- **Giải thích / Trả lời:** `Collection` là cấu trúc dữ liệu dùng để lưu trữ và quản lý phần tử trong bộ nhớ (RAM), sử dụng vòng lặp bên ngoài (external iteration) và cho phép duyệt lại nhiều lần. Ngược lại, `Stream` là đường ống tính toán (computation pipeline), không lưu trữ dữ liệu, dùng vòng lặp nội bộ (internal iteration), thực thi lười biếng (lazy evaluation) và chỉ được tiêu thụ một lần duy nhất.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời rằng "Stream là một loại List mới hoặc phiên bản nâng cấp của Collection để chứa dữ liệu nhanh hơn".
- **Điểm cộng (Bonus / How to impress):** Chỉ ra mối liên hệ với `Spliterator` — cơ chế giúp Stream có thể thực thi lười theo từng phần tử và tự động tách dữ liệu cho `parallelStream()`.

**2. [Deep] Cơ chế Lazy Evaluation của Stream giúp tối ưu hiệu năng và bộ nhớ như thế nào?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về cơ chế thực thi pipeline (loop fusion và short-circuiting) dưới tầng JVM.
- **Giải thích / Trả lời:** Nhờ trì hoãn thực thi đến khi gặp terminal operation, Stream xử lý phần tử theo **chiều dọc (vertical execution / loop fusion)** thay vì tạo nhiều danh sách trung gian sau mỗi bước `filter` hay `map`. Nếu dùng `.filter(...).map(...).findFirst()` trên 1 triệu phần tử và phần tử đầu tiên đã thỏa mãn, pipeline sẽ ngắt mạch (short-circuit) ngay lập tức và bỏ qua 999.999 phần tử còn lại.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng gọi `.filter()` sẽ duyệt toàn bộ mảng tạo ra một mảng mới, rồi `.map()` lại duyệt mảng mới đó một lần nữa.
- **Điểm cộng (Bonus / How to impress):** Lưu ý ngoại lệ: các thao tác **stateful** như `.sorted()` hoặc `.distinct()` phá vỡ luồng xử lý từng phần tử vì phải nạp dữ liệu vào bộ đệm trước khi đẩy sang bước kế tiếp.

**3. [Gotcha] Đoạn code sau có biên dịch và chạy bình thường không?**
```java
Stream<String> s = list.stream();
s.filter(x -> x.length() > 3);
s.map(String::toUpperCase);
long n = s.count();
```
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về tính consumable và immutability của đối tượng `Stream`.
- **Giải thích / Trả lời:** Code biên dịch thành công nhưng sẽ **ném `IllegalStateException` tại dòng `s.map(...)`** với thông báo stream đã được thao tác hoặc đóng. Mỗi thao tác trung gian trả về một instance `Stream` mới bọc lấy stage trước và đánh dấu stage `s` ban đầu đã được liên kết (linked/consumed).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng chỉ terminal operation mới làm `s` không dùng lại được, còn gọi liên tiếp hai intermediate operation trên cùng biến `s` thì vẫn hợp lệ.
- **Điểm cộng (Bonus / How to impress):** Giải thích cách sửa chuẩn là method chaining (`list.stream().filter(...).map(...).count()`) và giải thích cờ trạng thái `linkedOrConsumed` trong lớp nội bộ `AbstractPipeline` của OpenJDK.

**4. [Performance] Tại sao với mảng số nguyên lớn, lập trình viên được khuyên dùng `IntStream` thay vì `Stream<Integer>`?**
- **Mục đích của câu hỏi:** Kiểm tra nhận thức về Heap allocation, autoboxing overhead và áp lực Garbage Collector.
- **Giải thích / Trả lời:** `Stream<Integer>` làm việc với kiểu tham chiếu (wrapper class `Integer`), gây ra chi phí boxing/unboxing liên tục ở mỗi phần tử và phân mảnh bộ nhớ trên Heap (mỗi `Integer` tốn 16 bytes trên HotSpot 64-bit với CompressedOops thay vì 4 bytes như `int`). `IntStream` xử lý trực tiếp trên giá trị nguyên thủy `int`, loại bỏ hoàn toàn rác object trung gian và hỗ trợ sẵn các hàm thống kê như `sum()`, `average()`, `summaryStatistics()`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói chung chung "IntStream chạy nhanh hơn" mà không chỉ ra nguyên nhân là chi phí boxing/unboxing và Heap overhead.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới cải thiện CPU cache locality khi làm việc với mảng `int[]` liên tiếp so với mảng con trỏ `Integer[]` (pointer chasing).

**5. [System Design / Modern Java] Trước Java 24, nếu cần chia một Stream thành các cửa sổ trượt (sliding windows) hoặc batch cố định, bạn gặp khó khăn gì và Stream Gatherers (JEP 485) giải quyết ra sao?**
- **Mục đích của câu hỏi:** Đánh giá khả năng cập nhật các tính năng Java 21–25 LTS và thiết kế pipeline tùy biến.
- **Giải thích / Trả lời:** Trước Java 24, `Collector` chỉ mở rộng được cho **terminal operation**, còn bộ thao tác **trung gian** của `Stream` bị cố định ở tập hàm dựng sẵn (`map`, `filter`, `flatMap`, ...). Để chia window/batch ở giữa pipeline mà vẫn giữ tính lazy/streaming, lập trình viên phải viết `Spliterator` rất phức tạp hoặc collect hết vào `List` trước (mất tính lazy, không chạy được với infinite stream). **Stream Gatherers (`Stream.gather()`, JEP 485 — Java 24/25 LTS)** cung cấp mô hình mở rộng thao tác trung gian hoàn chỉnh gồm `initializer`, `integrator`, `combiner`, `finisher`, kèm sẵn `Gatherers.windowFixed`, `windowSliding`, `fold`, `scan`, `mapConcurrent`.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn `Stream.gather()` là một dạng `Collector` mới dùng ở cuối đường ống thay vì thao tác trung gian.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra sự khác biệt giữa `Gatherers.mapConcurrent` (dùng Virtual Threads để giữ thứ tự phần tử và hỗ trợ hủy tác vụ dư thừa khi downstream short-circuit) với `parallelStream()` (dùng `ForkJoinPool` cho CPU-bound).

---

## 10. Exercises

- **Basic:** Cho `List<String> list = Arrays.asList("alpha", "beta", "gamma", "delta");`. Viết pipeline lọc bỏ chuỗi `"beta"`, chuyển phần còn lại sang chữ in hoa và thu thập bằng `toList()` (Java 16+).
- **Implementation (Consumable Trap & Fix):** Tách riêng biến `Stream<String> str = list.stream();`, gọi `str.forEach(System.out::println)` hai lần liên tiếp để quan sát `IllegalStateException`. Sau đó sửa lại bằng cách tạo `Supplier<Stream<String>> streamSupplier = list::stream;` và giải thích tại sao cách này an toàn.
- **Modern Java (JEP 485):** Nếu sử dụng JDK 24/25, hãy tạo một `Stream` vô hạn `Stream.iterate(1, n -> n + 1)` và kết hợp `.gather(Gatherers.windowFixed(4)).limit(3).toList()` để kiểm chứng tính lazy của Gatherers ngay cả trên infinite stream.
- **Performance Benchmarking (JMH):** Đo hiệu năng cộng tổng 10 triệu số nguyên giữa vòng lặp `for`, `Stream<Integer>` và `IntStream`. Lưu ý **không** dùng `System.currentTimeMillis()` đơn thuần vì dễ sai lệch do JIT warm-up, Dead Code Elimination (DCE) và autoboxing noise; hãy dùng **JMH (Java Microbenchmark Harness)** để có số liệu chính xác.

---

## 11. References & Cross References

- **See Also:** [114-Intermediate-Operations.md](114-Intermediate-Operations.md), [115-Terminal-Operations.md](115-Terminal-Operations.md), [116-Collectors.md](116-Collectors.md), [117-Custom-Collectors.md](117-Custom-Collectors.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:**
  - [Package java.util.stream (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)
  - [JEP 485: Stream Gatherers (OpenJDK)](https://openjdk.org/jeps/485)
