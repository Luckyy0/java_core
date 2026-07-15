```yaml
Difficulty: Advanced
Prerequisites:
  - 173-ExecutorService
  - 81-BlockingQueue (Kiến thức Hàng Đợi)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extremely High (Chiếm 80% câu hỏi phỏng vấn Concurrency System Design)
Production Importance: Critical (Thành phần cốt lõi của Tomcat, Spring Boot, gRPC)
Java Version:
  - 1.5
```

# 175 - ThreadPoolExecutor (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Các interface như `Executor` hay `ExecutorService` chỉ là các API định nghĩa các thao tác. **`ThreadPoolExecutor`** mới thực sự là lớp cốt lõi thực thi và quản lý thread pool trong Java, cung cấp khả năng xử lý đồng thời cho hàng triệu ứng dụng Web như Spring Boot và Tomcat.
Kết thúc bài này, bạn sẽ nắm vững 7 tham số cốt lõi trong hàm khởi tạo của `ThreadPoolExecutor`. Bạn sẽ hiểu rõ luồng xử lý và thứ tự tạo thread mới (tại sao task được đưa vào hàng đợi trước khi tạo thêm thread mới). Bạn cũng sẽ nhận thức được các nguy cơ gây lỗi cạn kiệt bộ nhớ (OOM) nếu cấu hình sai, và nắm vững công thức toán học để tối ưu hóa số lượng thread (Tuning) cho các bài toán CPU-bound và IO-bound.

## 2. Constructor & The 7 Pillars (7 Tham Số Cốt Lõi Của ThreadPoolExecutor)

Hàm khởi tạo đầy đủ của `ThreadPoolExecutor` bao gồm 7 tham số quan trọng:

```java
public ThreadPoolExecutor(
    int corePoolSize,
    int maximumPoolSize,
    long keepAliveTime,
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,
    ThreadFactory threadFactory,
    RejectedExecutionHandler handler
)
```

Việc hiểu rõ từng tham số là bắt buộc để thiết kế hệ thống xử lý đồng thời ổn định:

1. **`corePoolSize` (Số lượng thread cốt lõi):** Số lượng thread luôn được duy trì trong pool, ngay cả khi không có task nào để xử lý (ngoại trừ trường hợp cờ `allowCoreThreadTimeOut` được bật).
2. **`workQueue` (Hàng đợi công việc):** Một đối tượng `BlockingQueue` dùng để lưu trữ các task đang chờ được thực thi. Khi số lượng task vượt quá `corePoolSize`, các task mới sẽ được đưa vào hàng đợi này để chờ.
3. **`maximumPoolSize` (Số lượng thread tối đa):** Khi hàng đợi `workQueue` đã đầy và có thêm task mới, thread pool sẽ tạo thêm các thread tạm thời để xử lý. Tổng số lượng thread (bao gồm cả cốt lõi và tạm thời) không bao giờ vượt quá mức trần `maximumPoolSize` này.
4. **`keepAliveTime` & `unit` (Thời gian duy trì thread trống):** Khi tổng số thread lớn hơn `corePoolSize`, các thread tạm thời đang rảnh rỗi chờ công việc nếu vượt quá khoảng thời gian `keepAliveTime` sẽ bị hệ thống thu hồi để giải phóng tài nguyên.
5. **`threadFactory` (Nhà máy tạo thread):** Interface hỗ trợ tạo ra các thread mới theo một chuẩn mực cụ thể, ví dụ như đặt tên cho thread ("Web-Thread-01", "DB-Thread-02") giúp dễ dàng theo dõi và debug khi hệ thống gặp sự cố.
6. **`handler` (Cơ chế xử lý từ chối):** Khi số lượng thread đã đạt mức tối đa (`maximumPoolSize`) VÀ hàng đợi `workQueue` cũng đã đầy, thread pool không thể nhận thêm task. Lúc này, hệ thống sẽ kích hoạt một chính sách từ chối (RejectedExecutionHandler) để xử lý task mới.

---

