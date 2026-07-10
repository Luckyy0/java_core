```yaml
Difficulty: Medium
Prerequisites:
  - 315-Asymmetric-Encryption
  - 309-MessageDigest
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: High (Đặc biệt khi thiết kế hệ thống có Payment, Blockchain, hoặc License)
Production Importance: High
Java Version:
  - All versions
```

# 319 - Chữ Ký Điện Tử Đích Thực (Digital Signature) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử Tổng Giám Đốc muốn gửi một thông báo "Tăng lương toàn công ty" qua email. Làm sao để nhân viên biết 100% email đó là do Sếp gửi chứ không phải do thằng thực tập sinh Hack email của sếp?

Lời giải là: **Chữ ký số (Digital Signature)**.
Nó là sự kết hợp tinh hoa giữa Hàm Băm Một Chiều (Hash) và Mã Hóa Bất Đối Xứng (Asymmetric). Tính năng này quan trọng đến mức nó làm nền tảng pháp lý (Có giá trị tương đương chữ ký tay và con dấu đỏ) trong Luật Giao dịch điện tử của mọi quốc gia trên thế giới.

Kết thúc bài học, bạn sẽ hiểu cơ chế Ký - Xác minh của máy `java.security.Signature` và phân biệt nó với HMAC (Bài 311).

---

## 2. Bí Mật Dưới Lớp Vỏ "Chữ Ký"

Bản chất của Chữ ký số gồm 2 phần:
1. **Quá trình Ký (Sign):** Dành cho người gửi (Người cầm Private Key).
2. **Quá trình Xác minh (Verify):** Dành cho tất cả mọi người (Bằng Public Key).

**Cơ chế Ký (Sếp thực hiện):**
1. Sếp viết 1 văn bản PDF "Tăng lương 100%".
2. Hệ thống đem file PDF đó đi **Băm (SHA-256)**, ra được mã Hash: `abc123xxx`. (Để đảm bảo PDF không bị sửa đổi).
3. Hệ thống lấy mã Hash `abc123xxx` đó nhét vào máy mã hóa RSA, dùng **Private Key của Sếp** để KHÓA cái Hash đó lại. Cái đống bùng nhùng tạo ra được gọi là "Chữ ký số".
4. Sếp gửi file PDF đính kèm theo cái Chữ ký số cho toàn công ty.

**Cơ chế Xác minh (Nhân viên thực hiện):**
1. Nhân viên nhận file PDF, tự tay bỏ vào máy băm SHA-256, ra được Hash: `Hash_Mới`.
2. Nhân viên lấy cục Chữ ký số, dùng **Public Key của Sếp** chọc vào để mở khóa. 
3. *Sự kỳ diệu:* Nếu mở khóa thành công, nó sẽ lòi ra cái mã Hash ban đầu của Sếp: `Hash_Cũ`.
4. Nhân viên so sánh: Nếu `Hash_Mới == Hash_Cũ` -> 100% văn bản này do sếp viết (Vì chỉ có sếp mới có Private key khóa thành công cái Hash cũ kia) VÀ 100% nội dung chưa bị ai sửa 1 chữ nào (Vì sửa thì Hash mới sẽ bị lệch).

---

## 3. Thực Hành Ký Văn Bản Trong Java

Java đã đóng gói toàn bộ các bước (Băm + Mã hóa) vào 1 cỗ máy tiện dụng tên là `java.security.Signature`. Bạn chỉ việc nhét dữ liệu vào và bấm nút.

**Luật Tên Thuật Toán:** Thường ghép Tên Hàm Băm + Tên Hàm Mã Hóa. Ví dụ: `SHA256withRSA`, `SHA512withECDSA`.

```java
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.PrivateKey;
import java.security.PublicKey;
import java.security.Signature;
import java.util.Base64;

public class DigitalSignatureDemo {

    private static final String SIGN_ALGO = "SHA256withRSA";

    public static void main(String[] args) throws Exception {
        // --- CHUẨN BỊ --- (Tạo khóa)
        KeyPairGenerator kg = KeyPairGenerator.getInstance("RSA");
        kg.initialize(2048);
        KeyPair pair = kg.generateKeyPair();
        PublicKey sếpPublic = pair.getPublic();
        PrivateKey sếpPrivate = pair.getPrivate();

        String vanBan = "Quyết định tăng lương tháng 13 cho toàn bộ Dev.";

        // --- BƯỚC 1: SẾP KÝ VĂN BẢN (Ở trên Server của Sếp) ---
        Signature signer = Signature.getInstance(SIGN_ALGO);
        signer.initSign(sếpPrivate); // Cắm Private Key vào máy
        signer.update(vanBan.getBytes()); // Bỏ văn bản vào máy (Nó sẽ tự băm)
        
        byte[] chuKyBytes = signer.sign(); // Cạch! Đóng dấu
        String chuKyBase64 = Base64.getEncoder().encodeToString(chuKyBytes);
        System.out.println("Chữ ký điện tử sinh ra: \n" + chuKyBase64);


        // --- BƯỚC 2: NHÂN VIÊN XÁC MINH (Ở máy tính nhân viên) ---
        // (Nhân viên nhận được biến 'vanBan' và biến 'chuKyBase64')
        Signature verifier = Signature.getInstance(SIGN_ALGO);
        verifier.initVerify(sếpPublic); // Cắm Public Key của sếp vào máy
        verifier.update(vanBan.getBytes()); // Bỏ văn bản vừa nhận vào máy
        
        // Tiến hành so sánh đối chiếu chữ ký
        boolean hopLe = verifier.verify(Base64.getDecoder().decode(chuKyBase64));
        
        if (hopLe) {
            System.out.println("=> KẾT LUẬN: Đóng mộc Xanh! Văn bản chính chủ, không bị chỉnh sửa.");
        } else {
            System.out.println("=> KẾT LUẬN: CẢNH BÁO ĐỎ! Văn bản giả mạo hoặc chữ ký sai.");
        }
    }
}
```

