```yaml
Difficulty: Hard
Prerequisites:
  - 354-G1-GC
  - 355-ZGC
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Bản chất hệ thống)
Interview Frequency: Low (Kiến thức mở rộng, chủ yếu hỏi sự khác biệt với ZGC)
Production Importance: High (Lựa chọn thay thế ZGC trên một số nền tảng)
Java Version:
  - Java 12 (Thử nghiệm)
  - Java 15+ (Production-ready)
```

# 356 - Kẻ Cạnh Tranh Siêu Tốc (Shenandoah GC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bên cạnh con quái vật ZGC do chính chủ Oracle phát triển (Bài 355), thế giới Java còn chứng kiến sự trỗi dậy của một bộ GC Low-Latency khác đến từ gã khổng lồ **Red Hat**: đó là **Shenandoah GC**.

Slogan của Shenandoah cũng y hệt ZGC: **"Thời gian Stop-The-World dưới 10ms bất kể kích thước Heap lớn bao nhiêu"**.
Thậm chí Red Hat còn hào phóng đến mức họ đã back-port (mang ngược) Shenandoah về các phiên bản Java 8 và Java 11 (điều mà ZGC không có được ở Java 8).

Kết thúc bài học, bạn sẽ hiểu sự khác biệt cốt lõi giữa hai kỳ phùng địch thủ này: Trong khi ZGC dùng phép thuật ở "Con trỏ" (Colored Pointers), thì Shenandoah dùng phép thuật ở "Bản thân Object" (Brooks Pointers).

---

## 2. Phép Thuật Của Red Hat: Brooks Pointers

Như đã phân tích ở Bài 355, bài toán khó nhất của Low-Latency GC là: Làm sao để DỜI CHỖ (Compact) một Object từ ô RAM này sang ô RAM khác, mà KHÔNG CẦN BẮT HỆ THỐNG DỪNG LẠI (STW)?

ZGC giải quyết bằng cách giấu màu sắc vào Con trỏ.
Còn Shenandoah (Red Hat) không can thiệp vào Con trỏ, họ gắn thêm một cái Đuôi vào chính cái Object. Kỹ thuật này gọi là **Brooks Pointers (Con trỏ chuyển tiếp)**.

**Cơ chế hoạt động:**
- Mọi Object khi được sinh ra bởi Shenandoah đều bị gắn thêm 1 Word (8 Bytes) ở đầu Object. Cái Word này Mặc định trỏ TỚI CHÍNH NÓ.
- Khi luồng GC bắt đầu di chuyển Object A từ Địa chỉ Cũ sang Địa chỉ Mới (Lúc này ứng dụng VẪN ĐANG CHẠY).
- GC copy Data sang Địa chỉ Mới.
- Xong xuôi, GC thực hiện một lệnh CAS (Compare-And-Swap) cực nhanh để sửa cái Brooks Pointer ở Địa chỉ Cũ: Bắt nó TRỎ SANG ĐỊA CHỈ MỚI.
- Nếu ứng dụng (Luồng người dùng) đang chạy mà lỡ truy cập vào Địa chỉ Cũ, nó sẽ đập mặt vào cái Brooks Pointer, cái con trỏ này đóng vai trò như Bảng chỉ đường: *"Ê, Object A đã chuyển nhà sang Địa chỉ Mới rồi, chạy qua đó mà tìm!"*.
- Ứng dụng tự động chuyển hướng qua Địa chỉ mới để lấy Data một cách mượt mà. Không ai phải chờ ai, Không cần STW.

---

## 3. Shenandoah vs ZGC: Chọn Ai?

Cả hai đều nhắm tới cùng một mục tiêu, nhưng cách thực hiện khác nhau dẫn đến những ưu nhược điểm riêng:

1. **Khả năng tương thích nền tảng (Platform Support):**
   - ZGC (nhờ trò chơi Colored Pointers) nên BẮT BUỘC CHỈ CHẠY ĐƯỢC TRÊN HỆ ĐIỀU HÀNH 64-BIT.
   - Shenandoah (nhờ dùng Brooks Pointers gắn vào Object) nên nó KHÔNG phụ thuộc vào kiến trúc con trỏ của HĐH. Nó CÓ THỂ CHẠY TRÊN CẢ HĐH 32-BIT (Dù 32-bit giờ rất hiếm).
2. **Chi phí bộ nhớ (Memory Overhead):**
   - Shenandoah phải tốn thêm 8 bytes cho MỌI Object được tạo ra. Nếu ứng dụng của bạn tạo ra hàng tỷ Object nhỏ lẻ (Ví dụ mảng toàn Integer), Heap của bạn sẽ bị đội lên khá nhiều so với ZGC.
3. **Môi trường khả dụng:**
   - ZGC do Oracle làm nên nó luôn có sẵn ở các bản Oracle JDK.
   - Shenandoah do Red Hat làm nên ban đầu Oracle không chịu tích hợp. Bạn phải dùng OpenJDK hoặc RedHat build thì mới có.

---

## 4. Cách Kích Hoạt Shenandoah GC

Để bật Shenandoah (Trên các JDK có hỗ trợ), bạn dùng cờ:
`java -XX:+UseShenandoahGC -jar myapp.jar`

---

## 5. Interview Questions

**1. [Kiến Trúc] Dù ZGC và Shenandoah có độ trễ cực thấp (< 10ms), nhưng tại sao G1 GC vẫn đang thống trị và là "Lựa chọn an toàn nhất" cho 90% dự án Microservices hiện tại?**
- **Giải thích**: 
Bởi vì "Bản năng sinh tồn" của các GC Đồng thời (Concurrent GC).
- ZGC và Shenandoah làm mọi thứ song song với ứng dụng. Nhưng điều này chỉ tuyệt vời nếu TỐC ĐỘ DỌN RÁC của GC **NHANH HƠN** TỐC ĐỘ XẢ RÁC của ứng dụng.
- Nếu Server của bạn bất ngờ gặp một đợt Flash Sale (Spike Traffic), người dùng ùa vào mua hàng, lượng Object đẻ ra như thác lũ. ZGC và Shenandoah dọn không kịp, Heap sẽ bị ĐẦY TRÀN. Lúc này, cả hai anh tài Low-Latency này đều phải TỪ BỎ phép thuật, quay về gọi Full GC (Đóng băng STW dài thê thảm hàng chục giây).
- Trong khi đó, G1 GC với kiến trúc chia Vùng (Regions) cực kỳ trưởng thành, ổn định và có khả năng chịu đựng các đợt Spike Traffic tốt hơn rất nhiều. Nó cân bằng hoàn hảo giữa Thông lượng (Throughput) và Độ trễ (Latency).

---

## 6. References & Cross References
- **See Also**: [354-G1-GC.md](354-G1-GC.md), [355-ZGC.md](355-ZGC.md).
- **Concept**: Shenandoah GC, Brooks Pointers, Low Latency, OpenJDK Red Hat.
