```yaml
Difficulty: Medium
Prerequisites:
  - 302-HTTPS
  - 281-Cryptography-Basics
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Thuần lý thuyết kiến trúc)
Interview Frequency: High (Rất hay hỏi về cách TLS kết hợp Mã hóa Đối xứng và Bất đối xứng)
Production Importance: High
Java Version:
  - All versions
```

# 303 - Bắt Tay Mật Mã (SSL/TLS Protocol) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nhắc đến bảo mật mạng, người ta thường nhắc tới cụm từ **SSL/TLS**. 
- SSL (Secure Sockets Layer) là thế hệ đầu tiên do Netscape tạo ra từ năm 1995. Nó ĐÃ CHẾT và bị cấm sử dụng vì chứa quá nhiều lỗ hổng (như lỗi POODLE).
- TLS (Transport Layer Security) là thế hệ tiếp theo (bản chất là SSL v3.1 đổi tên). Hiện tại thế giới đang dùng chuẩn **TLS 1.2** và **TLS 1.3**.

Tại sao chúng ta phải học TLS? Bởi vì nó giải quyết một bài toán toán học vĩ đại: **Làm sao để hai người chưa từng gặp mặt (Client và Server) có thể thống nhất được một Mật khẩu chung trên một môi trường mạng đầy rẫy kẻ nghe lén?**

Kết thúc bài học, bạn sẽ hiểu sự kết hợp đỉnh cao giữa thuật toán mã hóa Bất đối xứng (RSA) và Đối xứng (AES) trong quá trình TLS Handshake.

---

## 2. Nghịch Lý Của Mã Hóa

Ở Bài 281, chúng ta đã học:
- **Mã hóa Đối xứng (AES):** Tốc độ cực nhanh. Nhưng Client và Server phải CÓ CHUNG 1 CÁI CHÌA KHÓA. Làm sao gửi chìa khóa này qua mạng mà không bị Hacker chép trộm? (Bài toán bế tắc).
- **Mã hóa Bất đối xứng (RSA):** Không cần chung chìa khóa (Server công khai Public Key cho cả thế giới, ai cũng có thể dùng nó để mã hóa, nhưng chỉ Server có Private Key mới giải mã được). Giải quyết được bài toán bế tắc trên. TUY NHIÊN, toán học của RSA quá phức tạp, tốc độ của nó CHẬM HƠN AES HÀNG NGHÌN LẦN. Nếu dùng RSA để mã hóa file Video 1GB thì Server sẽ cháy CPU ngay lập tức.

**Giải pháp của TLS:** Kết hợp cả hai! Dùng RSA (Bất đối xứng) TRONG 1 GIÂY ĐẦU TIÊN chỉ để hai bên bí mật trao đổi Chìa khóa AES cho nhau. Sau khi đã có chìa khóa AES, vứt bỏ RSA và dùng AES để mã hóa Video tốc độ cao!

---

## 3. Quá Trình Bắt Tay TLS (TLS Handshake)

Ngay sau khi 2 máy tính Bắt tay 3 bước TCP xong (Bài 291). Chúng chưa được phép gửi data HTTP ngay, mà phải thực hiện tiếp **Bắt tay TLS 4 bước**.

1. **Client Hello:** Trình duyệt chào Server: "Chào anh, tôi hỗ trợ TLS 1.3 và thuật toán AES-256. Anh chọn cái nào?". Kèm theo một chuỗi ngẫu nhiên (Client Random).
2. **Server Hello & Certificate:** Server trả lời: "Dùng TLS 1.3 và AES-256 nhé". Kèm theo một chuỗi ngẫu nhiên (Server Random) VÀ **Tờ Chứng chỉ (Certificate)** của Server. (Trong tờ Chứng chỉ này có chứa **Public Key** của Server).
3. **Key Exchange (Client):** 
   - Trình duyệt kiểm tra Chứng chỉ xem có chuẩn của Google thật không.
   - Trình duyệt tự random ra một Mật khẩu tạm gọi là `Pre-Master Secret`.
   - Trình duyệt DÙNG PUBLIC KEY của Server (vừa lấy ở bước 2) để khóa cái `Pre-Master Secret` này lại, rồi gửi qua mạng cho Server.
   *(Hacker bắt được cục này cũng vô dụng, vì chỉ Server cầm Private Key mới mở được).*
4. **Server Finish:** Server nhận được, dùng Private Key mở ra lấy được `Pre-Master Secret`. 
Lúc này, cả 2 bên cùng lấy 3 món đồ (`Client Random` + `Server Random` + `Pre-Master Secret`) quậy chung vào một hàm băm, tạo ra **MỘT CHÌA KHÓA AES ĐỐI XỨNG DUY NHẤT (Session Key)**.

