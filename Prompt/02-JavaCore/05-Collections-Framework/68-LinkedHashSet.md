```yaml
Difficulty: Basic
Prerequisites:
  - HashSet
  - LinkedHashMap
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: High (Chống trùng lặp + Giữ đúng thứ tự hiển thị UI)
Java Version:
  - 1.4
```

# 68 - Tập Hợp Băm Có Thứ Tự (LinkedHashSet) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.LinkedHashSet` là câu trả lời hoàn hảo cho khuyết điểm chí mạng của `HashSet`.
**Động lực thiết kế:** `HashSet` là vua tốc độ O(1). Nhưng nó đánh đổi bằng việc băm nát bét thứ tự chèn. Nếu bạn lưu danh sách Sản Phẩm Yêu Thích của user vào `HashSet`, khi in ra giao diện UI, các sản phẩm sẽ lộn xộn mỗi ngày một kiểu. Điều này gây khó chịu cùng cực cho trải nghiệm người dùng (UX).
`LinkedHashSet` ra đời. Nó cam kết: **Vừa Lọc Trùng Lặp thần tốc O(1), Vừa Giữ nguyên 100% Thứ tự bạn nhét vào (Insertion Order)**. Đứa nào thêm trước, in ra trước.

## 2. Inheritance Hierarchy & Interfaces

```java
public class LinkedHashSet<E> extends HashSet<E>
    implements Set<E>, Cloneable, java.io.Serializable
```
Sự thật thú vị: Lớp này GẦN NHƯ TRỐNG RỖNG. Toàn bộ Logic của nó nằm ở việc nó gọi hàm Constructor đặc biệt ẩn dấu bên trong class cha `HashSet`.

## 3. Internal Data Structure & Memory Analysis

Để làm được phép màu Giữ Thứ Tự. Lõi vật lý của `LinkedHashSet` bị tráo đổi:

```java
// Kế thừa mảng map ngầm của HashSet
// NHƯNG, Constructor sẽ tiêm LinkedHashMap vào thay vì HashMap thường.
```

**Memory Layout (Tốn Kém Vô Cùng):**
Mỗi phần tử (Node) bây giờ gánh trên lưng một bộ máy khổng lồ:
- Key
- Value (Biến `PRESENT` rác tĩnh)
- Hash
- Next (Con trỏ Đụng độ Hashing của mảng)
- **Before** (Con trỏ xích kéo về thằng chèn trước)
- **After** (Con trỏ xích kéo về thằng chèn sau)

👉 Tốn RAM nhất trong mọi cấu trúc mảng 1 chiều. Đánh đổi lấy Sự Tiện Lợi vô cực.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo mặc định
- **`new LinkedHashSet<>()`**
  - *Java Code Example:* `Set<String> uiList = new LinkedHashSet<>();`
  - Tiêm thẳng một cái `LinkedHashMap` vào lõi của `HashSet` cha. Capacity 16. Load Factor 0.75. Dây xích kép rỗng.

### 4.2. Khởi tạo Lọc Trùng Mảng (Tuyệt chiêu UI)
- **`new LinkedHashSet<>(Collection c)`**
  - Giả sử bạn lấy 1 List dữ liệu từ SQL lên, nó có nhiều bản ghi trùng. Bạn muốn lọc trùng, nhưng BẮT BUỘC giữ nguyên thứ tự sắp xếp (ORDER BY) của Database. Bọc nó vào `LinkedHashSet` là phép thuật 1 dòng code giải quyết tất cả.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

`LinkedHashSet` KHÔNG ĐỊNH NGHĨA hàm nào mới. Nó dùng lại 100% mã nguồn hàm `add`, `remove`, `contains` của `HashSet`. Nhưng Luồng thực thi (Execution Flow) ở tầng dưới thì đã bị thay đổi mạnh mẽ.

### 5.1. Nhóm Hàm Cơ Bản (CRUD) - Hiệu ứng Dây Xích

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)` (Thực chất kế thừa HashSet).
- **Purpose:** Chèn dữ liệu, lọc trùng, KHÂU VÀO CUỐI DÂY XÍCH.
- **Parameters:** `e` (Phần tử, cho phép null).
- **Return Value:** `true` / `false`.
- **Exceptions:** Không.
- **Time Complexity:** **O(1)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Tạo LinkedNode (6 con trỏ cực nặng).
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  1. Kích hoạt `map.put(e, PRESENT)`. Lúc này `map` là loại `LinkedHashMap`.
  2. Băm Hash. Rớt vào Giỏ số K.
  3. Bóc tách và móc hàm HÓOK `afterNodeInsertion`.
  4. Lấy cái Đầu Xích (Tail) của toàn bộ Mảng, khâu sợi chỉ `before` của Node Mới vào Tail cũ. Khâu chỉ `after` của Tail cũ vào Node Mới.
  5. Cập nhật Tail mới.
- **Source Code Analysis:** 
  Sự thật là Code `add` nằm ở HashSet không thay đổi. Sự thay đổi nằm ở kỹ thuật Đa hình (Polymorphism). Khi chạy Runtime, cái lõi `put` tự động biến thái theo Logic của LinkedHashMap. Khâu vá dây xích kép phía sau lưng bạn.
- **Java Code Example:**
  ```java
  Set<Integer> uiQueue = new LinkedHashSet<>();
  uiQueue.add(10);
  uiQueue.add(20); // 20 sẽ bị khâu sợi xích nằm phía sau 10.
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Tìm, Hủy, và KHÂU LIỀN MẠCH DÂY XÍCH BỊ ĐỨT.
- **Parameters:** `o`.
- **Return Value:** `true` / `false`.
- **Exceptions:** Không.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Dọn Node khổng lồ.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  1. Hashing vào Giỏ. Tìm ra Node cần giết.
  2. Rút Node đó ra khỏi cấu trúc Tree/LinkedList Đụng độ.
  3. Kích hoạt HOOK `afterNodeRemoval(Node e)`.
  4. Lấy thằng Đứng Trước nó `e.before` nối thẳng qua thằng Đứng Sau nó `e.after` (Thao tác Khâu liền sẹo kinh điển của DLL - Doubly Linked List).
