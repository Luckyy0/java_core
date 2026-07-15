```yaml
Difficulty: Medium
Prerequisites:
  - 172-Executor
  - 168-Callable
  - 169-Future
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Extremely High
Production Importance: Critical (Dùng để đóng ngắt Server an toàn - Graceful Shutdown)
Java Version:
  - 1.5
```

# 173 - ExecutorService Interface (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `Executor` chỉ là một interface cơ bản để thực thi các tác vụ (task) và không hỗ trợ cơ chế quản lý vòng đời, thì `ExecutorService` cung cấp một bộ API hoàn chỉnh để quản lý các luồng.

Kết thúc chương này, bạn sẽ nắm bắt toàn bộ quyền năng quản lý vòng đời (lifecycle) của một ThreadPool. Bạn sẽ học cách gửi công việc có trả về kết quả (`submit`), cách từ chối nhận thêm công việc mới (`shutdown`), cách buộc dừng các công việc đang chạy (`shutdownNow`) và thiết lập kiến trúc tắt server an toàn (Graceful Shutdown) mà mọi kỹ sư Backend phải biết.

## 2. Inheritance Hierarchy & Interface Definition

`ExecutorService` kế thừa trực tiếp từ `Executor` và bổ sung thêm hàng loạt phương thức quản lý.

```java
public interface ExecutorService extends Executor {
    // Nhóm 1: Kiểm soát vòng đời (Lifecycle Control)
    void shutdown();
    List<Runnable> shutdownNow();
    boolean isShutdown();
    boolean isTerminated();
    boolean awaitTermination(long timeout, TimeUnit unit);

    // Nhóm 2: Nhận tác vụ có trả về dữ liệu (Task Submission)
    <T> Future<T> submit(Callable<T> task);
    <T> Future<T> submit(Runnable task, T result);
    Future<?> submit(Runnable task);

    // Nhóm 3: Thực thi hàng loạt (Bulk Execution)
    <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks);
    <T> T invokeAny(Collection<? extends Callable<T>> tasks);
}
```

---

## 3. Core Features (Các Tính Năng Cốt Lõi)

### Tính năng 1: Gửi tác vụ với submit()
Ở interface `Executor` cơ bản, khi bạn gọi `execute(Runnable)`, tác vụ sẽ được thực thi mà không trả về kết quả nào.
`ExecutorService` cung cấp phương thức `submit()`. Phương thức này chấp nhận tham số là một `Callable` (tác vụ có trả về dữ liệu) hoặc `Runnable`. Ngay lập tức, nó trả về một đối tượng `Future` đóng vai trò như một "phiếu hẹn" để bạn có thể lấy kết quả sau đó, hoặc để hủy tác vụ đang thực thi.

### Tính năng 2: Thực thi hàng loạt với invokeAll() / invokeAny()
- `invokeAll()`: Nhận vào một tập hợp (Collection) các tác vụ `Callable`. Phương thức này sẽ block (chặn) luồng gọi cho đến khi TẤT CẢ các tác vụ đều hoàn thành. Nó trả về một danh sách các đối tượng `Future` chứa kết quả của từng tác vụ. Rất thích hợp khi cần đồng bộ dữ liệu từ nhiều nguồn khác nhau.
- `invokeAny()`: Nhận vào một tập hợp các tác vụ `Callable`. Các tác vụ sẽ được chạy đồng thời. Ngay khi có BẤT KỲ một tác vụ nào hoàn thành thành công và trả về kết quả, phương thức sẽ trả về kết quả đó và đồng thời huỷ (cancel/interrupt) các tác vụ còn lại đang chạy, giúp tiết kiệm tài nguyên CPU.

---

## 4. Lifecycle Management (Quản Lý Vòng Đời)

Đây là phần quan trọng nhất. Một ứng dụng Java có thể bị treo mãi mãi nếu bạn quên tắt (shutdown) `ExecutorService`. Hệ điều hành không thể tự động kết thúc tiến trình Java nếu vẫn còn các luồng (Thread) không phải daemon đang chờ công việc.

