```yaml
Difficulty: Medium
Prerequisites:
  - List Interface
  - ArrayList
  - Thread Safety (Basic)
Estimated Reading Time: 60 min
Estimated Practice Time: 2 hours
Interview Frequency: Medium
Production Importance: Low (Legacy)
Java Version:
  - 1.0
  - 1.2 (Collections Framework Integration)
```

# 60 - Danh sách Vector Đồng Bộ (Vector) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.Vector` là một trong những cấu trúc dữ liệu lâu đời nhất của ngôn ngữ Java (ra mắt từ JDK 1.0).
Bản chất của Vector hoàn toàn **Y HỆT như `ArrayList`**: Nó là một mảng động (Dynamic Array) tự động dãn nở khi đầy. Điểm khác biệt chí mạng và duy nhất nằm ở Động lực thiết kế:
**Thread-Safety Tuyệt Đối bằng `synchronized`**.
Mọi tương tác (từ Thêm, Xóa, thậm chí là việc Đọc `get()`) trên Vector đều bị khóa chặn độc quyền để đảm bảo an toàn cho môi trường Đa luồng (Multi-threading).

*Hiện tại, Vector bị coi là **Legacy (Lỗi thời)** và cực kỳ hạn chế sử dụng trong môi trường Production do hiệu năng tụt dốc thảm hại vì hiện tượng thắt cổ chai khóa (Lock contention).*

## 2. Inheritance Hierarchy & Interfaces

```java
public class Vector<E>
    extends AbstractList<E>
    implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```
Vector hoàn toàn tương thích ngược với thế giới hiện đại:
- Bổ sung interface `List` vào JDK 1.2 để hội nhập Collections Framework.
- Mang marker interface `RandomAccess` chứng tỏ nó dùng Mảng, hỗ trợ nhảy cóc O(1).

## 3. Internal Data Structure & Memory Analysis

```java
protected Object[] elementData;
protected int elementCount;
protected int capacityIncrement; // Bước nhảy khi dãn nở mảng
```

**Memory Analysis:**
- Giống hệt ArrayList. Mảng tĩnh `Object[]` được khởi tạo cấp phát liền mạch trên Heap.
- Ưu điểm: Cache Hit cực tốt. Không tạo rác object `Node`.
- Nhược điểm: Bị lãng phí ô trống ở đuôi mảng khi chưa dùng hết (capacity > size).
- Điểm khác biệt duy nhất: Có thêm biến `capacityIncrement` cho phép tùy chỉnh xem mỗi khi đầy thì mảng nở thêm bao nhiêu ô.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo rỗng mặc định
- **`new Vector()`**
- **Java Code Example:**
  ```java
  List<String> v = new Vector<>();
  ```
- **Initialization Process:** Khác với ArrayList (dùng mảng rỗng size 0 và lazy load), Vector tạo ĐỨT luôn một mảng có 10 ô ngay lúc gọi `new`.
- **Default Capacity:** 10.
- **Default Increment:** 0 (nghĩa là nhân đôi khi đầy).

### 4.2. Khởi tạo định sẵn dung lượng
- **`new Vector(int initialCapacity)`**
- Tạo mảng trống với size chính xác. Dùng khi biết trước lượng phần tử để tránh tốn CPU cho việc dãn nở mảng.

### 4.3. Khởi tạo tùy chỉnh dung lượng và bước nhảy dãn nở
- **`new Vector(int initialCapacity, int capacityIncrement)`**
- **Java Code Example:**
  ```java
  // Tạo Vector chứa 5 ô. Khi đầy, nở thêm 3 ô (thành 8 ô).
  Vector<Integer> v = new Vector<>(5, 3);
  ```
- **Typical Usage:** Rất hữu ích ở những hệ thống nhúng (Embedded/IoT) bị hạn hẹp RAM. Thay vì nhân đôi kích thước một cách tham lam (ArrayList), ta bắt nó nở từ từ (tuyến tính) để chắt chiu từng byte RAM.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Vector có 2 nhóm hàm: Nhóm List API chuẩn, và Nhóm API Cổ đại (Legacy) tồn tại từ JDK 1.0.

