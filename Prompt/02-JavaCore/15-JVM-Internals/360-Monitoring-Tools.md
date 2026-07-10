```yaml
Difficulty: Easy
Prerequisites:
  - 337-JVM-Memory-Areas
Estimated Reading Time: 10 min
Estimated Practice Time: 20 min (Tự gõ thử các lệnh trên Terminal)
Interview Frequency: Medium (Hỏi về cách dùng lệnh CLI để lấy Thread Dump / Heap Dump)
Production Importance: High (Bộ công cụ sinh tồn khi xử lý sự cố)
Java Version:
  - All versions (Bộ công cụ có sẵn trong thư mục bin của JDK)
```

# 360 - Bác Sĩ Đa Khoa JVM (Monitoring Tools) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Khi Server Java bị lag, hay nghi ngờ có rò rỉ bộ nhớ, bạn không thể nhắm mắt khởi động lại (Restart) Server một cách vô trách nhiệm được. Bạn phải đóng vai Bác sĩ, lấy ống nghe để chẩn đoán xem Server đang mắc bệnh gì.

Rất may mắn, khi bạn cài đặt JDK, Oracle đã hào phóng tặng kèm sẵn một bộ đồ nghề Bác sĩ cực kỳ mạnh mẽ nằm ngay trong thư mục `bin` (Bên cạnh lệnh `java` và `javac`).
Kết thúc bài học, bạn sẽ biết cách sử dụng các dòng lệnh (CLI Tools) thần thánh bắt đầu bằng chữ `j` để soi thấu nội tạng của JVM, và làm quen với công cụ trực quan VisualVM.

---

## 2. Các Công Cụ Dòng Lệnh (CLI Tools - Bắt đầu bằng chữ J)

Nếu bạn dùng SSH truy cập vào Server Linux không có giao diện đồ họa, CLI Tools là cứu cánh duy nhất.

1. **`jps` (Java Virtual Machine Process Status Tool)**
   - Lệnh cơ bản nhất. Nó liệt kê danh sách TẤT CẢ các tiến trình Java đang chạy trên máy cùng với mã số PID (Process ID) của chúng.
   - *Cách dùng:* Gõ `jps -l`. (Nó sẽ in ra PID và tên file jar, ví dụ: `12345 my-spring-boot-app.jar`). PID này sẽ dùng làm đầu vào cho các lệnh dưới.

2. **`jstat` (JVM Statistics Monitoring Tool)**
   - Ống nghe nhịp tim. Nó giám sát hoạt động của Garbage Collector và dung lượng các Vùng nhớ (Eden, Survivor, Old Gen) MỘT CÁCH TRỰC TIẾP theo thời gian thực (Real-time).
   - *Cách dùng:* Gõ `jstat -gcutil <PID> 1000`. (Cứ mỗi 1000ms - 1 giây, nó sẽ in ra 1 dòng thống kê xem Eden đang đầy bao nhiêu %, Old đang đầy bao nhiêu %, số lần YGC/FGC là bao nhiêu). Rất đỉnh để soi xem GC có đang hú còi liên tục không.

3. **`jmap` (Memory Map)**
   - Bác sĩ chụp X-Quang. Lệnh này được dùng nhiều nhất để **Xuất toàn bộ dữ liệu RAM ra File (Heap Dump)** để mang về máy cá nhân phân tích.
   - *Cách dùng sinh tồn:* `jmap -dump:live,format=b,file=heap.hprof <PID>`. (Nó sẽ chụp ảnh toàn bộ Object còn sống (live) nén thành file nhị phân `heap.hprof`).
   - *Lưu ý:* Việc chụp Heap Dump sẽ đóng băng (STW) Server một lúc khá lâu, cẩn thận khi dùng trên Production giờ cao điểm!

