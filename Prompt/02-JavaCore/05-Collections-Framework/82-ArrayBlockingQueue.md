```yaml
Difficulty: Advanced
Prerequisites:
  - BlockingQueue API
  - Circular Array (Mảng vòng)
  - ReentrantLock & Condition
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: High (Hàng đợi số 1 để cản Request ồ ạt)
Java Version:
  - 1.5
```

# 82 - Hàng Đợi Nghẽn Mảng Phẳng (ArrayBlockingQueue) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.concurrent.ArrayBlockingQueue` là Đứa Con Trưởng vững chãi nhất của giao diện `BlockingQueue`.
**Động lực thiết kế:** Các hệ thống Hàng đợi dựa trên Node (LinkedList) luôn có 1 căn bệnh trầm kha: Bão Rác (Garbage Collector Storm). Mỗi tin nhắn ném vào đẻ ra 1 Cục Object. Ném 1 tỷ tin nhắn sinh ra 1 tỷ Cục Rác. GC phải dọn chết bỏ.
Giải pháp tối thượng của ngành Khoa Học Máy Tính: **Sử dụng Mảng Phẳng cấp phát 1 Lần (Pre-allocated Array)**.
Khởi tạo mảng Size = 1000. Suốt vòng đời hệ thống, mảng này không nở ra cũng không xẹp đi. Lấy dữ liệu và Ghi dữ liệu chạy mòng mòng quay vòng trên 1000 ô này. Bóp chết hoàn toàn việc sinh Rác. Tốc độ RAM tĩnh đạt hiệu năng tuyệt đỉnh. 

## 2. Inheritance Hierarchy & Interfaces

```java
public class ArrayBlockingQueue<E> extends AbstractQueue<E>
    implements BlockingQueue<E>, java.io.Serializable
```
Hỗ trợ Hàng đợi Chặn nghẽn. Có Size CỨNG (Bounded), không thể nở rộng.

## 3. Internal Data Structure & Memory Analysis

Để làm cho Mảng thẳng biến thành Mảng vòng (Circular Array), nó có 2 con trỏ chạy đuổi nhau:

```java
// Mảng vật lý Flat
final Object[] items;

// Con trỏ chọc vào ô sẽ BỐC HÀNG (Take)
int takeIndex;
// Con trỏ chọc vào ô sẽ NHÉT HÀNG (Put)
int putIndex;
// Tổng số Data
int count;

// Khóa Trấn Phái DUY NHẤT chặn cả Đọc lẫn Ghi
final ReentrantLock lock;
// 2 Công tắc Ngủ Đông
private final Condition notEmpty;
private final Condition notFull;
```

**Memory Layout:**
Nếu khai báo Capacity 100. Nó tạo sẵn mảng 100 ô tốn `100 * 8 bytes`. Rất tiết kiệm.
Điều tuyệt vời là khi `putIndex` chạy tới kịch ô cuối cùng `99`, nó sẽ reset vòng về ô `0` để nhét đè lên lỗ hổng cũ. (Đương nhiên ô `0` đã bị `takeIndex` ăn mất nên rỗng). Hai con trỏ chạy đuổi nhau vòng tròn bất tận. Chống phân mảnh RAM.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Kích thước Bắt Buộc
- **`new ArrayBlockingQueue<>(int capacity)`**
  - BẮT BUỘC phải truyền số Size. Cấm tạo rỗng vô hạn. Nếu truyền quá to (Tỷ ô), Crash RAM tức khắc.

### 4.2. Khởi tạo Khóa Công Bằng (Fair Lock)
- **`new ArrayBlockingQueue<>(int capacity, boolean fair)`**
  - Mặc định là `false` (Bạo chúa chen lấn). Nếu set `true`: Các luồng CPU đang Đứng Chờ Hàng sẽ được sắp xếp Xếp Hàng theo Lịch Sử. Đứa nào đợi lâu nhất được Ăn Hàng trước. Đánh đổi lại Tốc độ tụt dốc kinh dị (Tụt 10-100 lần) vì HĐH phải phân xử.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Tất cả các hàm đều bị bóp nghẹt chung 1 Ổ Khóa Toàn Cục.

