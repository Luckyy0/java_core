```yaml
Difficulty: Advanced
Prerequisites:
  - TreeMap (NavigableMap)
  - ConcurrentHashMap
  - Skip List Algorithm
Estimated Reading Time: 60 min
Estimated Practice Time: 45 min
Interview Frequency: Medium (Nhưng rất hay hỏi về thuật toán Skip List)
Production Importance: High (Hệ thống Trading, Leaderboard Đa luồng)
Java Version:
  - 1.6
```

# 76 - Bảng Băm Đa Luồng Có Thứ Tự (ConcurrentSkipListMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi JDK 5 tung ra `ConcurrentHashMap`, thế giới chấn động vì tốc độ Đa luồng khủng khiếp của nó. Nhưng nó có 1 điểm yếu chí mạng: Dữ liệu bị băm nát bét (Lộn xộn).
Hệ thống Chứng khoán (Trading Systems) lập tức vấp phải vấn đề: Họ cần một Map chạy siêu nhanh đa luồng, nhưng **BẮT BUỘC PHẢI SẮP XẾP TĂNG DẦN THEO GIÁ (Auto-Sorting)** để khớp lệnh.
Lý thuyết, Oracle chỉ cần làm một cái `ConcurrentTreeMap`. NHƯNG, Cây Đỏ Đen (Red-Black Tree) là một cấu trúc cực kỳ nhạy cảm. Mỗi lần Thêm/Xóa 1 Node, cây có thể bị Quay (Rotate) toàn cục. Thử tưởng tượng 1 luồng đang quay Cây, 100 luồng khác nhảy vào đọc... thảm họa dữ liệu xé rách (Data Corruption) lập tức xảy ra. Đóng khóa Synchronized toàn bộ cây thì lại quá rùa bò.
**Động lực thiết kế:** Oracle quyết định vứt bỏ Cây Đỏ Đen. Thay vào đó, họ sử dụng một thuật toán mới toanh mang tên **Danh Sách Nhảy (Skip List)**. Thuật toán này cho phép thao tác chèn/xóa không cần Quay cấu trúc, hỗ trợ công nghệ Không Khóa (Lock-free / CAS) tuyệt hảo. `ConcurrentSkipListMap` ra đời.

## 2. Inheritance Hierarchy & Interfaces

```java
public class ConcurrentSkipListMap<K,V> extends AbstractMap<K,V>
    implements ConcurrentNavigableMap<K,V>, Cloneable, java.io.Serializable
```
Nó tích hợp cả 2 thế lực tối cao: `ConcurrentMap` (Sức mạnh đa luồng atomic) và `NavigableMap` (Sức mạnh tra cứu lân cận).

## 3. Internal Data Structure & Memory Analysis

Không dùng Mảng (Array), Không dùng Cây (Tree). Lõi của nó là mạng lưới **Danh sách liên kết đa tầng (Multi-level Linked List)**.

```java
// Đỉnh của mạng lưới (Head index)
private transient volatile HeadIndex<K,V> head;
```

**Memory Layout:**
Hãy tưởng tượng hệ thống Tàu Điện Ngầm (Subway):
- **Tầng Đáy (Level 0):** Là 1 Danh sách liên kết Chứa 100% dữ liệu. Sắp xếp từ Nhỏ đến Lớn (Vd: 1 ➔ 2 ➔ 3 ➔ ... 100).
- **Tầng Tốc Hành 1 (Level 1):** Rút gọn, chỉ chứa vài trạm lớn. (Vd: 1 ➔ 10 ➔ 20 ...).
- **Tầng Siêu Tốc (Level 2):** Rút gọn hơn nữa. (Vd: 1 ➔ 50 ➔ 100).

Mỗi Node cõng trên lưng RẤT NHIỀU con trỏ để phi lên tầng trên hoặc rớt xuống tầng dưới.
👉 Tiêu tốn Cực Kỳ Nhiều RAM (Hao phí bộ nhớ lớn nhất trong các Map của Java). Đổi lại, tốc độ tra cứu là **O(log N)** và hoàn toàn LOCK-FREE.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

Giống hệt `TreeMap`, nó bắt buộc Key phải so sánh được.

### 4.1. Khởi tạo Sắp xếp Tự nhiên
- **`new ConcurrentSkipListMap<>()`**
  - *Java Code Example:* `Map<Integer, String> map = new ConcurrentSkipListMap<>();`
  - Tự động dùng `Comparable` của Key (Vd: Integer tự sắp xếp 1-2-3).

