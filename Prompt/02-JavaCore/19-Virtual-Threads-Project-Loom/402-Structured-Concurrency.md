```yaml
Difficulty: Hard
Prerequisites:
  - 400-Virtual-Threads
  - 175-ThreadPoolExecutor
  - 171-CompletableFuture
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Xu hướng phỏng vấn Senior Java 21–25 LTS)
Production Importance: High (Quản lý vòng đời subtask an toàn, chống orphan thread leaks)
Java Version:
  - Java 21 LTS (Preview - JEP 453: ShutdownOnFailure / ShutdownOnSuccess)
  - Java 25 LTS (5th Preview - JEP 505: StructuredTaskScope.open & Joiner API, cần --enable-preview)
```

# 402 - Lập trình đồng thời có cấu trúc (Structured Concurrency)

## 1. Learning Objective (Mục tiêu học tập)

Khi Virtual Threads giúp việc tạo luồng trở nên siêu nhẹ, một HTTP request có thể dễ dàng tách thành nhiều tác vụ con (`subtasks`) chạy song song để gọi Database, User Service và Payment Service. Tuy nhiên, nếu quản lý bằng `ExecutorService` hoặc `CompletableFuture` truyền thống, các luồng con có vòng đời tách rời khỏi luồng cha (unstructured concurrency):
- Nếu một nhánh lỗi sớm hoặc luồng cha bị ngắt/timeout, các luồng con còn lại vẫn tiếp tục chạy ngầm vô ích (**Thread Leaks / Orphan Threads**).
- Các stack trace rời rạc, khó truy vết mối quan hệ cha–con khi phân tích sự cố.

**Structured Concurrency** áp dụng nguyên lý cấu trúc khối lệnh (`try-with-resources`) cho luồng: **mọi luồng con sinh ra trong một phạm vi (`StructuredTaskScope`) phải hoàn tất (hoặc bị hủy) trước khi luồng cha thoát khỏi phạm vi đó**. Kết thúc bài này, bạn sẽ nắm vững cả **API trên Java 21 LTS (JEP 453)** lẫn **API thiết kế mới trên Java 25 LTS (JEP 505)**.

---

## 2. Nguyên lý cốt lõi của Structured Concurrency

Khối `try-with-resources` đảm bảo tính đóng kín vòng đời cho mọi tác vụ con:
1. Mở scope bằng `try (...)`.
2. Dùng `scope.fork(Callable)` để khởi chạy các subtask trên Virtual Threads.
3. Gọi `scope.join()` để chờ theo chiến lược đã chọn.
4. Khi thoát khối `try` (dù thành công, `return` sớm, hay ném ngoại lệ), `scope.close()` tự động gửi `interrupt` hủy mọi subtask chưa xong và chờ chúng kết thúc hoàn toàn (**zero orphan threads**).

---

## 3. API trên Java 21 LTS (JEP 453 Preview) vs Java 25 LTS (JEP 505 — 5th Preview)

> [!IMPORTANT]
> Vì Structured Concurrency trải qua các vòng Preview để hoàn thiện thiết kế, API có sự thay đổi đáng kể từ JDK 21 sang JDK 25 (cả hai đều cần bật `--enable-preview` khi biên dịch và chạy). Nắm vững cả hai giúp bạn đọc hiểu tài liệu cũ lẫn áp dụng đúng trên JDK 25 LTS.

### 3.1. Trên Java 21 LTS (`new StructuredTaskScope.*` — JEP 453)
Java 21 cung cấp 2 lớp con trực tiếp với constructor `public`:

**Chiến lược 1: `ShutdownOnFailure` (Tất cả phải thành công; 1 lỗi -> hủy phần còn lại)**
```java
// Java 21 LTS (--enable-preview)
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<Profile> profileTask = scope.fork(() -> getProfile());
    Subtask<Balance> balanceTask = scope.fork(() -> getBalance());

    scope.join()            // Chờ tất cả xong HOẶC 1 tác vụ lỗi đầu tiên
         .throwIfFailed();  // Ném ExecutionException nếu có bất kỳ nhánh nào lỗi

    return new UserData(profileTask.get(), balanceTask.get());
}
```

**Chiến lược 2: `ShutdownOnSuccess` (Ai xong trước thắng; hủy các nhánh chậm hơn)**
```java
// Java 21 LTS (--enable-preview)
try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {
    scope.fork(() -> queryMirrorA());
    scope.fork(() -> queryMirrorB());
    scope.fork(() -> queryMirrorC());

    scope.join(); // Chờ ngay khi có 1 subtask thành công đầu tiên
    return scope.result(); // Trả về kết quả nhánh nhanh nhất; 2 nhánh kia tự động bị cancel
}
```

