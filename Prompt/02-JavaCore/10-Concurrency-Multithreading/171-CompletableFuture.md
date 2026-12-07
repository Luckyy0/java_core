```yaml
Difficulty: Advanced
Prerequisites:
  - 169-Future
  - Functional Programming (Lambda, Consumer, Supplier, Function)
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: Extremely High (Biểu tượng của lập trình bất đồng bộ hiện đại)
Production Importance: Critical (Nền tảng điều phối bất đồng bộ trong Java backend, HTTP client, gRPC)
Java Version:
  - 1.8 (Ra đời cùng Lambda và CompletionStage)
  - 9 (Bổ sung orTimeout, completeOnTimeout, delayedExecutor, failedFuture)
  - 12 (Bổ sung exceptionallyAsync, exceptionallyCompose, exceptionallyComposeAsync)
  - 21 (Tương tác và lựa chọn kiến trúc với Virtual Threads, Structured Concurrency)
```

# 171 - CompletableFuture

## 1. Learning objective (Mục tiêu học tập)

Nếu `Future` trong Java 1.5 có hạn chế vì buộc luồng gọi phải chờ đợi bằng `get()`, thì **`CompletableFuture` (Java 8)** ra đời để xây dựng các chuỗi xử lý bất đồng bộ theo hướng khai báo (declarative pipeline).

Kết thúc bài này, bạn sẽ nắm vững:
- Sự chuyển dịch từ mô hình Pull/Blocking sang Push/Callback (`CompletionStage`).
- Các nhóm API cốt lõi: khởi tạo (`supplyAsync`, `runAsync`), biến đổi và làm phẳng (`thenApply` vs `thenCompose`), gộp song song (`thenCombine`, `allOf`, `anyOf`).
- Kỹ thuật xử lý lỗi và timeout hiện đại (`exceptionally`, `handle`, `whenComplete`, `orTimeout`, `completeOnTimeout`, `exceptionallyAsync`, `exceptionallyCompose`).
- Cơ chế nội bộ (Treiber stack không khóa), bẫy `cancel(true)` không ngắt luồng, sự khác biệt giữa `get()` và `join()`, và khi nào nên dùng `CompletableFuture` hay Virtual Threads / Structured Concurrency (Java 21+).

---

## 2. Core concepts & the paradigm shift (Khái niệm cốt lõi và sự chuyển đổi mô hình)

### Hạn chế của `Future` truyền thống: Lập trình Pull / Blocking
- Luồng chính gửi tác vụ cho worker thread -> tiếp tục công việc khác -> gọi `future.get()` và **bị chặn (blocking)** đến khi có kết quả để xử lý bước tiếp theo.

### Giải pháp của `CompletableFuture`: Lập trình Push / Callback
- Luồng chính gửi tác vụ kèm theo tập hợp các bước nối tiếp (`CompletionStage`): *"Khi nào bước này hoàn tất, hãy tự động đẩy kết quả sang bước kế tiếp hoặc nhánh xử lý lỗi tương ứng"*.
- **Ưu điểm:** Luồng chính không bị block trong suốt quá trình thiết lập pipeline; các bước có thể kết hợp thành đồ thị bất đồng bộ (DAG) linh hoạt và hỗ trợ hoàn tất thủ công qua `complete(value)` hoặc `completeExceptionally(ex)`.

---

## 3. The 4 pillars of CompletableFuture API (Bốn trụ cột của CompletableFuture API)

`CompletableFuture<T>` triển khai hai interface: `Future<T>` (tương thích ngược) và `CompletionStage<T>` (xây dựng chuỗi bất đồng bộ). Nó cung cấp hơn 50 phương thức, chia thành 4 nhóm chính:

### Trụ cột 1: Khởi tạo (Creation)
Thay vì `new Thread()` hay `executor.submit()`, ta dùng các static factory method:

- `runAsync(Runnable)` / `runAsync(Runnable, Executor)`: Chạy tác vụ bất đồng bộ không trả về giá trị (`CompletableFuture<Void>`).
- `supplyAsync(Supplier<U>)` / `supplyAsync(Supplier<U>, Executor)`: Chạy tác vụ bất đồng bộ và trả về kết quả (`CompletableFuture<U>`).
- Hoàn tất thủ công (Manual completion): `CompletableFuture.completedFuture(value)`, `CompletableFuture.failedFuture(ex)` (Java 9+), hoặc khởi tạo `new CompletableFuture<>()` rồi gọi `cf.complete(val)` từ callback của hệ thống bên ngoài.

