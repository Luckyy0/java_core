```yaml
Difficulty: Medium
Prerequisites:
  - 104-Thread-Lifecycle
  - 120-ThreadPoolExecutor
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min
Interview Frequency: High (Xu hướng công nghệ mới nhất của Java)
Production Importance: Extreme (Thay đổi hoàn toàn cách viết ứng dụng Web hiệu năng cao)
Java Version:
  - Java 21+ (Final release)
```

# 399 - Kỷ Nguyên Đồng Thời Mới (Project Loom Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mô hình "Thread-per-request" (Mỗi Request một Thread) là cách viết code dễ hiểu nhất trong Java. Nhưng nó có một nhược điểm chí mạng: **Thread của Hệ điều hành (OS Thread) là một tài nguyên cực kỳ đắt đỏ.**
Một server 16GB RAM chỉ có thể tạo được khoảng 4.000 - 5.000 OS Threads trước khi cạn kiệt bộ nhớ và CPU chết ngộp vì Context Switch.

Để vượt qua giới hạn này, giới lập trình Java đã phải đẻ ra **Reactive Programming** (WebFlux, RxJava). Reactive giúp xử lý hàng triệu request với chỉ vài Thread, nhưng cái giá phải trả là **Code cực kỳ khó đọc, khó debug, và phá vỡ cấu trúc Stack Trace truyền thống.**

**Project Loom** ra đời với một sứ mệnh vĩ đại: **Mang lại hiệu năng của Reactive Programming nhưng giữ nguyên sự đơn giản của Synchronous Programming (Thread-per-request).**

Kết thúc bài học, bạn sẽ hiểu bối cảnh lịch sử dẫn đến sự ra đời của Loom, 3 trụ cột chính của nó, và tại sao nó lại được coi là bản cập nhật thay đổi luật chơi (Game Changer) lớn nhất kể từ Java 8.

---

## 2. Vấn Đề "Luồng Nút Cổ Chai" (The Thread Bottleneck)

**Mô hình Thread-per-request truyền thống (Spring MVC / Tomcat):**
1. User gửi HTTP Request.
2. Tomcat lấy 1 Thread từ ThreadPool (Mặc định max 200 Threads) giao cho Request đó.
3. Thread gọi Database (Mất 100ms). Trong 100ms này, Thread BỊ BLOCK (Ngủ), không làm được việc gì khác, nhưng VẪN CHIẾM 1MB RAM.
4. Database trả kết quả, Thread thức dậy, xử lý tiếp rồi trả HTTP Response.

**Hậu quả:** 
Nếu có 1000 User gọi đồng thời vào API Database chậm, 1000 Thread sẽ bị Block chờ đợi. RAM tốn 1GB chỉ để... ngủ! Nếu cấu hình Tomcat max 200 Threads, 800 User còn lại sẽ bị timeout `503 Service Unavailable`.
Nút thắt cổ chai không nằm ở CPU, cũng không nằm ở Network. Nó nằm ở **Số lượng Thread có thể tạo ra bị giới hạn**. Đây gọi là **Little's Law** áp dụng trong Software Engineering.

---

## 3. Lời Giải Sai Lầm: Asynchronous & Reactive

Để giải quyết Thread Bottleneck, các Framework Reactive (Spring WebFlux, Node.js) ra đời. 
Cơ chế của Reactive: Khi gọi Database, Thread KHÔNG NGỦ. Nó đăng ký một Callback rồi lập tức quay về ThreadPool để phục vụ Request khác. Khi DB trả kết quả, một Thread bất kỳ khác sẽ thức dậy chạy tiếp Callback đó.

**Ưu điểm:** Khả năng mở rộng (Scalability) tuyệt vời. 10 Thread có thể gánh 100.000 Request.
**Nhược điểm cực lớn:**
- **"Callback Hell" / Monad Hell:** Code tràn ngập `Mono`, `Flux`, `map()`, `flatMap()`. Rất khó đọc.
- **Mất Stack Trace:** Exception văng ra không biết bắt nguồn từ đâu, vì code thực thi bị cắt vụn qua nhiều Thread khác nhau.
- **Truyền Context khó khăn:** Các biến lưu trong `ThreadLocal` (Ví dụ: User Authentication, Transaction ID) bị thất lạc vì Request nhảy từ Thread này sang Thread khác.

