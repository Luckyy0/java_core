```yaml
Difficulty: Basic
Prerequisites:
  - 181-ReentrantLock
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Hay hỏi so sánh với CyclicBarrier)
Production Importance: High (Dùng để khởi động Server, đợi nhiều dịch vụ Microservice load xong)
Java Version:
  - 1.5
```

# 186 - Chốt chờ đếm ngược một lần (CountDownLatch) (Bản bách khoa toàn thư)

## 1. Learning Objective (Mục tiêu học tập)
Khi bạn chạy khởi động một Server Game, bạn phải nạp dữ liệu từ Database, nạp file cấu hình, khởi tạo Network. Main Thread (Luồng chính) phải **chờ** cả 3 tác vụ này tải xong 100% thì mới được phép mở cửa Server đón khách hàng. Nếu mở sớm, ứng dụng có thể gặp lỗi OOM (Out Of Memory) hoặc crash ngay lập tức. 
Tương tự cuộc đua ngựa, 5 con ngựa cùng **đứng chờ** đúng 1 tiếng súng báo hiệu của trọng tài mới được phép chạy cùng lúc!
Đó là lúc **`java.util.concurrent.CountDownLatch`** thể hiện vai trò của mình. Kết thúc bài này, bạn sẽ hiểu rõ về phương thức đếm ngược `countDown()`, kỹ năng chờ đợi `await()`, cùng với **hạn chế lớn nhất** của lớp này: chỉ sử dụng được 1 lần và không thể tái sử dụng.

## 2. The Latch Concept (Khái niệm ổ khóa đếm ngược)

CountDownLatch có nghĩa là: **Cái chốt cửa đếm ngược**.
Nó cho phép một hoặc nhiều Thread bị block (trạng thái chờ) cho tới khi một số lượng tác vụ khác ở các Thread khác chạy hoàn thành. 

**Khởi tạo:**
```java
// Tạo 1 CountDownLatch với số đếm khởi tạo ban đầu là 3.
CountDownLatch latch = new CountDownLatch(3);
```

---

## 3. The 2 Core Spells (Hai phương thức cốt lõi)

### Phương thức 1: `latch.await()` (Rơi vào trạng thái chờ)
- Bất kỳ Thread nào gọi `latch.await()` sẽ lập tức bị hệ điều hành chuyển sang trạng thái chờ (Blocked/Waiting). 
- Nó sẽ nằm chờ đợi cho tới khi biến đếm (được thiết lập lúc khởi tạo, ví dụ: 3) **giảm về đúng 0**. 
- Khi biến đếm về 0, hệ điều hành sẽ tự động đánh thức toàn bộ các Thread đang nằm chờ để tiếp tục thực thi mã lệnh.

### Phương thức 2: `latch.countDown()` (Giảm biến đếm đi 1)
- Hàm này thường dùng cho các tác vụ phụ. Sau khi hoàn thành công việc của mình, Thread đó sẽ gọi `latch.countDown()`.
- Số đếm của CountDownLatch sẽ giảm đi 1: 3 giảm còn 2, 2 giảm về 1, 1 giảm về 0. 
- Lệnh này thực thi rất nhanh và không block (không chặn) Thread gọi phương thức này.

---

## 4. The 2 Classic Patterns (Hai mô hình sử dụng điển hình)

### Pattern 1: Luồng chính chờ 3 tác vụ phụ hoàn thành (1 đợi N)
Mô hình chờ khởi động Server hoặc tải các cấu hình cần thiết:
```java
public class LatchPattern1 {
    public static void main(String[] args) throws Exception {
        CountDownLatch latch = new CountDownLatch(3); 
        // 3 tác vụ tải cấu hình chạy trên 3 luồng
        new Thread(() -> { System.out.println("Load DB xong!"); latch.countDown(); }).start();
        new Thread(() -> { System.out.println("Load Network xong!"); latch.countDown(); }).start();
        new Thread(() -> { System.out.println("Load Config xong!"); latch.countDown(); }).start();

        System.out.println("Main Thread đang chờ các luồng phụ xong...");
        latch.await(); // Main Thread chờ cho đến khi biến đếm về 0
        System.out.println("3 tác vụ đã xong, Server bắt đầu hoạt động!");
    }
}
```

