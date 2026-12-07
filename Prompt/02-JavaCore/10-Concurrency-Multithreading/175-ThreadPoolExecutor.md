```yaml
Difficulty: Advanced
Prerequisites:
  - 173-ExecutorService
  - 81-BlockingQueue (Kiến thức hàng đợi)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extremely High (Chiếm 80% câu hỏi phỏng vấn Concurrency System Design)
Production Importance: Critical (Thành phần cốt lõi của Tomcat, Spring Boot, gRPC)
Java Version:
  - 1.5
  - 21
```

# 175 - ThreadPoolExecutor (Bản bách khoa toàn thư)

## 1. Mục tiêu học tập (Learning objective)
Các interface như `Executor` hay `ExecutorService` chỉ là hợp đồng API định nghĩa các thao tác gửi và quản lý vòng đời tác vụ. **`java.util.concurrent.ThreadPoolExecutor`** mới là lớp triển khai cốt lõi vận hành thread pool trong Java, cung cấp nền tảng xử lý đồng thời cho hàng loạt máy chủ ứng dụng và framework như Tomcat, Jetty, Spring Boot và gRPC.

Kết thúc bài này, bạn sẽ nắm vững:
- Ý nghĩa của 7 tham số cốt lõi trong hàm khởi tạo `ThreadPoolExecutor` cùng các phương thức quản lý core thread (`prestartAllCoreThreads()`, `allowCoreThreadTimeOut(boolean)`).
- Máy trạng thái vòng đời nội bộ (`Internal Lifecycle State Machine`) với cơ chế đóng gói 32-bit trong `AtomicInteger ctl`.
- Luồng xử lý tác vụ, thứ tự ưu tiên giữa core pool, `workQueue`, maximum pool và 4 chính sách từ chối (`RejectedExecutionHandler`).
- Nguy cơ tràn bộ nhớ (`OutOfMemoryError`) khi cấu hình sai hàng đợi, công thức ước lượng kích thước pool cho bài toán CPU-bound và I/O-bound, cùng vai trò của `ThreadPoolExecutor` trong bối cảnh Java 21+ Virtual Threads.

## 2. Hàm khởi tạo và 7 tham số cốt lõi

Hàm khởi tạo đầy đủ của `ThreadPoolExecutor` bao gồm 7 tham số:

```java
public ThreadPoolExecutor(
    int corePoolSize,
    int maximumPoolSize,
    long keepAliveTime,
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,
    ThreadFactory threadFactory,
    RejectedExecutionHandler handler
)
```

Việc cấu hình đúng từng tham số quyết định trực tiếp độ ổn định của hệ thống khi chịu tải cao:

1. **`corePoolSize` (Số lượng thread cốt lõi):** Số lượng worker thread được duy trì thường trực trong pool ngay cả khi đang nhàn rỗi (ngoại trừ khi bật `allowCoreThreadTimeOut(true)`).
2. **`maximumPoolSize` (Số lượng thread tối đa):** Giới hạn trần tổng số worker thread (bao gồm cả core thread và non-core thread) có thể tồn tại đồng thời trong pool khi `workQueue` đã đầy.
3. **`keepAliveTime` (Thời gian sống tối đa khi nhàn rỗi):** Khoảng thời gian một worker thread dư thừa (vượt quá `corePoolSize`, hoặc cả core thread nếu bật `allowCoreThreadTimeOut(true)`) được phép chờ việc trước khi tự hủy để giải phóng tài nguyên.
4. **`unit` (Đơn vị thời gian của `keepAliveTime`):** Kiểu `TimeUnit` (ví dụ `TimeUnit.SECONDS`, `TimeUnit.MILLISECONDS`) quy đổi giá trị `keepAliveTime`.
5. **`workQueue` (Hàng đợi công việc):** Một `BlockingQueue<Runnable>` dùng để lưu trữ các task đang chờ thực thi khi toàn bộ core thread đều đang bận (ví dụ `ArrayBlockingQueue`, `LinkedBlockingQueue`, `SynchronousQueue`).
6. **`threadFactory` (Nhà máy khởi tạo thread):** Interface `ThreadFactory` dùng để tùy chỉnh cách tạo thread mới (đặt tên có ý nghĩa như `"order-worker-1"`, thiết lập `daemon`, `UncaughtExceptionHandler` hoặc priority), giúp truy vết thread dump và debug sự cố dễ dàng.
7. **`handler` (Chính sách xử lý từ chối):** Một `RejectedExecutionHandler` được kích hoạt khi pool không thể tiếp nhận thêm task (hàng đợi đã đầy và số thread đã đạt `maximumPoolSize`, hoặc pool đang trong quá trình tắt).

