```yaml
Difficulty: Medium
Prerequisites:
  - 280-Java-Security-Basics
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: High (Câu hỏi kinh điển: Phân biệt Hashing và Encryption)
Production Importance: Extreme (Sai một ly, đi một hệ thống)
Java Version:
  - All versions
```

# 281 - Nghệ Thuật Mật Mã (Cryptography Basics) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Rất nhiều Lập trình viên nhầm lẫn tai hại giữa việc Encoding (Mã hóa biểu diễn), Hashing (Băm) và Encryption (Mã hóa bảo mật). Họ lưu Token bằng Base64 và nghĩ rằng hệ thống đã an toàn tuyệt đối!

Bài học này sẽ dọn dẹp lại mớ kiến thức hỗn độn đó. Kết thúc bài học, bạn sẽ phân biệt rõ 3 khái niệm trên, hiểu sự khác biệt giữa Mã hóa Đối xứng (Symmetric) và Bất đối xứng (Asymmetric), cùng cơ chế cốt lõi của Chữ ký điện tử (Digital Signature).

---

## 2. Encoding (Mã hóa biểu diễn) ≠ Encryption

**Encoding KHÔNG PHẢI LÀ BẢO MẬT.** Mục đích của nó chỉ là biến đổi Dữ liệu từ định dạng này sang định dạng khác để có thể truyền tải an toàn qua Mạng (Network) hoặc Hệ điều hành mà không bị hỏng (corrupt).

*Ví dụ:* URL Encoding (Biến dấu cách thành `%20`), **Base64**.
Base64 biến một file ảnh (nhị phân) thành một chuỗi chữ cái tiếng Anh (text) để nhúng vào thẻ HTML.
BẤT KỲ AI có chuỗi Base64 đều có thể đảo ngược nó lại thành file ảnh gốc ngay lập tức mà không cần Chìa khóa (Key). Lưu mật khẩu bằng Base64 là tự sát.

---

## 3. Hashing (Băm Dữ Liệu)

**Hashing là quy trình Một chiều (One-way).**
Đưa 1 cuốn sách 1000 trang vào hàm Băm (Ví dụ: SHA-256), nó sẽ nhả ra 1 chuỗi ngẫu nhiên dài chính xác 64 kí tự (Ví dụ: `e3b0c442...`). Đưa 1 chữ "A" vào, nó cũng nhả ra 64 kí tự.

*Đặc tính:*
1. Cùng 1 đầu vào, luôn ra cùng 1 mã Băm. Xay sinh tố quả dưa hấu sẽ ra cốc nước dưa hấu.
2. Thay đổi 1 dấu phẩy ở đầu vào, mã Băm đầu ra thay đổi HOÀN TOÀN (Hiệu ứng tuyết lở - Avalanche effect).
3. **KHÔNG THỂ ĐẢO NGƯỢC:** Bạn không thể dùng thuật toán nào để lắp ráp cốc nước sinh tố dưa hấu biến lại thành quả dưa hấu được.

*Ứng dụng:* 
- **Lưu mật khẩu:** Lưu mã băm của pass vào DB. Khi user gõ pass, băm cái pass đó ra và so sánh 2 mã băm.
- **Kiểm tra tính toàn vẹn (Checksum):** Khi tải game 10GB về máy, làm sao biết file tải về không bị lỗi thiếu Byte? Băm file đó ra, so sánh mã băm với trang chủ. (Thường dùng SHA-256).

---

## 4. Encryption (Mã Hóa Bảo Mật)

**Encryption là quy trình Hai chiều (Two-way).**
Nó giống như ổ khóa và chìa khóa. Bạn khóa (Encrypt) cái hộp lại bằng 1 ổ khóa, và bạn hoặc người khác có thể mở (Decrypt) nó ra NẾU CÓ CHÌA KHÓA (Key). Không có chìa khóa, không thể đọc được dữ liệu.

Có 2 trường phái Encryption:

### 1. Mã hóa Đối xứng (Symmetric Encryption)
- **Đặc điểm:** Dùng CHUNG 1 CÁI CHÌA KHÓA cho cả việc Khóa và Mở.
- **Thuật toán nổi tiếng:** **AES (Advanced Encryption Standard)**.
- **Ưu điểm:** Tốc độ mã hóa cực kì nhanh. Dùng để mã hóa lượng dữ liệu khổng lồ (Ví dụ mã hóa cả ổ cứng File).
- **Nhược điểm:** Phân phối khóa. Làm sao để bạn gửi cái Chìa khóa cho người nhận một cách an toàn mà không bị Hacker đứng giữa ăn cắp?

