```yaml
Difficulty: Medium
Prerequisites:
  - Toàn bộ kiến thức Concurrency từ Bài 163 đến 207
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Very High (Câu hỏi tổng kết thực tiễn & Review mã nguồn đa luồng)
Production Importance: Extreme (Chuẩn mực phòng tránh Deadlock, OOM và nghẽn CPU trong Production)
Java Version:
  - 8 - 21 LTS - 25 LTS
```

# 208 - Các thực hành tốt nhất về Concurrency (Concurrency Best Practices)

## 1. Learning Objective (Mục tiêu học tập)

Lập trình đồng thời rất dễ phát sinh các lỗi khó tái hiện như race condition, deadlock, livelock, rò rỉ bộ nhớ hoặc suy giảm thông lượng nghiêm trọng dưới tải cao. Bài học tổng kết này cung cấp **6 nguyên tắc cốt lõi** giúp bạn thiết kế, đánh giá và bảo trì hệ thống đa luồng Java an toàn, từ mô hình truyền thống (`ThreadPool`, `J.U.C`, `Lock`, `Atomics`) đến kỷ nguyên hiện đại **Java 21–25 LTS (Virtual Threads, Structured Concurrency, ScopedValue, JEP 491)**.

---

## 2. Rule #1: Hạn chế tối đa trạng thái chia sẻ có thể thay đổi (Minimize Shared Mutable State)

> **"Trạng thái dùng chung có thể thay đổi là nguồn gốc chính của mọi lỗi đồng bộ hóa."**

Nếu các luồng không cùng thay đổi một vùng dữ liệu chung, bạn loại bỏ tận gốc race condition, memory visibility issues và nhu cầu khóa phức tạp:

1. **Thiết kế phi trạng thái (Stateless):** Tránh lưu trạng thái theo request vào class field hoặc biến `static`. Truyền dữ liệu qua tham số và biến cục bộ — mỗi luồng có Thread Stack riêng biệt, đảm bảo an toàn luồng tự nhiên.
2. **Đối tượng bất biến (Immutable Objects):** Khi buộc phải chia sẻ dữ liệu giữa nhiều luồng, hãy ưu tiên sử dụng các class bất biến (`record`, `final` fields, defensive copy — xem lại [47-Immutable-Objects.md](../03-OOP/47-Immutable-Objects.md) và [257-Immutability.md](../12-Advanced-Java-Design-and-Best-Practices/257-Immutability.md)). Dữ liệu bất biến cho phép hàng nghìn luồng đọc đồng thời hoàn toàn lock-free.
3. **Cô lập theo luồng (`ThreadLocal` / `ScopedValue`):** Nếu mỗi luồng/request cần giữ context riêng, ưu tiên **`ScopedValue` (Java 25 LTS)** cho ngữ cảnh chỉ-đọc, hoặc dùng `ThreadLocal` kèm bắt buộc `remove()` trong khối `finally`.

---

## 3. Rule #2: Dùng thư viện chuẩn `java.util.concurrent` thay vì tự phát minh

> **"Càng ít tự viết cơ chế khóa thủ công, mã nguồn càng ít lỗi tinh vi."**

Hãy tận dụng các cấu trúc đã được kiểm chứng kỹ lưỡng trong `java.util.concurrent`:
- **Map đa luồng:** Dùng `ConcurrentHashMap` thay cho `Hashtable` hay `Collections.synchronizedMap()` (xem Bài 201 và [75-ConcurrentHashMap.md](../05-Collections-Framework/75-ConcurrentHashMap.md)).
- **Danh sách đọc nhiều, ghi cực hiếm:** Dùng `CopyOnWriteArrayList`.
- **Truyền dữ liệu Producer–Consumer:** Dùng `BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`) hoặc `ConcurrentLinkedQueue` / `LinkedTransferQueue`.
- **Điều phối luồng:** Dùng `CountDownLatch`, `CyclicBarrier`, `Phaser`, `Semaphore` thay cho tự xoay `wait()` / `notifyAll()`.
- **Bộ đếm và cập nhật nguyên tử:** Dùng `AtomicInteger` / `AtomicLong` cho tranh chấp thấp, hoặc **`LongAdder`** cho bộ đếm thống kê có tranh chấp cao (high contention).

