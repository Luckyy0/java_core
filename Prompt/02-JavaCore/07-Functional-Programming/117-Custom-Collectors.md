```yaml
Difficulty: Expert
Prerequisites:
  - 116-Collectors
  - 119-Parallel-Streams (Khái niệm cơ bản)
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: Medium (Phỏng vấn Senior/Architect về mở rộng Stream API)
Production Importance: Medium (Dùng khi cần cấu trúc gom nhóm đặc thù hoặc tối ưu hóa cực cao)
Java Version:
  - Java 8 (Collector<T, A, R>)
  - Java 24 / Java 25 LTS (So sánh với Gatherer<T, A, R> - JEP 485)
```

# 117 - Tự xây dựng Collector (Custom Collectors) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Lớp `Collectors` cung cấp sẵn hàng chục bộ thu thập tiêu chuẩn, đủ dùng cho đa số tác vụ. Tuy nhiên, trong các bài toán đặc thù — chẳng hạn vừa muốn gom phần tử vào một cấu trúc dữ liệu bên thứ ba (như Guava `ImmutableList`), vừa muốn cấp phát dung lượng chính xác ngay từ đầu, hoặc tính đồng thời nhiều chỉ số thống kê trong một lần duyệt mà `teeing` chưa đáp ứng gọn — bạn cần tự triển khai giao diện **`java.util.stream.Collector<T, A, R>`**.

Kết thúc bài học này, bạn sẽ nắm vững kiến trúc 5 thành phần của `Collector`, cách tạo nhanh qua `Collector.of()`, cách JVM chia tách và hợp nhất trong `parallelStream()`, cũng như biết phân biệt rạch ròi khi nào nên viết **Custom `Collector`** (thao tác kết thúc) và khi nào nên viết **Custom `Gatherer`** (thao tác trung gian từ Java 24/25 LTS).

---

## 2. Giải phẫu Interface `Collector<T, A, R>`

Một `Collector<T, A, R>` được định nghĩa bởi 3 tham số kiểu:
- **`T` (Input Element Type):** Kiểu phần tử đầu vào từ Stream (ví dụ: `String`).
- **`A` (Accumulator Type):** Kiểu của bộ chứa trung gian dùng trong quá trình tích lũy (ví dụ: `ArrayList<String>` hoặc `StringBuilder`).
- **`R` (Result Type):** Kiểu kết quả cuối cùng trả ra ngoài (có thể trùng hoặc khác với `A`, ví dụ `ImmutableList<String>` hoặc `String`).

Để hoạt động, `Collector` gồm 5 phương thức:

### 2.1. `supplier()` — Khởi tạo bộ chứa rỗng
- **Nhiệm vụ:** Trả về `Supplier<A>` tạo ra một vùng đệm rỗng mới. Khi chạy song song, mỗi worker thread (hoặc phân vùng) sẽ nhận một instance riêng từ `supplier()`.
- **Ví dụ:** `ArrayList::new`.

### 2.2. `accumulator()` — Tích lũy phần tử vào bộ chứa
- **Nhiệm vụ:** Trả về `BiConsumer<A, T>` nhận bộ chứa `A` và một phần tử `T`, thực hiện thêm/cập nhật `T` vào `A`.
- **Ví dụ:** `List::add`.

### 2.3. `combiner()` — Hợp nhất hai bộ chứa (cho Parallel Stream)
- **Nhiệm vụ:** Trả về `BinaryOperator<A>` gộp hai bộ chứa cục bộ `A` được sinh ra từ các luồng khác nhau thành một bộ chứa duy nhất.
- **Ví dụ:** `(left, right) -> { left.addAll(right); return left; }`.

### 2.4. `finisher()` — Chuyển đổi bộ chứa trung gian thành kết quả cuối
- **Nhiệm vụ:** Trả về `Function<A, R>` biến đổi kiểu `A` sang kiểu `R` cuối cùng (ví dụ: `StringBuilder::toString` hoặc `Collections::unmodifiableList`).
- Nếu `A` và `R` giống hệt nhau, có thể gắn cờ `IDENTITY_FINISH` để JVM bỏ qua bước gọi `finisher()`.

