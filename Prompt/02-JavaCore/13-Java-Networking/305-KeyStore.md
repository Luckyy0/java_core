```yaml
Difficulty: Hard
Prerequisites:
  - 304-Certificates
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Chủ yếu dành cho Server Admin, DevOps)
Production Importance: High (Bắt buộc phải biết nếu muốn tự host ứng dụng Web Java)
Java Version:
  - All versions
```

# 305 - Két Sắt Chứa Chìa (Java KeyStore) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn viết xong một ứng dụng Spring Boot và muốn triển khai lên mạng với giao thức `https://`. Bạn đã đi mua một Giấy Chứng Chỉ số (`.crt`) và nhận được một cái Private Key (`.key`).

Bây giờ bạn phải nhét 2 cái file này vào mã nguồn Java để Java đóng vai trò làm Server bảo mật. Tuy nhiên, theo tiêu chuẩn khắt khe, Java **KHÔNG CHO PHÉP** đọc trực tiếp các file `.key` dạng thô nằm chỏng chơ trên ổ cứng vì quá nguy hiểm (Dễ bị copy trộm).

Thay vào đó, bạn phải nhét Chìa khóa và Chứng chỉ vào một cái "Két sắt điện tử" được bảo vệ bằng mật khẩu cứng. Cái két sắt đó gọi là **KeyStore**.

Kết thúc bài học, bạn sẽ hiểu định dạng JKS vs PKCS12, và cách dùng lệnh `keytool` để tạo Két sắt.

---

## 2. KeyStore Là Gì?

**KeyStore** (Kho khóa) là một tập tin mã hóa đặc biệt (như một cái file nén `.zip` có pass). Nó được thiết kế để CẤT GIỮ TÀI SẢN CỦA MÌNH (Của phía Server).

Trong một file KeyStore, bạn có thể tạo ra nhiều "Ngăn chứa" (Entry). Mỗi ngăn chứa được định danh bằng một cái tên gọi là **Alias** (Bí danh).
Mỗi ngăn chứa thường lưu trữ một cặp gồm:
1. **Private Key (Chìa khóa riêng tư):** Dùng để giải mã gói tin TLS do Client gửi lên.
2. **Certificate Chain (Chuỗi chứng chỉ):** Giấy tờ để chứng minh Server của mình là hàng thật (để gửi cho trình duyệt kiểm tra).

---

## 3. Cuộc Chiến Định Dạng: JKS vs PKCS12

Suốt 20 năm, Java sử dụng một định dạng Két sắt độc quyền do Sun Microsystems tự chế gọi là **JKS (Java KeyStore)**. Định dạng này có độ bảo mật khá yếu và chỉ dùng được trong nội bộ ngôn ngữ Java (NodeJS, Nginx không thể đọc được JKS).

Từ Java 9 trở đi, Oracle đã phế truất JKS và chuyển sang dùng định dạng Két sắt chuẩn quốc tế: **PKCS12** (Thường có đuôi là `.p12` hoặc `.pfx`).
- PKCS12 bảo mật bằng thuật toán mạnh hơn.
- PKCS12 được dùng chung bởi cả hệ sinh thái Windows, IIS, Nginx, Tomcat, NodeJS. Rất dễ chuyển đổi chéo giữa các hệ thống.

*(Nếu bạn chạy lệnh keytool trên định dạng cũ JKS, Java sẽ liên tục in ra dòng Warning khuyên bạn Migrate sang PKCS12).*

---

## 4. Công Cụ Thợ Khóa: `keytool`

Đi kèm với bộ cài đặt JDK luôn có sẵn một công cụ command-line cực mạnh tên là `keytool` (Nằm trong thư mục `bin` của JDK). Nó dùng để tạo và quản lý Két sắt.

**Thực hành 1: Tự tạo Chứng chỉ giả (Self-signed) và nhét vào Két PKCS12**
Mở Terminal / CMD và gõ lệnh sau (Đây là cách để Test HTTPS ở máy Local):