### 5.1. Bức tường `synchronized` (Bản chất hàm Vector)
Hầu như MỌI hàm trong Vector đều có từ khóa `synchronized`:
```java
public synchronized boolean add(E e) { ... }
public synchronized E get(int index) { ... }
```
Nghĩa là khi Thread A đang gọi hàm đọc (`get`), Thread B không thể gọi hàm ghi (`add`), và ngược lại. Khóa chặn ở cấp độ đối tượng (this lock). Gây tắc nghẽn giao thông kinh khủng.

### 5.2. Nhóm Hàm List Hiện Đại

#### 🔥 Deep Dive: `synchronized boolean add(E e)`
- **Signature:** `public synchronized boolean add(E e)`
- **Purpose:** Chèn dữ liệu vào đuôi mảng.
- **Parameters:** `e` - phần tử cần chèn (cho phép null).
- **Return Value:** `true`.
- **Time Complexity:** Thường là **O(1)**. Trường hợp tràn mảng (Resize) là **O(N)**.
- **Execution Flow & Dãn Nở:**
  1. Kiểm tra sức chứa: `ensureCapacityHelper(elementCount + 1)`.
  2. Nếu tràn, gọi hàm `grow()`.
     - Kích thước mới = `capacityIncrement > 0 ? (oldCapacity + capacityIncrement) : (oldCapacity * 2)`.
     - *Phân tích:* Khác với ArrayList (nhân 1.5), Vector mặc định nhân đôi (100% expansion). Nó tiêu xài RAM hoang phí hơn.
  3. Mảng dãn xong, gán `elementData[elementCount++] = e;`
- **Thread Safety:** An toàn 100%. Không bao giờ có hiện tượng 2 thread cùng ghi đè lên chung 1 ô nhớ.
- **Java Code Example:**
  ```java
  Vector<String> v = new Vector<>();
  v.add("Thread-safe string");
  ```

#### 🔥 Deep Dive: `void add(int index, E element)`
- **Signature:** `public void add(int index, E element)`
- **Time Complexity:** O(N).
- **Execution Flow:** Mảng tĩnh, để nhét vào giữa, nó phải dùng native method `System.arraycopy` bứng nguyên mảng dịch sang phải 1 ô. O(N).

#### 🔥 Deep Dive: `synchronized E get(int index)`
- **Signature:** `public synchronized E get(int index)`
- **Exceptions:** `ArrayIndexOutOfBoundsException` nếu index >= elementCount.
- **Time Complexity:** O(1).
- **Phân tích Cổ Chai:** Một thao tác Đọc siêu tốc (nhảy array index) bị ép phải xếp hàng xin khóa lock. Đây là nỗi nhục lớn nhất khiến người ta bỏ rơi Vector. 10 luồng cùng vào đọc cũng phải xếp hàng từng luồng một.

#### 🔥 Deep Dive: `synchronized E remove(int index)` và `boolean remove(Object o)`
- **Time Complexity:** O(N).
- **Execution Flow:** Tìm vị trí cần xóa, sau đó dùng `System.arraycopy` hốt nguyên mảng bên phải dịch lùi sang trái 1 ô để lấp lỗ hổng. Cuối mảng gán null để GC thu hồi.

#### 🔥 Deep Dive: `synchronized void clear()`
- **Time Complexity:** O(N) vì nó chạy vòng lặp gán `null` cho toàn bộ các phần tử đang chứa trong mảng để ngắt reference hỗ trợ GC dọn dẹp.

---

### 5.3. Nhóm Hàm Legacy (Cổ đại từ JDK 1.0)
Vector chứa vô vàn các hàm dài dòng ngớ ngẩn (vì JDK 1.0 thiết kế chưa tốt). Chúng làm y hệt nhóm List hiện đại, khác mỗi cái tên.

