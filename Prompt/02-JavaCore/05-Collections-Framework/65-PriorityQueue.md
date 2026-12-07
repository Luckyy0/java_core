```yaml
Difficulty: Advanced
Prerequisites:
  - Queue
  - Min-Heap / Max-Heap Algorithm
  - Comparable & Comparator
Estimated Reading Time: 60 min
Estimated Practice Time: 90 min
Interview Frequency: High (Đặc biệt cho mảng Thuật toán Top-K)
Production Importance: High
Java Version:
  - 1.5
```

# 65 - Hàng Đợi Ưu Tiên (PriorityQueue) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.PriorityQueue` là một ngoại lệ đi ngược lại hoàn toàn quy luật FIFO của Hàng đợi thông thường.
**Động lực thiết kế:** Xã hội không phải lúc nào cũng công bằng. Trong bệnh viện, bệnh nhân cấp cứu (Ưu tiên cao) sẽ được gọi khám trước, dù họ đến sau. Trong Hệ điều hành, các Tiến trình quan trọng (System Process) sẽ được cấp CPU trước.
Để giải quyết bài toán "Kẻ mạnh nhất (hoặc VIP nhất) luôn phải nổi lên đầu", `PriorityQueue` ra đời. Bất kể bạn nhét dữ liệu vào theo thứ tự lộn xộn nào, nó luôn đảm bảo **Phần tử Ưu Tiên Cao Nhất sẽ luôn nằm ở Đầu Hàng Đợi (Đỉnh chóp)**.

## 2. Inheritance Hierarchy & Interfaces

```java
public class PriorityQueue<E> extends AbstractQueue<E>
    implements java.io.Serializable
```
Mặc dù logic của nó là Sắp xếp, nhưng nó KHÔNG implement interface `SortedSet`. Nó thuần túy là một `Queue`.

## 3. Internal Data Structure & Memory Analysis

Kiến trúc bên trong của nó vô cùng tinh diệu. Nó KHÔNG SỬ DỤNG cấu trúc Node Cây cồng kềnh (Như TreeMap). Nó sử dụng **Mảng Phẳng (Flat Array)** để mô phỏng một **Cây Nhị Phân Hoàn Hảo (Balanced Binary Heap)**.

```java
// Mảng vật lý dẹt, chứa dữ liệu
transient Object[] queue; 
// Số lượng phần tử hiện tại
private int size = 0;
// Bộ quy tắc phân biệt VIP
private final Comparator<? super E> comparator;
```

**Memory Layout (Phép Màu Toán Học Không Gian):**
100% dữ liệu nằm thẳng đuột trên mảng Object[].
Làm sao Mảng phẳng lại biến thành Cây? Kỹ sư JDK dùng Toán Học:
Nếu một Node đứng ở vị trí mảng `k` (vd `k = 2`):
- Thằng Con Trái của nó nằm ở: `2 * k + 1` (index 5)
- Thằng Con Phải của nó nằm ở: `2 * k + 2` (index 6)
- Thằng Bố của nó nằm ở: `(k - 1) / 2` (index 0)
👉 Tốc độ truy xuất Bố-Con cực bốc, hoàn toàn không sinh rác (No Garbage Collection overhead) vì không đẻ ra các Object Node lặt vặt.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

Sinh tử kiện: PriorityQueue bắt buộc phải so sánh được (Comparable). Nếu ném Class tự định nghĩa mà không dạy nó cách so sánh, nó sẽ văng `ClassCastException`.

### 4.1. Khởi tạo mặc định (Min-Heap)
- **`new PriorityQueue<>()`**
  - *Java Code Example:* `Queue<Integer> pq = new PriorityQueue<>();`
  - Khởi tạo mảng `queue` với capacity mặc định = **11**. 
  - Mặc định nó cấu hình thành Cây **Min-Heap**. Thằng Bé Nhất sẽ nổi lên Đỉnh. Rút ra trước. (1, 2, 3, 10).

### 4.2. Khởi tạo cấu hình Custom (Max-Heap)
- **`new PriorityQueue<>(int initialCapacity, Comparator<? super E> comparator)`**
  - *Java Code Example:* `Queue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());`
  - Nếu truyền Comparator Đảo Ngược. Nó sẽ lật ngược thế cờ thành Cây **Max-Heap**. Thằng To Nhất (VIP nhất) sẽ nổi lên Đỉnh.

### 4.3. Khởi tạo từ Collection Cũ (O(N) Tuyệt kỹ)
- **`new PriorityQueue<>(Collection<? extends E> c)`**
  - Khởi tạo và Bốc Data từ mảng cũ sang. Thay vì `add()` lẻ tẻ tốn O(N log N). Lõi JDK kích hoạt hàm `heapify()` dựng Cây cái rụp trong đúng **O(N)**. Siêu tối ưu.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Chú tâm đặc biệt vào `siftUp` và `siftDown`.

