```yaml
Difficulty: Medium
Prerequisites:
  - 399-Project-Loom
  - 400-Virtual-Threads
  - 401-Carrier-Threads
  - 402-Structured-Concurrency
  - 403-ScopedValue
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Tình huống Migration sang Java 21–25 LTS trong Production)
Production Importance: Extreme (Chuẩn kiểm định hệ thống dùng Virtual Threads an toàn)
Java Version:
  - Java 21 LTS (Lưu ý Pinning với synchronized và Preview APIs)
  - Java 24 / Java 25 LTS (JEP 491 giải quyết synchronized pinning, JEP 506 ScopedValue Final)
```

# 404 - Thực hành tốt nhất với Virtual Threads & Project Loom (Best Practices)

## 1. Learning Objective (Mục tiêu học tập)

Project Loom mang lại khả năng mở rộng vượt trội cho các ứng dụng Java I/O-bound, nhưng việc áp dụng máy móc (như đưa Virtual Threads vào Thread Pool, lạm dụng `ThreadLocal` nặng, hay để tác vụ CPU-bound chiếm dụng Carrier Threads) vẫn có thể gây sập hệ thống hoặc nghẽn tail latency.

Bài học tổng kết này hệ thống hóa **5 nguyên tắc thực hành tốt nhất** cùng lộ trình chuyển đổi thực tế cho các ứng dụng Spring Boot / Java Backend trên cả hai cột mốc **Java 21 LTS** và **Java 25 LTS**.

---

## 2. Năm nguyên tắc vàng khi dùng Virtual Threads

### Quy tắc 1: Không bao giờ đưa Virtual Threads vào Thread Pool
- **Sai (Mô hình cũ):** `Executors.newFixedThreadPool(100, Thread.ofVirtual().factory())`.
- **Đúng:** `Executors.newVirtualThreadPerTaskExecutor()` (mỗi tác vụ tạo một Virtual Thread mới, dùng xong hủy ngay).
- **Lý do:** Chi phí tạo Virtual Thread chỉ khoảng vài trăm nanoseconds. Quản lý hàng đợi và tái sử dụng Virtual Thread vừa thừa overhead vừa làm tăng nguy cơ rò rỉ `ThreadLocal` giữa các tác vụ.

### Quy tắc 2: Kiểm soát Pinning theo đúng phiên bản JDK (Java 21 LTS vs Java 24/25 LTS)
- **Trên Java 21 LTS:** Các khối `synchronized` bọc quanh thao tác blocking I/O hoặc `Object.wait()` gây **pinning Carrier Thread**.
  - Hãy ghi **JFR (Java Flight Recorder)** sự kiện `jdk.VirtualThreadPinned` trên Staging/Load-test (hoặc tham khảo `-Djdk.tracePinnedThreads=full` chỉ trên JDK 21–23).
  - Nếu phát hiện pinning kéo dài tại hot-path, thay `synchronized` bằng **`ReentrantLock`** và `Condition.await()`. *(Các khối `synchronized` cực ngắn chỉ tính toán trong RAM < 1ms thường không cần sửa).*
- **Trên Java 24 / Java 25 LTS (JEP 491):** **`synchronized` không còn gây pinning Carrier Thread!** Bạn không cần viết lại toàn bộ `synchronized` trong các thư viện cũ chỉ để tránh pinning (tuy nhiên vẫn **không** giữ bất kỳ lock nào trong lúc gọi I/O chậm để tránh nghẽn các luồng khác đợi chung lock đó!). Lưu ý cờ `-Djdk.tracePinnedThreads` đã bị xóa từ JDK 24 — luôn dùng **JFR `jdk.VirtualThreadPinned`** để phát hiện pinning còn sót lại do **JNI / native code** hoặc class loading.

### Quy tắc 3: Giới hạn tài nguyên dùng chung bằng `Semaphore`, không bằng Thread Pool
Trước đây, một Thread Pool cố định 50 luồng vô tình bảo vệ Database chỉ chịu được 50 kết nối. Với `newVirtualThreadPerTaskExecutor()`, hàng chục nghìn Virtual Threads có thể gọi xuống DB hoặc API đối tác cùng lúc.
Hãy dùng **`Semaphore`** (kèm connection pool như HikariCP và timeout hợp lý) để giới hạn mức độ đồng thời:

```java
private final Semaphore externalApiGate = new Semaphore(50);

public String callPartnerApi() throws InterruptedException {
    if (!externalApiGate.tryAcquire(2, TimeUnit.SECONDS)) {
        throw new IllegalStateException("Hệ thống đối tác đang quá tải (Backpressure)");
    }
    try {
        return httpClient.call(); // Virtual Thread tự unmount mượt mà khi chờ I/O
    } finally {
        externalApiGate.release();
    }
}
```

### Quy tắc 4: Thận trọng với `ThreadLocal` nặng — ưu tiên `ScopedValue` (Java 25 LTS)
- **Rủi ro:** Nếu 500.000 Virtual Threads mỗi luồng tạo một `ThreadLocal` chứa `byte[]` buffer hoặc parser nặng 100KB, ứng dụng sẽ tiêu tốn 50GB RAM và nổ `OutOfMemoryError`.
- **Hành động:**
  - Không dùng `ThreadLocal` làm bộ nhớ đệm (object pool) trên Virtual Threads — hãy dùng đối tượng bất biến dùng chung (như `DateTimeFormatter`, Jackson `ObjectMapper` thread-safe) hoặc pool kích thước cố định nhỏ.
  - Luôn gọi `ThreadLocal.remove()` trong `finally` cho các context ngắn hạn.
  - Từ **Java 25 LTS (JEP 506 — Final)**, chuyển sang **`ScopedValue`** cho ngữ cảnh chỉ-đọc từ trên xuống và kết hợp **`StructuredTaskScope`** cho fan-out song song.

### Quy tắc 5: Tách biệt tác vụ CPU-bound nặng khỏi Virtual Threads
Virtual Threads sử dụng lập lịch hợp tác (cooperative scheduling): chúng chỉ unmount khi gặp điểm chặn I/O hoặc `LockSupport.park`. Nếu bạn đưa các tác vụ tính toán CPU nặng liên tục (mã hóa RSA lớn, nén video, xử lý ảnh/ML nội bộ) lên Virtual Threads, chúng sẽ chiếm trọn các Carrier Threads của Virtual Thread Scheduler.
- **Hành động:** Chạy tác vụ I/O-bound trên Virtual Threads; định tuyến tác vụ CPU-bound nặng sang một **`ExecutorService` / `ForkJoinPool` riêng giới hạn theo số core CPU**.

---

## 3. Tích hợp thực tế với Spring Boot 3.2+

Khi chạy Spring Boot 3.2+ (khuyến nghị 3.4/3.5+) trên Java 21 LTS hoặc Java 25 LTS:
```properties
spring.threads.virtual.enabled=true
```
Khi bật cấu hình này:
- Embedded Tomcat/Jetty xử lý mỗi HTTP request trên một Virtual Thread mới (không giới hạn bởi pool 200 Platform Threads mặc định; Tomcat chỉ giới hạn tổng kết nối TCP `server.tomcat.max-connections`).
- Các tác vụ `@Async` và listener của Spring Task Execution tự động dùng `VirtualThreadTaskExecutor`.
- **Lưu ý Migration:** Luôn kiểm tra JDBC driver phiên bản mới (PostgreSQL JDBC 42.7+, MySQL Connector/J 8.3+/9.x, HikariCP 5.1+) để tránh pinning nếu còn chạy trên Java 21 LTS, đặt timeout rõ ràng cho mọi HTTP/DB client, và theo dõi metrics JVM heap + GC (`G1GC` hoặc `Generational ZGC`) dưới tải cao.

---

## 4. Interview Questions

