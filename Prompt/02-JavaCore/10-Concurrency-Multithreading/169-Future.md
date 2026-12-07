```yaml
Difficulty: Medium
Prerequisites:
  - 168-Callable
  - ThreadPool Concepts
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: High
Production Importance: High
Java Version:
  - 1.5 (Concurrency API)
  - 19 (Bổ sung Future.State, state(), resultNow(), exceptionNow())
  - 21 (Tích hợp với Virtual Threads và Structured Concurrency)
```

# 169 - Future interface

## 1. Learning objective (Mục tiêu học tập)

Hãy tưởng tượng khi bạn đặt hàng tại một quán nước đông khách (tương đương với việc gửi một tác vụ `Callable` vào `ThreadPool`). Thu ngân sẽ không yêu cầu bạn đứng chờ tại quầy cho đến khi đồ uống hoàn thành, vì điều đó gây tắc nghẽn hàng đợi (tương tự nghẽn luồng CPU). Thay vào đó, thu ngân đưa cho bạn một **biên lai có số thứ tự (đại diện cho `Future`)**. Bạn có thể làm việc khác trong lúc chờ, và khi tác vụ hoàn tất, bạn dùng biên lai để nhận kết quả.

Đây là mục đích ra đời của `java.util.concurrent.Future<V>`. Trong chương này, bạn sẽ học cách sử dụng `Future` để: truy xuất kết quả với `get()`, hủy bỏ tác vụ với `cancel()`, kiểm tra trạng thái không chặn (non-blocking) bằng các phương thức mới từ Java 19 (`state()`, `resultNow()`, `exceptionNow()`), cũng như hiểu rõ những hạn chế dẫn đến sự ra đời của `CompletableFuture` và `StructuredTaskScope`.

---

## 2. Interface hierarchy & core API (Cấu trúc và API cốt lõi)

Từ Java 1.5 đến Java 17, `Future<V>` có 5 phương thức cơ bản. Từ **Java 19**, interface này bổ sung thêm nested enum `Future.State` và 3 phương thức `default` cho phép kiểm tra trạng thái và lấy kết quả/ngoại lệ mà không cần chặn luồng (non-blocking):

```java
public interface Future<V> {
    // 1. Lấy kết quả (blocking)
    V get() throws InterruptedException, ExecutionException;
    V get(long timeout, TimeUnit unit)
            throws InterruptedException, ExecutionException, TimeoutException;

    // 2. Hủy tác vụ
    boolean cancel(boolean mayInterruptIfRunning);

    // 3. Kiểm tra trạng thái cơ bản (Java 1.5)
    boolean isCancelled();
    boolean isDone();

    // 4. Kiểm tra trạng thái và đọc kết quả không chặn (Java 19+)
    enum State {
        RUNNING,    // Tác vụ chưa hoàn thành
        SUCCESS,    // Tác vụ hoàn thành bình thường và có kết quả
        FAILED,     // Tác vụ kết thúc với ngoại lệ (Throwable)
        CANCELLED   // Tác vụ đã bị hủy trước khi hoàn thành
    }

    default State state() { ... }
    default V resultNow() { ... }
    default Throwable exceptionNow() { ... }
}
```

---

## 3. Deep dive into methods (Chi tiết các phương thức)

### 3.1. Phương thức `get()` (chờ đợi đồng bộ)
Phương thức này sẽ chặn (block) luồng đang gọi nó. Khi luồng chính (main thread) gọi `future.get()`:
- **Nếu tác vụ (`Callable`) đã hoàn thành:** Kết quả được trả về ngay lập tức.
- **Nếu tác vụ chưa hoàn thành:** Với platform thread truyền thống, luồng gọi sẽ chuyển sang trạng thái `WAITING` (hệ điều hành tạm ngưng cấp phát CPU cho đến khi tác vụ nền hoàn tất). Với **Virtual Thread (Java 21+, JEP 444)**, JVM sẽ tự động unmount virtual thread khỏi carrier thread nên không làm nghẽn OS thread.

Nếu lạm dụng `get()` ngay sau khi `submit()` trên platform thread, bạn có thể biến chương trình đa luồng thành thực thi tuần tự vì các luồng phải chờ đợi lẫn nhau.

