```yaml
Difficulty: Advanced
Prerequisites:
  - HashMap
  - Doubly-Linked List Concept
Estimated Reading Time: 60 min
Estimated Practice Time: 2 hours
Interview Frequency: High
Production Importance: Critical (For Caching)
Java Version:
  - 1.4
  - 21 (SequencedMap)
```

# 72 - Bảng Băm Có Thứ Tự (LinkedHashMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.LinkedHashMap` là một phiên bản tiến hóa tối cao của `HashMap`.
Mặc dù HashMap thống trị tuyệt đối về tốc độ O(1), nhưng nó mắc 2 khuyết điểm chí mạng:
1. Thứ tự duyệt Map bằng Iterator cực kỳ lộn xộn ngẫu nhiên.
2. Không thể biết được phần tử nào được chèn vào trước, phần tử nào vừa mới được truy cập.

Để giải quyết, `LinkedHashMap` ra đời với mục đích: **Xuyên một sợi dây xích liên kết kép (Doubly-Linked List) xuyên qua toàn bộ các Node trong Bảng băm**.
Động lực này mang lại 2 siêu năng lực mà HashMap không thể có:
- **Duy trì Thứ tự chèn (Insertion Order):** Lặp Iterator sẽ ra đúng thứ tự lúc `put`.
- **Duy trì Thứ tự truy cập (Access Order - LRU Cache):** Hễ ai được đọc/sửa sẽ bị bứng xuống bét mảng, ai không được dùng sẽ nổi lên đầu mảng chờ bị dọn dẹp (Xóa rác).

## 2. Inheritance Hierarchy & Interfaces

```java
public class LinkedHashMap<K,V> extends HashMap<K,V>
    implements Map<K,V> // (Từ JDK 21 Implement SequencedMap)
```
Nó **Kế thừa Trực tiếp `HashMap`**. Cho nên nó tận dụng lại toàn bộ cỗ máy băm (Hash) và Cây Đỏ Đen (Treeify) của HashMap. Nó chỉ thêm vào các đoạn dây điện móc nối (Hooks) ở các thao tác Thêm, Xóa, Sửa.

## 3. Internal Data Structure & Memory Analysis

```java
// Sợi dây xích chĩa vào Thằng Đầu Tiên (Già nhất)
transient LinkedHashMap.Entry<K,V> head;
// Sợi dây xích chĩa vào Thằng Cuối Cùng (Trẻ nhất)
transient LinkedHashMap.Entry<K,V> tail;
// Công tắc tử thần định đoạt số phận: True = Access Order, False = Insertion Order
final boolean accessOrder;
```

**Memory Layout (Gánh nặng khủng khiếp của RAM):**
Mỗi `Node` trong LinkedHashMap bị phình to để chứa thêm 2 con trỏ `before` và `after`.
```java
static class Entry<K,V> extends HashMap.Node<K,V> {
    Entry<K,V> before, after; // Tốn thêm 8 bytes/Node (hoặc 16 bytes trên 64-bit).
}
```
Mỗi cặp Key-Value lưu vào đây tốn ~ 40 bytes. Mất khoảng **25% - 30% nhiều RAM hơn** HashMap thông thường. Đổi lại, tốc độ Iterator lại nhanh hơn HashMap rất nhiều vì nó lướt trên dây xích, không phải quét qua mảng Array rỗng.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Thứ tự chèn (Mặc định)
- **`new LinkedHashMap<>()`**
  - Khởi tạo mặc định, Capacity 16, Load Factor 0.75. 
  - Biến cờ `accessOrder = false`. 
  - Đảm bảo in ra màn hình đúng y xì đúc thứ tự lúc `put()`.

### 4.2. LRU Cache (Thứ tự truy cập) - Quyền Năng Tối Thượng
- **`new LinkedHashMap<>(int capacity, float loadFactor, boolean accessOrder)`**
  - *Java Code Example:* `Map<String, String> cache = new LinkedHashMap<>(16, 0.75f, true);`
  - Nếu truyền `accessOrder = true`. Cấu trúc Bảng băm sẽ biến thành **Bộ đệm LRU (Least Recently Used)**. 
  - Mỗi khi bạn gọi `get(key)` hoặc `put(key)`, cái Node đó sẽ lập tức bị BỨNG khỏi vị trí hiện tại và VỨT XUỐNG ĐUÔI DÂY XÍCH (`tail`). Kẻ đứng ở Đầu Dây Xích (`head`) luôn luôn là kẻ Bị Lãng Quên Lâu Nhất.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. `LinkedHashMap` KHÔNG Override hàm `put`. Nó xài chùa hàm `put` của `HashMap`. Tuy nhiên, nó Override hàm `get` và một số hàm Hook ngầm bên trong.

