---
Difficulty: Basic
Prerequisites: 
  - JVM Architecture Overview
Estimated Reading Time: 30 min
Interview Frequency: Critical
Production Importance: Critical
Java Version: 
  - 8 (PermGen removed)
  - 17
---

# Phần 11: JVM Internals & Performance
# 218 - Vùng nhớ lúc chạy (Runtime Data Areas)

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Bạn không thể fix lỗi OOM (OutOfMemory), không thể hiểu Thread-safe, và không thể đàm phán mức lương cao trong buổi phỏng vấn nếu bạn mơ hồ về 5 vùng nhớ của JVM. Đây là kiến trúc nền tảng bất biến của mọi Lập trình viên Java.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
**Runtime Data Areas** là vùng không gian bộ nhớ (RAM) mà Hệ điều hành cấp phát cho tiến trình JVM khi bạn chạy một ứng dụng Java. 
Đặc tả JVMS chia bộ nhớ này thành 5 phân khu độc lập để quản lý các loại dữ liệu khác nhau (Object, Class, Thread, Native Memory).

### 1.2. Phân loại theo Thread
5 vùng nhớ này được chia làm 2 phe rõ rệt:
- **Share Data (Dùng chung cho MỌI Thread):** Có 2 vùng. Rủi ro cao về đua tranh đa luồng (Race Condition). Cần khóa (Lock).
- **Thread-Private (Sở hữu riêng bởi TỪNG Thread):** Có 3 vùng. JVM tạo ra 3 vùng này mỗi khi một Thread mới ra đời và hủy khi Thread chết. Cực kỳ an toàn (Thread-safe by default).

### 1.3. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm:** "Mọi biến (Variable) trong Java đều lưu trên Heap".
  - *Sự thật:* Chỉ có biến Instance (thuộc tính của Object) mới nằm trên Heap. Biến cục bộ (Local variable) nằm trên Stack, và biến tĩnh (Static variable) nằm trên Method Area.

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Hai vùng nhớ Dùng Chung (Thread-Shared)

**1. Heap Area (Vùng nhớ Heap):**
- *Nhiệm vụ:* Lưu trữ TẤT CẢ các Object được tạo ra bởi từ khóa `new` và Mảng (Arrays).
- *Đặc điểm:* Là vùng nhớ to nhất. Bị giám sát bởi Garbage Collector (GC). Truy xuất chậm do phải đi qua con trỏ (Pointer).
- *Lỗi:* `OutOfMemoryError: Java heap space`.

**2. Method Area (Vùng phương thức):**
- *Nhiệm vụ:* Lưu trữ "Công thức" cấu trúc của Class (Class metadata, Method code, Constant Pool), và biến `static`.
- *Tiến hóa:* Ở Java 7 trở về trước, nó được gọi là **PermGen** (Nằm trong lòng Heap, có kích thước cố định). Từ Java 8, nó đổi tên thành **Metaspace** (Được đưa ra bộ nhớ Native Memory của HĐH, có khả năng co giãn tự động không giới hạn).
- *Lỗi:* `OutOfMemoryError: Metaspace`.

### 2.2. Ba vùng nhớ Sở hữu Riêng (Thread-Private)

**3. JVM Stack (Ngăn xếp của Thread):**
- *Nhiệm vụ:* Lưu trữ biến cục bộ (Local variables) và lịch sử gọi hàm. Mỗi lần bạn gọi một hàm, JVM đẩy một khối dữ liệu gọi là `Stack Frame` vào Stack. Khi hàm chạy xong `return`, khối này bị bốc ra (Pop).
- *Đặc điểm:* Cực nhanh. Cấp phát và thu hồi tức thời. Không cần GC nhúng tay vào.
- *Lỗi:* Lặp vô hạn (Đệ quy) sẽ làm tràn stack gây ra `StackOverflowError`.

**4. PC Register (Program Counter Register):**
- *Nhiệm vụ:* Lưu trữ địa chỉ của dòng lệnh Bytecode đang được thực thi của Thread đó. Giúp CPU biết "Tôi đang chạy đến dòng nào rồi" nếu Thread bị gián đoạn và phải quay lại.

**5. Native Method Stack:**
- *Nhiệm vụ:* Giống hệt JVM Stack, nhưng dùng để phục vụ các hàm `native` viết bằng C/C++ (JNI).

### 2.3. Sơ đồ Trực quan