### 3.2. Phương thức `get(timeout, TimeUnit)` (chờ có giới hạn thời gian)
Để tránh tình trạng hệ thống bị treo vô thời hạn (ví dụ khi mạng chậm hoặc cơ sở dữ liệu không phản hồi), bạn nên dùng phiên bản `get` có timeout:

```java
try {
    String data = future.get(5, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    // Quá 5 giây tác vụ chưa hoàn tất -> xử lý fallback hoặc hủy tác vụ
    future.cancel(true);
}
```

Nếu sau 5 giây tác vụ chưa hoàn tất, `TimeoutException` được ném ra giúp luồng gọi thoát khỏi trạng thái chờ để xử lý lỗi hoặc trả fallback.

### 3.3. Hủy tác vụ với `cancel(boolean mayInterruptIfRunning)`
Khi cần hủy một tác vụ đang chờ trong hàng đợi hoặc đang thực thi, ta gọi `future.cancel(...)`:
- **`cancel(false)`:** Nếu tác vụ chưa bắt đầu chạy (còn nằm trong queue), nó sẽ bị hủy và không chạy nữa. Nếu tác vụ đã bắt đầu chạy, nó không bị ngắt ngang mà tiếp tục thực thi đến khi xong, nhưng `Future` vẫn được đánh dấu là đã hủy và kết quả bị bỏ qua. Phù hợp với thao tác nhạy cảm không nên bị gián đoạn giữa chừng.
- **`cancel(true)`:** Hệ thống cố gắng ngắt tác vụ đang chạy bằng cách gửi tín hiệu `Thread.interrupt()` đến worker thread đang thực thi.
  - Nếu tác vụ đang ngủ hoặc chờ trong các lệnh blocking hỗ trợ interrupt (`Thread.sleep()`, `BlockingQueue.take()`, `Lock.lockInterruptibly()`), nó sẽ ném `InterruptedException` và thoát sớm.
  - Nếu tác vụ đang chạy vòng lặp tính toán CPU-bound mà không kiểm tra `Thread.currentThread().isInterrupted()`, nó vẫn có thể tiếp tục chạy đến khi kết thúc dù `Future` đã mang trạng thái `CANCELLED`.

### 3.4. Kiểm tra trạng thái không chặn (Java 19+): `state()`, `resultNow()`, `exceptionNow()`

Trước Java 19, `Future` tồn tại một điểm bất tiện: ngay cả khi bạn đã gọi `isDone()` và nhận về `true` (hoặc sau khi `ExecutorService.invokeAll()` hoàn tất), để lấy giá trị bạn vẫn buộc phải gọi `future.get()` và viết khối `try-catch` cho checked exceptions (`InterruptedException`, `ExecutionException`). Ngoài ra, `isDone()` chỉ trả về `true` cho mọi trạng thái kết thúc, không phân biệt trực tiếp giữa thành công bình thường và thất bại do exception.

Từ **Java 19**, ba phương thức mới giải quyết gọn vấn đề này:

1. **`Future.State state()`**: Trả về chính xác một trong 4 trạng thái `RUNNING`, `SUCCESS`, `FAILED`, hoặc `CANCELLED`.
2. **`V resultNow()`**: Trả về kết quả ngay lập tức (**không chặn**, không ném checked exceptions). Chỉ hợp lệ khi `state() == Future.State.SUCCESS`; nếu tác vụ chưa xong hoặc rơi vào `FAILED` / `CANCELLED`, phương thức ném `IllegalStateException`.
3. **`Throwable exceptionNow()`**: Trả về ngoại lệ gốc trực tiếp (không bị bọc trong `ExecutionException`, **không chặn**). Chỉ hợp lệ khi `state() == Future.State.FAILED`; ngược lại sẽ ném `IllegalStateException`.

**Ví dụ 1: Lọc kết quả và lỗi trên Stream sau khi hoàn thành tập tác vụ (`invokeAll`)**

```java
List<Callable<String>> tasks = List.of(
    () -> "OK-1",
    () -> { throw new IllegalStateException("Lỗi kết nối"); },
    () -> "OK-2"
);

try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> futures = executor.invokeAll(tasks);

    // Không cần try-catch checked exception khi tác vụ đã hoàn tất
    List<String> successes = futures.stream()
        .filter(f -> f.state() == Future.State.SUCCESS)
        .map(Future::resultNow)
        .toList();

    List<Throwable> errors = futures.stream()
        .filter(f -> f.state() == Future.State.FAILED)
        .map(Future::exceptionNow)
        .toList();

    System.out.println("Thành công: " + successes);
    System.out.println("Lỗi: " + errors.stream().map(Throwable::getMessage).toList());
}
```

