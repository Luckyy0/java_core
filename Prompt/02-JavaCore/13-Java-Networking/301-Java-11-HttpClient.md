```yaml
Difficulty: Medium
Prerequisites:
  - 300-HttpURLConnection
  - 171-CompletableFuture
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Nhà tuyển dụng rất thích hỏi về sự thay đổi của Java 11)
Production Importance: High (Tiêu chuẩn mới để thay thế HttpURLConnection)
Java Version:
  - Java 11 trở lên
```

# 301 - Vũ Khí Tối Tân (Java 11 HttpClient) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giới lập trình viên Java đã phải chịu đựng sự cồng kềnh, nghèo nàn và thảm họa I/O chặn (Blocking) của `HttpURLConnection` (Bài 300) suốt 20 năm ròng. Đa số phải cài thêm thư viện ngoài như `OkHttp` để vượt qua sự "cùi bắp" đó.

Đến Java 11, Oracle chính thức đập đi xây lại toàn bộ hệ thống mạng bằng gói thư viện mới toanh: `java.net.http`.
Nó mang tới 3 vũ khí hủy diệt:
1. Mặc định hỗ trợ **HTTP/2** và WebSockets.
2. Code ngắn gọn, sử dụng Builder Pattern cực mượt.
3. Hỗ trợ 100% **Bất đồng bộ (Asynchronous)** qua `CompletableFuture`.

Kết thúc bài học, bạn sẽ biết cách dùng bộ ba quyền lực `HttpClient`, `HttpRequest`, `HttpResponse` để lấy dữ liệu mạng một cách thanh lịch và không làm treo luồng.

---

## 2. Bộ Ba Quyền Lực

Thay vì gộp mọi thứ vào 1 class phức tạp như xưa, kiến trúc mới chia làm 3 class riêng biệt, thiết kế hoàn toàn Bất biến (Immutable) và An toàn đa luồng (Thread-safe).

1. **HttpClient:** Người đưa thư. Nhiệm vụ của nó là cấu hình cài đặt mạng chung (Timeout, Proxy) và cầm lá thư đi gửi. (Chỉ nên tạo 1 lần và dùng chung cho toàn dự án).
2. **HttpRequest:** Lá thư. Bạn viết nội dung cần gửi vào đây (GET/POST, Headers, URL, Body).
3. **HttpResponse:** Kết quả trả về. Chứa Status Code, Headers, và Body đã tự động được parse thành chuỗi String hoặc File (Không cần lập trình viên mở InputStream tự đọc nữa!).

---

## 3. Thực Hành 1: Gọi GET API (Đồng Bộ - Blocking)

Làm lại ví dụ của Bài 300, nhưng bằng Java 11. Code ngắn và đẹp như mơ!

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

