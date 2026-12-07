```yaml
Difficulty: Advanced
Prerequisites:
  - Queue Interface
  - Thread (wait/notify) & Locks (Condition)
Estimated Reading Time: 45 min
Estimated Practice Time: 45 min
Interview Frequency: Extremely High (Bắt buộc phải biết khi pv Đa Luồng)
Production Importance: Critical (Lõi của mọi Thread Pool và Message Broker)
Java Version:
  - 1.5
```

# 81 - Hàng Đợi Nghẽn (BlockingQueue Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.concurrent.BlockingQueue` là Đỉnh Cao Chói Lọi nhất của nghệ thuật lập trình Đa Luồng (Concurrency) trong Java. Nó là một Interface, không phải Class cụ thể.
**Động lực thiết kế:** Mô hình **Producer - Consumer (Người Sản Xuất - Người Tiêu Dùng)**.
- Người Nấu Bếp (Producer) xào mì liên tục bỏ lên quầy.
- Người Chạy Bàn (Consumer) bưng mì từ quầy ra cho khách.
Vấn đề kinh điển của Computer Science:
1. Nếu Quầy (Queue) Hết Mì: Thằng Chạy Bàn đứng đó vòng lặp liên tục `while(true)` dòm ngó ➔ Cháy CPU (CPU 100%).
2. Nếu Quầy Đầy Chật: Thằng Nấu Bếp cố ném thêm ➔ Tràn mảng, văng lỗi (OutOfMemory / Exception).
Trước Java 1.5, Lập trình viên phải tự viết mã `wait()` và `notifyAll()` cực kỳ khổ sở và hay bị lỗi Chết Chùm (Deadlock). Doug Lea ra mắt `BlockingQueue` để giải quyết tất cả chỉ bằng 2 hàm siêu phàm: **`put()`** và **`take()`**. Nó có năng lực Cưỡng Ép Gây Mê (Block/Sleep) Luồng. Thằng Bưng Bê thấy hết mì ➔ Đi ngủ. Thằng Nấu Bếp thấy quầy chật ➔ Đi ngủ. Tự động đánh thức nhau khi có biến đổi.

## 2. Inheritance Hierarchy & Interfaces

```java
public interface BlockingQueue<E> extends Queue<E>
```
Nó kế thừa mọi tinh hoa của `Queue`.
Ba con mãnh thú Implement nó nổi tiếng nhất:
- `ArrayBlockingQueue`: Hàng đợi tĩnh (Mảng phẳng, Size cứng).
- `LinkedBlockingQueue`: Hàng đợi động (Danh sách Node, Size vô hạn/hữu hạn).
- `SynchronousQueue`: Hàng đợi Tàng hình (Size = 0, Chỉ đút tay giao dịch trực tiếp).

---

## 3. Comprehensive Initialization Rules (Các cách khởi tạo)

Interface không khởi tạo được. Thường khởi tạo bằng 2 anh em chính của nó.

### 3.1. Khởi tạo Kích thước Cứng (Bounded)
- **`new ArrayBlockingQueue<>(int capacity)`**
  - *Java Code Example:* `BlockingQueue<Task> q = new ArrayBlockingQueue<>(100);`
  - Bắt buộc giới hạn sức chứa để chống Tràn RAM. Tốc độ cao nhất.

### 3.2. Khởi tạo Kích thước Mềm (Unbounded / Optionally Bounded)
- **`new LinkedBlockingQueue<>()`**
  - Mặc định sức chứa là 2 Tỷ phần tử (`Integer.MAX_VALUE`). Tuyệt đối nguy hiểm nếu Producer xả data quá nhanh, sẽ sập RAM.

---

## 4. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Chú ý phân cực 4 nhóm Giao thức.

### 4.1. Nhóm Hàm Phong Ấn Luồng (Nghẽn Tuyệt Đối - Chờ Vô Tận)

Đây là 2 hàm Linh Hồn của toàn bộ Interface. Chặn đứng hệ thống.

