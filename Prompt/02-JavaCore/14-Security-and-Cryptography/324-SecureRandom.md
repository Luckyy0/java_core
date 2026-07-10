```yaml
Difficulty: Easy
Prerequisites:
  - 308-Java-Security-Architecture
Estimated Reading Time: 10 min
Estimated Practice Time: 5 min
Interview Frequency: Medium (Hay hỏi phân biệt Random và SecureRandom)
Production Importance: High (Chống bẻ khóa Session ID và OTP)
Java Version:
  - All versions
```

# 324 - Đỉnh Cao Của Sự Hỗn Loạn (SecureRandom) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong lập trình bình thường, khi muốn quay xổ số, bạn dùng `java.util.Random` hoặc `Math.random()`.
Nhưng trong Mật mã học, nếu bạn dùng `java.util.Random` để sinh ra Mã OTP, Session ID, hay Chìa khóa AES, thì hệ thống của bạn coi như MỞ TOANG CỬA cho Hacker vào.

Vì sao lại như vậy? Tại sao máy tính (một cỗ máy lô-gic tuyệt đối) lại không thể tự sinh ra một con số ngẫu nhiên thực sự?
Kết thúc bài học, bạn sẽ hiểu bản chất Giả ngẫu nhiên (PRNG), khái niệm Entropy, và cách `java.security.SecureRandom` thu thập sự hỗn loạn từ vũ trụ vật lý để bảo vệ hệ thống.

---

## 2. Lỗ Hổng Của java.util.Random (PRNG)

Máy tính không biết đổ xúc xắc. Nó chỉ biết tính toán theo công thức.
Class `java.util.Random` sử dụng một công thức toán học gọi là LCG (Linear Congruential Generator). 
Công thức này cần một Hạt giống (Seed) ban đầu. Nó thường lấy "Thời gian hiện tại của máy tính tính bằng mili-giây" làm Seed.

**Tại sao Hacker thích điều này?**
Ví dụ: Lúc 12:00:00, hệ thống của bạn dùng `Random` sinh ra một mã OTP gửi cho người dùng. 
Hacker đứng ngoài chỉ cần:
- Khởi tạo một đối tượng `Random` trên máy của Hacker.
- Mớm cho nó cái Seed bằng đúng thời gian 12:00:00.
- Lập tức, đối tượng Random trên máy Hacker sẽ sinh ra mã OTP **GIỐNG HỆT 100%** mã OTP trên Server của bạn!

Sự "ngẫu nhiên" này thực chất là có thể đoán trước được (Predictable). Trong mật mã học, nó gọi là PRNG (Pseudo-Random Number Generator - Sinh số GIẢ ngẫu nhiên). Tuyệt đối cấm dùng trong bảo mật.

---

## 3. SecureRandom Chống Lại Hacker Thế Nào? (CSPRNG)

Để chống lại việc đoán Seed, giới khoa học chế ra CSPRNG (Cryptographically Secure Pseudo-Random Number Generator). Ở Java nó chính là `SecureRandom`.

Nó không lấy Thời gian làm Seed nữa. Nó lấy **Entropy (Sự hỗn loạn vật lý)**.
Máy tính sẽ âm thầm thu thập các sự kiện vật lý KHÔNG THỂ ĐOÁN TRƯỚC được:
- Khoảng cách thời gian tính bằng nano-giây giữa 2 lần bạn gõ phím.
- Dao động vi mô của nhiệt độ CPU.
- Vị trí tọa độ con trỏ chuột.
- Xung nhiễu điện từ của quạt tản nhiệt.

Toàn bộ sự hỗn loạn này được Hệ điều hành gom lại vào một cái hố đen tên là `/dev/random` (Trên Linux/Mac).
`SecureRandom` của Java sẽ thọc tay vào hố đen đó, lấy sự hỗn loạn này làm Hạt giống (Seed), rồi bơm qua thuật toán băm SHA-256 để sinh ra số ngẫu nhiên.
=> *Hacker dù có biết thuật toán cũng không thể nào đoán được con chuột của bạn vừa di chuyển bao nhiêu pixel để mà tính ra Seed!*

---

## 4. Thực Hành Tạo Số An Toàn