### Quản lý khởi tạo và thu hồi core thread
Theo mặc định, `ThreadPoolExecutor` tạo các core thread **lười (lazily)** khi có task gửi vào qua `execute()` hoặc `submit()`, ngay cả khi `corePoolSize > 0`:
- **`prestartCoreThread()`:** Khởi tạo trước đúng 1 core thread đang ở trạng thái chờ nhận việc từ `workQueue` (nếu `workerCount < corePoolSize`). Trả về `true` nếu tạo thành công.
- **`prestartAllCoreThreads()`:** Khởi tạo trước toàn bộ `corePoolSize` thread ngay lúc khởi động ứng dụng và trả về số thread đã tạo. Rất hữu ích để loại bỏ độ trễ khởi tạo ở các request đầu tiên (warm-up) đối với dịch vụ cần độ trễ thấp.
- **`allowCoreThreadTimeOut(boolean value)`:** Mặc định là `false`, tức core thread chờ vô thời hạn bằng `workQueue.take()`. Nếu đặt là `true` (bắt buộc `keepAliveTime > 0`, nếu bằng `0` sẽ ném `IllegalArgumentException`), cả core thread cũng áp dụng thời gian chờ `keepAliveTime` (dùng `workQueue.poll(keepAliveTime, NANOSECONDS)`) và sẽ bị thu hồi khi nhàn rỗi lâu. Phù hợp với các worker pool chạy theo đợt (bursty / batch) để thu hồi bộ nhớ stack khi hệ thống rảnh.

---

## 3. Máy trạng thái vòng đời nội bộ (Internal lifecycle state machine)

Trong mã nguồn OpenJDK (`java.util.concurrent.ThreadPoolExecutor`), pool theo dõi đồng thời hai thông tin quan trọng trong một biến `AtomicInteger` duy nhất là `ctl`:

```java
private final AtomicInteger ctl = new AtomicInteger(ctlOf(RUNNING, 0));
private static final int COUNT_BITS = Integer.SIZE - 3; // 29 bits
private static final int COUNT_MASK = (1 << COUNT_BITS) - 1;

// runState được lưu ở 3 bit cao nhất (MSB)
private static final int RUNNING    = -1 << COUNT_BITS; // 111... (âm)
private static final int SHUTDOWN   =  0 << COUNT_BITS; // 000... (= 0)
private static final int STOP       =  1 << COUNT_BITS; // 001...
private static final int TIDYING    =  2 << COUNT_BITS; // 010...
private static final int TERMINATED =  3 << COUNT_BITS; // 011...

// Tách runState và workerCount từ giá trị ctl 32-bit
private static int runStateOf(int c)     { return c & ~COUNT_MASK; }
private static int workerCountOf(int c)  { return c & COUNT_MASK; }
private static int ctlOf(int rs, int wc) { return rs | wc; }
```

### Tại sao phải đóng gói vào `ctl` 32-bit?
`ThreadPoolExecutor` gộp **`runState` (3 bit cao)** và **`workerCount` (29 bit thấp, tối đa 2^29 - 1 ≈ 536 triệu worker)** vào cùng một biến `AtomicInteger ctl` để mọi thao tác kiểm tra trạng thái pool và tăng/giảm số lượng worker có thể diễn ra **nguyên tử trong một phép CAS (Compare-And-Set)**, tránh việc phải chiếm khóa `mainLock` trên đường dẫn nóng của `execute()`.

### Năm trạng thái của `runState` và quy tắc chuyển đổi