### 5.1. Nhóm Hàm Ghi Hàng Có Khóa

#### 🔥 Deep Dive: `void put(E e)`
- **Signature:** `public void put(E e) throws InterruptedException`
- **Purpose:** Nhét bằng được hàng vào rổ. Nếu Rổ kịch trần, Luồng đi ngủ đợi người khác bốc bớt.
- **Parameters:** `e` (CẤM null).
- **Return Value:** `void`.
- **Exceptions:** `InterruptedException`.
- **Time Complexity:** **O(1)**.
- **Space Complexity:** O(1).
- **Memory Impact:** KHÔNG SINH RÁC.
- **Thread Safety:** CÓ. Bằng Khóa `ReentrantLock`.
- **Execution Flow:** 
  1. `lock.lockInterruptibly();` Cầm ổ khóa (Thằng take cũng phải đứng nhìn).
  2. Vòng lặp: `while (count == items.length)` ➔ Lệnh `notFull.await()`.
     (Phải dùng Vòng Lặp while vì Spurious Wakeup - Hệ Điều Hành đánh thức dậy bậy bạ).
  3. Khi có chỗ trống, thực thi `enqueue(e)`.
  4. Đặt `items[putIndex] = e`.
  5. Tăng `putIndex++`. Nếu bằng length ➔ reset vòng tròn về 0. Tăng `count`.
  6. **Bật công tắc:** `notEmpty.signal()` đánh thức bọn Luồng đói.
  7. `lock.unlock();`
- **Java Code Example:**
  ```java
  BlockingQueue<String> q = new ArrayBlockingQueue<>(1); // Chỉ chứa 1 món
  q.put("Bánh"); // Ăn ngay
  // q.put("Trà"); // Nếu chạy dòng này, CPU Đóng Băng chìm vào giấc ngủ.
  ```

#### 🔥 Deep Dive: `boolean offer(E e)`
- **Signature:** `public boolean offer(E e)`
- **Purpose:** Nhét, nhưng Đầy thì đi về không ngụy biện.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** Lấy Khóa. Kiểm tra `count == length` ➔ Nhả `false`, unlock, đi về. 

---

### 5.2. Nhóm Hàm Bốc Hàng Có Khóa

#### 🔥 Deep Dive: `E take()`
- **Signature:** `public E take() throws InterruptedException`
- **Purpose:** Bốc hàng đến cùng. Rỗng thì Ngủ.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** 
  1. `lock.lockInterruptibly();` (Cướp khóa của bọn put).
  2. Lặp: `while (count == 0)` ➔ Lệnh `notEmpty.await()`. (Chờ Bố Bơm Hàng).
  3. Có hàng ➔ Thực thi `dequeue()`.
  4. Rút `E x = items[takeIndex]`.
  5. Xóa vết tích: `items[takeIndex] = null` (Xóa tham chiếu rác tránh rò rỉ RAM).
  6. Tăng `takeIndex++` vòng tròn. Giảm `count`.
  7. **Bật công tắc:** `notFull.signal()` báo cho Bố Bơm Hàng biết kho vừa hở ra 1 lỗ.
  8. `lock.unlock();`

---

### 5.3. Nhóm Hàm Đặc Biệt

#### 🔥 Deep Dive: `int size()`
- **Signature:** `public int size()`
- **Purpose:** Đếm quân.
- **Return Value:** Biến `count`.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** Khác với List Động phải quét vòng for tốn O(N). Class này có cục biến `int count` được gác cổng bằng Lock tuyệt đối an toàn. Lệnh size() phải cướp Khóa, trả về biến count, rồi Thả Khóa. Chậm do Lock, nhưng O(1).

---

## 6. Internal Mechanism Rules (Điểm Nghẽn Single-Lock)

