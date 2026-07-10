```yaml
Difficulty: Medium
Prerequisites:
  - 349-Generational-GC
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: High
Production Importance: Extreme (Xác định mức độ nghiêm trọng khi Server bị lag)
Java Version:
  - All versions
```

# 350 - 3 Cấp Độ Dọn Rác (Minor, Major, Full GC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Khi đọc Log của Garbage Collector (GC Logs) trên Production, bạn sẽ thấy hàng ngàn dòng chữ nhảy múa. Nếu không phân biệt được 3 khái niệm: Minor GC, Major GC và Full GC, bạn sẽ không thể biết được Server của mình đang chạy trơn tru hay đang "hấp hối".

Kết thúc bài học, bạn sẽ phân định rạch ròi 3 cấp độ quét dọn này, khu vực hoạt động của chúng, và vì sao từ khóa "Full GC" lại là Cơn Ác Mộng lớn nhất đối với mọi Lập trình viên Java.

---

## 2. Minor GC (Dọn Rác Tiểu Phẫu)

- **Khu vực hoạt động:** CHỈ quét dọn ở **Young Generation** (Bao gồm Eden và 2 phòng Survivor).
- **Khi nào kích hoạt?** Bất cứ khi nào phòng Eden bị Bơm Đầy (Lúc bạn `new` Object liên tục).
- **Đặc điểm sinh lý:**
  - Xảy ra **Cực Kỳ Thường Xuyên** (Có thể vài chục lần mỗi giây).
  - Tốc độ quét **Nhanh Như Chớp** (Thường chỉ tốn từ 1 đến 10 mili-giây).
  - **CÓ gây ra Stop-The-World (STW)**. Nhưng vì thời gian STW quá ngắn (1ms), mắt người và ứng dụng hầu như không cảm nhận được độ trễ.
- **Kết quả:** Đẩy các Object sống sót sang Survivor, hoặc Thăng cấp (Promote) chúng lên Old Gen.

---

## 3. Major GC (Dọn Rác Đại Phẫu)

- **Khu vực hoạt động:** CHỈ quét dọn ở **Old Generation** (Viện dưỡng lão).
- **Khi nào kích hoạt?** Khi Old Gen sắp hết chỗ trống. (Nguyên nhân do Minor GC liên tục thăng cấp Object từ Young lên Old, hoặc do bạn tạo các Object quá Khổng lồ bị đẩy thẳng vào Old).
- **Đặc điểm sinh lý:**
  - Xảy ra **Ít Hơn Nhiều** so với Minor GC (Có thể vài phút hoặc vài giờ mới chạy 1 lần).
  - Tốc độ quét **Chậm Chạp** (Vì Old Gen thường có dung lượng rất lớn, ví dụ 2GB, và chứa toàn Object sống dai liên kết chằng chịt).
  - Thời gian **Stop-The-World rất lâu** (Có thể từ 500ms đến vài giây).
- *Lưu ý thuật ngữ:* Trong rất nhiều tài liệu (kể cả của Oracle), người ta thường dùng lẫn lộn thuật ngữ "Major GC" và "Full GC" như thể chúng là một. Nhưng về mặt học thuật thuần túy, Major GC CHỈ dọn Old Gen.

---

## 4. Full GC (Ngày Tận Thế Của Server)

Đây là thứ bạn phải TÌM MỌI CÁCH ĐỂ TRÁNH trên hệ thống Production.
- **Khu vực hoạt động:** Quét dọn **TOÀN BỘ BẢN ĐỒ JVM**. Bao gồm: Young Gen + Old Gen + Metaspace (Method Area).
- **Khi nào kích hoạt?** 
  - Khi bạn gọi `System.gc()`.
  - Khi Old Gen bị đè nén đến mức cực hạn không còn 1 byte nào trống.
  - Khi Metaspace (Chứa Class Metadata) bị phình to vượt quá giới hạn `-XX:MaxMetaspaceSize`.
