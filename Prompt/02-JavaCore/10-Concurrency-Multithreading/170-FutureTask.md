```yaml
Difficulty: Advanced
Prerequisites:
  - 168-Callable
  - 169-Future
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Nhưng đắt giá để chứng minh kiến thức chuyên sâu JVM)
Production Importance: High (Nền tảng vận hành ngầm của toàn bộ ThreadPool)
Java Version:
  - 1.5
```

# 170 - FutureTask (Bản bách khoa toàn thư)

## 1. Learning Objective (Mục tiêu học tập)
Nếu `Callable` là công việc tạo ra kết quả, `Future` là tham chiếu đến kết quả đó, thì **`FutureTask` chính là lớp cài đặt (implementation) kết hợp cả hai**.
Chương này sẽ giúp bạn tìm hiểu sâu vào mã nguồn cấp thấp của Java. Giải thích cách `FutureTask` sử dụng đa kế thừa interface để biến một công việc (`Runnable`) thành một tác vụ có thể trả về kết quả (`Future`). Bạn sẽ nắm vững cỗ máy trạng thái (state machine) bên trong `FutureTask` giúp quản lý vòng đời của tác vụ và bảo vệ dữ liệu một cách an toàn bằng cơ chế CAS (Compare-And-Swap).

## 2. Inheritance Hierarchy & Interfaces (Hệ thống kế thừa và Interface)

Vấn đề lịch sử đặt ra ở bài 168: 
Lớp `Thread` của hệ điều hành chỉ chấp nhận thực thi các đối tượng thuộc kiểu `Runnable`. Nó không hỗ trợ trực tiếp `Callable` và `Future`.
Để giải quyết giới hạn này mà không cần thay đổi kiến trúc cốt lõi, nhóm phát triển JDK đã tạo ra một lớp trung gian:

```java
// 1. Interface kết hợp
public interface RunnableFuture<V> extends Runnable, Future<V> {
    void run(); // Phương thức bắt buộc từ giao diện Runnable
}

// 2. Lớp triển khai thực tế
public class FutureTask<V> implements RunnableFuture<V> {
    private Callable<V> callable; // Chứa logic thực thi
    private Object outcome;       // Lưu trữ kết quả hoặc ngoại lệ
    // ...
}
```

👉 **Mẫu thiết kế (Design Pattern):** `FutureTask` đóng vai trò như một Adapter. Khi truyền `FutureTask` vào `Thread`, hệ điều hành nhận diện nó như một `Runnable` bình thường và tiến hành cấp phát luồng thực thi. 
Sau khi chạy xong, luồng chính (main thread) có thể gọi phương thức `get()` để lấy kết quả. Đây là một ví dụ xuất sắc của việc sử dụng Adapter/Facade Pattern để kết hợp tính năng của cả hai interface.

## 3. Internal State Machine (7 trạng thái nội bộ của FutureTask)

`FutureTask` duy trì một cỗ máy trạng thái độc lập để theo dõi vòng đời của tác vụ, thay vì phụ thuộc vào trạng thái của `Thread`.

Mã nguồn định nghĩa 7 trạng thái:
```java
private volatile int state; // Biến trạng thái, sử dụng volatile để đảm bảo đồng bộ
private static final int NEW          = 0;
private static final int COMPLETING   = 1;
private static final int NORMAL       = 2;
private static final int EXCEPTIONAL  = 3;
private static final int CANCELLED    = 4;
private static final int INTERRUPTING = 5;
private static final int INTERRUPTED  = 6;
```
1. **`NEW`:** Tác vụ mới được tạo, đang chờ thực thi.
2. **`COMPLETING`:** Tác vụ đang hoàn tất, kết quả chuẩn bị được lưu vào biến `outcome`. Đây là trạng thái trung gian.
3. **`NORMAL`:** Tác vụ đã hoàn thành thành công, kết quả đã được lưu an toàn. Có thể gọi `get()` để lấy dữ liệu.
4. **`EXCEPTIONAL`:** Tác vụ gặp ngoại lệ trong quá trình thực thi. Ngoại lệ được lưu trữ vào biến `outcome`.
5. **`CANCELLED` / `INTERRUPTING` / `INTERRUPTED`:** Tác vụ bị hủy bỏ thông qua phương thức `cancel()`.

---

## 4. Execution Flow Analysis (Phân tích luồng thực thi của hàm run)

Bên trong phương thức `run()` của `FutureTask` chứa logic quan trọng để liên kết `Runnable` với `Callable`:

```java
// Mô phỏng mã nguồn cốt lõi của FutureTask.java (JDK)
public void run() {
    if (state != NEW) return; // Ngăn chặn việc thực thi tác vụ nhiều lần
    
    try {
        Callable<V> c = callable;
        V result = c.call(); // 👉 Thực thi logic của Callable
        
        set(result); // Lưu kết quả và chuyển trạng thái sang NORMAL
    } catch (Throwable ex) {
        setException(ex); // Bắt ngoại lệ và chuyển trạng thái sang EXCEPTIONAL
    }
}
```
**Phân tích kỹ thuật:**
Điểm đáng chú ý là mọi ngoại lệ (`Throwable`) phát sinh trong hàm `call()` đều được bao bọc cẩn thận bên trong khối `try-catch`. Thay vì làm sập luồng hiện tại (thread crash), `FutureTask` lưu trữ ngoại lệ đó thông qua hàm `setException()`. Khi luồng chính gọi `get()`, ngoại lệ này mới được đóng gói thành `ExecutionException` và ném ra ngoài. Cách tiếp cận này giúp bảo vệ các worker thread trong `ThreadPool` không bị chết đột ngột.