**Ví dụ 2: Xử lý phân nhánh rõ ràng bằng `switch` trên `Future.State`**

```java
if (future.isDone()) {
    switch (future.state()) {
        case SUCCESS   -> handleSuccess(future.resultNow());
        case FAILED    -> logError(future.exceptionNow());
        case CANCELLED -> logCancelled();
        case RUNNING   -> throw new AssertionError("Không thể xảy ra khi isDone() == true");
    }
}
```

> **Liên hệ với `StructuredTaskScope.join()` (Java 21+):** Bộ ba `state()`, `resultNow()`, `exceptionNow()` ban đầu được thiết kế để phục vụ lập trình đồng thời có cấu trúc (Structured Concurrency ở giai đoạn Incubator JDK 19). Từ Java 21 (JEP 453 Preview) đến Java 25 (JEP 505), `StructuredTaskScope.fork()` trả về `StructuredTaskScope.Subtask` (sử dụng mô hình tương đồng với `Subtask.State` gồm `UNAVAILABLE`, `SUCCESS`, `FAILED` và `get()` / `exception()` sau `scope.join()`), trong khi `Future.state()`, `resultNow()` và `exceptionNow()` vẫn là API chuẩn trên `Future` cho mọi `ExecutorService` và `CompletableFuture`.

---

## 4. Internal execution flow (Luồng thực thi bên trong)

Khi bạn gửi một tác vụ vào `ThreadPoolExecutor`, quá trình diễn ra như sau:

```java
// Từ luồng gọi:
Future<String> future = pool.submit(myCallableTask);

// Bên trong AbstractExecutorService / ThreadPoolExecutor:
protected <T> RunnableFuture<T> newTaskFor(Callable<T> callable) {
    return new FutureTask<T>(callable); // Đóng gói Callable vào FutureTask
}
```

1. Khi tác vụ được đưa vào hàng đợi chờ thực thi, `submit()` trả về ngay lập tức đối tượng `FutureTask` đại diện cho kết quả tương lai.
2. Tại thời điểm này, `future.state()` là `RUNNING` (`isDone() == false`).
3. Khi worker thread hoàn thành `Callable.call()`, nó lưu giá trị trả về (hoặc ngoại lệ) vào trường nội bộ `outcome` của `FutureTask` bằng cơ chế CAS (Compare-And-Swap), rồi đánh thức (unpark) toàn bộ các luồng đang bị chặn trong `get()`.

---

## 5. Exception handling & propagation (Xử lý và lan truyền ngoại lệ)

Hãy xem điều gì xảy ra khi một `Callable` ném ra ngoại lệ (ví dụ `NullPointerException` hoặc `IOException`) bên trong worker thread:

- Worker thread **không bị sập** và cũng không làm rơi ngoại lệ ra `UncaughtExceptionHandler`.
- `FutureTask` bắt lấy `Throwable` đó, lưu vào nội bộ và chuyển trạng thái `Future` sang `FAILED` (`isDone() == true`).
- Ngoại lệ chưa xuất hiện cho tới khi luồng gọi kiểm tra kết quả:
  - Nếu gọi `future.get()`: Phương thức ném ra **`ExecutionException`** (checked exception) bọc lấy nguyên nhân gốc qua `e.getCause()`.
  - Nếu kiểm tra `future.state() == Future.State.FAILED` rồi gọi `future.exceptionNow()`: Trả về trực tiếp đối tượng **`Throwable` gốc** mà không cần qua lớp vỏ `ExecutionException`.

---

## 6. The 4 traditional flaws & Java 21+ perspective (Bốn hạn chế truyền thống và góc nhìn hiện đại)

Giao diện `Future` trong Java 1.5 có 4 hạn chế lớn khiến việc điều phối bất đồng bộ phức tạp trở nên khó khăn:

1. **Không hỗ trợ nối chuỗi (chaining):** Không thể khai báo tự động "khi tác vụ A xong, truyền kết quả vào tác vụ B" theo kiểu callback bất đồng bộ.
2. **Thiếu cơ chế thông báo hoàn thành không chặn (non-blocking listener):** Để lấy dữ liệu mà không dùng polling `isDone()`, bạn buộc phải gọi `get()` làm chặn luồng hiện tại.
3. **Không hỗ trợ gom nhóm linh hoạt (combining):** Khó kết hợp song song nhiều `Future` (như đợi tất cả xong rồi gộp kết quả, hoặc lấy kết quả của tác vụ nhanh nhất) nếu không tự viết code điều phối phức tạp.
4. **Không thể hoàn tất thủ công (manual completion):** Không thể chủ động gán một giá trị fallback hoặc đánh dấu hoàn thành từ một luồng khác.

👉 **Cách khắc phục theo từng giai đoạn của Java:**
- **Java 8 (`CompletableFuture`):** Bổ sung `CompletionStage` để nối chuỗi, kết hợp, lắng nghe non-blocking và hoàn tất thủ công.
- **Java 21+ (Virtual Threads & Structured Concurrency):** Khi chạy trên Virtual Thread (`Executors.newVirtualThreadPerTaskExecutor()`), việc gọi `future.get()` không còn làm nghẽn OS thread. Kết hợp với `StructuredTaskScope.join()` và cơ chế kiểm tra trạng thái không chặn (`state()`, `resultNow()`, `exceptionNow()`), phong cách code đồng bộ dễ đọc đang quay trở lại mạnh mẽ cho các luồng xử lý I/O fan-out/fan-in.

---

## 7. Interview questions (Câu hỏi phỏng vấn)

**1. [Basic] Điều gì xảy ra nếu gọi `future.get()` sau khi đã hủy tác vụ bằng `cancel(true)`? Tham số `false` và `true` trong `cancel(...)` khác nhau thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết cơ bản về vòng đời hủy tác vụ và cách phân biệt trạng thái hủy của `Future`.
- **Giải thích / Trả lời:** Khi gọi `get()` trên một `Future` đã bị hủy, phương thức lập tức ném ra unchecked exception là `CancellationException` (kể cả khi tác vụ bị hủy trước hay trong khi đang chạy). Về tham số `mayInterruptIfRunning`: `cancel(false)` chỉ hủy nếu tác vụ còn nằm chờ trong hàng đợi và chưa bắt đầu chạy (nếu đã chạy thì để chạy hết nhưng đánh dấu `Future` là cancelled và bỏ qua kết quả); ngược lại, `cancel(true)` gửi thêm tín hiệu `Thread.interrupt()` tới luồng đang thực thi tác vụ đó.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `get()` trả về `null` hoặc ném `InterruptedException` sau khi `cancel(true)` được gọi, hoặc nhầm tưởng `cancel(false)` cũng dừng ngay tác vụ đang chạy giữa chừng.
- **Điểm cộng (Bonus / How to impress):** Nhấn mạnh rằng sau khi `cancel(...)` trả về `true`, cả `isCancelled()` và `isDone()` đều trả về `true`, và `state()` (Java 19+) trả về `Future.State.CANCELLED` bất kể task bên dưới thực tế đã thoát khỏi vòng lặp hay chưa.

**2. [Intermediate] Từ Java 19, `Future` bổ sung `state()`, `resultNow()`, và `exceptionNow()`. Tại sao lại cần các phương thức này khi đã có `isDone()`, `isCancelled()` và `get()`?**
- **Mục đích của câu hỏi:** Đánh giá việc cập nhật kiến thức Java hiện đại (Java 19–21+) và khả năng viết code sạch với Stream API hoặc post-join collection.
- **Giải thích / Trả lời:** Trước Java 19, ngay cả khi `isDone()` trả về `true`, hàm `get()` vẫn bắt buộc lập trình viên phải `try-catch` checked exceptions (`InterruptedException`, `ExecutionException`) gây rườm rà khi xử lý trong lambda/Stream. Hơn nữa, `isDone()` không phân biệt được tác vụ thành công (`SUCCESS`) với thất bại (`FAILED`). Với Java 19+, sau khi kiểm tra hoàn tất (như sau `invokeAll()` hoặc `isDone()`), ta có thể dùng `state()` để phân loại chính xác 4 trạng thái (`RUNNING`, `SUCCESS`, `FAILED`, `CANCELLED`), gọi `resultNow()` lấy kết quả trực tiếp không checked exception và gọi `exceptionNow()` lấy thẳng `Throwable` gốc mà không bị bọc trong `ExecutionException`.
- **Sai lầm hay gặp (Điểm trừ):** Gọi `resultNow()` hoặc `exceptionNow()` trực tiếp khi tác vụ chưa hoàn thành hoặc không kiểm tra `state()` trước, dẫn đến `IllegalStateException` tại runtime; hoặc nhầm `resultNow()` là phương thức blocking như `get()`.
- **Điểm cộng (Bonus / How to impress):** Giải thích được nguồn gốc thiết kế của bộ ba API này gắn với Project Loom / Structured Concurrency (khởi đầu từ JDK 19 Incubator trước khi JEP 453 tách `Subtask` riêng ở JDK 21) và biết kết hợp `.filter(f -> f.state() == Future.State.SUCCESS).map(Future::resultNow)` trong Stream pipeline.

