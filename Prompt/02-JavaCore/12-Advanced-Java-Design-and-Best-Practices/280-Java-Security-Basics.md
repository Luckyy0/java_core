```yaml
Difficulty: Medium
Prerequisites:
  - 104-Exception-Handling-Best-Practices
  - 278-Defensive-Programming
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Tuyển dụng Senior thường hỏi về OWASP và Password)
Production Importance: Extreme (Lỗ hổng bảo mật có thể phá sản công ty)
Java Version:
  - All versions
```

# 280 - Hàng Rào Kẽm Gai (Java Security Basics) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sẽ không có ý nghĩa gì nếu bạn thiết kế ra một hệ thống chạy mượt mà, chịu tải hàng triệu Request nhưng lại bị một Hacker tuổi teen đánh cắp toàn bộ cơ sở dữ liệu chỉ bằng một chuỗi nhập liệu gõ vào thanh tìm kiếm.

Viết phần mềm (Software) là một chuyện, viết phần mềm an toàn (Secure Software) lại là một cảnh giới khác. Khái niệm **OWASP Top 10** là bảng xếp hạng 10 lỗ hổng bảo mật phổ biến nhất thế giới mà mọi lập trình viên Web (đặc biệt là Back-end) bắt buộc phải nắm.

Kết thúc bài học, bạn sẽ hiểu cách phòng thủ 3 lỗ hổng chí mạng (SQL Injection, XSS, Deserialization), cách xử lý mật khẩu đúng chuẩn, và các bộ thư viện bảo mật gốc của Java (JCA).

---

## 2. Phòng Thủ OWASP Top 10 Bằng Java

### Lỗ hổng 1: SQL Injection (Tiêm mã SQL)
Hacker gõ chuỗi `' OR 1=1 --` vào ô Đăng nhập. Tài khoản của họ tự động vượt qua mật khẩu và chiếm luôn quyền Admin.
- **Tại sao?** Do bạn nối chuỗi (String concatenation) thẳng vào câu SQL: `SELECT * FROM User WHERE name = '` + name + `'`
- **Cách phòng thủ:** 
  1. Tuyệt đối không nối chuỗi String.
  2. Dùng **`PreparedStatement`** (Dấu `?`) của JDBC Core.
  3. Dùng JPA/Hibernate Parameter Binding (Hàm `setParameter()`). Thư viện sẽ tự động Escape (Khử trùng) các ký tự độc hại.

### Lỗ hổng 2: Cross-Site Scripting (XSS)
Hacker gõ `<script>alert('Hack')</script>` vào mục Bình luận của Shopee. Lát sau bạn mở app lên, tài khoản Shopee của bạn tự động chuyển tiền cho hacker.
- **Tại sao?** Server lưu nguyên cái chuỗi thẻ `<script>` đó vào DB, rồi in thẳng nó ra màn hình người dùng. Trình duyệt tưởng đó là code thật và chạy luôn.
- **Cách phòng thủ:** Nguyên tắc "Không tin ai".
  1. **Escape Output:** Khi in chuỗi ra HTML, phải chuyển `<` thành `&lt;`. (Các Template Engine như Thymeleaf làm chuyện này mặc định, JSP thì không!).
  2. **Sanitize Input:** Dùng thư viện (như OWASP AntiSamy) để xóa rác (Strip tags) trước khi lưu vào DB.

### Lỗ hổng 3: Insecure Deserialization (Lỗ hổng Giải mã)
Hacker gửi một file nhị phân (Binary) chứa đối tượng lén lút (Gadget Object) lên Server. Khi Server dùng hàm `readObject()`, mã độc bị kích hoạt và Server bị chiếm quyền (Remote Code Execution - RCE). (Đây là lỗ hổng từng phá hoại hàng loạt Server Java).
- **Cách phòng thủ:**
  1. **ĐỪNG DÙNG Java Serialization (ObjectInputStream).**
  2. Chuyển sang dùng chuẩn JSON (thông qua thư viện Jackson). Ngay cả với Jackson, hãy TẮT tính năng Polymorphic Deserialization (Default Typing) nếu không thực sự cần thiết, hoặc dùng cờ `@JsonTypeInfo` một cách cẩn thận.

---

## 3. Nghệ Thuật Ẩn Giấu Mật Khẩu

Lưu Mật khẩu của người dùng ra sao?
**Ngu xuẩn (Tù tội):** Lưu dưới dạng văn bản thô (Plain Text) - `123456`.
**Nghiệp dư:** Băm (Hash) bằng MD5 hoặc SHA-256. (Máy đào Bitcoin có thể dò ngược MD5 của 1 tỷ mật khẩu trong 1 phút bằng kĩ thuật Rainbow Table).
**Tầm trung:** Băm kèm theo Muối (Salt). Mỗi user sinh ra 1 chuỗi ngẫu nhiên (Salt), cộng vào mật khẩu rồi mới băm.
**Chuyên nghiệp (Tiêu chuẩn Công nghiệp):** Dùng thuật toán Băm Chậm (Slow Hashing Algorithm) được thiết kế đặc biệt để CHỐNG LẠI phần cứng đào coin (GPU/ASIC).