### 5.1. Nhóm Hàm Thêm (Insert - Trồi Lên)

#### 🔥 Deep Dive: `boolean offer(E e)` (Và `add(e)`)
- **Signature:** `public boolean offer(E e)`
- **Purpose:** Nhét một người vào hàng. Khởi động máy xúc đưa người đó vào đúng vị trí VIP.
- **Parameters:** `e` (Phần tử. CẤM NULL).
- **Return Value:** `true`.
- **Exceptions:** `NullPointerException` nếu truyền null. `ClassCastException` nếu Object không Comparable.
- **Time Complexity:** **O(log N)**. Phải trèo dọc theo chiều cao Cây. O(N) khi phải dãn mảng.
- **Space Complexity:** O(1) hoặc O(N).
- **Memory Impact:** Tăng size. Có thể tạo mảng mới `Arrays.copyOf`. Tăng `modCount`.
- **Thread Safety:** KHÔNG. Cạnh tranh sẽ xé nát cấu trúc Cây.
- **Execution Flow:** 
  1. Kiểm tra null. Dãn mảng nếu đầy.
  2. NẾU rỗng ➔ Gắn thẳng vào Đỉnh `queue[0] = e`.
  3. NẾU CÓ NGƯỜI ➔ Kích hoạt thuật toán **`siftUp(size, e)`** (Lọc ngược lên).
- **Source Code Analysis:**
  **Thuật toán `siftUp` (Sàng Lọc Trồi Lên):** Nó thả phần tử mới vào tận cùng Đáy Cây (Ví dụ mảng có 10 người, thả vào ô 10).
  Sau đó, nó so sánh phần tử mới này với Thằng Bố của nó `(k - 1) >>> 1`. Nếu mới Ưu tiên cao hơn Bố ➔ Đổi chỗ cho Bố (Swap). Cứ trèo ngược lên đỉnh liên tục cho đến khi gặp Bố to hơn thì dừng lại.
- **Java Code Example:**
  ```java
  PriorityQueue<Integer> pq = new PriorityQueue<>();
  pq.offer(10); pq.offer(1); // Số 1 sẽ trồi lên chiếm Đỉnh
  ```

---

### 5.2. Nhóm Hàm Bốc Đỉnh (Remove - Chìm Xuống)

#### 🔥 Deep Dive: `E poll()` (Và `remove()`)
- **Signature:** `public E poll()`
- **Purpose:** Rút văng kẻ đứng đầu Bảng xếp hạng (Nhỏ nhất hoặc Lớn nhất tùy cấu hình) để phục vụ.
- **Parameters:** Không.
- **Return Value:** Kẻ Đứng Đầu mảng `queue[0]`. Trả `null` nếu rỗng.
- **Exceptions:** Không văng lỗi (Khác với `remove()` văng `NoSuchElementException`).
- **Time Complexity:** **O(log N)**. Rút Đỉnh thì dễ O(1), nhưng Sắp Xếp Lại Cây mất O(log N).
- **Space Complexity:** O(1).
- **Memory Impact:** Dọn ô mảng để GC ăn. Tăng modCount.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  1. Cất thằng Đỉnh `queue[0]` ra túi quần để lát return.
  2. Xóa đít: Bốc thẳng thằng đang đứng Bét Đáy mảng `queue[size-1]`.
  3. Quăng thằng Bét Đáy đó Lên Trên Đỉnh `queue[0]`.
  4. Kích hoạt thuật toán **`siftDown(0, x)`** (Lọc Chìm Xuống).
- **Source Code Analysis:** 
  **Thuật toán `siftDown` (Sàng Lọc Chìm Xuống):** Cái thằng Đáy rác rưởi vừa được quăng lên Đỉnh chắc chắn rất yếu kém. Nó bắt đầu so sánh bản thân với 2 thằng Con (Trái và Phải). Thằng con nào Giỏi Hơn ➔ Kéo lên đổi chỗ. Nó cứ tụt dốc đổi chỗ dần cho đến khi an phận dưới đáy bùn lầy. Kết quả: Thằng Giỏi Nhì trong mạng lưới đã leo lên Đỉnh thành công!
- **Java Code Example:**
  ```java
  Integer vip = pq.poll(); // Nhả ra số 1
  ```

---

### 5.3. Nhóm Hàm Xem (Examine)

