```yaml
Difficulty: Advanced
Prerequisites:
  - Deque
  - Bitwise Operations (AND)
Estimated Reading Time: 60 min
Estimated Practice Time: 90 min
Interview Frequency: High
Production Importance: Critical (Sự thay thế hoàn hảo cho Stack)
Java Version:
  - 1.6
```

# 64 - Hàng Đợi Mảng Vòng (ArrayDeque) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.ArrayDeque` là viên ngọc quý của Java Collections. Nó được tạo ra để giải quyết triệt để 2 bài toán:
1. Tiêu diệt sự chậm chạp tồi tệ của class cổ đại `Stack`.
2. Tiêu diệt sự lãng phí RAM sinh rác (Tạo Node) của `LinkedList`.

**Động lực thiết kế:** Sử dụng một **Mảng Phẳng Vòng Tròn (Circular Array)** khép kín. Kết hợp với sức mạnh của Toán tử Bitwise `&` (Siêu cấp tốc) thay vì dùng toán tử chia lấy dư `%` (Chậm chạp). 
ArrayDeque tự hào tuyên bố: "Tao nhanh hơn Stack khi làm LIFO, và tao nhanh hơn LinkedList khi làm FIFO. Tao là Cỗ máy Tuyệt đỉnh của việc chèn rút 2 đầu."

## 2. Inheritance Hierarchy & Interfaces

```java
public class ArrayDeque<E> extends AbstractCollection<E>
    implements Deque<E>, Cloneable, Serializable
```

## 3. Internal Data Structure & Memory Analysis

```java
// Mảng vật lý (Luôn luôn là Lũy Thừa Của 2)
transient Object[] elements;
// Con trỏ chĩa vào Đầu
transient int head;
// Con trỏ chĩa vào Đuôi
transient int tail;
```

**Memory Layout:**
Đây là Mảng Phẳng tinh khiết. KHÔNG có Object Node, KHÔNG có con trỏ next/prev.
1 triệu phần tử trong ArrayDeque chỉ tốn đúng 4MB RAM (Chứa mảng tham chiếu). Trong khi đó LinkedList sẽ tốn khoảng 24MB RAM.
Đặc tính Vòng Tròn: Khi con trỏ `tail` chạy đến cuối mảng (Index 15), nếu nhét thêm, nó sẽ tự động Xoay Vòng quay lại nhét vào Index 0. 

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

Quy tắc sinh tử: Cấu trúc toán học của thuật toán Bitwise yêu cầu kích thước mảng **BẮT BUỘC phải là lũy thừa của 2**.

### 4.1. Khởi tạo rỗng mặc định
- **`new ArrayDeque<>()`**
  - *Java Code Example:* `Deque<String> deck = new ArrayDeque<>();`
  - *Default Values:* Khởi tạo mảng `elements` với 16 ô trống. `head = 0`, `tail = 0`.

### 4.2. Khởi tạo ép kích thước
- **`new ArrayDeque<>(int numElements)`**
  - Dù bạn truyền số 10. Lõi JVM sẽ dùng lệnh Bitwise dịch phải siêu tốc `allocateElements(10)` để đẩy số 10 lên số lũy thừa 2 liền kề là **16**. Truyền 100 sẽ ra **128**.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Sự phi thường của Bitwise AND nằm ở đây.

### 5.1. Nhóm Hàm Thêm (Insert) Đầu / Đuôi

#### 🔥 Deep Dive: `void addFirst(E e)`
- **Signature:** `public void addFirst(E e)`
- **Purpose:** Nhét phần tử vào Đỉnh (Trượt ngược `head` lùi về phía trước).
- **Parameters:** `e` (CẤM null).
- **Return Value:** `void`.
- **Exceptions:** `NullPointerException` nếu truyền null.
- **Time Complexity:** O(1) tinh khiết. Rớt xuống O(N) khi dãn nở.
- **Space Complexity:** O(1) hoặc O(N).
- **Memory Impact:** Tăng phần tử. Nếu mảng đầy ➔ Phải `doubleCapacity()` dãn mảng gấp đôi.
- **Thread Safety:** KHÔNG. Cạnh tranh ghi làm biến `head` bị đè nát.
- **Execution Flow:** Giảm `head` đi 1 đơn vị. NẾU `head` lùi quá vạch 0 (Trở thành -1), nó sẽ cuốn vòng qua vị trí Cuối mảng (VD: 15). Gán giá trị. Nếu `head == tail` ➔ Dãn mảng.
- **Source Code Analysis:** 
  Cú pháp thần thánh để Lùi Vòng Tròn mà không cần dùng hàm `if`:
  `head = (head - 1) & (elements.length - 1)`
  Vì chiều dài là 16. `16 - 1 = 15` (Nhị phân: `01111`). Nếu `head` từ `0` lùi xuống `-1` (`11111`). `-1 & 15` kết quả sẽ xoay cái rụp ra `15`. Bỏ qua hoàn toàn lệnh rẽ nhánh if. Tốc độ CPU Cache đánh kịch trần.
