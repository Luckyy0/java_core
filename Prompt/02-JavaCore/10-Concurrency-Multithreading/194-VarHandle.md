```yaml
Difficulty: Extreme
Prerequisites:
  - 190-Atomic-Classes
  - 193-Unsafe
  - 195-Java-Memory-Model
  - 197-Memory-Barriers
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Thường gặp ở vị trí Senior/Staff/Library Engineer về Java 9+ Concurrency)
Production Importance: High (Nền tảng chính thức thay thế sun.misc.Unsafe cho thao tác bộ nhớ on-heap và memory barriers)
Java Version:
  - 9
  - 23
  - 24
```

# 194 - VarHandle trong Java (Bản bách khoa toàn thư)

## 1. Mục tiêu học tập (Learning objective)
Trong nhiều năm, `sun.misc.Unsafe` (Bài 193) cho phép các thư viện hiệu năng cao can thiệp trực tiếp vào bộ nhớ nhưng tiềm ẩn rủi ro mất an toàn và không được chuẩn hóa. Trong khi đó, các lớp bao bọc như `AtomicInteger` hoặc `AtomicReference` tạo thêm chi phí cấp phát đối tượng (object overhead) trên heap, còn `AtomicIntegerFieldUpdater` sử dụng Reflection với chi phí kiểm tra runtime cao hơn.

Từ Java 9 (JEP 193), **`java.lang.invoke.VarHandle`** được bổ sung làm API chuẩn, an toàn kiểu (type-safe) và được JIT tối ưu sâu. Kết thúc bài này, bạn sẽ nắm vững:
- Cách khởi tạo và sử dụng `VarHandle` cho trường đối tượng và phần tử mảng mà không tốn thêm bộ nhớ object wrapper.
- Bản chất chính xác của **4 chế độ truy cập bộ nhớ (Memory Access Modes)** trong Java Memory Model 9+ (`Plain`, `Opaque`, `Release/Acquire`, `Volatile`) gắn với memory barriers và giao thức cache coherence (MESI/MOESI).
- Cách dùng các static memory fence (`VarHandle.fullFence()`, `acquireFence()`, `releaseFence()`).
- Lộ trình thay thế `sun.misc.Unsafe` theo **JEP 471 (JDK 23)** và **JEP 498 (JDK 24)** bằng bộ đôi `VarHandle` (on-heap) và `MemorySegment` (off-heap).

## 2. Khái niệm cốt lõi và cách khởi tạo VarHandle

