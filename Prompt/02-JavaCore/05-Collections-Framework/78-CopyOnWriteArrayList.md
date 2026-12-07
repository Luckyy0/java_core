```yaml
Difficulty: Advanced
Prerequisites:
  - ArrayList
  - Mutex (ReentrantLock)
  - Volatile & JMM
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: High (Chuyên dùng cho mảng Read-Heavy: VD Cấu hình, Danh sách Listener)
Java Version:
  - 1.5
```

# 78 - Mảng Nhân Bản Khởi Ghi (CopyOnWriteArrayList) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.concurrent.CopyOnWriteArrayList` là một cấu trúc dữ liệu mang tính Cách Mạng và "Điên Rồ" nhất của JDK 1.5.
**Động lực thiết kế:** Trong hệ thống phần mềm, có những danh sách cực kỳ đặc biệt: Tỉ lệ ĐỌC (Read) chiếm 99%, tỉ lệ GHI (Write) chiếm 1%. 
- *Ví dụ 1:* Danh sách các API Endpoint cho phép truy cập. Mọi luồng Request đều ùa vào Đọc danh sách này. Thi thoảng 1 năm Admin mới Sửa lại danh sách 1 lần.
- *Ví dụ 2:* Danh sách các Observer/Listeners (Lắng nghe sự kiện) trong UI.
Nếu dùng `Collections.synchronizedList()` ➔ Nó dùng Khóa Toàn Cục để chặn mọi luồng Đọc. 10.000 user ùa vào đọc sẽ phải Xếp Hàng chờ nhau ➔ Hệ thống sụp đổ vì Nghẽn Cổ Chai (Bottleneck).

Để giải quyết, JDK tạo ra chiến thuật **Copy-On-Write (Bản sao khi Ghi)**.
Luật chơi: **ĐỌC THÌ THẢ CỬA KHÔNG KHÓA. NHƯNG HỄ MUỐN GHI/SỬA ➔ NÓ SẼ COPY RA MỘT MẢNG HOÀN TOÀN MỚI**.
Nhờ đó, luồng Đọc không bao giờ bị chặn, không bao giờ bị văng lỗi đứt gãy dữ liệu (ConcurrentModificationException).

## 2. Inheritance Hierarchy & Interfaces

```java
public class CopyOnWriteArrayList<E>
    implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```
Chú ý: Chữ `RandomAccess` chứng tỏ nó dùng Mảng Phẳng (Flat Array) và cho phép truy xuất `get(index)` bằng tốc độ O(1) tinh khiết.

## 3. Internal Data Structure & Memory Analysis

```java
// Ổ khóa ReentrantLock (Độc quyền chỉ dành cho hội những thằng Thích Sửa)
final transient ReentrantLock lock = new ReentrantLock();

// Trái tim của hệ thống: Mảng Vật lý Flat Array (volatile)
private transient volatile Object[] array;
```

**Memory Layout:**
Kích thước mảng luôn luôn KHÍT VỪA VẶN với số lượng phần tử. (Nếu có 10 phần tử ➔ length = 10. Không có Capacity dư thừa phòng hờ như ArrayList).
Chìa khóa phép thuật là chữ **`volatile`**. Khi một Luồng Ghi vứt bỏ mảng Cũ, quăng Mảng Mới vào ➔ Chữ `volatile` ép RAM xả tín hiệu xuyên thẳng qua CPU Cache, báo cho toàn bộ Luồng Đọc biết ngay lập tức: "Ê, tao mới đổi bảng số liệu mới nha, tụi bây đọc bảng mới đi".

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Rỗng Mặc Định
- **`new CopyOnWriteArrayList<>()`**
  - *Java Code Example:* `List<String> configs = new CopyOnWriteArrayList<>();`
  - Khởi tạo ra một mảng Object có chiều dài **bằng 0**. (Chứ không phải 10 như ArrayList). Nó cực kỳ tiết kiệm bộ nhớ khi rỗng.

