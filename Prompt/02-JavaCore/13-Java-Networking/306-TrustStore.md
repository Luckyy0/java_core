```yaml
Difficulty: Medium
Prerequisites:
  - 305-KeyStore
  - 304-Certificates
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Rất hay hỏi khi ứng viên kêu gặp lỗi SSLHandshakeException)
Production Importance: High
Java Version:
  - All versions
```

# 306 - Danh Sách Khách Mời (Java TrustStore) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu KeyStore (Bài 305) là cái Ví tiền chứa "Chứng minh nhân dân" của bạn (Identity), thì **TrustStore** chính là cuốn Sổ tay chứa danh sách các Cơ quan cấp CMND mà bạn TIN TƯỞNG (Trust).

Khi Code Java của bạn đóng vai trò làm **Client** (Gọi API ra bên ngoài), nó sẽ nhận được một tờ Chứng chỉ từ Server đối tác. Java sẽ mở Sổ tay TrustStore ra tra cứu xem Cơ quan cấp tờ Chứng chỉ đó có nằm trong sổ hay không. Nếu có thì cho qua, nếu không thì văng lỗi `SSLHandshakeException`.

Kết thúc bài học, bạn sẽ biết cách tìm thấy file Sổ tay mặc định của Java (`cacerts`), và cách xử lý triệt để lỗi SSL bằng cách thêm chứng chỉ của đối tác vào Sổ tay thay vì dùng thủ thuật "Trust All" nguy hiểm.

---

## 2. File `cacerts` Huyền Thoại

Mặc định, khi bạn cài đặt Java (JDK/JRE), Oracle hoặc OpenJDK đã tặng sẵn cho bạn một file TrustStore mẫu chứa hàng trăm Cơ quan Root CA (Như Google Trust, DigiCert, Let's Encrypt). 
File này có tên là **`cacerts`**.

- **Vị trí (Java 8 trở xuống):** `JAVA_HOME/jre/lib/security/cacerts`
- **Vị trí (Java 9 trở lên):** `JAVA_HOME/lib/security/cacerts`
- **Mật khẩu mặc định:** `changeit`

Mọi ứng dụng Java chạy trên máy bạn đều NGẦM ĐỊNH trỏ vào file `cacerts` này để xác minh HTTPS.

---

## 3. Cách Fix Lỗi `SSLHandshakeException` Đúng Chuẩn

Giả sử đối tác cung cấp cho bạn một API `https://api.doitac.com`. Họ không dùng chứng chỉ xịn, mà tự tạo một chứng chỉ tên là `doitac.crt`. Khi gọi API, bạn bị lỗi SSL.

**Cách giải quyết chuẩn mực (Không dùng Trust All):**
1. Xin (hoặc tải) cái file `doitac.crt` đó về máy.
2. Dùng lệnh `keytool` để nhét cái file `.crt` đó vào Sổ tay `cacerts` của Java.
3. Khởi động lại ứng dụng Java. Hết lỗi!

**Thực hành câu lệnh nhét chứng chỉ:**
Mở Terminal bằng quyền Admin (hoặc sudo) và chạy lệnh:
```bash
# Đứng tại thư mục chứa file cacerts
keytool -importcert -alias doitac_cert -file doitac.crt -keystore cacerts -storepass changeit
```
Java sẽ hỏi: "Trust this certificate? [no]:". Bạn gõ `yes` và Enter.
Lúc này, tờ chứng chỉ tự chế của đối tác ĐÃ ĐƯỢC ĐẶC CÁCH đưa vào danh sách tin cậy. Java của bạn sẽ vui vẻ gọi API mà không cần dùng những dòng code tắt bảo mật nguy hiểm ở Bài 302.

---

## 4. Dùng TrustStore Riêng Bằng Code

Nhét chứng chỉ vào file `cacerts` mặc định của Java có 2 nhược điểm lớn:
- Yêu cầu quyền Admin hệ thống (Không khả thi nếu bạn thuê hosting dùng chung).
- Nếu Update/Cài lại Java, file `cacerts` sẽ bị đè lại bản gốc, mất hết các chứng chỉ bạn vừa thêm!

**Best Practice:** Tạo một file TrustStore PKCS12 riêng (Ví dụ `my-truststore.p12`), nhét chứng chỉ `doitac.crt` vào đó. Để cái Sổ tay riêng này trong thư mục Source Code (cùng chỗ với file `application.properties`).

Sau đó, ÉP Java không dùng Sổ tay mặc định nữa, mà dùng Sổ tay riêng của bạn. Bằng cách truyền tham số lúc chạy ứng dụng (JVM Arguments):

```bash
java -Djavax.net.ssl.trustStore=/path/to/my-truststore.p12 \
     -Djavax.net.ssl.trustStorePassword=mypassword \
     -jar myapp.jar
```
Bằng cách này, ứng dụng của bạn hoàn toàn Độc lập (Portable). Bưng qua máy ảo Linux nào chạy cũng không sợ lỗi chứng chỉ!

---

## 5. Interview Questions

**1. [Lý Thuyết] Nếu tôi cố tình đặt file `trustStore` và file `keyStore` chung vào cùng 1 file `.p12` duy nhất thì hệ thống có chạy được không?**
- **Giải thích**: Về mặt kỹ thuật, Java hoàn toàn cho phép! Định dạng `.p12` có thể chứa CẢ Private Key (của KeyStore) VÀ Public Certificate (của TrustStore) trong cùng một file vật lý (Dưới 2 cái Alias khác nhau). 
Tuy nhiên, về mặt bảo mật và quản lý (Best Practice), người ta **LUÔN TÁCH RIÊNG** làm 2 file (Ví dụ `server-keystore.p12` và `client-truststore.p12`). Lý do là KeyStore chứa Bí mật (Private Key) nên cần phân quyền đọc cực kì khắt khe trên HĐH. Còn TrustStore chỉ chứa đồ công khai, ai xem cũng được. Tách ra giúp tránh rủi ro lộ Private Key khi Dev đem file TrustStore đi chia sẻ cho các Team khác.

**2. [Xử lý Sự Cố] Khi cài đặt mTLS (Mutual TLS - Bắt tay 2 chiều), Client gọi API lên Server bị lỗi. Server báo lỗi "Client Certificate Required". Lỗi này đòi hỏi cấu hình KeyStore hay TrustStore ở phía Client?**
- **Giải thích**: 
Trong TLS thông thường (1 chiều), chỉ có Server trình Chứng chỉ ra cho Client xem.
Nhưng trong **mTLS (2 chiều - Thường dùng cho liên mạng Ngân hàng)**, sau khi Server trình chứng chỉ, Server yêu cầu ngược lại: "Client, đưa chứng chỉ của anh đây cho tôi kiểm tra!".
Vậy để Fix lỗi này:
- Phía Client: Cần cấu hình **KeyStore** (Để chứa chứng chỉ và Private Key của Client, gửi lên cho Server xem).
- Phía Server: Cần cấu hình **TrustStore** (Để chứa chứng chỉ của Client, lấy ra để chấm điểm xem Client có đáng tin không).
Thiếu 1 trong 2 cái này, mTLS sẽ sụp đổ.

---

## 6. References & Cross References
- **See Also**: [305-KeyStore.md](305-KeyStore.md)
- **Concept**: mTLS (Mutual TLS), JVM System Properties (`javax.net.ssl`).