---

## 4. Rule #3: Thu hẹp phạm vi khóa và tuyệt đối không gọi I/O khi giữ khóa

> **"Phạm vi khóa càng rộng, điểm nghẽn cổ chai càng lớn."**

Nếu buộc phải dùng `synchronized` hoặc `ReentrantLock`:
- **Chỉ khóa đoạn găng tối thiểu (Critical Section):** Không gắn `synchronized` lên cả phương thức dài nếu chỉ có vài dòng cập nhật trạng thái chung.
- **Không bao giờ giữ khóa trong khi gọi I/O hoặc `Thread.sleep()`:** Đọc DB, gọi HTTP API hay ghi file trong khi đang giữ lock (bao gồm cả bên trong lambda `ConcurrentHashMap.computeIfAbsent()`) sẽ chặn toàn bộ các luồng khác, tạo hiệu ứng dây chuyền làm sập throughput toàn server. Hãy hoàn tất I/O bên ngoài, sau đó mới vào khóa để cập nhật trạng thái trong bộ nhớ.
- **Luôn mở khóa trong `finally` và giữ thứ tự khóa (Lock Ordering):** Khi dùng `ReentrantLock`, đặt `lock.unlock()` ở dòng đầu tiên của `finally`. Nếu cần nhiều khóa cùng lúc, luôn lấy khóa theo cùng một thứ tự toàn cục (canonical order) để phòng tránh deadlock.

---

## 5. Rule #4: Không tự tạo `new Thread()` bừa bãi; quản lý vòng đời Executor rõ ràng

> **"Khởi tạo Platform Thread không giới hạn là nguyên nhân hàng đầu gây tràn RAM và CPU thrashing."**

- Tránh `new Thread(...).start()` trực tiếp trong xử lý request.
- Với **Platform Threads**, dùng `ThreadPoolExecutor` cấu hình tường minh `corePoolSize`, `maximumPoolSize`, **bounded `BlockingQueue`** (tránh `Executors.newFixedThreadPool` unbounded queue dễ gây OOM và `newCachedThreadPool` dễ tạo vô hạn thread), `ThreadFactory` có đặt tên rõ ràng (phục vụ thread dump), và `RejectedExecutionHandler` phù hợp (ví dụ `CallerRunsPolicy` cho backpressure).
- Luôn thực hiện **Graceful Shutdown** (`shutdown()` -> `awaitTermination()` -> `shutdownNow()`), hoặc sử dụng `try (var executor = ...)` với `ExecutorService extends AutoCloseable` từ Java 19+.

---

## 6. Rule #5: Cân nhắc kỹ thuật Lock-Free / CAS đúng ngữ cảnh (và biết giới hạn của nó)

Khi mức độ tranh chấp thấp đến trung bình và thao tác cập nhật đơn giản trên một biến (như cờ trạng thái, bộ đếm đơn lẻ), **CAS / `Atomic*` / `VarHandle`** tránh được chi phí suspend/resume và context switch của OS lock.

Tuy nhiên, **Lock-Free không phải viên đạn bạc cho mọi kịch bản**:
- **Contention Collapse (Sụp đổ do tranh chấp CAS quá cao):** Nếu 64 luồng liên tục chạy vòng lặp `while (!cas(...))` sửa cùng một ô nhớ `AtomicLong`, lưu lượng đồng bộ cache (MESI invalidation traffic) sẽ đốt sạch CPU chỉ để retry thất bại. Trong trường hợp đếm thống kê tần suất cao, hãy dùng **`LongAdder`** (chia ô Striping) hoặc phân mảnh trạng thái.
- **Vấn đề ABA:** Khi giá trị đổi `A -> B -> A`, CAS đơn thuần không nhận biết được (dùng `AtomicStampedReference` nếu cần gắn phiên bản).
- **Cập nhật nhiều biến liên quan:** Khi một invariant liên quan từ 2 biến trở lên cần thay đổi nguyên tử cùng lúc, dùng khóa (`synchronized` / `ReentrantLock`) thường đơn giản, rõ ràng và ít lỗi hơn nhiều so với cố gượng ép nhiều biến Atomic rời rạc.

---

