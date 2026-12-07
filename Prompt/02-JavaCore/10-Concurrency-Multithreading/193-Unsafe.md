```yaml
Difficulty: Extreme
Prerequisites:
  - Cấu trúc bộ nhớ JVM (Heap, Off-Heap)
  - Reflection (Cơ bản)
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Dành cho Senior/Lead làm việc với thư viện lõi, Netty, hệ thống độ trễ thấp)
Production Importance: High (Nền tảng lịch sử của Atomics, ConcurrentHashMap, Netty và lộ trình di trú sang VarHandle/FFM)
Java Version:
  - 1.4 (Giới thiệu sun.misc.Unsafe cho các thư viện lõi JDK)
  - 9 (Đóng gói vào module jdk.unsupported; bổ sung VarHandle JEP 193 thay thế truy cập bộ nhớ/CAS trên heap)
  - 22 (Chính thức ổn định FFM API - JEP 454 thay thế quản lý bộ nhớ off-heap)
  - 23 (JEP 471 đánh dấu deprecated for removal đối với các phương thức memory-access của Unsafe)
  - 24 (JEP 498 phát cảnh báo runtime mặc định khi gọi các phương thức memory-access của Unsafe)
```

# 193 - Lớp `sun.misc.Unsafe` và lộ trình thay thế hiện đại

## 1. Learning Objective (Mục tiêu học tập)
Ngôn ngữ Java được thiết kế ưu tiên tính an toàn bộ nhớ (memory safety): lập trình viên không trực tiếp thao tác với con trỏ thô (raw pointers) như trong C/C++ để tránh lỗi rò rỉ bộ nhớ, truy cập ngoài vùng nhớ hay làm sập tiến trình. Tuy nhiên, để xây dựng các thư viện hiệu năng cao trong `java.util.concurrent` hoặc xử lý I/O/mạng ngoài Heap (như Netty), đội ngũ kỹ sư JDK trước đây cần một API nội bộ ở cấp thấp để làm việc trực tiếp với bộ nhớ và phần cứng — đó chính là lớp **`sun.misc.Unsafe`**.

Kết thúc bài này, bạn sẽ hiểu rõ 4 khả năng cốt lõi của `sun.misc.Unsafe`, lý do JVM từng hạn chế quyền truy cập lớp này, và đặc biệt là **lộ trình thay thế chuẩn mực trong Java hiện đại**: **`VarHandle` (Java 9)** cho thao tác CAS/truy cập bộ nhớ trên Heap và **Foreign Function & Memory API (`MemorySegment` / `Arena`, ổn định ở Java 22 — JEP 454)** cho bộ nhớ Off-Heap, cùng lộ trình khai tử chính thức qua **JEP 471 (JDK 23)** và **JEP 498 (JDK 24)**.

## 2. Accessing Unsafe (Cơ chế truy cập lớp Unsafe)

Lớp `Unsafe` mang tên như vậy vì nếu gọi sai tham số hoặc trỏ sai địa chỉ bộ nhớ, nó có thể làm JVM crash trực tiếp (segmentation fault / core dump) thay vì chỉ ném ra ngoại lệ thông thường như `NullPointerException` hay `IndexOutOfBoundsException`.

Constructor của `sun.misc.Unsafe` là `private`. Phương thức tĩnh `Unsafe.getUnsafe()` kiểm tra ClassLoader của lớp gọi hàm: chỉ cho phép các lớp được nạp bởi **Bootstrap ClassLoader** của JDK sử dụng. Nếu mã ứng dụng thông thường gọi trực tiếp `Unsafe.getUnsafe()`, JVM sẽ ném ra `SecurityException`.

**Cách truy cập `Unsafe` qua Reflection (mô hình lịch sử, Java 8 trở xuống hoặc cần module `jdk.unsupported` trên Java 9+):**
```java
public static Unsafe getUnsafe() throws Exception {
    // Truy cập trường tĩnh private "theUnsafe"
    Field f = Unsafe.class.getDeclaredField("theUnsafe");
    f.setAccessible(true);
    return (Unsafe) f.get(null);
}
```
> [!WARNING]
> Trên JDK 9 trở lên, `sun.misc.Unsafe` được tách vào module `jdk.unsupported`, và từ **JDK 23/24 (JEP 471 & JEP 498)** việc gọi các phương thức truy cập bộ nhớ của lớp này bị đánh dấu loại bỏ và phát cảnh báo runtime. Không sử dụng `Unsafe` cho mã ứng dụng mới.

