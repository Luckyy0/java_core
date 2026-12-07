```yaml
Difficulty: Easy
Prerequisites:
  - 308-Java-Security-Architecture
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Hay hỏi về tính chất của hàm băm)
Production Importance: High (Check toàn vẹn dữ liệu, vân tay số)
Java Version:
  - All versions
```

# 309 - Máy Xay Thịt Một Chiều (java.security.MessageDigest) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mã hóa 2 chiều giống như ổ khóa két sắt: Có chìa thì khóa vào được, có chìa thì mở ra được.
Nhưng trong mật mã học, có một khái niệm quan trọng không kém gọi là **Hashing (Băm)** hay **Mã hóa một chiều**. Nó giống như cái Máy xay thịt: Bạn bỏ một con bò vào (File Video 1GB), máy xay ra 1 đĩa thịt băm 256 gram. Bạn KHÔNG THỂ lấy đĩa thịt băm đó... lắp ghép lại thành con bò!

Lớp `java.security.MessageDigest` là cái Máy xay thịt của hệ sinh thái Java.
Kết thúc bài học, bạn sẽ hiểu 3 tính chất bắt buộc của hàm băm, và cách dùng `MessageDigest` để tính Mã băm (Hash/Checksum) của một đoạn văn bản hoặc một File lớn.

---

## 2. Bản Chất Của Mã Băm (Hash)

Một hàm băm chuẩn (Ví dụ: MD5, SHA-256) phải có 3 tính chất vô giá sau:
1. **Một Chiều (One-way):** Từ chuỗi `Hello` -> Ra mã băm `185f...`. Nhưng từ mã băm `185f...` KHÔNG THỂ NÀO suy ngược lại ra chữ `Hello`. 
2. **Kích thước cố định (Fixed-Length):** Đầu vào có thể là 1 Byte hoặc 1 File nặng 1000 GB, thì đầu ra Luôn Luôn là 1 chuỗi dài cố định (Ví dụ SHA-256 luôn trả ra mảng 32 bytes).
3. **Hiệu ứng cánh bướm (Avalanche Effect):** Dù File 1000 GB chỉ bị đổi 1 ký tự duy nhất (Ví dụ sửa chữ "A" thành "a"), mã băm sinh ra sẽ khác biệt HOÀN TOÀN so với ban đầu. Điều này giúp phát hiện ra File bị hacker chỉnh sửa lén. (Tính toàn vẹn - Data Integrity).

---

## 3. Thực Hành 1: Băm Một Đoạn Văn Bản

Cách dùng `MessageDigest` rất giống với một chiếc máy xay:
- Mua máy xay (`getInstance`)
- Bỏ thịt vào (`update`)
- Nhấn nút xay (`digest`)

```java
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat; // Từ Java 17

public class StringHasher {
    public static void main(String[] args) {
        String data = "Hello World!";
        
        try {
            // 1. Mua máy xay (Chọn thuật toán SHA-256)
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            
            // 2. Bỏ thịt vào (Chuyển chuỗi thành Bytes và nhét vào máy)
            md.update(data.getBytes());
            
            // 3. Nhấn nút Xay! (Kết quả luôn là mảng Byte)
            byte[] hashedBytes = md.digest();
            
            // 4. Biến mảng Byte thành chuỗi Hexa cho con người dễ đọc
            // (Từ Java 17 có class HexFormat, các bản cũ dùng BigInteger hoặc tự viết for-loop)
            String hexResult = HexFormat.of().formatHex(hashedBytes);
            
            System.out.println("Kết quả băm: " + hexResult);
            // In ra: 7f83b1657ff1fc53b92dc18148a1d65dfc2d4b1fa3d677284addd200126d9069
            
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 4. Thực Hành 2: Băm Một File Khổng Lồ

Không bao giờ đọc toàn bộ File 1000GB vào RAM rồi gọi `md.update(data)`. RAM của bạn sẽ nổ (OutOfMemory).
Máy xay `MessageDigest` được thiết kế có **Bộ nhớ trạng thái (Stateful)**. Tức là bạn có thể cắt miếng thịt bò làm 1000 cục nhỏ, cứ từ từ nhét từng cục vào máy (gọi `update` nhiều lần). Khi nào nhét hết 1000 cục mới nhấn nút xay (`digest`). 

```java
import java.io.FileInputStream;
import java.io.InputStream;
import java.security.MessageDigest;
import java.util.HexFormat;