### Pattern 2: 5 luồng cùng chờ 1 tín hiệu (N đợi 1)
Mô hình thường dùng để test hiệu năng hoặc đồng bộ các Thread bắt đầu cùng lúc (VD: 1000 Thread đợi tín hiệu để cùng gửi request vào Server trong 1 khoảnh khắc).
```java
public class LatchPattern2 {
    public static void main(String[] args) throws Exception {
        CountDownLatch sungLenh = new CountDownLatch(1); // 1 tín hiệu
        
        for(int i = 0; i < 5; i++) {
            new Thread(() -> {
                try {
                    System.out.println("Luồng " + Thread.currentThread().getId() + " vào vị trí chuẩn bị!");
                    sungLenh.await(); // 5 luồng cùng chờ tín hiệu để bắt đầu
                    System.out.println("Luồng " + Thread.currentThread().getId() + " BẮT ĐẦU CHẠY!");
                } catch(Exception e) {}
            }).start();
        }

        Thread.sleep(2000); // Chờ hệ thống khởi tạo
        System.out.println("Phát tín hiệu bắt đầu!");
        sungLenh.countDown(); // Biến đếm về 0 -> Đánh thức cả 5 luồng cùng lúc!
    }
}
```

---

## 5. The Disposable Artifact Trap (Hạn chế: Chỉ sử dụng được 1 lần)

> [!WARNING]
> NẾU BẠN CHẠY BIẾN ĐẾM VỀ SỐ 0, VÀ SAU ĐÓ MUỐN KHÔI PHỤC LẠI NÓ VỀ SỐ 3 ĐỂ CHẠY LẠI THÊM 1 LẦN NỮA? CÂU TRẢ LỜI LÀ: **KHÔNG THỂ LÀM ĐƯỢC!** 

**Lý do cốt lõi:**
CountDownLatch là một cấu trúc đồng bộ một chiều: **Chỉ sử dụng 1 lần (One-Time Use)!**
Khi biến đếm đã giảm về 0, bất kỳ lệnh gọi `latch.await()` nào mới tới đều sẽ đi qua ngay lập tức mà không bị chặn lại.
Và nó CŨNG KHÔNG HỀ CUNG CẤP phương thức reset để đặt lại giá trị đếm. Bạn bắt buộc phải khởi tạo một đối tượng `new CountDownLatch(3)` mới nếu muốn sử dụng lại. Đây chính là nguyên nhân dẫn đến sự ra đời của `CyclicBarrier` (sẽ được đề cập ở bài viết sau).

---

## 6. Interview Questions

**1. [Deep] Bạn khởi tạo `CountDownLatch(3)`. Nếu bạn gọi `latch.countDown()` quá số lần quy định (ví dụ gọi tới 5 lần) thì ở lần gọi thứ 4 có bị bắn ra Exception không? Điều này có khác gì so với `Semaphore.release()` không?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về hành vi của CountDownLatch khi chạm biên dưới (Lower Bound).
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG BỊ EXCEPTION! Nếu số đếm đã về 0, bạn gọi thêm `countDown()` bao nhiêu lần thì nó cũng chỉ bỏ qua (no-op - không làm gì cả). Biến đếm sẽ không bị giảm xuống số âm (-1, -2). Chương trình chạy bình thường và an toàn. Điều này khác biệt rõ với `Semaphore.release()`. Với Semaphore, nếu bạn `release()` thừa, số lượng permit sẽ tăng vô hạn (5 ➔ 6 ➔ 7), có thể gây ra lỗi logic về số lượng luồng truy cập (OOM hoặc bug).

