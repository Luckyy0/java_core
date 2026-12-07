```yaml
Difficulty: Medium
Prerequisites:
  - 399-Project-Loom
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cách tạo, cơ chế Continuation, và nguyên tắc không pool Virtual Thread)
Production Importance: Extreme (Chuẩn mới cho xử lý tác vụ I/O-bound từ Java 21+)
Java Version:
  - Java 21+ (Final - JEP 444)
```

# 400 - Luồng ảo (Virtual Threads) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

**Virtual Thread** (JEP 444, chính thức từ Java 21 LTS) là một thể hiện (instance) hoàn chỉnh của `java.lang.Thread`, nhưng không gắn cố định với một OS Thread trong suốt vòng đời. Nó được quản lý hoàn toàn ở tầng JVM user-space, có kích thước rất nhẹ và được thiết kế theo mô hình **tạo mới cho từng tác vụ rồi hủy bỏ (lightweight & disposable)** thay vì tái sử dụng trong Thread Pool.

Kết thúc bài học này, bạn sẽ nắm vững:
- Sự khác biệt kiến trúc giữa **Platform Thread** và **Virtual Thread** (bao gồm cơ chế `Continuation` trên Heap).
- 3 cách khởi tạo Virtual Thread và các bất biến bắt buộc (always daemon, `NORM_PRIORITY`, `isVirtual()`).
- Tư duy cốt lõi **"Không bao giờ pool hóa Virtual Threads"** và cách quan sát chúng qua `jcmd Thread.dump_to_file`.

---

## 2. Platform Thread vs Virtual Thread

| Tiêu chí | Platform Thread (Truyền thống) | Virtual Thread (Java 21+, JEP 444) |
| :--- | :--- | :--- |
| **Ánh xạ OS** | 1:1 với một OS Thread (Kernel-managed) | M:N lên tập các Carrier Platform Threads (JVM-managed) |
| **Lưu trữ Call Stack** | Stack vùng nhớ OS cố định lớn (~1MB virtual stack) | Đối tượng **`Continuation`** (stack chunks) cấp phát linh hoạt trên **Java Heap** |
| **Chi phí khởi tạo** | Cao (vào OS kernel space, ~0.1–1ms) | Rất thấp (vài trăm nanoseconds ở user-space) |
| **Số lượng khả thi** | Vài nghìn trên một máy chủ thông thường | Hàng trăm nghìn đến hàng triệu luồng đồng thời |
| **Trạng thái Daemon & Priority** | Có thể bật/tắt `setDaemon()`, thay đổi Priority `1..10` | **Luôn là Daemon** (`setDaemon(false)` ném `IllegalArgumentException`) và **Priority cố định là `Thread.NORM_PRIORITY (5)`** |
| **Phù hợp nhất** | Tác vụ **CPU-bound** nặng, hoặc native/JNI kéo dài | Tác vụ **I/O-bound** (gọi DB, REST/gRPC, đọc ghi network/file chờ đợi nhiều) |

---

## 3. Cơ chế nội bộ: `Continuation` trên Java Heap

Đằng sau lớp `VirtualThread` là một nguyên thủy nội bộ của JVM gọi là **`Continuation`** (`jdk.internal.vm.Continuation`):
- Một `Continuation` bao gồm đoạn code cần chạy và toàn bộ khung ngăn xếp (stack frames) của nó được lưu dưới dạng **stack chunks trên Java Heap**.
- Khi Virtual Thread chạy trên một Carrier Thread và gặp điểm chặn (như `LockSupport.park()`, `Socket.read()`, `Thread.sleep()`), JVM gọi `Continuation.yield()` để **đóng băng toàn bộ call stack** tại đúng khung hàm hiện tại xuống Heap và giải phóng Carrier Thread cho Virtual Thread khác dùng.
- Khi sự kiện I/O hoàn tất, scheduler lên lịch gọi lại `continuation.run()`, khôi phục stack frames lên một Carrier Thread rảnh (có thể khác với Carrier Thread ban đầu) và chạy tiếp chính xác ở dòng lệnh kế tiếp.

---

## 4. Ba cách tạo và chạy Virtual Thread trong Java 21+