#### 🔥 Deep Dive: `synchronized void addElement(E obj)`
- **Purpose:** Không khác gì `add(E e)`. 
- **Return Value:** `void` (add trả về boolean).
- **Java Code Example:**
  ```java
  v.addElement("Old fashion way");
  ```

#### 🔥 Deep Dive: `synchronized E elementAt(int index)`
- **Purpose:** Không khác gì `get(int index)`.

#### 🔥 Deep Dive: `synchronized void removeElementAt(int index)`
- **Purpose:** Giống `remove(int index)` nhưng trả về `void` (thay vì trả lại đối tượng vừa bị xóa).

#### 🔥 Deep Dive: `synchronized void setElementAt(E obj, int index)`
- **Purpose:** Giống `set(int index, E element)`. Ghi đè ô.

#### 🔥 Deep Dive: `synchronized void insertElementAt(E obj, int index)`
- **Purpose:** Giới thiệu thêm từ khóa rườm rà. Chức năng y hệt `add(index, element)`.

#### 🔥 Deep Dive: `Enumeration<E> elements()`
- **Purpose:** Trả về bộ lặp cổ đại.
- **Source Code Analysis:** Trước khi có interface `Iterator` (JDK 1.2), thế giới Java duyệt mảng bằng `Enumeration`. Nó dài dòng, hàm của nó là `hasMoreElements()` và `nextElement()`. Đặc biệt, `Enumeration` KHÔNG có cơ chế Fail-Fast (quăng lỗi `ConcurrentModificationException`) như Iterator hiện đại.
- **Java Code Example:**
  ```java
  Enumeration<String> e = v.elements();
  while (e.hasMoreElements()) {
      System.out.println(e.nextElement());
  }
  ```

#### 🔥 Deep Dive: `synchronized void copyInto(Object[] anArray)`
- **Purpose:** Đổ toàn bộ dữ liệu hiện tại của Vector sang một cái mảng thường được truyền vào.
- **Java Code Example:**
  ```java
  String[] arr = new String[v.size()];
  v.copyInto(arr);
  ```

#### 🔥 Deep Dive: `synchronized void setSize(int newSize)`
- **Purpose:** Cắt gọn hoặc nới lỏng giới hạn size ảo. Nếu size nhỏ hơn cũ, các ô thừa bị gán null. Nếu lớn hơn, các ô mới mang giá trị null.

---

### 5.4. Nhóm Quản trị Bộ nhớ (Memory Management)

#### 🔥 Deep Dive: `synchronized void trimToSize()`
- **Signature:** `public synchronized void trimToSize()`
- **Purpose:** Xén bớt phần mảng rỗng đang ăn bám RAM.
- **Time Complexity:** O(N).
- **Execution Flow:** `elementData = Arrays.copyOf(elementData, elementCount);` Nó tạo ra 1 mảng mới vừa khít với size thật rồi vứt mảng cũ đi.

#### 🔥 Deep Dive: `synchronized void ensureCapacity(int minCapacity)`
- **Purpose:** Ép mảng dãn nở trước nếu bạn biết bạn sắp chèn một lượng khổng lồ. 

---

## 6. Internal Mechanism Rules (Sự Thất Bại của Khóa Thô Gọn)

Cơ chế "Coarse-grained Locking" (Khóa thô gọn): Vector dùng từ khóa `synchronized` ốp lên cấp độ method (nghĩa là khóa lock là con trỏ `this` - khóa trên toàn bộ object Vector).
Bất kể bạn gọi hàm Thêm (làm thay đổi cấu trúc) hay hàm Đọc `get`, `size` (vô hại, không đổi cấu trúc), hệ thống đều khóa sập lại chặn mọi Thread khác.