#### 🔥 Deep Dive: Hàm Gắn Hook `afterNodeAccess(Node e)` (Ẩn ngầm)
- **Execution Flow & Source Code Analysis:**
  Khi bạn gọi `HashMap.put()`, trong lòng hàm `put` có một dòng lệnh trống tên là `afterNodeAccess(e)`. HashMap gốc để trống hàm này. LinkedHashMap sẽ Override nó:
  ```java
  void afterNodeAccess(Node<K,V> e) {
      if (accessOrder && (last = tail) != e) {
          // Kịch bản: Bứng Node 'e' lên, tháo khớp cũ, nối nó xuống Đuôi (Tail)
          // Đảm bảo e trở thành kẻ trẻ nhất.
      }
  }
  ```
  Nhờ Design Pattern **Template Method** này, LinkedHashMap cướp quyền điều khiển dây xích mà không cần viết lại toàn bộ cỗ máy băm phức tạp.

#### 🔥 Deep Dive: `V get(Object key)` và `V getOrDefault(Object key, V defaultValue)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Tra cứu Value và *Kích hoạt di chuyển Node* (nếu accessOrder = true).
- **Parameters:** `key`.
- **Return Value:** `Value` nếu có, `null` nếu không.
- **Exceptions:** Không.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Nếu accessOrder = true, nó thay đổi 6 con trỏ (next/prev) để chuyển Node xuống đuôi, ModCount tăng.
- **Thread Safety:** KHÔNG. Cực kỳ nguy hiểm. Trong LRU Cache, hàm `get` (Tưởng là Đọc) LẠI CHÍNH LÀ HÀM GHI (Sửa đổi danh sách liên kết). Nếu 2 Thread cùng `get`, đứt dây xích lập tức! Phải synchronize cẩn thận.
- **Execution Flow:** 
  1. Gọi `getNode` của HashMap cha.
  2. Nếu tìm thấy & `accessOrder == true` ➔ Gọi `afterNodeAccess(e)` để đưa Node xuống bét mảng.
  3. Trả về Value.
- **Java Code Example:**
  ```java
  Map<Integer, String> cache = new LinkedHashMap<>(16, 0.75f, true);
  cache.put(1, "Một"); cache.put(2, "Hai");
  cache.get(1); // Móc Số 1 vứt xuống dưới số 2
  System.out.println(cache.keySet()); // In ra: [2, 1]
  ```

#### 🔥 Deep Dive: `protected boolean removeEldestEntry(Map.Entry<K,V> eldest)`
- **Signature:** `protected boolean removeEldestEntry(Map.Entry<K,V> eldest)`
- **Purpose:** Cái chốt khóa tạo nên LRU Cache. Hàm này được tự động gọi mỗi khi bạn `put` một Node mới vào Map. 
- **Return Value:** Nếu trả về `true`, hệ thống lập tức **Chém chết thằng Đầu Dây Xích (eldest)**. Nếu `false`, mảng cứ dài vô tận.
- **Execution Flow:** Mặc định trong code JDK nó luôn `return false;`. Bạn BẮT BUỘC phải Override hàm này để nó phát huy tác dụng.
- **Java Code Example (Siêu kinh điển):**
  ```java
  // Tạo Cache giới hạn sức chứa đúng 100 người
  Map<String, String> cache = new LinkedHashMap<>(100, 0.75f, true) {
      @Override
      protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
          return size() > 100; // Vượt 100 thằng là Chém thằng Già Nhất!
      }
  };
  ```

