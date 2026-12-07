```yaml
Difficulty: Medium
Prerequisites:
  - 172-Executor
  - 168-Callable
  - 169-Future
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Extremely High
Production Importance: Critical (Quản lý vòng đời ThreadPool và tắt server an toàn - Graceful Shutdown)
Java Version:
  - 1.5 (Concurrency API)
  - 19 (Kế thừa AutoCloseable và bổ sung phương thức close())
  - 21 (Executors.newVirtualThreadPerTaskExecutor() chính thức với JEP 444)
```

# 173 - ExecutorService interface

## 1. Learning objective (Mục tiêu học tập)

Nếu `Executor` chỉ là một interface tối giản định nghĩa `execute(Runnable)` và không hỗ trợ quản lý vòng đời, thì `ExecutorService` cung cấp bộ API hoàn chỉnh để gửi tác vụ trả về kết quả và kiểm soát quá trình đóng tài nguyên.

Kết thúc chương này, bạn sẽ nắm vững:
- Cách gửi tác vụ (`submit`) và thực thi hàng loạt (`invokeAll`, `invokeAny`).
- Cơ chế quản lý vòng đời ThreadPool: `shutdown()`, `shutdownNow()`, `awaitTermination()`.
- Mô hình **Java 19+ `ExecutorService extends AutoCloseable`** với `close()` và `try-with-resources`.
- Cách lựa chọn giữa các factory truyền thống (`newFixedThreadPool`, `newCachedThreadPool`, `newSingleThreadExecutor`) và **`Executors.newVirtualThreadPerTaskExecutor()` (Java 21)**.
- Mẫu tắt server an toàn (**Graceful Shutdown**) trong hệ thống backend production.

---

## 2. Inheritance hierarchy & interface definition (Cấu trúc kế thừa và định nghĩa)

Từ **Java 19**, `ExecutorService` kế thừa cả `Executor` và `AutoCloseable`:

```java
public interface ExecutorService extends Executor, AutoCloseable {
    // Nhóm 1: Kiểm soát vòng đời (Lifecycle control)
    void shutdown();
    List<Runnable> shutdownNow();
    boolean isShutdown();
    boolean isTerminated();
    boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException;

    // Bổ sung từ Java 19 (kế thừa từ AutoCloseable)
    @Override
    default void close() { ... }

    // Nhóm 2: Gửi tác vụ trả về Future (Task submission)
    <T> Future<T> submit(Callable<T> task);
    <T> Future<T> submit(Runnable task, T result);
    Future<?> submit(Runnable task);

    // Nhóm 3: Thực thi hàng loạt (Bulk execution)
    <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks)
            throws InterruptedException;
    <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks,
                                  long timeout, TimeUnit unit)
            throws InterruptedException;
    <T> T invokeAny(Collection<? extends Callable<T>> tasks)
            throws InterruptedException, ExecutionException;
    <T> T invokeAny(Collection<? extends Callable<T>> tasks,
                    long timeout, TimeUnit unit)
            throws InterruptedException, ExecutionException, TimeoutException;
}
```

---

## 3. Core features (Các tính năng cốt lõi)

### 3.1. Gửi tác vụ với `submit()`
Ở interface `Executor` cơ bản, khi gọi `execute(Runnable)`, tác vụ chạy mà không trả về tham chiếu theo dõi.
`ExecutorService` bổ sung `submit()` cho cả `Callable<T>` lẫn `Runnable`:
- Phương thức trả về ngay một `Future` để luồng gọi theo dõi hoàn thành (`isDone()`, `state()`), lấy kết quả (`get()`, `resultNow()`), bắt lỗi (`ExecutionException` / `exceptionNow()`), hoặc hủy tác vụ (`cancel()`).
- Với `submit(Runnable)`, giá trị trả về khi `get()` thành công là `null` (hoặc giá trị `result` truyền vào ở `submit(task, result)`), nhưng vẫn giữ được lợi ích đồng bộ hóa và bắt ngoại lệ từ tác vụ nền.

