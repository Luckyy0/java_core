```yaml
Difficulty: Advanced
Prerequisites:
  - List Interface
  - Deque Interface
  - ArrayList
Estimated Reading Time: 90 min
Estimated Practice Time: 3 hours
Interview Frequency: Very High
Production Importance: High
Java Version:
  - 8
  - 11
  - 17
  - 21
```

# 59 - Danh sách Liên kết Kép (LinkedList) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.LinkedList` là triển khai cốt lõi nhất của cấu trúc dữ liệu **Danh sách liên kết kép (Doubly-Linked List)**.
Động lực thiết kế của LinkedList là tạo ra một cấu trúc có thể:
- **Thêm/Xóa phần tử ở hai đầu cực nhanh (O(1))** mà không bao giờ phải chịu rủi ro dãn nở mảng (resize) như ArrayList.
- Có khả năng hoạt động như một **Queue** (Hàng đợi) hoặc **Stack** (Ngăn xếp) nhờ việc cài đặt giao diện `Deque`.

Tuy nhiên, sự đánh đổi lại vô cùng đau đớn: Đánh mất khả năng truy cập ngẫu nhiên (O(1) Random Access) và chịu Overhead cực lớn về mặt dung lượng bộ nhớ.

## 2. Inheritance Hierarchy & Interfaces

```java
public class LinkedList<E>
    extends AbstractSequentialList<E>
    implements List<E>, Deque<E>, Cloneable, java.io.Serializable
```
- **`List<E>`**: Hợp đồng danh sách có thứ tự.
- **`Deque<E>`**: Hợp đồng hàng đợi 2 chiều (Double Ended Queue). Bắt buộc phải có các hàm `addFirst`, `pollLast`, `push`, `pop`...
- **`AbstractSequentialList<E>`**: Class cha cung cấp khung xương cho các cấu trúc dữ liệu yêu cầu truy cập *tuần tự* (chỉ duyệt được bằng Iterator).

*(Lưu ý: KHÔNG CÓ marker interface `RandomAccess` như ArrayList).*

## 3. Internal Data Structure & Memory Analysis

Nội thất bên trong LinkedList bao gồm 3 biến nội bộ và một lớp tĩnh đại diện cho mắt xích (Node):

```java
transient int size = 0;
transient Node<E> first; // Con trỏ đầu
transient Node<E> last;  // Con trỏ cuối

// Lớp nội bộ đại diện cho một mắt xích
private static class Node<E> {
    E item;
    Node<E> next;
    Node<E> prev;
    
    Node(Node<E> prev, E element, Node<E> next) {
        this.item = element;
        this.next = next;
        this.prev = prev;
    }
}
```

**Memory Analysis (Sự thảm họa về RAM):**
- Bản thân object `LinkedList` chiếm khoảng **24 bytes** (Header 12 bytes + size 4 bytes + first 4 bytes + last 4 bytes).
- NHƯNG, với MỖI một phần tử được thêm vào, LinkedList phải tạo ra một object `Node` mới.
- Kích thước của một `Node`:
  - Object Header: 12 bytes (JVM 64-bit).
  - Biến `item` (Reference): 4 bytes.
  - Biến `next` (Reference): 4 bytes.
  - Biến `prev` (Reference): 4 bytes.
  - Padding: 0 bytes (tổng là 24 bytes, tròn 8).
  - Tổng cộng: **24 bytes / phần tử**.
👉 Nếu bạn chứa 1 triệu số Integer trong ArrayList, bạn tốn 4MB cho mảng. Nhưng với LinkedList, bạn tốn thêm **24MB** chỉ cho việc lưu các mắt xích rác (overhead). Đây là chi phí khổng lồ, khiến LinkedList hiếm khi được khuyên dùng trong Production để lưu trữ lượng dữ liệu lớn.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo rỗng (Empty Initialization)
- **Cú pháp:** `new LinkedList<>()`
- **Java Code Example:**
  ```java
  List<String> list = new LinkedList<>();
  ```