| Trạng thái | Giá trị 3 bit cao | Nhận task mới? | Xử lý task đang nằm trong queue? | Ý nghĩa & điều kiện chuyển tiếp |
| :--- | :--- | :--- | :--- | :--- |
| **`RUNNING`** | `111` (âm) | Có | Có | Trạng thái hoạt động bình thường khi mới khởi tạo. |
| **`SHUTDOWN`** | `000` (`0`) | Không | Có | Chuyển từ `RUNNING` khi gọi `shutdown()`. Tiếp tục rút cạn task trong hàng đợi. |
| **`STOP`** | `001` | Không | Không | Chuyển từ `RUNNING` hoặc `SHUTDOWN` khi gọi `shutdownNow()`. Ngắt (`interrupt`) các worker đang chạy và hủy hàng đợi. |
| **`TIDYING`** | `010` | Không | Không | Đạt được khi `workerCount == 0` (với `SHUTDOWN` đòi hỏi thêm `workQueue` rỗng). Chuẩn bị gọi hook `terminated()`. |
| **`TERMINATED`** | `011` | Không | Không | Sau khi phương thức `terminated()` chạy xong, toàn bộ pool kết thúc hoàn toàn. |

Thứ tự số học được thiết kế tăng dần (`RUNNING < SHUTDOWN < STOP < TIDYING < TERMINATED`), giúp các phép kiểm tra như `c < SHUTDOWN` (tương đương `isRunning(c)`) chỉ tốn một lệnh so sánh số nguyên cực nhanh.

---

## 4. Luồng thực thi và quản lý thread (Execution flow)

Giả sử bạn cấu hình `corePoolSize = 10`, `maximumPoolSize = 20`, và `ArrayBlockingQueue` có `capacity = 100`. Khi gửi liên tiếp các task bằng `execute(Runnable)`:

1. **Bước 1 (Khởi tạo core thread):** Nếu `workerCount < corePoolSize` (dưới 10), `ThreadPoolExecutor` gọi `addWorker(command, true)` để tạo ngay một core thread mới thực thi task đó, kể cả khi có core thread khác đang rảnh.
2. **Bước 2 (Đưa vào hàng đợi `workQueue`):** Khi số worker đã đạt `corePoolSize` (đủ 10), các task tiếp theo sẽ **không** kích hoạt tạo ngay thread thứ 11 mà được đưa vào `workQueue` thông qua `workQueue.offer(command)`. Sau khi `offer` thành công, pool đọc lại `ctl` (double-check) để đảm bảo nếu pool vừa tắt thì xóa task và từ chối, hoặc nếu `workerCount == 0` (ví dụ `corePoolSize == 0` hoặc bật `allowCoreThreadTimeOut`) thì tạo một non-core worker để không làm task bị kẹt trong queue.
3. **Bước 3 (Tạo non-core thread tạm thời):** Chỉ khi `workQueue.offer(command)` trả về `false` (hàng đợi 100 chỗ đã đầy, hoặc đang dùng `SynchronousQueue` có sức chứa 0), pool mới gọi `addWorker(command, false)` để tạo thêm non-core thread từ mức 11 đến tối đa `maximumPoolSize` (20).
4. **Bước 4 (Kích hoạt từ chối):** Khi hàng đợi đã đầy (100 task) và tổng số thread đã chạm trần `maximumPoolSize` (20 task đang chạy), từ task thứ 121 trở đi lời gọi `addWorker(command, false)` thất bại và `reject(command)` sẽ kích hoạt `RejectedExecutionHandler`.

> [!WARNING]
> **Rủi ro tràn bộ nhớ (`OutOfMemoryError`) với hàng đợi không giới hạn:** Nếu sử dụng `new LinkedBlockingQueue<>()` với hàm khởi tạo mặc định (`capacity = Integer.MAX_VALUE`), `workQueue.offer()` gần như luôn trả về `true`. Do hàng đợi không bao giờ đầy, `maximumPoolSize` sẽ không bao giờ phát huy tác dụng và bộ nhớ heap có thể bị lấp đầy bởi hàng triệu task chờ, dẫn đến sập ứng dụng với `OutOfMemoryError`.

---

## 5. Các chính sách từ chối (Rejection policies)

