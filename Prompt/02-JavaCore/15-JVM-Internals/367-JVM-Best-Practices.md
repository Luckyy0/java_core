```yaml
Difficulty: Hard
Prerequisites:
  - Tất cả các bài trước trong Phase 15
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Checklist Vận hành)
Interview Frequency: Extreme (Câu hỏi kinh nghiệm xương máu)
Production Importance: Extreme (Kinh thánh sống còn)
Java Version:
  - All versions
```

# 367 - Mười Giới Răn Của Kẻ Chăn Dắt JVM (JVM Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trải qua gần 40 bài học về Cỗ máy ảo JVM, bạn đã đi từ những khái niệm trừu tượng nhất như ClassLoader, Memory Areas, đến những thuật toán dọn rác điên rồ nhất như G1 và ZGC.
Kiến thức hàn lâm đã xong. Bây giờ là lúc mang chúng ra thực chiến. 

Bài học cuối cùng của Phase 15 này chính là **Mười Giới Răn (Ten Commandments)**. Đây là những nguyên tắc vàng, đúc kết bằng mồ hôi, nước mắt và máu của hàng ngàn kỹ sư DevOps/Backend trên toàn thế giới mỗi khi cấu hình Server Java.
Kết thúc bài học, bạn sẽ cầm trên tay một bảng Checklist để tự tin triển khai bất kỳ ứng dụng Java nào lên Môi trường Production.

---

## 2. Checklist Mười Giới Răn (The Ten Commandments)

**1. KHÔNG BAO GIỜ để JVM tự đo RAM (Pre-allocate Heap)**
- *Lý do:* Để JVM tự đoán RAM sẽ gây ra hiện tượng Phình to bộ nhớ (Resize) liên tục, gây giật lag (Latency spikes) cực mạnh.
- *Hành động:* Luôn luôn khai báo `-Xms` BẰNG ĐÚNG VỚI `-Xmx`. (Ví dụ: `-Xms4g -Xmx4g`). Bắt HĐH nôn RAM ra ngay từ đầu.

**2. ĐỪNG cố Tuning nếu chưa ĐO LƯỜNG**
- *Lý do:* Đừng copy bừa bãi cờ `-XX:NewRatio=2` hay `-XX:SurvivorRatio=8` từ StackOverflow. Thuật toán Heuristics của JVM (đặc biệt là G1) thông minh hơn bạn tưởng. Nếu bạn gán cờ bừa bãi, bạn đang Trói Tay JVM, không cho nó tự động điều chỉnh.
- *Hành động:* Hãy chạy mặc định trước. Bật JFR (Bài 361) hoặc theo dõi qua Prometheus. Nếu có vấn đề mới bắt đầu chỉnh.

**3. LUÔN LUÔN Bật cờ Bắt Tử Thi (Heap Dump on OOM)**
- *Lý do:* Nếu OOM xảy ra lúc 3h sáng, khi bạn dậy, Server đã khởi động lại và mất dấu vết hoàn toàn.
- *Hành động:* Gắn chặt vào kịch bản khởi động: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/app/`

**4. Khóa Chặt Metaspace (Tránh OOM Killer)**
- *Lý do:* Từ Java 8, Metaspace tự động phình to vô hạn ăn RAM HĐH (Bài 338). Nếu Code bị Memory Leak, Linux sẽ bắn chết Process Java.
- *Hành động:* Tùy vào quy mô ứng dụng, khóa chặt Metaspace: `-XX:MaxMetaspaceSize=256m` (Hoặc 512m). Để nó văng OOM ở Tầng Java (Có Log Heap Dump) chứ đừng chết ở Tầng HĐH.

**5. Chọn Đúng Chân Mệnh Thiên Tử (GC Collector)**
- *Hành động:* 
  - Nếu Heap < 8GB (Đa số Microservices): Dùng **G1 GC** (`-XX:+UseG1GC`).
  - Nếu Heap > 8GB hoặc làm hệ thống Realtime/Chat (Trễ < 10ms): Dùng **ZGC** (`-XX:+UseZGC`).
  - Nếu chỉ cần xong việc nhanh nhất, không quan tâm lag: Dùng **Parallel GC**.

**6. Bảo vệ Trái Tim: Đừng bắt GC dọn rác quá nhanh**
- *Lý do:* Đặt cờ `-XX:MaxGCPauseMillis=10` (Chỉ cho phép STW 10ms) cho G1 GC là hành động ép công nhân quét nhà quét trong 10ms. Nó quét không kịp, rác ngập nhà -> OOM (Bài 354).
- *Hành động:* Giữ mặc định 200ms. Nếu khách hàng không phàn nàn, ĐỪNG hạ nó xuống.

**7. KHÔNG gọi System.gc()**
- *Lý do:* Gây ra Full GC một cách ngu ngốc và tàn phá hiệu năng.
- *Hành động:* Nếu team của bạn có những lập trình viên thích tọc mạch. Hãy chặn họ lại bằng cờ: `-XX:+DisableExplicitGC`. 

**8. Dùng Thư viện thay vì tự chế Cache tĩnh (Static)**
- *Lý do:* Biến `static` là GC Roots vĩnh cửu. Dùng List/Map static làm Cache là con đường tắt dẫn đến OOM nhanh nhất.
- *Hành động:* Xóa sạch các biến `static HashMap`. Thay thế bằng **Caffeine Cache** hoặc **Redis**. (Chúng có tính năng TTL - Time to Live - Hết giờ tự xóa).

**9. Cẩn thận với sát thủ giấu mặt: ThreadLocal**
- *Lý do:* Gây Memory Leak cực kỳ êm ái vì dữ liệu bị kẹt lại trong các Thread của Tomcat (Bài 363).
- *Hành động:* Luôn tuân thủ nguyên tắc "Try-Finally":
```java
try {
    ThreadContext.set(user);
    chain.doFilter();
} finally {
    ThreadContext.remove(); // Bắt buộc
}
```

**10. Upgrade Phiên Bản Java Ngay Khi Có Thể**
- *Lý do:* Mã nguồn của Garbage Collector và JIT Compiler liên tục được Oracle viết lại để xịn hơn. Java 17 xử lý String và G1 GC nhanh hơn Java 8 đến 20-30% mà bạn KHÔNG CẦN SỬA MỘT DÒNG CODE NÀO.
- *Hành động:* Rời bỏ Java 8 ngay đi! Chuyển sang LTS Java 17 hoặc 21. Bạn sẽ thấy mọi công sức Tuning ở Java 8 trở nên buồn cười.

---

## 3. Lời Kết Của Phase 15

Bạn đã chính thức tốt nghiệp Khóa Huấn Luyện Đặc Nhiệm JVM. 
Kiến thức bạn đang nắm giữ không chỉ giúp bạn viết code Java, mà còn giúp bạn làm chủ mọi hệ thống lớn, bắt thóp mọi dòng log rác, và cứu nguy cho cả một đội dự án.

Chúc mừng bạn. Và hẹn gặp lại ở Phase tiếp theo.

---

## 4. References & Cross References
- **See Also**: [359-JVM-Flags-Options.md](359-JVM-Flags-Options.md) (Xem lại cờ), [363-Memory-Leaks-in-Java.md](363-Memory-Leaks-in-Java.md).
- **Concept**: JVM Tuning Checklist, Heuristics, Pre-allocation.
