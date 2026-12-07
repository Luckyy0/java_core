```yaml
Difficulty: Hard
Prerequisites:
  - 317-ECC
  - 315-Asymmetric-Encryption
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Hiểu luồng dữ liệu)
Interview Frequency: Medium
Production Importance: Extreme (Lõi của TLS 1.3 và Forward Secrecy)
Java Version:
  - All versions
```

# 320 - Phép Màu Diffie-Hellman (KeyAgreement) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong Bài 315, để Client và Server có chung mật khẩu AES (Shared Secret), Client phải lấy Public Key của Server, mã hóa mật khẩu AES đó rồi ném qua mạng. 
Cách làm này có một nhược điểm chết người gọi là "Mất bảo mật chuyển tiếp" (Lack of Forward Secrecy): Nếu 5 năm sau Hacker ăn cắp được Private Key của Server, toàn bộ dữ liệu 5 năm trước sẽ bị giải mã sạch!

Giải pháp vĩ đại nhất của nhân loại cho bài toán này là **Thuật toán trao đổi khóa Diffie-Hellman (DH)**.
Thay vì Gửi cái mật khẩu AES qua mạng (Dù đã được mã hóa), DH cho phép 2 bên tự TRỘN các con số ngẫu nhiên lại với nhau, và PHÉP MÀU TOÁN HỌC sẽ giúp cả 2 bên (Dù ở cách xa nửa vòng trái đất) ĐỀU TỰ TÍNH RA ĐƯỢC CHUNG 1 CÁI MẬT KHẨU AES Y HỆT NHAU mà không hề phải gửi mật khẩu đó qua mạng!

Kết thúc bài học, bạn sẽ hiểu cơ chế hoạt động của `javax.crypto.KeyAgreement` trong Java - trái tim của chuẩn TLS 1.3 hiện đại.

---

## 2. Nghệ Thuật Trộn Màu (Nguyên Lý Diffie-Hellman)

Hãy tưởng tượng Toán học của Diffie-Hellman giống như việc trộn các thùng sơn màu:

1. **Khởi điểm chung (Public):** Alice (Client) và Bob (Server) cùng thống nhất một **Màu sơn nền (Vàng)**. Mọi người (kể cả Hacker) đều biết màu Vàng này.
2. **Khóa bí mật (Private):** 
   - Alice tự chọn một màu bí mật: **Màu Đỏ**.
   - Bob tự chọn một màu bí mật: **Màu Xanh lơ**.
3. **Pha trộn lần 1 (Public Key):**
   - Alice trộn Màu Vàng + Màu Đỏ = **Màu Cam**.
   - Bob trộn Màu Vàng + Màu Xanh lơ = **Màu Xanh lá cây**.
4. **Trao đổi qua mạng:** Alice ném Thùng sơn Cam cho Bob. Bob ném Thùng sơn Xanh lá cho Alice. (Hacker bắt được 2 thùng này, nhưng khoa học chứng minh việc tách màu sơn đã trộn ra lại các màu gốc là KHÔNG THỂ - Hàm cửa sập).
5. **Pha trộn lần 2 (Ra mật khẩu chung):**
   - Alice lấy Thùng sơn Xanh lá (của Bob) trộn với màu Đỏ bí mật của mình => Ra **Màu Nâu đất**.
   - Bob lấy Thùng sơn Cam (của Alice) trộn với màu Xanh lơ bí mật của mình => Ra **Màu Nâu đất**.

**KẾT QUẢ:** Cả Alice và Bob đều cầm trên tay thùng sơn MÀU NÂU ĐẤT giống hệt nhau! Họ lấy màu Nâu đất đó làm Chìa khóa AES để bắt đầu chat với nhau. Hacker đứng giữa chỉ có Màu Vàng, Màu Cam, Màu Xanh lá, không bao giờ có thể tự trộn ra Màu Nâu đất được!

---

## 3. Thực Hành Bằng Code Java (ECDH)

Thuật toán Diffie-Hellman hiện đại thường dùng kết hợp với Đường cong Elliptic (Bài 317) để có tốc độ siêu phàm, gọi là **ECDH (Elliptic-Curve Diffie-Hellman)**.

Java sử dụng cỗ máy `javax.crypto.KeyAgreement` để thực hiện phép trộn sơn (Pha trộn lần 2).

