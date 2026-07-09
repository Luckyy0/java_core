```yaml
Difficulty: Advanced
Prerequisites:
  - HashMap
  - Multithreading (CAS, volatile, synchronized)
Estimated Reading Time: 90 min
Estimated Practice Time: 2.5 hours
Interview Frequency: Extremely High (Must Know)
Production Importance: Critical
Java Version:
  - 1.5
  - 1.8 (Đại tu kiến trúc)
```

# 75 - Bảng Băm Đa Luồng (ConcurrentHashMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.concurrent.ConcurrentHashMap` là một kiệt tác kỹ thuật của hệ sinh thái Java. Nó là câu trả lời hoàn hảo cho vấn đề "Nghẽn cổ chai" (Bottleneck) tồi tệ của `Hashtable`.
Động lực thiết kế: Cung cấp một Bảng băm vừa hỗ trợ tốc độ chớp nhoáng của `HashMap`, vừa chịu tải an toàn tuyệt đối trong môi trường hàng ngàn Luồng (Threads) truy cập đồng thời.

Để làm được phép màu này, Kỹ sư Java sử dụng kỹ thuật **Chia để trị (Lock Striping)** ở JDK 7, và tiến hóa lên **Không Khóa Đọc / Khóa Cục Bộ (CAS + synchronized Node)** ở JDK 8. Nhờ vậy, ConcurrentHashMap có thể phục vụ Đọc (Read) vô hạn luồng mà không tốn 1 nano-giây nào cho khóa, và phục vụ Ghi (Write) song song hàng chục luồng cùng lúc.

## 2. Inheritance Hierarchy & Interfaces

```java
public class ConcurrentHashMap<K,V> extends AbstractMap<K,V>
    implements ConcurrentMap<K,V>, Serializable
```

## 3. Internal Data Structure & Memory Analysis

Kiến trúc JDK 8 vứt bỏ hoàn toàn `Segment[]` của JDK 7. Nó ôm y nguyên cấu trúc **Mảng + Danh sách liên kết + Cây Đỏ Đen** của HashMap, kết hợp với phép thuật Đa luồng:

```java
// Bảng băm chính - Được đánh dấu 'volatile' để RAM xả thẳng xuống mọi CPU Core
transient volatile Node<K,V>[] table;

// Biến điều khiển cực kỳ phức tạp (Quyết định việc khởi tạo, dãn nở mảng)
private transient volatile int sizeCtl;
```

**Memory Layout (Object Header & Fields):**
Mỗi phần tử (Node) được bọc thép cẩn thận:
```java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    volatile V val;       // QUAN TRỌNG: val là volatile. Ai sửa là mọi luồng thấy ngay!
    volatile Node<K,V> next; // QUAN TRỌNG: next cũng là volatile!
}
```
Việc cắm cờ `volatile` vào `val` và `next` là chìa khóa để ConcurrentHashMap có thể cho phép vô số luồng **ĐỌC DỮ LIỆU MÀ KHÔNG CẦN DÙNG KHÓA (LOCK-FREE READ)**.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo mặc định (Lazy)
- **`new ConcurrentHashMap<>()`**
  - *Java Code Example:* `Map<String, String> cache = new ConcurrentHashMap<>();`
  - *Initialization Process:* Giống HashMap, bảng băm (mảng) CHƯA được tạo ngay để tiết kiệm RAM. Biến `sizeCtl` = 0. Mảng 16 ô sẽ được cấp phát bằng kỹ thuật CAS (Compare-And-Swap) ngay lần gọi hàm `put` đầu tiên để chống tạo mảng trùng lặp.

### 4.2. Khởi tạo với Concurrency Level (Tàn dư JDK 7)
- **`new ConcurrentHashMap<>(int initialCapacity, float loadFactor, int concurrencyLevel)`**
  - Trong JDK 7, `concurrencyLevel` quyết định số lượng Ổ Khóa (Segments) (Mặc định 16 ổ khóa).
  - Sang JDK 8, `concurrencyLevel` không còn ý nghĩa tạo Ổ Khóa nữa (vì JDK 8 khóa từng Node riêng lẻ). Biến này giờ đây chỉ dùng để gợi ý nội bộ nhằm ép số lượng ô (Capacity) phải béo lên ngay từ đầu.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ khuôn mẫu Deep Dive. Sự tinh diệu nằm ở hàm `put` và `get`.