#### 🔥 Deep Dive: `void put(E e)`
- **Signature:** `void put(E e) throws InterruptedException`
- **Purpose:** Đẩy dữ liệu vào Hàng Đợi. Nếu Đầy ➔ **NGỦ ĐÔNG VÔ TẬN**.
- **Parameters:** `e` (CẤM null).
- **Return Value:** `void`.
- **Exceptions:** `InterruptedException` (Nếu đang ngủ đông mà bị Sếp gọi Dậy Báo Nghỉ Việc).
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Thread Safety:** CÓ. Được bảo vệ nghiêm ngặt bằng Khóa (Lock).
- **Execution Flow:** 
  Cầm Lock. Kiểm tra mảng Đầy chưa? 
  NẾU ĐẦY ➔ Gọi `Condition.await()` (Thả khóa ra, Đóng băng luồng, nhường CPU).
  NẾU KHÔNG ĐẦY ➔ Nhét hàng vào. Gọi `Condition.signal()` đánh thức mấy thằng Consumer đang ngủ dậy bưng hàng. Thả Lock.
- **Java Code Example:**
  ```java
  // Producer
  queue.put("Tô Mì 1"); // Sẽ đứng cứng ngắc ở dòng này nếu Mảng Đầy
  ```

#### 🔥 Deep Dive: `E take()`
- **Signature:** `E take() throws InterruptedException`
- **Purpose:** Bốc hàng ra. Nếu Rỗng ➔ **NGỦ ĐÔNG VÔ TẬN**.
- **Parameters:** Không.
- **Return Value:** Món hàng (Không bao giờ trả về null).
- **Exceptions:** `InterruptedException`.
- **Time Complexity:** O(1).
- **Execution Flow:** 
  Cầm Lock. Kiểm tra Rỗng chưa?
  NẾU RỖNG ➔ Lệnh `Condition.await()` (Đi ngủ, chừng nào Nấu bếp nhét mì vào thì nó Đánh thức tao dậy).
  NẾU CÓ HÀNG ➔ Bốc hàng. Đánh thức mấy thằng Producer (signal). Thả Lock.
- **Java Code Example:**
  ```java
  // Consumer
  String food = queue.take(); // CPU nhảy xuống 0% nếu chưa có hàng, không quay vòng lặp tốn điện.
  ```

---

### 4.2. Nhóm Hàm Đợi Có Hẹn (Nghẽn Có Giới Hạn)

Đôi khi ngủ đông Vô Tận là 1 thảm họa kinh doanh (Khách hàng không chờ quá 5 giây).

#### 🔥 Deep Dive: `boolean offer(E e, long timeout, TimeUnit unit)`
- **Signature:** `boolean offer(E e, long timeout, TimeUnit unit) throws InterruptedException`
- **Purpose:** Cố gắng Nhét Hàng. Nếu Đầy ➔ Đứng chờ. Nhưng chỉ chờ Đúng 5 Giây. Quá giờ mà vẫn Đầy ➔ Bỏ cuộc đi về.
- **Return Value:** `true` nếu nhét trúng. `false` nếu Hết Giờ Chờ mà vẫn Đầy.
- **Java Code Example:**
  ```java
  if (!q.offer("Mì", 5, TimeUnit.SECONDS)) {
      System.out.println("Quầy quá chật, đổ tô mì đi nghỉ khỏe.");
  }
  ```

#### 🔥 Deep Dive: `E poll(long timeout, TimeUnit unit)`
- **Signature:** `E poll(long timeout, TimeUnit unit) throws InterruptedException`
- **Purpose:** Cố gắng Bốc Hàng. Hàng Rỗng ➔ Đứng đợi 5 giây. Nếu 5 giây sau Nấu bếp không ra món ➔ Đói bụng đi về.
- **Return Value:** Đồ ăn. Hoặc `null` nếu Timeout bỏ cuộc.

---

### 4.3. Nhóm Hàm Rút Cạn (Siêu Chiêu Batching)