- **Default Values:** `size = 0`, `first = null`, `last = null`.
- **Initialization Process:** Khởi tạo trực tiếp, cực nhẹ. Không có cấp phát mảng.
- **Memory Allocation:** Chỉ tốn 24 bytes cho chính đối tượng LinkedList.
- **Typical Usage:** Cách chuẩn mực nhất. (Lưu ý: LinkedList KHÔNG có constructor `new LinkedList(int capacity)` vì nó không có mảng tĩnh).

### 4.2. Khởi tạo từ Collection khác (Bulk Initialization)
- **Cú pháp:** `new LinkedList<>(Collection<? extends E> c)`
- **Java Code Example:**
  ```java
  List<String> source = List.of("Java", "Spring");
  LinkedList<String> list = new LinkedList<>(source);
  ```
- **Initialization Process:** Gọi `this()` (tạo rỗng), sau đó gọi `addAll(c)`. Toàn bộ danh sách nguồn sẽ được duyệt qua, biến thành các Node độc lập và móc nối lại thành một dây xích.
- **Memory Allocation:** Tốn N lần 24 bytes (N là số phần tử của mảng c).

### 4.3. Khởi tạo qua Stream API (Java 8+)
- **Cú pháp:** `Collectors.toCollection(LinkedList::new)`
- **Java Code Example:**
  ```java
  LinkedList<Integer> list = Stream.of(1, 2, 3)
                                   .collect(Collectors.toCollection(LinkedList::new));
  ```
- **Typical Usage:** Khi ép Stream phải gom dữ liệu về chính xác cấu trúc `LinkedList` thay vì `ArrayList` mặc định của `Collectors.toList()`.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. LinkedList có một lượng lớn hàm do phải phục vụ cả 2 interface `List` và `Deque`.

### 5.1. Nhóm Hàm Thêm Dữ Liệu (Insertion Methods)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn phần tử vào cuối danh sách.
- **Parameters:** `e` - phần tử cần chèn (cho phép null).
- **Return Value:** Luôn luôn `true`.
- **Exceptions:** Không.
- **Time Complexity:** O(1) tuyệt đối.
- **Space Complexity:** O(1) (cấp 1 Node 24 bytes).
- **Memory Impact:** Tốn vùng nhớ Heap cho Node mới.
- **Thread Safety:** KHÔNG. Cần đồng bộ hóa từ bên ngoài.
- **Execution Flow & Source Code Analysis:**
  Hàm này đơn thuần gọi hàm nội bộ `linkLast(e)`:
  ```java
  void linkLast(E e) {
      final Node<E> l = last;
      final Node<E> newNode = new Node<>(l, e, null);
      last = newNode;
      if (l == null) first = newNode;
      else l.next = newNode;
      size++; modCount++;
  }
  ```
  Quá trình này chỉ gồm các phép gán con trỏ (chưa tới 10 CPU instructions). Rất nhanh và không bao giờ bị nghẽn (Pause) vì dãn nở mảng như `ArrayList`.
- **Java Code Example:**
  ```java
  LinkedList<String> list = new LinkedList<>();
  list.add("Task 1");
  ```

#### 🔥 Deep Dive: `void addFirst(E e)` và `void addLast(E e)`
- **Signature:** `public void addFirst(E e)` / `public void addLast(E e)`
- **Purpose:** Chèn phần tử lên đỉnh (`first`) hoặc xuống đáy (`last`).
- **Time Complexity:** O(1).
- **Execution Flow:** `addFirst` gọi hàm nội bộ `linkFirst(e)`. `addLast` gọi `linkLast(e)`.
- **Source Code Analysis:** Chèn lên đầu LinkedList nhanh gấp hàng ngàn lần so với ArrayList (ArrayList chèn đầu mất O(N) vì phải đẩy ngược toàn bộ mảng lùi 1 ô). Trong LinkedList, chèn đầu chỉ là đổi con trỏ `first`.
- **Java Code Example:**
  ```java
  list.addFirst("Urgent Task");
  ```