### 5.1. Nhóm Hàm Cơ Bản (Core API)

#### 🔥 Deep Dive: `put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn dữ liệu an toàn siêu tốc đa luồng.
- **Parameters:** `key` (Cấm null), `value` (Cấm null).
- **Return Value:** Value cũ nếu đè, `null` nếu mới.
- **Exceptions:** `NullPointerException` nếu key/value là null.
- **Time Complexity:** O(1) trung bình.
- **Space Complexity:** O(1).
- **Memory Impact:** Tạo Node mới. Dãn mảng nếu đầy.
- **Thread Safety:** CÓ. Hoàn toàn an toàn mà không cần khóa toàn mảng.
- **Execution Flow:** 
  1. Hashing Key để tìm Giỏ (Bucket index).
  2. Vòng lặp Vô Tận `for (;;)`.
  3. Nếu `table` rỗng ➔ Dùng `CAS` khởi tạo bảng.
  4. Lấy Node Đầu Giỏ (Head). Nếu Đầu Giỏ rỗng ➔ Dùng `CAS` bắn thẳng Node MỚI vào. (Siêu nhanh, không cần Lock).
  5. Nếu Đầu Giỏ đang có biến cờ `MOVED` ➔ Luồng này đang thấy mảng đang bị dãn nở (Resize). Luồng này nhảy vào GIÚP ĐỠ luồng khác dồn mảng (HelpTransfer).
  6. Nếu Giỏ CÓ ĐẦY ĐỦ DATA: **`synchronized (f)`** (Chỉ khóa duy nhất Node ĐẦU GIỎ đó). Cả mảng 16 ô chỉ khóa 1 ô. 15 ô kia luồng khác tha hồ vọc.
  7. Lặn xuống Danh sách / Cây để sửa hoặc thêm Node.
  8. Cập nhật `size` bằng Counter (LongAdder).
- **Source Code Analysis:** Kỹ thuật vô song của Doug Lea (Tác giả). Việc dùng `synchronized` lên phần tử Đầu mảng (Head Node) thay vì `ReentrantLock` chứng tỏ ở Java 8, từ khóa `synchronized` đã được tối ưu hiệu năng tận răng ở cấp độ lõi JVM.
- **Java Code Example:**
  ```java
  ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
  map.put("A", 1);
  ```

#### 🔥 Deep Dive: `get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Truy xuất dữ liệu (Không dùng khóa).
- **Parameters:** `key`.
- **Return Value:** Value, `null` nếu không có.
- **Exceptions:** NPE.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ. **LOCK-FREE (Tuyệt tác vô khóa)**.
- **Execution Flow:** Tính index, vọt thẳng vào Giỏ đọc dữ liệu.
- **Source Code Analysis:** Tại sao lấy dữ liệu lại an toàn không cần khóa? Vì mảng `table` là `volatile`. Biến `val` bên trong Node là `volatile`. Biến `next` cũng là `volatile`. Mọi sự thay đổi từ hàm `put` của Thread khác sẽ lập tức bơi thẳng qua RAM (Vượt mọi bộ đệm CPU Cache) đập vào mắt luồng đang `get`. Nếu tìm không ra thì báo null.
- **Java Code Example:**
  ```java
  Integer val = map.get("A");
  ```

#### 🔥 Deep Dive: `remove(Object key)`
- **Signature:** `public V remove(Object key)`
- **Purpose:** Xóa Node cục bộ an toàn.
- **Parameters:** `key`.
- **Return Value:** Value bị xóa.
- **Exceptions:** NPE.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Trả Node về tự do.
- **Thread Safety:** CÓ.
- **Execution Flow:** Hoàn toàn giống `put`. Nhảy vào Giỏ, Khóa mỏ neo `synchronized (head)`, tìm và tháo khớp nối.
- **Source Code Analysis:** 
- **Java Code Example:**
  ```java
  map.remove("A");
  ```

