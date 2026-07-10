```yaml
Difficulty: Medium
Prerequisites:
  - 399-Project-Loom
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min (Tạo thử 1 triệu luồng)
Interview Frequency: High
Production Importance: High
Java Version:
  - Java 21+ (Final)
```

# 400 - Đội Quân Ảo Ảnh (Virtual Threads) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi hiểu bối cảnh ở Bài 399, bây giờ chúng ta sẽ đi sâu vào thực hành tính năng quan trọng nhất của Project Loom: **Virtual Threads** (JEP 444).

Virtual Thread là một thể hiện (Instance) của class `java.lang.Thread`, nhưng nó KHÔNG gắn chặt (tied) với một Thread của Hệ điều hành (OS Thread) trong suốt vòng đời của nó.
Đặc điểm lớn nhất của nó là **"Rất nhẹ và Dùng một lần" (Lightweight and Disposable)**. Khái niệm "Thread Pool" (Hồ bơi chứa Luồng) chính thức TRỞ NÊN VÔ NGHĨA đối với Virtual Threads.

Kết thúc bài học, bạn sẽ biết 3 cách tạo Virtual Thread, và sự thay đổi tư duy: "Từ Pool sang Tạo mới liên tục".

---

## 2. Platform Thread vs Virtual Thread

Trước Java 21, mọi đối tượng `Thread` bạn tạo ra đều là **Platform Thread** (Luồng Nền Tảng).
- **Platform Thread:** Mỗi Platform Thread ánh xạ 1-1 với một OS Thread. Kích thước Stack ban đầu thường là 1MB (Linux/Windows). Tạo 10.000 luồng = Mất 10GB RAM. Tạo cực kỳ chậm (Vào vùng Kernel Space).
- **Virtual Thread:** Ánh xạ M-to-N với OS Thread. Hàng ngàn Virtual Threads có thể chạy luân phiên trên CHỈ MỘT OS Thread. Trạng thái (Stack) của Virtual Thread được lưu trên **Java Heap** như một Object bình thường, chỉ chiếm vài trăm bytes. Tạo 1 triệu luồng = Mất ~1GB RAM. Tạo cực kỳ nhanh (Chỉ ở vùng User Space).

---

## 3. Cách Tạo Virtual Thread

Có 3 cách chính để khởi tạo một Virtual Thread trong Java 21:

**Cách 1: Start trực tiếp (Nhanh nhất)**
```java
Thread.startVirtualThread(() -> {
    System.out.println("Hello từ luồng ảo! " + Thread.currentThread());
});
// Output: Hello từ luồng ảo! VirtualThread[#22]/runnable@ForkJoinPool-1-worker-1
```
*Để ý Output: Bạn sẽ thấy chữ `VirtualThread` và nó đang chạy nhờ trên một Worker của `ForkJoinPool` (Bài 401 sẽ giải thích).*

**Cách 2: Dùng Thread Builder (Tùy chỉnh tên)**
```java
Thread vThread = Thread.ofVirtual()
                       .name("lucky-vthread-", 1) // Tiền tố name và auto increment ID
                       .unstarted(() -> {
                           System.out.println("Tôi chưa chạy ngay đâu.");
                       });
vThread.start(); // Khởi động thủ công
```

**Cách 3: Dùng ExecutorService (Tích hợp code cũ)**
Loom cung cấp một loại ExecutorService MỚI, nó **KHÔNG DÙNG POOL**. Mỗi task submit vào nó sẽ tạo ra một Virtual Thread MỚI TINH, chạy xong là vứt.
```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        executor.submit(() -> {
            Thread.sleep(1000); // 1 triệu luồng cùng ngủ 1 giây!
            return "Task Done";
        });
    }
} // Tự động chờ tất cả hoàn thành nhờ AutoCloseable
System.out.println("Đã chạy xong 1 triệu luồng ảo!");
```
*Lưu ý: Thử chạy đoạn code trên với `Executors.newFixedThreadPool(1000)` (Platform Thread), máy bạn sẽ bị treo hoặc văng `OutOfMemoryError: unable to create new native thread` ngay lập tức. Nhưng với Virtual Thread, nó chạy vèo qua trong ~1 giây.*

---

## 4. Thay Đổi Tư Duy: "Đừng Pool Virtual Threads"

Đây là nguyên tắc thiết kế QUAN TRỌNG NHẤT khi dùng Virtual Threads: **Tuyệt đối KHÔNG ĐƯỢC gom Virtual Threads vào một Thread Pool.**

Mục đích của Thread Pool là gì? Là vì chi phí tạo Platform Thread quá đắt, nên ta phải tái sử dụng chúng. 
Giống như máy bay (Platform Thread) cực kỳ đắt, bạn không thể mỗi hành khách mua 1 cái máy bay rồi bay xong vứt đi. Bạn phải bắt khách chờ (Queue) để dùng chung máy bay (Pool).

Còn Virtual Thread giống như "Ly nhựa dùng một lần". Nó rẻ đến mức việc bạn rửa ly (Tái sử dụng) còn tốn chi phí hơn là quăng đi lấy ly mới.
Do đó:
- Một HTTP Request tới Spring Boot -> Cấp 1 Virtual Thread mới. Xong -> Quăng.
- Request đó gọi 5 API phụ tải -> Cấp 5 Virtual Thread mới. Xong -> Quăng.

Luôn luôn dùng `Executors.newVirtualThreadPerTaskExecutor()` thay vì `newFixedThreadPool()`.

---

## 5. Interview Questions

**1. [Thực Chiến] Nếu Virtual Thread rẻ như vậy, tôi có thể tạo vô hạn Virtual Thread để chịu tải vô hạn HTTP Request không? Nút thắt cổ chai hệ thống bây giờ chuyển sang đâu?**
- **Giải thích**: 
KHÔNG THỂ chịu tải vô hạn. Dù Virtual Thread rẻ về CPU và RAM, nhưng khi chúng gọi Database hoặc gọi API bên thứ 3, chúng vẫn phải sử dụng **Tài nguyên hữu hạn bên ngoài**:
- Connection Pool của Database (Ví dụ HikariCP chỉ có max 50 connections).
- Băng thông mạng (Network Bandwidth).
- File Descriptors (Số lượng socket mở tối đa của OS).

Lúc này, nút thắt cổ chai CHUYỂN TỪ "Số lượng Thread" sang "Số lượng Connection/Resource". 
Ví dụ: 100.000 Virtual Threads cùng gọi DB. Chỉ có 50 thằng lấy được Connection và chạy. 99.950 thằng còn lại sẽ bị BLOCK ở cửa của HikariCP (Chờ Connection). Mặc dù chúng bị block không tốn nhiều CPU, nhưng request HTTP vẫn bị Delay và Timeout trả về cho User.
Vì vậy, Virtual Thread giúp hệ thống không sập vì hết RAM, nhưng không thể thay Database chịu tải.

---

## 6. References & Cross References
- **See Also**: [401-Carrier-Threads.md](401-Carrier-Threads.md), [120-ThreadPoolExecutor.md](120-ThreadPoolExecutor.md).
- **Concept**: Virtual Thread, Platform Thread, Thread Builder, Thread-per-task, Unpooled.
