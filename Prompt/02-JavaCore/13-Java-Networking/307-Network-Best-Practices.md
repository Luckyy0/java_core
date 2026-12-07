```yaml
Difficulty: Medium
Prerequisites:
  - 301-Java-11-HttpClient
  - 306-TrustStore
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: High (Câu hỏi kinh điển cho System Design & Senior Backend)
Production Importance: Extreme (Tránh sập hệ thống do bùng nổ kết nối)
Java Version:
  - All versions
```

# 307 - Thực Hành Tốt Nhất Về Mạng (Network Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mạng (Network) là thứ không đáng tin cậy nhất trong khoa học máy tính. Cáp quang có thể đứt, Server đối tác có thể quá tải, DNS có thể sập. 
Nếu mã nguồn Java của bạn coi việc gọi API ngoài giống như gọi hàm nội bộ (Nhanh và không bao giờ lỗi), hệ thống của bạn SẼ SẬP một cách thảm khốc.

Bài học này tổng hợp những kinh nghiệm xương máu (Best Practices) khi lập trình mạng trong Java (và cả các hệ thống Microservices nói chung).

Kết thúc bài học, bạn sẽ thấm nhuần Triết lý "Thiết kế phòng thủ mạng", biết cách tối ưu Connection Pool, sử dụng Timeout hợp lý và ứng dụng Circuit Breaker.

---

## 2. Best Practice 1: Bắt Buộc Có Cả 2 Loại Timeout

**Lỗi tân binh:** Dùng `new Socket()`, `url.openConnection()` hoặc thư viện bên thứ 3 mà không cấu hình Timeout. Mặc định Java sẽ chờ VÔ THỜI HẠN (Infinite).

**Hậu quả:** Giả sử API của đối tác bị treo. Mỗi request từ khách hàng của bạn gọi vào Server, Server của bạn lại mở 1 Thread đi gọi đối tác và... bị kẹt luôn ở đó (Chờ vô hạn). Chỉ sau vài phút, Tomcat của bạn bị cạn kiệt toàn bộ 200 Threads mặc định. Hệ thống của TỰ TAY GIẾT CHÍNH MÌNH (Self-DDoS) chỉ vì hệ thống bên ngoài bị sập.

**Giải pháp:** Bắt buộc phải cài đặt 2 thông số sau trên mọi kết nối:
1. **Connect Timeout (Tối đa 3s - 5s):** Thời gian chờ Bắt tay TCP. Nếu mạng đứt, phát hiện ngay.
2. **Read Timeout (Phụ thuộc nghiệp vụ, thường 5s - 15s):** Thời gian chờ Server đối tác xử lý và nhả data về. 

---

## 3. Best Practice 2: Quản Lý Vòng Đời Bằng Connection Pooling

**Lỗi tân binh:** Mỗi lần gọi API, tạo một `HttpClient` mới, gọi xong vứt đi. Hoặc mở `HttpURLConnection` xong quên gọi `disconnect()`.

**Hậu quả:** Bắt tay TCP 3 bước và Bắt tay TLS 4 bước tốn kém thời gian cực kì khủng khiếp (Lên tới hàng trăm mili-giây). Nếu liên tục đóng mở kết nối, bạn lãng phí 80% CPU và băng thông chỉ để chào hỏi! Ngoài ra, nếu quên đóng kết nối, Server sẽ bị rò rỉ Port (Lỗi `Too many open files`).

**Giải pháp:** 
- Sử dụng **Connection Pooling (Hồ bơi kết nối)**. Các Client hiện đại (như Java 11 `HttpClient`, OkHttp, Apache HttpClient) đều TỰ ĐỘNG hỗ trợ Pooling.
- Khởi tạo HttpClient MỘT LẦN DUY NHẤT (dạng `static final` hoặc Bean trong Spring) và tái sử dụng nó cho toàn bộ ứng dụng. Các Socket TCP sẽ được giữ trạng thái mở (Keep-Alive) để dùng lại cho các request tiếp theo, bỏ qua bước Bắt tay.

---

## 4. Best Practice 3: Luôn Bọc Gọi API Trong Circuit Breaker (Cầu Dao Điện)

**Tình huống:** Giả sử Server đối tác bị chậm, phản hồi mất 10s (Vừa sát nút Read Timeout). Connection Pool của bạn có 50 kết nối. Nếu có 100 khách truy cập vào ứng dụng của bạn, 50 request đầu tiên sẽ chui vào Pool, và bò lê bò lết mất 10s. 50 request sau bị xếp hàng chờ. Ứng dụng của bạn trở nên siêu lag.