### 2.5. `characteristics()` — Khai báo đặc tính tối ưu cho JVM
Trả về `Set<Characteristics>` gồm tối đa 3 cờ:
- **`CONCURRENT`:** Cho biết hàm `accumulator` có thể được gọi đồng thời từ nhiều luồng trên **cùng một instance kết quả** `A` (chỉ an toàn nếu `A` là cấu trúc thread-safe như `ConcurrentHashMap`). Nếu gắn `CONCURRENT` mà không gắn `UNORDERED`, chỉ dùng đồng thời được khi nguồn dữ liệu vốn không có thứ tự.
- **`UNORDERED`:** Kết quả thu thập không phụ thuộc vào thứ tự xuất hiện của phần tử trong Stream gốc.
- **`IDENTITY_FINISH`:** Hàm `finisher` chính là phép đồng nhất (`Function.identity()`), giúp runtime ép kiểu trực tiếp từ `A` sang `R` mà không cần gọi hàm chuyển đổi.

---

## 3. Tạo Custom Collector nhanh với `Collector.of()`

Bạn không cần phải tạo một lớp `implements Collector` đầy đủ nếu logic ngắn gọn; hãy dùng static factory `Collector.of()`:

```java
// Ví dụ: Gom phần tử thành List bất biến có dự trù capacity hoặc bọc unmodifiableList
Collector<String, List<String>, List<String>> toCustomUnmodifiableList = Collector.of(
    // 1. Supplier: cấp phát List trung gian
    ArrayList::new,

    // 2. Accumulator: đưa phần tử vào List
    List::add,

    // 3. Combiner: gộp các List cục bộ khi chạy parallel
    (left, right) -> {
        left.addAll(right);
        return left;
    },

    // 4. Finisher: đóng gói thành List không thể sửa đổi
    Collections::unmodifiableList
    // Không truyền Characteristics.IDENTITY_FINISH vì ta cần bước finisher() chạy ở cuối
);

List<String> result = List.of("Java", "Core", "Stream")
    .stream()
    .collect(toCustomUnmodifiableList);
```

---

## 4. Custom `Collector` vs Custom `Gatherer` (Java 24 / Java 25 LTS — JEP 485)

Đây là phân định kiến trúc quan trọng trong Java hiện đại:

| Tiêu chí | Custom `Collector<T, A, R>` (Java 8+) | Custom `Gatherer<T, A, R>` (Java 24/25 LTS) |
| :--- | :--- | :--- |
| **Vị trí trong pipeline** | **Terminal operation** (`stream.collect(...)`) | **Intermediate operation** (`stream.gather(...)`) |
| **Đầu ra** | Một kết quả cuối cùng duy nhất `R` (thu gọn toàn bộ stream) | Một `Stream<R>` mới (0, 1 hoặc nhiều phần tử theo thời gian thực) |
| **Hỗ trợ ngắt mạch sớm** | Không trực tiếp (xử lý toàn bộ stream tới cuối) | Có (`Downstream.isRejecting()` hỗ trợ short-circuiting và infinite stream) |
| **Khi nào dùng?** | Đóng gói thành `Map`/`List`/struct tổng kết cuối pipeline | Tạo thao tác biến đổi trung gian mới (batching, sliding window, deduplicate theo tiêu chí tùy chỉnh, giữ trạng thái trên dòng chảy) |

---

## 5. Execution Flow (Luồng chạy tuần tự và song song)

- **Trên `stream()` (Sequential):** `supplier()` được gọi đúng 1 lần; toàn bộ phần tử đi qua `accumulator()`; `combiner()` không bao giờ được gọi; cuối cùng gọi `finisher()` (nếu không có `IDENTITY_FINISH`).
- **Trên `parallelStream()` (không có cờ `CONCURRENT`):** Dữ liệu được `Spliterator` chia thành nhiều phân vùng. Mỗi nhánh gọi `supplier()` tạo túi riêng và tích lũy bằng `accumulator()` (không cần lock). Khi các nhánh hoàn tất, `combiner()` được gọi nhiều lần theo cây nhị phân để hợp nhất thành một kết quả duy nhất trước khi qua `finisher()`.

---

## 6. Time & Space Complexity

- **Time Complexity:** `O(N)` nếu `accumulator()` và `combiner()` không làm các thao tác đắt đỏ như sao chép lại toàn bộ mảng lớn bên trong `combiner`. (Lưu ý: với cấu trúc mảng `ArrayList`, `left.addAll(right)` trong `combiner` chỉ sao chép phần tử ở cấp độ cây hợp nhất nên vẫn đạt hiệu năng rất tốt).
- **Space Complexity:** Có thể tối ưu bằng cách dự trù sức chứa ban đầu trong `supplier()` (ví dụ `() -> new ArrayList<>(10_000)`) để giảm số lần cấp phát lại mảng khi biết trước quy mô dữ liệu.