**1. [Architecture] Khi bật Virtual Threads, câu nói "Asynchronous/NIO I/O không còn cần thiết trong code ứng dụng nữa" đúng và sai ở khía cạnh nào?**
- **Mục đích của câu hỏi:** Phân biệt tầng lập trình ứng dụng (API level) với tầng hạ tầng OS/JVM (Runtime level).
- **Giải thích / Trả lời:** Đúng ở **API level** đối với phần lớn ứng dụng nghiệp vụ (REST API, CRUD, microservice orchestrator): bạn có thể viết code đồng bộ dễ đọc với `InputStream`, JDBC, `RestClient` mà vẫn đạt khả năng mở rộng cao vì JVM tự chuyển đổi các lời gọi chặn thành non-blocking I/O (`epoll`/`kqueue`) ở tầng OS và unmount Virtual Thread. Tuy nhiên, nó **sai nếu áp dụng cực đoan cho hạ tầng chuyên biệt**: các engine như Netty, Kafka Broker, API Gateway thông lượng siêu lớn hay Reactive Streams có cơ chế **backpressure hai chiều và zero-copy buffer pooling** vẫn phát huy ưu thế rõ rệt nhờ Event Loop ít cấp phát bộ nhớ Heap hơn khi xử lý hàng trăm nghìn kết nối đồng thời cực nhỏ.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ Virtual Threads chạy I/O nhanh hơn NIO trong từng phép đọc mạng đơn lẻ, hoặc bỏ qua hoàn toàn vai trò của Netty ở tầng transport/proxy.
- **Điểm cộng (Bonus / How to impress):** Nhấn mạnh Virtual Threads không giúp một truy vấn DB chạy nhanh hơn từ 100ms xuống 10ms, mà giúp **chi phí chờ 100ms đó không còn khóa chết một OS Thread 1MB**.

**2. [Migration] Nếu công ty nâng cấp từ Java 21 LTS lên Java 25 LTS, hai điểm gì trong cẩm nang best practices cho Virtual Threads thay đổi trực tiếp?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết cập nhật từ LTS 21 sang LTS 25.
- **Giải thích / Trả lời:** Thứ nhất, nhờ **JEP 491 (JDK 24/25)**, từ khóa **`synchronized` không còn gây pinning Carrier Thread** khi có thao tác blocking bên trong, giúp việc migrate code/thư viện cũ sang Virtual Threads an toàn hơn rất nhiều (đồng thời cờ `-Djdk.tracePinnedThreads` đã bị xóa, thay bằng JFR `jdk.VirtualThreadPinned`). Thứ hai, **`ScopedValue` chính thức Final (JEP 506)** ở Java 25 LTS mà không cần cờ `--enable-preview`, giúp thay thế `ThreadLocal` truyền context một cách chính thống trong production.
- **Sai lầm hay gặp (Điểm trừ):** Vẫn giữ script khởi động `-Djdk.tracePinnedThreads=full` khi nâng cấp container lên JDK 25 làm JVM không khởi động được.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng dù JEP 491 hết pinning cho `synchronized`, vẫn nên giữ nguyên tắc **không làm I/O chậm bên trong vùng khóa (`synchronized` hay `ReentrantLock`)** vì điều đó vẫn tạo tranh chấp khóa logic (lock contention) làm tắc nghẽn mọi Virtual Threads khác cần chung monitor đó!

**3. [System Design] Trước khi chuyển sang Virtual Threads, một service đang dùng `ThreadLocal<SimpleDateFormat>` hoặc `ThreadLocal<byte[]>` 64KB để tối ưu tốc độ trên Tomcat 200 threads. Tại sao giữ nguyên code này lên Virtual Threads lại gây sự cố?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy phát hiện bẫy `ThreadLocal` object pooling khi số lượng luồng tăng vọt.
- **Giải thích / Trả lời:** Trên Tomcat 200 Platform Threads, bộ nhớ cho `ThreadLocal` tối đa là $200 \times 64\text{ KB} \approx 12.8\text{ MB}$ vì các thread được tái sử dụng. Khi chuyển sang Virtual Threads (không pool hóa, có thể có 100.000 request đồng thời), mỗi Virtual Thread mới sẽ kích hoạt `ThreadLocal.withInitial(...)` cấp phát một bản sao 64KB riêng -> tổng RAM riêng cho buffer vọt lên **6.4 GB**, kích hoạt GC liên tục hoặc gây `OutOfMemoryError`!
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nghĩ tới lỗi memory leak quên `remove()` mà quên mất bài toán **concurrent memory footprint** khi có nhiều luồng sống đồng thời.
- **Điểm cộng (Bonus / How to impress):** Đưa ra giải pháp đúng: đổi `SimpleDateFormat` sang `DateTimeFormatter` (immutable singleton thread-safe), còn với buffer nặng `byte[]` có thể dùng pool bounded kích thước nhỏ (như `ArrayBlockingQueue` chứa tối đa vài trăm buffer tái sử dụng hoặc `ScopedValue` cho metadata nhẹ).

