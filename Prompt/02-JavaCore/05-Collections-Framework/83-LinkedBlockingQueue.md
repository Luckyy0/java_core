```yaml
Difficulty: Advanced
Prerequisites:
  - ArrayBlockingQueue
  - LinkedList
  - ReentrantLock (Two-Lock Algorithm)
  - AtomicInteger
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Critical (Dùng làm Default Queue trong ThreadPool mặc định của Java)
Java Version:
  - 1.5
```

# 83 - Hàng Đợi Nghẽn Liên Kết (LinkedBlockingQueue) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi thiết kế `ArrayBlockingQueue`, người ta vấp phải 1 bức tường cổ chai: Nó xài 1 cái Ổ Khóa duy nhất. Nếu thằng Bơm Hàng đang chèn táo vào, thằng Bốc Hàng bên kia rổ phải Đứng Đợi! Điều này đi ngược lại hoàn toàn với bản chất của Mô hình Hàng Đợi: Cái Đầu và Cái Đuôi của Sợi xích cách rất xa nhau, tại sao phải bóp nghẹt nhau?
**Động lực thiết kế:** `LinkedBlockingQueue` ra đời với kiến trúc **Song Kiếm Hợp Bích (Two-Lock Algorithm)**. Nó chẻ đôi Khóa Toàn Cục thành 2 Khóa: **Khóa Đọc (takeLock)** và **Khóa Ghi (putLock)**. Nhờ đó, Bơm Hàng và Bốc Hàng có thể chạy cật lực song song cùng lúc, tăng Throughput (Lưu lượng thông qua) lên rất nhiều lần so với Array tĩnh.
Sự đánh đổi: Vì nó dùng cấu trúc Node Liên Kết, RAM sẽ sinh Rác (Garbage Node) liên tục.

## 2. Inheritance Hierarchy & Interfaces

```java
public class LinkedBlockingQueue<E> extends AbstractQueue<E>
    implements BlockingQueue<E>, java.io.Serializable
```
Mệnh danh là Hàng Đợi Nghẽn Động. Có Size Tùy Biến (Optionally-Bounded).

## 3. Internal Data Structure & Memory Analysis

Kiến trúc đỉnh cao nhất gói java.util.concurrent là phân tách Ổ Khóa (Lock Stripping / Two Locks).

```java
// Sợi dây xích đơn chiều
static class Node<E> {
    E item;
    Node<E> next;
}
transient Node<E> head; // Điểm bắt đầu Bốc Hàng
private transient Node<E> last; // Điểm cuối Bơm Hàng

// BÍ MẬT 2 Ổ KHÓA CÔ LẬP
private final ReentrantLock takeLock = new ReentrantLock();
private final Condition notEmpty = takeLock.newCondition();

private final ReentrantLock putLock = new ReentrantLock();
private final Condition notFull = putLock.newCondition();

// Bộ đếm Không Khóa (Lock-Free Counter)
private final AtomicInteger count = new AtomicInteger();
```

**Memory Layout:**
Kích thước RAM vô tận. Một Đầu Cầu tên `head` chuyên phục vụ thằng Take. Một Đuôi tên `last` phục vụ thằng Put. Đi kèm là cái Rổ Rác khổng lồ trên Memory Heap vì mỗi Lần Nhét Hàng là 1 Cục Object Node mới đẻ ra.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Bẫy Chết Người (Vô Cực)
- **`new LinkedBlockingQueue<>()`**
  - CỰC KỲ NGUY HIỂM. Nếu không điền Size, nó tự gán `capacity = Integer.MAX_VALUE` (Hơn 2 tỷ phần tử). Server bắn Data vô hạn vỡ Memory chết. Executors.newFixedThreadPool Mặc Định dùng hàm này, gây hận thù rất nhiều.

### 4.2. Khởi tạo Kích thước Cứng (Chuẩn Vàng)
- **`new LinkedBlockingQueue<>(int capacity)`**
  - Luôn luôn, phải khai báo trần nhà chặn Request. `new LinkedBlockingQueue<>(1000)`.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Thấy rõ sự độc lập của Put và Take.

### 5.1. Nhóm Hàm Bơm Hàng Khóa Đuôi