```bash
keytool -genkeypair -alias mytomcat -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore server-keystore.p12 -validity 365
```
**Giải thích lệnh:**
- `-genkeypair`: Sinh ra Cặp khóa (Public/Private).
- `-alias mytomcat`: Đặt tên ngăn chứa là `mytomcat`.
- `-keyalg RSA -keysize 2048`: Dùng thuật toán RSA, độ dài 2048 bit.
- `-storetype PKCS12`: Định dạng chuẩn quốc tế.
- `-keystore server-keystore.p12`: Tên file két sắt sẽ được sinh ra.
- `-validity 365`: Giấy chứng nhận tự tạo này có hạn 1 năm.

*Lúc chạy lệnh, nó sẽ hỏi Mật khẩu Két sắt (Ví dụ gõ: `changeit`), và hỏi thông tin Công ty (Họ tên, Tổ chức, Quốc gia) để ghi vào tờ Chứng chỉ.*

**Thực hành 2: Xem nội dung bên trong Két sắt**
```bash
keytool -list -v -keystore server-keystore.p12
```

---

## 5. Cấu Hình HTTPS Cho Spring Boot Bằng KeyStore

Sau khi có cái Két sắt `server-keystore.p12` ở Mục 4, bạn copy nó vào thư mục `src/main/resources` của ứng dụng Spring Boot.
Chỉ cần mở file `application.properties` và gõ 4 dòng sau, Spring Boot (Tomcat bên dưới) sẽ tự động chạy ở mode HTTPS!

```properties
server.port=8443
# Bật SSL
server.ssl.enabled=true
# Trỏ đến file Két sắt
server.ssl.key-store=classpath:server-keystore.p12
# Nhập mật khẩu Két sắt
server.ssl.key-store-password=changeit
# (Tùy chọn) Chọn đúng cái ngăn chứa nếu Két có nhiều ngăn
server.ssl.key-alias=mytomcat
```
Và bùm! Ứng dụng Web của bạn đã được mặc áo giáp mã hóa. (Đương nhiên lên Trình duyệt gõ `https://localhost:8443` nó sẽ báo đỏ lòm vì chứng chỉ Self-signed, nhưng dữ liệu thì vẫn được mã hóa 100%).

---

## 6. Interview Questions

**1. [Lý Thuyết] Sự khác nhau cơ bản về "Mục đích sử dụng" giữa KeyStore và TrustStore trong Java là gì?**
- **Giải thích**: 
  - **KeyStore:** Dùng để chứng minh "Tôi là ai" (Identity). Nó lưu trữ **Private Key** (Bí mật) và Certificate CỦA CHÍNH MÌNH để gửi cho người khác xem. Chủ yếu dùng ở phía Server (Ví dụ Tomcat cần KeyStore để chạy HTTPS).
  - **TrustStore:** Dùng để trả lời "Tôi nên tin ai" (Trust). Nó CHỈ LƯU CHỨA CÁC CHỨNG CHỈ (Public Key) của các tổ chức uy tín trên mạng. Hoàn toàn không có Private Key. Chủ yếu dùng ở phía Client (Ví dụ Code Java gọi API ngoài mạng cần TrustStore để kiểm tra chứng chỉ của đối tác).

**2. [Vận hành] Khi mua chứng chỉ thật từ GoDaddy, họ không gửi file `.p12` cho bạn, mà gửi 2 file rời rạc là `domain.crt` và `private.key`. Làm sao để nạp chúng vào Spring Boot?**
- **Giải thích**: Spring Boot (Java) không ăn được file rời rạc. Bạn bắt buộc phải đóng gói 2 file đó thành 1 két sắt PKCS12 (`.p12`). Tuy nhiên lệnh `keytool` của Java khá cùi, nó không import được file `.key` trực tiếp. 
Cách chuẩn DevOps là dùng công cụ **OpenSSL** (Của Linux) để gom lại trước:
`openssl pkcs12 -export -in domain.crt -inkey private.key -out bundle.p12 -name myalias`
Sau khi có `bundle.p12`, bạn mới dùng nó cho cấu hình của Spring Boot. (Bản Spring Boot 3.1+ mới đây đã hỗ trợ cấu hình SSL file rời gọi là PEM-based SSL, không cần đóng gói `.p12` nữa).

---

## 7. References & Cross References
- **See Also**: [304-Certificates.md](304-Certificates.md), [306-TrustStore.md](306-TrustStore.md)
- **Concept**: PKCS12, PEM, JKS, Spring Boot SSL Configuration.
