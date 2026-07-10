```yaml
Difficulty: Medium
Prerequisites:
  - 352-Parallel-GC
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Hiểu lịch sử phát triển JVM)
Interview Frequency: Low (Đã bị khai tử từ Java 14, nhưng có thể hỏi để so sánh)
Production Importance: Low (Không nên dùng cho dự án mới)
Java Version:
  - Khai tử từ Java 14
```

# 353 - Vị Vua Hết Thời (CMS GC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Parallel GC (Bài 352) rất tuyệt vời vì nó dọn rác cực nhanh (Thông lượng cao). Nhưng nó mắc phải một tội lỗi lớn: Khi nó dọn rác, nó BẮT TẤT CẢ PHẢI DỪNG LẠI (Stop-The-World) suốt quá trình đó.
Đối với các hệ thống Web cần độ trễ thấp (Low Latency), việc bị đơ 2-3 giây lúc Full GC là không thể chấp nhận được.

Vì thế, Oracle đã tạo ra **CMS (Concurrent Mark Sweep) GC**. Mục tiêu tối thượng của nó là giảm thiểu thời gian STW xuống mức thấp nhất có thể.
Kết thúc bài học, bạn sẽ hiểu ý tưởng "Vừa chạy vừa dọn" của CMS, và lý do vì sao một bộ GC nghe có vẻ hoàn hảo như vậy lại bị Oracle chính thức KHAI TỬ (Removed) ở Java 14.

---

## 2. Ý Tưởng "Vừa Chạy Vừa Dọn" (Concurrent)

Từ khóa quan trọng nhất của CMS là **Concurrent (Đồng thời)**.

Ở các bộ GC cũ (Serial, Parallel), khi quét rác thì ứng dụng bị Đóng Băng hoàn toàn.
Còn ở CMS, khi nó dọn vùng **Old Generation**:
- Nó thiết kế thuật toán sao cho các Thread Dọn rác có thể **CHẠY SONG SONG CÙNG LÚC** với các Thread xử lý Request của ứng dụng.
- Khách hàng vẫn đang Mua hàng trên Web, trong khi đó ngầm bên dưới, công nhân CMS vẫn đang đi vòng quanh gõ gõ đánh dấu (Mark) các Object.
- Nó chỉ cần gọi STW (Đóng băng) ở 2 khoảnh khắc ĐẦU và CUỐI rất chớp nhoáng để chốt sổ dữ liệu. Còn lại 80% thời gian cày cuốc nặng nhọc nhất, nó nhường CPU cho khách hàng dùng song song.
- Nhờ vậy, thời gian STW của CMS có thể chỉ còn 1/10 so với Parallel GC. Khách hàng lướt Web mượt mà không cảm nhận được Server đang dọn rác.

---

## 3. Vì Sao CMS Bị Khai Tử? (Lỗi Thiết Kế Chí Mạng)

CMS đã từng là tượng đài Low-Latency trong suốt thập kỷ 2000-2010. Nhưng nó mang trong mình 2 căn bệnh nan y không thể chữa khỏi:

1. **Căn Bệnh Phân Mảnh (Fragmentation):** 
   - Đúng như tên gọi của nó (Concurrent Mark Sweep), nó chỉ có bước Mark và Sweep, **NÓ KHÔNG CÓ BƯỚC COMPACT (Dồn Mảnh)**. 
   - Nó không dồn mảnh vì dồn mảnh bắt buộc phải dời chỗ Object vật lý trên RAM, mà việc dời chỗ Object trong lúc ứng dụng vẫn đang chạy (Concurrent) là điều CỰC KỲ KHÓ lúc bấy giờ.
   - Hậu quả: Sau một thời gian chạy, Old Gen trở thành một miếng bọt biển đầy lỗ hổng lởm chởm. Khi có một Object Khổng lồ thăng cấp lên Old Gen, CMS bó tay vì không có lỗ trống nào nhét vừa.
   - Lúc này CMS vỡ trận, nó phải kích hoạt **Bản Năng Sinh Tồn (Fallback)**: Đóng băng toàn bộ Server (STW dài thê thảm), chuyển giao quyền lực lại cho thằng Serial GC cùi bắp chạy 1 luồng đi thu dọn và dồn mảnh. Server đơ hẳn 10 giây!

2. **Căn Bệnh Lõi Quá Phức Tạp:**
   - Mã nguồn C++ lõi của CMS quá cồng kềnh, chắp vá và khó maintain. Oracle quyết định từ bỏ nó để dồn lực cho thế hệ mới (G1 GC và ZGC). Nó bị Deprecated ở Java 9 và chính thức bị XÓA HOÀN TOÀN khỏi mã nguồn từ Java 14.

---

## 4. Interview Questions

**1. [Kiến Trúc] Khái niệm "Concurrent" (Đồng thời) khác với "Parallel" (Song song) như thế nào trong ngữ cảnh của Garbage Collector?**
- **Giải thích**: 
Hai khái niệm này rất hay bị nhầm lẫn trong phỏng vấn.
- **Parallel (Song song):** Nhấn mạnh vào việc dùng **Nhiều luồng GC (Multithreading)** cùng làm việc. Nhưng khi các luồng GC này làm việc, ứng dụng chính (Application Threads) BỊ ĐÓNG BĂNG. (Các công nhân GC làm song song với nhau).
- **Concurrent (Đồng thời):** Nhấn mạnh vào việc các luồng GC làm việc **SONG SONG VỚI ỨNG DỤNG CHÍNH**. Application Threads KHÔNG BỊ ĐÓNG BĂNG (Không có STW hoặc STW rất ngắn). Khách hàng vẫn gọi API bình thường trong khi rác vẫn đang được dọn dẹp dưới nền.

---

## 5. References & Cross References
- **See Also**: [352-Parallel-GC.md](352-Parallel-GC.md), [354-G1-GC.md](354-G1-GC.md) (Người kế nhiệm CMS).
- **Concept**: Concurrent GC, Memory Fragmentation, Concurrent Mode Failure.