#### 🔥 Deep Dive: `void put(E e)`
- **Signature:** `public void put(E e) throws InterruptedException`
- **Purpose:** Buộc 1 Cục Data vào Đuôi. Nếu kịch trần Capacity ➔ Ngủ Chờ.
- **Exceptions:** NPE. InterruptedException.
- **Time Complexity:** **O(1)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Sinh Cục Node Mới ở Heap.
- **Thread Safety:** CÓ. Bằng `putLock`.
- **Execution Flow:** 
  1. Ép Data vào `Node(e)`.
  2. Bắt lấy Khóa Ghi: `putLock.lockInterruptibly();` (TUYỆT ĐỐI KHÔNG CHẠM ĐẾN TAKE_LOCK, Thằng Read Mặc Kệ Chạy Lướt Gió).
  3. Lặp Vòng: `while (count.get() == capacity)` ➔ Đầy quá, `notFull.await()`.
  4. Nối Đuôi: `enqueue(node);` (last.next = node).
  5. **Tăng đếm Nguyên Tử:** `int c = count.getAndIncrement();`
  6. Nếu Tăng xong mà thấy vẫn còn chỗ Rỗng (c+1 < capacity) ➔ Signal Cứu bồ cho các thằng Put Đang Ngủ Thức Dậy nhét phụ.
  7. Lệnh Thả Khóa: `putLock.unlock()`.
  8. **Cú Twist Xuyên Không:** Nếu `c == 0` (Nghĩa là trước khi mình nhét thằng này vô, Quầy Đang Trống Bốc). Lập tức Mình thò tay Cướp cờ TakeLock, chạy lệnh `signalNotEmpty()` để Đánh Thức mấy Thằng Đọc Cứt đang đi ngủ dậy ăn Mì.

#### 🔥 Deep Dive: `boolean offer(E e)`
- **Signature:** `public boolean offer(E e)`
- **Purpose:** Nhét thử, Nếu chật nhả false. KHÔNG NGỦ.
- **Execution Flow:** Gọi cướp Khóa, check count, xả node, thả khóa. Không ngủ đông await.

---

### 5.2. Nhóm Hàm Bốc Hàng Khóa Đầu

#### 🔥 Deep Dive: `E take()`
- **Signature:** `public E take() throws InterruptedException`
- **Purpose:** Tháo Khớp Nối cục Data ở Đầu xích mang về ăn. Nếu Đứt xích rỗng ruột ➔ Ngủ.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** 
  1. Cướp Khóa Đọc: `takeLock.lockInterruptibly();`
  2. Lặp Vòng: `while (count.get() == 0)` ➔ Trống không, `notEmpty.await()`.
  3. Bốc Xích Cổ Tích: Rút `head.next`. (Nhả ruột item ra, Dọn dẹp con trỏ rác báo hiệu HĐH vứt Node cũ đi).
  4. Ép head nhảy lên 1 khúc.
  5. **Trừ đếm Nguyên Tử:** `int c = count.getAndDecrement();`
  6. Nếu Giảm xong mà rổ vẫn lớn hơn 0 ➔ Đánh thức đồng đội bốc phụ.
  7. Thả Khóa: `takeLock.unlock()`.
  8. **Cú Twist:** Nếu `c == capacity` (Tức là trước khi lấy tô mì này ra, Quầy Đang Bị Chật Kín kịch khung). Lập tức Lấy khóa Phụ, Đánh thức mấy thằng Chờ Nhét đang ngủ dậy.

---

### 5.3. Nhóm Hàm Bộ Đếm (Không Bị Treo)

#### 🔥 Deep Dive: `int size()`
- **Signature:** `public int size()`
- **Purpose:** Đếm quân.
- **Return Value:** Biến `count.get()`.
- **Time Complexity:** **O(1)**. Không hề quét Vòng Lặp.
- **Execution Flow:** Cực kỳ lanh lợi. Nhờ việc đếm số bằng cục pin Nguyên Tử Sinh Học `AtomicInteger`. Hàm `size()` Không Thèm cướp bất cứ Ổ Khóa nào cả. Nó chọc thẳng vào RAM lấy con số nhả ra O(1). Khác biệt to lớn so với ArrayBlockingQueue.

---

## 6. Internal Mechanism Rules (Trí Khôn AtomicInteger)