Khi pool quá tải hoặc đã đóng (`SHUTDOWN`/`STOP`), 4 lớp cài đặt sẵn của `RejectedExecutionHandler` xử lý như sau:

1. **`AbortPolicy` (Mặc định):** Ném ra ngoại lệ unchecked `RejectedExecutionException`, giúp caller nhận biết ngay tình trạng quá tải để xử lý fallback hoặc báo lỗi HTTP 429/503.
2. **`CallerRunsPolicy`:** Không ném ngoại lệ mà thực thi trực tiếp `task.run()` ngay trên thread đã gọi `execute()`/`submit()`. Cách này tạo ra **backpressure (áp lực ngược)** tự nhiên vì thread gửi task phải bận chạy task đó nên tạm ngừng đẩy thêm tải vào pool. Lưu ý không dùng nếu caller thread là event-loop thread nhạy cảm với thao tác blocking (như Netty I/O thread).
3. **`DiscardPolicy`:** Âm thầm bỏ qua task mới nhất mà không báo lỗi. Chỉ phù hợp với tác vụ telemetry/metric không quan trọng; nếu dùng cho nghiệp vụ chính sẽ gây mất dữ liệu âm thầm.
4. **`DiscardOldestPolicy`:** Loại bỏ task nằm ở đầu hàng đợi (`workQueue.poll()`, tức task chờ lâu nhất) rồi gọi lại `execute(task)`. Không nên dùng với `PriorityBlockingQueue` vì có thể loại bỏ nhầm task có độ ưu tiên cao nhất, và cần cẩn thận nếu task đang bị bỏ có liên kết với `Future.get()` (có thể khiến caller chờ mãi nếu không hủy `Future`).

---

## 6. Công thức ước lượng kích thước pool (Thread pool sizing)

Khởi tạo quá nhiều platform thread gây lãng phí RAM (mỗi OS thread mặc định tốn khoảng 1 MB stack trên JVM 64-bit) và làm tăng chi phí chuyển đổi ngữ cảnh (context switch) của CPU. Kích thước pool cần dựa trên bản chất tải công việc và kiểm chứng bằng load test thực tế:

### Trường hợp 1: CPU-bound (Tính toán thuần, mã hóa, nén dữ liệu, xử lý ảnh)
- **Đặc điểm:** Thread sử dụng CPU liên tục, ít hoặc không chờ I/O.
- **Công thức khởi điểm:** `N_threads = N_cpu + 1` (với `N_cpu = Runtime.getRuntime().availableProcessors()`). Giá trị `+ 1` nhằm tận dụng CPU nếu một thread tạm dừng do page fault hoặc gián đoạn ngắn. Đặt số thread cao hơn nhiều lần số core vật lý không giúp tăng thông lượng mà làm chậm hơn vì context switch.

### Trường hợp 2: I/O-bound (Gọi database, REST API, đọc ghi đĩa/mạng)
- **Đặc điểm:** Phần lớn thời gian thread bị block ở trạng thái `WAITING` hoặc `TIMED_WAITING` để đợi phản hồi I/O.
- **Công thức tổng quát (Brian Goetz):**
  `N_threads = N_cpu * U_cpu * (1 + W / C)`
  Trong đó `U_cpu` là mức độ tận dụng CPU mục tiêu (`0 < U_cpu <= 1`), `W` là thời gian chờ I/O (wait time), `C` là thời gian tính toán CPU (compute time).
  Ví dụ: với 4 CPU core (`U_cpu = 1.0`), mỗi request xử lý CPU `1 ms` và chờ DB `9 ms` (`W/C = 9`), công thức gợi ý `4 * 1 * (1 + 9) = 40` thread. Trong thực tế production, bạn cần giới hạn thêm bởi sức chứa connection pool của DB, downstream rate limit và đo đạc qua profiling/load test.

---

## 7. Bối cảnh hiện đại (Java 21+): ThreadPoolExecutor vs Virtual Threads + Semaphore

Từ **Java 21 (JEP 444)**, sự ra đời của **Virtual Threads** đã thay đổi căn bản cách thiết kế concurrency cho các tác vụ I/O-bound:

- **Tại sao trước đây cần pool thread?** Platform thread là wrapper trực tiếp của OS thread, chi phí tạo mới lớn và bộ nhớ stack nặng (~1 MB), nên bắt buộc phải tái sử dụng thông qua `ThreadPoolExecutor`.
- **Mô hình Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`):** Virtual thread cực nhẹ do JVM quản lý và lập lịch trên một `ForkJoinPool` nhỏ gồm các carrier thread. Mô hình chuẩn của Java 21+ là tạo một virtual thread mới cho **mỗi tác vụ**, **không bao giờ pool virtual thread** (tránh tạo `ThreadPoolExecutor` với `Thread.ofVirtual().factory()`).
- **Cách giới hạn tài nguyên khi dùng Virtual Threads:** Nếu trước đây bạn dùng `ThreadPoolExecutor` cỡ 50 để vừa quản lý thread vừa giới hạn tối đa 50 request gọi tới database hoặc external API cùng lúc, thì với Virtual Threads bạn dùng `newVirtualThreadPerTaskExecutor()` kết hợp với **`Semaphore(50)`** để điều tiết mức độ đồng thời (concurrency limit):

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;

public class VirtualThreadResourceLimiter {
    private static final Semaphore DB_CONCURRENCY_LIMIT = new Semaphore(50);

    public static void main(String[] args) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 10_000; i++) {
                executor.submit(() -> {
                    DB_CONCURRENCY_LIMIT.acquire();
                    try {
                        callExternalDatabase();
                    } finally {
                        DB_CONCURRENCY_LIMIT.release();
                    }
                    return null;
                });
            }
        }
    }

    private static void callExternalDatabase() throws InterruptedException {
        Thread.sleep(50);
    }
}
```

### Bảng so sánh lựa chọn trong Java 21+

| Tiêu chí | Bounded `ThreadPoolExecutor` (Platform Threads) | `Executors.newVirtualThreadPerTaskExecutor()` + `Semaphore` |
| :--- | :--- | :--- |
| **Bài toán phù hợp nhất** | Tác vụ **CPU-bound**, worker pool cần queue giới hạn chặt và backpressure rõ ràng | Tác vụ **I/O-bound** đồng thời cao (hàng chục nghìn đến hàng triệu request chờ mạng/DB) |
| **Chiến lược quản lý luồng** | Tái sử dụng một tập cố định/giới hạn OS thread | Tạo mới 1 virtual thread cho mỗi task; không pooling |
| **Kiểm soát quá tải / tài nguyên** | Kết hợp `maximumPoolSize`, `BlockingQueue` hữu hạn và `RejectedExecutionHandler` | Dùng `Semaphore` giới hạn số lượng truy cập đồng thời vào tài nguyên downstream |
| **Lưu ý đồng bộ hóa (`synchronized`)** | Không có khái niệm pinning carrier thread | Trên JDK 21–23, I/O blocking trong khối `synchronized` có thể pin carrier thread (đã khắc phục ở **Java 24 - JEP 491**) |

---

## 8. Câu hỏi phỏng vấn (Interview questions)

**1. [Basic] `allowCoreThreadTimeOut(true)` và `prestartAllCoreThreads()` giải quyết vấn đề gì trong `ThreadPoolExecutor`?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng kiểm soát vòng đời core thread thay vì chỉ học thuộc 7 tham số constructor.
- **Giải thích / Trả lời:** Mặc định, `ThreadPoolExecutor` khởi tạo core thread lười (chỉ tạo khi có task được gửi vào) và giữ chúng sống vĩnh viễn dù rảnh rỗi. Gọi `prestartAllCoreThreads()` ép pool khởi tạo ngay toàn bộ `corePoolSize` thread lúc khởi động để giảm độ trễ cho những request đầu tiên. Ngược lại, gọi `allowCoreThreadTimeOut(true)` (yêu cầu `keepAliveTime > 0`) cho phép thu hồi cả core thread nếu chúng nhàn rỗi quá `keepAliveTime`, giúp tiết kiệm bộ nhớ khi hệ thống có thời gian dài không có tải.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng `new ThreadPoolExecutor(10, ...)` vừa khởi tạo xong là đã có sẵn 10 thread đang chạy trong JVM, hoặc đặt `keepAliveTime = 0` rồi gọi `allowCoreThreadTimeOut(true)` dẫn tới `IllegalArgumentException`.
- **Điểm cộng (Bonus / How to impress):** Giải thích rõ ở tầng cài đặt, khi `allowCoreThreadTimeOut` là `false`, worker gọi `workQueue.take()` để chờ vô thời hạn; còn khi là `true`, mọi worker đều gọi `workQueue.poll(keepAliveTime, NANOSECONDS)` trong `getTask()`.

