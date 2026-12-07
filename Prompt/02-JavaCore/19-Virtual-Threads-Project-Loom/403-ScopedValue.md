```yaml
Difficulty: Hard
Prerequisites:
  - 199-ThreadLocal
  - 400-Virtual-Threads
  - 402-Structured-Concurrency
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium–High (Thay thế ThreadLocal trong kỷ nguyên Java 21–25 LTS)
Production Importance: High (Truyền ngữ cảnh an toàn, bất biến và zero-copy cho Virtual Threads)
Java Version:
  - Java 21 LTS (Preview - JEP 446, cần --enable-preview)
  - Java 25 LTS (Chính thức / Final - JEP 506, không cần --enable-preview)
```

# 403 - Scoped Values (Thay thế hiện đại cho ThreadLocal)

## 1. Learning Objective (Mục tiêu học tập)

Trong hơn 20 năm, `ThreadLocal` là công cụ mặc định để truyền ngữ cảnh ngầm (implicit context) như thông tin đăng nhập, Tenant ID, hay Transaction Context xuống các tầng Service/Repository mà không phải thêm tham số vào mọi hàm. Tuy nhiên, `ThreadLocal` tồn tại 3 hạn chế cố hữu càng lộ rõ khi kết hợp với hàng triệu **Virtual Threads**:
1. **Khả năng bị thay đổi tự do (Unconstrained Mutability):** Bất kỳ hàm con nào đều có thể gọi `set()` ghi đè dữ liệu của hàm gọi.
2. **Vòng đời không ràng buộc (Unbounded Lifetime):** Nếu quên gọi `remove()` trên ThreadPool, dữ liệu rò rỉ bộ nhớ (OOM) hoặc rò rỉ bảo mật sang request kế tiếp.
3. **Chi phí sao chép khi kế thừa (`InheritableThreadLocal`):** Sao chép bảng map sang từng luồng con gây tốn RAM và CPU nếu tạo số lượng lớn Virtual Threads.

**Scoped Values (`java.lang.ScopedValue`)** được giới thiệu Preview từ JDK 20/21 (JEP 446) và **chính thức phát hành hoàn chỉnh (Final) ở Java 25 LTS (JEP 506)** — cung cấp cơ chế truyền ngữ cảnh **bất biến một chiều, tự động thu hồi theo phạm vi khối lệnh và chia sẻ zero-copy** cho Structured Concurrency.

---

## 2. Cách sử dụng `ScopedValue` trong Java

API của `ScopedValue` xoay quanh mẫu `ScopedValue.where(KEY, value).run(...)` hoặc `.call(...)`:

```java
import java.lang.ScopedValue;

public class SecurityContext {
    // 1. Khai báo tĩnh bằng newInstance()
    public static final ScopedValue<String> CURRENT_USER = ScopedValue.newInstance();
    public static final ScopedValue<String> TENANT_ID = ScopedValue.newInstance();

    public String handleRequest(String user, String tenant) throws Exception {
        // 2. Gắn giá trị một chiều (chaining nhiều ScopedValue) trong phạm vi động của call()
        return ScopedValue.where(CURRENT_USER, user)
                .where(TENANT_ID, tenant)
                .call(() -> processOrder());
        // 3. Ra khỏi .call(), CURRENT_USER và TENANT_ID tự động hết hiệu lực (unbound). Không cần remove()!
    }

    private String processOrder() {
        // 4. Kiểm tra và đọc giá trị an toàn
        String user = CURRENT_USER.orElse("GUEST");
        if (TENANT_ID.isBound()) {
            return "Xử lý đơn hàng cho " + user + " tại tenant " + TENANT_ID.get();
        }
        throw new IllegalStateException("Thiếu Tenant ID");
    }
}
```

### Các phương thức tra cứu chính trên `ScopedValue<T>`
- **`get()`:** Trả về giá trị đang gắn với scope hiện tại; ném `NoSuchElementException` nếu chưa được bind.
- **`isBound()`:** Trả về `true` nếu hiện đang nằm trong phạm vi một binding của `ScopedValue` này.
- **`orElse(T other)`:** Trả về giá trị nếu đang bound, ngược lại trả về `other` (lưu ý `ScopedValue` có thể bind trực tiếp cả giá trị `null` nên `isBound()` vẫn là `true` khi bind `null`!).
- **`orElseThrow(Supplier<? extends X> exceptionSupplier)`:** Ném ngoại lệ tùy chọn nếu chưa được bound.

