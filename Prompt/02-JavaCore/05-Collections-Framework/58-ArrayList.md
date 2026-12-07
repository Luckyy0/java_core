```yaml
Difficulty: Advanced
Prerequisites:
  - 57-List
  - 18-Arrays
Estimated Reading Time: 45 min
Estimated Practice Time: 45 min
Interview Frequency: Extreme (Câu hỏi kinh điển nhất lịch sử Java)
Production Importance: Extreme (Cấu trúc dữ liệu số 1 của Java)
Java Version:
  - 1.2
  - 9 (List.of)
```

# 58 - Mảng Động (ArrayList) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`ArrayList` là "Vị Vua Không Ngai" của Java Collections Framework. Trong 90% thời gian code Java, khi bạn cần lưu trữ danh sách, bạn sẽ dùng nó. Nó giải quyết triệt để khuyết điểm chí mạng của Mảng tĩnh (Raw Array): **Không thể thay đổi kích thước sau khi khởi tạo**.

Động lực thiết kế của nó là tạo ra một cấu trúc có khả năng **Tự động dãn nở (Dynamic Resizing)**, nhưng vẫn giữ nguyên quyền năng Tối thượng của mảng tĩnh: **Truy xuất ngẫu nhiên siêu tốc O(1)** và **Tối ưu hóa CPU Cache**.

## 2. Inheritance Hierarchy & Interfaces

```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```
- **`List<E>`**: Kế thừa để tuân thủ hợp đồng Danh sách có thứ tự.
- **`RandomAccess`**: Giao diện đánh dấu (Marker Interface) báo hiệu với JVM: "Tôi là mảng liền kề, truy xuất vị trí bất kỳ với tốc độ ánh sáng".

## 3. Internal Data Structure & Memory Analysis

```java
transient Object[] elementData; // Mảng VẬT LÝ thực sự lưu trữ dữ liệu.
private int size;               // Kích thước LOGIC (số phần tử có ý nghĩa).
```
- **Capacity (Sức chứa vật lý):** Là chiều dài thực sự của `elementData`. Khi `size == capacity`, Mảng BỊ ĐẦY và sẽ kích hoạt cơ chế tự động dãn nở.

**Memory Layout (Sự lãng phí của Auto-boxing):**
Một điểm yếu chí mạng của ArrayList là nó KHÔNG THỂ chứa các kiểu nguyên thủy (`int`, `double`).
- Một mảng tĩnh `int[]` chứa 1000 số nguyên tốn: `1000 x 4 bytes = 4KB`.
- Một mảng `ArrayList<Integer>` chứa 1000 số tốn: `4KB (con trỏ) + (1000 x 16 bytes (Object Header)) = Ít nhất 20KB`. Nặng gấp 5 lần!
Đổi lại, **CPU Cache Locality** cực tốt vì `elementData` nằm trên dải RAM liên tục (Cache Hit 99%).

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo rỗng (Mặc định)
- **`new ArrayList<>()`**
  - Khởi tạo trễ (Lazy Initialization). Dùng chung mảng tĩnh `DEFAULTCAPACITY_EMPTY_ELEMENTDATA` có kích thước bằng 0.
  - Phù hợp khi chưa rõ số lượng phần tử. Tiết kiệm RAM ban đầu nhưng có rủi ro tốn CPU dãn nở mảng về sau.

### 4.2. Khởi tạo với Capacity chỉ định (Tối ưu)
- **`new ArrayList<>(int initialCapacity)`**
  - *Java Code Example:* `List<String> list = new ArrayList<>(1_000_000);`
  - Cấp phát ngay lập tức một mảng vật lý với kích thước yêu cầu.
  - Vô cùng quan trọng để chặn đứng quá trình Copy/Resize lắt nhắt khi bạn biết trước dữ liệu cực lớn.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn dữ liệu vào vị trí cuối cùng của mảng (logic `size`).