---

## 7. Interview Questions

**1. [Kiến trúc] Giải thích ý nghĩa 3 tham số generic `<T, A, R>` trong `Collector<T, A, R>`. Tại sao cần tách `A` (Accumulator) và `R` (Result)?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về thiết kế trừu tượng của Mutable Reduction.
- **Giải thích / Trả lời:** `T` là kiểu phần tử đầu vào, `A` là kiểu bộ chứa trung gian khả biến (mutable buffer) dùng để tích lũy hiệu quả, còn `R` là kiểu kết quả cuối cùng trả cho người dùng. Phải tách `A` và `R` vì cấu trúc tối ưu để ghi dữ liệu thường khác với cấu trúc an toàn/bất biến cần trả ra — ví dụ `Collectors.joining()` dùng `A = StringBuilder` để append trong `O(N)` nhưng trả về `R = String` (immutable) thông qua hàm `finisher()`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng `A` và `R` bắt buộc phải cùng một kiểu dữ liệu.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới việc JDK dùng kiểu `Collector.of` với wildcard nội bộ hoặc ẩn kiểu `A` thành `?` (`Collector<String, ?, String>`) trong chữ ký public API để giấu chi tiết cài đặt bộ đệm bên trong.

**2. [Mã nguồn] Cờ `Characteristics.IDENTITY_FINISH` có tác dụng gì và nếu gắn nhầm khi `A != R` thì chuyện gì xảy ra?**
- **Mục đích của câu hỏi:** Đánh giá kiến thức sâu về tối ưu hóa runtime và bẫy ép kiểu trong `Collector`.
- **Giải thích / Trả lời:** `IDENTITY_FINISH` báo cho `Stream.collect()` biết rằng đối tượng `A` có thể ép kiểu trực tiếp thành `R` mà không cần gọi hàm `finisher()`. Khi đó `Stream` bỏ qua bước chuyển đổi cuối để tiết kiệm chi phí gọi hàm. Nếu gắn nhầm `IDENTITY_FINISH` trong khi `A` không phải subtype của `R` (ví dụ `A` là `ArrayList` còn `R` là `ImmutableList`), chương trình sẽ văng `ClassCastException` ngay tại runtime khi trả kết quả!
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `IDENTITY_FINISH` bắt buộc `A` phải là kiểu bất biến.
- **Điểm cộng (Bonus / How to impress):** Liên hệ tới `Collectors.toList()`: `toList()` có cờ `IDENTITY_FINISH` (trả thẳng `ArrayList`), còn `Collectors.toUnmodifiableList()` **không** có cờ này vì `finisher` cần chuyển đổi `ArrayList` sang `List.of(list.toArray())`.

**3. [Concurrency] Chuyện gì xảy ra nếu viết một Custom Collector nhưng bỏ trống `combiner` (ném `UnsupportedOperationException`)?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng lường trước rủi ro khi code chuyển từ tuần tự sang song song.
- **Giải thích / Trả lời:** Trên `stream()` tuần tự, `combiner()` không được gọi nên code vẫn chạy bình thường và lỗi bị che giấu. Ngay khi người dùng hoặc code gọi hàm chuyển sang `parallelStream()`, `ForkJoinPool` sẽ gọi `combiner()` để hợp nhất kết quả từ các luồng worker và chương trình sẽ crash với `UnsupportedOperationException`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `combiner()` luôn được gọi ngay cả trên stream đơn luồng, hoặc nghĩ rằng chỉ cần viết cho xong `stream()` tuần tự là đủ.
- **Điểm cộng (Bonus / How to impress):** Giải thích trường hợp ngoại lệ duy nhất mà `combiner()` không được gọi ngay cả khi chạy song song: khi Collector khai báo cờ `Characteristics.CONCURRENT` (và nguồn dữ liệu `UNORDERED` hoặc collector cũng `UNORDERED`), tất cả worker cùng đẩy thẳng vào một accumulator thread-safe duy nhất.