```java
// Khởi tạo tác vụ bất đồng bộ
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return "Dữ liệu được xử lý thành công!";
});
```

> **Lưu ý quan trọng về Thread Pool mặc định:** Nếu không truyền tham số `Executor`, `CompletableFuture` sử dụng **`ForkJoinPool.commonPool()`** (kích thước mặc định thường bằng `số core CPU - 1`). Với tác vụ I/O blocking (gọi DB, REST API, file), **luôn truyền `Executor` tùy chỉnh** (hoặc Virtual Thread executor trong Java 21+) để tránh làm nghẽn `commonPool` của toàn JVM.

---

### Trụ cột 2: Nối chuỗi và làm phẳng (`thenApply`, `thenAccept`, `thenRun` vs `thenCompose`)

Khi một tác vụ hoàn thành, nó tự động kích hoạt bước tiếp theo:

- `thenApply(Function<T, U>)`: Nhận đầu vào kiểu `T`, biến đổi đồng bộ và trả về `CompletableFuture<U>` (tương tự `Stream.map`).
- `thenAccept(Consumer<T>)`: Nhận đầu vào kiểu `T`, tiêu thụ dữ liệu (ví dụ in log, lưu cache) và trả về `CompletableFuture<Void>`.
- `thenRun(Runnable)`: Chạy tác vụ kế tiếp sau khi bước trước xong, không nhận đầu vào và không trả về kết quả (`CompletableFuture<Void>`).

```java
CompletableFuture.supplyAsync(() -> "100")        // Trả về String "100"
    .thenApply(Integer::parseInt)                 // Biến đổi thành Integer 100
    .thenApply(i -> i * 10)                       // Nhân giá trị thành 1000
    .thenAccept(result -> System.out.println("Kết quả: " + result));
```

#### Phân biệt `thenCompose` và `thenApply` (`flatMap` vs `map`)
Đây là điểm cực kỳ quan trọng khi bước tiếp theo **cũng là một hàm bất đồng bộ trả về `CompletableFuture`**:

- **`thenApply` (giống `map`):** Nếu hàm callback trả về `CompletableFuture<Order>`, `thenApply` sẽ bọc thêm một lớp nữa thành kiểu lồng nhau **`CompletableFuture<CompletableFuture<Order>>`**, rất khó thao tác.
- **`thenCompose` (giống `flatMap`):** Nhận một hàm trả về `CompletionStage<U>` và tự động **làm phẳng (flatten)** thành **`CompletableFuture<U>`**.

```java
CompletableFuture<User> getUserAsync(long userId) { ... }
CompletableFuture<List<Order>> getOrdersAsync(User user) { ... }

// ❌ Sai: thenApply tạo ra kiểu lồng nhau CompletableFuture<CompletableFuture<List<Order>>>
CompletableFuture<CompletableFuture<List<Order>>> nested =
    getUserAsync(42L).thenApply(user -> getOrdersAsync(user));

// ✅ Đúng: thenCompose làm phẳng chuỗi bất đồng bộ thành CompletableFuture<List<Order>>
CompletableFuture<List<Order>> ordersFuture =
    getUserAsync(42L).thenCompose(user -> getOrdersAsync(user));
```

---

### Trụ cột 3: Gộp và phối hợp tác vụ (`thenCombine`, `allOf`, `anyOf`)

Khi cần gọi nhiều dịch vụ độc lập song song và tổng hợp dữ liệu:

- `thenCombine(otherStage, BiFunction)`: Chờ cả hai `CompletableFuture` hoàn thành rồi gộp hai kết quả thành một giá trị mới.
- `CompletableFuture.anyOf(f1, f2, ...)`: Trả về ngay khi **bất kỳ** `CompletableFuture` nào hoàn tất đầu tiên (`CompletableFuture<Object>`). Lưu ý: các future chậm hơn vẫn tiếp tục chạy trừ khi tự kiểm soát hủy.
- `CompletableFuture.allOf(f1, f2, ...)`: Chờ **tất cả** hoàn thành và trả về `CompletableFuture<Void>`.

#### Cách thu thập kết quả sạch từ `CompletableFuture.allOf(...)`
Vì `allOf(...)` trả về `CompletableFuture<Void>`, ta giữ danh sách các `CompletableFuture<T>` ban đầu rồi dùng `thenApply` + `CompletableFuture::join` để gom kết quả:

