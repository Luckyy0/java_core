```yaml
Difficulty: Easy
Prerequisites:
  - 297-URL
Estimated Reading Time: 10 min
Estimated Practice Time: 5 min
Interview Frequency: Low
Production Importance: Low (Là lớp cha của HttpURLConnection)
Java Version:
  - All versions
```

# 299 - Cầu Nối Tài Nguyên (URLConnection) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong Bài 297, chúng ta đã dùng hàm `url.openStream()` để tải thẳng một file ảnh về. Hàm đó rất tiện, nhưng nó có một nhược điểm chí mạng: Nó KHÔNG CHO PHÉP bạn can thiệp vào quá trình đàm phán trước khi tải file (Ví dụ: Không thể kiểm tra dung lượng file xem ổ cứng có đủ chỗ không, không thể xem file đó là định dạng PNG hay JPEG trước khi tải).

Lớp `java.net.URLConnection` sinh ra để khắc phục điều đó. Nó là một chiếc "Cầu nối" trừu tượng, đại diện cho đường truyền vật lý giữa Máy bạn và File trên Server.

Kết thúc bài học, bạn sẽ hiểu cơ chế hoạt động 2 pha (Thiết lập & Kết nối) của URLConnection, và cách lấy Meta-data (Dữ liệu siêu nhỏ) trước khi thực sự tải dữ liệu lớn.

---

## 2. Hoạt Động Theo Cơ Chế 2 Pha (2-Phase Lifecycle)

Khi bạn gọi `url.openConnection()`, Java KHÔNG HỀ KẾT NỐI MẠNG NGAY LẬP TỨC. Nó chỉ trả về một đối tượng `URLConnection` (Đang ở trạng thái Đóng - Pha 1).

Tại sao lại phải chờ?
Để bạn có thời gian "Trang bị vũ khí" (Cấu hình) cho cái cầu nối đó. Bạn có thể cài đặt Timeout, nạp thêm Mật khẩu, hoặc tùy chỉnh Header.

Một khi bạn đã thiết lập xong, bạn phải TỰ TAY gọi hàm `.connect()` (Pha 2). Lúc này, Java mới thực sự bắt tay TCP với Server. Và ĐẶC BIỆT LƯU Ý: Sau khi đã gọi `.connect()`, bạn **KHÔNG THỂ** thay đổi cấu hình được nữa (sẽ bị văng Exception `IllegalStateException`).

---

## 3. Thực Hành: Lấy Siêu Dữ Liệu (Meta-data)

Đôi khi bạn làm một App Download (như IDM). Người dùng dán link vào, IDM phải báo cho người dùng biết "File này nặng 5GB, định dạng Zip". Làm sao IDM biết được trong khi chưa hề tải file đó về?
Chính là nhờ `URLConnection.getHeaderFields()`.

```java
import java.net.URI;
import java.net.URL;
import java.net.URLConnection;

public class MetaDataReader {
    public static void main(String[] args) {
        try {
            // Dùng URI chuẩn hóa (Bài 298) chuyển sang URL
            URL url = new URI("https://www.google.com/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png").toURL();
            
            // PHA 1: Khởi tạo cầu nối (Chưa có mạng)
            URLConnection conn = url.openConnection();
            
            // Cài đặt thông số (Timeout 5 giây)
            conn.setConnectTimeout(5000);
            
            // PHA 2: Kích hoạt mạng (Bắt tay TCP với Google)
            conn.connect();
            
            // ----------------------------------------------------
            // LÚC NÀY SERVER VỪA TRẢ VỀ HEADERS, CHƯA TRẢ FILE ẢNH
            // ----------------------------------------------------
            
            // Đọc Meta-data (Thông tin cấu trúc)
            System.out.println("Loại file (Content-Type): " + conn.getContentType());
            System.out.println("Dung lượng (Content-Length): " + conn.getContentLength() + " Bytes");
            System.out.println("Ngày sửa đổi cuối: " + conn.getLastModified());

            // Sau khi kiểm tra, nếu dung lượng quá to, ta CÓ QUYỀN HỦY KHÔNG TẢI NỮA!
            // Nếu đồng ý tải, mới gọi hàm lấy Stream:
            // InputStream in = conn.getInputStream(); 
            // (Làm như Bài 297)

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
*Kết quả in ra:*
```
Loại file (Content-Type): image/png
Dung lượng (Content-Length): 5969 Bytes
Ngày sửa đổi cuối: 1699999200000
```

---

## 4. Tại Sao Ít Dùng `URLConnection` Trực Tiếp?

Lớp `URLConnection` là một lớp Trừu tượng (Abstract Class) rất chung chung. Nó có thể kết nối HTTP, cũng có thể kết nối FTP, hay FILE.
Vì nó chung chung, nên nó **KHÔNG HỖ TRỢ** các tính năng đặc thù của giao thức Web HTTP (Ví dụ: Nó không có hàm nào để chỉnh phương thức POST, PUT, DELETE, hay lấy Mã lỗi 404, 500).

Do đó, 99% thời gian khi làm việc với Web, chúng ta sẽ ép kiểu (Cast) đối tượng này sang lớp con của nó là `HttpURLConnection` (Sẽ học ở Bài 300) để tận dụng các vũ khí HTTP chuyên nghiệp hơn.

---

## 5. Interview Questions

**1. [Lý Thuyết] Nếu bạn gọi hàm `conn.getContentLength()` trước khi gọi hàm `conn.connect()`, điều gì sẽ xảy ra? Java có báo lỗi `IllegalStateException` không?**
- **Giải thích**: Không, Java sẽ không báo lỗi. Lớp `URLConnection` được thiết kế với cơ chế RẤT THÔNG MINH (Lazy Connection). Khi bạn gọi bất kì hàm nào đòi hỏi phải đọc dữ liệu thực tế từ Server (như `getContentLength()`, `getInputStream()`, `getHeaderFields()`), nếu cầu nối chưa được kết nối, Java sẽ **TỰ ĐỘNG** gọi hàm `connect()` ngầm ở bên dưới để lấy dữ liệu cho bạn. 
Tuy nhiên, nếu bạn gọi các hàm Cài đặt (Setter) như `setConnectTimeout()` SAU KHI ngầm connect, thì Java mới văng lỗi `IllegalStateException` (Đã kết nối rồi, cấm sửa cấu hình).

**2. [Sự Cố] Một đoạn code dùng `URLConnection` thi thoảng bị treo cứng hoàn toàn không báo lỗi, làm sập cả Thread của Server. Nguyên nhân do thiếu cấu hình nào?**
- **Giải thích**: Mặc định, nếu bạn không gọi hàm `setConnectTimeout()` và `setReadTimeout()`, giá trị timeout của `URLConnection` bằng 0. 
Theo chuẩn Java, giá trị 0 KHÔNG PHẢI LÀ ZERO (0 giây), mà nó được hiểu là **VÔ HẠN (Infinite)**. 
Nếu hệ thống bị rớt mạng chập chờn hoặc Server đối tác bị treo (không trả kết quả), Thread của Java sẽ chờ Đợi Mãi Mãi (Block vĩnh viễn) mà không bao giờ ném ra Exception. Nếu nhiều request cùng kẹt như vậy, Server sẽ cạn kiệt Thread và sập (OOM). 
Luôn nhớ: **KHÔNG BAO GIỜ DÙNG MẠNG NẾU KHÔNG CẤU HÌNH TIMEOUT.**

---

## 6. References & Cross References
- **See Also**: [297-URL.md](297-URL.md), [300-HttpURLConnection.md](300-HttpURLConnection.md)
- **Concept**: Metadata, Lazy Initialization.
