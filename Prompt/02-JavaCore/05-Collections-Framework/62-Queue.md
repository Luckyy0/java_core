```yaml
Difficulty: Basic
Prerequisites:
  - Collection Interface
  - FIFO Concept
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Critical (Xương sống của Hệ thống Message / Task)
Java Version:
  - 1.5
```

# 62 - Hàng Đợi (Queue Interface) (Bản Bách Khoa Toàn Thư)


## 1. Purpose & Design Motivation
`java.util.Queue` là một interface nền tảng trong Java, mô phỏng cấu trúc dữ liệu **FIFO (First-In, First-Out - Vào trước, Ra trước)**. 
Hãy tưởng tượng một hàng người đứng chờ mua vé xem phim. Người đến xếp hàng đầu tiên sẽ được phục vụ và mua vé đầu tiên. Người đến sau phải đứng chót hàng.

**Động lực thiết kế (JDK 1.5):** Trước Java 5, Java không có cấu trúc chuẩn mực nào cho việc Xếp Hàng. Lập trình viên thường phải tự dùng `Vector` hoặc `LinkedList` để mô phỏng. Sự ra đời của `Queue` (và đi kèm với nó là họ hàng `BlockingQueue`) đã thiết lập một tiêu chuẩn Vàng cho các hệ thống:
- Nhắn tin (Messaging Systems).
- Xếp lịch tác vụ (Task Scheduling / Thread Pools).
- Đệm dữ liệu luồng (Data Buffering).

**Đặc điểm quan trọng:** `Queue` không cho phép bạn chọc ngoáy vào giữa hàng đợi. Bạn chỉ được Thêm vào Đuôi (Tail) và Rút ra ở Đầu (Head).

## 2. Inheritance Hierarchy & Interfaces

```java
public interface Queue<E> extends Collection<E>
```
Queue là một nhánh lớn của Collection Framework. Từ Queue rẽ ra 3 nhánh con cực kỳ mạnh mẽ:
1. **Deque:** Hàng đợi 2 đầu (Nhét/Rút ở cả Đầu và Đuôi).
2. **BlockingQueue:** Hàng đợi Đa luồng (Chặn đứng Thread nếu hàng đợi rỗng/đầy).
3. **PriorityQueue:** Hàng đợi Ưu Tiên (Thằng VIP được chen lên đầu hàng).

---

## 3. Comprehensive Initialization Rules (Các cách khởi tạo)

Vì `Queue` là một Interface, bạn KHÔNG THỂ gọi `new Queue()`. Bạn bắt buộc phải khởi tạo thông qua các Class thực thi (Implementations).

### 3.1. Khởi tạo Hàng Đợi tiêu chuẩn (LinkedList)
- **`new LinkedList<>()`**
  - *Java Code Example:* `Queue<String> line = new LinkedList<>();`
  - LinkedList là class triển khai Queue phổ biến nhất. Khởi tạo mảng rỗng, không giới hạn sức chứa (Unbounded). Mọi thao tác thêm/xóa tốn O(1).

### 3.2. Khởi tạo Hàng Đợi Ưu Tiên
- **`new PriorityQueue<>()`**
  - Khởi tạo hàng đợi phá vỡ luật FIFO. Các phần tử chèn vào sẽ tự động đua top, thằng Nhỏ Nhất (Hoặc Max) sẽ luôn chễm chệ ở đỉnh Đầu hàng đợi.

### 3.3. Khởi tạo Hàng Đợi Vòng (Circular Queue siêu tốc)
- **`new ArrayDeque<>()`**
  - Khởi tạo hàng đợi trên nền một mảng phẳng cuốn vòng. Tốc độ Ghi/Rút nhanh hơn LinkedList.

---

## 4. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. API của Queue chia làm 2 bộ hàm. Một bộ ném Exception nếu thất bại. Bộ còn lại trả về kết quả êm ái (`false` hoặc `null`). Lập trình viên giỏi phải phân biệt được 2 bộ này.