Cấu trúc Mảng Phẳng này là Kiệt Tác, nhưng nó có 1 Bức Tường (Bottleneck):
Nó dùng **DUY NHẤT 1 CÁI Ổ KHÓA** (Single Lock) dùng chung cho CẢ VIỆC ĐỌC VÀ GHI.
Nếu Thằng Bơm Hàng đang cặm cụi bỏ 1 quả táo vào rổ, nó ôm mẹ cái Ổ Khóa. Thằng Bốc Hàng (Bên kia đầu rổ) phải há mồm Đứng Đợi (Tốn CPU Context Switch). Dù 2 thằng chọt ở 2 đầu rổ không liên quan gì nhau. Đọc và Ghi giẫm chân lên nhau khốc liệt. (Thằng `LinkedBlockingQueue` khắc phục được chuyện này bằng 2 ổ Khóa).

---

## 7. Performance Analysis Rules

| Tiêu chí | ArrayBlockingQueue | LinkedBlockingQueue | ConcurrentLinkedQueue |
|----------|--------------------|---------------------|-----------------------|
| Ổ Khóa (Lock) | **1 Khóa Toàn Cục (Rất Nghẽn)** | 2 Khóa Độc Lập (Đỡ hơn) | Lock-Free CAS (Siêu Tốc) |
| Garbage (Rác) | **Không Có Rác (Zero GC)** | Bão Rác Node | Bão Rác Tsunami |
| Chiều Dài (Size)| **Cứng Ngắc (Bounded)** | Mềm Dẻo | Vô Tận |

**Kết luận:** Xài khi Số lượng Hàng đợi Cần Hạn Chế Cứng (VD Thread Pool Max đụng trần) để chống Nổ Memory, và không muốn Hành Hạ Garbage Collector.

---

## 8. Version Evolution Rules
- **JDK 1.5:** Kiến trúc nền tảng cho Java ThreadPool (Ví dụ ArrayBlockingQueue thường được gắn vào `ThreadPoolExecutor` để cản lượng Request HTTP ồ ạt, chối từ khéo khách hàng tránh vỡ Server).

---

## 9. Interview Questions

**1. [Deep] Tại sao `ArrayBlockingQueue` lại chỉ dùng 1 Ổ Khóa (`ReentrantLock`) cho cả Put và Take, trong khi `LinkedBlockingQueue` lại tách làm 2 Khóa?**
- **Mục đích của câu hỏi:** Trắc nghiệm thấu hiểu Cấu trúc vật lý của RAM.
- **Giải thích / Trả lời:** Trong mảng thẳng `Array`, tất cả Data nằm chết dí 1 cục trên bộ nhớ liền kề. Việc thao tác Put và Take đều cắn chung vào cùng 1 mảng dữ liệu, cùng tăng giảm chung 1 biến đếm `count`. Nếu tách ra 2 khóa, rủi ro sập cấu trúc khi Đọc/Ghi gần chạm nhau là rất cao. Còn `Linked`, mỗi dữ liệu là 1 Cái Node rời rạc vất lăn lóc trên Heap. Đọc túm đầu Head, Ghi túm đầu Tail, chả liên quan gì đến nhau nên có thể an tâm đập ra làm 2 Ổ Khóa độc lập tăng thông lượng (Throughput) lên gấp đôi.

**2. [System Design] Khi khởi tạo `ArrayBlockingQueue(100)`, biến `takeIndex` và `putIndex` đuổi nhau chạy ra kịch biên 99. Chuyện gì xảy ra tiếp theo? Có cần phải Shift (kéo) mảng lùi về 0 không?**
- **Mục đích của câu hỏi:** Cơ chế Circular Buffer (Băng chuyền vòng).
- **Giải thích / Trả lời:** KHÔNG hề có Shift Mảng O(N). Nó xài thuật toán Băng Chuyền. Nếu `putIndex == 100`, nó reset biến đó về thẳng số `0` bằng code cứng. Lúc này nó quay về đầu mảng nhét đè lên ô cũ (Vì ô cũ đã bị thằng `takeIndex` bốc lấy mất xác rồi nên trống không). Do đó hiệu năng chèn luôn luôn là Tĩnh O(1).

