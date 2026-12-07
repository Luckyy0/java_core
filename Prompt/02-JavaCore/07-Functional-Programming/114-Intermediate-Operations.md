```yaml
Difficulty: Medium
Prerequisites:
  - 113-Stream-API
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High (Trọng tâm phân biệt map, flatMap, mapMulti và stateful ops)
Production Importance: Extreme (Xây dựng logic biến đổi và lọc dữ liệu cốt lõi)
Java Version:
  - Java 8 (map, flatMap, filter, distinct, sorted, peek)
  - Java 9 (takeWhile, dropWhile)
  - Java 16 (mapMulti)
  - Java 24 / Java 25 LTS (gather - Stream Gatherers)
```

# 114 - Thao tác trung gian (Intermediate Operations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Trong kiến trúc pipeline của Stream API, **thao tác trung gian (intermediate operations)** là các trạm lọc, biến đổi, sắp xếp hoặc chia nhóm dữ liệu nằm giữa nguồn (source) và thao tác kết thúc (terminal operation).

Đặc điểm cốt lõi của chúng là **thực thi lười (lazy evaluation)** và **luôn trả về một `Stream` mới** để nối chuỗi liên hoàn. Tuy nhiên, về mặt hiệu năng và bộ nhớ, không phải mọi thao tác trung gian đều giống nhau: có thao tác chạy với bộ nhớ `O(1)` (stateless) và có thao tác phải gom toàn bộ dữ liệu vào bộ đệm `O(N)` (stateful). Kết thúc bài này, bạn sẽ nắm vững toàn bộ các nhóm thao tác trung gian từ Java 8 đến Java 24/25 LTS (`mapMulti`, `gather`).

---

## 2. Phân loại quan trọng: Stateless vs Stateful

Các thao tác trung gian được chia làm 2 nhóm đối lập nhau về kiến trúc thực thi trong JVM:

1. **Stateless (Không lưu trạng thái):** Ví dụ `filter()`, `map()`, `flatMap()`, `mapMulti()`, `peek()`.
   - Mỗi phần tử được xử lý độc lập mà không cần biết phần tử đứng trước hoặc đứng sau nó là gì.
   - Chi phí bộ nhớ trung gian là `O(1)`, tương thích tự nhiên với xử lý song song (`parallelStream()`) và stream vô hạn.

2. **Stateful (Có lưu trạng thái):** Ví dụ `sorted()`, `distinct()`, `limit()`, `skip()`, `takeWhile()`, `dropWhile()`.
   - Để sắp xếp (`sorted`) hoặc loại trùng (`distinct`), JVM buộc phải lưu giữ trạng thái các phần tử đã đi qua (ví dụ đưa vào buffer hoặc `HashSet` nội bộ) trước khi truyền tiếp sang bước sau.
   - Chi phí bộ nhớ có thể lên tới `O(N)` (riêng `distinct`/`sorted`), có thể gây kẹt vô hạn với infinite stream và làm giảm tốc độ khi chạy song song do cần đồng bộ hóa.

---

## 3. Nhóm 1: Lọc và cắt dữ liệu (Filtering & Slicing)

- **`filter(Predicate)` [Stateless]:** Giữ lại các phần tử làm predicate trả về `true`, loại bỏ phần tử trả về `false`.
- **`distinct()` [Stateful]:** Loại bỏ các phần tử trùng lặp dựa trên `equals()` và `hashCode()`. Phía sau sử dụng `LinkedHashSet`/`HashSet` nội bộ để theo dõi các phần tử đã thấy.
- **`limit(n)` [Stateful - Short-circuiting]:** Chỉ cho phép tối đa `n` phần tử đầu tiên đi qua rồi ngắt mạch (short-circuit) pipeline. Đây là công cụ bắt buộc khi muốn lấy mẫu từ infinite stream.
- **`skip(n)` [Stateful]:** Bỏ qua `n` phần tử đầu tiên và chỉ đẩy phần còn lại đi tiếp.
- **`[Java 9]` `takeWhile(Predicate)` [Stateful - Short-circuiting]:** Cho phần tử đi qua chừng nào điều kiện còn đúng; ngay khi gặp phần tử đầu tiên làm predicate trả về `false`, pipeline **ngắt mạch ngay lập tức** (rất tối ưu cho dữ liệu đã sắp xếp).
- **`[Java 9]` `dropWhile(Predicate)` [Stateful]:** Bỏ qua các phần tử liên tiếp từ đầu miễn là điều kiện còn đúng; khi gặp phần tử đầu tiên trả về `false`, nó mở thông luồng và cho toàn bộ phần tử từ vị trí đó trở đi qua mà không kiểm tra lại.

