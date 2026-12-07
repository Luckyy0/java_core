```yaml
Difficulty: Medium
Prerequisites:
  - 124-InputStream
  - 125-OutputStream
  - 291-TCP-IP
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Ít khi bắt code tay bằng Socket, nhưng hỏi về khái niệm)
Production Importance: High (Hiểu cốt lõi của mọi kết nối HTTP, Database)
Java Version:
  - All versions
```

# 293 - Đầu Cắm Client (java.net.Socket) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mọi Client (Trình duyệt web, App điện thoại, Code Java) muốn nói chuyện với Server qua giao thức TCP đều phải tạo ra một "Phích cắm điện", trong Java nó là lớp `java.net.Socket`.

Bản chất của việc lập trình mạng trong Java rất đơn giản: Khi 2 Socket đã kết nối với nhau, hệ điều hành sẽ cấp cho bạn một luồng vào (`InputStream`) và một luồng ra (`OutputStream`). Việc còn lại của bạn y hệt như đọc/ghi một file text trên ổ cứng (Bài 122).

Kết thúc bài học, bạn sẽ biết cách khởi tạo `Socket`, gửi một HTTP Request bằng tay (không dùng thư viện), và nắm được nguyên tắc sống còn khi đóng Socket.

---

## 2. Giải Phẫu Class `Socket`

Lớp `java.net.Socket` đại diện cho một Endpoint (Điểm cuối) của một kết nối TCP hai chiều.

**Các bước khởi tạo và sử dụng:**
1. **Kết nối (Connect):** Tạo đối tượng `Socket(String host, int port)`. Hàm này sẽ kích hoạt quá trình Bắt tay 3 bước (3-Way Handshake) của TCP. Hàm sẽ bị BLOCK (treo) cho đến khi bắt tay xong hoặc bị Timeout.
2. **Lấy Luồng Ghi (OutputStream):** Gọi `socket.getOutputStream()` để đẩy Bytes về phía Server.
3. **Lấy Luồng Đọc (InputStream):** Gọi `socket.getInputStream()` để nhận Bytes từ Server gửi về.
4. **Đóng (Close):** Gọi `socket.close()` để kích hoạt quá trình Chia tay 4 bước, giải phóng tài nguyên.

---

## 3. Thực Hành: Viết Trình Duyệt Web Bằng Tay

Hãy xem cách Trình duyệt Web tải một trang HTML. Chúng ta sẽ dùng `Socket` kết nối thẳng đến Server của Google ở Port 80 (HTTP) và gửi một câu lệnh GET thô sơ.

```java
import java.io.*;
import java.net.Socket;

public class RawHttpClient {
    public static void main(String[] args) {
        String host = "www.google.com";
        int port = 80;

        // Dùng try-with-resources để tự động đóng Socket và các Luồng
        try (Socket socket = new Socket(host, port);
             // Bọc OutputStream thành PrintWriter để ghi String cho dễ
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             // Bọc InputStream thành BufferedReader để đọc từng dòng text
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()))) {
            
            System.out.println("Đã kết nối tới Google thành công!");

            // 1. Gửi HTTP GET Request thô
            out.print("GET / HTTP/1.1\r\n");
            out.print("Host: " + host + "\r\n");
            out.print("Connection: Close\r\n");
            out.print("\r\n"); // Một dòng trống báo hiệu kết thúc Request
            out.flush(); // Bắt buộc phải flush để đẩy dữ liệu qua mạng ngay lập tức

            // 2. Đọc Response từ Server trả về
            System.out.println("--- Server Response ---");
            String line;
            // Hàm readLine() sẽ bị BLOCK (chờ) cho đến khi Server gửi data về
            while ((line = in.readLine()) != null) {
                System.out.println(line);
            }

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
*Kết quả:* Bạn sẽ thấy Console in ra toàn bộ mã nguồn HTML của trang chủ Google kèm theo các HTTP Headers. 

---

## 4. Kiểm Soát Thời Gian Chờ (Timeout)

Không bao giờ được phép dùng hàm tạo `new Socket(host, port)` trên hệ thống Production. Hàm này sử dụng Timeout mặc định của hệ điều hành (rất lâu, có thể lên tới 2 phút). Nếu Server đối tác bị sập mạng, Thread Java của bạn sẽ bị treo 2 phút mới báo lỗi!

**Best Practice:** Tách việc tạo Socket và việc Kết nối ra làm 2 bước để thiết lập Timeout.

```java
try (Socket socket = new Socket()) {
    // Timeout cho quá trình Bắt tay (Kết nối): 3000ms
    socket.connect(new InetSocketAddress("www.google.com", 80), 3000);

    // Timeout cho quá trình Đọc dữ liệu (Read Timeout): 5000ms
    // Nghĩa là: Nếu gọi in.readLine() mà sau 5s server không trả về byte nào -> Ném SocketTimeoutException
    socket.setSoTimeout(5000); 
    
    // ... lấy luồng đọc ghi ...
}
```
Thiết lập `ConnectTimeout` và `ReadTimeout` là **NGUYÊN TẮC SỐNG CÒN** khi bạn gọi API của bên thứ ba trong Microservices để tránh hiệu ứng Domino sập dây chuyền.

---

## 5. Interview Questions

**1. [Lý Thuyết] Sự khác biệt giữa `Connect Timeout` và `Read Timeout` trên một `Socket` là gì?**
- **Giải thích**: 
  - **Connect Timeout:** Là giới hạn thời gian cho quá trình thiết lập kết nối (Bắt tay 3 bước TCP). Nếu quá thời gian này mà mạng chưa thông (Do cáp đứt, sai IP, hoặc Firewall chặn), Java sẽ ném `SocketTimeoutException`.
  - **Read Timeout:** Áp dụng SAU KHI đã kết nối thành công. Là thời gian luồng (Thread) của bạn sẵn sàng CHỜ để đọc byte dữ liệu đầu tiên (hoặc byte tiếp theo) từ Server. Mạng có thể đang rất tốt, nhưng do Server đang bị quá tải (CPU 100%), nó mất 10 giây mới tính toán xong và gửi response về. Nếu set ReadTimeout là 5s, Java sẽ không chờ nữa và cắt kết nối luôn.

**2. [Sự Cố Cấu Hình] Tại sao trên một Socket, bạn nên gọi hàm `flush()` của `OutputStream` ngay sau khi viết xong dữ liệu?**
- **Giải thích**: Gói `java.net` của HĐH và các lớp `BufferedOutputStream` thường có cơ chế lưu đệm (Buffering). Để tối ưu mạng, chúng sẽ không gửi ngay 1 Byte đi mà đợi gom đủ một cục lớn (Ví dụ 8KB) mới đóng gói thành 1 Packet gửi đi một lần.
Nếu bạn chỉ ghi một câu `"Hello"` (5 Bytes) vào luồng, dữ liệu này sẽ nằm chết dí trong bộ đệm của máy bạn, không bao giờ được gửi qua cáp mạng. Đầu bên kia (Server) sẽ chờ mòn mỏi mãi mãi (Và bị treo ở hàm `read()`). Gọi `flush()` là lệnh ép buộc (Force): "Dù bộ đệm chưa đầy, hãy lập tức tống toàn bộ bytes trong đệm xuống Card mạng và gửi đi ngay!".

---

## 6. References & Cross References
- **See Also**: [294-ServerSocket.md](294-ServerSocket.md), [122-IO-Overview.md](../08-Input-Output/122-IO-Overview.md)
- **Concept**: Socket Buffering, TCP Handshake Timeout.
