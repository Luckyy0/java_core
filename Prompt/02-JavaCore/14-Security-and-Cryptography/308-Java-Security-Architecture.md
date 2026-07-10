```yaml
Difficulty: Medium
Prerequisites:
  - 280-Java-Security-Basics
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Thuần lý thuyết kiến trúc)
Interview Frequency: Low
Production Importance: High (Hiểu cốt lõi cách Java thiết kế các hàm mã hóa)
Java Version:
  - All versions
```

# 308 - Bộ Trí Não Mật Mã (Java Security Architecture) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nhắc đến mã hóa trong Java, nhiều lập trình viên chỉ biết copy-paste code từ StackOverflow mà không hiểu tại sao lại phải gọi hàm `MessageDigest.getInstance("SHA-256")` thay vì gọi lệnh `new` thông thường.

Bài học này sẽ bóc trần kiến trúc bên dưới của **JCA (Java Cryptography Architecture)** và **JCE (Java Cryptography Extension)**. Bạn sẽ hiểu thiết kế "Provider-based" (Dựa trên nhà cung cấp) vô cùng thông minh của Sun Microsystems, cho phép bạn dễ dàng cắm (Plug-in) các thuật toán mã hóa mạnh nhất thế giới (như BouncyCastle) vào Java mà không cần sửa dòng code cũ nào.

---

## 2. JCA và JCE Là Gì?

- **JCA (Java Cryptography Architecture):** Ra đời từ Java 1.1. Là bộ khung GIAO DIỆN cốt lõi (API) định nghĩa cách mã hóa, giải mã, chữ ký số. Hầu hết các class nằm trong gói `java.security.*`. Ban đầu JCA không cho phép xuất khẩu các thuật toán mã hóa mạnh (như AES-256) ra ngoài biên giới nước Mỹ vì luật cấm xuất khẩu vũ khí mạng thời Chiến tranh lạnh.
- **JCE (Java Cryptography Extension):** Từ Java 1.4, JCE được tích hợp thẳng vào JDK (Gói `javax.crypto.*`). Nó CUNG CẤP CÁC THUẬT TOÁN THỰC TẾ (Implementation) mạnh mẽ nhất cho JCA (Ví dụ: AES, RSA).

*Từ Java 9 trở đi, do luật của Mỹ đã nới lỏng, khái niệm phân biệt JCA/JCE không còn quan trọng nữa, hệ thống mặc định bật max sức mạnh mã hóa (Unlimited Strength Jurisdiction Policy).*

---

## 3. Kiến Trúc "Dựa Trên Nhà Cung Cấp" (Provider-Based)

Khi bạn muốn băm một chuỗi thành SHA-256, đoạn code sẽ như sau:
```java
MessageDigest md = MessageDigest.getInstance("SHA-256");
```
Tại sao thiết kế lại dùng `getInstance("Tên Thuật Toán")`?
Đây là đỉnh cao của Design Pattern: **Factory Method** kết hợp **Service Provider Interface (SPI)**.

- Bản thân class `MessageDigest` của Java CHỈ LÀ CÁI VỎ. Nó không biết băm SHA-256 như thế nào.
- Dưới gầm của Java có cài đặt sẵn một (hoặc nhiều) **Provider (Nhà cung cấp)**. Ví dụ Provider mặc định tên là `SunJCE`.
- Khi bạn gọi hàm `getInstance("SHA-256")`, Java sẽ đi hỏi các Provider: "Ê, có ông nào biết thuật toán SHA-256 không?". Provider `SunJCE` giơ tay và ném trả về cho bạn khối code thực thi SHA-256 của nó.

