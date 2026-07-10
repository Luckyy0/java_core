```yaml
Difficulty: Medium
Prerequisites:
  - 360-Monitoring-Tools
Estimated Reading Time: 10 min
Estimated Practice Time: 20 min (Tải fastThread và thử phân tích)
Interview Frequency: High (Câu hỏi chẩn đoán Server bị CPU 100% hoặc bị treo)
Production Importance: Extreme (Kỹ năng sinh tồn khi giải cứu Deadlock)
Java Version:
  - All versions
```

# 366 - Đóng Băng Hiện Trường (Thread Dump Analysis) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bên cạnh `OutOfMemory` (Phải dùng Heap Dump - Bài 364), thảm họa thứ 2 hay gặp nhất ở các Server Backend là: **Server không báo lỗi gì cả, RAM vẫn còn mênh mông, nhưng CPU chạm trần 100% HOẶC Request gửi vào quay vòng vòng mãi không chịu trả kết quả**.

Lúc này, vấn đề không nằm ở Object (RAM), mà nằm ở THREAD (CPU). Có thể các Thread đang đánh nhau, hoặc đang kẹt xe.
Để điều tra, bạn phải ra lệnh cho JVM: *"Ngay lập tức, chụp ảnh lưu lại trạng thái của TẤT CẢ các Thread đang chạy tại đúng giây phút này cho tao!"*. Ảnh chụp đó gọi là **Thread Dump**.

Kết thúc bài học, bạn sẽ biết cách phân tích Thread Dump bằng các công cụ hiện đại và nhận diện ngay thủ phạm gây treo Server.

---

## 2. Cách Chụp Ảnh Hiện Trường (Thread Dump)

Không giống Heap Dump (Nặng hàng GB). Thread Dump chỉ là một file Văn bản (Text File) siêu nhẹ (vài chục KB).
- **Cách dùng CLI (Linux):** `jcmd <PID> Thread.print > threaddump.txt` (Hoặc dùng `jstack <PID> > threaddump.txt`).
- **Nên chụp mấy lần?** Luôn luôn chụp **Tối thiểu 3 lần**, mỗi lần cách nhau 10 giây. Tại sao? Vì nếu bạn chỉ chụp 1 lần, bạn thấy Thread A đang làm việc X, bạn không biết nó vừa mới làm hay nó đã bị kẹt ở việc X từ đời nào rồi. Chụp 3 lần cách nhau 10s mà vẫn thấy Thread A dậm chân tại chỗ ở việc X -> Chắc chắn nó bị kẹt!

---

## 3. Các Trạng Thái (States) Của Thread Cần Quan Tâm

Khi mở file Thread Dump, bạn sẽ thấy danh sách hàng trăm Thread. Hãy chú ý trạng thái (State) của chúng:

1. **RUNNABLE (Màu Xanh):** Thread đang khỏe mạnh và ĐANG chạy trên CPU. Nếu Thread A bị kẹt ở RUNNABLE trong cả 3 lần chụp (ví dụ ở vòng lặp `while(true)`), chính nó là thủ phạm làm CPU lên 100%.
2. **WAITING / TIMED_WAITING (Màu Vàng):** Thread đang đi ngủ hoặc đang rảnh rỗi chờ việc. (Ví dụ các Thread trong Tomcat Pool chưa có khách gọi sẽ nằm ở đây). Rất bình thường.
3. **BLOCKED (Màu Đỏ - Cảnh Báo Nguy Hiểm):** Thread bị kẹt cứng ngắc ở một cánh cửa, vì cánh cửa đó đã bị khóa (Lock) bởi một Thread khác. Nếu có hàng chục Thread báo BLOCKED, Server của bạn đang bị tắc đường ngầm.

---

## 4. Truy Cùng Diệt Tận - Deadlock (Khóa Chết)

Deadlock là vụ thảm sát đáng sợ nhất.
- Thread 1 nắm Khóa A, đứng chờ Khóa B.
- Thread 2 nắm Khóa B, đứng chờ Khóa A.
- Cả hai bế tắc vĩnh viễn. Cứ mỗi khách hàng vào gọi API đó sẽ tạo ra thêm một Thread bị kẹt. Dần dần 100% Thread của Server đều bị kéo vào đống bùi nhùi này.

**Cách phát hiện:** Bạn không cần phải dò từng dòng log. Ở tận cùng Cối (Dưới cùng) của file Thread Dump. JVM có một thuật toán tự động cực đỉnh. Nó sẽ in ra dòng chữ to đùng:
`Found one Java-level deadlock:`
Và nó CHỈ ĐÍCH DANH tên 2 Thread đang khóa nhau, cùng dòng code gây án. Bạn chỉ việc mở Source Code lên và sửa lại logic Khóa (Lock/synchronized).

---

## 5. Công Cụ Đọc Thread Dump Nhanh

Đọc file Text thô rất hoa mắt. Hãy dùng các Bác sĩ AI.
- **FastThread.io (Nên dùng nhất):** Đây là một công cụ phân tích Web cực mạnh. Bạn upload file `threaddump.txt` lên web, nó sẽ vẽ ra Biểu đồ hình Quạt siêu đẹp. Báo cho bạn có bao nhiêu Thread RUNNABLE, bao nhiêu BLOCKED, chỉ rõ chính xác Hàm nào đang tốn CPU nhất, Hàm nào gây Deadlock.
- **VisualVM / JMC:** Ném file Dump vào để xem dạng bảng.

---

## 6. Interview Questions

**1. [Sự Cố] Ứng dụng đột ngột chậm đi rất nhiều. Phân tích Thread Dump thấy tất cả 200 Threads của ứng dụng đều đang ở trạng thái RUNNABLE, nhưng chúng đều đang bị kẹt ở dòng code `.executeQuery()` gọi xuống Database. Nguyên nhân do đâu?**
- **Giải thích**: 
Mặc dù trạng thái ghi là `RUNNABLE` (Có nghĩa là Thread đang nằm trong luồng chờ của CPU Hệ điều hành). Nhưng dòng lệnh `.executeQuery()` là hàm I/O Mạng (Đọc/Ghi mạng).
Thực chất, 200 Threads này đang nhởn nhơ đứng chờ Database trả kết quả. Nghĩa là Database (PostgreSQL/MySQL) của bạn ĐANG BỊ QUÁ TẢI (Full CPU hoặc bị Deadlock khóa dòng). Nó không thèm trả kết quả về cho Java.
Cách Fix không phải là sửa Java, mà là:
1. Bạn phải cài đặt **Socket Timeout** cho Driver Database (Để sau 5 giây không thấy DB trả lời thì Java tự ngắt Thread quăng lỗi, tránh kẹt xe kéo dài).
2. Sang Server Database kiểm tra xem ai đang khóa Bảng (Table Lock).

---

## 7. References & Cross References
- **See Also**: [360-Monitoring-Tools.md](360-Monitoring-Tools.md), [221-Thread-Lifecycle.md](221-Thread-Lifecycle.md).
- **Concept**: Thread Dump, Deadlock, RUNNABLE, BLOCKED, FastThread.
