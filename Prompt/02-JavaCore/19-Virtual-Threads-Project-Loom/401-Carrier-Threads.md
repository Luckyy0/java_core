```yaml
Difficulty: Hard
Prerequisites:
  - 400-Virtual-Threads
  - 176-ForkJoinPool
  - 181-ReentrantLock
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cơ chế Mount/Unmount, Pinning ở Java 21 và JEP 491 ở Java 24/25 LTS)
Production Importance: Critical (Chẩn đoán và phòng tránh tắc nghẽn Carrier Threads)
Java Version:
  - Java 21 LTS (Pinning do synchronized/JNI; chẩn đoán bằng JFR & -Djdk.tracePinnedThreads)
  - Java 24 / Java 25 LTS (JEP 491 giải quyết pinning của synchronized; xóa -Djdk.tracePinnedThreads)
```

# 401 - Carrier Threads, Mount/Unmount và Pinning (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Một Virtual Thread thực chất chỉ là cấu trúc dữ liệu (`Continuation`) nằm trên Java Heap; tự thân nó không thể trực tiếp thực thi lệnh trên nhân CPU. Để chạy mã máy, Virtual Thread phải tạm thời gắn vào một Platform Thread thật gọi là **Carrier Thread (Luồng nền thực thi)**.

Kết thúc bài học này, bạn sẽ nắm vững:
- Cơ chế điều phối **Mount và Unmount** của *Virtual Thread Scheduler* (`ForkJoinPool` ở chế độ FIFO).
- Hiện tượng **Pinning (Ghim luồng)** — nguyên nhân gây tắc nghẽn Carrier Threads ở **Java 21 LTS**.
- Bước ngoặt quan trọng tại **Java 24 / Java 25 LTS (JEP 491)**: `synchronized` không còn gây pinning, các trường hợp pinning còn lại (JNI / `<clinit>`), và sự thay đổi công cụ chẩn đoán (JFR `jdk.VirtualThreadPinned` thay cho `-Djdk.tracePinnedThreads` đã bị xóa ở JDK 24).

---

## 2. Virtual Thread Scheduler & Cơ chế Mount / Unmount

JVM duy trì một **`ForkJoinPool` riêng biệt làm bộ lập lịch (Scheduler)** cho Virtual Threads (khác với `ForkJoinPool.commonPool()` dùng cho Parallel Streams). Pool này chạy ở chế độ FIFO:
- Số lượng **Carrier Threads** mặc định bằng số bộ xử lý logic (`Runtime.getRuntime().availableProcessors()`, có thể tinh chỉnh qua `-Djdk.virtualThreadScheduler.parallelism`, `maxPoolSize`, `minRunnable`).

### Chu trình Mount / Unmount chuẩn:
1. **Schedule & Mount:** Virtual Thread VT-1 nằm trong hàng đợi sẵn sàng. Carrier Thread CT-A rảnh rỗi lấy VT-1 và **mount** VT-1 lên để bắt đầu thực thi trên CPU.
2. **Gặp Blocking Operation hợp tác:** VT-1 gọi `jdbc.executeQuery()`, `HttpClient.send()`, `ReentrantLock.lock()`, `Semaphore.acquire()`, hoặc `Thread.sleep()`.
3. **Unmount:** Thay vì để CT-A ngủ theo OS blocking call, JVM chặn lời gọi thông qua hệ thống non-blocking Poller bên dưới, đóng băng `Continuation` của VT-1 xuống Heap (**unmount**) và trả CT-A ngay về `ForkJoinPool` để chạy VT-2.
4. **Wakeup & Remount:** Khi dữ liệu socket/timer từ OS báo về qua `Poller`, VT-1 được đưa lại vào hàng đợi của Scheduler và **mount lên một Carrier Thread bất kỳ đang rảnh** (không nhất thiết là CT-A ban đầu) để chạy tiếp.

---

