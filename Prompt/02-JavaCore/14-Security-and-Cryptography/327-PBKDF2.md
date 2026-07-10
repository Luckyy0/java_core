```yaml
Difficulty: Medium
Prerequisites:
  - 310-SHA
  - 322-KeyFactory
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Lý thuyết lõi về băm mật khẩu)
Interview Frequency: Medium (Thường bị hỏi vì sao không dùng SHA-256 để băm mật khẩu)
Production Importance: High
Java Version:
  - All versions
```

# 327 - Nghệ Thuật Câu Giờ (PBKDF2) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong Bài 310, chúng ta đã khẳng định: **Dùng SHA-256 để băm mật khẩu người dùng lưu vào Database là TỰ SÁT.**
Lý do không phải vì SHA-256 dễ bị đảo ngược, mà là vì nó CHẠY QUÁ NHANH. Máy đào Bitcoin có thể tính được hàng nghìn tỷ mã băm SHA-256 mỗi giây. Nếu Hacker dùng máy đó để chạy tấn công Vét cạn (Brute-force) kết hợp Rainbow Table, hắn có thể dò ra toàn bộ mật khẩu trong DB của bạn trong nháy mắt.

Để băm mật khẩu an toàn, chúng ta cần một thuật toán CHẠY CHẬM. Chậm đến mức Hacker phải mất 10,000 năm mới vét cạn xong.
Thuật toán kinh điển nhất để làm việc này là **PBKDF2 (Password-Based Key Derivation Function 2)**.

Kết thúc bài học, bạn sẽ hiểu 2 yếu tố vàng trong băm mật khẩu: Muối (Salt) và Số vòng lặp (Work Factor / Iterations).

---

## 2. Kỹ Thuật Rắc Muối (Salting)

**Rainbow Table** là một cuốn từ điển khổng lồ do Hacker soạn sẵn. Hắn tính trước mã băm SHA-256 của 10 tỷ mật khẩu phổ biến nhất thế giới và lưu vào 1 cái bảng. Khi hack được DB của bạn, hắn chỉ việc dò xem chuỗi mã băm trong DB có nằm trong bảng không.

Để chống lại trò này, hệ thống của bạn phải Rắc thêm Muối.
- Khi người dùng đăng ký mật khẩu `"123456"`.
- Hệ thống tự sinh ra một chuỗi ngẫu nhiên 16 bytes (Ví dụ: `rX9a...`), gọi là **Salt**.
- Hệ thống ghép chúng lại: `"123456" + "rX9a..."`. RỒI MỚI đem đi băm.
- Trong Database, bạn phải lưu CẢ 2 thứ: Cột `hash_password` và cột `salt`.

**Hiệu quả:**
Vì mỗi user có một hạt muối (Salt) khác nhau hoàn toàn. Hacker không thể dùng lại cái cuốn từ điển Rainbow Table cất công soạn sẵn được nữa. Hắn bắt buộc phải lập lại 1 cuốn từ điển mới cho RIÊNG cái hạt muối của User này. Nếu DB có 1 triệu User, Hacker phải lập 1 triệu cuốn từ điển => Bất khả thi về dung lượng ổ cứng.

---

## 3. Nghệ Thuật Câu Giờ (Iterations)

Muối chỉ chống được Rainbow Table, nhưng Hacker vẫn có thể dùng GPU để tấn công Brute-force trực tiếp (Thử từng pass một, ghép với cái Salt lấy được trong DB). Vì GPU quá mạnh, hắn vẫn có thể thử 1 tỷ pass/giây.

**Giải pháp của PBKDF2:** Băm lồng nhau hàng chục ngàn lần.
Thay vì băm 1 lần: `Hash(Pass + Salt)`.
PBKDF2 sẽ làm như sau:
```java
// Lặp lại quá trình băm liên tục 65,536 lần
byte[] result = Hash(Pass + Salt);
for (int i = 0; i < 65535; i++) {
    result = Hash(result);
}
```
**Hiệu quả (Work Factor):**
- Đối với Server của bạn: Việc chạy vòng lặp 65,536 lần chỉ tốn khoảng **50 mili-giây**. Khi User bấm nút Đăng nhập, User phải đợi thêm 50 mili-giây, hoàn toàn không cảm nhận được độ trễ.
- Đối với Hacker: Khi hắn chạy Brute-force để thử 1 tỷ mật khẩu. Đáng lẽ ra hắn tốn 1 giây, bây giờ hắn phải tốn: $1 \text{ giây} \times 65,536 \text{ lần} = 18 \text{ tiếng}$ cho mỗi đợt vét cạn! Nếu tăng số vòng lặp lên 310,000 lần (Khuyến cáo của OWASP năm 2023), Hacker sẽ bỏ cuộc vì chi phí tiền điện chạy GPU cao hơn cả giá trị của Data.

