```yaml
Difficulty: Advanced
Prerequisites:
  - Map Interface
  - Binary Search Tree
  - Comparable & Comparator
Estimated Reading Time: 70 min
Estimated Practice Time: 2 hours
Interview Frequency: High
Production Importance: High
Java Version:
  - 1.2
  - 1.6 (NavigableMap)
```

# 73 - Bảng Băm Cây Nhị Phân (TreeMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.TreeMap` là cấu trúc Map duy nhất trong hệ sinh thái Java Core được thiết kế để duy trì các Key luôn ở trạng thái **Sắp xếp tăng dần (Sorted Order)** theo định lý Toán học (Hoặc sắp xếp theo bộ `Comparator` tùy chỉnh).

Khác biệt hoàn toàn với `HashMap` (sử dụng Mảng Băm Array cực nhanh), `TreeMap` được thiết kế bằng cấu trúc **Cây Đỏ Đen (Red-Black Tree)**.
Nhờ cấu trúc Cây này, nó cung cấp năng lực cực kỳ phi thường: Định hướng, Tìm kiếm khoảng, Tìm kiếm tiệm cận (Navigation & Range Query) mà các cấu trúc Map thông thường phải chào thua.

## 2. Inheritance Hierarchy & Interfaces

```java
public class TreeMap<K,V> extends AbstractMap<K,V>
    implements NavigableMap<K,V>, Cloneable, java.io.Serializable
```
Nó implement `NavigableMap<K,V>` (Nâng cấp từ `SortedMap<K,V>`). Nó chính là cái lõi vật lý thực sự tạo nên `TreeSet`. (TreeSet chỉ là một lớp bọc mỏng bên ngoài của TreeMap).

## 3. Internal Data Structure & Memory Analysis

```java
// Lõi vật lý: Gốc của Cây Đỏ Đen
private transient Entry<K,V> root;
private transient int size = 0;
private transient int modCount = 0;
// Quy tắc so sánh, nếu null thì dùng Natural Ordering (K.compareTo)
private final Comparator<? super K> comparator;
```

**Memory Layout (Object Header & Fields):**
Một Entry trong TreeMap là 1 Node khổng lồ:
```java
static final class Entry<K,V> implements Map.Entry<K,V> {
    K key;               // 4 bytes
    V value;             // 4 bytes
    Entry<K,V> left;     // 4 bytes
    Entry<K,V> right;    // 4 bytes
    Entry<K,V> parent;   // 4 bytes
    boolean color;       // 1 byte (BLACK == true)
} // Cực tốn RAM, 1 triệu Record sẽ ngốn thêm ~48MB rác chỉ cho cây con trỏ.
```

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

Quy tắc bất di bất dịch: Các Key bỏ vào TreeMap BẮT BUỘC PHẢI SO SÁNH ĐƯỢC (Comparable).

### 4.1. Khởi tạo mặc định (Natural Ordering)
- **`new TreeMap<>()`**
  - *Java Code Example:* `Map<Integer, String> tree = new TreeMap<>();`
  - Nếu Key không implements `Comparable` (VD: Key là class `Student` tự tạo), hệ thống sẽ văng `ClassCastException` ngay tại hàm `put`.

### 4.2. Khởi tạo bằng Custom Comparator (Đảo chiều hoặc Sắp xếp tùy chỉnh)
- **`new TreeMap<>(Comparator<? super K> comparator)`**
  - *Java Code Example:* 
    ```java
    // Sắp xếp ID giảm dần (Lớn nhất nổi lên trên)
    Map<Integer, String> tree = new TreeMap<>(Collections.reverseOrder());
    ```
  - *Typical Usage:* Dành cho các Key là class tùy chỉnh, hoặc muốn thay đổi luồng sort mặc định (A-Z thành Z-A).

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Phải lột tả mọi góc cạnh của Cây Đỏ Đen.

### 5.1. Nhóm Hàm Cơ Bản (Basic Map API)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn một cặp Key-Value, tự động xoay cây để bảo toàn thứ tự.
- **Parameters:** `key` (CẤM null), `value` (Được phép null).
- **Return Value:** Value CŨ nếu chèn đè, `null` nếu chèn mới.
- **Exceptions:** `NullPointerException` (Nếu key là null). `ClassCastException` (Nếu Key không Comparable).
- **Time Complexity:** **O(log N)** (Tương đương chiều cao cây).
- **Space Complexity:** O(1) cho 1 Node mới.
- **Memory Impact:** Tốn 48 byte tạo `Entry`. Tăng `modCount++`. Cây tự cân bằng.
- **Thread Safety:** KHÔNG. 2 luồng cùng `put` có thể làm cây xoay sai cấu trúc gây NullPointerException.
- **Execution Flow:** 
  1. Kiểm tra Root rỗng ➔ Tạo Root.
  2. Bắt đầu từ Root, lặp `while (p != null)`.
  3. Dùng `cmp = k.compareTo(p.key)`.
  4. Nếu `cmp < 0` ➔ Trượt cành Trái. Nếu `cmp > 0` ➔ Trượt cành Phải.
  5. Nếu `cmp == 0` ➔ Cập nhật Value và TRẢ VỀ (Key đã tồn tại).
  6. Rơi xuống lá null ➔ Gắn Node mới.
  7. Gọi hàm `fixAfterInsertion` (Nhuộm màu Đỏ/Đen, Left/Right Rotation) để đảm bảo Cây Đỏ Đen cân bằng.
