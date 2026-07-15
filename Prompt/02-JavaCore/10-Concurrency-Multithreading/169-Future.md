```yaml
Difficulty: Medium
Prerequisites:
  - 168-Callable
  - ThreadPool Concepts
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High
Production Importance: High
Java Version:
  - 1.5 (Concurrency API)
```

# 169 - Future Interface

## 1. Learning Objective (Mục Tiêu Học Tập)
Hãy tưởng tượng khi bạn đặt hàng tại một quán nước đông khách (tương đương với việc submit một tác vụ `Callable` vào `ThreadPool`). Thu ngân sẽ không yêu cầu bạn phải đứng chờ tại quầy cho đến khi thức uống hoàn thành, vì điều đó sẽ gây tắc nghẽn hàng đợi (tương tự như nghẽn luồng CPU). Thay vào đó, thu ngân cung cấp cho bạn một **biên lai có số thứ tự (đại diện cho `Future`)**. Bạn có thể làm việc khác trong lúc chờ, và khi tác vụ hoàn tất, bạn mang biên lai đến để nhận kết quả.

Đây chính là mục đích ra đời của `java.util.concurrent.Future<V>`. Trong chương này, bạn sẽ học cách sử dụng `Future` để: truy xuất kết quả với `get()`, hủy bỏ tác vụ đang thực thi với `cancel()`, cũng như hiểu rõ những hạn chế của nó (lý do dẫn đến sự ra đời của `CompletableFuture`).

## 2. Interface Hierarchy & API Lõi (Cấu trúc và API cốt lõi)

`Future` là một interface ngắn gọn bao gồm 5 phương thức chính:

```java
public interface Future<V> {
    // 1. Lấy kết quả (Blocking)
    V get() throws InterruptedException, ExecutionException;
    V get(long timeout, TimeUnit unit) throws InterruptedException, ExecutionException, TimeoutException;

    // 2. Hủy tác vụ
    boolean cancel(boolean mayInterruptIfRunning);

    // 3. Kiểm tra trạng thái
    boolean isCancelled();
    boolean isDone();
}
```

## 3. Deep Dive into Methods (Chi tiết các phương thức)

### 3.1. Phương thức get() (Chờ đợi đồng bộ)
Phương thức này sẽ chặn (block) luồng đang gọi nó. Khi luồng chính (Main Thread) gọi `future.get()`:
**Kết quả thực thi:**
- Nếu tác vụ (`Callable`) đã hoàn thành: Kết quả được trả về ngay lập tức.
- Nếu tác vụ **chưa hoàn thành**: Luồng chính sẽ bị đưa vào trạng thái **`WAITING`**. Hệ điều hành sẽ tạm ngưng cấp phát CPU cho luồng này cho đến khi tác vụ nền hoàn thành, lúc đó luồng chính mới được đánh thức để nhận kết quả và tiếp tục thực thi.
👉 Nếu sử dụng `get()` không hợp lý, bạn có thể vô tình biến chương trình đa luồng của mình thành đơn luồng vì các luồng sẽ liên tục phải chờ đợi lẫn nhau (blocking).

### 3.2. Phương thức get(timeout, TimeUnit) (Chờ có giới hạn thời gian)
Để tránh tình trạng hệ thống bị treo vô thời hạn (ví dụ khi có lỗi mạng hoặc cơ sở dữ liệu không phản hồi), bạn nên sử dụng phương thức `get` có giới hạn thời gian.
Ví dụ: `future.get(5, TimeUnit.SECONDS)`. Nếu sau 5 giây tác vụ chưa hoàn tất, một ngoại lệ `TimeoutException` sẽ được ném ra. Điều này giúp luồng chính thoát khỏi trạng thái chờ đợi, qua đó có thể xử lý lỗi hoặc thông báo cho người dùng thay vì treo toàn bộ hệ thống.

### 3.3. Hủy tác vụ với cancel(boolean)
Khi cần hủy một tác vụ đang chờ hoặc đang chạy, ta gọi `future.cancel()`.
Ý nghĩa của tham số `mayInterruptIfRunning`:
- `cancel(false)`: Nếu tác vụ đã bắt đầu chạy, nó sẽ không bị ngắt ngang mà vẫn tiếp tục thực thi cho đến khi hoàn thành. Tuy nhiên, `Future` sẽ được đánh dấu là đã hủy và kết quả của nó sẽ bị bỏ qua. Việc này giúp đảm bảo an toàn cho các thao tác không thể bị gián đoạn (ví dụ: ghi dữ liệu vào cơ sở dữ liệu).
- `cancel(true)`: Hệ thống sẽ cố gắng ngắt tác vụ ngay lập tức bằng cách gửi tín hiệu ngắt (`Thread.interrupt()`) đến luồng đang thực thi. Nếu tác vụ đang ở trạng thái chờ (ví dụ: `Thread.sleep()` hoặc chờ I/O), nó sẽ lập tức ném ra `InterruptedException` và kết thúc. Nếu tác vụ đang thực hiện các tính toán nặng (CPU-bound) mà không tự kiểm tra trạng thái ngắt (thông qua `Thread.currentThread().isInterrupted()`), nó vẫn có thể tiếp tục chạy cho đến khi hoàn thành, mặc dù `Future` đã đánh dấu là bị hủy.

