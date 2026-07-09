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
  - Java 1.2 (Ra mắt LinkedList)
  - Java 1.6 (Thêm Deque)
  - Java 21 (Thêm SequencedCollection)
```

# 59 - Danh sách Liên kết Kép (LinkedList) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `ArrayList` là vị vua tốc độ trong việc truy cập dữ liệu (nhờ sức mạnh của mảng liền kề), thì `LinkedList` lại là một bậc thầy uyển chuyển trong việc **Thêm/Xóa dữ liệu ở 2 đầu** mà không bao giờ lo sợ chuyện "Hết chỗ - Xây mảng mới" (Resize).
`java.util.LinkedList` là triển khai cốt lõi nhất của cấu trúc dữ liệu **Danh sách liên kết kép (Doubly-Linked List)**. Sự uyển chuyển của nó đến từ việc đánh đổi một cái giá cực đắt về Không Gian Bộ Nhớ (Memory Overhead) và thời gian truy cập ngẫu nhiên thảm họa O(N).
Kết thúc bài này, bạn sẽ nắm vững cấu trúc `Node` nội bộ, nguyên lý Fractional Navigation chia đôi mảng, cách biến `LinkedList` thành Queue/Stack hoàn hảo, và hiểu rõ lý do 99% các dự án thực tế đều khuyên tránh xa cấu trúc này nếu không thật sự cần thiết.

## 2. Anatomy (Giải Phẫu Lớp)

**Chữ Ký (Signature):**
```java
public class LinkedList<E>
    extends AbstractSequentialList<E>
    implements List<E>, Deque<E>, Cloneable, java.io.Serializable
```
- **`List<E>`**: Kế thừa khả năng truy cập qua `index` của mảng.
- **`Deque<E>`**: Hợp đồng Hàng đợi 2 chiều (Double Ended Queue). LinkedList bắt buộc phải triển khai các hàm mạnh mẽ như `addFirst`, `pollLast`, `push`, `pop`.
- **Thiếu Vắng Lớn Nhất:** KHÔNG CÓ interface `RandomAccess` như ArrayList. Điều này báo hiệu tốc độ truy cập nhảy cóc cực chậm.

## 3. Core Concept (Khái Niệm Cốt Lõi: Mắt Xích)

Không có mảng tĩnh nào ở đây cả. Dữ liệu của LinkedList bị phân mảnh khắp nơi trên Heap, được kết nối với nhau bằng các Sợi Dây Chuyền (Con trỏ).

```java
transient int size = 0;
transient Node<E> first; // Con trỏ chỉ vào đầu dây chuyền
transient Node<E> last;  // Con trỏ chỉ vào cuối dây chuyền

// Cấu trúc 1 Mắt Xích
private static class Node<E> {
    E item;         // Gói hàng
    Node<E> next;   // Dây chỉ tới người đứng sau
    Node<E> prev;   // Dây chỉ tới người đứng trước
    