*(Lưu ý về phiên bản: trên Java 21–24, dùng `ScopedValue` cần cờ `--enable-preview`; từ **Java 25 LTS (JEP 506)**, `ScopedValue` là API chuẩn chính thức, dùng trực tiếp không cần `--enable-preview`. Cũng lưu ý phương thức `.call(...)` từ JDK 25 nhận `CallableOp<R, X>` giúp truyền checked exception gốc ra ngoài sạch sẽ hơn).*

---

## 3. Ba ưu điểm cốt lõi của `ScopedValue`

1. **Dòng dữ liệu bất biến một chiều (One-way Immutable Data Flow):** `ScopedValue` không có hàm `set()`. Một khi đã bind qua `where(...)`, các hàm con bên dưới chỉ có quyền đọc, không thể âm thầm sửa đổi context của caller.
2. **Vòng đời gắn chặt với khối thực thi (Bounded Lexical/Dynamic Scope):** Binding chỉ có hiệu lực trong suốt thời gian chạy của lambda truyền vào `.run()` hoặc `.call()`. Khi thoát ra (kể cả khi ném ngoại lệ), JVM tự động khôi phục trạng thái trước đó — triệt tiêu hoàn toàn nguy cơ quên `.remove()`.
3. **Chia sẻ Zero-Copy trong `StructuredTaskScope`:** Khi mở một `StructuredTaskScope` (Bài 402) bên trong `ScopedValue.where(...)`, tất cả các luồng con được tạo qua `scope.fork(...)` tự động đọc chung bản tham chiếu từ luồng cha **mà không phải copy bất kỳ bảng map nào**, tối ưu RAM và CPU cho hàng trăm nghìn Virtual Threads.

---

## 4. Re-binding (Ghi đè tạm thời trong phạm vi con)

Dù không có `.set()`, bạn vẫn có thể thay đổi tạm thời giá trị cho một nhánh thực thi con bằng cách lồng `ScopedValue.where(...)` (tương tự biến cục bộ che khuất - shadowing):

```java
ScopedValue.where(CURRENT_USER, "admin").run(() -> {
    System.out.println(CURRENT_USER.get()); // "admin"

    // Chạy một thao tác nội bộ với ngữ cảnh tạm thời là "system-audit"
    ScopedValue.where(CURRENT_USER, "system-audit").run(() -> {
        System.out.println(CURRENT_USER.get()); // "system-audit"
    });

    // Thoát khỏi khối trong: tự động quay về "admin"!
    System.out.println(CURRENT_USER.get()); // "admin"
});
```

---

## 5. So sánh `ThreadLocal` vs `ScopedValue`

| Tiêu chí | `ThreadLocal<T>` | `ScopedValue<T>` (Final Java 25 LTS) |
| :--- | :--- | :--- |
| **Tính thay đổi** | Mutable (`set()` ở bất kỳ đâu) | **Immutable** (chỉ re-bind bằng `where()` lồng nhau) |
| **Quản lý giải phóng** | Thủ công qua `remove()` trong `finally` | **Tự động** khi thoát khỏi `.run()` / `.call()` |
| **Kế thừa sang luồng con** | `InheritableThreadLocal` phải copy bảng map; lỗi trên ThreadPool | **Zero-copy** tự động với mọi subtask của `StructuredTaskScope` |
| **Độ phức tạp bộ nhớ với Virtual Threads** | Tốn bộ nhớ mỗi thread nếu lạm dụng | Nhẹ, tối ưu tra cứu O(1) qua cache nhỏ theo stack scope |
| **Khi nào vẫn dùng?** | Khi thực sự cần trạng thái thay đổi hai chiều (ví dụ tích lũy thông tin trả ngược lên caller) hoặc tương thích Spring/legacy chưa nâng cấp | Mọi ngữ cảnh truyền từ trên xuống (Auth, TraceID, Tenant, Request Metadata, DB Context) |

---

## 6. Interview Questions