Từ giây phút này, bắt tay TLS kết thúc. Cả 2 bên bắt đầu bơm dữ liệu HTTP (GET/POST) được mã hóa siêu tốc bằng chìa khóa AES vừa tạo. (Khi đóng trình duyệt, chìa khóa này bị hủy vĩnh viễn).

---

## 4. Cấu Hình Thuật Toán Bằng Java

Đôi khi, Server Java của bạn bắt tay TLS thất bại với hệ thống đối tác nước ngoài. Lỗi thường ghi là: `SSLHandshakeException: No appropriate protocol`.
Nguyên nhân là do Java của bạn xài phiên bản cũ (VD Java 8 bản đầu), chỉ hỗ trợ TLS 1.0. Trong khi Server đối tác đã cấm TLS 1.0 (do bảo mật kém) và bắt buộc dùng TLS 1.2.

Bạn có thể ép Java sử dụng giao thức mới bằng Code hoặc Tham số chạy (JVM Arguments):

```java
// Bằng Code (Áp dụng cho HttpsURLConnection)
System.setProperty("https.protocols", "TLSv1.2,TLSv1.3");

// Lấy danh sách các thuật toán mã hóa (Cipher Suites) mà Java của bạn hỗ trợ
SSLSocketFactory factory = (SSLSocketFactory) SSLSocketFactory.getDefault();
String[] ciphers = factory.getSupportedCipherSuites();
for (String cipher : ciphers) {
    // VD: TLS_AES_256_GCM_SHA384
    System.out.println(cipher);
}
```

---

## 5. Interview Questions

**1. [Lý Thuyết] Sự khác biệt cơ bản về hiệu năng giữa TLS 1.2 và TLS 1.3 là gì?**
- **Giải thích**: 
TLS 1.2 yêu cầu tới **2 vòng đi-về (2 RTT - Round Trip Time)** để hoàn thành quá trình bắt tay. Tức là Client nói 2 câu, Server nói 2 câu thì mới trao đổi key xong.
TLS 1.3 được tối ưu hóa cực đoan, chỉ tốn **1 vòng đi-về (1 RTT)**. Trong bước Client Hello đầu tiên, Client không thèm chờ Server chọn thuật toán nữa, nó tự đoán luôn thuật toán, tự tạo Key tạm và ném luôn sang cho Server. Nhờ giảm 1 RTT, TLS 1.3 giúp trang web truy cập lần đầu nhanh hơn hẳn. Hơn nữa, TLS 1.3 đã loại bỏ toàn bộ các thuật toán mã hóa lỗi thời (như RSA Key Exchange cũ, MD5, SHA-1) giúp an toàn tuyệt đối.

**2. [Kiến Trúc] Forward Secrecy (Bảo mật chuyển tiếp) trong TLS là gì? Làm sao thuật toán Diffie-Hellman (DHE/ECDHE) giải quyết được vấn đề của hàm RSA truyền thống?**
- **Giải thích**: 
Trong ví dụ mục 3, ta dùng RSA để mã hóa `Pre-Master Secret`. Nhược điểm chí mạng là: Nếu 5 năm sau, Hacker (hoặc FBI) ăn cắp được Private Key của Server. Bọn họ có thể lấy đoạn mã bắt tay bắt được từ 5 năm trước ra giải mã, lấy được `Pre-Master Secret`, từ đó giải mã được toàn bộ nội dung chat của bạn từ 5 năm trước! Đó là RSA KHÔNG CÓ tính năng Forward Secrecy.
Để khắc phục, các Cipher Suite hiện đại (có chữ **DHE** hoặc **ECDHE**) dùng thuật toán Diffie-Hellman. Thuật toán này không gửi key qua mạng, mà 2 bên gửi "Công thức toán học" cho nhau, tự trộn và tạo ra Key AES. Tuyệt vời nhất là thuật toán này sinh ra một Private Key tạm thời (Ephemeral) CHO MỖI PHIÊN LÀM VIỆC, rồi **XÓA NGAY LẬP TỨC**. Do đó, kể cả Hacker lấy được Private Key gốc của Server, họ cũng KHÔNG THỂ giải mã được các gói tin của quá khứ. TLS 1.3 Bắt buộc phải dùng chuẩn này.

---

## 6. References & Cross References
- **See Also**: [281-Cryptography-Basics.md](../12-Advanced-Java-Design-and-Best-Practices/281-Cryptography-Basics.md) (AES và RSA), [302-HTTPS.md](302-HTTPS.md)
- **Concept**: Ephemeral Diffie-Hellman, TLS 1.3, 1-RTT.