**Lỗi logic chết người:** Dù Vector an toàn luồng trong TỪNG hàm đơn lẻ, nó LẠI LÀ HIỂM HỌA khi kết hợp các hàm:
```java
// Thread 1
if (vector.size() > 0) {
    // Ngay lúc này, Thread 2 chạy vào và xóa sạch Vector (clear)
    System.out.println(vector.get(0)); // CHẾT CHẮC: ArrayIndexOutOfBoundsException!!!
}
```
Khóa lock nhả ra ở dòng lệnh `size()`, sau đó Thread 1 đang chuyển qua dòng `get(0)` thì bị Thread 2 xen ngang.
👉 Sự an toàn của Vector là một **ẢO GIÁC**. Bạn vẫn phải bọc khối đồng bộ hóa `synchronized (vector) { ... }` ở bên ngoài khi kết hợp hàm. Nếu vậy, tại sao không dùng ArrayList kết hợp khóa ngoài ngay từ đầu để nó nhanh hơn? Đó là nguyên nhân cái chết của Vector.

---

## 7. Performance Analysis Rules

| Thao tác | Vector | ArrayList | 
|----------|--------|-----------|
| `get(index)`| Chậm vì vướng Lock Tắc nghẽn | Nhanh cực đại O(1) | 
| `add(E)` | Chậm vì Lock. Cấp mảng hoang phí (nhân 2). | Rất nhanh. Tối ưu hơn (nhân 1.5). |
| Thread Safety| Coarse-grained Lock (Khóa 1 cửa thô kệch)| Không an toàn |
| Cache Locality| Hoàn hảo | Hoàn hảo |

---

## 8. Version Evolution Rules
- **JDK 1.0:** Khai sinh.
- **JDK 1.2:** Lắp thêm Interface `List`, `Collection`.
- **JDK 1.5+:** Thay vì xài Vector để đảm bảo an toàn, các chuyên gia khuyến cáo dùng `Collections.synchronizedList(new ArrayList<>())`.
- **JDK 5 (JUC):** Kỷ nguyên Concurrent mở ra. `CopyOnWriteArrayList` đè bẹp Vector hoàn toàn ở khía cạnh đọc, không bao giờ block luồng khi Get(). Vector đi vào lãng quên.

---

## 9. Interview Questions

**1. [Basic] Nêu điểm giống và khác biệt mấu chốt giữa Vector và ArrayList?**
- **Mục đích của câu hỏi:** So sánh kinh điển nhất của ngôn ngữ Java.
- **Giải thích / Trả lời:** 
  - **Giống:** Đều được xây dựng (backed) bằng một mảng phẳng `Object[]`. Đều hỗ trợ RandomAccess O(1).
  - **Khác:** Vector là Thread-safe, đồng bộ hóa (synchronized) trên tất cả các thao tác. Khi đầy, mảng Vector nhân đôi kích thước (+100%). ArrayList không Thread-safe, tốc độ nhanh hơn hẳn. Khi đầy, mảng ArrayList chỉ nhân rưỡi (+50%). Vector có cho phép thiết lập độ dãn nở mảng bằng `capacityIncrement`.
- **Sai lầm hay gặp (Điểm trừ):** Không biết tỷ lệ tăng trưởng 100% vs 50%.
- **Điểm cộng (Bonus):** Nêu bật việc Vector bị coi là Legacy và không nên dùng nữa.

**2. [Troubleshooting] Mặc dù Vector là Thread-safe, đoạn code: `int i = vector.size() - 1; Object o = vector.get(i);` vẫn có thể văng Exception trong môi trường Đa luồng. Tại sao?**
- **Mục đích của câu hỏi:** Trắc nghiệm ảo giác an toàn của Coarse-grained Lock.
- **Giải thích / Trả lời:** Mặc dù `size()` và `get()` được bọc `synchronized` riêng rẽ, nhưng không có gì đảm bảo giữa hai thao tác này không bị gián đoạn. Luồng 1 vừa tính được `i = 5` xong (nhả khóa). Ngay lập tức luồng 2 nhảy vào gọi `vector.remove(5)` (lấy khóa). Khi luồng 1 chạy tiếp gọi `vector.get(5)` (lấy lại khóa), thì ô số 5 không còn tồn tại nữa. Kết quả: `IndexOutOfBoundsException`. Thread-safe của Vector chỉ bảo vệ một thao tác đơn, chứ không bảo vệ nguyên một chuỗi hành động kết hợp (Atomic Compound Actions).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng `synchronized` thần thánh sẽ khóa toàn bộ code.
- **Điểm cộng (Bonus):** Khuyên dùng `synchronized (vector) { ... }` bọc cả 2 dòng, hoặc chuyển hẳn sang dùng `CopyOnWriteArrayList`.

