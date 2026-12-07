```yaml
Difficulty: Advanced
Prerequisites:
  - 175-ThreadPoolExecutor
  - Thuật toán Chia Để Trị (Divide and Conquer)
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium
Production Importance: High (Động cơ ngầm hỗ trợ xử lý cho Parallel Stream và CompletableFuture)
Java Version:
  - 1.7 (Gói Fork/Join ra mắt)
```

# 176 - ForkJoinPool (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `ThreadPoolExecutor` là một thread pool truyền thống dành cho các tác vụ độc lập, thì **`ForkJoinPool`** là một kiến trúc đặc biệt được thiết kế riêng cho các tác vụ có tính chất **đệ quy (sinh ra các tác vụ con)**. 
Đọc xong bài này, bạn bắt buộc phải hiểu tại sao `ThreadPoolExecutor` có thể bị tình trạng kẹt (Thread Starvation) khi một tác vụ tự sinh ra các tác vụ con khác. Từ đó, nắm bắt được cú pháp chia nhỏ tác vụ (Fork) và gộp kết quả (Join) của kiến trúc chia để trị đa luồng này.

## 2. The Fatal Flaw of ThreadPoolExecutor (Hạn Chế Của ThreadPoolExecutor Truyền Thống)

Tưởng tượng bạn có một nhiệm vụ tính tổng của một mảng gồm 10 triệu phần tử. Bạn dùng đệ quy chia đôi mảng để xử lý song song.
Bản chất đệ quy là:
Tác vụ cha chạy ➔ Cắt làm 2 nửa ➔ Đưa 2 tác vụ con vào hàng đợi của `ThreadPoolExecutor` ➔ **Tác vụ cha rơi vào trạng thái blocked (chờ đợi) cho đến khi 2 tác vụ con chạy xong và trả về kết quả qua hàm get()!**

**THẢM HỌA THREAD STARVATION (Cạn kiệt tài nguyên luồng):** 
Giả sử Thread Pool có 4 luồng (Core 4).
- Cùng lúc hệ thống nhận 4 tác vụ cha lớn. 4 luồng này sẽ nhận 4 tác vụ cha để xử lý.
- Các tác vụ cha này sinh ra 8 tác vụ con và đẩy vào hàng đợi (Queue). Sau đó, 4 tác vụ cha bị khóa (blocked) để chờ các tác vụ con hoàn thành.
- **Hậu quả:** 4 luồng (đang xử lý tác vụ cha) bị kẹt vĩnh viễn! Hàng ngàn tác vụ con đang nằm chờ trong Queue, nhưng KHÔNG CÒN LUỒNG NÀO RẢNH ĐỂ XỬ LÝ CHÚNG VÀ GIẢI PHÓNG CHO CÁC TÁC VỤ CHA. Thread Pool bị treo hoàn toàn, gây ra tình trạng Deadlock và có thể làm sập ứng dụng (do cạn kiệt tài nguyên). 

👉 `ForkJoinPool` được sinh ra để giải quyết bài toán tắc nghẽn này nhờ cơ chế quản lý tác vụ và luồng chuyên biệt.

---

## 3. The Core Concept (Khái Niệm Cốt Lõi Về Chia Để Trị Đa Luồng)

Luồng hoạt động chính được thực hiện thông qua 2 thao tác cơ bản:
- **`fork()` (Chia nhỏ):** Khi một tác vụ nhận thấy khối lượng công việc quá lớn, nó sẽ chia nhỏ công việc thành các phần nhỏ hơn. Sau đó, nó đưa một phần xuống hàng đợi (Deque) để các luồng rảnh rỗi khác lấy ra xử lý (cơ chế Work-Stealing). Còn bản thân nó tiếp tục xử lý phần còn lại.
- **`join()` (Gộp kết quả):** Đợi và gộp kết quả từ các tác vụ con để tạo ra kết quả cuối cùng của tác vụ cha.

---

## 4. Hierarchy Of Tasks (Phân Loại Tác Vụ Trong ForkJoinPool)

