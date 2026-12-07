```yaml
Difficulty: Basic
Prerequisites:
  - 167-Runnable
  - Generics
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: High
Production Importance: High
Java Version:
  - 1.5 (Generics & Concurrency API)
  - 1.8 (Cờ @FunctionalInterface)
```

# 168 - Giao diện tính toán (Callable Interface) (Bản bách khoa toàn thư)

## 1. Purpose & Design Motivation
Trong nhiều năm từ 1995 đến 2004, hệ sinh thái Java sử dụng chủ yếu `Runnable` cho đa luồng. Điều này dẫn đến việc lập trình viên phải sử dụng các biến toàn cục (global variables) để có thể lấy được dữ liệu trả về từ một luồng (vì phương thức `run()` trả về `void` và không cho phép ném ngoại lệ checked).
Đến Java 5 (năm 2004), cùng với sự ra đời của **Generics**, đội ngũ JDK đã thiết kế ra một bản nâng cấp quan trọng của `Runnable`, mang tên **`java.util.concurrent.Callable<V>`**. 
Sứ mệnh của nó: Cho phép một tác vụ chạy đa luồng có khả năng trả về dữ liệu có kiểu (Generics V) và cho phép ném ngoại lệ (throws Exception) ra bên ngoài để luồng gọi xử lý.

## 2. Inheritance Hierarchy & Interfaces

```java
@FunctionalInterface
public interface Callable<V> {
    /**
     * Computes a result, or throws an exception if unable to do so.
     */
    V call() throws Exception;
}
```
Cấu trúc này giải quyết được những hạn chế của `Runnable` trước đó.

## 3. Healing The Wounds (Cách Callable giải quyết hạn chế của Runnable)

Hãy nhìn vào chữ ký `V call() throws Exception;`. Nó giải quyết hai hạn chế lớn nhất của `Runnable`:

### Khắc phục 1: Cho phép trả về kết quả (Returns `V`)
Khi bạn dùng Generics như `Callable<Integer>`, phương thức `call()` bắt buộc trả về kiểu `Integer`. 
Thay vì phải lưu kết quả vào một biến dùng chung bên ngoài tác vụ như `Runnable`, bạn chỉ việc dùng lệnh `return` ngay trong tác vụ. Dữ liệu sẽ được gói lại và trả về an toàn cho luồng gọi (ví dụ luồng main) thông qua đối tượng `Future`. Điều này giúp giảm thiểu việc chia sẻ dữ liệu toàn cục và tránh các vấn đề tranh chấp bộ nhớ (race condition).

### Khắc phục 2: Cho phép ném ngoại lệ (Throws Exception)
Bởi vì chữ ký phương thức có khai báo `throws Exception`, các đoạn mã xử lý bên trong hàm `call()` (như đọc file ném `IOException` hay lỗi kết nối mạng) có thể ném thẳng ngoại lệ ra ngoài mà không bị bắt buộc phải dùng khối `try-catch` ngay bên trong phương thức. Ngoại lệ sẽ được truyền đến luồng đang chờ kết quả (luồng gọi `get()`), giúp cho việc thiết kế xử lý lỗi linh hoạt và gọn gàng hơn rất nhiều.

---

## 4. Internal Mechanism & Usage Block (Cơ chế hoạt động và cách sử dụng)

> [!WARNING]
> **Không thể truyền trực tiếp vào Thread:** Nếu bạn tạo một tác vụ bằng `Callable` và bọc nó bằng `new Thread(myCallable)`, trình biên dịch Java sẽ báo lỗi ngay lập tức.

Tại sao? 
Bởi vì lớp `Thread` (thành phần giao tiếp trực tiếp với luồng hệ điều hành) chỉ nhận đối tượng triển khai `Runnable`. Lớp `Thread` không có hàm khởi tạo nào nhận tham số là `Callable`.

Vậy làm sao để chạy một `Callable` trên một luồng mới?
**Bắt buộc phải dùng một thành phần trung gian. Có 2 cách phổ biến sau:**

