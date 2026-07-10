```yaml
Difficulty: Medium
Prerequisites:
  - 351-Serial-GC
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Medium
Production Importance: High (Bộ GC mặc định của Java 8)
Java Version:
  - Tối ưu nhất cho Java 8
```

# 352 - Kẻ Bức Tốc (Parallel GC / Throughput Collector) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau kỷ nguyên của máy tính lõi đơn, các CPU đa nhân (Dual-core, Quad-core) bắt đầu thống trị thế giới. 
Serial GC (với 1 công nhân dọn rác - Bài 351) trở nên vô cùng lãng phí tài nguyên. Nếu Server có 8 nhân CPU, tại sao lại để 1 nhân hì hục dọn rác còn 7 nhân kia ngồi chơi xơi nước?

Từ đó, **Parallel GC (Dọn rác song song)** ra đời. Đây là vị Vua không ngai của thế hệ Java 8 (Nó là Bộ GC mặc định nếu bạn cài Java 8).
Kết thúc bài học, bạn sẽ hiểu vì sao nó được mệnh danh là "Throughput Collector" (Kẻ đoạt doanh số), và cái giá phải trả khi nó hoạt động.

---

## 2. Đặc Điểm Của Parallel GC

Nguyên lý hoạt động của Parallel GC cực kỳ đơn giản: **Lấy thịt đè người**.

- Trạng thái bình thường: Ứng dụng chạy bung nóc trên tất cả các nhân CPU.
- Khi Heap đầy: Còi báo động Stop-The-World (STW) kích hoạt. MỌI luồng ứng dụng bị đóng băng (Y hệt Serial GC).
- NHƯNG ĐIỂM KHÁC BIỆT: Thay vì gọi 1 công nhân, Parallel GC sẽ thả **MỘT BIỆT ĐỘI HÀNG CHỤC CÔNG NHÂN (Threads)** ùa vào Heap. (Thường số lượng công nhân GC bằng đúng số nhân CPU của Server).
- Các công nhân này chia nhau ra, người dọn góc này, người quét góc kia (Làm việc song song - Parallel). 
- Do có nhiều người làm, thời gian STW được **RÚT NGẮN CỰC KỲ ĐÁNG KỂ** so với Serial GC (Ví dụ Serial dọn mất 1 giây, Parallel dọn mất 0.2 giây).
- Dọn xong, tất cả công nhân rút lui, trả lại CPU cho ứng dụng.

---

## 3. Danh Hiệu "Throughput Collector"

Trong giới tối ưu hiệu năng JVM, có một cuộc chiến không hồi kết giữa 2 chỉ số:
1. **Throughput (Thông lượng):** Lượng công việc (Request) mà Server xử lý được trong 1 giây (Càng nhiều càng tốt).
2. **Latency (Độ trễ/Thời gian phản hồi):** Thời gian để trả lời 1 Request (Càng thấp càng tốt).

**Parallel GC là vị vua tối cao của Thông lượng (Throughput).**
Tại sao? 
Bởi vì khi chưa bị đầy rác, nó KHÔNG HỀ chạy bất kỳ cái Thread dọn dẹp ngầm nào ở chế độ nền (Background). Nó nhường 100% tài nguyên CPU cho ứng dụng xử lý Business Logic.
Điều này giúp ứng dụng xử lý được lượng Request khổng lồ nhất (Max Throughput). Nó đặc biệt thích hợp cho các Hệ thống tính toán lô (Batch Processing), Xử lý báo cáo cuối ngày, Tính lương, Trích xuất Excel... những nơi mà người ta CHỈ QUAN TÂM ĐẾN TỔNG THỜI GIAN HOÀN THÀNH, chứ không bận tâm đến việc thỉnh thoảng Server bị đơ 1-2 giây.

---

## 4. Cách Kích Hoạt và Tùy Chỉnh

- Trên Java 8, bạn KHÔNG CẦN kích hoạt vì nó là Default. 
- Từ Java 9 trở lên, muốn dùng nó phải truyền cờ: `-XX:+UseParallelGC`.
- Bạn có thể giới hạn số lượng công nhân GC bằng cờ: `-XX:ParallelGCThreads=<N>`. (Mặc định JVM tự lấy bằng số nhân CPU. Nhưng nếu Server của bạn chạy chung nhiều ứng dụng Docker, bạn nên bóp cờ này lại để tránh GC ăn hết CPU của ứng dụng khác).

---

## 5. Interview Questions

**1. [Tối ưu] Parallel GC rất giỏi trong việc tăng Throughput, nhưng tại sao các hệ thống Web (như Web E-Commerce, Sàn giao dịch chứng khoán) lại cực kỳ ghét nó và phải chuyển sang dùng G1 GC hoặc ZGC?**
- **Giải thích**: 
Vì yếu điểm chí mạng của Parallel GC là **Latency (Độ trễ) bất định**.
Đối với Web E-Commerce hoặc Sàn chứng khoán, trải nghiệm người dùng (UX) và thời gian thực là sống còn. Người dùng gõ lệnh Mua Cổ Phiếu, họ kỳ vọng kết quả trả về dưới 50ms. 
Nếu dùng Parallel GC, khi rác đầy (đặc biệt là lúc Full GC - dọn Old Gen), nó SẼ CHẶN ĐỨNG (STW) toàn bộ hệ thống. Nếu Heap càng to (Ví dụ 16GB), dù có nhiều công nhân quét song song, thời gian STW vẫn có thể vọt lên 2 - 3 giây.
Khách hàng bị treo máy 3 giây sẽ tức giận hủy đơn. Do đó, các hệ thống Web hiện đại chấp nhận HI SINH Throughput (Ứng dụng chạy chậm đi một chút) để dùng các bộ GC Low-Latency (Như G1, ZGC - Luôn đảm bảo độ trễ STW cực thấp < 10ms).

---

## 6. References & Cross References
- **See Also**: [351-Serial-GC.md](351-Serial-GC.md), [354-G1-GC.md](354-G1-GC.md) (Đối thủ Low-Latency).
- **Concept**: Parallel Threads, Throughput vs Latency, Stop-The-World duration.