**Giải pháp cho Java:**
- Tuyệt đối không tự viết thuật toán mã hóa.
- Dùng **BCrypt**, **SCrypt**, hoặc tối tân nhất là **Argon2**.
- Nếu dùng Spring Security, chỉ việc gọi `BCryptPasswordEncoder`.

```java
// Spring Security BCrypt
PasswordEncoder encoder = new BCryptPasswordEncoder();
String rawPass = "MySecret$123";
// Băm - Mã này có độ dài 60 kí tự, thay đổi ngẫu nhiên mỗi lần chạy dù cùng 1 mật khẩu (Tự động cấp Salt)
String hashed = encoder.encode(rawPass); 

// Khi đăng nhập, không thể giải mã `hashed`! Chỉ có thể so khớp (Matches):
boolean isMatch = encoder.matches("MySecret$123", hashed);
```

---

## 4. Tổng Quan JCA & JCE

Java cung cấp 2 bộ API gốc để làm bảo mật:
- **JCA (Java Cryptography Architecture):** Hỗ trợ sinh Khóa (KeyPairGenerator), Chữ ký điện tử (Signature), Băm (MessageDigest).
- **JCE (Java Cryptography Extension):** Hỗ trợ Mã hóa (Cipher) và Giải mã (AES, RSA).

*Quy tắc ngầm:* Đừng gọi trực tiếp JCA/JCE trừ khi bạn là chuyên gia Mật mã học. Nếu cấu hình sai độ dài khóa (Key size) hoặc chế độ đệm (Padding - ví dụ ECB), mã hóa của bạn sẽ bị giải nén trong vòng 3 nốt nhạc.
Thay vào đó, hãy dùng thư viện trừu tượng cấp cao như **Tink** (Của Google) hoặc **Bouncy Castle**.

---

## 5. Interview Questions

**1. [Lý Thuyết] Lỗ hổng CSRF (Cross-Site Request Forgery) là gì? Trong Web Java (ví dụ Spring MVC), làm sao để phòng thủ lỗ hổng này?**
- **Giải thích**: CSRF (Giả mạo yêu cầu qua trang chéo) là kịch bản hacker lừa người dùng (người đang đăng nhập vào Website A bằng trình duyệt) click vào một đường link ẩn ở Website B của hacker. Đường link này ngầm tạo ra một HTTP Request gửi về Website A (ví dụ: `POST /transfer?amount=100&to=Hacker`). Vì trình duyệt luôn TỰ ĐỘNG dán Session Cookie của người dùng vào mọi request gửi đến Website A, hệ thống A lầm tưởng người dùng đang thao tác và đồng ý chuyển tiền.
- **Phòng thủ**: Dùng cơ chế **CSRF Token** (Anti-CSRF Token). Server sinh ra một chuỗi ngẫu nhiên (Token) duy nhất và ẩn nó trong Form HTML. Trình duyệt của hacker không thể đọc được chuỗi Token này. Khi Form được Submit, Spring Security sẽ kiểm tra Token trong request có khớp với Session ở Server không. Nếu thiếu Token hoặc Token sai, chặn ngay lập tức (Http 403 Forbidden).

**2. [Mã Nguồn] Tại sao khi xử lý Mật khẩu ở trong bộ nhớ (RAM), người ta khuyên lưu trữ nó bằng kiểu mảng kí tự `char[]` thay vì kiểu `String` trong Java?**
- **Giải thích**: String trong Java là đối tượng Bất biến (Immutable) và bị quản lý bởi String Pool. Nếu bạn gán mật khẩu vào một biến String, chuỗi văn bản rõ (Plaintext) đó sẽ nằm vạ vật trong vùng nhớ Heap rất lâu. Thậm chí khi biến String đó bị hết tầm vực (out of scope), bạn không có cách nào ép Garbage Collector xóa nó ngay lập tức. Kẻ tấn công nếu Dump (kết xuất) được bộ nhớ RAM của Server (Memory Dump) sẽ dễ dàng quét ra chuỗi mật khẩu này.
Trái lại, kiểu mảng nguyên thủy `char[]` cho phép bạn ghi đè lại nội dung bộ nhớ. Ngay sau khi xài xong mật khẩu (ví dụ băm xong), bạn có thể gọi vòng lặp gán từng phần tử của mảng bằng kí tự `'0'` hoặc kí tự rỗng. Mật khẩu sẽ bị bốc hơi hoàn toàn khỏi RAM mà không cần đợi GC.

---

## 6. References & Cross References
- **See Also**: [281-Cryptography-Basics.md](281-Cryptography-Basics.md), [278-Defensive-Programming.md](278-Defensive-Programming.md)
- **Frameworks**: Spring Security, OWASP Cheat Sheet.
