```yaml
Difficulty: Advanced
Prerequisites:
  - Queue
  - LinkedList
  - CAS (Compare-And-Swap) Algorithm
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Critical (Xương sống của Hệ thống Message Bus Đa luồng)
Java Version:
  - 1.5
```

# 80 - Hàng Đợi Đa Luồng Không Khóa (ConcurrentLinkedQueue) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi thiết kế Server phục vụ 1 triệu khách hàng cùng lúc nhắn tin (Message Queue). Có 2 trường phái giải quyết xung đột Đa luồng:
1. **Dùng Ổ Khóa (Locking):** Kẻ nào thò tay vào Hàng đợi thì Khóa cửa lại. Bọn khác đứng chờ. (ArrayBlockingQueue làm theo cách này). An toàn nhưng CHẬM CHẠP vì Server bị đơ lúc mở/khóa cửa.
2. **Không Khóa (Lock-Free):** Bỏ luôn cánh cửa. Cứ để 1 triệu thằng cùng nhét tin nhắn vào. Dùng phần cứng CPU phân xử phân thắng bại chớp nhoáng (CAS). Ai chậm tay thì Tự Động Lặp Lại thử nhét lần 2.

`java.util.concurrent.ConcurrentLinkedQueue` là hiện thân vĩ đại nhất của trường phái Thứ 2.
Nó được Doug Lea xây dựng dựa trên thuật toán kinh điển **Michael-Scott (1996)** cho Non-blocking Queue. Nó là Hàng đợi Không Giới Hạn (Unbounded), Tốc độ Vô Địch và Hoàn Toàn Không Khóa.

## 2. Inheritance Hierarchy & Interfaces

```java
public class ConcurrentLinkedQueue<E> extends AbstractQueue<E>
    implements Queue<E>, java.io.Serializable
```
Lưu ý nó chỉ implement `Queue`, nó **KHÔNG BỊ CHẶN (Non-Blocking)**. (Khác với bọn BlockingQueue có phép thuật Đóng băng luồng (Sleep)). Nếu Hàng đợi rỗng, gọi hàm Rút nó sẽ nhả `null` ngay lập tức, chứ không bắt luồng đứng chờ.

## 3. Internal Data Structure & Memory Analysis

```java
// Cấu trúc Dây xích 1 chiều (Singly-Linked List)
private transient volatile Node<E> head;
private transient volatile Node<E> tail;

// Node đặc biệt, Item và Next đều bị Volatile thao túng
private static class Node<E> {
    volatile E item;
    volatile Node<E> next;
}
```

**Memory Layout:**
Rất tốn RAM. Nó đẻ ra Node Rác ngập tràn. Mỗi tin nhắn bắn vào là 1 Cục Node (Object) rớt xuống Memory Heap.
Tuy nhiên, thuật toán CAS của nó thần kỳ ở chỗ: Dây xích có lúc sẽ Đứt Đoạn Lửng Lơ (Luồng A chưa kịp vá xong thì Luồng B đã nhảy vào Đọc). Thuật toán ép buộc Con trỏ `head` và `tail` Cứ Đi Chậm Lại 1 Nhịp (Tức là `tail` không trỏ vào Node cuối cùng, mà trỏ vào Node áp chót). Kỹ thuật "Đi lùi 1 nhịp" này giảm số lần Đụng độ CAS xuống 1 nửa.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Mặc định Rỗng
- **`new ConcurrentLinkedQueue<>()`**
  - *Java Code Example:* `Queue<String> messages = new ConcurrentLinkedQueue<>();`
  - Đẻ ra 1 Cái Nút Rác Dummy (Dummy Node) làm Đầu Cầu: `head = tail = new Node<E>(null)`.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Bí quyết nằm ở vòng lặp `for (;;)` ép CAS cho đến chết.

### 5.1. Nhóm Hàm Nhét Đuôi (Enqueue / Insert)

