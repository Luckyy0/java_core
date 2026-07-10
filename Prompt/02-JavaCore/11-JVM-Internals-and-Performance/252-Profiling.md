```yaml
Difficulty: Hard
Prerequisites:
  - 242-Safepoint
  - 250-JMC
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Low (Chuyên môn hẹp, nhưng cực ấn tượng nếu nhắc tới Async Profiler)
Production Importance: High (Chẩn đoán Performance cho High-Frequency Trading & Low-latency)
Java Version:
  - Java 8+
```

# 252 - Sự Thật Và Dối Trá (Advanced Profiling & Flame Graphs) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bạn thấy server chạy CPU 100%. Bạn bật một công cụ Profiler phổ thông (như VisualVM) lên để đo xem hàm nào ngốn CPU. Profiler báo hàm `saveToDatabase()` chiếm 90% CPU. Bạn tối ưu hàm đó suốt 3 ngày, deploy lên... CPU VẪN 100%. Tại sao? 

Vì **Profiler đã nói dối bạn**.

Kết thúc bài học, bạn sẽ hiểu căn bệnh nan y **Safepoint Bias** của các Profiler đời cũ, làm quen với "vũ khí tối thượng" **Async-Profiler**, và học cách đọc **Flame Graph** (Biểu đồ ngọn lửa) — công cụ trực quan hóa Performance nổi tiếng nhất thế giới.

---

## 2. Kẻ Nói Dối: Safepoint Bias

Các Profiler đời cũ (như VisualVM, JConsole, hay JMX-based profilers) thu thập mẫu (Sampling) bằng phương pháp sau:
Cứ mỗi 10ms, nó gọi lệnh `Thread.getAllStackTraces()` để xem các luồng đang chạy hàm gì.

**Vấn đề:** Để lấy được Stack trace của toàn bộ các luồng, JVM bắt buộc phải đưa mọi luồng vào trạng thái **Safepoint** (Điểm dừng an toàn - xem Bài 242).
Nhưng một luồng đang bận chạy tính toán nặng trong vòng lặp (Counted loop) sẽ KHÔNG chịu dừng lại ở Safepoint ngay. Nó sẽ chạy xong vòng lặp rồi mới dừng. 
Khi nó dừng, nó có thể đã nhảy sang hàm `saveToDatabase()` mất rồi! Thế là Profiler lấy mẫu trúng hàm `saveToDatabase()` và đổi oan cho nó.

**Hậu quả:** Profiler luôn luôn thiên vị (Bias) và báo cáo sai lệch vào những hàm nằm gần Safepoint, che giấu thủ phạm thực sự đang nhởn nhơ ngoài kia.

---

## 3. Lời Giải: Async-Profiler (Vũ Khí Của Các Cao Thủ)

Để giải quyết Safepoint Bias, cộng đồng mã nguồn mở tạo ra **`async-profiler`**. Đây là Profiler được các ông lớn công nghệ (Netflix, Uber, Alibaba) sử dụng làm tiêu chuẩn vàng.

**Cách nó hoạt động:**
- Nó không bắt JVM dừng lại (Không cần Safepoint).
- Nó dùng một API bí mật bên trong JVM gọi là `AsyncGetCallTrace`.
- Nó móc trực tiếp vào bộ đếm phần cứng của CPU Linux (`perf_events`). CPU phát tín hiệu ngắt (interrupt), luồng đứng im tại chỗ (dù đang chạy bất kì đâu), async-profiler chộp ngay lấy Stack trace rồi thả cho luồng chạy tiếp. Cực kỳ chính xác!

**Cách sử dụng async-profiler (trên Linux):**
```bash
# Tải async-profiler về, giải nén.
# Chạy profile CPU trong 60 giây và xuất ra file HTML (Flame Graph)
$ ./profiler.sh -d 60 -f /tmp/flamegraph.html <PID>
```

---

## 4. Cách Đọc Biểu Đồ Ngọn Lửa (Flame Graph)

File `flamegraph.html` sinh ra chứa một biểu đồ màu cam rực rỡ, được phát minh bởi chuyên gia hiệu năng Brendan Gregg.

**Quy tắc đọc Flame Graph:**
1. **Trục Y (Độ sâu):** Thể hiện Stack Trace (Chuỗi gọi hàm). Hàm ở dưới gọi hàm ở trên nó. (A gọi B, B gọi C). Đỉnh trên cùng là hàm đang trực tiếp chạy trên CPU.
2. **Trục X (Độ rộng - Rất Quan Trọng):** **KHÔNG PHẢI** là thời gian (Time). Nó là **Tỉ lệ xuất hiện** (Population). Một hình chữ nhật càng rộng (chiếm nhiều diện tích theo phương ngang) nghĩa là nó càng nằm trên CPU nhiều thời gian.
3. **Màu sắc:** Không mang ý nghĩa (chỉ random màu cam/vàng/đỏ cho dễ nhìn).

