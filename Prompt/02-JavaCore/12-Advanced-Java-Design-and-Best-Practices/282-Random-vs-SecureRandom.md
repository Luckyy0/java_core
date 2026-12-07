```yaml
Difficulty: Easy
Prerequisites:
  - 280-Java-Security-Basics
Estimated Reading Time: 10 min
Estimated Practice Time: 5 min
Interview Frequency: Low (Thường hỏi trong các dự án làm về Security hoặc Sinh mã OTP)
Production Importance: High (Dùng sai sẽ làm lộ mã Reset Password hoặc Session ID)
Java Version:
  - All versions
```

# 282 - Xúc Xắc Của Chúa (Random vs SecureRandom) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Máy tính không thể tự tạo ra sự ngẫu nhiên thực sự (True Random), bởi vì máy tính chỉ biết chạy theo các câu lệnh đã lập trình sẵn. Sự "ngẫu nhiên" mà bạn thấy trong code chỉ là "Giả ngẫu nhiên" (Pseudo-Random) sinh ra từ một công thức toán học.

Trong Java, dùng `java.util.Random` để sinh mã OTP, Token hay Mật khẩu là một lỗ hổng bảo mật chết người. Hacker có thể dự đoán chính xác con số tiếp theo sẽ là gì!

Kết thúc bài học, bạn sẽ phân biệt được Pseudo-Random và Cryptographically Secure Pseudo-Random (CSPRNG), hiểu vì sao `SecureRandom` lại chậm, và cách sinh số ngẫu nhiên an toàn tuyệt đối.

---

## 2. Kẻ Dễ Đoán: `java.util.Random` (PRNG)

Lớp `Random` của Java sử dụng thuật toán LCG (Linear Congruential Generator).
Nó cần một Hạt giống (Seed) ban đầu (thường là thời gian của hệ thống: `System.currentTimeMillis()`). Từ Seed này, nó cộng trừ nhân chia để ra số thứ nhất. Lấy số thứ nhất cộng trừ nhân chia tiếp để ra số thứ hai.

**Tại sao nó nguy hiểm?**
Thuật toán này chỉ có 48-bit seed. Nếu Hacker biết được 2 con số ngẫu nhiên liên tiếp vừa được sinh ra, Hacker có thể giải hệ phương trình, tìm ngược ra cái Seed hiện tại của máy chủ. Từ đó, Hacker dự đoán chính xác 100% TẤT CẢ các con số sẽ được sinh ra tiếp theo. 
Nếu bạn dùng `Random` để sinh mã Reset Password, Hacker tự gửi yêu cầu reset pass cho hắn (lấy 2 mẫu thử), sau đó gửi yêu cầu reset pass cho tài khoản của bạn. Hắn sẽ biết chính xác mã OTP gửi vào điện thoại bạn là số mấy!

**Khi nào nên dùng `Random`?**
- Khi làm game (Xác suất rớt đồ, xúc xắc), sinh dữ liệu giả (Mock data), hoặc thuật toán chia tải (Load balancing). Vì nó **RẤT NHANH**.

---

## 3. Lô Cốt Bất Khả Xâm Phạm: `java.security.SecureRandom` (CSPRNG)

`SecureRandom` sử dụng bộ sinh số giả ngẫu nhiên an toàn về mặt mật mã (CSPRNG).

Thay vì chỉ dùng Thời gian (Time) làm Seed, nó thu thập **Entropy (Độ hỗn loạn)** từ Hệ điều hành (OS). 
Entropy là gì? Đó là các nhiễu loạn vật lý không thể đoán trước: Tiếng ồn của quạt tản nhiệt, tốc độ quay của ổ cứng, khoảng cách nano-giây giữa 2 lần gõ phím của người dùng, hoặc tín hiệu nhiễu từ cổng mạng. OS gom tất cả đống rác vật lý đó lại để làm Hạt giống (Seed). Ngay cả chúa cũng không thể đoán được.

```java
import java.security.SecureRandom;

// Khởi tạo
SecureRandom secureRandom = new SecureRandom();

// Sinh một mảng byte cực kỳ an toàn (Dùng làm Salt cho Mật khẩu hoặc Session ID)
byte[] salt = new byte[16];
secureRandom.nextBytes(salt);

// Sinh mã OTP 6 số
int otp = 100000 + secureRandom.nextInt(900000);
```

