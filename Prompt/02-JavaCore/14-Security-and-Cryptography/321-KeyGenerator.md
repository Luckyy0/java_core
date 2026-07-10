```yaml
Difficulty: Easy
Prerequisites:
  - 313-AES
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Low
Production Importance: High (Chống lại thói quen fix cứng mật khẩu của sinh viên)
Java Version:
  - All versions
```

# 321 - Thợ Rèn Chìa Khóa Đối Xứng (KeyGenerator) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Khi thực hành mã hóa AES ở Bài 313, để cho dễ hiểu, chúng ta đã dùng một chuỗi String gõ phím được làm mật khẩu: `"DayLaMatKhau16By"`.
Cách làm đó trong môi trường Production (Thực tế) là một **LỖ HỔNG BẢO MẬT NGHIÊM TRỌNG**.
Mật khẩu gõ bằng bàn phím (String) thường chứa các ký tự ASCII (chỉ giới hạn từ a-z, 0-9), độ ngẫu nhiên vô cùng thấp, rất dễ bị Hacker tấn công bằng Từ điển (Dictionary Attack).

Khóa AES chuẩn mực phải là một mảng byte chứa các ký tự vỡ vụn vô nghĩa (Raw Bytes), được sinh ra từ các bộ tạo số ngẫu nhiên lượng tử (SecureRandom).
Để làm việc này, Java cung cấp cỗ máy `javax.crypto.KeyGenerator`.

Kết thúc bài học, bạn sẽ biết cách rèn ra một chiếc Khóa đối xứng (Symmetric Key) đạt chuẩn an ninh quốc gia.

---

## 2. Phân Biệt Các Nhà Máy Sản Xuất Khóa

Đừng nhầm lẫn 2 nhà máy sau:
- **`KeyPairGenerator` (Bài 316):** Sinh ra Cặp 2 khóa (Public + Private). Dùng cho thuật toán **Bất đối xứng** (RSA, ECC, DSA).
- **`KeyGenerator` (Bài này):** Sinh ra 1 khóa duy nhất (Secret Key). Dùng cho thuật toán **Đối xứng** (AES, DES, HMAC).

---

## 3. Thực Hành: Rèn Khóa AES-256 Siêu Bảo Mật

```java
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import java.security.NoSuchAlgorithmException;
import java.util.Base64;

public class SymmetricKeyGenDemo {
    public static void main(String[] args) {
        try {
            // 1. Khởi tạo nhà máy rèn khóa cho thuật toán AES
            KeyGenerator keyGen = KeyGenerator.getInstance("AES");

            // 2. Chỉ định kích thước khóa (128, 192 hoặc 256 bits)
            // LƯU Ý: Không cần truyền thêm SecureRandom, Java mặc định lấy cái xịn nhất của HĐH.
            keyGen.init(256); 

            // 3. Rèn khóa! (Kết quả trả về chuẩn SecretKey thay vì mảng byte thô)
            SecretKey secretKey = keyGen.generateKey();

            // 4. In khóa ra màn hình dưới dạng Base64 để lưu vào file hoặc Database
            String keyBase64 = Base64.getEncoder().encodeToString(secretKey.getEncoded());
            
            System.out.println("Tên thuật toán: " + secretKey.getAlgorithm()); // "AES"
            System.out.println("Định dạng xuất xưởng: " + secretKey.getFormat()); // "RAW" (Byte thô)
            System.out.println("Khóa AES-256 (Base64): " + keyBase64);
            
            // Kết quả sẽ là một chuỗi vô nghĩa cực kỳ bảo mật: "Xv2yT+..."
            // Hãy copy chuỗi này dán vào file application.properties để làm mật khẩu gốc.

        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 4. Rèn Khóa Cho HMAC

Thuật toán HMAC (Bài 311) cũng là thuật toán Đối xứng. Thay vì dùng pass "123456", bạn cũng BẮT BUỘC phải dùng `KeyGenerator` để sinh ra Secret Key cho hệ thống phân phối JWT.

```java
KeyGenerator macKeyGen = KeyGenerator.getInstance("HmacSHA256");
// Khóa HMAC phải lớn hơn hoặc bằng kích thước của hàm băm (SHA256 = 256 bits)
macKeyGen.init(256);
SecretKey hmacKey = macKeyGen.generateKey();
```
*Ghi chú: Thư viện JWT hiện đại như `jjwt` thường giấu hàm này đi và cung cấp hàm gọi tắt: `Keys.secretKeyFor(SignatureAlgorithm.HS256)`.*

---

## 5. Interview Questions

**1. [Bảo Mật] Khi chạy ứng dụng Spring Boot trên Docker, đôi khi quá trình khởi động bị "Treo" (Hang) ở chính cái dòng lệnh `KeyGenerator.getInstance("AES").init(256)`. Nguyên nhân do đâu và cách khắc phục?**
- **Giải thích**: 
Bên dưới hàm `init()`, Java sử dụng `SecureRandom` để lấy tính ngẫu nhiên (Entropy) từ Hệ điều hành (thông qua file `/dev/random` trên Linux).
Tuy nhiên, `/dev/random` là một máy phát sinh ngẫu nhiên **chặn (Blocking)**. Nếu máy ảo Docker của bạn mới khởi động, nó chưa thu thập đủ "hỗn loạn" từ chuột, bàn phím và nhiệt độ CPU, thì `/dev/random` sẽ cạn kiệt Entropy và BẮT ỨNG DỤNG JAVA CHỜ ĐỢI (Treo) cho đến khi gom đủ sự kiện ngẫu nhiên.
**Cách fix:** Ép Java sử dụng `/dev/urandom` (Phiên bản Non-blocking). Bằng cách cấu hình tham số JVM khi chạy Docker: `-Djava.security.egd=file:/dev/./urandom`. Từ Java 8+ trở đi, vấn đề này thường đã được cấu hình mặc định khắc phục, nhưng thỉnh thoảng vẫn gặp trên các môi trường Linux tối giản siêu nhẹ (như Alpine).

**2. [Kiến Trúc] Nếu tôi rèn một chiếc khóa bằng `KeyGenerator`, tắt chương trình đi bật lại, liệu nó có sinh ra chiếc khóa y hệt để tôi giải mã file cũ không?**
- **Giải thích**: 
Hoàn toàn KHÔNG! `KeyGenerator` lấy sự ngẫu nhiên từ cấp độ Hệ Điều Hành, nên mỗi lần bạn gọi `generateKey()`, nó sẽ rèn ra một chiếc chìa khóa độc nhất vô nhị.
Do đó, sau khi sinh khóa xong lần đầu (Lúc thiết lập dự án), bạn BẮT BUỘC phải lưu nó lại (vào file Base64, vào KeyStore, hoặc HashiCorp Vault) để tái sử dụng.
Nếu bạn làm mất chiếc khóa này, bạn sẽ vĩnh viễn không bao giờ giải mã được cái file mà bạn vừa mã hóa, dù có gọi lại `KeyGenerator` 1 tỷ lần đi chăng nữa.

---

## 6. References & Cross References
- **See Also**: [313-AES.md](313-AES.md), [324-SecureRandom.md](324-SecureRandom.md).
- **Concept**: Entropy, Pseudo-Random Number Generator (PRNG), Symmetric Key.