---

## 3. Core Capabilities of Unsafe (Bốn khả năng cốt lõi của Unsafe)

### Khả năng 1: Khởi tạo đối tượng bỏ qua hàm tạo (Bypass Constructor)
Giả sử bạn có một lớp với constructor `private MyService() { throw new RuntimeException("Không được gọi hàm tạo!"); }`. Phương thức **`allocateInstance(Class<?>)`** của `Unsafe` sẽ cấp phát vùng nhớ cho cấu trúc lớp đó trên Heap mà **không thực thi bất kỳ constructor nào**. Cơ chế này từng được nhiều thư viện deserialization (như Kryo, Objenesis, các phiên bản cũ của thư viện mapping/JSON) sử dụng để dựng lại đối tượng từ luồng byte mà không phụ thuộc vào constructor mặc định không tham số.

### Khả năng 2: Quản lý bộ nhớ Off-Heap (Ngoài Heap, không chịu quản lý của GC)
Mọi đối tượng Java thông thường đều được cấp phát trên Heap và chịu sự quản lý của Garbage Collector (GC). `Unsafe` cung cấp tập hàm tương tác trực tiếp với bộ nhớ ngoài Heap (native/off-heap memory):
- `long ptr = unsafe.allocateMemory(100);` — Cấp phát 100 byte bộ nhớ native ngoài Heap.
- `unsafe.putInt(ptr, 42);` — Ghi trực tiếp giá trị `int` `42` vào địa chỉ bộ nhớ `ptr`.
- `unsafe.freeMemory(ptr);` — Bắt buộc giải phóng thủ công; nếu quên gọi sẽ gây rò rỉ bộ nhớ native (OS OOM / process bị kill) vì GC không tự dọn vùng nhớ này.

Cơ chế này từng là nền tảng của **Netty** (`DirectByteBuffer` / pooled native buffers) và các hệ thống giao dịch tần suất cao (HFT) nhằm giảm áp lực lên Garbage Collector.

### Khả năng 3: Thao tác nguyên tử CAS cấp thấp (Nền tảng lịch sử của `java.util.concurrent`)
`Unsafe` cung cấp các phương thức như `unsafe.compareAndSwapInt(...)`, `compareAndSwapLong(...)`, `compareAndSwapObject(...)`. Trong suốt nhiều phiên bản JDK cũ (Java 5–8), các lớp như `AtomicInteger`, `AtomicReference`, `ConcurrentHashMap` đều gọi xuống hàm CAS của `Unsafe` để thực thi cơ chế đồng bộ không khóa (lock-free).

### Khả năng 4: Tạm dừng và đánh thức luồng (`park` / `unpark`)
- `unsafe.park(false, 0);` — Tạm dừng luồng hiện tại cho tới khi nhận được giấy phép (permit) hoặc hết thời gian chờ.
- `unsafe.unpark(thread);` — Cấp permit để đánh thức luồng đang dừng (hoặc cho phép lần `park` kế tiếp đi qua ngay).

Đây chính là cơ chế nền cho lớp chuẩn **`java.util.concurrent.locks.LockSupport`**, được các bộ đồng bộ hóa như `AbstractQueuedSynchronizer` (AQS), `ReentrantLock`, `Semaphore` sử dụng thay cho `Object.wait()`/`notify()`. *(Lưu ý: mã người dùng luôn phải gọi qua `LockSupport`, không gọi trực tiếp `Unsafe.park`/`unpark`).*

---

## 4. Array & Memory Offset Access (Thao tác trên mảng và địa chỉ offset)

Java ẩn đi khái niệm địa chỉ bộ nhớ và con trỏ mảng. Trước Java 9, `Unsafe` cho phép tính toán trực tiếp vị trí phần tử thông qua độ lệch (offset):
- `int base = unsafe.arrayBaseOffset(int[].class);` — Khoảng cách (byte) từ đầu Object Header của mảng tới phần tử thứ 0.
- `int scale = unsafe.arrayIndexScale(int[].class);` — Kích thước của mỗi phần tử trong mảng (ví dụ `int` là 4 byte).

