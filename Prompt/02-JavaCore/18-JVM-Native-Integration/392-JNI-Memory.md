```yaml
Difficulty: Hard
Prerequisites:
  - 391-JNI
  - 337-JVM-Memory-Areas
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: High (Debug crash do Native Memory)
Java Version:
  - All versions
```

# 392 - Vùng Đất Vô Chủ (JNI Memory Management) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bài 391 đã cảnh báo rằng khi code C chạy qua JNI, nó hoạt động ở **Native Memory** — vùng RAM nằm ngoài tầm kiểm soát của Garbage Collector. 
Nếu bạn không hiểu rõ cách quản lý bộ nhớ ở vùng đất vô chủ này, ứng dụng của bạn sẽ bị rò rỉ RAM âm thầm hoặc sập không lời giải thích.

Kết thúc bài học, bạn sẽ phân biệt được 3 loại Tham chiếu JNI (Local, Global, Weak Global References) và quy tắc vàng "Ai cấp phát, Người đó giải phóng".

---

## 2. Ba Loại Tham Chiếu JNI (JNI References)

Khi code C nhận một Object Java từ JVM (Ví dụ: một chuỗi `jstring`), nó không nhận Object trực tiếp. Nó nhận một **Tham chiếu (Reference)** trỏ tới Object đó. JNI có 3 loại tham chiếu:

**1. Local Reference (Tham chiếu Cục bộ)**
- Mặc định, mọi tham chiếu JNI tạo ra đều là Local Reference.
- Nó **TỰ ĐỘNG BỊ HỦY** khi hàm native kết thúc (Return về Java).
- Nhưng nếu bạn tạo hàng ngàn Local Reference trong 1 vòng lặp bên trong hàm native (Ví dụ: lặp qua mảng Java, mỗi lần lấy 1 element), bạn sẽ làm tràn bảng Reference, gây lỗi `JNI ERROR: local reference table overflow`.
- **Giải pháp:** Trong vòng lặp, phải gọi `(*env)->DeleteLocalRef(env, localRef);` sau khi xài xong.

**2. Global Reference (Tham chiếu Toàn cục)**
- Bạn tự tạo bằng hàm `(*env)->NewGlobalRef(env, localRef);`.
- Nó **KHÔNG TỰ ĐỘNG HỦY**. Nó sống cho đến khi bạn chủ động gọi `(*env)->DeleteGlobalRef(env, globalRef);`.
- GC sẽ KHÔNG xóa Object Java mà Global Reference đang trỏ tới (Vì GC coi nó là một GC Root sống).
- **Nguy hiểm:** Quên xóa Global Reference = Memory Leak vĩnh viễn (Vừa leak Native, vừa giữ chết Object trên Heap Java).

**3. Weak Global Reference (Tham chiếu Toàn cục Yếu)**
- Tạo bằng `(*env)->NewWeakGlobalRef(env, localRef);`.
- Giống Global Reference, nhưng nó KHÔNG ngăn GC xóa Object. Nếu GC quyết định rằng Object đó không còn ai dùng (ngoại trừ cái Weak Ref này), GC sẽ xóa Object đó. Sau khi bị xóa, Weak Ref trở thành NULL.
- Thích hợp để làm Cache ở tầng Native.

---

## 3. Quy Tắc Vàng: "Ai Cấp Phát, Người Đó Giải Phóng"

Đây là quy tắc sống còn nhất khi viết code JNI:

- Nếu code C dùng `malloc()` để cấp phát bộ nhớ → Code C PHẢI gọi `free()`.
- Nếu code C dùng `GetStringUTFChars()` để lấy chuỗi C từ String Java → PHẢI gọi `ReleaseStringUTFChars()`.
- Nếu code C dùng `GetByteArrayElements()` → PHẢI gọi `ReleaseByteArrayElements()`.
- Nếu code C tạo `NewGlobalRef()` → PHẢI gọi `DeleteGlobalRef()`.

**Hậu quả khi vi phạm:**
- Không gọi `Release`: Object Java bị "Ghim" (Pinned) trên Heap, GC không dám di chuyển nó. Nếu ghim quá nhiều Object, Heap bị phân mảnh nghiêm trọng, GC chạy đến kiệt sức.
- Không gọi `free()`: RAM vật lý bị rò rỉ ở Native Memory. GC hoàn toàn mù tịt vì nó chỉ quản lý Heap Java. Lệnh `Runtime.getRuntime().totalMemory()` vẫn báo RAM Java bình thường, nhưng lệnh Linux `top` cho thấy Process Java đang ngốn 8GB RAM thực tế (Trong khi Heap chỉ 2GB). 2GB còn lại bị leak ở Native.

---

## 4. Critical Buffers: Direct ByteBuffer

Ngoài JNI thuần túy, Java còn cung cấp `java.nio.ByteBuffer.allocateDirect()` — một cách "hợp pháp hóa" việc cấp phát Native Memory từ bên trong code Java.

- `ByteBuffer.allocate(1024)`: Cấp phát 1KB trên **Heap Java** (GC quản lý).
- `ByteBuffer.allocateDirect(1024)`: Cấp phát 1KB trên **Native Memory** (GC KHÔNG trực tiếp quản lý).

Direct ByteBuffer cực kỳ nhanh cho I/O (Vì dữ liệu không cần Copy qua lại giữa Heap và Native). Nhưng nếu bạn tạo hàng ngàn Direct ByteBuffer mà không đóng, Native Memory sẽ cạn kiệt.
Giới hạn Native Memory cho Direct ByteBuffer được cấu hình bằng cờ: `-XX:MaxDirectMemorySize=256m`.

---

## 5. Interview Questions

**1. [Sự Cố] Ứng dụng Java chạy trên Linux. Cờ `-Xmx` đặt là 4GB. Nhưng lệnh `top` cho thấy Process Java đang dùng 7GB RSS (Resident Set Size). 3GB dư ra từ đâu?**
- **Giải thích**: 
3GB dư ra nằm ở **Native Memory (Off-Heap)**, bao gồm:
1. **Metaspace** (Chứa cấu trúc Class, thường 100-300MB).
2. **Thread Stacks** (Mỗi Thread ~1MB. 200 Threads = 200MB).
3. **JIT Code Cache** (Mã máy do JIT Compiler sinh ra, thường 50-200MB).
4. **Direct ByteBuffers** (Nếu ứng dụng dùng NIO hoặc Netty).
5. **JNI Native Memory** (Nếu ứng dụng hoặc thư viện gọi code C qua JNI).
6. **GC Internal Structures** (Bản đồ Region của G1 GC, Card Table...).

Cờ `-Xmx` chỉ giới hạn Heap Java. Mọi thứ khác nằm ngoài Heap. Đây là lý do tại sao khi chạy trên Docker, bạn phải để Container Memory lớn hơn `-Xmx` ít nhất 30-50%, nếu không Linux OOM Killer sẽ bắn chết Container.

---

## 6. References & Cross References
- **See Also**: [391-JNI.md](391-JNI.md), [393-JNI-Performance.md](393-JNI-Performance.md), [233-Memory-Leaks.md](../11-JVM-Internals-and-Performance/233-Memory-Leaks.md).
- **Concept**: JNI References, Local/Global/Weak, Native Memory, Direct ByteBuffer, Off-Heap.