- **Related Methods:** `push(e)`, `offerFirst(e)`.

#### 🔥 Deep Dive: `void add(int index, E element)`
- **Signature:** `public void add(int index, E element)`
- **Purpose:** Chèn phần tử vào một vị trí chỉ định.
- **Parameters:** `index` - vị trí chèn (từ 0 đến size). `element` - dữ liệu.
- **Exceptions:** `IndexOutOfBoundsException` nếu index < 0 hoặc > size.
- **Time Complexity:** **O(N)**. Chính xác là O(N/2).
- **Execution Flow:** 
  1. Gọi `checkPositionIndex(index)`.
  2. Nếu `index == size`, gọi `linkLast(element)`.
  3. Khác, gọi `linkBefore(element, node(index))`.
- **Source Code Analysis (Cú lừa kinh điển):** Rất nhiều lập trình viên nghĩ chèn vào giữa LinkedList là O(1). Sự thực, thao tác MÓC NODE là O(1), nhưng thao tác ĐI TÌM VỊ TRÍ để móc (hàm `node(index)`) lại là O(N). Java phải dùng vòng lặp chạy từ `first` đến đúng vị trí index rồi mới gài Node vào. Do đó, chèn giữa của LinkedList chậm không thua kém gì ArrayList, thậm chí chậm hơn vì chịu hiệu ứng Cache Miss thê thảm.
- **Java Code Example:**
  ```java
  LinkedList<String> list = new LinkedList<>(List.of("A", "C"));
  list.add(1, "B"); // Duyệt mất O(N/2) để tìm tới vị trí chữ C, chèn B vào trước C.
  ```
- **Best Practice:** Đừng dùng hàm này trong vòng lặp lớn. Nếu cần chèn nhiều ở giữa, hãy dùng `ListIterator`.

#### 🔥 Deep Dive: `boolean addAll(Collection<? extends E> c)` và `boolean addAll(int index, Collection<? extends E> c)`
- **Signature:** `public boolean addAll(Collection c)` / `public boolean addAll(int index, Collection c)`
- **Purpose:** Nối toàn bộ một Collection khác vào danh sách.
- **Time Complexity:** Mất O(N) (N là số phần tử của Collection c) + O(M/2) để tìm vị trí index (M là size của LinkedList).
- **Execution Flow:** Biến collection c thành mảng mảng object `c.toArray()`. Chạy vòng lặp for gài nối từng Node.
- **Java Code Example:**
  ```java
  list.addAll(List.of("X", "Y", "Z"));
  ```

---

### 5.2. Nhóm Hàm Hàng Đợi (Queue & Deque)

Đây là những hàm biến LinkedList thành Queue hoàn hảo.

#### 🔥 Deep Dive: `boolean offer(E e)`, `boolean offerFirst(E e)`, `boolean offerLast(E e)`
- **Purpose:** Tương tự như `add`, `addFirst`, `addLast`, nhưng thuộc về giao diện `Queue/Deque`. Trả về `false` nếu hàng đợi đầy.
- **Source Code Analysis:** Vì LinkedList KHÔNG bị giới hạn dung lượng (Unbounded), nên các hàm `offer` này luôn luôn gọi lệnh `add` và luôn `return true`. 
- **Java Code Example:**
  ```java
  Queue<Integer> q = new LinkedList<>();
  q.offer(10);
  ```

#### 🔥 Deep Dive: `E poll()`, `E pollFirst()`, `E pollLast()`
- **Purpose:** Lấy ra và xóa phần tử ở đầu/cuối. Nếu mảng rỗng thì **trả về null** (không văng lỗi).
- **Return Value:** Dữ liệu, hoặc `null`.
- **Time Complexity:** O(1).
- **Execution Flow:** Kiểm tra `first == null` -> return null. Khác -> gọi `unlinkFirst(first)`.
- **Java Code Example:**
  ```java
  Integer head = q.poll();
  ```
