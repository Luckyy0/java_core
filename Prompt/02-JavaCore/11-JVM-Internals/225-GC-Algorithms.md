---
Difficulty: Advanced
Prerequisites: 
  - Garbage Collection Overview
Estimated Reading Time: 35 min
Interview Frequency: High
Production Importance: High
Java Version: 
  - 8
  - 17
---

# Phần 11: JVM Internals & Performance
# 225 - Thuật toán Thu gom rác cơ bản (GC Algorithms)

**Mức độ quan trọng:** ★★★★☆ Rất quan trọng
**Lý do:** Đây là những thuật toán Cấu trúc Dữ liệu & Giải thuật kinh điển. Mọi bộ GC hiện đại (G1GC, ZGC) dù thần thánh đến đâu cũng đều được ghép lại từ 3 thuật toán nguyên thủy này. Nắm vững chúng giúp bạn hiểu thấu bản chất của hiện tượng Phân mảnh bộ nhớ (Fragmentation).

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
Thu gom rác là việc xóa các Object. Nhưng sau khi xóa, RAM sẽ lủng lỗ chỗ như pho mát Thụy Sĩ. Làm sao dọn rác mà vẫn giữ được không gian RAM gọn gàng cho các Object mới? JVM sử dụng 3 thuật toán nền tảng:
1. **Mark-Sweep** (Đánh dấu - Quét sạch).
2. **Mark-Compact** (Đánh dấu - Dồn nén).
3. **Copying** (Sao chép).

### 1.2. Sự đánh đổi (Trade-off)
Khoa học máy tính luôn là sự đánh đổi. Không có thuật toán GC nào hoàn hảo. Thuật toán chạy nhanh thì gây phân mảnh rác. Thuật toán làm sạch sẽ thì bắt ứng dụng phải ngừng (Stop-The-World) quá lâu.

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Thuật toán Mark-Sweep (Đánh dấu - Quét sạch)
- **Cách hoạt động:**
  - *Giai đoạn 1 (Mark):* Duyệt từ GC Roots. Bất kỳ Object nào còn đường đi (Reachable) sẽ được đánh dấu 1 bit trên Object Header.
  - *Giai đoạn 2 (Sweep):* Quét toàn bộ vùng nhớ. Object nào không có bit đánh dấu -> Trực tiếp xóa bỏ trả lại vùng trống.
- **Ưu điểm:** Nhanh gọn. Thời gian Stop-The-World ngắn. Không di chuyển object nên không cần cập nhật lại con trỏ.
- **Nhược điểm (Chí mạng):** Gây ra **Phân mảnh bộ nhớ (Memory Fragmentation)**. Các vùng trống nằm rải rác lủng lỗ chỗ. Khi bạn khởi tạo một Mảng `new int[100]` cần bộ nhớ liền kề (Contiguous Memory), RAM dù tổng trống 10GB nhưng bị xé vụn, JVM ném ra lỗi `OutOfMemoryError` tức tưởi.

### 2.2. Thuật toán Mark-Compact (Đánh dấu - Dồn nén)
- **Cách hoạt động:**
  - Khắc phục lỗi của Mark-Sweep. Sau khi Đánh dấu (Mark) xong, nó tiến hành Dồn nén (Compact).
  - Nó lấy tất cả các Object còn sống, đẩy dồn chúng về một góc tường (một đầu của Heap) cho xếp khít rịt vào nhau.
- **Ưu điểm:** Loại bỏ hoàn toàn sự phân mảnh. Vùng trống trở thành một dải khổng lồ liền kề, tha hồ chứa Mảng bự.
- **Nhược điểm (Chí mạng):** Chậm chạp kinh hoàng. Việc bế hàng triệu Object sang vị trí mới đòi hỏi JVM phải lùng sục khắp nơi để **Cập nhật lại toàn bộ Con trỏ (Pointers)** của các đối tượng trỏ vào chúng. Thời gian Stop-The-World dài lê thê. Thường được áp dụng cho vùng **Old Generation** (Vì ít rác).

### 2.3. Thuật toán Copying (Sao chép - Dùng cho Young Generation)
- **Cách hoạt động:**
  - Chia RAM làm 2 nửa bằng nhau (Half A và Half B). Lúc đầu chỉ xài Half A.
  - Khi Half A đầy, GC tìm các Object SỐNG (Rất ít, do tính chất Most objects die young).
  - GC bê toàn bộ Object sống này NÉM sang Half B và xếp khít rịt chúng lại (vừa copy vừa dồn nén).
  - Cuối cùng, GC giội bom xóa sạch bong 100% Half A. Đổi vai trò 2 nửa cho nhau.
- **Ưu điểm:** Quá nhanh, quá nguy hiểm! Khử phân mảnh hoàn toàn cực kỳ thanh thoát. Xóa Half A chỉ mất 1 nhịp chớp mắt.
- **Nhược điểm:** Phí phạm 50% RAM. Bạn mua thanh RAM 16GB nhưng chỉ dùng được 8GB vì phải chừa nửa kia làm bãi đáp copy.

