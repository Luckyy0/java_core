```yaml
Difficulty: Expert
Prerequisites:
  - 119-Parallel-Streams
  - 118-Spliterator
  - Cấu trúc dữ liệu Deque (Hàng đợi 2 đầu)
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: Medium (Dành cho Senior: Phân biệt ForkJoinPool và ThreadPoolExecutor)
Production Importance: High (Hệ thống cốt lõi của Concurrency hiện đại)
Java Version:
  - Java 7 (Ra mắt)
  - Java 8 (Tích hợp làm lõi của Stream)
```

# 120 - Hồ Bơi Đa Luồng (ForkJoinPool & Work-Stealing) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Xuyên suốt Java 8, bạn liên tục nghe nhắc tới cái tên **ForkJoinPool**. Nó là trái tim bơm máu cho toàn bộ cơ chế Parallel Stream và CompletableFuture. Nhưng nó được sinh ra từ tận Java 7.
Tại sao Java lại đẻ ra thêm một cái Pool mới trong khi cái `ThreadPoolExecutor` cũ vẫn đang chạy tốt từ thời Java 5? Bí mật nằm ở thuật toán Vĩ đại nhất ngành Concurrency: **Work-Stealing (Thuật toán Ăn Cắp Việc)**.
Kết thúc bài học này, bạn sẽ nắm được triết lý Chia Để Trị (Divide & Conquer) áp dụng trên Đa luồng, hiểu được tại sao các Thread trong ForkJoinPool không bao giờ cãi lộn giành giật Task (No Contention), và chiêu trò lách luật để chạy Parallel Stream bằng một Pool tự chế thay vì xài hàng Common mặc định nguy hiểm.

## 2. Triết Lý Chia Để Trị (Divide and Conquer)

`ForkJoinPool` được thiết kế dành RIÊNG cho một loại bài toán: Bài toán có thể Cắt Nhỏ Thành Nhiều Bài Toán Con Giống Hệt Nhau. (Đó là lý do nó ăn khớp hoàn hảo với Spliterator của Stream API).

Gồm 2 hành động đệ quy:
- **Fork (Chẻ đôi):** Nếu nhiệm vụ quá bự, tách nó ra làm 2 nhiệm vụ con, và ném cho các Thread khác làm.
- **Join (Gộp lại):** Ngồi đợi 2 nhiệm vụ con làm xong, gộp kết quả của chúng nó lại làm 1 kết quả lớn.

Lớp công việc cơ bản là `ForkJoinTask<V>`. Gồm 2 loại chính:
1. `RecursiveAction`: Nhiệm vụ Không trả về kết quả (void).
2. `RecursiveTask<V>`: Nhiệm vụ Có trả về kết quả kiểu V.

## 3. Kiến Trúc Cũ Lỗi Thời (Sự Lũng Đoạn Của ThreadPoolExecutor)

Để thấy sự vĩ đại của ForkJoin, hãy nhìn vào `ThreadPoolExecutor` (Java 5).
- **Kiến trúc:** Nó có 10 ông công nhân (Threads) và duy nhất **MỘT CÁI KHO CHỨA TASK (Single Shared Queue)**.
- **Vấn đề (Lock Contention):** Khi cả 10 ông công nhân làm xong việc, tụi nó sẽ cùng ùa vào Cái Kho chung để bốc Task mới. Lúc này, Cái Kho bị Khóa (Lock), 9 ông phải xếp hàng đợi ông thứ 1 bốc xong. Nút thắt cổ chai (Bottleneck) xảy ra. TrCPU hoạt động kém hiệu quả.

## 4. Thuật Toán Work-Stealing (Kẻ Cắp Vĩ Đại)

`ForkJoinPool` giải quyết bài toán trên bằng cách:
- Thay vì dùng 1 Kho chung, **MỖI THREAD ĐƯỢC PHÁT RIÊNG 1 CÁI KHO (Hàng đợi 2 đầu - Deque)**.
- Nếu Thread đang xử lý 1 Task to, và gọi `Fork` chẻ ra làm 2 Task nhỏ, nó sẽ nhét 2 cái task nhỏ đó VÀO CHÍNH CÁI KHO RIÊNG CỦA NÓ. 
- Nó sẽ liên tục bốc Task từ trên Đỉnh Kho (Đầu LIFO) của chính mình để làm. Rất mượt mà, không đụng chạm ai, Không cần Khóa (Lock-free)!

