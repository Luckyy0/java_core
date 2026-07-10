```yaml
Difficulty: Hard
Prerequisites:
  - 230-ZGC
  - 229-G1GC
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Thường hỏi để so sánh với ZGC, đặc biệt ở Red Hat/JBoss ecosystem)
Production Importance: High (GC mặc định của OpenJDK từ một số distro, phổ biến trong cloud-native)
Java Version:
  - Java 12 (Experimental, OpenJDK/Red Hat)
  - Java 15 (Production Ready)
```

# 231 - Đồng Minh Của ZGC (Shenandoah GC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

ZGC không phải là người duy nhất chiến đấu cho low-latency. Trong khi team Oracle phát triển ZGC, team **Red Hat** đồng thời phát triển **Shenandoah GC** — một bộ dọn rác low-latency khác, được tích hợp vào OpenJDK từ Java 12.

Hai GC này có cùng mục tiêu (pause < 10ms) nhưng đi theo **2 con đường kỹ thuật hoàn toàn khác nhau**.

Kết thúc bài học, bạn sẽ hiểu cách tiếp cận độc đáo của Shenandoah qua **Brooks Pointers** và **Concurrent Compaction**, phân biệt được sự khác nhau với ZGC, và biết khi nào nên dùng cái nào.

---

## 2. Con Đường Riêng: Brooks Pointers (Thay vì Colored Pointers)

Shenandoah không dùng Colored Pointers trong 64-bit address space như ZGC. Thay vào đó, nó dùng một kỹ thuật gọi là **Brooks Pointer** (đặt tên theo nhà khoa học Rodney A. Brooks).

### Ý tưởng của Brooks Pointer

Trước mỗi object trên heap, Shenandoah chèn thêm một **word 8 bytes** gọi là Brooks Pointer. Đây là một **self-referential forwarding pointer**:

```
Memory Layout với Shenandoah:

Normal Object (không bị relocate):
┌─────────────────┬──────────────────────────────┐
│ Brooks Ptr (8B) │ Object Header + Fields ...    │
│ → trỏ về chính │                               │
│   nó (self)     │                               │
└─────────────────┴──────────────────────────────┘
   ↑ thường là địa chỉ của object chính nó

Sau khi relocate (copy sang địa chỉ mới):
Old Location:
┌─────────────────┬──────────────────────────────┐
│ Brooks Ptr (8B) │ (garbage)                     │
│ → trỏ tới địa  │                               │
│   chỉ MỚI       │                               │
└─────────────────┴──────────────────────────────┘

New Location:
┌─────────────────┬──────────────────────────────┐
│ Brooks Ptr (8B) │ Object Header + Fields ...    │
│ → trỏ về chính │                               │
│   nó (self)     │                               │
└─────────────────┴──────────────────────────────┘
```

### Cơ chế hoạt động

- Khi App Thread truy cập một object, nó đi qua Brooks Pointer.
- Nếu Brooks Ptr trỏ về chính nó → Object chưa bị di dời → truy cập bình thường.
- Nếu Brooks Ptr trỏ sang địa chỉ khác → Object đã bị di dời → **tự động redirect** sang địa chỉ mới.

Điều này tương tự Load Barrier của ZGC nhưng về mặt khái niệm **đơn giản hơn** và không cần thay đổi cách xử lý pointer.

### Chi phí của Brooks Pointer

- Mỗi object tốn thêm 8 bytes overhead.
- Mỗi lần truy cập field cần thêm 1 level of indirection (dereference qua Brooks Ptr).
- **Memory overhead cao hơn ZGC một chút** vì phải lưu Brooks Ptr cho mọi object.

---

## 3. Concurrent Compaction: Di Dời Song Song Kiểu Shenandoah

Giống ZGC, Shenandoah thực hiện **evacuation (relocation) concurrent** — tức là copy objects sang vùng nhớ mới trong khi App Thread vẫn chạy.

### Vấn đề kỹ thuật: "Two Copies Problem"

Khi Shenandoah đang copy object từ địa chỉ cũ sang địa chỉ mới:
- App Thread có thể ghi vào **bản cũ** (old copy).
- GC Thread đang đọc/ghi vào **bản mới** (new copy).
- → Nếu không có cơ chế đồng bộ, dữ liệu có thể bị mất!

### Giải pháp: Read/Write Barriers kết hợp CAS

Shenandoah dùng cả **Read Barrier** và **Write Barrier**:

- **Read Barrier**: Khi đọc reference → check Brooks Ptr → redirect nếu cần.
- **Write Barrier** (SATB - Snapshot At The Beginning): Đảm bảo mọi thay đổi trong quá trình concurrent marking đều được ghi nhận.

Khi có xung đột (App Thread và GC Thread cùng ghi vào một object), Shenandoah dùng **Compare-And-Swap (CAS)** để giải quyết: bên nào CAS thắng thì giữ lại, bên thua phải retry.

---

## 4. Vòng Đời Của Một Chu Kỳ Shenandoah GC