**1. [Basic] `ScopedValue` khắc phục những nhược điểm nào của `ThreadLocal`?**
- **Mục đích của câu hỏi:** Đánh giá lý do tồn tại của JEP 446 / JEP 506.
- **Giải thích / Trả lời:** `ScopedValue` giải quyết 3 vấn đề cốt lõi của `ThreadLocal`: (1) loại bỏ khả năng ghi đè tùy tiện từ hàm con (bất biến một chiều, không có `set()`); (2) tự động thu hồi binding ngay khi kết thúc khối `.run()`/`.call()` (loại bỏ lỗi memory leak và leak dữ liệu sang request sau trên ThreadPool); (3) chia sẻ **zero-copy** xuống tất cả luồng con trong `StructuredTaskScope` thay vì sao chép nặng nề như `InheritableThreadLocal`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời rằng `ScopedValue` nhanh hơn chỉ vì thay `WeakReference` bằng `StrongReference`.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra sự khác biệt về thời điểm dùng: nếu cần thay đổi trạng thái ngược từ hàm con lên caller (two-way mutation), `ThreadLocal` (hoặc truyền một mutable carrier object bên trong `ScopedValue` với cân nhắc kỹ) vẫn có đất dùng, còn truyền context một chiều nên chuẩn hóa sang `ScopedValue`.

**2. [Deep] Làm thế nào `ScopedValue` vừa cho phép "đổi giá trị tạm thời" (re-binding) vừa giữ được tính bất biến (immutable)?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về lexical/dynamic scoping và shadowing.
- **Giải thích / Trả lời:** `ScopedValue` không có hàm `set()` làm biến đổi binding của phạm vi bên ngoài. Khi bạn gọi lồng một `ScopedValue.where(KEY, "B").run(...)` bên trong scope đang bind `"A"`, JVM chỉ tạo một binding mới cho khung thực thi con ở bên trong (che khuất tạm thời `"A"`). Ngay khi khối con kết thúc (hoặc ném ngoại lệ), binding `"B"` bị gỡ bỏ và phạm vi bên ngoài lập tức khôi phục lại đúng giá trị `"A"` không hề bị ảnh hưởng.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng re-binding ghi đè trực tiếp lên giá trị cũ của phạm vi cha giống `ThreadLocal.set()`.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới việc tối ưu hóa đọc cực nhanh của `ScopedValue`: JVM có thể gắn `ScopedValue` vào một cache nhỏ ở cấp thread và để JIT tối ưu khi các binding không đổi trong suốt vòng đời hàm con.

**3. [Architecture] Khi tôi dùng `ScopedValue.where(TENANT, "T1")` rồi mở `CompletableFuture.supplyAsync(...)` hoặc `new Thread(...)` bên trong, tác vụ con có tự động nhìn thấy `TENANT` không?**
- **Mục đích của câu hỏi:** Nhận diện ranh giới kế thừa chính xác của `ScopedValue` (điểm rất hay bị hiểu nhầm!).
- **Giải thích / Trả lời:** **KHÔNG!** `ScopedValue` chỉ tự động kế thừa sang các luồng con được tạo bằng **`StructuredTaskScope.fork()`** (Structured Concurrency), vì `StructuredTaskScope` đảm bảo luồng cha chỉ thoát khỏi phạm vi sau khi toàn bộ luồng con đã dừng — nên tham chiếu bất biến từ scope cha chắc chắn còn hợp lệ suốt đời luồng con. Các luồng tạo qua `new Thread()`, `ThreadPoolExecutor` hoặc `CompletableFuture.supplyAsync()` có vòng đời không cấu trúc (unbounded lifetime) nên **không** tự động kế thừa `ScopedValue`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `ScopedValue` tự động truyền vào mọi `CompletableFuture` và `ExecutorService` giống `TransmittableThreadLocal`.
- **Điểm cộng (Bonus / How to impress):** Nêu cách truyền an toàn nếu buộc phải gọi `ExecutorService` cũ: đọc `var val = TENANT.get();` trước khi submit và bind lại `ScopedValue.where(TENANT, val).run(...)` bên trong task được submit.

