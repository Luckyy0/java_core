```yaml
Difficulty: Advanced
Prerequisites:
  - Map Interface
  - Hashing Algorithms
  - Red-Black Tree
Estimated Reading Time: 90 min
Estimated Practice Time: 2.5 hours
Interview Frequency: Extremely High (Must Know)
Production Importance: Critical
Java Version:
  - 1.2
  - 1.8 (Treeify Bin)
```

# 71 - Bảng Băm Đa Dụng (HashMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.HashMap` là cấu trúc dữ liệu quan trọng số một và được hỏi phỏng vấn nhiều nhất trong toàn bộ hệ sinh thái Java.
Động lực thiết kế: Cung cấp một kho lưu trữ Key-Value (Khóa - Giá trị) với tốc độ thêm, xóa, sửa, và tra cứu đạt mức **O(1)** hằng số, bất kể kho lưu trữ đó chứa 10 phần tử hay 100 triệu phần tử.

Để đạt được phép màu O(1) này, `HashMap` hy sinh 2 thứ:
1. **Thứ tự (Order):** Các phần tử nằm lộn xộn vô trật tự.
2. **Bộ nhớ (Memory):** Nó tiêu tốn cực nhiều RAM để duy trì cấu trúc mảng băm và các Node/Tree rải rác.

## 2. Inheritance Hierarchy & Interfaces

```java
public class HashMap<K,V> extends AbstractMap<K,V>
    implements Map<K,V>, Cloneable, Serializable
```

## 3. Internal Data Structure & Memory Analysis

Kiến trúc của HashMap JDK 8+ là sự kết hợp cực kỳ tinh vi giữa 3 cấu trúc dữ liệu: **Mảng (Array) + Danh sách liên kết (Linked List) + Cây Đỏ Đen (Red-Black Tree)**.

```java
// Mảng băm chính (Array of Buckets). Luôn có kích thước là lũy thừa của 2.
transient Node<K,V>[] table;
transient int size;
int threshold;       // Ngưỡng dãn nở (Capacity * LoadFactor)
final float loadFactor; // Hệ số tải (Mặc định 0.75)
```

**Memory Layout (Object Header & Fields):**
Mỗi phần tử trong HashMap là một `Node`.
```java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;    // 4 bytes
    final K key;       // 4 bytes
    V value;           // 4 bytes
    Node<K,V> next;    // 4 bytes
} // Tổng ~ 32 bytes (kể cả Header 12 bytes) cho mỗi Entry!
```
Nếu Giỏ (Bucket) bị quá tải (trên 8 phần tử), `Node` sẽ biến hình thành `TreeNode` (Cây đỏ đen):
```java
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
    TreeNode<K,V> parent;  // 4 bytes
    TreeNode<K,V> left;    // 4 bytes
    TreeNode<K,V> right;   // 4 bytes
    TreeNode<K,V> prev;    // 4 bytes
    boolean red;           // 1 byte
} // Cực kỳ khổng lồ, tốn gấp đôi RAM so với Node thường (~ 64 bytes/Node)
```

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo mặc định (Lazy Allocation)
- **`new HashMap<>()`**
  - *Java Code Example:* `Map<String, String> map = new HashMap<>();`
  - *Initialization Process:* HashMap rất thông minh (Lazy Initialization). Khi bạn gõ lệnh này, mảng `table` VẪN LÀ NULL. Nó không cấp phát 16 ô ngay lập tức để tiết kiệm RAM. Chỉ khi bạn gọi `put()` lần đầu tiên, mảng 16 ô mới được tạo.
  - *Default Values:* Capacity = 16, LoadFactor = 0.75. Ngưỡng dãn (Threshold) = 12.

### 4.2. Khởi tạo Kích thước định sẵn (Best Practice)
- **`new HashMap<>(int initialCapacity)`**
  - *Java Code Example:* `Map<Integer, String> map = new HashMap<>(100);`
  - *Internal Call Chain:* Truyền 100, hàm `tableSizeFor(100)` dùng bitwise dịch phải sẽ ép con số 100 lên thành số lũy thừa của 2 liền kề là **128**.
  - *Typical Usage:* Luôn luôn dùng hàm này nếu bạn biết trước số lượng phần tử. Giúp tránh thảm họa Rehashing tốn O(N) CPU.

