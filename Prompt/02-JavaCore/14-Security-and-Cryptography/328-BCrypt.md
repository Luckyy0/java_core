```yaml
Difficulty: Easy
Prerequisites:
  - 327-PBKDF2
Estimated Reading Time: 10 min
Estimated Practice Time: 5 min
Interview Frequency: High (Rất hay hỏi khi phỏng vấn Spring Security)
Production Importance: Extreme (Mặc định của Spring Security hiện nay)
Java Version:
  - All versions
```

# 328 - Kẻ Thù Của GPU (BCrypt) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 327, ta đã biết PBKDF2 dùng vòng lặp để làm chậm tốc độ băm, chống lại tấn công vét cạn (Brute-force). 
Nhưng PBKDF2 lại yếu thế trước sức mạnh của **Card màn hình (GPU)** và chip chuyên dụng (ASIC). Chúng có thể xử lý song song hàng chục ngàn vòng lặp PBKDF2 cùng lúc.

Năm 1999, hai nhà mật mã học Niels Provos và David Mazières đã sáng tạo ra **BCrypt** (Dựa trên thuật toán mã hóa Blowfish). 
BCrypt đánh bại GPU bằng một thiết kế thiên tài: **Nó cực kỳ ngốn RAM**. Vì GPU có rất nhiều lõi xử lý nhưng lại dùng chung một cục RAM khá nhỏ, bắt GPU chạy BCrypt sẽ làm nó bị nghẽn cổ chai bộ nhớ và tụt dốc không phanh.

Kết thúc bài học, bạn sẽ hiểu cấu trúc của chuỗi BCrypt, tham số Cost (Độ khó), và cách Spring Security tích hợp nó.

---

## 2. Giải Phẫu Chuỗi BCrypt

Khi bạn dùng BCrypt băm chữ `"123456"`, nó luôn trả ra một chuỗi dài **đúng 60 ký tự**, trông như thế này:
`$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy`

Điểm vĩ đại của BCrypt nằm ở chỗ: **Nó GỘP CHUNG toàn bộ thông số cấu hình và Muối (Salt) vào bên trong chính chuỗi kết quả!**
Giải phẫu chuỗi trên thành 4 phần (Ngăn cách bởi dấu `$ `):
1. **`2a` (Thuật toán):** Ký hiệu đây là BCrypt phiên bản 2a (Phiên bản vá lỗi chuẩn nhất).
2. **`10` (Độ khó - Cost / Work Factor):** Là số mũ của 2. Ở đây là $2^{10} = 1024$ vòng lặp. Cứ tăng số này lên 1 đơn vị, thời gian băm sẽ lâu gấp ĐÔI.
3. **`N9qo8uLOickgx2ZMRZoMye` (Salt):** 22 ký tự tiếp theo chính là Hạt muối ngẫu nhiên (Sinh ra tự động không cần Dev phải code tay như PBKDF2).
4. **`IjZAgcfl7p92ldGxad68LJZdL17lhWy` (Hash):** 31 ký tự cuối cùng mới thực sự là Mã băm của mật khẩu.

**Ưu điểm tuyệt đối:** Vì DB của bạn lưu cả chuỗi 60 ký tự này. Khi User đăng nhập, BCrypt sẽ TỰ ĐỘNG đọc 22 ký tự Salt từ chuỗi trong DB để đi băm mật khẩu đăng nhập, rồi so sánh. Lập trình viên không cần phải bận tâm việc tạo Salt hay lưu Salt ra cột riêng nữa! (Tất cả trong 1).

---

## 3. Thực Hành BCrypt Trong Java

Khác với PBKDF2 có sẵn trong JCA, BCrypt KHÔNG CÓ SẴN trong thư viện chuẩn của Java (Vì nó xuất phát từ cộng đồng OpenBSD).
Bạn phải cài thư viện ngoài. Nổi tiếng nhất là `spring-security-crypto` (Hoặc tải thư viện `jbcrypt`).

```xml
<!-- Dùng Spring Security -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-crypto</artifactId>
    <version>6.1.2</version>
</dependency>
```

```java
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

public class BCryptDemo {
    public static void main(String[] args) {
        
        String pass = "MatKhauSieuKho123!";

        // 1. Khởi tạo BCrypt với độ khó = 12 (Sẽ tốn khoảng 300 mili-giây để băm)
        BCryptPasswordEncoder encoder = new BCryptPasswordEncoder(12);

        // 2. Băm mật khẩu (Mỗi lần chạy sẽ ra 1 chuỗi khác nhau do Salt tự sinh ngẫu nhiên)
        String hash1 = encoder.encode(pass);
        String hash2 = encoder.encode(pass);
        
        System.out.println("Hash 1: " + hash1); 
        System.out.println("Hash 2: " + hash2); 
        // Hash 1 và 2 nhìn khác nhau hoàn toàn!

        // 3. So sánh đăng nhập (Truyền pass thô và chuỗi hash trong DB vào)
        boolean isMatch = encoder.matches("MatKhauSieuKho123!", hash1);
        System.out.println("Đăng nhập hợp lệ? " + isMatch);
    }
}
```