#### 🔥 Deep Dive: `int drainTo(Collection<? super E> c, int maxElements)`
- **Signature:** `int drainTo(Collection<? super E> c, int maxElements)`
- **Purpose:** Bê Nguyên Máng. Rút 1000 món hàng cùng 1 lúc đổ thẳng vào 1 ArrayList khác.
- **Parameters:** `c` (Rổ chứa), `maxElements` (Giới hạn số lượng bốc).
- **Return Value:** Tổng số hàng đã bốc trộm được.
- **Time Complexity:** O(N) nhưng Nhanh Hơn Hàng Chục Lần.
- **Execution Flow:** Bí kíp hiệu năng. Thay vì gọi `take()` 1000 lần (Tốn 1000 lần Đóng Khóa Mở Khóa). Thằng này Khóa Đúng 1 Lần, bưng sạch 1000 món ném vào List kia, rồi Thả Khóa. Cứu rỗi hệ thống.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>();
  queue.drainTo(list, 500); // Hút 500 tin nhắn ra xử lý 1 nhát (Batch Insert DB)
  ```

---

## 5. Internal Mechanism Rules (Bảng Giao Thức Tổng Hợp 4 Mặt)

Junior cần Khắc Cốt Ghi Tâm 4 trạng thái Nhét Hàng của BlockingQueue:

| Thao tác | Quăng Lỗi Exception | Trả Về Giá Trị (Mềm) | **Khóa Vô Tận (Chờ)** | Chờ Có Thời Hạn |
|----------|---------------------|----------------------|-----------------------|-----------------|
| Thêm (Insert) | `add(e)` | `offer(e)` | **`put(e)`** | `offer(e, time, unit)` |
| Lấy (Remove) | `remove()` | `poll()` | **`take()`** | `poll(time, unit)` |
| Xem (Examine) | `element()` | `peek()` | Không Có | Không Có |

---

## 6. Performance Analysis Rules

Là Interface, không đo Performance. Nhưng về bản chất, dòng `Blocking` là phải xài Khóa (Locks).
Nó sinh ra không phải đua Tốc độ (Như ConcurrentLinkedQueue). Nó sinh ra để **Bảo Vệ Tài Nguyên**, làm Bầu Cảm Áp (Shock Absorber) giữa tốc độ Nhanh Của Producer và tốc độ Chậm Của Consumer.

---

## 7. Version Evolution Rules
- **JDK 1.5:** Doug Lea giáng thế. Không ai phải viết code `wait/notify` ngu xuẩn nữa. Toàn bộ kiến trúc Thread Pool (`ExecutorService`) đều dựa trên Interface này để giữ hàng đợi Tác vụ Task.

---

## 8. Interview Questions

**1. [Deep] Tại sao `put()` và `take()` của BlockingQueue phải throw `InterruptedException`? Ý nghĩa của ngoại lệ này là gì?**
- **Mục đích của câu hỏi:** Hiểu cơ chế Quản Lý Vòng Đời Thread.
- **Giải thích / Trả lời:** `InterruptedException` là cơ chế Hủy Bỏ Xuyên Cấu Trúc (Cancellation) của Java. Khi một Luồng đang gọi hàm `take()`, nếu Mảng rỗng, Luồng đó bị Tước CPU và Bị Đưa Vào Trạng Thái Sleep (Đóng Băng) vĩnh viễn ở hệ điều hành. Lúc này, Main Thread muốn Tắt App (Shutdown), nó không thể bảo thằng Thread kia dừng lại vì thằng kia Đang Ngủ Chết Lâm Sàng. Main Thread phải chích điện bằng hàm `Thread.interrupt()`. Lệnh này đâm xuyên xuống HĐH, đá văng thằng kia tỉnh dậy, và Cổ Họng nó hộc máu văng ra lỗi `InterruptedException`. Lập trình viên Catch lỗi này và ngoan ngoãn kết thúc Vòng lặp tắt hệ thống an toàn.

**2. [System Design] Có nên dùng hàm `size()` của BlockingQueue để quyết định xem có nên gọi hàm `take()` không?**
- **Mục đích của câu hỏi:** Lỗi Anti-Pattern Race Condition.
- **Giải thích / Trả lời:** KHÔNG. CỰC KỲ NGU NGỐC. Mã lỗi thường thấy: `if (queue.size() > 0) { queue.take(); }`.
Lý do: Hàm `size()` chỉ đúng tại 1 nano giây nó được gọi. Giữa khoảng hở của lệnh if và lệnh take, Luồng B hoàn toàn có thể nhanh tay cướp mất phần tử cuối cùng. Dẫn đến Luồng A gọi `take()` và BỊ NGỦ ĐÔNG MÃI MÃI, làm Treo Hệ Thống.
Cứ dũng cảm gọi thẳng `queue.take()`, cơ chế Lõi của nó sẽ tự lo việc ngủ đông hay rút ra an toàn tuyệt đối.

**3. [Troubleshooting] 1 Hệ thống Server nhận Request HTTP rất lớn, xử lý bằng ThreadPool. Bỗng nhiên server Bị Treo, RAM nổ Tung (OutOfMemoryError). Băng thông CPU 100%. Lý do có thể là gì khi nhìn vào Cấu hình Queue?**
- **Mục đích của câu hỏi:** Vấn đề Bounded vs Unbounded.
- **Giải thích / Trả lời:** Khả năng cao Lập trình viên cấu hình ThreadPool xài `new LinkedBlockingQueue<>()` (Không điền giới hạn Limit Capacity). Đây là hàng đợi Unbounded, mảng sẽ nở ra tới 2 Tỷ Object. Request dồn vào quá tải, Queue nuốt sạch vào RAM gây nổ OOM. 
Mã chuẩn sửa lỗi: Phải ép `Capacity` cứng bằng `new ArrayBlockingQueue<>(1000)`. Khi mảng đầy 1000, Web Server sẽ từ chối Request rớt ra ngoài, trả lỗi 503 Overload, bảo vệ RAM máy chủ không chết chùm.

**4. [Basic] Hàm `drainTo()` giải quyết bài toán hiệu năng gì?**
- **Mục đích của câu hỏi:** Bulk / Batching Operation.
- **Giải thích / Trả lời:** Gọi `take()` 1000 lần sẽ tốn 1000 lần Khóa ReentrantLock (Gây nghẽn cực độ cho CPU). `drainTo()` gộp lại, Giữ Khóa đúng 1 Lần, hút mảng rỗng ruột vào Collection, rồi Thả Khóa. Siêu tối ưu khi kết nối DB cần Batch Insert.

**5. [Basic] Tôi có thể gọi `queue.add(null)` vào BlockingQueue được không?**
- **Mục đích của câu hỏi:** Cấm tiệt Null.
- **Giải thích / Trả lời:** KHÔNG. 100% văng NPE. Chặn Null để hàm `poll()` có thể dùng cờ Null báo Rỗng mảng trong các vòng lặp timeout.

## 9. Exercises

- **Basic:** Tạo `ArrayBlockingQueue(1)`. Viết Thread Producer ném `put("A")`, `put("B")`. In Log. Sẽ thấy Log bị KẸT lại không in ra sau khi nhét B vì Hàng đã đầy.
- **Implementation:** Code mô hình Quán Cafe. 1 Quầy `ArrayBlockingQueue(3)` (Đựng 3 ly cà phê). 1 Thread Pha Chế, 5 Thread Khách Hàng Uống. In Log quá trình Đợi Đầy/Rỗng.
- **Refactoring:** Chuyển các khối code cũ rích `synchronized(this) { while(size==0) wait(); take(); }` sang sử dụng Interface `BlockingQueue`.

## 10. References & Cross References
- **See Also:** [82-ArrayBlockingQueue.md](82-ArrayBlockingQueue.md), [83-LinkedBlockingQueue.md](83-LinkedBlockingQueue.md).
- **Prerequisites:** [80-ConcurrentLinkedQueue.md](80-ConcurrentLinkedQueue.md), [62-Queue.md](62-Queue.md).
- **Official Documentation:** [BlockingQueue Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html).