```java
List<String> urls = List.of("https://api.a.com", "https://api.b.com", "https://api.c.com");

List<CompletableFuture<String>> futures = urls.stream()
    .map(url -> CompletableFuture.supplyAsync(() -> fetch(url), ioExecutor))
    .toList();

CompletableFuture<List<String>> allResultsFuture = CompletableFuture
    .allOf(futures.toArray(CompletableFuture[]::new))
    .thenApply(ignored -> futures.stream()
        .map(CompletableFuture::join) // An toàn, không block thêm vì allOf đã hoàn tất
        .toList());
```

#### Cảnh báo quan trọng: Hành vi Fail-Slow của `allOf(...)` vs `StructuredTaskScope`
- **`CompletableFuture.allOf(f1, f2, f3)` có tính chất fail-slow:** Nếu `f1` ném ngoại lệ ở giây thứ 0.1, nhưng `f2` và `f3` mất 10 giây mới kết thúc, `allOf` vẫn **đợi đủ 10 giây** cho đến khi cả `f2` và `f3` chạy xong rồi mới hoàn tất với ngoại lệ! Nó không tự động hủy các tác vụ còn lại.
- Ngược lại, **`StructuredTaskScope.ShutdownOnFailure`** (Java 21+ Preview / Java 25 JEP 505) là **fail-fast**: ngay khi một subtask thất bại, scope lập tức ngắt (`interrupt`) các subtask còn lại để tiết kiệm tài nguyên và phản hồi lỗi ngay.

---

### Trụ cột 4: Xử lý ngoại lệ và Timeout (`exceptionally`, `handle`, `whenComplete`, Java 9 & Java 12)

#### 4.1. So sánh `exceptionally`, `handle`, và `whenComplete`

| Phương thức | Tham số đầu vào | Khi nào được chạy? | Có biến đổi giá trị / kiểu trả về? | Có khôi phục (nuốt) exception không? |
| :--- | :--- | :--- | :--- | :--- |
| `exceptionally(fn)` | `Throwable` | Chỉ khi stage trước **thất bại** | Chỉ trả về cùng kiểu `T` | **Có** (trả về fallback để chuỗi tiếp tục bình thường) |
| `handle(fn)` | `(T result, Throwable ex)` | **Luôn chạy** (cả thành công lẫn lỗi) | **Có** (có thể chuyển từ `T` sang `U`) | **Có** (nếu trả về giá trị bình thường, lỗi coi như đã xử lý) |
| `whenComplete(action)` | `(T result, Throwable ex)` | **Luôn chạy** (cả thành công lẫn lỗi) | **Không** (chỉ thực hiện side-effect, giữ nguyên kết quả `T`) | **Không** (nếu có `ex`, ngoại lệ gốc **vẫn tiếp tục lan truyền** xuống sau!) |

```java
CompletableFuture<Integer> pipeline = CompletableFuture.supplyAsync(() -> {
        if (true) throw new IllegalStateException("Lỗi truy vấn");
        return 42;
    })
    // whenComplete chỉ quan sát/ghi log, KHÔNG nuốt được exception
    .whenComplete((res, ex) -> {
        if (ex != null) {
            System.err.println("Log lỗi: " + ex.getMessage());
        }
    })
    // handle vừa nhận kết quả/lỗi vừa có thể recover và đổi sang kiểu String
    .handle((res, ex) -> ex != null ? "Fallback: -1" : "Giá trị: " + res);
```

```java
// Dùng exceptionally đơn giản khi chỉ cần trả giá trị fallback cùng kiểu
CompletableFuture<Integer> safeResult = CompletableFuture
    .supplyAsync(() -> 10 / 0)
    .exceptionally(ex -> {
        System.err.println("Đã xảy ra lỗi: " + ex.getMessage());
        return -1;
    });
```

#### 4.2. Xử lý Timeout không chặn (Java 9): `orTimeout` và `completeOnTimeout`
Trước Java 9, `CompletableFuture` không có cơ chế tự timeout mà phải gọi `get(timeout, unit)` (blocking). Java 9 bổ sung hai phương thức non-blocking cực kỳ hữu ích (sử dụng internal `Delayer` scheduler):

