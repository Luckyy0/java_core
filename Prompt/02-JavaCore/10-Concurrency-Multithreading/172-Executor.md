```yaml
Difficulty: Basic
Prerequisites:
  - 166-Creating-Threads
  - Command Design Pattern
Estimated Reading Time: 20 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường bị hỏi gộp chung với ExecutorService)
Production Importance: High (Nền tảng kiến trúc gốc của mọi Framework Java)
Java Version:
  - 1.5 (Gói java.util.concurrent)
```

# 172 - Executor Interface (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước Java 1.5, mỗi khi muốn chạy đa luồng, lập trình viên thường phải tự viết lệnh `new Thread(task).start()`. Việc này tiêu tốn nhiều tài nguyên do chi phí tạo và hủy Thread liên tục, dẫn đến lãng phí bộ nhớ và rủi ro OutOfMemoryError (OOM).

Giao diện `java.util.concurrent.Executor` ra đời để giải quyết vấn đề này. Trong chương này, bạn sẽ học cách tách biệt hoàn toàn (decoupling) giữa việc **gửi nhiệm vụ (task submission)** và việc **thực thi nhiệm vụ (task execution)**.

## 2. The Golden Interface (Cấu Trúc Giao Diện)

Kiến trúc phân luồng hiện đại trong Java được xây dựng dựa trên giao diện lõi này:

```java
public interface Executor {
    /**
     * Executes the given command at some time in the future.
     */
    void execute(Runnable command);
}
```
Giao diện này chỉ định nghĩa duy nhất một phương thức, thể hiện chuẩn xác mẫu thiết kế Command (Command Pattern). Bằng cách truyền một nhiệm vụ (`Runnable`) vào `Executor`, thành phần thực thi sẽ tự động xử lý cách thức chạy nhiệm vụ đó dựa trên cơ chế bên dưới.

## 3. The Paradigm Shift (Sự Thay Đổi Về Kiến Trúc)

### Trước kỷ nguyên Executor (Coupling cao)
```java
// Code liên kết chặt chẽ (high coupling) với việc quản lý Thread
Runnable task = () -> System.out.println("Quét nhà");
new Thread(task).start(); 
```
👉 Việc gắn chặt mã logic nghiệp vụ với quản lý tài nguyên hệ thống (Thread) gây ra nhiều vấn đề. Nếu có 10,000 yêu cầu, ứng dụng sẽ tạo ra 10,000 Thread mới. Điều này làm cạn kiệt tài nguyên của hệ điều hành và gây treo hoặc sập hệ thống.

### Kỷ nguyên Executor (Decoupling)
```java
Runnable task = () -> System.out.println("Quét nhà hiệu quả");

// Tách biệt giữa nhiệm vụ và cơ chế thực thi
Executor myMachine = ... // Khởi tạo một Executor (ví dụ: Thread Pool)
myMachine.execute(task); // Giao nhiệm vụ cho Executor xử lý
```
👉 Lập trình viên thiết kế tính năng nghiệp vụ giờ đây chỉ cần quan tâm đến logic của nhiệm vụ (`Runnable`). Các vấn đề về quản lý tài nguyên, tạo luồng, hoặc sử dụng bao nhiêu lõi CPU sẽ do phần cấu hình khởi tạo của `Executor` (như Thread Pool) đảm nhiệm.

## 4. Execution Flow Analysis (Luồng Thực Thi Của Executor)

Tài liệu Javadoc của `Executor` có ghi: *"Thực thi lệnh tại một thời điểm nào đó trong tương lai"*.
Nhiều lập trình viên lầm tưởng rằng việc gọi phương thức `executor.execute(task)` mặc định sẽ luôn luôn chạy đa luồng. Điều này là không chính xác!

Phương thức `execute` hoạt động như thế nào phụ thuộc hoàn toàn vào cách triển khai (implementation) của giao diện `Executor`. Nó có thể hoạt động ở một trong hai chế độ chính:

### Chế độ 1: Thực thi đồng bộ (Synchronous)
```java
class DirectExecutor implements Executor {
    public void execute(Runnable r) {
        r.run(); // Thực thi trực tiếp trên luồng gọi
    }
}
```
👉 Ở cách triển khai này, nhiệm vụ được gọi thông qua `run()` và sẽ chạy trực tiếp trên luồng (Thread) gọi phương thức `execute`. Điều này khiến luồng chính bị chặn (blocked) cho đến khi nhiệm vụ hoàn tất, hoàn toàn không tạo luồng mới hay chạy đa luồng.