## 3. Hiện tượng Pinning (Ghim luồng): Java 21 LTS vs Java 24/25 LTS

**Pinning** xảy ra khi một Virtual Thread đang bám trên một Carrier Thread và gặp điểm chặn (blocking), nhưng **không thể unmount** xuống Heap được. Hệ quả là **bản thân Carrier Thread (OS thread) cũng bị block theo** suốt thời gian chờ đợi. Nếu tất cả $K$ Carrier Threads bị ghim cùng lúc (ví dụ $K = 8$), toàn bộ các Virtual Threads khác không còn Carrier Thread để chạy (thread starvation nghiêm trọng).

### 3.1. Nguyên nhân Pinning trên Java 21 LTS
Ở **Java 21 LTS**, có **2 nguyên nhân chính** khiến Virtual Thread không thể unmount:
1. **Thực thi bên trong khối hoặc phương thức `synchronized`:** Trong JDK 21, màn hình khóa (monitor) của `synchronized` gắn chặt với danh tính của Carrier Thread (OS thread), không hỗ trợ bàn giao cho Virtual Thread unmount ra Heap.
   - *Cách khắc phục trên Java 21:* Thay `synchronized` bọc quanh thao tác blocking I/O bằng **`ReentrantLock`** (J.U.C hiểu Virtual Thread và cho phép unmount mượt mà khi chờ lock hoặc bên trong khối lock!). Lưu ý các khối `synchronized` cực ngắn chỉ tính toán trong bộ nhớ (microseconds) thường không đáng ngại.
2. **Đang chạy khung hàm Native (JNI / FFM downcall chặn):** Stack của mã C/C++ nằm trên native stack nên JVM không thể di dời `Continuation` ra Heap.

### 3.2. Bước ngoặt ở Java 24 / Java 25 LTS — JEP 491 (*Synchronize Virtual Threads without Pinning*)
> [!IMPORTANT]
> Kể từ **Java 24** và **Java 25 LTS (JEP 491)**, cơ chế monitor nội tại đã được viết lại để cấp quyền sở hữu monitor trực tiếp cho **Virtual Thread** thay vì Carrier Thread. Nhờ đó, **một Virtual Thread thực hiện blocking bên trong `synchronized` đã có thể unmount và giải phóng Carrier Thread hoàn toàn bình thường**, giúp các thư viện cũ chưa bỏ `synchronized` (như driver, pool cũ) không còn bị pinning nữa!

Tuy nhiên, **nguyên nhân JNI / native frames** và một số trường hợp đặc biệt như **khởi tạo tĩnh lớp (`<clinit>` class initialization)** vẫn giữ khả năng gây pinning trên Java 24/25 LTS. Ngoài ra, tránh giữ bất kỳ lock nào (`synchronized` hay `ReentrantLock`) quá lâu quanh lời gọi I/O chậm vì dù không pin Carrier Thread, các Virtual Thread khác cần cùng lock đó vẫn bị xếp hàng nghẽn.

---

## 4. Chẩn đoán Pinning và Starvation

- **Trên Java 21 LTS:**
  - Có thể tạm dùng cờ dòng lệnh JVM: `-Djdk.tracePinnedThreads=full` (hoặc `=short`) để in stack trace mỗi khi Virtual Thread bị block trong lúc bị ghim.
  - **Cảnh báo:** Cờ `-Djdk.tracePinnedThreads` chỉ là cờ chẩn đoán tạm thời và **đã bị gỡ bỏ hoàn toàn ở JDK 24** (nó cũng có thể bản thân gây pinning nhẹ khi in ra `PrintStream` dùng `synchronized`).