### 4.2. Khởi tạo Bốc Data Từ Mảng Cũ
- **`new CopyOnWriteArrayList<>(Collection<? extends E> c)`**
  - Tạo ra bản sao chính xác và y hệt mảng cũ.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Sự bạo lực của việc Ghi (Copy) và sự thanh thoát của việc Đọc.

### 5.1. Nhóm Hàm Đọc (Cực Đỉnh - Read Operations)

#### 🔥 Deep Dive: `E get(int index)`
- **Signature:** `public E get(int index)`
- **Purpose:** Truy cập thẳng vào Vị trí Chỉ mục mảng để đọc dữ liệu.
- **Parameters:** `index` (Từ 0 đến size-1).
- **Return Value:** Phần tử nằm tại đó.
- **Exceptions:** `IndexOutOfBoundsException` nếu lọt biên.
- **Time Complexity:** **O(1)** (Tốc độ tối đa của Mảng).
- **Space Complexity:** O(1).
- **Memory Impact:** KHÔNG CHẠM RAM.
- **Thread Safety:** CÓ. **LOCK-FREE (Không có bất kỳ ổ khóa nào)**.
- **Execution Flow:** 
  Lấy mảng `Object[] elements = getArray()`. Trả về `elements[index]`.
- **Source Code Analysis:** Chú ý, nó không hề có từ khóa `synchronized`. 1 Vạn luồng cùng nhào vào Đọc `get(5)` thì CPU cũng phân luồng nhẹ nhàng như mảng trơn. Nếu lúc đang đọc mà có luồng khác gọi `remove()`, mảng CŨ vẫn CÒN TỒN TẠI TRONG RAM, luồng đọc sẽ Cứ Đọc Chốt số liệu trên Mảng Cũ đó. Xong xuôi nó nhả tham chiếu mảng cũ cho Garbage Collector hốt rác sau. An toàn tuyệt đối.
- **Java Code Example:**
  ```java
  List<String> list = new CopyOnWriteArrayList<>();
  String val = list.get(0);
  ```

#### 🔥 Deep Dive: `int size()`
- **Signature:** `public int size()`
- **Purpose:** Đếm quân số.
- **Time Complexity:** **O(1)**. Hoàn toàn không đếm for lặp.
- **Execution Flow:** `return getArray().length;`. Vì mảng luôn khít vừa vặn (Không có Capacity ảo), nên length chính là size. Siêu nhanh!

---

### 5.2. Nhóm Hàm Ghi Đổi (Cực Đoan - Write Operations)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Ghi đè chèn dữ liệu vào Cuối mảng.
- **Parameters:** `e` (Cho phép nhét null).
- **Return Value:** `true` (Luôn thành công).
- **Exceptions:** Không.
- **Time Complexity:** **O(N)**. RẤT TỒI TỆ VÀ CHẬM CHẠP.
- **Space Complexity:** O(N) (Luôn phải vứt mảng cũ đẻ mảng mới).
- **Memory Impact:** **Bão rác (Garbage Storm).** Sinh ra một mảng MỚI TOANH để GC phải hốt mảng cũ.
- **Thread Safety:** CÓ. Được bảo vệ bằng khóa độc quyền `ReentrantLock`.
- **Execution Flow:** 
  1. `lock.lock();` (Chặn đứng mọi luồng Ghi khác lại. Nhưng KHÔNG CHẶN luồng Đọc).
  2. Rút mảng Cũ (Đang có length = N).
  3. Dùng `Arrays.copyOf()` chế tạo ra một Mảng Mới Toanh (Có length = N + 1). (VD Cũ 1000 ô, đẻ ra mảng mới 1001 ô).
  4. Đổ toàn bộ N dữ liệu từ Cũ sang Mới.
  5. Nhét phần tử `e` vào ô cuối cùng `[N]`.
  6. **ĐÁNH TRÁO LINH HỒN:** Gán `array = newArray`. (Vì `array` là biến volatile, Mọi luồng Đọc ở giây phút này sẽ lập tức thấy mảng mới ngay).
  7. `lock.unlock();`. Mảng Cũ chính thức trở thành Rác chờ GC dọn.