---

## 4. Nhóm 2: Biến đổi và làm phẳng (Mapping & Flattening)

### 4.1. `map(Function)` [Stateless] — Ánh xạ 1-1
Biến đổi từng phần tử kiểu `T` thành một phần tử kiểu `R`.
- Ví dụ: `users.stream().map(User::getName)` chuyển `Stream<User>` thành `Stream<String>`.
- Các biến thể nguyên thủy: `mapToInt`, `mapToLong`, `mapToDouble` giúp tránh autoboxing khi thao tác với số.

### 4.2. `flatMap(Function)` [Stateless] — Ánh xạ 1-N (Làm phẳng)
Dùng khi mỗi phần tử đầu vào ánh xạ ra 0, 1 hoặc nhiều phần tử đầu ra (trả về một `Stream<R>` con) và bạn muốn gộp tất cả thành một `Stream<R>` phẳng duy nhất.
- Ví dụ: Có `List<Department>`, mỗi phòng ban chứa `List<Employee>`. Dùng `departments.stream().flatMap(d -> d.getEmployees().stream())` để thu được `Stream<Employee>` thay vì `Stream<List<Employee>>`.

### 4.3. `[Java 16]` `mapMulti(BiConsumer<T, Consumer<R>>)` [Stateless] — Thay thế nhẹ hơn cho `flatMap`
Khi mỗi phần tử chỉ tạo ra **0 hoặc 1 phần tử** (hoặc rất ít phần tử), `flatMap` vẫn phải tạo một đối tượng `Stream` con cho mỗi phần tử gốc (tốn allocation nếu dữ liệu lớn). Java 16 bổ sung `mapMulti()` cho phép đẩy trực tiếp phần tử kết quả vào một `Consumer<R>` mà không cần cấp phát `Stream` trung gian:

```java
// Dùng mapMulti để vừa lọc vừa ép kiểu an toàn (0 hoặc 1 phần tử) mà không tạo Stream con
List<Integer> parsed = Stream.of("10", "abc", "25")
    .<Integer>mapMulti((str, consumer) -> {
        try {
            consumer.accept(Integer.parseInt(str));
        } catch (NumberFormatException ignored) {
            // Không gọi consumer.accept -> phần tử bị loại bỏ
        }
    })
    .toList();
```

---

## 5. Nhóm 3: Sắp xếp (Sorting)

- **`sorted()` [Stateful]:** Sắp xếp theo thứ tự tự nhiên (`Comparable`). Sẽ ném `ClassCastException` nếu phần tử không implement `Comparable`.
- **`sorted(Comparator)` [Stateful]:** Sắp xếp theo bộ so sánh tùy chỉnh.
- *(Cảnh báo: Không gọi `sorted()` trên infinite stream chưa cắt bằng `limit()`, vì pipeline phải thu gom toàn bộ dữ liệu trước khi sắp xếp nên sẽ kẹt vĩnh viễn hoặc gây `OutOfMemoryError`.)*

---

## 6. Nhóm 4: Quan sát luồng dữ liệu (Peeking) & Mở rộng trung gian (`gather`)

- **`peek(Consumer)` [Stateless]:** Thực hiện một tác vụ phụ (thường dùng để log hoặc debug) trên từng phần tử khi đi qua pipeline rồi truyền tiếp phần tử đó sang bước kế tiếp. Không nên dùng `peek()` để thay đổi trạng thái (mutate) phần tử gốc; và lưu ý nếu không có thao tác kết thúc (hoặc phần tử bị ngắt mạch trước đó), `peek()` sẽ không bao giờ chạy.
- **`[Java 24 / 25 LTS]` `gather(Gatherer)` (JEP 485):** Cho phép gắn bất kỳ phép biến đổi trung gian tùy chỉnh nào (như `Gatherers.windowFixed(n)`, `Gatherers.windowSliding(n)`, `Gatherers.scan(...)`, `Gatherers.mapConcurrent(...)`, hoặc tự định nghĩa `Gatherer`) ngay giữa pipeline, vừa hỗ trợ giữ trạng thái cục bộ vừa giữ nguyên tính lazy.

---

## 7. Execution Flow (Tối ưu hóa gộp vòng lặp - Loop Fusion)

