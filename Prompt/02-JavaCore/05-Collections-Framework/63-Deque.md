```yaml
Difficulty: Basic
Prerequisites:
  - Queue
  - Stack
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - 1.6
```

# 63 - Hàng Đợi Hai Đầu (Deque Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.Deque` (Đọc là "Deck", viết tắt của **Double Ended Queue**) là sự tiến hóa bậc cao của `Queue`.
**Động lực thiết kế:** `Queue` truyền thống bị kẹt cứng trong mô hình một chiều: Chỉ được vào Đuôi, chỉ được ra Đầu. Trong khi đó, `Stack` (LIFO) lại được thiết kế quá tồi tệ (Kế thừa Vector chặn khóa). 
Vào thời kỳ JDK 1.6, Oracle quyết định tạo ra một cấu trúc thống nhất có thể thao tác (Thêm, Xóa, Xem) ở **CẢ HAI ĐẦU (Đầu và Đuôi)**.
Nhờ quyền năng can thiệp cả hai đầu, `Deque` lập tức hóa thân thành một con thú đa năng:
- Rút Đầu, Thêm Đuôi ➔ Nó hoạt động y như **Queue (FIFO)**.
- Thêm Đầu, Rút Đầu ➔ Nó hoạt động y như **Stack (LIFO)**.
👉 `Deque` được sinh ra để trở thành Mảnh Ghép Cuối Cùng, chính thức tiễn đưa class `Stack` cổ đại vào viện bảo tàng.

## 2. Inheritance Hierarchy & Interfaces

```java
public interface Deque<E> extends Queue<E>
```
Nó kế thừa trực tiếp `Queue`, do đó nó mang toàn bộ sức mạnh của Hàng Đợi tiêu chuẩn.
Các Implementations mạnh nhất của nó:
- **`ArrayDeque`**: Siêu cấp tốc độ, mảng phẳng vòng tròn. Khuyên dùng 100%.
- **`LinkedList`**: Tốn RAM nhưng dễ thao tác.
- **`ConcurrentLinkedDeque`**: Đa luồng phi chặn.

---

## 3. Comprehensive Initialization Rules (Các cách khởi tạo)

Vì là Interface, bạn phải gọi qua các class con.

### 3.1. Khởi tạo bằng Mảng Vòng (Lựa chọn Số 1)
- **`new ArrayDeque<>()`**
  - *Java Code Example:* `Deque<String> deck = new ArrayDeque<>();`
  - Nhanh nhất, tối ưu Cache CPU nhất. Hoàn hảo để thay thế `Stack`.

### 3.2. Khởi tạo bằng Danh sách liên kết
- **`new LinkedList<>()`**
  - Vẫn tốt nếu bạn cần thao tác chèn giữa mảng (Dù rất hiếm khi làm vậy trên Deque).

---

## 4. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Bảng API của Deque nhân đôi API của Queue vì nó thao tác 2 chiều. Nó cũng phân tách rạch ròi 2 thái cực: Ném Lỗi (Bạo lực) vs Trả Giá Trị (Êm ái).

### 4.1. Nhóm Hàm Thêm Vào (Insert)

#### 🔥 Deep Dive: `void addFirst(E e)` và `void addLast(E e)`
- **Signature:** `void addFirst(E e)` / `void addLast(E e)`
- **Purpose:** Ép buộc chèn phần tử vào thẳng Đỉnh (Đầu mảng) hoặc Đáy (Cuối mảng).
- **Parameters:** `e` (Phần tử).
- **Return Value:** `void`.
- **Exceptions:** `IllegalStateException` nếu bị đầy (Capacity restricted). `NullPointerException` nếu e là null.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Dãn mảng hoặc tạo Node.
- **Thread Safety:** Tùy (LinkedList không an toàn).
- **Execution Flow:** Móc phần tử vào Đầu (Hoặc Cuối).
- **Source Code Analysis:** Đây là hàm mang tính chất cứng rắn.
- **Java Code Example:**
  ```java
  Deque<Integer> dq = new ArrayDeque<>();
  dq.addFirst(10); // Đẩy lên Đỉnh
  dq.addLast(99);  // Nhét vào Đuôi
  ```

