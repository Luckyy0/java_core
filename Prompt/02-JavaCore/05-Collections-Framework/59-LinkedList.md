```yaml
Difficulty: Advanced
Prerequisites:
  - 57-List
  - 58-ArrayList
  - 63-Deque
Estimated Reading Time: 60 min
Estimated Practice Time: 60 min
Interview Frequency: Very High (So sánh với ArrayList)
Production Importance: High (Chủ yếu dùng làm Queue/Stack)
Java Version:
  - 1.2
  - 1.6 (Deque)
  - 21 (SequencedCollection)
```

# 59 - Danh sách Liên kết Kép (LinkedList) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Nếu `ArrayList` là vị vua tốc độ trong việc truy cập ngẫu nhiên dữ liệu, thì `LinkedList` lại là một bậc thầy uyển chuyển trong việc **Thêm/Xóa dữ liệu ở 2 đầu** mà không bao giờ lo sợ chuyện "Hết chỗ - Xây mảng mới" (Resize).

Mục đích thiết kế của nó là mô phỏng cấu trúc **Danh sách liên kết kép (Doubly-Linked List)** cổ điển. Sự uyển chuyển của nó đến từ việc đánh đổi một cái giá rất đắt về Không Gian Bộ Nhớ (Memory Overhead) và thời gian truy cập ngẫu nhiên thảm họa O(N).

## 2. Inheritance Hierarchy & Interfaces

```java
public class LinkedList<E>
    extends AbstractSequentialList<E>
    implements List<E>, Deque<E>, Cloneable, java.io.Serializable
```
- **`List<E>`**: Kế thừa khả năng thao tác qua `index`.
- **`Deque<E>`**: Hợp đồng Hàng đợi 2 chiều (Double Ended Queue). Bắt buộc phải triển khai các hàm mạnh mẽ như `addFirst`, `pollLast`, `push`, `pop`.
- **Thiếu Vắng Lớn Nhất:** KHÔNG CÓ interface `RandomAccess` như ArrayList. Điều này báo hiệu với hệ thống rằng truy cập qua chỉ mục của lớp này là cực kỳ chậm.

## 3. Internal Data Structure & Memory Analysis

```java
transient int size = 0;
transient Node<E> first; // Con trỏ chỉ vào đầu dây chuyền
transient Node<E> last;  // Con trỏ chỉ vào cuối dây chuyền

// Cấu trúc 1 Mắt Xích bên trong
private static class Node<E> {
    E item;         // Gói hàng (Dữ liệu)
    Node<E> next;   // Dây chỉ tới người đứng sau
    Node<E> prev;   // Dây chỉ tới người đứng trước
}
```

**Memory Layout (Cái Giá Cắt Cổ Của LinkedList):**
Tại sao thế giới hắt hủi LinkedList khi chứa dữ liệu lớn? Vì **Memory Overhead (Chi phí quản lý rác)** quá khủng khiếp.
- Trong `ArrayList`, 1 phần tử (con trỏ tham chiếu) chỉ tốn **4 bytes**.
- Trong `LinkedList`, MỖI phần tử phải được bọc trong 1 Object `Node`.
  - Kích thước 1 `Node`: Header (12 bytes) + `item` (4 bytes) + `next` (4 bytes) + `prev` (4 bytes) = **24 bytes / phần tử**.
👉 Chứa 1 triệu object trong ArrayList tốn thêm 4MB. Nhưng trong LinkedList tốn **24MB** rác. 1 triệu Node này văng rải rác tứ tung trên Heap, khiến Garbage Collector (GC) khóc thét khi quét, gây đứt gãy hệ thống (GC Pause).

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo rỗng (Mặc định)
- **`new LinkedList<>()`**
  - Khởi tạo 2 con trỏ `first` và `last` mang giá trị `null`, `size = 0`.
  - LinkedList không có khái niệm Capacity. Nó bành trướng bao nhiêu tùy ý miễn là JVM còn RAM để đẻ Node.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

