```yaml
Difficulty: Medium
Prerequisites:
  - 181-ReentrantLock
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cực kỳ thường gặp khi hỏi về System Design / Rate Limiter)
Production Importance: High (Chốt chặn bảo vệ Database khỏi vụ nổ kết nối)
Java Version:
  - 1.5
```

# 185 - Trạm kiểm soát giấy phép (Semaphore) (Bản bách khoa toàn thư)

## 1. Learning Objective (Mục tiêu học tập)

Nếu khóa `ReentrantLock` là một phòng vệ sinh chỉ chứa được **ĐÚNG 1 NGƯỜI**, thì `Semaphore` chính là một bãi đỗ xe có **N CHỖ TRỐNG**.
Được phát minh bởi nhà khoa học máy tính huyền thoại Edsger W. Dijkstra, Semaphore (Tín hiệu đèn giao thông) là một cơ chế đồng bộ hóa kinh điển và mạnh mẽ. Kết thúc chương này, bạn sẽ nắm vững cơ chế cấp phát giấy phép (permits), phân biệt Semaphore nhị phân với khóa thông thường, và hiểu rõ nguy cơ tăng vọt số lượng giấy phép dẫn đến quá tải hệ thống nếu trả giấy phép sai cách. Đặc biệt, bạn sẽ biết cách ứng dụng Semaphore để xây dựng **Rate Limiter (Bộ giới hạn tần suất chống tấn công quá tải)**.

## 2. The Bouncer Concept (Luật lệ của người gác cửa)

Cấu trúc cơ bản của `java.util.concurrent.Semaphore`.
Bạn có thể khởi tạo một Semaphore với 5 giấy phép, giống như một người bảo vệ cầm 5 tấm vé cho khách vào cửa:
```java
Semaphore bouncer = new Semaphore(5); // Có 5 giấy phép (permits)
```

**Các thao tác cơ bản:**
1. **Lệnh xin vào cửa - `acquire()`:** Luồng (thread) nào muốn truy cập tài nguyên thì gọi hàm này.
   - Semaphore kiểm tra số giấy phép: Nếu còn, nó phát cho luồng đó 1 vé (số lượng vé giảm đi) và cho phép luồng tiếp tục chạy.
   - Các luồng tiếp theo đến sẽ lấy các vé còn lại cho đến khi hết (0 vé).
   - **Khi luồng số 6 đến?** Semaphore sẽ chặn luồng này lại và đưa vào trạng thái chờ (blocked/waiting). Luồng này phải ngủ đông cho đến khi có một luồng khác bên trong trả lại vé.

2. **Lệnh trả chỗ - `release()`:**
   - Một luồng bên trong (ví dụ luồng số 2) hoàn thành công việc và gọi hàm `release()`. Nó trả lại tấm vé cho Semaphore.
   - Khi Semaphore nhận lại 1 vé và thấy luồng số 6 đang chờ, nó sẽ yêu cầu hệ điều hành đánh thức luồng số 6 dậy để luồng này lấy vé và đi vào phần mã tiếp theo.

---

## 3. The 2 Faces of Semaphore (Semaphore đếm và Semaphore nhị phân)

### 1. Counting Semaphore (Semaphore đếm)
Đây là ứng dụng nổi bật nhất của Semaphore so với `ReentrantLock` (chỉ cho phép 1 luồng duy nhất). Khi khởi tạo `new Semaphore(10)`, bạn đang cho phép tối đa 10 luồng cùng thực thi một khối mã đồng thời. Nó thường được áp dụng để xây dựng Connection Pool cho Database (ví dụ: giới hạn số lượng kết nối tối đa để tránh cơ sở dữ liệu bị sập do quá tải, ép các kết nối dư thừa vào hàng đợi chờ).

### 2. Binary Semaphore (Semaphore nhị phân)
Khi bạn khởi tạo `new Semaphore(1)`, nó chỉ cho phép đúng 1 luồng truy cập tài nguyên tại một thời điểm. Lúc này, nó hoạt động gần giống một khóa **`ReentrantLock` (Mutex)**. Tuy nhiên, nó có một điểm khác biệt cốt lõi và có thể gây ra lỗi nghiêm trọng liên quan đến quyền sở hữu khóa.

---

## 4. The Ownership Trap (Cạm bẫy về quyền sở hữu)

