```yaml
Difficulty: Medium
Prerequisites:
  - Garbage Collection (WeakReference)
  - ThreadPool (Mô hình tái sử dụng luồng)
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Thường xuyên hỏi về ThreadLocalMap, memory leak và ScopedValue)
Production Importance: High (Nền tảng của Request Context, SecurityContext, MDC, Transaction)
Java Version:
  - 1.2 (Ra mắt ThreadLocal)
  - 1.8 (Bổ sung ThreadLocal.withInitial)
  - 21 / 25 LTS (Giới hạn với Virtual Threads và giải pháp kế nhiệm ScopedValue - JEP 506)
```

# 199 - Biến cục bộ theo luồng (ThreadLocal) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Làm sao để hàng nghìn luồng (`Thread`) cùng sử dụng một biến tĩnh `currentUser` mà không ghi đè dữ liệu lên nhau và hoàn toàn không cần dùng khóa (`lock-free`)? Cách hiệu quả nhất để tránh tranh chấp dữ liệu dùng chung là **không chia sẻ trạng thái**, mà cấp cho mỗi luồng một bản sao dữ liệu độc lập. Đó chính là nguyên lý cốt lõi của **`java.lang.ThreadLocal<T>`**.

Kết thúc bài học này, bạn sẽ nắm vững:
- Cách khởi tạo hiện đại với `ThreadLocal.withInitial(Supplier)` (Java 8+).
- Kiến trúc nội bộ của `ThreadLocalMap` (open addressing, Fibonacci hashing `0x61c88647`, `expungeStaleEntry()`).
- Vai trò của `WeakReference` trên key và lý do rò rỉ bộ nhớ (memory leak) khi dùng chung với `ThreadPool`.
- Tác động tiêu cực về bộ nhớ khi dùng với **Virtual Threads (Java 21+)** và lý do chuyển dịch sang **`ScopedValue` (JEP 506 — Java 25 LTS)**.

---

## 2. Cơ chế hoạt động bề mặt (Per-Thread Isolation)

Nhìn từ bên ngoài, `ThreadLocal` thường được khai báo dạng `public static final` như một biến dùng chung:

```java
// Khai báo chuẩn từ Java 8+: dùng withInitial để cung cấp giá trị mặc định an toàn
public static final ThreadLocal<String> currentUser =
        ThreadLocal.withInitial(() -> "ANONYMOUS");

// Khi Thread A thực thi:
currentUser.set("Dữ liệu của luồng A");

// Khi Thread B thực thi:
currentUser.set("Dữ liệu của luồng B");

// Khi Thread A đọc lại dữ liệu:
System.out.println(currentUser.get()); // Luôn in ra "Dữ liệu của luồng A"
```

Ưu điểm của `ThreadLocal.withInitial(Supplier)` so với cách override `initialValue()` qua anonymous class là cú pháp gọn hơn với lambda/method reference và tránh tạo thêm các tệp `.class` ẩn danh thừa thãi.

---

## 3. Cấu trúc nội bộ: `ThreadLocalMap` và Fibonacci Hashing

Thực tế, bản thân đối tượng `ThreadLocal` **không lưu trữ dữ liệu**. Nó đóng vai trò như một **key (khóa tra cứu)**, còn dữ liệu thực sự nằm bên trong mỗi đối tượng `java.lang.Thread`:

```java
public class Thread implements Runnable {
    // Bảng lưu trữ cục bộ gắn trực tiếp với từng Thread (khởi tạo lười khi dùng lần đầu)
    ThreadLocal.ThreadLocalMap threadLocals = null;
}
```

### 3.1. Kiến trúc Open Addressing (Linear Probing)
Khác với `HashMap` dùng mảng kết hợp danh sách liên kết / cây đỏ-đen (separate chaining), **`ThreadLocalMap` dùng kỹ thuật thăm dò tuyến tính (Open Addressing - Linear Probing)** trên một mảng `Entry[] table`:
- Mỗi `ThreadLocal` mới tạo ra được cấp một mã băm tăng dần theo hằng số vàng Fibonacci **`HASH_INCREMENT = 0x61c88647`** (xấp xỉ $2^{32} \times \frac{\sqrt{5}-1}{2}$).
- Hằng số `0x61c88647` giúp phân bố các chỉ số bucket cực kỳ đồng đều trên bảng có kích thước lũy thừa của 2, giảm thiểu tối đa hiện tượng đụng độ (collision clustering).
- Khi `currentUser.set("A")` chạy: JVM lấy `Thread.currentThread().threadLocals`, tính vị trí `hashCode & (len - 1)`, nếu trùng slot thì dò tuyến tính sang ô kế tiếp (`nextIndex`) cho tới khi gặp ô trống hoặc đúng key.

