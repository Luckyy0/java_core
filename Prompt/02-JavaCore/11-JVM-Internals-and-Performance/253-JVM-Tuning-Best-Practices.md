```yaml
Difficulty: Hard
Prerequisites:
  - Tất cả các bài trong Phần 11 (JVM Internals & Performance)
Estimated Reading Time: 20 min
Estimated Practice Time: 0 min
Interview Frequency: High (Đánh giá tầm nhìn và kinh nghiệm thực tế)
Production Importance: Extreme (Bản tóm tắt vàng cho mọi dự án Java)
Java Version:
  - Java 11+
```

# 253 - Cẩm Nang Sinh Tồn (JVM Tuning Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bài học này là điểm kết thúc của **Phần 11 - JVM Internals & Performance**. Chúng ta sẽ không đi sâu vào lý thuyết nữa, mà tổng hợp lại thành một bộ quy tắc (Best Practices) thực dụng nhất.

Khi bạn được giao nhiệm vụ cấu hình hoặc tối ưu hóa một ứng dụng Java đưa lên Production (Server hoặc Kubernetes), hãy giở bài viết này ra và áp dụng như một bản Checklist.

Kết thúc bài học, bạn sẽ nắm được bộ Cấu hình Tiêu chuẩn (Golden Baseline), cách cấu hình Java trong môi trường Container (Docker), và triết lý tối ưu hóa.

---

## 2. Triết Lý Tối Ưu Hóa (Tuning Philosophy)

**Quy tắc số 1: Đừng tối ưu hóa nếu không cần thiết (Premature Optimization is the root of all evil).**
- JVM ngày nay (Java 11/17/21) cực kì thông minh. Chế độ mặc định của nó (Ergonomics) đủ tốt cho 90% ứng dụng web thông thường.
- Chỉ bắt đầu "Tuning" khi bạn có DỮ LIỆU ĐO LƯỜNG (Metics) chỉ ra rằng ứng dụng không đạt yêu cầu (Ví dụ: SLA yêu cầu Response Time < 100ms, nhưng thỉnh thoảng bị vọt lên 2s do GC).

**Quy tắc số 2: Một cờ đổi, vạn sự dời (Change One Variable at a Time).**
- Đừng bao giờ copy/paste một đoạn cấu hình dài ngoằng từ StackOverflow có chứa 20 cái cờ (flags) `-XX` vào hệ thống của bạn.
- Bạn không thể biết cờ nào làm app nhanh hơn, cờ nào làm app sập. Đổi ĐÚNG 1 thông số, đo lường lại, nếu tốt thì giữ, nếu tệ thì lùi lại.

---

## 3. Cấu Hình Vàng Cho Hầu Hết Ứng Dụng (The Golden Baseline)

Dù bạn không biết Tuning, hãy luôn đảm bảo ứng dụng của bạn có các cờ (flags) cơ bản sau trên Production:

```bash
java \
  # 1. Cấu hình RAM (Gắn chặt Min và Max để tránh giật lag do resize RAM)
  -Xms4G -Xmx4G \
  
  # 2. Cấu hình Metaspace (Tránh rò rỉ bộ nhớ ClassLoader làm sập server)
  -XX:MaxMetaspaceSize=256m \
  
  # 3. Phao cứu sinh (BẮT BUỘC CÓ: Tự xả file Heap để debug khi bị OOM)
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/java/heapdump.hprof \
  -XX:+ExitOnOutOfMemoryError \
  
  # 4. Ghi chú log GC (Cực nhẹ, để dành lúc có sự cố lôi ra xem)
  -Xlog:gc*:file=/var/log/java/gc.log:time,uptime:filecount=5,filesize=20M \
  
  # 5. Thuật toán GC (Chỉ định rõ thay vì để mặc định)
  -XX:+UseG1GC \
  
  -jar myapp.jar
```

---

## 4. Tối Ưu Trong Môi Trường Container (Docker/Kubernetes)

Chạy Java trong Container là một câu chuyện hoàn toàn khác với chạy trên Máy chủ vật lý (Bare Metal).
Lỗi kinh điển: Kubernetes cấp cho Pod 2GB RAM. Bạn không set tham số RAM cho Java. Java nhìn xuống OS thấy server vật lý (Node) có 64GB RAM, nó tự trích 1/4 (16GB) làm Heap mặc định. Thế là Kubernetes "Bắn bỏ" (OOMKilled) cái Pod của bạn ngay lập tức!

**Luôn sử dụng Cờ tương thích Container (Từ Java 10+):**
```bash
java \
  # Bật nhận diện Container (Mặc định thường bật sẵn)
  -XX:+UseContainerSupport \
  
  # Bỏ dùng -Xmx. Thay vào đó, bảo JVM dùng 75% lượng RAM mà K8s cấp.
  # 25% còn lại để dành cho Metaspace, Stack của Thread, và Native Buffer.
  -XX:MaxRAMPercentage=75.0 \
  -XX:InitialRAMPercentage=75.0 \
  
  -jar myapp.jar
```

---

## 5. Lựa Chọn Garbage Collector (GC Selection Guide)

Không có GC nào hoàn hảo. Hãy chọn theo Workload:

| Kịch Bản (Workload) | Lựa chọn số 1 | Lựa chọn số 2 |
| :--- | :--- | :--- |
| **Ứng dụng Web API, Microservices** (Đa số mọi người) | **G1GC** (Cân bằng tốt nhất giữa Throughput và Latency) | ZGC (Nếu cần độ trễ cực thấp) |
| **Batch Processing, Data Crunching** (Spark, Hadoop, Tính toán nặng ban đêm) | **ParallelGC** (Nuốt trọn Throughput, CPU chỉ dành để tính toán) | G1GC |
| **High-Frequency Trading, Realtime Game Server** (Không cho phép giật lag dù chỉ 10ms) | **ZGC** hoặc **Shenandoah** (Zero STW Pauses) | G1GC (Tuning rất căng) |
| **Server siêu nhỏ, Raspberry Pi** (Chạy nền, RAM < 500MB, 1 CPU Core) | **SerialGC** (Đỡ tốn tài nguyên quản lý) | G1GC |

