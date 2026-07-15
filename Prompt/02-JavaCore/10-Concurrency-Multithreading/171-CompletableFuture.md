```yaml
Difficulty: Advanced
Prerequisites:
  - 169-Future
  - Functional Programming (Lambda, Consumer, Supplier, Function)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extremely High (Biểu tượng của lập trình bất đồng bộ hiện đại)
Production Importance: Critical (Sử dụng trong 100% các web server API hiệu suất cao hiện đại như Spring WebFlux, gRPC)
Java Version:
  - 1.8 (Ra đời cùng Lambda)
  - 9 (Bổ sung hàm timeout)
```

# 171 - CompletableFuture

## 1. Learning Objective (Mục tiêu học tập)
Nếu `Future` trong Java 1.5 có hạn chế vì buộc luồng chính (Main thread) phải chờ đợi bằng hàm `get()`, thì **`CompletableFuture` (Java 8)** ra đời để giải quyết triệt để vấn đề này.
Kết thúc bài này, bạn sẽ nắm bắt toàn bộ kỹ thuật lập trình **Reactive / Asynchronous Non-Blocking** (Bất đồng bộ không chặn). Làm chủ nghệ thuật nối các tác vụ (Chaining), gộp tác vụ (Combining), xử lý ngoại lệ (Exception Handling), và tối ưu hóa luồng CPU bằng các phương thức có hậu tố `Async`.

## 2. Core Concepts & The Paradigm Shift (Khái niệm cốt lõi và sự chuyển đổi mô hình)

### Hạn chế của Future: Lập trình Pull / Blocking
- Luồng chính giao việc cho luồng phụ ➔ Luồng chính tiếp tục công việc khác ➔ Luồng chính gọi `future.get()` và **phải chờ đợi (blocking)** cho đến khi có kết quả để xử lý tiếp.

### Giải pháp của CompletableFuture: Lập trình Push / Callback / Reactive
- Luồng chính giao việc cho luồng phụ kèm theo chỉ thị: *"Khi nào hoàn thành, hãy tự động thực hiện bước tiếp theo với kết quả đó. Không cần trả kết quả trực tiếp lại cho luồng chính"*.
- **Ưu điểm:** Luồng chính rảnh tay 100%, có thể tiếp tục thực hiện các tác vụ khác mà không bị chặn lại bởi phương thức `get()`. Mang lại trải nghiệm Non-Blocking hoàn toàn.

---

## 3. The 4 Pillars of CompletableFuture API (Bốn trụ cột của CompletableFuture API)

`CompletableFuture` implements 2 interface: `Future<T>` (kế thừa các tính năng cũ) và `CompletionStage<T>` (cho phép gắn các callback). Nó cung cấp hơn 50 phương thức, có thể chia thành 4 nhóm chính:

### Trụ cột 1: Khởi tạo (Creation)
Chúng ta không sử dụng `new Thread()` hay `executor.submit()`. Thay vào đó, sử dụng các phương thức tĩnh (static methods) của `CompletableFuture`.

- `runAsync(Runnable)`: Khởi tạo một luồng chạy bất đồng bộ nhưng không trả về kết quả.
- `supplyAsync(Supplier<U>)`: Khởi tạo một luồng chạy bất đồng bộ và trả về kết quả.

```java
// Khởi tạo tác vụ bất đồng bộ
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return "Dữ liệu được xử lý thành công!"; // Code chạy dưới một luồng (thread) riêng biệt ở background
});
```
*(Lưu ý: Nếu không truyền vào một Executor cụ thể, CompletableFuture sẽ tự động sử dụng thread pool mặc định là **`ForkJoinPool.commonPool()`** của JVM để thực thi.)*

---

### Trụ cột 2: Nối các tác vụ (Chaining & Callbacks)
Đây là tính năng mạnh mẽ nhất. Khi một tác vụ hoàn thành, nó sẽ tự động kích hoạt tác vụ tiếp theo mà không gây ra blocking.

- `thenApply(Function)`: Nhận đầu vào từ tác vụ trước, biến đổi và trả về một kết quả mới (tương tự như toán tử map).
- `thenAccept(Consumer)`: Nhận đầu vào từ tác vụ trước để tiêu thụ (ví dụ: in ra màn hình) và không trả về kết quả (`void`). Kết thúc chuỗi tác vụ.
- `thenRun(Runnable)`: Đợi tác vụ trước hoàn thành rồi chạy một khối lệnh mới, không nhận đầu vào và không trả về kết quả.

