```yaml
Difficulty: Medium
Prerequisites:
  - 199-ThreadLocal
  - 175-ThreadPoolExecutor
Estimated Reading Time: 30 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Thường hỏi về lỗi rò rỉ context khi dùng ThreadPool và giải pháp thay thế)
Production Importance: High (Liên quan trực tiếp tới truyền TraceID, RequestID trong hệ thống bất đồng bộ)
Java Version:
  - 1.2 (Ra mắt InheritableThreadLocal)
  - 21 / 25 LTS (Rủi ro phình Heap với Virtual Threads; giải pháp kế nhiệm ScopedValue - JEP 506)
```

# 200 - Biến cục bộ kế thừa giữa các luồng (InheritableThreadLocal)

## 1. Learning Objective (Mục tiêu học tập)

Ở bài 199, `ThreadLocal` cung cấp vùng lưu trữ độc lập cho từng luồng. Tuy nhiên, nếu Luồng A tạo ra Luồng B (`new Thread(...).start()`), vùng `threadLocals` của Luồng B mặc định trống rỗng: Luồng B không nhận được dữ liệu ngữ cảnh (như `TraceID`, `UserContext`) từ luồng cha đã sinh ra nó.

Java 1.2 bổ sung **`InheritableThreadLocal<T>`** (lớp con của `ThreadLocal<T>`) để tự động sao chép ngữ cảnh từ luồng cha sang luồng con tại thời điểm khởi tạo. Kết thúc bài học này, bạn sẽ nắm vững cơ chế shallow copy trong constructor của `Thread`, lý do `InheritableThreadLocal` gây sai lệch dữ liệu nghiêm trọng khi dùng với `ThreadPool`, rủi ro nhân bản bộ nhớ trên hàng triệu **Virtual Threads**, và các giải pháp thay thế chuẩn hiện đại (`TaskDecorator`, Alibaba `TransmittableThreadLocal`, và **`ScopedValue` + `StructuredTaskScope`** ở Java 21–25 LTS).

---

## 2. Giới hạn kế thừa của `ThreadLocal` thông thường

Khi sử dụng `ThreadLocal` tiêu chuẩn, mỗi luồng giữ dữ liệu tách biệt hoàn toàn:

```java
ThreadLocal<String> threadLocal = new ThreadLocal<>();
threadLocal.set("Context từ luồng cha");

Thread childThread = new Thread(() -> {
    // Luồng con đọc trên ThreadLocalMap riêng -> trả về null
    System.out.println(threadLocal.get()); // null
});
childThread.start();
```

Để truyền dữ liệu ngầm xuống luồng con mới tạo, ta cần đến cơ chế kế thừa.

---

## 3. Cơ chế truyền ngữ cảnh của `InheritableThreadLocal`

Khi thay bằng `InheritableThreadLocal`, luồng con nhận được giá trị từ luồng cha lúc tạo mới:

```java
InheritableThreadLocal<String> itl = new InheritableThreadLocal<>();
itl.set("TraceID-9981");

Thread childThread = new Thread(() -> {
    System.out.println(itl.get()); // In ra: TraceID-9981
});
childThread.start();
```

### Cơ chế nội bộ trong lớp `java.lang.Thread`
Bên cạnh trường `threadLocals`, mỗi đối tượng `Thread` còn chứa một trường thứ hai là `inheritableThreadLocals`:

```java
public class Thread implements Runnable {
    ThreadLocal.ThreadLocalMap threadLocals = null;
    ThreadLocal.ThreadLocalMap inheritableThreadLocals = null;
}
```

Khi luồng cha gọi `new Thread(...)` (Platform Thread hoặc Virtual Thread cấu hình mặc định):
1. Constructor của `Thread` kiểm tra `parent.inheritableThreadLocals != null`.
2. Nếu tồn tại dữ liệu kế thừa, JVM gọi `ThreadLocal.createInheritedMap(parent.inheritableThreadLocals)` để **sao chép nông (shallow copy)** từng entry sang `inheritableThreadLocals` của luồng con thông qua phương thức `childValue(parentValue)`.
3. Mặc định, `childValue(T parentValue)` trả về chính tham chiếu `parentValue` (không clone đối tượng).

---

## 4. Rủi ro nghiêm trọng khi kết hợp với `ThreadPool`