- **Cách chuẩn cho mọi phiên bản Java 21–25+ (Khuyến nghị):**
  Sử dụng **Java Flight Recorder (JFR)** với sự kiện **`jdk.VirtualThreadPinned`** (mặc định ghi nhận các sự kiện ghim kéo dài trên 20ms):
  ```bash
  # Ghi JFR trực tiếp lúc chạy ứng dụng
  java -XX:StartFlightRecording=filename=recording.jfr,duration=60s -jar app.jar
  # Hoặc bật streaming JFR / đọc bằng JDK Mission Control (JMC) hoặc `jfr print --events jdk.VirtualThreadPinned recording.jfr`
  ```

---

## 5. Common Mistakes & Edge Cases

- **Nghĩ rằng `ReentrantLock` thay `synchronized` ở Java 21 sẽ giúp hết tắc nghẽn DB:** `ReentrantLock` chỉ giải phóng **Carrier Thread** (tránh pinning), còn hàng nghìn Virtual Threads chờ cùng một `ReentrantLock` hoặc `Semaphore` vẫn phải đợi nhau ở mức nghiệp vụ nếu thời gian giữ khóa lâu.
- **Tạo tác vụ CPU-bound dài vô tận trên Virtual Thread:** Scheduler của Virtual Thread là **non-preemptive (hợp tác)** — nếu có 8 nhân CPU và 8 Virtual Threads chạy `while(true)` tính toán thuần túy không I/O hay yield, cả 8 Carrier Threads đều bị chiếm 100%, làm mọi Virtual Thread xử lý health-check hoặc API khác bị đói tài nguyên.
- **Lạm dụng `-Djdk.virtualThreadScheduler.parallelism=1000`:** Tăng số Carrier Threads lên quá lớn biến `ForkJoinPool` thành một Platform Thread pool khổng lồ, mất lợi ích của Virtual Thread và gây CPU context switching nặng nề.

---

## 6. Interview Questions

**1. [Basic] Carrier Thread là gì và nó nằm ở đâu bên trong JVM?**
- **Mục đích của câu hỏi:** Hiểu rõ mô hình M:N scheduling của Project Loom.
- **Giải thích / Trả lời:** Carrier Thread là một Platform Thread thật (ánh xạ 1:1 với OS thread) đóng vai trò "người chạy hộ" lệnh CPU cho các Virtual Threads. Bên trong JVM, các Carrier Threads được quản lý bởi một **`ForkJoinPool` chuyên biệt** chạy theo chế độ FIFO (tách biệt hoàn toàn với `ForkJoinPool.commonPool()`), với số lượng mặc định bằng số logical cores của CPU.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng Virtual Threads và `CompletableFuture.supplyAsync()` / `parallelStream()` dùng chung một `ForkJoinPool.commonPool()`.
- **Điểm cộng (Bonus / How to impress):** Nêu tên 3 system property cấu hình scheduler (`jdk.virtualThreadScheduler.parallelism`, `maxPoolSize`, `minRunnable`) và lưu ý rằng `Thread.currentThread()` bên trong code vẫn trả về đối tượng `VirtualThread`, **không** lộ tham chiếu Carrier Thread ra code ứng dụng.

**2. [Deep] Pinning là gì? Trên Java 21 LTS, tại sao khối `synchronized` lại gây Pinning và xử lý như thế nào? Java 24/25 LTS thay đổi điều này ra sao?**
- **Mục đích của câu hỏi:** Đánh giá kiến thức cập nhật chính xác từ JDK 21 sang JDK 24/25 LTS (JEP 491).
- **Giải thích / Trả lời:** Pinning là tình trạng Virtual Thread không thể unmount khỏi Carrier Thread khi gặp blocking operation, làm Carrier Thread bị block theo. Trên **Java 21 LTS**, màn hình khóa `synchronized` bám theo Carrier Thread nên mọi lời gọi blocking I/O hoặc `Object.wait()` bên trong `synchronized` đều gây pinning; cách xử lý trên JDK 21 là thay bằng `ReentrantLock` và `Condition`. Từ **Java 24 / 25 LTS (JEP 491)**, monitor ownership được tách khỏi Carrier Thread và gắn vào Virtual Thread, cho phép unmount bình thường ngay cả khi đang giữ `synchronized`! Chỉ còn các tình huống như **JNI/native frames** và **class initialization (`<clinit>`)** vẫn gây pinning.
- **Sai lầm hay gặp (Điểm trừ):** Khi phỏng vấn về Java 25 vẫn khẳng định cứng nhắc rằng "`synchronized` luôn pin Carrier Thread nên bị cấm hoàn toàn với Virtual Threads".
- **Điểm cộng (Bonus / How to impress):** Giải thích cơ chế cân bằng tải tạm thời của `ForkJoinPool` khi gặp pinning trên JDK 21: `ForkJoinPool` cố gắng bù bằng cách tạo thêm Carrier Thread tạm thời (lên tới `maxPoolSize`, mặc định 256) nếu nhận thấy pool bị chặn ở `Object.wait()` hoặc pinning thông qua `Blocker` compensation, nhưng bù quá mức vẫn tốn OS threads.

