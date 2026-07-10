```yaml
Difficulty: Medium
Prerequisites:
  - 328-BCrypt
  - 329-SCrypt
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Chứng tỏ ứng viên có cập nhật công nghệ mới)
Production Importance: Extreme (Chuẩn vàng hiện tại)
Java Version:
  - All versions
```

# 330 - Kẻ Hủy Diệt (Argon2) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mặc dù SCrypt (Bài 329) rất mạnh trong việc chống lại chip ASIC bằng cách ngốn RAM. Nhưng nó lại có một lỗ hổng thiết kế: Nó rất dễ bị tấn công bởi kiểu tấn công Cache-timing (Canh me thời gian truy xuất bộ nhớ đệm).

Năm 2013, thế giới Mật mã học tổ chức một cuộc thi toàn cầu mang tên **Password Hashing Competition (PHC)** để tìm ra thuật toán băm mật khẩu tối thượng. 
Tháng 7 năm 2015, **Argon2** đã chính thức giành chiến thắng và trở thành Tiêu chuẩn Vàng (Gold Standard) cho việc lưu trữ mật khẩu trên toàn thế giới tính đến thời điểm hiện tại.

Kết thúc bài học, bạn sẽ hiểu 3 biến thể của Argon2, tại sao Spring Security 5 lại chọn nó làm mặc định, và cách tích hợp nó vào Java.

---

## 2. Các Biến Thể Của Argon2

Argon2 được thiết kế vô cùng tinh xảo để chống lại CẢ HAI mối đe dọa lớn nhất: Tấn công bằng GPU/ASIC (Nhờ ngốn RAM như SCrypt) VÀ Tấn công Cache-timing (Bằng cách không dùng mảng truy xuất ngẫu nhiên).

Nó chia làm 3 phiên bản, phục vụ cho 3 mục đích khác nhau:
1. **Argon2d (Tối đa hóa kháng GPU):** Chữ "d" nghĩa là *Data-depending* (Phụ thuộc dữ liệu). Nó truy xuất RAM cực kỳ khốc liệt, chống GPU siêu việt. NHƯNG nó lại bị lỗi Cache-timing (Giống SCrypt). Thường dùng làm thuật toán Đào tiền ảo (Proof of Work). Bị CẤM dùng để lưu mật khẩu.
2. **Argon2i (Tối đa hóa kháng Cache):** Chữ "i" nghĩa là *Independent* (Độc lập). Chống lại được Cache-timing tuyệt đối. Nhưng khả năng chống GPU yếu hơn Argon2d một chút.
3. **Argon2id (Tuyệt đỉnh dung hòa):** Nửa đầu thuật toán nó chạy cơ chế của bản "i", nửa sau nó chạy cơ chế của bản "d". => **Vừa chống Cache-timing hoàn hảo, vừa chống GPU tàn bạo.** Đây là phiên bản BẮT BUỘC SỬ DỤNG cho việc lưu mật khẩu.

---

## 3. Các Tham Số Cấu Hình

Argon2 là một cỗ máy có 3 núm vặn:
1. **M (Memory):** Số lượng RAM bắt buộc phải dùng (Ví dụ: 16 MB, 64 MB). Khuyến cáo nên cấu hình ở mức 16MB đến 64MB cho các ứng dụng Web thông thường.
2. **T (Time/Iterations):** Số vòng lặp (Giống Cost của BCrypt). Càng cao càng chậm.
3. **P (Parallelism):** Số luồng CPU (Thread) dùng để tính toán song song 1 mật khẩu. (Rất hay, giúp Server xịn chạy nhanh hơn mà Hacker vẫn vã mồ hôi).

---

## 4. Dùng Argon2 Trong Spring Security

Spring Security 5 trở lên đã tích hợp sẵn Argon2 thông qua class `Argon2PasswordEncoder`. 
*(Lưu ý: Bằng mặc định Spring vẫn dùng BCrypt, nhưng họ Recommend mạnh mẽ việc chuyển sang Argon2id nếu có thể).*

