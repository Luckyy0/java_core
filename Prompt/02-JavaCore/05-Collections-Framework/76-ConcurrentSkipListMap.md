# ConcurrentSkipListMap (`java.util.concurrent.ConcurrentSkipListMap<K, V>`)

> **Mức độ:** Nâng cao | **Phiên bản Java:** Java 6+ (tối ưu qua Java 8/11, hỗ trợ `SequencedMap` ở Java 21 LTS)

---

## 1. Tổng quan và bài toán cốt lõi

`ConcurrentHashMap` cung cấp hiệu năng truy xuất trung bình $O(1)$ rất tốt cho dữ liệu đồng thời, nhưng **không duy trì thứ tự khóa**. Nếu bài toán cần dữ liệu đồng thời luôn được sắp xếp (như bảng xếp hạng thời gian thực, hàng đợi ưu tiên theo khoảng thời gian, hay truy vấn `subMap`/`ceilingEntry`), dùng `Collections.synchronizedSortedMap(new TreeMap<>())` sẽ khiến toàn bộ ứng dụng nghẽn cổ chai vì mọi thao tác đọc/ghi đều phải xếp hàng chung trên một khóa duy nhất.

Tại sao `java.util.concurrent` không xây dựng một `ConcurrentTreeMap` dựa trên cây đỏ-đen (Red-Black Tree)?
- Trong cây đỏ-đen, một thao tác `put()` hoặc `remove()` có thể kích hoạt tái cân bằng (xoay trái/phải, đổi màu node) lan truyền từ lá lên tới gốc. Để đảm bảo an toàn trong đa luồng mà không làm hỏng cấu trúc cây, ta gần như phải khóa toàn bộ cây hoặc khóa từng vùng rất phức tạp.
- **Giải pháp trong JDK:** `ConcurrentSkipListMap` thay thế cây cân bằng bằng cấu trúc **Danh sách nhảy (Skip List)** kết hợp các thao tác **CAS (Compare-And-Swap)** không khóa (lock-free), vừa giữ dữ liệu sắp xếp với độ phức tạp trung bình $O(\log N)$, vừa cho phép nhiều luồng đọc/ghi đồng thời ở các vùng khóa khác nhau mà không cần xoay cây.

---

## 2. Kiến trúc nội tại: Danh sách nhảy (Skip List)

Skip List gồm nhiều tầng danh sách liên kết đơn được sắp xếp tăng dần. Tầng thấp nhất (Level 0) chứa toàn bộ `Node<K, V>`, còn các tầng trên đóng vai trò như "đường cao tốc" giúp nhảy cóc qua nhiều nút khi tìm kiếm.

```text
HeadIndex (Level 2) ---> [10] -----------------------------> [50] ---> null
                           |                                  |
HeadIndex (Level 1) ---> [10] ----------> [30] ------------> [50] ---> null
                           |                |                  |
Base Nodes (Level 0) --> [10] --> [20] -> [30] --> [40] ---> [50] ---> null
```

**Cấu trúc các thành phần lõi bên trong `ConcurrentSkipListMap`:**
1. **`Node<K, V>`:** Chứa `final K key`, `volatile Object value`, và `volatile Node<K, V> next`. Nhờ kết hợp `volatile` và cập nhật qua `VarHandle`/CAS (từ Java 9+, trước đó dùng `Unsafe`), việc chèn hoặc đánh dấu xóa một node ở tầng đáy diễn ra nguyên tử ở mức cục bộ hai nút lân cận.
2. **`Index<K, V>` & `HeadIndex<K, V>`:** Tạo nên khung xương phân tầng phía trên các `Node`. Các tầng chỉ mục có thể được thêm/bớt hoặc dọn dẹp dần bằng CAS mà không làm ảnh hưởng đến tính đúng đắn của tầng đáy.

---

## 3. Khởi tạo và thao tác API

`ConcurrentSkipListMap` hiện thực `ConcurrentNavigableMap<K, V>`, hỗ trợ đầy đủ các thao tác định vị theo khoảng của `NavigableMap` và `SequencedMap` (Java 21+). Lưu ý rằng **cả key lẫn value đều không được phép là `null`**.

### 3.1. Khởi tạo