#### 🔥 Deep Dive: `boolean offer(E e)` (Hoặc `add`)
- **Signature:** `public boolean offer(E e)`
- **Purpose:** Bắn 1 Message vào cuối Hàng Đợi mà không dùng bất kỳ Khóa (Lock) nào.
- **Parameters:** `e` (Message. CẤM TUYỆT ĐỐI NULL).
- **Return Value:** Luôn luôn `true` (Vì nó là Hàng đợi Không Đáy, không bao giờ đầy).
- **Exceptions:** `NullPointerException` (Vì Null được dùng làm Dấu Hiệu Cắt Xích).
- **Time Complexity:** **O(1)**. (Chớp mắt văng vào hàng).
- **Space Complexity:** O(1).
- **Memory Impact:** 1 Object Mới đẻ ra ở Heap. RAM phình to nhanh chóng.
- **Thread Safety:** CÓ. Hoàn hảo. Lock-Free Atomic.
- **Execution Flow:** 
  1. Check Null.
  2. Bọc tin nhắn vào `newNode`.
  3. Tung vòng lặp Tử Thần Vô Tận: `for (Node t = tail, p = t;;)`.
  4. Lấy cái Đầu Bấm của `tail` (Tức là p). Lấy sợi Dây `q = p.next`.
  5. Nếu sợi Dây `q` đang rỗng (Nghĩa là tao đang đứng đúng Vị trí Cuối Cùng thật sự).
     ➔ Nhấn Nút Bấm **CAS(p.next, null, newNode)**. 
     NẾU bấm trượt (Do luồng khác tay nhanh hơn) ➔ Vòng lặp xoay mòng mòng quay lại Bước 4 làm lại.
     NẾU bấm dính (Trúng) ➔ Gắn xong.
  6. Di dời con trỏ `tail` tiến thêm 2 bước (Hop distance = 2).
- **Source Code Analysis:** Chú ý cái Bẫy Hop-Distance. Nó KHÔNG NHÍCH con trỏ Tail mỗi khi add. Nó đợi Add 2 lần nó mới nhích Tail 1 lần. Kỹ năng Hại não này tiết kiệm được 50% CPU chu kỳ cho các phép tính CAS vốn đắt đỏ.
- **Java Code Example:**
  ```java
  Queue<String> inbox = new ConcurrentLinkedQueue<>();
  inbox.offer("Hello Luồng B"); 
  ```

---

### 5.2. Nhóm Hàm Bốc Đầu (Dequeue / Remove)

#### 🔥 Deep Dive: `E poll()` (Hoặc `remove`)
- **Signature:** `public E poll()`
- **Purpose:** Rút Văng Message đứng Đầu Hàng Đợi (Hoàn toàn không khóa).
- **Return Value:** Message, hoặc `null` nếu Hàng Rỗng Vườn Không.
- **Exceptions:** Không (Trừ khi xài remove bị rỗng văng exception).
- **Time Complexity:** **O(1)**.
- **Execution Flow:** 
  1. Vòng lặp vô tận dò Cục `head`.
  2. Lấy ruột `item = head.item`.
  3. Nếu `item != null` (Có hàng) ➔ Nhấn Nút Hủy Diệt **CAS(head.item, item, null)**.
  4. NẾU trúng ➔ Thắng lợi. Nhích `head` lên. Trả về item.
  5. NẾU trượt ➔ Quay vòng lặp tìm cục Head mới để cướp tiếp.
- **Source Code Analysis:** Lại là cái bẫy Hop-Distance = 2. Rút 2 cục Hàng thì con trỏ Head mới lết tới 1 nhịp.

#### 🔥 Deep Dive: `E peek()`
- **Signature:** `public E peek()`
- **Purpose:** Nhìn trộm thằng đầu tiên.
- **Return Value:** Value hoặc `null`.
- **Time Complexity:** O(1).
- **Execution Flow:** Vòng lặp tìm Node đầu không null. Trả về `item`.

---

### 5.3. Nhóm Hàm Bạo Lực Nguy Hiểm (Tuyến Tính)