1. **`orTimeout(long timeout, TimeUnit unit)`**: Nếu quá thời gian mà future chưa xong, tự động hoàn tất bất thường với **`TimeoutException`** (fail-fast).
2. **`completeOnTimeout(T value, long timeout, TimeUnit unit)`**: Nếu quá thời gian mà chưa xong, tự động hoàn tất bằng giá trị fallback `value` (graceful degradation).

```java
// Fail-fast sau 2 giây với TimeoutException
CompletableFuture<String> strictCall = callExternalApiAsync()
    .orTimeout(2, TimeUnit.SECONDS)
    .exceptionally(ex -> "Lỗi hoặc quá thời gian: " + ex.getMessage());

// Trả về dữ liệu cache/mặc định nếu API phản hồi chậm hơn 500ms
CompletableFuture<Price> priceWithFallback = fetchLivePriceAsync()
    .completeOnTimeout(Price.cachedDefault(), 500, TimeUnit.MILLISECONDS);
```

> **Lưu ý:** `orTimeout` và `completeOnTimeout` chỉ hoàn tất đối tượng `CompletableFuture` khi hết giờ để luồng downstream chạy tiếp; chúng **không** ngắt (`interrupt`) thread đang chạy tác vụ gốc ở bên dưới.

#### 4.3. Phục hồi lỗi bất đồng bộ và nối nhánh lỗi (Java 12): `exceptionallyAsync` và `exceptionallyCompose`
- **`exceptionallyAsync(fn)` / `exceptionallyAsync(fn, executor)`**: Khác với `exceptionally` (chạy đồng bộ trên luồng đã hoàn thành stage lỗi hoặc luồng gọi), `exceptionallyAsync` đẩy hàm xử lý lỗi sang thực thi trên thread pool (`commonPool` hoặc `executor` chỉ định). Phù hợp khi logic khôi phục lỗi có thao tác nặng hoặc I/O.
- **`exceptionallyCompose(fn)` / `exceptionallyComposeAsync(fn, ...)`**: Khi stage chính bị lỗi, cho phép **trả về một `CompletionStage<T>` khác** để nối tiếp bất đồng bộ (tương tự `thenCompose` nhưng dành riêng cho nhánh ngoại lệ). Rất hữu ích cho mô hình gọi dịch vụ chính -> lỗi -> gọi bất đồng bộ dịch vụ dự phòng.

```java
CompletableFuture<UserProfile> profile = fetchFromPrimaryDbAsync(userId)
    .orTimeout(1, TimeUnit.SECONDS)
    .exceptionallyCompose(ex -> {
        System.err.println("Primary thất bại, chuyển sang backup cache: " + ex.getMessage());
        return fetchFromBackupCacheAsync(userId); // Trả về CompletableFuture<UserProfile>
    });
```

---

## 4. Hậu tố `Async` và mô hình phân phối luồng (The `Async` suffix)

Hầu hết các phương thức của `CompletionStage` đều có 3 phiên bản: `thenX(...)`, `thenXAsync(...)`, và `thenXAsync(..., Executor)`.

- **Phiên bản không có hậu tố `Async`** (ví dụ `thenApply`):
  - Nếu stage trước **chưa hoàn tất** khi bạn gắn callback: Luồng nào hoàn tất stage trước sẽ chạy luôn callback này (tránh chi phí chuyển ngữ cảnh).
  - Nếu stage trước **đã hoàn tất rồi**: Chính luồng hiện tại đang gọi `thenApply` (ví dụ main thread) sẽ thực thi callback ngay lập tức.
- **Phiên bản có hậu tố `Async`** (ví dụ `thenApplyAsync(fn, customExecutor)`):
  - Luôn đóng gói callback thành tác vụ mới và đẩy vào `Executor` (hoặc `ForkJoinPool.commonPool()` nếu không truyền `Executor`). Giúp tách biệt rõ tầng xử lý CPU và tầng I/O, tránh kéo dài thời gian chiếm dụng luồng trước đó.

---

## 5. `join()` vs `get()` (So sánh hai phương thức trích xuất kết quả)

Dù cả hai đều block cho đến khi có kết quả, chúng khác nhau ở cơ chế ngoại lệ và tính tiện dụng:

