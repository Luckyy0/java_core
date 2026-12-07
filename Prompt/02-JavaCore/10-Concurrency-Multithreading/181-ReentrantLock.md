```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - Cơ chế Try-Finally
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High
Production Importance: Extremely High (Kiến trúc chuẩn của mọi khóa hiện đại)
Java Version:
  - 1.5 (java.util.concurrent.locks)
```

# 181 - ReentrantLock (Khóa tái nhập)

## 1. Learning Objective (Mục tiêu học tập)
Từ khóa `synchronized` rất an toàn và dễ sử dụng, nhưng lại thiếu tính linh hoạt (ví dụ: không hỗ trợ timeout hoặc ngắt khi đang chờ khóa).
Trong Java 1.5, `ReentrantLock` được giới thiệu để cung cấp các tính năng khóa nâng cao. Kết thúc chương này, bạn sẽ nắm vững cấu trúc **Try-Finally**, làm chủ kỹ thuật thử lấy khóa (`tryLock`), khóa có thể bị ngắt (`lockInterruptibly`), và phân biệt giữa chế độ khóa công bằng (Fair) và không công bằng (Unfair).

## 2. The Flaws of `synchronized` (4 hạn chế của synchronized)

Tại sao cần `ReentrantLock` khi `synchronized` đã rất an toàn? Bởi vì `synchronized` có 4 điểm hạn chế lớn:
1. **Không hỗ trợ timeout (No Timeout):** Khi một Thread chờ lấy khóa, nó sẽ bị block vô thời hạn. Không có cách nào để thiết lập thời gian chờ tối đa (đây là nguyên nhân lớn gây ra Deadlock).
2. **Không thể bị ngắt (Uninterruptible):** Khi một Thread đang bị block để chờ khóa `synchronized`, việc gọi `Thread.interrupt()` sẽ không có tác dụng. Nó hoàn toàn bỏ qua tín hiệu ngắt và ở trạng thái BLOCKED của hệ điều hành (OS).
3. **Giới hạn phạm vi block:** Bạn bắt buộc phải khóa và mở khóa trong cùng một khối lệnh (scope). Không thể khóa ở một phương thức và mở khóa ở một phương thức khác (Hand-over-Hand locking).
4. **Không thể thăm dò trạng thái khóa (No Polling):** Bạn không thể kiểm tra xem khóa có đang rảnh hay không trước khi thử lấy khóa. Bất kỳ Thread nào chạm tới block `synchronized` đều ngay lập tức bị block nếu khóa đang bị giữ.

---

## 3. The Modern Arsenal: `java.util.concurrent.locks.Lock`

Interface `Lock` được thiết kế để giải quyết những hạn chế trên, cung cấp các phương thức linh hoạt:

```java
public interface Lock {
    void lock(); // Giống synchronized, chờ đợi vô thời hạn cho đến khi lấy được khóa.
    void lockInterruptibly() throws InterruptedException; // Chờ đợi khóa, nhưng có thể bị ngắt bởi Thread.interrupt().
    boolean tryLock(); // Thử lấy khóa ngay lập tức. Nếu khóa đang bị giữ, trả về false và không bị block.
    boolean tryLock(long time, TimeUnit unit) throws InterruptedException; // Thử chờ lấy khóa trong khoảng thời gian nhất định. Quá hạn sẽ trả về false.
    void unlock(); // BẮT BUỘC PHẢI GỌI THỦ CÔNG ĐỂ GIẢI PHÓNG KHÓA. Rất nguy hiểm nếu quên gọi.
    Condition newCondition();
}
```

---

## 4. The Golden Pattern (Khuôn mẫu Try-Finally bắt buộc)

> [!CAUTION]
> **Lưu ý quan trọng:** Khác với `synchronized` (JVM tự động giải phóng khóa ngay cả khi có ngoại lệ xảy ra), với `ReentrantLock`, bạn BẮT BUỘC phải tự giải phóng khóa bằng lệnh `unlock()`. 
> NẾU XẢY RA EXCEPTION VÀ BẠN QUÊN GỌI UNLOCK ➔ CÁC THREAD KHÁC SẼ CHỜ ĐỢI VÔ THỜI HẠN (DEADLOCK) GÂY TREO HỆ THỐNG!

**Mẫu code chuẩn bắt buộc phải sử dụng:**
```java
Lock lock = new ReentrantLock();

public void safeMethod() {
    lock.lock(); // Gọi khóa bên ngoài khối try để tránh lỗi xảy ra trước khi lấy được khóa.
    try {
        // ... Các thao tác với dữ liệu dùng chung (Critical Section) ...
    } finally {
        lock.unlock(); // LUÔN LUÔN được chạy bất chấp exception để đảm bảo khóa được giải phóng.
    }
}
```

---

## 5. Fairness & Unfairness (Khóa công bằng và không công bằng)

Đây là một tính năng đặc quyền của `ReentrantLock` cho phép bạn chọn thứ tự cấp phát khóa.

**Khóa công bằng (Fair Lock):** `Lock lock = new ReentrantLock(true);`
- Luật: Thread nào yêu cầu khóa trước sẽ được cấp khóa trước (thao tác theo hàng đợi FIFO).
- Ưu điểm: Tránh được tình trạng Thread bị "chết đói" (Starvation) - tức là không bao giờ đến lượt.
- Nhược điểm: Chi phí Context Switch (chuyển đổi ngữ cảnh) của hệ điều hành rất cao. Hiệu suất và thông lượng (throughput) chậm hơn rất nhiều so với khóa không công bằng.