**2. [Deep] Tại sao `ThreadPoolExecutor` ưu tiên đưa task vào `workQueue` cho đến khi đầy rồi mới tạo thêm non-core thread lên tới `maximumPoolSize`? Và biến `ctl` 32-bit đóng vai trò gì trong kiến trúc nội bộ?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về thiết kế OpenJDK của `ThreadPoolExecutor`, chi phí tạo thread ở mức OS và đồng bộ hóa lock-free.
- **Giải thích / Trả lời:** Việc tạo mới OS thread rất tốn kém (cấp phát stack, syscall của hệ điều hành). Khi số thread đã đạt `corePoolSize`, các core thread thường xử lý xong task hiện tại rất nhanh, nên đưa task vào `workQueue` như một vùng đệm để chờ core thread rảnh sẽ tránh tạo thêm thread dư thừa. Chỉ khi hàng đợi đầy (hệ thống thực sự quá tải kéo dài), pool mới tạo thêm non-core thread đến `maximumPoolSize`. Về nội bộ, `ThreadPoolExecutor` đóng gói `runState` (3 bit cao: `RUNNING`, `SHUTDOWN`, `STOP`, `TIDYING`, `TERMINATED`) và `workerCount` (29 bit thấp) vào một `AtomicInteger ctl` duy nhất để kiểm tra trạng thái và cập nhật số lượng worker bằng một phép CAS nguyên tử, tránh tranh chấp khóa `mainLock` trên đường dẫn `execute()`.
- **Sai lầm hay gặp (Điểm trừ):** Hiểu nhầm thứ tự là tăng từ `corePoolSize` lên `maximumPoolSize` trước rồi mới đẩy vào queue, hoặc cho rằng `ctl` chỉ là bộ đếm số task đang chờ.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra ngoại lệ của `SynchronousQueue` (sức chứa 0 nên `offer()` thất bại ngay, đẩy luồng chạy sang nhánh tạo non-core thread lập tức — cơ chế của `newCachedThreadPool`) và mô tả bước double-check `ctl` sau khi `workQueue.offer()` thành công để tránh task bị kẹt khi pool vừa chuyển sang `SHUTDOWN` hoặc `workerCount == 0`.

**3. [Deep] Tại sao các hệ thống production thường tránh dùng `Executors.newFixedThreadPool()` và `Executors.newCachedThreadPool()`, thay vào đó tự khởi tạo `ThreadPoolExecutor` tường minh?**
- **Mục đích của câu hỏi:** Kiểm tra kinh nghiệm thực chiến phòng tránh lỗi `OutOfMemoryError` và kiệt quệ tài nguyên hệ thống.
- **Giải thích / Trả lời:** `Executors.newFixedThreadPool(n)` mặc định dùng `LinkedBlockingQueue` không giới hạn sức chứa (`Integer.MAX_VALUE`). Khi tốc độ nhận request vượt quá tốc độ xử lý, hàng đợi phình to vô hạn gây `OutOfMemoryError`. Ngược lại, `Executors.newCachedThreadPool()` dùng `SynchronousQueue` với `maximumPoolSize = Integer.MAX_VALUE`; khi tải tăng đột biến, pool tạo hàng nghìn đến hàng chục nghìn OS thread dẫn tới cạn RAM cấp phát thread stack và nghẽn CPU vì context switch. Vì vậy, production luôn ưu tiên cấu hình tường minh `ThreadPoolExecutor` với `BlockingQueue` hữu hạn (như `ArrayBlockingQueue` hoặc `LinkedBlockingQueue(capacity)`), đặt `ThreadFactory` có tên rõ ràng và chọn `RejectedExecutionHandler` phù hợp.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói chung chung "không an toàn" mà không chỉ rõ nguyên nhân gốc là loại `BlockingQueue` và giá trị `maximumPoolSize` ẩn bên trong lớp `Executors`.
- **Điểm cộng (Bonus / How to impress):** Đề cập thêm trường hợp `newSingleThreadExecutor()` cũng tiềm ẩn `OOM` vì dùng unbounded `LinkedBlockingQueue`, và nêu rõ việc gắn metric (kích thước queue, active threads, số task bị reject) vào hệ thống giám sát như Micrometer/Prometheus.