#### 🔥 Deep Dive: `boolean add(E e)` / `void addLast(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn dữ liệu vào cuối danh sách.
- **Parameters:** `e` - Dữ liệu.
- **Return Value:** `true`.
- **Exceptions:** Trừ `OutOfMemoryError`, không văng ngoại lệ.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1) (Cấp phát đúng 1 Node).
- **Memory Impact:** Tạo mới 1 `Node` Object trên bộ nhớ Heap.
- **Thread Safety:** KHÔNG. Cực kỳ rủi ro gây đứt dây chuyền ngầm.
- **Execution Flow:** 
  Gài mắt xích vào đuôi: Tạo Node mới, con trỏ `prev` của nó trỏ vào `last` hiện tại, cập nhật `last` thành Node mới. Nếu mảng trống thì trỏ luôn `first` vào Node đó.
- **Java Code Example:**
  ```java
  List<String> ll = new LinkedList<>();
  ll.add("A");
  ```

#### 🔥 Deep Dive: `void add(int index, E element)`
- **Signature:** `public void add(int index, E element)`
- **Purpose:** Gài mắt xích vào vị trí giữa danh sách.
- **Parameters:** `index` (Vị trí), `element` (Dữ liệu).
- **Return Value:** `void`.
- **Exceptions:** `IndexOutOfBoundsException` nếu `index < 0 || index > size`.
- **Time Complexity:** O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Cấp phát 1 Node mới.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  Sử dụng Fractional Navigation chạy tới vị trí `index`. Cắt dây nối của thằng tại vị trí `index` với thằng đứng trước nó, nối 2 dây chéo vào Node mới.

#### 🔥 Deep Dive: `E get(int index)`
- **Signature:** `public E get(int index)`
- **Purpose:** Truy xuất dữ liệu tại mắt xích thứ `index`.
- **Parameters:** `index`.
- **Return Value:** `E` (Gói hàng bên trong Node).
- **Exceptions:** `IndexOutOfBoundsException`.
- **Time Complexity:** O(N). **THẢM HỌA** của LinkedList.
- **Space Complexity:** O(1).
- **Memory Impact:** Trượt trên RAM gây Cache Miss liên tục, không thân thiện với CPU.
- **Execution Flow:** 
  Dùng cơ chế **Fractional Navigation**: 
  - Nếu `index` nằm ở NỬA ĐẦU (`index < size/2`), chạy vòng lặp từ `first` xuôi tới.
  - Nếu `index` nằm ở NỬA SAU (`index >= size/2`), chạy vòng lặp từ `last` ngược lại.

#### 🔥 Deep Dive: `E poll()` / `E pop()` / `E removeFirst()`
- **Signature:** `public E poll()`
- **Purpose:** Lấy và xóa phần tử ở đỉnh (đầu) danh sách. Trái tim của cấu trúc Queue.
- **Parameters:** Không có.
- **Return Value:** Dữ liệu ở phần tử đầu tiên.
- **Exceptions:** `poll` sẽ trả `null` nếu mảng rỗng. `removeFirst`/`pop` ném `NoSuchElementException`.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Xóa tham chiếu của biến `item`, `next`, `prev` để GC dọn Node.
- **Execution Flow:** Cắt đứt con trỏ `first`, trỏ `first` vào thằng `next` của nó.

---

## 6. Internal Mechanism Rules (Sự cố Fractional Navigation)

Đừng lầm tưởng O(N) của `get(index)` trong LinkedList cũng nhanh như O(N) của Array.
Trong LinkedList, hành vi chạy vòng lặp `Node x = x.next` buộc CPU phải đi "săn" từng Object trên toàn bộ không gian Heap rộng lớn (bị phân mảnh). Quá trình này dẫn đến lỗi **CPU Cache Miss** nghiêm trọng, ép CPU phải đọc thẳng từ RAM với tốc độ chậm hơn hàng trăm lần so với đọc từ Cache L1 (Như mảng của ArrayList).

---

## 7. Performance Analysis Rules

| Thao tác | LinkedList | ArrayList |
|----------|------------|-----------|
| Truy cập ngẫu nhiên `get` | **Chậm kinh hoàng O(N)** | Siêu tốc O(1) |
| Chèn xóa 2 đầu (First/Last) | **O(1) Hoàn hảo tuyệt đối** | O(N) Đầu, O(1) Cuối |
| Chèn xóa giữa `add(index)` | O(N) Tìm kiếm Node | O(N) System.arraycopy |
| CPU Cache Locality | Tồi tệ (Cache Miss) | **Tuyệt đỉnh (Cache Hit)** |
| Rác GC | Khủng khiếp (Hàng ngàn Node object) | Tối thiểu |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Giới thiệu lớp cơ bản.
- **JDK 1.6:** Triển khai `Deque`, mở ra kỷ nguyên dùng LinkedList làm Queue chuẩn mực thay thế cho Vector cũ.
- **JDK 21:** Triển khai `SequencedCollection` hỗ trợ các hàm lấy ngược như `reversed()`, `removeFirst()`.

