```yaml
Difficulty: Medium
Prerequisites:
  - 303-SSL-TLS
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Kiến thức hạ tầng lõi)
Interview Frequency: Medium (Hỏi nhiều ở vị trí DevOps, System Admin hoặc Java Senior)
Production Importance: High (Nguyên nhân số 1 gây ra lỗi gọi API giữa các Server)
Java Version:
  - All versions
```

# 304 - Hộ Chiếu Điện Tử (X.509 Certificates) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong Bài 303, để quá trình băm mật khẩu thành công, Server phải gửi cho Trình duyệt một tờ **Chứng chỉ (Certificate)** chứa Public Key.
Trình duyệt sẽ lấy Public Key đó để mã hóa mật khẩu và gửi lại cho Server.
NHƯNG KHOAN ĐÃ! Điều gì đảm bảo tờ Chứng chỉ đó thực sự là của Server thật?
Nếu Hacker chặn giữa đường, tráo tờ Chứng chỉ giả mạo có chứa Public Key của Hacker, thì Trình duyệt sẽ dùng khóa của Hacker để mã hóa mật khẩu, và Hacker có thể giải mã nó vô cùng dễ dàng!

Để ngăn chặn trò tráo đổi này, giới công nghệ sinh ra chuẩn **X.509 Digital Certificates**. Nó giống hệt như một cuốn Hộ chiếu ngoài đời thật.

Kết thúc bài học, bạn sẽ hiểu cấu trúc của một tờ Chứng chỉ số, cơ chế tin cậy Chain of Trust, và vai trò tối cao của CA (Certificate Authority).

---

## 2. Cấu Trúc Của X.509 Certificate

Một Chứng chỉ X.509 (Thường có đuôi `.cer`, `.crt`, `.pem`) là một file văn bản chứa các thông tin công khai (Tuyệt đối không chứa Private Key). Nó gồm 4 phần chính:

1. **Subject (Chủ thể):** "Cuốn hộ chiếu này thuộc về ai?". Ví dụ: `CN = *.google.com` (Tên miền được cấp phép), `O = Google LLC` (Tên công ty), `C = US` (Quốc gia).
2. **Public Key (Chìa khóa công khai):** Đây là tài sản quý giá nhất, dùng để trình duyệt mã hóa mật khẩu (như Bài 303).
3. **Issuer (Tổ chức phát hành):** "Cơ quan nào in ra cuốn hộ chiếu này?". Ví dụ: `CN = GTS CA 1C3` (Một hệ thống máy chủ chứng thực của Google Trust Services).
4. **Digital Signature (Chữ ký số):** Đây là con tem chống giả mạo. Cơ quan phát hành (Issuer) DÙNG PRIVATE KEY CỦA HỌ để ký lên tờ chứng chỉ này. Nếu hacker lấy Photoshop sửa cái Tên miền (Subject), Chữ ký số sẽ lập tức vỡ vụn và bị trình duyệt phát hiện.

---

## 3. Ai Là Người Cấp Hộ Chiếu? (CA)

Trong thế giới thực, bạn không thể tự lấy giấy A4 ra in Hộ chiếu cho mình rồi đòi qua hải quan. Bạn phải lên Cục Xuất Nhập Cảnh làm thủ tục.
Tương tự, bạn không thể tự lấy tool sinh ra Chứng chỉ `.crt` rồi đưa lên Web (Đó gọi là **Self-signed Certificate** - Hộ chiếu tự in). Trình duyệt sẽ lập tức hiện màn hình cảnh báo ĐỎ LÒM: "Your connection is not private".

Để tờ chứng chỉ được trình duyệt (hoặc Java) công nhận là hợp lệ (Xanh lá cây), bạn phải đi mua (hoặc xin cấp miễn phí) từ một cơ quan có thẩm quyền gọi là **CA (Certificate Authority)**.
Các CA quyền lực nhất thế giới (Mọi Hệ điều hành đều mặc định tin tưởng họ) bao gồm: *DigiCert, GlobalSign, IdenTrust, Let's Encrypt*.

---

## 4. Chuỗi Niềm Tin (Certificate Chain)

Hệ thống bảo mật mạng được xây dựng trên một khái niệm duy nhất: **Tin tưởng bắc cầu (Chain of Trust)**.

Trình duyệt Chrome trên máy bạn được cài cắm sẵn (Hard-coded) danh sách 100 tờ chứng chỉ CA GỐC của thế giới (gọi là **Root CA**). Trình duyệt coi 100 tổ chức này là Thượng đế, tuyệt đối tin tưởng vô điều kiện.