---

## 4. `WeakReference` Key và cơ chế `expungeStaleEntry()`

Trong `ThreadLocalMap`, mỗi phần tử `Entry` có thiết kế đặc biệt:

```java
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;

    Entry(ThreadLocal<?> k, Object v) {
        super(k);  // Key là WeakReference tới đối tượng ThreadLocal
        value = v; // Value là Strong Reference tới dữ liệu thực tế
    }
}
```

### 4.1. Tại sao Key dùng `WeakReference`?
Giả sử một biến `ThreadLocal` cục bộ được tạo và sau đó không còn tham chiếu mạnh nào trỏ tới nó nữa (gán `null` hoặc class được unload). Nếu Key trong `ThreadLocalMap` là tham chiếu mạnh (strong reference), GC không bao giờ thu hồi được đối tượng `ThreadLocal` đó chừng nào `Thread` còn sống. Dùng `WeakReference` cho phép GC thu hồi phần Key `ThreadLocal`, biến slot đó thành **stale entry** (`entry.get() == null`, nhưng `entry.value` vẫn còn).

### 4.2. Cơ chế dọn dẹp lười `expungeStaleEntry()`
`ThreadLocalMap` không có background thread dọn dẹp. Thay vào đó, mỗi khi bạn gọi `get()`, `set()`, hoặc `remove()`, nó âm thầm kích hoạt các hàm nội bộ như `expungeStaleEntry()` và `cleanSomeSlots()` để quét các slot có key bằng `null` và gán `entry.value = null` nhằm giải phóng bộ nhớ.

---

## 5. Rủi ro rò rỉ bộ nhớ với `ThreadPool` và Virtual Threads

> [!CAUTION]
> Cơ chế `expungeStaleEntry()` chỉ chạy **khi có thao tác `get`/`set`/`remove` mới trên chính luồng đó**, và **không bao giờ tự xóa** khi biến `ThreadLocal` vẫn được khai báo `static final` (vì key vẫn còn strong reference!).

### 5.1. Kịch bản rò rỉ trên `ThreadPool` (Platform Threads)
1. Máy chủ (Tomcat/Spring) dùng một `ThreadPool` gồm 200 luồng sống xuyên suốt vòng đời ứng dụng.
2. Request 1 chạy trên Worker-1 gọi `currentUser.set(largeContext5MB)`.
3. Request 1 kết thúc nhưng **quên gọi `currentUser.remove()`**. Worker-1 quay về pool nghỉ.
4. Tham chiếu chuỗi `Worker-1 -> threadLocals -> Entry[] -> Entry.value (5MB)` vẫn là **strong reference** còn sống mãi, không bị GC dọn dẹp và có thể làm rò rỉ dữ liệu người dùng sang request tiếp theo!

**Giải pháp bắt buộc với `ThreadLocal`:**
```java
try {
    currentUser.set("User-123");
    processBusiness();
} finally {
    currentUser.remove(); // Luôn dọn dẹp trong khối finally
}
```

### 5.2. Tiến hóa Java 21–25 LTS: Virtual Threads và `ScopedValue`
Với **Virtual Threads (Java 21+, JEP 444)**, mô hình khuyên dùng là tạo một luồng ảo mới cho mỗi tác vụ (`thread-per-task`, có thể tồn tại hàng trăm nghìn đến hàng triệu luồng ảo đồng thời):
- Dù luồng ảo sẽ chết sau khi xong việc (nên ít rò rỉ dài hạn như ThreadPool), việc lưu các đối tượng nặng (cache buffer, `SimpleDateFormat`, parser...) vào `ThreadLocal` sẽ khiến **mỗi Virtual Thread giữ một bản sao riêng trên Heap**, gây bùng nổ RAM (`OutOfMemoryError`).
- Nếu chỉ cần truyền ngữ cảnh chỉ-đọc (immutable context) xuống chuỗi lời gọi hàm hoặc sang các luồng con trong `StructuredTaskScope`, hãy chuyển sang **`ScopedValue` (chính thức ở Java 25 LTS — JEP 506)**: dữ liệu bất biến, tự động giải phóng theo lexical scope (không cần `remove()`), và không cần sao chép khi chia sẻ cho luồng con.

---

## 6. Interview Questions