## 7. Rule #6: Áp dụng đúng mô hình Concurrency hiện đại của Java 21–25 LTS

Khi triển khai trên Java 21 LTS và Java 25 LTS, hãy phân tách rõ hai loại tải công việc:

1. **Tác vụ I/O-bound (Web API, DB, RPC):**
   - Sử dụng **Virtual Threads** qua `Executors.newVirtualThreadPerTaskExecutor()` (**không bao giờ đưa Virtual Threads vào Thread Pool**).
   - Dùng **`Semaphore`** để giới hạn số lượng truy cập đồng thời vào tài nguyên hữu hạn (như DB connection pool hoặc API bên thứ ba) thay cho kích thước Thread Pool.
   - Ưu tiên **`StructuredTaskScope`** (Structured Concurrency) để tránh orphan threads khi tách một tác vụ thành nhiều luồng con song song.
2. **Tác vụ CPU-bound (Tính toán nặng, mã hóa, nén dữ liệu):**
   - Tiếp tục dùng **`ForkJoinPool`** hoặc `ThreadPoolExecutor` giới hạn kích thước quanh số core CPU (`N_cores`), **không** chạy trên Virtual Threads vì Virtual Threads lập lịch hợp tác (cooperative) và chỉ unmount khi gặp blocking I/O.
3. **Ngữ cảnh & Khóa với Virtual Threads:**
   - Ưu tiên **`ScopedValue` (chính thức ở Java 25 LTS — JEP 506)** thay cho `ThreadLocal` để truyền context bất biến an toàn, tiết kiệm RAM.
   - Nếu chạy trên **Java 21 LTS**, kiểm tra các điểm `synchronized` bọc quanh thao tác blocking I/O (tránh pinning Carrier Thread bằng JFR `jdk.VirtualThreadPinned`, đổi sang `ReentrantLock` nếu cần). Khi nâng cấp lên **Java 24 / 25 LTS (JEP 491)**, `synchronized` đã có thể unmount Virtual Thread mà không còn gây pinning.

---

## 8. Interview Questions

**1. [System Design] Nêu 3 anti-pattern phổ biến nhất trong code Java đa luồng và cách khắc phục triệt để?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm phòng tránh lỗi thực chiến khi review code.
- **Giải thích / Trả lời:**
  1. **Giữ khóa khi gọi I/O hoặc `Thread.sleep()`:** Khiến hàng loạt luồng khác tắc nghẽn theo (và gây pinning trên Virtual Thread ở JDK 21). *Khắc phục:* Thực hiện I/O bên ngoài vùng khóa.
  2. **Double-Checked Locking (DCL) thiếu `volatile`:** Do instruction reordering, luồng thứ hai có thể nhận được tham chiếu đối tượng chưa khởi tạo xong hoàn toàn. *Khắc phục:* Thêm `volatile` hoặc dùng Initialization-on-demand holder idiom / `enum`.
  3. **Quên `unlock()` hoặc `ThreadLocal.remove()` trong `finally`:** Gây deadlock vĩnh viễn khi có ngoại lệ, hoặc memory leak / rò rỉ dữ liệu người dùng trên ThreadPool. *Khắc phục:* Luôn bọc `try / finally`.
- **Sai lầm hay gặp (Điểm trừ):** Liệt kê các mẹo vặt cú pháp nhỏ thay vì những anti-pattern có thể làm sập hệ thống ở quy mô production.
- **Điểm cộng (Bonus / How to impress):** Bổ sung thêm lỗi thứ 4 trong thời đại mới: tạo `ThreadPool` bằng `Executors.newFixedThreadPool()` với `LinkedBlockingQueue` không giới hạn kích thước gây OOM khi downstream chậm, hoặc gom Virtual Threads vào một fixed pool.