Oracle nhận ra rằng: Ép lập trình viên viết code Reactive là đi ngược lại bản ngã tự nhiên của con người (Suy nghĩ tuần tự).

---

## 4. Lời Giải Hoàn Hảo: Project Loom

Project Loom giải quyết tận gốc vấn đề bằng cách: **Làm cho Thread trở nên rẻ mạt.**

Nếu 1 OS Thread tốn 1MB RAM và mất 1ms để tạo, thì Loom tạo ra một loại Thread mới: **Virtual Thread** (Luồng Ảo).
- 1 Virtual Thread chỉ tốn **vài trăm Bytes** RAM.
- Tạo 1 triệu Virtual Threads mất chưa tới 1 giây.
- Khi Virtual Thread gọi Database (I/O Block), JVM sẽ tự động "treo" nó lên bộ nhớ (Suspend), giải phóng OS Thread bên dưới đi làm việc khác. Khi DB có kết quả, JVM "phục hồi" (Resume) Virtual Thread đó chạy tiếp.

**Kết quả ma thuật:**
Bạn VẪN VIẾT CODE TUẦN TỰ (Thread-per-request).
Bạn VẪN DÙNG `try-catch` bình thường.
Stack Trace VẪN RÕ RÀNG.
Nhưng hệ thống của bạn có thể chịu tải NGANG NGỬA Reactive WebFlux.

---

## 5. 3 Trụ Cột Của Project Loom

Project Loom không chỉ có Virtual Threads. Nó là một bộ khung bao gồm 3 tính năng lớn (Đã chính thức ra mắt toàn bộ ở Java 21):

1. **Virtual Threads (JEP 444):** Luồng ảo siêu nhẹ được quản lý bởi JVM thay vì HĐH (Bài 400 & 401).
2. **Structured Concurrency (JEP 453):** Lập trình đồng thời có cấu trúc. Quản lý vòng đời của nhiều luồng con gộp lại thành 1 đơn vị công việc, tự động dọn dẹp khi có lỗi (Bài 402).
3. **Scoped Values (JEP 446):** Giải pháp thay thế hiện đại, an toàn và cực nhanh cho `ThreadLocal` (Bài 403).

---

## 6. Interview Questions

**1. [Kiến Trúc] So sánh sự khác nhau về thiết kế giữa Project Loom của Java và Coroutines của Kotlin. Cái nào ưu việt hơn?**
- **Giải thích**: 
Cả hai đều giải quyết bài toán Concurrency siêu nhẹ. Tuy nhiên cách tiếp cận khác hẳn nhau:
- **Kotlin Coroutines (User-space Library):** Giải quyết ở tầng Compiler. Lập trình viên phải KHAI BÁO TƯỜNG MINH hàm nào có thể bị block bằng từ khóa `suspend`. Compiler sẽ "băm" code của hàm `suspend` thành State Machine (Cỗ máy trạng thái) lúc biên dịch.
    - *Nhược điểm:* Gây ra hiện tượng "Hàm nhiễm màu" (Colored Functions). Hàm thường không thể gọi trực tiếp hàm `suspend`.
- **Project Loom (JVM Runtime):** Giải quyết ở tầng JVM. Lập trình viên KHÔNG CẦN thay đổi bất kỳ từ khóa nào. Bạn gọi `Thread.sleep()` hoặc `Socket.read()`, bản thân JVM nhận diện đó là Virtual Thread và tự động thực hiện Suspend/Resume ở cấp độ máy ảo.
    - *Ưu điểm tuyệt đối:* Tương thích ngược 100%. Mọi thư viện Java cũ (JDBC, HTTP Client) tự động hưởng lợi mà không cần viết lại mã nguồn. Không có khái niệm hàm nhiễm màu.

---

## 7. References & Cross References
- **See Also**: [400-Virtual-Threads.md](400-Virtual-Threads.md), [104-Thread-Lifecycle.md](104-Thread-Lifecycle.md).
- **Concept**: Thread-per-request, Project Loom, Virtual Threads, Reactive Programming, Little's Law.