### Chế độ 2: Thực thi bất đồng bộ (Asynchronous)
```java
class ThreadPerTaskExecutor implements Executor {
    public void execute(Runnable r) {
        new Thread(r).start(); // Tạo luồng mới để thực thi nhiệm vụ
    }
}
```
👉 Ở cách triển khai này, `Executor` tạo ra một luồng mới hoặc sử dụng các luồng có sẵn (trong trường hợp của `ThreadPoolExecutor`) để thực thi nhiệm vụ dưới nền. Luồng chính sẽ lập tức được giải phóng để làm việc khác.

---

## 5. Why Abstracting is King? (Tầm Quan Trọng Của Việc Trừu Tượng Hóa)

Hỏi: Vì sao không sử dụng trực tiếp `new Thread().start()` mà phải tạo thêm giao diện `Executor`?
Đáp: **Đảm bảo tính linh hoạt (Flexibility) và dễ dàng bảo trì.**
Giả sử bạn phát triển một ứng dụng thanh toán triển khai ở nhiều môi trường với các cấu hình máy chủ khác nhau. Việc lập trình hướng giao diện (`Executor`) giúp mã nguồn dễ dàng thay đổi cấu hình mà không ảnh hưởng tới logic nghiệp vụ:
- Với máy chủ cấu hình thấp (1 lõi CPU): Bạn có thể cung cấp một `DirectExecutor` (chạy đồng bộ) để tiết kiệm bộ nhớ, tránh tạo luồng vô tội vạ gây sập hệ thống.
- Với máy chủ cấu hình cao (nhiều lõi CPU): Bạn có thể cung cấp một Thread Pool thông qua `Executor` để xử lý song song hàng ngàn tác vụ một cách mượt mà.

Sự tách biệt này cho phép cấu hình ứng dụng thay đổi linh hoạt thông qua một giao diện duy nhất, tuân thủ nguyên tắc Dependency Inversion (chữ D trong SOLID) giúp code sạch và dễ duy trì.

---

## 6. Interview Questions

**1. [Basic] Giao diện cốt lõi trong gói java.util.concurrent (từ Java 1.5) dùng để nhận và thực thi các Runnable task tên là gì và phương thức chính của nó?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức API cơ bản.
- **Giải thích / Trả lời:** Giao diện đó là `Executor` với phương thức duy nhất `void execute(Runnable command);`. Giao diện này chịu trách nhiệm nhận vào một `Runnable` và tách biệt hoàn toàn việc tạo tác vụ khỏi cơ chế thực thi bên dưới của hệ thống.

**2. [System Design] Có nên chỉ sử dụng giao diện `Executor` cơ bản trong ứng dụng lớn không? Tại sao hầu hết mọi người khuyên dùng `ExecutorService` thay thế?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về quản lý vòng đời luồng và dịch vụ.
- **Giải thích / Trả lời:** Giao diện `Executor` cơ bản thiếu khả năng quản lý vòng đời thực thi. Yếu điểm chí mạng của nó là không cung cấp cách để tắt (shutdown) các luồng đang chạy. Nếu ứng dụng sử dụng các Thread Pool chạy ngầm, khi tiến trình chính đóng lại, hệ điều hành (JVM) có thể bị treo (hang) do các luồng ngầm vẫn đang chờ việc. `ExecutorService` mở rộng từ `Executor` cung cấp các công cụ thiết yếu để dừng hệ thống (như `shutdown()`) và hỗ trợ nhận kết quả trả về (`Callable` và `Future` qua phương thức `submit()`), giúp quản lý vòng đời hoàn thiện hơn và tránh kẹt tài nguyên.

## 7. Exercises

- **Basic:** Tạo một class triển khai giao diện `Executor` theo dạng đồng bộ (Synchronous). Ghi đè phương thức `execute` sao cho nó gọi thẳng `r.run()`. Viết một hàm `main` sử dụng class này và in ra tên của luồng (`Thread.currentThread().getName()`) để xác nhận tác vụ vẫn đang chạy trên cùng luồng `main`.
- **Implementation:** Viết một class triển khai giao diện `Executor` theo dạng bất đồng bộ (Asynchronous). Ghi đè phương thức `execute` để tạo luồng mới `new Thread(r).start()`. Viết hàm `main` thực thi nhiều tác vụ in log ra console và quan sát cách luồng mới thực thi song song, giúp luồng `main` không bị chặn.

## 8. References & Cross References
- **See Also:** [173-ExecutorService.md](173-ExecutorService.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [166-Creating-Threads.md](166-Creating-Threads.md), [254-Java-Design-Principles.md](../12-Advanced-Java-Design-and-Best-Practices/254-Java-Design-Principles.md) (SOLID / Command Pattern).
- **Official Documentation:** [Executor Interface (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executor.html).
