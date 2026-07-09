---
Difficulty: Basic
Prerequisites: 
  - Heap Memory
  - References
Estimated Reading Time: 35 min
Interview Frequency: Critical
Production Importance: Critical
Java Version: 
  - 8
  - 17
---

# Phần 11: JVM Internals & Performance
# 224 - Tổng quan Thu gom rác (Garbage Collection Overview)

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Đây là tính năng vĩ đại nhất của Java. GC giải phóng tâm trí bạn khỏi việc phải đi đếm từng byte RAM như ngôn ngữ C/C++. Nhưng khi hệ thống chậm đi 10 giây mỗi phút vì dọn rác, bạn buộc phải hiểu cách GC vận hành để tinh chỉnh nó. GC là một trong những chủ đề phỏng vấn khó và được hỏi nhiều nhất thế giới.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
**Garbage Collection (GC)** là một tiến trình tự động (chạy dưới nền) của JVM. Nó thực hiện 2 nhiệm vụ:
1. Tuần tra vùng nhớ Heap để tìm ra các đối tượng (Objects) không còn ai tham chiếu tới.
2. Tiêu diệt chúng để trả lại không gian RAM trống cho ứng dụng tiếp tục chạy.

### 1.2. Tại sao gọi là "Thu gom rác"?
Trong C/C++, lập trình viên gọi `malloc()` để mượn RAM và bắt buộc phải gọi `free()` để trả lại. Nếu quên gọi `free`, RAM đó bị chiếm dụng mãi mãi (Memory Leak). Nếu gọi `free` 2 lần, chương trình Crash. GC sinh ra để tự động hóa việc gọi `free()`, giúp ngôn ngữ Java an toàn tuyệt đối về mặt bộ nhớ.

### 1.3. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** "Lệnh `System.gc()` sẽ xóa rác ngay lập tức."
  - *Sự thật:* Lệnh này chỉ mang tính chất GỢI Ý (Suggestion). Nó nói với JVM: "Tôi nghĩ bây giờ là lúc tốt để dọn dẹp". JVM hoàn toàn có quyền phớt lờ lời khuyên này nếu nó thấy RAM vẫn còn nhiều. Hơn nữa, gọi lệnh này trên Production là TỐI KỴ vì nó kích hoạt Full GC làm treo toàn bộ ứng dụng.
- **Hiểu lầm 2:** "Java có GC nên không có Memory Leak."
  - *Sự thật:* GC chỉ xóa rác khi Object là "Unreachable" (Không bị ai nắm giữ). Nếu bạn bỏ Object vào một mảng `static list` rồi quên, Object đó vẫn là "Reachable" (Có thể chạm tới) trong mắt GC, nên GC không bao giờ xóa. Bạn vẫn bị tràn RAM như thường (Logical Memory Leak).

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Làm sao GC biết ai là rác? (Reachability Analysis)
Ngày xưa, người ta dùng thuật toán đếm tham chiếu (Reference Counting) - cứ có 1 biến trỏ vào object thì đếm +1, hủy biến thì đếm -1, về 0 là xóa rác. Tuy nhiên thuật toán này thất bại nếu 2 Object trỏ chéo vòng tròn vào nhau (A trỏ B, B trỏ A).
Java dùng thuật toán hiện đại hơn: **Phân tích rễ (Reachability Analysis / Tracing GC)**.
1. JVM xác định một tập hợp các Gốc rễ cực khỏe gọi là **GC Roots**. (Bao gồm: Biến tĩnh (Static), Biến cục bộ đang chạy trên Stack, Con trỏ JNI Native).
2. GC quét từ các Gốc này, lan truyền đi tìm các cành, lá.
3. Bất kỳ Object nào KHÔNG CÓ đường đi (path) nối về một GC Root, lập tức bị phán án tử hình (Unreachable).

### 2.2. Giả thuyết Phân thế hệ (The Generational Hypothesis)
Đây là định lý vĩ đại định hình mọi thuật toán GC của Java suốt 25 năm qua. Nó phát biểu 2 điều:
1. **Most objects die young:** 90% đối tượng sinh ra đều chết yểu ngay sau khi hàm kết thúc (Ví dụ: biến DTO, String nối).
2. **Old objects rarely refer to young objects:** Các đối tượng sống lâu (Cache, Singleton) hiếm khi nắm giữ tham chiếu trỏ ngược về các đối tượng mới sinh.