`VarHandle` là một tham chiếu định kiểu mạnh (strongly typed reference) tới một biến hoặc một họ các biến có cùng kiểu dữ liệu: trường instance, trường `static`, phần tử mảng, hoặc các byte/vùng nhớ off-heap thông qua `ByteBuffer` hay `MemorySegment`. Một khi đã lấy được `VarHandle` (thường lưu dưới dạng `private static final`), bạn có thể thực hiện đọc/ghi ở nhiều chế độ bộ nhớ khác nhau hoặc gọi thao tác nguyên tử (CAS, `getAndAdd`) ngay cả khi trường gốc **không** khai báo `volatile`.

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class UserScore {
    // Trường thông thường, không cần bọc trong AtomicInteger
    public int score = 0;

    private static final VarHandle SCORE_HANDLE;

    static {
        try {
            // Tra cứu VarHandle tại thời điểm nạp lớp
            SCORE_HANDLE = MethodHandles.lookup()
                    .findVarHandle(UserScore.class, "score", int.class);
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public boolean tryUpdateScore(int expected, int next) {
        return SCORE_HANDLE.compareAndSet(this, expected, next);
    }
}
```

> [!NOTE]
> Nếu trường là `private` nằm ở một lớp khác (trong cùng module hoặc được mở quyền truy cập module), bạn cần dùng `MethodHandles.privateLookupIn(TargetClass.class, MethodHandles.lookup())`. Với mảng, dùng `MethodHandles.arrayElementVarHandle(int[].class)`.

---

## 3. Bốn chế độ truy cập bộ nhớ (Memory access modes)

`VarHandle` cho phép lập trình viên kiểm soát chính xác mức độ ràng buộc thứ tự lệnh và tính hiển thị dữ liệu theo chuẩn Java Memory Model từ Java 9 trở đi, thay vì chỉ có hai lựa chọn cực đoan là biến thường hoặc `volatile`:

### 1. Plain mode (Truy cập thông thường)
- **Phương thức:** `get(...)`, `set(...)`.
- **Ngữ nghĩa:** Tương đương với thao tác đọc/ghi trường thông thường trong Java (`user.score = 10`). Trình biên dịch JIT và CPU có quyền tự do sắp xếp lại thứ tự lệnh (reordering) hoặc giữ giá trị trong thanh ghi CPU (ví dụ tối ưu loại bỏ việc đọc lại trong vòng lặp). Không đảm bảo tính nguyên tử theo bit đối với biến 64-bit (`long`, `double`) trên mọi nền tảng theo JLS §17.7 (có thể xảy ra word tearing) và không tạo ra quan hệ *happens-before* giữa các luồng.

### 2. Opaque mode (Truy cập mờ — nguyên tử theo biến đơn lẻ)
- **Phương thức:** `getOpaque(...)`, `setOpaque(...)`.
- **Ngữ nghĩa:** Có hai bảo đảm quan trọng:
  1. **Bitwise atomicity (nguyên tử theo bit):** Không bao giờ xảy ra xé bit (word tearing), kể cả với `long` và `double`.
  2. **Program-order coherence trên cùng một biến:** Các thao tác `Opaque` trên **cùng một biến** trong một luồng không bị đảo thứ tự với nhau và JIT không được phép đưa thao tác đọc ra ngoài vòng lặp (hoisting). Nhờ sự nhất quán cache phần cứng (cache coherence), dữ liệu ghi bằng `setOpaque` cuối cùng sẽ được luồng khác đọc thấy qua `getOpaque`.
- **Giới hạn quan trọng:** `Opaque` **không cung cấp bảo đảm thứ tự giữa các luồng (inter-thread ordering) đối với các biến khác**. Trình biên dịch và CPU vẫn có thể đảo thứ tự các lệnh đọc/ghi trên những biến xung quanh vượt qua lệnh `getOpaque`/`setOpaque`. Rất phù hợp cho spin-loop kiểm tra cờ dừng đơn độc hoặc bộ đếm thống kê không đòi hỏi đồng bộ với dữ liệu khác.

### 3. Release / Acquire mode (Đồng bộ một chiều)
- **Phương thức:** `setRelease(...)` (ghi), `getAcquire(...)` (đọc).
- **Ngữ nghĩa:** Thiết lập quan hệ *happens-before* một chiều từ luồng ghi (`setRelease`) sang luồng đọc (`getAcquire`) nếu `getAcquire` đọc được đúng giá trị mà `setRelease` vừa ghi:
  - **`setRelease`:** Bảo đảm toàn bộ các thao tác đọc và ghi **trước đó** trong mã nguồn đều hoàn tất và hiển thị trước khi giá trị mới được công bố (ngăn `LoadStore` và `StoreStore` reordering xuống sau lệnh ghi). Không ngăn các lệnh phía sau trượt lên trước nó.
  - **`getAcquire`:** Bảo đảm toàn bộ các thao tác đọc và ghi **phía sau** trong mã nguồn chỉ thực thi sau khi đọc xong giá trị này (ngăn `LoadLoad` và `LoadStore` reordering lên trước lệnh đọc).
- **Ưu điểm hiệu năng:** Tránh được rào cản đắt đỏ `StoreLoad` vốn bắt buộc ở `volatile`. Đây là mô hình chuẩn mực cho cấu trúc producer-consumer một chiều, lock-free ring buffer (như LMAX Disruptor) hoặc công bố đối tượng an toàn (safe publication).

### 4. Volatile mode (Tuần tự nhất quán — Sequential consistency)
- **Phương thức:** `getVolatile(...)`, `setVolatile(...)`.
- **Ngữ nghĩa:** Cung cấp độ an toàn cao nhất, tương đương hoàn toàn với từ khóa `volatile` trong Java. Ngoài tính năng của `Release/Acquire`, chế độ `Volatile` đảm bảo tính thứ tự toàn cục (total order) giữa tất cả các truy cập `volatile` thông qua rào cản **`StoreLoad`** (như lệnh `mfence` hoặc `lock addl` trên x86-64, `dmb ish` trên ARM64).
- **Làm rõ cơ chế phần cứng:** Một hiểu lầm phổ biến là cho rằng `volatile` hoặc `setVolatile` "ép CPU flush toàn bộ L1/L2 cache xuống RAM chính". Thực tế trên vi xử lý đa nhân hiện đại, CPU **không** đẩy dữ liệu xuống DRAM chậm chạp ở mỗi lần ghi volatile; thay vào đó, rào cản bộ nhớ (`StoreLoad`) buộc CPU xả hàng đợi ghi cục bộ (**Store Buffer**) ra hệ thống cache có gắn kết và phối hợp với **giao thức nhất quán cache (Cache Coherence Protocol như MESI / MOESI)** để vô hiệu hóa (invalidate) hoặc cập nhật cache line tương ứng trên các nhân CPU khác.

### Bảng tổng hợp 4 chế độ truy cập

| Chế độ | Bitwise Atomic (`long`/`double`) | Cấm hoisting & giữ thứ tự trên cùng biến | Thứ tự với biến khác (Memory Barriers) | Chi phí điển hình |
| :--- | :---: | :---: | :--- | :--- |
| **`Plain`** | Không đảm bảo (64-bit) | Không | Không có rào cản | Thấp nhất |
| **`Opaque`** | Có | Có | Không có rào cản giữa các biến khác nhau | Rất thấp |
| **`Release/Acquire`** | Có | Có | `LoadStore` + `StoreStore` (`Release`); `LoadLoad` + `LoadStore` (`Acquire`) | Trung bình (tránh `StoreLoad`) |
| **`Volatile`** | Có | Có | Đầy đủ (`LoadLoad`, `LoadStore`, `StoreStore`, **`StoreLoad`**) | Cao nhất |

---

## 4. Thao tác nguyên tử, Memory Fences và lộ trình thay thế `sun.misc.Unsafe`

### 4.1. Thao tác nguyên tử không tốn object overhead
`VarHandle` cung cấp đầy đủ các phép toán RMW (Read-Modify-Write) trực tiếp trên trường nguyên thủy hoặc tham chiếu:
- **Compare-And-Set (CAS):** `compareAndSet` (ngữ nghĩa `volatile`), `weakCompareAndSetPlain`, `weakCompareAndSetAcquire`, `weakCompareAndSetRelease`, `compareAndExchange` (trả về witness value cũ thay vì chỉ `boolean`).
- **Số học và bit nguyên tử:** `getAndAdd`, `getAndSet`, `getAndBitwiseOr`, `getAndBitwiseAnd`, `getAndBitwiseXor` (cùng các biến thể `Acquire`/`Release`).

```java
// Kiểm tra nếu score == 10 thì cập nhật thành 11 một cách nguyên tử
boolean updated = SCORE_HANDLE.compareAndSet(userObj, 10, 11);

// Cộng thêm 5 và nhận lại giá trị cũ (ngữ nghĩa volatile)
int oldScore = (int) SCORE_HANDLE.getAndAdd(userObj, 5);
```

**Lợi ích về dấu chân bộ nhớ (Memory Footprint):** Một trường `int` chỉ tốn 4 bytes ngay bên trong đối tượng chủ. Nếu dùng `AtomicInteger`, mỗi thực thể phải cấp phát thêm một object riêng trên heap (tốn thêm ~12–16 bytes object header + alignment padding + 4 bytes tham chiếu). Với cấu trúc dữ liệu hàng triệu node như `ConcurrentHashMap` hay thư viện J.U.C, `VarHandle` giảm mạnh áp lực RAM và Garbage Collector.

### 4.2. Static Memory Fences (`fullFence`, `acquireFence`, `releaseFence`)
Ngoài việc gắn memory access mode vào từng lệnh đọc/ghi biến, lớp `VarHandle` cung cấp các phương thức tĩnh chèn rào cản bộ nhớ độc lập (standalone fences), tách rời thao tác đọc/ghi biến khỏi rào cản phần cứng:

- **`VarHandle.fullFence()`:** Màng chắn đầy đủ (`LoadLoad`, `LoadStore`, `StoreStore`, `StoreLoad`). Ngăn mọi lệnh đọc và ghi phía trước rào cản bị đảo xuống sau nó, và ngược lại.
- **`VarHandle.acquireFence()`:** Ngăn các lệnh đọc phía trước rào cản bị đảo xuống sau các lệnh đọc/ghi phía sau nó (`LoadLoad` + `LoadStore`). Hữu ích khi bạn đọc trạng thái ở chế độ `Plain`/`Opaque` rồi **chỉ chèn rào cản acquire ở nhánh điều kiện cần thiết** (giống cơ chế kiểm tra optimistic stamp trong `StampedLock`).
- **`VarHandle.releaseFence()`:** Ngăn các lệnh đọc/ghi phía trước rào cản bị đảo xuống sau các lệnh ghi phía sau nó (`LoadStore` + `StoreStore`). Thường dùng trước khi công bố đối tượng theo mô hình tùy biến.
- Ngoài ra JDK còn cung cấp hai rào cản tinh hơn là `VarHandle.loadLoadFence()` và `VarHandle.storeStoreFence()`.

```java
// Ví dụ mẫu: đọc giá trị trước, chỉ kích hoạt acquireFence() khi cần xác thực
int data = (int) DATA_HANDLE.getOpaque(node);
VarHandle.acquireFence();
// Đảm bảo mọi đọc phía trên hoàn tất trước khi kiểm tra version/stamp ở dưới
if ((int) VERSION_HANDLE.getOpaque(node) == expectedVersion) {
    process(data);
}
```

### 4.3. Lộ trình loại bỏ `sun.misc.Unsafe`: JEP 471 (JDK 23) và JEP 498 (JDK 24)
Trong nhiều năm, các thư viện như Netty, Chronicle hay Agrona phụ thuộc vào `sun.misc.Unsafe` cho hai việc: thao tác CAS/truy cập bộ nhớ trên heap và quản lý bộ nhớ ngoài heap (off-heap). Oracle đang thực hiện lộ trình chính thức chấm dứt sự phụ thuộc này:

1. **JDK 22 (JEP 454 — Foreign Function & Memory API):** Hoàn thiện và chính thức hóa `MemorySegment` và `Arena` trong gói `java.lang.foreign`, thay thế an toàn cho việc cấp phát/giải phóng và đọc ghi bộ nhớ off-heap của `Unsafe` (tránh lỗi crash JVM do dangling pointer hoặc tràn biên).
2. **JDK 23 (JEP 471 — Deprecate the Memory-Access Methods in `sun.misc.Unsafe` for Removal):** Chính thức đánh dấu `@Deprecated(forRemoval = true)` hàng loạt phương thức truy cập bộ nhớ của `Unsafe` (như `getInt`, `putInt`, `compareAndSwapInt`, `objectFieldOffset`, `allocateMemory`, `freeMemory`).
3. **JDK 24 (JEP 498 — Warn upon Use of Memory-Access Methods in `sun.misc.Unsafe`):** Khi ứng dụng gọi các phương thức truy cập bộ nhớ đã bị deprecated của `Unsafe` lần đầu tiên tại runtime, JVM sẽ mặc định phát cảnh báo (có thể kiểm soát qua cờ `--sun-misc-unsafe-memory-access=allow|warn|debug|deny`), tiến tới chặn hoàn toàn và gỡ bỏ trong các bản JDK tương lai.

| Tác vụ cũ dùng `sun.misc.Unsafe` | Giải pháp chuẩn thay thế trong Java hiện đại |
| :--- | :--- |
| CAS, `volatile` / `ordered` read-write trên field hoặc mảng on-heap | **`java.lang.invoke.VarHandle`** (JDK 9+) |
| Cấp phát, giải phóng và đọc/ghi bộ nhớ off-heap (`allocateMemory`, `putLong`) | **`java.lang.foreign.MemorySegment` + `Arena`** (FFM API, JDK 22 JEP 454) |
| Truy cập off-heap kèm ngữ nghĩa atomic/memory order trên buffer | **`MemorySegment.asByteBuffer()` hoặc `ValueLayout` + `VarHandle`** từ `ValueLayout.varHandle()` |

---

## 5. Câu hỏi phỏng vấn (Interview questions)

**1. [Basic] Hãy phân biệt 4 chế độ truy cập bộ nhớ của `VarHandle` (Plain, Opaque, Release/Acquire, Volatile). Khi nào nên chọn `Opaque` hoặc `Release/Acquire` thay cho `Volatile`?**
- **Mục đích của câu hỏi:** Kiểm tra sự nắm vững kiến thức JMM 9+ và khả năng chọn rào cản bộ nhớ tối ưu theo bài toán.
- **Giải thích / Trả lời:** `Plain` tương đương biến thường (không đảm bảo thứ tự hay tính hiển thị đa luồng). `Opaque` đảm bảo nguyên tử theo bit (không xé bit `long`/`double`), giữ thứ tự chương trình trên cùng một biến và chống tối ưu hoisting khỏi vòng lặp, nhưng không đảm bảo thứ tự với các biến khác. `Release/Acquire` (`setRelease` / `getAcquire`) thiết lập quan hệ *happens-before* một chiều giữa luồng ghi và luồng đọc mà không tốn rào cản `StoreLoad`. `Volatile` là mạnh nhất, cung cấp tuần tự nhất quán toàn cục tương đương từ khóa `volatile`. Nên dùng `Opaque` cho vòng lặp spin-loop kiểm tra một biến cờ độc lập hoặc bộ đếm thống kê; dùng `Release/Acquire` cho mô hình single-producer/single-consumer (ví dụ cập nhật dữ liệu rồi bật cờ công bố).
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `Opaque` đảm bảo tính hiển thị ngay lập tức cho mọi biến ghi trước đó, hoặc nhầm lẫn rằng `setRelease` và `getAcquire` đảm bảo thứ tự toàn cục giữa hai cặp biến độc lập trên nhiều luồng (chỉ `Volatile` làm được nhờ `StoreLoad`).
- **Điểm cộng (Bonus / How to impress):** Chỉ ra sự khác biệt thực tế ở tầng CPU: trên x86-64, `getAcquire` và `setRelease` gần như không cần lệnh barrier phần cứng đắt tiền (chỉ cần compiler barrier ngăn JIT đảo lệnh vì kiến trúc TSO của x86 vốn giữ thứ tự này sẵn), trong khi `setVolatile` phải chèn lệnh khóa bus/fence tốn kém cho `StoreLoad`.

**2. [Deep] Tại sao các thư viện lõi trong JDK 9+ (như `ConcurrentHashMap`, `ForkJoinPool`, `StampedLock`) chuyển sang dùng trường nguyên thủy kết hợp `VarHandle` thay vì `AtomicInteger` hay `AtomicIntegerFieldUpdater`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về Memory Footprint, GC pressure và cơ chế biên dịch JIT.
- **Giải thích / Trả lời:** So với `AtomicInteger`, dùng trường `int` + một `static final VarHandle` loại bỏ hoàn toàn chi phí cấp phát đối tượng bao bọc (mỗi `AtomicInteger` tốn thêm ~16 bytes header/padding và 1 reference), giúp giảm mạnh tiêu thụ RAM và giảm tải cho Garbage Collector khi cấu trúc dữ liệu chứa hàng triệu node. So với `AtomicIntegerFieldUpdater`, `VarHandle` sử dụng cơ chế `MethodHandles` và polymorphic signature (`@PolymorphicSignature`) gắn với JIT compiler nên cho phép nội tuyến (inlining) trực tiếp thành mã máy gốc, tránh chi phí boxing, kiểm tra reflection lặp đi lặp lại và hỗ trợ đa dạng chế độ truy cập (`Opaque`, `Release/Acquire`, `weakCompareAndSet`).
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói `VarHandle` nhanh hơn mà không phân biệt được hai đối tượng so sánh: `Atomic*` bị thua về bộ nhớ (memory overhead) còn `*FieldUpdater` bị thua về linh hoạt access mode và chi phí kiểm tra lớp/reflection.
- **Điểm cộng (Bonus / How to impress):** Giải thích thêm rằng chính các lớp `AtomicInteger` / `AtomicReference` từ Java 9 cũng được viết lại bên trong để bỏ `sun.misc.Unsafe` (hoặc `jdk.internal.misc.Unsafe`) sang dùng `VarHandle` cho các phương thức `getAcquire`/`setRelease`/`getOpaque`/`setOpaque`.

**3. [Deep] Tại sao nói "`setVolatile` ép CPU flush dữ liệu từ L1/L2 Cache xuống RAM chính" là chưa chính xác? Cơ chế thực sự của Memory Barriers và `VarHandle.acquireFence()`/`releaseFence()`/`fullFence()` diễn ra ra sao?**
- **Mục đích của câu hỏi:** Phân loại ứng viên hiểu sâu kiến trúc phần cứng CPU (Cache Coherence, Store Buffer) với người chỉ học lý thuyết bề mặt.
- **Giải thích / Trả lời:** Nếu mỗi lần đọc/ghi `volatile` phải đi thẳng xuống RAM chính (vốn mất hàng trăm chu kỳ CPU), hiệu năng đa luồng sẽ sụp đổ. Trên thực tế, các lõi CPU giao tiếp qua hệ thống cache gắn kết dựa trên giao thức nhất quán cache (Cache Coherence Protocols như **MESI** hoặc **MOESI**). Khi thực hiện `setVolatile` hoặc `VarHandle.fullFence()`, rào cản `StoreLoad` buộc lõi CPU đẩy các bản ghi đang nằm chờ trong **Store Buffer** ra L1/L2 cache theo đúng thứ tự và phát tín hiệu vô hiệu hóa (invalidate) cache line tới các lõi khác, đồng thời xử lý xong Invalidation Queue khi đọc. Các static fence như `acquireFence()` hay `releaseFence()` hữu ích khi muốn tách rời thao tác đọc/ghi biến khỏi vị trí đặt rào cản (ví dụ chỉ đặt fence trên một nhánh điều kiện ít xảy ra).
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định `volatile` tắt hoàn toàn CPU cache hoặc buộc CPU truy cập thẳng DRAM bỏ qua L1/L2 cache.
- **Điểm cộng (Bonus / How to impress):** Giải thích được mẫu thiết kế optimistic read (như `StampedLock.validate()`): đọc các trường dữ liệu ở chế độ `Plain`/`Opaque`, gọi `VarHandle.loadLoadFence()` / `acquireFence()`, rồi mới kiểm tra lại biến `stamp` xem dữ liệu có bị sửa xen ngang trong lúc đọc hay không.

**4. [System Design] Khi thiết kế một thư viện nội bộ cần truy cập trường `private` của đối tượng khác bằng `VarHandle` thay cho Reflection (`Field.get`/`set`), cơ chế kiểm tra quyền truy cập và tối ưu hiệu năng khác nhau như thế nào?**
- **Mục đích của câu hỏi:** Đánh giá khả năng áp dụng `MethodHandles.Lookup` đúng chuẩn an toàn module (JPMS) và hiểu rõ lợi thế JIT của `java.lang.invoke`.
- **Giải thích / Trả lời:** `Field.setAccessible(true)` của Reflection truyền thống thực hiện kiểm tra quyền truy cập ở mỗi lần gọi (hoặc phụ thuộc vào cơ chế generated accessor) và gặp hiện tượng boxing/unboxing nếu thao tác qua `Object`. Với `VarHandle`, toàn bộ kiểm tra quyền truy cập (`Access checking`) diễn ra **một lần duy nhất lúc tra cứu** qua `MethodHandles.lookup()` hoặc `MethodHandles.privateLookupIn()` (khi được phép trong cùng module hoặc qua `--add-opens`). Khi runtime gọi `VH.get(obj)` hoặc `VH.set(obj, val)` thông qua `static final VarHandle`, phương thức có chữ ký đa hình (`@PolymorphicSignature`) không ép kiểu sang `Object` (zero boxing với kiểu nguyên thủy) và được JIT biên dịch nội tuyến ngang với truy cập biến trực tiếp.
- **Sai lầm hay gặp (Điểm trừ):** Lưu `VarHandle` trong biến non-final hoặc biến local thay vì `static final`, khiến JIT không thể coi đó là hằng số để tối ưu hóa inlining; hoặc truyền sai kiểu tham số chính xác (ví dụ truyền `Integer` thay vì `int` khiến JVM phát sinh ép kiểu/boxing ngoài ý muốn).
- **Điểm cộng (Bonus / How to impress):** Nhấn mạnh quy tắc bắt buộc khai báo `VarHandle` là `static final` để JIT constant-fold toàn bộ call site, và phân biệt phương thức `MethodHandles.lookup()` (chỉ thấy thành viên cùng nest/class) với `privateLookupIn()` (truy cập giữa các class với điều kiện module cho phép).

**5. [System Design] Trước lộ trình loại bỏ quyền truy cập bộ nhớ của `sun.misc.Unsafe` theo JEP 471 (JDK 23) và JEP 498 (JDK 24), bạn thiết kế kế hoạch nâng cấp (migration) một thư viện hiệu năng cao đang dùng `Unsafe` như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng cập nhật kiến trúc hệ thống Java hiện đại (JDK 21–25) và tránh nợ kỹ thuật khi nâng cấp phiên bản LTS.
- **Giải thích / Trả lời:** Quá trình migrate cần tách làm hai nhóm mục đích sử dụng `Unsafe`:
  1. **Thao tác on-heap (CAS trên trường đối tượng, truy cập phần tử mảng theo access mode):** Chuyển toàn bộ từ `Unsafe.objectFieldOffset` + `compareAndSwap*` sang `java.lang.invoke.VarHandle` (tạo bằng `MethodHandles.lookup()` và `arrayElementVarHandle`).
  2. **Quản lý bộ nhớ off-heap (cấp phát, giải phóng, đọc ghi con trỏ raw):** Chuyển từ `Unsafe.allocateMemory`/`putLong`/`freeMemory` sang **`MemorySegment`** và **`Arena`** thuộc Foreign Function & Memory API (FFM API, hoàn thiện ở JDK 22 JEP 454). Nếu cần thao tác nguyên tử hoặc access mode đặc thù trên vùng nhớ `MemorySegment`, lấy `VarHandle` trực tiếp từ `ValueLayout.varHandle()` kết hợp `MemorySegment`.
  Trong giai đoạn chuyển tiếp lên JDK 24+, có thể chạy thử nghiệm với cờ `--sun-misc-unsafe-memory-access=debug` để truy vết toàn bộ call site còn sót lại của `Unsafe` trong cả mã nguồn nội bộ lẫn thư viện bên thứ ba.
- **Sai lầm hay gặp (Điểm trừ):** Cố gắng tìm cách hack reflection hoặc dùng tham số JVM để mở khóa `Unsafe` vĩnh viễn mà không có kế hoạch migrate, hoặc cố dùng `VarHandle` để tự quản lý con trỏ off-heap thô thay cho `MemorySegment`.
- **Điểm cộng (Bonus / How to impress):** Phân tích được ưu điểm an toàn của `Arena` (`confined` vs `shared` vs `auto`) giúp chống lỗi use-after-free và buffer overflow mà `Unsafe.freeMemory()` không hề bảo vệ, đồng thời đảm bảo zero-overhead khi JIT tối ưu vòng đời `MemorySegment`.

---

## 6. Bài tập thực hành (Exercises)

- **Basic:** Tạo lớp `CounterNode` có biến thông thường `int val = 0`. Khai báo một `static final VarHandle` ánh xạ tới `val` qua `MethodHandles.lookup()`. Khởi tạo 10 thread cùng thực hiện vòng lặp `compareAndSet` để tăng `val` lên 1.000 lần cho mỗi thread (tổng kỳ vọng 10.000). Sau khi join toàn bộ thread, đọc kết quả bằng `getVolatile` để kiểm chứng không xảy ra data race.
- **Implementation:** Viết chương trình minh họa mô hình công bố dữ liệu không khóa Single-Producer / Single-Consumer bằng `MethodHandles.arrayElementVarHandle(int[].class)` với mảng `int[] buffer = new int[2]`: Thread Producer ghi payload `buffer[0] = 42` (bằng `set` thường), sau đó bật cờ `buffer[1] = 1` bằng `setRelease`. Thread Consumer lặp kiểm tra `getAcquire` trên `buffer[1]` cho đến khi thấy `1`, rồi mới đọc `buffer[0]`. Giải thích vì sao Consumer luôn đảm bảo đọc được `42` nhờ quan hệ *happens-before* giữa `setRelease` và `getAcquire`.
- **Advanced (Memory fences):** Xây dựng một cấu trúc giữ tọa độ `(x, y)` kèm biến `version` theo mô hình optimistic read: Producer tăng `version` thành số lẻ bằng `setRelease` trước khi sửa `(x, y)` và tăng thành số chẵn bằng `setRelease` sau khi sửa xong. Consumer đọc `version` đầu bằng `getAcquire`, đọc `(x, y)` bằng `get`, gọi `VarHandle.acquireFence()`, rồi đọc lại `version` bằng `getOpaque` để kiểm chứng tính nhất quán.

---

## 7. Tài liệu tham khảo (References & cross references)
- **See also:** [193-Unsafe.md](193-Unsafe.md), [190-Atomic-Classes.md](190-Atomic-Classes.md), [192-CAS.md](192-CAS.md).
- **Prerequisites:** [195-Java-Memory-Model.md](195-Java-Memory-Model.md), [197-Memory-Barriers.md](197-Memory-Barriers.md).
- **Official documentation:** [VarHandle API (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/VarHandle.html), [MemorySegment API (Oracle JDK 22+)](https://docs.oracle.com/en/java/javase/22/docs/api/java.base/java/lang/foreign/MemorySegment.html).
- **Specifications & JEPs:** JEP 193 (Variable Handles, JDK 9); JEP 454 (Foreign Function & Memory API, JDK 22); JEP 471 (Deprecate the Memory-Access Methods in `sun.misc.Unsafe` for Removal, JDK 23); JEP 498 (Warn upon Use of Memory-Access Methods in `sun.misc.Unsafe`, JDK 24); Doug Lea — *Using JDK 9 Memory Order Modes*.
