```yaml
Difficulty: Medium
Prerequisites:
  - Hiểu biết về Collections Framework (List, Map, Set)
  - 181-ReentrantLock
  - 192-CAS
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Very High (Top 3 câu hỏi phỏng vấn Core Java kinh điển)
Production Importance: Extreme (99% Dịch Vụ Web đều xài ConcurrentHashMap để Cache)
Java Version:
  - 1.5 (Gói java.util.concurrent)
```

# 201 - Cấu trúc dữ liệu đồng thời (Concurrent Collections)

## 1. Learning Objective (Mục tiêu học tập)
Sử dụng `HashMap` hay `ArrayList` trong môi trường đa luồng (multi-threading) có thể gây ra lỗi `ConcurrentModificationException` hoặc mất mát dữ liệu (Race Condition). Các giải pháp cũ như sử dụng `Collections.synchronizedMap()` hoặc các lớp kế thừa như `Hashtable`/`Vector` không được ưu tiên vì chúng sử dụng cơ chế khóa mức rộng (Coarse-Grained Lock). Cơ chế này khóa toàn bộ cấu trúc dữ liệu, khiến cho nhiều luồng khác phải chờ đợi, làm giảm hiệu suất hệ thống đáng kể.

Từ Java 5, gói `java.util.concurrent` (J.U.C) mang đến những giải pháp mạnh mẽ hơn. Sau khi học bài này, bạn sẽ nắm được cơ chế phân mảnh khóa (Lock Striping) của `ConcurrentHashMap`, kỹ thuật sao chép khi ghi (Copy-On-Write) của `CopyOnWriteArrayList`, và thuật toán không dùng khóa (Lock-Free) của `ConcurrentLinkedQueue`.

## 2. The Great Divide (Phân loại cấu trúc dữ liệu đồng thời)

Trong Java, các cấu trúc dữ liệu an toàn trong môi trường đa luồng (thread-safe) được chia thành 3 thế hệ:

### Thế hệ 1: Cấu trúc dữ liệu cũ (Legacy Thread-Safe Collections)
- **Đại diện:** `Vector`, `Hashtable`.
- **Cơ chế:** Thêm từ khóa `synchronized` vào mọi phương thức (`put`, `get`, `size`).
- **Nhược điểm:** Hiệu suất rất thấp. Khi nhiều luồng cùng gọi phương thức `get()` đồng thời, chúng vẫn phải xếp hàng chờ đợi nhau do toàn bộ đối tượng đã bị khóa.

### Thế hệ 2: Cấu trúc dữ liệu đồng bộ qua Wrapper (Synchronized Wrappers)
- **Đại diện:** `Collections.synchronizedList()`, `Collections.synchronizedMap()`.
- **Cơ chế:** Sử dụng Decorator pattern để bọc các Collection không an toàn như `ArrayList` hoặc `HashMap`. Các thao tác bên trong được bảo vệ bằng một khóa `mutex` (Monitor Lock), khóa toàn bộ luồng xử lý bên trong.
- **Nhược điểm:** Vẫn sử dụng khóa mức rộng (Coarse-Grained Lock) tương tự thế hệ 1, dẫn đến hiệu suất không được cải thiện trong môi trường có độ cạnh tranh cao.

### Thế hệ 3: Cấu trúc dữ liệu hiện đại (J.U.C Collections)
- **Đại diện:** `ConcurrentHashMap`, `CopyOnWriteArrayList`...
- **Cơ chế:** Tối ưu hóa bằng các kỹ thuật tiên tiến như phân mảnh khóa (Lock Striping), thuật toán không dùng khóa (Lock-Free thông qua CAS), hoặc kỹ thuật sao chép khi ghi (Copy-On-Write). Nhờ vậy, hiệu suất cũng như khả năng mở rộng (scalability) được cải thiện một cách vượt bậc.

---

## 3. The King: ConcurrentHashMap

**Tác dụng:** Sử dụng thay thế an toàn cho `HashMap` và `Hashtable`. Đây là cấu trúc dữ liệu cốt lõi trong hầu hết các hệ thống caching của Java (như Spring Cache, Hibernate L2 Cache).

