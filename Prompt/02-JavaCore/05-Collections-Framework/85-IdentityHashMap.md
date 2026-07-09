```yaml
Difficulty: Advanced
Prerequisites:
  - HashMap
  - System.identityHashCode
  - Reference Equality (==) vs Object Equality (equals)
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Low
Production Importance: Medium (Chuyên trị các bộ Serialize/Deserialize, Deep Copy Graph)
Java Version:
  - 1.4
```

# 85 - Bảng Băm Bản Thể (IdentityHashMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Mọi lớp Map trong Java (`HashMap`, `TreeMap`) đều tuân theo Khế ước Bất Diệt: Hai Key được coi là Trùng Lặp nếu chúng `equals()` nhau (Giống nhau về Mặt Ngữ Nghĩa).
Ví dụ: `new String("A")` và `new String("A")` là 2 Object khác biệt trên RAM, nhưng Ngữ Nghĩa giống nhau (Bằng Chữ A). `HashMap` sẽ chộp lấy chúng và đè lên nhau (Ghi đè).
**Động lực thiết kế:** Đôi khi, hệ thống CẦN ĐẾM XÁC THỰC THỂ (Reference). Hệ thống đách cần biết 2 thằng này có cùng tên hay cùng tuổi. Nó chỉ cần biết: "Mày có phải là Đúng Cái Thằng Mà Tao Đang Cầm Tham Chiếu Vật Lý Không?". (So sánh bằng toán tử `==`).
Lịch sử JDK 1.4 sinh ra `java.util.IdentityHashMap` - Một Kẻ Lạc Loài phá vỡ Khế ước của toàn bộ Hệ Sinh Thái Map. Nó tuyên bố: **Hai Key là Trùng Lặp KHI VÀ CHỈ KHI K1 == K2 (Chỉ chung về 1 ô nhớ duy nhất trên RAM).**

## 2. Inheritance Hierarchy & Interfaces

```java
public class IdentityHashMap<K,V> extends AbstractMap<K,V>
    implements Map<K,V>, java.io.Serializable, Cloneable
```
Chú ý Cực Lớn: Tài liệu Oracle (Javadoc) Ghi Đỏ Chót: *"This class is not a general-purpose Map implementation! While this class implements the Map interface, it intentionally violates Map's general contract..."*
Dịch: Nó vi phạm khế ước của Map. Không được dùng bừa bãi!

## 3. Internal Data Structure & Memory Analysis

Kiến trúc của nó Không hề giống `HashMap`! Nó vứt bỏ Linked List (Dây xích) và Cây Đỏ Đen.
Thay vào đó, nó xài Cấu trúc **Mảng Tuyến Tính Tuyệt Đối (Linear Probing Flat Array)** cực kỳ Tối Cổ.

```java
// LÕI VẬT LÝ: MỘT MẢNG OBJECT PHẲNG DUY NHẤT
transient Object[] table; // Độ dài luôn là lũy thừa của 2
```

**Memory Layout:**
Nếu bạn nhét cặp `(Key, Value)`. `HashMap` bọc nó thành 1 cục Node Object ➔ Tốn Khá Nhiều RAM cho Object Header.
`IdentityHashMap` Vứt Luôn Object Node. Nó ném trần trụi thẳng xuống cái Mảng `table`.
- Ở vị trí Mảng chẵn `[i]`: Nó thả cái **Key**.
- Ở vị trí Mảng lẻ kề bên `[i+1]`: Nó thả cái **Value**.
👉 Nhờ thiết kế Mảng Phẳng này, Cache Hit của CPU khi duyệt mảng nhanh Đỉnh Cấp Vũ Trụ. Không bao giờ phải trỏ Con trỏ nhảy lộn xộn trên Heap.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Kích thước Mặc định
- **`new IdentityHashMap<>()`**
  - *Java Code Example:* `Map<Node, String> graph = new IdentityHashMap<>();`
  - Default expected max size là 21.

