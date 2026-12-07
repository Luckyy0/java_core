```yaml
Difficulty: Medium
Prerequisites:
  - 165-Thread-Lifecycle
  - 175-ThreadPoolExecutor
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: High (Trọng tâm kiến trúc concurrency của Java 21–25 LTS)
Production Importance: Extreme (Thay đổi mô hình mở rộng hiệu năng I/O trên JVM)
Java Version:
  - Java 21 LTS (Virtual Threads Final JEP 444; Preview Structured Concurrency & Scoped Values)
  - Java 24 / Java 25 LTS (JEP 491 Synchronize without Pinning; JEP 506 Scoped Values Final; JEP 505 Structured Concurrency 5th Preview)
```

# 399 - Tổng quan về Project Loom (Modern Java Concurrency)

## 1. Learning Objective (Mục tiêu học tập)

Mô hình **Thread-per-request** (mỗi HTTP request được phục vụ bởi một `Thread` riêng từ đầu đến cuối) là cách lập trình tự nhiên, dễ đọc và dễ debug nhất trong Java. Tuy nhiên, trước Java 21, mỗi `java.lang.Thread` đều ánh xạ 1-1 với một **OS Thread (Platform Thread)** — tài nguyên đắt đỏ của hệ điều hành. Một máy chủ 16GB RAM chỉ duy trì ổn định khoảng vài nghìn OS Threads trước khi cạn bộ nhớ hoặc suy giảm mạnh hiệu năng do chi phí context switch.

Để vượt qua giới hạn thông lượng đó, hệ sinh thái Java từng phát triển mô hình **Asynchronous / Reactive** (CompletableFuture phức tạp, Project Reactor / Spring WebFlux, RxJava). Reactive đạt độ mở rộng rất cao nhưng đánh đổi bằng code khó đọc, mất ngữ cảnh stack trace khi debug và khó bảo trì.

