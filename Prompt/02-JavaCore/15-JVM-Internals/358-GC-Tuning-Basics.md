```yaml
Difficulty: Hard
Prerequisites:
  - 354-G1-GC
  - 350-Minor-Major-Full-GC
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: High (Dành cho vị trí Senior/DevOps)
Production Importance: Extreme (Cứu hệ thống thoát khỏi cảnh giật lag)
Java Version:
  - All versions
```

# 358 - Tam Giác Sắt Của GC (GC Tuning Basics) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi tìm hiểu hàng loạt các bộ Garbage Collector từ Serial, Parallel đến G1, ZGC. Bạn có thể sẽ lóa mắt và tự hỏi: "Vậy tóm lại tôi phải set cờ gì để ứng dụng của tôi chạy ngon nhất?".

Giới chuyên gia JVM có một câu châm ngôn: **"Cách tốt nhất để Tuning GC là ĐỪNG Tuning gì cả"**.
Những kỹ sư của Oracle đã nhét vô số thuật toán Học máy (Heuristics) cực kỳ thông minh vào JVM để nó tự động điều chỉnh. Việc Lập trình viên thiếu hiểu biết cố tình gắn vài cái cờ Copy-Paste từ StackOverflow đôi khi lại phá hỏng hoàn toàn thuật toán đó.

Tuy nhiên, khi hệ thống thực sự gặp vấn đề quá tải, bạn bắt buộc phải xắn tay áo lên can thiệp.
Kết thúc bài học, bạn sẽ nắm được "Tam Giác Sắt" của GC Tuning, và 3 nguyên tắc vàng trước khi thêm bất kỳ cờ JVM nào.

---

## 2. Tam Giác Sắt (The Iron Triangle of GC)

Trong thế giới hệ thống, bạn không thể có tất cả. GC Tuning là nghệ thuật cân bằng giữa 3 đỉnh của một Tam Giác:

1. **Throughput (Thông lượng):** Tỷ lệ phần trăm thời gian CPU dành cho ứng dụng CHÍNH (Xử lý request) so với thời gian dành cho GC dọn rác. (Ví dụ: Throughput 99% nghĩa là ứng dụng chạy 99 giây, GC tốn 1 giây). -> *Càng lớn càng tốt.*
2. **Latency (Độ trễ / Thời gian dừng STW):** Thời gian tối đa mà ứng dụng bị "Đóng băng" mỗi lần GC chạy. -> *Càng nhỏ càng tốt.*
3. **Footprint (Dấu chân bộ nhớ / RAM):** Kích thước tổng lượng RAM vật lý mà bạn cấp cho ứng dụng (Tham số `-Xmx`). -> *Càng nhỏ càng tiết kiệm tiền mua Server.*

**Quy luật nghiệt ngã:** Bạn chỉ có thể tối ưu tối đa 2 đỉnh, và phải hi sinh đỉnh còn lại.
- **Muốn Throughput lớn + Footprint nhỏ:** Bạn cấp RAM ít, bắt hệ thống cày cuốc liên tục (Parallel GC). Nhưng khi đầy rác, nó sẽ đóng băng (STW dài), đập nát đỉnh Latency.
- **Muốn Latency nhỏ + Footprint nhỏ:** Bạn cấp RAM ít, muốn ứng dụng không bị đơ. Bắt buộc GC phải chạy rón rén dọn rác LIÊN TỤC suốt ngày. Điều này làm ngốn CPU, bóp nghẹt đỉnh Throughput.
- **Muốn Throughput lớn + Latency nhỏ:** (Ước mơ của mọi ứng dụng). Đổi lại, bạn phải phá bỏ đỉnh Footprint: Bạn phải chi cực nhiều tiền mua Server siêu khủng, cắm thanh RAM 64GB, và dùng ZGC để chứa rác khổng lồ mà không cần dọn liên tục.

---

## 3. Ba Nguyên Tắc Vàng Khi Tuning

**Nguyên tắc 1: Đo lường trước, Chỉnh sửa sau.**
Tuyệt đối không được đoán mò. Bạn phải bật tính năng ghi Log của GC (Bài 359) để thu thập dữ liệu về Throughput và Latency hiện tại. Nếu Throughput đang ở mức 98%, và Latency là 50ms, hệ thống của bạn ĐANG RẤT ỔN. Đừng rảnh rỗi sinh nông nổi đi chỉnh sửa.

