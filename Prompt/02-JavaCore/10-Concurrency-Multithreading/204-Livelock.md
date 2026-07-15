```yaml
Difficulty: Medium
Prerequisites:
  - 203-Deadlock
  - 181-ReentrantLock (tryLock)
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Thường được hỏi kèm theo Deadlock để phân biệt 2 loại lỗi bế tắc)
Production Importance: High (Gây tốn CPU 100% nhưng ứng dụng vẫn không chạy được việc gì)
Java Version:
  - N/A
```

# 204 - Vòng Lặp Tránh Né (Livelock) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Deadlock (Bài 203) là khi 2 Thread ôm khóa và bị treo (Block/CPU 0%). Còn **Livelock** là một thảm họa thậm chí còn khó chịu hơn: Các Thread vẫn sống, vẫn đang chạy cực nhanh (CPU 100%), nhưng chẳng làm được tích sự gì cả! 
Hiện tượng này y hệt như việc 2 người đi bộ ngược chiều nhau trên một cái hành lang hẹp. Cả 2 đều lịch sự lách sang trái, rồi lại cùng lách sang phải để nhường đường, cứ thế lách qua lách lại vô tận mà không ai đi qua được. Kết thúc bài này, bạn sẽ nắm được sự khác biệt cốt lõi giữa Deadlock và Livelock, và biết cách sử dụng kỹ thuật **Random Backoff (Lùi bước với thời gian chờ ngẫu nhiên)** để phá giải vòng luẩn quẩn này!

## 2. Livelock In Action (Ví dụ thực tế về một ca Livelock)

**Mô hình kinh điển (Dùng `tryLock` sai cách):**
Ở bài trước, ta đã học cách dùng `tryLock` để phá Deadlock. Nhưng nếu dùng vòng lặp vô hạn kết hợp với `tryLock` không khéo, nó sẽ sinh ra Livelock!
```java
public void transfer(Account from, Account to, int amount) {
    while (true) {
        if (from.getLock().tryLock()) {
            try {
                // Nhường đường! 
                // Nếu không lấy được khóa 2, sẽ nhả khóa 1 ra 
                if (to.getLock().tryLock()) { 
                    try {
                        from.withdraw(amount);
                        to.deposit(amount);
                        break; // Thành công thì thoát vòng lặp
                    } finally { to.getLock().unlock(); }
                }
            } finally { from.getLock().unlock(); }
        }
        // Thử lại từ đầu nếu thất bại
    }
}
```

**Diễn biến vụ việc:**
1. Thread 1 chạy đến lấy khóa **A** thành công.
2. CÙNG LÚC ĐÓ, Thread 2 cũng chạy đến lấy khóa **B** thành công.
3. Thread 1 cố gắng lấy khóa **B** ➔ Thất bại (Vì Thread 2 đang nắm). Nó tự động nhả khóa **A** ra để nhường đường. 
4. CÙNG LÚC ĐÓ, Thread 2 cũng cố gắng lấy khóa **A** ➔ Thất bại (Vì Thread 1 vẫn đang nắm - ở bước 3 nó chưa kịp nhả hoặc do chạy đồng thời). Nó cũng tự động nhả khóa **B** ra.
5. CẢ 2 THREAD lại chạy vòng lặp mới. Và chúng nó lại CÙNG LÚC nắm lấy khóa của mình. Rồi lại CÙNG LÚC nhả khóa ra! 

👉 **Kết quả:** Hai Thread liên tục "nhường đường cho nhau", nhả khóa rồi lại lấy khóa lặp đi lặp lại hàng triệu lần mỗi giây! CPU đạt 100% mà không luồng nào chuyển tiền được thành công! Livelock xảy ra! 

---

## 3. Livelock vs Deadlock (Cuộc phân tranh giữa 2 thế lực)

| Đặc tính | Deadlock (Bế tắc) | Livelock (Tránh né vô tận) |
| :--- | :--- | :--- |
| **Trạng thái của Thread** | `BLOCKED` hoặc `WAITING` | `RUNNABLE` (Hoạt động liên tục) |
| **Mức tiêu thụ CPU** | Gần như `0%` | Có thể lên tới `100%` (Tốn CPU rất nhiều) |
| **Cách phát hiện** | Rất dễ (Chỉ cần dùng `jstack` là thấy ngay) | Khó hơn nhiều (Thread vẫn chạy, phải đọc log hoặc theo dõi logic của ứng dụng) |
| **Ví dụ thực tế** | 2 xe hơi kẹt nhau ở ngã tư, đứng im không nhúc nhích. | 2 khách bộ hành né nhau liên tục trong hành lang hẹp. |

---

## 4. The Antidote: Random Backoff (Thuốc giải ngẫu nhiên)

Livelock xảy ra là do 2 Thread có tốc độ chạy quá đều nhau, dẫn tới sự "trùng nhịp". 
Cách giải quyết rất đơn giản: **Phá nhịp của chúng nó bằng 1 thời gian chờ ngẫu nhiên (Random Backoff)!**