#### 🔥 Deep Dive: `size()`
- **Signature:** `public int size()`
- **Purpose:** Lấy tổng số lượng phần tử.
- **Parameters:** Không.
- **Return Value:** `int` (Hoặc max `Integer.MAX_VALUE`). Nên dùng `mappingCount()` nhả ra `long`.
- **Exceptions:** Không.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ. (Nhưng con số chỉ mang tính Ước lượng, vì khi vừa size() xong, luồng khác đã kịp put() thêm rồi).
- **Execution Flow:** Không đếm từng phần tử. Nó cộng dồn mảng `CounterCell[]` (Giống kiến trúc `LongAdder`). Khi luồng A put(), nó cộng biến vào Cell_A. Khi luồng B put(), nó cộng vào Cell_B. Tránh thắt cổ chai đụng độ biến Count. Size cuối = BaseCount + Tổng mảng CounterCell.
- **Source Code Analysis:** 
- **Java Code Example:**
  ```java
  long total = map.mappingCount(); // Thay vì dùng size()
  ```

---

### 5.2. Nhóm Siêu Hàm Atomic (ConcurrentMap API)

Sức mạnh thực sự của `ConcurrentHashMap` là khả năng thực thi "Gộp" nhiều lệnh mà không bị luồng khác xen ngang.

#### 🔥 Deep Dive: `putIfAbsent(K key, V value)`
- **Signature:** `public V putIfAbsent(K key, V value)`
- **Purpose:** Tương đương `if (!map.containsKey(key)) map.put(key, value);` nhưng được chạy Atomic một nhát cắt duy nhất (Không có khoảng hở cho hacker chèn vào).
- **Parameters:** `key`, `value`.
- **Return Value:** Value cũ nếu đã tồn tại. `null` nếu chèn thành công.
- **Exceptions:** NPE.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Thêm Node mới.
- **Thread Safety:** CÓ.
- **Execution Flow:** Truyền cờ `onlyIfAbsent = true` vào lõi `putVal`.
- **Java Code Example:**
  ```java
  map.putIfAbsent("Key", "Value");
  ```

#### 🔥 Deep Dive: `compute(K key, BiFunction<? super K, ? super V, ? extends V> remappingFunction)`
- **Signature:** `public V compute(...)`
- **Purpose:** Đọc ra, Tính toán, Nhét vào. TẤT CẢ LÀ ATOMIC. 1 luồng đang Tính Toán thì luồng khác đụng vào Key đó phải đứng xếp hàng ở ngoài Giỏ.
- **Parameters:** `key`, `BiFunction`.
- **Return Value:** Kết quả mới.
- **Exceptions:** Bất kỳ Lỗi gì từ bên trong Lambda.
- **Time Complexity:** Tùy hàm Lambda.
- **Space Complexity:** O(1).
- **Memory Impact:** Ghi đè hoặc Tạo mới Node.
- **Thread Safety:** CÓ. Atomic hoàn hảo.
- **Execution Flow:** Khóa cục bộ `synchronized (head)`.
- **Source Code Analysis:** Cực kỳ nguy hiểm nếu Lambda chạy Mất 5 phút. Khi đó Giỏ chứa Key này sẽ bị Khóa treo 5 phút! Luồng khác vào đó sẽ bị Block. KHÔNG được viết code nặng nề, Call API hay Query Database bên trong cụm Lambda của `compute`.
- **Java Code Example:**
  ```java
  // Tăng điểm an toàn đa luồng
  map.compute("Diem", (k, v) -> v == null ? 1 : v + 1);
  ```

---

## 6. Internal Mechanism Rules (Trận Chiến Rehashing Đa Luồng)

