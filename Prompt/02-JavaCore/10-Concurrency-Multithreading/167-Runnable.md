```yaml
Difficulty: Basic
Prerequisites:
  - OOP Interfaces
  - Functional Interface (Java 8)
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: High (Đặc biệt so sánh Runnable vs Callable)
Production Importance: High (Đơn vị nhỏ nhất của hệ thống ThreadPool)
Java Version:
  - 1.0
  - 1.8 (Đánh dấu @FunctionalInterface)
```

# 167 - Giao diện Runnable (Runnable Interface)

## 1. Mục đích và động lực thiết kế (Purpose & Design Motivation)
Khi Java được phát triển vào năm 1995, các kỹ sư Sun Microsystems cần một bản hợp đồng (contract) chuẩn mực để mô tả một khối lượng công việc (task) có thể giao cho một luồng (Thread) thực thi.
**Động lực thiết kế:** `java.lang.Runnable` ra đời với một sứ mệnh duy nhất: đóng gói một khối lệnh. Nó có triết lý thiết kế "bắn và quên" (fire and forget). Khi một luồng nhận nhiệm vụ này, nó sẽ thực thi cho đến khi kết thúc mà không trả về kết quả cho hệ thống khởi tạo. Đây là một thiết kế ưu tiên sự đơn giản tối đa.

## 2. Cây kế thừa và Interface (Inheritance Hierarchy & Interfaces)

```java
@FunctionalInterface
public interface Runnable {
    public abstract void run();
}
```
Cấu trúc interface này vô cùng đơn giản, chỉ bao gồm một phương thức duy nhất không có đối số và không trả về giá trị. Kể từ JDK 1.8, nó được gắn annotation `@FunctionalInterface`, chính thức hỗ trợ Lambda Expression trong lập trình hàm (Functional Programming).

## 3. Ba hạn chế lớn (The 3 Fatal Limitations)

Sự đơn giản trong thiết kế ban đầu mang lại 3 hạn chế đáng kể (điều này dẫn đến sự ra đời của `Callable` sau này).

### 1. Không hỗ trợ trả về kết quả (No Return Value)
Hàm `run()` có kiểu trả về là `void`. Nếu bạn giao cho luồng nhiệm vụ đọc một tệp tin lớn và đếm số từ, **nó không có cách nào trực tiếp trả về kết quả đếm cho hàm gọi!** Bạn bắt buộc phải sử dụng các biến dùng chung (ví dụ: biến toàn cục) để luồng ghi kết quả vào. Cách làm này dễ dẫn đến rủi ro rò rỉ bộ nhớ (memory leak) và các vấn đề về điều kiện tương tranh (race condition).

### 2. Không thể ném ra ngoại lệ Checked Exception (Cannot Throw Checked Exception)
Chữ ký của hàm `run()` không bao gồm từ khóa `throws`. 
Nếu bên trong mã nguồn của bạn thực hiện các tác vụ như gọi cơ sở dữ liệu, gọi `Thread.sleep(1000)` hoặc gọi mạng sinh ra `InterruptedException` hay `IOException`, bạn bắt buộc phải dùng khối `try-catch` ngay bên trong hàm `run()`. Bạn không thể ném lỗi lên phương thức gọi nó. Hạn chế này khiến mã nguồn dễ bị phình to do phải bao bọc bởi nhiều khối xử lý ngoại lệ.

### 3. Lỗi kết thúc trong im lặng (Silent Death)
Nếu bên trong hàm `run()` xảy ra một ngoại lệ không mong muốn (như chia cho không `ArithmeticException` hoặc `NullPointerException`), ngoại lệ này sẽ làm luồng đó kết thúc đột ngột (silent crash). Luồng chính (main thread) vẫn sẽ tiếp tục hoạt động bình thường mà không nhận được thông báo về sự cố. 
Cách khắc phục tiêu chuẩn cho vấn đề này là phải sử dụng `UncaughtExceptionHandler` cho luồng, điều này làm tăng thêm độ phức tạp cho mã nguồn.

---

## 4. Các cách khởi tạo (Comprehensive Initialization Rules)