Bằng công thức `address = base + (long) index * scale`, các thư viện lõi (như `ConcurrentHashMap` ở Java 8) thực hiện đọc ghi hoặc CAS trực tiếp lên từng phần tử mảng mà không phải dùng khóa trên toàn mảng. Trong Java hiện đại (Java 9+), công việc này được thay thế an toàn bằng **`MethodHandles.arrayElementVarHandle(int[].class)`**.

---

## 5. The Demise & Replacement Roadmap of `Unsafe` (Lộ trình thu hẹp và thay thế `sun.misc.Unsafe`)

Trong nhiều năm, `sun.misc.Unsafe` là API nội bộ không có trong đặc tả chuẩn Java SE. Việc các thư viện bên thứ ba sử dụng nó qua Reflection gây rủi ro mất an toàn bộ nhớ (crash JVM, use-after-free) và cản trở quá trình tiến hóa của JVM (như Project Lilliput, Project Valhalla, cải tiến GC). Do đó, OpenJDK đã xây dựng lộ trình thay thế hoàn chỉnh và loại bỏ từng bước:

### Các API chuẩn thay thế hoàn toàn `Unsafe`
1. **`VarHandle` (Java 9 — JEP 193, `java.lang.invoke.VarHandle`):**
   - Thay thế các phương thức CAS và truy cập/rào cản bộ nhớ **trên Heap** (`objectFieldOffset`, `compareAndSwap*`, `get*Volatile`, `putOrdered*`, `loadFence`, `storeFence`, mảng offset).
   - Cung cấp đầy đủ chế độ truy cập bộ nhớ chuẩn JMM (`plain`, `opaque`, `acquire`/`release`, `volatile`) và `compareAndSet` với hiệu năng biên dịch JIT C2 tương đương `Unsafe`, nhưng có kiểm tra kiểu (type-safe) và giới hạn phạm vi an toàn.
2. **Foreign Function & Memory (FFM) API (Chính thức ổn định ở Java 22 — JEP 454, `java.lang.foreign.*`):**
   - Thay thế toàn bộ các thao tác cấp phát và truy cập bộ nhớ **Off-Heap** (`allocateMemory`, `reallocateMemory`, `freeMemory`, `put*`/`get*` theo địa chỉ con trỏ thô, `copyMemory`, `setMemory`).
   - Sử dụng **`Arena`** để quản lý vòng đời bộ nhớ xác định (deterministic lifetime — ví dụ `Arena.ofConfined()`, `Arena.ofShared()`, `Arena.ofAuto()`) và **`MemorySegment`** kết hợp **`ValueLayout`** để đọc/ghi dữ liệu off-heap với **kiểm tra biên (bounds check)** và **kiểm tra vòng đời (temporal safety)**, ngăn chặn lỗi tràn bộ nhớ và *use-after-free*.

### Lộ trình deprecation và loại bỏ các phương thức memory-access của `sun.misc.Unsafe`

| Mốc JDK | JEP / Cơ chế | Ý nghĩa thực tế |
| :--- | :--- | :--- |
| **Java 9** | JPMS (Jigsaw) & **JEP 193** | Tách `sun.misc.Unsafe` vào module `jdk.unsupported`; giới thiệu `VarHandle` cho truy cập on-heap và CAS an toàn. |
| **Java 22** | **JEP 454** (FFM API) | Chính thức phát hành ổn định `MemorySegment` & `Arena` (`java.lang.foreign`), hoàn thiện công cụ thay thế chuẩn cho off-heap memory. |
| **Java 23** | **JEP 471** | Đánh dấu `@Deprecated(since = "23", forRemoval = true)` đối với **toàn bộ các phương thức memory-access** của `sun.misc.Unsafe` (79 phương thức bao gồm cả `objectFieldOffset`, `compareAndSwap*`, `allocateMemory`, `put*`, `get*`, `freeMemory`). |
| **Java 24** | **JEP 498** | **Phát cảnh báo runtime mặc định** trong lần đầu tiên ứng dụng gọi bất kỳ phương thức memory-access nào của `sun.misc.Unsafe`. Bổ sung cờ kiểm soát `--sun-misc-unsafe-memory-access={allow|warn|debug|deny}` (mặc định là `warn` trên JDK 24, định hướng chuyển sang `deny` rồi xóa bỏ hoàn toàn ở các bản JDK tương lai). |