**4. [System Design] Khi thiết kế một microservice nhận tải bursty bằng `ThreadPoolExecutor`, bạn kết hợp backpressure và graceful shutdown như thế nào để không làm mất request khi deploy hoặc quá tải?**
- **Mục đích của câu hỏi:** Đánh giá năng lực vận hành thực tế: kiểm soát quá tải, ngăn cascading failure và tắt service an toàn.
- **Giải thích / Trả lời:** Để xử lý burst traffic an toàn, cần cấu hình `BlockingQueue` có dung lượng hữu hạn dựa trên SLA độ trễ (latency budget), tránh queue quá lớn làm tăng tail latency. Chính sách từ chối nên dùng `AbortPolicy` (trả HTTP 429/503 nhanh để client retry/backoff hoặc circuit breaker mở) đối với API công khai, hoặc `CallerRunsPolicy` cho pipeline nội bộ nơi caller có thể chịu chậm lại (nhưng tuyệt đối tránh `CallerRunsPolicy` trên I/O event loop như Netty). Khi tắt ứng dụng (graceful shutdown), gọi `pool.shutdown()` (ngừng nhận request mới, chuyển sang `SHUTDOWN`), chờ hoàn tất các task đang chạy và trong queue bằng `pool.awaitTermination(timeout, unit)`; nếu hết timeout vẫn còn task kẹt, mới gọi `pool.shutdownNow()` (chuyển sang `STOP`, ngắt interrupt các worker) và ghi log cảnh báo những task chưa hoàn thành.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ gọi `shutdown()` mà không có `awaitTermination()`, khiến JVM thoát ngay (nếu là daemon) hoặc cắt ngang giao dịch; hoặc gọi `shutdownNow()` ngay lập tức mà bỏ qua task đang xử lý dở; hoặc để `CallerRunsPolicy` chặn luôn thread của web server event loop.
- **Điểm cộng (Bonus / How to impress):** Nêu rõ rằng `shutdownNow()` hoạt động dựa trên cơ chế `Thread.interrupt()`, nên bản thân task bên trong phải xử lý `InterruptedException` và kiểm tra `Thread.currentThread().isInterrupted()` đúng cách thì mới dừng được; đồng thời lưu ý Spring `ThreadPoolTaskExecutor` (`setWaitForTasksToCompleteOnShutdown(true)`) bọc quy trình này như thế nào.

