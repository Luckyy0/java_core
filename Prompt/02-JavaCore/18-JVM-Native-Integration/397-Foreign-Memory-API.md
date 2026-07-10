```yaml
Difficulty: Hard
Prerequisites:
  - 396-Foreign-Function-API
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: High (Quản lý Off-Heap Memory an toàn)
Java Version:
  - Java 22+ (Final)
```

# 397 - Đấu Trường Bộ Nhớ (Foreign Memory API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nửa còn lại của bộ đôi FFM là **Foreign Memory API**. Nếu Foreign Function API (Bài 396) lo việc GỌI HÀM C, thì Foreign Memory API lo việc **QUẢN LÝ VÙNG NHỚ NATIVE** (Off-Heap Memory) một cách an toàn.

Trước Panama, nếu bạn muốn thao tác với Native Memory, bạn phải dùng:
- `sun.misc.Unsafe` (Cực kỳ nguy hiểm, API nội bộ không chính thức).
- `ByteBuffer.allocateDirect()` (Hạn chế kích thước 2GB, khó quản lý vòng đời).
- JNI `malloc/free` (Phải viết code C).

Foreign Memory API thay thế TẤT CẢ những cách trên bằng 2 khái niệm thanh lịch: **MemorySegment** (Miếng bộ nhớ) và **Arena** (Đấu trường).

---

## 2. MemorySegment (Miếng Bộ Nhớ)

`MemorySegment` đại diện cho một vùng nhớ liên tục (Contiguous block of memory), có thể nằm trên **Heap Java** hoặc trên **Native Memory (Off-Heap)**.

Nó giải quyết triệt để 2 lỗi chết người của JNI/Unsafe:
1. **Bounds Checking (Kiểm tra biên):** Nếu bạn cố đọc/ghi ra ngoài kích thước vùng nhớ, JVM ném `IndexOutOfBoundsException` thay vì Segfault (Crash).
2. **Temporal Safety (An toàn vòng đời):** Nếu bạn cố truy cập một `MemorySegment` đã bị giải phóng (Arena đã đóng), JVM ném `IllegalStateException` thay vì đọc rác từ vùng nhớ đã được HĐH tái sử dụng.

```java
try (Arena arena = Arena.ofConfined()) {
    // Cấp phát 100 bytes trên Native Memory
    MemorySegment segment = arena.allocate(100);
    
    // Ghi số int (4 bytes) vào vị trí byte thứ 0
    segment.set(ValueLayout.JAVA_INT, 0, 42);
    
    // Đọc lại
    int value = segment.get(ValueLayout.JAVA_INT, 0);
    System.out.println(value); // 42
    
    // Ghi vượt biên? → Exception thay vì Crash!
    // segment.set(ValueLayout.JAVA_INT, 200, 99); // IndexOutOfBoundsException
}
// Arena đóng → 100 bytes Native Memory được giải phóng TỰ ĐỘNG
```

---

## 3. Arena (Đấu Trường Bộ Nhớ)

`Arena` là bộ quản lý vòng đời (Lifecycle Manager) cho các `MemorySegment`. Mọi Segment được cấp phát trong 1 Arena sẽ bị giải phóng KHI ARENA ĐÓNG CỬA.

Java cung cấp 3 loại Arena:

**1. `Arena.ofConfined()` (Đấu trường Giới hạn)**
- Chỉ cho phép Thread tạo ra nó truy cập. Nếu Thread khác cố gắng dùng Segment từ Arena này, JVM ném lỗi.
- Phải đóng thủ công bằng `try-with-resources` hoặc gọi `arena.close()`.
- **Dùng khi:** Một Thread thao tác độc lập với vùng nhớ (Phổ biến nhất).

**2. `Arena.ofShared()` (Đấu trường Chia sẻ)**
- Cho phép NHIỀU Thread cùng truy cập các Segment bên trong.
- Phải đóng thủ công.
- **Dùng khi:** Chia sẻ dữ liệu Native giữa các Thread (Ví dụ: Shared buffer).

**3. `Arena.ofAuto()` (Đấu trường Tự động)**
- Bộ nhớ sẽ được giải phóng khi GC phát hiện không còn ai tham chiếu tới Arena.
- Không cần gọi `close()`.
- **Dùng khi:** Bạn lười quản lý vòng đời (Nhưng mất quyền kiểm soát thời điểm giải phóng).

---

## 4. So Sánh Với `ByteBuffer.allocateDirect()`

| Tiêu chí | `ByteBuffer.allocateDirect()` | `MemorySegment` (Panama) |
|---|---|---|
| Kích thước tối đa | ~2GB (Giới hạn `int`) | **Không giới hạn** (Dùng `long`) |
| Bounds Checking | ✅ Có | ✅ Có |
| Temporal Safety | ❌ Không (Có thể truy cập sau khi free) | ✅ Có (Arena kiểm soát) |
| Thread Safety | 🟡 Phức tạp | ✅ Rõ ràng (Confined/Shared) |
| Quản lý vòng đời | ❌ Phụ thuộc GC (Không xác định) | ✅ Tường minh qua Arena |

---

## 5. Interview Questions

**1. [Kiến Trúc] Tại sao `Arena.ofConfined()` được khuyến khích dùng nhất? Tại sao nó chặn các Thread khác truy cập?**
- **Giải thích**: 
Lý do là **Performance (Hiệu năng)** và **Safety (An toàn)**.
- Nếu Arena cho phép nhiều Thread cùng truy cập, JVM phải thêm cơ chế Synchronization (Khóa đồng bộ) vào mỗi lần đọc/ghi MemorySegment để đảm bảo tính nhất quán. Điều này làm chậm đáng kể.
- `Confined Arena` biết chắc chỉ có 1 Thread sở hữu, nên nó BỎ QUA hoàn toàn mọi cơ chế khóa. Tốc độ đọc/ghi gần như bằng `Unsafe.putInt()` (Cực nhanh).
- Nó cũng ngăn chặn lỗi Race Condition: Nếu Thread A đang ghi dữ liệu vào Segment, Thread B cũng ghi, dữ liệu sẽ bị hỏng. Confined Arena chặn điều này ngay từ đầu.

---

## 6. References & Cross References
- **See Also**: [396-Foreign-Function-API.md](396-Foreign-Function-API.md), [392-JNI-Memory.md](392-JNI-Memory.md).
- **Concept**: Foreign Memory API, MemorySegment, Arena, Off-Heap Memory, Bounds Checking.