- **Đặc điểm sinh lý (Thảm họa):**
  - Thời gian Stop-The-World là **DÀI NHẤT**. Nó đóng băng toàn bộ ứng dụng của bạn trong nhiều giây (Thậm chí 10 - 20 giây đối với Heap 8GB mà bị nghẽn).
  - Trong 10 giây đó, 100% Request của khách hàng ném vào Server sẽ bị Timeout. Database Connection Pool bị rớt mạng. Load Balancer lầm tưởng Server đã chết và gạch tên nó khỏi danh sách.
  - Nếu Log của bạn xuất hiện Full GC liên tục mỗi phút 1 lần. Xin chúc mừng, ứng dụng của bạn đã bị **Memory Leak (Rò rỉ bộ nhớ)** và sắp văng lỗi `OutOfMemoryError`.

---

## 5. Interview Questions

**1. [Tối Ưu] Một ứng dụng Web báo cáo rằng thi thoảng API bị "Treo" khoảng 3 giây. Mở file GC Log lên, thấy các dòng `[Full GC]`. Dựa vào kiến thức về Generational GC, làm sao để hạn chế Full GC xảy ra?**
- **Giải thích**: 
Mục tiêu tối thượng của GC Tuning là: **"Giết Object ngay khi nó còn Trẻ (Ở Minor GC) - Đừng để nó lọt vào Old Gen"**.
Có 2 hướng giải quyết:
1. **Tăng kích thước Young Gen (`-Xmn`):** Nếu Young Gen quá nhỏ, phòng Eden đầy cực kỳ nhanh. Lập tức các Object chưa kịp già (nhưng Eden hết chỗ) đã bị ÉP ÉP thăng cấp non (Premature Promotion) lên Old Gen. Hãy nới rộng Young Gen ra để Object có đủ thời gian "Sống và Tự sinh tự diệt" ở khu vực Trẻ.
2. **Kiểm tra Memory Leak / Cache quá khổ:** Rất nhiều Dev khai báo biến `static HashMap` làm bộ đệm (Cache) lưu trữ dữ liệu DB. Vì nó là static (Sống vô tận), nó sẽ thăng cấp lên Old Gen và ăn chặt ở đó. Khi Cache phình to đầy Old Gen, Full GC sẽ hú còi liên tục nhưng KHÔNG THỂ DỌN ĐƯỢC CÁI CACHE ĐÓ. Cần thay thế bằng các thư viện Cache chuyên nghiệp (như Redis, Caffeine) có cơ chế tự động đuổi (Eviction) dữ liệu cũ.

**2. [Khái niệm] Minor GC có bao giờ gây ra hiện tượng Stop-The-World không? Nhiều Lập trình viên lầm tưởng rằng chỉ có Full GC mới gây dừng ứng dụng, điều này đúng hay sai?**
- **Giải thích**: 
Điều đó là **SAI HOÀN TOÀN**. 
MỌI loại GC (Minor, Major, Full) đều kích hoạt Stop-The-World (STW). 
Bởi vì khi GC tiến hành Di chuyển Object từ Eden sang Survivor (Bước Compact), nó PHẢI BẮT CÁC THREAD DỪNG LẠI. Nếu không dừng, lỡ Thread đang thao tác với Object đó trong lúc nó bị bê đi chỗ khác thì sẽ gây lỗi Crash bộ nhớ ngay lập tức. 
Chỉ là thời gian STW của Minor GC quá bé (1-5 mili-giây) nên ứng dụng Web (thường có độ trễ mạng vài chục mili-giây) không thể nhận ra sự gián đoạn này. Nhưng đối với các hệ thống Giao dịch Tần suất cao (High-Frequency Trading) tính bằng micro-giây, Minor GC cũng là một mối bận tâm lớn.

---

## 6. References & Cross References
- **See Also**: [349-Generational-GC.md](349-Generational-GC.md), [363-Memory-Leaks-in-Java.md](363-Memory-Leaks-in-Java.md).
- **Concept**: Minor GC, Full GC, STW Pause, Premature Promotion, GC Logs.