### Bảng đối chiếu chuyển đổi nhanh

| Nhóm thao tác trên `sun.misc.Unsafe` | Giải pháp thay thế chuẩn hiện đại | Phiên bản JDK ổn định |
| :--- | :--- | :--- |
| `objectFieldOffset`, `compareAndSwapInt`, `putOrderedInt`, `loadFence` | `VarHandle` (`MethodHandles.lookup().findVarHandle(...)`) | Java 9+ (JEP 193) |
| `arrayBaseOffset`, `arrayIndexScale`, CAS phần tử mảng | `MethodHandles.arrayElementVarHandle(Class<?>)` | Java 9+ (JEP 193) |
| `allocateMemory`, `putInt(long, int)`, `getInt(long)`, `freeMemory` | `Arena` + `MemorySegment` + `ValueLayout` (`java.lang.foreign`) | Java 22+ (JEP 454) |
| `park`, `unpark` | `java.util.concurrent.locks.LockSupport` | Java 5+ |

**Ví dụ minh họa thay thế Off-Heap bằng FFM API (Java 22+):**
```java
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.ValueLayout;

try (Arena arena = Arena.ofConfined()) {
    // Cấp phát an toàn 100 byte off-heap; tự động giải phóng khi thoát try-with-resources
    MemorySegment segment = arena.allocate(100);
    segment.setAtIndex(ValueLayout.JAVA_INT, 0, 42);
    int value = segment.getAtIndex(ValueLayout.JAVA_INT, 0);
    System.out.println("Off-heap value: " + value);
} // Không lo quên freeMemory hay truy cập use-after-free
```

---

## 6. Interview Questions

**1. [Basic] Tại sao lớp `sun.misc.Unsafe` có phương thức tĩnh `getUnsafe()` nhưng code ứng dụng gọi trực tiếp lại bị ném `SecurityException`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết cơ bản về ranh giới bảo mật ClassLoader của JDK và mục đích ban đầu của lớp `Unsafe`.
- **Giải thích / Trả lời:** `sun.misc.Unsafe` được thiết kế dành riêng cho các lớp lõi của JDK (được tải bởi Bootstrap ClassLoader) thực hiện những thao tác cấp thấp không có kiểm tra an toàn bộ nhớ. Khi gọi `Unsafe.getUnsafe()`, phương thức này kiểm tra ClassLoader của lớp gọi hàm; nếu lớp đó thuộc ứng dụng (nạp bởi Application/System ClassLoader chứ không phải Bootstrap ClassLoader), nó lập tức ném `SecurityException` để ngăn mã thông thường thao tác trực tiếp lên địa chỉ bộ nhớ và làm crash JVM. Trong quá khứ, các thư viện buộc phải dùng Reflection đọc trường `private static final Unsafe theUnsafe` để vượt qua kiểm tra này.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng `getUnsafe()` bị chặn bởi `SecurityManager` (đã bị deprecated ở JDK 17 và vô hiệu hóa ở JDK 24 theo JEP 486) hoặc tưởng rằng thêm quyền hệ điều hành là gọi được trực tiếp.
- **Điểm cộng (Bonus / How to impress):** Nêu được cách Java 9 đóng gói `sun.misc.Unsafe` vào module riêng `jdk.unsupported` (bảo toàn khả năng chạy tạm thời cho các thư viện cũ) và xu hướng siết chặt dần qua JEP 471/498 thay vì mở rộng.