#### 🔥 Deep Dive: `int size()`
- **Signature:** `public int size()`
- **Purpose:** Đếm quân số.
- **Return Value:** Kích cỡ Hàng Đợi (Đội trần ở Integer.MAX).
- **Time Complexity:** **O(N) - KHỦNG HOẢNG NGU NGỐC**.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** Kết quả trả về Hoàn Toàn Ảo Ma và Sai lệch (Stale/Inaccurate).
- **Execution Flow:** Nó không hề giữ Biến đếm Toàn cục. Nó dùng vòng lặp chạy từ Đầu đến Đuôi sợi xích dài Vạn Lý Trường Thành để đếm từng cục. Nếu hàng đợi có 1 Triệu cục, CPU cắn cỏ đứng hình đếm.
- **Source Code Analysis:** Chống chỉ định dùng trong vòng lặp Game Loop. Muốn check rỗng, DÙNG `isEmpty()` (Nó chỉ thò tay tóm Head, cực nhanh O(1)).
- **Java Code Example:**
  ```java
  // Đừng bao giờ Code ngu như vầy
  if (q.size() > 0) { ... }
  // Viết chuẩn vàng:
  if (!q.isEmpty()) { ... }
  ```

---

## 6. Internal Mechanism Rules (Sự cố Thắt Cổ Chai GC)

Cấu trúc `ConcurrentLinkedQueue` Bắn Tin nhắn rất sướng, tốc độ vô địch thiên hạ.
Nhưng cái Hố Đen Lỗ Hổng lớn nhất của nó là: **GARBAGE COLLECTOR (GC)**.
Mỗi vòng `offer()` là nó Bơm ra 1 cục RAM (Object Node). Máy chủ bắn 100.000 tin nhắn mỗi giây ➔ Bơm 100.000 rác thải. Nếu Máy chủ xử lý Đọc (Poll) chậm hơn tốc độ Bơm (Offer) ➔ Vỡ đập RAM (OutOfMemoryError) vì đây là Hàng đợi Không Giới Hạn, nó cứ nuốt mãi nuốt mãi cho đến khi HĐH treo máy.

---

## 7. Performance Analysis Rules

| Tiêu chí | ConcurrentLinkedQueue | ArrayBlockingQueue | LinkedBlockingQueue |
|----------|-----------------------|--------------------|---------------------|
| Khóa Luồng | **LOCK-FREE (Tuyệt Vời)** | Lock Cứng Toàn Cục | Lock Chia Đôi (2 Khóa) |
| Chặn Nghẽn (Blocking) | Không Bao Giờ | Có (Đóng Băng Ngủ) | Có |
| RAM | Vỡ Đập Sinh Rác Ngập Tràn | Gọn Gàng (Mảng phẳng) | Rác nhưng khống chế Size|
| Tốc độ Max Ping | **Vô Đối Thiên Hạ** | Trung Bình | Khá Nhanh |

---

## 8. Version Evolution Rules
- **JDK 1.5:** Lên kệ. Mở ra con đường thiết kế thuật toán Non-blocking cho Java.

---

## 9. Interview Questions

**1. [Deep] Cấu trúc ConcurrentLinkedQueue dùng thuật toán gì để đảm bảo Lock-Free (Không Khóa)? Tại sao nó ưu việt hơn Synchronized?**
- **Mục đích của câu hỏi:** Trắc nghiệm Hardware-level synchronization.
- **Giải thích / Trả lời:** Nó dùng Lệnh Vi Xử Lý **CAS (Compare-And-Swap)** kết hợp với từ khóa `volatile`. Ví dụ khi 2 luồng cùng nhét tin nhắn ở đuôi, cả 2 sẽ chạy lệnh CAS so sánh xem Cái Đuôi có trống hay không. Thằng CPU xử lý thằng A trước, móc nối thành công. Thằng B CPU xử lý sau 1 nano giây, báo Trượt (Fail). Thay vì đập đầu ném văng Lỗi hoặc Block luồng B đi ngủ, luồng B chỉ đơn giản xoay lại Vòng Lặp Vô Tận (Spin-loop), tóm lấy cái Đuôi Mới và bấm CAS lại. Cơ chế này giúp Hệ điều hành không tốn chi phí Chuyển Ngữ Cảnh (Context Switch) do Thread đi ngủ và thức dậy, đẩy FPS và Throughput lên mức cao nhất.