**5. [System Design] Khi nâng cấp dự án lên Java 21+, có nên thay toàn bộ `ThreadPoolExecutor` bằng `Executors.newVirtualThreadPerTaskExecutor()` không? Nếu một I/O service gọi database chỉ chịu được tối đa 50 kết nối đồng thời thì thiết kế như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy kiến trúc hiện đại (Java 21+) và phân biệt đúng bài toán của Platform Thread Pool vs Virtual Threads.
- **Giải thích / Trả lời:** Không nên thay mù quáng toàn bộ. `Executors.newVirtualThreadPerTaskExecutor()` rất xuất sắc cho tác vụ **I/O-bound** đồng thời cao, nhưng với tác vụ **CPU-bound** nặng, virtual thread vẫn chạy trên số nhân CPU vật lý nên một bounded `ThreadPoolExecutor` (hoặc `ForkJoinPool`) cỡ `N_cpu + 1` giúp kiểm soát tải CPU hiệu quả hơn mà không tạo thêm overhead lập lịch. Quan trọng hơn, với bài toán giới hạn 50 kết nối DB đồng thời: tuyệt đối **không** dùng `ThreadPoolExecutor` cố định 50 virtual thread để pooling (vì virtual thread sinh ra để tạo mới theo từng task, không cần pool). Thay vào đó, hãy dùng `newVirtualThreadPerTaskExecutor()` kết hợp một **`Semaphore(50)`** bọc quanh đoạn truy cập DB (hoặc connection pool kích thước 50 như HikariCP) để chặn concurrency vượt ngưỡng bảo vệ database.
- **Sai lầm hay gặp (Điểm trừ):** Đề xuất tạo `new ThreadPoolExecutor(50, 50, ..., Thread.ofVirtual().factory())` để "tạo pool virtual thread", hoặc nhầm tưởng Virtual Threads làm tăng tốc độ tính toán CPU thuần.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra vấn đề carrier thread pinning khi dùng `synchronized` kết hợp blocking I/O trên Java 21–23 (vốn khuyến nghị chuyển sang `ReentrantLock`) và việc vấn đề pinning đó đã được giải quyết trong **Java 24 (JEP 491)**; đồng thời nhấn mạnh tác động của `ThreadLocal` trên hàng triệu virtual thread và hướng dịch chuyển sang `ScopedValue` (Java 25 LTS).

---

## 9. Bài tập thực hành (Exercises)

- **Basic:** Khởi tạo `ThreadPoolExecutor` với `corePoolSize = 2`, `maximumPoolSize = 4`, `keepAliveTime = 10` giây, `ArrayBlockingQueue<>(2)` và `AbortPolicy`. Dùng vòng lặp `for` submit 8 task (mỗi task chạy `Thread.sleep(3000)`). Quan sát console: 2 task đầu chạy trên core thread, 2 task tiếp theo vào hàng đợi, 2 task tiếp theo kích hoạt thêm 2 non-core thread (tổng 4 thread đang chạy + 2 task trong queue = 6), và từ task thứ 7 trở đi bị từ chối với `RejectedExecutionException`.
- **Implementation:** Đổi `RejectedExecutionHandler` của bài trên sang `CallerRunsPolicy` và in thêm `Thread.currentThread().getName()` trong mỗi task. Quan sát thấy luồng `main` sẽ tự thực thi một số task khi pool + queue đầy, qua đó tự động làm chậm tốc độ vòng lặp `for` submit (hiệu ứng backpressure).
- **Advanced (Lifecycle & Java 21+):**
  1. Thử nghiệm gọi `prestartAllCoreThreads()` và `allowCoreThreadTimeOut(true)` (với `keepAliveTime = 2` giây), in `getPoolSize()` trước khi submit task, ngay sau khi chạy xong task, và sau khi ngủ 3 giây để quan sát core thread được tạo trước và tự thu hồi khi nhàn rỗi.
  2. Trên JDK 21+, viết chương trình gửi 1.000 tác vụ I/O giả lập (`Thread.sleep(100)`) vào `Executors.newVirtualThreadPerTaskExecutor()` nhưng giới hạn tối đa 20 tác vụ truy cập tài nguyên cùng lúc bằng `Semaphore(20)` và kiểm chứng bằng `AtomicInteger` bộ đếm concurrency đỉnh.

---

## 10. Tài liệu tham khảo (References & cross references)
- **See also:** [172-Executor.md](172-Executor.md), [173-ExecutorService.md](173-ExecutorService.md), [176-ForkJoinPool.md](176-ForkJoinPool.md), [185-Semaphore.md](185-Semaphore.md), [400-Virtual-Threads.md](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md).
- **Prerequisites:** [81-BlockingQueue.md](../05-Collections-Framework/81-BlockingQueue.md), [166-Creating-Threads.md](166-Creating-Threads.md).
- **Official documentation:** [ThreadPoolExecutor Javadoc (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html), [Executors Javadoc (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html).
- **Specifications & JEPs:** OpenJDK `java.base/java/util/concurrent/ThreadPoolExecutor.java` (`ctl` bit-packing state machine); JEP 444 (Virtual Threads, JDK 21); JEP 491 (Synchronize Virtual Threads without Pinning, JDK 24).
