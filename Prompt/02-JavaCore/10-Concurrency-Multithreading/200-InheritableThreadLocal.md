```yaml
Difficulty: Medium
Prerequisites:
  - 199-ThreadLocal
  - ThreadPool (Mô hình tái sử dụng luồng)
Estimated Reading Time: 30 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Hay bị hỏi về bug liên quan đến ThreadPool Tracing Data)
Production Importance: High (Dùng để truyền TraceID, RequestID trong Microservices qua các thread asynchronous)
Java Version:
  - 1.2
```

# 200 - InheritableThreadLocal

## 1. Learning Objective (Mục tiêu học tập)
Ở bài 199, `ThreadLocal` đã chứng minh sức mạnh của không gian lưu trữ cục bộ cho từng luồng. Tuy nhiên, nó có một hạn chế lớn: Nếu luồng A tạo ra luồng B (bằng cách `new Thread().start()`), thì vùng lưu trữ `ThreadLocal` của luồng B hoàn toàn trống rỗng! Luồng B không được thừa kế dữ liệu từ luồng cha đã tạo ra nó. Điều này làm cho việc truyền dữ liệu như `TraceID`, `UserContext` từ luồng chính sang các luồng phụ (worker threads) trở nên khó khăn.
Giải pháp của Java chính là **`InheritableThreadLocal`**. Kết thúc bài này, bạn sẽ hiểu cơ chế truyền dữ liệu khi khởi tạo luồng, và thấu hiểu vấn đề mất mát hoặc sai lệch dữ liệu khi sử dụng `InheritableThreadLocal` chung với `ThreadPool` (dẫn đến việc Alibaba phải tạo ra thư viện `TransmittableThreadLocal` để giải quyết).

## 2. The Broken Lineage (Sự đứt gãy kế thừa của ThreadLocal)

Hãy xem xét đoạn mã lỗi sau:
```java
ThreadLocal<String> threadLocal = new ThreadLocal<>();

// Luồng chính (Main thread)
threadLocal.set("Dữ liệu của luồng cha");

Thread childThread = new Thread(() -> {
    // Luồng con cố gắng lấy dữ liệu từ luồng cha:
    System.out.println(threadLocal.get()); // IN RA "null" !!! Không được kế thừa dữ liệu
});
childThread.start();
```
👉 `ThreadLocal` chỉ giữ dữ liệu cục bộ trong phạm vi của luồng đang chạy. Mọi luồng khác (kể cả luồng con do luồng chính tạo ra) đều không có quyền truy cập hoặc kế thừa dữ liệu này.

---

## 3. The Bloodline Fix (Truyền dữ liệu qua InheritableThreadLocal)

Chỉ cần đổi từ `ThreadLocal` sang `InheritableThreadLocal`:
```java
InheritableThreadLocal<String> itl = new InheritableThreadLocal<>();

itl.set("Dữ liệu truyền từ luồng cha sang luồng con");

Thread childThread = new Thread(() -> {
    System.out.println(itl.get()); // IN RA "Dữ liệu truyền từ luồng cha sang luồng con" 
});
childThread.start();
```

**Bí mật nằm ở bên trong class `java.lang.Thread` của JVM:**
Ngoài vùng nhớ `threadLocals` (của bài 199), class `Thread` còn có thêm một vùng nhớ thứ 2:
```java
public class Thread implements Runnable {
    ThreadLocal.ThreadLocalMap threadLocals = null; // Vùng lưu trữ cục bộ của luồng hiện tại

    // Vùng lưu trữ dữ liệu kế thừa (truyền cho luồng con)
    ThreadLocal.ThreadLocalMap inheritableThreadLocals = null; 
}
```
**Khi bạn khởi tạo một luồng mới bằng `new Thread()`:**
Constructor của lớp `Thread` sẽ kiểm tra: "Luồng cha (tức là luồng đang chạy hàm khởi tạo này) có mang dữ liệu `inheritableThreadLocals` hay không?". Nếu có, nó sẽ copy y chang (Shallow copy) toàn bộ dữ liệu từ `inheritableThreadLocals` của luồng cha sang vùng nhớ `inheritableThreadLocals` của luồng con!