**Cách săn thủ phạm CPU 100%:**
Bạn chỉ cần nhìn vào **ĐỈNH CỦA NGỌN LỬA** (Top edges).
Tìm những khối chữ nhật NẰM Ở ĐỈNH VÀ RỘNG NHẤT (càng rộng càng tốn CPU). Nó dài thẳng tắp, không có chóp nhọn phía trên, tức là nó đang tốn thời gian ở CỦA CHÍNH NÓ (Self time). Đó chính là thủ phạm!

*(Nếu bạn thấy một ngọn lửa rộng nhưng nhọn hoắt ở đỉnh, tức là hàm đó tốn thời gian gọi các hàm con, hàm con mới là thủ phạm).*

---

## 5. Các Loại Profiling Khác Từ Async-Profiler

Bên cạnh CPU, Async-Profiler cho phép đo lường:

1. **Allocations (Rác sinh ra ở đâu):**
```bash
$ ./profiler.sh -e alloc -d 60 -f /tmp/alloc.html <PID>
```
Cho ra ngọn lửa mà độ rộng = số Byte RAM sinh ra. Khối nào to nhất = Dòng code đó gọi chữ `new` sinh ra nhiều Byte nhất.

2. **Lock Contention (Tắc nghẽn khóa):**
```bash
$ ./profiler.sh -e lock -d 60 -f /tmp/lock.html <PID>
```
Độ rộng của ngọn lửa = Số mili-giây luồng bị Blocked/Waiting chờ khóa.

---

## 6. Interview Questions

**1. [Kiến Trúc] Trong profiling, sự khác nhau giữa kĩ thuật "Instrumentation" và "Sampling" là gì? Cái nào dùng trên Production được?**
- **Giải thích**: 
  - **Instrumentation**: Chèn thêm các câu lệnh bytecode (start timer, stop timer) vào đầu và cuối MỌI method lúc tải class (dùng Java Agent). Đo lường chính xác 100% từng mili-giây, nhưng gây Overhead thảm họa (làm chậm app 50-100%). Tuyệt đối KHÔNG dùng trên Production.
  - **Sampling**: Lấy mẫu. Dùng một luồng ngầm định kì "chụp ảnh" stack trace của các luồng khác (ví dụ 10ms/lần). Dựa vào xác suất, hàm nào tốn CPU nhiều nhất sẽ có tỉ lệ trúng ảnh chụp cao nhất. Gây sai lệch nhẹ nhưng Overhead cực thấp (< 1% đến 2%). Là tiêu chuẩn vàng cho Production. Async-Profiler và JFR đều dùng Sampling.

**2. [Thực Chiến] Nếu bạn tạo Flame Graph cho ứng dụng Spring Boot và thấy phần rộng nhất ở trục X nằm ở một hàm tên là `epollWait` hoặc `socketRead0`. Điều này nghĩa là CPU của bạn đang bị ứng dụng Spring Boot ăn cạn kiệt, đúng không?**
- **Giải thích**: Rất có thể là **KHÔNG ĐÚNG**, tùy vào công cụ profile bạn dùng. Lệnh `epollWait` (của Tomcat NIO) hay `socketRead0` (gọi DB) là các trạng thái luồng đang ngủ chờ tín hiệu mạng (Sleeping/Waiting). Trạng thái này hầu như tiêu thụ **0% CPU**. 
Một số profiler đo đạc dựa trên trạng thái "Wall-clock time" (Thời gian thực) sẽ tính cả thời gian ngủ này vào độ rộng của ngọn lửa, khiến bạn tưởng nó ăn CPU. Profiler chuẩn (như async-profiler ở mode cpu hoặc `perf`) sẽ **tự động loại bỏ** các luồng đang ngủ và chỉ đếm số lần CPU thực sự tính toán lệnh (On-CPU time). Hãy đảm bảo bạn chọn đúng mode On-CPU profiling.

---

## 7. References & Cross References
- **See Also**: [249-JFR.md](249-JFR.md), [242-Safepoint.md](242-Safepoint.md)
- **Tools**: [async-profiler GitHub](https://github.com/async-profiler/async-profiler)
- **Concept**: Brendan Gregg's Flame Graphs (http://www.brendangregg.com/flamegraphs.html)
