```yaml
Difficulty: Basic
Prerequisites:
  - HashMap
  - Thread Safety (Basic)
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium (Thường dùng để so sánh với ConcurrentHashMap)
Production Importance: Low (Đã lỗi thời, không khuyến khích dùng)
Java Version:
  - 1.0 (Legacy)
```

# 74 - Bảng Băm Cổ Đại (Hashtable) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.Hashtable` là một trong những cấu trúc dữ liệu lâu đời nhất của Java (có từ thời JDK 1.0).
Động lực thiết kế ban đầu: Cung cấp một Bảng băm Key-Value **An toàn tuyệt đối trong môi trường Đa luồng (Thread-Safe)**. Mọi luồng khi muốn thao tác với bảng băm này đều phải xếp hàng chờ đợi nhau.
Tuy nhiên, do thiết kế khóa (Lock) quá thô sơ và nặng nề, Hashtable ngày nay bị coi là **Legacy (Di sản lỗi thời)**. Việc sử dụng nó trong Code Production hiện đại bị coi là một Anti-Pattern nghiêm trọng. Nó được thay thế hoàn toàn bởi `ConcurrentHashMap`.

## 2. Inheritance Hierarchy & Interfaces

```java
public class Hashtable<K,V> extends Dictionary<K,V>
    implements Map<K,V>, Cloneable, java.io.Serializable
```
**Lưu ý lịch sử:** Nó kế thừa từ `Dictionary` (một class trừu tượng cổ đại của JDK 1.0). Đến JDK 1.2, khi Java Collection Framework ra đời, Oracle phải "chữa cháy" bằng cách bắt Hashtable implement thêm `Map` interface để nó có thể hòa nhập cộng đồng.

## 3. Internal Data Structure & Memory Analysis

```java
// Mảng băm chính chứa các Entry
private transient Entry<?,?>[] table;
// Tổng số phần tử
private transient int count;
// Ngưỡng dãn nở
private int threshold;
```

**Memory Layout:**
Giống hệt `HashMap` ở mức độ cơ bản (Dùng Mảng Array + Danh sách liên kết Linked List).
Tuy nhiên, **Hashtable KHÔNG BAO GIỜ biến thành Cây Đỏ Đen**. Dù đụng độ (Collision) có tạo ra dây xích dài 1 vạn phần tử, nó vẫn chỉ là Linked List dài ngoằng chạy chậm chạp (O(N)).

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo mặc định
- **`new Hashtable<>()`**
  - *Java Code Example:* `Map<String, Integer> map = new Hashtable<>();`
  - *Default Values:* Capacity khởi tạo là **11** (Số nguyên tố, khác với 16 của HashMap). Load Factor là **0.75**.

### 4.2. Khởi tạo định sẵn Capacity
- **`new Hashtable<>(int initialCapacity)`**
  - Khác với HashMap (tự ép Capacity lên số lũy thừa 2), Hashtable giữ nguyên con số bạn truyền vào (VD: Bạn truyền 100, mảng Array sẽ là đúng 100 ô).

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Chú ý từ khóa `synchronized` bủa vây khắp nơi.

### 5.1. Nhóm Hàm Cơ Bản (CRUD)

#### 🔥 Deep Dive: `public synchronized V put(K key, V value)`
- **Signature:** `public synchronized V put(K key, V value)`
- **Purpose:** Chèn hoặc đè phần tử vào Bảng băm an toàn đa luồng.
- **Parameters:** `key`, `value` (CẢ 2 ĐỀU CẤM NULL).
- **Return Value:** Value cũ nếu đè, `null` nếu mới.
- **Exceptions:** `NullPointerException` (Nếu Key HOẶC Value bị null).
- **Time Complexity:** O(1) trung bình. O(N) nếu đụng độ nặng. Đa luồng: Cực chậm do ngẽn cổ chai tại Monitor Lock.
- **Space Complexity:** O(1).
- **Memory Impact:** Tạo mới Object Entry.
- **Thread Safety:** CÓ. Được bảo vệ bằng khóa cục mịch (`synchronized` trên mức hàm).
- **Execution Flow:** 
  1. Nếu giá trị null ➔ Quăng lỗi NPE.
  2. Băm Key: Gọi thẳng `key.hashCode()`. KHÔNG có XOR phức tạp như HashMap.
  3. Lấy index = `(hash & 0x7FFFFFFF) % tab.length`.
  4. Quét LinkedList ở index đó. Nếu trùng ➔ Đè Value.
  5. Nếu không trùng ➔ Gắn Entry MỚI VÀO ĐẦU chuỗi (Head insertion).
