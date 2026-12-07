```yaml
Difficulty: Medium
Prerequisites:
  - Collections Framework (List, Map, Set, Queue)
  - 181-ReentrantLock
  - 192-CAS
Estimated Reading Time: 40 min
Estimated Practice Time: 25 min
Interview Frequency: Very High (Trọng tâm phỏng vấn Java Core & System Design)
Production Importance: Extreme (Xương sống của Caching, Message Passing và Shared State trong JVM)
Java Version:
  - 1.5 (Gói java.util.concurrent)
  - 1.8 (Đại tu ConcurrentHashMap: CAS + per-bin synchronized + LongAdder counters)
  - 21+ (Lưu ý pinning với synchronized bên trong ConcurrentHashMap trước JDK 24 JEP 491)
```

# 201 - Cấu trúc dữ liệu đồng thời (Concurrent Collections)

## 1. Learning Objective (Mục tiêu học tập)

Sử dụng `HashMap` hay `ArrayList` thông thường trong môi trường đa luồng sẽ dẫn đến mất dữ liệu, vòng lặp vô hạn (trên `HashMap` cũ) hoặc ngoại lệ `ConcurrentModificationException`. Trong khi đó, các cấu trúc đồng bộ cũ như `Hashtable`, `Vector` hay `Collections.synchronizedMap()` lại khóa toàn bộ cấu trúc dữ liệu bằng một monitor lock duy nhất (Coarse-Grained Lock), khiến các luồng đọc và ghi phải xếp hàng tuần tự.

Gói `java.util.concurrent` (J.U.C) giải quyết bài toán mở rộng quy mô đa luồng bằng nhiều chiến lược chuyên biệt. Kết thúc bài học này, bạn sẽ nắm vững:
- Sự tiến hóa của 3 thế hệ thread-safe collections trong Java.
- Kiến trúc nội bộ của **`ConcurrentHashMap` (Java 8+)** (CAS + per-bin `synchronized`, phân biệt rõ với Lock Striping `Segment[]` thời Java 7), cùng bẫy reentrancy của `computeIfAbsent()`.
- **`ConcurrentSkipListMap`** (Lock-free sorted map), **`CopyOnWriteArrayList`**, **`ConcurrentLinkedQueue`** và **`LinkedTransferQueue`**.

---

## 2. Phân loại 3 thế hệ Thread-Safe Collections

| Thế hệ | Đại diện tiêu biểu | Cơ chế đồng bộ | Đặc điểm & Hạn chế |
| :--- | :--- | :--- | :--- |
| **Thế hệ 1 (Legacy)** | `Vector`, `Hashtable` | `synchronized` trên mọi phương thức | Khóa toàn bộ đối tượng (coarse-grained lock); mọi thao tác đọc cũng phải tranh chấp lock. Không nên dùng trong code mới. |
| **Thế hệ 2 (Synchronized Wrappers)** | `Collections.synchronizedList()`, `Collections.synchronizedMap()` | Decorator bọc chung 1 mutex lock | Vẫn khóa thô toàn bộ collection. Duyệt qua `Iterator` vẫn phải tự bọc `synchronized(map)` thủ công nếu không sẽ lỗi fail-fast. |
| **Thế hệ 3 (J.U.C Modern)** | `ConcurrentHashMap`, `ConcurrentSkipListMap`, `CopyOnWriteArrayList`, `ConcurrentLinkedQueue`, `BlockingQueue` | CAS + khóa cục bộ từng bucket, SkipList lock-free, hoặc Copy-On-Write | Đọc hầu như không khóa (lock-free), mở rộng tốt trên nhiều core CPU, Iterator là **weakly consistent** (không ném `ConcurrentModificationException`). |

---

## 3. `ConcurrentHashMap` (Java 8+ Architecture)

`ConcurrentHashMap` là lựa chọn tiêu chuẩn thay thế cho `HashMap` và `Hashtable` trong môi trường đa luồng (như Local Cache, Registry, Metrics).

