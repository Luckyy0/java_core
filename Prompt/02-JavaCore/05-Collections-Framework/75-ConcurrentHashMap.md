```yaml
Difficulty: Advanced
Prerequisites:
  - 71-HashMap
  - 180-volatile
  - 192-CAS
Estimated Reading Time: 60 min
Estimated Practice Time: 45 min
Interview Frequency: Extremely High (Câu hỏi trọng tâm về Java Concurrency & Data Structures)
Production Importance: Critical (Lớp Map đa luồng mặc định trong hầu hết hệ thống Java)
Java Version:
  - Java 1.5 (Ra mắt với Segment Lock Striping)
  - Java 8 (Đại tu kiến trúc: CAS + per-bin `synchronized` + TreeBin + `CounterCell[]`)
  - Java 9+ (Tối ưu `computeIfAbsent` không khóa khi key đã tồn tại)
  - Java 21 / 24+ (Lưu ý pinning với `synchronized` trong bucket lock trên JDK 21, giải quyết ở JEP 491)
```

# 75 - Bảng băm đa luồng (ConcurrentHashMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation

`java.util.concurrent.ConcurrentHashMap` là giải pháp chuẩn để lưu trữ cặp khóa–giá trị (`Key-Value`) trong môi trường nhiều luồng truy cập đồng thời, khắc phục điểm nghẽn cổ chai của khóa toàn cục trong `Hashtable` và `Collections.synchronizedMap()`.

Trong **Java 5–7**, `ConcurrentHashMap` dùng kỹ thuật **Lock Striping** (chia thành các `Segment` dùng `ReentrantLock`). Từ **Java 8 trở đi**, Doug Lea tái thiết kế hoàn toàn sang mảng `Node<K,V>[]` phẳng kết hợp **CAS**, **`synchronized` cục bộ trên từng bucket (per-bin locking)**, **Lock-Free Read**, và hỗ trợ **di dời bảng đa luồng (cooperative resizing)**.

---

## 2. Inheritance Hierarchy & Interfaces

```java
public class ConcurrentHashMap<K,V> extends AbstractMap<K,V>
    implements ConcurrentMap<K,V>, Serializable
```

---

## 3. Internal Data Structure & Memory Analysis

Kiến trúc JDK 8+ giữ cấu trúc **Mảng + LinkedList + Red-Black Tree (`TreeBin`)** tương tự `HashMap`, bổ sung các trường `volatile` và biến kiểm soát phân tán:

```java
// Bảng băm chính (khởi tạo lười khi put lần đầu)
transient volatile Node<K,V>[] table;

// Bảng mới dùng trong lúc resize đa luồng
private transient volatile Node<K,V>[] nextTable;

// Biến điều khiển trạng thái khởi tạo và resize:
// -1: đang khởi tạo; -(1 + số luồng resize): đang resize; > 0: ngưỡng capacity tiếp theo
private transient volatile int sizeCtl;

// Đếm kích thước theo kiểu striped counter (LongAdder pattern) để tránh tranh chấp 1 biến chung
private transient volatile long baseCount;
private transient volatile CounterCell[] counterCells;
```

**Cấu trúc mỗi `Node`:**
```java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    volatile V val;        // Đảm bảo visibility cho thao tác đọc Lock-Free
    volatile Node<K,V> next;
}
```
Việc khai báo `table`, `val`, và `next` là `volatile` thiết lập quan hệ **Happens-Before** giữa luồng ghi và luồng đọc (thông qua memory barriers của JMM và giao thức đồng bộ cache MESI/MOESI trên phần cứng), giúp thao tác đọc `get()` không cần dùng khóa mà vẫn thấy dữ liệu mới nhất.

---

## 4. Các cách khởi tạo phổ biến

### 4.1. Khởi tạo mặc định (Lazy Allocation)
```java
Map<String, String> cache = new ConcurrentHashMap<>();
```
Tương tự `HashMap`, mảng `table` chưa được cấp phát ngay trong constructor (`sizeCtl = 0`). Mảng mặc định 16 buckets sẽ được cấp phát an toàn bằng CAS trong `initTable()` ở lần `put()` đầu tiên.

