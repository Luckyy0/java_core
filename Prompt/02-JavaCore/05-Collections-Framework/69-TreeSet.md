```yaml
Difficulty: Advanced
Prerequisites:
  - TreeMap
  - NavigableSet
  - Comparable / Comparator
Estimated Reading Time: 45 min
Estimated Practice Time: 60 min
Interview Frequency: Medium
Production Importance: Medium (Dùng cho bảng xếp hạng / Lọc trùng có sort)
Java Version:
  - 1.2
```

# 69 - Tập Hợp Cây Đỏ Đen (TreeSet) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.TreeSet` là con thú hiếm trong gia đình Set.
**Động lực thiết kế:** `HashSet` là vua tốc độ nhưng ngẫu nhiên. `LinkedHashSet` giữ được thứ tự chèn. Thế nhưng nếu bài toán yêu cầu: "Hãy chứa cho tôi các Điểm Thi Không Trùng Lặp, và PHẢI SẮP XẾP LUÔN THEO TỪ THẤP ĐẾN CAO", thì cả 2 class trên đều bó tay.
`TreeSet` ra đời để giải quyết bài toán: **Vừa Lọc Trùng (Uniqueness), Vừa Tự Động Sắp Xếp (Auto-Sorting)** theo luật (A-Z, hoặc Min-Max). Mọi phần tử ném vào sẽ tự động rơi vào đúng vị trí của nó trên Thước Đo.
Để làm được điều này, nó hy sinh tốc độ băm O(1), chấp nhận tốc độ chậm hơn **O(log N)**.

## 2. Inheritance Hierarchy & Interfaces

```java
public class TreeSet<E> extends AbstractSet<E>
    implements NavigableSet<E>, Cloneable, java.io.Serializable
```
Điểm ăn tiền nằm ở Interface `NavigableSet`. Nó cung cấp cho TreeSet siêu năng lực Trích xuất Mảng con (SubSet) và tra cứu lân cận (Lớn Hơn, Nhỏ Hơn).

## 3. Internal Data Structure & Memory Analysis

```java
// Lõi vật lý thực chất là một TreeMap (Cây Đỏ Đen)
private transient NavigableMap<E,Object> m;

// Rác tĩnh Dummy
private static final Object PRESENT = new Object();
```
**Memory Layout:**
Giống hệt `HashSet`. Nó ủy quyền 100% cho `TreeMap`. Mỗi phần tử ném vào biến thành 1 Node Cây Đỏ Đen (Rất ngốn RAM vì chứa 5 tham chiếu: Key, Value, Bố, ConTrái, ConPhải, MàuSắc).

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Sắp xếp Tự nhiên (Natural Ordering)
- **`new TreeSet<>()`**
  - *Java Code Example:* `Set<String> set = new TreeSet<>();`
  - BẮT BUỘC class ném vào phải implement `Comparable` (VD: String, Integer). Nếu bạn ném Class tự tạo mà quên Comparable ➔ Quăng `ClassCastException`.

### 4.2. Khởi tạo Ép luật So Sánh (Custom Comparator)
- **`new TreeSet<>(Comparator<? super E> comparator)`**
  - Khuyên dùng: `new TreeSet<>(Collections.reverseOrder())` để lật ngược thứ tự từ To xuống Nhỏ.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Đặc thù hàm thêm/xóa phụ thuộc thuật toán Quay Cây (Rotations).