---

## 5. Thread Safety Mechanism (Cơ chế an toàn luồng bằng CAS)

Khi làm việc với các hệ thống đa luồng, có thể xảy ra trường hợp nhiều luồng cố gắng thay đổi trạng thái của `FutureTask` cùng lúc.
Để đảm bảo an toàn luồng (thread-safety), `FutureTask` **không sử dụng** từ khóa `synchronized` (vì có thể gây giảm hiệu năng do cơ chế khóa của hệ điều hành).

Thay vào đó, tác giả Doug Lea đã sử dụng cơ chế **`CAS (Compare-And-Swap)`** không khóa (lock-free). Cơ chế này hoạt động ở cấp độ phần cứng (atomic operations), giúp kiểm tra và cập nhật trạng thái với chi phí tài nguyên cực thấp (O(1)). Bằng cách sử dụng CAS, `FutureTask` loại bỏ hoàn toàn hiện tượng thắt cổ chai hiệu năng thường thấy ở các cơ chế khóa truyền thống.

---

## 6. Performance & Usage Best Practices (Hiệu năng và thực hành tốt nhất)

1. **Khuyến nghị sử dụng:** Bạn không nên khởi tạo và truyền `FutureTask` thủ công vào đối tượng `Thread` (`new Thread(new FutureTask(...)).start()`). Thay vào đó, hãy sử dụng `ExecutorService`. Phương thức `submit()` của `ExecutorService` sẽ tự động đóng gói `Callable` hoặc `Runnable` thành `FutureTask` ngầm định và trả về đối tượng `Future` cho bạn. Việc này giúp mã nguồn rõ ràng và dễ quản lý hơn.
2. **Khi xây dựng thư viện/framework:** Nếu bạn đang tự xây dựng một hệ thống thread pool hoặc cần quản lý các tác vụ thực thi ngầm ở mức độ thấp, `FutureTask` là công cụ bắt buộc phải sử dụng để bọc các khối mã nhằm tối ưu hiệu suất và quản lý kết quả đầu ra.

---

## 7. Interview Questions (Câu hỏi phỏng vấn)

**1. [Deep] Tại sao FutureTask phải triển khai interface RunnableFuture (kế thừa cả Runnable và Future)? Mục đích của thiết kế này là gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự am hiểu về kiến trúc và mẫu thiết kế Adapter/Bridge.
- **Trả lời:** API cốt lõi của Java (`Thread`) chỉ chấp nhận thực thi các tác vụ kiểu `Runnable` và không hỗ trợ trực tiếp việc trả về kết quả hay ném ngoại lệ. Để hỗ trợ `Callable` (có trả về kết quả) mà không làm vỡ tính tương thích ngược với các phiên bản Java cũ, JDK đã tạo ra `FutureTask` như một Adapter. `FutureTask` đóng vai trò là `Runnable` để được `Thread` thực thi, và đồng thời đóng vai trò là `Future` để luồng chính có thể truy xuất kết quả sau khi hoàn thành. Đây là một kỹ thuật bao bọc xuất sắc.

**2. [System Design] Tại sao phương thức `run()` của FutureTask lại bọc toàn bộ mã thực thi trong khối try-catch để bắt Throwable? Điều này ảnh hưởng thế nào đến ThreadPool?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về quản lý ngoại lệ trong đa luồng và sự an toàn của worker thread.
- **Trả lời:** Nếu mã trong tác vụ ném ra ngoại lệ và không bị bắt, worker thread đang chạy tác vụ đó sẽ bị sập và kết thúc đột ngột. Việc này làm hao hụt số lượng thread trong ThreadPool, buộc hệ thống phải khởi tạo lại luồng mới gây tốn kém tài nguyên. Nhờ việc bắt và lưu trữ ngoại lệ âm thầm vào biến `outcome`, `FutureTask` giữ cho worker thread an toàn để tiếp tục nhận các tác vụ khác. Ngoại lệ chỉ được phơi bày (`ExecutionException`) khi luồng chính chủ động gọi `get()`, giúp giữ lại toàn bộ dấu vết (stack trace) của lỗi.

---

## 8. Exercises (Bài tập)

- **Basic:** Khởi tạo một `FutureTask` thủ công bằng cách truyền vào một lambda `Callable` (ví dụ: in ra một thông báo và trả về số 99). Sau đó, đặt `FutureTask` vào một `Thread` và gọi `start()`. Sử dụng vòng lặp kiểm tra `isDone()` và cuối cùng gọi `get()` để lấy kết quả nhằm hiểu rõ cách hoạt động của lớp này.
- **Implementation:** Mở mã nguồn của lớp `FutureTask` trong JDK, đọc kỹ phương thức `run()`. Phân tích khối `try-catch` và cách thức phương thức `setException()` bẫy và xử lý ngoại lệ một cách an toàn.

## 9. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md), [169-Future.md](169-Future.md).
- **Official Documentation:** [FutureTask Javadoc (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/FutureTask.html).