**4. [Concurrency] Khi gắn cờ `Characteristics.CONCURRENT`, tại sao dùng `ArrayList` làm `supplier()` lại gây hỏng dữ liệu?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thread-safety trong thiết kế Collector.
- **Giải thích / Trả lời:** Cờ `CONCURRENT` yêu cầu `Stream` chỉ gọi `supplier()` một lần và cho nhiều luồng gọi `accumulator()` đồng thời vào **cùng một đối tượng `A`**. `ArrayList` không thread-safe: khi nhiều luồng gọi `list.add()` cùng lúc sẽ dẫn tới mất phần tử, ghi đè chỉ mục `size++`, hoặc ném `ArrayIndexOutOfBoundsException`. Muốn dùng `CONCURRENT`, `A` bắt buộc phải thread-safe (như `ConcurrentHashMap` trong `Collectors.groupingByConcurrent`).
- **Sai lầm hay gặp (Điểm trừ):** Gắn cờ `CONCURRENT` với suy nghĩ rằng "cờ này sẽ tự động bảo vệ thread-safety cho Collector của tôi".
- **Điểm cộng (Bonus / How to impress):** Giải thích điều kiện đủ để `CONCURRENT` thực sự chạy đồng thời trên tập dữ liệu có thứ tự (như `List`): phải gắn kèm cả cờ `Characteristics.UNORDERED`, nếu không JDK vẫn xử lý tuần tự để giữ encounter order.

**5. [Modern Java] Khi nào nên tự viết Custom `Collector` và khi nào nên dùng `Gatherer` (Java 24/25 LTS)?**
- **Mục đích của câu hỏi:** Đánh giá năng lực chọn đúng điểm mở rộng trong Stream API hiện đại.
- **Giải thích / Trả lời:** Chọn **Custom `Collector`** khi mục tiêu là bước **kết thúc** để thu gọn toàn bộ luồng dữ liệu thành một giá trị hoặc cấu trúc dữ liệu tổng kết cuối cùng (ví dụ custom `Map`, thư viện Guava/Vavr collection, hoặc đối tượng thống kê đa trường). Chọn **`Gatherer` (JEP 485)** khi muốn tạo một **thao tác trung gian** có thể tái sử dụng giữa đường ống, tiếp tục chain `.filter()`, `.map()`, `.limit()` phía sau, hoặc cần hỗ trợ short-circuiting trên stream vô hạn (như sliding window, deduplicate theo key).
- **Sai lầm hay gặp (Điểm trừ):** Viết một Custom `Collector` trả về `List` rồi lại gọi `.stream()` lần nữa để nối chuỗi xử lý tiếp theo, phá vỡ tính lazy một lượt của pipeline.
- **Điểm cộng (Bonus / How to impress):** Nêu ví dụ cụ thể: bài toán "distinct theo thuộc tính `User::email` nhưng giữ tính lazy để dùng chung với `.limit(5)` trên 1 triệu record" trước đây gần như không thể làm sạch bằng `Collector`, nhưng làm rất gọn bằng `Gatherer`.

---

## 8. Exercises

- **Basic:** Dùng `Collector.of()` xây dựng một Collector mô phỏng `Collectors.joining(", ")` (dùng `StringJoiner` làm accumulator `A` với delimiter `", "` để xử lý chính xác ở cả chế độ song song!).
- **Implementation:** Tạo lớp `Student(String name, long fee)` và `record TuitionSummary(Set<String> studentNames, long totalFee) {}`. Tự viết một `Collector<Student, ?, TuitionSummary>` để trong **một lần duyệt duy nhất** vừa thu thập tên vào `Set<String>` vừa cộng dồn tổng học phí `totalFee`, đảm bảo hoạt động chính xác trên cả `stream()` và `parallelStream()`.
- **Research (JDK Source):** Xem mã nguồn cài đặt của `Collectors.toList()` và `Collectors.groupingByConcurrent()` trong OpenJDK để quan sát cách tác giả kết hợp `CollectorImpl` với các cờ `Characteristics`.

---

## 9. References & Cross References

- **See Also:** [116-Collectors.md](116-Collectors.md), [119-Parallel-Streams.md](119-Parallel-Streams.md).
- **Prerequisites:** [116-Collectors.md](116-Collectors.md).
- **Official Documentation:**
  - [Interface Collector (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collector.html)
  - [JEP 485: Stream Gatherers](https://openjdk.org/jeps/485)