- **Best Practice:** Dùng `while (poll() != null)` để vét sạch Queue.

#### 🔥 Deep Dive: `E peek()`, `E peekFirst()`, `E peekLast()`
- **Purpose:** Chỉ xem phần tử đầu/cuối, KHÔNG XÓA.
- **Return Value:** `null` nếu mảng rỗng.
- **Time Complexity:** O(1). Bắt thẳng vào biến `first` hoặc `last`.
- **Java Code Example:**
  ```java
  if (q.peek() != null) System.out.println("Vẫn còn việc!");
  ```

#### 🔥 Deep Dive: `void push(E e)` và `E pop()`
- **Purpose:** Phục vụ giao diện Stack (LIFO).
- **Execution Flow:** `push(e)` gọi thẳng `addFirst(e)`. `pop()` gọi `removeFirst()`.
- **Exceptions:** `pop()` sẽ văng `NoSuchElementException` nếu ngăn xếp rỗng.
- **Java Code Example:**
  ```java
  Deque<String> stack = new LinkedList<>();
  stack.push("Tầng 1");
  System.out.println(stack.pop());
  ```

---

### 5.3. Nhóm Hàm Xóa (Deletion Methods)

#### 🔥 Deep Dive: `E removeFirst()` và `E removeLast()`
- **Signature:** `public E removeFirst()` / `public E removeLast()`
- **Exceptions:** `NoSuchElementException` nếu danh sách rỗng.
- **Time Complexity:** O(1).
- **Execution Flow:** 
  Gọi `unlinkFirst(first)`.
  Bên trong hàm `unlinkFirst`:
  ```java
  final E element = f.item;
  final Node<E> next = f.next;
  f.item = null;
  f.next = null; // help GC
  first = next;
  // ... xử lý next.prev = null
  return element;
  ```
  Quan trọng: Các con trỏ của Node bị gán bằng `null` để hỗ trợ Trình dọn rác (GC) thu hồi vùng nhớ ngay lập tức.
- **Java Code Example:**
  ```java
  list.removeFirst();
  ```