---

## 9. Interview Questions

**1. [Architecture] Tại sao chèn giữa `add(index)` của LinkedList vẫn là O(N)? Đáng lý phải là O(1) chứ?**
- **Giải thích / Trả lời:** Rất nhiều người học vẹt lý thuyết cấu trúc dữ liệu cơ bản bị nhầm lẫn. Thao tác ngắt dây nối 2 Node mới thì tốn O(1). NHƯNG để chạy con trỏ đến ĐÚNG VỊ TRÍ `index` đó trong một mảng Linked List (Không có RandomAccess), hệ thống bắt buộc chạy lặp từ Đầu (hoặc Đuôi) qua N/2 phần tử. Do đó độ phức tạp tổng cộng vẫn là O(N).

**2. [Troubleshooting] Ứng dụng ghi nhận CPU tăng cao khi gọi `Collections.binarySearch(linkedList, obj)`. Nguyên nhân do đâu?**
- **Giải thích / Trả lời:** Hàm Binary Search của Java dùng Reflection kiểm tra cờ `RandomAccess`. Do LinkedList không có, thuật toán chia đôi mảng siêu nhanh O(logN) bị hủy. Thay vào đó, nó giáng cấp (fallback) chạy tuyến tính O(N) thông qua Iterator. Do đó CPU bị vắt kiệt để dò dẫm con trỏ.

**3. [Design] LinkedList mạnh nhất khi được dùng để làm gì?**
- **Giải thích / Trả lời:** Dùng làm **Queue (Hàng Đợi FIFO)** hoặc **Stack (Ngăn Xếp LIFO)**. Ở các bài toán luôn thao tác Thêm/Xóa ở duy nhất 2 Đầu, LinkedList đạt O(1) siêu việt tuyệt đối. Nó không bao giờ bị khựng vì Resize mảng như ArrayList, giúp triệt tiêu hoàn toàn Max Latency Spikes (giật lag tức thời).

**4. [Basic] Hàm `clear()` của LinkedList tại sao không chỉ gán `first = null; last = null` mà phải lặp qua toàn bộ O(N) xóa từng Node?**
- **Giải thích / Trả lời:** Tránh rò rỉ rác (Memory Leak) và lỗi Loitering Objects. Nếu chỉ ngắt 2 con trỏ gốc, hàng vạn Node ở giữa VẪN trỏ chéo lẫn nhau (`prev`/`next`). Garbage Collector (GC) dù thông minh vẫn phải tốn cực kỳ nhiều sức lực tính toán đồ thị để nhận ra đây là Cụm rác khép kín. Xóa thủ công O(N) giúp dọn đường cho GC giải phóng RAM nhanh nhất.

**5. [Design] Giải thích cơ chế Fractional Navigation của LinkedList?**
- **Giải thích / Trả lời:** Trong phương thức nội bộ `node(index)`, thay vì luôn lặp từ đầu `first`, nó lấy `size >> 1` (chia đôi). Nếu `index` nhỏ hơn một nửa thì dò xuôi từ `first`. Nếu lớn hơn thì dò ngược từ `last`. Tốc độ được cải thiện tối đa giảm bớt 50% chặng đường.

---

## 10. Exercises

- **Basic:** Khởi tạo một `Queue` bằng LinkedList. Bơm 5 phần tử (offer). Lấy ra 2 phần tử (poll).
- **Implementation:** Viết một mã đo hiệu năng (`System.nanoTime()`). Bơm 1 triệu dữ liệu vào LinkedList. Gọi vòng lặp `for(int i=0; i<1000000; i++) { list.get(i); }`. Chiêm ngưỡng ứng dụng treo đứng vĩnh viễn (O(N^2)).

---

## 11. References & Cross References
- **See Also:** [58-ArrayList.md](58-ArrayList.md), [64-ArrayDeque.md](64-ArrayDeque.md).
- **Prerequisites:** [57-List.md](57-List.md), [63-Deque.md](63-Deque.md).
- **Official Documentation:** [LinkedList Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html).
