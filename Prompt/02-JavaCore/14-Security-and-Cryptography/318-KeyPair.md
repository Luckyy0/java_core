```yaml
Difficulty: Medium
Prerequisites:
  - 315-Asymmetric-Encryption
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: Medium
Production Importance: High (Rất hay dùng để nạp key từ file .pem khi liên kết ngân hàng)
Java Version:
  - All versions
```

# 318 - Trích Xuất Và Lưu Trữ Khóa (KeyPair & KeyFactory) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 316, chúng ta đã dùng `KeyPairGenerator` để sinh ra Cặp khóa ngay trên RAM và dùng trực tiếp. 
Nhưng trong thực tế, Server khởi động lại là mất RAM! Bạn PHẢI LƯU Cặp khóa đó xuống ổ cứng (File `.pem`, `.key`, `.pub`), rồi từ File đó nạp ngược lại vào Java.

Java cung cấp bộ định dạng tiêu chuẩn quốc tế:
- **X.509** để lưu trữ Public Key.
- **PKCS#8** để lưu trữ Private Key.

Kết thúc bài học, bạn sẽ biết cách trích xuất (Export) đối tượng `PublicKey`, `PrivateKey` ra mảng byte, chuyển thành file văn bản PEM, và cách dùng động cơ `KeyFactory` để đọc ngược file văn bản đó trở lại thành đối tượng Java.

---

## 2. Các Lớp Vỏ Interface Của Chìa Khóa

Mọi chìa khóa trong Java đều implement interface siêu cấp `java.security.Key`. Nó có 3 hàm quan trọng nhất:
- `getAlgorithm()`: Trả về tên thuật toán (Ví dụ "RSA", "EC").
- `getFormat()`: Trả về định dạng xuất xưởng (Thường là "X.509" hoặc "PKCS#8").
- **`getEncoded()`: Trả về mảng `byte[]` chứa nội dung thực sự của chiếc khóa. ĐÂY LÀ HÀM QUAN TRỌNG NHẤT ĐỂ LƯU KHÓA RA FILE.**

Gói `java.security` cung cấp 2 interface con là `PublicKey` và `PrivateKey`.
Đối tượng `KeyPair` đơn giản chỉ là một cái giỏ chứa 2 đối tượng con này.

---

## 3. Thực Hành 1: Xuất Khóa Ra File Định Dạng PEM

PEM (Privacy-Enhanced Mail) là định dạng phổ biến nhất thế giới (Base64 kẹp giữa 2 dòng Header và Footer).

```java
import java.io.FileOutputStream;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.util.Base64;

public class KeyExporter {
    public static void main(String[] args) throws Exception {
        // 1. Sinh khóa RSA
        KeyPairGenerator kg = KeyPairGenerator.getInstance("RSA");
        kg.initialize(2048);
        KeyPair pair = kg.generateKeyPair();

        // 2. Trích xuất Public Key (X.509 format)
        byte[] pubBytes = pair.getPublic().getEncoded();
        String pubBase64 = Base64.getEncoder().encodeToString(pubBytes);
        
        String pemPublic = "-----BEGIN PUBLIC KEY-----\n" + 
                           pubBase64.replaceAll("(.{64})", "$1\n") + // Ngắt dòng mỗi 64 ký tự chuẩn PEM
                           "\n-----END PUBLIC KEY-----\n";
        
        // 3. Trích xuất Private Key (PKCS#8 format)
        byte[] privBytes = pair.getPrivate().getEncoded();
        String privBase64 = Base64.getEncoder().encodeToString(privBytes);
        
        String pemPrivate = "-----BEGIN PRIVATE KEY-----\n" + 
                            privBase64.replaceAll("(.{64})", "$1\n") +
                            "\n-----END PRIVATE KEY-----\n";

        // Ghi ra file
        try (FileOutputStream fos1 = new FileOutputStream("public.pem");
             FileOutputStream fos2 = new FileOutputStream("private.pem")) {
            fos1.write(pemPublic.getBytes());
            fos2.write(pemPrivate.getBytes());
        }
        System.out.println("Đã xuất 2 file .pem thành công!");
    }
}
```

---

## 4. Thực Hành 2: Nạp Lại Khóa Bằng KeyFactory

Giả sử đối tác ngân hàng đưa cho bạn 1 cái file `bank_public.pem`. Bạn cần gọi API vào lấy cái file đó đọc lên thành đối tượng `PublicKey` của Java để mã hóa mật khẩu gửi cho họ.
Bạn sẽ dùng cỗ máy `KeyFactory`.

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.KeyFactory;
import java.security.PrivateKey;
import java.security.PublicKey;
import java.security.spec.PKCS8EncodedKeySpec;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;