**Sự kì diệu của Work-Stealing (Ăn cắp):**
Giả sử Thread số 1 chạy quá nhanh, làm hết sạch Task trong kho của mình. Nó bỗng dưng Rảnh rỗi. Trong khi Thread số 2 lại có hàng ngàn Task ứ đọng.
Lúc này, Thread 1 sẽ chạy qua kho của Thread 2, và lén lút **RÚT TASK TỪ DƯỚI ĐÁY KHO (Đầu FIFO)** mang về làm. 
Tại sao lại rút từ dưới Đáy? Vì Thread 2 thì bốc từ Đỉnh, Thread 1 bốc từ Đáy. 2 thằng không bao giờ chạm tay vào nhau. Đỉnh cao của Tối Ưu Hóa!

## 5. Cạm Bẫy Overhead (Ngưỡng Base Case)

Nếu bạn chẻ Task ra quá nhỏ (Ví dụ: Chẻ cho đến khi mảng chỉ còn 1 phần tử), chi phí để Máy Ảo tạo ra Class `ForkJoinTask`, đẩy vào Deque, rồi Thread khác bốc ra, rồi `join()` ghép lại... sẽ LỚN HƠN RẤT NHIỀU so với việc tự tính toán bằng tay `a + b`.
👉 **Base Case Threshold (Ngưỡng chẻ):** Trong mọi hàm đệ quy của `RecursiveTask`, bạn phải định nghĩa 1 con số dừng. Dưới con số đó (ví dụ mảng 10.000), NGƯNG CHẺ, chuyển sang dùng vòng lặp for tính luôn cho xong.

## 6. Hacking: Dạy Parallel Stream Bơi Ở Hồ Khác

Như bài 119 đã nói, gọi `list.parallelStream()` mặc định nó xài `ForkJoinPool.commonPool()` dễ gây sập toàn hệ thống JVM.
Làm sao để nhốt nó vào 1 cái Pool riêng (Cô lập) do ta tự quản lý?
Đây là một mánh lới không chính thức (Hack) lợi dụng Scope của ForkJoin.

```java
// Khởi tạo Pool Độc lập có 4 luồng
ForkJoinPool customPool = new ForkJoinPool(4);

// Ném logic Parallel vào bên trong hàm submit/execute của Pool đó
customPool.submit(() -> {
    // Kì diệu thay! Parallel Stream nằm bên trong đây sẽ NGẦM HIỂU 
    // và bắt ép JVM phải xài cái customPool thay vì commonPool!
    list.parallelStream().forEach(System.out::println);
}).join(); 

// Dọn dẹp Pool
customPool.shutdown();
```
*(Đây là tuyệt kỹ bắt buộc phải biết để đi code Server, chống treo Web).*

## 7. Time & Space Complexity
- **Time Complexity:** Giảm thiểu triệt để Lock Contention (sự tắc nghẽn khóa), tối đa hóa 100% thời gian chạy CPU rảnh rỗi nhờ thuật toán ăn cắp. CPU luôn nằm ở mức tải 99%.
- **Space Complexity:** Tốn nhiều RAM để sinh ra các Object Task `RecursiveTask`. Mỗi nhát cắt chẻ đôi mảng lại sinh ra 2 Object mới. Quá nhiều task nhỏ (Không xét Base Case) sẽ gây tràn bộ nhớ Stack hoặc nghẽn rác Garbage Collector.

## 8. Interview Questions

**1. [Kiến Trúc] Tại sao Work-Stealing Algorithm trong ForkJoinPool lại bốc Task từ dưới Đáy (Tail) của hàng đợi thay vì bốc trên Đỉnh (Head)?**
- **Mục đích:** Kiểm tra kiến trúc Cấu trúc Dữ Liệu (Deque).
- **Giải thích / Trả lời:** Hàng đợi của mỗi Thread là Deque (2 đầu). Chủ nhân của hàng đợi luộn bốc Task ở Đỉnh (LIFO - ngăn xếp). Kẻ cắp (Thread rảnh rỗi) luộn bốc ở Đáy (FIFO). Việc này mang lại 2 lợi ích tuyệt đối:
  - 1. Chống đụng độ (Contention): Đầu ai nấy làm, không ai giành tài nguyên (Lock) của ai.
  - 2. Hiệu quả Đệ quy: Ở trong đệ quy chẻ nhánh, Task nằm dưới Đáy thường là NHỮNG TASK TO (Chưa bị chẻ nhỏ sâu). Kẻ cắp bốc đi 1 Task to, về kho của nó lại chẻ nhỏ ra được vô số Task con. Nếu nó bốc trên đỉnh, nó bốc nhầm cái Task siêu nhỏ tí xíu bằng cái móng tay, ăn cắp tốn công vô ích. Quá thiên tài!