- **Source Code Analysis:** Dùng vòng lặp chứ không dùng Đệ quy để tối ưu tốc độ và tránh StackOverflow. Lệnh xoay cây là tuyệt tác Toán học rời rạc.
- **Java Code Example:**
  ```java
  treeMap.put(10, "Muời");
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Tìm kiếm nhị phân trên cây.
- **Parameters:** `key` (Khóa).
- **Return Value:** Value, hoặc `null` nếu không tìm thấy.
- **Exceptions:** `ClassCastException` (Nếu Key truyền vào không tương thích).
- **Time Complexity:** **O(log N)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** KHÔNG. Cây đang Xoay do hàm `put` mà gọi hàm `get` thì con trỏ sẽ bị rớt xuống hố đen vực thẳm.
- **Execution Flow:** Trượt từ Root dọc xuống trái hoặc phải dựa theo hàm `compareTo()`. Không bao giờ gọi `hashCode()`.
- **Source Code Analysis:** 
  ```java
  while (p != null) {
      int cmp = k.compareTo(p.key);
      if (cmp < 0) p = p.left;
      else if (cmp > 0) p = p.right;
      else return p;
  }
  ```
- **Java Code Example:**
  ```java
  String name = treeMap.get(10);
  ```

#### 🔥 Deep Dive: `V remove(Object key)`
- **Signature:** `public V remove(Object key)`
- **Purpose:** Xóa một Node khỏi Cây đỏ đen.
- **Parameters:** `key`.
- **Return Value:** Value bị xóa.
- **Exceptions:** `ClassCastException`.
- **Time Complexity:** **O(log N)**. (Bao gồm việc tìm Node O(log N) và Fix Cây O(log N)).
- **Space Complexity:** O(1).
- **Memory Impact:** Trả 1 Entry tự do cho hệ thống. Tăng modCount.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  Nếu Node bị xóa không có con ➔ Xóa luôn.
  Nếu có 1 con ➔ Kéo thằng con lên thay thế.
  Nếu có 2 con ➔ Tìm Node Nhỏ Nhất ở nhánh Phải (Successor), bê giá trị của thằng đó lên, rồi xóa thằng Successor đó đi. Sau cùng gọi `fixAfterDeletion` để xoay cây.
- **Java Code Example:**
  ```java
  treeMap.remove(10);
  ```

---

### 5.2. Nhóm Hàm NavigableMap (Định Hướng Không Gian)

Sức mạnh tuyệt đối của TreeMap so với HashMap nằm ở đây. Tất cả các hàm này đều tốn **O(log N)**. Đều không Memory Impact.

#### 🔥 Deep Dive: `Map.Entry<K,V> lowerEntry(K key)` và `K lowerKey(K key)`
- **Signature:** `public Map.Entry<K,V> lowerEntry(K key)`
- **Purpose:** Tìm phần tử **LỚN NHẤT MÀ NHỎ HƠN CẤM BẰNG (< key)**.
- **Parameters:** `key` - mốc ranh giới.
- **Return Value:** `Map.Entry` hoặc `null` nếu không có phần tử nào nhỏ hơn.
- **Time Complexity:** O(log N).
- **Space Complexity:** O(1).
- **Memory Impact:** Trả về một Object AbstractMap.SimpleImmutableEntry bọc cái Node lại để chống sửa đổi.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Trượt cây xuống nhánh trái để tìm mốc biên.
- **Java Code Example:**
  ```java
  // Lấy nhân viên có lương sát với mốc 1000$ nhất, nhưng không được bằng 1000$.
  Map.Entry<Integer, String> emp = salaries.lowerEntry(1000); 
  ```

#### 🔥 Deep Dive: `Map.Entry<K,V> floorEntry(K key)`
- **Purpose:** Tìm **LỚN NHẤT MÀ NHỎ HƠN HOẶC BẰNG (<= key)** (Chạm sàn).

#### 🔥 Deep Dive: `Map.Entry<K,V> ceilingEntry(K key)`
- **Purpose:** Tìm **NHỎ NHẤT MÀ LỚN HƠN HOẶC BẰNG (>= key)** (Chạm trần).

#### 🔥 Deep Dive: `Map.Entry<K,V> higherEntry(K key)`
- **Purpose:** Tìm **NHỎ NHẤT MÀ LỚN HƠN (> key)**.

#### 🔥 Deep Dive: `Map.Entry<K,V> firstEntry()` và `lastEntry()`
- **Purpose:** Trả về Đỉnh trái nhất (Nhỏ nhất) và Đỉnh phải nhất (Lớn nhất).
- **Time Complexity:** O(log N).

---

### 5.3. Nhóm Trích Xuất Phân Khúc (SubMap Views)

#### 🔥 Deep Dive: `NavigableMap<K,V> subMap(K fromKey, boolean fromInclusive, K toKey, boolean toInclusive)`
- **Signature:** `public NavigableMap<K,V> subMap(...)`
- **Purpose:** Chặt ra một khoảng (Range) trên cây (Từ A đến B).
- **Parameters:** Cận bắt đầu, cờ bao gồm cận, cận kết thúc, cờ bao gồm cận.
- **Return Value:** 1 Lớp bọc ảo (View). KHÔNG BỊ COPY RA RAM. Nếu xóa dữ liệu trên View này, mảng Gốc bị xóa.
- **Exceptions:** `IllegalArgumentException` nếu `fromKey > toKey`.
- **Time Complexity:** O(log N) cho việc trỏ biên. Việc duyệt trên subMap tốn O(M) với M là số lượng phần tử.
- **Space Complexity:** O(1). (Rất nhẹ).
- **Memory Impact:** Tạo ra object NavigableSubMap. Không clone data.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Lưu trữ mốc From và To. Khi bạn gọi Iterator trên nó, nó sẽ từ chối in ra các Node nằm ngoài ranh giới này.
- **Java Code Example:**
  ```java
  // Cắt danh sách từ 20 đến 50
  Map<Integer, String> sub = treeMap.subMap(20, true, 50, true);
  ```

#### 🔥 Deep Dive: `NavigableMap<K,V> headMap(K toKey, boolean inclusive)`
- **Purpose:** Cắt từ cực Tiểu (Đầu cây) đến mốc chỉ định.

#### 🔥 Deep Dive: `NavigableMap<K,V> tailMap(K fromKey, boolean inclusive)`
- **Purpose:** Cắt từ mốc chỉ định trải dài vô hạn đến cực Đại (Cuối cây).

---

## 6. Internal Mechanism Rules (Sự thất bại của equals)

**CÚ LỪA CỰC LỚN:** Khác hoàn toàn với `HashMap` (Dùng `hashCode` kết hợp `equals`).
`TreeMap` **KHÔNG BAO GIỜ GỌI HÀM `hashCode` HAY `equals`**.
Sự "Trùng lặp" (Bằng nhau) trong thế giới của Cây Nhị Phân được định nghĩa duy nhất thông qua hàm `compareTo() == 0`.
- Nếu bạn nhét 2 Object A và B. Mặc dù `A.equals(B)` là `false`. Nhưng nếu thuật toán `compareTo` của bạn dở hơi trả về `0`, TreeMap SẼ GHI ĐÈ B lên A vì nó lầm tưởng chúng là 1.
👉 Bắt buộc phải duy trì luật **Consistent with equals** (Hòa hợp với equals). Tức là `compareTo() == 0` thì `equals()` cũng phải trả `true`.

---

## 7. Performance Analysis Rules

| Thao tác | TreeMap (Cây Đỏ Đen) | HashMap (Bảng Băm Array) |
|----------|----------------------|--------------------------|
| `put`, `get`| **O(log N)** (Chậm) | O(1) (Cực kỳ nhanh) |
| Cân bằng Cây| Tốn CPU (Tree Rotations) | Tốn CPU (Rehashing) |
| Memory (RAM) | Siêu tốn kém (Pointer) | Tốn Kém |
| Ordered | **Có (Sắp xếp Toán học)** | Không có trật tự |
| Range Query | **Có (`subMap`, `lower`)** | Không thể làm được |
| Key null | **Không cho phép** | Cho phép |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Giới thiệu với interface `SortedMap`.
- **JDK 1.6:** Nhận bản Update khủng khiếp `NavigableMap`, mang lại bộ hàm trượt sàn, chạm trần (`floor`, `ceiling`).

---

## 9. Interview Questions

**1. [Deep] Tại sao nói TreeMap và HashSet có triết lý định nghĩa "Sự bằng nhau (Equality)" trái ngược nhau? Hậu quả nếu làm sai là gì?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến trúc Interface.
- **Giải thích / Trả lời:** HashSet định nghĩa sự bằng nhau bằng `hashCode()` và `equals()`. TreeMap định nghĩa sự bằng nhau bằng `compareTo() == 0` hoặc `Comparator.compare() == 0`. Hậu quả: Nếu lập trình viên thiết kế Class có `equals()` dựa trên ID và Tên, nhưng `compareTo()` lại chỉ so sánh mỗi ID. Khi đưa 2 người khác tên nhưng trùng ID vào HashSet thì chứa được cả hai (Vì hashCode khác, equals khác). Nhưng đưa vào TreeMap, nó sẽ chém đè người sau lên người trước (Vì compareTo = 0). Gây mất Data bí ẩn.
- **Sai lầm hay gặp (Điểm trừ):** Không biết vụ này. Trả lời chung chung là "giống nhau".

**2. [Basic] Bạn muốn lưu danh sách Bảng xếp hạng Game. Cần tính năng lấy Top 10 người giỏi nhất. Bạn chọn HashMap, LinkedHashMap hay TreeMap? Vì sao?**
- **Mục đích của câu hỏi:** Chọn Collection phù hợp (Data Structure Selection).
- **Giải thích / Trả lời:** Bắt buộc dùng `TreeMap`. Nó tự động sắp xếp (Sorted) theo thứ tự Điểm số (Thông qua Custom Comparator Đảo Ngược max-to-min). Để lấy Top 10, chỉ việc duyệt vòng lặp `entrySet()` bốc 10 dòng đầu. Nếu dùng HashMap sẽ tốn chi phí copy toàn mảng ra List rồi gọi API Sort O(N log N) rất ngốc nghếch.

**3. [Troubleshooting] Lệnh `treeMap.put(null, "Value")` có chạy được không?**
- **Mục đích của câu hỏi:** Xử lý Null.
- **Giải thích / Trả lời:** KHÔNG. Ngay khi `put`, thuật toán ngầm sẽ lấy `null` và gọi `null.compareTo(...)` dẫn đến cái chết `NullPointerException` (Crash app). Từ Java 7, TreeMap cấm tiệt Key Null trong mọi hoàn cảnh. (Value null thì thoải mái).

**4. [System Design] Cấu trúc Cây Nhị Phân có thể bị lệch (Skewed Tree) thành 1 đường thẳng tắp khiến tốc độ rơi về O(N). Tại sao TreeMap không bao giờ bị như vậy?**
- **Mục đích của câu hỏi:** Hiểu thuật toán Cây Cân Bằng (Balanced Tree).
- **Giải thích / Trả lời:** Vì TreeMap không dùng Binary Search Tree thông thường. Nó dùng thuật toán **Red-Black Tree (Cây Đỏ Đen)**. Đây là loại cây tự cân bằng (Self-Balancing). Sau mỗi lần `put` hoặc `remove`, TreeMap sẽ chạy thuật toán nội bộ kiểm tra quy luật Đen/Đỏ. Nếu vi phạm, nó tự động Đảo Màu (Recolor) và Xoay Cây (Left/Right Rotation) để gập lại cành dài, đảm bảo cây luôn có cấu trúc hình quạt xòe tròn trịa, giữ chặt Time Complexity vĩnh viễn ở mốc O(log N).

**5. [Basic] Hàm `subMap` của TreeMap có tạo ra một mảng dữ liệu mới trong RAM không?**
- **Mục đích của câu hỏi:** Hiểu bộ nhớ (Memory footprint).
- **Giải thích / Trả lời:** KHÔNG. Nó chỉ khởi tạo một Object Wrapper siêu mỏng. Khi lặp, nó vẫn chỉ trỏ vào bộ nhớ của Cây Cũ, nó chỉ chặn không cho con trỏ lọt ra ngoài ranh giới. Do đó rất an toàn về mặt tiêu thụ RAM kể cả khi Cây gốc có 1 triệu phần tử.

## 10. Exercises

- **Basic:** Tạo `TreeMap<Integer, String>`. Chèn các số 10, 5, 20. In ra màn hình xem nó có tự xếp thành 5, 10, 20 không.
- **Implementation:** Viết một Hệ thống Lịch Trình Xe Bus (Bus Schedule). Key là Thời gian (Giờ:Phút đổi sang int). Cho giờ xuất bến là [800, 930, 1000, 1200]. Nhập vào thời gian khách ra bến (VD: 900). Sử dụng hàm `ceilingKey(900)` để tìm ra chuyến xe tiếp theo mà khách có thể đón là 930.
- **Refactoring:** Chuyển đổi mã sau sử dụng TreeMap:
  *Cho Map<Double, Product> giá trị sản phẩm. Cần xóa toàn bộ các sản phẩm có giá < 10.0$.*
  *(Gợi ý giải pháp: `treeMap.headMap(10.0, false).clear();` Cực kỳ sướng và dứt khoát 1 dòng!)*

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [69-TreeSet.md](69-TreeSet.md).
- **Prerequisites:** [88-Comparator.md](88-Comparator.md), [89-Comparable.md](89-Comparable.md).
- **Official Documentation:** [TreeMap Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html).