```java
import javax.crypto.KeyAgreement;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.spec.ECGenParameterSpec;
import java.util.HexFormat;

public class DiffieHellmanDemo {
    public static void main(String[] args) throws Exception {
        // --- CHUẨN BỊ --- (Thống nhất màu nền Vàng: Đường cong secp256r1)
        KeyPairGenerator kg = KeyPairGenerator.getInstance("EC");
        kg.initialize(new ECGenParameterSpec("secp256r1"));
        
        // 1. Alice tạo cặp khóa (Màu Đỏ bí mật + Màu Cam công khai)
        KeyPair alicePair = kg.generateKeyPair();
        
        // 2. Bob tạo cặp khóa (Màu Xanh lơ bí mật + Màu Xanh lá công khai)
        KeyPair bobPair = kg.generateKeyPair();

        // -----------------------------------------------------------------
        // GIAO DỊCH QUA MẠNG: Alice ném Public Key cho Bob, và ngược lại.
        // (Bỏ qua bước giả lập truyền mạng)
        // -----------------------------------------------------------------

        // 3. ALICE TÍNH TOÁN MẬT KHẨU AES (Pha trộn lần 2)
        KeyAgreement aliceMixer = KeyAgreement.getInstance("ECDH");
        aliceMixer.init(alicePair.getPrivate());       // Bỏ màu Đỏ của Alice vào máy
        aliceMixer.doPhase(bobPair.getPublic(), true); // Bỏ màu Xanh lá của Bob vào trộn
        byte[] aliceSharedSecret = aliceMixer.generateSecret(); // Bấm nút lấy MÀU NÂU ĐẤT

        // 4. BOB TÍNH TOÁN MẬT KHẨU AES (Pha trộn lần 2)
        KeyAgreement bobMixer = KeyAgreement.getInstance("ECDH");
        bobMixer.init(bobPair.getPrivate());           // Bỏ màu Xanh lơ của Bob vào máy
        bobMixer.doPhase(alicePair.getPublic(), true); // Bỏ màu Cam của Alice vào trộn
        byte[] bobSharedSecret = bobMixer.generateSecret();     // Bấm nút lấy MÀU NÂU ĐẤT

        // 5. KIỂM TRA PHÉP MÀU:
        String aliceHex = HexFormat.of().formatHex(aliceSharedSecret);
        String bobHex = HexFormat.of().formatHex(bobSharedSecret);
        
        System.out.println("Alice's Secret: " + aliceHex);
        System.out.println("Bob's Secret:   " + bobHex);
        System.out.println("=> Khớp nhau 100%? " + aliceHex.equals(bobHex));
        
        // Cả 2 đều có được chuỗi 32 Bytes y hệt nhau. 
        // Từ bây giờ, họ lấy chuỗi này làm khóa AES-256 để mã hóa dữ liệu tốc độ cao!
    }
}
```

---

## 4. Interview Questions

**1. [Kiến Trúc] Trong thuật toán ECDHE (chữ E cuối viết tắt của Ephemeral - Phù du), Khóa bí mật (Màu Đỏ và Màu Xanh lơ) tồn tại trong bao lâu? Tại sao nó giải quyết được lỗ hổng "Mất bảo mật chuyển tiếp" của RSA (Forward Secrecy)?**
- **Giải thích**: 
Chữ **E (Ephemeral)** có nghĩa là Tạm thời / Phù du. 
Mỗi khi có một Khách hàng mới truy cập web, Server Bob sẽ chạy lệnh `generateKeyPair()` để rặn ra 1 cái Màu Xanh lơ (Private Key) MỚI TOANH để dùng cho riêng giao dịch này. 
Sau khi tính ra được Màu Nâu Đất (Mật khẩu AES), Server Bob **XÓA NGAY LẬP TỨC VÀ VĨNH VIỄN** cái Màu Xanh lơ đó khỏi RAM.
Nếu 5 năm sau Hacker tấn công Server, Hacker cũng không thể nào bới thùng rác tìm lại được cái Màu Xanh lơ đã bị xóa từ 5 năm trước. Do đó, Hacker không bao giờ có thể tự trộn lại ra Màu Nâu Đất, toàn bộ dữ liệu 5 năm trước được bảo mật tuyệt đối! (Đây là tính chất cốt lõi bắt buộc của TLS 1.3).

**2. [Bảo Mật] Nếu Diffie-Hellman thần thánh như vậy, tại sao Server không dùng nó cho mọi thứ mà vẫn phải mua Chứng chỉ SSL (RSA/ECDSA) làm gì?**
- **Giải thích**: 
Diffie-Hellman bị một điểm mù chết người: Nó **KHÔNG CHỨNG MINH ĐƯỢC DANH TÍNH**.
Khi Alice nhận được Thùng sơn Xanh lá, Alice không thể biết thùng sơn đó là do Bob ném, hay là do Hacker giả danh Bob ném! (Lỗi Man-in-the-Middle).
Vì vậy, Bob bắt buộc phải có Chứng chỉ SSL (Public Key + Chữ ký của CA). Trước khi ném Thùng sơn Xanh lá, Bob phải dùng Private Key gốc của mình KÝ TÊN VÀO Thùng sơn Xanh lá đó (Digital Signature - Bài 319). Alice nhận được, dùng Public Key trong chứng chỉ kiểm tra Chữ ký, thấy đúng chữ ký của Bob thì mới an tâm lấy Thùng sơn đó đi pha trộn.

---

## 5. References & Cross References
- **See Also**: [303-SSL-TLS.md](../13-Java-Networking/303-SSL-TLS.md) (TLS Handshake), [319-Digital-Signature.md](319-Digital-Signature.md).
- **Concept**: Diffie-Hellman (DH), ECDHE, Perfect Forward Secrecy.