### 4.2. Khởi tạo Ép luật So Sánh (Custom Comparator)
- **`new ConcurrentSkipListMap<>(Comparator<? super K> comparator)`**
  - *Java Code Example:* `Map<Integer, String> reverseMap = new ConcurrentSkipListMap<>(Collections.reverseOrder());`

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive 12-bullet. Đặc thù hàm thêm/xóa dùng CAS thay vì Khóa vật lý.

### 5.1. Nhóm Hàm Cơ Bản (CRUD Lock-Free)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn dữ liệu đa luồng an toàn, tự động xếp đúng vị trí.
- **Parameters:** `key`, `value` (CẢ 2 CẤM NULL).
- **Return Value:** Value CŨ nếu bị ghi đè, `null` nếu mới.
- **Exceptions:** `NullPointerException` (Cấm null tuyệt đối để tránh ảo giác đa luồng). `ClassCastException`.
- **Time Complexity:** **O(log N)**. (Nhảy từ Tầng Tốc Hành xuống Tầng Đáy).
- **Space Complexity:** O(1) vật lý, nhưng tốn nhiều Node chỉ mục ngẫu nhiên.
- **Memory Impact:** Sinh ra 1 Node Đáy, và Hên xui có thể sinh ra thêm N Node Chỉ Mục ở các tầng trên.
- **Thread Safety:** CÓ. Hoàn toàn Không dùng `synchronized` (Lock-Free).
- **Execution Flow:** 
  1. Kiểm tra null.
  2. Tung xúc xắc (Random) để quyết định xem Node này sẽ cao mấy Tầng. (Tỷ lệ lên tầng là 25%).
  3. Duyệt từ Đỉnh Đầu Cầu (Head của Tầng cao nhất). Tìm đường nhảy (Skip) chéo dần xuống Tầng Đáy.
  4. Chèn Node vào đúng Tọa độ bằng vòng lặp **`CAS`** (Compare-And-Swap). 
  5. Xây dựng các Trạm Tốc Hành cho nó ở các Tầng trên (Cũng bằng CAS).