**Nguyên lý hoạt động (Java 8+):**
Thay vì khóa toàn bộ đối tượng map như `Hashtable`, `ConcurrentHashMap` áp dụng cơ chế khóa ở cấp độ Node/Bucket (Locking at Node/Bucket Level).
1. Thao tác đọc `get()`: Hoàn toàn không sử dụng khóa (Lock-Free). Bằng cách kết hợp `VarHandle` (Bài 194) và các biến `volatile`, phương thức đọc được đảm bảo hiệu năng tối ưu ngay cả khi có hàng triệu luồng truy vấn dữ liệu cùng lúc.
2. Thao tác ghi `put()`:
   - Nếu bucket (vị trí mảng lưu các phần tử) đang trống, hệ thống sử dụng thuật toán **CAS (Compare-And-Swap)** để chèn dữ liệu mà không cần khóa.
   - Nếu bucket đã có dữ liệu (xảy ra xung đột băm - hash collision), cấu trúc mới sử dụng từ khóa **`synchronized`**. Tuy nhiên, nó chỉ khóa thao tác tại phần tử đầu tiên của riêng bucket đó.
👉 Điều này giúp vô số luồng có thể thực thi `put()` đồng thời mà không bị chặn, miễn là chúng đang tương tác với các vị trí (bucket) khác nhau.

---

## 4. The CopyOnWrite Family (Cấu trúc sao chép khi ghi)

**Bao gồm:** `CopyOnWriteArrayList` và `CopyOnWriteArraySet`.
**Tác dụng:** Cung cấp giải pháp thay thế cho `ArrayList` và `HashSet`. Cấu trúc này tối ưu cho các trường hợp đặc thù với lượng thao tác đọc áp đảo (Read-Heavy) và thao tác ghi hiếm khi xảy ra (Ví dụ: danh sách người đăng ký sự kiện, danh sách cấu hình hệ thống).

**Nguyên lý hoạt động:**
1. Thao tác đọc `get()`: Hoàn toàn không dùng khóa (Lock-Free). Dữ liệu được đọc trực tiếp từ mảng lưu trữ nội bộ với tốc độ truy xuất tương đương mảng thông thường.
2. Thao tác ghi `add()` hoặc `set()`: 
   - Hệ thống tiến hành sử dụng khóa toàn bộ đối tượng (thông qua `ReentrantLock`).
   - Một bản sao của toàn bộ mảng cũ được tạo ra với kích thước mới (kích thước cũ cộng 1).
   - Phần tử mới sẽ được ghi vào mảng sao chép này.
   - Khi hoàn thành, con trỏ quản lý của đối tượng sẽ được cập nhật để trỏ qua mảng mới bằng một phép gán nguyên tử với biến `volatile`. 
   - Cuối cùng là giải phóng khóa.

👉 Nhược điểm đáng lưu ý: Thao tác `add()` tiêu tốn một lượng tài nguyên khổng lồ về CPU và bộ nhớ (RAM), làm tăng nguy cơ xảy ra lỗi tràn bộ nhớ (OutOfMemory - OOM). Khuyến cáo chỉ dùng khi các tác vụ yêu cầu cập nhật hoặc ghi mới gần như bằng không.

---

## 5. Non-Blocking Queues (Hàng đợi không khóa)

**Đại diện:** `ConcurrentLinkedQueue`.
**Nguyên lý hoạt động:**
Sử dụng thuật toán hàng đợi không khóa **Michael-Scott Non-Blocking Queue**.
Cấu trúc được cài đặt bằng danh sách liên kết với hai con trỏ `head` (đầu) và `tail` (đuôi). Toàn bộ các thao tác đẩy dữ liệu (`offer`) hay lấy dữ liệu (`poll`) đều hoạt động dựa vào vòng lặp không chặn (Spin-Loop) với thuật toán **CAS (Compare-And-Swap)** (Bài 192).
👉 Kết quả là không một luồng nào bị chặn (block/sleep) khi tương tác với hàng đợi này. Cấu trúc rất lý tưởng dành cho những ứng dụng yêu cầu băng thông xử lý cực cao, điển hình như Game Server.

*(Lưu ý: Loại hàng đợi có khả năng chặn luồng, BlockingQueue, sẽ được đề cập chi tiết trong các bài học về Design Pattern Producer-Consumer).*

---

## 6. Interview Questions