### 4.2. Khởi tạo dự trù kích thước
```java
// Dự trù chứa khoảng 10.000 phần tử mà không bị resize giữa chừng:
Map<String, Long> counters = new ConcurrentHashMap<>(16_384);
```
*(Lưu ý về constructor 3 tham số `ConcurrentHashMap(initialCapacity, loadFactor, concurrencyLevel)`: từ JDK 8+, tham số `concurrencyLevel` không còn tạo số `Segment` lock như JDK 7 nữa, mà chỉ dùng như gợi ý điều chỉnh `initialCapacity` tối thiểu).*

---

## 5. Phân tích chuyên sâu các phương thức cốt lõi

### 5.1. Nhóm CRUD cơ bản

#### `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Thêm hoặc ghi đè giá trị theo khóa một cách thread-safe.
- **Parameters:** `key`, `value` (**cấm `null`** cả hai).
- **Return Value:** Giá trị cũ nếu khóa đã tồn tại, hoặc `null` nếu là khóa mới.
- **Exceptions:** `NullPointerException` nếu `key == null` hoặc `value == null`.
- **Time Complexity:** `O(1)` trung bình (`O(log K)` trên bin dạng cây).
- **Space Complexity:** `O(1)` (hoặc `O(N)` khi resize).
- **Memory Impact:** Cấp phát `Node` mới; cập nhật `addCount()` vào `baseCount` hoặc `CounterCell`.
- **Thread Safety:** Có — dùng CAS khi bin trống và `synchronized(f)` trên head node của bin khi xảy ra va chạm.
- **Execution Flow:**
  1. Tính `spread(key.hashCode())`.
  2. Vòng lặp `for (;;)`: nếu `table == null` -> gọi `initTable()`.
  3. Nếu `tabAt(tab, i) == null` (bucket trống) -> dùng **`casTabAt`** chèn trực tiếp Node mới mà không cần lock.
  4. Nếu node đầu mang hash `MOVED` (`-1`, tức `ForwardingNode`) -> gọi **`helpTransfer()`** tham gia hỗ trợ resize cùng luồng khác.
  5. Nếu bucket đã có node `f`: chiếm khóa **`synchronized (f)`**, duyệt linked list hoặc `TreeBin` để cập nhật/thêm mới. Nếu độ dài list `>= 8`, kích hoạt `treeifyBin()`.
  6. Cuối cùng gọi `addCount(1L, binCount)` để cập nhật kích thước và kiểm tra điều kiện resize.
- **Source Code Analysis:** Kết hợp `Unsafe`/`VarHandle` (`casTabAt`, `tabAt`) cho đường nhanh không tranh chấp (uncontended bin) với `synchronized(f)` cho đường có collision giúp không phải cấp phát thêm đối tượng `ReentrantLock` cho mỗi bucket (tiết kiệm đáng kể bộ nhớ so với JDK 7 `Segment`).
- **Java Code Example:**
  ```java
  ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
  map.put("A", 1);
  ```

#### `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Truy xuất giá trị không khóa (Lock-Free Read).
- **Parameters:** `key` (cấm `null`).
- **Return Value:** Giá trị tương ứng, hoặc `null` nếu không tồn tại.
- **Exceptions:** `NullPointerException` nếu `key == null`.
- **Time Complexity:** `O(1)` trung bình.
- **Space Complexity:** `O(1)`.
- **Memory Impact:** Không cấp phát bộ nhớ.
- **Thread Safety:** Có — hoàn toàn **Lock-Free**.
- **Execution Flow:** Tính `h = spread(key.hashCode())`, đọc `tabAt(tab, (n - 1) & h)` (acquire read), kiểm tra phần tử đầu, nếu `eh < 0` (như `ForwardingNode` khi đang resize hoặc `TreeBin`) thì gọi `e.find(h, key)` để tìm tiếp trên `nextTable` hoặc trên cây, ngược lại duyệt danh sách qua trường `volatile next`.
- **Source Code Analysis:** Nhờ trường `table`, `val`, `next` đều có ngữ nghĩa `volatile` / acquire-release (JMM Happens-Before), mọi thay đổi Node hoặc ghi đè `val` đã hoàn tất của luồng `put()` đều khả kiến đối với luồng `get()` thông qua cơ chế đồng bộ cache của phần cứng và memory barriers, không cần acquire lock.
- **Java Code Example:**
  ```java
  Integer val = map.get("A");
  ```