### 4.1. Nhóm Hàm Thêm Vào Hàng Đợi (Insert)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `boolean add(E e)`
- **Purpose:** Đẩy một người xếp vào cuối hàng đợi. 
- **Parameters:** `e` (Phần tử cần thêm).
- **Return Value:** Luôn trả về `true` nếu mảng chèn thành công.
- **Exceptions:** `IllegalStateException` (NẾU HÀNG ĐỢI BỊ ĐẦY CỨNG MÀ VẪN CỐ NHÉT). `NullPointerException` (Nếu cố nhét null vào hàng đợi cấm null).
- **Time Complexity:** O(1). (Tùy implementation).
- **Space Complexity:** O(1) (tạo thêm Node hoặc dãn mảng).
- **Memory Impact:** Tăng size, chiếm RAM.
- **Thread Safety:** Tùy implementation. LinkedList thì KHÔNG an toàn.
- **Execution Flow:** Móc phần tử mới vào con trỏ Tail (Đuôi).
- **Source Code Analysis:** Đây là hàm kế thừa từ `Collection`. Nó mang tính chất "Ép buộc". Mày phải chứa tao, nếu không thể, văng lỗi ngay!
- **Java Code Example:**
  ```java
  Queue<Integer> q = new ArrayBlockingQueue<>(1); // Hàng đợi chỉ chứa được 1 người
  q.add(10); 
  // q.add(20); // BÙM! IllegalStateException: Queue full.
  ```

#### 🔥 Deep Dive: `boolean offer(E e)`
- **Signature:** `boolean offer(E e)`
- **Purpose:** Chèn người vào cuối hàng một cách "Mềm mỏng" và văn minh hơn.
- **Parameters:** `e` (Phần tử).
- **Return Value:** `true` nếu thành công. `false` nếu Hàng Đợi Bị Đầy (Từ chối phục vụ).
- **Exceptions:** KHÔNG quăng Exception nếu mảng đầy. Nó chỉ báo `false`.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Có thể tạo Node.
- **Thread Safety:** Tùy implementation.
- **Execution Flow:** Kiểm tra Capacity. Nếu đầy ➔ return false. Nếu còn chỗ ➔ Móc vào Tail.
- **Source Code Analysis:** Thiết kế cực kỳ thông minh của JDK 1.5. Giúp hệ thống không bị crash văng lỗi 500 khi server bị quá tải request.
- **Java Code Example:**
  ```java
  if (!q.offer(20)) {
      System.out.println("Xin lỗi, Server đang bận, vui lòng thử lại sau.");
  }
  ```

---

### 4.2. Nhóm Hàm Bốc Khỏi Hàng Đợi (Remove)

#### 🔥 Deep Dive: `E remove()`
- **Signature:** `E remove()`
- **Purpose:** Bốc người ĐỨNG ĐẦU hàng đợi ra ngoài để phục vụ, và XÓA khỏi hàng.
- **Parameters:** Không.
- **Return Value:** Người đứng đầu (Head).
- **Exceptions:** `NoSuchElementException` (NẾU HÀNG ĐỢI RỖNG CHẲNG CÓ AI ĐỂ PHỤC VỤ).
- **Time Complexity:** O(1). Cắt dây chằng ở con trỏ Head.
- **Space Complexity:** O(1).
- **Memory Impact:** Giải phóng 1 Node ra Garbage Collector.
- **Thread Safety:** Tùy class.
- **Execution Flow:** Tìm đến Head. Lấy Data. Hủy móc nối. Cập nhật Head mới.
- **Source Code Analysis:** Lại là tính chất bạo lực. Chặn họng và bắt bẻ nếu mảng rỗng.
- **Java Code Example:**
  ```java
  Integer client = q.remove(); // Bốc 10 ra.
  // q.remove(); // BÙM! NoSuchElementException. Hết khách rồi!
  ```

#### 🔥 Deep Dive: `E poll()`
- **Signature:** `E poll()`
- **Purpose:** Bốc người ĐỨNG ĐẦU hàng đợi ra một cách êm ái.
- **Parameters:** Không.
- **Return Value:** Trả về Data. Nhưng NẾU RỖNG, NHẢ VỀ `null` (KHÔNG VĂNG LỖI).
- **Exceptions:** Tuyệt đối an toàn.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Dọn rác Node.
- **Thread Safety:** Tùy.
- **Execution Flow:** Kiểm tra rỗng ➔ Return null. Cắt chốt Head ➔ Return giá trị.
- **Source Code Analysis:** Hàm Vàng của hệ thống vòng lặp Vô Tận (Worker Thread) chờ rút task.
- **Java Code Example:**
  ```java
  Integer task = q.poll();
  if (task == null) {
      System.out.println("Đi ngủ thôi, hết việc rồi.");
  }
  ```

---

### 4.3. Nhóm Hàm Nhìn Lén Đỉnh Đầu (Examine)