---

## 6. Mẹo Tối Ưu Hóa Mức Mã Nguồn (Code-Level Tips)

Bạn cấu hình JVM thần thánh đến đâu cũng không cứu được Code tồi.

1. **Tránh tạo rác khổng lồ (Humongous Allocations):** 
   G1GC rất ghét các mảng (Array) hoặc Chuỗi (String) to hơn nửa vùng Region. Đừng ngâm cả file Excel 100MB vào bộ nhớ, hãy dùng `Stream` (Luồng) để đọc từng dòng.
2. **Kích thước Thread Pool vừa đủ:**
   Đừng nghĩ 1000 Threads là tốt. Nếu ứng dụng của bạn thuần tính toán (CPU-bound), số thread chỉ nên bằng `Số lượng CPU Core`. Nếu ứng dụng gọi I/O nhiều (Network/DB), dùng công thức: `Threads = CPU Cores * (1 + Wait Time / Compute Time)`.
3. **Cẩn thận với `ThreadLocal`:**
   Luôn luôn có bước `.remove()` trong khối `finally` ở cuối request.
4. **Tránh `String` vô nghĩa:**
   Dùng `StringBuilder` cho vòng lặp, tận dụng Enum thay vì String Hardcode.

---

## 7. Interview Questions

**1. [Kiến Trúc] Khi chạy Java app trong Docker/Kubernetes, tại sao việc dùng `-XX:MaxRAMPercentage` lại được khuyến nghị mạnh mẽ hơn là gán cứng `-Xmx` (ví dụ `-Xmx2G`)?**
- **Giải thích**: Trong Kubernetes, các Pod thường xuyên được điều chỉnh quy mô tài nguyên (Vertical Pod Autoscaling). Hôm nay Pod được cấp 2GB RAM, ngày mai Ops team tăng lên 4GB RAM trong file YAML của K8s. Nếu bạn gán cứng (Hardcode) `-Xmx2G` trong file khởi động Docker (Dockerfile / Entrypoint), ứng dụng của bạn sẽ không bao giờ dùng được số RAM mới (4GB) trừ khi bạn phải build lại image hoặc cấu hình đè cực khổ. Dùng `-XX:MaxRAMPercentage=75.0`, JVM sẽ tự động thích ứng với cấu hình của K8s. K8s cho 4GB, JVM tự lấy 3GB. Tiện lợi và Cloud-native hơn rất nhiều.

**2. [Thực Chiến] Sếp yêu cầu bạn tuning ứng dụng web bán hàng. Sếp hỏi: "Tại sao em lại set `-Xms` (Initial Heap) BẰNG VỚI `-Xmx` (Max Heap)? Thế nó ngốn sạch RAM của server ngay từ đầu à? Sao không set -Xms nhỏ thôi cho tiết kiệm?" Bạn bảo vệ quan điểm thế nào?**
- **Giải thích**: "Dạ thưa sếp, đúng là nó chiếm RAM ngay từ đầu, nhưng trên Production, đây là cách tốt nhất. Lý do là: Nếu gán `-Xms` nhỏ, khi ứng dụng có nhiều người truy cập, JVM thấy hết RAM sẽ phải **thực hiện việc nới rộng kích thước Heap (Heap Resize/Expansion)**. Quá trình nới rộng này đòi hỏi JVM phải tương tác với OS để xin thêm RAM, gây ra hiện tượng giật lag rất mạnh (Full STW) ngay đúng lúc server đang quá tải. Khi set `-Xms` = `-Xmx`, JVM 'xí chỗ' trước toàn bộ RAM với OS, giúp ứng dụng chạy cực kì ổn định, không bao giờ mất thời gian để giãn nở bộ nhớ nữa. Server Production sinh ra là để chạy app, nên 'xí chỗ' trước là điều nên làm."

**3. [Thực Chiến] Bạn thấy cờ `-XX:+DisableExplicitGC` xuất hiện trong cấu hình của công ty. Cờ này làm gì và tại sao lại cần nó?**
- **Giải thích**: Cờ này vô hiệu hóa lệnh `System.gc()` bên trong mã nguồn Java. Đôi khi, các lập trình viên "tay mơ" hoặc một số thư viện cũ (như RMI, thư viện xử lý ảnh) tự ý gọi `System.gc()`. Lệnh này ép JVM phải thực hiện Full GC (dọn rác toàn phần) gây Stop-The-World (đứng hình) hàng giây. JVM hiện đại đủ thông minh để biết KHI NÀO nên tự dọn rác. Cờ `-XX:+DisableExplicitGC` phớt lờ hoàn toàn lời gọi ngu ngốc đó, giao quyền quyết định dọn rác 100% cho thuật toán của JVM, giúp bảo vệ server khỏi các cú giật lag vô cớ.

---

## 8. Kết Thúc Phần 11
Chúc mừng bạn đã hoàn thành **Phần 11: JVM Internals & Performance**. Bạn giờ đây không chỉ là một lập trình viên Java viết code chạy được, mà đã trở thành một "Bác sĩ" hệ thống, hiểu thấu các quy luật chạy ngầm của máy ảo. 
Sẵn sàng bước sang **Phần 12: Advanced Java, Design & Best Practices**!
