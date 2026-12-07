```yaml
Difficulty: Medium
Prerequisites:
  - 113-Stream-API
  - 114-Intermediate-Operations
  - 112-Optional
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Extreme (Kích hoạt và thu kết quả từ Stream Pipeline)
Java Version:
  - Java 8
  - Java 16 (Stream.toList())
```

# 115 - Thao tác kết thúc (Terminal Operations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Nếu các thao tác trung gian (intermediate operations) chỉ mô tả cấu trúc xử lý, thì **thao tác kết thúc (terminal operation)** chính là lệnh kích hoạt toàn bộ pipeline thực thi. Không có terminal operation, không có dữ liệu nào đi qua đường ống và không một lambda trung gian nào được chạy.

Khi terminal operation hoàn tất, pipeline bị đóng vĩnh viễn (không thể tái sử dụng) và trả về kết quả cuối cùng (giá trị đơn lẻ, `Optional`, `Collection`, hoặc `void`). Kết thúc bài học này, bạn sẽ nắm vững toàn bộ 5 nhóm terminal operations: Matching, Finding, Consuming, Reduction và Collecting (bao gồm `Stream.toList()` từ Java 16).

---

## 2. Nhóm 1: Kiểm tra điều kiện ngắn mạch (Matching — Short-Circuiting)

Nhóm này trả về `boolean` và có khả năng **ngắt mạch (short-circuit)** ngay khi xác định chắc chắn kết quả mà không cần duyệt hết toàn bộ phần tử:

- **`anyMatch(Predicate)`:** Trả về `true` ngay lập tức nếu có ít nhất một phần tử thỏa mãn điều kiện.
- **`allMatch(Predicate)`:** Trả về `false` ngay lập tức nếu gặp phần tử đầu tiên không thỏa điều kiện (trả về `true` trên stream rỗng theo logic toán học vacuous truth).
- **`noneMatch(Predicate)`:** Trả về `false` ngay lập tức nếu gặp bất kỳ phần tử nào thỏa điều kiện.

```java
boolean isAllVip = users.stream().allMatch(User::isVip);
```

---

## 3. Nhóm 2: Tìm kiếm (Finding — Short-Circuiting)

Tương tự nhóm Match, nhóm Finding dừng ngay khi tìm thấy phần tử phù hợp. Vì Stream có thể rỗng, kết quả được bọc trong `Optional<T>`:

- **`findFirst()`:** Trả về phần tử đầu tiên theo thứ tự duyệt (encounter order) của Stream.
- **`findAny()`:** Trả về một phần tử bất kỳ tìm được. Trong stream tuần tự thường giống `findFirst()`, nhưng trong `parallelStream()`, `findAny()` cho phép trả về ngay kết quả từ luồng worker tìm thấy trước mà không phải đồng bộ thứ tự đầu mảng.

---

## 4. Nhóm 3: Tiêu thụ phần tử (Consuming)

- **`forEach(Consumer)`:** Thực hiện hành động lên từng phần tử. Với `parallelStream()`, thứ tự thực thi không được đảm bảo.
- **`forEachOrdered(Consumer)`:** Bắt buộc thực hiện theo đúng thứ tự ban đầu của nguồn (nếu nguồn có thứ tự), ngay cả khi chạy với `parallelStream()`. Việc này làm giảm hiệu năng đa luồng do phải đồng bộ thứ tự đầu ra.

---

## 5. Nhóm 4: Tổng hợp thành một giá trị (Reduction)

Thao tác `reduce()` gộp toàn bộ phần tử trong Stream thành một giá trị duy nhất (như tính tổng, tính tích, tìm cực trị).

Dạng phổ biến của `reduce()` gồm 2 thành phần:
1. **Identity (Giá trị khởi đầu):** Phần tử trung hòa của phép toán (0 cho phép cộng, 1 cho phép nhân). Phải thỏa điều kiện `combiner.apply(identity, x) == x`.
2. **Accumulator (`BinaryOperator<T>`):** Hàm nhận giá trị tích lũy hiện tại và phần tử tiếp theo để tạo ra giá trị tích lũy mới.

```java
List<Integer> nums = List.of(1, 2, 3, 4);

// 0 là identity, (a, b) -> a + b (hoặc Integer::sum) là accumulator
int sum = nums.stream().reduce(0, Integer::sum); // Kết quả: 10
```

Các thao tác tiện ích khác thuộc nhóm reduction bao gồm: `count()`, `min(Comparator)`, `max(Comparator)`, và dạng `reduce(BinaryOperator)` không có identity (trả về `Optional<T>`).

---

## 6. Nhóm 5: Đóng gói thành cấu trúc dữ liệu (Collecting & `toList`)

Thay vì thu gọn thành một giá trị vô hướng, `collect()` gom các phần tử vào một cấu trúc dữ liệu (mutable reduction) như `List`, `Set`, `Map` thông qua `Collector`:

- **`collect(Collector)`:** Phiên bản tổng quát nhất (ví dụ `stream.collect(Collectors.toSet())`, chi tiết tại Bài 116).
- **`[Java 16]` `Stream.toList()`:** Phương thức terminal tiện lợi tạo danh sách trực tiếp từ Stream:
  ```java
  List<String> result = stream.toList();
  ```
  `Stream.toList()` trả về một **danh sách không thể sửa đổi (unmodifiable `List`)** nhưng **cho phép chứa phần tử `null`** (khác với `List.of()` và `Collectors.toUnmodifiableList()` vốn ném `NullPointerException` nếu gặp `null`). Ngoài ra, khi biết trước kích thước đầu vào (`SIZED`), `Stream.toList()` cấp phát mảng một lần chính xác kích thước nên hiệu quả bộ nhớ hơn `Collectors.toList()`.

---

## 7. Execution Flow (Vai trò kích hoạt pipeline)

Không có terminal operation, pipeline chỉ là một chuỗi đối tượng mô tả các bước biến đổi chưa được thực thi. Khi terminal operation được gọi:

1. JVM dựng một chuỗi `Sink` từ bước kết thúc ngược lên nguồn.
2. Nếu là các thao tác không ngắn mạch (`forEach`, `collect`, `reduce`), JVM duyệt qua toàn bộ `Spliterator`.
3. Nếu là thao tác ngắn mạch (`findFirst`, `anyMatch`, `limit`), vòng lặp kiểm tra cờ `cancellationRequested()` sau mỗi phần tử và dừng ngay khi có kết quả.

---

## 8. Time & Space Complexity

- **Time Complexity:**
  - Các hàm ngắn mạch (`findFirst`, `anyMatch`, `allMatch`) chạy trong khoảng `O(1)` (tốt nhất) đến `O(N)` (xấu nhất).
  - Các hàm duyệt toàn bộ (`reduce`, `forEach`, `collect`) có độ phức tạp `O(N)` (riêng `count()` từ Java 9+ có thể đạt `O(1)` nếu stream giữ đặc tính `SIZED` và không có các bước trung gian làm thay đổi số lượng phần tử như `filter`).
- **Space Complexity:**
  - `reduce()` thường chỉ tốn `O(1)` bộ nhớ phụ cho biến tích lũy.
  - `collect()` / `toList()` tốn `O(N)` bộ nhớ cho cấu trúc dữ liệu đầu ra.

---

## 9. Interview Questions

**1. [Kiến trúc] Làm thế nào để phân biệt nhanh một phương thức của Stream là Intermediate hay Terminal Operation?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng đọc hiểu API và tư duy cấu trúc pipeline.
- **Giải thích / Trả lời:** Cách trực quan nhất là nhìn vào **kiểu trả về (return type)** và hành vi thực thi: thao tác trung gian (intermediate) **luôn trả về `Stream<T>`** (hoặc `IntStream`/`LongStream`/`DoubleStream`) và luôn thực thi lười (eager không xảy ra). Thao tác kết thúc (terminal) **không trả về Stream** mà trả về kết quả cụ thể (`boolean`, `long`, `Optional`, `List`, `void`, ...) và kích hoạt toàn bộ pipeline chạy ngay lập tức.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm `peek(Consumer)` là terminal operation vì thấy giống `forEach(Consumer)`.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới việc một số terminal operation như `count()` trên `SIZED` stream ở Java 9+ có thể tối ưu chạy `O(1)` mà không kích hoạt lại `peek()` phía trước.

**2. [Concurrency] Điểm khác biệt giữa `findFirst()` và `findAny()` là gì?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về xử lý song song và ràng buộc thứ tự trong `parallelStream()`.
- **Giải thích / Trả lời:** Trên stream tuần tự, cả hai đều có xu hướng trả về phần tử đầu tiên. Nhưng trên `parallelStream()`, `findFirst()` bắt buộc các luồng phải phối hợp bảo toàn encounter order để đảm bảo kết quả đúng là phần tử đứng đầu mảng gốc, gây chi phí đồng bộ cao. Ngược lại, `findAny()` cho phép trả về phần tử đầu tiên mà bất kỳ luồng worker nào tìm thấy, nhanh hơn rõ rệt khi chạy song song.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `findAny()` chọn ngẫu nhiên (random) một phần tử mỗi lần chạy như thuật toán xác suất.
- **Điểm cộng (Bonus / How to impress):** Nêu rõ trên `parallelStream()`, nếu muốn tốc độ tối đa và nguồn dữ liệu vốn không quan trọng thứ tự (hoặc gọi `.unordered()` trước), kết hợp `.unordered().findFirst()` hay `findAny()` giúp bỏ được chi phí giữ thứ tự.