---

## 4. The ThreadPool Catastrophe (Vấn đề sai lệch dữ liệu với ThreadPool)

> [!CAUTION]
> Thiết kế kế thừa dữ liệu này của Java gặp phải một lỗi nghiêm trọng khi chạy chung với **ThreadPool**.

**Vấn đề thất thoát TraceID trên hệ thống:**
Bạn muốn truyền `TraceID` từ một request của luồng chính sang một luồng chạy bất đồng bộ (async) dưới background. Bạn dùng `InheritableThreadLocal` và đẩy job đó vào ThreadPool.
Tuy nhiên, dữ liệu `TraceID` ở worker thread nhận được đôi khi lại là `TraceID` của một request khác đã chạy xong từ trước. Tại sao lại xảy ra vấn đề này?

1. Hàm khởi tạo thread (nơi diễn ra quá trình copy dữ liệu từ luồng cha) **CHỈ ĐƯỢC CHẠY 1 LẦN DUY NHẤT KHI WORKER THREAD ĐƯỢC TẠO RA TRONG POOL!**
2. Khi worker thread xử lý xong request đầu tiên, nó sẽ quay trở về nằm chờ trong pool. Dữ liệu kế thừa (chứa `TraceID` của request 1) VẪN CÒN NẰM Y NGUYÊN TRONG WORKER THREAD ĐÓ!
3. Khi request thứ 2 tới, luồng chính của request 2 gán dữ liệu `itl.set("Trace-2")`. Sau đó nó đẩy job vào pool.
4. Worker thread cũ (đang chờ từ lúc xử lý xong request 1) được gọi dậy để chạy job của request 2. LÚC NÀY NÓ KHÔNG ĐƯỢC KHỞI TẠO LẠI NÊN SẼ KHÔNG CÓ BƯỚC COPY DỮ LIỆU TỪ REQUEST 2!
5. Do đó, worker thread vẫn tiếp tục sử dụng dữ liệu cũ ("Trace-1") đang nằm sẵn trong `InheritableThreadLocal` của nó! Điều này làm cho dữ liệu trace log trên server bị sai lệch hoàn toàn.

---

## 5. The Alibaba TTL Savior (Giải pháp TransmittableThreadLocal từ Alibaba)

Để giải quyết triệt để vấn đề này, đội ngũ Middleware của Alibaba đã tạo ra một thư viện mã nguồn mở có tên là: **`TransmittableThreadLocal` (TTL)**. Thư viện này được sử dụng rất phổ biến trong các công ty công nghệ lớn khi xây dựng hệ thống Microservices.

**Cơ chế hoạt động của Alibaba TTL:**
Thay vì dựa vào constructor của `Thread` (đã bị ThreadPool vô hiệu hóa vì tái sử dụng luồng), TTL can thiệp vào lúc giao nhiệm vụ (tức là lúc gọi hàm `pool.submit(Runnable)`).
Nó viết một lớp Wrapper (bao bọc) cho tác vụ `Runnable`.
Ngay tại thời điểm luồng chính gọi `submit`, lớp Wrapper sẽ chụp lại (snapshot) toàn bộ dữ liệu `ThreadLocal` của luồng chính. Sau đó, nó lưu trữ dữ liệu này vào bên trong lớp Wrapper.
Khi tác vụ được chuyển tới worker thread (lúc worker thread gọi hàm `run()`), lớp Wrapper sẽ lấy bản snapshot đã chụp và ghi đè lên bộ nhớ `ThreadLocal` của worker thread. Nhờ đó, worker thread sẽ luôn có dữ liệu mới nhất từ request hiện tại. Khi tác vụ chạy xong, nó sẽ dọn dẹp bộ nhớ dữ liệu để tránh lỗi tràn bộ nhớ (Out Of Memory - OOM). Đây là một thiết kế rất tinh tế và tối ưu cho hệ thống phân tán!

---

## 6. Interview Questions

