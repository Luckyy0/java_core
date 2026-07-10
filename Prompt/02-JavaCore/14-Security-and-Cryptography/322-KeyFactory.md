```yaml
Difficulty: Medium
Prerequisites:
  - 321-KeyGenerator
  - 318-KeyPair
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Low
Production Importance: High (Chuyển đổi mật khẩu của User thành Khóa AES)
Java Version:
  - All versions
```

# 322 - Nhà Máy Đúc Khóa (SecretKeyFactory) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 318, chúng ta đã dùng `KeyFactory` để đọc mảng byte thô từ file `.pem` và đúc nó thành đối tượng `PublicKey` (Bất đối xứng).
Vậy đối với **Mã hóa Đối xứng (AES/DES)**, làm sao để nặn một mảng byte hoặc một chuỗi String thành chiếc khóa `SecretKey`? 

Java cung cấp `SecretKeyFactory` dành riêng cho Mã hóa đối xứng.
Đặc biệt, kết thúc bài học này, bạn sẽ học được kỹ thuật **PBE (Password-Based Encryption)**: Bí quyết để biến chuỗi mật khẩu cùi bắp `"123456"` của người dùng thành một chiếc khóa AES 256-bits đạt chuẩn bảo mật quân sự bằng thuật toán PBKDF2!

---

## 2. PBE (Mã Hóa Dựa Trên Mật Khẩu)

Như đã nói ở Bài 321, khóa AES bắt buộc phải là mảng byte ngẫu nhiên (Entropy cao). Nhưng con người không thể nhớ được chuỗi "Xv2yT+...". Con người chỉ nhớ được mật khẩu dạng Text như `"ToiYeuVietNam"`.

Làm sao để dùng `"ToiYeuVietNam"` làm khóa AES?
Cách sai lầm: Lấy `.getBytes()` của chuỗi đó nhét thẳng vào làm khóa. (Hacker sẽ bẻ khóa dễ dàng bằng Dictionary Attack).

**Cách chuẩn xác (PBE - PBKDF2):**
1. Lấy mật khẩu `"ToiYeuVietNam"`.
2. Trộn thêm 1 chút "Muối" (Salt - Một chuỗi ngẫu nhiên lưu trong DB).
3. Cho hỗn hợp Mật khẩu + Muối vào một cỗ máy Băm liên tục **65,536 lần** (Để câu giờ, làm chậm quá trình bẻ khóa của CPU).
4. Kết quả nhả ra mảng 32 bytes cực kỳ nhiễu loạn. Mảng 32 bytes này đủ tiêu chuẩn an toàn để làm chìa khóa AES-256!

Kỹ thuật này gọi là **PBKDF2 (Password-Based Key Derivation Function 2)**. (Sẽ học sâu hơn ở Bài 327).

---

## 3. Thực Hành: Biến Mật Khẩu Thành Khóa AES

Đây là đoạn code MẪU MỰC để ép chuỗi mật khẩu yếu thành Khóa AES bằng `SecretKeyFactory`.

```java
import javax.crypto.SecretKey;
import javax.crypto.SecretKeyFactory;
import javax.crypto.spec.PBEKeySpec;
import javax.crypto.spec.SecretKeySpec;
import java.security.spec.KeySpec;
import java.util.Base64;

public class SecretKeyFactoryDemo {
    public static void main(String[] args) throws Exception {
        
        // 1. Dữ liệu từ người dùng
        String userPassword = "ToiYeuVietNam";
        byte[] salt = "MuoiNgauNhien123".getBytes(); // Thực tế phải Random
        
        // 2. Tạo Bản thiết kế khóa (PBEKeySpec)
        // Tham số: Mật khẩu, Muối, Số vòng lặp băm (Iteration), Độ dài khóa (256 bits)
        KeySpec spec = new PBEKeySpec(userPassword.toCharArray(), salt, 65536, 256);
        
        // 3. Khởi tạo Nhà máy SecretKeyFactory với thuật toán PBKDF2 (Tẩm SHA-256)
        SecretKeyFactory factory = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256");
        
        // 4. Nhấn nút đúc khóa! (Nó sẽ chạy băm 65,536 lần mất khoảng vài chục mili-giây)
        SecretKey tmpKey = factory.generateSecret(spec);
        
        // 5. Lúc này tmpKey vẫn chưa phải là AES. Nó chỉ là 1 mảng byte 256 bits.
        // Ta bọc nó lại thành Bản thiết kế chuẩn AES (SecretKeySpec)
        SecretKey secretKey = new SecretKeySpec(tmpKey.getEncoded(), "AES");
        
        // Hoàn thành! secretKey bây giờ đã đủ chuẩn để truyền vào Cipher.init()
        System.out.println("Khóa AES siêu bảo mật: " + 
                Base64.getEncoder().encodeToString(secretKey.getEncoded()));
    }
}
```

---

## 4. Interview Questions

**1. [Kiến Trúc] Phân biệt sự khác nhau giữa `KeyGenerator` và `SecretKeyFactory`? Tại sao không gộp 2 cái làm 1?**
- **Giải thích**: 
  - **`KeyGenerator`**: Giống như thợ rèn **tạo ra một chiếc chìa khóa mới toanh từ không khí**. Bạn không cung cấp bất kỳ nguyên liệu nào cho nó ngoài độ dài (Ví dụ 256-bits). Nó dùng hàm Random của HĐH để tự đẻ ra khóa mới. Dùng khi khởi tạo hệ thống.
  - **`SecretKeyFactory`**: Giống như thợ đúc khóa từ khuôn mẫu có sẵn. Bạn BẮT BUỘC phải cung cấp nguyên liệu đầu vào cho nó (Thông qua interface `KeySpec` như `PBEKeySpec` hoặc `DESKeySpec`). Nó chỉ làm nhiệm vụ Phiên dịch / Trộn nguyên liệu của bạn thành chiếc chìa khóa theo chuẩn. Dùng khi bạn đã có Mật khẩu (Password) hoặc file Byte và muốn nạp lại vào ứng dụng.

**2. [Bảo Mật] Tại sao khi thiết kế form tạo Mật khẩu, Java bắt dùng `char[]` (Trong `PBEKeySpec(char[] password)`) mà không dùng `String` cho tiện?**
- **Giải thích**: Đây là quy tắc bất di bất dịch trong lập trình bảo mật bộ nhớ. 
Trong Java, `String` là **Bất biến (Immutable)**. Nếu bạn lưu mật khẩu vào `String`, nó sẽ nằm chết trong vùng nhớ String Pool. Kể cả khi hàm chạy xong, cái mật khẩu đó VẪN NẰM ĐÓ trên RAM chờ bộ dọn rác (Garbage Collector) tới dọn. Nếu Hacker dump bộ nhớ RAM (Memory Dump) của Server lúc đó, hắn sẽ dễ dàng scan ra chuỗi mật khẩu.
Trái lại, `char[]` là **Biến đổi được (Mutable)**. Lập trình viên có thể (và BẮT BUỘC) phải gọi lệnh `Arrays.fill(passwordArray, '\0')` để XÓA SẠCH mật khẩu khỏi RAM ngay sau khi dùng xong (trước khi GC kịp chạy). Điều này giúp thu hẹp thời gian mật khẩu tồn tại trên RAM xuống vài mili-giây, chống Dump RAM hiệu quả.

---

## 5. References & Cross References
- **See Also**: [321-KeyGenerator.md](321-KeyGenerator.md), [327-PBKDF2.md](327-PBKDF2.md) (Chi tiết về hàm băm mật khẩu).
- **Concept**: PBKDF2, PBE (Password-Based Encryption), String Immutability Security Risk.
