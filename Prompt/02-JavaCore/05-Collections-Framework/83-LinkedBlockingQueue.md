# LinkedBlockingQueue (`java.util.concurrent.LinkedBlockingQueue<E>`)

> **Mức độ:** Trung cấp đến Nâng cao | **Phiên bản Java:** Java 5+ (tối ưu qua Java 7–21)

---

## 1. Tổng quan và bài toán cốt lõi

`LinkedBlockingQueue` là hàng đợi chặn (blocking queue) dựa trên danh sách liên kết đơn, được sử dụng rất rộng rãi trong mô hình Producer–Consumer (nhà sản xuất – người tiêu thụ) và từng là hàng đợi mặc định bên trong `Executors.newFixedThreadPool(...)` hay `Executors.newSingleThreadExecutor()`.

So với `ArrayBlockingQueue` dùng chung **một khóa duy nhất** cho cả thao tác đưa vào (`put`) và lấy ra (`take`), `LinkedBlockingQueue` áp dụng thuật toán **Two-Lock Queue**: tách riêng khóa ở đầu ghi (`putLock`) và đầu đọc (`takeLock`). Nhờ vậy, một luồng Producer và một luồng Consumer có thể thao tác hoàn toàn song song mà không chặn lẫn nhau trong phần lớn thời gian.

---

## 2. Kiến trúc nội tại: Thuật toán Two-Lock Queue

Bên trong `LinkedBlockingQueue`, các thành phần đồng bộ cốt lõi gồm:

```text
   putLock (ReentrantLock)                  takeLock (ReentrantLock)
   notFull (Condition)                      notEmpty (Condition)
          |                                        |
          v                                        v
   [Dummy Head] -> [Node 1] -> [Node 2] -> [Last Node] -> null
        ^                                       ^
       head                                    last
                   AtomicInteger count
```

1. **Nút giả đầu hàng đợi (Dummy Head Node):** Ngay khi khởi tạo, `head = last = new Node<E>(null)`. Việc luôn giữ một nút giả có `item == null` ở đầu giúp:
   - Tác vụ `enqueue` chỉ chạm vào `last` (dưới bảo vệ của `putLock`).
   - Tác vụ `dequeue` chỉ chạm vào `head` và `head.next` (dưới bảo vệ của `takeLock`).
   - Hai đầu chỉ gặp nhau khi hàng đợi rỗng; miễn là hàng đợi có phần tử, Producer và Consumer gần như không tranh chấp cùng một khóa.
2. **Biến đếm nguyên tử `AtomicInteger count`:** Vì `putLock` và `takeLock` tách rời nhau, `LinkedBlockingQueue` dùng `AtomicInteger count` để cả hai phía đồng bộ số lượng phần tử hiện có và gửi tín hiệu `signalNotEmpty()` / `signalNotFull()` đúng lúc khi hàng đợi chuyển trạng thái từ rỗng sang có phần tử hoặc từ đầy sang còn chỗ.

---

## 3. Khởi tạo và cạm bẫy không giới hạn dung lượng

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

// CẨN TRỌNG: Constructor không tham số mặc định capacity = Integer.MAX_VALUE (~2.14 tỷ phần tử)
// Nếu Consumer xử lý chậm hơn Producer, bộ nhớ có thể tăng không kiểm soát dẫn đến OutOfMemoryError
BlockingQueue<Runnable> unboundedDanger = new LinkedBlockingQueue<>();

// KHUYẾN NGHỊ: Luôn chỉ định capacity tường minh để tạo backpressure cho hệ thống
BlockingQueue<String> boundedQueue = new LinkedBlockingQueue<>(10_000);
```

### Các thao tác chính theo hợp đồng `BlockingQueue`

```java
// 1. Đưa phần tử vào hàng đợi (cấm phần tử null -> ném NullPointerException)
boundedQueue.put("task-1");   // Chờ (block) nếu hàng đợi đang đầy
boolean ok = boundedQueue.offer("task-2", 500, java.util.concurrent.TimeUnit.MILLISECONDS); // Có timeout

// 2. Lấy phần tử ra khỏi hàng đợi
String item = boundedQueue.take(); // Chờ (block) nếu hàng đợi đang rỗng