#### `V remove(Object key)`
- **Signature:** `public V remove(Object key)`
- **Purpose:** Xóa entry theo khóa an toàn đa luồng.
- **Parameters:** `key` (cấm `null`).
- **Return Value:** Giá trị cũ trước khi xóa, hoặc `null` nếu không tìm thấy.
- **Exceptions:** `NullPointerException` nếu `key == null`.
- **Time Complexity:** `O(1)` trung bình.
- **Space Complexity:** `O(1)`.
- **Memory Impact:** Giải phóng Node cho GC; giảm bộ đếm qua `addCount(-1L, -1)`.
- **Thread Safety:** Có — khóa cục bộ theo từng bucket (`synchronized (f)`).
- **Execution Flow:** Tương tự `put`, gọi nội bộ `replaceNode(key, null, null)`: kiểm tra bin đang `MOVED` để phụ transfer nếu đang resize, chiếm `synchronized (f)` trên node đầu bin, tìm node khớp khóa trong linked list hoặc `TreeBin` rồi tháo liên kết, sau đó cập nhật `addCount(-1L, -1)` nếu xóa thành công.
- **Source Code Analysis:** Hàm `remove(key)` cùng `replace(key, oldVal, newVal)` và `remove(key, value)` dùng chung lõi `replaceNode(...)` để tránh trùng lặp logic khóa bin, xử lý `ForwardingNode` và giữ nhất quán cấu trúc cây `TreeBin` (khi kích thước `TreeBin` giảm nhỏ có thể untreeify).
- **Java Code Example:**
  ```java
  Integer removed = map.remove("A");
  ```

#### `int size()` và `long mappingCount()`
- **Signature:** `public int size()` / `public long mappingCount()`
- **Purpose:** Trả về số lượng phần tử ước lượng hiện có trong Map.
- **Parameters:** Không.
- **Return Value:** `size()` trả về `int` (bão hòa tại `Integer.MAX_VALUE`); `mappingCount()` trả về `long` (khuyên dùng cho map rất lớn).
- **Exceptions:** Không.
- **Time Complexity:** `O(1)` (cộng tối đa vài chục `CounterCell` chứ không duyệt bảng băm).
- **Space Complexity:** `O(1)`.
- **Memory Impact:** Không cấp phát bộ nhớ khi đọc.
- **Thread Safety:** Có (kết quả mang tính ước lượng tại thời điểm đọc vì các luồng khác có thể đồng thời thêm/xóa).
- **Execution Flow:** Gọi `sumCount()` cộng `baseCount` với giá trị của toàn bộ phần tử khác `null` trong mảng `counterCells[]`.
- **Source Code Analysis:** `ConcurrentHashMap` sử dụng thuật toán đếm phân tán lấy cảm hứng từ `LongAdder` (`CounterCell` đánh dấu `@Contended` để chống False Sharing giữa các CPU cache line). Khi ít tranh chấp, bộ đếm cộng thẳng vào `baseCount` bằng CAS; khi nhiều luồng ghi đồng thời, mỗi luồng cập nhật vào ô `CounterCell` riêng giúp loại bỏ cổ chai tại một biến đếm duy nhất.
- **Java Code Example:**
  ```java
  long totalEntries = map.mappingCount();
  ```

---

### 5.2. Nhóm phương thức nguyên tử & Bulk Operations (Java 8–9+)