### 3.1. Kiến trúc Java 8+ (Không còn dùng Lock Striping `Segment[]` của Java 7)
- **Java 7 (lịch sử):** Chia mảng thành 16 `Segment` (mỗi `Segment` kế thừa `ReentrantLock`) gọi là **Lock Striping** — mức độ song song bị giới hạn cố định theo `concurrencyLevel`.
- **Java 8 trở đi:** Loại bỏ `Segment[]`, quay về mảng `volatile Node<K,V>[] table` kết hợp danh sách liên kết và cây Đỏ-Đen (`TreeBin` khi bucket đạt ngưỡng treeify `>= 8` và `table.length >= 64`):
  - **Đọc (`get()`):** **Hoàn toàn Lock-Free** nhờ kết hợp đọc `volatile` (`table`, `Node.val`, `Node.next`) và `Unsafe`/`VarHandle` getAcquire.
  - **Ghi (`put()`):**
    1. Nếu bucket (bin) đang trống (`null`): Dùng **CAS** chèn trực tiếp `Node` mới mà không cần khóa.
    2. Nếu bucket đang có trạng thái `MOVED` (ForwardingNode): Luồng hiện tại tham gia hỗ trợ resize song song (`helpTransfer`).
    3. Nếu bucket đã có dữ liệu: Dùng **`synchronized(f)`** chỉ khóa duy nhất **Node đầu tiên (head bin)** của bucket đó! Nếu có $N$ buckets thì tối đa hàng nghìn luồng có thể ghi song song vào các bucket khác nhau mà không chặn nhau.
  - **Đếm phần tử (`size()` / `mappingCount()`):** Không dùng 1 biến đếm tập trung mà dùng cơ chế chia ô `CounterCell[]` giống `LongAdder` để tránh contention.

### 3.2. Bẫy kinh điển với `computeIfAbsent()`
- **Không cho phép cập nhật đệ quy trên cùng map (Recursive Update Deadlock):** Nếu bên trong hàm mapping của `map.computeIfAbsent(k1, ...)` bạn lại gọi `map.put(k2, ...)` hoặc `map.computeIfAbsent(k2, ...)` có cùng bucket (hoặc kích hoạt resize), luồng có thể bị deadlock chính nó (hoặc ném `IllegalStateException: Recursive update` ở các bản Java mới hơn!).
- **Tác động tới hiệu năng JDK 8 vs JDK 9+:** Trong JDK 8, `computeIfAbsent` luôn giữ lock bin ngay cả khi khóa đã tồn tại; từ JDK 9+, `ConcurrentHashMap.computeIfAbsent` kiểm tra không-khóa trước (`table` lookup) nếu khóa đã có mặt giúp tăng mạnh thông lượng read-mostly cache.
- **Lưu ý Virtual Threads (Java 21 vs Java 24+):** Do `ConcurrentHashMap` khóa từng bin bằng `synchronized`, trên **Java 21**, nếu bạn thực hiện thao tác I/O chặn bên trong lambda của `compute()`/`computeIfAbsent()`, Virtual Thread sẽ bị pinning vào Carrier Thread! Tuy nhiên từ **Java 24/25 LTS (JEP 491)**, `synchronized` không còn gây pinning (dù về nguyên tắc thiết kế vẫn **không** nên thực hiện I/O blocking bên trong bất kỳ bucket lock nào để tránh làm nghẽn toàn bộ bucket đó).

---

## 4. `ConcurrentSkipListMap` (Sorted Map đa luồng)

Khi bạn cần một `Map` vừa **an toàn đa luồng**, vừa **tự động sắp xếp theo khóa (hoặc hỗ trợ range query như `subMap`, `headMap`, `ceilingKey`)** tương đương `TreeMap` nhưng không muốn khóa toàn bộ cây:
- `ConcurrentSkipListMap` sử dụng cấu trúc **Skip List phân tầng ngẫu nhiên** kết hợp các thao tác **CAS Lock-Free** (thuật toán của Fraser/Harris).
- Độ phức tạp `get`, `put`, `remove` là `O(log N)` trung bình; hỗ trợ duyệt tăng dần ổn định mà không cần lock toàn cây Đỏ-Đen như `Collections.synchronizedSortedMap(new TreeMap<>())`.

---

## 5. Họ Copy-On-Write (`CopyOnWriteArrayList` & `CopyOnWriteArraySet`)