> [!CAUTION]
> Không sử dụng `InheritableThreadLocal` để truyền ngữ cảnh theo từng request (RequestID, TraceID, SecurityContext) qua `ThreadPoolExecutor`, `CompletableFuture.supplyAsync()`, hoặc `parallelStream()`.

**Nguyên nhân gốc rễ:**
1. Việc sao chép `inheritableThreadLocals` chỉ diễn ra **duy nhất một lần trong constructor lúc `Thread` được khởi tạo**.
2. Các worker thread trong `ThreadPool` được tái sử dụng qua hàng nghìn request liên tiếp mà **không bao giờ bị khởi tạo lại**.
3. Kết quả:
   - Worker-1 được tạo ra trong bối cảnh của Request-1 nên giữ `"Trace-1"` trong `inheritableThreadLocals`.
   - Khi Request-2 đến, luồng chính đặt `"Trace-2"` và submit task vào pool. Worker-1 thức dậy chạy task của Request-2 nhưng **không qua bước copy của constructor**, nên vẫn đọc ra `"Trace-1"` (stale context)!
   - Nguy hiểm hơn nữa là rò rỉ dữ liệu bảo mật/tenant giữa các người dùng khác nhau.

---

## 5. Vấn đề trên Virtual Threads & Các giải pháp hiện đại

### 5.1. Rủi ro phình bộ nhớ với Virtual Threads (Java 21+)
Mỗi khi bạn tạo hàng trăm nghìn hoặc hàng triệu Virtual Threads mà luồng cha đang mang `inheritableThreadLocals` lớn (hoặc nhiều biến kế thừa), JVM buộc phải cấp phát một bản sao `ThreadLocalMap` mới cho **từng Virtual Thread con**, làm tăng chi phí CPU lúc tạo luồng và nhân lên dung lượng Heap tiêu thụ. Ngoài ra, một Virtual Thread tạo qua `Thread.ofVirtual().inheritInheritableThreadLocals(false)` sẽ tắt hẳn tính năng này để tiết kiệm RAM.

### 5.2. Giải pháp 1: Chụp và khôi phục ngữ cảnh lúc `submit()` (Platform Thread Pools)
Để truyền ngữ cảnh chính xác qua `ThreadPool` (Java 8–17):
- **Decorator / Context Propagation Pattern:** Dùng `TaskDecorator` (trong Spring), `ContextSnapshot` (Micrometer), hoặc thư viện **`TransmittableThreadLocal` (TTL)** của Alibaba. Các công cụ này bọc `Runnable`/`Callable` ngay tại thời điểm gọi `submit()` (capture context từ luồng gọi), nạp context vào worker thread trước khi `run()`, và khôi phục/xóa sạch context trong khối `finally`.

### 5.3. Giải pháp 2: `ScopedValue` + `StructuredTaskScope` (Java 21–25 LTS)
Trên Java 21–25 LTS, **`ScopedValue` (chính thức ở JEP 506 — Java 25)** kết hợp với **`StructuredTaskScope` (Structured Concurrency)** giải quyết triệt để vấn đề của `InheritableThreadLocal`:
- Tất cả các subtask `scope.fork(...)` tự động chia sẻ **chính tham chiếu bất biến** từ scope cha (**zero-copy**, không cần tạo bản sao `ThreadLocalMap` cho từng luồng con).
- Vòng đời tự động đóng gọn khi thoát khối `try-with-resources`, loại bỏ hoàn toàn nguy cơ rò rỉ dữ liệu cũ.

---

## 6. Interview Questions

**1. [Basic] `InheritableThreadLocal` truyền dữ liệu từ luồng cha sang luồng con vào thời điểm nào? Nếu luồng cha gọi `itl.set("Mới")` sau khi đã gọi `childThread.start()` thì luồng con có thấy `"Mới"` không?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu chính xác thời điểm sao chép dữ liệu kế thừa.
- **Giải thích / Trả lời:** Dữ liệu được sao chép tại thời điểm **khởi tạo đối tượng `Thread` con** (bên trong constructor của `Thread`), không phải khi gọi `start()` và không liên kết động sau đó. Nếu luồng cha gọi `itl.set("Mới")` sau khi khởi tạo `childThread`, bảng `inheritableThreadLocals` của luồng con vẫn giữ giá trị cũ (chụp tại lúc `new Thread()`).
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng luồng con đọc trực tiếp từ `ThreadLocalMap` của luồng cha mỗi lần gọi `get()`, nên nghĩ thay đổi ở cha sẽ tự động phản ánh xuống con.
- **Điểm cộng (Bonus / How to impress):** Giải thích rõ constructor gọi `createInheritedMap(parent.inheritableThreadLocals)`, và chỉ ra điểm khác biệt nếu giá trị bên trong là một **mutable object**: khi đó cha và con cùng trỏ tới một instance nên việc thay đổi field của object đó vẫn ảnh hưởng chéo nhau.

