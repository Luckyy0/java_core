```yaml
Difficulty: Hard
Prerequisites:
  - 293-Socket
  - 173-ExecutorService
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Thường dùng để hỏi về kiến trúc Thread-per-request của Tomcat)
Production Importance: High (Giúp hiểu cách Tomcat, Netty hoạt động dưới gầm)
Java Version:
  - All versions
```

# 294 - Đón Khách (java.net.ServerSocket) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `Socket` (Bài 293) đóng vai trò là Khách hàng (Client) đi gõ cửa, thì `ServerSocket` đóng vai trò là Người gác cổng (Server) đứng ở cửa để đón khách.

Mọi Web Server đình đám viết bằng Java (như Apache Tomcat, Jetty, Netty) ở tận cùng cốt lõi đều khởi đầu bằng việc tạo ra một `ServerSocket` lắng nghe trên Port 8080.

Kết thúc bài học, bạn sẽ tự tay viết được một Web Server siêu nhỏ (Mini Tomcat), hiểu cơ chế chặn (Blocking) của hàm `accept()`, và cách sử dụng Thread Pool để Server có thể phục vụ 1000 khách hàng cùng lúc (Thread-per-request model).

---

## 2. Người Gác Cổng: `ServerSocket`

`ServerSocket` không dùng để gửi/nhận dữ liệu. Nó CHỈ có một nhiệm vụ duy nhất: Lắng nghe trên một Port cụ thể (Ví dụ Port 8080).
Khi có một Client đi tới yêu cầu Bắt tay 3 bước, HĐH sẽ báo cho `ServerSocket`. Nếu đồng ý, `ServerSocket` sẽ "Đẻ" ra một đối tượng `Socket` bình thường (kết nối trực tiếp với Client đó). Sau đó, nó lại quay về cửa tiếp tục đứng canh khách mới.

**Vòng đời của Server:**
1. Tạo `ServerSocket(8080)`.
2. Gọi hàm `serverSocket.accept()`: Hàm này sẽ BỊ TREO (Blocking) vô thời hạn, làm luồng (Thread) đứng im hoàn toàn cho đến khi có 1 Client kết nối tới.
3. Khi có Client, `accept()` nhả ra 1 đối tượng `Socket`.
4. Dùng `Socket` đó để lấy `InputStream` / `OutputStream` và nói chuyện với Client.

---

## 3. Thực Hành 1: Server Đơn Luồng (Nghèo Nàn)

Chạy chương trình sau, mở Trình duyệt Web và gõ `http://localhost:8080`.

```java
import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;

public class SimpleWebServer {
    public static void main(String[] args) throws IOException {
        // 1. Lắng nghe ở Port 8080
        try (ServerSocket server = new ServerSocket(8080)) {
            System.out.println("Mini Tomcat đang chạy ở Port 8080...");

            // Vòng lặp vô tận để đón khách
            while (true) {
                // 2. Chờ khách (Thread bị chặn ở đây nếu không có ai vào)
                Socket clientSocket = server.accept();
                System.out.println("Có khách mới: " + clientSocket.getInetAddress());

                // 3. Phục vụ khách (Đọc Request, Trả Response)
                try (BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
                     PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true)) {
                    
                    // In dòng đầu của Request (VD: GET / HTTP/1.1)
                    System.out.println("Request: " + in.readLine());

                    // Trả về HTML (Chú ý chuẩn HTTP Header)
                    out.print("HTTP/1.1 200 OK\r\n");
                    out.print("Content-Type: text/html; charset=UTF-8\r\n\r\n");
                    out.print("<h1>Xin chào từ Java Server!</h1>");
                } 
                // socket tự động đóng nhờ try-with-resources
            }
        }
    }
}
```
**Tử huyệt của code trên:** Nó chạy Đơn luồng (Single-thread). Giả sử Client 1 tải file tốn mất 10 giây. Trong 10 giây đó, Server bị kẹt ở phần xử lý của Client 1. Nếu Client 2 truy cập vào web lúc đó, sẽ thấy web quay mòng mòng (Treo) vì Server chưa kịp quay lại vòng lặp `while` để gọi `accept()` đón khách 2.

---

## 4. Thực Hành 2: Mô Hình Thread-Per-Request (Tomcat)