**2. [System Design] Khi thiết kế một in-memory cache dùng chung cho nhiều luồng, bạn chọn `HashMap` bọc `synchronized`, `Hashtable`, hay `ConcurrentHashMap`? Giải thích cơ chế bên dưới của lựa chọn tốt nhất.**
- **Mục đích của câu hỏi:** Kiểm tra tư duy chọn cấu trúc dữ liệu đúng và nắm vững kiến trúc `ConcurrentHashMap` hiện đại (Java 8+).
- **Giải thích / Trả lời:** Chọn **`ConcurrentHashMap`** (hoặc các thư viện chuyên dụng xây dựng trên nền J.U.C như Caffeine nếu cần eviction/TTL). `Hashtable` và `Collections.synchronizedMap(new HashMap<>())` đều dùng một monitor lock duy nhất cho toàn bộ map (Coarse-Grained Lock), khiến mọi thao tác đọc (`get()`) cũng phải xếp hàng chờ nhau. Trong `ConcurrentHashMap` (Java 8+), thao tác **`get()` hoàn toàn Lock-Free** (nhờ đọc `volatile` và `VarHandle`/memory order), thao tác ghi dùng **CAS** khi bucket rỗng và **`synchronized` cục bộ trên từng bucket (per-bin head node)** khi có va chạm, kết hợp `CounterCell[]` để đếm kích thước không contention.
- **Sai lầm hay gặp (Điểm trừ):** Vẫn mô tả `ConcurrentHashMap` (Java 8–25) dùng "Lock Striping chia thành 16 Segment" như Java 7.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng `ConcurrentHashMap` không tự động xóa dữ liệu (eviction) theo kích thước tối đa hay TTL, nên nếu dùng làm cache thực tế cần kết hợp bounded eviction (như Caffeine) để tránh OOM, và tuyệt đối không gọi I/O chậm bên trong `computeIfAbsent()`.

**3. [Deep] Có phải cứ thay `synchronized` / `ReentrantLock` bằng `AtomicLong` hoặc vòng lặp CAS là hiệu năng luôn nhanh hơn không?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về phần cứng CPU cache coherence và hành vi dưới contention cực cao.
- **Giải thích / Trả lời:** Không. Ở mức tranh chấp thấp hoặc trung bình, CAS/Atomics rất nhanh vì tránh được OS context switch. Nhưng ở mức **tranh chấp ghi cực cao** (ví dụ hàng chục luồng cùng tăng 1 biến đếm `AtomicLong` liên tục), phần lớn các luồng bị thất bại khi CAS phải quay vòng retry liên tục, gây bão vô hiệu hóa cache line (MESI cache invalidation traffic / cache ping-pong) làm suy giảm nghiêm trọng thông lượng. Khi đó **`LongAdder`** (phân tán biến đếm ra mảng `Cell[]` đệm tránh false sharing) hoặc gộp batch cục bộ theo luồng sẽ vượt trội hơn nhiều.
- **Sai lầm hay gặp (Điểm trừ):** Tin tuyệt đối rằng "Lock-Free luôn nhanh hơn Lock trong mọi tình huống".
- **Điểm cộng (Bonus / How to impress):** Nhắc tới khái niệm **False Sharing** (các biến độc lập nằm chung một Cache Line 64 bytes) và annotation `@Contended` mà `LongAdder` / `Striped64` sử dụng để tách cell ra các cache line riêng biệt.

**4. [Concurrency Architecture] Trong Java 21–25 LTS, khi đã dùng `Executors.newVirtualThreadPerTaskExecutor()`, làm sao để không làm quá tải Database chỉ chịu được tối đa 50 kết nối đồng thời?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy chuyển đổi từ "giới hạn bằng Thread Pool" sang "giới hạn bằng Resource Barrier".
- **Giải thích / Trả lời:** Không được giới hạn bằng cách nhét Virtual Threads vào một fixed thread pool (vì đi ngược mục đích của Virtual Threads và lãng phí khả năng co giãn). Thay vào đó, hãy dùng **`java.util.concurrent.Semaphore(50)`** (hoặc dựa trên bounded connection pool như HikariCP `maximumPoolSize=50` kèm timeout hợp lý) để kiểm soát mức độ đồng thời (concurrency limiting) khi truy cập DB. Khi Virtual Thread chờ `semaphore.acquire()`, nó tự động unmount gọn nhẹ khỏi Carrier Thread mà không chiếm OS thread.
- **Sai lầm hay gặp (Điểm trừ):** Vẫn tạo `Executors.newFixedThreadPool(50, Thread.ofVirtual().factory())` để "pool hóa" Virtual Threads.
- **Điểm cộng (Bonus / How to impress):** Phân tích rõ giới hạn của `Semaphore` khi áp dụng chung cho toàn cụm microservices (cần thêm Rate Limiter/Bulkhead phân tán hoặc timeout để tránh dồn hàng trăm nghìn Virtual Threads chờ kẹt lâu gây tích tụ heap và timeout chuỗi).