**2. [Intermediate] Phân tích sự khác biệt giữa `LockSupport.park()` / `unpark()` (xây dựng trên `Unsafe`) và `Object.wait()` / `notify()`. Tại sao hệ sinh thái `java.util.concurrent` chọn `park/unpark`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về cơ chế điều phối luồng ở tầng `java.util.concurrent` và các lỗi kinh điển của `wait/notify`.
- **Giải thích / Trả lời:** Thứ nhất, `wait()/notify()` bắt buộc luồng phải đang giữ Monitor Lock của đối tượng (nằm trong khối `synchronized`), trong khi `park()/unpark()` không yêu cầu monitor lock nên rất linh hoạt khi xây dựng các bộ khóa tùy biến như `ReentrantLock`. Thứ hai, `unpark(thread)` nhắm đích danh một luồng cụ thể, còn `notify()` chỉ đánh thức ngẫu nhiên một luồng trong wait set của monitor. Thứ ba và quan trọng nhất: `park/unpark` sử dụng cơ chế **giấy phép nhị phân (binary permit)**. Nếu `unpark(thread)` được gọi **trước** khi luồng đó gọi `park()`, giấy phép được giữ lại để lần `park()` tiếp theo tiêu thụ và chạy tiếp ngay lập tức; ngược lại, gọi `notify()` trước `wait()` sẽ làm mất tín hiệu vĩnh viễn (lost wakeup), khiến luồng chờ bị treo vô thời hạn.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng permit của `unpark` có thể cộng dồn nhiều lần như `Semaphore` (thực tế permit tối đa là 1: gọi `unpark` 3 lần liên tiếp vẫn chỉ giữ 1 permit), hoặc đề xuất lập trình viên gọi thẳng `Unsafe.park()` thay cho `LockSupport.park()`.
- **Điểm cộng (Bonus / How to impress):** Giải thích được khả năng phản hồi `Thread.interrupt()` của `LockSupport.park()` (khi bị interrupt, `park()` trả về ngay nhưng không ném `InterruptedException` và giữ nguyên cờ interrupt để lớp tầng trên tự xử lý) và cách `LockSupport.park(Object blocker)` hỗ trợ công cụ như `jstack` / JFR hiển thị đối tượng mà luồng đang chờ.

**3. [Deep] Dùng `Unsafe.allocateInstance(Class)` để bỏ qua constructor trong các thư viện deserialization mang lại rủi ro kỹ thuật gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự thấu hiểu về vòng đời khởi tạo đối tượng, tính bất biến và bất biến miền (domain invariants) trong JVM.
- **Giải thích / Trả lời:** Việc bỏ qua constructor bằng `allocateInstance` tạo ra ba rủi ro lớn: (1) mọi quy tắc kiểm tra hợp lệ (validation/invariant) trong constructor bị bỏ qua, các trường `final` và tham chiếu đối tượng không được gán giá trị khởi tạo bình thường mà mang giá trị mặc định (`0`, `false`, `null`), dễ dẫn đến `NullPointerException` hoặc sai lệch trạng thái nếu thư viện không ép ghi từng trường tiếp theo; (2) các tối ưu hóa dựa trên `final` field freeze của JMM có thể bị ảnh hưởng nếu không xuất bản đối tượng cẩn thận; (3) ứng dụng phụ thuộc vào API nội bộ không chuẩn dễ vỡ khi nâng cấp JDK. Do đó, ứng dụng nghiệp vụ thông thường tuyệt đối không nên dùng `allocateInstance`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói chung chung "vi phạm OOP" mà không chỉ rõ trạng thái bộ nhớ của trường `final`/tham chiếu bị bỏ qua khởi tạo và hệ lụy về JMM safe publication.
- **Điểm cộng (Bonus / How to impress):** Liên hệ được với **Java Records** (từ Java 16+): việc deserialize Record theo khuyến nghị của JDK không dùng `allocateInstance` mà đi qua **canonical constructor** chuẩn để đảm bảo tính bất biến và kiểm tra dữ liệu đầu vào ngay lúc khởi tạo; đồng thời nêu được một số thư viện cũ dùng `sun.reflect.ReflectionFactory` trong `jdk.unsupported` thay cho `Unsafe.allocateInstance`.

