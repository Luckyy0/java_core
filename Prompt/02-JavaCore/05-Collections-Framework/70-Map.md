```yaml
Difficulty: Basic
Prerequisites:
  - Hashing Concept
  - Collection Interface
Estimated Reading Time: 45 min
Estimated Practice Time: 45 min
Interview Frequency: Extremely High
Production Importance: Critical (Xương sống của Java)
Java Version:
  - 1.2
  - 1.8 (Cải tổ mạnh API Lambda)
  - 9 (Factory Methods)
```

# 70 - Bảng Ánh Xạ (Map Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.Map` là cấu trúc dữ liệu quan trọng bậc nhất trong thế giới lập trình. Mọi ngôn ngữ lập trình đều phải có nó (Python gọi là Dictionary, C# gọi là Dictionary, JS gọi là Object/Map).
**Động lực thiết kế:** Rất nhiều trường hợp thực tế không thể lưu dữ liệu thành 1 mảng thẳng băng, mà phải lưu dưới dạng **Từ Điển (Dictionary) - Từ và Nghĩa**.
- Tìm SĐT từ Tên người.
- Tìm Mật khẩu từ Username.
- Tìm IP từ Domain.

Map mô phỏng cấu trúc **Cặp Khóa-Giá Trị (Key-Value Pair)**.
Quy luật Sinh tử của Map: **Value thì có thể trùng nhau, nhưng KEY BẮT BUỘC PHẢI LÀ ĐỘC NHẤT (Unique)**. Giống như 2 người có thể cùng Tên (Value), nhưng không bao giờ được phép trùng số CCCD (Key).

## 2. Inheritance Hierarchy & Interfaces

```java
public interface Map<K,V>
```
Đặc biệt lưu ý: **Map KHÔNG KẾ THỪA TỪ Collection**. Nó là một Nhánh Độc Lập hoàn toàn. Khác với List và Set (chứa 1 object). Map chứa 1 Cặp Object. Do đó API của nó không thể dùng chung với Collection.
Các Implementation lừng danh:
1. **`HashMap`**: Vua tốc độ O(1). Khuyên dùng. Lộn xộn.
2. **`LinkedHashMap`**: O(1) + Giữ thứ tự nhét vào. Nặng RAM.
3. **`TreeMap`**: O(log N) + Tự động sắp xếp Key.
4. **`ConcurrentHashMap`**: Siêu cấp Map Đa luồng.

---

## 3. Comprehensive Initialization Rules (Các cách khởi tạo)

Vì là Interface, Map phải được gọi qua Class hoặc Factory.

### 3.1. Khởi tạo Bảng băm tiêu chuẩn
- **`new HashMap<>()`**
  - *Java Code Example:* `Map<String, Integer> scores = new HashMap<>();`
  - Nhanh, chuẩn, phổ biến nhất.

### 3.2. Khởi tạo Map Đóng Băng (JDK 9+)
- **`Map.of(k1, v1, k2, v2...)`**
  - *Java Code Example:* `Map<String, String> config = Map.of("HOST", "localhost", "PORT", "8080");`
  - Đóng băng dữ liệu. Tối đa 10 cặp. CẤM SỬA, CẤM XÓA, CẤM KEY NULL. Siêu tối ưu.
- **`Map.ofEntries(Map.entry(k,v), ...)`**
  - Dành cho Map bất biến lớn hơn 10 cặp.

---

## 4. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. API của Map được chia làm 2 thời kỳ: Trước JDK 8 (Rất cục mịch) và Từ JDK 8 (Tích hợp Lambda Func cực thông minh).