### 3.2. Thực thi hàng loạt với `invokeAll()` và `invokeAny()`
- **`invokeAll(tasks)` / `invokeAll(tasks, timeout, unit)`:** Nhận một tập hợp `Callable` và **chặn (block)** luồng gọi cho đến khi tất cả các tác vụ hoàn thành (hoặc hết timeout). Trả về danh sách `List<Future<T>>` theo đúng thứ tự của collection đầu vào. Kết hợp rất gọn với Java 19 `Future::state` và `Future::resultNow`.
- **`invokeAny(tasks)` / `invokeAny(tasks, timeout, unit)`:** Chạy đồng thời các tác vụ và trả về ngay kết quả của **tác vụ đầu tiên hoàn thành thành công**, đồng thời tự động hủy (`cancel(true)`) các tác vụ đang chạy còn lại để tiết kiệm tài nguyên. Nếu tất cả đều lỗi, phương thức ném `ExecutionException`.

---

## 4. Lifecycle management & Java 19 `AutoCloseable` (Quản lý vòng đời)

Một ứng dụng Java có thể bị treo không thoát được tiến trình nếu bạn quên tắt `ExecutorService` dùng platform thread non-daemon. JVM không thể tự động kết thúc process khi vẫn còn non-daemon thread đang sống chờ việc trong pool.

### 4.1. `shutdown()`, `shutdownNow()`, và `awaitTermination()`
- **Tắt tuần tự `shutdown()`:** Đưa pool vào trạng thái `SHUTDOWN`, từ chối nhận tác vụ mới (nếu tiếp tục gọi `submit()` hoặc `execute()` sẽ ném `RejectedExecutionException` hoặc kích hoạt `RejectedExecutionHandler`). Các tác vụ đang chạy và đang nằm trong hàng đợi vẫn được phép chạy đến khi hoàn tất. Phương thức này **không block** mà trả về ngay.
- **Tắt khẩn cấp `shutdownNow()`:**
  1. Ngừng nhận tác vụ mới.
  2. Rút bỏ toàn bộ tác vụ chưa chạy đang nằm trong queue và trả về dưới dạng `List<Runnable>` để ứng dụng ghi log hoặc lưu vết phục hồi.
  3. Gửi tín hiệu `Thread.interrupt()` đến tất cả worker thread đang chạy tác vụ. (Các tác vụ phải hợp tác bắt `InterruptedException` hoặc kiểm tra `Thread.currentThread().isInterrupted()` để thoát).
- **Chờ hoàn tất `awaitTermination(timeout, unit)`:** Chặn luồng hiện tại tối đa `timeout` cho đến khi tất cả tác vụ kết thúc hẳn (`isTerminated() == true`). Trả về `true` nếu đã tắt hoàn toàn, `false` nếu hết thời gian chờ.

### 4.2. Java 19+: `ExecutorService extends AutoCloseable` và `close()`
Từ **Java 19** (ổn định trong Java 21 LTS), `ExecutorService` triển khai `AutoCloseable` với phương thức mặc định `close()`, cho phép dùng trực tiếp khối **`try-with-resources`**.

**Hành vi chính xác của `default void close()`:**
1. Nếu chưa terminated, gọi `shutdown()` để ngừng nhận tác vụ mới.
2. Vào vòng lặp `awaitTermination(1L, TimeUnit.DAYS)` **chờ đến khi mọi tác vụ đã gửi hoàn tất hẳn** (blocking).
3. Nếu luồng đang gọi `close()` bị gián đoạn (`InterruptedException`), phương thức tự động gọi `shutdownNow()` để ép hủy các tác vụ còn lại, tiếp tục đợi các tác vụ dọn dẹp xong, và khôi phục cờ ngắt `Thread.currentThread().interrupt()` trước khi thoát.

```java
// Mẫu try-with-resources từ Java 19+ / Java 21
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> userFuture = executor.submit(() -> fetchUser(id));
    Future<List<Order>> ordersFuture = executor.submit(() -> fetchOrders(id));

    // Có thể xử lý hoặc đợi bên trong khối try
    System.out.println(userFuture.get() + " - " + ordersFuture.get().size());
} // Tự động gọi executor.close(): đợi toàn bộ tác vụ xong mới thoát khối try
```