- **Source Code Analysis:** Đây là Triết lý "Copy-On-Write". Bạn thấy cái giá phải trả quá đắt đúng không? Muốn chèn 1 cái mà phải Copy 1000 cái. Đúng vậy, nó được tạo ra ĐỂ HẠN CHẾ VIỆC GHI. Đừng mang nó đi làm Thuật toán xếp lịch lặp vòng add/remove.
- **Java Code Example:**
  ```java
  List<String> config = new CopyOnWriteArrayList<>();
  config.add("localhost"); // Chấp nhận chậm 1 nhịp vì ít khi thay đổi.
  ```

#### 🔥 Deep Dive: `E remove(int index)`
- **Signature:** `public E remove(int index)`
- **Purpose:** Xóa ở 1 Tọa độ.
- **Time Complexity:** **O(N)**.
- **Execution Flow:** 
  1. `lock.lock()`.
  2. Chế tạo mảng mới có length = N - 1.
  3. Nếu xóa ở Giữa ➔ Copy 2 khúc. (Khúc đầu từ `0 -> index`, khúc đuôi từ `index+1 -> end`) đắp vào Mảng Mới.
  4. Đánh tráo linh hồn.
  5. `unlock()`. Rất Đắt Đoạn CPU.

#### 🔥 Deep Dive: `E set(int index, E element)`
- **Signature:** `public E set(int index, E element)`
- **Purpose:** Sửa đổi tại 1 Tọa độ.
- **Time Complexity:** **O(N)**.
- **Execution Flow:** 
  Ngay cả việc Sửa Đổi 1 ô Giá trị cũng tàn bạo y hệt. Nó không chọc vào sửa mảng cũ (Vì sợ thằng khác đang Đọc). Nó vẫn `lock()`, Copy nguyên mảng 1000 ô ra, đổi số ở ô 500, rồi Tráo Mảng.

---

### 5.3. Nhóm Hàm Duyệt Mảng (Iterator Không Bao Giờ Chết)

#### 🔥 Deep Dive: `Iterator<E> iterator()`
- **Signature:** `public Iterator<E> iterator()`
- **Purpose:** Quét sạch mảng, VÀ HỨA RẰNG KHÔNG BAO GIỜ VĂNG LỖI CONCURRENT.
- **Return Value:** Hàm lặp Snapshot (Chụp ảnh).
- **Exceptions:** KHÔNG có vụ quăng `ConcurrentModificationException`.
- **Time Complexity:** Tùy vòng lặp O(N). Hàm khởi tạo trả về tốn O(1).
- **Execution Flow:** 
  Bí quyết Vĩ đại: Hàm này tạo ra một `COWIterator`. Nó Cầm Luôn cái Tham Chiếu (Pointer) của Mảng CŨ TẠI THỜI ĐIỂM CHẠY HÀM (Snapshot). 
  Dù sau đó Mảng gốc có bị thêm/xóa bao nhiêu lần (Bị tráo Mảng mới), thì cái Vòng Lặp này vẫn an nhiên tự tại bơi trên Mảng Cũ đã chết. Đảm bảo dữ liệu Đọc là An Toàn nhưng SẼ LÀ DỮ LIỆU CŨ (Stale Data).
- **Source Code Analysis:** 
  Hàm `iterator.remove()` BỊ CẤM TIỆT (Văng `UnsupportedOperationException`). Bạn KHÔNG THỂ vừa duyệt Iterator vừa Xóa phần tử trên CopyOnWriteArrayList.

---

## 6. Internal Mechanism Rules (Lỗi Dữ Liệu Lỗi Thời - Stale Data)