#### 🔥 Deep Dive: Nhóm Hàm SequencedMap (JDK 21)
Từ Java 21, LinkedHashMap hóa thân thành Map hai đầu.
- **Signature:** `public Map.Entry<K,V> firstEntry()`, `lastEntry()`
- **Purpose:** Rút ra Node đầu/cuối với tốc độ **O(1)** (Chọc thẳng vào biến `head`/`tail`).
- **Signature:** `public Map.Entry<K,V> pollFirstEntry()`
- **Purpose:** Cắt và Xóa Node đầu tiên (O(1)). Cực mạnh để làm Hàng Đợi (Queue) chống trùng lặp.
- **Signature:** `public V putFirst(K k, V v)`
- **Purpose:** Chèn dữ liệu vào ĐẦU dây xích thay vì cuối như mặc định.

#### 🔥 Deep Dive: Nhóm Hàm Views (`keySet()`, `values()`, `entrySet()`)
- **Execution Flow:** 
  Không dùng chung ruột với HashMap! HashMap duyệt mảng phẳng. Lớp Iterator của LinkedHashMap bám vào con trỏ `head` và lặp bằng lệnh `e = e.after` cho đến khi `e == null`.
- **Time Complexity:** **O(Size)**. (Trong khi HashMap là O(Capacity + Size)). Nếu mảng có sức chứa 1 triệu, nhưng chỉ lưu 5 phần tử. LinkedHashMap nhảy 5 bước là xong. HashMap phải quét nát 1 triệu ô rỗng. Tốc độ duyệt của Linked LinkedHashMap vô đối.

---

## 6. Internal Mechanism Rules (Sự cố đa luồng chết người của LRU Cache)

Một lỗi lầm 100% lập trình viên mắc phải: "Tôi dùng `LinkedHashMap` làm LRU Cache. Tôi không gọi `put()`, tôi chỉ gọi `get()` trên 10 luồng khác nhau. Nên không sợ Đa luồng ghi đè hỏng Data".
**Sự thật tàn nhẫn:** Trong chế độ `accessOrder = true`, hàm ĐỌC (`get`) LÀ HÀM GHI (Mutative Operation). Nó thay đổi trạng thái sợi dây xích, bứt Node và chuyển xuống đuôi. 10 Thread cùng chọc `get` vào 1 Node sẽ làm hỏng con trỏ `before`/`after` gây NullPointerException hoặc Infinite Loop.
Bắt buộc phải bọc bằng `Collections.synchronizedMap(new LinkedHashMap(...))` hoặc tự viết khóa `ReentrantLock`.

---

## 7. Performance Analysis Rules

| Thao tác | LinkedHashMap | HashMap |
|----------|---------------|---------|
| `put`, `get`| O(1) (+ Overhead móc dây xích) | O(1) (Nhanh hơn 10%) |
| Chèn Null | O(1) | O(1) |
| Ram (Memory) | **Tốn cực khủng (Gánh 2 con trỏ)** | Tốn bình thường |
| Iterator Duyệt | **Siêu Cấp Tốc (O(Size))** | Chậm (O(Capacity)) |
| Thứ tự | LRU / Lịch sử Chèn | Lộn xộn ngẫu nhiên |

---

## 8. Version Evolution Rules
- **JDK 1.4:** Ra đời để thay thế sự lộn xộn của HashMap.
- **JDK 8:** Nâng cấp Treeify (Đỏ Đen) dùng chung với HashMap gốc.
- **JDK 21:** Implement `SequencedMap`. Tung ra hàng loạt API đầu cuối cực mạnh `pollFirstEntry`, `reversed()`.

---

## 9. Interview Questions

**1. [Deep] Mô tả cách tạo ra một bộ đệm LRU Cache (Least Recently Used) chỉ với vài dòng code Java Core?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến trúc System Design cơ bản.
- **Giải thích / Trả lời:** Sử dụng `LinkedHashMap`. Khởi tạo bằng Constructor 3 tham số, truyền biến cờ `accessOrder = true`. Biến cờ này sẽ ép lệnh `get()` và `put()` dời các Node đang bị thao tác xuống đuôi dây xích. Cuối cùng, override hàm `removeEldestEntry(Map.Entry eldest)` trả về `size() > MAX_CAPACITY`. Khi vượt ngưỡng, hệ thống tự động chém bỏ phần tử ở đầu dây xích (chính là kẻ bị lãng quên lâu nhất).
- **Sai lầm hay gặp (Điểm trừ):** Đi tự chế Cấu trúc dữ liệu kết hợp Array và LinkedList bằng tay (Dù cũng đúng nhưng tốn thời gian, trong khi JDK đã cấp sẵn tận răng).
- **Điểm cộng (Bonus):** Cảnh báo Interviewer rằng LRU Cache này KHÔNG an toàn Đa luồng vì hàm `get()` sẽ làm thay đổi cấu trúc dây xích. Phải dùng `SynchronizedMap` bao bọc bên ngoài.