#### 🔥 Deep Dive: `boolean offerFirst(E e)` và `boolean offerLast(E e)`
- **Signature:** `boolean offerFirst(E e)` / `boolean offerLast(E e)`
- **Purpose:** Chèn nhẹ nhàng vào Đầu hoặc Cuối.
- **Parameters:** `e`.
- **Return Value:** `true` nếu thành công, `false` nếu Mảng đầy bị từ chối.
- **Exceptions:** KHÔNG quăng Exception nếu đầy.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Dãn mảng.
- **Thread Safety:** Tùy.
- **Execution Flow:** Check Capacity. Báo false nếu đầy. Nếu không, móc phần tử.
- **Java Code Example:**
  ```java
  if (!dq.offerFirst(5)) System.out.println("Không thể nhét thêm vào Đầu.");
  ```

---

### 4.2. Nhóm Hàm Bốc Khỏi Mảng (Remove)

#### 🔥 Deep Dive: `E removeFirst()` và `E removeLast()`
- **Signature:** `E removeFirst()` / `E removeLast()`
- **Purpose:** Rút văng phần tử Đầu/Cuối ra khỏi hệ thống.
- **Parameters:** Không.
- **Return Value:** Dữ liệu bị rút.
- **Exceptions:** `NoSuchElementException` NẾU MẢNG ĐANG RỖNG.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Hủy con trỏ, dọn rác.
- **Thread Safety:** Tùy.
- **Execution Flow:** Tìm Node. Tháo khớp nối.
- **Java Code Example:**
  ```java
  Integer top = dq.removeFirst(); // Cẩn thận rỗng
  ```

#### 🔥 Deep Dive: `E pollFirst()` và `E pollLast()`
- **Signature:** `E pollFirst()` / `E pollLast()`
- **Purpose:** Rút Đầu/Cuối một cách êm ái.
- **Parameters:** Không.
- **Return Value:** Giá trị rút được. Hoặc **`null`** nếu mảng đã Rỗng.
- **Exceptions:** KHÔNG VĂNG LỖI.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Xóa Node.
- **Thread Safety:** Tùy.
- **Execution Flow:** `if (isEmpty()) return null; else remove();`
- **Java Code Example:**
  ```java
  Integer bottom = dq.pollLast();
  ```

---

### 4.3. Nhóm Hàm Nhìn Lén (Examine)

#### 🔥 Deep Dive: `E getFirst()` và `E getLast()`
- **Signature:** `E getFirst()` / `E getLast()`
- **Purpose:** Nhìn giá trị Đầu/Cuối (Không Xóa).
- **Parameters:** Không.
- **Return Value:** Giá trị.
- **Exceptions:** `NoSuchElementException` nếu rỗng.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không đổi.
- **Thread Safety:** Tùy.
- **Execution Flow:** Lấy `head.data` hoặc `tail.data`.

#### 🔥 Deep Dive: `E peekFirst()` và `E peekLast()`
- **Signature:** `E peekFirst()` / `E peekLast()`
- **Purpose:** Nhìn êm ái.
- **Parameters:** Không.
- **Return Value:** Giá trị, HOẶC `null` nếu rỗng.
- **Exceptions:** KHÔNG văng lỗi.
- **Time Complexity:** O(1).

---

### 4.4. Nhóm Siêu Hàm Xóa Tùy Chọn

Khác với Hàng Đợi Queue không thể chọc vào giữa. Deque cung cấp hàm tìm duyệt để xóa.

#### 🔥 Deep Dive: `boolean removeFirstOccurrence(Object o)`
- **Signature:** `boolean removeFirstOccurrence(Object o)`
- **Purpose:** Càn quét từ Đầu mảng tới Đuôi. Hễ thấy Object O đầu tiên là XÓA NGAY, rồi dừng lại. (Tương đương `remove(o)` của List).
- **Parameters:** `o`.
- **Return Value:** `true` nếu có xóa, `false` nếu tìm không ra.
- **Exceptions:** NPE nếu Object truyền vào null (Tùy class con).
- **Time Complexity:** **O(N)** vì phải duyệt toàn mảng.
- **Space Complexity:** O(1).
- **Memory Impact:** Xóa Node.
- **Thread Safety:** Tùy.
- **Execution Flow:** Vòng lặp For duyệt `equals()`.