| Tiêu chí | `get()` (từ `Future`, Java 1.5) | `join()` (của `CompletableFuture`, Java 8) |
| :--- | :--- | :--- |
| **Kiểu ngoại lệ ném ra** | Checked: `InterruptedException`, `ExecutionException` | Unchecked: `CompletionException`, `CancellationException` |
| **Hỗ trợ timeout** | Có (`get(timeout, unit)`) | Không trực tiếp (nhưng có thể ghép `.orTimeout(...).join()`) |
| **Dùng trong Stream / Lambda** | Cồng kềnh vì phải bọc `try-catch` | Rất gọn (`futures.stream().map(CompletableFuture::join).toList()`) |

Lưu ý: Khi tác vụ ném lỗi `IllegalArgumentException`, `get()` bọc nó trong `ExecutionException`, còn `join()` bọc nó trong `CompletionException` (đều truy xuất lỗi gốc qua `.getCause()`).

---

## 6. Internal mechanism & critical gotcha (Cơ chế nội bộ và bẫy cần tránh)

### 6.1. Cơ chế Lock-Free bên trong (Treiber Stack)
Bên trong `CompletableFuture` duy trì hai trường `volatile`:
1. `volatile Object result`: Lưu giá trị kết quả (hoặc `AltResult` bọc `Throwable` / `NIL` nếu kết quả là `null`).
2. `volatile Completion stack`: Một **Treiber stack không khóa (lock-free stack)** chứa danh sách các dependent `Completion` node (đại diện cho các stage gắn sau như `thenApply`, `thenCombine`, `exceptionally`...).

Khi một stage hoàn thành, `CompletableFuture` dùng `VarHandle` / CAS (`compareAndSet`) để ghi `result` một lần duy nhất, sau đó pop từng `Completion` node khỏi Treiber stack và gọi `tryFire(...)` để kích hoạt dây chuyền các bước tiếp theo. Thiết kế lock-free này giúp `CompletableFuture` đạt thông lượng rất cao dưới tải lớn.

### 6.2. Bẫy nghiêm trọng: `CompletableFuture.cancel(true)` KHÔNG ngắt luồng
Khác hoàn toàn với `FutureTask.cancel(true)`:
- Theo Javadoc của `CompletableFuture.cancel(boolean mayInterruptIfRunning)`, **tham số `mayInterruptIfRunning` hoàn toàn không có tác dụng** (*"this value has no effect in this implementation"*).
- Gọi `cf.cancel(true)` hay `cf.cancel(false)` chỉ tương đương với `cf.completeExceptionally(new CancellationException())`.
- Tác vụ nền đang chạy trong `Executor` **không nhận được tín hiệu `Thread.interrupt()`** và vẫn chạy tiếp đến khi tự kết thúc!
- **Giải pháp khi cần hủy thật sự:** Nếu nghiệp vụ đòi hỏi ngắt ngay công việc đang chạy để tiết kiệm CPU/I/O, hãy dùng `ExecutorService.submit()` trả về `FutureTask`, hoặc dùng `StructuredTaskScope` / Virtual Threads kết hợp cơ chế cancellation hợp tác.

---

## 7. Comparison with Java 21+ Virtual Threads & Structured Concurrency

Sự ra đời của **Virtual Threads (Java 21, JEP 444)** và **Structured Concurrency (`StructuredTaskScope`, Preview từ Java 21 đến Java 25 JEP 505)** đã thay đổi mạnh cách chọn công cụ bất đồng bộ:

| Tiêu chí | `CompletableFuture` (Java 8+) | Virtual Threads + `StructuredTaskScope` (Java 21+) |
| :--- | :--- | :--- |
| **Phong cách lập trình** | Asynchronous pipeline / callback (`thenCompose`, `handle`) | Tuần tự dễ đọc (`try-with-resources`, `scope.fork()`, `scope.join()`) |
| **Debug & Stack Trace** | Khó đọc khi chuỗi callback dài qua nhiều thread pool | Stack trace liền mạch, quan sát rõ cây Thread Tree trong JFR / thread dump |
| **Hủy tác vụ lỗi (Fail-fast)** | `allOf` là fail-slow, tự hủy chéo phức tạp | `ShutdownOnFailure` tự động `interrupt` các subtask còn lại ngay lập tức |
| **Xử lý I/O blocking** | Phải tách custom `Executor` để không nghẽn `commonPool` | `Future.get()` / blocking I/O tự unmount khỏi carrier thread |