**2. [So Sánh] Khi nào thì dùng `ThreadPoolExecutor`, khi nào dùng `ForkJoinPool`?**
- **Mục đích:** Phân loại vũ khí.
- **Giải thích / Trả lời:** 
  - `ThreadPoolExecutor`: Dùng cho các bài toán NHIỀU NHIỆM VỤ ĐỘC LẬP (ví dụ: Tiếp nhận 100 User gửi Request, Crawl 50 trang web khác nhau). Các Task này không sinh ra Task con (No Fork). Nó có thể bị dính I/O Blocking.
  - `ForkJoinPool`: Dùng cho MỘT BÀI TOÁN DUY NHẤT NHƯNG SIÊU LỚN, có thể chẻ nhỏ (Divide & Conquer) như Xử lý mảng 10 triệu dòng, Sắp xếp MergeSort đa luồng. Cực kỳ tối ưu hóa cho Tính toán CPU-Bound. Tuyệt đối không dùng cho I/O Blocking.

**3. [Thực Chiến] Tôi viết đệ quy `.fork()` rồi sau đó `.join()`. Có thứ tự nào tối ưu khi gọi không?**
- **Mục đích:** Hiểu về Flow Control của Thread.
- **Giải thích / Trả lời:** Bạn có 2 Task con: `left` và `right`.
  CÁCH SAI: `left.fork(); left.join(); right.fork(); right.join();`. Luồng hiện tại bị Treo cứng ngay lập tức ở `left.join()` để chờ kết quả, bỏ qua cái `right` chưa ai làm.
  CÁCH ĐÚNG: `left.fork(); right.compute(); left.join();`. Ném thằng `left` vào Hàng đợi cho kẻ cắp khác lượm. Luồng HÀNH CHÍNH (hiện tại) KHÔNG ĐỢI, mà trực tiếp nhào vô xử lý Tự chạy thằng `right` (compute), chạy xong mới quay lại Join đợi thằng `left`. Không phí 1 mili-giây nào.

**4. [Hiệu Năng] Threshold (Ngưỡng) phân chia quá nhỏ sẽ dẫn tới hậu quả gì trong ForkJoinPool?**
- **Mục đích:** Kỹ năng phân tích Đánh đổi (Trade-off).
- **Giải thích / Trả lời:** Nó gọi là hiện tượng Overhead (Chi phí quản lý cao hơn Chi phí thực thi). Việc tạo mới đối tượng Task, phân mảnh bộ nhớ, thực hiện context switch giữa các Thread sẽ chiếm 90% thời gian CPU. Nếu cộng 2 số mà phải đẻ ra 1 Class Task thì quá lỗ vốn. Ngưỡng (Base Case) thường phải được đo lường cẩn thận (Tối thiểu 1,000 - 10,000 phần tử tùy độ phức tạp của ruột hàm).

## 9. Exercises

- **Basic 1:** Dùng IDE, gõ hàm sau `System.out.println(ForkJoinPool.commonPool().getParallelism());`. Chạy và xem con số in ra là bao nhiêu. So sánh nó với thông số CPU thực tế của máy tính bạn (Task Manager -> Performance -> Logical Processors). (Nó sẽ bằng Logical Processors trừ đi 1).
- **Implementation (Khó - Viết Core):** Hãy tạo 1 mảng 10 Triệu số nguyên. Khởi tạo 1 Lớp `SumTask extends RecursiveTask<Long>`. Truyền mảng, `start`, `end` vào Constructor. Nếu `(end - start) < 10000` (Base case), dùng vòng lặp For cộng tổng trả về. Nếu lớn hơn, chẻ đôi làm `leftTask` và `rightTask`, gọi `left.fork(); long rightAns = right.compute(); long leftAns = left.join(); return rightAns + leftAns;`. Ném nó vào `ForkJoinPool` để tính tổng!
- **Hacking Test:** Viết một đoạn Stream đa luồng chạy trong `ForkJoinPool` tự chế (Xem phần 6 Hacking). Hãy in dòng chữ: `Thread.currentThread().getName()` ra màn hình bên trong vòng lặp `forEach` của Stream. Chạy và chiêm ngưỡng Tên của các luồng (Thread Name) không hề có chữ `commonPool`, mà là Tên Pool do bạn tự chế.

## 10. References & Cross References
- **See Also:** [119-Parallel-Streams.md](119-Parallel-Streams.md), [118-Spliterator.md](118-Spliterator.md).
- **Prerequisites:** [113-Stream-API.md](113-Stream-API.md).
- **Official Documentation:** [Fork/Join (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html).