Đỉnh cao của CopyOnWriteArrayList là **Hành Vi Snapshot (Chụp Ảnh Tức Thời)**.
Nếu Luồng A (Đọc) lấy ra cái `Iterator` (Lúc 12:00). Mảng có ["A", "B"].
Lúc 12:01, Luồng B nhảy vào chèn `add("C")`. Mảng vật lý mới được đẻ ra là ["A", "B", "C"]. Mảng cũ ["A", "B"] bị bỏ.
Nhưng Luồng A vẫn còn giữ Chìa khóa vào Mảng Cũ. Vòng lặp của Luồng A cứ in ra "A" và "B". XONG! Không hề văng lỗi CME, nhưng KHÔNG IN RA CHỮ "C".
👉 Đây là Hệ Quả đánh đổi (Trade-off): Bạn có Lỗi Dữ Liệu Lỗi Thời (Stale Data), đổi lại Không Bao Giờ Nghẽn Luồng Đọc. Rất phù hợp với Danh sách Cấu hình Web (Chờ 5 phút sau tải lại vẫn được).

---

## 7. Performance Analysis Rules

| Tiêu chí | CopyOnWriteArrayList | ArrayList (Bọc Synchronized) | Vector Cổ Đại |
|----------|----------------------|------------------------------|---------------|
| Đọc (get/iterator)| **O(1) Siêu Cấp Tốc Độ Không Khóa** | O(1) Chậm (Bị khóa chặn họng) | O(1) Bị Khóa |
| Ghi (add/remove) | **O(N) Cực Bạo Lực, Bão GC** | O(1/N) (Tùy dãn mảng) | O(1/N) |
| Đứt gãy (CME) | **Tuyệt Đối Không Văng** | Văng Bể Đầu Nếu Có Luồng Phá | Văng Chắc Chắn |
| Rác RAM (Memory) | **Tốn Siêu Khủng Khi Ghi (Copy 100%)**| Rất ít | Ít |

**Kết luận Bất Hủ:** CHỈ SỬ DỤNG TRONG KỊCH BẢN READ-HEAVY (99% Đọc, 1% Ghi). Nếu Dùng Cho Bài Toán Chat Dữ Liệu Liên Tục, MÁY CHỦ SẼ NỔ GC VÀ CHÁY RAM NGAY LẬP TỨC.

---

## 8. Version Evolution Rules
- **JDK 1.5:** Ra đời dưới bàn tay Doug Lea. Phục vụ hệ sinh thái Concurrency.
- **JDK 1.8:** Implement API Lambda (như `forEach`), giúp Snapshot Iterator bộc lộ sức mạnh chức năng một cách tuyệt hảo.

---

## 9. Interview Questions

**1. [Deep] Trình bày cơ chế "Chụp Ảnh Tức Thời" (Snapshot Iterator) của CopyOnWriteArrayList? Tại sao nó không ném `ConcurrentModificationException`?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến thức lõi Concurrency.
- **Giải thích / Trả lời:** Hàm `iterator()` của COW_ArrayList chộp lấy con trỏ mảng Tại Ngay Thời Điểm Gọi. Cấu trúc của COW là mỗi lần Ghi (`add`/`set`) nó sẽ KHÔNG đè lên mảng cũ, mà nó Copy ra một Mảng Mới 100% rồi tráo (Swap) biến tham chiếu gốc. Do đó, cái Mảng Cũ tuy bị mảng gốc từ chối, nhưng nó vẫn nằm trên RAM và bị Iterator Giam Giữ. Vòng lặp sẽ duyệt an toàn trên cái Xác Mảng Cũ đó mà không sợ bất kỳ luồng Ghi nào nhảy vào phá. Chính vì vậy, nó KHÔNG CẦN và KHÔNG BAO GIỜ ném lỗi `ConcurrentModificationException`.

**2. [System Design] Có nên dùng `CopyOnWriteArrayList` để làm một Hàng Đợi (Queue) cho 10.000 Luồng cùng Bắn Data vào liên tục không?**
- **Mục đích của câu hỏi:** Bẫy Anti-Pattern.
- **Giải thích / Trả lời:** TUYỆT ĐỐI KHÔNG. Máy chủ sẽ Crash vì OutOfMemory và GC Pause. Đặc thù của cấu trúc này là O(N) khi Ghi. 10.000 luồng Ghi thì nó phải Clone (Nhân bản) mảng 10.000 lần bằng vòng lặp Memory Copy, sinh ra Hàng Tỷ rác Object trên Heap trong 1 giây. Hàng Đợi đa luồng phải dùng `ConcurrentLinkedQueue` (Dùng CAS Link Node) hoặc `ArrayBlockingQueue` (Dùng mảng phẳng có khóa).