#### 🔥 Deep Dive: `E peek()` (Và `element()`)
- **Signature:** `public E peek()`
- **Purpose:** Chỉ ngó xem ai là Vua Đỉnh Bảng.
- **Parameters:** Không.
- **Return Value:** Dữ liệu ở `queue[0]`. Hoặc `null` nếu rỗng.
- **Exceptions:** Trả về null.
- **Time Complexity:** **O(1)** hằng số. Vô đối. Chọc phát lấy ngay ô số 0.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** `return (size == 0) ? null : (E) queue[0];`
- **Java Code Example:**
  ```java
  System.out.println(pq.peek());
  ```

---

### 5.4. Nhóm Hàm Bạo Lực (Tìm, Xóa Tùy Chọn)

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Truy sát và xóa một thằng ở GIỮA Cây PriorityQueue.
- **Parameters:** `o` (Đối tượng).
- **Return Value:** `true` nếu bị tiêu diệt.
- **Exceptions:** Không.
- **Time Complexity:** **O(N)**. Nó sinh ra không phải để tìm. Nó phải quét for toàn mảng Array để tìm, tốn O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Xóa Node.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Chạy for lặp. Thấy thì rút cổ. Bốc thằng Cuối cùng lên trám vào lỗ thủng. Tùy lỗ thủng đó nằm ở cành nào mà nó linh hoạt gọi hàm `siftDown` (Lặn xuống) hoặc `siftUp` (Trồi lên) để bảo vệ cấu trúc Cây.
- **Java Code Example:**
  ```java
  pq.remove(10); // Rất chậm, đừng lạm dụng.
  ```

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Kiểm tra xem có người này trong hàng đợi không.
- **Time Complexity:** **O(N)**. Khác với Cây Nhị Phân Tìm Kiếm (BST). Heap Tree KHÔNG HỖ TRỢ tìm kiếm. Thằng Bố chỉ quan tâm Nó mạnh hơn Thằng Con. Chứ Nhánh Trái không hề quy định nhỏ hơn Nhánh Phải. Nó phải rà toàn mảng. Rất chậm.

---

## 6. Internal Mechanism Rules (Thuật Toán Sàng Lọc Heapify)

**Điều Hài Hước Của PriorityQueue:**
Cấu trúc cây Min-Heap đảm bảo thằng Nhỏ Nhất nằm ở vị trí số 0. Thằng Nhỏ Nhì có thể nằm số 1 hoặc 2. Nhưng thằng Nhỏ thứ 3 có thể lọt tót xuống cuối mảng!
👉 Nếu bạn dùng Vòng Lặp Iterator duyệt qua `PriorityQueue`, nó sẽ in ra một đống lộn xộn, **KHÔNG HỀ ĐƯỢC SORT**.
Nó chỉ hứa hẹn duy nhất 1 điều: "Mỗi lần mầy gọi `poll()`, tao sẽ rút cho mầy thằng nhỏ nhất. Còn tao sắp xếp dưới kho ra sao thì kệ tao".
Muốn in ra thứ tự Sorted, bạn PHẢI bọc vòng lặp `while(!pq.isEmpty()) { sout(pq.poll()); }`.

---

## 7. Performance Analysis Rules

| Tiêu chí | PriorityQueue | TreeSet | ArrayDeque |
|----------|---------------|---------|------------|
| Tốc độ Thêm (offer)| **O(log N)** (Cực nhanh) | O(log N) (Chậm hơn vì rác) | O(1) |
| Tốc độ Rút (poll) | **O(log N)** | O(log N) | O(1) |
| Tìm kiếm (contains)| **O(N) Phế vật** | O(log N) Cực đỉnh | O(N) |
| Lấy Đỉnh (peek) | **O(1)** | O(log N) | O(1) |
| Hao phí RAM | **Siêu Nhỏ (Mảng Flat)**| Cực Kì Lớn (Cây Pointer) | Siêu Nhỏ |
| Vòng lặp Iterator | **Lộn xộn không trật tự**| Tăng dần tuyệt đẹp | Giữ thứ tự Thêm |

---

## 8. Version Evolution Rules
- **JDK 1.5:** Doug Lea (Lại là ông ấy) mang PriorityQueue vào ánh sáng. Khép lại kỷ nguyên lập trình viên tự code thuật toán Heap thủ công dài dòng dễ sinh lỗi.
- **JDK 1.8:** Tinh chỉnh cực nhỏ bằng Unsafe cho hiệu năng. Thêm hàm Stream tiện lợi.

---

## 9. Interview Questions

