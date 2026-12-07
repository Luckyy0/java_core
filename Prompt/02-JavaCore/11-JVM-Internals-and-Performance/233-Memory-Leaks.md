```yaml
Difficulty: Hard
Prerequisites:
  - 218-Java-Memory-Areas
  - 224-Garbage-Collection-Overview
  - 232-GC-Tuning
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: Extreme (Câu hỏi kinh điển nhất của Java production interview)
Production Importance: Extreme (Memory leak là sát thủ số 1 của Java production apps)
Java Version:
  - Applicable to all Java versions
```

# 233 - Kẻ Giết Người Thầm Lặng (Memory Leaks) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Memory Leak trong Java không giống C/C++. Trong C, bạn `malloc` rồi quên `free` → memory bị mất hoàn toàn. Trong Java, GC tự dọn rác — **vậy sao vẫn có memory leak?**

**Java Memory Leak = Objects không còn được dùng nhưng vẫn bị giữ bởi references mà GC không thể thu hồi.**

Đây là kẻ giết người thầm lặng: app chạy ngon 2 ngày, ngày thứ 3 bỗng dưng `OutOfMemoryError`. GC log thì toàn Full GC. Heap dump 10GB. Server chết.

Kết thúc bài học, bạn sẽ nhận dạng được **5 mẫu Memory Leak phổ biến nhất** trong Java production, biết cách dùng **Heap Dump + MAT (Memory Analyzer Tool)** để chẩn đoán, và viết code không bị leak.

---

## 2. Cơ Chế: Tại Sao GC Không Dọn Được?

GC dọn rác theo nguyên tắc: **Chỉ dọn objects không còn ai giữ reference**.

```
GC Root (Stack, Static fields, JNI) → references → Object A → Object B
```

Nếu GC Root vẫn giữ reference đến Object A (dù bạn "không dùng nữa"), GC sẽ không dọn cả chuỗi A→B→C...

**Memory Leak = GC Root vẫn giữ reference đến object bạn tưởng đã "done with".**

---

## 3. Năm Mẫu Memory Leak Tử Thần

### Leak 1: Static Collections (Phổ Biến Nhất)

```java
public class UserCache {
    // DANGER: Static → GC Root → sống mãi cùng ClassLoader!
    private static final Map<String, UserData> cache = new HashMap<>();
    
    public static void addUser(String id, UserData data) {
        cache.put(id, data); // Data vào nhưng không bao giờ ra!
    }
}
```

**Vấn đề**: `cache` là static field → là GC Root → tồn tại suốt vòng đời của ClassLoader. Nếu không có cơ chế eviction, cache phình to mãi.

**Giải pháp**:
```java
// Option 1: Dùng WeakHashMap (GC có thể dọn key khi không còn ai giữ)
private static final Map<String, UserData> cache = new WeakHashMap<>();

// Option 2: Dùng Caffeine/Guava cache với size limit và TTL
private static final Cache<String, UserData> cache = Caffeine.newBuilder()
    .maximumSize(1000)
    .expireAfterWrite(10, TimeUnit.MINUTES)
    .build();
```

---

### Leak 2: Listeners/Callbacks Không Được Unregister

```java
class EventBus {
    private List<EventListener> listeners = new ArrayList<>();
    
    public void register(EventListener listener) {
        listeners.add(listener); // Thêm vào
    }
    
    // Quên không có unregister() method!
    // Mỗi lần register → listener sống mãi trong list
}

// Client code:
for (int i = 0; i < 1000; i++) {
    // Mỗi vòng lặp tạo listener mới và register
    // Listener cũ không bao giờ bị GC vì EventBus vẫn giữ reference
    eventBus.register(new MyListener());
}
```

**Giải pháp**:
```java
// Option 1: Dùng WeakReference
private List<WeakReference<EventListener>> listeners = new ArrayList<>();

// Option 2: Bắt buộc có unregister() và document rõ responsibility
public void unregister(EventListener listener) {
    listeners.remove(listener);
}

// Option 3: Dùng Reactive/Event framework có lifecycle management
```

---

### Leak 3: ThreadLocal Không Được Remove

```java
class RequestHandler {
    // ThreadLocal được dùng rất phổ biến trong web frameworks
    private static final ThreadLocal<UserContext> userContext = new ThreadLocal<>();
    
    public void handleRequest(HttpRequest req) {
        userContext.set(new UserContext(req)); // SET
        try {
            processRequest();
        } finally {
            // QUÊ KHÔNG GỌI remove()!!! 
            // userContext.remove(); ← BẮT BUỘC PHẢI CÓ
        }
    }
}
```

**Tại sao nguy hiểm với Thread Pool?**: Thread Pool tái sử dụng threads. Khi request kết thúc mà không `remove()`, ThreadLocal value của request cũ vẫn còn trong thread → request tiếp theo của thread đó sẽ thấy data cũ (data leak giữa requests!) + memory không được giải phóng.

**Giải pháp**:
```java
// LUÔN LUÔN trong finally block:
finally {
    userContext.remove(); // Bắt buộc!
}
```

---

### Leak 4: Inner Class Giữ Reference Đến Outer Class