Bạn cần cài thêm thư viện JNA của BouncyCastle để chạy được Argon2:
```xml
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk15on</artifactId>
    <version>1.70</version> <!-- Thay bằng bản mới nhất -->
</dependency>
```

```java
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;

public class Argon2Demo {
    public static void main(String[] args) {
        
        // Khởi tạo Argon2id với cấu hình chuẩn an toàn hiện nay
        // Thông số: saltLength=16, hashLength=32, parallelism=1, memory=16384 (16MB), iterations=2
        Argon2PasswordEncoder encoder = new Argon2PasswordEncoder(
                16, 32, 1, 16384, 2);

        String rawPass = "SieuMatKhauTheKy21!";
        String hash = encoder.encode(rawPass);
        
        System.out.println("Argon2 Hash: " + hash);
        // Chuỗi sinh ra sẽ trông như thế này:
        // $argon2id$v=19$m=16384,t=2,p=1$c2FsdHNhbHQ...$hashhashhash...

        boolean isMatch = encoder.matches(rawPass, hash);
        System.out.println("Hợp lệ? " + isMatch);
    }
}
```

---

## 5. Interview Questions

**1. [Thiết Kế] Tại sao chuẩn vàng của ngành bảo mật là Argon2, nhưng khi dùng Spring Boot (Bản mới nhất), hàm `PasswordEncoderFactories.createDelegatingPasswordEncoder()` vẫn ngầm định trả ra BCrypt làm thuật toán mặc định chứ không phải Argon2?**
- **Giải thích**: 
Điều này liên quan đến 2 yếu tố: **Tương thích lùi** và **Sự thiếu hụt thư viện**.
- BCrypt đã được dùng làm mặc định của Spring trong hơn 10 năm qua, nó quá ổn định và KHÔNG CẦN cài thêm thư viện bên thứ 3 nào.
- Argon2 yêu cầu phải tích hợp các thư viện chạy C/C++ dưới nền (JNI/JNA như BouncyCastle), việc này dễ gây lỗi Crash JVM trên các hệ điều hành lạ (Như Alpine Linux của Docker) nếu thiếu file thư viện C.
Do đó, để đảm bảo code "Chạy phát ăn ngay" trên mọi môi trường, Spring vẫn để BCrypt làm mặc định. Tuy nhiên, họ cung cấp sẵn class `Argon2PasswordEncoder` để các team có DevOps xịn tự tay bật nó lên (Opt-in).

**2. [Kiến Trúc] Lớp `DelegatingPasswordEncoder` của Spring Security có tác dụng gì khi lưu mật khẩu?**
- **Giải thích**: 
Nó sinh ra để giải quyết bài toán: **Nâng cấp thuật toán trong tương lai**.
Lớp này không thực sự tự băm mật khẩu, nó là 1 Tổng đài viên (Router). Khi bạn bảo nó băm, nó sẽ gán thêm cái TIỀN TỐ (Prefix) vào trước chuỗi băm.
Ví dụ: `{bcrypt}$2a$10$...` hoặc `{argon2}$argon2id$...`.
Khi User đăng nhập, Tổng đài viên sẽ nhìn vào cái `{prefix}` đó, để quyết định giao việc giải mã cho Class BCrypt hay Class Argon2.
Nhờ vậy, Database của bạn có thể chứa LẪN LỘN cả 3 chuẩn: PBKDF2 cũ, BCrypt vừa, và Argon2 mới. Hệ thống vẫn chạy trơn tru mà không văng lỗi!

---

## 6. References & Cross References
- **See Also**: [328-BCrypt.md](328-BCrypt.md), [329-SCrypt.md](329-SCrypt.md).
- **Concept**: Argon2id, Password Hashing Competition (PHC), DelegatingPasswordEncoder.