#### 🔥 Deep Dive: `E remove(int index)`
- **Signature:** `public E remove(int index)`
- **Purpose:** Xóa phần tử tại vị trí chỉ định.
- **Exceptions:** `IndexOutOfBoundsException`.
- **Time Complexity:** O(N) vì phải gọi hàm `node(index)` để duyệt tới nơi.
- **Java Code Example:**
  ```java
  list.remove(5); // Duyệt tới Node số 5 rồi gỡ móc nối.
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`, `boolean removeFirstOccurrence(Object o)`, `boolean removeLastOccurrence(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Xóa phần tử đầu tiên khớp với Object truyền vào.
- **Time Complexity:** O(N).
- **Execution Flow:** Duyệt một vòng lặp `for` chạy từ `first` đến `last`. Kiểm tra `o.equals(x.item)`. Khi thấy trùng khớp, gọi `unlink(x)` rồi ngắt vòng lặp (`return true`). Nếu Object truyền vào là `null`, nó so sánh bằng `x.item == null`.
- **Java Code Example:**
  ```java
  list.remove("Apple");
  ```

#### 🔥 Deep Dive: `void clear()`
- **Signature:** `public void clear()`
- **Time Complexity:** O(N).
- **Source Code Analysis:** Tại sao dọn sạch lại là O(N)? Đáng lẽ chỉ cần `first = null; last = null` là xong? 
  Không! Mã nguồn Java cẩn thận lặp qua TOÀN BỘ các Node, gán `item = null`, `next = null`, `prev = null`. Mục đích là phá nát cấu trúc, cắt đứt hoàn toàn dây liên kết để GC thu hồi từng cụm nhớ hiệu quả nhất, tránh tình trạng rò rỉ (Memory leak) do các Node vẫn còn móc vào nhau mồ côi trên Heap.

---

### 5.4. Nhóm Hàm Truy Cập & Cập Nhật (Access & Update)

#### 🔥 Deep Dive: `E get(int index)`
- **Signature:** `public E get(int index)`
- **Time Complexity:** **O(N)**. (Nỗi nhục lớn nhất của LinkedList).
- **Execution Flow:** 
  Gọi hàm cực kỳ quan trọng `node(index)`:
  ```java
  Node<E> node(int index) {
      if (index < (size >> 1)) { // Nếu index nằm ở nửa ĐẦU mảng
          Node<E> x = first;
          for (int i = 0; i < index; i++) x = x.next; // Lặp tới
          return x;
      } else { // Nếu index nằm ở nửa CUỐI mảng
          Node<E> x = last;
          for (int i = size - 1; i > index; i--) x = x.prev; // Lặp lùi
          return x;
      }
  }
  ```
- **CPU Cache Locality:** Thảm họa! CPU lấy Node 1 vào bộ đệm, nhưng Node 2 nằm tít phương trời nào trong thanh RAM. Mỗi lần lặp là một lần Cache Miss (chờ RAM chục nano-giây).
- **Java Code Example:**
  ```java
  String s = list.get(10); // Tuyệt đối tránh gọi hàm này trong vòng lặp.
  ```

#### 🔥 Deep Dive: `E set(int index, E element)`
- **Signature:** `public E set(int index, E element)`
- **Time Complexity:** O(N). Phải gọi `node(index)` tìm Node, rồi gán đè `x.item = element`. Trả về item cũ.
- **Java Code Example:**
  ```java
  list.set(0, "New Head");
  ```

#### 🔥 Deep Dive: `E getFirst()` và `E getLast()`
- **Signature:** `public E getFirst()` / `public E getLast()`
- **Exceptions:** `NoSuchElementException` nếu rỗng.
- **Time Complexity:** O(1) tinh khiết. Đâm thẳng vào con trỏ `first.item` / `last.item`.

---

### 5.5. Nhóm Hàm Truy Vấn (Query Methods)

#### 🔥 Deep Dive: `int indexOf(Object o)` và `int lastIndexOf(Object o)`
- **Signature:** `public int indexOf(Object o)`
- **Time Complexity:** O(N).
- **Execution Flow:** `indexOf` lặp tiến từ `first` đến `last`. `lastIndexOf` lặp lùi từ `last` về `first`. Dùng `equals` để so sánh.
- **Java Code Example:**
  ```java
  int pos = list.indexOf("Apple");
  ```

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Execution Flow:** Đơn giản là gọi `indexOf(o) != -1`.

#### 🔥 Deep Dive: `int size()`
- **Signature:** `public int size()`
- **Time Complexity:** O(1). Biến `size` đã được bảo trì (cộng/trừ) ngay khi gọi `add` hoặc `remove`.

#### 🔥 Deep Dive: `Object[] toArray()` và `<T> T[] toArray(T[] a)`
- **Time Complexity:** O(N). Lặp qua toàn bộ list và nhét dữ liệu vào mảng cứng `Array`.

---

## 6. Internal Mechanism Rules (Phân tích cốt lõi)

Mã nguồn `node(int index)` sử dụng thuật toán **Fractional Navigation** (Điều hướng phân số). Bằng cách dùng toán tử dịch bit `size >> 1` (chia 2). LinkedList tự biết được nếu người dùng gọi `get(90)` trong mảng 100, nó sẽ chạy ngược từ đuôi `last` về 10 bước (thay vì chạy từ đầu 90 bước). Điều này giảm tối đa một nửa chu kỳ CPU (O(N/2)), nhưng xét về tiệm cận Toán học thì vẫn là Big-O(N).

---

## 7. Performance Analysis Rules

| Thao tác | LinkedList | So sánh với ArrayList |
|----------|------------|-----------------------|
| `add(E)` | O(1) | Bằng nhau O(1). (ArrayList bị khựng O(N) khi resize). |
| `addFirst` | **O(1)** | LinkedList chiến thắng hủy diệt (ArrayList O(N)). |
| `add(index)`| O(N) | Chậm đều. Nhưng LinkedList có vẻ chậm hơn do Cache Miss tìm kiếm. |
| `get(index)`| **O(N)** | ArrayList chiến thắng hủy diệt O(1). |
| `remove(index)`| O(N) | Chậm đều. |
| Memory Overhead| **24 bytes / phần tử** | Quá nhẹ. Chỉ tốn con trỏ mảng tĩnh. |
| CPU Cache Hit | Cực thấp (Rải rác trên RAM) | Cực cao (Mảng phẳng) |

---

## 8. Version Evolution Rules

- **JDK 1.2:** Ra mắt cùng hệ sinh thái Collections.
- **JDK 1.6:** Bổ sung interface `Deque` (mang theo hàng loạt hàm `offer`, `poll`, `peek`, `push`, `pop`).
- **JDK 21:** Kế thừa interface mới toanh `SequencedCollection`, chính thức chuẩn hóa các thao tác thứ tự mà không cần viện tới Deque.

---

## 9. Interview Questions

**1. [Basic] Khi nào nên dùng LinkedList thay cho ArrayList?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về chọn lựa cấu trúc dữ liệu cơ bản.
- **Giải thích / Trả lời:** Chỉ nên dùng LinkedList khi hệ thống ĐẶC BIỆT chú trọng vào thao tác **Thêm/Xóa ở ĐẦU mảng (Queue/Stack)**. Chèn đầu ở LinkedList là O(1), trong khi ArrayList là O(N). Hoặc khi hệ thống có tần suất Insert quá lớn (liên tục stream data) và không muốn phải chịu sự chậm trễ (Latency Pause) sinh ra do cơ chế dãn nở cấp mảng mới (Resize) của ArrayList. Thực tế 99% dự án doanh nghiệp dùng ArrayList.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng "Chèn vào giữa LinkedList nhanh hơn ArrayList". Điều này sai ở thực tế (O(1) là móc node, nhưng tốn O(N) để chạy tới cái node đó).
- **Điểm cộng (Bonus):** Nêu bật việc LinkedList phù hợp để cài đặt các Hàng Đợi (Queue) vô tận không bị giới hạn bộ nhớ vật lý tĩnh.

**2. [Deep] Tại sao thao tác `get(int index)` trên LinkedList lại cực kỳ tồi tệ đối với CPU Cache?**
- **Mục đích của câu hỏi:** Kiểm tra sự am hiểu hệ thống máy tính (Low-level System) và CPU Cache Locality.
- **Giải thích / Trả lời:** LinkedList cấp phát các đối tượng `Node` trên không gian vùng nhớ Heap thông qua hàm `new`. Thuật toán cấp phát của HĐH sẽ vứt các Node này ở các địa chỉ RAM rời rạc ngẫu nhiên. Khi CPU cần đọc, nó lấy Node số 1 từ RAM lên bộ nhớ Cache siêu tốc L1/L2. Một khối Cache Line (thường 64 bytes) sẽ được tải lên, nhưng do Node 2 không nằm ngay cạnh Node 1 trên RAM, CPU bị **Cache Miss**. Nó phải vòng lại thanh RAM chậm chạp để tìm Node 2. Vòng lặp `for` get(index) trên LinkedList trở thành cỗ máy bào mòn CPU tàn nhẫn.ArrayList ngược lại, mảng liền kề giúp CPU Cache Hit ~100%.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói về Big-O O(N) mà không hề biết khái niệm Memory Locality.
- **Điểm cộng (Bonus):** Đưa ra giải pháp: Dùng `Iterator` để duyệt LinkedList sẽ cứu vãn phần nào vì Iterator duy trì trạng thái của Node hiện tại, không bắt CPU quét lại từ đầu mảng cho mỗi vòng lặp.

**3. [Troubleshooting] Làm sao để duyệt LinkedList nhanh nhất? Dùng `for (int i=0; i<size; i++)` gọi `get(i)` có ổn không?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm Code và tránh lỗi O(N^2) ngớ ngẩn.
- **Giải thích / Trả lời:** TUYỆT ĐỐI KHÔNG DÙNG vòng lặp chỉ số `for (int i=0)`. Bởi vì hàm `get(i)` bản thân nó đã mất O(N). Nếu lặp N lần, khối code của bạn biến thành độ phức tạp thảm họa **O(N^2)**. 100,000 phần tử sẽ mất hàng tỷ phép toán. Cách duyệt duy nhất đúng chuẩn là dùng `for-each` (bản chất là Iterator) với độ phức tạp **O(N)**.
- **Sai lầm hay gặp (Điểm trừ):** Viết vòng lặp for-index thông thường ra giấy thi.
- **Điểm cộng (Bonus):** Nếu phải sửa đổi mảng (xóa/chèn khi lặp), khuyên dùng `ListIterator` vì nó hỗ trợ xóa `O(1)` ngay tại vị trí con trỏ.

**4. [Basic] Sự khác biệt giữa `poll()` và `removeFirst()` trên LinkedList?**
- **Mục đích của câu hỏi:** Phân biệt hợp đồng của Deque/Queue và Exception handling.
- **Giải thích / Trả lời:** Cả hai đều xóa phần tử đầu. Nhưng nếu danh sách rỗng: `removeFirst()` sẽ văng `NoSuchElementException` (gây crash). Còn `poll()` sẽ trả về `null` một cách êm ái, tránh bị vỡ luồng.
- **Sai lầm hay gặp (Điểm trừ):** Không nhớ rõ cái nào ném lỗi, cái nào trả null.

**5. [System Design] Tại sao `Collections.binarySearch` lại từ chối thực hiện thuật toán nhị phân trên LinkedList và chạy tuần tự O(N) thay thế?**
- **Mục đích của câu hỏi:** Hiểu về Marker Interface `RandomAccess` và giới hạn của thuật toán.
- **Giải thích / Trả lời:** Tìm kiếm nhị phân chia đôi mảng yêu cầu khả năng "Nhảy cóc" tức thời (O(1)) tới vị trí chính giữa của danh sách. Tuy nhiên, LinkedList không thể nhảy cóc, nó phải duyệt chậm chạp. Trong mã nguồn, `Collections.binarySearch` kiểm tra xem list truyền vào có `instanceof RandomAccess` hay không. ArrayList có, nên nó chia đôi mảng. LinkedList không có, nên hàm này ép buộc nó phải xài một thuật toán tìm kiếm quét tuần tự O(N) chậm chạp (nhưng ít ra còn nhanh hơn việc cố chia đôi mảng O(N^2) trên LinkedList).
- **Sai lầm hay gặp (Điểm trừ):** Không biết Binary Search không hoạt động với LinkedList.
- **Điểm cộng (Bonus):** Phân tích `RandomAccess` chỉ là Marker Interface không có hàm nào bên trong, dùng riêng để định hướng các thuật toán Collections Utility.

## 10. Exercises

- **Basic:** Khởi tạo `LinkedList`. Dùng nó như một Stack. Đẩy (push) 3 chuỗi vào. Lấy ra (pop) và in kết quả.
- **Implementation:** Đo thời gian (Dùng `System.nanoTime()`) cho việc chèn 100,000 phần tử vào vị trí đầu tiên `addFirst(0, i)` giữa LinkedList và ArrayList. Trải nghiệm sự sụp đổ của ArrayList.
- **Refactoring:** Chuyển đổi vòng lặp `for (int i=0; i<list.size(); i++) { System.out.println(list.get(i)); }` thành dạng `Iterator` siêu tốc để làm quen với best practices trên LinkedList.

## 11. References & Cross References
- **See Also:** [58-ArrayList.md](58-ArrayList.md), [64-ArrayDeque.md](64-ArrayDeque.md).
- **Prerequisites:** [57-List.md](57-List.md), [63-Deque.md](63-Deque.md).
- **Official Documentation:** [LinkedList Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html).