```java
class Activity {
    private byte[] largeData = new byte[1024 * 1024]; // 1MB
    
    // DANGER: Non-static inner class giữ ngầm reference đến Activity.this
    private class LargeTask extends AsyncTask {
        @Override
        protected void doInBackground() {
            // Task chạy lâu trong background
            // Activity.this.largeData vẫn không được GC dù Activity đã "done"
        }
    }
    
    public void start() {
        new LargeTask().execute(); // Task giữ reference đến Activity
    }
}
```

**Giải pháp**:
```java
// Dùng static inner class (không có implicit reference đến outer)
private static class LargeTask extends AsyncTask {
    // Dùng WeakReference nếu cần access outer
    private WeakReference<Activity> activityRef;
    
    LargeTask(Activity activity) {
        this.activityRef = new WeakReference<>(activity);
    }
}
```

---

### Leak 5: Connection/Resource Không Được Close

```java
public void readDatabase() throws SQLException {
    Connection conn = dataSource.getConnection();
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery("SELECT * FROM users");
    
    // Xử lý data...
    
    // QUÊN CLOSE! → Connection Pool exhausted
    // conn.close(); ← phải có!
}
```

**Giải pháp**: Dùng try-with-resources:
```java
try (Connection conn = dataSource.getConnection();
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT * FROM users")) {
    // Xử lý data
} // AutoCloseable tự đóng
```

---

## 4. Chẩn Đoán Memory Leak: Quy Trình Thực Chiến

### Bước 1: Nhận Diện Dấu Hiệu
- GC log: Full GC ngày càng thường xuyên hơn.
- Heap usage tăng dần theo thời gian không giảm.
- `java.lang.OutOfMemoryError: Java heap space`.

### Bước 2: Lấy Heap Dump
```bash
# Option 1: Khi OOM xảy ra (cấu hình sẵn trong JVM flags)
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heapdump.hprof

# Option 2: Chủ động lấy khi nghi ngờ
jmap -dump:format=b,file=/tmp/heapdump.hprof <PID>

# Option 3: Dùng jcmd
jcmd <PID> GC.heap_dump /tmp/heapdump.hprof
```

### Bước 3: Phân Tích Với Eclipse MAT
1. Mở heapdump.hprof trong Eclipse MAT.
2. Xem **Dominator Tree**: Objects nào chiếm nhiều heap nhất?
3. Xem **Leak Suspects Report**: MAT tự động phân tích và đề xuất candidates.
4. Xem **Path to GC Root**: Trace xem object bị giữ bởi GC Root nào?

### Bước 4: Confirm và Fix
Từ MAT trace, xác định được: "Object X (1M instances) bị giữ bởi static field Y trong class Z" → Fix class Z.

---

## 5. Time & Space Complexity

- Memory leak growth thường là O(requests) hoặc O(time) — tuyến tính theo số requests hoặc thời gian chạy.
- Heap dump thường 1-3x heap size → cần đủ disk space.
- MAT analysis: O(n log n) với n = number of objects, có thể mất vài phút cho heap dump lớn.

---

## 6. Interview Questions

**1. [Thực Chiến] Ứng dụng Java của bạn đang chạy ổn định 48 giờ thì bắt đầu xuất hiện Full GC liên tục và cuối cùng OOM. Quy trình chẩn đoán của bạn?**
- **Giải thích**: Bước 1: Thu thập GC logs từ 48h trước — xem heap usage trend, có tăng dần không? Bước 2: Lấy heap dump: `jmap -dump:format=b,file=dump.hprof <PID>`. Bước 3: Phân tích với MAT — xem Leak Suspects và Dominator Tree. Bước 4: Xem "Path to GC Root" của top objects — xác định GC Root nào đang giữ chúng. Bước 5: Map GC Root về source code → fix. Bước 6: Verify bằng cách chạy với leak canary test.

**2. [Mã Nguồn] Tại sao WeakReference, SoftReference giúp tránh memory leak? Phân biệt hai loại này.**
- **Giải thích**: **WeakReference**: Object bị GC ngay khi không còn strong reference nào giữ nó → phù hợp cho cache không quan trọng (WeakHashMap). **SoftReference**: Object chỉ bị GC khi JVM thực sự thiếu memory → phù hợp cho cache quan trọng muốn giữ lâu nhất có thể. Cả hai đều "tránh memory leak" vì GC có thể dọn chúng, khác với strong reference luôn giữ object sống.

**3. [Kiến Trúc] Một đồng nghiệp argue rằng: "Java có GC nên không cần lo memory leak". Bạn phản bác thế nào?**
- **Giải thích**: GC chỉ dọn objects không có reachable references từ GC roots. Nếu code của bạn vô tình giữ references đến objects không còn cần dùng (static collections, underegistered listeners, ThreadLocal không remove), GC sẽ không dọn chúng. Kết quả giống hệt memory leak trong C: memory tăng mãi cho đến OOM. Java memory leak khó debug hơn C vì không có explicit malloc/free để trace.

---

## 7. References & Cross References
- **See Also**: [234-OutOfMemoryError.md](234-OutOfMemoryError.md), [243-JVM-Diagnostics.md](243-JVM-Diagnostics.md), [249-JFR.md](249-JFR.md)
- **Tools**: Eclipse MAT, JProfiler, YourKit, VisualVM
- **Related**: [199-ThreadLocal.md](../10-Concurrency-Multithreading/199-ThreadLocal.md)