> **Lưu ý kiến trúc quan trọng khi dùng `close()`:**
> - **Phù hợp:** Cho các `ExecutorService` có vòng đời ngắn theo phạm vi một batch job, một phương thức, hoặc một request cụ thể (đặc biệt là `Executors.newVirtualThreadPerTaskExecutor()`), nơi bạn muốn đảm bảo mọi tác vụ con đều hoàn thành trước khi ra khỏi block `try`.
> - **Không phù hợp:** Không bọc một **singleton ThreadPool dùng chung toàn ứng dụng** (như bean `ExecutorService` trong Spring Boot) vào `try-with-resources` của từng request (vì sẽ đóng pool sau request đầu tiên). Ngoài ra, `close()` chờ vô thời hạn cho tới khi task kết thúc (trừ khi bị interrupt), nên khi tắt server production vẫn cần dùng pattern `shutdownAndAwaitTermination` có giới hạn timeout rõ ràng.

---

## 5. `Executors` factory methods & Java 21 Virtual Threads

Lớp tiện ích `java.util.concurrent.Executors` cung cấp nhiều factory phổ biến. Từ Java 21, bức tranh này thay đổi đáng kể với sự xuất hiện của Virtual Threads (JEP 444):

| Factory method | Java Version | Cơ chế hàng đợi & luồng | Rủi ro / Hạn chế chính | Trường hợp sử dụng phù hợp |
| :--- | :--- | :--- | :--- | :--- |
| `newFixedThreadPool(n)` | 1.5 | Cố định `n` platform thread; `LinkedBlockingQueue` **không giới hạn** | Rủi ro `OutOfMemoryError` nếu tác vụ xếp hàng quá nhiều | Tác vụ CPU-bound (với `n` ≈ số core) hoặc giới hạn concurrency khi có kiểm soát đầu vào |
| `newCachedThreadPool()` | 1.5 | `SynchronousQueue`; tạo platform thread mới không giới hạn (`Integer.MAX_VALUE`), idle 60s | Tăng đột biến traffic dễ tạo hàng chục nghìn OS thread gây OOM / thrashing | Tác vụ bất đồng bộ ngắn hạn với tải đầu vào đã được kiểm soát chặt |
| `newSingleThreadExecutor()` | 1.5 | 1 platform thread; `LinkedBlockingQueue` **không giới hạn** | Rủi ro OOM nếu queue tăng vô hạn; bottleneck tuần tự | Đảm bảo thứ tự thực thi FIFO tuyệt đối (event loop, ghi log tuần tự) |
| **`newVirtualThreadPerTaskExecutor()`** | **21 (JEP 444)** | **Không dùng pool (unpooled)**; mỗi task tạo 1 Virtual Thread mới chạy trên carrier pool | Không phù hợp cho tác vụ CPU-bound nặng hoặc code giữ `synchronized` quá lâu với blocking I/O ở JDK < 24 | **Tác vụ I/O-bound độ đồng thời cao** (gọi HTTP, DB, RPC), kết hợp tốt với `try-with-resources` |

### Khi nào nên dùng `try-with-resources` với `newVirtualThreadPerTaskExecutor()`?
Vì tạo Virtual Thread cực nhẹ (stack cấp phát linh hoạt trên Heap chỉ vài trăm byte đến vài KB thay vì 1MB native stack của OS thread), mô hình "tạo executor mới theo phạm vi tác vụ rồi tự động đóng" trở nên tự nhiên và an toàn:

```java
// Fan-out 10.000 lời gọi I/O song song trong phạm vi một nghiệp vụ
List<Future<String>> results = new ArrayList<>();
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        int taskId = i;
        results.add(executor.submit(() -> callDownstreamService(taskId)));
    }
} // Đảm bảo cả 10.000 virtual threads đã kết thúc trước khi chạy dòng tiếp theo!

List<String> payloads = results.stream()
    .filter(f -> f.state() == Future.State.SUCCESS)
    .map(Future::resultNow)
    .toList();
```

> **Quy tắc vàng với Virtual Threads:**
> 1. **Tuyệt đối không gom Virtual Thread vào Thread Pool** (không tạo `Executors.newFixedThreadPool(100, Thread.ofVirtual().factory())`). Nếu cần giới hạn số lượng truy cập đồng thời tới Database hoặc API ngoài (rate/concurrency limit), hãy dùng `Semaphore`.
> 2. Nếu bạn cần **hủy chéo tự động (fail-fast)** khi một trong các tác vụ con thất bại thay vì đợi tất cả kết thúc trong `close()`, hãy ưu tiên **`StructuredTaskScope`** (Java 21+ Preview / Java 25 JEP 505).

