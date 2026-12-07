---
Difficulty: Expert
Prerequisites: 
  - Object Header
Estimated Reading Time: 25 min
Interview Frequency: Medium
Production Importance: High
Java Version: 
  - 8
  - 15 (Biased Locking Deprecated)
---

# Phần 11: JVM Internals & Performance
# 221 - Mark Word (Trái tim của Đa luồng)

**Mức độ quan trọng:** ★★★☆☆ Chuyên sâu
**Lý do:** Bạn đã biết Object Header chứa Mark Word. Tuy nhiên, việc tách riêng Mark Word ra một bài học là cần thiết vì cấu trúc 64-bit này là nền tảng cho mọi thuật toán đồng bộ hóa (Synchronization) và thu gom rác (GC) của máy ảo Java.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
**Mark Word** là phần dữ liệu đầu tiên (8 bytes trên máy ảo 64-bit) của bất kỳ đối tượng nào nằm trên Heap. Chức năng duy nhất của nó là lưu trữ trạng thái thay đổi liên tục (Dynamic state) của đối tượng đó trong suốt vòng đời của nó.

### 1.2. Vấn đề thiết kế (Design Motivation)
Nếu JVM muốn ghi nhớ một đối tượng đã gọi `hashCode()` chưa, đã bị khóa bởi Thread nào chưa, và đã sống sót qua bao nhiêu lần dọn rác (GC Age), nó sẽ cần thêm ít nhất 3 biến nguyên thủy (Tốn thêm 12 bytes). 
Nhưng nếu hàng tỷ đối tượng đều tốn 12 bytes thì RAM sẽ tràn. Các kỹ sư Oracle quyết định ép tất cả những thông tin đó vào **chung một không gian 64-bit duy nhất**. Tùy vào thời điểm, 64-bit này sẽ biến hình (Multiplexing) để lưu trữ thông tin khác nhau.

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Cấu trúc 64-bit của Mark Word
Hai bit cuối cùng luôn được dùng để đánh dấu trạng thái Khóa (Lock Bits). Dựa vào 2 bit này, JVM sẽ biết 62 bit còn lại đang chứa cái gì.

1. **Trạng thái Mặc định (Unlocked) - Bit cuối: `01`**
   - 25 bits đầu: Không dùng.
   - 31 bits tiếp theo: Lưu trữ giá trị `hashCode()` gốc.
   - 1 bit tiếp theo: Không dùng.
   - 4 bits tiếp theo: Tuổi GC (GC Age - Tối đa 15).
   - 1 bit tiếp theo: Trạng thái Biased Lock (Ghi là `0`).
   - 2 bits cuối: Trạng thái Lock (Ghi là `01`).

2. **Trạng thái Khóa Thiên Vị (Biased Locked) - Bit cuối: `01`, Biased bit: `1`**
   - 54 bits đầu: Ghi đè bằng **Thread ID** của Thread đang nắm giữ Object này. (Nhờ vậy Thread đó ra vào khối `synchronized` không tốn chi phí khóa OS).
   - *Lưu ý:* `hashCode()` đã biến mất. GC Age vẫn được giữ lại.

3. **Trạng thái Khóa Nhẹ (Lightweight Locked) - Bit cuối: `00`**
   - 62 bits đầu: Trở thành một **Con trỏ (Pointer)** trỏ thẳng vào vùng JVM Stack của Thread đang giữ khóa. Trong Stack đó chứa một bản sao của Mark Word cũ (gọi là Displaced Mark Word).

4. **Trạng thái Khóa Nặng (Heavyweight Locked) - Bit cuối: `10`**
   - 62 bits đầu: Trở thành con trỏ trỏ ra ngoài hệ điều hành (Trỏ tới ObjectMonitor của OS). Báo hiệu các luồng khác phải dừng lại ngủ (Block) vì tranh chấp quá gắt.

### 2.2. Sự kiện "Rụng Biased Lock"
Một Object không thể vừa lưu Thread ID, vừa lưu HashCode trên cùng 64-bit.
Nghĩa là, nếu một Object đang ở trạng thái Khóa Thiên Vị (Lưu Thread ID), mà bạn đột ngột gọi lệnh `System.out.println(obj.hashCode())`, JVM sẽ lập tức:
- Phá vỡ Khóa Thiên Vị.
- Viết đè HashCode vào Mark Word.
- Ép object đó nâng cấp lên Khóa Nhẹ (Lightweight Lock) vĩnh viễn (Sử dụng con trỏ Stack để né Hashcode ra).

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Theo dõi Mark Word lật Bit (Bit Flipping)
Bạn có thể dùng công cụ **JOL (Java Object Layout)** để xem Mark Word đảo bit khi gọi `hashCode`:
```java
Object obj = new Object();
System.out.println(ClassLayout.parseInstance(obj).toPrintable()); // Mark word hiện tại là rỗng
obj.hashCode(); // Gọi HashCode
System.out.println(ClassLayout.parseInstance(obj).toPrintable()); // Mark word đã bị lật bit, xuất hiện 31-bit HashCode.
```

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Lỗi GC Tenuring Threshold
Trong cấu hình JVM, tham số `-XX:MaxTenuringThreshold=15` quyết định việc một object sống qua bao nhiêu lần dọn rác Young Gen thì được đẩy sang Old Gen.
Tại sao Oracle giới hạn con số này tối đa là 15? Không thể set bằng 20 được sao?
Nguyên nhân cốt lõi là do **Mark Word chỉ dành đúng 4-bit để lưu GC Age**. Hệ cơ số 2 với 4-bit chỉ biểu diễn được số từ $0$ đến $15$ ($2^4 - 1$). Nếu set lớn hơn 15, JVM sẽ báo lỗi không khởi động được.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:** 
- **Câu hỏi:** Điều gì xảy ra với trạng thái Khóa của Object nếu ta gọi phương thức `hashCode()` trên nó?
- **Mục đích:** Hiểu sâu về cấu trúc Multiplexing của Mark Word.
- **Trả lời:** Gọi `hashCode()` sẽ tính toán mã băm và lưu cứng vào Mark Word. Vì không gian Mark Word là hữu hạn (64-bit), việc lưu HashCode sẽ chiếm mất không gian của Thread ID. Do đó, đối tượng này vĩnh viễn không thể sử dụng Khóa Thiên Vị (Biased Locking) được nữa. Mọi lệnh `synchronized` lên đối tượng này sẽ trực tiếp bắt đầu từ Khóa Nhẹ (Lightweight) trở lên.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)

### 6.1. Cây kỹ năng
- **Kiến thức bài này:** 64-bit Mark Word, GC Age, Khóa Thiên Vị vs HashCode.
- **Bài học tiếp theo:** `222-CompressedOops.md`. Ta đã mổ xẻ Mark Word, tiếp theo sẽ mổ xẻ mảnh ghép thứ hai của Object Header: Klass Pointer (Và phép thuật nén con trỏ).

===== HẾT FILE 221 =====