> [!WARNING]
> Với `ReentrantLock`, nếu Thread-A đang nắm giữ khóa thì CHỈ CÓ THREAD-A MỚI ĐƯỢC QUYỀN GỌI `unlock()`. Nếu Thread-B cố tình gọi mở khóa của Thread-A, JVM sẽ lập tức ném ra lỗi (Exception). Đây gọi là sự sở hữu khóa (Lock Ownership).

**Nhưng Semaphore KHÔNG HỀ CÓ TÍNH SỞ HỮU NÀY!**
- Semaphore không ghi nhớ tên luồng đang giữ giấy phép. Nó chỉ đếm số lượng giấy phép còn lại.
- Tức là: Thread-A gọi `acquire()` để xin vé và đi vào khối mã xử lý.
- VÀ THREAD-B (một luồng hoàn toàn khác không hề lấy vé trước đó) CÓ QUYỀN GỌI `release()` ĐỂ TRẢ VÉ THAY CHO THREAD-A.
- ĐÚNG VẬY! Thread B hoàn toàn có quyền giải phóng giấy phép.
👉 **Hậu quả:** Nếu lập trình viên không đặt hàm giải phóng trong khối `try/finally` cẩn thận, hoặc gọi `release()` sai logic nhiều lần (ví dụ gọi 100 lần), số lượng giấy phép sẽ tự động tăng dần (từ 5 -> 6 -> 7 -> 100 vé). Điều này phá vỡ giới hạn bảo vệ, gây ra tình trạng hàng loạt luồng truy cập cùng lúc, làm quá tải máy chủ (DDoS nội bộ) và sập hệ thống!

---

## 5. Building A Rate Limiter (Thiết kế bộ giới hạn yêu cầu)

Mô hình thực tế khi ứng dụng Semaphore để bảo vệ hệ thống không bị quá tải.
Ví dụ: Một API tải file nặng chỉ cho phép tối đa 3 tiến trình chạy cùng lúc:
```java
public class APIDownloader {
    // Giới hạn chỉ cho phép 3 luồng xử lý cùng lúc
    private final Semaphore limiter = new Semaphore(3);

    public void downloadHeavyFile() {
        // tryAcquire() kiểm tra xem có lấy được vé không thay vì chờ vô tận
        if (limiter.tryAcquire()) { 
            try {
                // ... Xử lý tải file tốn nhiều RAM ...
            } finally {
                // TUYỆT ĐỐI CHỈ TRẢ VÉ KHI ĐÃ CẦM CHẮC ĐƯỢC VÉ!
                limiter.release(); 
            }
        } else {
            // Từ chối xử lý và báo lỗi hệ thống đang bận
            System.out.println("Máy chủ đang quá tải, vui lòng thử lại sau!");
        }
    }
}
```

---

## 6. Fairness in Semaphore (Tính công bằng trong Semaphore)

Tương tự như tính năng của hệ điều hành và `ReentrantLock`, bạn có thể khởi tạo Semaphore với chế độ công bằng (fairness) để chống lại hiện tượng "chết đói" (starvation) của luồng chờ lâu.
```java
Semaphore fairSemaphore = new Semaphore(5, true); 
```
- Nếu gán `true`: Các luồng đang chờ vé sẽ được xếp vào một hàng đợi (Queue). Ai tới trước sẽ được nhận vé trả lại trước (First In First Out - FIFO).
- Tuy nhiên, chế độ công bằng thường làm chậm tốc độ thực thi do tốn thêm tài nguyên quản lý luồng chờ. Mặc định Semaphore sẽ là không công bằng (unfair), nghĩa là các luồng mới đến có thể cướp ngay giấy phép của các luồng đang chờ sẵn nếu trùng đúng vào thời điểm có giấy phép được trả lại.

---

## 7. Interview Questions