- **Source Code Analysis:**
  Toàn bộ phương thức bị phong ấn bởi `synchronized`. Nghĩa là nếu Luồng 1 đang `put("A", 1)` vào Giỏ số 0, thì Luồng 2 muốn `put("B", 2)` vào Giỏ số 100 **cũng phải đứng chờ**. Khóa cấp độ Toàn cục (Global Lock) này làm chết đứng Server đa luồng.
- **Java Code Example:**
  ```java
  Hashtable<String, String> table = new Hashtable<>();
  table.put("A", "Apple");
  // table.put(null, "B"); // Sụp đổ ngay lập tức: NullPointerException
  ```

#### 🔥 Deep Dive: `public synchronized V get(Object key)`
- **Signature:** `public synchronized V get(Object key)`
- **Purpose:** Tra cứu Value theo Key một cách đồng bộ.
- **Parameters:** `key` (Cấm null).
- **Return Value:** Value, hoặc `null` nếu không có.
- **Exceptions:** `NullPointerException` nếu key null.
- **Time Complexity:** O(1) trung bình. Nhưng trong thực tế Đa luồng, tốn O(chờ đợi).
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ. Nhưng bị Overkill. Việc "Đọc" cũng bị khóa chặn. Nếu Luồng 1 đang Đọc, Luồng 2 muốn Đọc cũng phải xếp hàng.
- **Execution Flow:** Tính index, duyệt LinkedList tìm Key.
- **Source Code Analysis:** Dùng toán tử modulo `%` để tìm index (Phép chia lấy dư rất tốn chu kỳ CPU so với phép AND bitwise của HashMap).
- **Java Code Example:**
  ```java
  String val = table.get("A");
  ```

#### 🔥 Deep Dive: `public synchronized V remove(Object key)`
- **Signature:** `public synchronized V remove(Object key)`
- **Purpose:** Xóa phần tử theo Key.
- **Parameters:** `key`.
- **Return Value:** Value bị xóa, hoặc `null`.
- **Exceptions:** NPE nếu key null.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Hủy tham chiếu 1 Entry.
- **Thread Safety:** CÓ. Toàn cục.
- **Execution Flow:** Tìm đến Giỏ, duyệt chuỗi, tháo khớp nối con trỏ `prev.next = e.next`.
- **Java Code Example:**
  ```java
  table.remove("A");
  ```

#### 🔥 Deep Dive: `public synchronized boolean contains(Object value)`
- **Signature:** `public synchronized boolean contains(Object value)`
- **Purpose:** Tương đương với `containsValue()`. Rà quét tìm xem Value có tồn tại không.
- **Parameters:** `value` (Cấm null).
- **Return Value:** true/false.
- **Exceptions:** NPE.
- **Time Complexity:** **O(N)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ. Khóa toàn mảng.
- **Execution Flow:** Chạy 2 vòng lặp For lồng nhau bét nhè. Quét từ Giỏ 1 đến N, lặn xuống từng LinkedList. Cực kỳ tốn CPU.
- **Source Code Analysis:** Đây là tàn dư từ thời JDK 1.0 (Lớp Dictionary). Chữ ký hàm không đồng nhất với `Map.containsValue`.
- **Java Code Example:**
  ```java
  if (table.contains("Apple")) System.out.println("Tồn tại");
  ```

---

### 5.2. Nhóm Hàm Lặp (Enumeration vs Iterator)

Vì quá lâu đời, Hashtable sở hữu 2 hệ thống duyệt mảng song song.