Thiết kế cho kịch bản **Đọc cực nhiều (99%+), Ghi cực hiếm** (ví dụ: danh sách listener sự kiện, danh sách routing rules ít thay đổi):
- **Đọc (`get()`, `iterator()`):** Hoàn toàn lock-free. `Iterator` đọc trên một bản chụp (snapshot) mảng bất biến tại thời điểm tạo iterator nên không bao giờ ném `ConcurrentModificationException` (nhưng cũng không thấy thay đổi mới sau thời điểm tạo).
- **Ghi (`add()`, `set()`, `remove()`):** Chiếm `ReentrantLock` (hoặc `synchronized` object lock tùy bản JDK), dùng `Arrays.copyOf()` sao chép toàn bộ mảng cũ sang mảng mới, ghi thay đổi rồi gán tham chiếu `volatile` về mảng mới.
- **Cảnh báo:** Ghi tốn `O(N)` thời gian và `O(N)` bộ nhớ rác; tuyệt đối không dùng cho danh sách lớn cập nhật thường xuyên.

---

## 6. Hàng đợi Non-Blocking (`ConcurrentLinkedQueue` & `LinkedTransferQueue`)

- **`ConcurrentLinkedQueue`:** Hàng đợi FIFO không giới hạn (unbounded), non-blocking dựa trên thuật toán **Michael-Scott Lock-Free Queue** (con trỏ `head` và `tail` cập nhật bằng CAS/VarHandle). Lưu ý hàm `size()` không phải `O(1)` mà phải duyệt toàn bộ liên kết `O(N)` — hãy dùng `isEmpty()` thay vì `size() == 0`.
- **`LinkedTransferQueue`:** Mở rộng nâng cao của J.U.C kết hợp ưu điểm của `ConcurrentLinkedQueue`, `SynchronousQueue` (có thể `transfer(e)` để chờ consumer nhận trực tiếp hoặc `tryTransfer(e)` nếu có consumer đang đợi) và `LinkedBlockingQueue` trên một cấu trúc **Dual Queue** lock-free hiệu năng rất cao.

---

## 7. Interview Questions

**1. [Architecture] So sánh cơ chế đồng bộ của `ConcurrentHashMap` giữa JDK 7 và JDK 8+. Tại sao JDK 8+ chọn khóa từng bin bằng `synchronized` thay vì `ReentrantLock`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về tiến hóa kiến trúc J.U.C và tối ưu JVM.
- **Giải thích / Trả lời:** JDK 7 dùng mảng cố định các `Segment` kế thừa `ReentrantLock` (**Lock Striping**), nên số luồng ghi song song tối đa bị chặn bởi `concurrencyLevel` ngay cả khi bảng phình to hàng triệu phần tử. JDK 8+ chuyển sang mảng `Node[]` thống nhất, dùng **CAS** khi bucket rỗng và **`synchronized(headNode)`** khi xảy ra collision, nhờ đó số điểm khóa tăng tuyến tính theo số bucket. `synchronized` được chọn thay `ReentrantLock` vì từ JDK 6+ JVM tối ưu khóa nhẹ tốt và quan trọng hơn là **tiết kiệm bộ nhớ**: mọi đối tượng `Node` đã có sẵn Object Header (Mark Word) nên không cần cấp phát thêm đối tượng `ReentrantLock` cho mỗi bucket!
- **Sai lầm hay gặp (Điểm trừ):** Vẫn trả lời trong phỏng vấn Java 17/21 rằng "`ConcurrentHashMap` chia thành 16 Segment bằng Lock Striping".
- **Điểm cộng (Bonus / How to impress):** Nhắc tới cơ chế **Cooperative Resizing (`helpTransfer`)** của `ConcurrentHashMap` Java 8+: khi một luồng đang resize mảng gấp đôi, các luồng khác chạm phải `ForwardingNode` không đứng chờ vô ích mà cùng nhảy vào phụ chuyển từng dải bucket (stride) sang mảng mới.