// 3. Kiểm tra kích thước hiện tại trong O(1)
int currentSize = boundedQueue.size(); // Đọc trực tiếp AtomicInteger count
```

---

## 4. So sánh `LinkedBlockingQueue` vs `ArrayBlockingQueue`

| Tiêu chí | `LinkedBlockingQueue` | `ArrayBlockingQueue` |
| :--- | :--- | :--- |
| **Cấu trúc lưu trữ** | Danh sách liên kết đơn (`Node<E>`) | Mảng vòng cố định (`Object[] items`) |
| **Cơ chế khóa (Locking)** | 2 khóa tách biệt (`putLock` & `takeLock`) | 1 khóa chung (`lock`) cho cả đọc và ghi |
| **Thông lượng (Throughput)** | Cao hơn khi có đồng thời luồng ghi và luồng đọc | Thấp hơn khi tranh chấp lock đơn, nhưng ổn định nếu cạnh tranh ít |
| **Cấp phát bộ nhớ & GC** | Cấp phát `Node<E>` mới mỗi lần `put`, tạo áp lực GC hơn | Cấp phát 1 lần lúc khởi tạo, gần như không sinh rác `Node` |
| **CPU Cache Locality** | Kém hơn do các `Node` phân tán trên Heap | Tốt hơn vì phần tử nằm liên tiếp trong mảng |
| **Dung lượng mặc định** | Rất dễ nhầm: `Integer.MAX_VALUE` nếu bỏ trống tham số | Bắt buộc phải truyền `capacity` tường minh |
| **Tùy chọn công bằng (`fair`)** | Không hỗ trợ | Có hỗ trợ (`new ArrayBlockingQueue<>(cap, true)`) |

---

## 5. Thực hành tốt và lưu ý với Java 21+ Virtual Threads

1. **Luôn truyền `capacity` hữu hạn:** Không dùng constructor rỗng trong dịch vụ chạy dài hạn trừ khi đã có cơ chế giới hạn ở tầng khác.
2. **Thận trọng khi dùng với `Executors.newFixedThreadPool`:** Factory method này dùng `new LinkedBlockingQueue<>()` mặc định không giới hạn hàng đợi. Trong production, hãy tự khởi tạo `ThreadPoolExecutor` với hàng đợi có ngưỡng và `RejectedExecutionHandler` phù hợp.
3. **Lưu ý trên Java 21–24 vs Java 25 LTS:** Trong các hệ thống I/O cao tải dùng Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`), việc chặn lâu trên `ReentrantLock` bên trong `LinkedBlockingQueue` ở Java 21–23 **không** làm ghim Carrier Thread (vì `ReentrantLock` dùng `LockSupport.park()`, vốn thân thiện với Virtual Threads ngay từ Java 21; vấn đề ghim chỉ xảy ra với `synchronized` trước JEP 491 ở Java 24+). Tuy vậy, hàng đợi Producer–Consumer vẫn cần giới hạn dung lượng để kiểm soát bộ nhớ và áp lực ngược (backpressure).

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Cơ chế Two-Lock Algorithm trong `LinkedBlockingQueue` giúp cải thiện thông lượng như thế nào?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về kỹ thuật giảm lock contention (tách khóa đọc/ghi) trong `java.util.concurrent`.
- **Giải thích / Trả lời:** `ArrayBlockingQueue` chỉ có một `ReentrantLock` bảo vệ toàn bộ mảng vòng, nên tại một thời điểm chỉ một Producer hoặc một Consumer được phép thao tác. `LinkedBlockingQueue` giữ hai khóa riêng: `putLock` bảo vệ con trỏ `last` (chỉ Producer tranh nhau) và `takeLock` bảo vệ con trỏ `head` (chỉ Consumer tranh nhau). Nhờ giữ một nút giả (dummy head) ở đầu, quá trình chèn ở đuôi và lấy ở đầu có thể diễn ra hoàn toàn đồng thời khi hàng đợi không rỗng và chưa đầy.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `LinkedBlockingQueue` hoàn toàn lock-free (không dùng lock); thực chất nó vẫn dùng hai `ReentrantLock`, chỉ bỏ được sự đụng độ giữa đầu đọc và đầu ghi.
- **Điểm cộng:** Giải thích đúng vai trò của `AtomicInteger count` làm cầu nối trạng thái giữa hai khóa, và lưu ý chỉ gọi `signalNotEmpty()` / `signalNotFull()` khi chuyển ngưỡng (`c == 0` trước khi tăng hoặc `c == capacity` trước khi giảm) để tránh đánh thức thừa.