---

### 3.2. Trên Java 25 LTS (`StructuredTaskScope.open(Joiner)` — JEP 505)
Từ JDK 25 (JEP 505), `StructuredTaskScope` bỏ mô hình kế thừa constructor công khai `new ShutdownOnFailure()`, chuyển sang static factory **`StructuredTaskScope.open(...)`** kết hợp chiến lược **`Joiner`** và cấu hình **`Configuration`** (có sẵn `.withTimeout(...)`, `.withThreadFactory(...)`, `.withName(...)`):

**Chiến lược 1: Đợi tất cả thành công (`awaitAllSuccessfulOrThrow` — mặc định của `open()`)**
```java
// Java 25 LTS (--enable-preview, JEP 505)
try (var scope = StructuredTaskScope.open()) {
    Subtask<Profile> profileTask = scope.fork(() -> getProfile());
    Subtask<Balance> balanceTask = scope.fork(() -> getBalance());

    scope.join(); // Nếu bất kỳ subtask nào lỗi, tự động hủy phần còn lại và ném FailedException!
    return new UserData(profileTask.get(), balanceTask.get());
}
```

**Chiến lược 2: Lấy kết quả thành công đầu tiên + Cấu hình Timeout (`Joiner.anySuccessfulResultOrThrow`)**
```java
// Java 25 LTS (--enable-preview, JEP 505)
try (var scope = StructuredTaskScope.open(
        Joiner.<String>anySuccessfulResultOrThrow(),
        cfg -> cfg.withTimeout(Duration.ofSeconds(2)).withName("weather-query"))) {

    scope.fork(() -> querySensorA());
    scope.fork(() -> querySensorB());

    String fastest = scope.join(); // Trả về trực tiếp kết quả nhánh thắng hoặc ném FailedException/TimeoutException
    return fastest;
}
```
*(Bên cạnh đó, `Joiner.allSuccessfulOrThrow()` trả về `Stream<Subtask<T>>` các tác vụ cùng kiểu, và `Joiner.awaitAll()` đợi tất cả bất kể thành công hay thất bại).*

---

## 4. Lợi ích về Khả năng Quan sát (Observability & Thread Tree)

Structured Concurrency gắn mối quan hệ cha–con tường minh vào cây thực thi của JVM:
- Khi xuất Thread Dump bằng `jcmd <PID> Thread.dump_to_file -format=json`, JVM tổ chức các Virtual Threads theo dạng **cây phân cấp** (Scope cha -> các Subtasks con), thay vì danh sách rời rạc phẳng như khi dùng `ExecutorService`.
- Khi kết hợp với **`ScopedValue`** (Bài 403), mọi subtask được `fork()` bên trong scope tự động kế thừa immutable context của luồng cha mà không cần copy bộ nhớ.

---

## 5. Common Mistakes & Edge Cases

- **Quên gọi `scope.join()` trước khi gọi `subtask.get()` hoặc thoát khối `try`:** Gọi `subtask.get()` trước `scope.join()` hoặc trong lúc chưa join xong sẽ ném `IllegalStateException` (`StructuredTaskScope` ở JEP 505 cũng ném `StructureViolationException` nếu phá vỡ cấu trúc lồng nhau hoặc không đóng scope đúng luồng chủ sở hữu).
- **Nhiệm vụ không kiểm tra cờ `interrupt()`:** Khi một subtask thất bại và scope kích hoạt hủy các subtask còn lại qua `Thread.interrupt()`, các subtask dùng vòng lặp CPU thuần túy không kiểm tra `Thread.currentThread().isInterrupted()` sẽ trì hoãn quá trình `scope.close()` (vì `close()` phải đợi tất cả các luồng con dừng hẳn mới được thoát!).
- **Tạo `StructuredTaskScope` trên Thread A nhưng truyền sang Thread B đóng (`close()`):** Vi phạm nguyên tắc confinement — `StructuredTaskScope` chỉ thuộc về luồng đã mở nó (`owner thread`), đóng từ luồng khác sẽ ném `WrongThreadException` / `StructureViolationException`.

---

## 6. Interview Questions