#### 🔥 Deep Dive: `public synchronized Enumeration<K> keys()` và `elements()`
- **Signature:** `public synchronized Enumeration<K> keys()`
- **Purpose:** Trả về đối tượng `Enumeration` (Đồ cổ thời JDK 1.0) để duyệt mảng.
- **Return Value:** Cỗ máy lặp Cổ đại.
- **Exceptions:** Không.
- **Thread Safety:** Enumeration KHÔNG có cơ chế Fail-Fast. Nếu có luồng khác vào xóa/thêm dữ liệu lúc đang duyệt, nó không thèm quăng lỗi, mà có thể nhả ra Null hoặc bị kẹt vô tận.
- **Java Code Example:**
  ```java
  Enumeration<String> en = table.keys();
  while(en.hasMoreElements()) {
      System.out.println(en.nextElement());
  }
  ```

#### 🔥 Deep Dive: `public Set<K> keySet()` và `entrySet()`
- **Signature:** `public Set<K> keySet()`
- **Purpose:** Hệ thống lặp hiện đại của Collection Framework (JDK 1.2).
- **Return Value:** View `Set`.
- **Thread Safety:** Iterator sinh ra từ đây là **Fail-Fast**. Văng `ConcurrentModificationException` nếu bị can thiệp chéo luồng. Tuy nhiên bản thân hàm sinh ra Iterator KHÔNG ĐƯỢC SYNCHRONIZED. (Lại một thiết kế nửa vời).

---

## 6. Internal Mechanism Rules (Sự Thất Bại của Khóa Toàn Cục)

**Bệnh Cổ Chai (Bottleneck):**
Toàn bộ chữ ký hàm của Hashtable đều đi kèm từ khóa `synchronized` trên chính đối tượng `this`.
Nếu Hashtable lưu 1000 giỏ hàng của 1000 khách.
- Khách A đang thanh toán giỏ số 1 (Gọi `put`).
- Khách B đang chỉ muốn xem giỏ số 900 (Gọi `get`).
- Mặc dù giỏ số 1 và 900 chẳng liên quan gì nhau, nhưng Khách B vẫn bị Hệ điều hành Đóng băng luồng (Block), tước quyền CPU chờ đến khi Khách A xong.
- Tốc độ giảm theo đường tiệm cận 0 khi số Thread tăng lên.

## 7. Performance Analysis Rules

| Tiêu chí | Hashtable | ConcurrentHashMap (Hiện đại) | HashMap (Đơn luồng) |
|----------|-----------|-----------------------------|-------------------|
| Thread Safe | Có (Global Lock) | Có (Lock Striping / CAS) | Không |
| Tốc độ Đọc | Chậm (Bị khóa) | Chớp mắt (Không khóa Đọc) | Nhanh |
| Tốc độ Ghi | Rất Chậm (Cổ chai) | Siêu bốc (Khóa 1/16 mảng) | Siêu bốc |
| Lưu Null | Cấm Tiệt (Key/Value) | Cấm Tiệt (Key/Value) | Thoải mái |
| Thuật toán Băm| Phép chia % (Tốn CPU) | Toán tử & (Bitwise siêu mượt) | Toán tử & |
| Cây Đỏ Đen | Không (Chết đứng nếu DoS)| Có (O(log N) an toàn tuyệt đối)| Có |

**Kết luận:** Đừng bao giờ viết chữ `Hashtable` vào bất kỳ Project nào mới.

---

## 8. Version Evolution Rules
- **JDK 1.0:** Huyền thoại ra đời. `Dictionary`.
- **JDK 1.2:** Lắp thêm Interface `Map` để gượng gạo gia nhập Collections Framework.
- **JDK 5:** Java tung ra siêu vũ khí `ConcurrentHashMap`. Đóng nắp quan tài chôn vùi `Hashtable` vào lịch sử.

---

## 9. Interview Questions

**1. [Deep] Phân biệt Hashtable và ConcurrentHashMap? Tại sao Hashtable lại bị cấm sử dụng trong Production?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến thức Concurrency cơ bản.
- **Giải thích / Trả lời:** `Hashtable` sử dụng khóa mức độ Đối tượng (Object-level lock). Mọi thao tác `get/put` đều block toàn bộ cái Map, gây nghẽn cổ chai tồi tệ. `ConcurrentHashMap` (JDK 8) sử dụng thuật toán Lock-Striping (Chia nhỏ ổ khóa theo từng Node) kết hợp CAS (Compare-And-Swap). Hai luồng đánh vào 2 Node khác nhau có thể chạy song song tốc độ cao. Do đó Hashtable bị coi là đồ phế thải.
- **Sai lầm hay gặp (Điểm trừ):** Nói ConcurrentHashMap không có khóa nào cả (Sai, nó vẫn khóa nhánh nhỏ khi update đụng độ).