```
Phase                           | STW? | Mô tả
--------------------------------|------|-------------------------------------------
1. Init Mark                    | YES  | < 1ms. Scan GC roots.
2. Concurrent Mark              | NO   | Song song. Mark all live objects (SATB).
3. Final Mark                   | YES  | < 1ms. Xử lý remaining references.
4. Concurrent Cleanup           | NO   | Song song. Reclaim empty regions.
5. Concurrent Evacuation        | NO   | Song song. Copy live objects. (★ Key phase)
6. Init Update Refs             | YES  | < 1ms. Pause ngắn để bắt đầu update refs.
7. Concurrent Update References | NO   | Song song. Update tất cả pointers.
8. Final Update Refs            | YES  | < 1ms. Xử lý remaining roots.
9. Concurrent Cleanup           | NO   | Song song. Reclaim regions đã evacuate.
```

**4 STW pauses** (nhiều hơn ZGC 1 chút) nhưng mỗi pause vẫn < 1ms.

---

## 5. So Sánh Shenandoah vs ZGC

| Tiêu Chí | Shenandoah | ZGC |
| :--- | :--- | :--- |
| **Cơ chế relocation** | Brooks Pointer (indirection word) | Colored Pointers (metadata trong address bits) |
| **Barrier type** | Read + Write Barrier | Load Barrier |
| **Memory overhead/object** | +8 bytes (Brooks Ptr) | Nhỏ hơn (chỉ bits trong pointer) |
| **Max heap** | Không giới hạn cứng (phụ thuộc OS) | 16TB |
| **Min Java (prod)** | Java 15 | Java 15 |
| **Vendor** | Red Hat / OpenJDK | Oracle |
| **CompressedOops** | Hỗ trợ (với giới hạn) | Java 21+ |
| **32-bit support** | Có (phiên bản hạn chế) | Không |
| **Generational** | Đang phát triển | Java 21 (Generational ZGC) |

---

## 6. Cấu Hình Shenandoah

```bash
# Bật Shenandoah (phải dùng OpenJDK, không có trong Oracle JDK)
java -XX:+UseShenandoahGC \
     -Xms4g -Xmx4g \
     -XX:ShenandoahGCHeuristics=adaptive \
     -Xlog:gc*:file=shenandoah.log \
     MyApp

# Các heuristic modes:
# adaptive (default): Tự điều chỉnh theo workload.
# static: GC chạy theo schedule cứng.
# compact: Ưu tiên compact hơn throughput.
# aggressive: Luôn luôn GC, pause thấp nhất nhưng throughput thấp.
# passive: Chỉ GC khi thực sự cần (dùng để debug/benchmark).
```

---

## 7. Time & Space Complexity

- **Pause Time**: O(GC roots) — tương tự ZGC, không phụ thuộc heap size.
- **Memory overhead**: Higher than ZGC do Brooks Pointer (+8 bytes/object). Với workload nhiều tiny objects có thể tốn thêm 5-10% RAM.
- **CPU overhead**: Higher than ZGC do cần cả Read và Write Barrier (ZGC chỉ Load Barrier). Throughput thường thấp hơn ZGC ~3-8%.

---

## 8. Interview Questions

**1. [Kiến Trúc] Giải thích tại sao Shenandoah dùng một word riêng biệt (Brooks Pointer) thay vì dùng Colored Pointers như ZGC. Ưu và nhược điểm của mỗi approach là gì?**
- **Giải thích**: Brooks Pointer: Ưu điểm — đơn giản về khái niệm, không cần thay đổi cấu trúc pointer nên compatible với CompressedOops và 32-bit. Nhược điểm — tốn 8 bytes extra per object, thêm 1 level indirection khi access. Colored Pointers (ZGC): Ưu điểm — không tốn extra memory per object, nhanh hơn vì không cần dereference thêm. Nhược điểm — chỉ hoạt động trên 64-bit, không tương thích CompressedOops (đến Java 21).

**2. [Thực Chiến] Trong môi trường production trên Red Hat Enterprise Linux, bạn có xu hướng chọn Shenandoah hay ZGC? Tại sao?**
- **Giải thích**: Xu hướng chọn Shenandoah trên RHEL vì: (1) Red Hat là chủ sở hữu và người bảo trì chính của Shenandoah → được test kỹ trên RHEL và Red Hat OpenJDK distributions. (2) RHEL thường dùng OpenJDK, nơi Shenandoah được tích hợp tốt. (3) Support contract với Red Hat sẽ hỗ trợ Shenandoah tốt hơn. Chọn ZGC nếu: dùng Oracle JDK chính thức, hoặc cần heap > hàng trăm GB, hoặc cần Generational GC (Java 21 ZGC).

**3. [Mã Nguồn] Tại sao Shenandoah cần 4 STW pauses trong một GC cycle (nhiều hơn ZGC 1 pause), nhưng tổng thời gian pause vẫn tương đương ZGC?**
- **Giải thích**: Shenandoah cần thêm phase "Init Update Refs" và "Final Update Refs" để quản lý việc update tất cả references sau evacuation — đây là bước mà ZGC xử lý ngầm trong các phases khác thông qua Load Barrier self-healing. Tuy nhiên mỗi pause của Shenandoah cũng < 1ms vì chỉ scan roots. Tổng thời gian pause tương đương vì từng individual pause rất ngắn.

---

## 9. References & Cross References
- **See Also**: [230-ZGC.md](230-ZGC.md), [232-GC-Tuning.md](232-GC-Tuning.md)
- **Official**: [Shenandoah GC Wiki](https://wiki.openjdk.org/display/shenandoah)
- **JEP**: JEP 189 (Shenandoah), JEP 379 (Shenandoah Production)