Cách sử dụng `SecureRandom` giống hệt `Random`, chỉ khác ở tốc độ (Nó chậm hơn khá nhiều vì thuật toán băm nặng).

```java
import java.security.SecureRandom;
import java.util.Base64;

public class SecureRandomDemo {
    public static void main(String[] args) {
        // 1. Khởi tạo (Java tự động chọn thuật toán an toàn nhất của HĐH)
        SecureRandom secureRandom = new SecureRandom();
        
        // --- ỨNG DỤNG 1: TẠO MÃ OTP 6 SỐ ---
        // Chống Hacker đoán được mã OTP tiếp theo
        int otp = secureRandom.nextInt(900000) + 100000;
        System.out.println("Mã OTP an toàn: " + otp);

        // --- ỨNG DỤNG 2: TẠO SESSION ID HOẶC TOKEN 32 BYTES ---
        // Giống cơ chế sinh Session Cookie của Tomcat
        byte[] tokenBytes = new byte[32];
        secureRandom.nextBytes(tokenBytes);
        String token = Base64.getUrlEncoder().withoutPadding().encodeToString(tokenBytes);
        System.out.println("Session Token an toàn: " + token);
    }
}
```

---

## 5. Interview Questions

**1. [Vận Hành] Trên hệ điều hành Linux, sự khác biệt giữa `/dev/random` và `/dev/urandom` là gì? Khi chạy Java Server trên Docker (Alpine/Ubuntu), tại sao người ta khuyên nên cấu hình Java trỏ vào `/dev/urandom`?**
- **Giải thích**:
  - `/dev/random`: Khắt khe tuyệt đối. Nếu hệ thống chưa thu thập đủ sự hỗn loạn vật lý (Entropy pool bị cạn), nó sẽ **BLOCK (Chặn cứng)** luồng gọi hàm, bắt chương trình Java phải Treo chờ đợi cho đến khi có đủ Entropy. Điều này cực kỳ chí mạng trên các máy chủ Ảo (VPS/Docker) vì trên đó không có chuột, không có bàn phím vật lý để tạo ra sự hỗn loạn -> Java treo vài phút mới khởi động xong Tomcat.
  - `/dev/urandom` (Unblocked Random): Nhẹ nhàng hơn. Nếu Entropy cạn, thay vì Block, nó sẽ dùng thuật toán toán học để tự xào nấu lại lượng Entropy cũ nhằm nhả số ngẫu nhiên ra ngay lập tức (Không bao giờ Treo). Về mặt lý thuyết nó kém an toàn hơn `/dev/random` một chút xíu, nhưng trong thực tế Công nghiệp (Kể cả chuẩn của NIST), `/dev/urandom` vẫn BẢO MẬT TUYỆT ĐỐI và là Best Practice để tránh sập Server. Cấu hình cờ JVM: `-Djava.security.egd=file:/dev/./urandom`.

**2. [Bảo Mật] Nếu tôi lấy đối tượng `java.util.Random` và gọi hàm `setSeed(new SecureRandom().nextLong())` để tẩm cho nó một cái Seed siêu an toàn. Vậy sau đó tôi dùng đối tượng Random này để sinh mã OTP thì có an toàn trước Hacker không?**
- **Giải thích**: HOÀN TOÀN KHÔNG! 
Mặc dù bạn dùng Seed an toàn, nhưng thuật toán sinh số tiếp theo của `java.util.Random` vẫn là thuật toán LCG yếu kém. 
Nếu Hacker thu thập được 2 hoặc 3 mã OTP liên tiếp sinh ra từ đối tượng `Random` đó, hắn có thể giải phương trình LCG ngược lại để Dò ra được cái Seed bí mật, và từ đó tính tiếp được toàn bộ các mã OTP trong tương lai. Do đó, cấm dùng `java.util.Random` cho bảo mật dưới mọi hình thức, bất chấp Seed là gì.

---

## 6. References & Cross References
- **See Also**: [313-AES.md](313-AES.md) (Sinh IV ngẫu nhiên), [321-KeyGenerator.md](321-KeyGenerator.md) (Rò rỉ Entropy).
- **Concept**: CSPRNG, Entropy, `/dev/urandom`.