Trong các thao tác stateless nối tiếp nhau như `.filter().map().filter()`, JVM **không** tạo ra 3 vòng lặp chạy tuần tự qua toàn bộ mảng. Thay vào đó, dữ liệu được kéo theo **chiều dọc (vertical execution)** trong một lần duyệt (single pass / loop fusion):

1. Phần tử số 1 đi qua `filter` thứ nhất. Nếu đạt, nó đi ngay sang `map` rồi sang `filter` thứ hai.
2. Nếu bị loại ở `filter` đầu tiên, các bước `map` và `filter` phía sau không hề bị gọi cho phần tử đó.
3. Nếu thao tác kết thúc là `findFirst()` và phần tử đầu tiên đã thỏa điều kiện, toàn bộ các phần tử còn lại trong nguồn sẽ không bị duyệt tới.

---

## 8. Interview Questions

**1. [Kiến trúc] Sự khác biệt cốt lõi giữa `map()`, `flatMap()` và `mapMulti()` (Java 16) là gì?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy biến đổi luồng dữ liệu và tối ưu allocation ở Java hiện đại.
- **Giải thích / Trả lời:** `map()` là ánh xạ 1-1 (`T -> R`). `flatMap()` là ánh xạ 1-N (`T -> Stream<R>`) rồi làm phẳng thành một `Stream<R>` duy nhất. `mapMulti()` (Java 16) cũng làm nhiệm vụ ánh xạ 1-N (`(T, Consumer<R>) -> void`), nhưng dùng kiểu đẩy (push) trực tiếp vào `Consumer` thay vì phải tạo một `Stream` mới cho mỗi phần tử đầu vào, giúp giảm áp lực bộ nhớ khi phần lớn phần tử sinh ra 0 hoặc rất ít phần tử con.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `map()` khi hàm trả về `List`/`Stream`, dẫn đến kiểu dữ liệu lồng nhau `Stream<List<T>>` khó xử lý; hoặc không biết sự tồn tại của `mapMulti()`.
- **Điểm cộng (Bonus / How to impress):** Lưu ý thêm rằng `flatMap()` hiện đại (từ Java 10+) cũng đã hỗ trợ hủy sớm khi dùng với short-circuiting trên stream con, còn `mapMulti()` đặc biệt sạch khi kết hợp Pattern Matching hoặc xử lý `Optional`/try-catch mà không tốn cấp phát `Stream.empty()` / `Stream.of()`.

**2. [Deep] Tại sao gọi `.distinct()` hoặc `.sorted()` có thể gây lỗi hoặc treo trên Stream vô hạn?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về sự khác biệt giữa Stateless và Stateful intermediate operations.
- **Giải thích / Trả lời:** `distinct()` là thao tác stateful phải lưu các phần tử duy nhất đã gặp vào một `Set` nội bộ; với stream vô hạn sinh ra các giá trị mới liên tục, `Set` này tăng kích thước không giới hạn dẫn tới `OutOfMemoryError`. Tương tự, `sorted()` là một hàng rào đồng bộ (barrier) phải đọc hết toàn bộ phần tử trước khi có thể sắp xếp và đẩy phần tử nhỏ nhất ra bước sau, nên sẽ chạy vô tận hoặc cạn RAM trên infinite stream.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng mọi thao tác trung gian đều chạy `O(1)` RAM nhờ lazy evaluation.
- **Điểm cộng (Bonus / How to impress):** Giải thích cách đặt `.limit(n)` **trước** `.sorted()` hoặc `.distinct()` khi muốn giới hạn dữ liệu nguồn, và phân tích tác động của cờ `Spliterator.DISTINCT` / `Spliterator.SORTED` (nếu nguồn gốc đã là `TreeSet` có thứ tự, `sorted()` có thể bỏ qua bước sắp xếp thừa).

**3. [Thực chiến] Khi đọc file lớn và cần lấy 10 dòng đầu tiên bắt đầu bằng `"ERROR"`, thứ tự `limit(10).filter(...)` và `filter(...).limit(10)` khác nhau như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về thứ tự đường ống và hiệu quả short-circuiting.
- **Giải thích / Trả lời:** Phải đặt `filter(...).limit(10)`. Nếu viết `limit(10).filter(...)`, Stream chỉ đọc đúng 10 dòng đầu tiên của file rồi mới kiểm tra điều kiện `"ERROR"` — nếu cả 10 dòng đầu không có lỗi thì kết quả trả về rỗng. Ngược lại, `filter(...).limit(10)` sẽ kiểm tra từng dòng một và ngay khi thu đủ 10 dòng thỏa điều kiện, `limit(10)` kích hoạt short-circuit để dừng đọc file ngay lập tức, dù file có hàng triệu dòng.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn rằng Stream tự động sắp xếp lại thứ tự `filter` và `limit` để tối ưu.
- **Điểm cộng (Bonus / How to impress):** Liên hệ tới phương thức `Files.lines(Path)` (lazy `Stream<String>`) và lưu ý luôn bọc trong `try-with-resources` để đóng file handle sau khi pipeline short-circuit.