```java
public void transfer(Account from, Account to, int amount) {
    Random random = new Random(); // Sinh số ngẫu nhiên
    while (true) {
        if (from.getLock().tryLock()) {
            try {
                if (to.getLock().tryLock()) { 
                    try {
                        from.withdraw(amount);
                        to.deposit(amount);
                        break; 
                    } finally { to.getLock().unlock(); }
                }
            } finally { from.getLock().unlock(); }
        }
        
        // THUỐC GIẢI Ở ĐÂY:
        try {
            // Ngủ ngẫu nhiên từ 0 đến 100 milliseconds
            Thread.sleep(random.nextInt(100)); 
        } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```
👉 Thread 1 ngủ 20ms, Thread 2 ngủ 75ms. Thread 1 sẽ dậy sớm hơn, nó sẽ lấy khóa xong xuôi hết trước khi Thread 2 ngủ dậy. Nhịp điệu đã bị lệch pha. Phá giải hoàn toàn Livelock! (Thuật toán Backoff này cũng được dùng rất nhiều trong các giao thức của mạng máy tính như Ethernet CSMA/CD).

---

## 5. Interview Questions

**1. [Deep] Tại sao người ta lại nói rằng việc chuyển từ `synchronized` sang dùng `ReentrantLock.tryLock()` tuy giúp bạn tránh được Deadlock nhưng lại có nguy cơ gây ra Livelock? NẾU xảy ra Livelock thì hệ thống của bạn sẽ trải qua những hiện tượng gì?**
- **Mục đích của câu hỏi:** Đánh giá khả năng hiểu rõ bản chất của Livelock do dùng `tryLock` sai cách.
- **Giải thích / Trả lời:** `synchronized` là 1 cơ chế khóa chờ chặn (blocking). Nếu bạn không lấy được khóa, Thread của bạn sẽ bị JVM tự động đưa vào trạng thái ngủ `BLOCKED` (không tốn CPU). Cơ chế này rất dễ gây ra Deadlock (hai Thread cùng bị block vô thời hạn). Khi bạn chuyển sang dùng `tryLock()`, bạn đã thay đổi cơ chế từ chờ chặn sang chờ tích cực (active polling / spin-lock). Tức là nếu không lấy được khóa, bạn tự nhả ra và lại tiếp tục chạy vòng lặp để thử lại. Nếu cả 2 Thread đều chạy active polling với tốc độ chạy lại đều như nhau, sẽ dẫn đến Livelock. Hiện tượng của Livelock đó là mức sử dụng CPU của server sẽ bị đẩy lên 100% (do các Thread chạy vòng lặp liên tục). Quạt tản nhiệt của server kêu rất to nhưng ứng dụng của bạn lại không hoàn thành được bất kỳ 1 request nào cả! 

**2. [System Design] Có nên dùng 1 kỹ thuật lùi bước có thời gian cố định (Fixed Backoff - ví dụ `Thread.sleep(100)` cho tất cả các Thread) để giải quyết Livelock thay vì dùng lùi bước thời gian ngẫu nhiên (Random Backoff) không? Hậu quả là gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết sâu sắc về bản chất của việc giải quyết Livelock.
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG FIXED BACKOFF! Livelock xảy ra chính là bởi vì các Thread đang chạy CÙNG NHỊP ĐIỆU (cùng nhả khóa và cùng thử lại cùng 1 lúc). Nếu bạn dùng Fixed Backoff (cho tất cả các Thread cùng ngủ đúng 100 milliseconds), thì sau 100ms, tất cả chúng nó sẽ lại TỈNH DẬY CÙNG 1 LÚC. Và chúng nó lại chạy tới chỗ lấy khóa cùng 1 lúc! Nhịp điệu của chúng vẫn giữ nguyên sự đồng bộ. Fixed Backoff chỉ làm cho Livelock diễn ra chậm lại (tốn ít CPU hơn 1 chút) nhưng hoàn toàn không thể phá giải được vòng lặp vô hạn này. Bắt buộc phải dùng Random Backoff (ngủ ngẫu nhiên từ 0 đến 100ms) để tách rời nhịp chạy của các Thread ra! 

## 7. Exercises

- **Basic:** Tạo class `LivelockCreator`. Viết 1 hàm chuyển tiền có 2 khóa (dùng `ReentrantLock` và `tryLock()`). Nếu không lấy được khóa 2 thì tự nhả khóa 1 ra và thử lại bằng vòng lặp `while(true)`. Tạo 2 Thread chạy song song chuyển tiền qua lại cho nhau. Chạy thử và mở Task Manager (hoặc Activity Monitor) để quan sát CPU. Bạn sẽ thấy CPU tự nhiên tăng lên rất cao mặc dù chương trình không in ra được 1 dòng lệnh thành công nào cả (Livelock đang diễn ra). 
- **Implementation:** Tạo class `SafeLivelockFreeTransfer`. Copy lại đoạn mã gây ra Livelock ở bài Basic trên. Áp dụng thuật toán **Random Backoff**. Sử dụng `Thread.sleep(new Random().nextInt(50))` đặt ở cuối của vòng lặp `while(true)`. Chạy lại chương trình và quan sát CPU cùng với dòng in "Chuyển tiền thành công" đã có thể xuất hiện trở lại (CPU cũng trở về trạng thái mát mẻ). 

## 8. References & Cross References
- **See Also:** [203-Deadlock.md](203-Deadlock.md), [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** Context Switch.
- **Official Documentation:** [Livelock (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/essential/concurrency/starvelive.html).