Trong cấu trúc Băng chuyền 1 Ổ Khóa của Mảng. Biến Đếm `count` là số Integer Cùi Bắp. Tại sao? Vì Lõi Hệ Thống được bao bọc bởi 1 Tầng Tường Thành Khóa Độc Quyền.
Còn Sợi Xích Phân Cực Này thì Khác. Nó xài 2 Tường Thành 2 Bức Tường Lửa (PutLock và TakeLock). Khóa Ai Nấy Giữ. Nhưng 2 Thằng Lại Bóp Cổ Chung Một Biến `Count`.
Do đó, BẮT BUỘC Biến Count đó phải có Sức Công Phá Đa Luồng Độc Lập tự thân nó. Doug Lea trang bị vũ khí hạt nhân `AtomicInteger` cho nó. Cả Bơm lẫn Bốc nhảy vào ép xung Cộng/Trừ biến này bằng lệnh CAS (Lock-Free) mà đách cần Đóng Khóa Mẹ (Mẹ Khóa). Góp phần nâng cao thông lượng lên một Đỉnh Tầng Khác.

---

## 7. Performance Analysis Rules

| Tiêu chí | LinkedBlockingQueue | ArrayBlockingQueue |
|----------|---------------------|--------------------|
| Khóa (Locks) | **2 Ổ (PutLock & TakeLock)** | 1 Ổ Duy Nhất (Chặn lẫn nhau) |
| Throughput (Độ Ùn Tắc)| **Cao ngất ngưỡng (Luồng Chạy Song Song)** | Thấp hơn (Luồng Nghẽn Chờ) |
| Allocation (Rác Node) | **Tốn Siêu Nhiều Tài Nguyên Đẻ Node/Hủy Node GC**| Không Hề Rụng Rác |
| Size Bộ Đếm | **Atomic Lanh Lẹ O(1)** | Lock Chặn Bịt Mồm O(1) |

---

## 8. Version Evolution Rules
- **JDK 1.5:** Chào sân. Lập tức trở thành công cụ đắc lực nhất làm Default Queue cho `Executors.newFixedThreadPool`. Góp phần xây dựng khái niệm Asynchronous Web Server hùng mạnh.

---

## 9. Interview Questions

**1. [Deep] Tại sao `LinkedBlockingQueue` lại có hiệu suất Concurrency (Throughput) cao hơn `ArrayBlockingQueue` trong kịch bản hệ thống Tương tác Cân Bằng (Số Luồng Bốc Bằng Luồng Bơm)?**
- **Mục đích của câu hỏi:** Trắc nghiệm Thiết Kế Two-Lock Queue.
- **Giải thích / Trả lời:** Trái tim của vấn đề là Sự Cách Ly Vật Lý (Physical Separation). Khi bạn Nhét phần tử vào Đuôi Sợi Xích. Bạn chả đụng chạm mẹ gì đến Cục Đầu Xích. Vì thế, Linked băm khóa ra làm 2 (PutLock chặn Thằng Nhét, TakeLock chặn Thằng Lấy). Thằng Lấy Cứ Lấy, Thằng Nhét Cứ Nhét. Xảy ra đồng thời song song trong Không Gian Thời Gian (Concurrently). Bọn nó chỉ "vấp" nhau duy nhất tại cái Cục Đếm `AtomicInteger` (Tốn vài nano giây CAS lock-free). Do đó, Hiệu Năng Tổng Lượng lớn hơn rất nhiều so với Tranh Cướp 1 cái Khóa Cục Mịch của ArrayBQ.
- **Sai lầm hay gặp (Điểm trừ):** Không nhắc đến Từ Khóa "2 Lock Độc Lập".

**2. [System Design] Có công ty dính 1 Bug Thảm Họa Tắt Nghẽn: `Executors.newFixedThreadPool(10)` bị đầy ngập RAM, Server đứng đơ 100% rớt mạng khi có quá nhiều Request bắn vào. Tại sao?**
- **Mục đích của câu hỏi:** Lỗi Unbounded Queue kinh điển.
- **Giải thích / Trả lời:** Hàm factory có sẵn `newFixedThreadPool` của JDK cấu tạo Lỗi Thời. Nó giấu đi cái Bụng bự chứa Task bằng mã ngầm tạo `new LinkedBlockingQueue<>()` (Không truyền Size). Khởi tạo Mặc định này sẽ ban cho nó Sức Chứa Bụng Đại Cát = `Integer.MAX_VALUE` (Hơn 2 tỷ cục Hàng). Hàng ngàn Request xối xả đè vào, Bụng nó Nở Ra đẻ ra hàng triệu Object Task đè ngộp RAM máy chủ dẫn đến vỡ Đập OutOfMemoryError. Cách khắc phục: BẮT BUỘC PHẢI KHỞI TẠO TAY bằng hàm `ThreadPoolExecutor`, truyền vào Tham Số `new LinkedBlockingQueue<>(1000)` (Giới hạn 1000 task cứng). Đứa nào bắn lố, Đá Văng Thẳng Cổ (Reject) để cứu mạng Server.