- **Java Code Example:**
  ```java
  ArrayDeque<Integer> dq = new ArrayDeque<>();
  dq.addFirst(10); // Lọt xuống index 15 do lùi xoay vòng
  ```

#### 🔥 Deep Dive: `void addLast(E e)`
- **Signature:** `public void addLast(E e)`
- **Purpose:** Nhét vào Đáy (Đuôi). Tiến `tail` tới 1 bậc.
- **Parameters:** `e` (Cấm null).
- **Return Value:** `void`.
- **Exceptions:** `NullPointerException`.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Tương tự `addFirst`.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Gán `elements[tail] = e`. Tăng `tail` đi 1 bậc. NẾU tiến quá vạch 15, vòng lại 0. Nếu đụng trúng `head` ➔ Dãn mảng.
- **Source Code Analysis:** 
  Cú pháp thần thánh Tiến Vòng Tròn:
  `tail = (tail + 1) & (elements.length - 1)`
- **Java Code Example:**
  ```java
  dq.addLast(99); // Lọt vào index 0
  ```

---

### 5.2. Nhóm Hàm Rút (Remove) Đầu / Đuôi

#### 🔥 Deep Dive: `E pollFirst()`
- **Signature:** `public E pollFirst()`
- **Purpose:** Rút văng phần tử ở Đỉnh (Đầu). Tịnh tiến `head`.
- **Parameters:** Không.
- **Return Value:** Giá trị lấy được. Trả `null` nếu mảng rỗng.
- **Exceptions:** Không văng lỗi.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Gán `null` vào ô trống để GC dọn rác.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Lấy `result = elements[head]`. Nếu bằng `null` ➔ Mảng rỗng, return null. Gán ô đó = `null`. Tịnh tiến `head = (head + 1) & mask`.
- **Source Code Analysis:** Dọn rác thủ công (Gán null) là bắt buộc, nếu không con trỏ mảng Object[] sẽ ghim chặt rác gây Memory Leak.
- **Java Code Example:**
  ```java
  Integer headVal = dq.pollFirst();
  ```

#### 🔥 Deep Dive: `E pollLast()`
- **Signature:** `public E pollLast()`
- **Purpose:** Rút ở Đáy mảng. Lùi `tail`.
- **Parameters:** Không.
- **Return Value:** Trả về Data hoặc `null`.
- **Exceptions:** Không văng lỗi.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Dọn ô nhớ mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Lùi tail: `int t = (tail - 1) & mask`. Lấy data ở `t`. Gán `null` vào `t`. Trả về data.
- **Java Code Example:**
  ```java
  Integer tailVal = dq.pollLast();
  ```

---

### 5.3. Nhóm Hàm Đặc Vụ Hóa Thân Thành STACK

Vì Oracle khai tử class `Stack`. ArrayDeque cung cấp bộ giao thức thay thế chuẩn mức 100%.

#### 🔥 Deep Dive: `void push(E e)`
- **Signature:** `public void push(E e)`
- **Purpose:** Bỏ đồ lên Ngăn Xếp. (Về bản chất gọi thẳng hàm **`addFirst(e)`**).
- **Exceptions:** Văng lỗi nếu null.
- **Time Complexity:** O(1).

#### 🔥 Deep Dive: `E pop()`
- **Signature:** `public E pop()`
- **Purpose:** Bốc đồ từ Đỉnh Ngăn xếp. (Về bản chất gọi thẳng hàm **`removeFirst()`**).
- **Exceptions:** Ném **`NoSuchElementException`** nếu rỗng (Khác với `poll` trả null).
- **Time Complexity:** O(1).