Ở HashMap gốc, khi dãn nở mảng (Resize), 1 Luồng phải còng lưng bưng vác dồn toàn bộ N phần tử sang nhà mới. Rất chậm.
Ở **ConcurrentHashMap (JDK 8)**, một phát minh vĩ đại ra đời: **Hỗ trợ dãn mảng Đa luồng (Multi-thread Transfer)**.
- Khi luồng A nhận ra mảng đã đầy (Size vượt Threshold). Nó tạo mảng B to gấp đôi. Bắt đầu di dời Giỏ 0 đến Giỏ 15. Luồng A đánh dấu Giỏ 15 là `MOVED` (Đã chuyển cmnr).
- Đột nhiên Luồng B chạy lệnh `put()`. Luồng B nhảy vào Giỏ 15, thấy cờ `MOVED`. Luồng B thốt lên: "Á à, thằng A đang chuyển nhà. Thay vì tao đứng chờ, tao sẽ xắn tay áo vào làm phụ nó!". 
- Luồng B lập tức chộp lấy vùng từ Giỏ 16 đến Giỏ 31 và bắt đầu Bưng Vác Cùng Luồng A. (Hàm `helpTransfer`).
👉 Kết quả: 100 luồng cùng đổ xô vào dãn mảng. Tốc độ dãn mảng lướt đi trong chớp mắt.

---

## 7. Performance Analysis Rules

| Tiêu chí | ConcurrentHashMap (JDK 8+) | Hashtable | SynchronizedMap |
|----------|---------------------------|-----------|-----------------|
| Cơ chế Khóa | **Node-Level Lock (Khóa 1 ô giỏ)**| Global Lock | Global Lock |
| Đọc (`get`) | **Không Khóa (Lock-free, volatile)**| Bị Khóa | Bị Khóa |
| Ghi (`put`) | Song song (N luồng Ghi 16 giỏ khác nhau) | Nghẽn cổ chai | Nghẽn cổ chai |
| Dãn mảng | Phân chia đa luồng vác chung | Đơn luồng | Đơn luồng |
| CPU Cache | Cache Miss cao do mảng con trỏ | Tệ | Tệ |

---

## 8. Version Evolution Rules
- **JDK 5:** Doug Lea mang `ConcurrentHashMap` ra ánh sáng, dùng kỹ thuật **Segment Lock (Lock Striping)** chia mảng làm 16 mảng con.
- **JDK 8:** Tái thiết toàn bộ. Vứt bỏ Segment. Băm thẳng mảng phẳng giống HashMap. Dùng phép thuật **CAS (Compare-And-Swap)** kết hợp `synchronized` trên đúng 1 Node đỉnh Giỏ. Thêm Cây Đỏ Đen Treeify. Trở thành tượng đài bất diệt.

---

## 9. Interview Questions

**1. [Deep] So sánh cơ chế khóa (Locking mechanism) của ConcurrentHashMap ở Java 7 và Java 8? Tại sao Java 8 lại bỏ Segment?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến thức JDK internals.
- **Giải thích / Trả lời:**
  - Java 7 dùng **Segment Lock (Lock Striping)**. Map bị chặt làm 16 khúc (16 Segments). Mỗi khúc giữ một ổ khóa `ReentrantLock`. Nếu 2 Thread cùng đập vào 1 Khúc, chúng vẫn bị Block. Max song song chỉ là 16 luồng.
  - Java 8 vứt bỏ Segment. Nó biến từng Cái Giỏ (Bucket/Node Đầu) thành 1 Ổ Khóa bằng từ khóa `synchronized`. Nếu mảng có Capacity 1000 ô, nó cho phép 1000 Luồng Ghi Cùng Lúc. Độ song song (Concurrency Level) được đẩy lên mức vô cực.
- **Điểm cộng (Bonus):** Đề cập thêm: "Việc Java 8 quay lại xài từ khóa `synchronized` nguyên thủy thay vì xài `ReentrantLock` tối tân của JUC là bằng chứng cho việc JVM đội ngũ đã tối ưu hóa `synchronized` đến mức hoàn hảo ở lớp Biased/Lightweight Locking".

**2. [Basic] Làm sao để hàm `get()` trong ConcurrentHashMap không cần dùng khóa mà vẫn an toàn, không bị đọc Data sai?**
- **Mục đích của câu hỏi:** Nền tảng JMM (Java Memory Model).
- **Giải thích / Trả lời:** Kỹ sư JDK tận dụng triệt để từ khóa **`volatile`**. Mảng `table` được đánh dấu volatile. Biến Value (`val`) và biến Con trỏ (`next`) bên trong mỗi Node cũng được đánh dấu volatile. Quy tắc Happens-Before của Java Memory Model quy định: Bất kỳ luồng Ghi nào đè lên biến volatile, lập tức RAM sẽ ép (Flush) tín hiệu này xuyên thủng các CPU Cache báo cho mọi CPU biết. Do đó luồng Đọc khi thò tay vào luôn thấy bản cập nhật mới nhất mà không cần 1 khóa bảo vệ nào.