### 4.3. Khởi tạo can thiệp hệ số nén
- **`new HashMap<>(int initialCapacity, float loadFactor)`**
  - Dành cho hệ thống nhúng cần vắt kiệt RAM. Chỉnh LoadFactor lên `0.95`. Sẽ đỡ tốn RAM dãn mảng, nhưng tốc độ tra cứu chậm đi vì đụng độ (Collision) dồn cục nhiều.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

### 5.1. Nhóm Hàm Cơ Bản (CRUD)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn hoặc Cập nhật một cặp Key-Value.
- **Parameters:** `key` (Khóa, cho phép null), `value` (Giá trị, cho phép null).
- **Return Value:** `null` nếu chèn mới. Trả về `Value cũ` nếu Key đã tồn tại và bị đè.
- **Exceptions:** Không.
- **Time Complexity:** O(1) trung bình. O(log N) nếu rớt vào Cây đỏ đen. O(N) khi dãn nở mảng.
- **Space Complexity:** O(1) (tạo 1 Node mới), O(N) nếu mảng dãn nở (Rehash).
- **Memory Impact:** Tăng `modCount++`. Cấp phát 1 object `Node` (32 bytes). Có thể cấp phát mảng mới nếu `size > threshold`.
- **Thread Safety:** KHÔNG. Cực kỳ nguy hiểm. Trong JDK 7, đua luồng (race condition) tại hàm `put` gây đứt vòng xích tạo ra Vòng lặp Vô Tận (Infinite Loop) ăn 100% CPU. JDK 8 đã fix lỗi Infinite Loop, nhưng vẫn sẽ bị mất dữ liệu (Data Loss) do ghi đè con trỏ.
- **Execution Flow:**
  1. `hash(key)`: Băm key ra 32-bit integer. Dịch XOR 16 bit đầu và 16 bit cuối để chống băm chuối.
  2. Index = `(n - 1) & hash`: Tìm vị trí Giỏ (Bucket).
  3. Nếu Giỏ rỗng: Nhét Node mới vào.
  4. Nếu Giỏ có người: Duyệt danh sách liên kết. Nếu Key trùng (`equals`) ➔ Đè Value. Nếu Key không trùng ➔ Gắn Node vào ĐUÔI danh sách (JDK 8).
  5. Nếu danh sách dài quá 8 phần tử ➔ Biến hình thành Cây Đỏ Đen (Treeify).
  6. Nếu `size > threshold` ➔ Dãn mảng gấp đôi (`resize()`).
- **Source Code Analysis:**
  ```java
  final V putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict) {
      Node<K,V>[] tab; Node<K,V> p; int n, i;
      if ((tab = table) == null || (n = tab.length) == 0)
          n = (tab = resize()).length; // Cấp phát trễ (Lazy)
      if ((p = tab[i = (n - 1) & hash]) == null)
          tab[i] = newNode(hash, key, value, null); // Giỏ trống
      else {
          // Xử lý đụng độ (Collision) -> Linked List hoặc Tree
      }
      if (++size > threshold) resize(); // Dãn nở
      return oldValue;
  }
  ```