#### 🔥 Deep Dive: `E peek()`
- **Signature:** `public E peek()`
- **Purpose:** Nhìn Đỉnh Ngăn xếp. (Gọi thẳng hàm **`peekFirst()`**).
- **Exceptions:** Không văng lỗi. Trả `null`.

---

## 6. Internal Mechanism Rules (Sự cố Gấp đôi mảng Array)

Mảng vòng cực kỳ ảo diệu, nhưng nó có 1 điểm yếu: **Phải dãn nở (Double Capacity)**.
Khi `head == tail`, vòng kín lại. ArrayDeque kích hoạt hàm `doubleCapacity()`.
Nó không thể gọi `Arrays.copyOf()` đơn thuần như `ArrayList` được. Vì mảng đang bị chẻ làm đôi (Đuôi chạy cuốn về Đầu).
Nó phải copy thủ công làm 2 nhát cắt:
1. `System.arraycopy`: Copy từ `head` đến tận cùng cuối biên (Bên phải).
2. `System.arraycopy`: Copy từ đầu số `0` đến `tail` (Bên trái) dán tiếp nối vào mảng mới.
Sau đó set lại mảng phẳng lỳ: `head = 0`, `tail = n`. Dù phải dãn mảng (tốn O(N)) nhưng do thao tác cực hiếm xảy ra (Amortized) nên tốc độ tổng thể vẫn vô song.

---

## 7. Performance Analysis Rules

Đây là Bảng phong thần so sánh tốc độ vô địch của `ArrayDeque`:

| Tiêu chí | ArrayDeque | LinkedList | Stack Cổ Đại |
|----------|------------|------------|--------------|
| Tốc độ Push/Pop | **Cực nhanh (Cache mảng)** | Chậm (Tạo Object Node dọn rác) | Chậm (Dính khóa luồng) |
| Tốc độ Iterator | Siêu Cấp Tốc | Quét mảng rùa bò | Khóa luồng rùa bò |
| Chèn Giữa Mảng | **Bất lực** | Nhanh O(1) (Nếu có node sẵn)| Thủng rào, chèn bậy được |
| Null Exception| Cấm Nhét Null | Cho phép Null | Cho phép Null |
| RAM Tiêu Thụ | **Siêu Ít (Mảng phẳng)** | Khủng khiếp (Chứa 2 con trỏ) | Ít |

**Kết luận:** Đừng bao giờ đắn đo. Hễ nghe đến "Cần lấy ra lấy vào 2 đầu (Stack/Queue)" ➔ 100% Gõ chữ `ArrayDeque`.

---

## 8. Version Evolution Rules
- **JDK 1.0:** Tối tăm, dùng Vector và Stack.
- **JDK 1.2:** LinkedList làm bá chủ hàng đợi.
- **JDK 1.6:** Tác giả vĩ đại Josh Bloch (Viết sách Effective Java) tung ra ArrayDeque đè bẹp hoàn toàn 2 thằng kia bằng thuật toán Mảng Vòng + Bitwise. Đưa nó lên ngai vàng.

---

## 9. Interview Questions

**1. [Deep] Tại sao nói dùng Toán tử Bitwise `&` trong ArrayDeque lại là một siêu phẩm tối ưu hóa CPU so với phép Chia Lấy Dư `%`?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến trúc Low-level.
- **Giải thích / Trả lời:** Khi điều hướng mảng vòng, nếu dùng phép chia lấy dư: `head = (head - 1 + capacity) % capacity`. Phép toán `%` tiêu tốn hàng chục Chu kỳ xung nhịp CPU Clock Cycle (Rất đắt đỏ). Tác giả ArrayDeque đã ép `capacity` luôn là Lũy thừa 2 (Ví dụ 16). Lúc này, `capacity - 1` sẽ mang dải bit full 1 (`01111`). Việc dùng phép `&` (Bitwise AND) `(head - 1) & (capacity - 1)` sẽ ép số vòng đúng y chang phép `%`, nhưng nó được CPU giải quyết ngay trong vi mạch chỉ với đúng **1 Clock Cycle**. Tốc độ được khuếch đại lên hàng chục lần.
- **Sai lầm hay gặp (Điểm trừ):** Không hiểu Bitwise làm gì, nói chung chung là "Nhanh hơn".