## 3. The Grand Execution Flow (Luồng Thực Thi Và Quản Lý Thread Của ThreadPoolExecutor)

Đây là cơ chế hoạt động quan trọng nhất cần nắm vững khi sử dụng thread pool.
Giả sử bạn cấu hình: `corePoolSize = 10`, `maxPoolSize = 20`, `Queue Capacity = 100`. Nếu có 1000 task được gửi đến, thứ tự thực thi diễn ra như sau:

- **Bước 1 (Sử dụng thread cốt lõi):** Nếu số thread hiện tại đang chạy nhỏ hơn 10 (`corePoolSize`), thread pool sẽ tạo lập tức một thread mới để xử lý task, bất kể có thread nào đang rảnh hay không.
- **Bước 2 (Đưa vào hàng đợi):** Khi số lượng thread đã đạt 10, nếu có thêm task mới, hệ thống KHÔNG tạo ngay thread thứ 11. Thay vào đó, task sẽ được đưa vào hàng đợi `workQueue`. Tất cả các task mới sẽ tiếp tục được thêm vào hàng đợi cho đến khi nó đạt mức sức chứa tối đa (100).
- **Bước 3 (Tạo thread tạm thời):** CHỈ KHI hàng đợi đã đầy (chứa đủ 100 task) và vẫn có task mới được gửi đến, hệ thống mới tiến hành tạo các thread mới (từ thread thứ 11 đến tối đa là 20, theo `maximumPoolSize`) để xử lý các task mới này.
- **Bước 4 (Từ chối task):** Nếu số lượng thread đã đạt mốc 20 và hàng đợi 100 đã đầy, bắt đầu từ task thứ 121 trở đi, thread pool sẽ từ chối nhận thông qua chính sách `RejectedExecutionHandler`.

👉 **Bẫy Nghẽn Gây Tràn Bộ Nhớ (OOM):** Nhiều hệ thống sử dụng hàng đợi `LinkedBlockingQueue` không có giới hạn sức chứa (capacity mặc định là `Integer.MAX_VALUE`). Khi tải tăng cao, task liên tục được nhồi vào hàng đợi vô tận này. Do hàng đợi không bao giờ đầy, thread pool sẽ KHÔNG BAO GIỜ kích hoạt việc tạo thêm thread mới (tham số `maxPoolSize` trở nên vô nghĩa). Hệ quả là tài nguyên bộ nhớ bị cạn kiệt, dẫn đến lỗi `OutOfMemoryError` và làm sập ứng dụng.

---

## 4. Rejection Policies (Các Chính Sách Từ Chối - RejectedExecutionHandler)

Khi hệ thống đã quá tải (hàng đợi đầy và số thread đạt giới hạn), ThreadPoolExecutor cung cấp 4 chính sách xử lý task bị từ chối:

1. **`AbortPolicy` (Mặc định):** Hệ thống sẽ ném ra ngoại lệ `RejectedExecutionException`. Điều này thông báo trực tiếp cho luồng đang gọi rằng task không thể được xử lý, giúp ngăn chặn hệ thống nhận thêm lượng tải vượt quá mức chịu đựng.
2. **`CallerRunsPolicy`:** Hệ thống không ném ra ngoại lệ, mà buộc luồng (thread) đang gọi hàm `submit` phải tự xử lý task đó. Chính sách này giúp giảm tốc độ tiếp nhận task mới (throttling), vì luồng gửi yêu cầu đang bận rộn xử lý công việc nên không thể gửi thêm, giúp hệ thống ổn định trở lại.
3. **`DiscardPolicy`:** Hệ thống sẽ âm thầm hủy bỏ task mới mà không ném ra ngoại lệ. Rất nguy hiểm nếu không có cơ chế log vì công việc sẽ bị bỏ sót mà không để lại dấu vết.
4. **`DiscardOldestPolicy`:** Hệ thống sẽ loại bỏ task nằm ở đầu hàng đợi (tức là task đang chờ lâu nhất) để dành chỗ cho task mới nhất. Sau đó, nó thử đẩy lại task mới vào hàng đợi.