---

## 6. Execution flow analysis: Graceful shutdown pattern (Mẫu tắt server an toàn)

Khi tắt ứng dụng dài hạn (như Spring Boot / Tomcat nhận SIGTERM), bạn cần cấu hình shutdown timeout để tránh cả hai thái cực: mất dữ liệu do ngắt ngang ngay lập tức, hoặc treo server mãi mãi vì một task bị kẹt. Dưới đây là mẫu chuẩn trong JDK Javadoc:

```java
void shutdownAndAwaitTermination(ExecutorService pool) {
    pool.shutdown(); // 1. Từ chối nhận tác vụ mới, cho phép tác vụ đang chạy/trong queue tiếp tục
    try {
        // 2. Chờ tối đa 60 giây để các tác vụ hiện tại hoàn thành bình thường
        if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
            pool.shutdownNow(); // 3. Quá hạn -> ép hủy bằng Thread.interrupt()
            // 4. Chờ thêm 60 giây để tác vụ dọn dẹp sau tín hiệu interrupt
            if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
                System.err.println("Pool không thể tắt hoàn toàn sau thời gian chờ!");
            }
        }
    } catch (InterruptedException ie) {
        // Luồng đang thực hiện shutdown cũng bị ngắt
        pool.shutdownNow();
        Thread.currentThread().interrupt(); // Khôi phục cờ ngắt
    }
}
```

---

## 7. Interview questions (Câu hỏi phỏng vấn)

**1. [Basic] Khi gọi `shutdownNow()`, danh sách `List<Runnable>` trả về chứa những gì? Nó có chứa các tác vụ đang chạy bị ép dừng không?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết chính xác về hành vi xử lý hàng đợi và tác vụ đang chạy khi tắt khẩn cấp.
- **Giải thích / Trả lời:** Danh sách `List<Runnable>` trả về **chỉ chứa các tác vụ đang nằm chờ trong hàng đợi (`BlockingQueue`)** và chưa kịp bắt đầu thực thi. Nó **không chứa** các tác vụ đang chạy bị gửi tín hiệu ngắt (`Thread.interrupt()`). Các tác vụ đang chạy phải tự bắt `InterruptedException` hoặc kiểm tra cờ `isInterrupted()` để dừng lại và dọn dẹp tài nguyên.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời rằng `shutdownNow()` trả về cả các tác vụ đang chạy bị ngắt giữa chừng, hoặc nghĩ rằng gọi `shutdownNow()` chắc chắn dừng ngay mọi thread bất kể code bên trong có xử lý interrupt hay không.
- **Điểm cộng (Bonus / How to impress):** Biết cách dùng danh sách `List<Runnable>` trả về để ghi log cảnh báo hoặc đẩy lại vào cơ sở dữ liệu/queue bền vững (dead-letter/retry) nếu hệ thống không cho phép mất tác vụ khi shutdown khẩn cấp.

**2. [Intermediate] Tại sao phương thức `submit(Runnable task)` lại trả về `Future<?>` trong khi `Runnable` không có giá trị trả về? Lợi ích so với `execute(Runnable)` là gì?**
- **Mục đích của câu hỏi:** Hiểu sự khác biệt về đồng bộ hóa và quản lý ngoại lệ giữa `Executor.execute()` và `ExecutorService.submit()`.
- **Giải thích / Trả lời:** Dù `future.get()` sau `submit(Runnable)` trả về `null`, đối tượng `Future<?>` vẫn mang lại 3 giá trị thiết thực:
  1. **Đồng bộ hoàn tất:** Cho phép luồng gọi biết chính xác khi nào tác vụ chạy xong thông qua `get()`, `isDone()`, hoặc `state()` (Java 19+).
  2. **Bắt lỗi có kiểm soát:** Nếu `Runnable` ném runtime exception, `submit()` bọc nó vào `Future` (trạng thái `FAILED`) để ném `ExecutionException` khi gọi `get()`, giúp worker thread trong pool không bị chết đột ngột và không bị rơi vào `UncaughtExceptionHandler`.
  3. **Khả năng hủy:** Có thể hủy tác vụ trước hoặc trong khi chạy bằng `future.cancel(true)`.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `submit(Runnable)` và `execute(Runnable)` giống hệt nhau về cách xử lý exception, hoặc tưởng rằng nếu không gọi `get()` trên `Future<?>` thì ngoại lệ vẫn tự động in ra log như `execute()`.