**Project Loom** ra đời với mục tiêu: **đạt được thông lượng và khả năng mở rộng của lập trình bất đồng bộ nhưng vẫn giữ nguyên phong cách lập trình tuần tự (blocking-style) của Thread-per-request**. Kết thúc bài học này, bạn sẽ hiểu bối cảnh lịch sử (Little's Law), cơ chế cốt lõi và trạng thái cập nhật của cả 3 trụ cột Project Loom từ **Java 21 LTS** đến **Java 25 LTS**.

---

## 2. Giới hạn nút cổ chai của Platform Thread (Little's Law)

Áp dụng **Định luật Little (Little's Law)** vào hệ thống server đồng thời:

$$L = \lambda \times W$$

Trong đó $L$ là số lượng yêu cầu xử lý đồng thời (concurrency), $\lambda$ là tốc độ request đến (throughput), và $W$ là thời gian xử lý trung bình một request (latency).

**Ví dụ với mô hình Thread-per-request truyền thống (Tomcat mặc định 200 Platform Threads):**
1. Nếu mỗi request cần gọi Database / Microservice khác mất $W = 100\text{ ms}$, một thread chỉ xử lý được tối đa 10 requests/giây.
2. Toàn bộ pool 200 threads chỉ đạt trần $200 \times 10 = 2.000\text{ req/s}$, ngay cả khi CPU đang rảnh 95% và băng thông mạng vẫn còn dư!
3. Nếu tăng pool lên 5.000–10.000 Platform Threads, chi phí giữ stack (mặc định ~1MB virtual address space / thread), cấp phát kernel thread và OS scheduling context switch sẽ làm cạn kiệt tài nguyên trước khi đạt ngưỡng I/O tối đa.

---

## 3. Sự đánh đổi của mô hình Asynchronous / Reactive

Các framework Reactive (Netty, WebFlux, Vert.x) giải phóng thread khỏi trạng thái chờ I/O bằng non-blocking callbacks/event-loop: một lượng nhỏ thread bằng số core CPU có thể gánh hàng trăm nghìn kết nối. Tuy nhiên, cái giá phải trả trong thực tế rất lớn:
- **Phá vỡ cấu trúc điều khiển quen thuộc:** Vòng lặp, `try-catch-finally`, `if-else` bị thay bằng chuỗi toán tử (`flatMap`, `zip`, `onErrorResume`).
- **Mất ngữ cảnh Stack Trace:** Khi lỗi xảy ra qua nhiều callback nối tiếp trên các luồng khác nhau, stack trace không phản ánh trực tiếp chuỗi lời gọi nghiệp vụ gốc.
- **Khó truyền Context:** `ThreadLocal` không tự động đi theo tác vụ khi thực thi nhảy qua lại giữa các worker thread của event loop.
- **Ràng buộc toàn hệ sinh thái:** Nếu một thư viện bên dưới (như JDBC cũ) chặn (blocking) trên event loop thread, toàn bộ hệ thống bị nghẽn.

---

## 4. Giải pháp của Project Loom: Luồng siêu nhẹ ở User-Space

Project Loom giải quyết tận gốc theo hướng: **giữ nguyên code blocking tuần tự dễ đọc, nhưng làm cho việc tạo và tạm dừng `Thread` trở nên cực kỳ rẻ** ở tầng JVM.

- Một **Virtual Thread** được quản lý bởi JVM (user-space) trên Java Heap thay vì bởi nhân hệ điều hành (kernel-space).
- Dung lượng bộ nhớ ban đầu của mỗi Virtual Thread chỉ vài trăm bytes (lớn lên linh hoạt theo độ sâu call stack).
- Khi Virtual Thread thực hiện thao tác I/O chặn (blocking I/O như JDBC, `HttpClient`, `Socket.read()`, `Thread.sleep()`), JVM tự động **gỡ (unmount)** Virtual Thread đó khỏi OS Carrier Thread và chuyển I/O sang cơ chế non-blocking của hệ điều hành (`epoll` trên Linux, `kqueue` trên macOS, `IOCP` trên Windows).
- Khi có kết quả trả về, JVM nạp lại (mount) Virtual Thread lên một Carrier Thread rảnh để chạy tiếp đúng tại dòng code kế tiếp — **giữ nguyên `try-catch`, `Thread.currentThread()` và stack trace đầy đủ**.

---

## 5. Tiến hóa 3 trụ cột của Project Loom (Java 21 LTS -> Java 25 LTS)

Project Loom gồm 3 trụ cột chính, nhưng tiến độ hoàn thiện trải dài từ JDK 21 đến JDK 25 LTS:

| Trụ cột / JEP | Trạng thái ở Java 21 LTS | Trạng thái ở Java 24 / Java 25 LTS | Tham chiếu bài học |
| :--- | :--- | :--- | :--- |
| **Virtual Threads** | **Chính thức (Final — JEP 444)** | **Final + JEP 491 (JDK 24/25)**: `synchronized` không còn gây pinning Carrier Thread! | [400-Virtual-Threads.md](400-Virtual-Threads.md), [401-Carrier-Threads.md](401-Carrier-Threads.md) |
| **Structured Concurrency** | Preview (JEP 453 — `new StructuredTaskScope.ShutdownOnFailure()`) | **5th Preview ở JDK 25 (JEP 505)**: Đổi API sang `StructuredTaskScope.open(Joiner)` | [402-Structured-Concurrency.md](402-Structured-Concurrency.md) |
| **Scoped Values** | Preview (JEP 446) | **Chính thức (Final — JEP 506 ở Java 25 LTS)** — không cần `--enable-preview` | [403-ScopedValue.md](403-ScopedValue.md) |

---

## 6. Interview Questions

**1. [Architecture] So sánh thiết kế giữa Project Loom (Virtual Threads của Java) và Kotlin Coroutines?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy kiến trúc runtime-level vs compiler-level concurrency.
- **Giải thích / Trả lời:** Cả hai đều cung cấp concurrency siêu nhẹ ở user-space, nhưng khác nhau ở tầng triển khai:
  - **Kotlin Coroutines:** Triển khai ở **tầng trình biên dịch (compiler)**. Lập trình viên phải đánh dấu từ khóa `suspend` (gây ra hiện tượng *function coloring* — hàm thường không gọi trực tiếp được hàm `suspend`), và compiler biến đổi code thành state machine.
  - **Java Project Loom:** Triển khai trực tiếp trong **JVM runtime (`Continuation`)**. Mọi hàm blocking chuẩn trong JDK (`Thread.sleep`, `Socket`, `LockSupport.park`) tự động biết nhường CPU mà không cần từ khóa mới hay thay đổi chữ ký hàm.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời rằng "Java Virtual Threads là chỉ thị compile-time giống async/await của C# hoặc suspend của Kotlin".
- **Điểm cộng (Bonus / How to impress):** Nhắc tới khả năng tương thích ngược 100%: hàng triệu dòng thư viện blocking Java sẵn có (JDBC driver, Apache HttpClient, Jackson) tự động tận dụng được Virtual Threads ngay lập tức mà không cần viết lại sang reactive/suspend.

**2. [System Design] Project Loom có làm Virtual Threads chạy code CPU-bound nhanh hơn Platform Threads không?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết thực tế về CPU vs I/O bound workloads.
- **Giải thích / Trả lời:** Không. Số lượng nhân CPU vật lý của máy chủ là cố định. Với các tác vụ tính toán thuần túy (100% CPU-bound như mã hóa, nén video, nhân ma trận), chạy trên nhiều Virtual Threads không làm tăng tốc độ so với một pool có kích thước bằng số core CPU; thậm chí còn tốn thêm chút overhead lập lịch và di chuyển stack chunk trên Heap. Project Loom tối ưu hóa **độ thông lượng cho các tác vụ I/O-bound** (tăng giá trị $L$ trong Little's Law khi $W$ bị chi phối bởi thời gian chờ I/O).
- **Sai lầm hay gặp (Điểm trừ):** Dùng `Executors.newVirtualThreadPerTaskExecutor()` để thay thế `ForkJoinPool` / `ThreadPoolExecutor` cho cả batch tính toán toán học nặng.
- **Điểm cộng (Bonus / How to impress):** Giải thích rõ bản chất **cooperative scheduling (lập lịch hợp tác)** của Virtual Threads: một luồng ảo chạy vòng lặp CPU thuần không có điểm chặn sẽ chiếm trọn một Carrier Thread cho tới khi xong việc (trừ một số điểm yield nội bộ), dễ gây đói tài nguyên (starvation) cho các luồng ảo khác.

**3. [Architecture] Tại sao trong Java 21 có tới 3 JEP thuộc Project Loom (Virtual Threads, Structured Concurrency, Scoped Values) mà không chỉ ra mắt mỗi Virtual Threads?**
- **Mục đích của câu hỏi:** Hiểu mối liên hệ hệ sinh thái giữa bộ 3 thành phần của Loom.
- **Giải thích / Trả lời:** Khi tạo luồng trở nên rẻ để tạo hàng triệu luồng: (1) Nếu thiếu **Structured Concurrency**, việc tách 1 request thành nhiều luồng con dễ để lại **orphan threads** rò rỉ tài nguyên và khó xử lý hủy chéo khi một nhánh lỗi; (2) Nếu tiếp tục dùng **`ThreadLocal` / `InheritableThreadLocal`** để truyền context sang hàng triệu luồng ảo, chi phí bộ nhớ sẽ phình to và dễ rò rỉ trạng thái -> cần **`ScopedValue`** bất biến và chia sẻ zero-copy.
- **Sai lầm hay gặp (Điểm trừ):** Coi 3 tính năng là 3 API độc lập không liên quan và nghĩ cả 3 đều đã final cùng lúc ở Java 21.
- **Điểm cộng (Bonus / How to impress):** Nêu chính xác tiến độ LTS: ở Java 21 chỉ có Virtual Threads là Final; lên **Java 25 LTS**, Scoped Values (JEP 506) mới chính thức Final còn Structured Concurrency (JEP 505) tiếp tục hoàn thiện qua Preview lần 5.

**4. [System Design] Khi nâng cấp Spring Boot 3.2+ lên Virtual Threads (`spring.threads.virtual.enabled=true`), Spring WebFlux (Reactive) có bị khai tử không?**
- **Mục đích của câu hỏi:** Đánh giá khả năng lựa chọn công nghệ thực tế trong doanh nghiệp.
- **Giải thích / Trả lời:** Không hoàn toàn bị khai tử, nhưng **phạm vi cần thiết của WebFlux thu hẹp đáng kể**. Với phần lớn hệ thống CRUD/REST/gRPC gọi DB truyền thống, Spring MVC + Virtual Threads cho hiệu năng tương đương trong khi code đơn giản và dễ debug hơn hẳn. WebFlux vẫn giữ ưu thế ở các bài toán **streaming backpressure thực thụ (Reactive Streams)**, API Gateway/Reverse Proxy xử lý hàng trăm nghìn kết nối dài hạn cực ít bộ nhớ, hoặc kết hợp với R2DBC reactive drivers nơi yêu cầu kiểm soát event loop tường minh.
- **Sai lầm hay gặp (Điểm trừ):** Tuyên bố cực đoan rằng "Project Loom giết chết hoàn toàn WebFlux" hoặc "WebFlux vẫn luôn nhanh hơn Virtual Threads 10 lần".
- **Điểm cộng (Bonus / How to impress):** Nhắc tới tác động tích cực của **JEP 491 (Java 24/25 LTS)** — giúp loại bỏ rào cản lớn nhất khi di chuyển các thư viện legacy nhiều khối `synchronized` sang Spring MVC + Virtual Threads mà không bị carrier pinning.

**5. [Gotcha] Tại sao việc sử dụng Virtual Threads giúp tăng khả năng xử lý đồng thời $L$ trong công thức Little's Law nhưng lại có thể làm sập Database phía sau?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy bottleneck shifting trong hệ thống phân tán.
- **Giải thích / Trả lời:** Trước đây, số thread bị giới hạn (ví dụ 200) vô tình đóng vai trò như một **cơ chế điều tiết tải (throttling)** bảo vệ Database/downstream service. Khi bật Virtual Threads, hàng chục nghìn request có thể đi vào xử lý đồng thời và cùng lao tới gọi Database/API đối tác, làm cạn kiệt DB connection pool, gây timeout dây chuyền hoặc đánh sập service phía sau.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng cứ bật Virtual Threads là toàn bộ hệ thống tự động chịu tải vô hạn.
- **Điểm cộng (Bonus / How to impress):** Đưa ra giải pháp đúng chuẩn là chuyển từ giới hạn bằng Thread Pool sang giới hạn truy cập tài nguyên bằng **`Semaphore`**, bounded connection pool (`HikariCP`), và circuit breaker / rate limiter.

---

## 7. Exercises

- **Basic (Kiểm tra JDK và cấu trúc luồng):** Viết chương trình nhỏ dùng `Thread.startVirtualThread(...)` in ra `Thread.currentThread()` và kiểm tra `Thread.currentThread().isVirtual()`. Quan sát tên Carrier Thread trong `ForkJoinPool` mà Virtual Thread đang mượn để chạy.
- **Research (So sánh `jcmd` Thread Dump):** Tạo 100 Virtual Threads đang `Thread.sleep(5000)` bằng `Executors.newVirtualThreadPerTaskExecutor()`. Trong lúc chương trình đang ngủ, dùng lệnh `jcmd <PID> Thread.dump_to_file -format=json dump.json` để quan sát cấu trúc JSON ghi nhận hàng loạt Virtual Threads nhóm theo cây Executor thay vì dump toàn văn bản truyền thống.

---

## 8. References & Cross References

- **See Also:** [400-Virtual-Threads.md](400-Virtual-Threads.md), [401-Carrier-Threads.md](401-Carrier-Threads.md), [402-Structured-Concurrency.md](402-Structured-Concurrency.md), [403-ScopedValue.md](403-ScopedValue.md), [404-Loom-Best-Practices.md](404-Loom-Best-Practices.md).
- **Prerequisites:** [165-Thread-Lifecycle.md](../10-Concurrency-Multithreading/165-Thread-Lifecycle.md), [175-ThreadPoolExecutor.md](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md).
- **Official Documentation:**
  - [JEP 444: Virtual Threads (Java 21 LTS)](https://openjdk.org/jeps/444)
  - [JEP 491: Synchronize Virtual Threads without Pinning (Java 24/25 LTS)](https://openjdk.org/jeps/491)
  - [JEP 506: Scoped Values (Java 25 LTS)](https://openjdk.org/jeps/506)
  - [JEP 505: Structured Concurrency 5th Preview (Java 25 LTS)](https://openjdk.org/jeps/505)