### 5.1. Nhóm Hàm Cơ Bản (CRUD)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn dữ liệu, lọc trùng, chèn vào đúng Tọa Độ trên Cây.
- **Parameters:** `e` (Phần tử, CẤM TIỆT null).
- **Return Value:** `true` nếu chèn thành công. `false` nếu Đã Có (Bị văng).
- **Exceptions:** `NullPointerException` nếu truyền null. `ClassCastException` nếu Object không so sánh được.
- **Time Complexity:** **O(log N)** (Phải trèo từ Đỉnh Cây xuống các Nhánh).
- **Space Complexity:** O(1).
- **Memory Impact:** Tạo Node lá, có thể kích hoạt Đổi màu Cây.
- **Thread Safety:** KHÔNG. Cây sẽ bị xé nát nến bị quay (Rotate) bởi 2 luồng.
- **Execution Flow:** 
  1. Đẩy lệnh cho `TreeMap.put(e, PRESENT)`.
  2. Bắt đầu từ Root. Chạy so sánh (Hàm `compareTo()`). Nhỏ đi Trái, Lớn đi Phải.
  3. Nếu đụng kết quả `0` (Bằng nhau) ➔ Dừng lại, nhả kết quả trùng. Lệnh `add` văng `false`.
  4. Nếu đi đến Tận Cùng (Lá rỗng) ➔ Chèn Node vào. 
  5. Gọi thuật toán `fixAfterInsertion` (Cân bằng Cây Đỏ Đen bằng Đảo màu và Quay).