---

## 4. Ứng Dụng Trong Thực Tế

Trong Java, thuật toán PBKDF2 được hỗ trợ mặc định thông qua lớp `SecretKeyFactory` (Đã có code thực hành đầy đủ ở **Bài 322**).

Chuẩn công nghiệp thường dùng hiện nay là thuật toán: `PBKDF2WithHmacSHA256`.

Trong Spring Security, nếu bạn không muốn dùng thuật toán đời mới, bạn có thể cấu hình dùng PBKDF2 làm bộ mã hóa mật khẩu mặc định (Rất phổ biến ở các hệ thống ngân hàng làm từ năm 2015 trở về trước):
```java
// Khởi tạo PBKDF2 encoder với cấu hình chuẩn
Pbkdf2PasswordEncoder encoder = new Pbkdf2PasswordEncoder(
    "secret-pepper", // Hạt tiêu (Secret Key toàn cục - tùy chọn)
    16,              // Chiều dài Salt
    310000,          // Số vòng lặp (Iterations)
    Pbkdf2PasswordEncoder.SecretKeyFactoryAlgorithm.PBKDF2WithHmacSHA256
);
```

---

## 5. Interview Questions

**1. [Bảo Mật] Tại sao "Salt" được lưu công khai dưới dạng Text trần (Cleartext) ngay bên cạnh cột Password Hash trong Database? Nếu Hacker lấy được cả Hash lẫn Salt thì Salt còn tác dụng gì không?**
- **Giải thích**: 
Salt (Muối) KHÔNG PHẢI LÀ MẬT KHẨU (Secret). Nó không cần phải giấu.
Mục đích duy nhất của Salt là đảm bảo **Tính độc nhất (Uniqueness)** cho bản băm, nhằm VÔ HIỆU HÓA các Bảng tra cứu (Rainbow Table) được biên dịch sẵn của Hacker. 
Kể cả khi Hacker cầm trong tay cả cục Salt, Hacker vẫn PHẢI TỰ ĐỘNG CHẠY MÁY TÍNH để băm lại từ đầu (Kết hợp Brute-force + Vòng lặp PBKDF2 tốn thời gian). Hacker không thể "ăn sẵn" kết quả từ Bảng tra cứu trước đây. Do đó, lưu Salt dạng Cleartext trong DB là hoàn toàn chuẩn mực và đúng thiết kế.

**2. [Xu Hướng] OWASP hiện tại vẫn chấp nhận PBKDF2, nhưng họ lại khuyến cáo nên chuyển sang dùng BCrypt hoặc Argon2 (Bài tiếp theo). Nhược điểm chí mạng của PBKDF2 so với BCrypt là gì?**
- **Giải thích**: 
PBKDF2 là thuật toán dựa trên vòng lặp của hàm băm (HMAC). Nó tiêu tốn cực kì nhiều **Xung nhịp CPU (CPU-hard)**.
Tuy nhiên, Hacker không dùng CPU để bẻ khóa. Hacker dùng **GPU (Card màn hình)** hoặc máy đào Coin chuyên dụng (ASIC). Các kiến trúc này có hàng ngàn lõi song song, chúng tối ưu hóa cho phép tính băm nhanh gấp hàng vạn lần CPU thường. Do đó, sức mạnh câu giờ của PBKDF2 bị sụt giảm nghiêm trọng khi đối đầu với GPU.
Trong khi đó, BCrypt và Argon2 (Sẽ học) không chỉ tốn CPU, mà nó còn **NGỐN RAM (Memory-hard)**. Mạch ASIC và GPU có rất ít RAM nội bộ, nên khi chạy BCrypt, GPU của Hacker bị thắt cổ chai ở RAM và chậm lại như rùa bò, giúp bảo vệ mật khẩu hiệu quả hơn hàng ngàn lần.

---

## 6. References & Cross References
- **See Also**: [322-KeyFactory.md](322-KeyFactory.md) (Code thực hành PBKDF2), [328-BCrypt.md](328-BCrypt.md) (Đối thủ ngốn RAM).
- **Concept**: Salting, Iterations (Work Factor), Rainbow Table Attack, GPU Brute-force.