#### 🔥 Deep Dive: `E element()`
- **Signature:** `E element()`
- **Purpose:** Xem mặt thằng đang đứng đầu hàng đợi (Nhưng KHÔNG bốc nó ra).
- **Parameters:** Không.
- **Return Value:** Người đứng đầu.
- **Exceptions:** `NoSuchElementException` (Nếu hàng rỗng).
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không chạm vào Data.
- **Thread Safety:** Tùy.
- **Execution Flow:** Trả về `head.data`.
- **Java Code Example:**
  ```java
  System.out.println("Người chuẩn bị vào là: " + q.element());
  ```

#### 🔥 Deep Dive: `E peek()`
- **Signature:** `E peek()`
- **Purpose:** Xem mặt thằng Đầu hàng một cách mềm mỏng.
- **Parameters:** Không.
- **Return Value:** Người đứng đầu. Hoặc `null` nếu rỗng.
- **Exceptions:** Tuyệt đối an toàn.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không đổi.
- **Thread Safety:** Tùy.
- **Execution Flow:** Check rỗng ➔ return null.
- **Java Code Example:**
  ```java
  Integer next = q.peek();
  ```

---

## 5. Internal Mechanism Rules (Quy Tắc Thiết Kế API)

Bảng tổng hợp sống còn mọi Junior phải thuộc nằm lòng:

| Thao tác | Quăng Exception (Bạo lực) | Trả về Giá trị Đặc biệt (Êm ái) |
|----------|---------------------------|---------------------------------|
| Thêm (Insert)| `add(e)` | `offer(e)` |
| Xóa (Remove) | `remove()` | `poll()` |
| Xem (Examine)| `element()` | `peek()` |

**Sự mâu thuẫn về phần tử Null:**
- Mặc dù `LinkedList` (Kế thừa Queue) vẫn cho phép chèn `null`. NHƯNG luật bất thành văn của interface Queue là: **Tuyệt đối không được nhét phần tử `null` vào Queue.**
- Lý do: Hàm `poll()` và `peek()` dùng việc "Trả về `null`" như một Tín Hiệu Báo Rằng (Sentinel) Mảng Đang Rỗng. Nếu bạn nhét 1 gã tên là "null" vào hàng, hệ thống sẽ bị ảo giác, không biết là hàng đang Rỗng hay gã khách đó là Null thật! (Tất cả họ hàng `BlockingQueue` đều từ chối và ném thẳng NPE nếu bạn nhét `null`).

---

## 6. Performance Analysis Rules

`Queue` chỉ là Interface. Hiệu năng phụ thuộc vào Implement:
- Mọi thao tác `offer`, `poll`, `peek` đều là **O(1)** hằng số (Chỉ can thiệp 2 đầu con trỏ).
- Việc tìm kiếm (Hàm `contains` kế thừa từ `Collection`) sẽ tốn **O(N)** vì Queue sinh ra không phải để Tìm kiếm. Phải quét từ đầu đến đuôi.
- `LinkedList`: Tốn RAM sinh rác Node (Rất dở).
- `ArrayDeque`: Tái sử dụng mảng vòng tròn, Cache CPU tuyệt vời (Rất xịn).

---

## 7. Version Evolution Rules
- **JDK 1.0 -> 1.4:** Queue không tồn tại. Lập trình viên phải đắp vá `Vector`.
- **JDK 1.5:** Doug Lea sáng tạo ra gói `java.util.concurrent`, đưa `Queue` trở thành interface xương sống của JCF. Phân chia rõ ràng nhánh Single-Thread và Multi-Thread.
- **JDK 21:** Nâng cấp cấu trúc `SequencedCollection`, cung cấp các hàm lấy 2 đầu thống nhất.

---

## 8. Interview Questions

**1. [Basic] Trong Java, nếu một Queue đã đầy, sự khác biệt giữa việc gọi `add()` và `offer()` là gì?**
- **Mục đích của câu hỏi:** Trắc nghiệm API cốt lõi.
- **Giải thích / Trả lời:** Hàm `add()` sẽ nổi điên ném ra Exception `IllegalStateException: Queue full`. Bạn phải dùng `try-catch` để xử lý. Còn hàm `offer()` sẽ êm ái trả về kết quả kiểu `boolean` là `false` để báo cho bạn biết chèn thất bại, không gây sụp đổ chương trình. Lập trình viên luôn chuộng dùng `offer()` trong các luồng Worker.