#### 🔥 Deep Dive: `boolean removeLastOccurrence(Object o)`
- **Signature:** `boolean removeLastOccurrence(Object o)`
- **Purpose:** Quét ngược từ Đuôi lên Đầu. Xóa Object trùng khớp đầu tiên thấy được.

---

### 4.5. Nhóm Hàm Hóa Thân Thành STACK (Siêu Quan Trọng)

Vì Stack bị Oracle khai tử, Deque BẮT BUỘC phải ôm luôn trách nhiệm định nghĩa lại các hàm Stack.

#### 🔥 Deep Dive: `void push(E e)`
- **Signature:** `void push(E e)`
- **Purpose:** Đẩy vào Đỉnh Ngăn Xếp. (Về bản chất, nó chính là **`addFirst(e)`**).
- **Exceptions:** `IllegalStateException` nếu đầy.
- **Java Code Example:**
  ```java
  Deque<String> stack = new ArrayDeque<>();
  stack.push("Tầng 1");
  stack.push("Tầng 2");
  ```

#### 🔥 Deep Dive: `E pop()`
- **Signature:** `E pop()`
- **Purpose:** Bốc từ Đỉnh ra. (Về bản chất, nó chính là **`removeFirst()`**).
- **Exceptions:** `NoSuchElementException` nếu rỗng.
- **Java Code Example:**
  ```java
  String top = stack.pop(); // Nhả ra Tầng 2
  ```

---

## 5. Internal Mechanism Rules (Quy Định Giao Thức)

Bảng phân thân của Deque:

**Nếu muốn xài như Hàng Đợi (Queue - FIFO):**
- Đẩy người vào: Dùng `addLast()` (Hoặc `offerLast()`).
- Phục vụ người đầu: Dùng `removeFirst()` (Hoặc `pollFirst()`).

**Nếu muốn xài như Ngăn Xếp (Stack - LIFO):**
- Đặt đĩa lên trên: Dùng `push()` (Tương đương `addFirst()`).
- Bốc đĩa trên cùng: Dùng `pop()` (Tương đương `removeFirst()`).

👉 Bạn có thể thấy Đỉnh Ngăn Xếp LIFO luôn luôn đồng nghĩa với Vị Trí FIRST của Deque.

---

## 6. Performance Analysis Rules

Deque bản chất là Interface, hiệu năng phụ thuộc Implementation.
- Tuyệt đại đa số thao tác (Chèn/Xóa/Xem Đầu/Cuối) đều cố định ở tốc độ ánh sáng **O(1)**.
- Chỉ trừ 2 hàm càn quét `removeFirstOccurrence` và `removeLastOccurrence` là tốn **O(N)**.
- Lời khuyên: Trừ phi bạn cần Đa luồng hoặc cần sự bành trướng vĩ đại của LinkedList. Hãy luôn khởi tạo bằng `ArrayDeque`.

---

## 7. Version Evolution Rules
- **JDK 1.0 -> 1.5:** Lập trình viên khốn khổ dùng Vector hoặc tự chế Doubly Linked List nếu cần Deque.
- **JDK 1.6:** Doug Lea kiến trúc nên `Deque` và `ArrayDeque`. Tái định nghĩa lại toàn bộ hệ thống Stack và Queue 2 chiều của thế giới Java Core. Trở thành chuẩn mực tối cao.

---

## 8. Interview Questions

**1. [Basic] Deque cung cấp 2 phương thức là `pollFirst()` và `removeFirst()`. Chúng khác nhau ở điểm sinh tử nào?**
- **Mục đích của câu hỏi:** Trắc nghiệm hiểu biết về Exception API.
- **Giải thích / Trả lời:** Khi cái mảng đang trống không (Rỗng), bạn rút hàm `pollFirst()`, nó sẽ trả về **`null`** rất êm ái, code chạy tiếp bình thường. Nhưng nếu bạn gọi `removeFirst()`, nó sẽ chửi vào mặt bạn bằng lỗi **`NoSuchElementException`** làm vỡ nát luồng chương trình. 
- **Sai lầm hay gặp (Điểm trừ):** Nói ngược lại hoặc nói là chúng y chang nhau.