```java
import java.util.Comparator;
import java.util.concurrent.ConcurrentNavigableMap;
import java.util.concurrent.ConcurrentSkipListMap;

// 1. Sắp xếp theo thứ tự tự nhiên (Key phải implements Comparable)
ConcurrentNavigableMap<Integer, String> byNaturalOrder = new ConcurrentSkipListMap<>();

// 2. Sắp xếp tùy biến bằng Comparator (ví dụ khóa giảm dần)
ConcurrentNavigableMap<Integer, String> leaderboard =
    new ConcurrentSkipListMap<>(Comparator.reverseOrder());
```

### 3.2. Các thao tác CRUD và điều hướng (`NavigableMap`)

```java
leaderboard.put(1500, "PlayerA");
leaderboard.put(2400, "PlayerB");
leaderboard.putIfAbsent(2400, "PlayerC"); // Bỏ qua vì key 2400 đã tồn tại (nguyên tử)

// Truy vấn khóa/entry biên với độ phức tạp trung bình O(log N)
var topEntry = leaderboard.firstEntry(); // 2400=PlayerB (nhờ reverseOrder)
var nearest = leaderboard.ceilingEntry(1600); // Entry đầu tiên có khóa >= (theo Comparator)

// Cắt khung nhìn phụ theo khoảng khóa (view động, không copy dữ liệu, an toàn đa luồng)
ConcurrentNavigableMap<Integer, String> topWindow = leaderboard.subMap(3000, true, 1500, true);
```

### 3.3. Cơ chế phân tầng ngẫu nhiên (Probabilistic Level Promotion)

Thay vì tái cân bằng cứng nhắc như cây đỏ-đen, khi một `Node` mới được chèn thành công vào tầng đáy, `ConcurrentSkipListMap` tung đồng xu dựa trên trình sinh số ngẫu nhiên cục bộ luồng (`ThreadLocalRandom.nextSecondarySeed()`):
- Mỗi bit tương ứng xác suất phân tầng: trung bình một nút có xác suất lên tầng trên theo chuỗi nhị phân (ví dụ $p = 1/2$ mỗi mức hoặc kiểm tra xác suất $p = 1/4$ ở bước khởi đầu trong biến thể JDK tùy phiên bản), giúp số lượng phần tử ở các tầng cao giảm theo hàm mũ và chiều cao kỳ vọng đạt $O(\log N)$ mà không cần bất kỳ thao tác khóa hay xoay nhánh nào.

---

## 4. So sánh với các cấu trúc liên quan

| Tiêu chí | `ConcurrentSkipListMap` | `TreeMap` | `ConcurrentHashMap` |
| :--- | :--- | :--- | :--- |
| **Cấu trúc dữ liệu** | Skip List phân tầng + CAS | Cây đỏ-đen (Red-Black Tree) | Mảng Bucket + List / TreeBin |
| **Thứ tự phần tử** | Luôn được sắp xếp | Luôn được sắp xếp | Không đảm bảo thứ tự |
| **Truy xuất `get`/`put`/`remove`** | $O(\log N)$ trung bình | $O(\log N)$ | $O(1)$ trung bình |
| **Chi phí `size()`** | $O(N)$ (duyệt đếm tầng đáy) | $O(1)$ | $O(1)$ ước lượng/cộng `CounterCell[]` |
| **An toàn đa luồng** | Lock-free (CAS + `volatile`) | Không an toàn đa luồng | Lock-free đọc, khóa mịn từng bin khi ghi |
| **Tính chất Iterator** | Weakly consistent | Fail-fast (`ConcurrentModificationException`) | Weakly consistent |
| **Cho phép `null`** | Cấm cả Key và Value | Cấm Key `null` (nếu dùng `Comparable`), cho phép Value `null` | Cấm cả Key và Value |

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Vì sao Java thiết kế `ConcurrentSkipListMap` thay vì `ConcurrentTreeMap`?
- **Mục đích của câu hỏi:** Đánh giá tư duy thiết kế cấu trúc dữ liệu đồng thời (concurrency vs tree rebalancing).
- **Giải thích / Trả lời:** Cây đỏ-đen đòi hỏi xoay nhánh (rotation) và đổi màu node lan truyền trên phạm vi rộng mỗi khi chèn hoặc xóa làm lệch cân bằng. Thực hiện thao tác xoay đa con trỏ bằng CAS nguyên tử là cực kỳ phức tạp và dễ xung đột, còn dùng lock rộng sẽ phá hỏng khả năng mở rộng đa luồng. Ngược lại, trong Skip List, thao tác chèn/xóa chỉ cần cập nhật con trỏ `next` cục bộ tại hai nút liền kề bằng CAS, cho phép hàng chục luồng ghi vào các khoảng khóa khác nhau song song nhau.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời "vì Skip List nhanh hơn `TreeMap`". Thực tế trong đơn luồng, `TreeMap` thường nhanh hơn và ít tốn bộ nhớ hơn `ConcurrentSkipListMap`.
- **Điểm cộng:** Chỉ rõ chi phí đánh đổi bộ nhớ của Skip List (mỗi `Node` kèm các đối tượng `Index` tạo ra nhiều object header và con trỏ hơn so với node cây đỏ-đen).

