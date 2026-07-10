```yaml
Difficulty: Medium
Prerequisites:
  - Toàn bộ Phase 19 (399-403)
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: High (Câu hỏi tình huống Migration sang Java 21)
Production Importance: Extreme (Kinh nghiệm xương máu)
Java Version:
  - Java 21+
```

# 404 - Cẩm Nang Chuyển Đổi (Project Loom Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Project Loom là một món quà tuyệt vời, nhưng nếu sử dụng sai cách, nó có thể biến thành một thảm họa tồi tệ hơn cả mô hình cũ. Rất nhiều công ty vội vã nâng cấp lên Java 21, bật cờ Virtual Thread trong Spring Boot, và sau đó ngỡ ngàng khi ứng dụng SẬP (OOM hoặc Deadlock) chỉ sau vài giờ chạy.

Bài học này tổng hợp những kinh nghiệm xương máu (Best Practices) để giúp bạn "Hạ cánh an toàn" vào thế giới Project Loom.

Kết thúc bài học, bạn sẽ nắm được 5 quy tắc vàng khi viết mã với Virtual Threads.

---

## 2. 5 Quy Tắc Vàng (The 5 Golden Rules)

### Quy tắc 1: Đừng Bao Giờ "Pool" Virtual Threads
- **Mô hình cũ:** `Executors.newFixedThreadPool(100)` (Máy bay dùng chung).
- **Mô hình mới:** `Executors.newVirtualThreadPerTaskExecutor()` (Ly nhựa dùng 1 lần).
- **Lý do:** Khởi tạo Virtual Thread cực kỳ rẻ (vài trăm nanoseconds). Việc quản lý một "Hồ bơi" (Pool) để chứa chúng còn tốn kém CPU hơn là vứt đi tạo mới. Hãy từ bỏ hoàn toàn tư duy tái sử dụng Thread.

### Quy tắc 2: Săn Lùng Và Tiêu Diệt `synchronized`
- **Vấn đề:** Khối lệnh `synchronized` và hàm native (JNI) gây ra hiện tượng **Pinning** (Ghim luồng). Nếu bạn ghim Carrier Thread quá lâu, toàn bộ Virtual Threads khác sẽ chết đói.
- **Hành động:** 
  1. Thêm cờ `-Djdk.tracePinnedThreads=full` khi chạy ứng dụng trên môi trường Test/Staging.
  2. Bắt các log có chữ `Pinned`.
  3. Mở source code, thay thế `synchronized` bằng `ReentrantLock`.
  4. Thay thế `Object.wait()` bằng `Condition.await()`.
- *Lưu ý: Nếu khối `synchronized` chỉ làm toán (CPU) trong < 1ms và không chứa lệnh gọi I/O nào, bạn có thể Tạm Bỏ Qua vì nó không gây Pinning quá lâu.*

### Quy tắc 3: Giới Hạn I/O Bằng Semaphore, Không Phải Thread Pool
- **Mô hình cũ:** Nếu Database của bạn chỉ chịu được 50 Connections, bạn tạo một Thread Pool có 50 Threads để giới hạn số người chọc vào DB.
- **Mô hình mới:** Bạn không có Thread Pool nữa (Quy tắc 1). Hàng triệu Virtual Threads có thể lao vào chọc DB cùng lúc.
- **Hành động:** Sử dụng **`java.util.concurrent.Semaphore`** để làm cái "Hàng rào bảo vệ".
```java
// Chỉ cho phép 50 luồng đi qua cùng lúc
private final Semaphore dbSemaphore = new Semaphore(50);

public void callDatabase() throws InterruptedException {
    dbSemaphore.acquire(); // Đứng xếp hàng chờ cấp thẻ
    try {
        // Thực hiện câu lệnh SQL
    } finally {
        dbSemaphore.release(); // Trả thẻ
    }
}
```
*Lưu ý: Khi Virtual Thread bị chặn bởi Semaphore, nó sẽ Unmount rất thanh lịch, không tiêu tốn CPU.*