Khi bạn truy cập `https://shopee.vn`, Server Shopee không chỉ đưa cho bạn 1 tờ chứng chỉ, mà đưa cho bạn nguyên 1 XẤP gồm 3 tờ (Certificate Chain):
1. **Leaf Certificate (Tờ của Shopee):** Tờ này có Subject là `shopee.vn`. Nhìn xuống mục Issuer thấy nó được cấp bởi `GlobalSign RSA OV SSL CA 2018`. Trình duyệt nói: "Shopee à? Tôi không biết anh, cũng không biết ông GlobalSign RSA này là ai!". Trình duyệt đọc tiếp tờ thứ 2.
2. **Intermediate Certificate (Tờ trung gian):** Tờ này có Subject là `GlobalSign RSA OV SSL CA 2018`. Nhìn xuống mục Issuer thấy nó được cấp bởi `GlobalSign Root CA`. Trình duyệt nói: "Ông này cũng lạ hoắc, để xem tờ tiếp theo".
3. **Root Certificate (Tờ gốc):** Trình duyệt thấy tờ số 3 tên là `GlobalSign Root CA`. Khoan đã! Nó móc danh sách 100 ông Thượng đế trong ổ cứng ra tra cứu. À! Có ông `GlobalSign Root CA` trong danh sách!

**Bắt đầu quá trình suy luận ngược (Bắc cầu):**
- Trình duyệt tin Thượng đế (Tờ số 3).
- Trình duyệt lấy Public Key của Thượng đế để xác minh chữ ký trên Tờ số 2. Xác minh thành công -> Tờ số 2 là THẬT do Thượng đế bảo kê!
- Trình duyệt lấy Public Key của Tờ số 2 để xác minh chữ ký trên Tờ số 1 (Của Shopee). Xác minh thành công -> Tờ của Shopee là HÀNG THẬT 100%! Lên tick xanh ổ khóa!

---

## 5. Interview Questions

**1. [Kiến Trúc] Tại sao các tổ chức Root CA lại không dùng Private Key Root của họ để ký thẳng vào chứng chỉ của khách hàng (như Shopee), mà lại phải đẻ ra lớp Intermediate CA (Chứng chỉ trung gian) nằm ở giữa?**
- **Giải thích**: Private Key của Root CA là một trong những tài sản quan trọng nhất của Internet, nó được lưu trữ ngoại tuyến (Offline) trong các hầm ngầm không nối mạng để tránh bị hack. Vì không nối mạng, nó không thể xử lý hàng triệu yêu cầu ký chứng chỉ tự động hàng ngày. 
Do đó, Root CA sẽ offline và dùng khóa gốc ký ra 1 tờ chứng chỉ Trung gian (Intermediate CA) có thời hạn ngắn hơn. Tờ trung gian này được cài lên các cụm Server Online để tự động cấp phát chứng chỉ cho khách hàng (Leaf). Nếu Server Online bị hack lộ khóa Trung gian, người ta chỉ việc thu hồi (Revoke) khóa Trung gian đó, cắt đứt chuỗi niềm tin mà không ảnh hưởng đến Khóa Gốc trong hầm.

**2. [Mã Nguồn/Debug] Bạn dùng Java (Bài 300) gọi API của Shopee và bị lỗi `SSLHandshakeException: PKIX path building failed`. Tuy nhiên, nếu lấy URL đó copy lên trình duyệt Chrome thì Web vẫn chạy, ổ khóa xanh lá cây đàng hoàng. Tại sao lại có sự khác biệt vô lý như vậy?**
- **Giải thích**: Trình duyệt Chrome và Hệ thống Java (JVM) xài **HAI DANH SÁCH ROOT CA KHÁC NHAU HOÀN TOÀN**.
Chrome dùng chung danh sách Root CA của Hệ điều hành Windows/Mac. Cập nhật rất thường xuyên qua Windows Update.
Còn Java chứa danh sách Root CA riêng của nó trong một file gọi là `cacerts` nằm sâu trong thư mục cài đặt JDK (JRE). Nếu bạn xài bản Java quá cũ (Ví dụ Java 8 phiên bản cài từ năm 2018), file `cacerts` này đã lỗi thời, nó không chứa Root CA đời mới của Let's Encrypt (vừa ra đời vài năm nay). Khi Shopee dùng chứng chỉ Let's Encrypt, Java tra danh sách cũ không thấy ai bảo kê -> Đánh rớt. Trong khi Chrome thì vẫn check qua.
*(Cách giải quyết: Update JDK lên bản vá mới nhất, hoặc tự tay chèn Root CA mới vào file `cacerts` bằng lệnh `keytool` - Sẽ học ở Bài 306).*

---

## 6. References & Cross References
- **See Also**: [303-SSL-TLS.md](303-SSL-TLS.md), [306-TrustStore.md](306-TrustStore.md) (File chứa Root CA của Java).
- **Concept**: PKI (Public Key Infrastructure), Chain of Trust, Self-signed Certificate.
