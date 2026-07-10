```yaml
Difficulty: Medium
Prerequisites:
  - 347-Garbage-Collection-Basics
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Thuật toán cốt lõi)
Interview Frequency: High (Cơ chế hoạt động của thuật toán dọn rác)
Production Importance: High
Java Version:
  - All versions
```

# 348 - Đánh Dấu & Quét Dọn (Mark-and-Sweep Algorithm) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 347, chúng ta đã biết GC dùng GC Roots để quyết định ai sống ai chết. Nhưng CỤ THỂ thuật toán đó diễn ra như thế nào trên mặt trận vật lý (RAM)?
Thuật toán nền móng, kinh điển nhất, và là cha đẻ của mọi thuật toán GC hiện đại (kể cả G1 hay ZGC) chính là **Mark-and-Sweep (Đánh dấu và Quét)**.

Kết thúc bài học, bạn sẽ hiểu 2 bước cốt lõi của thuật toán này, và vì sao bước thứ 3 (Compact - Dồn mảnh) lại ra đời để giải quyết thảm họa "Phân mảnh bộ nhớ" (Fragmentation).

---

## 2. Giai đoạn 1: Đánh Dấu (Mark Phase)

Khi RAM (Heap) đầy, còi báo động Stop-The-World hú lên. Mọi Thread của ứng dụng đứng im. Thuật toán bắt đầu.

- Ban đầu, GC mặc định TOÀN BỘ các ô nhớ trên Heap đều là Rác (Unmarked).
- GC bắt đầu xuất phát từ các **GC Roots** (Biến cục bộ, Biến tĩnh).
- Nó lần theo con trỏ thứ nhất, chạm vào Object A. Nó lấy cây cọ sơn màu Xanh lên Object A (Đánh dấu: **Alive/Marked**).
- Object A lại có một biến tham chiếu trỏ sang Object B. GC dò theo sợi dây đó, sơn màu Xanh lên Object B.
- Nó lặp đi lặp lại trò chơi mò mẫm này (Duyệt đồ thị theo chiều sâu/chiều rộng) cho đến khi không còn sợi dây nào để đi nữa.
- KẾT QUẢ GIAI ĐOẠN 1: Một nửa bản đồ Heap được sơn màu Xanh (Sống). Nửa còn lại vẫn màu Trắng (Rác).

---

## 3. Giai đoạn 2: Quét Dọn (Sweep Phase)

Bước này cực kỳ bạo lực và đơn giản.
- GC cầm chổi đi quét qua TOÀN BỘ Heap từ đầu tới cuối.
- Cứ gặp Object nào KHÔNG CÓ MÀU XANH (Unmarked), nó sẽ xóa sổ Object đó ngay lập tức, trả lại vùng trống cho RAM.
- Gặp Object có màu Xanh, nó tha mạng, và lấy giẻ lau sạch màu Xanh đó đi (Để chuẩn bị cho đợt quét rác lần sau).

---

## 4. Thảm Họa Phân Mảnh (Fragmentation) & Bước 3: Compact

Thuật toán Mark-and-Sweep ở trên nghe có vẻ hoàn hảo, nhưng khi chạy thực tế một thời gian, JVM lại văng lỗi `OutOfMemoryError` dù RAM CÒN TRỐNG RẤT NHIỀU! Tại sao?

**Đó là lỗi Phân mảnh bộ nhớ (Memory Fragmentation):**
Giả sử Heap của bạn trống 50MB. Nhưng nó không trống liền mạch. Nó bị các Object còn sống nằm lởm chởm xen kẽ, tạo ra hàng ngàn lỗ hổng nhỏ bé, mỗi lỗ khoảng 1MB.
Bây giờ, bạn gõ lệnh `new byte[10 * 1024 * 1024]` (Tạo mảng 10MB). Mảng yêu cầu RAM phải TRỐNG LIỀN MẠCH. Dù tổng RAM trống là 50MB, nhưng không có cái lỗ nào nhét vừa cục 10MB cả. Thế là JVM sập!