- **Parameters:** `e` - Phần tử cần chèn.
- **Return Value:** Luôn trả về `true`.
- **Exceptions:** Trừ trường hợp hết RAM (OutOfMemoryError), không ném ngoại lệ khác.
- **Time Complexity:** O(1) Amortized (Khấu hao). Hầu hết tốn O(1), chỉ tốn O(N) ở những lần mảng bị dãn nở.
- **Space Complexity:** O(1) (trừ khi dãn nở mảng tạo mảng mới O(N)).
- **Memory Impact:** Nếu mảng đầy, kích hoạt cơ chế sinh mảng vật lý mới và đẩy mảng cũ thành rác (Garbage). Tăng `modCount`.
- **Thread Safety:** KHÔNG. Cực kỳ rủi ro (Data race trên biến `size`).
- **Execution Flow:** 
  1. Kiểm tra sức chứa `ensureCapacityInternal(size + 1)`.
  2. Gán phần tử: `elementData[size++] = e`.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>();
  list.add("Java"); // Lúc này mảng mới phình từ 0 lên 10
  ```

#### 🔥 Deep Dive: `void add(int index, E element)`
- **Signature:** `public void add(int index, E element)`
- **Purpose:** Gài phần tử vào giữa mảng, ép các phần tử phía sau phải lùi lại.
- **Parameters:** `index` (Vị trí), `element` (Dữ liệu).
- **Return Value:** `void`.
- **Exceptions:** `IndexOutOfBoundsException` nếu `index < 0` hoặc `index > size`.
- **Time Complexity:** O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Gọi `System.arraycopy` (Native Method) dời mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:**
  1. Range Check.
  2. Đảm bảo Capacity.
  3. Dời dữ liệu: `System.arraycopy(elementData, index, elementData, index + 1, size - index)`.
  4. Gán `elementData[index] = element`.
- **Java Code Example:**
  ```java
  list.add(0, "First"); // Nặng nề nhất, đẩy TOÀN BỘ mảng lùi 1 bước
  ```

#### 🔥 Deep Dive: `E remove(int index)`
- **Signature:** `public E remove(int index)`
- **Purpose:** Xóa phần tử, kéo các phần tử phía sau dồn lên lấp chỗ trống.
- **Parameters:** `index`.
- **Return Value:** Phần tử bị xóa.
- **Exceptions:** `IndexOutOfBoundsException` nếu `index < 0` hoặc `index >= size`.
- **Time Complexity:** O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Kéo phần tử lên (Shift left) bằng `System.arraycopy`. Gán phần tử cuối cùng thành `null` để dọn rác.
- **Thread Safety:** KHÔNG. 
- **Execution Flow:**
  1. Range Check.
  2. Dời dữ liệu: `System.arraycopy(..., index+1, ..., index, size - index - 1)`.
  3. Gán null ô cuối.

#### 🔥 Deep Dive: `void ensureCapacity(int minCapacity)`
- **Signature:** `public void ensureCapacity(int minCapacity)`
- **Purpose:** Nới rộng mảng bằng tay, ép mảng đạt mức yêu cầu.
- **Time Complexity:** O(N) (Copy mảng).

---

## 6. Internal Mechanism Rules (Cơ Chế Dãn Nở)

Chuyện gì xảy ra trong hàm `grow(int minCapacity)`?
- Mảng được nới rộng bằng công thức: `newCapacity = oldCapacity + (oldCapacity >> 1)` (Gấp rưỡi. Từ 10 ➔ 15).
- Phép dịch bit (`>> 1`) tương đương chia 2, nhưng trên bộ vi xử lý nó tốn **1 CPU Cycle**, tối ưu vượt trội. Hệ số 1.5 là điểm cân bằng hoàn hảo giữa tiết kiệm RAM và không tốn nhiều CPU copy mảng lặp lại (Trade-off).

---

## 7. Performance Analysis Rules

| Thao tác | ArrayList | LinkedList |
|----------|-----------|------------|
| Truy cập ngẫu nhiên `get(index)` | **O(1) Siêu Tốc** | O(N) Chậm chạp |
| Thêm/Xóa cuối `add()` | O(1) Amortized | O(1) |
| Thêm/Xóa giữa `add(index)` | O(N) ArrayCopy | O(N) Duyệt vị trí |
| CPU Cache Locality | **Cực Đỉnh (Mảng phẳng)** | Tồi Tệ (Phân mảnh) |
| Memory Overhead | Ít rác | Khủng (Mỗi Node sinh 1 Object) |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Ra mắt, thay thế `Vector` (Vector bị chậm do gánh nặng synchronized).
- **JDK 8:** Ra mắt `removeIf` (O(N) lọc tối ưu), `spliterator` (Truy cập song song).
- **JDK 9:** Ra mắt factory method `List.of(...)` (Trả về mảng tĩnh không thể biến đổi Immutable, cấm null).

---

## 9. Interview Questions

**1. [Basic] Khởi tạo `new ArrayList<>()` sẽ sinh ra mảng 10 ô ngay lập tức. Đúng hay sai?**
- **Giải thích / Trả lời:** Sai. Trong Java hiện đại (từ Java 8+), khởi tạo mặc định sẽ trả về mảng rỗng (Capacity = 0). Chỉ khi gọi lệnh `add()` đầu tiên mảng mới được cấp 10 ô. Đây là tối ưu Lazy Initialization giúp chống cạn RAM.

**2. [Deep] Tại sao thao tác dời mảng của ArrayList (Big O = O(N)) lại thực tế chạy siêu nhanh, đánh bại việc nối con trỏ của LinkedList (O(1))?**
- **Giải thích / Trả lời:** Vì thao tác dời mảng của ArrayList KHÔNG dùng vòng lặp `for` của Java. Nó dùng lệnh Native C++ `System.arraycopy()`. Hệ điều hành thực hiện `Memmove` toàn khối bộ nhớ cực kỳ tốc độ ở tầng phần cứng. Cộng thêm ưu thế Cache Locality, ArrayList hủy diệt LinkedList trên hầu hết mọi mặt trận.

**3. [Troubleshooting] Làm sao để tránh `ConcurrentModificationException` khi duyệt mảng bằng For-Each mà muốn xóa phần tử?**
- **Giải thích / Trả lời:** Tuyệt đối không dùng `list.remove()`. Cách 1: Dùng Iterator `it.remove()`. Cách 2 (Hiện đại): Dùng `list.removeIf(condition)` siêu tốc và an toàn. 

**4. [Architecture] Phân biệt rõ `size()` và `capacity`?**
- **Giải thích / Trả lời:** `Capacity` là chiều dài vật lý thật sự của mảng `elementData`. `size` là biến logic đếm số lượng dữ liệu lập trình viên đẩy vào. Nếu bạn dùng lệnh `trimToSize()`, Capacity sẽ bị gọt cho khít đúng bằng Size để đỡ tốn RAM.

**5. [Design] LinkedList mạnh hơn ArrayList ở điểm duy nhất nào?**
- **Giải thích / Trả lời:** LinkedList có O(1) tuyệt đối ở 2 đầu (First/Last), không bao giờ bị khựng lại dãn nở mảng. Do đó nó phù hợp để mô phỏng `Queue` (Hàng đợi) hoặc `Stack` (Ngăn xếp), nơi mà dữ liệu luân chuyển liên tục 2 đầu.

---

## 10. Exercises

- **Basic:** Tạo `ArrayList` có `initialCapacity=5`. Thêm 6 phần tử. Tính xem khi ở phần tử thứ 6, mảng vật lý nở ra bao nhiêu ô nhớ?
- **Implementation:** Viết mã đo hiệu năng (`System.nanoTime()`). Khởi tạo 2 ArrayList: một không tham số, một cấp sẵn 1_000_000 capacity. Bơm 1 triệu dữ liệu và xem sự chênh lệch thời gian kinh dị.

---

## 11. References & Cross References
- **See Also:** [59-LinkedList.md](59-LinkedList.md), [78-CopyOnWriteArrayList.md](78-CopyOnWriteArrayList.md).
- **Prerequisites:** [18-Arrays.md](../02-Java-Language/17-Arrays.md).
- **Official Documentation:** [ArrayList Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html).