### 4.2. Khởi tạo Trù Định Size
- **`new IdentityHashMap<>(int expectedMaxSize)`**
  - Khác với HashMap (Truyền Capacity). Thằng này bạn truyền số lượng Bạn Mong Đợi. Mảng bên trong nó sẽ tự tính toán Nhân 2 số đó lên, chia cho Load Factor (Vì nó đút cả Key lẫn Value chung 1 Mảng).

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Bí quyết nằm ở Hashing và Linear Probing.

### 5.1. Nhóm Hàm Cơ Bản (Phá Vỡ Khế Ước)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn dữ liệu Bản Thể (Reference).
- **Parameters:** `key` (Cho phép null).
- **Return Value:** Value Cũ nếu đè, `null` nếu mới.
- **Exceptions:** Không.
- **Time Complexity:** **O(1)** (Tuyệt Đỉnh Nhanh).
- **Space Complexity:** O(1).
- **Memory Impact:** 0 Garbage. Hoàn toàn không đẻ Node Rác. Bơm trực tiếp vào mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  1. Không xài hàm `key.hashCode()`. Thay vào đó, gọi Lõi Phần Cứng HĐH: **`System.identityHashCode(key)`**. Thuật toán Băm này trả ra Tọa độ Dấu Vân Tay Vật Lý của Ô Nhớ đó.
  2. Map vào Tọa độ Mảng (Giả sử index = 4).
  3. Kiểm tra xem ô 4 có ai chưa? Nếu có rồi, nó KHÔNG XÀI HÀM EQUALS. Nó kiểm tra Dấu Tương Đương Phân Tử: `if (item == key)`.
  4. Nếu 2 cục Object y chang dấu `==` ➔ Trùng Lặp ➔ Đè Value vào ô 5.
  5. NẾU 2 Object Khác dấu `==` (Va chạm Băm Collision) ➔ Nhảy Cóc Sang Ô Kế Tiếp (Linear Probing). Thử check ô 6, ô 8... cho tới khi rỗng thì nhét vào.