- **Source Code Analysis:** Chú ý kỹ, `TreeSet` KHÔNG dùng hàm `equals()` hay `hashCode()` để kiểm tra trùng lặp. Nó định nghĩa "Trùng Lặp" thông qua hàm **`compareTo() == 0`**. Nếu `compareTo` trả về 0, nó phán là trùng.
- **Java Code Example:**
  ```java
  Set<Integer> tree = new TreeSet<>();
  tree.add(5); tree.add(1); tree.add(10); // Cây tự xếp: 1 -> 5 -> 10
  // tree.add(null); // BÙM! NullPointerException.
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Giết phần tử và Khâu lại Cây.
- **Time Complexity:** **O(log N)**.
- **Execution Flow:** Gọi `TreeMap.remove()`. Tìm Node bằng Binary Search ➔ Xóa Node ➔ Gọi `fixAfterDeletion` (Quay cân bằng bù trừ).

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Tra cứu (Rất nhanh O(log N)).
- **Time Complexity:** **O(log N)**. Chậm hơn `HashSet` O(1).

---

### 5.2. Nhóm Hàm Định Vị Navigable (Siêu Quyền Năng)

Đây là các hàm giúp TreeSet vượt trội trong các bài toán lân cận. 

#### 🔥 Deep Dive: `E first()` và `E last()`
- **Signature:** `public E first()` / `public E last()`
- **Purpose:** Lấy Thằng Nhỏ Nhất (Ngoài cùng bên trái) và Thằng To Nhất (Ngoài cùng bên phải).
- **Exceptions:** `NoSuchElementException` nếu rỗng.
- **Time Complexity:** **O(log N)**. (Vì nó phải chạy hết nhánh trái/phải. Dù TreeMap có 캐시 `firstEntry`).

#### 🔥 Deep Dive: `E lower(E e)` và `E higher(E e)`
- **Signature:** `public E lower(E e)` / `public E higher(E e)`
- **Purpose:** Tìm láng giềng. `lower`: Tìm thằng LỚN NHẤT nhưng phải NHỎ HƠN `e` (Dấu `<`). `higher`: Tìm thằng NHỎ NHẤT nhưng phải LỚN HƠN `e` (Dấu `>`).
- **Return Value:** Dữ liệu, hoặc `null` nếu không tìm ra.
- **Time Complexity:** **O(log N)**.
- **Java Code Example:**
  ```java
  // Có mảng điểm thi 1, 5, 8, 10
  tree.lower(8); // Trả về 5 (Sát vách nhỏ hơn 8)
  tree.higher(8); // Trả về 10 (Sát vách lớn hơn 8)
  ```

#### 🔥 Deep Dive: `E floor(E e)` và `E ceiling(E e)`
- **Signature:** `public E floor(E e)` / `public E ceiling(E e)`
- **Purpose:** Tìm láng giềng BAO GỒM CẢ DẤU BẰNG. `floor`: `<=`. `ceiling`: `>=`.
- **Time Complexity:** **O(log N)**.
- **Java Code Example:**
  ```java
  tree.floor(8); // Trả về 8 (Vì nó có dấu bằng)
  tree.ceiling(6); // Trả về 8 (Bằng hoặc Lớn hơn gần nhất)
  ```

#### 🔥 Deep Dive: `E pollFirst()` và `E pollLast()`
- **Signature:** `public E pollFirst()` / `public E pollLast()`
- **Purpose:** Vừa Lấy ra, Vừa Giết luôn Min/Max. Giống Hàng Đợi Ưu Tiên.
- **Time Complexity:** **O(log N)**.

---

## 6. Internal Mechanism Rules (Sự Hiểu Lầm Về Trùng Lặp)

Trong `HashSet`, 2 Object được coi là "Trùng" khi: `A.hashCode() == B.hashCode()` VÀ `A.equals(B) == true`.
Nhưng trong `TreeSet`, nó làm phản. Khái niệm Trùng (Duplicates) được quyết định **BỞI HÀM COMPARATOR (HOẶC COMPARABLE)**.
Nếu bạn viết một Class so sánh 2 Nhân Viên theo Tuổi. Hàm `compareTo` trả về `0` nếu 2 người bằng tuổi.
Khi bạn ném nhân viên A (20 tuổi) và nhân viên B (20 tuổi) vào TreeSet. Mặc dù Tên họ khác nhau, ID khác nhau (`equals` trả false). Nhưng `compareTo == 0`, `TreeSet` SẼ VỨT NHÂN VIÊN B VÀO THÙNG RÁC vì cho rằng nó Trùng Lặp.
👉 Khế ước Sinh Tử: BẮT BUỘC phải cẩn thận khi định nghĩa hàm compareTo. Phải giải quyết tie-breaker (nếu bằng tuổi thì đọ Tên, bằng Tên thì đọ ID) để tránh vứt nhầm Object.

---

## 7. Performance Analysis Rules

| Tiêu chí | TreeSet | HashSet | PriorityQueue |
|----------|---------|---------|---------------|
| Tra cứu (`contains`) | **O(log N)** | **O(1) Siêu Đỉnh** | O(N) Tồi Tệ |
| Lọc Trùng (Thêm) | O(log N) | O(1) | O(log N) |
| Thứ tự Lặp | **Sắp xếp Tăng Dần Tuyệt đối** | Lộn Xộn | Lộn Xộn |
| Lấy Range (Từ x đến y)| **Hỗ Trợ Rất Tốt (subSet)** | Bó tay | Bó tay |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Giới thiệu TreeSet.
- **JDK 1.6:** Tích hợp Interface `NavigableSet`. Nâng tầm cấu trúc, biến nó thành cỗ máy định vị lân cận siêu hạng thay vì chỉ sắp xếp.

---

## 9. Interview Questions

**1. [Deep] Hàm `add()` của TreeSet mất bao lâu (Độ phức tạp) và tại sao nó không phải O(1) như HashSet?**
- **Mục đích của câu hỏi:** Hiểu thuật toán Cây.
- **Giải thích / Trả lời:** Mất **O(log N)**. HashSet băm thẳng mã Hash ra thành Tọa Độ (Index) nên chọt cái là tới liền (O(1)). Còn TreeSet sử dụng Cây Nhị Phân (Cụ thể là Đỏ Đen). Dữ liệu nhét vào Cây không hề biết tọa độ mảng. Nó phải bắt đầu ở Gốc (Root), rẽ Trái hoặc Phải, trèo xuống hố sâu cho tới khi đụng Đáy Lá. Vì chiều cao cây là log N, nên thời gian luôn bị khóa ở O(log N). Bù lại, nó không bao giờ bị nghẽn (Collision) vỡ trận như Mảng Băm.

**2. [Troubleshooting] TreeSet có cho phép thêm `null` không? Sẽ ra sao nếu ta cố tình chèn?**
- **Mục đích của câu hỏi:** Trắc nghiệm Contract JDK.
- **Giải thích / Trả lời:** KHÔNG. Cấm tuyệt đối (Từ JDK 7 trở đi). Nó sẽ văng thẳng **`NullPointerException`**. Lý do: Vì TreeSet bắt buộc phải Sắp Xếp dữ liệu. Muốn sắp xếp thì phải gọi hàm so sánh `a.compareTo(b)`. Nếu `a` hoặc `b` là null, hàm sẽ ném NPE. Thay vì chờ đợi lỗi ảo, JDK đóng chặt cánh cửa và chửi thẳng từ lúc gọi hàm `add(null)`.

**3. [System Design] Bài toán: Làm một Hệ thống Leaderboard. Lấy top những người Vượt hoặc Bằng 100 điểm. Dùng class nào?**
- **Mục đích của câu hỏi:** Vận dụng Navigable API.
- **Giải thích / Trả lời:** Tuyệt hảo nhất là `TreeSet`. Nhét UserScore vào. Để lấy danh sách Từ 100 điểm trở lên, chỉ cần gọi 1 dòng code: `treeSet.tailSet(100, true)`. Nó lập tức cắt lìa cành Cây và bốc ra mảng con toàn người điểm cao. O(log N) siêu tốc.

**4. [Basic] Làm sao đảo ngược thứ tự một TreeSet từ Nhỏ-Lớn sang Lớn-Nhỏ?**
- **Mục đích của câu hỏi:** API usage.
- **Giải thích / Trả lời:** Có 2 cách. (1) Truyền vào Constructor: `new TreeSet<>(Collections.reverseOrder())`. (2) Dùng API lật ngược mảng động: Gọi `tree.descendingSet()` trả về 1 view Set mới đảo lộn vòng lặp.

**5. [Basic] Khác biệt cốt lõi về khái niệm "Trùng lặp" giữa HashSet và TreeSet?**
- **Mục đích của câu hỏi:** Ranh giới Equals vs CompareTo.
- **Giải thích / Trả lời:** HashSet dùng dao đôi: `hashCode() == hashCode() && equals() == true`. TreeSet dùng dao đơn: `compareTo() == 0`. Lỗi lớn nhất của Junior là Override sai CompareTo gây vứt nhầm dữ liệu trên TreeSet.

## 10. Exercises

- **Basic:** Tạo TreeSet kiểu Integer. Đẩy bừa bãi: 99, 1, 5, 20. Gọi vòng lặp foreach in ra. Chắc chắn in ra: 1, 5, 20, 99. Gọi hàm `lower(10)` ➔ Nhả ra 5. Gọi hàm `higher(10)` ➔ Nhả ra 20.
- **Implementation:** Viết thuật toán tìm Các Chuyến Bay Khởi Hành Sát Nút Thời Gian (Flight Scheduler).
  Lưu mốc thời gian vào TreeSet. Có chuyến lúc 8h, 9h, 11h. Giờ hiện tại là 8h30. Dùng hàm `ceiling()` để máy chủ nhả ra chuyến bay Kế Tiếp (9h). Rất nhẹ nhàng, không cần code vòng lặp tìm min.
- **Refactoring:** Phát hiện một đồng nghiệp đang code logic Tìm Dữ Liệu Lân Cận bằng ArrayList. (Hắn ta Sort cái List tốn O(N log N), sau đó lại For i tốn O(N) để tìm lân cận). Đập bỏ code đó, tiêm thẳng TreeSet, dùng API `floor` và `ceiling` giảm tải CPU hàng chục lần.

## 11. References & Cross References
- **See Also:** [73-TreeMap.md](73-TreeMap.md), [65-PriorityQueue.md](65-PriorityQueue.md).
- **Prerequisites:** [66-Set.md](66-Set.md).
- **Official Documentation:** [TreeSet Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html).