```java
CompletableFuture.supplyAsync(() -> "100")        // Trả về String "100" trên một luồng phụ
    .thenApply(s -> Integer.parseInt(s))          // Nhận String, chuyển đổi sang Integer 100
    .thenApply(i -> i * 10)                       // Nhân giá trị lên thành 1000
    .thenAccept(result -> System.out.println("Kết quả: " + result)); // Nhận kết quả và in ra console

// Luồng chính không bị chặn, chuỗi tác vụ trên sẽ được thực thi hoàn toàn bất đồng bộ ở background.
```

---

### Trụ cột 3: Gộp các tác vụ (Combining)
Khi cần lấy dữ liệu từ nhiều nguồn khác nhau cùng lúc (ví dụ: gọi API của 3 server khác nhau), bạn có thể chạy chúng song song và gộp kết quả lại một cách dễ dàng mà không bị chặn chờ.

- `thenCombine(otherFuture, BiFunction)`: Chờ cả hai `CompletableFuture` hoàn thành, sau đó lấy kết quả của cả hai gộp lại thành một dữ liệu duy nhất. (Ví dụ: So sánh giá từ 2 API và trả về giá rẻ nhất).
- `CompletableFuture.allOf(f1, f2, f3...)`: Đợi tất cả các `CompletableFuture` trong danh sách hoàn thành.
- `CompletableFuture.anyOf(f1, f2, f3...)`: Chạy đua nhiều `CompletableFuture`. Tác vụ nào hoàn thành xong trước sẽ trả về kết quả ngay lập tức, hủy bỏ sự chờ đợi các tác vụ còn lại.

---

### Trụ cột 4: Xử lý ngoại lệ (Exception Handling)
Xử lý lỗi mượt mà hơn rất nhiều so với khối `try-catch` kết hợp với `get()` của `Future`.

- `exceptionally(Function)`: Nằm ở cuối chuỗi tác vụ. Nếu có lỗi (Exception) xảy ra ở bất kỳ bước nào trước đó, luồng thực thi sẽ nhảy ngay vào khối `exceptionally` để xử lý. Nó cho phép trả về một giá trị mặc định để ứng dụng không bị gián đoạn.

```java
CompletableFuture.supplyAsync(() -> 10 / 0) // Ném ra lỗi ArithmeticException do chia cho 0
    .exceptionally(ex -> {
        System.out.println("Đã xảy ra lỗi! Trả về giá trị mặc định.");
        return -1; // Trả về giá trị an toàn
    })
    .thenAccept(System.out::println); // Vẫn in ra "-1" một cách bình thường
```

---

## 4. The `Async` Suffix Magic (Ý nghĩa của hậu tố Async)

Đây là điểm quan trọng để tối ưu hóa việc sử dụng luồng CPU trong kiến trúc ứng dụng. Các phương thức nối chuỗi như `thenApply`, `thenAccept` có hai phiên bản:

- **Phiên bản không có hậu tố `Async`** (Ví dụ `thenApply`):
Luồng nào thực thi tác vụ trước thì cũng sẽ đảm nhận việc thực thi tác vụ này. Ví dụ: Nếu Thread-A thực hiện `supplyAsync` xong, Thread-A sẽ chạy tiếp `thenApply`. Tuy nhiên, nếu bước 1 hoàn thành quá nhanh trước khi luồng chính kịp khai báo hàm `thenApply`, thì chính luồng chính (Main thread) có thể sẽ thực thi `thenApply`.

- **Phiên bản có hậu tố `Async`** (Ví dụ `thenApplyAsync`):
Hậu tố `Async` bắt buộc JVM phải lấy một luồng mới từ `Thread Pool` để thực thi tác vụ đó. Kể cả khi luồng trước đó đã chạy xong, nó cũng sẽ chuyển giao tác vụ tiếp theo cho một luồng khác thực hiện. Điều này giúp chia sẻ tải công việc, tối ưu hóa CPU cho các tác vụ I/O tốn thời gian, tránh làm tắc nghẽn luồng hiện tại.

---

## 5. Execution Model Evolution (Sự tiến hóa của mô hình thực thi)