### 4.1. Sử dụng Anonymous Inner Class (Cách truyền thống)
```java
Runnable task = new Runnable() {
    @Override
    public void run() {
        System.out.println("Thực thi công việc trong Runnable theo cách truyền thống");
    }
};
```
(Cách này sẽ sinh ra thêm một tệp `.class` ẩn trên ổ đĩa lúc biên dịch).

### 4.2. Sử dụng Lambda Expression (Cách hiện đại)
```java
Runnable modernTask = () -> System.out.println("Thực thi siêu tốc với Lambda O(1)!");
```
(Sử dụng kỹ thuật `invokedynamic` ở tầng biên dịch, giúp tránh tạo ra các đối tượng lớp ẩn thừa thãi và tiết kiệm bộ nhớ RAM).

---

## 5. Phân tích luồng thực thi (Execution Flow Analysis)

Tại sao không viết trực tiếp mã thực thi vào đối tượng `Thread` mà nên đóng gói vào `Runnable`?
Trả lời: **Vì kiến trúc cốt lõi của ThreadPool**.
`ExecutorService` (sẽ học ở bài kế tiếp) duy trì sẵn một nhóm các luồng đang chờ công việc. Nó yêu cầu lập trình viên đóng gói các công việc (job/task) và đưa vào hàng đợi. 
`Runnable` đóng vai trò hoàn hảo để đóng gói các nhiệm vụ này (có thể truyền qua lệnh `pool.execute(Runnable)`). Cách tiếp cận này thể hiện sức mạnh của việc tách biệt giữa kiến trúc luồng thực thi và logic nghiệp vụ, giúp hệ thống hoạt động mượt mà và dễ bảo trì.

---

## 6. Cơ chế nội bộ với hệ điều hành (Internal Mechanism Rules)

Đừng đánh giá thấp cơ chế thực thi của `Thread` khi kết hợp với `Runnable`.
Mã nguồn nội bộ của `Thread` chứa một tham chiếu đến `Runnable`:
```java
public class Thread implements Runnable {
    private Runnable target; // Tham chiếu đến đối tượng Runnable chứa logic

    public Thread(Runnable target) {
        this.target = target;
    }

    @Override
    public void run() {
        if (target != null) {
            target.run(); // Thực thi trực tiếp phương thức run() của đối tượng truyền vào
        }
    }
}
```
Khi hệ điều hành (OS Kernel) hoàn tất khởi tạo luồng và gọi lại vùng nhớ của Java thông qua JNI, phương thức đầu tiên được gọi chính là hàm `run()` của đối tượng `Thread`. Quá trình này diễn ra thông suốt với chi phí bao bọc cực thấp (zero wrapper cost).

---

## 7. Đánh giá hiệu năng (Performance Analysis Rules)

| Tiêu chí | Anonymous Inner Class (`new Runnable{}`) | Lambda Expression (`() -> {}`) | Lưu ý (Caveat) |
|----------|------------------------------------------|--------------------------------|----------------|
| Chi phí khởi tạo | Cần cấp phát bộ nhớ tạo đối tượng và sinh thêm class ẩn. | Sử dụng `invokedynamic`, không tạo ra đối tượng thừa, tốc độ rất nhanh. | Lambda mang lại hiệu năng cao nhưng cần quản lý biến bao đóng tốt. |
| Nguy cơ rò rỉ bộ nhớ (Memory Leak) | Giữ tham chiếu ngầm đến lớp bên ngoài (outer class bound). | Không giữ tham chiếu ngầm đến lớp ngoài, bộ nhớ độc lập. | Nếu Lambda sử dụng biến bên ngoài (capture variable), nó sẽ tạo đối tượng đóng gói và tiêu tốn thêm bộ nhớ! |

---

## 8. Lịch sử các phiên bản (Version Evolution Rules)
- **JDK 1.0:** Giới thiệu interface tiêu chuẩn để định nghĩa các khối lượng công việc.
- **JDK 1.5:** Nhận thấy những hạn chế nghiêm trọng do không trả về kết quả, nhóm phát triển đã bổ sung thêm `Callable` để khắc phục các điểm yếu này.
- **JDK 1.8:** Tái thiết kế kiến trúc và gắn thêm annotation `@FunctionalInterface` cho `Runnable`.