- **Source Code Analysis:** Dùng Linear Probing nên nếu tỷ lệ lấp đầy mảng (Load Factor) cao quá 0.66, thời gian dò tìm chọc lỗ trống rất rùa bò.
- **Java Code Example:**
  ```java
  Map<String, String> map = new IdentityHashMap<>();
  map.put(new String("Lỗi"), "1");
  map.put(new String("Lỗi"), "2"); // Ép chết HashMap, nhưng Identity cho qua.
  System.out.println(map.size()); // Nhả về số 2! Vì đây là 2 chuỗi Khác Ô Nhớ.
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Lấy dữ liệu theo Dấu Vân Tay Nhớ.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** Gọi `System.identityHashCode(key)`. Trỏ xuống mảng. Dò tuyến tính bằng vòng lặp nhảy cóc đôi (`i += 2`) dùng Toán Tử `==` để so Key. Trúng thì bốc ô Kế Bên `[i+1]` nhả ra. Rất hoang dã.

---

### 5.2. Nhóm Hàm So Sánh Lạ Kỳ

#### 🔥 Deep Dive: `boolean containsValue(Object value)`
- **Signature:** `public boolean containsValue(Object value)`
- **Purpose:** Tìm Value cũng bằng Dấu `==`.
- **Execution Flow:** Ngay cả việc tra Cứu Value, nó cũng KHÔNG XÀI `EQUALS()`. Nó lướt mảng phẳng và cày bừa lệnh `value == table[i+1]`. Nhanh chớp mắt!

---

## 6. Internal Mechanism Rules (Ứng Dụng Đỉnh Cao Ở Deep Copy)

Đừng nghĩ class này Vô Dụng do Phá Khế Ước. Nó là Vị Thần Cứu Tinh của thuật toán **Copy Đồ Thị (Graph Cloning)** và **Chuyển Hóa (Serialization)**.
Giả sử bạn cần Copy một Danh sách Nhân Viên khổng lồ, trong đó có thằng NV1 trỏ đến Trưởng Phòng, thằng NV2 cũng trỏ đến Cùng 1 Thằng Trưởng Phòng đó (Trưởng Phòng = 1 object chung duy nhất).
Khi Copy Clone, Lập trình viên dễ mắc lỗi: Đẻ ra 1 NV1 Mới, đẻ thêm 1 Trưởng Phòng Mới (Bản Sao) ráp vào NV1. Tiếp tục đẻ ra NV2 Mới, và Đẻ Ngu Thêm 1 Cái Bản Sao Trưởng Phòng Nữa ráp vào NV2.
Kết quả: 2 Thằng Trưởng Phòng Mới (Tốn RAM, sai kiến trúc đồ thị - Lẽ ra NV1 và NV2 phải trỏ chung 1 cục Bản Sao Trưởng Phòng Duy nhất).
Để chống lại Bug Ngu đó, Bộ thư viện Deep Copy tạo ra 1 cuốn sổ cái `IdentityHashMap<ObjectCũ, ObjectMới>`.
Khi duyệt tới Trưởng Phòng Cũ ➔ Tra cuốn sổ `map.get(Trưởng Phòng Cũ)` bằng Dấu `==`. Nếu Sổ nhả ra null (Chưa ai Copy chả) ➔ Tiến hành Khởi Tạo Bản Sao Mới ➔ Bỏ vô sổ.
Khi thằng NV2 duyệt tới Trưởng Phòng Cũ lần nữa ➔ Sổ Nhả ra Bản Sao Hồi Nãy. NV2 lấy xài. Giải quyết Hoàn Hảo cấu trúc Mạng Lưới Đồ Thị đan chéo phức tạp (Cycles Graph).

---

## 7. Performance Analysis Rules

| Tiêu chí | IdentityHashMap | HashMap |
|----------|-----------------|---------|
| Kiểm tra Trùng lặp | **Cực Nhanh (Dùng Dấu `==`)** | Chậm (Dùng hàm `hashCode` & `equals`) |
| Cấu trúc Mảng | **Phẳng Tuyệt Đối (Flat Cache Hit Cao)**| Lộn xộn (Node, Tree giăng kín Heap) |
| Ram Sinh Rác | **ZERO. Tĩnh Không Đẻ Node**| Đẻ Rác liên tục mỗi lần Cắm Node |
| Ý Nghĩa Logic | So Sánh Vật Lý (Tọa độ) | So Sánh Ngữ Nghĩa (Value String) |

---

## 8. Version Evolution Rules
- **JDK 1.4:** Thiết kế đặc chủng ra đời. Mãi mãi là một Công cụ Đặc nhiệm Hiếm thấy.

---

## 9. Interview Questions

**1. [Deep] Tại sao `IdentityHashMap` không tạo ra Lớp Lõi Node/Entry để bọc Key/Value lại như `HashMap` mà nó vất cả Key lẫn Value phơi mình chung đụng trên 1 Mảng duy nhất?**
- **Mục đích của câu hỏi:** Trắc nghiệm Khoa Học Máy Tính (Data Locality).
- **Giải thích / Trả lời:** Tránh Cơn Ác Mộng Trượt Bộ Nhớ Đệm (CPU Cache Miss). HashMap xài Link Node ném rải rác. Còn IdentityHashMap sử dụng Linear Probing. Bằng cách Đặt Key ở ô số 0, Value ở ô số 1. Khi CPU bốc Key lên để quét, cái Value Đi Kèm Lập Tức Bị Kéo Theo Nằm Cùng Ở Khay L1 Cache. Không bao giờ tốn thời gian Lấy Con Trỏ đi Dò Địa Chỉ RAM khác để bốc Value. Điều này đẩy Tốc Độ Truy Xuất của nó lên Ngưỡng Khủng Bố, cực kỳ lý tưởng cho các thao tác Serializer duyệt hàng triệu Field.

**2. [System Design] Có công ty dính Bug: Dùng `IdentityHashMap` để chứa User. Khi gọi hàm `map.get(new User(10, "A"))` thì nó lại trả về `null` thay vì nhả data dù User 10 đang tồn tại trong mảng. Giải thích?**
- **Mục đích của câu hỏi:** Phá Khế Ước Equals.
- **Giải thích / Trả lời:** Vì đây là Mảng Bản Thể! Nó KHÔNG XÀI HÀM EQUALS! Dù bạn Override `equals()` của User hoàn hảo đến mức nào, nó cũng bỏ qua. Bạn đưa `new User(10)` vào, từ khóa `new` đẻ ra một Thực Thể hoàn toàn Xa Lạ Tọa Độ với Thằng User 10 nằm trong Mảng. Hàm tìm kiếm `get` dùng Dấu `==` so sánh 2 Tọa Độ Thấy Sai Lệch nên nhả `null`. Muốn xài thằng này, Bắt Buộc Phải Chuyền Tay Đúng Biến Con Trỏ Cũ Mèm.

**3. [Troubleshooting] Làm sao để hàm `System.identityHashCode()` hoạt động đúng nếu Class đã bị tôi Lỡ Override lại hàm `hashCode()`?**
- **Mục đích của câu hỏi:** Kẽ hở mã Hash.
- **Giải thích / Trả lời:** `System.identityHashCode(object)` sinh ra là ĐỂ VƯỢT QUYỀN (Bypass). Bất chấp việc Class `String` hay Class của bạn đã Cố Tình Override đè hỏng hàm `hashCode()`, Hàm gốc Hệ Thống này vẫn Xuyên Qua Mọi Tầng Lớp và Ép Hệ Điều Hành Cấp Trả Cái Dấu Vân Tay Nguyên Thủy (Native Address Hash) của Cục RAM chứa Object đó.

**4. [Basic] Linear Probing (Dò Tuyến Tính) của thằng này hoạt động khi bị Đụng Băm (Collision) như thế nào?**
- **Mục đích của câu hỏi:** Thuật toán giải quyết đụng độ mảng phẳng.
- **Giải thích / Trả lời:** Khi Hàm Hash băm Key 1 ra tọa độ số 4. Key 2 rủi ro xui xẻo băm ra CŨNG SỐ 4. Ở HashMap, Key 2 bị đè lên đầu Key 1 cắm xích xuống Đáy. Còn ở thằng này, Nó dò xem ô số 4 Bị Kẹt. Nó nhảy chọt sang ô số 6. Kẹt tiếp. Nhảy sang ô số 8. Kẹt tiếp. Nhảy sang số 10. THẤY RỖNG! ➔ Chốt Nhét Key 2 vào ô Số 10, Nhét Value vào Ô Số 11.

**5. [System Design] Tại sao Javadoc cảnh báo đây không phải là Map Thông Thường?**
- **Mục đích của câu hỏi:** Đọc hiểu Javadoc Contract.
- **Giải thích / Trả lời:** Interface `java.util.Map` ban bố 1 Khế Ước Bắt Buộc cho mọi thế hệ sau: "So sánh trùng lặp phải dựa trên Object.equals". Thằng này Đi Ngược 100% Khế Ước đó. Gây hiểm họa không đồng nhất nếu Coder Pass Thằng IdentityMap này vào một cái Hàm thư viện Tưởng rằng nó là Map Chẩn. 

## 10. Exercises

- **Basic:** Tạo `IdentityHashMap`. Gán `String k1 = "A"; String k2 = "A"; String k3 = new String("A");`. Nhét cả 3 vào Map. In size(). Kết quả Cực Sốc: Nó ra size = 2! Vì `k1` và `k2` chung Lò Đúc Bất Tử Pool (1 Cục Object Chung). Còn `k3` Lò Đúc Mới Cục Nhớ Khác! 
- **Implementation:** Viết một bộ Clone DeepCopy JSON. Có Đối tượng `Person` trỏ vòng qua lại với `Company`. Sử dụng `IdentityHashMap<Object, Object> visited` để Không bị vướng Infinite Loop đẻ Rác khi Clone lẫn nhau.
- **Refactoring:** Chửi bới đồng nghiệp dùng `IdentityHashMap` để thay thế `HashMap` vì hắn chê HashMap chạy Đẻ rác chậm chạp. Phạt hắn đọc lại Khế Ước Equals.

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md).
- **Prerequisites:** [48-Equals-HashCode.md](48-Equals-HashCode.md).
- **Official Documentation:** [IdentityHashMap Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/IdentityHashMap.html).