    Node(Node<E> prev, E element, Node<E> next) {
        this.item = element;
        this.next = next;
        this.prev = prev;
    }
}
```

## 4. Key Methods (Nhóm Phương Thức Cốt Lõi)

Vì phục vụ 2 mục đích (Danh sách & Hàng đợi), LinkedList có số lượng hàm đồ sộ:

**Chức năng Danh Sách (List API):**
- `add(E)`: Gắn thêm 1 mắt xích vào Đuôi.
- `add(index, E)`: Gắn mắt xích vào Giữa.
- `get(index)`: Truy xuất dữ liệu tại mắt xích thứ `index`.
- `remove(index)`: Tháo gỡ mắt xích ra khỏi xích.

**Chức năng Hàng Đợi / Ngăn Xếp (Deque API - Siêu Nhanh):**
- `addFirst(E)` / `push(E)`: Đẩy dữ liệu lên đỉnh.
- `addLast(E)` / `offer(E)`: Đẩy dữ liệu xuống đáy.
- `removeFirst()` / `poll()` / `pop()`: Lấy và xóa dữ liệu trên đỉnh.
- `removeLast()`: Lấy và xóa dữ liệu dưới đáy.
- `peek()` / `getFirst()`: Nhìn trộm dữ liệu trên đỉnh (không xóa).

## 5. Time & Space Complexity (Bẫy Hiệu Năng)

| Thao Tác | Big O | Giải Thích Chi Tiết |
| :--- | :--- | :--- |
| **`add(value)`** (Cuối/Đầu) | **O(1)** | Nhanh tuyệt đối. Chỉ tốn 3 phép gán con trỏ. KHÔNG BAO GIỜ bị khựng lại dãn nở mảng như ArrayList. |
| **`get(index)`** | **O(N)** | THẢM HỌA. Phải xuất phát từ `first` và lặp qua từng Node một để đếm đủ `index` bước. |
| **`add(index, val)`** | **O(N)** | THẢM HỌA LỪA ĐẢO. Việc gài mắt xích mất O(1), nhưng việc ĐI TÌM đến đúng vị trí đó mất O(N/2). |
| **`remove(index)`** | O(N) | Giống như chèn giữa, phải dò dẫm con trỏ. |
| **`removeFirst/Last()`** | **O(1)** | Tháo mắt xích 2 đầu cực tốc độ. Trùm làm Queue/Stack là vì vậy. |

## 6. Memory Impact (Cái Giá Cắt Cổ Của LinkedList)

Tại sao thiên hạ hắt hủi LinkedList trong lưu trữ dữ liệu lớn? Vì Memory Overhead (Chi phí quản lý) quá khủng khiếp.
- Trong ArrayList, 1 phần tử chỉ tốn 4 bytes (con trỏ tham chiếu nằm trong mảng).
- Trong LinkedList, MỖI phần tử phải bọc trong 1 Object `Node`. 
  - Kích thước 1 `Node`: Header (12 bytes) + `item` (4 bytes) + `next` (4 bytes) + `prev` (4 bytes) = **24 bytes / phần tử**.
👉 Chứa 1 triệu user trong ArrayList tốn 4MB rác. Trong LinkedList tốn **24MB** rác. 
👉 Hơn thế nữa, 1 triệu Node này văng rải rác tứ tung trên Heap, khiến trình dọn rác (GC) khóc thét khi phải quét và dọn dẹp chúng.

## 7. Thread Safety (Cảnh Báo Đa Luồng)

Hoàn toàn **Không Thread-Safe**. Nếu luồng 1 đang chạy lệnh `linkLast` chưa xong, luồng 2 cũng gọi `linkLast`, sợi dây chuyền `prev/next` sẽ bị đan chéo vào nhau gây nát cấu trúc dữ liệu. 
Giống ArrayList, lặp qua LinkedList bằng For-Each mà có cấu trúc thay đổi ngầm sẽ văng `ConcurrentModificationException`.

## 8. Execution Flow (Thuật Toán Link & Unlink)

Thao tác gài mắt xích vào đuôi `linkLast(E e)` diễn ra ra sao?
1. Lấy biến cục bộ giữ lại `last` Node hiện tại: `final Node<E> l = last;`
2. Tạo Node mới, con trỏ `prev` chỉ về `l`, con trỏ `next` là `null`.
3. Trỏ cập nhật biến toàn cục `last` = Node mới.
4. Nếu danh sách đang trống (`l == null`), trỏ luôn `first` = Node mới. 
5. Nếu không rỗng, nối dây người đi trước: `l.next` = Node mới.
6. Tăng `size++` và `modCount++`.
(Chưa tới 10 phép toán CPU, nhanh đến kinh ngạc, không cấp phát mảng).

## 9. Source Code Analysis (Fractional Navigation)

Làm sao hàm `get(index)` của LinkedList được tối ưu hóa?
Thay vì lặp một cách ngốc nghếch từ đầu đến cuối, các kỹ sư viết hàm `node(int index)` sử dụng **Fractional Navigation**:

```java
Node<E> node(int index) {
    // Dịch bit chia 2: Nếu vị trí tìm nằm ở NỬA ĐẦU mảng
    if (index < (size >> 1)) {
        Node<E> x = first;
        for (int i = 0; i < index; i++)
            x = x.next; // DUYỆT TỚI
        return x;
    } else { // Nếu vị trí nằm ở NỬA SAU mảng
        Node<E> x = last;
        for (int i = size - 1; i > index; i--)
            x = x.prev; // DUYỆT LÙI
        return x;
    }
}
```
Nhờ cơ chế này, tốc độ truy cập luôn được giảm thiểu TỐI ĐA MỘT NỬA chặn đường. Nếu mảng 100 phần tử, tìm vị trí số 90 nó sẽ xuất phát từ Đuôi chạy lùi 10 bước.

## 10. Code Example (Queue & Stack Usage)

Khi code LinkedList, hãy khai báo Giao diện (Interface) cho chuẩn với chức năng muốn dùng. Đừng nhồi nhét.

```java
import java.util.LinkedList;
import java.util.Queue;
import java.util.Deque;