`CompletableFuture` là nền tảng cốt lõi của lập trình Reactive (như Spring WebFlux, Reactor, RxJava). Nó giúp chuyển đổi từ mô hình lập trình tuần tự truyền thống sang mô hình bất đồng bộ toàn diện, tận dụng triệt để năng lực của CPU, giảm thiểu hiện tượng nghẽn luồng và giải quyết hiệu quả bài toán tải cao (high concurrency) cho các hệ thống hiện đại.

---

## 6. Interview Questions

**1. [Deep] Giả sử bạn có mã: `CompletableFuture.supplyAsync(() -> DB.getUsers());`
Câu lệnh chạy xong, luồng chính không gọi `get()`. Nếu có lỗi xảy ra bên trong hàm `DB.getUsers()`, điều gì sẽ xảy ra? Có lỗi nào in ra console không?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về Exception Handling trong CompletableFuture (Silent Failure).
- **Giải thích / Trả lời:** Sẽ không có bất kỳ thông báo lỗi nào in ra console. Lỗi sẽ bị "nuốt" hoàn toàn nếu không được xử lý. NẾU không sử dụng `.exceptionally()` HOẶC không gọi `get()`, exception sẽ bị giữ lại bên trong đối tượng `CompletableFuture`. Hậu quả là lập trình viên rất khó phát hiện lỗi vì không có Exception hay StackTrace nào trong log. 
**Bài học:** Khi dùng CompletableFuture, luôn sử dụng `exceptionally()` hoặc bắt lỗi đúng cách để tránh ứng dụng bị lỗi ngầm.

**2. [System Design] Có nên dùng phương thức `runAsync` hoặc các hàm có hậu tố `Async` không truyền `Executor` tùy chỉnh khi thực hiện các tác vụ gọi Database hoặc REST API (tác vụ I/O Blocking) lâu dài không?**
- **Mục đích của câu hỏi:** Hiểu rủi ro của `ForkJoinPool.commonPool()` đối với các tác vụ I/O.
- **Giải thích / Trả lời:** KHÔNG NÊN. Nếu dùng mặc định, `CompletableFuture` sẽ sử dụng `ForkJoinPool.commonPool()`. Kích thước của pool này mặc định bằng với số core CPU trừ đi 1. Nếu bạn đưa các tác vụ gọi network hoặc database chậm vào đây, chúng sẽ chiếm dụng toàn bộ các luồng của `commonPool` để đứng chờ (blocking). Việc này làm tê liệt hoàn toàn các chức năng xử lý bất đồng bộ khác đang chạy trên cùng JVM.
**Giải pháp:** Luôn truyền một `ThreadPoolExecutor` cấu hình riêng (với số lượng luồng đủ lớn) vào phương thức `Async` đối với các tác vụ I/O. Ví dụ: `supplyAsync(() -> callAPI(), customThreadPool)`.

**3. [Basic] Điểm khác biệt giữa `thenApply` và `thenAccept` là gì?**
- **Mục đích của câu hỏi:** Phân biệt các kiểu trả về trong pipeline.
- **Giải thích / Trả lời:**
  - `thenApply(Function)`: Nhận đầu vào, xử lý và **trả về** một kết quả mới (kiểu trả về `CompletableFuture<U>`). Dùng khi muốn biến đổi dữ liệu và tiếp tục nối chuỗi các xử lý phía sau.
  - `thenAccept(Consumer)`: Nhận đầu vào, xử lý nhưng **không trả về** gì (kiểu trả về `CompletableFuture<Void>`). Dùng ở cuối chuỗi để kết thúc tác vụ (ví dụ: in ra log), không thể nối thêm các tác vụ biến đổi dữ liệu phía sau.

---

## 7. Exercises

- **Basic:** Viết một chuỗi `CompletableFuture` sử dụng `supplyAsync` trả về số 1. Sau đó dùng `thenApply` cộng thêm 1 để giá trị thành 2. Cuối cùng sử dụng `thenAccept` để in ra chuỗi "Kết quả là: 2".
- **Implementation:** Viết một đoạn mã mô phỏng việc gọi API để lấy giá vé máy bay từ 3 nguồn khác nhau với thời gian chờ ngẫu nhiên (`Thread.sleep()`). Sử dụng `CompletableFuture.allOf()` để chờ tất cả hoàn thành, gộp danh sách kết quả lại và in ra vé có giá rẻ nhất.

---

## 8. References & Cross References
- **See Also:** [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md), [120-ForkJoinPool.md](120-ForkJoinPool.md).
- **Prerequisites:** [169-Future.md](169-Future.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [CompletableFuture (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html).