### Cách 1: Khởi chạy trực tiếp (`Thread.startVirtualThread`)
```java
Thread vt = Thread.startVirtualThread(() -> {
    System.out.println("Đang chạy trên: " + Thread.currentThread());
    System.out.println("Là Virtual Thread? " + Thread.currentThread().isVirtual()); // true
});
vt.join();
```
*(Kết quả in ra có dạng `VirtualThread[#22]/runnable@ForkJoinPool-1-worker-1`.)*

### Cách 2: Dùng `Thread.Builder` (`Thread.ofVirtual()`)
Cho phép đặt tên chuẩn (rất hữu ích khi đọc thread dump/JFR), gắn `UncaughtExceptionHandler`, hoặc tạo ở trạng thái chưa chạy (`unstarted`):
```java
Thread vThread = Thread.ofVirtual()
    .name("order-worker-", 1) // Tự đánh số: order-worker-1, order-worker-2...
    .uncaughtExceptionHandler((t, ex) -> System.err.println(t.getName() + " lỗi: " + ex))
    .unstarted(() -> {
        System.out.println("Thực thi bởi " + Thread.currentThread().getName());
    });
vThread.start();
```
*(Tương tự, `Thread.ofVirtual().factory()` trả về `ThreadFactory` để truyền vào thư viện hoặc `Executors`).*

### Cách 3: Dùng `Executors.newVirtualThreadPerTaskExecutor()` (Khai thác `try-with-resources`)
`ExecutorService` này **không dùng pool**: mỗi tác vụ được `submit()` sẽ sinh ra một Virtual Thread mới và kết thúc luôn sau khi chạy xong:
```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            Thread.sleep(Duration.ofMillis(500));
            return "OK";
        });
    }
} // close() (từ Java 19+) tự động chờ toàn bộ 100.000 Virtual Threads hoàn thành!
```

---

## 5. Nguyên tắc thiết kế: Tuyệt đối không Pool hóa Virtual Threads

Thread Pool tồn tại chỉ vì Platform Thread quá đắt để tạo mới và chiếm nhiều bộ nhớ stack cố định. Virtual Thread rẻ tới mức việc duy trì hàng đợi, kiểm tra tái sử dụng và dọn dẹp state (`ThreadLocal` cũ) trong một pool còn tốn chi phí và dễ gây bug rò rỉ context hơn là tạo mới trực tiếp.

- **Sai (Anti-pattern):** `Executors.newFixedThreadPool(100, Thread.ofVirtual().factory())`.
- **Đúng:** `Executors.newVirtualThreadPerTaskExecutor()`, và nếu cần giới hạn số lượng truy cập đồng thời vào một tài nguyên hữu hạn (như DB hay API đối tác), hãy dùng **`Semaphore(N)`** (chi tiết tại Bài 404).

---

## 6. Quan sát & Debug hàng triệu Virtual Threads (`jcmd`)

Nếu dùng lệnh `jstack` truyền thống cho 500.000 Virtual Threads, output văn bản sẽ quá tải và thiếu cấu trúc. Từ JDK 21, OpenJDK bổ sung lệnh **`jcmd`** xuất snapshot có phân cấp nhóm theo Executor / `StructuredTaskScope`:

```bash
jcmd <PID> Thread.dump_to_file -format=json threads-dump.json
# Hoặc định dạng plain text:
jcmd <PID> Thread.dump_to_file -format=plain threads-dump.txt
```
Lưu ý rằng `ThreadMXBean` cũng được điều chỉnh để không liệt kê toàn bộ triệu Virtual Threads gây treo các công cụ JMX cũ.

---

## 7. Common Mistakes & Edge Cases

- **Quên giữ luồng `main` đợi Virtual Threads hoàn thành:** Vì mọi Virtual Thread **luôn là daemon thread**, nếu luồng `main` khởi tạo bằng `Thread.startVirtualThread(...)` rồi thoát luôn mà không gọi `vt.join()` hoặc đóng qua `try (var exec = ...)`, JVM sẽ tắt ngay lập tức trước khi Virtual Thread kịp chạy xong.
- **Đặt `thread.setPriority(Thread.MAX_PRIORITY)` hay `setDaemon(false)`:** Không có hiệu lực tăng ưu tiên (`setPriority` luôn bị giữ ở `5`) và `setDaemon(false)` ném `IllegalArgumentException`.
- **Gọi `Thread.getAllStackTraces()`:** Chỉ trả về stack traces của Platform Threads, không bao gồm Virtual Threads.