**2. [Gotcha] Tại sao gọi `concurrentLinkedQueue.size()` trong vòng lặp lại nguy hiểm cho hiệu năng, và `ConcurrentHashMap.size()` hoạt động ra sao?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức độ phức tạp thực tế của các phương thức tưởng chừng `O(1)`.
- **Giải thích / Trả lời:** Trong `ConcurrentLinkedQueue` (lock-free linked nodes), việc duy trì một biến `AtomicInteger size` tập trung sẽ tạo contention nặng và phá vỡ tính non-blocking nhất quán giữa enqueue/dequeue. Do đó `ConcurrentLinkedQueue.size()` phải **duyệt đếm từng node `O(N)`** và kết quả vẫn chỉ mang tính tương đối nếu có luồng khác đang thêm/xóa -> luôn dùng `isEmpty()` (`O(1)`). Ngược lại, `ConcurrentHashMap.size()` (và `mappingCount()` trả về `long`) cộng tổng `baseCount` và mảng `CounterCell[]` (kiến trúc `LongAdder`) nên rất nhanh nhưng vẫn là giá trị xấp xỉ tại thời điểm gọi.
- **Sai lầm hay gặp (Điểm trừ):** Viết `if (queue.size() > 0)` hoặc `while (queue.size() < MAX)` với `ConcurrentLinkedQueue` gây chậm `O(N)` mỗi lần kiểm tra.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra cách giới hạn dung lượng queue an toàn mà không cần gọi `queue.size()`: duy trì riêng một `Semaphore` hoặc chuyển sang `ArrayBlockingQueue` / `LinkedBlockingQueue` (nơi có biến đếm nội bộ `O(1)`).

**3. [Deep] `Weakly Consistent Iterator` của J.U.C Collections khác gì với `Fail-Fast Iterator` của `HashMap`/`ArrayList`?**
- **Mục đích của câu hỏi:** Hiểu hành vi duyệt phần tử trong môi trường đa luồng.
- **Giải thích / Trả lời:** `ArrayList`/`HashMap` sử dụng `modCount` để tạo **Fail-Fast Iterator**: nếu cấu trúc thay đổi trong lúc duyệt bởi chính luồng khác (hoặc chính luồng đó không qua `Iterator.remove()`), nó lập tức ném `ConcurrentModificationException` (trên cơ sở best-effort, không dùng làm cơ chế đồng bộ). Các J.U.C collections dùng **Weakly Consistent Iterator**: không bao giờ ném `ConcurrentModificationException`, đảm bảo duyệt qua mọi phần tử tồn tại tại thời điểm tạo iterator (trừ khi đã bị xóa) và có thể phản ánh (hoặc không) các thay đổi diễn ra sau thời điểm tạo iterator.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `Iterator` của `ConcurrentHashMap` chụp lại toàn bộ snapshot mảng giống `CopyOnWriteArrayList`.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ: `CopyOnWriteArrayList` dùng **Snapshot Iterator** (tuyệt đối không thấy dữ liệu thêm/xóa sau lúc tạo iterator), còn `ConcurrentHashMap` dùng **Weakly Consistent Iterator** (có thể nhìn thấy phần tử mới nếu chưa duyệt tới bucket đó).

**4. [System Design] Tại sao Java không có lớp `ConcurrentArrayList` hỗ trợ khóa từng phần tử giống `ConcurrentHashMap`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về bố cục bộ nhớ liên tiếp (contiguous array) và bài toán dịch chuyển phần tử.
- **Giải thích / Trả lời:** Mảng trong `ArrayList` lưu trữ dữ liệu trên một vùng nhớ liên tiếp theo chỉ mục vật lý. Khi chèn hoặc xóa một phần tử ở giữa (index $i$), toàn bộ phần tử phía sau từ $i+1$ đến $N-1$ bắt buộc phải dịch chuyển (`System.arraycopy`). Việc khóa cục bộ một đoạn chỉ mục là vô nghĩa vì phép dịch chuyển và cấp phát lại mảng khi resize buộc phải khóa toàn bộ mảng để tránh đọc sai chỉ mục — quay về điểm nghẽn coarse-grained lock giống `Vector`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ do các tác giả JDK quên làm hoặc chưa kịp tối ưu.
- **Điểm cộng (Bonus / How to impress):** Đề xuất lựa chọn thay thế đúng theo kịch bản: đọc nhiều/ghi cực hiếm -> `CopyOnWriteArrayList`; danh sách thứ tự/queue hai đầu -> `ConcurrentLinkedDeque`; khóa theo key số nguyên/index thưa -> `ConcurrentSkipListMap` hoặc `ConcurrentHashMap`.