```text
================ JVM RUNTIME DATA AREAS ==================

   [ VÙNG DÙNG CHUNG ] (Sinh ra cùng JVM)
  +-------------------+  +----------------------------+
  |    METHOD AREA    |  |          HEAP              |
  |  (Metaspace)      |  |                            |
  | - Cấu trúc Class  |  |  - Objects (new String())  |
  | - Biến Static     |  |  - Arrays                  |
  | - Constant Pool   |  |  - Bị GC dọn dẹp           |
  +-------------------+  +----------------------------+
            ^                           ^
            |                           |
============|===========================|=================
   [ VÙNG RIÊNG ] (Mỗi Thread có 1 bộ 3 này)
  +-------------------+  +-------------------+  +--------+
  |    JVM STACK      |  | NATIVE M. STACK   |  | PC REG |
  | - Local variables |  | - Lệnh C/C++      |  | - Line |
  | - Method Calls    |  | - JNI calls       |  |   No   |
  +-------------------+  +-------------------+  +--------+
      (Thread 1)             (Thread 1)         (Thread 1)
```

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Cấu hình Vùng nhớ bằng JVM Flags (Enterprise Tuning)
- `-Xms`: Khởi tạo Heap ban đầu (VD: `-Xms1024m`).
- `-Xmx`: Giới hạn tối đa của Heap. **Best Practice:** Trên Production, luôn set `-Xms` bằng với `-Xmx` để JVM không tốn CPU co giãn kích thước Heap trong lúc chạy.
- `-Xss`: Kích thước của mỗi Stack cho Thread. Mặc định là 1MB. Nếu app của bạn có 10,000 Thread kết nối, Stack sẽ ăn 10GB RAM Native! Có thể giảm xuống `-Xss256k` để chứa được nhiều Thread hơn (Đánh đổi nguy cơ StackOverflow).

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Lỗi kẹt RAM Metaspace (CGLIB)
Nếu bạn triển khai ứng dụng Spring Boot và Reload lại class nhiều lần trong môi trường Dev (Hot Swap) mà không tắt hẳn server. Lỗi `OOM: Metaspace` sẽ nổ ra. 
Nguyên nhân là Spring/Hibernate liên tục dùng CGLIB sinh ra hàng ngàn Class trung gian (Proxy Classes) mới và tống lên Metaspace. Metaspace đầy mà không giải phóng được Class cũ do ClassLoader còn giữ reference.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:** 
- **Câu hỏi:** Trong Java, các loại vùng nhớ nào sẽ ném ra lỗi OutOfMemoryError, và vùng nhớ nào ném lỗi StackOverflowError?
- **Trả lời:**
  - `OutOfMemoryError`: Heap (khi tạo quá nhiều object), Method Area/Metaspace (khi tạo quá nhiều class động), JVM Stack (Khi HĐH hết sạch RAM không thể cấp phát thêm Stack cho 1 Thread mới).
  - `StackOverflowError`: Chỉ xảy ra ở JVM Stack (khi Stack đã được cấp nhưng bạn nhồi quá nhiều Stack Frame vào bằng đệ quy vô hạn). Vùng PC Register là vùng DUY NHẤT trong Java không bao giờ văng ra OOM.

**Câu 2:** 
- **Câu hỏi:** Cho đoạn code `public void foo() { int a = 5; User u = new User(); }`. Hãy phân tích biến `a` và `u` lưu ở đâu trên RAM?
- **Mục đích:** Hiểu sâu về Stack và Heap.
- **Trả lời:** `a` là biến nguyên thủy cục bộ, giá trị `5` nằm gọn trên **Stack**. `u` là một biến tham chiếu (Reference) nằm trên **Stack**, chứa địa chỉ bộ nhớ trỏ sang Object User thực sự (to bự) đang nằm trên **Heap**. Khi hàm `foo()` kết thúc, `a` và `u` trên Stack biến mất tức thì. Object User trên Heap không bị xóa ngay mà nằm chờ Garbage Collector đến hốt.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)

### 6.1. Tài liệu tham khảo
- [JVMS 2.5 - Run-Time Data Areas](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5)

### 6.2. Cây kỹ năng
- **Kiến thức bài này:** 5 vùng nhớ, Heap vs Stack, Thread-safe memory.
- **Bài học tiếp theo:** `219-Object-Memory-Layout.md` (Đi sâu vào Heap, xem hình thù vật lý của một Object tròn méo ra sao).

===== HẾT FILE 218 =====