### Câu hỏi 2: Tại sao sử dụng `Executors.newFixedThreadPool(n)` mặc định lại tiềm ẩn nguy cơ `OutOfMemoryError`?
- **Mục đích của câu hỏi:** Kiểm tra kinh nghiệm thực chiến với thread pool và khả năng thiết lập backpressure.
- **Giải thích / Trả lời:** Bên trong `Executors.newFixedThreadPool(n)` và `newSingleThreadExecutor()`, JDK khởi tạo `ThreadPoolExecutor` với hàng đợi `new LinkedBlockingQueue<Runnable>()` — tức sức chứa tối đa `Integer.MAX_VALUE`. Nếu lượng request gửi tác vụ vào nhanh hơn tốc độ `n` worker thread xử lý, các task sẽ tích tụ vô hạn trong RAM cho tới khi tràn Heap (`OutOfMemoryError`), thay vì kích hoạt `RejectedExecutionHandler` sớm để bảo vệ dịch vụ.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói "do tạo nhiều thread quá", trong khi `FixedThreadPool` giữ số thread cố định ở `n` và nguyên nhân tràn RAM nằm ở hàng đợi không giới hạn kích thước.
- **Điểm cộng:** Nêu giải pháp chuẩn: tạo `ThreadPoolExecutor` tường minh với `new LinkedBlockingQueue<>(maxQueueSize)` hoặc `ArrayBlockingQueue<>(maxQueueSize)` kết hợp chính sách từ chối như `CallerRunsPolicy` hay trả HTTP `503`/`429`.

### Câu hỏi 3: Bên trong `LinkedBlockingQueue.dequeue()`, vì sao JDK thực hiện gán `h.next = h` (self-linking)?
- **Mục đích của câu hỏi:** Đánh giá khả năng đọc hiểu mã nguồn JDK và cách xử lý Garbage Collection kết hợp Iterator đồng thời.
- **Giải thích / Trả lời:** Khi lấy nút `first = head.next` ra và biến `first` trở thành nút giả `head` mới (`h.item = null`), nút `h` cũ vừa rời khỏi hàng đợi được gán `h.next = h` (trỏ vào chính nó) thay vì để trỏ tiếp sang nút mới trong hàng đợi hoặc gán `null`. Việc này phục vụ hai mục đích:
  1. **Giúp GC thu hồi nhanh:** Cắt đứt chuỗi tham chiếu từ nút cũ tới các nút còn sống phía sau, tránh trường hợp một tham chiếu sót (như Iterator giữ `h`) làm giữ sống dây chuyền cả hàng đợi (memory retention / nepotism).
  2. **Hỗ trợ Weakly Consistent Iterator:** Khi một `Iterator` đang dừng ở nút `p` và phát hiện `p.next == p`, nó nhận biết nút này đã bị dequeue và nhảy thẳng về `head.next` hiện tại để tiếp tục duyệt an toàn.
- **Sai lầm hay gặp (Điểm trừ):** Đoán mò là để tạo danh sách liên kết vòng (circular linked list).
- **Điểm cộng:** Liên hệ ngay tới khái niệm weakly consistent iterator và lý do không ném `ConcurrentModificationException`.