**5. [Pitfall] Tại sao không được gọi `I/O blocking` hoặc cập nhật chính `ConcurrentHashMap` đệ quy bên trong hàm lambda của `computeIfAbsent()`?**
- **Mục đích của câu hỏi:** Tránh deadlock và tắc nghẽn production khi dùng `ConcurrentHashMap` làm cache.
- **Giải thích / Trả lời:** `computeIfAbsent()` giữ **khóa bin (`synchronized` trên head node)** trong suốt thời gian thực thi lambda `mappingFunction`. Thứ nhất, nếu bên trong lambda bạn gọi ngược lại `map.put(...)` hay `map.computeIfAbsent(...)` trên cùng map, nếu khóa mới rơi vào đúng bucket đang khóa (hoặc kích hoạt resize), chính luồng đó có thể tự deadlock hoặc nhận `IllegalStateException: Recursive update`. Thứ hai, nếu lambda gọi HTTP/DB mất 200ms trong khi đang giữ bucket lock, mọi luồng khác truy cập các key khác nhau nhưng **cùng hash bucket** đều bị block theo (và trên Java 21 còn gây **pinning Virtual Thread** do đang ở trong khối `synchronized`!).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `computeIfAbsent()` chỉ khóa duy nhất một key cụ thể thay vì khóa cả bucket (chứa nhiều key có cùng `(n - 1) & hash`), nên vô tư gọi truy vấn DB chậm bên trong.
- **Điểm cộng (Bonus / How to impress):** Giới thiệu mẫu khắc phục thực chiến để tránh vừa giữ bucket lock lâu vừa chống thundering herd: lưu `CompletableFuture<V>` trong `ConcurrentHashMap<K, CompletableFuture<V>>` (thao tác `computeIfAbsent` chỉ tạo/đưa `FutureTask` chưa chạy hoặc `CompletableFuture` nhẹ vào map trong vài nanosecond rồi giải phóng lock ngay, sau đó mới chạy I/O bên ngoài lock).

---

## 8. Exercises

- **Basic (`HashMap` vs `ConcurrentHashMap`):** Khởi tạo 100 luồng, mỗi luồng ghi 1.000 cặp khóa duy nhất vào `HashMap` (quan sát mất dữ liệu hoặc `ConcurrentModificationException` / size < 100.000), sau đó thay bằng `ConcurrentHashMap` và kiểm chứng `mappingCount() == 100_000`.
- **Implementation (Cache an toàn không giữ lock khi gọi I/O):** Thiết kế lớp `AsyncCache<K, V>` dùng `ConcurrentHashMap<K, CompletableFuture<V>>`. Viết hàm `V getOrLoad(K key, Callable<V> loader)` sao cho: nhiều luồng cùng hỏi một key lúc miss cache thì chỉ gọi `loader` đúng 1 lần (chống thundering herd), đồng thời **không** giữ bucket lock của `ConcurrentHashMap` trong lúc `loader.call()` đang thực thi I/O.
- **Debug (Recursive `computeIfAbsent`):** Viết đoạn test nhỏ gọi `map.computeIfAbsent("a", k -> map.computeIfAbsent("b", x -> 1))` trên một `ConcurrentHashMap` (thử với 2 key có cùng `hashCode` để ép cùng bucket) và quan sát ngoại lệ `IllegalStateException: Recursive update`.

---

## 9. References & Cross References

- **See Also:** [75-ConcurrentHashMap.md](../05-Collections-Framework/75-ConcurrentHashMap.md), [76-ConcurrentSkipListMap.md](../05-Collections-Framework/76-ConcurrentSkipListMap.md), [192-CAS.md](192-CAS.md), [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** [54-Collections-Overview.md](../05-Collections-Framework/54-Collections-Overview.md).
- **Official Documentation:** [ConcurrentHashMap (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