**Sức mạnh của kiến trúc này:** Giả sử ngày mai, các nhà toán học phát minh ra thuật toán băm mới tên là `SHA-X`. Thuật toán này quá mới, Oracle chưa kịp cập nhật vào JDK. Bạn chỉ cần tải thư viện của bên thứ 3 (Ví dụ **BouncyCastle**), đăng ký nó làm Provider mới. Code cũ của bạn ĐỔI MỘT CHỮ DUY NHẤT:
`MessageDigest.getInstance("SHA-X")` -> Tự động chạy mượt mà mà không cần đợi Oracle ra bản Java mới!

---

## 4. Các Lớp Động Cơ (Engine Classes)

Trong kiến trúc JCA/JCE, có 4 lớp Động cơ (Engine) quan trọng nhất mà bạn sẽ làm việc trong suốt Giai đoạn 14 này. Tất cả đều sử dụng cơ chế `getInstance(...)`:

1. **`MessageDigest`:** Động cơ Băm (Hàm một chiều). Dùng cho MD5, SHA-256. Không cần Chìa khóa (Key).
2. **`Cipher`:** Động cơ Mã hóa & Giải mã hai chiều. Cần có Chìa khóa (Symmetric hoặc Asymmetric). Dùng cho AES, RSA.
3. **`Mac` (Message Authentication Code):** Động cơ Băm CÓ BẢO VỆ bằng Chìa khóa. Dùng cho HMAC.
4. **`Signature`:** Động cơ Chữ ký số. Dùng Private Key ký, dùng Public Key xác minh. Dùng cho RSA Signature, ECDSA.

---

## 5. Interview Questions

**1. [Mã Nguồn] BouncyCastle là gì? Tại sao các hệ thống ngân hàng viết bằng Java lại hay phải cài đặt BouncyCastle thay vì dùng thư viện chuẩn `SunJCE` mặc định của Java?**
- **Giải thích**: 
BouncyCastle là một Provider mã nguồn mở (Bên thứ 3) cung cấp hàng trăm thuật toán mã hóa hiện đại nhất. Các hệ thống ngân hàng thường xuyên phải làm việc với các hệ mã hóa rất dị hoặc các chuẩn mật mã riêng biệt của Quốc gia (VD: Thuật toán GOST của Nga, hoặc các đường cong Elliptic Curve cực hiếm). Provider mặc định `SunJCE` của JDK rất bảo thủ, nó chỉ hỗ trợ các chuẩn phổ biến (như AES, RSA), nó sẽ văng lỗi `NoSuchAlgorithmException` nếu gặp chuẩn lạ. 
Việc cắm BouncyCastle (Bằng lệnh `Security.addProvider(new BouncyCastleProvider())`) giúp Java "biết thêm" hàng trăm võ mới mà không cần đụng vào code logic cũ.

**2. [Thiết Kế] Tại sao thiết kế JCA không cho phép bạn gọi `new MessageDigest()` mà bắt buộc phải dùng `MessageDigest.getInstance(String algorithm)`? Phân tích theo quan điểm của OCP (Open-Closed Principle).**
- **Giải thích**: Theo nguyên lý OCP (Mở rộng thoải mái, Đóng gói thay đổi cốt lõi), kiến trúc của JCA phải sẵn sàng đón nhận các thuật toán mã hóa trong tương lai mà không được phép sửa mã nguồn của JDK (Closed for modification).
- Nếu dùng từ khóa `new` (Tạo trực tiếp cụ thể một class `Sha256Impl`), code của lập trình viên sẽ bị dính chặt (Tightly coupled) vào bản phân phối của Oracle.
- Dùng `getInstance(String)` hoạt động như một Dependency Injection (Factory). Lập trình viên chỉ quan tâm "Tên thuật toán" (Interface), còn Java sẽ tự động quét các Provider (Kể cả Provider của bên thứ 3) để tiêm (Inject) phần thực thi bên dưới lên (Open for extension).

---

## 6. References & Cross References
- **See Also**: [309-MessageDigest.md](309-MessageDigest.md), [323-Cipher.md](323-Cipher.md)
- **Concept**: Provider Architecture, Factory Method Pattern.