public class ModernHttpClient {
    public static void main(String[] args) {
        try {
            // 1. Tạo Người đưa thư (Dùng Builder Pattern)
            HttpClient client = HttpClient.newBuilder()
                    .connectTimeout(Duration.ofSeconds(5)) // Cú pháp dễ hiểu hơn
                    .version(HttpClient.Version.HTTP_2)    // Hỗ trợ HTTP/2
                    .build();

            // 2. Tạo Lá thư (Request)
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create("https://api.github.com/users/octocat"))
                    .GET() // Mặc định là GET nên có thể bỏ qua dòng này
                    .header("Accept", "application/json")
                    .build();

            // 3. Gửi thư đi và ĐỢI kết quả (Đồng bộ)
            // BodyHandlers.ofString() chỉ cho Java biết: "Hãy tự đọc InputStream và gom thành 1 cục String cho tôi"
            HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

            // 4. Đọc kết quả cực nhàn
            System.out.println("Status Code: " + response.statusCode());
            // Lấy Error Stream hay Input Stream? Không cần quan tâm! Java tự xử lý!
            System.out.println("Nội dung: " + response.body());

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

---

## 4. Thực Hành 2: Gọi POST API Bất Đồng Bộ (Async)

Làm sao để gửi 100 cái Request lên Server cùng lúc mà không làm treo cái luồng chính (Main Thread)?
Hãy dùng `.sendAsync()`.

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.concurrent.CompletableFuture;

public class ModernAsyncPost {
    public static void main(String[] args) {
        HttpClient client = HttpClient.newHttpClient();

        String jsonBody = "{\"title\": \"foo\", \"body\": \"bar\", \"userId\": 1}";

        // Đóng gói JSON vào BodyPublishers
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://jsonplaceholder.typicode.com/posts"))
                .header("Content-Type", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString(jsonBody)) // Chèn Body
                .build();

        System.out.println("1. Đang ném Request đi...");
        
        // sendAsync() TRẢ VỀ NGAY LẬP TỨC (Non-blocking)
        CompletableFuture<HttpResponse<String>> future = client.sendAsync(request, HttpResponse.BodyHandlers.ofString());

        // Đăng ký hành động sẽ làm KHI NÀO Server trả kết quả về
        future.thenApply(HttpResponse::body)
              .thenAccept(body -> System.out.println("3. Server trả về: " + body))
              .exceptionally(e -> {
                  System.out.println("Lỗi mạng: " + e.getMessage());
                  return null;
              });

        System.out.println("2. Code vẫn chạy tiếp, không phải chờ Server!");

        // Chặn Main Thread không cho thoát sớm để xem kết quả Async
        future.join(); 
    }
}
```
**Ứng dụng:** Code Bất đồng bộ rất hiệu quả khi bạn viết hệ thống cào dữ liệu (Web Crawler). Bạn có thể bắn 100 Request HTTP tải 100 trang web CÙNG LÚC trên duy nhất 1 Thread.

---

## 5. Interview Questions

**1. [Kiến Trúc] Lợi ích của việc `HttpClient` mặc định sử dụng giao thức HTTP/2 là gì so với HTTP/1.1 cũ?**
- **Giải thích**: HTTP/2 có một tính năng diệu kỳ gọi là **Multiplexing** (Ghép kênh).
  - Với HTTP/1.1: Nếu bạn gửi 3 request A, B, C đến cùng 1 Server (Vd: tải 3 bức ảnh), bạn phải mở 3 kết nối TCP riêng biệt (Tốn RAM, tốn 3 lần bắt tay), HOẶC phải chờ request A trả về xong mới được gửi request B trên cùng 1 kết nối (Bị nghẽn).
  - Với HTTP/2: Bạn chỉ cần MỘT kết nối TCP DUY NHẤT. Trên 1 sợi dây cáp đó, các byte của ảnh A, B, C được băm nhỏ và truyền **song song trộn lẫn vào nhau**. Hệ thống mạng sẽ giải phóng được hàng ngàn connection thừa thãi, tối ưu băng thông và giảm triệt để độ trễ (Latency).

**2. [Mã Nguồn] Tại sao bạn nên khởi tạo `HttpClient` một lần (dưới dạng biến `static final`) và tái sử dụng nó cho mọi Request, thay vì mỗi Request lại `new HttpClient()` một lần?**
- **Giải thích**: Lớp `HttpClient` của Java 11 được thiết kế là Thread-safe (An toàn đa luồng). Bên trong nó quản lý một **Connection Pool** (Hồ bơi chứa các kết nối TCP đang mở) và các luồng xử lý đằng sau (Background Threads) cho cơ chế Async.
Nếu mỗi lần gọi API bạn lại tạo một `HttpClient` mới, bạn sẽ vứt bỏ cơ chế tái sử dụng kết nối mạng (Keep-Alive). Hệ thống sẽ liên tục phải tạo Bắt tay TCP mới 3 bước cho mỗi Request, tốn tài nguyên kinh khủng, và tạo ra vô số luồng rác trong RAM (Dễ gây tràn bộ nhớ OOM). Tái sử dụng 1 Client duy nhất giúp hiệu năng đạt mức tối đa.

---

## 6. References & Cross References
- **See Also**: [300-HttpURLConnection.md](300-HttpURLConnection.md), [171-CompletableFuture.md](../10-Concurrency-Multithreading/171-CompletableFuture.md) (Thực hành Async).
- **Concept**: HTTP/2 Multiplexing, Non-Blocking I/O.