**Giải pháp - Giai đoạn 3: Dồn Mảnh (Compact Phase):**
Để chống lại việc này, các thuật toán GC hiện đại (Như Mark-Sweep-Compact) thêm một bước thứ 3 vào sau bước Quét.
- Sau khi quét xong Rác và tạo ra các lỗ hổng.
- GC sẽ chơi trò Xếp Hình (Tetris). Nó **Di chuyển (Copy/Move)** tất cả các Object còn sống dồn cục về sát một bên góc trái của Heap.
- Kết quả: Góc phải của Heap sẽ tạo ra một khoảng Trống khổng lồ liền mạch! Bạn tha hồ nhét mảng bự vào.
- *Lưu ý: Bước dồn mảnh này CỰC KỲ TỐN THỜI GIAN, vì GC vừa phải dời chỗ Object, vừa phải chạy đi Cập nhật lại địa chỉ con trỏ của tất cả các biến đang dùng Object đó.*

---

## 5. Interview Questions

**1. [Hiệu năng] Trong 3 bước: Mark, Sweep, Compact. Bước nào tốn thời gian nhất và gây ra hiện tượng Stop-The-World lâu nhất?**
- **Giải thích**: 
**Bước Mark (Đánh dấu) và Bước Compact (Dồn mảnh)** là 2 thủ phạm chính.
- Bước Sweep chỉ đơn giản là chạy từ đầu đến cuối mảng và xóa, rất nhanh.
- Bước Mark phụ thuộc vào SỐ LƯỢNG OBJECT CÒN SỐNG. Nếu ứng dụng của bạn có 1 triệu Object đang sống liên kết chằng chịt, GC phải đi bộ lần mò qua từng sợi dây một. Càng nhiều đồ sống, STW càng lâu.
- Bước Compact là khủng khiếp nhất vì nó liên quan đến việc Di chuyển vật lý dữ liệu trên RAM và Cập nhật lại hàng triệu con trỏ. (Đó là lý do G1 và ZGC hiện đại tập trung tối ưu quá trình Compact này).

**2. [Kiến Trúc] Tại sao Java không dùng thuật toán "Đếm tham chiếu" (Reference Counting) như Python/iOS Swift để dọn rác ngay khi Object hết tác dụng (Tránh bị STW), mà lại phải dùng Mark-and-Sweep?**
- **Giải thích**: 
Thuật toán Reference Counting gắn một biến đếm `count` vào mỗi Object. Có ai trỏ tới thì `count++`, gỡ trỏ thì `count--`. Khi `count == 0` thì tự hủy. Nó mượt mà không có STW.
Tuy nhiên, Java KHÔNG DÙNG vì 2 lý do chí mạng:
1. **Lỗi Tham chiếu vòng (Circular Reference):** Object A trỏ B, B trỏ A. Cả hai tạo thành hòn đảo cô lập không ai dùng, nhưng biến `count` của chúng luôn = 1. Rác này vĩnh viễn không bị dọn gây Memory Leak. Mark-and-Sweep giải quyết được vì nó dò từ Rễ (GC Roots).
2. **Chi phí Đa luồng (Thread-safety):** Trong môi trường đa luồng (Thế mạnh của Java), nếu 100 Thread cùng sửa con trỏ tới Object A, cái biến đếm `count` đó phải được Khóa (Lock/CAS) liên tục để tránh Race Condition. Điều này sẽ bóp nghẹt hiệu năng của cả hệ thống lúc đang chạy bình thường. Mark-and-Sweep thì để hệ thống chạy bung nóc, khi nào đầy mới STW để dọn một mẻ.

---

## 6. References & Cross References
- **See Also**: [347-Garbage-Collection-Basics.md](347-Garbage-Collection-Basics.md), [349-Generational-GC.md](349-Generational-GC.md).
- **Concept**: Mark-and-Sweep, Memory Fragmentation, Reference Counting, STW pause.
