```yaml
Difficulty: Medium
Prerequisites:
  - 360-Monitoring-Tools
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Bản chất công cụ)
Interview Frequency: Medium (Điểm cộng cực lớn nếu biết dùng cho Production)
Production Importance: Extreme (Công cụ lấy mẫu Profiling an toàn nhất)
Java Version:
  - Java 8 (Cần license thương mại của Oracle)
  - Java 11+ (Hoàn toàn miễn phí / Open Source)
```

# 361 - Hộp Đen Máy Bay (Java Flight Recorder - JFR) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử Server Production của bạn thỉnh thoảng bị lag vào lúc 2 giờ sáng. Sáng hôm sau bạn lên công ty xem lại Log thì không thấy gì cả. Bạn không thể thức trắng đêm để bật VisualVM lên canh me được, vì VisualVM Profiler (Bài 360) gây ra một lực cản (Overhead) cực lớn, làm Server đang lag lại càng lag hơn rồi sập luôn.

Bạn cần một cái "Hộp đen máy bay" giống như ngành Hàng không: Ghi âm liên tục mọi khoảnh khắc, nhét vào một góc an toàn, khi nào máy bay rơi thì lôi ra phân tích.
Đó chính là **Java Flight Recorder (JFR)**.

Kết thúc bài học, bạn sẽ hiểu vì sao JFR là công cụ Profiling DUY NHẤT được khuyên dùng để bật 24/7 trên môi trường Production.

---

## 2. JFR Khác Gì Với Các Profiler Truyền Thống?

Các công cụ Profiler thông thường (VisualVM, YourKit, JProfiler) thường hoạt động theo cơ chế BTI (Bytecode Instrumentation) hoặc lấy mẫu (Sampling) ở lớp bên ngoài JVM. 
Khi bạn bật chúng lên, chúng có thể ngốn thêm 20% - 30% CPU của Server. Bạn bật lên ở Local thì được, nhưng bật trên Production là TỰ SÁT.

**JFR là một cỗ máy hoàn toàn khác biệt:**
- Nó KHÔNG phải là một phần mềm gắn thêm bên ngoài. Nó là **MỘT PHẦN LÕI ĐƯỢC NHÚNG SÂU VÀO TRONG JVM (C++)**.
- Nó đón lõng các Sự kiện (Events) trực tiếp từ OS và Execution Engine. 
- Overhead (Lực cản) của nó khi thu thập dữ liệu là **Cực Kỳ Thấp (Nhỏ hơn 1% hoặc 2%)**. Nó được thiết kế với triết lý: "Đủ nhẹ để có thể Bật Liên Tục 24/7 trên Production".

---

## 3. JFR Thu Thập Những Gì?

Khi JFR chạy, nó lưu mọi thứ vào Bộ đệm RAM (Buffer), khi bộ đệm đầy, nó sẽ xả từ từ ra một file nhị phân có đuôi `.jfr` trên ổ cứng.
File `.jfr` này chứa một lượng thông tin đồ sộ đến kinh ngạc:
1. **CPU & Memory:** Biểu đồ tiêu thụ chính xác từng mili-giây.
2. **Garbage Collection:** Mỗi lần Stop-The-World kéo dài bao lâu, do thuật toán gì, quét được bao nhiêu rác.
3. **Locks & Threads:** Bắt tại trận 2 Thread nào đang đánh nhau tranh giành Lock (Deadlock).
4. **I/O File & Network:** Ghi nhận xem API nào đang phải đợi đọc Ghi file quá lâu, hay truy vấn Database chậm.
5. **Exceptions:** Danh sách tất cả các Exception đã văng ra (Cực hữu ích nếu code có kẻ lạm dụng `try-catch` ngầm).

---

## 4. Cách Kích Hoạt JFR

**Cách 1: Bật ngay lúc khởi động Server (Chạy liên tục)**
Thêm cờ này vào lệnh chạy Java:
`-XX:StartFlightRecording=disk=true,maxage=1d,filename=/var/log/app/flight.jfr`
*(Lệnh trên sẽ ghi liên tục vòng lặp, chỉ giữ lại dữ liệu của 1 ngày gần nhất, dung lượng file rất nhỏ).*

**Cách 2: Gắn JFR vào Server đang chạy (Đột xuất)**
Nếu Server đang chạy mà bạn thấy hơi lag, bạn có thể SSH vào và ra lệnh bật JFR trong vòng 5 phút bằng CLI tool `jcmd`:
`jcmd <PID> JFR.start duration=300s filename=myrecording.jfr`
Chờ 5 phút sau, bạn SCP lấy file `myrecording.jfr` đó về máy tính cá nhân.

---

## 5. Interview Questions

**1. [Kiến trúc] Tại sao file `.jfr` (Flight Recorder) lại chứa được một lượng dữ liệu siêu chi tiết về Thread, Memory, I/O trong suốt 1 tiếng đồng hồ mà dung lượng file sinh ra chỉ có khoảng vài chục Megabytes?**
- **Giải thích**: 
JFR đạt được kích thước cực nhỏ và Overhead 1% là nhờ vào kiến trúc **Binary Event Stream (Luồng sự kiện nhị phân) và Cơ chế lấy mẫu vòng (Ring Buffer)**.
- JFR không ghi dạng Text (Không dùng chuỗi String tốn chỗ). Mọi Event được mã hóa thành các khối nhị phân siêu nén. Các ID (như Tên Class, Tên Hàm) được tham chiếu bằng số Nguyên.
- JFR không "Chụp toàn bộ RAM" (Không phải là Heap Dump). Nó chỉ ghi lại các SỰ KIỆN LỚN (Ví dụ: Sự kiện GC STW, Sự kiện Thread bị Block quá 20ms).
- Nó lưu dữ liệu vào các Buffers nằm rải rác ở từng Thread (Thread-local buffers) để tránh tranh chấp Khóa (Lock contention), sau đó gộp lại đẩy xuống ổ cứng thành từng Chunk (Mảng). Do đó dung lượng lưu trữ cực kỳ hiệu quả.

---

## 6. References & Cross References
- **See Also**: [360-Monitoring-Tools.md](360-Monitoring-Tools.md), [362-Java-Mission-Control-JMC.md](362-Java-Mission-Control-JMC.md).
- **Concept**: Java Flight Recorder, Profiling in Production, Ultra-low overhead, JFR Events.