- **Điểm cộng (Bonus / How to impress):** Cảnh báo ngược lại rằng chính vì `submit()` nuốt exception vào bên trong `FutureTask`, nếu lập trình viên gọi `submit()` kiểu "fire-and-forget" mà không gọi `get()`/`exceptionNow()`, lỗi nghiệp vụ sẽ biến mất âm thầm nếu trong task không tự `try-catch` ghi log.

**3. [Deep] Từ Java 19, `ExecutorService` kế thừa `AutoCloseable` với `close()`. Hành vi của `close()` khác gì so với `shutdown()`, và khi nào không nên dùng `try-with-resources` cho `ExecutorService`?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức Java 19–21+ và khả năng vận dụng `AutoCloseable` đúng bối cảnh kiến trúc.
- **Giải thích / Trả lời:** `shutdown()` là lệnh không chặn (non-blocking): nó chỉ ngừng nhận task mới và trả về ngay lập tức, không chờ task đang chạy kết thúc. Ngược lại, `close()` là lệnh **chặn (blocking)**: nó gọi `shutdown()`, sau đó lặp gọi `awaitTermination(1, TimeUnit.DAYS)` cho đến khi toàn bộ tác vụ hoàn thành hẳn; nếu luồng gọi bị interrupt thì tự gọi `shutdownNow()`, chờ dọn dẹp xong rồi khôi phục interrupt flag. Không nên dùng `try-with-resources` cho singleton `ExecutorService` dùng chung toàn ứng dụng (vì thoát block là pool bị đóng ngay), hoặc trong tình huống cần timeout giới hạn (vì `close()` sẽ đợi vô thời hạn nếu một tác vụ bị treo và không có tín hiệu interrupt).
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `close()` sẽ gọi ngay `shutdownNow()` để cắt bỏ tất cả tác vụ đang chạy khi ra khỏi khối `try`, hoặc nghĩ `close()` trả về ngay giống `shutdown()`.
- **Điểm cộng (Bonus / How to impress):** Nêu được kịch bản sử dụng chuẩn nhất của `try-with-resources` là kết hợp với `Executors.newVirtualThreadPerTaskExecutor()` trong phạm vi xử lý một lô công việc (structured fan-out/fan-in) để đảm bảo không rò rỉ luồng con.

**4. [Deep] So sánh `Executors.newCachedThreadPool()` (Java 5) và `Executors.newVirtualThreadPerTaskExecutor()` (Java 21). Tại sao tuyệt đối không nên gom Virtual Thread vào một `FixedThreadPool`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về kiến trúc OS thread vs Virtual Thread (Project Loom) và thiết kế pool.
- **Giải thích / Trả lời:** `newCachedThreadPool()` tạo các **platform thread (OS thread)** theo nhu cầu với giới hạn `Integer.MAX_VALUE`; nếu có 50.000 request đến cùng lúc, nó có thể sinh hàng chục nghìn OS thread, tiêu tốn hàng chục GB RAM cho native stack và gây sập JVM (`OutOfMemoryError`) hoặc nghẽn context switch. Ngược lại, `newVirtualThreadPerTaskExecutor()` tạo mới một **Virtual Thread** cho mỗi task (unpooled), lưu stack trên Java Heap và được ghép kênh (M:N) lên số ít carrier platform thread nên chịu tải hàng trăm nghìn tới hàng triệu tác vụ I/O đồng thời rất nhẹ nhàng. Không bao giờ nên bọc Virtual Thread vào `FixedThreadPool` vì mục đích của pool là tái sử dụng tài nguyên đắt đỏ (OS thread), trong khi Virtual Thread được thiết kế để "tạo rẻ, dùng một lần rồi bỏ"; gom vào pool cố định vừa lãng phí hàng đợi vừa làm mất lợi thế mở rộng đồng thời.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng dùng `newVirtualThreadPerTaskExecutor()` sẽ giúp tăng tốc tác vụ **CPU-bound** nhanh hơn số nhân CPU vật lý, hoặc tạo `newFixedThreadPool(500, Thread.ofVirtual().factory())` để "giới hạn tải DB".
- **Điểm cộng (Bonus / How to impress):** Chỉ ra cách giới hạn đồng thời đúng chuẩn với Virtual Threads là dùng **`Semaphore`** (chặn bớt luồng trước khi gọi DB/API ngoài chứ không pool virtual thread), đồng thời nhắc tới cải tiến của Java 24 (JEP 491) gỡ bỏ hiện tượng pinning với khối `synchronized` khi virtual thread gặp blocking I/O.