4. **`jstack` (Stack Trace)**
   - Chụp MRI não bộ. Nó in ra cái màn hình console (hoặc xuất ra file) trạng thái của TẤT CẢ các Luồng (Threads) đang chạy bên trong JVM ở giây phút đó.
   - *Cách dùng:* `jstack <PID> > threaddump.txt`.
   - *Tác dụng:* Cực kỳ hiệu quả để tìm ra thủ phạm gây **Deadlock** (2 Thread khóa nhau chết chùm) hoặc lỗi 1 Thread bị treo vì vòng lặp vô tận (Gây CPU 100%).

5. **`jcmd` (Tiện ích Thụy Sĩ - Gộp tất cả làm một)**
   - Từ Java 8, Oracle tung ra lệnh `jcmd`. Lệnh này bao xài tất cả các tính năng của `jmap`, `jstack`, `jstat` và nhiều thứ khác. Nó được khuyên dùng thay thế cho các lệnh cũ.
   - *Ví dụ chụp Heap Dump:* `jcmd <PID> GC.heap_dump heap.hprof`
   - *Ví dụ lấy Thread Dump:* `jcmd <PID> Thread.print`

---

## 3. Công Cụ Đồ Họa: VisualVM (JConsole thế hệ mới)

Nếu bạn có giao diện đồ họa (Chạy trên máy tính cá nhân hoặc kết nối JMX từ xa), đừng khổ dâm nhìn dòng lệnh, hãy mở **VisualVM**.

- Trước đây nó tên là JConsole, sau nâng cấp thành VisualVM, và hiện tại bạn có thể tải độc lập trên trang chủ (Không còn đóng gói mặc định chung với JDK nữa).
- Nó cung cấp cái nhìn Trực quan (Biểu đồ vạch, biểu đồ sóng) siêu đẹp về CPU, RAM, Threads, Classes.
- Đặc biệt, VisualVM có tính năng **Profiler (Bộ lấy mẫu)**. Bạn có thể bấm nút Start, nó sẽ quay lén JVM khoảng 1 phút. Sau đó nó báo cho bạn biết Hàm nào tốn nhiều thời gian CPU nhất, biến nào ngốn nhiều RAM nhất (Bằng việc xếp hạng Top 10). Rất tiện lợi cho Dev lúc code local.

---

## 4. Interview Questions

**1. [Sự Cố] Server Linux của bạn đang chạy một ứng dụng Java. Khách hàng phàn nàn là Request bị treo xoay vòng tròn không phản hồi. Server có CPU chạy vọt lên 100%. Hãy nêu thứ tự các công cụ bạn dùng (qua SSH) để tìm ra dòng code gây án.**
- **Giải thích**: 
Kịch bản sinh tồn (Bắt buộc phải thuộc):
  1. Gõ `top -H -p <PID>` (Lệnh Linux) để tìm xem *Thread ID (TID) con* nào của ứng dụng Java đang ngốn 100% CPU. Lấy cái TID đó (Hệ thập phân) và đổi sang Hệ Thập lục phân (Hex).
  2. Gõ `jstack <PID> > threaddump.txt` (Hoặc dùng `jcmd`) để xuất toàn bộ cấu trúc Thread của JVM ra file text.
  3. Mở file `threaddump.txt` lên, Search cái chuỗi Hex vừa quy đổi ở Bước 1. 
  4. Bạn sẽ tìm thấy chính xác StackTrace của cái Thread thủ phạm. Nhìn vào StackTrace đó, bạn sẽ thấy nó đang gọi Class nào, Hàm nào, Dòng số mấy (Ví dụ: `MyController.java:45`). Bạn mở Source code dòng 45 lên và thấy một vòng lặp `while(true)` không có điểm dừng. Vụ án phá xong!

---

## 5. References & Cross References
- **See Also**: [361-Java-Flight-Recorder-JFR.md](361-Java-Flight-Recorder-JFR.md), [366-Thread-Dump-Analysis.md](366-Thread-Dump-Analysis.md).
- **Concept**: JDK CLI tools, jmap, jstack, jcmd, JMX, VisualVM, Heap Dump, Thread Dump.