public class KeyImporter {
    public static void main(String[] args) throws Exception {
        // --- 1. NẠP PUBLIC KEY ---
        // Đọc nội dung file
        String pubContent = Files.readString(Path.of("public.pem"));
        
        // Dọn dẹp Header, Footer và các dấu xuống dòng để chừa lại đúng Base64 tinh khiết
        pubContent = pubContent.replaceAll("-----BEGIN PUBLIC KEY-----", "")
                               .replaceAll("-----END PUBLIC KEY-----", "")
                               .replaceAll("\\s+", ""); // Xóa mọi khoảng trắng/xuống dòng
        
        byte[] pubBytes = Base64.getDecoder().decode(pubContent);
        
        // Tạo Bản thiết kế khóa Public (X509)
        X509EncodedKeySpec x509Spec = new X509EncodedKeySpec(pubBytes);
        
        // Chạy nhà máy RSA để ép khuôn
        KeyFactory kf = KeyFactory.getInstance("RSA");
        PublicKey publicKey = kf.generatePublic(x509Spec);
        System.out.println("Nạp Public Key thành công!");


        // --- 2. NẠP PRIVATE KEY (TƯƠNG TỰ) ---
        String privContent = Files.readString(Path.of("private.pem"));
        privContent = privContent.replaceAll("-----BEGIN PRIVATE KEY-----", "")
                                 .replaceAll("-----END PRIVATE KEY-----", "")
                                 .replaceAll("\\s+", "");
                                 
        byte[] privBytes = Base64.getDecoder().decode(privContent);
        
        // BẮT BUỘC DÙNG PKCS8 CHO PRIVATE KEY
        PKCS8EncodedKeySpec pkcs8Spec = new PKCS8EncodedKeySpec(privBytes);
        PrivateKey privateKey = kf.generatePrivate(pkcs8Spec);
        System.out.println("Nạp Private Key thành công!");
    }
}
```

---

## 5. Interview Questions

**1. [Thực hành] Tại sao khi dùng `KeyFactory` để đọc Private Key, ta bắt buộc phải bọc mảng byte qua class `PKCS8EncodedKeySpec` mà không thể truyền trực tiếp mảng byte vào hàm?**
- **Giải thích**: Gói mật mã JCA (Java Cryptography Architecture) được thiết kế cực kì nghiêm ngặt về Định dạng (Format).
Mảng byte thô không tự mô tả bản thân nó. Java không biết mảng byte đó là RSA, ECC, hay DSA. Java cũng không biết nó là khóa trần trụi hay khóa có bọc thêm thông tin metadata.
Class `PKCS8EncodedKeySpec` (Đối với Private Key) và `X509EncodedKeySpec` (Đối với Public Key) có nhiệm vụ "Phiên dịch" và bóc tách các thông tin Metadata (Ví dụ: Khóa này dài bao nhiêu bit, thuộc thuật toán gì) theo đúng tiêu chuẩn Quốc tế, từ đó cung cấp Bản thiết kế chuẩn chỉ cho `KeyFactory` đúc thành Đối tượng Java. Nếu truyền mảng byte trần, Java sẽ văng Exception ngay lập tức vì không hiểu cấu trúc.

**2. [Bảo Mật] File `private.pem` trích xuất như Thực Hành 1 có an toàn để chia sẻ qua USB cho đồng nghiệp không?**
- **Giải thích**: KHÔNG! 
Định dạng PKCS#8 có 2 dạng: Unencrypted (Không mã hóa) và Encrypted (Có mã hóa). 
Đoạn code trên đang xuất ra dạng Unencrypted. Tức là ai có cái USB đó mở file `.pem` ra là nắm trọn Private Key của hệ thống (Rất nguy hiểm).
Để bảo mật, trước khi xuất Private Key, người ta thường dùng một thuật toán mã hóa đối xứng (Ví dụ AES kết hợp mật khẩu "123456" của SysAdmin) để mã hóa cái Private Key đó, tạo ra file Encrypted PKCS#8. (Đó là lúc Dòng Header sẽ đổi thành `-----BEGIN ENCRYPTED PRIVATE KEY-----`). Đồng nghiệp cầm file đó phải biết mật khẩu mới nạp vào hệ thống được.
Tuy nhiên, cách tốt nhất vẫn là lưu Private Key vào một file Két sắt `KeyStore` `.p12` (Như đã học ở Bài 305).

---

## 6. References & Cross References
- **See Also**: [316-RSA.md](316-RSA.md), [305-KeyStore.md](../13-Java-Networking/305-KeyStore.md).
- **Concept**: X.509, PKCS#8, PEM format, KeyFactory.