**2. [Deep] Tại sao `InheritableThreadLocal` thực hiện shallow copy thay vì deep copy? Làm thế nào để tùy biến giá trị truyền cho luồng con?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về hiệu năng cấp phát và phương thức hook `childValue()`.
- **Giải thích / Trả lời:** Deep copy mọi đối tượng là bất khả thi trong Java (nhiều lớp không implement `Serializable` hay sao chép an toàn, đồng thời gây chi phí CPU/RAM lớn mỗi khi tạo luồng). Vì thế JVM chọn shallow copy mặc định. Nếu cần biến đổi hoặc sao chép sâu dữ liệu cho luồng con, lập trình viên có thể kế thừa `InheritableThreadLocal` và `@Override` phương thức `protected T childValue(T parentValue)`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `InheritableThreadLocal` không thể tùy biến được quá trình copy sang luồng con.
- **Điểm cộng (Bonus / How to impress):** Cảnh báo thêm rằng ngay cả khi override `childValue()`, nếu đặt `childThread` chạy trong pool thì hàm này vẫn chỉ chạy một lần duy nhất lúc thread trong pool được tạo, không chạy lại cho từng task.

**3. [System Design] Chuyện gì xảy ra nếu dùng `InheritableThreadLocal` để truyền `TenantID` hoặc `SecurityContext` vào `CompletableFuture.supplyAsync()` hoặc `ForkJoinPool.commonPool()`?**
- **Mục đích của câu hỏi:** Nhận diện lỗi context pollution cực kỳ nguy hiểm trên production.
- **Giải thích / Trả lời:** `CompletableFuture.supplyAsync()` mặc định chạy trên `ForkJoinPool.commonPool()`, nơi các worker thread được tái sử dụng lâu dài. Khi một worker thread được tạo trong lúc request của Tenant A đang thực thi, nó sẽ giữ mãi `TenantID = A` trong `inheritableThreadLocals`. Các tác vụ bất đồng bộ sau đó của Tenant B được điều phối vào worker đó sẽ đọc nhầm `TenantID = A`, dẫn đến sự cố rò rỉ dữ liệu chéo giữa các khách hàng!
- **Sai lầm hay gặp (Điểm trừ):** Chỉ kiểm thử đơn luồng hoặc tạo ít request nên thấy "chạy đúng" lúc dev, bỏ sót lỗi tái sử dụng worker thread khi chịu tải cao.
- **Điểm cộng (Bonus / How to impress):** Nêu thêm lỗi bảo mật/ContextClassLoader riêng của `ForkJoinPool.commonPool()`: từ JDK 9, các `ForkJoinWorkerThread` thông thường của `commonPool` thậm chí sử dụng `InnocuousForkJoinWorkerThread` có thể xóa sạch `ThreadLocal` giữa các tác vụ hoặc không kế thừa `inheritableThreadLocals` như `ThreadPoolExecutor` thông thường — càng chứng minh không thể dựa vào `InheritableThreadLocal` cho `commonPool`.