#### `V putIfAbsent(K key, V value)`
- **Signature:** `public V putIfAbsent(K key, V value)`
- **Purpose:** Chèn khóa–giá trị chỉ khi khóa chưa tồn tại, thực thi nguyên tử (không có khoảng hở TOCTOU như `if (!containsKey) put`).
- **Parameters:** `key`, `value` (cấm `null`).
- **Return Value:** Giá trị cũ nếu khóa đã có; `null` nếu vừa chèn thành công.
- **Exceptions:** `NullPointerException`.
- **Time Complexity:** `O(1)` trung bình.
- **Space Complexity:** `O(1)`.
- **Memory Impact:** Tạo Node mới nếu chưa tồn tại khóa.
- **Thread Safety:** Có.
- **Execution Flow:** Gọi trực tiếp `putVal(key, value, true)` với cờ `onlyIfAbsent = true` (dùng CAS nếu bucket trống, hoặc `synchronized(f)` nếu đã có node).
- **Source Code Analysis:** Nếu khóa chưa có trong bucket trống, chỉ tốn duy nhất 1 lệnh CAS mà không cần lock, nhanh hơn đáng kể so với `computeIfAbsent` khi giá trị đã có sẵn.
- **Java Code Example:**
  ```java
  String prev = cache.putIfAbsent("config.timeout", "3000");
  ```

#### `V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction)`
- **Signature:** `public V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction)`
- **Purpose:** Tìm giá trị theo khóa; nếu chưa tồn tại thì tính toán giá trị mới (nếu khác `null`), lưu vào map và trả về trong một giao dịch nguyên tử.
- **Parameters:** `key`, hàm tạo giá trị `mappingFunction`.
- **Return Value:** Giá trị hiện có hoặc giá trị vừa tính toán (hoặc `null` nếu `mappingFunction` trả về `null`).
- **Exceptions:** `NullPointerException`, `IllegalStateException` (nếu cập nhật đệ quy), hoặc ngoại lệ từ lambda.
- **Time Complexity:** Phụ thuộc `mappingFunction` + `O(1)` truy cập bucket.
- **Space Complexity:** `O(1)`.
- **Memory Impact:** Tạo Node mới nếu chèn giá trị mới.
- **Thread Safety:** Có — đảm bảo `mappingFunction` chỉ chạy tối đa 1 lần cho key chưa có.
- **Execution Flow:** Kiểm tra khóa; nếu chưa có thì khóa bucket `synchronized(f)` để thực thi `mappingFunction` và chèn node mới.
- **Source Code Analysis (Lưu ý JDK 8 vs JDK 9+ & Bẫy phổ biến):**
  - *Cải tiến JDK 9+:* Trên JDK 8, `computeIfAbsent` từng có nhược điểm là vẫn lấy khóa bin (hoặc chậm) trong một số nhánh khi key đã tồn tại; từ JDK 9+, `computeIfAbsent` thực hiện **fast-path check không khóa** ở đầu hàm để trả về ngay nếu key đã có, cải thiện mạnh hiệu năng read-heavy cache.
  - *Bẫy 1 (Recursive Update Deadlock):* Tuyệt đối **không** gọi `map.put(...)` hay `map.computeIfAbsent(...)` trên chính map đó bên trong lambda — dễ gây `IllegalStateException: Recursive update` hoặc tự deadlock nếu rơi cùng bucket / kích hoạt resize!
  - *Bẫy 2 (Blocking I/O):* Không gọi API/DB chậm bên trong lambda vì sẽ khóa cứng toàn bộ bucket cho mọi key cùng hash index (và gây pinning Carrier Thread ở Java 21 LTS do dùng `synchronized`, dù JEP 491 ở Java 24/25 đã bỏ pinning nhưng vẫn nghẽn ở mức bucket lock!).
- **Java Code Example:**
  ```java
  // An toàn: chỉ tính toán thuần trong RAM, không gọi DB/HTTP bên trong lambda
  List<String> bucket = grouped.computeIfAbsent(dept, k -> new CopyOnWriteArrayList<>());
  ```

#### `V compute(...)` và `V merge(K key, V value, BiFunction<...>)`
- **`compute(key, remappingFn)`:** Cập nhật hoặc xóa (nếu lambda trả về `null`) nguyên tử dưới khóa bucket.
- **`merge(key, value, remappingFn)`:** Rất hữu ích cho cộng dồn bộ đếm đa luồng (`map.merge(word, 1L, Long::sum)`).