**3. [Troubleshooting] Có cách nào gọi `remove()` bên trong Vòng Lặp `Iterator` của `CopyOnWriteArrayList` không?**
- **Mục đích của câu hỏi:** API constraint.
- **Giải thích / Trả lời:** KHÔNG. Hàm `iterator.remove()` bị tước quyền (Throws `UnsupportedOperationException`). Bạn đang bơi trên Mảng Snapshot ảo (Bản Copy cũ), việc cho phép Xóa sẽ làm sai lệch Data thực tế trên Mảng Gốc (Mảng mới tráo). Nếu muốn xóa, bạn PHẢI gọi thẳng hàm `list.remove(Object o)` thông qua khóa chính của list.

**4. [Basic] Biến `array` được cắm từ khóa `volatile` có ý nghĩa gì khi dùng với kỹ thuật Đánh Tráo Mảng (Reference Swapping)?**
- **Mục đích của câu hỏi:** Tác dụng thực sự của Volatile.
- **Giải thích / Trả lời:** Khi luồng Ghi (`add`) chế tạo xong mảng Copy mới, nó thực thi lệnh Tráo Hồn: `this.array = newArray;`. Từ khóa `volatile` trên biến `array` ra lệnh cho Memory Barrier: Lập tức Xả (Flush) đường truyền này xuống Main Memory (RAM), và vô hiệu hóa mọi bản Cache của biến này ở tất cả các Core CPU khác. Nhờ vậy, ngay tích tắc sau đó, bất cứ Luồng Đọc nào gọi `get(index)` cũng sẽ lập tức bốc trúng Mảng Mới Toanh vừa đổi. Đảm bảo tính Hiển Thị (Visibility).

**5. [System Design] Mảng bọc `Collections.synchronizedList()` và `CopyOnWriteArrayList`, ai ăn nhiều RAM hơn?**
- **Mục đích của câu hỏi:** Đánh giá độ tốn kém Memory.
- **Giải thích / Trả lời:** `CopyOnWriteArrayList` ăn RAM khủng khiếp hơn rất nhiều NẾU CÓ SỰ THAY ĐỔI (WRITE). Vì mỗi lần Ghi, bộ nhớ tồn tại song song 2 Mảng To (Cũ và Mới) cho đến khi GC dọn. Còn SynchronizedList không bao giờ Copy mảng, nó sửa tại chỗ và chỉ tốn vài chục byte cho bộ Monitor Lock.

## 10. Exercises

- **Basic:** Tạo `CopyOnWriteArrayList`. Khởi tạo 1 luồng Đọc lặp `foreach` cho ngủ Thread.sleep(100) mỗi phần tử. Ở Hàm main, khởi tạo luồng chạy sau 50ms, Chèn lệnh `add("NEW")`. Xác nhận mảng ban đầu in ra KHÔNG văng lỗi, nhưng không có chữ "NEW".
- **Implementation:** Viết bộ quản lý UI Listener `List<MouseClickListener>`. Mỗi khi click chuột, duyệt danh sách này kích hoạt event bằng Vòng lặp For. Việc Vòng lặp không có Lock giúp UI không bị đơ giật (Lag) ngay cả khi hàng trăm Click diễn ra cùng lúc.
- **Refactoring:** Chuyển hệ thống ném ngoại lệ bẩn thỉu `try { foreach() } catch (ConcurrentModificationException)` của dự án cũ (Do đọc ghi tranh chấp) sang cơ chế thanh khiết `CopyOnWriteArrayList`.

## 11. References & Cross References
- **See Also:** [75-ConcurrentHashMap.md](75-ConcurrentHashMap.md), [79-CopyOnWriteArraySet.md](79-CopyOnWriteArraySet.md).
- **Prerequisites:** [55-ArrayList.md](58-ArrayList.md), [180-volatile.md](../10-Concurrency-Multithreading/180-volatile.md).
- **Official Documentation:** [CopyOnWriteArrayList Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html).