---

## 8. Interview Questions

**1. [Basic] Làm sao kiểm tra một luồng hiện tại có phải Virtual Thread không và vì sao Virtual Thread luôn phải là daemon thread?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức API cơ bản và vòng đời thoát JVM.
- **Giải thích / Trả lời:** Gọi `Thread.currentThread().isVirtual()` (trả về `boolean`, có từ Java 21). Virtual Thread luôn là daemon thread và không thể chuyển thành non-daemon (`setDaemon(false)` ném `IllegalArgumentException`) vì chúng có thể tồn tại với số lượng hàng triệu; theo thiết kế JVM, chương trình chỉ giữ JVM sống bởi các non-daemon Platform Threads (như luồng `main` hoặc web server acceptor), còn các tác vụ nền dùng Virtual Thread phải được đồng bộ chờ kết thúc tường minh qua `join()`, `ExecutorService.close()` hoặc `StructuredTaskScope`.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `Thread.startVirtualThread(...)` trong hàm `main()` để test nhanh rồi thấy chương trình thoát ngay mà không in gì, tưởng Virtual Thread bị lỗi không chạy.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra rằng ngay cả khi một Virtual Thread đang chạy hoặc bị park, nó vẫn không ngăn cản quá trình tắt JVM nếu tất cả non-daemon platform threads đã kết thúc.

**2. [Internal] Virtual Thread lưu Call Stack ở đâu và cơ chế chuyển đổi khi gặp Blocking I/O diễn ra như thế nào?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về mô hình `Continuation` của Project Loom.
- **Giải thích / Trả lời:** Call stack của Virtual Thread được lưu dưới dạng các **stack chunk objects trên Java Heap**, quản lý bởi `Continuation`. Khi đang chạy trên Carrier Thread mà gặp điểm chặn hợp tác (như `Thread.sleep`, `LockSupport.park`, `Socket.read`), JVM sao lưu các frame cần thiết xuống chunk trên Heap (**unmount / yield**) và trả Carrier Thread rảnh về `ForkJoinPool`. Khi sự kiện I/O sẵn sàng, Virtual Thread được xếp hàng để một Carrier Thread bất kỳ nạp lại (**mount**) và chạy tiếp từ đúng vị trí tạm dừng.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ Virtual Thread giữ cố định 1MB stack riêng ở vùng native memory giống Platform Thread nên vẫn sợ tốn 1GB RAM cho 1000 luồng.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới tác động tới Garbage Collection: vì stack frames của Virtual Thread nằm trên Heap, khi Virtual Thread bị park lâu với cây dữ liệu local lớn, những reference nằm trên stack chunk đó vẫn là GC roots giữ các object sống trên Heap; do đó vẫn nên chọn `ZGC`/`G1GC` hợp lý khi số lượng Virtual Thread lên tới hàng trăm nghìn.

**3. [Design] Tại sao không nên tạo `Executors.newFixedThreadPool(200, Thread.ofVirtual().factory())`?**
- **Mục đích của câu hỏi:** Phản biện thói quen cũ khi chuyển sang Project Loom.
- **Giải thích / Trả lời:** Tạo Thread Pool từ Virtual Thread là anti-pattern vì mục đích của pool là **tái sử dụng** tài nguyên đắt tiền và **giới hạn số lượng đồng thời**. Virtual Thread vốn siêu rẻ để tạo và hủy; việc ép 200 Virtual Threads dùng chung trong pool vừa lãng phí overhead quản lý queue/worker vừa dễ rò rỉ dữ liệu `ThreadLocal` cũ giữa các task, đồng thời không tận dụng được khả năng co giãn lên hàng nghìn tác vụ I/O song song. Nếu muốn giới hạn đồng thời (như max 200 DB calls), hãy tạo mới mỗi task bằng `newVirtualThreadPerTaskExecutor()` và bảo vệ bằng `Semaphore(200)`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng phải giới hạn số Virtual Thread xuống 200 bằng fixed pool để không tràn CPU.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ: giới hạn **số luồng (thread count)** khác với giới hạn **mức độ đồng thời vào tài nguyên (resource concurrency)** — Virtual Thread giải phóng giới hạn thứ nhất, còn `Semaphore` kiểm soát giới hạn thứ hai.