#### Nhóm xử lý song song theo ngưỡng (`forEach`, `search`, `reduce`)
`ConcurrentHashMap` cung cấp các phương thức bulk song song sử dụng `ForkJoinPool.commonPool()` khi kích thước map đạt/vượt `parallelismThreshold`:
```java
// Dùng 1 luồng nếu ít phần tử; tự chia song song trên commonPool khi size >= 10_000
long total = map.reduceValuesToLong(10_000L, Long::longValue, 0L, Long::sum);
```
*(Truyền `Long.MAX_VALUE` để ép chạy tuần tự trên luồng hiện tại, truyền `1L` để tối đa hóa mức độ song song).*

---

## 6. Cơ chế dãn mảng đa luồng (Cooperative Resizing / `helpTransfer`)

Khác với `HashMap` đơn luồng, khi `ConcurrentHashMap` vượt ngưỡng `threshold`, quá trình chuyển dữ liệu từ bảng cũ sang bảng mới kích thước gấp đôi diễn ra **hợp tác song song**:
1. Luồng đầu tiên khởi tạo `nextTable` kích thước $2N$ và chia bảng cũ thành các dải (strides, tối thiểu 16 buckets/dải).
2. Khi hoàn tất di dời một bucket ở bảng cũ, luồng đặt một **`ForwardingNode`** (mang hash `MOVED`) vào bucket đó để điều hướng mọi truy vấn sang `nextTable`.
3. Nếu bất kỳ luồng nào khác gọi `put()`/`remove()`/`compute()` và gặp `ForwardingNode`, thay vì đứng chờ thụ động, luồng đó tự nhận một dải bucket chưa xử lý thông qua `helpTransfer()` để di dời phụ giúp luồng đầu tiên!

---

## 7. Performance Analysis & Tiến hóa phiên bản

| Tiêu chí | `ConcurrentHashMap` (JDK 8+) | `ConcurrentHashMap` (JDK 7) | `Hashtable` / `SynchronizedMap` |
| :--- | :--- | :--- | :--- |
| **Cơ chế khóa ghi** | CAS + `synchronized(head)` từng bucket | `Segment[]` (16 `ReentrantLock` cố định) | Global Lock toàn bộ map |
| **Đọc (`get`)** | **Lock-Free** (`volatile` / acquire) | Lock-Free | Khóa toàn bộ map |
| **Độ song song ghi** | Tỉ lệ thuận với số buckets ($N$) | Giới hạn theo `concurrencyLevel` | Tối đa 1 luồng tại một thời điểm |
| **Resize** | Hợp tác đa luồng (`helpTransfer`) | Từng `Segment` tự resize riêng | 1 luồng resize dưới Global Lock |
| **Bộ đếm `size()`** | `CounterCell[]` (`LongAdder` pattern) | Cộng lặp mảng `Segment` (có retry) | Biến `int count` dưới Global Lock |

---

## 8. Interview Questions

**1. [Deep] So sánh cơ chế khóa của `ConcurrentHashMap` ở Java 7 và Java 8+. Tại sao Java 8 chuyển từ `ReentrantLock` (`Segment`) sang `synchronized` trên từng bucket?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết chuyên sâu về tiến hóa J.U.C và chi phí bộ nhớ JVM.
- **Giải thích / Trả lời:** JDK 7 dùng mảng `Segment[]` (mỗi Segment giữ 1 `ReentrantLock`), giới hạn mức song song ghi cố định ở 16 (hoặc `concurrencyLevel`) và đòi hỏi thêm lớp indirection. JDK 8+ bỏ `Segment[]`, dùng mảng `Node[]` phẳng với **CAS** cho bucket trống và **`synchronized(headNode)`** khi có collision, giúp mức độ song song mở rộng theo số bucket thực tế. Lý do chọn `synchronized` thay vì gắn mỗi bucket 1 `ReentrantLock`: (1) giảm đáng kể bộ nhớ (không cần tạo object `ReentrantLock` phụ cho hàng triệu bucket vì mọi `Node` đều sẵn có Object Header); (2) từ JDK 6+ khóa nhẹ của `synchronized` tối ưu rất tốt (và đến JDK 24/25 JEP 491 còn loại bỏ hoàn toàn pinning với Virtual Threads).
- **Sai lầm hay gặp (Điểm trừ):** Vẫn mô tả `ConcurrentHashMap` Java 17/21 dùng Lock Striping 16 Segments, hoặc nói lý do dùng `synchronized` là "nhờ Biased Locking" (Biased Locking đã bị deprecate/gỡ từ JDK 15–18!).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới **Cooperative Resizing (`helpTransfer` + `ForwardingNode`)** và cơ chế đếm phần tử phân tán **`CounterCell[]` (`@Contended`)**.