**1. [Deep] Tại sao Java không cung cấp `ConcurrentArrayList` hỗ trợ cơ chế khóa phân mảnh (Lock Striping) tương tự `ConcurrentHashMap`, nhằm giải quyết điểm yếu gây tràn bộ nhớ (OOM) của `CopyOnWriteArrayList`?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức chuyên sâu về bản chất lưu trữ dữ liệu liên tục trong bộ nhớ và sự phức tạp của việc dịch chuyển phần tử.
- **Giải thích / Trả lời:** Điểm đặc thù của cấu trúc mảng (List/Array) là việc chúng lưu trữ các dữ liệu theo một khối ô nhớ liên tục (Sequential). Nếu một mảng có 100 phần tử, khi hệ thống xóa đi phần tử tại vị trí 50, hệ thống buộc phải dịch chuyển toàn bộ các phần tử từ vị trí 51 tới 99 lên trước 1 bậc (thường dùng hàm `System.arraycopy`). Nếu ta cố gắng dùng cơ chế phân mảnh khóa (Lock Striping) cho từng đoạn của mảng, thì khi thao tác xóa xảy ra, ta bắt buộc phải khóa tất cả mọi khối phân mảnh đằng sau khu vực xóa để thực hiện việc dịch chuyển. Cách thức này cuối cùng lại biến thành khóa toàn bộ đối tượng mảng (Coarse-Grained Lock). Do đó, Java đã loại bỏ ý tưởng này vì nó sẽ gây giảm hiệu suất nghiêm trọng, không khác gì khi dùng cấu trúc cũ kỹ như `Vector`.

**2. [System Design] Có nên thay thế toàn bộ `HashMap` thành `ConcurrentHashMap` để đảm bảo hệ thống an toàn đa luồng (Thread-Safe) ở mọi ngữ cảnh, kể cả đối với các tác vụ chỉ chạy theo luồng đơn (Single Thread)? Hậu quả của việc này là gì?**
- **Mục đích của câu hỏi:** Đánh giá sự hiểu biết về đánh đổi tài nguyên (Memory Footprint) trong các cấu trúc đa luồng.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG NÊN làm như vậy. Mặc dù `ConcurrentHashMap` tối ưu rất tốt về tốc độ xử lý trong môi trường đa luồng, nhưng để đạt được tốc độ này, nó phải đánh đổi bằng lượng tiêu thụ bộ nhớ (Memory Overhead) cực kỳ lớn. Cấu trúc bên trong mỗi Node lưu trữ khá nhiều thông tin metadata như biến `volatile`, Node chuyển tiếp liên kết (Forwarding Node) và TreeBin. Sử dụng cấu trúc này trong một môi trường đơn luồng sẽ làm tốn bộ nhớ RAM của hệ thống một cách vô ích.
Nguyên tắc vàng: Chỉ sử dụng `ConcurrentHashMap` khi bạn chắc chắn rằng nguồn dữ liệu sẽ được đọc và ghi đồng thời bởi nhiều luồng khác nhau.

## 7. Exercises

- **Basic:** Tạo mới lớp `MapComparisonTest`. Khai báo 2 biến: `Map<String, String> hm = new HashMap<>();` và `Map<String, String> chm = new ConcurrentHashMap<>();`. Viết 1 hàm sinh ra 100 luồng (Thread), trong đó mỗi luồng thực hiện vòng lặp 1.000 lần lệnh `hm.put(UUID, UUID)`. Thực thi để nhận kết quả chạy bằng map `HashMap` trước. Chắc chắn bạn sẽ chứng kiến lỗi mất mát dữ liệu; kích thước (size) của map không thể đạt đủ con số 100.000. Sau đó đổi sang map `chm` và thực thi lại, đối chiếu kích thước thu về đảm bảo chính xác là 100.000 phần tử.
- **Implementation:** Lập trình thiết kế lớp `ConcurrentCache` dùng `ConcurrentHashMap` như một kho lưu trữ dữ liệu đệm (Cache). Yêu cầu viết phương thức `public String computeIfAbsent(String key, Function<String, String> mappingFunction)`. Bên trong hàm này, không gọi `put` trực tiếp. Hãy sử dụng hàm `putIfAbsent` - một hàm thực thi nguyên tử dựa trên cơ chế CAS của `ConcurrentHashMap`. Logic yêu cầu: Tiến hành đọc dữ liệu bằng phương thức `get`. Nếu như giá trị chưa tồn tại, hãy gọi hàm định tuyến `mappingFunction` (giả lập thao tác truy xuất cơ sở dữ liệu). Sau khi nhận được dữ liệu, gọi `putIfAbsent` để lưu lại. Cuối cùng, nêu rõ nhược điểm của cách làm này so với việc dùng phương thức có sẵn `computeIfAbsent` của Map gốc! (Đây là kiến thức quan trọng để phòng tránh hiện tượng Thundering Herd trong thiết kế bộ đệm Cache).

## 8. References & Cross References
- **See Also:** [192-CAS.md](192-CAS.md), [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** [Collections Framework].
- **Official Documentation:** [ConcurrentHashMap (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html).