**5. [System Design] Điều gì xảy ra nếu dùng `invokeAll()` chạy 10 tác vụ trong đó có 1 tác vụ bị treo kết nối DB vô thời hạn? Làm sao thiết kế Graceful Shutdown cho một dịch vụ backend dùng `ExecutorService`?**
- **Mục đích của câu hỏi:** Kiểm tra năng lực phòng chống thắt cổ chai (head-of-line blocking) và kỹ năng vận hành hệ thống production.
- **Giải thích / Trả lời:** `invokeAll(tasks)` không tham số timeout sẽ chặn luồng gọi cho đến khi **tất cả** 10 tác vụ kết thúc. Nếu 1 tác vụ kẹt vô hạn, luồng gọi (ví dụ HTTP request thread) sẽ bị treo vĩnh viễn; khi có nhiều request tương tự, toàn bộ thread pool của web server sẽ cạn kiệt và sập hệ thống. Cách xử lý là luôn dùng `invokeAll(tasks, timeout, unit)` có timeout rõ ràng (các task quá hạn sẽ tự bị cancel) và thiết lập socket/query timeout ở tầng driver. Khi thiết kế Graceful Shutdown cho server, dùng mẫu hai pha `shutdownAndAwaitTermination`: gọi `shutdown()`, đợi `awaitTermination(timeout)` cho tác vụ hiện tại kết thúc sạch; nếu quá hạn mới gọi `shutdownNow()` kèm một đợt `awaitTermination` ngắn để thu hồi tài nguyên và ghi log các task bị bỏ dở.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `invokeAll(tasks)` không timeout, hoặc khi tắt server chỉ gọi mỗi `shutdown()` rồi thoát luôn (mất kết nối/dữ liệu đang ghi dở) hoặc chỉ gọi `shutdownNow()` ngay lập tức.
- **Điểm cộng (Bonus / How to impress):** Giải thích cách phối hợp `Graceful Shutdown` ở tầng Load Balancer / Kubernetes (`SIGTERM` + `preStop` ngừng đẩy traffic mới) với `ExecutorService` (`ThreadPoolTaskExecutor` trong Spring `setWaitForTasksToCompleteOnShutdown(true)` và `setAwaitTerminationSeconds(...)`).

---

## 8. Exercises (Bài tập thực hành)

- **Basic:** Tạo một `ExecutorService` với `Executors.newFixedThreadPool(2)`, submit 3 tác vụ `Callable` (mỗi tác vụ ngủ 2 giây rồi trả về tên thread). Sau đó gọi ngay `shutdown()`, thử submit thêm tác vụ thứ 4 để quan sát ngoại lệ `RejectedExecutionException` và in kết quả của 3 tác vụ trước.
- **Implementation:** Áp dụng mẫu `shutdownAndAwaitTermination` vào một chương trình mẫu. Đưa vào pool hai tác vụ: một tác vụ biết kiểm tra `!Thread.currentThread().isInterrupted()` và một tác vụ có vòng lặp vô tận không kiểm tra cờ interrupt. Quan sát sự khác biệt khi `shutdownNow()` được kích hoạt sau timeout.
- **Modern Java (Java 21):** Dùng `try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor())` để submit 10.000 tác vụ giả lập chờ I/O (`Thread.sleep(Duration.ofMillis(500))`). Đo tổng thời gian thực thi của khối `try` và đối chiếu với `Executors.newFixedThreadPool(200)` để thấy sức mạnh xử lý I/O đồng thời của Virtual Threads và tính tiện lợi của `AutoCloseable`.

---

## 9. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [174-ScheduledExecutorService.md](174-ScheduledExecutorService.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md), [400-Virtual-Threads.md](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md), [402-Structured-Concurrency.md](../19-Virtual-Threads-Project-Loom/402-Structured-Concurrency.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md), [169-Future.md](169-Future.md).
- **Official Documentation:** [ExecutorService Javadoc (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html), [Executors Javadoc (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html).