**3. [Troubleshooting] Nửa đêm Lập Trình Viên phát hiện ra Vòng Xích Node bị Lỗi Thủng rác. Khi Lệnh Tháo Cục Head của LBBQ thực thi. Nó Gán Đầu Head bằng Chữ `head.next = head`. Tại sao không gán Null mà lại bóp cổ tự trỏ vào mình?**
- **Mục đích của câu hỏi:** GC Hacking.
- **Giải thích / Trả lời:** Một mẹo Dọn Rác cực kỳ khét lẹt của Thần Doug Lea. Thay vì Gán Cục Bốc Rác (Self-linked) bằng Null để Dọn rác. Ông Tự cắm vòng Next quay mòng đâm ngược vào chính nó. Kỹ thuật này đánh lừa cái Lõi Iterator. Thằng Trình Vòng Lặp cũ kỹ đang quét dở dang, đến chỗ đó bị Vòng Tuần Hoàn dội ngược (Phát hiện lỗi Xích Bị Tái Sinh) thì nó biết để Nhảy Khỏi Vòng Lặp Trở Lại Đội Hình mới. GC hót rác Cục Loop đó vẫn bình thường.

**4. [Basic] Hàm `size()` của Array Blocking tốn thời gian cướp Khóa, vậy Hàm `size()` của Linked thì sao?**
- **Mục đích của câu hỏi:** Biến đếm Lock-free.
- **Giải thích / Trả lời:** Hoàn toàn Tự Do không cướp Khóa ai. Do nó xài `AtomicInteger.get()`, chỉ tốn 1 Chu Kỳ Lệnh Máy Tính. Gọi thoái mái.

**5. [System Design] Điểm Dở Nhất của Thằng LinkedBQ so với Bọn ArrayBQ là gì?**
- **Mục đích của câu hỏi:** Trade-off Đổi Trác.
- **Giải thích / Trả lời:** Cơn Bão Garbage Node. Cứ 1 Dòng Tin Nhắn Lọt Vào Bụng là Máy Tính phải Mở Bụng Đóng Khuôn 1 Cục Object tên là Node ném Lăn Lóc Lên Heap RAM. Nó xé nát Bảng Đồ RAM Đơn Mạch (Fragmentation) làm CPU Cache Hit Bắn trượt. Đổi lại Throughput, Mất Tốc Độ Xử Lý Tĩnh.

## 10. Exercises

- **Basic:** Tạo LinkedBQ (Giới hạn 10 cục). Tạo luồng xả 20 số ngẫu nhiên. Code in log "Bắn Số". Bạn sẽ ngắm nhìn Vẻ Đẹp Của Hệ Thống Dừng Màn Hình Ngủ Đông khi xả đến Cục 11. Sau đó Code luồng Bốc Mì Timer 2 giây bốc 1 Số ra. Ngắm nhìn Cục 11 Nhảy Lọt Rổ Hoàn Hảo.
- **Implementation:** Code Lò Sản Xuất Phim Đa Luồng Đọc Đĩa. 1 Luồng Render Video File Quét Liên Tục File Mới Đẩy Tên vào Hàng Đợi (Put). Hàng Chục Luồng Xử Lý (Workers) chờ Ngủ (Take). Một Thằng Worker bốc Tên đó đem đi Cắt Phim (Nặng). Trải đều Năng lượng cho máy Máy trạm khủng khiếp.
- **Refactoring:** Quét Mọi Dự Án Code Cũ. Rà Soát có Dòng Chữ `Executors.newFixedThreadPool()` hay `newCachedThreadPool()` hay không. Thay Máu Bằng Hàm Core `ThreadPoolExecutor` cấu hình `LinkedBlockingQueue(Size)` Đàng hoàng chống OOM.

## 11. References & Cross References
- **See Also:** [81-BlockingQueue.md](81-BlockingQueue.md), [82-ArrayBlockingQueue.md](82-ArrayBlockingQueue.md).
- **Prerequisites:** [150-ReentrantLock.md](150-ReentrantLock.md), [183-AtomicInteger.md](183-AtomicInteger.md).
- **Official Documentation:** [LinkedBlockingQueue Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/LinkedBlockingQueue.html).