**1. [Deep] Semaphore có hỗ trợ tính "tái gia nhập" (Reentrancy) giống như `ReentrantLock` không? Chuyện gì xảy ra nếu một luồng tự gọi `acquire()` nhiều lần liên tiếp?**
- **Mục đích của câu hỏi:** Phân biệt khả năng đếm và tính sở hữu khóa.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG CÓ TÍNH TÁI GIA NHẬP! Bởi vì nó không ghi nhớ luồng nào đang giữ vé. Nếu Thread-1 gọi `acquire()`, nó sẽ bị trừ 1 vé. Nếu Thread-1 tiếp tục gọi `acquire()` thêm lần nữa trong cùng khối mã đó, bộ đếm sẽ tiếp tục trừ đi 1 vé. Nếu số giấy phép giảm về 0, chính Thread-1 sẽ tự đưa mình vào trạng thái chặn (blocked) chờ vĩnh viễn (deadlock) tại chỗ! Do đó, không thể dùng Semaphore để giải quyết bài toán cần tính đệ quy hoặc lồng khóa an toàn như khóa tái gia nhập.

**2. [System Design] Có nên sử dụng Semaphore để bảo đảm an toàn toàn vẹn dữ liệu (Thread-Safe) chống lại sự tranh chấp dữ liệu (Data Race) không?**
- **Mục đích của câu hỏi:** Hiểu sai sự khác nhau giữa bộ giới hạn (Rate Limiter) và khóa đồng bộ độc quyền (Mutex).
- **Giải thích / Trả lời:** KHÔNG NÊN DÙNG SAI MỤC ĐÍCH! Bản chất của Semaphore (với số permits > 1) là cho phép nhiều luồng chạy song song. Nếu có 5 luồng cùng vượt qua `Semaphore(5)` và cùng thao tác sửa đổi một biến chung (như `count++`), dữ liệu vẫn sẽ bị sai lệch hoàn toàn. Semaphore được dùng để bảo vệ máy chủ khỏi việc vượt quá giới hạn tài nguyên, chứ không thay thế cho khóa độc quyền trong việc bảo vệ dữ liệu dùng chung.

**3. [Basic] Có thể xin hoặc trả nhiều giấy phép cùng lúc thông qua `semaphore.acquire()` và `semaphore.release()` không? Nếu được thì cách hoạt động như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về cơ chế cấp giấy phép theo lô (bulk) của Semaphore.
- **Giải thích / Trả lời:** CÓ HỖ TRỢ XIN VÀ TRẢ THEO LÔ! Bạn có thể gọi `semaphore.acquire(3)` để xin 3 giấy phép cùng lúc và `semaphore.release(3)` để trả lại 3 giấy phép. Cần cẩn thận: nếu số giấy phép hiện tại chỉ còn 2, luồng xin 3 giấy phép sẽ bị chặn (block) hoàn toàn và ngủ chờ cho đến khi có đủ 3 vé khả dụng, bất kể số lượng vé hiện tại đã đủ cho các luồng xin 1 vé khác hay không. Điều này có thể dẫn đến hiện tượng treo luồng nếu cấp phát không hợp lý.

## 8. Exercises

- **Basic:** Khởi tạo một đối tượng `Semaphore(2)`. Sử dụng vòng lặp để tạo và chạy 5 luồng (Thread). Mỗi luồng sẽ gọi `acquire()`, in ra console "Đã vào phòng", sau đó gọi `Thread.sleep(2000)` để mô phỏng thời gian xử lý. Cuối cùng, in ra "Đã ra khỏi phòng" và gọi `release()`. Chạy thử ứng dụng để quan sát rằng tại bất kỳ thời điểm nào, chỉ có tối đa 2 luồng đang thực thi công việc và luồng thứ 3 chỉ được vào khi một trong hai luồng kia gọi hàm giải phóng.
- **Implementation:** Thiết kế một lớp `RateLimiter` tuỳ chỉnh dùng Semaphore với `10` giấy phép ban đầu. Viết một luồng chạy ngầm dùng vòng lặp, mỗi 1 giây sẽ thực hiện dọn dẹp số giấy phép còn lại bằng hàm `drainPermits()` để xoá hết vé tồn đọng, sau đó gọi `semaphore.release(10)` để phục hồi lại đúng 10 giấy phép. Điều này giúp ngăn tình trạng số lượng giấy phép bị tích lũy cộng dồn vượt quá mức giới hạn 10 (gây ra lỗi khi các tiến trình không dùng hết vé của chu kỳ trước).

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [186-CountDownLatch.md](186-CountDownLatch.md).
- **Prerequisites:** Tư duy lập trình đồng bộ và quản lý luồng cơ bản.
- **Official Documentation:** [Semaphore API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html).