**3. [Operations] Làm sao phát hiện sự cố Pinning trên môi trường Staging/Production? Cờ `-Djdk.tracePinnedThreads` còn dùng được trên Java 24/25 không?**
- **Mục đích của câu hỏi:** Kiểm tra năng lực chẩn đoán sự cố thực tế và cập nhật công cụ JDK.
- **Giải thích / Trả lời:** Không nên dùng `-Djdk.tracePinnedThreads` làm công cụ lâu dài — cờ này chỉ có trên JDK 21–23 và **đã bị gỡ bỏ ở JDK 24** (hơn nữa chính việc in log đồng bộ hóa ra stdout của nó cũng gây overhead/pinning nhẹ). Công cụ chuẩn xuyên suốt Java 21–25+ là **Java Flight Recorder (JFR)** theo dõi sự kiện **`jdk.VirtualThreadPinned`** (bắt các lần ghim vượt ngưỡng như 20ms kèm đầy đủ stack trace và thời lượng).
- **Sai lầm hay gặp (Điểm trừ):** Đưa cờ `-Djdk.tracePinnedThreads=full` vào script khởi động Docker của ứng dụng Java 24/25 LTS làm JVM từ chối khởi động vì unrecognized VM option!
- **Điểm cộng (Bonus / How to impress):** Đề xuất dùng **JFR Event Streaming** (`RecordingStream`) hoặc thu tập qua `jcmd <pid> JFR.start` trong production với chi phí < 1% CPU để phát hiện sớm mọi native/JNI pinning.

**4. [Deep] Chuyện gì xảy ra nếu một Virtual Thread chạy vòng lặp tính toán số nguyên tố `while(true)` không có I/O hay `Thread.sleep()`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về cooperative scheduling vs preemptive scheduling.
- **Giải thích / Trả lời:** Scheduler của Virtual Thread hoạt động theo kiểu **hợp tác (non-preemptive / cooperative)** — JVM không tự động cắt ngang (preempt) để tháo Virtual Thread ra khỏi Carrier Thread giữa chừng khi đang tính toán CPU thuần túy. Nó chỉ unmount khi gặp điểm chặn I/O, `LockSupport.park`, `Thread.yield()`, hoặc sleep. Nếu số Virtual Thread chạy vòng lặp CPU vô tận bằng hoặc vượt quá số Carrier Threads, toàn bộ các Virtual Thread khác đều bị đói tài nguyên (starvation).
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn Virtual Thread cũng được OS time-slicing (preemptive) giữa các Virtual Threads giống như OS kernel chia lát cắt thời gian giữa các OS threads.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng đôi khi bên trong vòng lặp tính toán có gọi `System.out.println` (có I/O / lock) hoặc `Thread.yield()` có thể tạo điểm unmount; nếu có tác vụ CPU-bound nặng xen lẫn I/O, cần tách tác vụ CPU-bound sang `ForkJoinPool` / `ThreadPoolExecutor` riêng.

