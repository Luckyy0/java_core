```yaml
Difficulty: Basic
Prerequisites:
  - OOP (Inheritance vs Interfaces)
  - 165-Thread-Lifecycle
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Extremely High (Đặc biệt bẫy lỗi gọi hàm run() thay vì start())
Production Importance: High
Java Version:
  - 1.0 (Lõi Thread & Runnable)
  - 1.8 (Lambda Expression)
```

# 166 - Tạo lập luồng (Creating Threads)

## 1. Learning Objective (Mục tiêu học tập)

Để một đoạn mã chạy song song (hoặc đồng thời) với luồng chính (`main`), bạn phải đặt nó vào một luồng (thread).
Bài viết này phân tích 2 cách cơ bản nhất để tạo luồng trong Java: **Kế thừa lớp `Thread`** và **Thực thi giao diện `Runnable`**. Qua đó, chúng ta sẽ làm rõ tại sao trong thực tế, phương pháp thực thi giao diện lại được ưu tiên hơn phương pháp kế thừa lớp (dựa trên nguyên lý Composition over Inheritance). Đồng thời, bài viết cũng giải thích một lỗi phổ biến trong lập trình đa luồng: sự nhầm lẫn giữa việc gọi phương thức `run()` và `start()`.

## 2. Core Concepts & Syntax (Cú pháp và khái niệm cốt lõi)

### 2.1. Cách 1: Kế thừa lớp `java.lang.Thread`

Cách này liên quan đến việc tạo một lớp con kế thừa trực tiếp từ lớp `Thread` của Java.

```java
// 1. Tạo lớp con kế thừa Thread
class MyWorker extends Thread {
    @Override
    public void run() {
        System.out.println("Luồng 1 đang chạy: " + Thread.currentThread().getName());
    }
}

// 2. Chạy luồng ở hàm main
public class Main {
    public static void main(String[] args) {
        MyWorker t1 = new MyWorker();
        t1.start(); // Gọi start() để bắt đầu luồng mới
    }
}
```
**Khuyết điểm:** Ngôn ngữ Java không hỗ trợ đa kế thừa đối với lớp (không thể kế thừa từ nhiều lớp cùng lúc). Nếu `MyWorker` đã kế thừa lớp `Thread`, nó không thể kế thừa bất kỳ lớp nào khác (Ví dụ: `class MyWorker extends Employee, Thread` sẽ gây lỗi biên dịch).

### 2.2. Cách 2: Thực thi giao diện `java.lang.Runnable` (Cách tiêu chuẩn)

Cách này tách biệt giữa luồng (Thread) và tác vụ cần thực thi (Runnable task).

```java
// 1. Thực thi giao diện Runnable
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Công việc 2 đang chạy: " + Thread.currentThread().getName());
    }
}

// 2. Chạy luồng ở hàm main
public class Main {
    public static void main(String[] args) {
        MyTask task = new MyTask(); // Tác vụ cần thực thi
        Thread t2 = new Thread(task); // Truyền tác vụ vào luồng
        t2.start(); // Khởi động luồng mới
    }
}
```
**Ưu điểm:**
- Do Java cho phép một lớp thực thi (implement) nhiều giao diện cùng lúc, lớp `MyTask` có thể kế thừa từ một lớp khác (như `Employee`) và đồng thời thực thi thêm các giao diện khác (như `Serializable`). Điều này mang lại sự linh hoạt cao trong thiết kế kiến trúc phần mềm.
- Tách biệt nhiệm vụ rõ ràng. Đối tượng chứa logic thực thi (tác vụ) được tách biệt khỏi cơ chế quản lý luồng (lớp Thread). Đây là tiền đề quan trọng để sử dụng các công cụ quản lý luồng hiện đại như **ThreadPool**.

### 2.3. Cách 3: Sử dụng biểu thức Lambda (Java 8+)

Vì `Runnable` là một Functional Interface (chỉ có một phương thức trừu tượng duy nhất là `run()`), ta có thể sử dụng biểu thức Lambda để viết mã ngắn gọn hơn:

```java
Thread t3 = new Thread(() -> {
    System.out.println("Chạy luồng với Lambda: " + Thread.currentThread().getName());
});
t3.start();
```

---

## 3. Internal Mechanism (Cơ chế hoạt động bên trong lệnh `start()`)