### Câu hỏi 2: Khi nào nên chọn `ConcurrentSkipListMap` thay cho `ConcurrentHashMap` hoặc `TreeMap`?
- **Mục đích của câu hỏi:** Kiểm tra khả năng lựa chọn đúng công cụ theo yêu cầu nghiệp vụ.
- **Giải thích / Trả lời:** Chọn `ConcurrentSkipListMap` khi đồng thời thỏa mãn hai điều kiện: (1) nhiều luồng đọc/ghi song song cao và (2) cần giữ dữ liệu sắp xếp hoặc truy vấn theo khoảng (`subMap`, `headMap`, `ceilingKey`, `firstEntry`), ví dụ: bảng xếp hạng (leaderboard), sổ lệnh khớp giá (order book), hoặc chỉ mục cửa sổ thời gian (time-series index). Nếu không cần thứ tự, chọn `ConcurrentHashMap` vì nhanh hơn ($O(1)$) và tốn ít RAM hơn; nếu chạy đơn luồng có thứ tự, chọn `TreeMap`.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `ConcurrentSkipListMap` cho cache thông thường kiểu `key -> session` chỉ vì nghe tên hiện đại, làm chậm hệ thống từ $O(1)$ xuống $O(\log N)$ và tăng rác cho GC.
- **Điểm cộng:** Nhắc tới bộ khung nhìn `subMap`/`tailMap` cũng an toàn đa luồng mà không cần khóa toàn cục.

### Câu hỏi 3: Iterator của `ConcurrentSkipListMap` có ném `ConcurrentModificationException` khi có luồng khác đang ghi không?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về *Fail-Fast Iterator* so với *Weakly Consistent Iterator*.
- **Giải thích / Trả lời:** Không. `ConcurrentSkipListMap` cung cấp **Weakly Consistent Iterator**. Nó bảo đảm:
  - Không bao giờ ném `ConcurrentModificationException`.
  - Phản ánh trạng thái phần tử tại hoặc sau thời điểm Iterator được tạo.
  - Có thể nhìn thấy (hoặc không nhìn thấy) các thay đổi diễn ra sau khi Iterator khởi tạo, nhưng bảo đảm không duyệt trùng phần tử đã qua và không làm hỏng bộ nhớ.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm rằng Iterator của mọi class `Concurrent*` chụp một bản snapshot cứng hoàn toàn tại thời điểm gọi `.iterator()` (đó là hành vi của `CopyOnWriteArrayList`, không phải `ConcurrentSkipListMap`).
- **Điểm cộng:** Giải thích cách đánh dấu xóa logic (`value` trỏ về marker/chính node và bỏ qua bằng CAS trước khi gỡ liên kết) giúp Iterator đi qua an toàn mà không bị lạc con trỏ.