**2. [Internal] Tại sao thao tác `get()` trong `ConcurrentHashMap` không cần khóa mà vẫn đảm bảo thread-safe?**
- **Mục đích của câu hỏi:** Hiểu ứng dụng Java Memory Model trong cấu trúc Lock-Free.
- **Giải thích / Trả lời:** Các trường chia sẻ cốt lõi (`volatile Node<K,V>[] table`, `volatile V val`, `volatile Node<K,V> next`) đều có ngữ nghĩa `volatile` / acquire-release thông qua `VarHandle` hoặc `Unsafe`. Theo quy tắc `volatile` của JMM, việc luồng ghi cập nhật node/giá trị xong **happens-before** hành động luồng đọc nhìn thấy node/giá trị đó qua `table` hoặc `next`, kết hợp memory barriers và giao thức đồng bộ cache phần cứng (MESI/MOESI) đảm bảo `get()` luôn đọc được dữ liệu nhất quán mới nhất.
- **Sai lầm hay gặp (Điểm trừ):** Giải thích sai rằng `volatile` tắt hoàn toàn CPU L1 Cache và bắt đọc thẳng DRAM chậm chạp, hoặc tưởng `get()` dùng lock nhẹ `StampedLock`.
- **Điểm cộng (Bonus / How to impress):** Giải thích cách `get()` xử lý trường hợp bảng đang resize dở: khi đụng `ForwardingNode` (có `hash == MOVED < 0`), `ForwardingNode.find()` chuyển tiếp việc tra cứu sang `nextTable` mà không bị mất dữ liệu hay lỗi.

**3. [Gotcha] Tại sao `ConcurrentHashMap` tuyệt đối cấm khóa `null` và giá trị `null` (khác với `HashMap`)?**
- **Mục đích của câu hỏi:** Hiểu vấn đề ngữ nghĩa **Ambiguity** trong lập trình đa luồng.
- **Giải thích / Trả lời:** Trong `HashMap` đơn luồng, nếu `map.get(k)` trả về `null`, bạn có thể gọi thêm `map.containsKey(k)` để phân biệt "khóa không tồn tại" với "khóa tồn tại nhưng value là `null`". Trong môi trường đa luồng của `ConcurrentHashMap`, giữa thời điểm gọi `get(k)` và `containsKey(k)` luồng khác có thể đã chèn hoặc xóa khóa `k`, khiến kiểm tra kép trở nên vô nghĩa! Vì thế Doug Lea cấm hẳn `null` để `get(k) == null` mang nghĩa duy nhất là khóa không tồn tại tại thời điểm đọc.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời đơn giản "vì để tránh NullPointerException khi băm key" (quên mất `value == null` cũng bị cấm dù value không hề dùng để hash!).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới việc tương tự với các `ConcurrentSkipListMap`, `BlockingQueue` và các `ImmutableCollections` (`List.of`/`Map.of`) từ Java 9 trở đi.