- **Source Code Analysis:** Dòng code lõi luôn bị kẹp trong vòng lặp vô tận `for (;;)` để luồng tự thử lại nếu lỡ bị luồng khác nhanh tay chèn trước.
- **Java Code Example:**
  ```java
  Map<Integer, String> orders = new ConcurrentSkipListMap<>();
  orders.put(100, "Buy AAPL"); 
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Tra cứu tốc hành siêu tốc không cần khóa.
- **Parameters:** `key`.
- **Return Value:** `Value` hoặc `null`.
- **Exceptions:** NPE nếu key null.
- **Time Complexity:** **O(log N)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ. Bất chấp hàng vạn luồng đang `put` hay `remove`.
- **Execution Flow:** Nhảy từ Tầng cao nhất, duyệt vèo vèo qua các trạm lớn. Nếu thấy Trạm Lớn bị Lố giá trị ➔ Lặn xuống Tầng dưới chạy chậm lại. Cứ thế lặn về Tầng 0 tìm trúng mục tiêu.
- **Source Code Analysis:** Chạy chớp mắt nhờ từ khóa `volatile` cắm trên mọi con trỏ Node.
- **Java Code Example:**
  ```java
  String action = orders.get(100);
  ```

#### 🔥 Deep Dive: `V remove(Object key)`
- **Signature:** `public V remove(Object key)`
- **Purpose:** Hủy diệt phần tử an toàn.
- **Time Complexity:** **O(log N)**.
- **Execution Flow:** 
  1. Tìm Node. 
  2. CAS đánh dấu cờ (Marker) Value thành `null`. (Để thông báo cho các luồng khác là tao đã bị xóa).
  3. CAS tháo khớp nối `next` của thằng Đứng Trước đâm xuyên qua thằng bị xóa.
  4. Hệ thống Garbage Collector dọn dẹp các Trạm Chỉ Mục.

---

### 5.2. Nhóm Hàm Navigable (Định Vị Tọa Độ Cực Trị)

Sức mạnh thực sự làm hệ thống Trading mê mẩn.

#### 🔥 Deep Dive: `K firstKey()` và `K lastKey()`
- **Signature:** `public K firstKey()` / `public K lastKey()`
- **Purpose:** Lấy Mã Giá Nhỏ Nhất (Đầu bảng) và Lớn Nhất (Cuối bảng).
- **Exceptions:** `NoSuchElementException` nếu Map rỗng.
- **Time Complexity:** O(1) cho FirstKey. O(log N) cho LastKey.
- **Execution Flow:** `firstKey` chỉ cần thò tay xuống Tầng 0 tháo Node đầu tiên sau Head. `lastKey` phải trượt một chặng dài.

#### 🔥 Deep Dive: `Map.Entry<K,V> ceilingEntry(K key)` và `floorEntry(K key)`
- **Signature:** `public Map.Entry<K,V> ceilingEntry(K key)` / `floorEntry`
- **Purpose:** Khớp lệnh mờ. `ceiling` tìm Mức Giá >= Key (Sát vách). `floor` tìm Mức Giá <= Key.
- **Return Value:** Snapshot (Bản sao đứt đoạn) của Entry tại thời điểm đó. HOẶC `null`.
- **Exceptions:** NPE.
- **Time Complexity:** **O(log N)**.
- **Thread Safety:** Trả về một `SimpleImmutableEntry` (Bản sao Read-Only). Vì nếu nó trả về Node thật, lỡ bạn đang đọc mà luồng khác xóa mất thì hỏng logic.
- **Java Code Example:**
  ```java
  // Khách muốn mua cổ phiếu giá 100. Khớp cho khách cái Thấp Nhất nhưng lớn hơn 100.
  Map.Entry<Integer, String> match = orders.ceilingEntry(100);
  ```

---

### 5.3. Nhóm Hàm Kẹp Nguyên Tử (Atomic JDK 8)

#### 🔥 Deep Dive: `V putIfAbsent(K key, V value)`
- **Signature:** `public V putIfAbsent(K key, V value)`
- **Purpose:** Nhét lệnh Mới. Nếu lệnh Đã Tồn Tại thì từ chối.
- **Time Complexity:** O(log N).
- **Execution Flow:** Không cần Khóa. Nhờ vòng lặp CAS tự dò tìm sự tồn tại của Node trên Tầng 0.

---

## 6. Internal Mechanism Rules (Sự Thần Kỳ Của Cờ Bạc Hợp Pháp)

Bạn có tự hỏi: Làm sao thuật toán quyết định Node nào được làm "Trạm Tốc Hành" (Level 1, Level 2)?
Đáp án: **Tung Xúc Xắc (Randomization).**
Bên trong mã nguồn, có một máy sinh số ảo (PRNG). Mỗi khi bạn `put` một Node:
- Mặc định nó nằm ở Level 0.
- Tung xúc xắc: Nếu ra Mặt Ngửa (50% hoặc 25% tùy JDK) ➔ Nó được xây 1 Trạm Tốc Hành Level 1.
- Tung tiếp: Nếu lại Ngửa ➔ Lên Level 2. Cứ thế cho tới tầng 31.
Nghe có vẻ lố bịch và hên xui. Nhưng theo Định lý Xác suất Số Lớn, khi hệ thống có hàng vạn Node, cấu trúc Tầng Cao thấp tự động tạo thành Bậc Thang hoàn hảo, phân phối tuyệt đẹp chia cắt Tầng Đáy làm nhiều đoạn ngắn bằng nhau. Đảm bảo tốc độ O(log N) luôn luôn hội tụ.

---

## 7. Performance Analysis Rules

| Tiêu chí | ConcurrentSkipListMap | ConcurrentHashMap | TreeMap (Chặn Lock) |
|----------|-----------------------|-------------------|---------------------|
| Môi trường lý tưởng | **Cần Sort & Đa luồng** | Cần Đa luồng băm | Đơn luồng |
| Tốc độ Truy xuất | **O(log N) Khá Nhanh**| O(1) Cực bốc | O(log N) |
| Chặn Luồng (Lock) | **KHÔNG CÓ KHÓA** | Khóa Cục Bộ 1 Giỏ | Khóa Toàn Cục |
| Hao phí RAM | **Tốn Siêu Khủng Khiếp** | Bình thường | Tốn Khá Nhiều |
| API Tra cứu (Min/Max)| **Hỗ trợ Tận Răng** | Không Hỗ Trợ | Hỗ trợ Tận Răng |

---

## 8. Version Evolution Rules
- **JDK 1.6:** Doug Lea mang thuật toán Skip List lừng danh của William Pugh (1990) vào Java. Chấm dứt kỷ nguyên phải xài `Collections.synchronizedSortedMap(new TreeMap())` rùa bò.
- **JDK 8:** Kế thừa bộ áo giáp Lambda (compute, merge).

---

## 9. Interview Questions

**1. [Deep] Tại sao Oracle lại dùng thuật toán Skip List cho `ConcurrentSkipListMap` thay vì dùng Cây Đỏ Đen (Red-Black Tree) đa luồng?**
- **Mục đích của câu hỏi:** Hiểu rào cản của Lock-Free Algorithm.
- **Giải thích / Trả lời:** Cây Đỏ Đen cực kỳ khó (Gần như bất khả thi) để viết mã Lock-Free. Mỗi lần Xóa/Thêm 1 Node làm mất cân bằng Cây, thuật toán đòi hỏi phải Quay Cây (Rotate). Việc quay cây thay đổi con trỏ của Cha, Ông Nội, Chú Bác cùng 1 lúc. Để 1 Luồng làm được việc đó an toàn, nó phải khóa toàn bộ nhánh Cây lại. Trong khi đó, Skip List chỉ là tập hợp của nhiều lớp Danh Sách Liên Kết. Việc chèn 1 Node chỉ thay đổi con trỏ `next` của thằng Đứng Trước nó. Rất dễ sử dụng lệnh CAS (Compare-And-Swap) ở cấp độ Vi xử lý mà không cần Khóa ai cả.

**2. [System Design] Bạn thiết kế hệ thống Leaderboard Game (Bảng xếp hạng Đa luồng). Hàng ngàn người chơi bắn điểm lên liên tục. Có nên dùng PriorityQueue bọc Synchronized không?**
- **Mục đích của câu hỏi:** Chọn vũ khí Concurrency.
- **Giải thích / Trả lời:** Tuyệt đối Không. Global Lock của Synchronized sẽ bóp nghẹt Server. Lựa chọn vô đối cho Leaderboard Đa luồng là `ConcurrentSkipListMap`. Cấu hình Constructor là Đảo Ngược `reverseOrder()` để Điểm Cao Nhất (VIP) nổi lên đầu. Hàng ngàn người chơi gọi lệnh `put` cùng lúc không bị nghẽn vì cơ chế CAS. Người chơi dễ dàng gọi lệnh `subMap` để xem xếp hạng của Top 10.

**3. [Troubleshooting] `ConcurrentSkipListMap` có ném ra `ConcurrentModificationException` khi lặp (Iterator) không?**
- **Mục đích của câu hỏi:** Iterator Contract của gói JUC.
- **Giải thích / Trả lời:** KHÔNG. Mọi Collection thuộc gói `java.util.concurrent` đều cung cấp Iterator dạng "Weakly Consistent" (Nhất quán yếu). Nó không bao giờ văng lỗi CME nếu có thằng khác phá mảng. Nó sẽ lầm lũi in ra những gì nó Tóm được ở trạng thái gần nhất. 

**4. [Basic] Hàm `size()` của `ConcurrentSkipListMap` tốn bao nhiêu thời gian?**
- **Mục đích của câu hỏi:** Bẫy API đa luồng.
- **Giải thích / Trả lời:** Tốn **O(N)**. Khác với HashMap lưu sẵn biến size. Cấu trúc Lock-Free vô cùng trơn trượt, nó không thể dùng 1 biến Global đếm size vì dễ nghẽn cổ chai. Lệnh `size()` bắt buộc phải đi bộ qua toàn bộ List Tầng 0 để đếm từng cái một. Tuyệt đối Hạn Chế gọi `size()` trong vòng lặp hệ thống.

**5. [Basic] Cấu trúc Skip List quyết định Phân Tầng Node bằng cách nào?**
- **Mục đích của câu hỏi:** Cơ chế Random.
- **Giải thích / Trả lời:** Bằng Thuật Toán Xúc Xắc Ngẫu Nhiên (Randomization PRNG). Luồng nào Insert Node sẽ tự lắc xúc xắc để quyết định Node của mình được mọc lên Cao mấy Tầng.

## 10. Exercises

- **Basic:** Tạo `ConcurrentSkipListMap`. Tạo 10 Thread cùng chèn các Key ngẫu nhiên từ 1 đến 1000. Đợi các Thread chạy xong. In ra map. Thấy toàn bộ Map tự động Sắp Xếp tăng dần tuyệt đẹp bất chấp Đa Luồng hỗn loạn.
- **Implementation:** Xây dựng Hệ thống Sổ Khớp Lệnh Chứng Khoán (Order Book). Tạo Map. Key là Giá Cổ Phiếu. Value là Chuỗi Tên Khách Mua. Dùng hàm `pollLastEntry()` để bốc Mức Giá Cao Nhất ra bán trước.
- **Refactoring:** Chuyển đổi mã `Map map = Collections.synchronizedSortedMap(new TreeMap());` của dự án cũ sang `ConcurrentSkipListMap`. Đo thời gian chạy Jmeter 100 luồng để thấy sự tăng tốc hàng trăm lần.

## 11. References & Cross References
- **See Also:** [75-ConcurrentHashMap.md](75-ConcurrentHashMap.md), [73-TreeMap.md](73-TreeMap.md).
- **Prerequisites:** [87-NavigableMap.md](87-NavigableMap.md), [180-volatile.md](180-volatile.md).
- **Official Documentation:** [ConcurrentSkipListMap Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListMap.html).