**2. [System Design] Có nên dùng `CountDownLatch` để chờ các tác vụ hoàn thành trong một vòng lặp lặp lại nhiều lần (ví dụ: chu kỳ 100 lần, mỗi lần yêu cầu các Worker Thread chạy xong rồi mới lặp lại chu kỳ mới) không?**
- **Mục đích của câu hỏi:** Đánh giá việc nắm rõ hạn chế chỉ sử dụng được một lần của CountDownLatch.
- **Giải thích / Trả lời:** KHÔNG ĐƯỢC DÙNG CHO TÁC VỤ CẦN TÁI KHỞI ĐỘNG CHU KỲ (Cyclic)! Vì Latch không có cách reset biến đếm. Nếu cố sử dụng, Main Thread sẽ phải liên tục tạo ra các đối tượng `CountDownLatch` mới trong mỗi vòng lặp. Điều này sinh ra rất nhiều Garbage (rác bộ nhớ) gây áp lực lớn lên GC (Garbage Collector), tiềm ẩn nguy cơ OOM. Giải pháp đúng đắn là dùng `CyclicBarrier` (Rào chắn chu kỳ) vì nó tự động hỗ trợ reset lại trạng thái đếm! `CountDownLatch` chỉ phù hợp cho tác vụ khởi động 1 lần (như System Booting).

**3. [Basic] Khi sử dụng hàm chờ có giới hạn thời gian `latch.await(2, TimeUnit.SECONDS)`. Nếu hết thời gian chờ mà biến đếm vẫn chưa về 0 thì có bị văng lỗi Timeout Exception không? Luồng đang chờ sẽ xử lý như thế nào?**
- **Mục đích của câu hỏi:** Hiểu cách hoạt động của hàm timeout trong CountDownLatch.
- **Giải thích / Trả lời:** KHÔNG BỊ NÉM EXCEPTION (Ngoại trừ `InterruptedException` khi Thread bị can thiệp)! Hàm `await(time)` khi hết 2 giây mà biến đếm vẫn chưa về 0 sẽ trả về giá trị boolean là **`false`**. Luồng đang nằm chờ sẽ thức dậy và tiếp tục thực thi các dòng code bên dưới. Lập trình viên cần tự xử lý logic dựa trên giá trị boolean trả về: `if(!latch.await(2, TimeUnit.SECONDS)) { System.out.println("Hết thời gian chờ, bỏ qua tác vụ hiện tại!"); }`.

## 8. Exercises

- **Basic:** Tạo một đối tượng `CountDownLatch(3)`. Sử dụng vòng lặp for tạo 3 Thread. Mỗi Thread sẽ có một khoảng thời gian sleep ngẫu nhiên để mô phỏng tải dữ liệu, sau khi xong sẽ in ra console "Tác vụ X đã xong" và gọi hàm `countDown()`. Hàm `main` gọi `await()` và chờ để in ra "Tất cả đã hoàn thành". Thử nghiệm: Cố tình đặt giá trị khởi tạo là `CountDownLatch(4)`. Chạy thử và bạn sẽ thấy Main Thread rơi vào trạng thái treo vĩnh viễn (Deadlock) vì biến đếm không bao giờ có thể về 0.
- **Implementation:** Viết một API thực hiện load dữ liệu từ 5 dịch vụ Microservice cùng lúc. Sử dụng `CountDownLatch(5)` để theo dõi cả 5 request. Main Thread sẽ gọi `await(5, TimeUnit.SECONDS)`. NẾU quá thời gian chờ mà chưa tải xong (Latch trả về `false`), ném ra thông báo lỗi phản hồi cho Client: "Lỗi Time-out khi tải dữ liệu từ các dịch vụ!".

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [187-CyclicBarrier.md](187-CyclicBarrier.md).
- **Prerequisites:** [Tư duy lập trình đa luồng và đồng bộ hóa].
- **Official Documentation:** [CountDownLatch API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CountDownLatch.html).