**1. [Deep] Cấu trúc vật lý của PriorityQueue là gì? Tại sao nó không dùng Node có left, right như TreeMap?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến trúc Memory và Toán học của Heap.
- **Giải thích / Trả lời:** Vật lý của PriorityQueue là Mảng Object[] phẳng (Flat Array). Nó không dùng Object Node để tiết kiệm cực lớn lượng RAM tiêu thụ và tăng tốc độ xử lý Cache của CPU. Để điều hướng Cây, nó dùng Công thức Toán Học Tuyệt Tác: Đứng ở Index `i`, Con Trái là `2i+1`, Con Phải là `2i+2`, Bố là `(i-1)/2`.
- **Sai lầm hay gặp (Điểm trừ):** Nói rắng nó dùng Node giống hệt cây Đỏ Đen.
- **Điểm cộng (Bonus):** Đề cập đến thuật ngữ "Complete Binary Tree" (Cây Nhị Phân Hoàn Hảo - Luôn lấp đầy từ trái sang phải, nên ép vào mảng phẳng sẽ không bao giờ có ô trống rác).

**2. [Basic] Vòng lặp `for-each` của PriorityQueue có in ra kết quả sắp xếp tăng dần không?**
- **Mục đích của câu hỏi:** Hiểu lầm cơ bản của Junior.
- **Giải thích / Trả lời:** KHÔNG. Cấu trúc Min-Heap/Max-Heap chỉ đảm bảo Đỉnh mảng (Vị trí 0) là Min/Max. Mọi thứ lặn bên dưới nhánh Trái, nhánh Phải vô cùng lộn xộn. Vòng lặp `for` chạy tuyến tính duyệt mảng sẽ vớt lên một đống hầm bà lằng. Muốn lấy Sorted, phải dùng vòng lặp `poll()`.

**3. [Troubleshooting] Làm sao để bắt PriorityQueue tìm ra thằng To Nhất thay vì thằng Nhỏ Nhất?**
- **Mục đích của câu hỏi:** API Initialization.
- **Giải thích / Trả lời:** Sử dụng Constructor truyền Comparator. Cú pháp: `new PriorityQueue<>(Collections.reverseOrder())`. Nó lập tức lật ngược Min-Heap thành Max-Heap.

**4. [System Design] Bài toán Top-K: Cho 1 File Text 10 Tỷ dòng (Khổng lồ hơn RAM). Làm sao tìm ra 10 Số Lớn Nhất? Có dùng Sort O(N log N) được không?**
- **Mục đích của câu hỏi:** Thuật toán Kỹ sư (Thuật toán vĩ đại nhất của PriorityQueue).
- **Giải thích / Trả lời:** Không thể Sort toàn bộ vì RAM sẽ nổ. Giải pháp Vàng là dùng `PriorityQueue` (Min-Heap) giới hạn sức chứa đúng K (10 phần tử). Thuật toán: Đọc từng dòng. Ném vào Heap. NẾU Heap to hơn K ➔ Rút bỏ Đỉnh (`poll()`). Bí mật nằm ở chỗ Đỉnh của Min-Heap luôn là Thằng Bé Nhất Trong Top 10. Kẻ rớt khỏi vòng Top 10 sẽ liên tục bị đùn lên Đỉnh và bị Hủy diệt. Cuối cùng, 10 thằng sống sót đọng lại chính là 10 Gã Khổng Lồ nhất. Độ phức tạp siêu đẳng O(N log K) thay vì O(N log N). Bộ nhớ tốn đúng O(K) vài Byte RAM.

**5. [Basic] Nếu nhét các String như "Apple", "Banana", "Zebra" vào thì ai trồi lên Đầu?**
- **Mục đích của câu hỏi:** Natural Ordering.
- **Giải thích / Trả lời:** "Apple" nổi lên Đầu. Vì class String định nghĩa Comparable bằng thứ tự Bảng chữ cái. "A" đứng trước "Z".

## 10. Exercises

- **Basic:** Khởi tạo Max-Heap. Nhét 3 giá trị 5, 10, 1. Bốc `poll()` ra lần lượt xem có đúng thứ tự 10 -> 5 -> 1 không. Thử duyệt bằng iterator xem in ra rác không.
- **Implementation:** Giải bài toán Tìm Chữ Lớn Thứ K. (Kth Largest Element). Tạo Min-Heap. Đổ Data vào. Đuổi bớt cho đến khi Heap size = K. Nhả phần tử Đỉnh ra. Đó chính là người Khổng Lồ xếp hạng K.
- **Refactoring:** Cho một class `Task(int priority, String name)`. Hãy Override Comparator truyền vào PriorityQueue sao cho Task nào có priority LỚN HƠN sẽ nổi lên Đỉnh. Code test thử nhét 3 Task.

## 11. References & Cross References
- **See Also:** [64-ArrayDeque.md](64-ArrayDeque.md), [69-TreeSet.md](69-TreeSet.md).
- **Prerequisites:** [62-Queue.md](62-Queue.md), [88-Comparator.md](88-Comparator.md).
- **Official Documentation:** [PriorityQueue Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html).