**2. [Basic] Iterator vòng lặp của LinkedHashMap chạy nhanh hơn hay chậm hơn HashMap? Tại sao?**
- **Mục đích của câu hỏi:** Tối ưu hóa vòng lặp (Iteration Optimization).
- **Giải thích / Trả lời:** Iterator của `LinkedHashMap` chạy NHANH HƠN. Vì HashMap duyệt bằng cách lướt qua mảng Array phẳng, nó phải kiểm tra cả những cái Giỏ (Bucket) trống rỗng. Tốc độ phụ thuộc vào Capacity. Trong khi Iterator của `LinkedHashMap` trượt thẳng trên Dây xích `before/after`. Nó bỏ qua toàn bộ mảng rỗng. Tốc độ phụ thuộc vào Size thật sự của Data.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ LinkedHashMap cồng kềnh nên chạy vòng lặp chậm hơn.

**3. [Troubleshooting] Nếu tôi chèn đè `map.put("KeyCu", "ValueMoi")` vào LinkedHashMap (accessOrder = false). Thì Key đó có bị bứt xuống cuối dây xích không?**
- **Mục đích của câu hỏi:** Hành vi Insertion Order.
- **Giải thích / Trả lời:** KHÔNG. Khi chèn đè, nó chỉ cập nhật Value bên trong Node. Vị trí trên Dây xích (Thứ tự chèn) của Key đó VẪN BẤT ĐỘNG. Nếu muốn đưa nó xuống cuối, bạn phải `remove` nó ra rồi `put` lại từ đầu.

**4. [Deep] HashMap.put() làm sao báo hiệu cho LinkedHashMap biết để móc dây xích mà không cần Override hàm put?**
- **Mục đích của câu hỏi:** Thiết kế mã nguồn JDK (Design Patterns).
- **Giải thích / Trả lời:** Kỹ sư JDK dùng **Template Method Pattern**. Trong hàm `putVal` của HashMap có rải sẵn các hàm Hook trống (VD: `afterNodeAccess`, `afterNodeInsertion`). HashMap gốc để trống các hàm này. LinkedHashMap chỉ việc Override các hàm Hook đó để cài cắm logic nối dây xích vào hệ thống băm của HashMap cha.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng LinkedHashMap chép lại toàn bộ thuật toán Băm.

**5. [Basic] LinkedHashMap cho phép chứa Key null không?**
- **Mục đích của câu hỏi:** Xử lý rác Sentinel.
- **Giải thích / Trả lời:** CÓ. Hoàn toàn giống HashMap. Cho phép đúng 1 Key null (nằm ở Bucket 0).

## 10. Exercises

- **Basic:** Khởi tạo LinkedHashMap. Chèn "Mot"-1, "Hai"-2, "Ba"-3. Duyệt in ra, quan sát nó giữ đúng thứ tự 1-2-3. Đổi sang xài HashMap để xem nó bị lộn xộn.
- **Implementation:** Implement một class `MyCache<K,V>` kế thừa LinkedHashMap. Đặt `maxSize = 3`. Truyền accessOrder = true. Bỏ 3 món đồ. `get` món số 1. Nhét món số 4 vào. In ra xem món nào bị văng mất (Đáp án: Món số 2 bị văng vì món 1 vừa được chạm tay vào).
- **Design:** Viết một mã Đo đạc Benchmark (Dùng `System.nanoTime()`). Tạo 1 HashMap và 1 LinkedHashMap cùng có capacity 1 Triệu ô. Nhét 10 phần tử vào. Đo thời gian chạy vòng lặp `for-each` xem thằng nào cán đích trước. (Đập tan lầm tưởng LinkedHashMap chậm hơn).

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [68-LinkedHashSet.md](68-LinkedHashSet.md).
- **Prerequisites:** [71-HashMap.md](71-HashMap.md).
- **Official Documentation:** [LinkedHashMap Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html).