**3. [Deep] Hàm `elements()` của Vector trả về `Enumeration`. Nó khác gì so với `Iterator`?**
- **Mục đích của câu hỏi:** Phân biệt kiến thức Legacy.
- **Giải thích / Trả lời:** `Enumeration` xuất hiện từ JDK 1.0, chỉ có khả năng duyệt qua và Đọc dữ liệu (Read-Only). `Iterator` ra mắt JDK 1.2, có thêm tính năng `remove()` an toàn ngay trong khi lặp. Điểm quan trọng nhất, `Iterator` của Collection có tính chất Fail-Fast, nếu mảng bị chỉnh sửa từ luồng khác, Iterator quăng Exception ngay lặp tức. `Enumeration` của Vector không có Fail-Fast.
- **Sai lầm hay gặp (Điểm trừ):** Không biết Enumeration là gì.

**4. [System Design] Hệ thống tôi cần làm một hệ đếm log, mảng rất hay bị thay đổi (Add) bởi nhiều Thread, và thỉnh thoảng (hiếm khi) có Thread đọc. Dùng Vector được không?**
- **Mục đích của câu hỏi:** Đánh giá khả năng chịu tải của các bộ Collections.
- **Giải thích / Trả lời:** Được, nhưng không hoàn hảo.
  Nếu dùng Vector: Ghi và Đọc đều khóa nhau. Nhưng vì Ghi quá nhiều, Đọc ít, dùng Vector tạm ổn.
  Tuyệt đối không dùng `CopyOnWriteArrayList` trong trường hợp này, vì thao tác Add của luồng ghi quá nhiều sẽ khiến nó copy lại toàn bộ mảng liên tục, gây phình Heap khổng lồ.
  Tối ưu nhất: Khuyên xài `ConcurrentLinkedQueue` thay thế.
- **Sai lầm hay gặp (Điểm trừ):** Khuyên xài CopyOnWriteArrayList một cách nhắm mắt mà không nghĩ đến tải Write.

**5. [Basic] Biến `capacityIncrement` trong hàm khởi tạo Vector sinh ra để giải quyết vấn đề gì?**
- **Mục đích của câu hỏi:** Ý đồ thiết kế hàm.
- **Giải thích / Trả lời:** ArrayList tham lam x1.5 lần mảng dù chỉ thiếu 1 chỗ. Nếu ArrayList bạn có 1 triệu dữ liệu, khi nở nó tạo luôn mảng 1.5 triệu, phung phí 500,000 ô trống vô ích. Bằng việc truyền tham số `new Vector(1000000, 1000)` - hệ thống sẽ chỉ dãn thêm 1000 chỗ mỗi lần, tiết kiệm tuyệt đối RAM cho các hệ thống bộ nhớ hạn hẹp thời thập niên 90.

## 10. Exercises

- **Basic:** Tạo `Vector`. Gọi hàm cổ đại `addElement()`. Sau đó In ra bằng `Enumeration`. Đừng dùng Iterator.
- **Implementation:** Khởi tạo `new Vector(5, 2)`. Quan sát: Chèn 6 phần tử. In dung lượng (`capacity()`) ra xem nó là 7 (vì 5 + 2 = 7) thay vì 10 (nhân đôi).
- **Refactoring:** Chuyển bộ code dùng `Vector` của một dự án cũ sang `Collections.synchronizedList(new ArrayList<>())`. Phân tích độ phức tạp code thay đổi thế nào.

## 11. References & Cross References
- **See Also:** [58-ArrayList.md](58-ArrayList.md), [CopyOnWriteArrayList (Phần JUC)](#).
- **Prerequisites:** [57-List.md](57-List.md).
- **Official Documentation:** [Vector Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html).
