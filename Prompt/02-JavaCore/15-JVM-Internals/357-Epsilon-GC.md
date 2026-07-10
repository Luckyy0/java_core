```yaml
Difficulty: Easy
Prerequisites:
  - 347-Garbage-Collection-Basics
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min (Bản chất hệ thống)
Interview Frequency: Low
Production Importance: Low (Chỉ dành cho các kịch bản Test đặc biệt hoặc Microservices sống cực ngắn)
Java Version:
  - Java 11+
```

# 357 - Kẻ Buông Xuôi (Epsilon GC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mục đích tồn tại của Garbage Collector là gì? Là dọn rác.
Vậy bạn sẽ nghĩ sao về một bộ Garbage Collector... HOÀN TOÀN KHÔNG DỌN RÁC?
Đó chính là sự tồn tại kỳ lạ của **Epsilon GC (Bộ dọn rác No-Op)** ra mắt từ Java 11.

Kết thúc bài học, bạn sẽ hiểu vì sao Oracle lại rảnh rỗi sinh ra một bộ GC "vô tích sự" như vậy, và nó mang lại lợi ích khủng khiếp gì trong những tình huống đặc thù.

---

## 2. Đặc Điểm Của Epsilon GC

Epsilon GC hoạt động với một phương châm duy nhất: **Sinh ra, nhưng không bao giờ giết đi.**

- Khi ứng dụng gọi lệnh `new Customer()`, Epsilon GC thực hiện cực kỳ xuất sắc nhiệm vụ của nó: Chạy vào Heap, khoanh vùng một khu vực trống, cấp phát 메모리 cho Object, và trả về con trỏ.
- Nhưng khi Heap đầy thì sao?
- Các GC bình thường (G1, ZGC) sẽ hú còi Stop-The-World đi quét dọn.
- Còn Epsilon GC? Nó **BUÔNG XUÔI**. Nó không làm gì cả. Nó lập tức ném thẳng một cái ngoại lệ `java.lang.OutOfMemoryError` vào mặt ứng dụng và SẬP SERVER.

---

## 3. Tại Sao Lại Cần Một Kẻ Buông Xuôi?

Nghe có vẻ điên rồ, nhưng việc KHÔNG LÀM GÌ CẢ (No-Op) mang lại một sức mạnh tuyệt đối: **ZERO OVERHEAD (Không tốn một chút sức lực dư thừa nào).**

Khi bạn bật G1 hay ZGC, dù ứng dụng đang rảnh rỗi, JVM vẫn ngấm ngầm tạo ra hàng chục luồng GC (GC Threads), chèn các đoạn mã Barrier, liên tục chạy quanh Heap tuần tra. Điều này ngốn RAM và CPU một cách lãng phí.
Epsilon vứt bỏ toàn bộ những rườm rà đó. Nó biến Java trở thành một cỗ máy đua F1 thuần túy, 100% tài nguyên CPU được dồn cho việc chạy Business Logic. Tốc độ thực thi mã nguồn lúc này là **Đỉnh cao tuyệt đối**.

**Ứng dụng thực tế của Epsilon GC:**

1. **Hiệu chuẩn Hiệu năng (Performance Testing & Benchmarking):** Khi bạn viết một thuật toán sắp xếp siêu nhanh, bạn muốn đo chính xác xem thuật toán đó tốn bao nhiêu nano-giây. Nếu dùng G1 GC, lỡ đang đo mà G1 nhảy vào dọn rác thì thời gian đo sẽ bị sai lệch. Bật Epsilon GC, bạn sẽ có một môi trường "vô trùng" tuyệt đối để đo lường.
2. **Microservices Siêu Ngắn (Ultra-short-lived tasks):** Trong kỷ nguyên Serverless, bạn có một hàm AWS Lambda chuyên nhận 1 file ảnh, nén lại, rồi lưu vào S3. Hàm này chạy mất 100ms và chỉ tạo ra khoảng 50MB Object. Bạn cấp cho nó cái RAM 128MB. Hàm chạy xong 100ms, toàn bộ Container Docker bị HĐH Hủy Diệt. 
   - Đằng nào cái Container cũng chết sau 100ms, tại sao phải bật GC dọn rác ở giây thứ 50 làm gì cho tốn CPU? Hãy bật Epsilon GC! Hàm Lambda sẽ chạy với tốc độ ánh sáng mà không bận tâm rác rưởi, vì đằng nào xong việc HĐH cũng sẽ dọn dẹp sạch sẽ (Xóa luôn cả cái JVM Process).

---

## 4. Cách Kích Hoạt Epsilon GC

Vì đây là một tính năng nguy hiểm, bạn phải truyền 2 cờ để kích hoạt (Cờ đầu tiên để mở khóa các tính năng thử nghiệm):
`java -XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC -jar myapp.jar`

---

## 5. Interview Questions

**1. [Vận Hành] Nếu tôi triển khai một ứng dụng Web Spring Boot dài hạn (Chạy 24/7) lên Production và vô tình bật cờ `-XX:+UseEpsilonGC`, điều gì sẽ xảy ra?**
- **Giải thích**: 
Ứng dụng Web của bạn sẽ chạy CỰC KỲ NHANH, nhanh hơn bất kỳ bộ GC nào khác... nhưng chỉ trong vài giờ (hoặc vài phút) đầu tiên.
Vì Epsilon không bao giờ dọn rác, mọi Object (từ các chuỗi String API, các kết nối DB) đều nằm chết cứng trong Heap. Lượng RAM trống sẽ cạn dần theo đường thẳng. Đến khi nhét không nổi byte nào nữa, ứng dụng sẽ "Tự sát" (Crash) bằng một thông báo `OutOfMemoryError: Java heap space`. Bạn sẽ bị đuổi việc ngay ngày hôm sau vì làm sập Server Production!

---

## 6. References & Cross References
- **See Also**: [347-Garbage-Collection-Basics.md](347-Garbage-Collection-Basics.md).
- **Concept**: Epsilon GC, No-Op Collector, Zero Overhead, AWS Lambda, Benchmarking.