### 4.1. Nhóm Hàm Cơ Bản (CRUD Cổ điển)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `V put(K key, V value)`
- **Purpose:** Chèn một cặp Khóa-Giá Trị vào Map. Nếu Key Đã Có, ghi đè Value Cũ.
- **Parameters:** `key` (Bắt buộc Khác biệt, có thể null tùy impl), `value` (Có thể null).
- **Return Value:** Value CŨ (Nếu vừa xảy ra Ghi đè). Trả về **`null`** (Nếu đây là Key mới toanh).
- **Exceptions:** `UnsupportedOperationException` nếu Map đóng băng. NPE nếu truyền null vào class cấm null.
- **Time Complexity:** O(1) trên HashMap.
- **Space Complexity:** O(1).
- **Memory Impact:** Sinh Node Entry. Dãn mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Băm Key tìm Giỏ. Ném Node vào. 
- **Source Code Analysis:** Chú ý việc nó nhả về Value Cũ. Rất hữu dụng khi cần lưu Log biến động.
- **Java Code Example:**
  ```java
  Map<String, Integer> map = new HashMap<>();
  map.put("A", 1); // null
  Integer old = map.put("A", 100); // 1. (Value 1 vừa bị giết)
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `V get(Object key)`
- **Purpose:** Đưa Chìa khóa đây, tao trả Vật phẩm cho.
- **Parameters:** `key`.
- **Return Value:** Trả về Value. Hoặc `null` nếu Không tìm thấy Key (Hoặc trùng hợp Value đó chứa cục rỗng).
- **Exceptions:** NPE (Tùy impl).
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Rất tốn CPU để Băm mã Hash, nên hạn chế gọi nhiều lần 1 key.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** `hashCode()` ➔ Tìm giỏ ➔ Vòng lặp `equals()` tìm Entry ➔ Rút Value.
- **Java Code Example:**
  ```java
  Integer val = map.get("A");
  ```

#### 🔥 Deep Dive: `V remove(Object key)`
- **Signature:** `V remove(Object key)`
- **Purpose:** Ném cái Chìa Khóa, tao giết cả cặp Node quăng sọt rác.
- **Parameters:** `key`.
- **Return Value:** Value vừa bị xóa chết. `null` nếu không có.
- **Time Complexity:** O(1).
- **Java Code Example:**
  ```java
  map.remove("A");
  ```

#### 🔥 Deep Dive: `boolean containsKey(Object key)` và `boolean containsValue(Object value)`
- **Signature:** `boolean containsKey(Object key)` / `boolean containsValue(Object value)`
- **Purpose:** Tra cứu tồn tại.
- **Time Complexity:** 
  - `containsKey`: **O(1)**. Siêu nhanh nhờ Băm Key.
  - `containsValue`: **O(N)**. RẤT CHẬM VÀ NGU. Vì Map không băm Value. Nó phải dùng vòng lặp vét cạn quét hàng vạn Node.
- **Execution Flow:** Đừng bao giờ lạm dụng `containsValue`.

---

### 4.2. Nhóm Hàm Biến Hình (Collection Views)

Map không có Vòng lặp. Để duyệt nó, bạn phải ép nó Trọc Xác (Biến hình) thành các Collection 1 chiều.

#### 🔥 Deep Dive: `Set<K> keySet()`
- **Signature:** `Set<K> keySet()`
- **Purpose:** Bóc toàn bộ KEY ra thành một cái rổ (Set độc nhất).
- **Return Value:** Trả về một Tập Hợp các Key.
- **Time Complexity:** O(1) để gọi hàm (Vì trả về con trỏ View ngầm). Nhưng O(N) khi quét Set đó.
- **Java Code Example:**
  ```java
  for(String key : map.keySet()) { ... }
  ```

#### 🔥 Deep Dive: `Collection<V> values()`
- **Signature:** `Collection<V> values()`
- **Purpose:** Bóc toàn bộ VALUE (Cho phép trùng lặp) thành một Mảng lộn xộn.
- **Return Value:** Một cấu trúc Collection. Đừng dùng Set vì Value bị lặp.

#### 🔥 Deep Dive: `Set<Map.Entry<K, V>> entrySet()`
- **Signature:** `Set<Map.Entry<K, V>> entrySet()`
- **Purpose:** CAO CẤP NHẤT. Gom cả Khóa lẫn Giá Trị gộp thành 1 cặp (Entry).
- **Time Complexity:** O(N) quét là tối ưu nhất.
- **Java Code Example:**
  ```java
  // TỐT NHẤT: Bốc 1 nhát ăn cả 2 thông tin (Không bị gọi hàm Hash dư thừa)
  for(Map.Entry<String, Integer> entry : map.entrySet()) {
      System.out.println(entry.getKey() + ":" + entry.getValue());
  }
  ```

---

### 4.3. Nhóm Hàm Hiện Đại Bọc Giáp (JDK 8+ API)

Lập trình viên thường khổ sở với cục `NullPointerException`. JDK 8 cho ra mắt bộ API tuyệt tác giúp chặn đứng mọi bug Null và Rỗng.

#### 🔥 Deep Dive: `V getOrDefault(Object key, V defaultValue)`
- **Signature:** `V getOrDefault(Object key, V defaultValue)`
- **Purpose:** Tìm Key, nếu không ra, nhả luôn kết quả Mặc Định an toàn thay vì nhả `null`.
- **Return Value:** `Value` nếu có. `defaultValue` nếu không có.
- **Time Complexity:** O(1).
- **Java Code Example:**
  ```java
  // Tìm điểm của Tân, nếu Tân không tồn tại, cho luôn 0 điểm thay vì ném Null
  int diem = map.getOrDefault("Tân", 0); 
  ```

#### 🔥 Deep Dive: `V putIfAbsent(K key, V value)`
- **Signature:** `V putIfAbsent(K key, V value)`
- **Purpose:** Chỉ nhét vào NẾU NHƯ CHỖ ĐÓ CHƯA CÓ AI (Hoặc có mà đang NULL).
- **Return Value:** Value cũ nếu Đã có. `null` nếu nhét thành công.
- **Execution Flow:** Giải phóng lập trình viên khỏi cụm code lằng nhằng `if (!map.containsKey(k)) map.put(k, v)`. Vừa tiết kiệm 1 lần CPU băm Hash, vừa chống Deadlock đa luồng.
- **Java Code Example:**
  ```java
  map.putIfAbsent("A", 100);
  ```

#### 🔥 Deep Dive: `V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction)`
- **Signature:** `V computeIfAbsent(...)`
- **Purpose:** Đỉnh cao của Caching (Lazy Load). Chỉ tính toán và Nhét vào nếu Key chưa tồn tại.
- **Parameters:** `key`, và 1 hàm Lambda `Function` có chi phí xử lý cực kỳ Đắt Đỏ.
- **Execution Flow:** Nó tra Key. Nếu Key CÓ SẴN ➔ Nó chộp Value trả về luôn (Không thèm chạy Hàm Lambda). Nếu Key KHÔNG CÓ ➔ Nó mới Kích Hoạt chạy Hàm Lambda Tính Toán ➔ Ra kết quả ➔ Tự động Nhét Cặp đó vào Map ➔ Trả về luôn. Tuyệt hảo!
- **Java Code Example:**
  ```java
  // Lần 1: Gọi DB tốn 5s. Lần 2: Lấy thẳng từ Cache tốn 0s.
  String data = cache.computeIfAbsent("US_Users", k -> callDatabaseTốn5Giây(k));
  ```

#### 🔥 Deep Dive: `V merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> remappingFunction)`
- **Signature:** `V merge(...)`
- **Purpose:** Hợp thể hoặc Ghi đè (Dùng làm bộ Đếm Cực Mạnh).
- **Parameters:** `key`, `value` mới, hàm `BiFunction` kết hợp (Value cũ, Value mới).
- **Execution Flow:** Nếu Key ko có ➔ Nhét Value mới. Nếu Key đã có ➔ Đưa 2 Value cho hàm Lambda Xử lý ra KẾT QUẢ GỘP chung ➔ Đè xuống Map.
- **Java Code Example:**
  ```java
  // Đếm số lần xuất hiện của chữ "Apple" cực kỳ nghệ thuật
  map.merge("Apple", 1, Integer::sum); 
  ```

---

## 5. Internal Mechanism Rules (Quy Định Kế Thừa Giao Diện)

Khác biệt chí mạng: 
Giao diện `Map.Entry<K, V>` là một Interface Cấp Con lồng bên trong Giao diện `Map`.
Bất kỳ Class nào chế tạo Map đều phải cắt nghĩa lại 2 thứ:
1. Cách tổ chức mảng băm (Hoặc Cây).
2. Tự định nghĩa một Class nội bộ implement `Map.Entry` (Ví dụ `HashMap.Node`) để chứa Cặp Key/Value. Khối Node này bắt buộc phải che giấu khỏi con mắt người dùng, chỉ lòi ra cặp `getKey()` và `getValue()`.

---

## 6. Performance Analysis Rules

`Map` không nói lên Performance. Nó phụ thuộc vào kẻ thực thi:

| Tiêu chí | HashMap | LinkedHashMap | TreeMap |
|----------|---------|---------------|---------|
| Truy xuất (get/put)| **O(1) Vô địch**| O(1) (+ overhead xích)| **O(log N)** |
| Sort (Sắp xếp) | Không | Không (Chỉ giữ thứ tự chèn)| **Sắp tăng dần A-Z**|
| RAM | Vừa phải | Ngốn nhất | Ngốn nhì |

---

## 7. Version Evolution Rules
- **JDK 1.2:** Giới thiệu cấu trúc Cặp Key-Value. Xóa sổ class cũ rích `Hashtable`.
- **JDK 1.8:** Cuộc Cách Mạng. Đưa vào Map hàng chục hàm Lambda (`compute`, `merge`, `forEach`, `replaceAll`). Biến Map trở thành cỗ máy lập trình Hướng Hàm (Functional Programming).

---

## 8. Interview Questions

**1. [Deep] Tại sao Map lại không kế thừa từ interface Collection?**
- **Mục đích của câu hỏi:** Trắc nghiệm hiểu biết OOP Design.
- **Giải thích / Trả lời:** Vì bản chất cấu trúc vật lý của chúng không tương thích. `Collection` định nghĩa mảng một chiều lưu trữ Các Thực Thể Đơn Lẻ (Objects). Hàm `add(E e)` chỉ nhận vào 1 biến. Trong khi đó, `Map` định nghĩa Bảng Ánh Xạ không gian 2 chiều (Key nối sang Value). Hàm cốt lõi của nó là `put(K key, V value)` nhận vào 2 biến riêng biệt. Nếu ép Map kế thừa Collection, code sẽ sinh ra hàng đống hàm không sử dụng được, vi phạm Nguyên lý Phân tách Giao diện (Interface Segregation Principle trong SOLID).
- **Sai lầm hay gặp (Điểm trừ):** Không biết cách trả lời. Cười.

**2. [System Design] Có nên dùng biến `Integer` làm Key trong Map không? Khác gì với dùng biến `String`?**
- **Mục đích của câu hỏi:** Nắm vững cấu trúc Băm (Hash Collision).
- **Giải thích / Trả lời:** Cực kỳ nên dùng `Integer`. Vì hàm `hashCode()` của Integer được thiết kế nhả thẳng ra Chính Con Số Đó (`return value;`). Phép băm này đạt hiệu suất 100% không bao giờ bị Đụng Độ (Collision) nếu bộ nhớ đủ to. (Ví dụ Key 10 luôn ra hash 10). Nếu dùng `String`, thuật toán băm chữ cái sẽ có rủi ro sinh ra cùng 1 số (Ví dụ "Aa" và "BB" băm ra cùng 1 số Hash), làm giảm tốc độ truy xuất trên Mảng lớn.

**3. [Performance] Sự khác biệt về CPU Cycle khi duyệt Map bằng `keySet()` so với duyệt bằng `entrySet()`?**
- **Mục đích của câu hỏi:** Tối ưu hóa Big O ngầm định.
- **Giải thích / Trả lời:** Rất nhiều Coder có thói quen tồi:
  `for(K key : map.keySet()) { V val = map.get(key); }`
  Cách code này Cực Tệ. Vòng lặp mất O(N). Nhưng bên trong lại gọi thêm `map.get(key)` tốn thêm lệnh Băm Hash, tính toán phép AND bitwise rớt xuống giỏ. 
  Cách code Chuẩn Vàng:
  `for(Map.Entry<K,V> entry : map.entrySet()) { entry.getKey(); entry.getValue(); }`
  Nó nhảy xổ vào Node và tóm gọn cả 2 thuộc tính ra ngay lập tức. Tốc độ cao hơn gấp nhiều lần.

**4. [Troubleshooting] Làm sao để đếm tần suất xuất hiện của các Từ trong một Đoạn Văn bản cực dài bằng Map ngắn gọn nhất?**
- **Mục đích của câu hỏi:** Năng lực Functional JDK 8.
- **Giải thích / Trả lời:** Cắt câu thành mảng các Chữ. Sau đó dùng `Map.merge(word, 1, Integer::sum)`. Nếu chữ chưa có, nó khởi tạo bằng 1. Nếu chữ đó lặp lại, nó lấy Value cũ đem Cộng (`sum`) với Value mới (1) thành 2. Tốc độ siêu việt, bỏ qua vô số lệnh `if else` dài dòng của Java 7.

**5. [Basic] Hàm `put` trả về kiểu dữ liệu gì? Nếu tôi `put("A", 10)`, hàm trả về cái gì?**
- **Mục đích của câu hỏi:** Nắm vững API Return Type.
- **Giải thích / Trả lời:** Trả về đối tượng `Value` (Tức là `Integer`). Do "A" chưa tồn tại, nó cắm cờ thành công và ném ra kết quả là **`null`** (Vạch trần việc không có kẻ nào bị đè). Nếu sau đó nhét tiếp `put("A", 20)`, nó sẽ trả về số 10.

## 9. Exercises

- **Basic:** Tạo `Map<String, String>`. Thử 3 cách Duyệt map vòng lặp: Dùng `keySet()`, dùng `entrySet()`, và cách 3 dùng JDK 8 `map.forEach((k, v) -> in ra)`. Cảm nhận sự thanh thoát của JDK 8.
- **Implementation:** Viết hàm Lưu Cache Tính Toán Fibonacci. Map<Integer, Long> cache. Gọi hàm `computeIfAbsent(n, key -> TinhFiboN(key))`. Chạy test số 50 hai lần, lần 1 tốn thời gian, lần 2 nhả kết quả ngay chớp mắt.
- **Refactoring:** Chuyển khối code lằng nhằng sau đây thành JDK 8:
  ```java
  if (!map.containsKey("Gold")) { map.put("Gold", 50); }
  // Refactor thành:
  map.putIfAbsent("Gold", 50);
  ```

## 10. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [73-TreeMap.md](73-TreeMap.md), [75-ConcurrentHashMap.md](75-ConcurrentHashMap.md).
- **Prerequisites:** [56-Collection.md](56-Collection.md).
- **Official Documentation:** [Map Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html).