**1. [Deep] Tại sao việc copy dữ liệu từ luồng cha sang luồng con của `InheritableThreadLocal` lại được thiết kế là Shallow copy (chỉ copy tham chiếu) mà không phải là Deep copy (tạo một đối tượng mới hoàn toàn)? Nếu luồng cha sửa đối tượng nằm trong ThreadLocal thì luồng con có bị ảnh hưởng không?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về cơ chế chia sẻ dữ liệu giữa luồng cha và luồng con.
- **Giải thích / Trả lời:** Việc copy dữ liệu là Shallow copy vì Deep copy tốn kém hiệu năng và không thể áp dụng cho mọi đối tượng (nhiều đối tượng không hỗ trợ clone). Vì là Shallow copy, nếu luồng cha gọi `itl.set(new Data())`, luồng con lấy dữ liệu đó ra và thay đổi thuộc tính bên trong (ví dụ: `data.value = 10`), THÌ LUỒNG CHA CŨNG SẼ THẤY SỰ THAY ĐỔI NÀY! Đây có thể là lỗi lớn nếu dùng sai. Để thay đổi cơ chế này, class `InheritableThreadLocal` cung cấp một phương thức `protected Object childValue(Object parentValue)`. Bạn có thể override hàm này để tự viết logic Deep copy cho dữ liệu của mình.

**2. [System Design] Có nên dùng `InheritableThreadLocal` để truyền dữ liệu từ luồng request chính vào các luồng sinh ra do các framework như `CompletableFuture` hay `Stream API` (như `parallel()`) không? Hậu quả là gì?**
- **Mục đích của câu hỏi:** Đánh giá rủi ro khi sử dụng `InheritableThreadLocal` kết hợp với các framework có sẵn.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG! Bởi vì `CompletableFuture` và `Stream API` đều sử dụng chung một ThreadPool mặc định của JVM có tên là `ForkJoinPool.commonPool()`. Đã dùng ThreadPool thì chắc chắn sẽ gặp lỗi sai lệch dữ liệu (worker thread sử dụng lại dữ liệu cũ của tác vụ trước). Nếu muốn truyền dữ liệu trong các framework này, bạn bắt buộc phải dùng `TransmittableThreadLocal` của Alibaba, hoặc tự bọc (wrap) logic truyền nhận dữ liệu vào trong các hàm `BiConsumer`, `Function` (như `thenApply`) một cách thủ công.

## 7. Exercises

- **Basic:** Tạo class `InheritanceTest`. Tạo 1 biến `ThreadLocal` và 1 biến `InheritableThreadLocal`. Luồng chính (main thread) gán giá trị khác nhau cho 2 biến này. Tạo 1 luồng con. Ở trong luồng con, in cả 2 biến này ra. Chạy thử để thấy rõ sự khác biệt: `ThreadLocal` trả về `null`, trong khi `InheritableThreadLocal` trả về giá trị đã được gán bởi luồng cha.
- **Implementation:** Xây dựng class `ThreadPoolLeakSimulator`. Tạo 1 ThreadPool với 1 worker (`Executors.newFixedThreadPool(1)`). Tạo 1 biến `InheritableThreadLocal`. Luồng chính gán dữ liệu là `"Request 1"` và đẩy Task 1 vào pool để in dữ liệu ra. Chờ 1 giây. Luồng chính đổi dữ liệu thành `"Request 2"` và đẩy Task 2 vào pool. Quan sát kết quả in ra của Task 2: Dữ liệu vẫn là `"Request 1"` (thuộc về task cũ) thay vì `"Request 2"`. Đây là minh họa rõ ràng nhất cho lỗi sai lệch dữ liệu khi dùng `InheritableThreadLocal` với ThreadPool.

## 8. References & Cross References
- **See Also:** [199-ThreadLocal.md](199-ThreadLocal.md).
- **Prerequisites:** [ThreadPoolExecutor].
- **Official Documentation:** [TransmittableThreadLocal (Alibaba Open Source)](https://github.com/alibaba/transmittable-thread-local).