**4. [System Design] Nếu Virtual Thread quá nhẹ, tạo 100.000 Virtual Threads đồng thời gọi API thanh toán hay truy vấn DB thì nút cổ chai mới nằm ở đâu?**
- **Mục đích của câu hỏi:** Kiểm tra năng lực đánh giá hệ thống end-to-end.
- **Giải thích / Trả lời:** Nút cổ chai chuyển từ **số lượng Thread của ứng dụng** sang **tài nguyên bên ngoài và hệ điều hành**: (1) kích thước DB Connection Pool (ví dụ HikariCP max 50 connections — 99.950 Virtual Threads còn lại sẽ phải chờ lấy connection dẫn tới tăng tail latency); (2) giới hạn file descriptors / ephemeral ports của OS; (3) băng thông mạng và khả năng chịu tải của service đích.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ chỉ cần bật Virtual Threads ở Web Server là throughput Database cũng tự động tăng lên gấp trăm lần.
- **Điểm cộng (Bonus / How to impress):** Nêu rủi ro tràn Heap nếu 100.000 Virtual Threads cùng xếp hàng chờ DB mà mỗi thread đang giữ payload JSON vài trăm KB trên stack -> luôn kết hợp **timeouts + backpressure (`Semaphore` / rate limiting)**.

**5. [Operations] Khi hệ thống có 200.000 Virtual Threads đang treo hoặc chạy chậm trên production, công cụ `jstack` truyền thống có đủ dùng không? Bạn debug bằng cách nào?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm vận hành observability cho Java 21+.
- **Giải thích / Trả lời:** `jstack` truyền thống chủ yếu tập trung vào Platform Threads và không thể hiện cấu trúc phân cấp của hàng trăm nghìn Virtual Threads một cách dễ phân tích. Từ Java 21, ta dùng **`jcmd <pid> Thread.dump_to_file -format=json out.json`** để xuất danh sách toàn bộ Platform + Virtual Threads được nhóm rõ ràng theo cây Executor / `StructuredTaskScope`, kết hợp **Java Flight Recorder (JFR)** để theo dõi các sự kiện `jdk.VirtualThreadStart`, `jdk.VirtualThreadEnd`, `jdk.VirtualThreadPinned`, và `jdk.VirtualThreadSubmitFailed`.
- **Sai lầm hay gặp (Điểm trừ):** Chạy `Thread.getAllStackTraces()` hoặc tìm kiếm Virtual Threads trong output `jstack` cũ rồi tưởng chúng biến mất.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới tính năng **Structured Concurrency** làm giàu JSON thread dump: các luồng con trong cùng `StructuredTaskScope` được lồng trực tiếp dưới scope cha giúp tìm ra request đang bị nghẽn cực nhanh.

---

## 9. Exercises

- **Basic (`Thread.Builder` & Daemon Trap):** Tạo 5 Virtual Threads bằng `Thread.ofVirtual().name("vt-", 1)` chạy `Thread.sleep(500)` và in tên luồng. Kiểm nghiệm chuyện gì xảy ra nếu bỏ `join()` ở luồng `main`, sau đó thêm `join()` để đợi đủ 5 luồng.
- **Implementation (`newVirtualThreadPerTaskExecutor` Stress Test):** Dùng `try (var exec = Executors.newVirtualThreadPerTaskExecutor())` submit 50.000 tác vụ ngủ 1 giây (`Thread.sleep(1000)`). Đo tổng thời gian thực thi toàn bộ (chỉ xấp xỉ ~1–2 giây) và so sánh lý thuyết với việc dùng `Executors.newFixedThreadPool(1000)` (sẽ tốn 50 giây hoặc cạn RAM tạo native threads).

---

## 10. References & Cross References

- **See Also:** [399-Project-Loom.md](399-Project-Loom.md), [401-Carrier-Threads.md](401-Carrier-Threads.md), [404-Loom-Best-Practices.md](404-Loom-Best-Practices.md).
- **Prerequisites:** [175-ThreadPoolExecutor.md](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md).
- **Official Documentation:**
  - [JEP 444: Virtual Threads (OpenJDK)](https://openjdk.org/jeps/444)
  - [Thread.Builder (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.Builder.html)