**Khi nào `CompletableFuture` vẫn là lựa chọn tốt hơn?**
1. Cần xây dựng pipeline hướng sự kiện (event-driven / push-based) hoặc kết hợp các tác vụ bất đồng bộ phức tạp (`anyOf`, `applyToEither`, `completeOnTimeout`).
2. Kết nối callback từ thư viện non-blocking bên thứ ba (Netty, gRPC async client, `java.net.http.HttpClient.sendAsync()`) thông qua manual completion.
3. Dự án chạy trên Java 8/11/17 hoặc tích hợp trong hệ thống Reactive.

---

## 8. Interview questions (Câu hỏi phỏng vấn)

**1. [Basic] Điểm khác biệt giữa `thenApply`, `thenAccept`, và `thenCompose` là gì? Khi nào phải dùng `thenCompose` thay cho `thenApply`?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng phân biệt kiểu trả về và kỹ năng tránh cấu trúc lồng nhau khi nối chuỗi bất đồng bộ.
- **Giải thích / Trả lời:** `thenApply(Function<T, U>)` nhận giá trị `T`, biến đổi đồng bộ và trả về `CompletableFuture<U>`; `thenAccept(Consumer<T>)` nhận giá trị `T` để tiêu thụ và trả về `CompletableFuture<Void>` (thường đặt cuối chuỗi). Còn `thenCompose(Function<T, CompletionStage<U>>)` tương tự `flatMap`: dùng khi hàm biến đổi bản thân nó lại trả về một `CompletableFuture<U>` (ví dụ bước 1 lấy `userId`, bước 2 gọi API bất đồng bộ lấy `Order` theo `userId`). Nếu dùng `thenApply` trong trường hợp này sẽ tạo ra kiểu lồng nhau `CompletableFuture<CompletableFuture<U>>`, trong khi `thenCompose` làm phẳng về `CompletableFuture<U>`.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn `thenCompose` với `thenCombine` (`thenCompose` chạy nối tiếp phụ thuộc kết quả trước; `thenCombine` chạy hai future độc lập song song rồi gộp hai kết quả).
- **Điểm cộng (Bonus / How to impress):** Chỉ ra sự tương đồng chính xác về mặt lý thuyết với `Optional.map` / `Stream.map` (`thenApply`) và `flatMap` (`thenCompose`), đồng thời nêu thêm cặp tương ứng ở nhánh lỗi của Java 12 là `exceptionally` vs `exceptionallyCompose`.

**2. [Intermediate] Phân biệt `exceptionally`, `handle`, và `whenComplete` khi xử lý ngoại lệ. Sai lầm phổ biến nhất khi dùng `whenComplete` là gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự nắm vững hợp đồng API (API contract) xử lý lỗi của `CompletionStage`.
- **Giải thích / Trả lời:** `exceptionally` chỉ thực thi khi có ngoại lệ và trả về giá trị dự phòng cùng kiểu `T` (khôi phục chuỗi lỗi thành bình thường). `handle(BiFunction<T, Throwable, U>)` luôn chạy trong cả trường hợp thành công lẫn thất bại, có thể chuyển sang kiểu mới `U` và khôi phục ngoại lệ. Ngược lại, `whenComplete(BiConsumer<T, Throwable>)` cũng luôn chạy ở cả hai trường hợp nhưng không trả về giá trị mới và **không nuốt/khôi phục được ngoại lệ**: nếu tác vụ trước ném lỗi, ngoại lệ đó vẫn tiếp tục lan truyền xuống các stage phía sau.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `whenComplete` để ghi log lỗi rồi tưởng rằng chuỗi `CompletableFuture` đã được "bắt lỗi xong" và không bị `CompletionException` khi gọi `join()` ở cuối.
- **Điểm cộng (Bonus / How to impress):** Nêu thêm Java 12 bổ sung `exceptionallyAsync` (tránh chạy logic phục hồi nặng trên luồng hoàn thành stage trước) và `exceptionallyCompose` (phục hồi bằng một lời gọi bất đồng bộ khác trả về `CompletionStage`).

