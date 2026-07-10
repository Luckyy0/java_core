```yaml
Difficulty: Hard
Prerequisites:
  - 363-Memory-Leaks-in-Java
  - 359-JVM-Flags-Options
Estimated Reading Time: 15 min
Estimated Practice Time: 30 min (Tải Eclipse MAT và tự phân tích file Heap Dump)
Interview Frequency: High (Tình huống giả định khi phỏng vấn Senior)
Production Importance: Extreme (Kỹ năng tối thượng để giải cứu Server sập)
Java Version:
  - All versions
```

# 364 - Bức Tranh Toàn Cảnh OOM (OutOfMemoryError Analysis) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sáng sớm, bạn nhận được cảnh báo: Server Production bị sập. Mở File Log lên, đập vào mắt bạn là một dòng đỏ chót: `java.lang.OutOfMemoryError` (gọi tắt là OOM).

Người nghiệp dư sẽ lập tức lên mạng tìm cách gắn cờ `-Xmx` để bơm thêm RAM cho Server, rồi Restart. Server sống lại được 2 tiếng, sau đó lại OOM và sập tiếp.
Người chuyên nghiệp hiểu rằng OOM chỉ là TRIỆU CHỨNG, không phải là BỆNH. Bạn phải mổ tử thi (Phân tích Heap Dump) để tìm ra Tế bào ung thư.

Kết thúc bài học, bạn sẽ phân biệt được 4 loại thông báo OOM khác nhau, và quy trình sử dụng Eclipse MAT (Memory Analyzer Tool) để tìm ra dòng code gây án.

---

## 2. 4 Dạng Thông Báo OOM Thường Gặp

Khi JVM văng OOM, đừng vội hoảng sợ. Hãy đọc kỹ Dòng Text đi kèm đằng sau nó. Khác biệt một chữ là khác biệt cả bầu trời.

**1. `OutOfMemoryError: Java heap space` (Phổ biến nhất)**
- **Triệu chứng:** Xảy ra ở Bãi rác khổng lồ (Heap Area). 
- **Nguyên nhân:** Có thể do cấu hình cấp RAM `-Xmx` quá nhỏ. Hoặc do bạn truy vấn DB một phát lấy lên 10 triệu dòng. Hoặc do bị Memory Leak (Biến tĩnh ăn RAM không nhả - Bài 363).

**2. `OutOfMemoryError: GC Overhead limit exceeded`**
- **Triệu chứng:** Đây là tiếng thét tuyệt vọng của Garbage Collector. 
- **Nguyên nhân:** JVM đang dùng hơn **98% thời gian của CPU** CHỈ ĐỂ CHẠY GC quét rác, nhưng sau khi quét xong, nó chỉ thu hồi được **ít hơn 2%** lượng RAM. 
Tình trạng này kéo dài liên tục, ứng dụng không thể nhúc nhích được nữa. JVM quyết định "Rút ống thở", tự sát luôn để giải thoát thay vì sống lay lắt đơ cứng. (Nguyên nhân lõi thường giống hệt lỗi số 1).

**3. `OutOfMemoryError: Metaspace`**
- **Triệu chứng:** Xảy ra ở Method Area (Chứa cấu trúc Class). 
- **Nguyên nhân:** Bạn Load quá nhiều Class mới vào hệ thống (Ví dụ: Lỗi khi dùng Reflection đẻ ra class ảo liên tục, hoặc Cấu hình Tomcat nạp lại WebApp quá nhiều lần không xóa class cũ). Cần điều chỉnh `-XX:MaxMetaspaceSize`.

**4. `OutOfMemoryError: unable to create new native thread`**
- **Triệu chứng:** Không liên quan gì đến Heap Java. Liên quan đến RAM vật lý của Hệ điều hành.
- **Nguyên nhân:** Hệ điều hành quy định mỗi Thread được cấp một cái Stack riêng (Khoảng 1MB). Code của bạn có lỗi vòng lặp tạo ra quá nhiều Thread liên tục (Ví dụ lên tới 5000 Threads). Hệ điều hành cạn sạch RAM vật lý, từ chối cấp phát tiếp. JVM văng lỗi sập mạng.

---

## 3. Quy Trình Phá Án: Phân Tích Heap Dump Bằng Eclipse MAT

Giả sử Server của bạn bị lỗi số 1 hoặc số 2. Quy trình phá án diễn ra như sau:

**Bước 1: Thu thập Tử Thi (Heap Dump)**
- Nếu bạn có cài cờ `-XX:+HeapDumpOnOutOfMemoryError` (Bài 359). Trước khi chết, JVM đã kịp nhả ra một file `java_pid1234.hprof` lưu ở ổ cứng Server.
- Nếu không có cờ đó, bạn phải canh lúc Server đang thoi thóp (Sắp chết) để gõ lệnh `jmap -dump:live,format=b,file=heap.hprof <PID>`.

**Bước 2: Mang về Phòng Thí Nghiệm (Tải Eclipse MAT)**
- Tải file `heap.hprof` từ Server về máy tính cá nhân (Nó có thể nặng bằng đúng dung lượng Heap, ví dụ 4GB).
- Không bao giờ mở file này bằng trình Text. Hãy tải công cụ chuyên dụng: **Eclipse MAT (Memory Analyzer Tool)**.

**Bước 3: Mổ Tử Thi (Đọc Report của MAT)**
Khi ném file vào MAT, công cụ này sẽ tự động chạy thuật toán quét và in ra một màn hình trang chủ gọi là **"Leak Suspects Report" (Báo Cáo Kẻ Tình Nghi Rò Rỉ)**.
Báo cáo này cực kỳ thông minh, nó có Biểu đồ hình Bánh (Pie Chart) chỉ đích danh kẻ thủ ác. Ví dụ nó sẽ ghi:
> *Kẻ Tình Nghi Số 1: "Class `com.lucky.CacheManager` đang nắm giữ 2GB (Chiếm 80% RAM toàn hệ thống) thông qua biến `static HashMap data`. Đề nghị kiểm tra Class này."*

Bạn mở Source code `CacheManager.java` lên, xem lại logic, và tìm thấy lỗi quên xóa Cache. Vụ án phá xong!

---

## 4. Retained Size vs Shallow Size (Từ Khóa Phỏng Vấn MAT)

Khi soi chi tiết từng Object trong Eclipse MAT, bạn sẽ thấy 2 cột dung lượng. Nếu không hiểu khái niệm này, bạn sẽ đọc sai kết quả.

- **Shallow Size (Kích thước Nông):** Dung lượng CỦA CHÍNH BẢN THÂN CÁI OBJECT ĐÓ. (Ví dụ: Một cái vỏ List (ArrayList) rỗng chỉ tốn khoảng 24 bytes).
- **Retained Size (Kích thước Cầm Giữ):** Bằng (Shallow Size của Object) + (Tổng Shallow Size của TOÀN BỘ CÁC OBJECT CON mà nó đang nắm giữ, nếu xóa Object mẹ này đi thì các Object con đó cũng được giải phóng theo).

**Lưu ý sinh tử:** Khi tìm thủ phạm gây OOM, ta KHÔNG quan tâm đến Shallow Size, mà phải Xếp hạng List theo cột **RETAINED SIZE** lớn nhất từ trên xuống dưới. (Vì cái vỏ ArrayList chỉ 24 bytes, nhưng Retained Size của nó khi chứa 1 triệu User có thể lên tới 2GB).

---

## 5. Interview Questions

**1. [Kiến Trúc] Lỗi OOM có phải là một Exception bình thường không? Nếu tôi viết một khối `try-catch (Exception e)` bao quanh vòng lặp gây tốn RAM, tôi có thể cứu Server khỏi bị sập OOM không?**
- **Giải thích**: 
Hoàn toàn KHÔNG THỂ CỨU!
OOM là một lỗi kế thừa từ cây gia phả `java.lang.Error`, CHỨ KHÔNG PHẢI kế thừa từ `java.lang.Exception`.
Khối lệnh `catch (Exception e)` của bạn chỉ bắt được các lỗi thuộc họ Exception. Nó sẽ "trơ mắt ếch" nhìn OOM bay xuyên qua và làm sập Thread.
Ngay cả khi bạn cố chấp viết mã hiểm độc: `catch (Error e)` hoặc `catch (Throwable t)` để bắt được nó, ứng dụng vẫn có khả năng cao BỊ LIỆT một nửa (Ví dụ mất khả năng tạo thêm bất kỳ Object nào, các luồng khác cũng chết chùm do Heap không còn 1 byte trống). JVM đã ném ra OOM thì đó là "Bản án tử hình", cách duy nhất là Restart.

---

## 6. References & Cross References
- **See Also**: [363-Memory-Leaks-in-Java.md](363-Memory-Leaks-in-Java.md), [360-Monitoring-Tools.md](360-Monitoring-Tools.md).
- **Concept**: OutOfMemoryError, Heap Dump, Eclipse MAT, Retained Heap, Shallow Heap, Leak Suspects.