- **Java Code Example:**
  ```java
  uiQueue.remove(10); // Khâu liền 20 vào trước nếu có thằng khác ở trước.
  ```

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Siêu tốc tìm kiếm.
- **Time Complexity:** O(1). Hoạt động chớp mắt. KHÔNG PHẢI CHẠY THEO DÂY XÍCH ĐỂ TÌM. Vẫn nhảy thẳng vào Giỏ Băm để tìm giống HashSet. Rất thông minh.

---

### 5.2. Nhóm Hàm Duyệt Mảng (Khác Biệt Lớn Nhất)

#### 🔥 Deep Dive: `Iterator<E> iterator()`
- **Signature:** `public Iterator<E> iterator()`
- **Purpose:** Quét sạch phần tử theo **ĐÚNG THỨ TỰ BẠN NHÉT VÀO**.
- **Return Value:** Iterator.
- **Exceptions:** Trả về null.
- **Time Complexity:** **O(N)**. NHƯNG NHANH HƠN HashSet Rất Nhiều.
- **Space Complexity:** O(1).
- **Memory Impact:** Trả về Iterator.
- **Thread Safety:** Ném `ConcurrentModificationException` nếu đang duyệt mà bị sửa mảng.
- **Execution Flow:** 
  Khác bọt hoàn toàn với HashSet. HashSet phải Quét Chậm Chạp qua từng Giỏ (Ngay cả những giỏ Rỗng không có dữ liệu).
  `LinkedHashSet` bỏ qua mảng Array Giỏ. Nó nhảy thẳng vào phần tử Đầu Tiên (Head) của Dây xích. Nó chạy dọc theo sợi dây `next` bám sát vào các phần tử. 
  👉 Do đó, nếu Mảng có Capacity = 1 Triệu ô, nhưng chỉ có 5 phần tử. HashSet tốn O(1 Triệu) để quét. `LinkedHashSet` tốn đúng O(5). Tốc độ Lặp cực bốc!

---

## 6. Internal Mechanism Rules (Quy Tắc Thay Máu HashSet)

Bí mật nằm ở dòng code này bên trong class `HashSet.java` cha:

```java
// Cái hàm tạo này bị set quyền 'mặc định' (package-private). User không gọi được. 
// Chỉ có LinkedHashSet kế thừa cùng package java.util mới gọi được.
HashSet(int initialCapacity, float loadFactor, boolean dummy) {
    map = new LinkedHashMap<>(initialCapacity, loadFactor);
}
```
Khi bạn gọi `new LinkedHashSet()`, nó sẽ ngầm tiêm cái cờ `dummy = true` vào, ép cha nó sinh ra `LinkedHashMap` thay vì `HashMap`. Một nước cờ kiến trúc lách luật ngoạn mục của đội ngũ JDK.

---

## 7. Performance Analysis Rules

| Tiêu chí | LinkedHashSet | HashSet | TreeSet |
|----------|---------------|---------|---------|
| Lọc Trùng (Thêm) | O(1) (+ 2 phép gán xích) | **O(1) Siêu nhanh** | O(log N) Chậm |
| RAM | **Nặng Nhất** | Nặng | Cực Nặng |
| Vòng Lặp Iterator | **O(Size) Cực nhanh** | O(Capacity + Size) Rùa bò | O(Size) |
| Thứ tự In ra | **100% Theo Thứ Tự Chèn**| Hỗn Loạn | Sắp xếp A-Z / Số học |

---

## 8. Version Evolution Rules
- **JDK 1.4:** Ra đời, lấp lỗ hổng mảng Set vô định hình của JDK 1.2.
- **JDK 21:** Implement interface `SequencedSet`. Thêm các hàm khủng `addFirst`, `addLast`, `removeFirst` biến LinkedHashSet hóa thân thao tác đa năng không thua gì Deque (Nhưng vẫn đảm bảo luật Lọc Trùng).

---