public class FileHasher {
    public static void main(String[] args) throws Exception {
        MessageDigest md = MessageDigest.getInstance("SHA-256");
        
        // Mở luồng đọc File (Vd: File iso hệ điều hành nặng 4GB)
        try (InputStream is = new FileInputStream("ubuntu.iso")) {
            byte[] buffer = new byte[8192]; // Lấy muỗng múc từng cục 8KB
            int bytesRead;
            
            // Múc thịt nhét vào máy liên tục cho đến khi hết File
            while ((bytesRead = is.read(buffer)) != -1) {
                md.update(buffer, 0, bytesRead); // KHÔNG LÀM PHÌNH RAM!
            }
        }
        
        // Đã nhét hết File vào, giờ bấm nút Xay 1 lần cuối!
        byte[] hash = md.digest();
        System.out.println("Mã băm của File (Checksum): " + HexFormat.of().formatHex(hash));
    }
}
```
*Đây chính là thuật toán mà trang chủ tải Win, Linux, Ubuntu cung cấp cho bạn chuỗi "Checksum SHA256" để bạn so sánh xem File tải về có bị lỗi hay bị chèn virus giữa đường không.*

---

## 5. Interview Questions

**1. [Lý Thuyết] Nếu tôi dùng `MessageDigest` để băm mật khẩu người dùng lưu vào Database (Băm 1 chiều không thể giải mã), vậy chức năng Đăng Nhập hoạt động kiểu gì?**
- **Giải thích**: Khi người dùng Đăng Ký, ứng dụng băm mật khẩu `"123456"` -> Thành mã Hash `A` rồi lưu vào Database. Trong Database KHÔNG CÓ mật khẩu thô.
Khi người dùng Đăng Nhập, ứng dụng yêu cầu nhập Mật khẩu thô. Người dùng nhập lại `"123456"`. Ứng dụng mang cái `"123456"` này đi băm lại -> Thành mã Hash `B`. 
Ứng dụng thực hiện so sánh: **Nếu mã Hash B == mã Hash A** (đã lưu trong DB), thì cho phép đăng nhập thành công. Không cần giải mã, chỉ cần so sánh chuỗi băm!

**2. [Sự cố] Một Developer gọi hàm `md.digest()` 2 lần liên tiếp trên cùng một đối tượng `MessageDigest`, lần gọi thứ 2 nó trả ra chuỗi băm bị sai hoàn toàn so với lần 1. Tại sao?**
- **Giải thích**: Hành vi của `MessageDigest` trong Java là: Ngay sau khi bạn gọi hàm `.digest()`, cỗ máy xay sẽ **tự động gọi hàm `.reset()`** để rửa sạch máy, dọn dẹp bộ nhớ bên trong nhằm chuẩn bị cho mẻ thịt tiếp theo.
Do đó, nếu bạn gọi `.digest()` lần 1, bạn có kết quả chuẩn. Gọi `.digest()` ngay lần 2, thực chất là bạn đang băm một cái cục chuỗi RỖNG (`""`), nên kết quả sinh ra là chuỗi băm của chuỗi rỗng (Sai khác hoàn toàn dữ liệu thật). 
Muốn băm lần 2, bắt buộc phải dùng `.update()` nạp lại data từ đầu.

---

## 6. References & Cross References
- **See Also**: [310-SHA.md](310-SHA.md), [124-InputStream.md](../08-Input-Output/124-InputStream.md) (Luồng đọc dữ liệu băm file).
- **Concept**: Checksum, Data Integrity, File Verification.