public class LinkedListDemo {
    public static void main(String[] args) {
        // 1. DÙNG NHƯ HÀNG ĐỢI (QUEUE - FIFO)
        Queue<String> queue = new LinkedList<>();
        queue.offer("Khách số 1"); // Xếp hàng
        queue.offer("Khách số 2");
        System.out.println(queue.poll()); // Trả về "Khách số 1"
        
        // 2. DÙNG NHƯ NGĂN XẾP (STACK - LIFO)
        Deque<String> stack = new LinkedList<>();
        stack.push("Tầng 1");
        stack.push("Tầng 2");
        System.out.println(stack.pop()); // Trả về "Tầng 2"
        
        // 3. XỬ LÝ LỖI ÊM ÁI (Không văng Exception)
        Queue<String> emptyQ = new LinkedList<>();
        // emptyQ.removeFirst(); // ❌ CRASH: NoSuchElementException
        System.out.println(emptyQ.poll()); // ✅ Trả về null an toàn.
    }
}
```

## 11. Interview Questions

**1. [Kiến Trúc] Tại sao LinkedList chèn ở giữa (insert middle) lại có độ phức tạp Big-O là O(N)?**
- **Mục đích:** Bẫy các ứng viên học vẹt lý thuyết C++ (Chèn Node là O(1)).
- **Giải thích / Trả lời:** Mặc dù thao tác cắt và nối lại con trỏ `prev/next` chỉ tốn O(1), nhưng để CHẠY ĐƯỢC TỚI đúng con Node ở giữa đó, Java bắt buộc phải duyệt tuần tự từ đầu mảng qua từng Node một (mất O(N) thời gian). Sự kết hợp này biến tổng thời gian chèn thành O(N). Không hề nhanh hơn ArrayList.

**2. [Hiệu Năng] CPU Cache Locality của LinkedList so với ArrayList như thế nào?**
- **Mục đích:** Đánh giá hiểu biết sâu về Low-level Computer Science.
- **Giải thích / Trả lời:** Rất tồi tệ. ArrayList lưu dữ liệu liên tiếp trên một thanh RAM phẳng, CPU sẽ "Load sẵn" (Cache Hit) hàng ngàn phần tử lên L1/L2 Cache để đọc cực lẹ. Ngược lại, LinkedList tạo các Node bằng lệnh `new`, hệ điều hành sẽ rải rác các Node này ở các địa chỉ ngẫu nhiên trên Heap. Khi chạy lặp `next`, CPU trượt Cache liên tục (Cache Miss), phải quay về thanh RAM chậm chạp lấy từng khúc một. Vòng lặp LinkedList chậm hơn ArrayList cả chục lần.

**3. [Thực Chiến] Bạn cần lưu trữ log lỗi (Error Logs) trên Server chạy 24/7. Yêu cầu: Lưu tối đa 100,000 logs gần nhất, cứ log mới vào thì đẩy log cũ nhất ra ngoài (FIFO). Bạn chọn ArrayList hay LinkedList?**
- **Mục đích:** Ứng dụng O(1) của Deque.
- **Giải thích / Trả lời:** BẮT BUỘC dùng `LinkedList` (hoặc ArrayDeque). Tại sao? Vì hệ thống luôn thêm ở 1 đầu và xóa ở 1 đầu. Nếu dùng `ArrayList`, thao tác xóa phần tử cũ nhất `remove(0)` sẽ mất O(N), kích hoạt `System.arraycopy` dời dồn 99.999 phần tử lên, gây treo server lập tức. LinkedList tháo móc nối 2 đầu trong chớp mắt O(1).

**4. [Giải Thuật] Hàm `Collections.binarySearch` hoạt động trên LinkedList như thế nào?**
- **Mục đích:** Hiểu về Marker Interface `RandomAccess`.
- **Giải thích / Trả lời:** Hàm BinarySearch của Java tự nhận diện tham số truyền vào có mang dòng máu `RandomAccess` hay không. ArrayList có, nó sẽ chạy thuật toán chia đôi mảng (O(logN)). LinkedList KHÔNG CÓ `RandomAccess`. Java từ chối chạy chia đôi mảng vì thao tác `get(mid)` của LinkedList cực chậm, mà sẽ chuyển sang chạy tìm kiếm tuyến tính Iterator O(N) chậm chạp bù lại.

**5. [Khái Niệm] Hàm `clear()` của LinkedList hoạt động như thế nào? Có phải chỉ cần gán first=null, last=null là xong không?**
- **Mục đích:** Đánh giá hiểu biết về rò rỉ bộ nhớ (Memory Leak) và Garbage Collection.
- **Giải thích / Trả lời:** Không! Mã nguồn hàm `clear()` lặp qua TẤT CẢ các Node và gán `item = null`, `next = null`, `prev = null`. Việc này tiêu tốn O(N) thời gian. Tại sao phải làm vậy? Để CẮT ĐỨT HẾT TẤT CẢ LIÊN KẾT, giúp thuật toán dọn rác (GC) đánh dấu rác nhanh hơn, không bị rối bởi các Object vẫn đang tham chiếu chéo nhau, phòng tránh rò rỉ bộ nhớ vi tế.

## 12. Exercises

- **Basic:** Tạo `Queue<Integer>` từ LinkedList. Enqueue 5 số, Dequeue 5 số ra và in màn hình.
- **Implementation:** Viết một Benchmark Code (Dùng `System.nanoTime()`). Khởi tạo 1 ArrayList 100,000 phần tử và 1 LinkedList 100,000 phần tử. Dùng vòng lặp `for (int i=0; i<100000; i++)` gọi `get(i)` trên cả 2 danh sách. Chờ đợi và chiêm ngưỡng sự hủy diệt CPU của LinkedList.
- **Architecture (Khó):** (Chế tạo Iterator tùy chỉnh). Hãy tự tạo một Inner class tên là `Node` với prev/next/value. Sau đó cấp phát bằng tay 3 Node A, B, C và móc chúng lại với nhau. Viết 1 hàm nhận vào Node đầu tiên và chạy vòng lặp `while(node != null)` để in ra toàn bộ giá trị.

## 13. References & Cross References
- **See Also:** [58-ArrayList.md](58-ArrayList.md), [64-ArrayDeque.md](64-ArrayDeque.md).
- **Prerequisites:** [57-List.md](57-List.md), [63-Deque.md](63-Deque.md).
- **Official Documentation:** [Class LinkedList (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html).