**4. [System Design] Có nên gọi truy vấn Database hoặc HTTP API bên trong `computeIfAbsent(key, k -> callSlowApi(k))`? Điều gì xảy ra nếu 2 key khác nhau rơi vào cùng bucket?**
- **Mục đích của câu hỏi:** Phòng tránh lỗi thắt nút cổ chai và pinning trên production.
- **Giải thích / Trả lời:** **Tuyệt đối không!** `computeIfAbsent` giữ khóa `synchronized` trên node đầu của bucket chứa `key` trong suốt thời gian chạy lambda `mappingFunction`. Nếu `callSlowApi(k)` mất 2 giây, mọi luồng khác cố `put`, `remove` hoặc `compute` trên **bất kỳ key nào khác có cùng bucket index `(n - 1) & spread(hash)`** đều bị block đứng chờ 2 giây — thậm chí nếu gọi ngược lại vào cùng map còn có nguy cơ deadlock (`Recursive update`). Ngoài ra, trên Java 21 LTS, blocking I/O trong `synchronized` còn gây **pinning Carrier Thread** của Virtual Threads!
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `computeIfAbsent` chỉ khóa đúng một key `k` đang tính toán chứ không ảnh hưởng các key khác.
- **Điểm cộng (Bonus / How to impress):** Trình bày mẫu khắc phục chuẩn: dùng `ConcurrentHashMap<K, CompletableFuture<V>>` (chỉ đặt một `CompletableFuture` rỗng vào map bằng `putIfAbsent` hoặc `computeIfAbsent` siêu nhanh trong RAM, rồi gọi I/O ở ngoài vùng lock trước khi `future.complete(...)`).

**5. [Concurrency] Hai luồng cùng chạy `map.put("count", map.get("count") + 1)` trên `ConcurrentHashMap` có an toàn không? Sửa như thế nào?**
- **Mục đích của câu hỏi:** Phân biệt sự an toàn của từng lệnh đơn lẻ với tính nguyên tử của một chuỗi *Check-Then-Act* / *Read-Modify-Write*.
- **Giải thích / Trả lời:** **Không an toàn (Race Condition - Lost Update)!** Mặc dù `get()` và `put()` riêng lẻ đều thread-safe, chuỗi `get -> +1 -> put` gồm nhiều bước rời rạc không được bảo vệ chung một hành động nguyên tử: hai luồng cùng đọc `10`, cùng tính `11` và cùng ghi `11`, làm mất một lần tăng. Cách sửa chuẩn: dùng phép toán nguyên tử tích hợp như `map.merge("count", 1, Integer::sum)` hoặc `map.compute("count", (k, v) -> v == null ? 1 : v + 1)`.
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng mọi thao tác kết hợp nhiều hàm của `ConcurrentHashMap` đều tự động atomic.
- **Điểm cộng (Bonus / How to impress):** Đề xuất lựa chọn tối ưu hơn nữa cho bài toán thuần đếm tần suất cực lớn: `ConcurrentHashMap<String, LongAdder>` kết hợp `map.computeIfAbsent(k, _ -> new LongAdder()).increment()` (tránh khóa bucket hoàn toàn sau lần tạo key đầu tiên!).

---

## 9. Exercises

- **Basic:** Tạo `ConcurrentHashMap` và cho 10 luồng vừa đọc vừa ghi song song 10.000 khóa, kiểm tra `mappingCount()` chính xác. Đối chiếu với `HashMap` để quan sát mất dữ liệu hoặc `ConcurrentModificationException`.
- **Implementation (Word Count không mất dữ liệu):** Chia nhỏ dữ liệu chuỗi và dùng 8 luồng (hoặc Virtual Threads) đếm tần suất từ bằng `map.merge(word, 1L, Long::sum)` và cách thứ hai bằng `ConcurrentHashMap<String, LongAdder>`.
- **Design (`CompletableFuture` Memoization Cache):** Xây dựng lớp cache thread-safe dùng `ConcurrentHashMap<String, CompletableFuture<String>>` bảo đảm một key chỉ kích hoạt lời gọi API giả lập 1 lần duy nhất (chống Thundering Herd) mà không giữ bucket lock trong lúc chờ mạng (nhớ xóa entry nếu future thất bại để tránh cache lỗi vĩnh viễn!).

---

## 10. References & Cross References

- **See Also:** [71-HashMap.md](71-HashMap.md), [74-Hashtable.md](74-Hashtable.md), [201-Concurrent-Collections.md](../10-Concurrency-Multithreading/201-Concurrent-Collections.md).
- **Prerequisites:** [71-HashMap.md](71-HashMap.md), [180-volatile.md](../10-Concurrency-Multithreading/180-volatile.md).
- **Official Documentation:** [ConcurrentHashMap (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