**4. [Deep] Tại sao JDK 23 (JEP 471) và JDK 24 (JEP 498) lại lộ trình hóa việc khai tử các phương thức memory-access của `sun.misc.Unsafe`? Các công cụ thay thế chuẩn mực hiện nay là gì?**
- **Mục đích của câu hỏi:** Đánh giá mức độ cập nhật kiến thức Java 21–24+ và sự hiểu biết về memory safety / evolution của OpenJDK.
- **Giải thích / Trả lời:** Các phương thức memory-access của `sun.misc.Unsafe` (tổng cộng 79 phương thức cho cả on-heap offset/CAS lẫn off-heap pointer) cho phép truy cập bộ nhớ không kiểm tra biên hay vòng đời, có thể làm crash JVM, rò rỉ bộ nhớ native hoặc phá hỏng tính toàn vẹn dữ liệu. Hơn nữa, việc phụ thuộc vào field offset thô cản trở các dự án lớn của OpenJDK như **Project Lilliput** (thu gọn Object Header) và **Project Valhalla** (thay đổi bố cục bộ nhớ của value objects). Sau khi cung cấp đủ hai giải pháp thay thế chuẩn có hiệu năng tương đương và an toàn — **`VarHandle` (Java 9, JEP 193)** cho truy cập/CAS trên Heap và **FFM API (`MemorySegment`/`Arena`, ổn định ở Java 22, JEP 454)** cho bộ nhớ Off-Heap — OpenJDK đã ban hành **JEP 471 (JDK 23)** để đánh dấu `@Deprecated(forRemoval = true)` cho các phương thức memory-access, và **JEP 498 (JDK 24)** để phát cảnh báo runtime mặc định khi ứng dụng hoặc thư viện bên thứ ba gọi các phương thức này, tiến tới vô hiệu hóa (`deny`) và xóa bỏ ở các bản JDK sau.
- **Sai lầm hay gặp (Điểm trừ):** Nhắc đến các tên API preview cũ như *"Foreign Linker API (Java 16)"* thay vì tên chuẩn đã ổn định là **Foreign Function & Memory (FFM) API (Java 22 — JEP 454)**, hoặc tưởng nhầm rằng toàn bộ lớp `sun.misc.Unsafe` (bao gồm cả JDK internal `jdk.internal.misc.Unsafe`) bị xóa khỏi OpenJDK.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ giữa `sun.misc.Unsafe` (API cũ lộ ra ở `jdk.unsupported` đang bị khai tử phần memory-access) và `jdk.internal.misc.Unsafe` (API nội bộ của `java.base` được đóng gói chặt chẽ), đồng thời nhắc được cờ **`--sun-misc-unsafe-memory-access=debug`** (JDK 24) để in stack trace tìm chính xác nơi đang gọi `Unsafe` trong cây dependency.

**5. [System Design] Hệ thống của bạn đang dùng một cache off-heap tự viết hoặc thư viện phụ thuộc vào `sun.misc.Unsafe` (cấp phát off-heap và CAS trên mảng) và chuẩn bị nâng cấp từ Java 17 lên Java 25 LTS. Bạn sẽ lập kế hoạch kiểm toán và di trú như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra năng lực giải quyết bài toán kỹ thuật thực tế khi nâng cấp JDK cho hệ thống hiệu năng cao mà vẫn đảm bảo tính ổn định và thông lượng.
- **Giải thích / Trả lời:** Kế hoạch di trú theo 4 bước:
  1. **Kiểm toán call sites:** Chạy bộ test/staging trên JDK 24+ với tham số **`--sun-misc-unsafe-memory-access=debug`** (hoặc `deny` trong test CI) để liệt kê toàn bộ mã tự viết và thư viện bên thứ ba (như Netty, Kryo, Chronicle, Kafka clients) còn gọi memory-access của `Unsafe`.
  2. **Nâng cấp thư viện nền tảng:** Cập nhật các thư viện như Netty (phiên bản hỗ trợ `VarHandle` / FFM / tùy chọn tắt Unsafe) hoặc các driver mới tương thích JDK 24/25.
  3. **Di trú mã tự viết:** Chuyển toàn bộ thao tác CAS, field offset và array offset trên Heap sang **`VarHandle`** và **`MethodHandles.arrayElementVarHandle(...)`** (từ Java 9+, JIT C2 biên dịch thành cùng chỉ thị CPU nên không suy giảm hiệu năng). Chuyển phần bộ nhớ Off-Heap sang **`java.lang.foreign.Arena`** và **`MemorySegment`** (Java 22+ FFM API), lựa chọn loại `Arena` phù hợp (`ofConfined` cho đơn luồng tốc độ cao nhất, `ofShared` cho đa luồng có cơ chế đóng an toàn).
  4. **Đo lường & đối chiếu (Benchmark):** Chạy **JMH** và load test so sánh thông lượng, độ trễ p99 và mức tiêu thụ off-heap trước/sau di trú để đảm bảo không phát sinh hồi quy hiệu năng (regression) từ kiểm tra biên hoặc vòng đời `Arena`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ trả lời "chặn cảnh báo bằng cờ `--sun-misc-unsafe-memory-access=allow` rồi bỏ đó" (đây chỉ là giải pháp tạm thời vì bản JDK sau sẽ chuyển sang `deny` và xóa bỏ), hoặc chuyển bộ nhớ Off-Heap lớn về lại Heap khiến GC pause tăng đột biến.