---

## 4. Phân Biệt: Chữ Ký Số (RSA/ECDSA) VÀ Chữ Ký HMAC

Ở Bài 311, ta đã học HMAC (Tạo chữ ký Webhook). Bài này lại học Chữ Ký Số. Vậy chúng khác gì nhau?

| Đặc điểm | Chữ Ký HMAC (Symmetric) | Chữ Ký Số (Asymmetric - RSA/ECDSA) |
| :--- | :--- | :--- |
| **Bản chất khóa** | 1 Mật khẩu chung (Secret Key). | Cặp khóa (Public - Private). |
| **Quyền Ký (Sign)** | Cả Client và Server đều ký được (Vì xài chung pass). | CHỈ CÓ NGƯỜI GIỮ PRIVATE KEY mới ký được. |
| **Tính Chối Bỏ (Non-repudiation)**| **KHÔNG.** Nếu cãi nhau trước Tòa án, không ai chứng minh được văn bản là do Sếp viết hay do Sếp tự biên tự diễn (Vì Sếp và NV xài chung pass). | **CÓ.** Ra Tòa án, nếu giải mã thành công bằng Public Key của Sếp, Sếp KHÔNG THỂ CHỐI BỎ (Chắc chắn Sếp ký, vì chỉ 1 mình Sếp cầm Private Key). |
| **Tốc độ** | Cực nhanh. | Cực chậm. |
| **Ứng dụng** | Bắn API nội bộ, JWT Token, Webhook thanh toán. | Ký phần mềm cài đặt (APK/EXE), Ký Hóa đơn điện tử VAT, Smart Contract (Blockchain). |

---

## 5. Interview Questions

**1. [Kiến Trúc] Trong hệ thống License (Cấp phép phần mềm thương mại), khi user mua phần mềm, hệ thống sẽ cấp cho user 1 chuỗi mã (License Key) và lưu vào máy user. Phần mềm C Client làm sao xác minh License đó là hợp lệ mà không cần kết nối Internet?**
- **Giải thích**: 
Áp dụng Chữ ký số Asymmetric (RSA/ECC) là giải pháp tối ưu nhất cho bài toán Offline License.
- **Server:** Lấy Thông tin User (Email, Hạn dùng) -> Dùng **Private Key** ký lên đống thông tin đó tạo ra đoạn Hash. Gói cả "Thông tin User + Đoạn Hash" lại thành cái gọi là License File (.lic). Cấp file đó cho User.
- **Client App:** Trong mã nguồn cài đặt của phần mềm ở máy User, ta Hard-code (Nhét cứng) cái **Public Key** của công ty vào đó. Khi App khởi động Offline, nó đọc file `.lic`, lấy Public Key hardcode đó để `verify()`. Nếu thành công, nó mới cho chạy. Hacker rành rẽ có thể lấy được Public Key trong source code nhưng vì không có Private Key (Để ở Server Cty), Hacker vĩnh viễn không thể tự generate ra các file License giả mạo (Keygen) cho người khác dùng chùa được.

**2. [Mã Nguồn] Tại sao lớp `java.security.Signature` lại gộp luôn công đoạn "Băm (Hash)" và "Mã hóa khóa riêng (RSA)" vào làm một thao tác `signer.update()` rồi `signer.sign()`, mà không để Developer tự dùng `MessageDigest` băm xong rồi đẩy vào `Cipher.getInstance("RSA")`?**
- **Giải thích**: 
Về mặt lý thuyết Toán học, Chữ ký số đúng là Hash + Mã Hóa Private Key. (RSA TextBook).
Nhưng về chuẩn Công nghiệp (PKCS#1), Chữ ký số an toàn KHÔNG PHẢI CHỈ ĐƠN GIẢN LÀ mã hóa cái mã Hash. Trước khi mã hóa cái Hash đó, chuẩn quy định phải bọc cái Hash đó vào trong một cấu trúc ASN.1 DER (Ghi rõ Mã hash này là của thuật toán SHA-256 hay SHA-512) và nhồi thêm đệm Padding (PSS hoặc PKCS1-v1.5). 
Nếu để Dev tự nối chuỗi, 99% Dev sẽ làm sai tiêu chuẩn, dẫn đến Chữ ký sinh ra Java đọc được nhưng C# hoặc NodeJS không đọc được. Lớp `Signature` gộp chung lại để đảm bảo Bản byte sinh ra hoàn hảo và tuân thủ đúng định dạng quốc tế. (Giúp bạn cấu hình `SHA256withRSA` một cách an tâm tuyệt đối).

---

## 6. References & Cross References
- **See Also**: [316-RSA.md](316-RSA.md) (Toán học RSA), [311-HMAC.md](311-HMAC.md) (Chữ ký đối xứng).
- **Concept**: Non-repudiation (Chống chối bỏ), Digital Signature Algorithm, PKCS#1 v1.5.
