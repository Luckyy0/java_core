```yaml
Difficulty: Medium
Prerequisites:
  - 309-MessageDigest
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: High (Rất hay hỏi khi làm việc với JWT Token hoặc tích hợp API thanh toán)
Production Importance: High
Java Version:
  - All versions
```

# 311 - Dấu Niêm Phong (HMAC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

SHA-256 (Bài 310) có một điểm yếu chết người: BẤT CỨ AI cũng có thể tạo ra mã băm SHA-256.
Giả sử bạn gọi API chuyển tiền: `{"from": "A", "to": "B", "amount": 100}`. Bạn đính kèm thêm mã băm SHA-256 của chuỗi này để Server kiểm tra tính toàn vẹn (Chống sửa đổi).
Nhưng Hacker chặn giữa đường, sửa API thành: `{"from": "A", "to": "Hacker", "amount": 900}`. Sau đó Hacker **Tự tính lại mã băm SHA-256 mới** của chuỗi vừa sửa, rồi gửi lên Server. Server kiểm tra thấy khớp, thế là tiền mất tật mang!

Để chống lại trò này, thuật toán **HMAC (Hash-based Message Authentication Code)** ra đời.
HMAC là Hàm Băm có tẩm thêm MẬT KHẨU BÍ MẬT (Secret Key). Bất kì ai không biết mật khẩu sẽ không thể tự tính lại mã băm giả mạo được!

Kết thúc bài học, bạn sẽ biết cách sử dụng lớp `javax.crypto.Mac` để tạo Chữ ký bảo vệ cho API (Webhook) và hiểu nguyên lý hoạt động của JWT (JSON Web Token).

---

## 2. Bản Chất Của HMAC

HMAC hoạt động dựa trên 2 yếu tố:
1. **Dữ liệu thô (Message):** Ví dụ thông tin chuyển tiền.
2. **Khóa bí mật (Secret Key):** Một chuỗi mật khẩu CHỈ CÓ CLIENT VÀ SERVER biết. Hacker không bao giờ biết được.

Thuật toán của HMAC rất đơn giản (Về mặt nguyên lý): Nó lấy Dữ liệu thô trộn chung (nối chuỗi) với Khóa bí mật, sau đó băm cái hỗn hợp đó bằng hàm SHA-256. Thuật toán này gọi là **HmacSHA256**.

Khi Hacker chặn được gói tin chuyển tiền, hắn sửa nội dung thành "Chuyển cho Hacker". Nhưng vì hắn không biết Khóa bí mật, hắn không thể tính ra được mã HmacSHA256 hợp lệ cho nội dung mới. Khi gói tin tới Server, Server lấy Khóa bí mật (đã lưu sẵn) ghép vào nội dung của Hacker rồi tính lại HmacSHA256, thấy mã băm sinh ra khác bọt hoàn toàn với mã Hacker gửi -> Server lập tức từ chối giao dịch giả mạo (Reject).

*(Nhờ tính năng này, HMAC vừa đảm bảo Tính toàn vẹn - Data Integrity, vừa đảm bảo Tính xác thực - Authenticity).*

---

## 3. Thực Hành: Cấp Dấu Niêm Phong Cho API

