```yaml
Difficulty: Medium
Prerequisites:
  - 218-Java-Memory-Areas
  - 233-Memory-Leaks
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: High (Câu hỏi bắt buộc mọi Java interview, từ Junior đến Senior)
Production Importance: Extreme (OOM = server crash = incident)
Java Version:
  - Applicable to all Java versions
```

# 234 - Cơn Lũ Bộ Nhớ (OutOfMemoryError) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

`OutOfMemoryError` (OOM) là cơn ác mộng của mọi Java developer production. Nó xảy ra khi JVM không thể cấp phát thêm bộ nhớ. Nhưng OOM không phải chỉ có một loại — **có ít nhất 7 loại OOM khác nhau**, mỗi loại xảy ra ở một vùng nhớ khác nhau và cần cách xử lý khác nhau.

Kết thúc bài học, bạn sẽ nhận diện ngay được loại OOM nào xảy ra qua error message, biết nguyên nhân và cách chữa từng loại, và cấu hình JVM để bắt heap dump tự động khi OOM.

---

## 2. Bản Đồ 7 Loại OutOfMemoryError

### OOM 1: `Java heap space`
```
java.lang.OutOfMemoryError: Java heap space
```
**Ý nghĩa**: Heap (Young Gen + Old Gen) đầy, không thể allocate object mới dù sau khi Full GC.

**Nguyên nhân**:
- Heap quá nhỏ (`-Xmx` thấp).
- Memory leak (xem bài 233).
- Quá nhiều large objects cùng lúc.

**Chữa**:
```bash
-Xmx4g  # Tăng heap
-XX:+HeapDumpOnOutOfMemoryError  # Lấy heap dump để phân tích
```

---

### OOM 2: `Metaspace`
```
java.lang.OutOfMemoryError: Metaspace
```
**Ý nghĩa**: Metaspace (lưu class metadata) đầy.

**Nguyên nhân**:
- Load quá nhiều classes (framework như Groovy, JSP engine compile nhiều classes).
- ClassLoader leak — class được load nhưng ClassLoader không bị GC.
- Dynamic class generation không giới hạn.

**Chữa**:
```bash
-XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m  # Giới hạn Metaspace
# Kiểm tra class loading: jcmd <PID> VM.class_histogram
```

---

### OOM 3: `GC overhead limit exceeded`
```
java.lang.OutOfMemoryError: GC overhead limit exceeded
```
**Ý nghĩa**: JVM đang dành hơn **98% thời gian** để chạy GC nhưng chỉ thu hồi được < 2% heap → JVM kết luận "vô dụng" và ném OOM.

**Nguyên nhân**: Heap gần đầy hoàn toàn, thường do memory leak giai đoạn cuối.

**Chữa**: Giải quyết root cause (tăng heap hoặc fix memory leak). Có thể tắt check này (không khuyến nghị): `-XX:-UseGCOverheadLimit`.

---

### OOM 4: `Direct buffer memory`
```
java.lang.OutOfMemoryError: Direct buffer memory
```
**Ý nghĩa**: Java NIO's DirectByteBuffer đầy — vùng nhớ native ngoài heap.

**Nguyên nhân**:
- Nhiều `ByteBuffer.allocateDirect()` mà không free.
- Netty hoặc NIO framework tạo quá nhiều direct buffers.

**Chữa**:
```bash
-XX:MaxDirectMemorySize=1g  # Giới hạn direct memory
# Theo dõi: jcmd <PID> VM.native_memory
```

---

### OOM 5: `Unable to create new native thread`
```
java.lang.OutOfMemoryError: unable to create new native thread
```
**Ý nghĩa**: OS không thể tạo thêm threads mới.

**Nguyên nhân**:
- Quá nhiều threads (OS limit thường 32K-64K threads per process).
- Mỗi thread tốn 512KB - 1MB stack memory.
- Thread leak — threads tạo ra nhưng không kết thúc.

**Chữa**:
```bash
-Xss256k  # Giảm stack size per thread
# Kiểm tra: jcmd <PID> Thread.print | grep "Thread " | wc -l
```

---

### OOM 6: `Requested array size exceeds VM limit`
```
java.lang.OutOfMemoryError: Requested array size exceeds VM limit
```
**Ý nghĩa**: Cố tạo array > 2GB (Integer.MAX_VALUE elements).

**Nguyên nhân**: Bug trong code — tính toán sai kích thước array (ví dụ `new int[Integer.MAX_VALUE]`).

---

### OOM 7: `Kill process or sacrifice child`
```
java.lang.OutOfMemoryError: kill process or sacrifice child
```
**Ý nghĩa**: Linux OOM Killer can thiệp — OS thiếu RAM, kill process để cứu system.

**Nguyên nhân**: JVM dùng nhiều RAM hơn container/system memory limit.

**Chữa**: Set `-Xmx` phù hợp với container limit (70-80%), dùng `-XX:+UseContainerSupport`.

---

## 3. Cấu Hình Phòng Thủ Bắt Buộc Trong Production

```bash
# LUÔN LUÔN có các flags này trong production:
-XX:+HeapDumpOnOutOfMemoryError          # Tự động heap dump khi OOM
-XX:HeapDumpPath=/var/log/java/          # Nơi lưu heap dump
-XX:+ExitOnOutOfMemoryError              # Exit ngay khi OOM (container sẽ restart)
-XX:+CrashOnOutOfMemoryError             # Hoặc crash dump để debug
-XX:OnOutOfMemoryError="kill -9 %p"     # Kill process (với container orchestration)
```

---

## 4. Interview Questions

**1. [Thực Chiến] Ứng dụng bạn bị OOM với message "unable to create new native thread". Quy trình xử lý?**
- **Giải thích**: Bước 1: `jcmd <PID> Thread.print | wc -l` — đếm số threads hiện tại. Bước 2: `jcmd <PID> Thread.print` — xem threads nào đang làm gì (blocked? waiting?). Bước 3: Tìm pattern — có thread nào bị stuck trong loop không? Thread Pool có đang exhausted không? Bước 4: Fix — giảm thread creation (dùng thread pool), fix thread leak, tăng OS limit (`ulimit -u`), giảm stack size per thread (`-Xss`).

**2. [Kiến Trúc] Tại sao `-XX:+ExitOnOutOfMemoryError` là best practice trong container environment nhưng lại không tốt trong môi trường VM truyền thống?**
- **Giải thích**: Trong container (Kubernetes): Khi OOM, container exit → Kubernetes tự restart container → service recover nhanh, không cần manual intervention. Trong VM truyền thống: Khi OOM, process exit → không có gì restart lại → service down cho đến khi ops team phát hiện và restart. Trong VM cần thêm process supervisor (systemd, supervisor) hoặc health check để restart.

**3. [Mã Nguồn] Phân biệt `java.lang.OutOfMemoryError` và `java.lang.StackOverflowError`. Chúng xảy ra ở vùng nhớ nào?**
- **Giải thích**: `OutOfMemoryError`: Xảy ra ở **Heap**, **Metaspace**, **Direct Memory**, hoặc **Native Memory**. `StackOverflowError`: Xảy ra ở **JVM Stack** — mỗi method call tạo một stack frame, nếu đệ quy quá sâu (không có base case), stack frame lấp đầy thread stack → StackOverflowError.

---

## 5. References & Cross References
- **See Also**: [235-StackOverflowError.md](235-StackOverflowError.md), [233-Memory-Leaks.md](233-Memory-Leaks.md), [218-Java-Memory-Areas.md](218-Java-Memory-Areas.md)
- **Tools**: Eclipse MAT, jmap, jcmd