**Nguyên tắc 2: Sửa Code trước khi Sửa GC.**
Nếu Code của bạn viết quá tệ (Khởi tạo `new BigDecimal` ngập tràn trong vòng lặp, Lưu 1 triệu Record từ DB vào List), thì có ZGC của Chúa Jesus giáng trần cũng không cứu nổi Server. Hãy tối ưu cấu trúc dữ liệu và thuật toán trước tiên. Tuning GC là giải pháp BƯỚC CÙNG.

**Nguyên tắc 3: Chọn đúng Bộ GC (GC Collector).**
- Ứng dụng Backend xử lý Batch (Tính lương cuối tháng): Chọn **Parallel GC** để xong việc nhanh nhất.
- Ứng dụng Web / API phục vụ Khách hàng: Dùng **G1 GC** (Nếu JVM cấp < 8GB RAM).
- Ứng dụng Chứng Khoán / Chat Realtime (Đòi hỏi STW < 10ms): Dùng **ZGC** hoặc **Shenandoah** (Và chuẩn bị sẵn Server RAM to).

---

## 4. Các Tham Số Cấu Hình Cốt Lõi

Khi phải Tuning, hãy tuân theo trình tự: Xác định Kích thước -> Xác định Thế hệ -> Xác định Mục tiêu.

1. **Bơm RAM (Tùy chỉnh Footprint):**
   - `-Xms4g -Xmx4g`: Cấp 4GB RAM ngay từ đầu (Chống hiện tượng Resize Heap gây lag - Xem lại Bài 339).
   - `-XX:MaxMetaspaceSize=256m`: Khóa chặt Metaspace (Tránh OOM HĐH do rò rỉ Class - Bài 338).
2. **Cân đối Tỷ lệ Thế hệ (Young vs Old):**
   - `-Xmn2g`: Cố định kích thước Young Gen là 2GB. (Rất nguy hiểm nếu không hiểu rõ).
   - `-XX:NewRatio=2`: (Old Gen lớn gấp đôi Young Gen). Tỷ lệ này rất nhạy cảm. Nếu Young Gen quá nhỏ, rác sinh ra sẽ lọt thẳng xuống Old Gen gây Full GC liên tục (Premature Promotion). Nếu Young quá to, Old Gen thu hẹp lại không đủ chứa các Bean lâu năm. Tốt nhất HÃY ĐỂ G1 TỰ ĐỘNG CÂN CHỈNH.
3. **Chốt Mục Tiêu Độ Trễ (Cho G1 GC):**
   - `-XX:MaxGCPauseMillis=200`: Chỉ thị cho G1 cố gắng giữ STW dưới 200ms. Đừng set nhỏ quá 50ms nếu Heap của bạn nhỏ, G1 sẽ vỡ trận.

---

## 5. Interview Questions

**1. [Thực Chiến] Một Server Spring Boot (G1 GC, 4GB RAM) liên tục bị Full GC mỗi 5 phút/lần. Khi kiểm tra Heap Dump, tôi thấy tổng lượng Object còn sống (Live Data Size) chỉ chiếm khoảng 500MB. Lỗi nằm ở đâu và cần điều chỉnh cờ JVM nào?**
- **Giải thích**: 
Lượng Live Data Size chỉ có 500MB (Rất bé so với 4GB RAM), chứng tỏ KHÔNG CÓ Memory Leak. 
Sự cố ở đây là rác đẻ ra quá nhanh khiến G1 không kịp thở. Nguyên nhân kinh điển nhất là do Tham số MaxGCPauseMillis bị set QUÁ NHỎ (Ví dụ bạn set `-XX:MaxGCPauseMillis=20`).
- Vì bạn ép G1 chỉ được STW 20ms, nên mỗi lần nó dọn dẹp, nó chỉ hốt được một nhúm rác bé tí xíu.
- Trong khi đó, ứng dụng đẻ rác liên tục. Dần dần, Heap 4GB bị ngập trong rác (Allocation Failure). G1 bó tay và gọi Full GC.
- **Cách Fix:** Gỡ ngay cờ `MaxGCPauseMillis` ra để JVM tự trả về mặc định 200ms, hoặc nới rộng nó ra 300ms để G1 có thời gian dọn rác sạch sẽ hơn trong mỗi đợt quét.

---

## 6. References & Cross References
- **See Also**: [350-Minor-Major-Full-GC.md](350-Minor-Major-Full-GC.md), [339-Heap-Area.md](339-Heap-Area.md), [359-JVM-Flags-Options.md](359-JVM-Flags-Options.md).
- **Concept**: GC Tuning, Throughput, Latency, Footprint, The Iron Triangle.