**1. [Basic] `ThreadLocal` có sử dụng cơ chế khóa (lock) hay CAS để bảo vệ dữ liệu không? Khi nào nên tránh dùng `ThreadLocal`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về nguyên lý cô lập bộ nhớ và giới hạn ứng dụng của `ThreadLocal`.
- **Giải thích / Trả lời:** Không. `ThreadLocal` không chia sẻ dữ liệu giữa các luồng mà lưu dữ liệu trong `ThreadLocalMap` riêng của từng `Thread`, nên không cần lock hay CAS khi truy xuất. Tuy nhiên, cần tránh dùng `ThreadLocal` để lén truyền dữ liệu dùng chung bị mutate giữa nhiều thành phần (tạo phụ thuộc ẩn khó kiểm thử) hoặc lưu đối tượng nặng (vài KB–MB) trên hệ thống dùng nhiều Virtual Threads.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng bên trong `ThreadLocal` có một `ConcurrentHashMap<Thread, T>` toàn cục dùng chung cho tất cả luồng.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra rằng việc tra cứu `Thread.currentThread()` trên JVM hiện đại là intrinsic cực nhanh (đọc trực tiếp từ thanh ghi/TLS của carrier hoặc VM thread structure), và phân biệt rạch ròi hướng lưu trữ thực tế: `Thread` nắm giữ `ThreadLocalMap`, chứ không phải `ThreadLocal` nắm giữ các `Thread`.

**2. [Deep] Tại sao `ThreadLocalMap.Entry` chỉ đặt `Key` là `WeakReference` mà không đặt cả `Value` là `WeakReference`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về Garbage Collection và tính toàn vẹn dữ liệu trong vòng đời request.
- **Giải thích / Trả lời:** `Key` là `WeakReference` để khi tham chiếu bên ngoài tới đối tượng `ThreadLocal` bị mất, bản thân object `ThreadLocal` có thể được GC thu hồi mà không bị kẹt trong map của các luồng còn sống. Ngược lại, `Value` bắt buộc phải là **Strong Reference** vì dữ liệu đặt vào `ThreadLocal` (ví dụ `UserContext` vừa tạo qua `set(new UserContext())`) thường không có bất kỳ biến tham chiếu mạnh nào khác giữ hộ ở bên ngoài; nếu `Value` là `WeakReference`, GC có thể thu hồi mất dữ liệu ngay giữa lúc request đang xử lý!
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai rằng "vì Java không hỗ trợ `WeakReference` cho Value" hoặc "đặt Key là `WeakReference` là đủ để không bao giờ bị memory leak".
- **Điểm cộng (Bonus / How to impress):** Giải thích chi tiết cơ chế tự dọn dẹp lười `expungeStaleEntry()` trong `ThreadLocalMap` — khi key bị GC thu thành `null`, value vẫn chỉ được xóa khi luồng đó gọi lại `get()`, `set()`, hoặc `remove()`. Do đó `try / finally { tl.remove(); }` luôn bắt buộc khi dùng `ThreadPool`.

**3. [Internal] Tại sao `ThreadLocalMap` sử dụng Open Addressing (Linear Probing) với hằng số `0x61c88647` thay vì dùng kiến trúc mảng + linked list như `HashMap`?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức cấu trúc dữ liệu chuyên sâu trong mã nguồn OpenJDK.
- **Giải thích / Trả lời:** Một luồng thông thường chỉ giữ một số lượng nhỏ các biến `ThreadLocal`. Mảng `Entry[]` liên tiếp với Open Addressing có tính cục bộ bộ nhớ đệm (CPU cache locality) cao hơn và tiêu tốn ít object wrapper hơn so với cấp phát từng `Node` trong linked list/tree của `HashMap`. Hằng số `0x61c88647` (số nguyên gần với $\phi^{-1} \cdot 2^{32}$) giúp các khóa sinh liên tiếp rải đều trên bảng băm kích thước $2^k$, hạn chế đụng độ cụm (primary clustering).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `ThreadLocalMap` kế thừa `java.util.HashMap` hoặc cũng dùng Red-Black Tree khi bucket đạt ngưỡng 8.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra nhược điểm của Open Addressing khi xóa phần tử: hàm `remove()` phải gọi `expungeStaleEntry()` để rehash lại đoạn phần tử phía sau (tới khi gặp ô `null`), nếu không chuỗi dò tìm tuyến tính (probing chain) cho các key phía sau sẽ bị đứt gãy dẫn tới tra cứu sai `null`.