Trong JCE, lớp động cơ chuyên xử lý HMAC có tên là `javax.crypto.Mac`.

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public class HmacDemo {
    public static void main(String[] args) {
        try {
            // 1. Dữ liệu cần niêm phong
            String payload = "{\"from\": \"Alice\", \"to\": \"Bob\", \"amount\": 100}";
            
            // 2. Chìa khóa bí mật (Secret Key) - Tuyệt đối không để lộ!
            String secretString = "DayLaMatKhauBiMatCuaToi"; 
            
            // Ép chìa khóa dạng String thành chuẩn SecretKeySpec của Java
            SecretKeySpec secretKey = new SecretKeySpec(
                secretString.getBytes(StandardCharsets.UTF_8), 
                "HmacSHA256"
            );

            // 3. Khởi tạo Động cơ Mac với thuật toán HmacSHA256
            Mac mac = Mac.getInstance("HmacSHA256");
            
            // 4. Cắm chìa khóa vào động cơ
            mac.init(secretKey);

            // 5. Tính toán mã băm niêm phong (Giống hệt MessageDigest.digest)
            byte[] hmacBytes = mac.doFinal(payload.getBytes(StandardCharsets.UTF_8));
            
            // 6. In ra chuỗi Hex
            String signature = HexFormat.of().formatHex(hmacBytes);
            System.out.println("API Payload: " + payload);
            System.out.println("X-Signature (HmacSHA256): " + signature);
            // In ra: f69c47...

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

**Ứng dụng:** Khi lập trình, bạn sẽ nhét cái `X-Signature` này vào HTTP Header của API để gửi lên Server. Đây chính thống là cách mà ZaloPay, MoMo, hay Stripe thiết kế Webhook của họ để báo cho hệ thống của bạn biết "Có người vừa thanh toán thành công".

---

## 4. Liên Hệ Với JWT (JSON Web Token)

Nếu bạn đã từng dùng chuẩn đăng nhập không trạng thái JWT, bạn sẽ thấy cấu trúc của 1 token có dạng: `Header.Payload.Signature`.
Cái phần **Signature (Chữ ký)** thứ 3 đó, thực chất 90% các dự án web đang sử dụng chính là **HmacSHA256 (Chuẩn tên là HS256)**.

Server sinh ra JWT sẽ lấy Header và Payload trộn với cục Secret (Trong file `application.yml`) để chạy thuật toán `Mac.getInstance("HmacSHA256")`. 
Hacker có thể dễ dàng giải mã Payload của JWT để xem thông tin User (Bằng trang jwt.io). NHƯNG hacker KHÔNG THỂ SỬA chức vụ từ `User` thành `Admin`, vì khi sửa, chữ ký Signature cũ sẽ bị sai lệch, và hắn không có cục Secret để tự tạo lại chữ ký mới.

---

## 5. Interview Questions

**1. [Lý thuyết] Phân biệt sự khác nhau giữa `MessageDigest` (SHA-256) và `Mac` (HmacSHA256)?**
- **Giải thích**: 
  - `MessageDigest` là hàm băm THUẦN TÚY (Chỉ cần 1 tham số đầu vào là Dữ liệu). Bất kì ai, bất kì máy tính nào cũng có thể tự tính được mã băm của 1 chuỗi. Nó chỉ đảm bảo Tính toàn vẹn (File không bị sửa đổi bởi lỗi mạng).
  - `Mac` là hàm băm CÓ KHÓA (Cần 2 tham số: Dữ liệu + Khóa bí mật). Chỉ người nắm giữ khóa bí mật mới tính được mã băm. Nó đảm bảo 2 thứ: Tính toàn vẹn (Không bị sửa dọc đường) VÀ Tính xác thực danh tính (Khẳng định người gửi chính là người duy nhất cầm chìa khóa).

**2. [Sự cố bảo mật] "Timing Attack" (Tấn công định thời gian) vào các hàm kiểm tra HMAC là gì? Trong Java làm sao để khắc phục?**
- **Giải thích**: 
Khi Server kiểm tra HMAC do Hacker gửi lên, code gà mờ thường dùng hàm `String.equals(hashA, hashB)`.
Hàm `equals()` chạy phép so sánh từng ký tự từ trái qua phải. Nếu sai ở ký tự đầu tiên, nó lập tức `return false` mất 1 mili-giây. Nếu đúng 10 ký tự đầu, sai ký tự 11, nó `return false` mất 10 mili-giây.
Hacker sẽ gửi lên hàng vạn mã HMAC giả, và ĐO THỜI GIAN PHẢN HỒI của Server. Từ thời gian đó, hắn đoán ngược ra được từng chữ cái của mã HMAC thật. Kỹ thuật này gọi là Timing Attack.
**Khắc phục:** Tuyệt đối không dùng `String.equals`. Bắt buộc phải dùng hàm so sánh không đổi thời gian (Constant-time comparison) do hệ thống mật mã cung cấp, ví dụ hàm `MessageDigest.isEqual(byte[] a, byte[] b)`. Hàm này luôn duyệt HẾT chiều dài của mảng dù phát hiện sai ngay từ đầu, nên thời gian xử lý luôn tĩnh, chống lại Timing Attack.

---

## 6. References & Cross References
- **See Also**: [310-SHA.md](310-SHA.md), [308-Java-Security-Architecture.md](308-Java-Security-Architecture.md)
- **Concept**: Digital Signature, JWT (HS256), Webhook Security, Timing Attack.