### Quy tắc 4: Cảnh Giác Với `ThreadLocal` Phình To
- **Vấn đề:** Bạn có 1.000.000 Virtual Threads, nếu mỗi luồng nhét 1MB dữ liệu vào `ThreadLocal`, bạn sẽ lập tức bị Tràn bộ nhớ (OOM) mất 1000GB RAM.
- **Hành động:** 
  - Tránh sử dụng `ThreadLocal` lưu Object lớn.
  - Tích cực sử dụng `ThreadLocal.remove()`.
  - Nếu đang ở Java 21+ Preview, hãy cân nhắc thiết kế lại sang **`ScopedValue`** (Bài 403).

### Quy tắc 5: Tránh Tác Vụ CPU-Bound Nặng
- **Vấn đề:** Virtual Thread hoạt động theo cơ chế Nhường nhịn (Cooperative). Nó chỉ Unmount (Nhường Carrier Thread) khi gặp I/O (Blocking). Nếu một Virtual Thread làm toán liên tục (Nén file zip, Xử lý ảnh 4K), nó sẽ **CHẾT DÍ** trên Carrier Thread, chặn đứng các Virtual Thread khác.
- **Hành động:** Nếu bạn CÓ một tác vụ tính toán CPU nặng, hãy GIAO NÓ CHO MỘT POOL RIÊNG CỦA PLATFORM THREADS. Đừng chạy nó trên Virtual Thread. Virtual Thread CHỈ DÀNH CHO I/O-Bound (Gọi mạng, gọi DB, đọc file).

---

## 3. Spring Boot Đã Hỗ Trợ Virtual Threads Chưa?

**Spring Boot 3.2+** đã chính thức hỗ trợ Virtual Threads (Cần chạy trên Java 21).
Chỉ cần thêm duy nhất DÒNG CẤU HÌNH NÀY vào `application.properties`:
```properties
spring.threads.virtual.enabled=true
```

Khi bật dòng này lên:
- Tomcat không còn giới hạn 200 Threads nữa. Nó sẽ tạo 1 Virtual Thread mới cho MỖI request HTTP tới.
- Mọi hàm `@Async` sẽ chạy trên một Virtual Thread mới.
- RestTemplate, WebClient tự động hưởng lợi.

**Vậy Spring WebFlux (Reactive) Có Còn Cần Thiết Không?**
Với 95% dự án Enterprise thông thường, sự kết hợp giữa Spring MVC (Tuần tự) + Virtual Threads sẽ đem lại hiệu năng NGANG NGỬA WebFlux nhưng code dễ đọc hơn hàng ngàn lần. WebFlux có lẽ sẽ dần nhường sân khấu lại cho mô hình đồng thời có cấu trúc.

---

## 4. Interview Questions

**1. [Kiến Trúc] Tôi nghe nói Loom làm cho việc Async I/O (NIO) không còn cần thiết nữa. Điều này có đúng không? Bên dưới JVM, Virtual Threads thực chất đang gọi I/O đồng bộ hay bất đồng bộ?**
- **Giải thích**: 
Điều này **ĐÚNG** về mặt Lập trình viên (API level). Lập trình viên không cần viết code callback NIO (Selector, Channel, ByteBuffer) phức tạp nữa. Cứ dùng `InputStream.read()` (Đồng bộ) như thường.
Nhưng bên dưới lớp vỏ (OS level), JVM đã được viết lại toàn bộ. Khi bạn gọi `InputStream.read()`, JVM sẽ âm thầm:
1. Chuyển nó thành lời gọi mạng **Non-Blocking (Bất đồng bộ)** của HĐH (epoll trên Linux, kqueue trên macOS).
2. Unmount Virtual Thread.
3. Đăng ký một sự kiện với HĐH. Khi có dữ liệu về, HĐH báo cho JVM (qua Poller thread). JVM thức tỉnh Virtual Thread lên chạy tiếp.
Tóm lại: Code của bạn trông như Đồng Bộ (Sync), nhưng cỗ máy JVM bên dưới đang chạy Bất Đồng Bộ (Async) siêu tối ưu.

---

## 5. References & Cross References
- **See Also**: Toàn bộ Phase 19.
- **Concept**: Best Practices, Semaphore vs Pool, Pinned Threads refactoring, Spring Boot Virtual Threads.