---

## 4. Nhược Điểm (Giới Hạn 72 Bytes)

BCrypt có một nhược điểm lịch sử từ thuật toán Blowfish:
**Nó chỉ nhận tối đa 72 Bytes dữ liệu đầu vào.**
Nếu người dùng cố tình gõ một mật khẩu dài 100 ký tự (Ví dụ một bài thơ), BCrypt sẽ... ÂM THẦM CẮT BỎ (Truncate) từ ký tự thứ 73 trở đi! 
Tức là nếu User gõ đúng 72 ký tự đầu, và gõ sai 28 ký tự sau, họ VẪN ĐĂNG NHẬP THÀNH CÔNG! Điều này có thể gây ra rủi ro ngầm nếu hệ thống không validation độ dài mật khẩu khi đăng ký.

*Giải pháp nếu muốn dùng pass dài hơn 72 bytes:* 
- Lấy Pass đó băm qua thuật toán siêu nhanh SHA-256 trước (để gom nó về đúng 32 bytes).
- Lấy cái chuỗi 32 bytes đó nhét vào BCrypt.

---

## 5. Interview Questions

**1. [Vận Hành] Ứng dụng Spring Boot của tôi dùng `BCryptPasswordEncoder(10)` từ 5 năm trước. Bây giờ chip máy tính mạnh lên, độ khó `10` không còn an toàn. Tôi sửa code thành `BCryptPasswordEncoder(14)`. Điều gì sẽ xảy ra với các User cũ đang có mã Hash lưu ở độ khó `10` trong DB? Họ có đăng nhập được không?**
- **Giải thích**: 
Họ VẪN ĐĂNG NHẬP ĐƯỢC BÌNH THƯỜNG! 
Đó là sự kỳ diệu của việc nhúng cấu hình vào chuỗi Hash. Dù Cỗ máy BCrypt của bạn đang cấu hình độ khó `14`, nhưng khi nó đọc cái chuỗi `$2a$10$...` dưới Database lên, nó thấy số `10`, nó sẽ TỰ ĐỘNG LÙI SỐ VỀ `10` để chạy vòng lặp xác minh cho User đó.
Tất nhiên, nếu muốn nâng cấp bảo mật thực sự: Ngay khi User cũ (đang dùng Hash 10) đăng nhập thành công. Bạn phải lấy ngay Pass thô của họ đem đi Hash lại với độ khó `14`, rồi lưu đè `hash_update` xuống Database. Từ lần sau trở đi, họ sẽ được bảo vệ bởi độ khó 14.

**2. [Sự cố] Khi làm tính năng "Quên mật khẩu", Dev viết code sinh ngẫu nhiên 1 Mật khẩu mới, dùng BCrypt băm nó lại, update vào DB. Nhưng khi gửi mail cho khách hàng, Dev KHÔNG gửi mật khẩu thô vừa sinh ra, mà gửi cái chuỗi Hash BCrypt cho khách hàng để khách copy paste vào form Login! Tại sao làm như vậy User không thể login được?**
- **Giải thích**: 
Hàm `.matches(rawPassword, encodedPassword)` của Spring Security làm nhiệm vụ: Lấy `rawPassword` (cái User gõ trên web) đem đi băm theo cấu hình (Salt + Cost) trích xuất từ `encodedPassword` (đọc trong DB). 
- Nếu Dev gửi Hash qua mail, User gõ cái mã Hash đó vào Form.
- Spring sẽ tưởng cái Hash đó là Pass thô. Nó lại mang cái Hash đó đi BĂM THÊM 1 LẦN NỮA. (Thành Hash của Hash). Đương nhiên kết quả sẽ không bao giờ bằng cái Hash trong DB! 
- Cấm tuyệt đối việc lộ mã Hash ra ngoài. Phải gửi Pass thô cho khách (Nên là 1 đường link Reset Pass thay vì gửi mật khẩu).

---

## 6. References & Cross References
- **See Also**: [327-PBKDF2.md](327-PBKDF2.md), [330-Argon2.md](330-Argon2.md) (Thuật toán thay thế khi BCrypt bị giới hạn).
- **Concept**: Adaptive Hashing, Cost Factor, Memory-hard function, Blowfish.