**3. [Deep] Khi một tác vụ đang chạy vòng lặp tính toán liên tục và luồng chính gọi `future.cancel(true)`, liệu tác vụ đó có dừng ngay lập tức không? Tại sao Java lại thiết kế như vậy?**
- **Mục đích của câu hỏi:** Hiểu bản chất cơ chế gián đoạn hợp tác (cooperative interruption) trong JVM.
- **Giải thích / Trả lời:** Không, tác vụ sẽ không tự động dừng ngay nếu vòng lặp chỉ tính toán CPU-bound thuần túy. `cancel(true)` chỉ gọi `Thread.interrupt()`, hành động này thiết lập cờ interrupt (`interrupted status = true`) trên luồng thực thi. Nếu luồng đang ở trạng thái chờ/ngủ trong các blocking method (`Thread.sleep()`, `Object.wait()`, `BlockingQueue.take()`), nó lập tức ném `InterruptedException`. Nếu không, luồng chỉ dừng khi code tác vụ chủ động kiểm tra `!Thread.currentThread().isInterrupted()`. Java thiết kế mô hình hợp tác thay vì ép dừng cứng (`Thread.stop()` đã deprecated và bị gỡ bỏ trong các JDK mới) để tránh rò rỉ khóa (lock) hoặc làm hỏng trạng thái dữ liệu dùng chung (data corruption).
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định `cancel(true)` sẽ "giết" thread ngay lập tức ở cấp hệ điều hành bất kể code bên trong làm gì.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra sự khác biệt cốt lõi với `CompletableFuture.cancel(true)` — vốn bỏ qua tham số `mayInterruptIfRunning` và hoàn toàn không gọi `Thread.interrupt()` trên worker thread đang chạy.

**4. [Deep] Tại sao ngoại lệ chưa được kiểm tra (như `NullPointerException`) ném ra bên trong `Callable` lại không làm sập worker thread trong `ThreadPool`, và cách `Future.get()` khác `Future.exceptionNow()` khi đọc lỗi là gì?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về cơ chế bao gói của `FutureTask` và bảo vệ tính ổn định của thread pool.
- **Giải thích / Trả lời:** Khi `ExecutorService.submit(callable)` được gọi, tác vụ được bọc trong `FutureTask`. Phương thức `FutureTask.run()` bao bọc lời gọi `callable.call()` trong khối `try-catch (Throwable ex)`. Nếu có ngoại lệ, `FutureTask` bắt lại và lưu vào biến nội bộ `outcome` qua `setException(ex)`, đồng thời chuyển trạng thái sang `EXCEPTIONAL` (`Future.State.FAILED`). Nhờ vậy, worker thread vẫn sống khỏe mạnh để quay lại pool phục vụ tác vụ tiếp theo. Khi luồng gọi truy xuất lỗi: `future.get()` ném `ExecutionException` bọc ngoại lệ gốc (phải gọi `getCause()`), còn `future.exceptionNow()` (Java 19+, khi `state() == FAILED`) trả về trực tiếp chính `Throwable` gốc mà không bọc thêm tầng nào.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng worker thread sẽ chết và `ThreadPoolExecutor` phải tạo thread mới thay thế cho mỗi ngoại lệ trong `submit()`, hoặc nhầm hành vi của `submit()` với `execute(Runnable)` (vốn cho ngoại lệ thoát thẳng ra `UncaughtExceptionHandler` và kết thúc worker thread).
- **Điểm cộng (Bonus / How to impress):** So sánh rõ `execute(Runnable)` vs `submit(Runnable/Callable)` trong `ThreadPoolExecutor` (silent failure nếu gọi `submit` mà quên gọi `get()`/`exceptionNow()`).