**3. [Deep] Giả sử bạn viết `CompletableFuture.supplyAsync(() -> db.getUsers());` mà không gọi `get()`, `join()`, hay gắn callback xử lý lỗi. Nếu `db.getUsers()` ném ngoại lệ, điều gì xảy ra?**
- **Mục đích của câu hỏi:** Kiểm tra nhận thức về lỗi âm thầm (silent failure) trong lập trình bất đồng bộ.
- **Giải thích / Trả lời:** Sẽ không có stack trace hay thông báo lỗi nào tự động in ra console hoặc làm sập ứng dụng. Ngoại lệ bị `CompletableFuture` bắt lại và đóng gói vào trường `result` nội bộ dưới dạng `AltResult`. Nếu không có bất kỳ stage nào phía sau (`exceptionally`, `handle`, `whenComplete`) tiêu thụ lỗi và cũng không ai gọi `get()` hoặc `join()`, ngoại lệ sẽ bị giữ lại âm thầm cho đến khi đối tượng `CompletableFuture` bị GC thu gom.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm rằng `ForkJoinPool.commonPool()` sẽ tự động ném ngoại lệ ra `System.err` giống như `new Thread().start()` không có `try-catch`.
- **Điểm cộng (Bonus / How to impress):** Đề xuất giải pháp production là luôn hoàn tất chuỗi xử lý bằng `.exceptionally(...)` / `.handle(...)`, gắn timeout (`orTimeout` / `completeOnTimeout` từ Java 9) và đẩy log lỗi có trace ID vào hệ thống giám sát.

**4. [Deep] `CompletableFuture.cancel(true)` có gửi tín hiệu `interrupt()` để dừng luồng đang thực thi tác vụ nền giống `FutureTask.cancel(true)` không? Tại sao?**
- **Mục đích của câu hỏi:** Kiểm tra độ sâu kiến thức về kiến trúc nội bộ `CompletableFuture` so với `FutureTask`.
- **Giải thích / Trả lời:** Không. Theo thiết kế của `CompletableFuture`, một instance có thể được hoàn tất từ nhiều nguồn khác nhau (hoặc hoàn tất thủ công qua `complete()`), không gắn chặt với một `Thread` sở hữu duy nhất như `FutureTask`. Vì vậy `CompletableFuture.cancel(boolean mayInterruptIfRunning)` hoàn toàn bỏ qua tham số boolean; nó chỉ dùng CAS gán trạng thái hoàn tất bất thường bằng `CancellationException`. Worker thread đang chạy bên trong `supplyAsync()` vẫn tiếp tục chạy cho tới khi tự xong.
- **Sai lầm hay gặp (Điểm trừ):** Tự tin dùng `cf.cancel(true)` kết hợp `orTimeout()` rồi mặc định rằng các tác vụ CPU-bound hoặc blocking I/O bên trong `supplyAsync` sẽ lập tức được giải phóng thread.
- **Điểm cộng (Bonus / How to impress):** Nắm rõ cơ chế lưu trữ nội bộ bằng `volatile Object result` + Treiber stack của `Completion` nodes và biết cách giải quyết nếu bắt buộc cần hủy thật (truyền cooperative cancellation token/`AtomicBoolean` hoặc chuyển sang `ExecutorService.submit()` / `StructuredTaskScope`).

**5. [System Design] Có nên dùng `supplyAsync` hoặc các phương thức `*Async` mà không truyền `Executor` tùy chỉnh khi gọi Database hoặc REST API lâu dài? Hậu quả với hệ thống là gì?**
- **Mục đích của câu hỏi:** Đánh giá khả năng thiết kế thread pool cho tác vụ I/O-bound vs CPU-bound trên production.
- **Giải thích / Trả lời:** Không nên. Khi không truyền `Executor`, `CompletableFuture` mặc định dùng `ForkJoinPool.commonPool()`, vốn được thiết kế cho tác vụ tính toán CPU-bound ngắn với số lượng luồng mặc định rất nhỏ (`Runtime.getRuntime().availableProcessors() - 1`). Nếu đẩy các tác vụ I/O blocking (chờ DB, gọi HTTP chậm) vào đây, toàn bộ luồng của `commonPool` sẽ bị giữ để đứng chờ. Điều này làm tê liệt mọi tác vụ khác dùng `commonPool` trong cùng JVM (bao gồm cả parallel streams và các `CompletableFuture` mặc định ở module khác).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng dùng `supplyAsync()` mặc định luôn "tự tối ưu" cho mọi loại tác vụ và bỏ qua việc tách thread pool riêng cho từng nhóm downstream (bulkhead pattern).
- **Điểm cộng (Bonus / How to impress):** Đề xuất kiến trúc chuẩn: tách `ThreadPoolExecutor` có giới hạn hàng đợi (hoặc `Executors.newVirtualThreadPerTaskExecutor()` trên Java 21+ kết hợp `Semaphore` giới hạn concurrency tới DB), kết hợp `orTimeout`/`completeOnTimeout` để tránh rò rỉ tài nguyên khi downstream treo.