### 2.4. Đỉnh cao sáng tạo: Cấu trúc vùng Young (Eden & 2 Survivor)
Để tránh phí phạm 50% RAM của thuật toán Copying, Oracle thiết kế vùng Young cực kỳ xuất sắc:
Chia Young làm 3 khu vực tỷ lệ **8 : 1 : 1**.
- **Eden (8 phần):** Nơi chứa Object mới đẻ.
- **Survivor 0 (1 phần):** Trống.
- **Survivor 1 (1 phần):** Trống.

**Cơ chế chạy:**
1. Object sinh ra đầy vùng Eden. GC kích hoạt.
2. Quét tìm Object sống trong Eden. Ném chúng sang Survivor 0. Dọn sạch 100% Eden.
3. Eden lại đầy. GC kích hoạt. Lần này quét cả Eden và Survivor 0.
4. Ném tất cả kẻ sống sót sang Survivor 1. Dọn sạch Eden và Survivor 0.
5. Luân phiên đổi vai trò S0 và S1. Kẻ nào sống sót qua lại 15 lần (GC Age = 15) thì bị "tốt nghiệp" thăng cấp sang vùng Old Generation.
**Kết quả:** Thuật toán Copying được tận dụng sức mạnh tốc độ tối đa, mà sự phí phạm bộ nhớ giảm từ 50% xuống chỉ còn 10% (1 phần của Survivor)! Thiên tài!

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Tại sao Young dùng Copying, Old dùng Mark-Compact?
- Ở vùng Young, 90% Object chết. Số lượng sống sót cần copy đi rất ít -> Thuật toán Copying chạy chớp nhoáng (Vài ms). Phù hợp.
- Ở vùng Old, 90% Object sống dai. Nếu dùng Copying, chi phí copy hàng GB dữ liệu sẽ làm sập máy. Vùng Old buộc phải dùng Mark-Compact để ưu tiên tiết kiệm không gian và chỉ dồn nén khi thực sự cần.

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Tỉ lệ sống sót vượt quá Survivor Space
Nếu trong 1 đợt Minor GC, một lượng cực lớn Object (như tải file Excel 50MB) bỗng nhiên sống sót và vùng Survivor 0 (nhỏ xíu) không đủ sức chứa? 
JVM kích hoạt cơ chế **Allocation Guarantee (Bảo lãnh cấp phát)**. Khối dữ liệu khổng lồ này sẽ phá luật, đi đường chim bay tống thẳng vào vùng Old Generation luôn mà không cần đủ 15 tuổi. Gây hệ lụy là vùng Old nhanh đầy dẫn đến Full GC STW (Stop The World).
**Tuning:** Lập trình viên kinh nghiệm sẽ theo dõi GC Logs. Nếu Survivor quá chật, họ điều chỉnh cờ `-XX:SurvivorRatio=6` để mở rộng bãi đáp, giữ rác ở lại Young Gen lâu nhất có thể.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:** 
- **Câu hỏi:** Giải thích hiện tượng Phân mảnh bộ nhớ (Fragmentation) trong thuật toán Mark-Sweep và cách giải quyết?
- **Trả lời:** Khi xóa rác tại chỗ (Sweep), bộ nhớ sẽ xuất hiện các lỗ hổng xen kẽ các vật thể sống, tổng dung lượng trống thì nhiều nhưng bị vụn vặt. Lỗi OOM sẽ nổ khi khởi tạo một Array lớn cần vùng nhớ liền mạch. Cách giải quyết là dùng Mark-Compact, ép các Object sống dồn về một phía để tạo ra khoảng trống liền kề khổng lồ, đánh đổi bằng thời gian Stop-The-World cập nhật con trỏ.

**Câu 2:** 
- **Câu hỏi:** Cấu trúc 8:1:1 của Eden và hai vùng Survivor sinh ra để giải quyết vấn đề gì của thuật toán Copying?
- **Trả lời:** Thuật toán Copying thuần túy phải cưa đôi Heap (50:50) gây lãng phí 50% RAM. Dựa vào giả thuyết 90% Object chết trẻ, các kỹ sư Oracle thu hẹp vùng bãi đáp xuống chỉ còn 10% (Survivor). Khi GC xảy ra, 10% Object sống sót sẽ chạy từ Eden (80%) sang Survivor, vừa khít. Giảm lãng phí RAM từ 50% xuống 10% mà vẫn giữ được tốc độ khử phân mảnh siêu nhanh của Copying.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)
- Mark-Sweep nhanh nhưng vụn. Mark-Compact sạch nhưng chậm. Copying hoàn hảo cho Young Gen.
- **Bài học tiếp theo:** `226-Serial-GC.md` và `227-Parallel-GC.md`. Dựa trên 3 thuật toán nền móng này, JVM triển khai các bộ công cụ dọn rác thực tế như thế nào?

===== HẾT FILE 225 =====