---

## 5. Thread Pool Sizing Formulas (Công Thức Tối Ưu Hóa Kích Thước Thread Pool)

Việc khởi tạo một số lượng luồng quá lớn (ví dụ 10.000 luồng) không mang lại hiệu năng cao mà còn gây lãng phí tài nguyên do chi phí chuyển đổi ngữ cảnh (Context Switch). Cần xác định kích thước thread pool dựa trên loại tải công việc:

### Trường hợp 1: CPU-Bound (Nhiệm vụ tính toán, xử lý logic phức tạp)
- **Đặc trưng:** Các task yêu cầu khả năng xử lý mạnh của CPU, không bị chặn bởi các tiến trình chờ đợi (như I/O hoặc Database). CPU hoạt động liên tục với công suất cao.
- **Công thức tính số lượng luồng:** 
  `N_threads = N_cpu_cores + 1` (Ví dụ máy tính có 4 cores sẽ tạo pool có kích thước 5 luồng). Số luồng bổ sung (+1) có mục đích phòng hờ trong trường hợp một thread bị tạm dừng do lỗi bộ nhớ (page fault) hoặc các lý do gián đoạn khác. Nếu khởi tạo số luồng lớn hơn nhiều so với số lượng cores vật lý, sẽ dẫn đến chi phí Context Switch lớn, làm giảm hiệu suất hệ thống.

### Trường hợp 2: I/O-Bound (Nhiệm vụ tương tác với Ổ cứng, Database hoặc Network)
- **Đặc trưng:** Phần lớn thời gian của task không dành cho xử lý CPU mà nằm ở trạng thái chờ đợi phản hồi từ Database hoặc các hệ thống bên ngoài.
- **Công thức tối ưu hóa:** 
  `N_threads = N_cpu_cores * (1 + Wait_Time / Compute_Time)`
  (Ví dụ: Thời gian xử lý logic là 1ms, nhưng thời gian đợi Database phản hồi mất 9ms. Với CPU 4 cores thì `N = 4 * (1 + 9/1) = 40 luồng`). Do thời gian CPU nhàn rỗi (chờ đợi I/O) chiếm phần lớn, hệ thống có thể quản lý nhiều thread hơn để tối đa hóa tài nguyên, đảm bảo hệ thống phản hồi API nhanh chóng.

---

## 6. Interview Questions

**1. [Deep] Tại sao luồng xử lý của `ThreadPoolExecutor` lại ưu tiên đưa task vào hàng đợi (Queue) cho đến khi đầy rồi mới tạo thêm thread tạm thời (lên mức maxPoolSize)? Tại sao không tạo luôn luồng mới ngay từ đầu để xử lý nhanh các task bị ứ đọng?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết sâu sắc về chi phí tạo mới thread (Thread Creation Cost) và quản lý bộ nhớ của OS.
- **Giải thích / Trả lời:** Việc tạo một thread mới ở mức hệ điều hành tốn kém chi phí rất cao về tài nguyên và CPU. Khi tải vượt quá `corePoolSize`, phần lớn các luồng cốt lõi có thể sẽ xử lý xong task hiện tại trong thời gian rất ngắn. Hệ thống sử dụng hàng đợi như một bộ đệm (buffer) để hy vọng các thread cốt lõi hiện có sẽ rảnh rỗi và tự tiếp nhận các task đang chờ. Điều này tránh việc vội vàng khởi tạo thread mới làm lãng phí CPU và gây quá tải hệ thống một cách không cần thiết. Chỉ khi hàng đợi quá tải, hệ thống mới bất đắc dĩ phải tạo thêm các thread tạm thời để chia sẻ tải.