**5. [Best Practice] Làm thế nào để tắt một `ExecutorService` an toàn (Graceful Shutdown) và tránh bị kẹt tiến trình JVM lúc deploy lại ứng dụng?**
- **Mục đích của câu hỏi:** Đánh giá khả năng vận hành hệ thống production không làm rớt request đang xử lý dở.
- **Giải thích / Trả lời:** Không dừng đột ngột tiến trình hoặc quên tắt Executor (vì non-daemon threads giữ JVM không thoát được). Mẫu chuẩn gồm 4 bước: (1) gọi `pool.shutdown()` để ngừng nhận task mới nhưng cho task đang chạy/chờ hoàn tất; (2) gọi `pool.awaitTermination(timeout, unit)` chờ tối đa một khoảng thời gian hợp lý; (3) nếu vẫn còn tác vụ kẹt quá timeout, gọi `pool.shutdownNow()` gửi tín hiệu `interrupt()` và thu lại danh sách task chưa chạy để log; (4) bắt `InterruptedException`, gọi `shutdownNow()` và khôi phục cờ ngắt `Thread.currentThread().interrupt()`. Với tác vụ ngắn cục bộ từ Java 19+, có thể dùng `try (var pool = ...)` (`AutoCloseable`).
- **Sai lầm hay gặp (Điểm trừ):** Chỉ gọi `pool.shutdown()` và tưởng rằng câu lệnh tiếp theo sau `shutdown()` chắc chắn chạy sau khi mọi task đã hoàn thành.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới việc các worker task phải **tôn trọng cơ chế ngắt hợp tác** (không nuốt `InterruptedException` một cách im lặng; luôn kiểm tra `Thread.currentThread().isInterrupted()` trong vòng lặp dài), nếu không `shutdownNow()` cũng không thể dừng chúng.

---

## 9. Exercises

- **Basic (Audit & Refactor):** Cho một lớp `MetricsService` dùng `synchronized` trên toàn bộ phương thức ghi log + tính tổng vào một biến `long count` (trong khi có gọi một hàm ghi file chậm 50ms bên trong khối `synchronized`). Hãy tái cấu trúc lớp đó tách phần I/O ra khỏi vùng khóa và thay biến đếm bằng `LongAdder`.
- **Implementation (Graceful Shutdown + Bounded Pool + Semaphore):**
  1. Tạo một `ThreadPoolExecutor` giới hạn (`core=2, max=4`, `ArrayBlockingQueue(8)`, `CallerRunsPolicy`, custom `ThreadFactory` đặt tên `"worker-"`). Thực thi 20 tác vụ và chạy hàm `shutdownAndAwaitTermination` chuẩn.
  2. Trên Java 21+, viết một demo dùng `try (var executor = Executors.newVirtualThreadPerTaskExecutor())` chạy 500 tác vụ I/O giả lập (`Thread.sleep(100)`) đi qua một `Semaphore(10)` để kiểm chứng tối đa chỉ 10 tác vụ truy cập "DB giả lập" tại cùng một thời điểm trong khi không dùng OS Thread Pool.

---

## 10. References & Cross References

- **See Also:** [47-Immutable-Objects.md](../03-OOP/47-Immutable-Objects.md), [257-Immutability.md](../12-Advanced-Java-Design-and-Best-Practices/257-Immutability.md), [75-ConcurrentHashMap.md](../05-Collections-Framework/75-ConcurrentHashMap.md), [404-Loom-Best-Practices.md](../19-Virtual-Threads-Project-Loom/404-Loom-Best-Practices.md).
- **Prerequisites:** Toàn bộ chuyên đề `10-Concurrency-Multithreading` và `19-Virtual-Threads-Project-Loom`.
- **Official Documentation:**
  - *Java Concurrency in Practice* — Brian Goetz et al.
  - [Package java.util.concurrent (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html)