**4. [Operations] Khi bật `spring.threads.virtual.enabled=true`, làm thế nào kiểm tra ứng dụng thực sự không bị pinning và có đủ backpressure dưới tải cao?**
- **Mục đích của câu hỏi:** Kiểm tra quy trình kiểm thử tải (load test) và observability trên production.
- **Giải thích / Trả lời:** (1) Chạy load test (k6/JMeter/Gatling) mô phỏng cả kịch bản downstream chậm; (2) Bật **JFR** kiểm tra sự kiện `jdk.VirtualThreadPinned` (nếu có event kéo dài > 20ms thì inspect stack trace xem do `synchronized` trên JDK 21 hay do JNI call); (3) Theo dõi `jcmd Thread.dump_to_file -format=json`, JVM Heap usage, HikariCP pending connections và thời gian chờ semaphore để đảm bảo các điểm I/O đều có timeout và `Semaphore`/pool bound bảo vệ downstream.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ test với 10 request lúc dev thấy nhanh hơn rồi đưa thẳng lên production mà không test kịch bản downstream chậm hay spike traffic.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới rủi ro **"Heap bloat dưới tải chậm"** — khi downstream chậm mà thiếu rate limiter/timeout, 200.000 Virtual Threads cùng xếp hàng giữ request DTO trong Heap có thể làm cạn Heap nếu không chặn ở tầng Gateway/Semaphore bằng `tryAcquire(timeout)`.

**5. [Design] Khi nào KHÔNG NÊN bật Virtual Threads (hoặc vẫn phải giữ Platform Thread Pool riêng)?**
- **Mục đích của câu hỏi:** Đánh giá sự tỉnh táo khi áp dụng công nghệ mới.
- **Giải thích / Trả lời:** (1) Các batch/service thuần **CPU-bound** (xử lý ảnh, tính toán khoa học, mã hóa nặng) — nên giữ `ForkJoinPool` hoặc `ThreadPoolExecutor` có kích thước theo số core CPU; (2) Hệ thống gọi nhiều hàm **JNI/C++ native blocking kéo dài** (vì native frames vẫn gây pinning Carrier Thread kể cả trên Java 24/25!); (3) Hệ thống cần kiểm soát chặt bộ nhớ Heap cực thấp (vài chục MB) với số kết nối cố định rất nhỏ hoặc đang chạy trên thư viện Java < 21 cũ chưa kiểm thử concurrency.
- **Sai lầm hay gặp (Điểm trừ):** Mặc định bật Virtual Threads cho toàn bộ mọi thread pool trong JVM kể cả worker tính toán nặng.
- **Điểm cộng (Bonus / How to impress):** Giải thích cách cấu hình song song cả hai trong Spring: bật Virtual Threads cho Tomcat/HTTP I/O mặc định, nhưng định nghĩa một bean `ThreadPoolTaskExecutor` riêng (Platform Threads kích thước `cores`) cho `@Async("cpuTaskExecutor")`.

---

## 5. Exercises

- **Implementation (Semaphore + Virtual Threads + Timeout):** Viết một service giả lập cổng thanh toán cho phép tối đa 5 giao dịch đồng thời (`Semaphore(5)`), mỗi giao dịch tốn 300ms. Tạo 50 Virtual Threads đồng thời gọi qua `tryAcquire(500, TimeUnit.MILLISECONDS)`: đếm số request thành công vs số request bị từ chối nhanh (fail-fast backpressure) để tránh dồn ứ vô hạn.
- **Audit (Chẩn đoán JFR):** Viết một chương trình nhỏ có 1 khối native/blocking (hoặc `synchronized` + `Thread.sleep(100)` trên JDK 21) và xuất file ghi JFR `.jfr`, dùng lệnh `jfr print --events jdk.VirtualThreadPinned <file>.jfr` để đọc stack trace pinning thực tế.

---

## 6. References & Cross References

- **See Also:** [399-Project-Loom.md](399-Project-Loom.md), [400-Virtual-Threads.md](400-Virtual-Threads.md), [401-Carrier-Threads.md](401-Carrier-Threads.md), [402-Structured-Concurrency.md](402-Structured-Concurrency.md), [403-ScopedValue.md](403-ScopedValue.md), [208-Concurrency-Best-Practices.md](../10-Concurrency-Multithreading/208-Concurrency-Best-Practices.md).
- **Official Documentation:**
  - [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
  - [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
  - [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