Để phục vụ nhiều khách cùng lúc, mỗi khi có khách tới, Người gác cổng không trực tiếp phục vụ mà Bàn giao Khách đó cho một Nhân viên phục vụ (Một Thread mới). Người gác cổng lập tức quay lại cửa đón khách tiếp.
Đó là mô hình Thread-per-request (Một luồng cho mỗi yêu cầu) - mô hình kinh điển của Apache Tomcat.

```java
import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class MultiThreadedServer {
    public static void main(String[] args) throws IOException {
        // Thuê 100 nhân viên phục vụ
        ExecutorService threadPool = Executors.newFixedThreadPool(100);
        
        try (ServerSocket server = new ServerSocket(8080)) {
            System.out.println("Server đa luồng đang chạy...");

            while (true) {
                // 1. Gác cổng bắt được khách
                Socket clientSocket = server.accept();
                
                // 2. Ném khách cho Nhân viên (Thread Pool) xử lý
                threadPool.submit(() -> handleClient(clientSocket));
                
                // Gác cổng quay lại lập tức chờ khách mới ở accept()
            }
        }
    }

    private static void handleClient(Socket clientSocket) {
        try (clientSocket; // Java 9 syntax
             PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true)) {
            
            // Xử lý mất thời gian (Ví dụ đọc Database 2 giây)
            Thread.sleep(2000); 

            out.print("HTTP/1.1 200 OK\r\n\r\n");
            out.print("<h1>Hello Thread: " + Thread.currentThread().getName() + "</h1>");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
*Kết quả:* Thử mở 5 tab trình duyệt cùng lúc. Tất cả sẽ load xong trong đúng 2 giây (Chạy song song). Nếu dùng code ở Mục 3, bạn sẽ phải đợi tổng cộng 10 giây!

---

## 5. Interview Questions

**1. [Kiến Trúc] Mô hình "Thread-Per-Request" bằng `ServerSocket` (như thực hành trên) gặp phải giới hạn vật lý gì nếu có 10,000 người dùng truy cập CÙNG LÚC? Làm sao để khắc phục?**
- **Giải thích**: 
  - **Giới hạn (Nút thắt cổ chai):** Mỗi khi có 1 request, Server tạo ra (hoặc dùng) 1 Thread. Mỗi Thread trong Java chiếm khoảng 1MB RAM tĩnh (Thread Stack). Nếu có 10,000 kết nối đồng thời, Server sẽ tốn 10GB RAM chỉ để... duy trì các Thread, chưa tính RAM cho dữ liệu xử lý! Hơn nữa, CPU sẽ bị vắt kiệt sức vì hiện tượng Context-Switching (Đảo luồng liên tục giữa 10,000 luồng). Hệ thống sẽ chết đứng (OOM - Out of Memory).
  - **Khắc phục:** Sử dụng kiến trúc mạng Không Chặn (Non-Blocking I/O - NIO) của gói `java.nio`. Kiến trúc này dùng cơ chế **Event-Loop** (Giống NodeJS) với đối tượng `Selector`. Chỉ cần 1 Thread duy nhất có thể lắng nghe và quản lý hàng chục ngàn kết nối cùng lúc mà không cần tạo hàng chục ngàn Thread. (Framework Netty hoặc Spring WebFlux áp dụng cách này).

**2. [Mã Nguồn] Biến tham số `backlog` trong hàm tạo `new ServerSocket(int port, int backlog)` có ý nghĩa gì?**
- **Giải thích**: `backlog` là kích thước Hàng đợi (Queue) của Hệ điều hành. 
Trong lúc ứng dụng Java đang bận xử lý logic và chưa kịp vòng lại gọi hàm `accept()`, nếu có 50 Client khác gõ cửa xin Bắt tay (SYN), Hệ điều hành sẽ tự động bắt tay thay cho Java và nhét 50 cái kết nối hoàn chỉnh đó vào một "Phòng chờ". Tham số `backlog` quy định số ghế của phòng chờ này (Mặc định thường là 50).
Nếu phòng chờ đã chứa 50 người, mà khách thứ 51 đi tới, HĐH sẽ từ chối thẳng thừng (Trả về lỗi `Connection Refused` cho Client). Khi Server quá tải, việc tăng số `backlog` này lên (ví dụ 1000) giúp hệ thống đệm thêm được lượng truy cập đột biến.

---

## 6. References & Cross References
- **See Also**: [293-Socket.md](293-Socket.md), [175-ThreadPoolExecutor.md](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md) (Xử lý đa luồng)
- **Concept**: Thread-per-request, C10K Problem, Non-blocking I/O (NIO).