**2. [Basic] Hashtable có cho phép Key hoặc Value bằng `null` không? Tại sao?**
- **Mục đích của câu hỏi:** Bẫy NullPointerException.
- **Giải thích / Trả lời:** KHÔNG. Cấm cả Key null và Value null. Vì Hashtable được sinh ra từ thời hồng hoang, kỹ sư viết code gọi thẳng `key.hashCode()` mà không kiểm tra null, dẫn đến lỗi. Còn Value bị cấm null vì để tránh sự mập mờ (Ambiguity) trong môi trường đa luồng: Khi bạn gọi `get(key)` trả về `null`, bạn không biết là "Value nó là null" hay là "Không tìm thấy Key đó".
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng cho 1 Key Null như HashMap.

**3. [Troubleshooting] Mảng chứa dữ liệu của Hashtable có kích thước khởi tạo là bao nhiêu? Nó có bị ép về lũy thừa của 2 như HashMap không?**
- **Mục đích của câu hỏi:** Hiểu thuật toán Hashing Cổ điển.
- **Giải thích / Trả lời:** Khởi tạo là 11 (Một số nguyên tố). Và nó KHÔNG bị ép về lũy thừa của 2. Thuật toán lấy chỉ số (Index) của nó xài Toán tử Modulo (`hash % tab.length`). Việc dùng mảng số nguyên tố kết hợp Modulo giúp tán xạ đụng độ khá tốt, nhưng bù lại phép chia lấy dư này BÀO mòn CPU gấp hàng chục lần so với phép Bitwise AND (`&`) của HashMap hiện đại.
- **Điểm cộng (Bonus):** Đề cập được sự khác biệt giữa phép `%` và phép `&`.

**4. [System Design] Có cách nào bọc HashMap lại thành một cấu trúc y hệt như Hashtable không?**
- **Mục đích của câu hỏi:** Hiểu Utils của Collections.
- **Giải thích / Trả lời:** Có. Dùng hàm `Collections.synchronizedMap(new HashMap<>())`. Nó sẽ sinh ra một lớp vỏ bọc, chặn mọi lời gọi hàm bằng từ khóa `synchronized(mutex)`. Tốc độ rùa bò và tệ hại y hệt như Hashtable.

**5. [Basic] Iterator của Hashtable có tính chất Fail-Fast không?**
- **Mục đích của câu hỏi:** Nắm vững lịch sử API.
- **Giải thích / Trả lời:** Nếu bạn dùng `table.keySet().iterator()`, thì CÓ Fail-Fast (Văng ConcurrentModificationException). Nhưng nếu bạn dùng đồ cổ `table.keys()` (trả về Enumeration), thì KHÔNG CÓ Fail-Fast.

## 10. Exercises

- **Basic:** Tạo `Hashtable`. Cố tình chèn hàm `put(null, "Test")`. Chạy app để thấy Exception đỏ chót quăng vào mặt ngay lập tức.
- **Implementation:** Viết 1 vòng for 1 triệu lần. Đo thời gian `put` 1 triệu dòng vào `HashMap` và `Hashtable`. Bạn sẽ thấy Hashtable chậm hơn vì phép Modulo `%` và Overhead của Monitor Lock (Dù chỉ chạy 1 luồng).
- **Refactoring:** Xóa sổ toàn bộ chữ `Hashtable` trong một đoạn code Legacy được cung cấp và đổi thành `ConcurrentHashMap`. Quan sát sự tăng tốc trong môi trường đa luồng qua Jmeter (Giả lập bài test Server).

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [75-ConcurrentHashMap.md](75-ConcurrentHashMap.md).
- **Prerequisites:** [70-Map.md](70-Map.md).
- **Official Documentation:** [Hashtable Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Hashtable.html).