**5. [System Design] Vấn đề gì xảy ra nếu bạn gọi `future.get()` ngay sau khi `submit` một tác vụ trong luồng xử lý HTTP request của web server? Điều này thay đổi ra sao với Virtual Threads (Java 21+)?**
- **Mục đích của câu hỏi:** Đánh giá tư duy kiến trúc hệ thống, chi phí blocking thread và sự chuyển dịch mô hình trong Java hiện đại.
- **Giải thích / Trả lời:** Trên web server dùng platform threads (như Tomcat truyền thống), gọi `future.get()` ngay sau `submit()` là phản mẫu (anti-pattern): luồng xử lý request bị block hoàn toàn, không tận dụng được tính song song mà còn phát sinh thêm chi phí chuyển ngữ cảnh (context switch) và hàng đợi giữa hai thread. Khi cần gọi nhiều dịch vụ độc lập, bạn phải `submit()` tất cả trước (fan-out) rồi mới thu thập kết quả sau (fan-in), hoặc dùng `CompletableFuture` non-blocking. Tuy nhiên, nếu server chuyển sang dùng **Virtual Threads (Java 21+)**, `future.get()` chỉ unmount virtual thread khỏi carrier thread trong thời gian chờ mà không làm tắc nghẽn OS thread. Dù vậy, để tối ưu độ trễ tổng thể khi gọi nhiều API, bạn vẫn nên fork tất cả tác vụ chạy song song (ví dụ qua `ExecutorService` hoặc `StructuredTaskScope`) trước khi gọi `get()` / `join()`, thay vì `submit` rồi `get` tuần tự từng cái một.
- **Sai lầm hay gặp (Điểm trừ):** Khuyên dùng `future.get()` tuần tự cho từng request trên platform thread pool, hoặc nghĩ rằng với Virtual Threads thì chạy tuần tự từng API cũng nhanh ngang chạy song song (thực tế Virtual Threads chỉ giúp tăng throughput chứ không rút ngắn tổng latency của các lời gọi tuần tự).
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ **Throughput vs Latency**: Virtual Threads giải phóng carrier thread khi `future.get()` block (cải thiện throughput/memory), nhưng để giảm latency của 1 request cần tổng hợp nhiều nguồn I/O, vẫn cần chạy song song bằng fan-out hoặc `StructuredTaskScope.ShutdownOnFailure` (fail-fast cancellation).

---

## 8. Exercises (Bài tập thực hành)

- **Basic:** Tạo một `ExecutorService` và submit một `Callable` có vòng lặp in các số từ 1 đến 5, mỗi lần ngủ 1 giây. Luồng main ngủ 2 giây rồi gọi `future.cancel(true)`. Xử lý `InterruptedException` trong `Callable` để dọn dẹp và thoát sớm, sau đó kiểm tra `future.isCancelled()` và `future.state()` (Java 19+) ở luồng main.
- **Implementation:** Viết chương trình submit một `Callable` cố tình ném `IllegalArgumentException("Dữ liệu không hợp lệ")`. Trong luồng main, kiểm tra với `try-catch` cho `future.get()` (lấy `getCause()`) và đối chiếu với cách gọi `future.state()` + `future.exceptionNow()` sau khi `isDone()` là `true`.
- **Modern Java (Java 19+/21+):** Dùng `try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor())` kết hợp `executor.invokeAll(...)` cho 5 tác vụ `Callable` (3 tác vụ thành công, 2 tác vụ ném lỗi ngẫu nhiên). Sau khi `invokeAll` trả về, dùng Java Stream API kết hợp `Future::state`, `Future::resultNow`, và `Future::exceptionNow` để tách riêng danh sách kết quả thành công và danh sách thông điệp lỗi mà không dùng `try-catch` quanh `get()`.

---

## 9. References & Cross References
- **See Also:** [170-FutureTask.md](170-FutureTask.md), [171-CompletableFuture.md](171-CompletableFuture.md), [173-ExecutorService.md](173-ExecutorService.md), [402-Structured-Concurrency.md](../19-Virtual-Threads-Project-Loom/402-Structured-Concurrency.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md).
- **Official Documentation:** [Future Javadoc (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html).
