```yaml
Difficulty: Easy
Prerequisites:
  - 349-Generational-GC
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: Low (Chỉ dùng cho cấu hình siêu nhẹ hoặc thiết bị nhúng)
Java Version:
  - All versions
```

# 351 - Công Nhân Đơn Độc (Serial GC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Java cung cấp cho bạn một kho vũ khí gồm 5-6 Bộ dọn rác (GC) khác nhau. Tùy thuộc vào cấu hình Server và đặc thù ứng dụng, bạn sẽ chọn một bộ GC phù hợp nhất.

Vũ khí cổ điển nhất, thô sơ nhất, và xuất hiện từ buổi bình minh của Java chính là **Serial GC (Dọn rác tuần tự)**.
Kết thúc bài học, bạn sẽ hiểu cơ chế hoạt động của anh công nhân đơn độc này, và trong hoàn cảnh "túng quẫn" nào thì bạn mới nên gọi anh ta ra làm việc.

---

## 2. Đặc Điểm Của Serial GC

Đúng như tên gọi "Serial" (Tuần tự/Đơn luồng), bộ GC này chỉ có ĐÚNG MỘT CÔNG NHÂN (Một Thread duy nhất) được giao nhiệm vụ đi dọn rác.

**Cơ chế hoạt động:**
- Khi Heap đầy, còi Stop-The-World (STW) kích hoạt. Tất cả các luồng ứng dụng phải đóng băng.
- Anh công nhân Serial lững thững bước vào Heap. Anh ta một mình làm mọi việc:
  - Một mình Đánh dấu (Mark) hàng triệu Object.
  - Một mình Quét dọn (Sweep) rác.
  - Một mình khiêng các Object còn sống dồn vào một góc (Compact).
- Khi anh ta làm xong mọi việc (Có thể tốn rất nhiều thời gian), anh ta mở cửa cho ứng dụng chạy tiếp.

**Thuật toán sử dụng:**
- Vùng Young Gen: Dùng thuật toán **Mark-Copy** (Đánh dấu và Copy sang phòng Survivor).
- Vùng Old Gen: Dùng thuật toán **Mark-Sweep-Compact** (Đánh dấu, Quét và Dồn mảnh).

---

## 3. Khi Nào Nên Dùng Serial GC?

Nghe có vẻ tồi tệ, vậy tại sao Java vẫn giữ lại Serial GC đến tận ngày nay?
Bởi vì "Dao mổ trâu không thể dùng giết gà". 

Nếu bạn triển khai ứng dụng Java lên một thiết bị IoT (Internet of Things), máy quẹt thẻ POS, hoặc chạy một cái Container Docker **chỉ được cấp đúng 1 nhân CPU (1 Core) và 100MB RAM**.
- Nếu bạn bật các bộ GC hiện đại (Đa luồng). Chúng sẽ tự động sinh ra 10 Thread dọn rác. 10 Thread này tranh giành nhau 1 nhân CPU bé nhỏ, sinh ra chi phí Context Switching (Đảo ngữ cảnh) cực kỳ nặng nề, làm Server còn lag hơn. Lại còn tốn thêm RAM để duy trì các Thread dọn rác đó.
- Lúc này, **Serial GC là Vị Cứu Tinh**. Vì nó chỉ có 1 Thread dọn rác, nó vô cùng nhẹ nhàng, tốn cực ít tài nguyên (Low Footprint), và chạy cực kỳ hiệu quả trên môi trường Đơn nhân.

---

## 4. Cách Kích Hoạt

Để ép JVM sử dụng Serial GC, bạn chạy ứng dụng với cờ sau:
`java -XX:+UseSerialGC -jar myapp.jar`

*(Lưu ý: Trên các máy tính/server hiện đại có nhiều nhân CPU (Multi-core), JVM sẽ không bao giờ chọn Serial GC làm bộ dọn rác mặc định).*

---

## 5. Interview Questions

**1. [Kiến Trúc] Sự khác nhau lớn nhất giữa Serial GC và các bộ GC hiện đại khác là gì?**
- **Giải thích**: 
Điểm khác biệt CỐT LÕI nằm ở số lượng luồng (Threads) tham gia dọn dẹp.
- Serial GC là thiết kế **Single-threaded (Đơn luồng)**. Khi STW xảy ra, chỉ có ĐÚNG 1 luồng thực hiện việc dọn rác.
- Các bộ GC hiện đại (như Parallel, G1) là thiết kế **Multi-threaded (Đa luồng)**. Khi STW xảy ra, hàng tá luồng dọn rác sẽ ùa vào Heap để làm việc song song, giúp rút ngắn thời gian đóng băng một cách chóng mặt. Đổi lại, chúng ngốn nhiều CPU và RAM hơn để quản lý các luồng song song đó.

---

## 6. References & Cross References
- **See Also**: [348-Mark-and-Sweep.md](348-Mark-and-Sweep.md), [352-Parallel-GC.md](352-Parallel-GC.md).
- **Concept**: Single-threaded GC, STW Pause, Low Footprint, IoT Java.