### Tắt an toàn: shutdown() (Từ chối tác vụ mới)
Khi gọi phương thức này:
1. ThreadPool sẽ chuyển sang trạng thái tắt, không nhận thêm tác vụ mới (nếu tiếp tục gọi `submit()`, hệ thống sẽ ném ra `RejectedExecutionException`).
2. Tôn trọng tiến trình hiện tại: Các tác vụ đang chạy hoặc đang nằm trong hàng đợi (Queue) VẪN ĐƯỢC CHO PHÉP thực thi cho đến khi hoàn thành toàn bộ.

### Tắt khẩn cấp: shutdownNow() (Buộc dừng tác vụ)
Khi gọi phương thức này:
1. Ngừng nhận tác vụ mới.
2. Loại bỏ toàn bộ các tác vụ chưa được thực thi đang nằm trong hàng đợi. (Phương thức sẽ trả về danh sách `List<Runnable>` chứa các tác vụ bị huỷ bỏ này để bạn có thể tự ghi log hoặc xử lý lại sau).
3. Buộc dừng các tác vụ đang chạy: Sử dụng cơ chế `Interrupt` để ngắt các luồng đang thực thi. Nếu một luồng đang bị block hoặc sleep, nó sẽ ném ra `InterruptedException` và dừng lại. Đây là cách tắt nhanh chóng để giải phóng tài nguyên.

### Chờ quá trình tắt hoàn tất: awaitTermination(long, TimeUnit)
Khi bạn gọi `shutdown()` hoặc `shutdownNow()`, phương thức trả về ngay lập tức mà không chờ ThreadPool thực sự tắt hẳn. Để đảm bảo ứng dụng chỉ tiếp tục chạy khi ThreadPool đã hoàn toàn dọn dẹp xong tài nguyên, bạn cần gọi thêm `awaitTermination()`. Phương thức này sẽ block luồng hiện tại cho đến khi ThreadPool tắt hoàn toàn, hoặc hết thời gian timeout quy định.

---

## 5. Execution Flow Analysis (Graceful Shutdown Pattern - Mẫu Tắt Server An Toàn)

Khi tắt server (ví dụ: nhấn Ctrl+C hoặc dừng Tomcat/Spring), bạn cần đóng ThreadPool một cách cẩn thận. Dưới đây là đoạn code chuẩn mực (Graceful Shutdown) luôn được khuyến nghị sử dụng:

```java
void shutdownAndAwaitTermination(ExecutorService pool) {
    pool.shutdown(); // Từ chối nhận tác vụ mới, cho phép các tác vụ cũ hoàn thành
    try {
        // Chờ 60 giây để các tác vụ hiện tại hoàn thành
        if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
            pool.shutdownNow(); // Nếu hết 60 giây mà vẫn chưa xong, buộc dừng các tác vụ đang chạy
            // Chờ thêm 60 giây để đảm bảo các tác vụ đã bị ngắt hoàn toàn
            if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
                System.err.println("ThreadPool không thể tắt hoàn toàn!");
            }
        }
    } catch (InterruptedException ie) {
        // (Luồng hiện tại đang chờ thì bị ngắt)
        pool.shutdownNow(); // Bắt buộc ngắt ThreadPool
        Thread.currentThread().interrupt(); // Khôi phục trạng thái interrupt cho luồng hiện tại
    }
}
```

---

## 6. Interview Questions