**2. [System Design] Oracle khuyên từ bỏ class `Stack`. Vậy thay vì `Stack`, tôi dùng cái gì? Khởi tạo như thế nào?**
- **Mục đích của câu hỏi:** Thay thế đồ cổ bằng Đồ công nghệ cao.
- **Giải thích / Trả lời:** Dùng Interface `Deque` và khởi tạo bằng class `ArrayDeque`. Cú pháp: `Deque<Object> stack = new ArrayDeque<>()`. Lý do vì ArrayDeque xài mảng Vòng, không sinh Object rác, không bị chặn bởi khóa Synchronized cổ đại, không phơi bày các hàm `get(index)` làm thủng ruột LIFO như class `Stack` cũ.
- **Điểm cộng (Bonus):** Nêu bật việc Deque còn cung cấp sẵn 2 hàm `push()` và `pop()` để gọi hệt như đang dùng Stack thật.

**3. [Deep] Tại sao hàm `push()` của Deque lại tương đương với `addFirst()` chứ không phải `addLast()`?**
- **Mục đích của câu hỏi:** Hiểu bản chất Toán học không gian bộ nhớ.
- **Giải thích / Trả lời:** Trong tư duy Máy tính, Đỉnh của một Ngăn Xếp (Top of Stack) luôn được gán cho Vị trí Đầu Tiên (First). Khi bạn `push` một vật vào, vật đó phải nổi lên trở thành Thằng Đầu Tiên (First). Do đó `push` đồng nghĩa với chèn vào Đầu (`addFirst`), và `pop` đồng nghĩa với rút cái Đầu Tiên (`removeFirst`). Nếu `push` dùng `addLast`, thì thao tác rút sẽ chậm chạp trên một số hệ thống Linked List một chiều.

**4. [Troubleshooting] Có thể duyệt Deque từ Dưới Lên Trên (Từ Đuôi lên Đầu) được không?**
- **Mục đích của câu hỏi:** Hiểu sức mạnh 2 chiều.
- **Giải thích / Trả lời:** Được. Khác biệt với Queue thường chỉ có 1 chiều duyệt. Deque cung cấp hàm `descendingIterator()`. Giúp bạn duyệt ngược dây từ phần tử chót mảng (Last) giật ngược về phần tử Đầu (First). Cực kỳ hữu dụng để Undo thao tác.

**5. [Basic] Deque có cho phép chèn `null` không?**
- **Mục đích của câu hỏi:** Logic Sentinel.
- **Giải thích / Trả lời:** KHÔNG BAO GIỜ NÊN LÀM VẬY. Mặc dù nếu dùng Implementation `LinkedList` thì nó nhắm mắt cho qua. Nhưng Interface Deque cảnh cáo mạnh mẽ: Việc nhét `null` sẽ phá hỏng cơ chế báo hiệu Rỗng của hàm `pollFirst()`. Do đó các Class Deque hiện đại như `ArrayDeque` cấm tiệt `null`.

## 9. Exercises

- **Basic:** Khởi tạo `Deque<String> d = new ArrayDeque<>()`. Đẩy A, B vào bằng lệnh `addLast()`. Sau đó Đẩy C bằng lệnh `addFirst()`. Dùng `pollFirst()` xem ai ra trước. (Đáp án: C ra trước).
- **Implementation:** Xây dựng Lịch Sử Duyệt Web (Trang Trái / Trang Phải). 
  - Khởi tạo 2 biến `Deque<String> history` và `Deque<String> forward`.
  - Khi vô Web mới: `history.push(url); forward.clear();`
  - Khi bấm Back: `forward.push(history.pop());`
  - Khi bấm Next: `history.push(forward.pop());`
- **Design:** Thử khởi tạo Deque và gọi lệnh `push(null)`. Quét xem `ArrayDeque` văng Exception thế nào so với `LinkedList`. Rút ra bài học luôn khởi tạo bằng biến cục bộ không null.

## 10. References & Cross References
- **See Also:** [62-Queue.md](62-Queue.md), [61-Stack.md](61-Stack.md).
- **Prerequisites:** [64-ArrayDeque.md](64-ArrayDeque.md).
- **Official Documentation:** [Deque Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html).
