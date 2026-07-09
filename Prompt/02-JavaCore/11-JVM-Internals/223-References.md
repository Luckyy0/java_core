---
Difficulty: Advanced
Prerequisites: 
  - Object Memory Layout
Estimated Reading Time: 30 min
Interview Frequency: High
Production Importance: High
Java Version: 
  - 8
  - 9 (Reference.reachabilityFence)
---

# Phần 11: JVM Internals & Performance
# 223 - Tham chiếu (Strong, Soft, Weak, Phantom)

**Mức độ quan trọng:** ★★★★★ Critical
**Lý do:** Bạn phàn nàn Java hay bị Memory Leak (Rò rỉ bộ nhớ)? Trong 99% trường hợp, thủ phạm là do bạn dùng sai loại Tham chiếu (Reference). Hiểu về 4 cấp độ tham chiếu giúp bạn tự tin viết các bộ Caching khổng lồ mà không sợ sập Server.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
Trong Java, khi bạn viết `User u = new User();`, biến `u` được gọi là một **Tham chiếu (Reference)** trỏ đến object trên Heap. 
Theo mặc định, đây là tham chiếu Mạnh (Strong). Chỉ cần tham chiếu này còn tồn tại, Garbage Collector (GC) tuyệt đối không bao giờ dám xóa Object.
Nhưng từ JDK 1.2, Java giới thiệu gói `java.lang.ref` cho phép lập trình viên định nghĩa các tham chiếu "yếu" hơn, giúp GC có quyền "tịch thu" Object khi hệ thống sắp hết RAM.

### 1.2. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm:** "Java có Garbage Collector nên không bao giờ bị Memory Leak."
  - *Sự thật:* GC chỉ hốt những Object KHÔNG CÒN ai tham chiếu đến (Unreachable). Nếu bạn nhét 1 triệu Object vào một danh sách tĩnh (`public static List list = new ArrayList()`) và quên xóa nó đi, GC sẽ đứng nhìn RAM đầy và ném ra OOM, vì biến static luôn giữ Tham chiếu Mạnh (Strong Reference).

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Phân loại 4 cấp độ Reference
Sức mạnh giữ Object của Reference giảm dần từ trên xuống dưới:

1. **Strong Reference (Tham chiếu Mạnh):**
   - Mặc định: `Object obj = new Object();`
   - Đặc tính: Chừng nào còn Strong Reference, GC thà để hệ thống quăng lỗi `OutOfMemoryError` chứ quyết không xóa Object.

2. **Soft Reference (Tham chiếu Mềm):**
   - Khai báo: `SoftReference<Object> soft = new SoftReference<>(new Object());`
   - Đặc tính: GC sẽ nhắm mắt làm ngơ nó trong các đợt dọn rác bình thường. NHƯNG, khi RAM đã cạn kiệt (Sắp nổ OOM), GC sẽ lôi các đối tượng SoftReference ra giết để cứu Server.
   - Thường dùng làm: Caching tải ảnh, tải dữ liệu lớn.

3. **Weak Reference (Tham chiếu Yếu):**
   - Khai báo: `WeakReference<Object> weak = new WeakReference<>(new Object());`
   - Đặc tính: Sống cực ngắn. Bất cứ khi nào GC đi ngang qua (Dù RAM đang rất rảnh rỗi), nó thấy WeakReference là nó diệt ngay lập tức.
   - Thường dùng làm: WeakHashMap (để giải phóng siêu dữ liệu đi kèm với một vòng đời ngắn hạn).

4. **Phantom Reference (Tham chiếu Ma):**
   - Khai báo: Phải dùng kèm với `ReferenceQueue`. Hàm `phantom.get()` luôn luôn trả về `null` (Dù Object chưa bị xóa).
   - Đặc tính: Không dùng để lấy lại Object. Nó chỉ dùng để đánh dấu. Khi Object thực sự bị xóa khỏi RAM, GC sẽ ném Phantom Reference vào một cái Hàng Đợi (Queue) để báo cho bạn biết "Tao vừa dọn xong cái nhà rồi nhé". Phục vụ việc giải phóng tài nguyên File, Network.