Đây là điểm quan trọng nhất của bài viết:
**Sự khác biệt giữa `start()` và `run()`**.

Giả sử bạn có đoạn mã sau:
```java
Thread t = new Thread(() -> {
    System.out.println("Đang chạy trong luồng: " + Thread.currentThread().getName());
});
t.run(); // Gọi phương thức run() thay vì start()
```
Đoạn mã này có chạy không? **Có, mã bên trong vẫn thực thi bình thường mà không gây ra bất kỳ ngoại lệ nào.**
Vậy vấn đề nằm ở đâu? Vấn đề là **nó sẽ được thực thi trên luồng hiện tại (luồng gọi, thường là luồng `main`), chứ không tạo ra một luồng mới!** Kết quả là, mọi thao tác sẽ diễn ra tuần tự thay vì đồng thời, làm mất đi mục đích của lập trình đa luồng và có thể gây tắc nghẽn hệ thống.

### Cơ chế mã gốc (Native code) của Java Thread

Khi gọi phương thức `start()`, mã nguồn của Hotspot JVM (JDK 8) có cấu trúc như sau:
```java
public synchronized void start() {
    if (threadStatus != 0) throw new IllegalThreadStateException();
    // ...
    start0(); // Gọi phương thức native (JNI)
}

private native void start0(); 
```
Phương thức `start0()` sẽ gọi xuống tầng mã C/C++ của máy ảo JVM. Tại đây, nó sẽ sử dụng các hàm của hệ điều hành (như `pthread_create()` trên Linux hoặc `CreateThread()` trên Windows) để yêu cầu cấp phát và tạo một luồng cấp hệ điều hành (OS thread). 
Chỉ khi hệ điều hành hoàn tất việc tạo luồng mới, JVM mới gọi lại phương thức `run()` của đối tượng Java trên chính luồng mới được tạo ra.
👉 Đó là lý do bạn **không được gọi trực tiếp phương thức `run()`** nếu muốn thực thi mã trên một luồng mới.

---

## 4. Performance Analysis (Phân tích hiệu suất và chi phí tạo luồng)

Việc khởi tạo một luồng mới tiêu tốn nhiều tài nguyên của hệ điều hành:
1. **Chi phí bộ nhớ:** Khi khởi tạo `new Thread()`, hệ điều hành cần cấp phát một lượng bộ nhớ (thường khoảng 1MB) cho không gian stack của luồng.
2. **Chi phí gọi hệ thống (System call):** Việc giao tiếp với hệ điều hành thông qua native call sẽ tiêu tốn thời gian. Nếu bạn tạo một luồng mới cho mỗi yêu cầu xử lý (ví dụ: tạo 10,000 luồng cho 10,000 requests), chi phí chuyển đổi ngữ cảnh (context switching) và quản lý tài nguyên của hệ điều hành sẽ làm giảm hiệu năng hệ thống một cách đáng kể.
3. **Thực tiễn áp dụng:** Trong các ứng dụng thực tế trên môi trường production, người ta hiếm khi tạo luồng trực tiếp bằng cách gọi `new Thread()`. Thay vào đó, lập trình viên sử dụng **ExecutorService (ThreadPool)** để tái sử dụng luồng và quản lý tài nguyên hiệu quả hơn (khái niệm này sẽ được phân tích trong các bài sau).

---

## 5. Comparison Table (Bảng so sánh các cách tạo luồng)

| Tiêu chí | Kế thừa lớp `Thread` (Extend) | Thực thi `Runnable` (Implement) |
|----------|-------------------------------|---------------------------------|
| Thiết kế kiến trúc | Kém linh hoạt do Java không hỗ trợ đa kế thừa đối với lớp. | Linh hoạt cao (Composition). Cho phép lớp thực thi kế thừa từ lớp khác. |
| Mức độ liên kết | Tác vụ bị gắn chặt vào cơ chế quản lý luồng (Coupling cao). | Tác vụ và cơ chế thực thi luồng được tách biệt (Loosely coupled). |
| Khả năng sử dụng ThreadPool | Khó áp dụng trực tiếp vào ThreadPool. | Tương thích tốt. Các hàm API của Java (như ExecutorService) đều nhận tham số là các đối tượng Runnable. |

---

## 6. Interview Questions (Câu hỏi phỏng vấn)