**Giải pháp (Circuit Breaker):** 
Sử dụng thư viện Cầu dao điện (Như **Resilience4j**).
- Cơ chế: Nếu gọi API đối tác thất bại (Hoặc bị Timeout) quá 5 lần liên tiếp. Cầu dao sẽ **NGẮT (Open)**.
- Khi Cầu dao ngắt: Bất kì request nào tiếp theo đòi gọi API đối tác sẽ bị Java TỪ CHỐI NGAY LẬP TỨC (Trả về lỗi Fast-fail trong 1 mili-giây) MÀ KHÔNG HỀ MỞ KẾT NỐI MẠNG ĐỂ CHỜ!
- Điều này giúp giải cứu Thread và Connection Pool của bạn không bị cạn kiệt, giữ cho hệ thống chính vẫn sống sót (Dù tính năng gọi đối tác tạm thời bị liệt). Sau 1 phút, Cầu dao sẽ tự bật lại để thử gọi xem đối tác đã phục hồi chưa.

---

## 5. Best Practice 4: Tránh Đọc Toàn Bộ Data Vào Bộ Nhớ RAM

**Lỗi tân binh:** Tải 1 file Video 2GB bằng đoạn code sau:
`byte[] data = httpClient.send(request, BodyHandlers.ofByteArray()).body();`

**Hậu quả:** Java sẽ ngấu nghiến toàn bộ 2GB dữ liệu từ mạng và nhồi vào RAM. Nếu có 3 user cùng tải, Server sẽ chết vì OutOfMemory (OOM).

**Giải pháp:** Hãy dùng Stream I/O.
Luôn đọc data dạng luồng (InputStream), băm thành từng cục nhỏ (Chunks - ví dụ 8KB), đọc 8KB từ mạng thì lập tức ghi thẳng 8KB đó xuống Ổ cứng (Hoặc luồng Response trả về cho User). Bằng cách này, dù tải file 2GB, Server cũng chỉ tốn đúng 8KB RAM!
Trong Java 11 HttpClient, hãy dùng `BodyHandlers.ofFile(Path.of("video.mp4"))`. Nó sẽ tự động stream thẳng xuống ổ cứng mà không làm phình RAM.

---

## 6. Interview Questions

**1. [Thiết Kế] Tại sao kiến trúc Microservices ngày nay lại ưu tiên sử dụng gRPC (Chạy trên HTTP/2) thay vì RESTful API (Chạy trên HTTP/1.1) để liên lạc nội bộ?**
- **Giải thích**: 
  - Giao thức HTTP/1.1 truyền dữ liệu dưới dạng Text (JSON). Text thì dễ đọc cho con người, nhưng tốn băng thông và tốn CPU để Parse (Mã hóa/Giải mã String sang Object).
  - gRPC truyền dữ liệu dưới dạng Nhị phân (Protobuf). CPU đọc phát hiểu luôn, file size nén siêu nhỏ.
  - Hơn nữa, gRPC bắt buộc chạy trên **HTTP/2**. Dùng chung duy nhất 1 Connection TCP (Multiplexing), loại bỏ hoàn toàn hiện tượng thắt cổ chai mạng. Nhờ vậy gRPC nhanh hơn REST từ 7 đến 10 lần trong giao tiếp nội bộ.

**2. [Sự Cố] Lỗi `java.net.BindException: Address already in use` xảy ra khi nào? Làm sao để khắc phục?**
- **Giải thích**: 
Lỗi này thường văng ra ở lớp `ServerSocket`. Nó có nghĩa là bạn đang cố gắng mở một Server (Ví dụ Tomcat, Spring Boot) lắng nghe ở Port 8080, nhưng TRÊN HỆ ĐIỀU HÀNH ĐÃ CÓ MỘT PHẦN MỀM KHÁC (hoặc chính phiên bản cũ của ứng dụng bạn đang bị treo) ĐANG CHIẾM DỤNG PORT NÀY RỒI. Hai Server không thể cùng chung một cánh cửa.
**Cách xử lý:** 
- Bước 1: Mở Terminal, tìm xem ai đang giữ Port đó (Windows: `netstat -ano | findstr 8080`, Linux: `lsof -i :8080`).
- Bước 2: Lấy số PID của Process đó và giết nó đi (Windows: `taskkill /F /PID <pid>`, Linux: `kill -9 <pid>`).
- Bước 3: Chạy lại Java Server.

---

## 7. References & Cross References
- **See Also**: [175-ThreadPoolExecutor.md](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md) (Connection Pooling), [301-Java-11-HttpClient.md](301-Java-11-HttpClient.md)
- **Concept**: Circuit Breaker Pattern (Resilience4j), Backpressure, Fast-Fail.