**Khi nào bắt buộc phải dùng `SecureRandom`?**
- Sinh mã OTP, Token, Session ID.
- Sinh Khóa mã hóa (AES Key, RSA Key).
- Sinh Salt để băm mật khẩu.

---

## 4. Vấn Đề Hiệu Năng (Vụ Kẹt Xe `/dev/random`)

Vì `SecureRandom` phụ thuộc vào OS để nhặt "Rác vật lý" (Entropy), nên nó bị một nhược điểm chí mạng trên hệ điều hành Linux: **Chậm và Treo (Blocking)**.

Trên Linux, có 2 nguồn cung cấp rác vật lý:
- `/dev/random`: Đảm bảo độ ngẫu nhiên siêu cao. Nhưng nếu OS thu thập rác không kịp (Hệ thống Server không có chuột, bàn phím, chả ai thao tác gì nên quá tĩnh lặng), nó sẽ bị CẠN KIỆT (Entropy Exhaustion). Lúc này `SecureRandom` gọi lấy số, OS sẽ BLOCK (treo) cái Thread của bạn lại, bắt chờ vài giây đến khi có đủ rác mới sinh số tiếp. Gây sập cả server Tomcat lúc khởi động!
- `/dev/urandom` (Unblocked Random): Vẫn bảo mật, nhưng không bao giờ bị treo. Nếu cạn rác, nó sẽ dùng rác cũ trộn bằng thuật toán để nhả số liên tục. Tốc độ rất nhanh.

**Giải pháp cho Server Java (Linux):**
Luôn cấu hình JVM sử dụng `/dev/urandom` bằng cách thêm tham số lúc chạy:
`java -Djava.security.egd=file:/dev/./urandom -jar myapp.jar`
*(Dấu `./` là mẹo để vượt qua một bug ẩn của các bản Java cũ).*

---

## 5. Interview Questions

**1. [Lý Thuyết] Nếu tạo ra 2 đối tượng `java.util.Random` với cùng một tham số Seed khởi tạo (Ví dụ: `new Random(12345)`), điều gì sẽ xảy ra với các số được sinh ra?**
- **Giải thích**: Hai đối tượng Random đó sẽ sinh ra **chuỗi số hoàn toàn giống hệt nhau** theo đúng một thứ tự. Ví dụ số đầu tiên của cả hai đều là 84, số thứ hai đều là 29. Đây chính là bản chất của "Giả ngẫu nhiên" (Pseudo-random) - nó là một hàm toán học tất định (Deterministic). Điều này rất hữu ích trong Test hoặc tái lập lại các kịch bản game (Replay), nhưng lại thảm họa trong bảo mật.

**2. [Mã Nguồn] `ThreadLocalRandom` trong Java 7+ sinh ra để giải quyết vấn đề gì? Nó có an toàn để sinh Token không?**
- **Giải thích**: 
  - `java.util.Random` là Thread-safe (nhiều luồng dùng chung 1 object Random được). Tuy nhiên, vì Thread-safe nên bên trong nó phải dùng cơ chế CAS (Compare-And-Swap) để cập nhật cái Seed liên tục. Nếu 100 luồng cùng thi nhau xin số ngẫu nhiên từ 1 object `Random`, nó sẽ xảy ra hiện tượng Tắc nghẽn (Contention), làm giảm hiệu năng nghiêm trọng.
  - `ThreadLocalRandom.current().nextInt()` giải quyết vấn đề này bằng cách cấp cho MỖI luồng một cái Seed riêng biệt, không ai tranh giành của ai -> Hiệu năng cực cao trong môi trường Multi-threading.
  - Tuy nhiên, nó vẫn dùng thuật toán LCG giống như `Random` thường, tức là **KHÔNG AN TOÀN**. Không được dùng nó để sinh Token hay Password.

---

## 6. References & Cross References
- **See Also**: [281-Cryptography-Basics.md](281-Cryptography-Basics.md), [139-ThreadLocal.md](../10-Concurrency-Multithreading/199-ThreadLocal.md)
- **Concept**: Entropy, PRNG vs CSPRNG.