**1. [Basic] Tại sao lại gọi là "Structured" Concurrency và vai trò của khối `try-with-resources` là gì?**
- **Mục đích của câu hỏi:** Hiểu bản chất quản lý vòng đời luồng tương tự cấu trúc khối lệnh tuần tự.
- **Giải thích / Trả lời:** Giống như lập trình có cấu trúc đảm bảo mọi lời gọi hàm con đều có điểm vào và điểm ra rõ ràng trong phạm vi khối `{ ... }`, Structured Concurrency đảm bảo mọi luồng con tạo bởi `scope.fork()` đều nằm gọn trong phạm vi khối `try (var scope = ...)`. Khi khối `try` đóng lại (qua `close()`), scope tự động interrupt các luồng con đang chạy dở và chờ cho tới khi toàn bộ thực sự dừng lại — đảm bảo 100% không rò rỉ orphan threads.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `StructuredTaskScope` chỉ là syntactic sugar thay thế cho `CompletableFuture.allOf()`.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra sự khác biệt lớn nhất với `CompletableFuture.allOf()`: `allOf()` không hủy các nhánh còn lại khi một nhánh fail sớm (`fail-slow`), còn `ShutdownOnFailure` / `StructuredTaskScope.open()` hủy ngay lập tức các nhánh còn lại (`fail-fast` cancellation) và tự động kết nối stack/thread dump thành cây cha–con.

**2. [Deep] Chuyện gì xảy ra nếu bạn tạo 2 `StructuredTaskScope` lồng nhau sai thứ tự (ví dụ mở Scope A, mở Scope B, rồi cố đóng Scope A trước Scope B)?**
- **Mục đích của câu hỏi:** Hiểu cơ chế bảo vệ cấu trúc LIFO (`StructureViolationException`) trong JVM.
- **Giải thích / Trả lời:** Structured Concurrency thực thi kỷ luật ngăn xếp chặt chẽ (strictly nested lifetimes): mọi scope con mở bên trong scope cha bắt buộc phải đóng xong trước khi scope cha được đóng. Nếu lập trình viên phá vỡ thứ tự LIFO này (hoặc không dùng `try-with-resources` và gọi `close()` sai trình tự / sai luồng sở hữu), JVM sẽ ném ngoại lệ **`StructureViolationException`** (hoặc `WrongThreadException`) để phát hiện lỗi ngay lập tức.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `StructuredTaskScope` như một field chia sẻ lâu dài của class thay vì biến cục bộ trong `try-with-resources`.
- **Điểm cộng (Bonus / How to impress):** Liên kết cơ chế kiểm tra tương tự với `ScopedValue`: `ScopedValue` cũng áp dụng lexical nesting tương tự nên đảm bảo việc chia sẻ ngữ cảnh từ scope cha xuống subtask luôn an toàn trong thời gian sống của scope cha.

**3. [API Evolution] Giao diện `StructuredTaskScope` thay đổi thế nào giữa Java 21 LTS (JEP 453) và Java 25 LTS (JEP 505)?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng cập nhật chuẩn API Java 25 LTS.
- **Giải thích / Trả lời:** Ở Java 21 LTS (JEP 453 Preview), người dùng khởi tạo bằng constructor `new StructuredTaskScope.ShutdownOnFailure()` / `ShutdownOnSuccess()` hoặc kế thừa lớp `StructuredTaskScope` (override `handleComplete`), rồi gọi `scope.join()` và `scope.throwIfFailed()`/`result()`. Lên Java 25 LTS (JEP 505, 5th Preview), constructor công khai bị thay bằng static factory **`StructuredTaskScope.open()`** và **`StructuredTaskScope.open(Joiner, configCustomizer)`**. Chiến lược gom kết quả tách thành interface **`Joiner`** (như `awaitAllSuccessfulOrThrow()`, `anySuccessfulResultOrThrow()`, `allSuccessfulOrThrow()`), tích hợp sẵn `withTimeout(...)` trong `Configuration` và `scope.join()` có thể ném thẳng `FailedException` / trả về kết quả trực tiếp.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng Structured Concurrency đã chính thức bỏ `--enable-preview` từ Java 21, hoặc cố biên dịch code `new StructuredTaskScope.ShutdownOnFailure()` trên JDK 25.
- **Điểm cộng (Bonus / How to impress):** Nêu lý do thiết kế của JEP 505: tách `Joiner` thành composition thay vì subclassing giúp viết các chiến lược gom kết quả tùy chỉnh ngắn gọn, an toàn kiểu hơn và gộp `join()` + lấy kết quả/kiểm tra lỗi gọn trong một bước.