---

## 4. Internal Execution Flow (Luồng thực thi bên trong)

Khi bạn submit một tác vụ vào `ThreadPoolExecutor`, quá trình diễn ra như sau:
```java
// Từ luồng Main:
Future<String> future = pool.submit(myCallableTask);

// Bên trong ThreadPoolExecutor:
protected <T> RunnableFuture<T> newTaskFor(Callable<T> callable) {
    return new FutureTask<T>(callable); // Đóng gói Callable vào trong một đối tượng FutureTask
}
```
Khi tác vụ được đưa vào hàng đợi chờ thực thi, hàm `submit` sẽ trả về ngay lập tức một đối tượng `FutureTask` đại diện cho kết quả tương lai. Tại thời điểm này, đối tượng `Future` chưa có kết quả. Khi Worker Thread hoàn thành việc xử lý `Callable`, nó sẽ lưu kết quả vào bên trong đối tượng `FutureTask`. Lúc này, bất kỳ luồng nào đang bị chặn bởi hàm `get()` sẽ được đánh dấu là có thể thức dậy và nhận được kết quả.

---

## 5. Memory Analysis (Xử lý ngoại lệ)

Hãy tưởng tượng một tác vụ `Callable` trong quá trình thực thi ném ra một ngoại lệ (ví dụ: `NullPointerException`).
- Khi Worker Thread gặp lỗi, nó sẽ không làm sập (crash) toàn bộ chương trình.
- Thay vào đó, đối tượng `Future` sẽ bắt lấy ngoại lệ này và lưu nó trữ nội bộ. Trạng thái của tác vụ được đánh dấu là hoàn tất (bị lỗi).
- Ngoại lệ này sẽ không được phát ra cho đến khi luồng chính gọi `future.get()`. Khi đó, phương thức `get()` sẽ ném ra `ExecutionException` bọc lấy nguyên nhân gốc (`getCause()`) của ngoại lệ ban đầu. Điều này giúp tách biệt rủi ro lỗi ra khỏi luồng Worker và yêu cầu luồng gọi (caller) phải sử dụng khối try-catch để chủ động xử lý kết quả trả về một cách an toàn.

---

## 6. The 4 Fatal Flaws (Bốn nhược điểm của Future)

Giao diện `Future` trong những phiên bản Java đầu có những điểm hạn chế lớn:
1. **Không hỗ trợ nối chuỗi (Chaining)**: Bạn không thể cấu hình luồng công việc phức tạp như "lấy dữ liệu từ dịch vụ A, sau đó truyền vào dịch vụ B". `Future` không hỗ trợ callback bất đồng bộ để tự động kích hoạt tác vụ tiếp theo.
2. **Thiếu cơ chế lắng nghe sự kiện (Non-blocking)**: Để lấy được kết quả, bạn buộc phải dùng phương thức `get()`, vốn sẽ làm chặn luồng gọi (blocking) cho đến khi tác vụ kết thúc. Nó không có cơ chế "báo cáo khi xong" (listeners).
3. **Không hỗ trợ gom nhóm (Combining)**: Rất khó để chạy và gộp kết quả của nhiều đối tượng `Future` lại với nhau một cách dễ dàng. Bạn thường phải dùng vòng lặp và chờ từng `Future` kết thúc một cách tuần tự.
4. **Không thể tự hoàn thành kết quả bằng tay (Manual Completion)**: Nếu có lỗi hệ thống hoặc bạn muốn chủ động hoàn tất một `Future` bằng một giá trị mặc định (fallback), API này không hỗ trợ.

👉 Những thiếu sót này đã được khắc phục triệt để trong Java 8 với sự ra đời của **`CompletableFuture`**, một công cụ mạnh mẽ và toàn diện hơn cho lập trình bất đồng bộ.

---

## 7. Interview Questions