- **Java Code Example:**
  ```java
  Map<String, String> ipMap = new HashMap<>();
  ipMap.put("Localhost", "127.0.0.1");
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Tra cứu Value dựa theo Key.
- **Parameters:** `key` (Object cần tìm).
- **Return Value:** `Value` nếu tìm thấy, `null` nếu không có.
- **Exceptions:** Không.
- **Time Complexity:** O(1) trung bình. O(log N) nếu phải rà trên Cây.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** KHÔNG. Luồng 1 đang `resize`, luồng 2 gọi `get` có thể trả về null sai sự thật do mảng đang bị chia cắt.
- **Execution Flow:** Băm `hash(key)` ➔ Nhảy đến Index ➔ Rà soát Node trong Giỏ bằng vòng lặp `while (node != null)` ➔ Gọi `node.key.equals(key)` ➔ Đúng thì nhả Value.
- **Source Code Analysis:**
  Tận dụng toán tử `==` trước khi gọi `equals` để tối ưu tốc độ nếu 2 Key cùng trỏ về 1 vùng nhớ.
  ```java
  if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k))))
      return e;
  ```
- **Java Code Example:**
  ```java
  String ip = ipMap.get("Localhost");
  ```

#### 🔥 Deep Dive: `V remove(Object key)`
- **Signature:** `public V remove(Object key)`
- **Purpose:** Xóa phần tử theo Key.
- **Parameters:** `key` (Khóa cần xóa).
- **Return Value:** Value của Khóa đó (trước khi chết), hoặc `null` nếu không tìm thấy.
- **Exceptions:** Không.
- **Time Complexity:** O(1) trung bình.
- **Space Complexity:** O(1).
- **Memory Impact:** Trả 1 Node tự do cho Garbage Collector. Tăng `modCount++`. KHÔNG BAO GIỜ thu hẹp (shrink) mảng `table` dù bạn có xóa hết 1 triệu phần tử.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Tìm Node như hàm `get`. Thấy thì dùng con trỏ nối `prev.next = current.next` để tháo khớp Node ra khỏi chuỗi.
- **Source Code Analysis:** Cập nhật móc xích. Nếu xóa trên Cây thì gọi thuật toán Xóa Node Đỏ Đen lằng nhằng. Nếu Cây bị teo nhỏ xuống <= 6 phần tử, Cây sẽ thoái hóa (Untreeify) biến ngược lại thành Linked List để đỡ tốn RAM.
- **Java Code Example:**
  ```java
  ipMap.remove("Localhost");
  ```

#### 🔥 Deep Dive: `boolean containsKey(Object key)`
- **Signature:** `public boolean containsKey(Object key)`
- **Purpose:** Kiểm tra Key có tồn tại không.
- **Parameters:** `key`.
- **Return Value:** `true` nếu có, `false` nếu không.
- **Exceptions:** Không.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Gọi hàm nội bộ `getNode(hash(key), key)`. Trả về `true` nếu khác null.
- **Java Code Example:**
  ```java
  if (ipMap.containsKey("Google")) { ... }
  ```

#### 🔥 Deep Dive: `void clear()`
- **Signature:** `public void clear()`
- **Purpose:** Xóa sạch bản ghi.
- **Parameters:** Không.
- **Return Value:** `void`.
- **Exceptions:** Không.
- **Time Complexity:** O(N) với N là Capacity của mảng băm.
- **Space Complexity:** O(1).
- **Memory Impact:** Gắn `null` vào toàn bộ ô mảng. Set `size = 0`. Tăng `modCount++`. Mảng `table` KHÔNG BỊ HỦY.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Duyệt Array từ đầu đến cuối gán null.
- **Java Code Example:**
  ```java
  ipMap.clear();
  ```

---

### 5.2. Nhóm Hàm Trích Xuất (Collection Views)

#### 🔥 Deep Dive: `Set<Map.Entry<K, V>> entrySet()`
- **Signature:** `public Set<Map.Entry<K,V>> entrySet()`
- **Purpose:** Trả về một Góc nhìn (View) toàn bộ các phần tử dưới dạng Node Cặp.
- **Parameters:** Không.
- **Return Value:** Object `EntrySet`.
- **Exceptions:** Không.
- **Time Complexity:** O(1) để tạo View. O(N) khi dùng Iterator duyệt.
- **Space Complexity:** O(1). (Chỉ là 1 class bọc, không copy data).
- **Memory Impact:** Gần như 0.
- **Thread Safety:** KHÔNG. Trực tiếp quăng `ConcurrentModificationException` nếu Map bị sửa khi đang duyệt.
- **Execution Flow:** Khởi tạo object class nội bộ `EntrySet`.
- **Java Code Example:**
  ```java
  for (Map.Entry<String, String> e : ipMap.entrySet()) {
      System.out.println(e.getKey() + " -> " + e.getValue());
  }
  ```

*(Các hàm `keySet()` và `values()` hoàn toàn tương tự, chỉ khác là chúng trả về View chứa Key hoặc Value).*

---

### 5.3. Nhóm Siêu Hàm Functional (JDK 8)

#### 🔥 Deep Dive: `V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction)`
- **Signature:** `public V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction)`
- **Purpose:** Tối ưu hóa mô hình "Lấy ra, nếu rỗng thì Tính toán, Lưu lại, Trả về".
- **Parameters:** `key`, `mappingFunction` (Lambda thực thi tính toán).
- **Return Value:** Value (Cũ hoặc Mới tính).
- **Exceptions:** `RuntimeException` văng ra từ bên trong Lambda nếu có.
- **Time Complexity:** O(1) trung bình (Cộng thêm thời gian thực thi của Lambda).
- **Space Complexity:** O(1).
- **Memory Impact:** Tạo Node mới nếu Key chưa có. Tăng modCount.
- **Thread Safety:** KHÔNG. Cực kỳ nguy hiểm. **Cấm tuyệt đối** việc truyền Lambda bên trong lại đi sửa đổi chính cái Map này (Recursive Update), sẽ làm treo chương trình hoặc quăng Exception!
- **Execution Flow:** Kiểm tra `get(key)`. Nếu null, gọi `mappingFunction.apply(key)`. Nếu kết quả != null, gọi `put(key, kết quả)`.
- **Java Code Example:**
  ```java
  // Bộ đệm Cache lấy thông tin User từ Database
  Map<Integer, User> userCache = new HashMap<>();
  User u = userCache.computeIfAbsent(101, id -> database.findUserById(id));
  ```

#### 🔥 Deep Dive: `V merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> remappingFunction)`
- **Signature:** `public V merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> remappingFunction)`
- **Purpose:** Hợp nhất Value cũ và mới. Đỉnh cao của làm Word Count.
- **Parameters:** `key`, `value` (giá trị khởi tạo), `remappingFunction` (hàm gộp).
- **Return Value:** Value cuối cùng được lưu.
- **Exceptions:** Giống trên.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Nếu hàm gộp trả về `null`, Map sẽ XÓA LUÔN Key đó (Giải phóng bộ nhớ).
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Nếu Key chưa có (hoặc value null), gán = `value` truyền vào. Nếu có, gọi Lambda `(old, new) -> tính toán`. Ghi đè kết quả. Nếu kết quả null, gọi `remove(key)`.
- **Java Code Example:**
  ```java
  Map<String, Integer> wordCount = new HashMap<>();
  // Mỗi lần đụng chữ Java, biến đếm tăng 1
  wordCount.merge("Java", 1, Integer::sum);
  ```

#### 🔥 Deep Dive: `V putIfAbsent(K key, V value)`
- **Signature:** `public V putIfAbsent(K key, V value)`
- **Purpose:** Chỉ chèn nếu nhà còn trống.
- **Parameters:** `key`, `value`
- **Return Value:** Value cũ nếu Đã Có. null nếu Mới.
- **Time Complexity:** O(1).
- **Java Code Example:**
  ```java
  ipMap.putIfAbsent("Localhost", "8.8.8.8"); // Vô hiệu, vì Localhost đã có.
  ```

---

## 6. Internal Mechanism Rules (Sự Tiến Hóa và Rehashing)

### 6.1. Nghệ Thuật Rehashing (Dãn Nở Mảng)
Mảng băm bị giới hạn. Khi `size > Capacity * 0.75`, HashMap kích hoạt hàm `resize()`.
1. Nó tạo một `Node[] newTable` to **Gấp đôi** (Ví dụ 16 -> 32).
2. Nó rà soát từng ô của mảng cũ, lôi từng Node xâu chuỗi ra.
3. *Sự tối ưu thần thánh JDK 8:* Cấu trúc nhị phân của số Lũy thừa 2 cho phép nó băm lại cục diện mà KHÔNG CẦN gọi phép chia lấy dư. Nó chỉ cần AND số `hash` với bit mới nhất. 
Nếu Bit mới = 0 ➔ Node nằm yên ở vị trí cũ (VD: Index 5 -> Index 5).
Nếu Bit mới = 1 ➔ Node bị ném sang nửa bên kia của mảng (VD: Index 5 -> Index 5 + 16 = 21).
👉 Thuật toán này phân tách các cục máu đông (Collision) làm đôi một cách hoàn hảo, giảm rủi ro đụng độ.

### 6.2. Cây Hóa (TreeifyBin) JDK 8
Nếu tội phạm Hacker nhét hàng vạn Key có chung mã Hash (`"AaAa"`, `"BBBB"`...) nhằm gây DoS làm treo server. Tại 1 Giỏ (Index), LinkedList sẽ dài 1 vạn phần tử, kéo tốc độ xuống O(N).
JDK 8 xử lý: Khi chuỗi dây thòng lọng này dài tới **8** phần tử, và Capacity tổng > 64. Chuỗi sẽ lập tức bị hủy bỏ và dựng thành cấu trúc **Red-Black Tree**. Tốc độ tệ nhất lập tức được kéo về O(log N). Đảm bảo Server không bao giờ sập vì nghẽn HashMap.

---

## 7. Performance Analysis Rules

- **Time Complexity:** 
  - Hoàn hảo (Ít đụng độ): `put`, `get`, `remove` = O(1).
  - Đụng độ nhẹ (Linked List < 8): O(K) với K bé = O(1).
  - Bị Hacker tấn công (Đụng độ cực độ): O(log N) do Cây Đỏ Đen.
  - Khi dãn nở mảng: **O(N)**. Tất cả thao tác khựng lại chờ dồn mảng.
- **Space Complexity:** O(N) với rất nhiều rác.
- **CPU Cache Locality:** Cực thấp. Mảng chứa con trỏ, con trỏ trỏ đến Node nằm rải rác ngoài Heap. Quét bằng Iterator sẽ văng Cache Miss liên tục.
- **Lock Contention:** Không có khóa. Chạy đa luồng sẽ chết thẳng cẳng.

---

## 8. Version Evolution Rules
- **JDK 1.2:** Khai sinh. Dùng danh sách liên kết cho đụng độ.
- **JDK 1.4:** Sửa luật Hash xảo quyệt hơn.
- **JDK 8:** Kỷ nguyên vàng. Thêm Red-Black Tree (TreeifyBin) cứu rỗi HashMap khỏi DoS Attack. Bổ sung trọn bộ Functional Default Methods (`compute`, `merge`).

---

## 9. Interview Questions

**1. [Deep] Mô tả chi tiết quá trình xảy ra khi bạn gọi `put(Key, Value)` vào HashMap trong Java 8.**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến thức cốt lõi nhất của System Design.
- **Giải thích / Trả lời:** 
  1. Kiểm tra mảng null -> Khởi tạo mảng (16).
  2. Băm Key: `hash = key.hashCode() ^ (key.hashCode() >>> 16)`.
  3. Tính index: `index = hash & (capacity - 1)`.
  4. Nhảy vào Index. Nếu rỗng -> Bỏ Node mới vào.
  5. Nếu có Node cũ -> So sánh `hash` và `equals`. Trùng thì ghi đè Value. Không trùng thì đi tiếp xuống chuỗi Node (hoặc Cây đỏ đen). Chèn vào cuối chuỗi.
  6. Nếu chuỗi dài >= 8 và mảng > 64 -> Biến thành Cây Đỏ Đen.
  7. Tăng size. Nếu size > threshold (12) -> Gọi `resize()` nhân đôi mảng.
- **Sai lầm hay gặp (Điểm trừ):** Không biết vụ biến thành Cây đỏ đen (Treeify) ở Java 8. Không biết hàm tính index dùng toán tử AND Bitwise.
- **Điểm cộng (Bonus):** Nêu bật việc Java 8 chèn Node vào ĐUÔI chuỗi (Tail insertion), khác với Java 7 chèn vào ĐẦU chuỗi (Head insertion) nhằm tránh Infinite Loop khi đa luồng.

**2. [Troubleshooting] Mặc định HashMap chứa 16 ô. Nếu tôi chèn chính xác 13 phần tử, mảng có bị dãn nở (Resize) không? Tại sao?**
- **Mục đích của câu hỏi:** Ngưỡng dãn nở (Load Factor).
- **Giải thích / Trả lời:** CÓ. Mảng bị dãn nở ngay lúc chèn phần tử thứ 13. Vì công thức Threshold = Capacity (16) * Load Factor (0.75) = 12. Khi Size vượt quá 12, HashMap tự động vứt mảng 16, tạo mảng 32 và Rehash toàn bộ.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng đủ 16 mới nở. Hoặc tính sai `16 * 0.75`.

**3. [Basic] Hàm `hashCode()` và `equals()` đóng vai trò gì trong HashMap? Chuyện gì xảy ra nếu 2 Object có hashCode bằng nhau?**
- **Mục đích của câu hỏi:** Nền tảng Hashing.
- **Giải thích / Trả lời:** `hashCode` dùng để định vị Giỏ (Index). `equals` dùng để xác định chính xác người quen trong Giỏ đó. Nếu 2 Object có hashCode bằng nhau (nhưng nội dung khác nhau), đó gọi là Đụng độ (Hash Collision). Chúng sẽ bị nhét chung vào 1 Giỏ, móc nối với nhau thành Danh sách liên kết. Hoàn toàn không mất dữ liệu. Lần sau gọi `get`, HashMap nhảy vào Giỏ đó và gọi `equals` từng cái để lôi đúng thằng ra.

**4. [System Design] HashMap có an toàn trong môi trường Đa luồng (Multi-threading) không? Điều tồi tệ nhất có thể xảy ra là gì?**
- **Mục đích của câu hỏi:** Concurrent Issues.
- **Giải thích / Trả lời:** Hoàn toàn KHÔNG (Not Thread-Safe). Khi nhiều Thread cùng gọi `put` kích hoạt `resize()` cùng lúc, mảng sẽ bị vỡ nát. Ở Java 7, nó gây ra lỗi Vòng Lặp Vô Tận (Infinite Loop) ở linked list, làm CPU tăng vọt 100% làm cháy server. Ở Java 8 đã đỡ hơn nhưng vẫn gây mất Data (Node luồng này đè Node luồng kia) hoặc quăng `ConcurrentModificationException`. Giải pháp bắt buộc là xài `ConcurrentHashMap`.

**5. [Functional] Viết code ngắn gọn nhất đếm số lượng mỗi chữ cái trong chuỗi "abacaba" bằng API Java 8 của HashMap?**
- **Mục đích của câu hỏi:** Kỹ năng code Functional.
- **Giải thích / Trả lời:** 
  ```java
  Map<Character, Integer> counts = new HashMap<>();
  for (char c : "abacaba".toCharArray()) {
      counts.merge(c, 1, Integer::sum);
  }
  ```
- **Sai lầm hay gặp (Điểm trừ):** Hì hục viết `if-else` `containsKey`.

## 10. Exercises

- **Basic:** Khởi tạo `HashMap<String, Integer>`. Put các cặp "Nam"-20, "Lan"-22. Gọi lệnh `put("Nam", 25)`. In kết quả của câu lệnh put đó ra màn hình để chứng kiến nó trả về số 20 (Value cũ).
- **Implementation:** Viết một class `Student(int id, String name)`. Cố tình Override hàm `hashCode()` luôn `return 1` (Băm mọi thứ vào 1 giỏ). Nhét 10,000 Student vào HashMap. Đo thời gian gọi hàm `get()`. Bạn sẽ thấy thời gian kéo dài thê thảm so với khi không phá `hashCode`.
- **Refactoring:** Chuyển bộ đệm Cache cổ điển:
  ```java
  String val = cache.get(id);
  if (val == null) {
      val = database.fetch(id);
      cache.put(id, val);
  }
  ```
  Thành 1 dòng duy nhất dùng `computeIfAbsent()`.

## 11. References & Cross References
- **See Also:** [72-LinkedHashMap.md](72-LinkedHashMap.md), [75-ConcurrentHashMap.md](75-ConcurrentHashMap.md), [67-HashSet.md](67-HashSet.md).
- **Prerequisites:** [70-Map.md](70-Map.md).
- **Official Documentation:** [HashMap Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html).