- **Điểm cộng (Bonus / How to impress):** Nêu được cách thiết kế vòng đời `Arena.ofShared()` cẩn thận (tránh gọi `arena.close()` khi vẫn còn luồng khác đang truy cập gây `IllegalStateException`, hoặc tận dụng `Arena.ofConfined()` theo mô hình thread-per-core / Netty EventLoop để bỏ qua chi phí đồng bộ hóa đa luồng khi đóng segment).

---

## 7. Exercises

- **Basic:** Tạo một lớp đơn giản có constructor `private` in ra thông báo `"Đã gọi constructor"` (hoặc ném ngoại lệ). Trên JDK 8–17 (hoặc có `--add-opens` nếu cần trên các bản kiểm thử), viết chương trình dùng Reflection lấy `theUnsafe` và gọi `unsafe.allocateInstance(MyClass.class)`. Quan sát kết quả để thấy đối tượng vẫn được tạo thành công trên Heap mà constructor không hề chạy, đồng thời kiểm tra giá trị của các trường bên trong đối tượng đó.
- **Implementation (Truyền thống vs Hiện đại):**
  1. *(Mục đích hiểu cơ chế cũ — lưu ý trên JDK 23/24+ sẽ xuất hiện cảnh báo deprecation/runtime của JEP 471/498):* Viết lớp `LegacyOffHeapCache` dùng `unsafe.allocateMemory(100)`, `unsafe.putInt(ptr + index * 4L, value)`, `unsafe.getInt(...)` và bắt buộc giải phóng bằng `unsafe.freeMemory(ptr)` trong khối `try-finally`.
  2. *(Thực hành chuẩn Java 22/25 LTS):* Viết lại thành lớp `ModernOffHeapCache` sử dụng **FFM API (`Arena` và `MemorySegment`)** kết hợp **`ValueLayout.JAVA_INT`**. Thử cố tình truy cập sai chỉ mục vượt quá 100 byte hoặc truy cập sau khi đóng `Arena` để quan sát JVM ngăn chặn lỗi tràn bộ nhớ và *use-after-free* bằng `IndexOutOfBoundsException` / `IllegalStateException` thay vì làm crash tiến trình như `Unsafe`.

---

## 8. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [190-Atomic-Classes.md](190-Atomic-Classes.md), [192-CAS.md](192-CAS.md), [194-VarHandle.md](194-VarHandle.md), [397-Foreign-Memory-API.md](../18-JVM-Native-Integration/397-Foreign-Memory-API.md).
- **Official JEPs & Javadocs:**
  - [JEP 193: Variable Handles (JDK 9)](https://openjdk.org/jeps/193)
  - [JEP 454: Foreign Function & Memory API (JDK 22)](https://openjdk.org/jeps/454)
  - [JEP 471: Deprecate the Memory-Access Methods in sun.misc.Unsafe for Removal (JDK 23)](https://openjdk.org/jeps/471)
  - [JEP 498: Warn upon Use of Memory-Access Methods in sun.misc.Unsafe (JDK 24)](https://openjdk.org/jeps/498)
  - [MemorySegment Javadoc (Java SE 22)](https://docs.oracle.com/en/java/javase/22/docs/api/java.base/java/lang/foreign/MemorySegment.html)
  - [VarHandle Javadoc (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/VarHandle.html)