**6. [System Design] Khi dùng `CompletableFuture.allOf(f1, f2, f3)` để gọi 3 microservice song song, điều gì xảy ra nếu `f1` lỗi ngay ở 50ms đầu tiên trong khi `f2` và `f3` mất 10 giây? Làm sao tối ưu bằng `CompletableFuture` hoặc Java 21+?**
- **Mục đích của câu hỏi:** Đánh giá tư duy về tail latency, fail-fast orchestration và nhận thức chuyển dịch sang Structured Concurrency.
- **Giải thích / Trả lời:** `CompletableFuture.allOf(...)` mặc định hoạt động theo cơ chế **fail-slow**: ngay cả khi `f1` thất bại ở 50ms, `allOf` vẫn đợi đủ 10 giây để `f2` và `f3` hoàn thành rồi mới ném ngoại lệ ra ngoài, gây tăng độ trễ (latency) cho người dùng và lãng phí tài nguyên nếu user đã nhận lỗi.
  - Nếu dùng `CompletableFuture`, để fail-fast ta phải đặt `orTimeout` hợp lý trên từng future, hoặc tạo một `CompletableFuture` tổng hợp riêng và gắn `whenComplete` cho từng task con để gọi `resultFuture.completeExceptionally(ex)` ngay khi có 1 task lỗi (kèm cơ chế hủy hợp tác nếu cần).
  - Nếu dùng **Java 21+**, giải pháp gọn và chuẩn mực hơn là `StructuredTaskScope.ShutdownOnFailure` (hoặc `StructuredTaskScope.open()` trong Java 25 JEP 505): ngay khi `f1` lỗi, scope lập tức gửi `interrupt` hủy `f2`, `f3` và thoát sớm chỉ sau 50ms.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng `CompletableFuture.allOf(...)` tự động trả về lỗi ngay lập tức khi phần tử đầu tiên thất bại và tự động hủy các phần tử còn lại.
- **Điểm cộng (Bonus / How to impress):** Phân biệt được mẫu viết code đúng với `allOf` (`futures.stream().map(CompletableFuture::join).toList()` trong `thenApply`) và giải thích rõ hai trục đánh đổi: `CompletableFuture` mạnh về non-blocking reactive DAG, còn `StructuredTaskScope` mạnh về vòng đời phân cấp, quan sát thread tree và hủy chéo fail-fast.

---

## 9. Exercises (Bài tập thực hành)

- **Basic:** Viết một chuỗi `CompletableFuture` sử dụng `supplyAsync` trả về số `1`. Sau đó dùng `thenApply` cộng thêm `1` để thành `2`, rồi dùng `thenAccept` in ra `"Kết quả là: 2"`.
- **Implementation:** Mô phỏng gọi API lấy giá vé máy bay từ 3 nguồn khác nhau với độ trễ ngẫu nhiên. Sử dụng `CompletableFuture.allOf()` kết hợp `thenApply` và `CompletableFuture::join` để thu thập danh sách `List<Integer>` và in ra giá vé rẻ nhất. Gắn thêm `.completeOnTimeout(Integer.MAX_VALUE, 1, TimeUnit.SECONDS)` cho mỗi nguồn để tránh chờ vô hạn nếu có 1 nguồn chậm.
- **Advanced (Java 12+):** Xây dựng pipeline `getUserIdAsync() -> thenCompose(id -> getOrderTotalAsync(id))`. Mô phỏng lỗi mạng ở bước `getOrderTotalAsync` và dùng `orTimeout(800, TimeUnit.MILLISECONDS)` kết hợp `exceptionallyCompose(ex -> getCachedOrderTotalAsync(id))` (Java 12) để chuyển mượt sang luồng dự phòng bất đồng bộ, đồng thời dùng `whenComplete` để ghi log kết quả cuối cùng.

---

## 10. References & Cross References
- **See Also:** [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md), [176-ForkJoinPool.md](176-ForkJoinPool.md), [173-ExecutorService.md](173-ExecutorService.md), [400-Virtual-Threads.md](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md), [402-Structured-Concurrency.md](../19-Virtual-Threads-Project-Loom/402-Structured-Concurrency.md).
- **Prerequisites:** [169-Future.md](169-Future.md), [111-Built-in-Functional-Interfaces.md](../07-Functional-Programming/111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [CompletableFuture Javadoc (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html).