---

## 9. Câu hỏi phỏng vấn (Interview Questions)

**1. [Deep] Tại sao Interface Runnable lại có chữ ký hàm `void run()` không trả về kết quả và không ném ra exception? Khuyết điểm lớn nhất khi áp dụng trong thực tế là gì?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về thiết kế đa luồng và khả năng giao tiếp giữa các luồng (Inter-thread communication).
- **Giải thích / Trả lời:** Được thiết kế từ năm 1995, Runnable áp dụng triết lý "bắn và quên" (fire and forget). Khuyết điểm lớn nhất là nếu muốn thu thập kết quả, lập trình viên bắt buộc phải dùng các cơ chế phụ trợ phức tạp như mảng một phần tử, biến dùng chung có đồng bộ hóa (synchronized), điều này rất dễ dẫn đến lỗi. Sự phức tạp này đã buộc Java phải ra mắt cấu trúc `Callable` kết hợp `Future` để hỗ trợ trả về kết quả và xử lý ngoại lệ một cách an toàn.

**2. [System Design] Có nên dùng biểu thức lambda trực tiếp như `new Thread(() -> s.call()).start();` bên trong một vòng lặp xử lý 100,000 requests không?**
- **Mục đích của câu hỏi:** Đánh giá khả năng quản lý tài nguyên hệ thống và kỹ năng tránh lỗi OOM (Out Of Memory).
- **Giải thích / Trả lời:** KHÔNG. Việc khởi tạo một Thread thủ công rất tốn kém tài nguyên hệ điều hành (overhead). Việc gọi vòng lặp tạo 100,000 luồng sẽ làm cạn kiệt tài nguyên RAM, gây ra lỗi OOM, dẫn đến crash ứng dụng và làm treo hệ thống do chi phí chuyển đổi ngữ cảnh (context switching). Giải pháp chuẩn là đóng gói logic vào `Runnable` và gửi (submit) vào một bộ đệm luồng thông qua `ExecutorService`.

**3. [Basic] Khi luồng gặp lỗi gây kết thúc (crash) đột ngột, làm thế nào để luồng chính nhận biết được và ghi lại (log) sự cố?**
- **Mục đích của câu hỏi:** Kiểm tra kỹ năng xử lý lỗi đột ngột ở luồng.
- **Giải thích / Trả lời:** Không thể dùng khối `try-catch` bọc lệnh khởi chạy luồng ở hàm `main` vì các luồng hoạt động hoàn toàn độc lập với nhau. Để xử lý sự cố này, bạn cần cấu hình một bộ lắng nghe ngoại lệ cho luồng thông qua phương thức `Thread.setUncaughtExceptionHandler((thread, exception) -> { /* Ghi lại sự cố vào log */ });`. Điều này giúp hệ thống bắt được ngoại lệ trước khi luồng hoàn toàn bị hủy.

## 10. Bài tập thực hành (Exercises)

- **Basic:** Tạo một `Runnable` sử dụng Lambda Expression để in các ký tự từ A đến Z. Khởi tạo 5 luồng cùng chạy tác vụ này đồng thời. Quan sát sự ngẫu nhiên trong thứ tự in để hiểu về cơ chế lập lịch CPU (CPU scheduling) và tranh chấp tài nguyên.
- **Implementation:** Viết một interface mới kế thừa `Runnable`, mở rộng thêm một hàm có khả năng ném ra Exception (ví dụ `void runThrows() throws Exception`). Khởi tạo và xử lý mã ném ngoại lệ để hiểu lý do tại sao cấu trúc mặc định của JDK 1.0 lại gây khó khăn trong việc quản lý luồng.

## 11. Tài liệu tham khảo (References & Cross References)
- **Xem thêm:** [166-Creating-Threads.md](166-Creating-Threads.md), [168-Callable.md](168-Callable.md).
- **Kiến thức tiền đề:** [106-Functional-Interfaces.md](../07-Functional-Programming/106-Functional-Interfaces.md).
- **Tài liệu chính thức:** [Runnable Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Runnable.html).