**3. [Troubleshooting] Nếu bạn chèn `put(null, "Test")` hoặc `put("Key", null)` vào ConcurrentHashMap thì sao? Tại sao nó khác HashMap?**
- **Mục đích của câu hỏi:** Bẫy NullPointerException và Tầm nhìn xa của Doug Lea.
- **Giải thích / Trả lời:** Crash ngay `NullPointerException`. Cấm triệt để Null. Doug Lea, cha đẻ gói JUC giải thích: Chấm dứt sự Mập Mờ (Ambiguity). Nếu `map.get(Key)` về `null`. Trong HashMap (đơn luồng), bạn gõ tiếp lệnh `containsKey` là biết Key đó có hay rỗng. Nhưng trong Đa Luồng, Giữa 2 lệnh gọi `get` và `containsKey`, 1 luồng Hacker khác đã kịp chọc xóa mất Key rồi. Bạn vĩnh viễn không thể kiểm chứng sự thật một cách Atomic nếu cho phép lưu null.

**4. [System Design] Có nên truyền Lambda gọi Database tốn 2 giây vào hàm `map.computeIfAbsent(key, id -> queryDB(id))` của ConcurrentHashMap không?**
- **Mục đích của câu hỏi:** Lỗi kẹt mạng cục bộ (Deadlock/Starvation).
- **Giải thích / Trả lời:** TUYỆT ĐỐI KHÔNG. Hàm `computeIfAbsent` giữ ổ khóa `synchronized` trên cái Node đỉnh Giỏ để đảm bảo tính Atomic. Suốt 2 giây bạn gọi Database, Mọi luồng khác muốn Truy cập, Thêm, Sửa bất cứ Key nào KHÁC nằm rớt chung vào cái Giỏ bị xui xẻo đó đều bị đóng băng đứng chờ (Starvation). Map siêu tốc bỗng hóa Rùa Bò. Chỉ viết code tính toán siêu nhẹ trên RAM vào trong Lambda.

**5. [Functional] Hai Thread chạy song song lệnh `map.put("Count", map.get("Count") + 1);`. Biến Count có được đếm đúng không? Cách sửa?**
- **Mục đích của câu hỏi:** Nguyên lý Race Condition ngoại vi.
- **Giải thích / Trả lời:** LỆCH CHẮC CHẮN. Vì dù hàm `get` an toàn, `put` an toàn. Nhưng khoảng trống Giữa 2 hàm đó là tử huyệt. Hai luồng cùng get ra số 1, cùng cộng thành 2, cùng put số 2. Bị mất 1 đếm.
- **Cách sửa:** Sử dụng hàm ATOMIC: `map.merge("Count", 1, Integer::sum);` hoặc `map.compute(...)`.

## 10. Exercises

- **Basic:** Tạo `ConcurrentHashMap`. Code 2 Thread. Thread 1 `put` liên tục. Thread 2 `get` liên tục. Không có lỗi nào xảy ra. Đổi sang `HashMap`, quan sát chương trình thi thoảng nôn ra `ConcurrentModificationException`.
- **Implementation:** Viết một bộ đệm Word Count đa luồng. Cắt 1 file Text 1 triệu dòng ra làm 10 mảnh. Giao 10 Thread cùng chọc vào ConcurrentHashMap đếm từ bằng lệnh `map.merge()`. In ra tổng.
- **Design:** Viết một thuật toán giả lập Caching. Nếu Data có trên Map, trả về. Nếu chưa có, Đừng dùng `computeIfAbsent` gọi API chậm. Hãy dùng `putIfAbsent` kết hợp với `Future<Data>` để giải phóng khóa lập tức. Khi API trả kết quả về, Future sẽ `complete` giá trị.

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [74-Hashtable.md](74-Hashtable.md).
- **Prerequisites:** [HashMap](71-HashMap.md), [Volatile](180-volatile.md).
- **Official Documentation:** [ConcurrentHashMap Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html).