**1. [Deep] Khi một tác vụ đang thực thi vòng lặp tính toán liên tục và luồng chính gọi `future.cancel(true)`, liệu tác vụ đó có bị dừng ngay lập tức không? Tại sao cơ chế hủy tác vụ lại được thiết kế như vậy?**
- **Mục đích của câu hỏi:** Hiểu cơ chế gián đoạn hợp tác (Cooperative Interruption Mechanism) trong Java.
- **Giải thích / Trả lời:** Gọi `cancel(true)` sẽ kích hoạt phương thức `Thread.interrupt()` trên luồng đang thực thi tác vụ.
Nếu luồng đang ở trạng thái chờ (ví dụ: đang gọi `Thread.sleep()` hoặc chờ đọc I/O chặn), nó sẽ lập tức ném ra ngoại lệ `InterruptedException` và ngừng thực thi.
Tuy nhiên, nếu luồng đang thực hiện các tính toán liên tục bằng CPU (trong vòng lặp `while/for` không chứa các thao tác blocking), tín hiệu `interrupt` chỉ làm nhiệm vụ thiết lập cờ ngắt (interrupt flag) là `true`. Luồng sẽ không tự động dừng lại. Lập trình viên phải tự chịu trách nhiệm kiểm tra trạng thái cờ bằng cách gọi `Thread.currentThread().isInterrupted()` trong vòng lặp để thoát sớm nếu tác vụ bị hủy. Thiết kế này dựa trên nguyên lý "gián đoạn hợp tác" để luồng có cơ hội dọn dẹp tài nguyên và lưu trạng thái trước khi kết thúc một cách an toàn, tránh việc dữ liệu bị hỏng nếu luồng bị ngắt đột ngột.

**2. [System Design] Vấn đề gì sẽ xảy ra nếu bạn gọi `future.get()` ngay sau khi submit một tác vụ trong kiến trúc xử lý yêu cầu (web request) của máy chủ?**
- **Mục đích của câu hỏi:** Hiểu về rủi ro của việc gọi phương thức chặn (blocking) trong kiến trúc bất đồng bộ.
- **Giải thích / Trả lời:** Gọi `get()` ngay sau khi tạo `Future` sẽ chặn luồng xử lý chính. Điều này hoàn toàn phá vỡ lợi ích của việc chạy bất đồng bộ, vì thực chất bạn đang biến mô hình đa luồng thành mô hình thực thi tuần tự chặn lẫn nhau. Thời gian thực thi vẫn không thay đổi nhưng lại tiêu tốn chi phí đổi ngữ cảnh (context switch).
Cách dùng tốt nhất của `Future` là submit hàng loạt các tác vụ song song, tiếp tục thực hiện công việc độc lập ở luồng chính, và chỉ gọi `get()` khi thực sự cần thu thập tất cả các kết quả ở bước cuối cùng. Trong kiến trúc hiện đại, bạn nên ưu tiên sử dụng `CompletableFuture` với các callback (hàm gọi lại) để hoàn toàn không bị chặn.

**3. [Basic] Điều gì sẽ xảy ra nếu bạn gọi phương thức `get()` sau khi đã hủy tác vụ bằng `cancel(true)`?**
- **Mục đích của câu hỏi:** Hiểu trạng thái hủy bỏ và xử lý ngoại lệ của `Future`.
- **Giải thích / Trả lời:** Khi gọi `get()` trên một `Future` đã bị hủy bỏ, hệ thống sẽ ném ra ngoại lệ `CancellationException`. Điều này là hợp lý do tác vụ đại diện cho kết quả đó đã không được phép thực thi trọn vẹn, không có giá trị trả về hợp lệ để cung cấp.

## 8. Exercises

- **Basic:** Tạo một `ThreadPool` và submit một `Callable` có chứa một vòng lặp in ra các số từ 1 đến 5, mỗi lần ngủ 1 giây. Lưu lại đối tượng `Future`. Luồng main sẽ chờ 2 giây, sau đó gọi `future.cancel(true)` để ngắt luồng. Xử lý ngoại lệ `InterruptedException` bên trong `Callable` để in ra thông báo "Tác vụ đã bị ngắt!". Luồng main sau đó gọi `future.isCancelled()` và in ra kết quả kiểm tra trạng thái hủy.
- **Implementation:** Viết một chương trình submit một tác vụ `Callable` cố ý phát sinh lỗi `NullPointerException` trong quá trình thực thi. Trong luồng chính, gọi `future.get()` bên trong khối `try-catch`, bắt ngoại lệ `ExecutionException` và sử dụng `.getCause()` để in ra loại và thông điệp thực sự của ngoại lệ ban đầu.

## 9. References & Cross References
- **See Also:** [170-FutureTask.md](170-FutureTask.md), [171-CompletableFuture.md](171-CompletableFuture.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md).
- **Official Documentation:** [Future (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Future.html).