**2. [Basic] Nếu tôi muốn biến ArrayDeque thành một Ngăn Xếp (Stack) thay thế cho class `Stack` cũ, tôi nên dùng 2 hàm nào?**
- **Mục đích của câu hỏi:** API LIFO.
- **Giải thích / Trả lời:** Sử dụng cặp hàm `push(e)` và `pop()`. Hai hàm này được ArrayDeque bọc trực tiếp từ 2 hàm lõi là `addFirst()` và `removeFirst()`. Đảm bảo luồng logic "Bỏ vào Đỉnh - Rút ra Đỉnh".

**3. [Troubleshooting] ArrayDeque có cho phép nhét `null` vào mảng không? Chuyện gì xảy ra nếu tôi cố tình làm vậy?**
- **Mục đích của câu hỏi:** Null sentinel mechanism.
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM. Nếu bạn gọi `add(null)`, chương trình văng `NullPointerException` lập tức. Lý do: Lõi của ArrayDeque dùng việc "Một ô mang giá trị null" để Cảm Biến rằng Mảng Đang Rỗng (Hết phần tử). Nếu bạn nhét `null` thật vào, mảng sẽ bị vỡ vụn logic dò tìm đầu đuôi.

**4. [System Design] Có nên dùng `ArrayDeque` trong môi trường ứng dụng Web Đa luồng (Multi-threading) không?**
- **Mục đích của câu hỏi:** Concurrency Awareness.
- **Giải thích / Trả lời:** KHÔNG. ArrayDeque hoàn toàn KHÔNG Thread-Safe. Hai luồng Ghi cùng lúc sẽ xé nát con trỏ `head` và `tail`. Tệ hơn nữa, nếu dãn mảng (Resize) diễn ra, luồng Đọc sẽ rớt hố đen Exception. Phải dùng `ConcurrentLinkedDeque` cho Server Đa luồng.

**5. [Basic] Hàm `addFirst` khi mảng đã Đầy thì văng lỗi `IllegalStateException`. Vậy còn ArrayDeque thì sao? Nó có văng lỗi không?**
- **Mục đích của câu hỏi:** Khái niệm Unbounded Array.
- **Giải thích / Trả lời:** ArrayDeque mặc định là Unbounded (Không có giới hạn). Nếu bạn gọi `addFirst` vào lúc Đầu đụng Đuôi (Mảng đầy), nó lập tức kích hoạt hàm `doubleCapacity()` dãn mảng ra gấp đôi. Không bao giờ văng lỗi Đầy (Trừ khi tràn giới hạn RAM của máy tính OutOfMemoryError).

## 10. Exercises

- **Basic:** Tạo `ArrayDeque<String>`. Đẩy A, B, C bằng lệnh `addLast()`. Dùng lệnh `pollFirst()` 3 lần xem in ra kết quả gì (Kỳ vọng: A, B, C). Đổi sang đẩy A, B, C bằng `push()` và bốc ra bằng `pop()`. (Kỳ vọng in ra C, B, A).
- **Implementation:** Viết thuật toán Rắn Săn Mồi (Snake Game) chạy trên Console. Thân con rắn được lưu trữ bằng `ArrayDeque`. Mỗi khi di chuyển 1 ô: Rắn đẻ thêm cái Đầu (`addFirst`), rụng bớt cái Đuôi (`removeLast()`). Tốc độ khung hình (FPS) cực mượt nhờ hiệu năng O(1).
- **Design:** Cho biến `head = 0`. Khởi tạo mảng có sức chứa `16`. Viết thuật toán In vòng lặp tay (không xài JDK) chứng minh việc `(head - 1) & 15` nhả ra đúng kết quả 15. Gợi ý in ra nhị phân `Integer.toBinaryString()`.

## 11. References & Cross References
- **See Also:** [63-Deque.md](63-Deque.md), [61-Stack.md](61-Stack.md), [59-LinkedList.md](59-LinkedList.md).
- **Prerequisites:** [62-Queue.md](62-Queue.md).
- **Official Documentation:** [ArrayDeque Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html).
