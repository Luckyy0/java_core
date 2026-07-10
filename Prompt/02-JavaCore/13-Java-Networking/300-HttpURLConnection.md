```yaml
Difficulty: Medium
Prerequisites:
  - 299-URLConnection
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi kinh điển: Làm sao gọi API RESTful bằng Java thuần?)
Production Importance: High (Rất nhiều mã nguồn cũ vẫn đang dùng cái này)
Java Version:
  - Tốt nhất cho Java 8 trở xuống
```

# 300 - Gọi Web API (HttpURLConnection) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Để gọi một API RESTful (Ví dụ: Đăng nhập, Lấy danh sách sản phẩm), chúng ta không thể dùng `URLConnection` cơ bản, vì nó không biết GET, POST là gì.

May mắn thay, Java cung cấp lớp con **`java.net.HttpURLConnection`**. Lớp này được trang bị tận răng các "vũ khí" của giao thức HTTP như: Đổi Method (GET/POST), chèn Header (Token), và đọc Mã trạng thái (Status Code: 200, 404, 500).

Suốt hơn 20 năm qua (Trước khi Java 11 ra đời), đây là cách **DUY NHẤT** để Java gọi một API mà không cần cài thêm thư viện ngoài (như Apache HttpClient hay OkHttp). Kết thúc bài học, bạn sẽ biết cách GET dữ liệu và POST một cục JSON lên Server.

---

## 2. Các Bước Gọi API Bằng `HttpURLConnection`

Vẫn tuân thủ cơ chế 2 Pha (Thiết lập -> Gọi mạng) của lớp cha. Quy trình chuẩn để gọi một API gồm 5 bước:

1. **Khởi tạo:** Parse URL, gọi `openConnection()`, và Ép kiểu (Cast) về `HttpURLConnection`.
2. **Cấu hình (Pha 1):** Cài Method (`setRequestMethod`), cài Timeout, gắn Headers (Token, Content-Type).
3. **Gửi Body (Chỉ dành cho POST/PUT):** Mở `OutputStream` và đẩy chuỗi JSON lên Server.
4. **Kết nối và Kiểm tra Mã trạng thái (Pha 2):** Gọi `getResponseCode()` để kích hoạt mạng. Kiểm tra xem là 200 (Thành công) hay 400/500 (Lỗi).
5. **Đọc Response:** Mở `InputStream` để đọc JSON Server trả về (Hoặc `ErrorStream` nếu bị lỗi). Đóng kết nối.

---

## 3. Thực Hành 1: Gọi GET API (Lấy Dữ Liệu)

Ví dụ: Gọi API lấy thông tin người dùng từ Github.

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URI;
import java.net.URL;