**4. [Migration] Dự án Spring Boot dùng nhiều `ThreadLocal` (SecurityContextHolder, MDC, Hibernate Session) khi nâng cấp lên Java 21 / 25 với Virtual Threads có bắt buộc phải thay hết bằng `ScopedValue` ngay lập tức không?**
- **Mục đích của câu hỏi:** Đánh giá tư duy chuyển đổi thực tế trên dự án Enterprise.
- **Giải thích / Trả lời:** Không bắt buộc phải viết lại toàn bộ ngay lập tức, vì Virtual Threads vẫn **hỗ trợ đầy đủ `ThreadLocal`** để đảm bảo tương thích ngược 100%. Tuy nhiên, ở quy mô hàng trăm nghìn Virtual Threads đồng thời, không nên lạm dụng `ThreadLocal` để cache object nặng trên Heap hoặc `InheritableThreadLocal`. Với code mới (nhất là trên **Java 25 LTS**, nơi `ScopedValue` đã chính thức theo **JEP 506** không cần `--enable-preview`) và các luồng fan-out dùng `StructuredTaskScope`, nên ưu tiên sử dụng `ScopedValue`.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định `ThreadLocal` bị xóa bỏ ở Java 21/25 hoặc ném exception trên Virtual Threads.
- **Điểm cộng (Bonus / How to impress):** Nêu rõ mốc tiến hóa phiên bản: ở Java 21 LTS `ScopedValue` vẫn là Preview (JEP 446 — nhiều thư viện enterprise chưa bật `--enable-preview` ở production), đến **Java 25 LTS (JEP 506)** mới chính thức Final để hệ sinh thái như Spring/Micrometer áp dụng rộng rãi.

**5. [Gotcha] Sự khác biệt giữa `ScopedValue.where(KEY, null).run(...)` và khi `KEY` chưa được bind là gì?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức chi tiết về hợp đồng API của `ScopedValue`.
- **Giải thích / Trả lời:** `ScopedValue` phân biệt rạch ròi giữa **chưa bind (`isBound() == false`)** và **được bind với giá trị `null` (`isBound() == true`)**: nếu `KEY` được bind với `null`, gọi `KEY.isBound()` trả về `true`, `KEY.get()` trả về `null` (không ném exception!), và `KEY.orElse("default")` cũng trả về `null` chứ không trả `"default"`. Ngược lại, nếu chưa từng bind trong phạm vi hiện tại, `isBound()` trả `false`, `get()` ném `NoSuchElementException`, còn `orElse("default")` trả về `"default"`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `orElse("default")` hoạt động giống `Optional.orElse()` trả về `"default"` ngay cả khi giá trị bên trong bằng `null`.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ ngữ nghĩa này giúp thiết kế re-binding dạng "tạm thời ẩn đi" (bind `null` để che giá trị của caller) hoặc phân biệt trạng thái thiếu header xác thực vs người dùng ẩn danh.

---

## 7. Exercises

- **Basic (`where`, `run`, `call` & Re-binding):** Tạo lớp `TenantContext` với `public static final ScopedValue<String> TENANT = ScopedValue.newInstance();`. Thử bind `"tenant-A"`, gọi một hàm lồng `where(TENANT, "tenant-B")`, và kiểm chứng sau khi thoát khối con giá trị tự động quay về `"tenant-A"`, còn sau khi thoát khối ngoài cùng `TENANT.isBound()` trả về `false`.
- **Implementation (`ScopedValue` + `StructuredTaskScope`):** Kết hợp `ScopedValue.where(TENANT, "tenant-vip").call(...)` với `StructuredTaskScope` (tạo 3 subtasks con gọi đồng thời). In `TENANT.get()` bên trong từng subtask con để xác nhận zero-copy context propagation hoạt động tự động.

---

## 8. References & Cross References

- **See Also:** [199-ThreadLocal.md](../10-Concurrency-Multithreading/199-ThreadLocal.md), [200-InheritableThreadLocal.md](../10-Concurrency-Multithreading/200-InheritableThreadLocal.md), [402-Structured-Concurrency.md](402-Structured-Concurrency.md).
- **Prerequisites:** [400-Virtual-Threads.md](400-Virtual-Threads.md).
- **Official Documentation:**
  - [JEP 506: Scoped Values (Java 25 LTS — Final)](https://openjdk.org/jeps/506)
  - [JEP 446: Scoped Values (JDK 21 Preview)](https://openjdk.org/jeps/446)