**3. [Thực chiến] Tại sao `min()` và `max()` của Stream lại trả về `Optional<T>` thay vì trả về trực tiếp `T` hoặc `null`?**
- **Mục đích của câu hỏi:** Hiểu về thiết kế an toàn null và xử lý tập dữ liệu rỗng.
- **Giải thích / Trả lời:** Một Stream rất dễ rơi vào trạng thái rỗng (ví dụ sau bước `filter()`). Việc trả về `Optional<T>` giúp biểu diễn tường minh hai khả năng "có giá trị cực trị" và "không có phần tử nào", tránh trả về giá trị mặc định gây hiểu nhầm (như `0` hoặc `Integer.MIN_VALUE`) hoặc lỗi `NullPointerException` ngầm định, đồng thời buộc caller xử lý trường hợp rỗng qua `orElse()`, `orElseThrow()`, hoặc `ifPresent()`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng chỉ dùng `Optional` cho đẹp API mà không nhận ra ranh giới giữa phần tử giá trị `null` hợp lệ và tập rỗng.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra bẫy: nếu Stream chứa chính giá trị `null` ở vị trí cực đại (theo một `Comparator.nullsLast()`), `Optional.ofNullable` sẽ coi `null` như không có giá trị và gây `NullPointerException` trong nội bộ `Optional.of(res)` của `min`/`max`!

**4. [Gotcha] Sự khác biệt giữa `stream.toList()` (Java 16), `Collectors.toList()` và `Collectors.toUnmodifiableList()` (Java 10) là gì?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực tế về mutability và null handling trong Java 10–21+.
- **Giải thích / Trả lời:**
  - `Collectors.toList()` (Java 8): Trả về `List` có thể thay đổi (`ArrayList`), cho phép chứa `null`, nhưng không cam kết chính xác tính mutable/immutable trong đặc tả Javadoc tương lai.
  - `Collectors.toUnmodifiableList()` (Java 10): Trả về `List` bất biến, **từ chối `null`** (ném `NullPointerException`).
  - `Stream.toList()` (Java 16): Trả về `List` bất biến (không gọi được `add`/`set`/`sort`), **nhưng cho phép chứa phần tử `null`**, đồng thời tối ưu cấp phát bộ nhớ khi Stream có cờ `SIZED`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `Stream.toList()` và `Collectors.toList()` đều trả về `ArrayList` có thể gọi `.add()`, hoặc tưởng `Stream.toList()` cấm `null` giống `List.of()`.
- **Điểm cộng (Bonus / How to impress):** Phân biệt kiểu `List` trả về phía dưới: `Stream.toList()` dùng `Collections.unmodifiableList(new ArrayList<>(...))` nếu phát hiện có `null` hoặc `ImmutableCollections` tối ưu khi không cần, trong khi `List.copyOf` / `toUnmodifiableList` cấm `null` hoàn toàn.

**5. [Deep] Khi dùng `reduce(identity, accumulator, combiner)` với `parallelStream()`, tham số `identity` và `combiner` phải thỏa mãn điều kiện toán học nào để không ra kết quả sai?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức toán học và concurrency safety của phép reduce song song.
- **Giải thích / Trả lời:** Thứ nhất, `identity` phải là **phần tử đơn vị** của phép toán kết hợp (`combiner.apply(identity, x)` phải bằng `x` với mọi `x`). Nếu truyền sai (ví dụ `reduce(100, Integer::sum)` để cộng thêm 100 một lần), trên `parallelStream()` mỗi phân vùng con đều dùng `100` làm giá trị khởi đầu nên kết quả bị cộng thêm nhiều lần `100`! Thứ hai, `accumulator` và `combiner` phải có tính **kết hợp (associative)** và tương thích với nhau.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `reduce` 2 tham số với giá trị ban đầu khác 0 cho phép cộng (như `reduce(10, Integer::sum)`), chạy tuần tự thấy đúng nhưng chuyển sang `parallelStream()` bị sai lệch dữ liệu.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra ứng dụng của biến thể 3 tham số `U reduce(U identity, BiFunction<U, ? super T, U> accumulator, BinaryOperator<U> combiner)` khi kiểu tích lũy `U` khác kiểu phần tử `T` (ví dụ cộng tổng độ dài chuỗi từ `Stream<String>` về `Integer`).

---

## 10. Exercises

- **Basic:** Cho danh sách số nguyên `List<Integer>`. Viết pipeline kiểm tra bằng `anyMatch` xem có số nào chia hết cho 5 không và đếm số lượng số chẵn.
- **Implementation (`reduce` nâng cao):** Cho `List<String> words = List.of("Java", "Stream", "API");`. Hãy dùng `reduce((a, b) -> a + ", " + b)` để nối thành chuỗi `"Java, Stream, API"` (xử lý `Optional<String>` trả về). Sau đó thử viết phép cộng tổng với `reduce(100, Integer::sum)` trên `parallelStream()` để tự kiểm chứng bẫy sai phần tử trung hòa `identity`.
- **Short-Circuit Verification:** Tạo infinite stream `Stream.iterate(1, n -> n + 1)` không dùng `.limit()`, gọi thẳng `.findFirst()` và `.anyMatch(n -> n > 100)` để kiểm chứng cơ chế ngắt mạch dừng ngay lập tức mà không treo ứng dụng.

---

## 11. References & Cross References

- **See Also:** [114-Intermediate-Operations.md](114-Intermediate-Operations.md), [116-Collectors.md](116-Collectors.md).
- **Prerequisites:** [113-Stream-API.md](113-Stream-API.md), [112-Optional.md](112-Optional.md).
- **Official Documentation:** [Stream Terminal Operations (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)