**4. [System Design] Khi chạy với `ThreadPoolExecutor` hoặc `CompletableFuture`, nếu luồng cha đặt `ThreadLocal` thì luồng con trong pool có đọc được không? Làm sao xử lý?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm truyền context (TraceID, MDC, SecurityContext) trong lập trình bất đồng bộ.
- **Giải thích / Trả lời:** Không đọc được. Vì worker thread trong pool là một luồng khác có `ThreadLocalMap` riêng biệt. Thậm chí dùng `InheritableThreadLocal` cũng bị sai lệch dữ liệu vì pool tái sử dụng luồng cũ mà không tạo lại `Thread` mới. Cách xử lý chuẩn là: (1) truyền ngữ cảnh tường minh qua tham số hàm/record, (2) dùng cơ chế task decorator/wrapper (như Spring `TaskDecorator`, Micrometer Context Propagation, hoặc Alibaba `TransmittableThreadLocal`) để chụp snapshot rồi khôi phục và dọn dẹp trong `finally`, hoặc (3) trên Java 21–25 dùng `ScopedValue` kết hợp `StructuredTaskScope`.
- **Sai lầm hay gặp (Điểm trừ):** Khuyên dùng `InheritableThreadLocal` để giải quyết vấn đề truyền `TraceID` qua `ThreadPool` hay `CompletableFuture.supplyAsync()`.
- **Điểm cộng (Bonus / How to impress):** Giải thích chi tiết mẫu `finally { restorePreviousContext(); }` của Decorator để tránh làm ô nhiễm context khi một tác vụ dùng `CallerRunsPolicy` chạy ngay trên luồng gọi.

**5. [Modern Java] Tại sao `ThreadLocal` lại gây vấn đề khi ứng dụng chuyển sang mô hình Virtual Threads (Java 21+), và `ScopedValue` (Java 25 LTS) khắc phục những điểm nào?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng hiện đại hóa kiến trúc concurrency lên Java 21–25 LTS.
- **Giải thích / Trả lời:** Virtual Threads khuyến khích tạo mới hàng trăm nghìn hoặc hàng triệu luồng nhẹ theo mô hình thread-per-task thay vì tái sử dụng vài trăm luồng trong pool. Nếu giữ thói quen dùng `ThreadLocal` để cache object nặng (như `byte[]` buffer hay `DateFormat`), tổng dung lượng Heap sẽ nhân lên hàng triệu lần gây OOM; đồng thời việc không giới hạn khả năng ghi đè (`set()`) và kế thừa tốn bộ nhớ làm phức tạp quản lý vòng đời. **`ScopedValue` (chính thức trong Java 25 LTS — JEP 506)** khắc phục cả 3 điểm: bất biến một chiều (không có `set()`), vòng đời gắn chặt với scope tự động giải phóng (không có memory leak), và chia sẻ zero-copy cho các luồng con trong `StructuredTaskScope`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng Virtual Threads không hỗ trợ `ThreadLocal` và sẽ ném lỗi khi dùng chung với code Spring/Hibernate cũ.
- **Điểm cộng (Bonus / How to impress):** Làm rõ rằng Virtual Threads **hỗ trợ đầy đủ** `ThreadLocal` để tương thích ngược (trừ khi tùy chọn cấm qua builder `allowSetThreadLocals(false)`), nhưng chỉ nên giữ `ThreadLocal` cho các context nhỏ/tạm thời nếu chưa chuyển sang `ScopedValue`, và tuyệt đối không dùng `ThreadLocal` làm per-thread object cache cho thư viện nặng.

---

## 7. Exercises

- **Basic (`SimpleDateFormat` & Thread Safety):** Khai báo một biến `static SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");` và cho 10 luồng cùng gọi `sdf.parse("2026-07-09")` để quan sát lỗi/sai dữ liệu (vì `SimpleDateFormat` không thread-safe). Sau đó sửa bằng `ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"))` (hoặc tốt hơn: dùng `DateTimeFormatter` vốn bất biến ở Java 8+).
- **Implementation (`UserContextHolder`):** Xây dựng lớp `UserContextHolder` dùng `ThreadLocal<String>` với các hàm `setUserId`, `getUserId`, `clear()`. Giả lập một `ThreadPool` cố định 2 luồng chạy 10 tác vụ liên tiếp: thử bỏ qua `clear()` ở tác vụ lẻ để thấy tác vụ chẵn đọc nhầm dữ liệu cũ, sau đó bọc `try / finally { clear(); }` để khắc phục triệt để.
- **Research (Java 25 Migration):** Thử nghiệm viết lại `UserContextHolder` sử dụng `ScopedValue.newInstance()` và `ScopedValue.where(USER_ID, "u-1").run(...)` để thấy không cần hàm `clear()` mà context vẫn tự động được giải phóng sau khi thoát khỏi khối lambda.

---

## 8. References & Cross References

- **See Also:** [200-InheritableThreadLocal.md](200-InheritableThreadLocal.md), [403-ScopedValue.md](../19-Virtual-Threads-Project-Loom/403-ScopedValue.md).
- **Prerequisites:** [223-References.md](../11-JVM-Internals-and-Performance/223-References.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Official Documentation:**
  - [ThreadLocal (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ThreadLocal.html)
  - [JEP 506: Scoped Values (OpenJDK)](https://openjdk.org/jeps/506)
