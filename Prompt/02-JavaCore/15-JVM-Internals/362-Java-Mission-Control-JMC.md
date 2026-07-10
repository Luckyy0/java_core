```yaml
Difficulty: Medium
Prerequisites:
  - 361-Java-Flight-Recorder-JFR
Estimated Reading Time: 10 min
Estimated Practice Time: 30 min (Tải JMC và phân tích thử 1 file jfr)
Interview Frequency: Low
Production Importance: Extreme (Kỹ năng bắt buộc để chẩn đoán lỗi Production)
Java Version:
  - All versions (Công cụ giao diện độc lập)
```

# 362 - Bộ Chỉ Huy Chiến Dịch (Java Mission Control - JMC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 361, bạn đã dùng lệnh để thu thập thành công file `flight.jfr` từ Server Production.
Nhưng file `.jfr` là một tệp nhị phân nén kịt. Mở bằng Notepad chỉ thấy các ký tự loằng ngoằng.
Làm sao để đọc được nó? Đây là lúc bạn cài đặt **JDK Mission Control (JMC)** trên máy tính cá nhân của mình.

JMC là cặp bài trùng với JFR. Nó là một phần mềm giao diện đồ họa (GUI) siêu cấp, có khả năng giải mã file `.jfr` và vẽ ra một bức tranh toàn cảnh về những gì đã xảy ra bên trong JVM tại khoảnh khắc Server gặp sự cố.
Kết thúc bài học, bạn sẽ biết cách sử dụng JMC để phân tích tự động và truy tìm tận gốc dòng code gây nghẽn cổ chai.

---

## 2. Tính Năng Vượt Trội Của JMC

Nhiều người lầm tưởng JMC giống hệt VisualVM (Bài 360). Nhưng JMC ở một đẳng cấp hoàn toàn khác:

1. **Phân tích Offline (Ngoại tuyến):** VisualVM đòi hỏi bạn phải Cắm Cáp Trực Tiếp (Kết nối JMX) vào Server đang chạy thì mới vẽ biểu đồ được. JMC thì không cần! Bạn tải file `.jfr` về máy tính (Dữ liệu của ngày hôm qua cũng được), ném vào JMC, nó sẽ tua lại (Replay) toàn bộ sự kiện lịch sử như xem lại một cuốn băng Video.
2. **Automated Analysis (Bác sĩ AI tự động phân tích):** Đây là tính năng Đáng Tiền Nhất. Ngay khi bạn mở file `.jfr`, JMC có một công cụ Bác sĩ Tự động quét toàn bộ dữ liệu. Nó sẽ hiện ra một bảng kết quả chấm điểm bằng màu Đỏ, Vàng, Xanh. Ví dụ: *"Tự động phát hiện lỗi: Biến String A được cộng chuỗi 10,000 lần gây hao tốn RAM. Đề nghị dùng StringBuilder ở dòng code số 45"*. Bạn thậm chí không cần phải tự nhìn biểu đồ!

---

## 3. Các Tab Quan Trọng Cần Kiểm Tra

Nếu Bác sĩ Tự động chưa tìm ra lỗi, bạn phải tự đóng vai Thám tử và kiểm tra các Tab sau:

**1. Tab Memory (Bộ nhớ) & TLA:**
- Bạn sẽ nhìn thấy tốc độ Xả rác (Allocation Rate) của ứng dụng là bao nhiêu GB/giây. 
- Nó chỉ đích danh Object nào đang được đẻ ra nhiều nhất (Ví dụ: `char[]` do lạm dụng String).
- Nó vẽ đồ thị Răng Cưa của GC. Nếu răng cưa đều đặn đâm xuống đáy -> Tốt. Nếu răng cưa cứ nhích dần lên trời -> Báo động Memory Leak.

**2. Tab Threads & Locks (Tắc nghẽn):**
- Server Web của bạn có cấu hình 100 Threads Tomcat, nhưng JMC báo rằng: Tại thời điểm 2h sáng, 99 Threads đang ở trạng thái **BLOCKED (Màu đỏ)**.
- Bấm vào chi tiết, bạn sẽ thấy tất cả 99 Threads này đang phải xếp hàng CHỜ ĐỢI 1 Thread duy nhất xử lý xong. Bạn lần theo StackTrace của Thread đó và phát hiện nó đang gọi Database mà quên cài đặt thời gian Timeout! 

**3. Tab Method Profiling (Hàm ngốn CPU):**
- Hiển thị danh sách các Hàm (Method) đang xài nhiều CPU nhất.
- Ví dụ: Thấy hàm `ObjectMapper.readValue()` (Của thư viện Jackson JSON) nằm ở Top 1 ngốn 80% CPU. Bạn nhận ra ứng dụng đang Parse JSON quá chậm -> Cần đổi cấu hình Jackson hoặc đổi thư viện khác.

---

## 4. Interview Questions

**1. [Kiến Trúc / Công cụ] JFR và JMC là công cụ trả phí hay miễn phí?**
- **Giải thích**: 
Câu trả lời phụ thuộc vào phiên bản Java và Nhà cung cấp JDK.
- Trước Java 11 (Cụ thể là Java 8 của Oracle): JFR và JMC là các "Tính năng thương mại" (Commercial Features) được khóa kín. Nếu bạn bật cờ `-XX:+UnlockCommercialFeatures` trên Production mà không mua License của Oracle, bạn đang vi phạm bản quyền và có thể bị phạt hàng triệu đô la.
- Bước ngoặt lịch sử từ Java 11: Oracle đã hào phóng **Open Source toàn bộ JFR và JMC**. Bạn có thể thoải mái sử dụng JFR/JMC miễn phí trên mọi nền tảng (Bao gồm cả OpenJDK 8, 11, 17+). JMC nay được tách ra làm một dự án mã nguồn mở riêng biệt trên GitHub.

---

## 5. References & Cross References
- **See Also**: [361-Java-Flight-Recorder-JFR.md](361-Java-Flight-Recorder-JFR.md), [366-Thread-Dump-Analysis.md](366-Thread-Dump-Analysis.md).
- **Concept**: JDK Mission Control, Automated Analysis, Allocation Rate, Thread Blocking.