### Câu hỏi 4: Tại sao gọi `concurrentSkipListMap.size()` lại có độ phức tạp $O(N)$ chứ không phải $O(1)$?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về bài toán đồng bộ biến đếm trên cấu trúc phân tán lock-free.
- **Giải thích / Trả lời:** Nếu duy trì một biến đếm chung `AtomicInteger size` cho toàn bộ bản đồ, mọi luồng chèn/xóa dù ở các dải khóa hoàn toàn tách biệt cũng sẽ tranh chấp (cache line contention) trên cùng một ô nhớ đếm đó, làm triệt tiêu lợi thế lock-free của Skip List. Hơn nữa, kết quả đếm tức thời trong môi trường đồng thời vốn đã lỗi thời ngay khi hàm trả về. Vì thế `size()` của `ConcurrentSkipListMap` chọn cách duyệt qua các phần tử hợp lệ ở tầng đáy với độ phức tạp $O(N)$, và với số phần tử vượt `Integer.MAX_VALUE`, kết quả bị giới hạn ở `Integer.MAX_VALUE`.
- **Sai lầm hay gặp (Điểm trừ):** Đinh ninh mọi `Collection`/`Map` đều giữ biến `size` sẵn trong $O(1)$ và gọi `map.size()` bên trong vòng lặp nóng hoặc điều kiện kiểm tra thường xuyên.
- **Điểm cộng:** So sánh với `isEmpty()`: kiểm tra xem `findFirst() == null` chỉ tốn gần như $O(1)$, nên luôn dùng `isEmpty()` thay vì `size() == 0`.

### Câu hỏi 5: Việc chọn số tầng ngẫu nhiên khi thêm phần tử mới có khiến cấu trúc bị lệch hoặc lỗi khi chạy đa luồng không?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết sâu về tính xác suất và khả năng kháng xung đột của thuật toán Skip List.
- **Giải thích / Trả lời:** Trong lý thuyết Skip List, xác suất để chiều cao phân bổ lệch nghiêm trọng trên tập dữ liệu lớn là cực nhỏ vì trình sinh số ngẫu nhiên hoạt động độc lập theo từng thao tác chèn mà không phụ thuộc thứ tự khóa đầu vào (khác với cây tìm kiếm nhị phân chưa cân bằng dễ suy biến thành danh sách liên kết khi chèn dữ liệu đã sắp sẵn). Trong đa luồng, `ConcurrentSkipListMap` dùng `ThreadLocalRandom.nextSecondarySeed()` nên không phát sinh tranh chấp khóa trên bộ sinh số ngẫu nhiên chung như `java.util.Random`.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng hai luồng có thể sinh cùng mức level dẫn đến xung đột dữ liệu; thực tế mỗi nút có số tầng độc lập chỉ phục vụ tăng tốc đường đi tìm kiếm.
- **Điểm cộng:** Nêu rõ việc xóa nhiều phần tử có thể để lại một số tầng thưa, nhưng `ConcurrentSkipListMap` tự động cắt giảm bậc đầu (reduce level) của `HeadIndex` khi các tầng cao trống dần.

---

## 6. Bài tập thực hành (Exercises)

1. **Hệ thống bảng xếp hạng thời gian thực:** Viết `LeaderboardService` sử dụng `ConcurrentSkipListMap` lưu `(score, Set/Queue các player)` hoặc dùng khóa kết hợp `(score, playerId)` với `record ScoreKey(int score, String playerId) implements Comparable<ScoreKey>` để hỗ trợ điểm trùng nhau và truy vấn Top 10 người chơi cao điểm nhất dưới tải đa luồng.
2. **Đo kiểm `size()` vs `isEmpty()`:** Tạo một `ConcurrentSkipListMap` chứa 500.000 phần tử và đo thời gian gọi `isEmpty()` so với `size() == 0` để quan sát trực tiếp chi phí $O(N)$ của `size()`.
3. **Khung nhìn khoảng thời gian (Sliding Window):** Sử dụng `ConcurrentSkipListMap<Instant, MetricEvent>` (UTC `java.time.Instant`) để lưu log sự kiện đồng thời, dùng `headMap(cutoff, false).clear()` định kỳ dọn dữ liệu cũ và `subMap(from, true, to, true)` để truy xuất chỉ số trong một khoảng thời gian bất kỳ.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class ConcurrentSkipListMap<K,V>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentSkipListMap.html)
- Xem thêm: [TreeMap](73-TreeMap.md), [ConcurrentHashMap](75-ConcurrentHashMap.md), [từ khóa volatile](../10-Concurrency-Multithreading/180-volatile.md)
