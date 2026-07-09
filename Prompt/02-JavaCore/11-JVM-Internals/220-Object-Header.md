---
Difficulty: Expert
Prerequisites: 
  - Object Memory Layout
  - Concurrency Basics (synchronized)
Estimated Reading Time: 35 min
Interview Frequency: Medium
Production Importance: High
Java Version: 
  - 8
  - 15 (Biased Locking deprecated)
---

# Phần 11: JVM Internals & Performance
# 220 - Bức màn bí ẩn của Object Header

**Mức độ quan trọng:** ★★★★☆ Rất quan trọng
**Lý do:** Khi bạn gọi `hashCode()`, JVM không tính toán lại mỗi lần mà nó lưu ở đâu? Khi bạn dùng khối `synchronized`, JVM dùng cái gì để làm Khóa (Lock)? Câu trả lời quy tụ về duy nhất một cấu trúc huyền thoại của HotSpot JVM: **Object Header**.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
Mọi Object trên Java Heap đều đội trên đầu một "chiếc mũ" dữ liệu tên là **Object Header**. Cấu trúc này không do bạn viết ra, mà do JVM tự động cấy vào. Nó phục vụ 3 chức năng chính: Dọn rác (GC), Đa luồng (Concurrency/Locking), và Định danh Kiểu dữ liệu (Type identity).

### 1.2. Kích thước mặc định
Trên máy ảo 64-bit với cờ nén con trỏ (CompressedOops) mặc định được bật, Object Header chiếm đúng **12 bytes**. Bao gồm:
- **Mark Word (8 bytes):** Lưu trạng thái động của Object (Lock, GC).
- **Klass Pointer (4 bytes):** Con trỏ trỏ về Method Area để JVM biết "Object này thuộc Class nào?".

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Phân tích Mark Word (Linh hồn của Đa luồng)
**Mark Word** có 64 bits (8 bytes), nhưng nó hoạt động như một cỗ máy đa hình (Union/Multiplexing). Tùy vào trạng thái của 2 bit cuối (Khóa Lock), 62 bit còn lại sẽ mang ý nghĩa khác nhau để tiết kiệm bộ nhớ:

1. **Trạng thái Bình thường (Normal/Unlocked - `01`):**
   - Lưu trữ `hashCode` (31 bits).
   - Lưu trữ tuổi của Object phục vụ GC (`GC Age` - 4 bits).
   - Bit Biased lock là `0`.

2. **Trạng thái Khóa Thiên vị (Biased Locking - `01` nhưng Biased bit = 1):**
   - Thay vì lưu hashCode, nó ghi đè **Thread ID** của Thread đang nắm giữ khối `synchronized`. Tối ưu cực mạnh cho trường hợp 1 Thread ra vào khối đồng bộ nhiều lần mà không cần gọi lệnh Khóa HĐH (OS Mutex).

3. **Trạng thái Khóa Nhẹ (Lightweight Locked - `00`):**
   - Xảy ra khi có 2 Thread tranh chấp nhẹ. Mark Word bị ghi đè thành con trỏ trỏ vào Stack của Thread chiến thắng.

4. **Trạng thái Khóa Nặng (Heavyweight Locked - `10`):**
   - Tranh chấp khốc liệt đa luồng. Mark Word trở thành con trỏ trỏ vào `ObjectMonitor` (Một cấu trúc của HĐH). Ứng dụng bị chậm hẳn đi vì các Thread thua cuộc bị OS chặn (Blocked).

5. **Trạng thái Bị Thu hồi (Marked for GC - `11`):**
   - Báo cho Garbage Collector biết object này chuẩn bị xuống lỗ.