### Cách 1: Dùng lớp trung gian `FutureTask` (Tạo luồng thủ công)
`FutureTask` là một lớp đặc biệt triển khai giao diện `Runnable`, đồng thời có thể nhận vào một đối tượng `Callable` trong hàm khởi tạo. Nhờ đó, nó có thể được truyền vào lớp `Thread`.
```java
// 1. Tạo tác vụ Callable có trả về dữ liệu
Callable<Integer> task = () -> {
    System.out.println("Đang xử lý tác vụ đa luồng...");
    Thread.sleep(2000); 
    return 100;
};

// 2. Bọc Callable vào đối tượng FutureTask (FutureTask triển khai Runnable)
FutureTask<Integer> futureTask = new FutureTask<>(task);

// 3. Truyền FutureTask vào Thread để khởi chạy
Thread t = new Thread(futureTask);
t.start(); // Khởi chạy luồng!

// 4. Luồng Main đợi để lấy kết quả
Integer result = futureTask.get(); // Lệnh này chặn luồng Main cho đến khi có kết quả!
System.out.println("Kết quả lấy được: " + result);
```

### Cách 2: Sử dụng ThreadPool (Cách hiện đại và khuyên dùng)
Thay vì tạo `Thread` thủ công, chúng ta gửi (submit) các tác vụ `Callable` vào một ThreadPool. ThreadPool sẽ tự động quản lý luồng và trả về đối tượng `Future`.
```java
ExecutorService pool = Executors.newFixedThreadPool(2);
// Gửi tác vụ vào Pool. Hàm submit trả về một đối tượng Future để chứa kết quả.
Future<Integer> receipt = pool.submit(() -> { return 500; });

Integer data = receipt.get(); // Gọi get() để chờ lấy kết quả
```

---

## 5. Comparison Table (So sánh Callable vs Runnable)

| Tiêu chí | `java.lang.Runnable` (1995) | `java.util.concurrent.Callable` (2004) |
|----------|-----------------------------|----------------------------------------|
| **Chữ ký phương thức**  | `void run()`                | `V call() throws Exception`            |
| **Kiểu trả về** | `void` (Không trả về dữ liệu) | Trả về kiểu `<V>` được định nghĩa qua Generics. |
| **Xử lý ngoại lệ Checked**| Bắt buộc phải `try-catch` bên trong phương thức `run()`. | Cho phép `throws` ném ngoại lệ ra ngoài để luồng gọi xử lý.|
| **Khởi tạo với Thread**| Có thể truyền trực tiếp vào `new Thread(runnable)`. | Không thể truyền trực tiếp. Phải dùng lớp trung gian `FutureTask` hoặc ThreadPool. |
| **Vai trò thiết kế** | Xử lý các tác vụ ngầm không quan tâm đến kết quả (Background Job). | Xử lý các tác vụ tính toán cần lấy kết quả (Task Processing). |

---

## 6. Interview Questions

**1. [Deep] Bạn tạo một tác vụ bằng Callable và submit vào ExecutorService. Bên trong tác vụ xảy ra NullPointerException. Lỗi này sẽ đi đâu? Chương trình có bị crash và in lỗi ra console ngay lập tức không? Lập trình viên bắt lỗi ở đâu?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết sâu về cơ chế ném ngoại lệ trong Callable và Future.
- **Giải thích / Trả lời:** Điểm đặc biệt của Callable so với Runnable là khi xảy ra ngoại lệ, ngoại lệ sẽ không làm sập chương trình hay in ngay ra console. Thay vào đó, ngoại lệ (như NullPointerException) sẽ được bắt lại và lưu trữ ngầm bên trong đối tượng `Future`. Log console sẽ hoàn toàn tĩnh lặng.
Chỉ khi luồng gọi (ví dụ luồng main) sử dụng phương thức `future.get()` để lấy kết quả, ngoại lệ lúc nãy mới được bọc vào trong một `ExecutionException` và ném ra. Lúc này lập trình viên cần bọc khối `try-catch` quanh lệnh `get()` để xử lý lỗi một cách triệt để.