**5. [Design] Khi chuyển một codebase từ `synchronized` sang `ReentrantLock` để tối ưu cho Java 21 Virtual Threads, cần lưu ý bẫy nào của `ThreadLocal` hay `try-finally`?**
- **Mục đích của câu hỏi:** Đánh giá cẩn trọng khi refactor mã nguồn đồng thời.
- **Giải thích / Trả lời:** Với `synchronized`, JVM đảm bảo luôn nhả monitor ngay cả khi ném `Error`/`RuntimeException` hoặc `return` sớm. Khi đổi sang `ReentrantLock`, nếu quên đặt `lock.unlock()` ngay trong khối `finally` (và gọi `lock.lock()` ngay trước khối `try`, không nằm trong `try`), ngoại lệ xảy ra sẽ để lại khóa bị kẹt vĩnh viễn. Ngoài ra, nếu trước đây dùng `synchronized` kết hợp `wait()/notifyAll()`, phải đổi sang `Condition` (`await()/signalAll()`), và kiểm tra xem bên trong khối lock có gọi `Object.hashCode`/identity hay các điều kiện vòng lặp `while (!cond)` chính xác không.
- **Sai lầm hay gặp (Điểm trừ):** Đặt `lock.lock()` bên trong khối `try { ... } finally { lock.unlock(); }` — nếu `lockInterruptibly()` ném ngoại lệ trước khi lấy được khóa, `finally` gọi `unlock()` sẽ ném `IllegalMonitorStateException` che mất lỗi gốc.
- **Điểm cộng (Bonus / How to impress):** Khuyến nghị kết hợp kiểm tra xem khối `synchronized` có thực sự bao quanh thao tác blocking hay I/O không: nếu chỉ cập nhật một biến đếm hoặc `HashMap` nhỏ trong RAM (< 1 microsecond), không cần thiết phải refactor sang `ReentrantLock`, đặc biệt khi lộ trình có nâng cấp lên Java 24/25 LTS (JEP 491).

---

## 7. Exercises

- **Basic (Quan sát sự đổi Carrier Thread):** Tạo một Virtual Thread thực hiện: in `Thread.currentThread()`, gọi `Thread.sleep(50)`, rồi lại in `Thread.currentThread()` thêm 5 lần trên nhiều Virtual Threads chạy song song. Quan sát phần `@ForkJoinPool-1-worker-X` phía sau để thấy một Virtual Thread có thể unmount từ worker A và remount lên worker B sau khi ngủ dậy.
- **Implementation (Mô phỏng & kiểm tra Pinning với JFR):**
  1. Tạo một hàm `synchronized void legacyCall()` chứa `Thread.sleep(200)`. Chạy 100 Virtual Threads gọi hàm này trên Java 21 (và thử trên Java 24/25 nếu có), ghi JFR recording và dùng `jfr print --events jdk.VirtualThreadPinned` để so sánh hành vi giữa Java 21 (có event pinning) và Java 24/25 (JEP 491 không còn pinning!).
  2. Thay `synchronized` bằng `ReentrantLock` trên Java 21 và kiểm chứng sự kiện `jdk.VirtualThreadPinned` biến mất và tổng thời gian chạy giảm mạnh.

---

## 8. References & Cross References

- **See Also:** [400-Virtual-Threads.md](400-Virtual-Threads.md), [404-Loom-Best-Practices.md](404-Loom-Best-Practices.md), [181-ReentrantLock.md](../10-Concurrency-Multithreading/181-ReentrantLock.md).
- **Prerequisites:** [176-ForkJoinPool.md](../10-Concurrency-Multithreading/176-ForkJoinPool.md), [391-JNI.md](../18-JVM-Native-Integration/391-JNI.md).
- **Official Documentation:**
  - [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
  - [JEP 491: Synchronize Virtual Threads without Pinning (JDK 24 / 25 LTS)](https://openjdk.org/jeps/491)