Bởi vì `Runnable` và `Callable` không tối ưu cho việc đệ quy sinh ra các tác vụ con, Java cung cấp lớp cơ sở `ForkJoinTask<V>` chuyên dụng cho `ForkJoinPool`. Có 2 lớp con thông dụng mà bạn có thể kế thừa:

### Nhánh 1: Tác vụ có trả về kết quả (RecursiveTask<V>)
Hoạt động tương tự như `Callable`. Chuyên dùng cho các bài toán tính toán cần trả về dữ liệu (ví dụ: tính tổng mảng). Bắt buộc phải có kiểu trả về `V` thông qua từ khóa `return`.

### Nhánh 2: Tác vụ không trả về kết quả (RecursiveAction)
Hoạt động tương tự như `Runnable`. Chuyên dùng cho các tác vụ không cần trả về kết quả (ví dụ: duyệt qua thư mục, cập nhật dữ liệu). Hàm `compute()` của nhánh này trả về kiểu `void`.

---

## 5. Execution Flow Template (Mẫu Triển Khai Tiêu Chuẩn)

Không phải tác vụ nào cũng chia nhỏ đệ quy mãi mãi, vì điều này sẽ gây ra lỗi `StackOverflowError` hoặc quá tải hệ thống. Dưới đây là mẫu triển khai kinh điển:

```java
public class TinhTongTask extends RecursiveTask<Long> {
    private long[] arr;
    private int start, end;
    private static final int THRESHOLD = 1000; // Ngưỡng dừng chia nhỏ

    public TinhTongTask(long[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        // BƯỚC 1: KIỂM TRA NGƯỠNG (Base Case)
        if (end - start <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++) {
                sum += arr[i];
            } // Khối lượng công việc nhỏ thì xử lý tuần tự để tiết kiệm chi phí
            return sum;
        }

        // BƯỚC 2: CHƯA ĐẠT NGƯỠNG ➔ CHIA ĐÔI TÁC VỤ (FORK)
        int mid = (start + end) / 2;
        TinhTongTask nuaTrai = new TinhTongTask(arr, start, mid);
        TinhTongTask nuaPhai = new TinhTongTask(arr, mid, end);

        nuaTrai.fork(); // Đẩy nửa trái vào hàng đợi cho luồng rảnh khác lấy xử lý (bất đồng bộ)
        
        long kqPhai = nuaPhai.compute(); // Luồng hiện tại trực tiếp xử lý nửa phải
        
        long kqTrai = nuaTrai.join();    // Đứng đợi kết quả của nửa trái (trong lúc đợi, luồng có thể lấy tác vụ khác xử lý nhờ cơ chế Work-Stealing)
        
        // BƯỚC 3: GỘP KẾT QUẢ (JOIN)
        return kqTrai + kqPhai;
    }
}
```

---

## 6. The `CommonPool` (Bể Luồng Chung Của Java 8+)

Trước đây, bạn phải khởi tạo thủ công bằng `new ForkJoinPool()`. Nhưng từ Java 8, kiến trúc này đã được áp dụng rộng rãi ngầm dưới các tính năng như `CompletableFuture` và `Parallel Stream`. Do đó, JDK cung cấp sẵn một ForkJoinPool mặc định và dùng chung toàn hệ thống (JVM), gọi là **`ForkJoinPool.commonPool()`**. 
Các thao tác `Parallel Stream` sẽ ngầm sử dụng thread pool này để xử lý đa luồng. Mặc định, số lượng luồng trong Common Pool bằng số lượng CPU logic của máy trừ đi 1.

---

## 7. Interview Questions

**1. [Deep] Tại sao Doug Lea (tác giả của ForkJoinPool) khuyên rằng: Tác vụ con bên trái nên dùng `nuaTrai.fork()`, còn tác vụ con bên phải nên gọi trực tiếp `nuaPhai.compute()` thay vì gọi `fork()` cho cả hai?**
- **Mục đích của câu hỏi:** Hiểu về tối ưu hiệu năng và cấp phát tác vụ.
- **Giải thích / Trả lời:** Nếu gọi `fork()` cho cả hai tác vụ con, luồng hiện tại sẽ đẩy cả hai vào hàng đợi rồi nhàn rỗi chờ đợi. Điều này gây lãng phí tài nguyên luồng và tạo ra số lượng đối tượng không cần thiết. Cách tối ưu chuẩn xác là: Gọi `fork()` cho một nửa để nhờ các luồng rảnh khác trong hệ thống hỗ trợ xử lý, còn bản thân luồng hiện tại lập tức dùng `compute()` tự xử lý nửa còn lại. Điều này giúp tận dụng tối đa CPU và giảm đáng kể overhead phân bổ tác vụ.