### 2. Mã hóa Bất đối xứng (Asymmetric Encryption)
- **Đặc điểm:** Sinh ra 1 CẶP KHÓA (Một Public Key và Một Private Key). Khóa bằng Public Key thì CHỈ CÓ Private Key mới mở được.
- **Thuật toán nổi tiếng:** **RSA**.
- **Cách dùng:** Bạn đưa Public Key (Khóa công khai) của bạn cho cả thế giới. Bất kì ai muốn gửi thư Mật cho bạn, họ dùng Public Key của bạn để khóa bức thư lại. Lúc này ngay cả họ cũng không mở được nữa. Gửi bức thư đó cho bạn, bạn lấy Private Key (Khóa bí mật - giấu kĩ dưới gối) ra để mở. An toàn tuyệt đối!
- **Nhược điểm:** Tốc độ mã hóa siêu chậm (chậm hơn AES hàng ngàn lần), tốn CPU.

*(Trong thực tế (như HTTPS), người ta kết hợp cả 2: Dùng RSA để gửi "bí mật" cái chìa khóa AES cho nhau. Sau đó 2 bên dùng khóa AES đó để truyền file cho nhanh).*

---

## 5. Chữ Ký Điện Tử (Digital Signature)

Áp dụng quy tắc ngược lại của RSA: **Nếu bạn khóa (Mã hóa) bằng PRIVATE KEY, thì cả thế giới có thể dùng Public Key của bạn để mở ra.**

Điều này có tác dụng gì? Nó là **Chữ ký điện tử**.
Giả sử Tổng thống gửi một sắc lệnh cấm vận. Làm sao biết bức thư đó thực sự do Tổng thống gửi chứ không phải Hacker giả mạo?
- Bước 1: Tổng thống dùng Hàm băm (SHA-256) băm bức thư ra 1 chuỗi mã Hash (VD: `X123`).
- Bước 2: Tổng thống dùng PRIVATE KEY của mình để Khóa cái mã `X123` đó lại (Thành `Y456`). Chữ `Y456` này gọi là Chữ ký điện tử. Gửi bức thư kèm Chữ ký cho báo chí.
- Bước 3: Báo chí nhận thư. Lấy Public Key của Tổng thống (ai cũng có) để mở chữ ký `Y456`, thấy lòi ra mã `X123`.
- Bước 4: Báo chí tự lấy bức thư nhận được băm bằng SHA-256. Nếu ra đúng mã `X123` -> Xác nhận 100% thư này DO CHÍNH TAY TỔNG THỐNG VIẾT (Xác thực nguồn gốc), và BỨC THƯ CHƯA BỊ SỬA DỌC ĐƯỜNG (Toàn vẹn dữ liệu).

JSON Web Token (JWT) hoạt động dựa trên nguyên lý Chữ ký điện tử này!

---

## 6. Interview Questions

**1. [Lý Thuyết] Mật mã (Cryptography) hiện đại giải quyết 3 bài toán cốt lõi gọi là CIA Triad. Đó là những bài toán gì và công cụ nào được sử dụng?**
- **Giải thích**: CIA Triad bao gồm:
  - **Confidentiality (Tính bảo mật):** Chỉ người được cấp phép mới đọc được nội dung. -> Công cụ: Encryption (Mã hóa đối xứng AES / Bất đối xứng RSA).
  - **Integrity (Tính toàn vẹn):** Đảm bảo dữ liệu không bị sửa đổi dọc đường. -> Công cụ: Hashing (SHA-256) hoặc Checksum.
  - **Authentication / Non-repudiation (Xác thực / Chống chối bỏ):** Đảm bảo người gửi đích thực là ai, và họ không thể chối bỏ việc mình đã gửi thông điệp đó. -> Công cụ: Chữ ký điện tử (Digital Signature - dùng Private Key mã hóa mã Hash).

**2. [Thực chiến] Tại sao trong JWT (JSON Web Token) lại sử dụng Base64 (cụ thể là Base64UrlEncoding) mà không phải là Encryption?**
- **Giải thích**: Phần Header và Payload của JWT được encode bằng Base64Url mục đích ĐƠN GIẢN chỉ là để biến chuỗi JSON chứa các kí tự ngoặc nhọn `{}`, dấu phẩy `,` thành một chuỗi văn bản liền mạch không chứa các kí tự đặc biệt (chỉ có A-Z, 0-9), giúp JWT có thể được truyền an toàn qua URL (Query params) hoặc HTTP Headers mà không bị Trình duyệt hay Server tự ý format lại. 
Tuyệt đối lưu ý: JWT KHÔNG MÃ HÓA (No Encryption) dữ liệu. Bất kì ai chộp được JWT đều có thể giải mã Base64 và đọc được dữ liệu bên trong Payload. Sức mạnh của JWT nằm ở phần thứ 3: Chữ ký (Signature), nó đảm bảo Hacker có thể đọc, nhưng NẾU Hacker sửa đổi bất kì chữ nào trong Payload, Chữ ký sẽ bị sai và Server sẽ từ chối Token đó (Toàn vẹn dữ liệu).

---

## 7. References & Cross References
- **See Also**: [280-Java-Security-Basics.md](280-Java-Security-Basics.md)
- **Concept**: Public Key Infrastructure (PKI), JWT (JSON Web Token).