**2. [System Design] Có nên dùng hàm `size()` của Hàng đợi này không? Tại sao?**
- **Mục đích của câu hỏi:** Trắc nghiệm API Bẫy Hiệu Năng.
- **Giải thích / Trả lời:** TUYỆT ĐỐI CẤM SỬ DỤNG LÀM ĐIỀU KIỆN LOGIC. Thứ nhất, độ phức tạp của nó là O(N), đếm quét từ đầu đến cuối rát cả CPU. Thứ hai, con số trả về Vô Nghĩa. Lúc nó vừa quét xong báo có 100 thằng, thì ở đuôi luồng khác đã băm vào 50 thằng mới rồi. Dùng `isEmpty()` để kiểm tra rỗng thay vì đếm size.

**3. [Troubleshooting] Ứng dụng Server chat có hàng triệu tin nhắn dồn ứ, tự nhiên Crash sụp đổ văng `OutOfMemoryError`. Tại sao ConcurrentLinkedQueue lại gây ra tội ác này?**
- **Mục đích của câu hỏi:** Vấn đề Hàng đợi Unbounded.
- **Giải thích / Trả lời:** Class này là Hàng Đợi KHÔNG BIÊN GIỚI (Unbounded Queue). Nó cho phép chèn vô tận cho tới cạn kiệt RAM vật lý. Nếu bộ phận (Consumer) đọc tin nhắn để xử lý bị Bị Đơ Chậm (Vd gọi API chậm mất 1s), trong khi đó luồng Producer xả tin nhắn 10.000 tin/giây. Mảng Queue sẽ nở phình to, sinh hàng tỷ Node Rác, bóp nghẹt Heap Space và văng OutOfMemory. Giải pháp: Phải đổi sang dùng `ArrayBlockingQueue(1000)` để nó Bóp Nghẹt Họng thằng Gửi, Bắt thằng Gửi Đi Ngủ Chờ nếu đầy quá 1000 tin nhắn.

**4. [Basic] Hàm `poll()` và hàm `take()` khác nhau thế nào trong môi trường Thread?**
- **Mục đích của câu hỏi:** Non-blocking vs Blocking.
- **Giải thích / Trả lời:** Hàm `poll()` thuộc gói Queue trơn. Nó chọc vào nếu Thấy Không Có Hàng ➔ Trả về `null` Đi Về Luôn. Hàm `take()` thuộc gói siêu cấp `BlockingQueue`. Nó chọc vào nếu Không Có Hàng ➔ Cắm Rễ Đứng Đợi (Sleep) Ở Đó cho đến khi có thằng nhét hàng vào mới tỉnh dậy bê đi. Class 80 (ConcurrentLinkedQueue) CHỈ CÓ `poll()`, Không có `take()`.

**5. [Basic] Có được nhét `null` vào hàng đợi này không?**
- **Mục đích của câu hỏi:** Sentinel Value Concept.
- **Giải thích / Trả lời:** Cấm Tiệt (Văng NPE). Thuật toán của Doug Lea lấy giá trị `null` làm tín hiệu Rỗng của Hàng Đợi (Báo hiệu đứt dây chuyền) trong lệnh CAS.

## 10. Exercises

- **Basic:** Tạo `Queue`. Tạo luồng Consumer chạy Vòng lặp Vô Tận lấy `poll()`. In ra và chạy. Khác với BlockingQueue, Vòng lặp của bạn sẽ quay điên cuồng 1 tỷ vòng 1 giây vắt kiệt CPU vì nó trả về null liên tục mà không ngủ. (Anti-pattern).
- **Implementation:** Viết Hệ thống Ghi Log File Đa Luồng (Logger). Hàng chục luồng chèn Dòng Log vào Queue (`offer`). Đúng 1 Luồng Worker chạy Timer 5s/lần, cào hết dữ liệu Queue (Dùng while poll đến hết) rồi ghi phẹt 1 đống bự (Batching) xuống ổ cứng. Rất êm.
- **Design:** Viết Vòng Lặp Spin-Lock mô phỏng lại lõi CAS. 

## 11. References & Cross References
- **See Also:** [81-BlockingQueue.md](81-BlockingQueue.md), [62-Queue.md](62-Queue.md).
- **Prerequisites:** [59-LinkedList.md](59-LinkedList.md).
- **Official Documentation:** [ConcurrentLinkedQueue Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html).