**2. [System Design] Có nên chuyển toàn bộ mã nguồn đang dùng Runnable sang Callable để "hiện đại hơn" và tận dụng tính năng trả về dữ liệu hay ném ngoại lệ không?**
- **Mục đích của câu hỏi:** Đánh giá khả năng lựa chọn công cụ phù hợp với bài toán của kỹ sư thiết kế. 
- **Giải thích / Trả lời:** Hoàn toàn không nên. Nguyên tắc thiết kế là: Callable chỉ nên dùng khi tác vụ thực sự có dữ liệu đầu ra hoặc cần luồng gọi xử lý ngoại lệ đồng bộ. 
Nếu tác vụ là dọn dẹp file, ghi log ngầm mà không cần ai quan tâm đến kết quả, việc dùng Callable sẽ gây lãng phí bộ nhớ và chi phí tạo đối tượng `Future` không cần thiết. Với các tác vụ fire-and-forget, `Runnable` vẫn là lựa chọn nhẹ, tối ưu và đúng ngữ nghĩa nhất. Không nên lạm dụng Callable khi không cần kết quả trả về.

**3. [Basic] Vì sao JDK không thêm hàm khởi tạo (constructor) cho lớp Thread để nhận trực tiếp Callable mà lại bắt người dùng đi đường vòng qua FutureTask?**
- **Mục đích của câu hỏi:** Hiểu về lịch sử thiết kế và mối quan hệ giữa Thread trong Java và Thread của hệ điều hành.
- **Giải thích / Trả lời:** Luồng hệ điều hành ở mức thấp (native thread) chỉ hiểu cơ chế thực thi một con trỏ hàm không có giá trị trả về cho luồng cha. Bản chất việc tạo luồng là rẽ nhánh thực thi độc lập, không duy trì một kết nối nhận kết quả trực tiếp giữa luồng cha và luồng con. 
Để một luồng con có thể truyền kết quả về luồng cha một cách an toàn đa luồng, cần phải có một đối tượng bộ nhớ dùng chung, quản lý trạng thái hoàn thành và khóa đợi chờ (blocking). Việc nhét cơ chế phức tạp này vào lớp `Thread` gốc sẽ phá vỡ thiết kế cốt lõi của nó. Do đó, JDK cung cấp `FutureTask` đóng vai trò là một cầu nối, vừa là một Runnable để tương thích với cấu trúc nguyên thủy, vừa bọc lấy chức năng trả về dữ liệu.

## 7. Exercises

- **Basic:** Tạo một đối tượng `FutureTask` bọc lấy `Callable<String>`, bên trong thực hiện lệnh ngủ (sleep) 2 giây và trả về chuỗi "Tác vụ đã hoàn thành!". Khởi chạy `FutureTask` này bằng một `Thread` mới. Ở luồng main, in ra "Đang chờ kết quả..." và gọi `task.get()`. Quan sát việc luồng main bị chặn lại 2 giây trước khi nhận được chuỗi kết quả.
- **Implementation:** Viết mã cố tình ném ra `IOException` bên trong hàm `call()` của `Callable`. Submit tác vụ này vào ThreadPool và không sử dụng `try-catch` trong `call()`. Hãy thử không gọi `get()` để thấy lỗi bị "nuốt" im lặng như thế nào, sau đó gọi `get()` và bắt lấy ngoại lệ `ExecutionException` để in nguyên nhân gốc (cause) ra màn hình.

## 8. References & Cross References
- **See Also:** [167-Runnable.md](167-Runnable.md), [169-Future.md](169-Future.md).
- **Prerequisites:** [92-Generics.md](../06-Generics/92-Generics.md).
- **Official Documentation:** [Callable (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Callable.html).