### Câu hỏi 4: Vì sao `LinkedBlockingQueue.size()` đạt độ phức tạp $O(1)$ khác với `ConcurrentLinkedQueue.size()` ($O(N)$)?
- **Mục đích của câu hỏi:** So sánh sự đánh đổi giữa thuật toán lock-based (hai khóa + `AtomicInteger`) và thuật toán hoàn toàn lock-free.
- **Giải thích / Trả lời:** `LinkedBlockingQueue` vốn đã cần một bộ đếm chính xác `AtomicInteger count` để kiểm tra ngưỡng đầy (`count.get() == capacity`) nhằm thực thi chặn `notFull.await()` và giới hạn dung lượng cứng. Vì đã duy trì `count` ở mọi `enqueue`/`dequeue`, `size()` chỉ việc trả về `count.get()` trong $O(1)$. Ngược lại, `ConcurrentLinkedQueue` là hàng đợi không giới hạn và hoàn toàn lock-free bằng CAS trên con trỏ node; nếu thêm một biến đếm tập trung `AtomicInteger`, biến đó sẽ trở thành nút thắt tranh chấp toàn cục, nên `ConcurrentLinkedQueue.size()` chấp nhận duyệt danh sách $O(N)$.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời cả hai đều có `size()` $O(1)$ hoặc cả hai đều $O(N)$.
- **Điểm cộng:** Nhấn mạnh rằng giá trị `count` trả về tại thời điểm đa luồng vẫn mang tính tức thời (snapshot ngay lúc đọc) và có thể thay đổi ngay ở lệnh tiếp theo.

### Câu hỏi 5: Trong bài toán thông lượng cực cao, vì sao đôi khi `ArrayBlockingQueue` lại ổn định hơn `LinkedBlockingQueue` dù chỉ có 1 lock?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về bộ nhớ Heap, Garbage Collector và CPU cache.
- **Giải thích / Trả lời:** Mỗi phần tử đi qua `LinkedBlockingQueue` đều tạo mới một object `Node<E>` trên Heap và bỏ lại làm rác ngay sau khi `take()`, tạo áp lực đáng kể lên Young GC (hoặc G1/ZGC allocation rate) khi lưu lượng đạt hàng triệu thông điệp/giây, đồng thời các node nằm rải rác gây tỷ lệ CPU cache miss cao hơn. `ArrayBlockingQueue` cấp phát một mảng liên tiếp duy nhất từ lúc khởi tạo, có cache locality cao hơn và gần như không sinh rác trung gian. (Ngoài ra, nếu cần không lock và cực kỳ tối ưu CPU cache ở tần suất siêu cao, có thể cân nhắc các ring buffer chuyên dụng như LMAX Disruptor).
- **Sai lầm hay gặp (Điểm trừ):** Mặc định hai khóa luôn nhanh hơn một khóa trong mọi tình huống mà bỏ qua chi phí cấp phát `Node` và áp lực GC.
- **Điểm cộng:** Biết phân biệt trường hợp nhiều Producer & nhiều Consumer cạnh tranh nặng trên cùng đầu (two-lock vẫn có contention nội bộ giữa các Producer với nhau và các Consumer với nhau).

---

## 7. Bài tập thực hành (Exercises)

1. **Pipeline Producer–Consumer giới hạn tải:** Viết chương trình có 2 Producer tạo sự kiện log và 3 Consumer xử lý qua `new LinkedBlockingQueue<>(100)`. Thử nghiệm cơ chế dừng an toàn (graceful shutdown) bằng Sentinel Object (Poison Pill) hoặc kiểm tra `Thread.interrupted()`.
2. **Đo thời gian xử lý và Backpressure:** Mô phỏng Consumer chậm (ngủ `50ms`/item) với `LinkedBlockingQueue` dung lượng 10 và kiểm chứng rằng Producer sử dụng `offer(item, 100, MILLISECONDS)` phát hiện được quá tải và ghi nhận số lượng tác vụ bị từ chối thay vì làm tăng RAM.
3. **Quan sát sự cố Unbounded Queue:** Thử cấu hình một `ThreadPoolExecutor` giả lập dùng `new LinkedBlockingQueue<>()` (không tham số) nhận 500.000 `Runnable` chứa mảng byte lớn trong môi trường giới hạn `-Xmx128m` (trong lab thử nghiệm), so sánh với phiên bản giới hạn queue size kết hợp `ThreadPoolExecutor.CallerRunsPolicy`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class LinkedBlockingQueue<E>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html)
- Xem thêm: [BlockingQueue](81-BlockingQueue.md), [ArrayBlockingQueue](82-ArrayBlockingQueue.md), [ThreadPoolExecutor](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md), [ReentrantLock](../10-Concurrency-Multithreading/181-ReentrantLock.md), [Atomic Classes](../10-Concurrency-Multithreading/190-Atomic-Classes.md)
