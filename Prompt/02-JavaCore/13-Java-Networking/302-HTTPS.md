```yaml
Difficulty: Easy
Prerequisites:
  - 300-HttpURLConnection
  - 281-Cryptography-Basics
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Medium
Production Importance: Extreme (99.9% Web hiện tại bắt buộc dùng HTTPS)
Java Version:
  - All versions
```

# 302 - Áo Giáp HTTPS (HttpsURLConnection) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

HTTP (Bài 300) truyền dữ liệu dưới dạng Văn bản thô (Plain Text). Nếu bạn gõ mật khẩu ngân hàng qua HTTP, bất kỳ Hacker nào ngồi cùng quán Cafe Wifi với bạn đều có thể dùng phần mềm Wireshark để đọc trộm 100% mật khẩu đó (Kỹ thuật Man-in-the-Middle).

Để giải quyết, người ta bọc HTTP vào một lớp áo giáp mã hóa gọi là SSL/TLS. Kết hợp lại, ta có **HTTPS (HTTP Secure)**.

Kết thúc bài học, bạn sẽ hiểu cách Java xử lý HTTPS thông qua lớp `HttpsURLConnection`, và cách giải quyết lỗi kinh điển nhất của Lập trình viên Java: `SSLHandshakeException` (Lỗi chứng chỉ).

---

## 2. Lớp `HttpsURLConnection`

Trong Java, `HttpsURLConnection` kế thừa trực tiếp từ `HttpURLConnection`. 
Nghĩa là TẤT CẢ các hàm bạn đã học ở Bài 300 (như `setRequestMethod`, `getResponseCode`) đều dùng nguyên xi cho HTTPS. Không cần phải học thêm hàm mới để gửi GET/POST.

Sự khác biệt duy nhất là khi bạn truyền vào một đường link bắt đầu bằng `https://`, Java sẽ tự động trả về đối tượng `HttpsURLConnection` thay vì HTTP thông thường.

```java
import java.net.URI;
import java.net.URL;
import javax.net.ssl.HttpsURLConnection; // Chú ý Import lớp này

public class HttpsDemo {
    public static void main(String[] args) {
        try {
            // URL có chữ "s"
            URL url = new URI("https://www.google.com").toURL();
            HttpsURLConnection conn = (HttpsURLConnection) url.openConnection();
            
            conn.setRequestMethod("GET");
            System.out.println("Mã trạng thái: " + conn.getResponseCode());

            // TÍNH NĂNG MỚI CỦA HTTPS: Lấy thông tin Chứng chỉ của Server
            System.out.println("Thuật toán mã hóa: " + conn.getCipherSuite());
            
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
Mọi thao tác mã hóa, giải mã AES/RSA được Java ngầm thực hiện dưới gầm. Bạn đọc `InputStream` vẫn ra chữ HTML bình thường, không hề thấy các cục byte loằng ngoằng.

---

## 3. Nỗi Ám Ảnh `SSLHandshakeException`

Khi bạn gọi API của Google (như code trên), mọi thứ chạy trơn tru.
Nhưng khi bạn gọi API của một công ty đối tác (Ví dụ `https://api.doitac.com.vn`), hệ thống Java của bạn bỗng văng ra lỗi đỏ lòm:
`javax.net.ssl.SSLHandshakeException: PKIX path building failed: unable to find valid certification path to requested target`.