**Thiết kế Heap dựa trên Giả thuyết:**
Vì phần lớn Object chết nhanh, JVM chia Heap làm 2 khu vực cách ly:
- **Young Generation (Thế hệ Trẻ):** Kích thước nhỏ, nhưng GC quét rất thường xuyên và quét cực nhanh (Vì hầu hết đều là rác, hốt đi rất sướng).
- **Old Generation (Thế hệ Già):** Kích thước lớn. Lưu trữ những kẻ đã sống sót qua nhiều đợt dọn ở Young. GC rất lười quét vùng này vì quét tốn cả chục giây, và quét cũng chẳng thu được bao nhiêu rác (Vì tụi nó sống rất dai).

### 2.3. Sự kiện STW (Stop-The-World)
Khi quét rác, nếu các Thread của ứng dụng vẫn tiếp tục chạy (new object liên tục, đổi tham chiếu liên tục), GC sẽ bị rối trí (Không thể đếm chính xác).
Để quét an toàn, GC ra lệnh đe dọa: **STOP THE WORLD**. TẤT CẢ các luồng xử lý của ứng dụng (Luồng nhận API, luồng xử lý Data) đều bị JVM ĐÓNG BĂNG toàn bộ. Khách hàng đang dùng Web sẽ thấy màn hình xoay xoay vòng tròn. 
Nhiệm vụ tối thượng của kỹ sư Java không phải là ngăn chặn STW (không thể ngăn), mà là giữ thời gian STW **dưới mức nhận thức của con người (< 50ms)**.

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Các loại sự kiện GC
- **Minor GC / Young GC:** Dọn rác ở vùng Young Generation. Xảy ra rất thường xuyên (vài chục lần mỗi phút). Tốc độ chớp nhoáng (Vài mili-giây).
- **Major GC / Old GC:** Chỉ dọn vùng Old. Ít xảy ra.
- **Full GC:** Dọn cả Young, Old và Metaspace. Xảy ra khi Heap bị nhét đầy nghẹt. STW có thể lên tới 5-10 giây. Đáng sợ nhất.

### 3.2. Ngăn chặn lệnh System.gc()
Một số thư viện vô kỷ luật (hoặc dev non tay) chèn lệnh `System.gc()` vào code. Nó sẽ kích hoạt Full GC, gây STW.
**Best Practice:** Luôn thêm cờ `-XX:+DisableExplicitGC` khi chạy Java App trên Production để tước quyền chạy lệnh này từ code.

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Tối ưu hóa phân vùng
Nếu ứng dụng của bạn làm Web Server (Xử lý request rồi nhả JSON), thì 99% Object (DTO) sẽ chết trẻ.
Nhưng nếu bạn thiết lập Vùng Young quá nhỏ, nó đầy quá nhanh, các Object trẻ bị đẩy ép sang vùng Old (Premature Promotion). Kết quả: Vùng Old đầy nhanh -> Full GC nổ ra liên tục -> App treo liên tục.
**Tuning:** Sử dụng cờ `-Xmn` để tăng kích thước vùng Young lên, giúp các DTO có đủ không gian sống và tự chết ở Young mà không làm phiền vùng Old.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:** 
- **Câu hỏi:** Giả thuyết phân thế hệ (Weak Generational Hypothesis) là gì và JVM dùng nó để làm gì?
- **Trả lời:** Giả thuyết phát biểu rằng 90% đối tượng chết yểu, và số ít sống rất dai. JVM áp dụng giả thuyết này bằng cách chia Heap làm 2 vùng Young và Old. Bằng cách tập trung dọn rác ở vùng Young với tần suất cao, GC thu được lượng RAM cực lớn trong thời gian siêu ngắn, tối ưu hóa triệt để hiệu suất thay vì phải quét toàn bộ Heap khổng lồ mỗi lần.

**Câu 2:** 
- **Câu hỏi:** Giải thích hiện tượng Stop-The-World (STW)?
- **Trả lời:** Là thời điểm GC dừng TẤT CẢ các Thread đang xử lý công việc của hệ thống để tiến hành đánh dấu và di dời các Object trên Heap một cách an toàn (tránh cho con trỏ bị sai lệch). STW là kẻ thù số 1 của tính "Độ trễ thấp" (Low latency), vì người dùng sẽ cảm thấy ứng dụng bị treo (freeze) trong lúc STW xảy ra.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)

### 6.1. Cây kỹ năng
- **Kiến thức bài này:** GC Roots, Stop-The-World, Generational Hypothesis, Minor/Full GC.
- **Bài học tiếp theo:** `225-GC-Algorithms.md`. GC Overview mới chỉ là bề nổi. Ở bài tiếp, ta sẽ đi sâu vào 3 thuật toán nền tảng: Mark-Sweep, Mark-Compact, Copying, xem chúng vắt kiệt từng byte RAM như thế nào.

===== HẾT FILE 224 =====