**Khóa không công bằng (Unfair Lock):** `Lock lock = new ReentrantLock();` (MẶC ĐỊNH).
- Luật: Thread nào đang chiếm CPU và yêu cầu khóa sẽ có cơ hội nhận khóa ngay lập tức, bất chấp các Thread khác đang chờ trong hàng đợi.
- Giải thích vì sao đây là mặc định: Vì nó giúp hệ điều hành tránh được chi phí "đánh thức" (wake-up delay) các Thread đang ngủ trong hàng đợi. Thread đang hoạt động sẽ được làm việc ngay, giúp tăng thông lượng hệ thống lên gấp nhiều lần.

---

## 6. TryLock: The Deadlock Slayer (Vũ khí chống Deadlock)

`tryLock` cho phép ứng dụng phản hồi ngay lập tức thay vì bị kẹt khi không lấy được khóa.

```java
public void transferMoney() {
    // Thử lấy khóa với thời gian chờ tối đa 1 giây.
    if (lock.tryLock(1, TimeUnit.SECONDS)) {
        try {
            // Xử lý logic an toàn
        } finally {
            lock.unlock();
        }
    } else {
        // Không lấy được khóa sau 1 giây, thoát nhanh để không block hệ thống
        System.out.println("Hệ thống đang bận, vui lòng thử lại sau!");
    }
}
```
Kỹ thuật này giúp phá vỡ các chu kỳ chờ đợi vòng tròn gây ra Deadlock (Thread A chờ Thread B, Thread B lại chờ Thread A).

---

## 7. Interview Questions

**1. [Deep] Tại sao gọi là `ReentrantLock` (Khóa tái nhập)? Nếu một Thread đã giữ khóa, sau đó lại gọi `lock()` bên trong một phương thức khác trên cùng một đối tượng khóa thì điều gì sẽ xảy ra?**
- **Mục đích của câu hỏi:** Hiểu nguyên lý "tái nhập" (Reentrant) của khóa.
- **Giải thích / Trả lời:** "Reentrant" có nghĩa là Thread đã giữ khóa có thể tiếp tục vào các khối lệnh khác được bảo vệ bởi CÙNG khóa đó. Nếu Thread-1 đã lấy được khóa, khi gọi tiếp `lock()`, nó vẫn được thực thi ngay lập tức mà không bị block. Hệ thống sẽ duy trì một biến đếm (counter), mỗi lần gọi `lock()` biến đếm sẽ +1. Khi kết thúc, Thread phải gọi số lần `unlock()` tương ứng (biến đếm -1) cho đến khi về 0 để giải phóng hoàn toàn khóa cho các Thread khác. Nếu quên `unlock()`, khóa sẽ không bao giờ được nhả.

**2. [System Design] Có nên dùng `ReentrantLock(true)` (Khóa Fair) để giải quyết tình trạng tranh chấp dữ liệu giúp đảm bảo mọi request đều được xử lý công bằng không? Khuyết điểm lớn nhất là gì?**
- **Mục đích của câu hỏi:** Hiểu về chi phí Context Switch trong đa luồng.
- **Giải thích / Trả lời:** Tránh sử dụng khóa Fair trừ khi yêu cầu nghiệp vụ bắt buộc phải xử lý theo đúng thứ tự tuyệt đối. Vì khóa Fair làm tăng đột biến chi phí Context Switch. Khi khóa mở, hệ thống không cấp ngay cho Thread đang chạy mà phải mất thời gian đi "đánh thức" Thread đang ở trạng thái BLOCKED trong hàng đợi. Việc đánh thức này rất tốn tài nguyên và thời gian, làm thông lượng (throughput) của hệ thống giảm sút nghiêm trọng (có thể chậm hơn hàng chục lần) so với khóa Unfair. Do đó, mặc định nên sử dụng Unfair Lock.

**3. [Basic] Trong cú pháp `try-catch-finally`, việc gọi `lock.lock()` có bắt buộc phải nằm NGOÀI khối `try` không? Tại sao đặt `try { lock.lock(); ... }` lại nguy hiểm?**
- **Mục đích của câu hỏi:** Hiểu cách xử lý ngoại lệ an toàn với khóa.
- **Giải thích / Trả lời:** Bắt buộc phải gọi `lock.lock()` trước và bên ngoài khối `try`. Nếu đặt trong `try` và việc gọi `lock()` gây ra ngoại lệ (exception), khóa chưa hề được cấp phát thành công. Nhưng luồng thực thi vẫn nhảy vào `finally` và gọi `lock.unlock()`. Việc giải phóng một khóa mà Thread chưa nắm giữ sẽ ném ra lỗi `IllegalMonitorStateException`, che lấp lỗi ban đầu hoặc gây gián đoạn chương trình.

---

## 8. Exercises

- **Basic:** Viết một đoạn mã sử dụng `ReentrantLock` để đồng bộ hóa 2 Thread cùng truy cập vào một biến chia sẻ. Thử tạo tình huống quên gọi `unlock()` và quan sát hiện tượng Thread thứ 2 bị chờ vô thời hạn (Deadlock). Sau đó sửa lỗi bằng cách đưa `unlock()` vào khối `finally` chuẩn để thấy chương trình chạy trơn tru.
- **Implementation:** Xây dựng một chức năng mô phỏng API bằng phương thức `tryLock(1, TimeUnit.SECONDS)`. Giả lập Thread 1 giữ khóa trong 3 giây. Thread 2 thử lấy khóa, đợi 1 giây không được sẽ in ra thông báo "Hệ thống bận, vui lòng thử lại" và kết thúc an toàn thay vì bị kẹt chờ vô thời hạn như khi dùng `synchronized`.

---

## 9. References & Cross References
- **See Also:** [178-Synchronization.md](178-Synchronization.md), [182-ReadWriteLock.md](182-ReadWriteLock.md).
- **Prerequisites:** [Exception Handling] (Cơ chế Try-Finally).
- **Official Documentation:** [ReentrantLock (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html).