public class HttpGetDemo {
    public static void main(String[] args) {
        try {
            // 1. Khởi tạo
            URL url = new URI("https://api.github.com/users/octocat").toURL();
            HttpURLConnection conn = (HttpURLConnection) url.openConnection();

            // 2. Cấu hình
            conn.setRequestMethod("GET"); // Chữ IN HOA
            conn.setConnectTimeout(5000);
            conn.setReadTimeout(5000);
            conn.setRequestProperty("Accept", "application/json"); // Gắn Header

            // 3. Không có Body vì là lệnh GET

            // 4. Kết nối và Check Status
            int status = conn.getResponseCode(); // Gọi mạng tại dòng này!
            System.out.println("Status Code: " + status);

            if (status == 200) {
                // 5. Đọc Dữ liệu
                try (BufferedReader in = new BufferedReader(new InputStreamReader(conn.getInputStream()))) {
                    String line;
                    StringBuilder response = new StringBuilder();
                    while ((line = in.readLine()) != null) {
                        response.append(line);
                    }
                    System.out.println("JSON Trả về:\n" + response.toString());
                }
            } else {
                System.out.println("Lỗi gọi API!");
            }
            // Đóng kết nối
            conn.disconnect();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

---

## 4. Thực Hành 2: Gọi POST API (Gửi JSON)

Để gửi một chuỗi JSON lên Server (Ví dụ Đăng nhập), bạn PHẢI BẬT tính năng cho phép ghi dữ liệu ra `OutputStream` bằng hàm `setDoOutput(true)`.

```java
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URI;
import java.net.URL;

public class HttpPostDemo {
    public static void main(String[] args) {
        try {
            URL url = new URI("https://jsonplaceholder.typicode.com/posts").toURL();
            HttpURLConnection conn = (HttpURLConnection) url.openConnection();

            conn.setRequestMethod("POST");
            conn.setRequestProperty("Content-Type", "application/json; utf-8");
            conn.setRequestProperty("Accept", "application/json");
            
            // QUAN TRỌNG: Bật cờ cho phép Ghi Body
            conn.setDoOutput(true);

            // Nội dung JSON cần gửi
            String jsonInputString = "{\"title\": \"foo\", \"body\": \"bar\", \"userId\": 1}";

            // 3. Gửi Body lên Server
            try (OutputStream os = conn.getOutputStream()) {
                byte[] input = jsonInputString.getBytes("utf-8");
                os.write(input, 0, input.length);
                os.flush(); // Bắt buộc Flush!
            }

            // 4. Đọc kết quả
            int code = conn.getResponseCode();
            System.out.println("Server trả về mã: " + code); // Thường là 201 Created
            
            // ... (Đọc InputStream giống phần GET) ...
            
            conn.disconnect();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

---

## 5. Interview Questions

**1. [Sự cố] Khi gọi một API bị lỗi (Ví dụ Server trả về mã 400 Bad Request hoặc 500 Internal Server Error), nếu bạn gọi `conn.getInputStream()` thì điều gì sẽ xảy ra? Cách xử lý đúng là gì?**
- **Giải thích**: Khi HTTP Code >= 400, nếu bạn cố tình gọi `conn.getInputStream()`, Java sẽ ném ra lỗi `IOException` và bạn sẽ bị mất toàn bộ nội dung câu báo lỗi (JSON lỗi) mà Server trả về!
- **Cách xử lý đúng**: Bạn phải phân nhánh dựa trên Status Code.
  - Nếu Code < 400 (Thành công): Đọc dữ liệu từ `conn.getInputStream()`.
  - Nếu Code >= 400 (Thất bại): Bạn BẮT BUỘC phải đọc dữ liệu từ **`conn.getErrorStream()`**. Đây là luồng phụ chuyên dùng để chứa chuỗi JSON báo lỗi của Server.
*(Lưu ý: API Client hiện đại của Java 11 đã khắc phục thiết kế ngớ ngẩn này).*

**2. [Kiến Trúc] Lớp `HttpURLConnection` có nhược điểm chí mạng gì khiến các dự án thực tế lại chuộng dùng thư viện ngoài như `OkHttp` hoặc `Apache HttpClient`?**
- **Giải thích**: 
  - **Quá nhiều code rập khuôn (Boilerplate):** Để gọi 1 API đơn giản phải viết tới 20 dòng code, tự quản lý Luồng (Streams), tự nối chuỗi Response, tự check Status Code. Rất cồng kềnh.
  - **Lỗi xử lý luồng (Blocking I/O):** Nó hoàn toàn là I/O đồng bộ (Chặn luồng). Nếu bạn cần gọi 100 API cùng lúc, bạn phải đẻ ra 100 Threads, làm cháy RAM hệ thống.
  - **Không hỗ trợ HTTP/2:** Nó chỉ hỗ trợ HTTP/1.1 cũ kĩ, không có tính năng Multiplexing.
  - *(Chính vì quá tệ, từ Java 11, Oracle đã đập đi xây lại toàn bộ bằng lớp `HttpClient` mới).*

---

## 6. References & Cross References
- **See Also**: [299-URLConnection.md](299-URLConnection.md), [301-Java-11-HttpClient.md](301-Java-11-HttpClient.md) (Giải pháp thay thế hiện đại).
- **Libraries**: OkHttp, Apache HttpClient, Retrofit, Spring RestTemplate/WebClient.