**3. [Troubleshooting] Thread Bốc Hàng đang gọi lệnh `Condition.await()` bị ngủ đông do rỗng hàng. HĐH bỗng dưng báo lỗi đánh thức giả (Spurious Wakeup). Thread đó làm gì? Bốc thẳng null về à?**
- **Mục đích của câu hỏi:** Tại sao dùng `while` chờ khóa.
- **Giải thích / Trả lời:** Chắc chắn Không có chuyện báo Null. Mã nguồn của hàm `take()` bao bọc lệnh Ngủ Đông bằng vòng lặp **`while (count == 0)`**. Nếu HĐH lỡ tay gọi nó dậy, vòng lặp `while` thức giấc, nó kiểm tra lại biến đếm, thấy Rổ vẫn Trống (Vẫn == 0), nó Lập Tức Bắt Thread Đó Quay Về Cơn Ngủ Đông tiếp tục. Chống bug hoàn hảo.

**4. [Basic] Bạn có được truyền `null` vào trong mảng này không?**
- **Mục đích của câu hỏi:** Trắc nghiệm API.
- **Giải thích / Trả lời:** TUYỆT ĐỐI KHÔNG. Ngoại lệ NullPointerException. Gói `java.util.concurrent` dị ứng với Null vì Null dùng làm "Cờ Báo Hiệu Đứt Xích" hoặc Báo Lỗi Rỗng cho lệnh `poll(timeout)`. Nhét mập mờ vào hỏng hết trạng thái Đợi.

**5. [System Design] Có nên cấu hình Constructor Fair Lock (`new ArrayBlockingQueue<>(10, true)`) để đảm bảo không thread nào bị nhịn đói không?**
- **Mục đích của câu hỏi:** Đánh giá Trade-off công bằng vs Hiệu năng.
- **Giải thích / Trả lời:** Gần Như 99% Không Bao Giờ Dùng. Fair Lock ép Hệ Điều Hành phải tra Sổ Nam Tào xem luồng nào Gọi Xếp Hàng trước ➔ Phải đánh thức luồng đó dậy cướp Khóa theo đúng số Thứ Tự. Xử lý cái sổ đó gây tắc nghẽn Thảm Họa (Throttling Throughput), hệ thống sụt tốc độ từ 10 đến cả 100 lần so với trò Cướp Bóc Tự Do (Unfair Lock mặc định). Đừng bao giờ làm người Tốt trong Đa luồng nếu cần Tốc độ.

## 10. Exercises

- **Basic:** Tạo ArrayBQ(2). Tạo luồng Nấu Bếp ném 5 gói mì (dùng `put`). In ra Log. Thấy in được chữ Ném Mì 1, 2 xong Đứng Ngắt 10 năm. Sau đó viết luồng Chạy Bàn gọi `take()` 1 lần ở Hàm Main sau 3 giây ngủ. Mì thứ 3 sẽ nhét thành công rớt xuống rổ.
- **Implementation:** Viết hệ thống Rửa Chén Nhà Hàng. Thằng nhặt chén bẩn nhanh hơn thằng Rửa chén. Chén dồn ngập bồn `ArrayBQ(50)`. Thằng Rửa bốc mãi 1 giây 1 cái. Buộc Thằng nhặt chén phải "Block" đứng đợi xả nước nếu bồn ngập tràn chén. 
- **Design:** Viết lại đoạn mã lõi Circular của Mảng vòng. `if(++putIndex == length) putIndex = 0;`. Cảm nhận sức mạnh của Toán Học Vòng Tròn.

## 11. References & Cross References
- **See Also:** [81-BlockingQueue.md](81-BlockingQueue.md), [83-LinkedBlockingQueue.md](83-LinkedBlockingQueue.md).
- **Prerequisites:** [64-ArrayDeque.md](64-ArrayDeque.md), [150-ReentrantLock.md](../10-Concurrency-Multithreading/181-ReentrantLock.md).
- **Official Documentation:** [ArrayBlockingQueue Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html).