**2. [Basic] Làm sao để phân biệt Queue và Stack trong đời sống thực và trong Code?**
- **Mục đích của câu hỏi:** Tư duy cấu trúc (LIFO vs FIFO).
- **Giải thích / Trả lời:** 
  - Trong đời sống: Stack là Chồng Đĩa (LIFO - Bỏ đĩa lên đỉnh, Rút đĩa từ đỉnh). Queue là Hàng Đợi Siêu Thị (FIFO - Vào sau xếp cuối hàng, Tính tiền cho người đầu hàng).
  - Trong Code: Stack dùng 2 hàm `push()` và `pop()` đánh vào cùng MỘT đầu mảng. Queue dùng `offer()` và `poll()` đánh vào HAI đầu khác nhau của mảng.

**3. [Troubleshooting] Có nên chèn giá trị `null` vào Queue không? Tại sao?**
- **Mục đích của câu hỏi:** Bẫy NullPointerException và Tín hiệu API.
- **Giải thích / Trả lời:** Tuyệt đối KHÔNG NÊN (Dù LinkedList có cho phép). Vì hàm `poll()` được thiết kế để trả về `null` mỗi khi Hàng đợi bị Rỗng. Nếu bạn cố tình nhét một Object `null` vào, khi luồng rút ra được `null`, luồng sẽ bị lú lẫn không biết là do Hàng Đợi Rỗng hay do vừa Rút phải Cục Rác null. Gây lỗi logic trầm trọng. Các class Queue đa luồng (BlockingQueue) cấm tiệt 100% `null`.

**4. [System Design] Bạn thiết kế một hệ thống Nhận Email (Consumer) xử lý hàng vạn bức thư. Giả sử Queue của bạn hết sạch thư. Nếu bạn dùng vòng lặp `while(true) { email = q.poll(); ... }`, CPU của Server sẽ ra sao?**
- **Mục đích của câu hỏi:** Kinh nghiệm Đa luồng & Starvation.
- **Giải thích / Trả lời:** CPU sẽ cháy khét lẹt (Tăng vọt 100%). Vì `poll()` trên Queue thường không có khả năng ngủ đông. Nó lập tức trả về `null` vì mảng rỗng. Vòng lặp `while(true)` sẽ chạy điên cuồng vạn lần mỗi giây chỉ để nhận về `null`.
- **Cách sửa:** KHÔNG dùng `Queue` thường. Phải dùng **`BlockingQueue`** và gọi hàm **`take()`**. Hàm `take()` có một phép thuật: Nếu Queue rỗng, nó sẽ đóng băng (Block) Luồng đó lại, CPU về 0%. Khi nào có thư mới nhét vào, nó mới đánh thức luồng dậy làm việc.

**5. [System Design] Có thể khởi tạo `Queue q = new Queue()` không? Nếu không thì nên xài Class nào là tốt nhất cho Single-Thread?**
- **Mục đích của câu hỏi:** Abstract Type & Implementation.
- **Giải thích / Trả lời:** Không thể vì `Queue` là Interface. Lựa chọn tuyệt vời nhất và tốt nhất mọi thời đại cho Đơn luồng là **`ArrayDeque`**. Nó không tốn RAM dọn rác như `LinkedList`, Cache Hit CPU cao chót vót nhờ cấu trúc Mảng Phẳng Vòng Tròn (Circular Array).

## 9. Exercises

- **Basic:** Khởi tạo một `Queue<String> line = new LinkedList<>()`. Dùng vòng lặp `for` ném 3 người "A", "B", "C" vào. Gọi `while(!line.isEmpty()) { System.out.println(line.poll()); }`. Xem nó in đúng thứ tự A-B-C không.
- **Implementation:** Viết một Hệ Thống Xếp Số Khám Bệnh. `Queue<Integer>`. Bác sĩ bấm nút Khám ➔ Hàm `poll()` gọi số. Bệnh nhân lấy vé ➔ Hàm `offer()` sinh số. In thông báo lịch sự "Hết người bệnh" nếu gọi lúc Queue rỗng (Nhờ check kq `null`).
- **Design:** Viết thử đoạn mã Bẫy. Khai báo `Queue<Integer> q = new LinkedList<>()`. Gọi `q.add(null)`. Sau đó gọi `q.poll()`. Bắt lỗi sự mơ hồ của việc in kết quả.

## 10. References & Cross References
- **See Also:** [63-Deque.md](63-Deque.md), [65-PriorityQueue.md](65-PriorityQueue.md).
- **Prerequisites:** [56-Collection.md](56-Collection.md).
- **Official Documentation:** [Queue Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html).