**2. [System Design] Có nên dùng ForkJoinPool để xử lý các tác vụ Blocking I/O (ví dụ: truy vấn Database, gọi API) làm nghẽn luồng trong khoảng vài giây không? So sánh với ThreadPoolExecutor trong trường hợp này?**
- **Mục đích của câu hỏi:** Hiểu rõ ForkJoinPool KHÔNG dành cho các tác vụ Blocking I/O.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG NÊN! ForkJoinPool được thiết kế chuyên biệt cho các tác vụ **thuần tính toán (CPU-Bound)**. Số lượng luồng trong ForkJoinPool thường rất nhỏ (tương đương số nhân CPU). Nếu bạn đưa các tác vụ I/O mất thời gian vào đây, toàn bộ các luồng sẽ rơi vào trạng thái chờ (blocked) và hệ thống không còn luồng nào hoạt động. Hậu quả là làm sập toàn bộ các luồng dùng chung `commonPool` trong ứng dụng.
Đối với các tác vụ có thời gian chờ lâu như Blocking I/O, hãy sử dụng `ThreadPoolExecutor` với số lượng luồng được định cấu hình lớn hơn nhiều, giúp hệ thống chịu tải lúc các luồng bận chờ đợi I/O.

**3. [Basic] Điều gì xảy ra nếu không cấu hình ngưỡng chia (threshold) lớn mà cho phép đệ quy chia nhỏ mảng liên tục cho đến khi kích thước mỗi mảng bằng 1 phần tử rồi mới tính?**
- **Mục đích của câu hỏi:** Đánh giá sự hiểu biết về overhead (chi phí hệ thống) khi phân bổ tác vụ quá nhỏ.
- **Giải thích / Trả lời:** Hệ thống sẽ bị chậm lại đáng kể hoặc treo hoàn toàn. Việc khởi tạo một đối tượng `RecursiveTask`, cấp phát bộ nhớ và thêm nó vào hàng đợi tiêu tốn nhiều chi phí. Nếu công việc cần xử lý chỉ là 1 phần tử, thời gian để hệ thống tạo và quản lý tác vụ con còn lâu hơn hàng trăm lần so với thời gian CPU tự xử lý vòng lặp thông thường. Vì thế, cần cấu hình ngưỡng `threshold` sao cho khối lượng công việc vừa đủ lớn (ví dụ hàng nghìn phép toán) để bù đắp lại chi phí phân bổ hệ thống.

## 8. Exercises

- **Basic:** Tạo một mảng int gồm 100 triệu phần tử ngẫu nhiên. Thiết lập ngưỡng `THRESHOLD` bằng 1 triệu. Sử dụng `ForkJoinPool.commonPool().invoke()` để chạy tác vụ tính tổng mảng. In ra kết quả và so sánh thời gian thực thi với việc chỉ sử dụng một vòng lặp `for` chạy tuần tự. Qua đó, kiểm chứng sức mạnh của xử lý đa luồng.
- **Implementation:** Xây dựng một ứng dụng sử dụng `ForkJoinTask` để tìm giá trị lớn nhất (Max) trong một mảng rất lớn. Triển khai theo cấu trúc chia để trị (chia đôi thành nửa trái và nửa phải, sau đó so sánh tìm ra Max). Kiểm tra quá trình chia nhánh `fork()` và gộp kết quả `join()` để thấy luồng chạy thực tế.

## 9. References & Cross References
- **See Also:** [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md), [177-Work-Stealing.md](177-Work-Stealing.md).
- **Prerequisites:** [171-CompletableFuture.md](171-CompletableFuture.md).
- **Official Documentation:** [ForkJoinPool (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html).