**2. [System Design] Có nên sử dụng các phương thức có sẵn trong class `Executors` như `Executors.newFixedThreadPool(10)` hay `Executors.newCachedThreadPool()` cho các hệ thống Production hoặc hệ thống có tải cao không?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về các nguyên nhân gốc rễ gây ra lỗi OutOfMemoryError trong ứng dụng thực tế.
- **Giải thích / Trả lời:** KHÔNG NÊN sử dụng ở hệ thống Production lớn. Các công ty công nghệ lớn thường cấm điều này thông qua các công cụ phân tích mã nguồn (CheckStyle).
- Đối với `newFixedThreadPool`: API này sử dụng `LinkedBlockingQueue` mặc định (không có giới hạn sức chứa - Unbounded queue). Khi lượng request tăng đột biến, toàn bộ task sẽ dồn vào hàng đợi, dẫn đến cạn kiệt bộ nhớ và gây sập ứng dụng (OutOfMemoryError).
- Đối với `newCachedThreadPool`: Không sử dụng hàng đợi lưu trữ task (SynchronousQueue) và thiết lập `maximumPoolSize` là `Integer.MAX_VALUE`. Nghĩa là khi tải tăng đột biến, hệ thống sẽ sinh ra hàng ngàn thread mới, gây tràn RAM và sập CPU do không thể cấp phát tài nguyên cho thread mới.
- Lời Khuyên: Luôn sử dụng hàm khởi tạo gốc `ThreadPoolExecutor` với các tham số giới hạn (Core, Max, Capacity của Queue phù hợp, và `RejectedExecutionHandler` rõ ràng) để kiểm soát tài nguyên và độ ổn định cho hệ thống.

**3. [Basic] Tham số `keepAliveTime` mặc định chỉ áp dụng thu hồi các luồng tạm thời. Có cách nào dùng tham số này để thu hồi cả những thread cốt lõi (`corePoolSize`) khi hệ thống trong thời gian nhàn rỗi (ví dụ nửa đêm không có task) để giải phóng hoàn toàn bộ nhớ không?**
- **Mục đích của câu hỏi:** Hiểu về cấu hình quản lý thread ngầm (Core Thread Timeout). 
- **Giải thích / Trả lời:** Mặc định, `ThreadPoolExecutor` sẽ giữ các thread cốt lõi sống vĩnh viễn dù không có task. TUY NHIÊN, có thể kích hoạt bằng cách gọi hàm `allowCoreThreadTimeOut(true)`. Khi cấu hình này được kích hoạt, mọi luồng (bao gồm cả luồng cốt lõi) nếu rảnh rỗi vượt quá thời gian `keepAliveTime` đều sẽ bị hủy bỏ, giúp hệ thống giải phóng hoàn toàn tài nguyên ở những thời điểm không có tải.

## 7. Exercises

- **Basic:** Sử dụng `ThreadPoolExecutor` để tạo một Thread Pool với cấu hình (corePoolSize = 2, maxPoolSize = 4, và sử dụng `ArrayBlockingQueue` với capacity = 2). Dùng vòng lặp `for` submit 8 task (mỗi task thực hiện `Thread.sleep(3000)`). Quan sát kết quả in ra trên Console. Bạn sẽ nhận thấy sự từ chối ngay lập tức của hệ thống khi kích hoạt chính sách `AbortPolicy` cho những task vượt quá sức chứa.
- **Implementation:** Thay đổi chính sách từ chối (RejectedExecutionHandler) trong cấu hình trên sang `CallerRunsPolicy` và chạy lại. Theo dõi Console bằng cách in ra tên của thread đang thực thi (`Thread.currentThread().getName()`). Bạn sẽ nhận thấy luồng chính `main` (luồng đã gọi hàm submit) sẽ phải trực tiếp xử lý các task bị từ chối, từ đó làm chậm tốc độ submit của hàm `for`, hỗ trợ hệ thống ổn định trở lại mà không gặp lỗi từ chối task (Exception).

## 8. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [176-ForkJoinPool.md](176-ForkJoinPool.md).
- **Prerequisites:** [81-BlockingQueue.md](../05-Collections-Framework/81-BlockingQueue.md), [166-Creating-Threads.md](166-Creating-Threads.md).
- **Official Documentation:** [ThreadPoolExecutor Javadoc (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ThreadPoolExecutor.html).