**Tại sao?**
- Hệ điều hành (và JVM của Java) có chứa sẵn một danh sách các "Công ty cấp chứng chỉ uy tín nhất thế giới" (gọi là TrustStore - sẽ học ở Bài 306). 
- Khi đối tác mua Chứng chỉ (SSL Certificate) từ một công ty uy tín (như DigiCert, Let's Encrypt), Java check danh sách thấy quen mặt -> Cho qua.
- Nhưng nếu đối tác... TỰ TẠO chứng chỉ (Self-signed) để tiết kiệm tiền, Java check danh sách không thấy quen mặt. Kích hoạt tính năng phòng vệ: **Từ chối kết nối ngay lập tức!** (Bởi vì Java nghi ngờ Server đối tác là Hacker giả mạo).

---

## 4. Cách Vượt Rào Lỗi Chứng Chỉ (Trust All)

**CẢNH BÁO:** Kỹ thuật dưới đây vô hiệu hóa hoàn toàn lớp giáp bảo mật của HTTPS. Trình duyệt của bạn sẽ trở lại ngu ngốc như HTTP thường (Ai giả mạo cũng tin).
**TUYỆT ĐỐI KHÔNG DÙNG MÃ NÀY TRÊN PRODUCTION.** Chỉ dùng khi Dev ở môi trường Local (Test server nội bộ).

```java
import javax.net.ssl.*;
import java.security.cert.X509Certificate;

public class TrustAllBypass {
    public static void disableSSLCertificateChecking() {
        try {
            // 1. Tạo một "Ông giám khảo mù" (TrustManager) - Ai đưa chứng chỉ gì cũng duyệt là Đúng!
            TrustManager[] trustAllCerts = new TrustManager[] {
                new X509TrustManager() {
                    public X509Certificate[] getAcceptedIssuers() { return null; }
                    public void checkClientTrusted(X509Certificate[] certs, String authType) { }
                    public void checkServerTrusted(X509Certificate[] certs, String authType) { }
                }
            };

            // 2. Cài đặt "Ông giám khảo mù" này làm Mặc định cho toàn bộ ứng dụng Java
            SSLContext sc = SSLContext.getInstance("SSL");
            sc.init(null, trustAllCerts, new java.security.SecureRandom());
            HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());

            // 3. Cho phép bỏ qua kiểm tra tên miền (Ví dụ chứng chỉ ghi abc.com nhưng link là xyz.com cũng pass)
            HostnameVerifier allHostsValid = (hostname, session) -> true;
            HttpsURLConnection.setDefaultHostnameVerifier(allHostsValid);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
*Cách dùng:* Gọi hàm `disableSSLCertificateChecking()` ở dòng đầu tiên của `main()`, sau đó các lệnh `url.openConnection()` bên dưới sẽ mượt mà qua cửa 100%.

*(Cách xử lý ĐÚNG CHUẨN trên Production sẽ được dạy ở Bài 305, 306).*

---

## 5. Interview Questions

**1. [Lý Thuyết] Phân biệt sự khác nhau giữa `HostnameVerifier` và `TrustManager` trong kiến trúc bảo mật của Java HttpsURLConnection?**
- **Giải thích**: 
  - **TrustManager:** Chịu trách nhiệm kiểm tra xem "Tờ giấy chứng chỉ (Certificate)" mà Server đưa cho mình có phải là Hàng Thật (Được ký bởi cơ quan uy tín) hay không, hay là giấy tự in (Self-signed). Hoặc tờ giấy đó đã bị Hết hạn chưa.
  - **HostnameVerifier:** Trả lời câu hỏi "Tờ giấy này là hàng thật, nhưng nó CÓ THUỘC VỀ ông Server này không?". Giả sử Server IP là A, nhưng chìa ra tờ chứng chỉ mang tên `google.com`. Hàng là thật (ăn cắp của google), nhưng sai tên miền -> `HostnameVerifier` sẽ đánh rớt (Báo lỗi `Hostname mismatches`).

**2. [Sự cố bảo mật] Đoạn code bỏ qua SSL (TrustAllBypass) ở mục 4 nguy hiểm như thế nào nếu Hacker dùng thủ thuật "Phishing Wifi" ở quán Cà phê?**
- **Giải thích**: Khi bạn ngồi quán Cafe, Hacker phát một cục WiFi giả mạo mang tên "Highlands Free". Khi phần mềm Java (nhúng code TrustAll) của bạn gọi API `https://api.nganhang.com`, Hacker sẽ chặn luồng đó lại. Hacker tự tạo một chứng chỉ SSL dỏm mang tên `nganhang.com` và đưa cho máy bạn.
Nếu dùng Java mặc định, Java sẽ báo lỗi `SSLHandshakeException` vì chứng chỉ dỏm.
Nhưng vì bạn chèn code `TrustAll`, ứng dụng Java vui vẻ chấp nhận chứng chỉ dỏm, gửi toàn bộ Username/Password sang cho Hacker (để Hacker mã hóa bằng Public Key của hắn). Hacker đọc được 100% mật khẩu. Đó là lỗ hổng nghiêm trọng.

---

## 6. References & Cross References
- **See Also**: [300-HttpURLConnection.md](300-HttpURLConnection.md), [306-TrustStore.md](306-TrustStore.md) (Cách Fix lỗi SSL đúng chuẩn).
- **Concept**: Man-in-the-Middle Attack (MitM).