**1. [Deep] Tại sao phương thức `submit(Runnable task)` nhận vào một `Runnable` (không trả về kết quả) nhưng vẫn trả ra một đối tượng `Future<?>`? Trả về một `Future` rỗng (null) thì có lợi ích gì?**
- **Mục đích của câu hỏi:** Ứng dụng `Future` để bắt lỗi (Error) và chờ luồng đồng bộ (Sync).
- **Giải thích / Trả lời:** Khác với lệnh `execute()`, khi dùng `submit(Runnable)`, dù kết quả trả về khi gọi `get()` là `null`, đối tượng `Future` vẫn mang lại 2 lợi ích quan trọng: 
  - MỘT LÀ khả năng đồng bộ: Gọi `get()` sẽ block luồng gọi cho đến khi tác vụ `Runnable` thực thi xong (khi đó trả về `null` báo hiệu "đã hoàn thành"). 
  - HAI LÀ khả năng bắt lỗi: Nếu tác vụ xảy ra lỗi (Exception), phương thức `get()` sẽ ném ra `ExecutionException`, giúp luồng chính bắt được lỗi của tác vụ chạy ngầm thay vì ứng dụng bị lỗi âm thầm.

**2. [System Design] Điều gì xảy ra nếu bạn sử dụng `invokeAll()` để chạy 10 tác vụ, trong đó có 1 tác vụ bị kẹt vĩnh viễn (ví dụ như kẹt kết nối database không giới hạn)?**
- **Mục đích của câu hỏi:** Điểm nghẽn tài nguyên (Head of Line Blocking) khi sử dụng các luồng đồng bộ.
- **Giải thích / Trả lời:** Phương thức `invokeAll()` sẽ block hoàn toàn luồng gọi (Synchronous Block) cho đến khi TẤT CẢ các tác vụ hoàn thành. Nếu 9 tác vụ xong nhanh chóng nhưng 1 tác vụ bị kẹt vĩnh viễn, luồng chính (ví dụ luồng xử lý API) cũng sẽ bị treo vĩnh viễn. Điều này dẫn đến treo ứng dụng và có thể làm cạn kiệt luồng (Thread exhaustion), sập toàn bộ hệ thống.
**Khắc phục:** Luôn sử dụng phiên bản `invokeAll(tasks, timeout, unit)` có giới hạn thời gian. Các tác vụ vượt quá thời gian sẽ tự động bị huỷ, tránh treo luồng gọi.

**3. [Basic] Khi gọi phương thức `shutdownNow()`, nó trả về danh sách `List<Runnable>`. Danh sách này chứa những gì? Có chứa các tác vụ đang chạy bị ép dừng không?**
- **Mục đích của câu hỏi:** Cơ chế xử lý sau khi ngắt khẩn cấp ThreadPool.
- **Giải thích / Trả lời:** Danh sách này CHỈ chứa các tác vụ đang nằm chờ trong hàng đợi (Queue) và chưa được thực thi. Bạn có thể dùng danh sách này để lưu lại trạng thái, ghi log, hoặc đẩy vào cơ sở dữ liệu để tiếp tục thực thi sau này. Nó KHÔNG chứa các tác vụ đang chạy bị ngắt (Interrupt). Tác vụ bị ngắt sẽ ném ra `InterruptedException` và phải tự xử lý ngoại lệ này trong mã của chúng.

## 7. Exercises

- **Basic:** Tạo một `ExecutorService`, submit 3 tác vụ `Callable` (mỗi tác vụ sleep 2 giây và in ra dòng chữ báo hoàn thành). Sau đó gọi ngay `shutdown()`. Thử submit thêm tác vụ thứ 4 để quan sát `RejectedExecutionException`.
- **Implementation:** Copy đoạn mã `Graceful Shutdown` vào một project thực tế. Tạo một tác vụ cố tình chứa vòng lặp vô tận `while (true)` (không kiểm tra trạng thái interrupt) và đưa vào ThreadPool. Gọi hàm tắt và quan sát cách `shutdownNow()` hoạt động, cũng như cách ứng dụng ném lỗi nếu tác vụ không thể bị ngắt kịp thời do thiếu kiểm tra `Thread.currentThread().isInterrupted()`.

## 8. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md), [169-Future.md](169-Future.md).
- **Official Documentation:** [ExecutorService Javadoc (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html).