**4. [Gotcha] `takeWhile(Predicate)` (Java 9) khác gì so với `filter(Predicate)`?**
- **Mục đích của câu hỏi:** Hiểu hành vi dừng sớm trên tập dữ liệu có thứ tự.
- **Giải thích / Trả lời:** `filter()` luôn kiểm tra toàn bộ mọi phần tử trong Stream, kể cả khi các phần tử đứng sau không thể thỏa mãn nữa (ví dụ mảng số tăng dần `[1, 2, 3, 100, 200]` với điều kiện `< 10`). `takeWhile()` chỉ nhận phần tử liên tiếp từ đầu khi điều kiện đúng và **ngắt mạch dừng hoàn toàn** ngay khi gặp phần tử đầu tiên làm điều kiện sai (`100`).
- **Sai lầm hay gặp (Điểm trừ):** Dùng `takeWhile()` trên một tập dữ liệu chưa sắp xếp (như `HashSet` hoặc danh sách ngẫu nhiên) và kỳ vọng nó hoạt động như `filter()`, dẫn đến mất dữ liệu phía sau phần tử sai đầu tiên.
- **Điểm cộng (Bonus / How to impress):** Phân tích hành vi trên Stream không có thứ tự (unordered stream) hoặc `parallelStream()`: kết quả `takeWhile` có thể cắt ở bất kỳ điểm nào thỏa mãn tính không xác định nếu tập nguồn không có encounter order.

**5. [Best Practice] Tại sao không nên dùng `peek()` cho logic nghiệp vụ chính trong production?**
- **Mục đích của câu hỏi:** Kiểm tra kỷ luật lập trình hàm (functional purity) và bẫy lazy optimization của JDK.
- **Giải thích / Trả lời:** `peek()` được thiết kế phục vụ debug/quan sát pipeline. Thứ nhất, việc thay đổi (mutate) dữ liệu bên trong `peek()` tạo ra side-effect, dễ gây race condition nếu ai đó chuyển sang `parallelStream()`. Thứ hai, theo Javadoc, từ Java 9+, JVM có quyền **bỏ qua không gọi `peek()`** nếu thao tác kết thúc không cần xét nội dung phần tử (ví dụ `list.stream().peek(log).count()` khi kích thước nguồn đã được biết trước là `SIZED`!).
- **Sai lầm hay gặp (Điểm trừ):** Dùng `peek()` để set field hoặc ghi nhận side-effect rồi ngạc nhiên khi kết hợp với `.count()` lại không thấy `peek()` được thực thi trên JDK 9+.
- **Điểm cộng (Bonus / How to impress):** Trích dẫn trực tiếp tối ưu hóa `count()` trên `SIZED` stream trong JDK 9+ (tính độ dài `O(1)` mà không duyệt pipeline nên `peek()` bị bỏ qua hoàn toàn).

---

## 9. Exercises

- **Basic:** Cho `List<String> names = Arrays.asList("a", "b", "c", "d", "e");`. Dùng Stream bỏ qua phần tử đầu tiên (`skip`), lấy 2 phần tử tiếp theo (`limit`), chuyển sang chữ in hoa (`map`) và in ra màn hình.
- **Implementation (`flatMap` & `mapMulti`):** Tạo lớp `Department` chứa `List<Employee>`. Với danh sách 3 phòng ban, hãy viết hai pipeline trích xuất toàn bộ `Employee` có mức lương > 1000: cách 1 dùng `flatMap`, cách 2 dùng `mapMulti` (Java 16+). So sánh độ gọn và số lượng đối tượng `Stream` trung gian được tạo ra.
- **Performance (Primitive Mapping):** Với danh sách 1 triệu chuỗi, hãy viết pipeline tính tổng độ dài tất cả chuỗi bằng `mapToInt(String::length).sum()` thay vì `map(String::length).reduce(0, Integer::sum)` và phân tích lợi ích loại bỏ autoboxing.

---

## 10. References & Cross References

- **See Also:** [113-Stream-API.md](113-Stream-API.md), [115-Terminal-Operations.md](115-Terminal-Operations.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [Stream Interface (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)