**1. [Deep] Nếu bạn nhầm lẫn và gọi `t.run()` thay vì `t.start()`, và đoạn mã bên trong phương thức `run()` là một vòng lặp vô hạn `while(true)`, điều gì sẽ xảy ra với luồng chính (main thread) và các đoạn mã bên dưới?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về rủi ro khi gọi sai phương thức `run()` thay vì `start()`.
- **Giải thích / Trả lời:** Nếu bạn gọi `t.run()`, Java không tạo luồng mới mà sẽ chạy phương thức này trực tiếp trên luồng hiện tại (luồng `main`). Vì phương thức `run()` chứa vòng lặp vô hạn, luồng `main` sẽ bị mắc kẹt tại đó vĩnh viễn (blocking). Bất kỳ đoạn mã logic nào bên dưới lời gọi `t.run()` sẽ không bao giờ được thực thi. Cách giải quyết là sửa đổi lời gọi thành `t.start()`, khi đó hệ điều hành sẽ tạo luồng mới xử lý vòng lặp, và luồng `main` sẽ tiếp tục chạy bình thường xuống các dòng mã phía dưới.

**2. [System Design] Tại sao các nguyên tắc thiết kế phần mềm sạch (Clean Code/OOP) lại khuyến khích sử dụng `Runnable` thay vì kế thừa lớp `Thread` (ví dụ, không nên viết `class SalaryCalculator extends Thread`)?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về nguyên tắc thiết kế Composition over Inheritance và Single Responsibility Principle (SRP).
- **Giải thích / Trả lời:** Lớp `SalaryCalculator` có bản chất là xử lý logic nghiệp vụ, nó không phải là một luồng (thread). Việc ép một lớp nghiệp vụ kế thừa trực tiếp từ cơ chế quản lý luồng `Thread` của hệ thống là vi phạm nguyên tắc Đơn trách nhiệm (Single Responsibility Principle). Thay vào đó, thực thi `Runnable` cho phép đóng gói logic nghiệp vụ vào một tác vụ độc lập, giúp tách biệt trách nhiệm rõ ràng. Về sau, ta có thể dễ dàng chuyển giao các tác vụ này cho một ThreadPool quản lý mà không bị giới hạn về mặt kiến trúc.

**3. [Basic] Có thể gọi phương thức `start()` hai lần trên cùng một đối tượng luồng (Thread) để tạo ra hai luồng không? Điều gì sẽ xảy ra?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về trạng thái và vòng đời của luồng.
- **Giải thích / Trả lời:** Không thể. Việc gọi `start()` hai lần trên cùng một đối tượng Thread sẽ ném ra ngoại lệ `IllegalThreadStateException`. Mỗi đối tượng Thread chỉ đại diện cho một luồng hệ thống duy nhất và chỉ có thể được khởi động một lần. Nếu muốn chạy lại luồng hoặc tạo một luồng mới, bạn phải khởi tạo một đối tượng Thread mới hoàn toàn.

## 7. Exercises (Bài tập)

- **Cơ bản:** Tạo một lớp kế thừa trực tiếp từ `Thread` và một lớp sử dụng biểu thức Lambda với `Runnable`. Cả hai luồng sẽ in ra tên luồng hiện tại bằng `Thread.currentThread().getName()` ba lần. Khởi động cả hai luồng bằng lệnh `start()` trong hàm `main` và quan sát thứ tự xuất dữ liệu để hiểu về tính đồng thời.
- **Thực hành kiểm chứng lỗi:** Viết một chương trình trong đó gọi hàm `run()` của một đối tượng Thread (chứa vòng lặp lớn) từ luồng `main`, và đặt một lệnh in thông báo (ví dụ `System.out.println("Kết thúc")`) ngay bên dưới. Quan sát việc thông báo không bao giờ được in ra để hiểu cách luồng `main` bị kẹt. Sau đó sửa lại thành lệnh `start()` để thấy sự khác biệt.

## 8. References & Cross References
- **See Also:** [165-Thread-Lifecycle.md](165-Thread-Lifecycle.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [40-Abstraction.md](../03-OOP/37-Abstraction.md), [107-Lambda-Expressions.md](../07-Functional-Programming/107-Lambda-Expressions.md).
- **Official Documentation:** [Thread Class (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html), [Runnable Interface (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Runnable.html).