### 2.2. Phân tích Klass Pointer
Klass Pointer lưu địa chỉ bộ nhớ trỏ ngược về siêu dữ liệu Class (Class metadata nằm ở Metaspace). Nhờ con trỏ này, khi bạn gọi lệnh `obj instanceof User`, JVM kiểm tra Klass Pointer và trả về true/false trong chớp mắt. Lệnh gọi hàm Đa hình (Polymorphism / Virtual Method Dispatch) cũng phải tra bảng v-table thông qua con trỏ này.

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Xung đột HashCode và Biased Locking
Vì Mark Word lưu cả 2 thứ trên cùng một vị trí 64-bit, nếu bạn đã gọi hàm `hashCode()` của Object, JVM phải lưu mã băm vĩnh viễn. Lúc này, Object đó **MẤT VĨNH VIỄN** khả năng sử dụng Biased Locking (Khóa Thiên Vị) vì không còn chỗ để lưu Thread ID nữa. Nếu gọi `synchronized`, nó lập tức leo thang lên Khóa Nhẹ (Lightweight Lock). Đây là một thiết kế đánh đổi cực đoan của kỹ sư Oracle để giữ Header chỉ tốn 8 bytes.

### 3.2. Lời chia tay Biased Locking (JEP 374)
Từ Java 15, Biased Locking bị **Deprecated** và tắt mặc định. 
Lý do: CPU máy tính hiện đại thực hiện các lệnh nguyên tử (CAS) đã quá nhanh so với thời kỳ 1990. Mã C++ xử lý Biased Locking trong JVM quá rối rắm và gây lỗi hỏng hệ thống, trong khi hiệu suất đem lại không còn đáng kể ở các kiến trúc vi xử lý đời mới.

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Hiện tượng False Sharing (Chia sẻ giả)
Hệ thống Cache L1/L2 của CPU đọc RAM theo các khối 64-bytes gọi là **Cache Line**.
Giả sử có 2 biến `volatile int a` và `volatile int b` của 2 Object nằm sát nhau trên RAM. Vì Header tốn 12 bytes, các biến dễ dàng rớt chung vào 1 khối 64-bytes.
Khi Thread 1 sửa `a`, CPU sẽ đánh dấu toàn bộ Cache Line là vô hiệu (Invalidate). Kéo theo Thread 2 dù chỉ đọc `b` cũng bị CPU ép phải quét lại RAM chậm chạp.
**Cách fix:** Các thư viện High-Frequency Trading như Disruptor dùng Annotation `@Contended` (Hoặc nhét thêm các trường rác `long p1, p2...`) để bơm phồng kích thước Object, đẩy chúng sang 2 Cache Line cách ly nhau hoàn toàn.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:** 
- **Câu hỏi:** GC Age (Tuổi của đối tượng dùng trong Garbage Collector) được lưu ở đâu? Kích thước bao nhiêu bit? Ý nghĩa của nó?
- **Trả lời:** Lưu ở bên trong Mark Word của Object Header. Kích thước 4 bits. Có nghĩa là độ tuổi tối đa một Object có thể đạt tới là $2^4 - 1 = 15$. Đây là lý do tham số `-XX:MaxTenuringThreshold` (Số lần sống sót qua GC để thăng cấp lên dải Old Generation) lớn nhất chỉ được phép set là 15.

**Câu 2:** 
- **Câu hỏi:** Khối `synchronized(obj) {}` hoạt động dưới đáy JVM như thế nào?
- **Trả lời:** JVM thao tác trực tiếp lên Mark Word của biến `obj`. Nó cố gắng đổi trạng thái các bit khóa (Lock bits) từ Normal (01) -> Lightweight Lock (00) bằng vòng lặp CAS nguyên tử. Nếu bị Thread khác giành mất, nó leo thang thành Heavyweight Lock (10). Do đó `obj` phải là đối tượng trên Heap (có Header) thì mới làm Lock được.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)

### 6.1. Tài liệu tham khảo
- [OpenJDK Wiki - HotSpot Object Header](https://wiki.openjdk.org/display/HotSpot/Synchronization)

### 6.2. Cây kỹ năng
- **Kiến thức bài này:** Mark Word, Biased Locking, GC Age, False Sharing.
- **Bài học tiếp theo:** `222-CompressedOops.md` (Giải mã bí ẩn làm sao JVM ép con trỏ 8 bytes xuống 4 bytes để tiết kiệm RAM).
*Ghi chú: Bài 221-Mark-Word đã được gộp chung kiến thức sâu vào bài này để đảm bảo tính toàn vẹn.*

===== HẾT FILE 220 =====