## 9. Interview Questions

**1. [Deep] Tại sao nói dùng Vòng lặp For duyệt mảng `LinkedHashSet` lại tốn ít tài nguyên CPU hơn rất nhiều so với duyệt `HashSet` mặc dù 2 class này có chung Cha?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến trúc Iterator ngầm.
- **Giải thích / Trả lời:** `HashSet` phải sử dụng Vòng lặp quét Mảng Băm (Array Table). Nếu Capacity là 1 Triệu, mà mảng chỉ có 2 Data. Vòng lặp phải cày qua 999.998 ô Rỗng (Tốn O(Capacity)). Rất tốn CPU vô ích. Trong khi đó, `LinkedHashSet` sử dụng Dây Xích Kép. Vòng lặp không thèm nhìn Mảng Băm. Nó nhảy thẳng vào điểm Đầu Xích (Head), đi 2 bước là chạm điểm Cuối Xích. Độ phức tạp là O(Size Data thực tế).

**2. [System Design] Có 10 nghìn Object dữ liệu bị trùng lặp. Yêu cầu của Khách Hàng: Hãy loại bỏ những đứa trùng nhau, và PHẢI DUY TRÌ BẢN GHI ĐÓ Ở ĐÚNG VỊ TRÍ HÀNG DỌC y hệt như lúc ném vào. Bạn xài Class nào?**
- **Mục đích của câu hỏi:** Ứng dụng thực tế của Set.
- **Giải thích / Trả lời:** 100% Phải xài `LinkedHashSet`. Lọc trùng bằng O(1) và bảo vệ nguyên vẹn Thứ tự (Insertion Order). Nếu xài `HashSet` thì UI in ra lộn xộn. Nếu xài `TreeSet` thì nó tự động sắp xếp (Sort) hỏng hết thứ tự gốc.

**3. [Troubleshooting] Nếu tôi chèn 3 chữ "A", "B", "C". Sau đó tôi gọi hàm chèn Đè chữ "A" lần nữa. Mảng in ra thứ tự là "B", "C", "A" (A nhảy xuống đuôi) hay vẫn là "A", "B", "C"?**
- **Mục đích của câu hỏi:** Cơ chế chèn đè (Re-insertion).
- **Giải thích / Trả lời:** Vẫn là "A", "B", "C". Khi cố nhét một Data Trùng vào `LinkedHashSet`, hàm `put` lõi phát hiện trùng. Nó HỦY BỎ thao tác. Do đó, vị trí của "A" trong sợi dây xích kép vẫn bị ghim chặt ở Đầu, không hề bị kéo xuống Đuôi. Nếu muốn A xuống Đuôi, bạn BẮT BUỘC phải gọi Lệnh Phá Hủy `remove("A")`, sau đó gọi lại `add("A")`.

**4. [Basic] Bố của `LinkedHashSet` là `HashSet`. Bố của `HashSet` là `AbstractSet`. Vậy cơ chế Đa Hình (Polymorphism) ngầm của lõi LinkedHashSet hoạt động ntn?**
- **Mục đích của câu hỏi:** OOP Principles.
- **Giải thích / Trả lời:** Gọi thông qua Constructor nội bộ `HashSet(capacity, loadFactor, dummyFlag)`. Constructor này khởi tạo biến `map = new LinkedHashMap()`. Toàn bộ các hàm add/remove dùng Đa Hình (Dynamic Dispatch) ép lõi thực thi các logic khâu dây xích kép của LinkedHashMap.

**5. [Basic] Trong Java 21, `LinkedHashSet` vừa được cấp cho năng lực gì mới?**
- **Mục đích của câu hỏi:** Cập nhật Kiến thức mới.
- **Giải thích / Trả lời:** Interface `SequencedSet`. Thêm các hàm `getFirst()`, `getLast()`, và `reversed()` để lật ngược mảng từ Dưới Lên Trên với tốc độ O(1) thần thánh.

## 10. Exercises

- **Basic:** Tạo `LinkedHashSet`. Đẩy vào "Z", "A", "B". Vòng lặp For in ra. Khẳng định nó in ra "Z", "A", "B". Chuyển class sang `HashSet`, thấy nó in lộn xộn. Chuyển sang `TreeSet`, thấy nó in "A", "B", "Z".
- **Implementation:** Viết một bộ Caching LRU (Least Recently Used) thô sơ. Kế thừa `LinkedHashSet`. Override `removeEldestEntry`.
- **Refactoring:** Chuyển đổi mã List Lọc Trùng cổ lỗ sỉ tốn 30 dòng (2 vòng for lồng nhau tìm trùng) thành 1 dòng code duy nhất: `List cleanList = new ArrayList(new LinkedHashSet(dirtyList));`.

## 11. References & Cross References
- **See Also:** [67-HashSet.md](67-HashSet.md), [59-LinkedList.md](59-LinkedList.md).
- **Prerequisites:** [72-LinkedHashMap.md](72-LinkedHashMap.md).
- **Official Documentation:** [LinkedHashSet Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashSet.html).