**4. [Gotcha] Nếu một subtask trong `StructuredTaskScope` chạy vòng lặp tính toán không xử lý `InterruptedException` hay `isInterrupted()`, việc hủy tự động (cancellation) hoạt động thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về cooperative cancellation trong Java.
- **Giải thích / Trả lời:** Khi scope phát hiện lỗi sớm (hoặc timeout / close sớm), nó gọi `Thread.interrupt()` lên luồng của các subtask còn lại. Tuy nhiên cơ chế hủy trong Java luôn là **hợp tác (cooperative)**: nếu subtask đang thực hiện I/O hoặc `Thread.sleep()`, nó thoát ngay; nhưng nếu subtask đang chạy vòng lặp `while` thuần túy mà không kiểm tra `Thread.currentThread().isInterrupted()` (hoặc nuốt mất `InterruptedException`), nó sẽ tiếp tục chạy cho tới khi tự thoát — kéo theo luồng cha bị chặn ở `scope.join()`/`scope.close()` cho đến khi nó chịu dừng!
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng `StructuredTaskScope` có thể "giết ngang" một luồng con đang chạy kẹt giống `Thread.stop()`.
- **Điểm cộng (Bonus / How to impress):** Lưu ý thêm tác động tới cấu hình `withTimeout(...)` ở JEP 505: timeout sẽ interrupt tất cả subtasks còn chạy, nên mọi subtask I/O hoặc vòng lặp dài đều phải tôn trọng cờ ngắt để đảm bảo SLA timeout thực sự hiệu lực.

**5. [System Design] Khi cần gọi song song 3 dịch vụ (Profile, Orders, Recommendations) để dựng trang Dashboard, trong đó Profile và Orders là bắt buộc (lỗi là fail cả request), còn Recommendations là tùy chọn (lỗi hoặc chậm > 200ms thì bỏ qua), bạn thiết kế với `StructuredTaskScope` như thế nào?**
- **Mục đích của câu hỏi:** Đánh giá khả năng áp dụng Structured Concurrency cho bài toán thực tế có yêu cầu SLA hỗn hợp.
- **Giải thích / Trả lời:** Có hai cách sạch: (1) Nếu tự gói logic fallback cho `Recommendations` (bắt exception/timeout bên trong hàm `fetchRecommendationsWithFallback()` để luôn trả về `List.of()` khi lỗi), ta dùng một scope `ShutdownOnFailure` / `open()` chung với timeout tổng của request; hoặc (2) tách `Recommendations` vào một nhánh/scope riêng với `withTimeout(200ms)` hoặc `Joiner` tùy chỉnh không làm hủy scope cha nếu riêng nhánh tùy chọn này thất bại.
- **Sai lầm hay gặp (Điểm trừ):** Đưa thẳng lời gọi `Recommendations` không bắt lỗi vào cùng `ShutdownOnFailure` với Profile và Orders, khiến một lỗi nhỏ của dịch vụ gợi ý đánh sập toàn bộ trang Dashboard.
- **Điểm cộng (Bonus / How to impress):** Phân tích ưu thế của `Joiner` tùy chỉnh trong JDK 25 (hoặc override `handleComplete` trong JDK 21) để phân biệt subtask bắt buộc vs subtask tùy chọn mà không cần lồng quá nhiều scope dư thừa.

---

## 7. Exercises

- **Basic (Fan-out & Fail-Fast):** Dùng `StructuredTaskScope` (bật `--enable-preview` phù hợp với JDK 21 hoặc JDK 25 bạn đang cài) chạy song song 2 tác vụ giả lập gọi API (Task A ngủ 500ms rồi ném `RuntimeException`, Task B ngủ 5000ms). Kiểm chứng ngay sau 500ms, Task B nhận tín hiệu `InterruptedException` và thoát lập tức thay vì chờ đủ 5 giây.
- **Implementation (Hedging / Racing Requests):** Mô phỏng 3 replica máy chủ trả về cùng dữ liệu với độ trễ ngẫu nhiên (`100ms`, `800ms`, `1500ms`). Sử dụng `ShutdownOnSuccess` (JDK 21) hoặc `StructuredTaskScope.open(Joiner.anySuccessfulResultOrThrow())` (JDK 25) để lấy kết quả nhanh nhất và kiểm chứng 2 nhánh chậm hơn bị interrupt gọn gàng.

---

## 8. References & Cross References

- **See Also:** [400-Virtual-Threads.md](400-Virtual-Threads.md), [403-ScopedValue.md](403-ScopedValue.md), [171-CompletableFuture.md](../10-Concurrency-Multithreading/171-CompletableFuture.md).
- **Prerequisites:** [175-ThreadPoolExecutor.md](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md).
- **Official Documentation:**
  - [JEP 453: Structured Concurrency (JDK 21 Preview)](https://openjdk.org/jeps/453)
  - [JEP 505: Structured Concurrency 5th Preview (JDK 25 LTS)](https://openjdk.org/jeps/505)