**4. [Architecture] Cơ chế của Alibaba `TransmittableThreadLocal` (TTL) hoặc Spring `TaskDecorator` giải quyết bài toán mất context trong ThreadPool như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra giải pháp thực chiến cho distributed tracing (MDC/TraceID) trên hệ thống bất đồng bộ.
- **Giải thích / Trả lời:** Thay vì copy lúc tạo `Thread` trong pool, các giải pháp này can thiệp vào thời điểm **gửi tác vụ (task submission)** và **trước/sau khi thực thi (task execution)**. Lúc luồng cha gọi `submit(task)`, wrapper chụp lại snapshot các context hiện tại và gắn vào đối tượng wrapper. Khi worker thread chạy `run()`, wrapper lưu lại context cũ của worker (nếu có), nạp snapshot vào `ThreadLocal` của worker, chạy task trong `try`, và khôi phục lại trạng thái trước đó trong `finally`.
- **Sai lầm hay gặp (Điểm trừ):** Tự viết wrapper nhưng quên khối `finally` hoặc quên xử lý trường hợp `CallerRunsPolicy` (khi luồng cha chạy luôn task đó — nếu xóa trắng `ThreadLocal` thay vì restore sẽ làm mất context của chính luồng cha!).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới **Micrometer Context Propagation** (chuẩn chung của Spring Boot 3+) cho phép đồng bộ `ThreadLocal`, MDC và Reactor `Context` thống nhất qua một abstraction.

**5. [Modern Java] Tại sao `ScopedValue` kết hợp `StructuredTaskScope` (Java 21–25 LTS) được coi là sự thay thế vượt trội cho `InheritableThreadLocal`?**
- **Mục đích của câu hỏi:** Cập nhật kiến trúc Project Loom cho các hệ thống Microservices hiện đại.
- **Giải thích / Trả lời:** Có 3 lợi ích vượt trội: (1) **Zero-copy sharing**: các luồng con tạo bằng `StructuredTaskScope.fork()` đọc thẳng binding bất biến của scope cha mà không cần copy `ThreadLocalMap` sang từng luồng con — cực kỳ tiết kiệm RAM khi tạo hàng triệu Virtual Threads; (2) **Tính bất biến & phạm vi lexical**: không lo luồng con sửa bậy dữ liệu cha và không cần `remove()` thủ công; (3) **An toàn vòng đời**: `StructuredTaskScope` đảm bảo mọi luồng con phải kết thúc trước khi thoát khỏi khối `try`, không bao giờ rò rỉ context sang tác vụ kế tiếp.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `ScopedValue` hoạt động với `ThreadPoolExecutor` hoặc `new Thread()` truyền thống mà không cần dùng `StructuredTaskScope`.
- **Điểm cộng (Bonus / How to impress):** Nhấn mạnh đúng ràng buộc kỹ thuật: `ScopedValue` chỉ tự động kế thừa sang luồng con tạo bởi **`StructuredTaskScope`** (không tự kế thừa sang `new Thread()` độc lập hay `ExecutorService` thông thường).

---

## 7. Exercises

- **Basic:** Tạo một biến `ThreadLocal` và một biến `InheritableThreadLocal`. Từ luồng `main`, gán giá trị cho cả hai rồi khởi tạo một luồng con bằng `new Thread(...)` để quan sát sự khác biệt khi đọc giá trị trong luồng con. Tiếp tục thay đổi giá trị trong `main` sau khi `new Thread(...)` xong để kiểm chứng luồng con không nhận giá trị cập nhật muộn.
- **Implementation (Mô phỏng lỗi ThreadPool):** Tạo `ExecutorService pool = Executors.newFixedThreadPool(1)` cùng một `InheritableThreadLocal<String>`. Đặt giá trị `"Request-1"` trong `main`, submit Task 1 in giá trị ra; đợi Task 1 xong, đổi thành `"Request-2"` và submit Task 2. Quan sát Task 2 vẫn in ra `"Request-1"`. Sau đó tự viết một `ContextAwareRunnable` wrapper để chụp và khôi phục giá trị đúng trong `finally`.
- **Modern Java:** Thử tạo một `Thread` ảo với `Thread.ofVirtual().inheritInheritableThreadLocals(false)` để kiểm chứng cờ tắt kế thừa giúp tránh sao chép `inheritableThreadLocals`.

---

## 8. References & Cross References

- **See Also:** [199-ThreadLocal.md](199-ThreadLocal.md), [402-Structured-Concurrency.md](../19-Virtual-Threads-Project-Loom/402-Structured-Concurrency.md), [403-ScopedValue.md](../19-Virtual-Threads-Project-Loom/403-ScopedValue.md).
- **Prerequisites:** [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Official Documentation:**
  - [InheritableThreadLocal (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/InheritableThreadLocal.html)
  - [TransmittableThreadLocal (Alibaba Open Source)](https://github.com/alibaba/transmittable-thread-local)