### 2.2. ReferenceQueue (Hàng đợi Hậu sự)
Làm sao bạn biết một Soft/Weak Reference đã bị GC tiêu hủy? 
Bạn khởi tạo chúng kèm theo một `ReferenceQueue`. GC có một luồng ngầm tên là `ReferenceHandler`. Mỗi khi GC xóa xong đối tượng trong Heap, nó sẽ gắp cái vỏ Reference ném vào Queue. Thread của bạn có thể `.poll()` từ Queue này để làm các nghiệp vụ dọn dẹp (Cleanup).

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. ThreadLocal và WeakReference
`ThreadLocal` (Lưu biến riêng cho từng luồng) sử dụng cấu trúc `ThreadLocalMap` bên trong. Ở đó, các Khóa (Key) chính là một `WeakReference` trỏ tới chính đối tượng ThreadLocal.
- **Tại sao?** Khi một ứng dụng web Tomcat tắt đi, ThreadPool của Tomcat vẫn giữ các Thread sống. Nếu dùng Strong Reference, biến ThreadLocal sẽ sống mãi mãi sinh ra Memory Leak. Dùng WeakReference giúp GC dọn đi khi Tomcat tắt. Dù vậy, phần Giá trị (Value) vẫn là Strong, nên Best Practice là luôn phải gọi hàm `.remove()` sau khi dùng xong ThreadLocal.

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Lỗi quá tải Caching bằng SoftReference
Rất nhiều Junior dev tự tạo hệ thống Cache bằng `SoftReference`. Tuy nhiên, khi Production gặp lưu lượng cao (Spike Traffic), RAM vơi đi nhanh chóng. Hệ quả là toàn bộ SoftReference bị GC bắn rụng hàng loạt. App của bạn lập tức phải chọc thẳng xuống Database để tải lại dữ liệu cache vừa mất. Database quá tải, dẫn đến hiệu ứng Domino sập toàn hệ thống (Cache Stampede).
**Best Practice:** Đừng tự phát minh bánh xe. Hãy dùng thư viện Cache chuyên nghiệp như Guava Cache hoặc Caffeine, nó sử dụng thuật toán LRU/W-TinyLFU để kiểm soát tỷ lệ dọn dẹp tốt hơn nhiều.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:** 
- **Câu hỏi:** Phân biệt sự khác biệt lớn nhất giữa Soft Reference và Weak Reference?
- **Trả lời:** Cả 2 đều giúp GC dọn dẹp. Sự khác biệt là "Sức chịu đựng". Weak Reference sẽ bị dọn NGAY LẬP TỨC khi GC chạy (Dù RAM đang trống 99%). Còn Soft Reference chỉ bị dọn khi JVM lâm vào tình cảnh SẮP HẾT RAM (Sắp nổ OOM). Soft tốt cho Cache (chỉ dọn khi bí bách), Weak tốt cho Map liên kết vòng đời.

**Câu 2:** 
- **Câu hỏi:** PhantomReference dùng để làm gì khi mà hàm `get()` của nó luôn trả về null?
- **Trả lời:** Nó thay thế cho cơ chế `finalize()` đã bị lỗi thời. Nó thông báo chính xác thời điểm Object đã bị xóa khỏi Heap thông qua `ReferenceQueue`. Ứng dụng phổ biến nhất là `DirectByteBuffer` (Vùng nhớ ngoài Heap - Off-heap). JVM dùng PhantomReference để biết khi nào biến ByteBuffer trong Heap bị xóa, từ đó gọi lệnh C++ xuống hệ điều hành để dọn dẹp vùng nhớ Off-heap tương ứng.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)
- Tham chiếu (References) quyết định sinh mệnh của Object trên Heap.
- **Bài học tiếp theo:** `224-Garbage-Collection-Overview.md`. Đã đến lúc gặp gỡ sát thủ thực sự: Garbage Collector - Bộ máy thi hành án dựa trên các cấp độ tham chiếu này.

===== HẾT FILE 223 =====
