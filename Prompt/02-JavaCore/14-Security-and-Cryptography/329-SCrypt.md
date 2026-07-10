```yaml
Difficulty: Medium
Prerequisites:
  - 328-BCrypt
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Lý thuyết lõi về băm mật khẩu)
Interview Frequency: Low
Production Importance: High (Chống lại ASIC)
Java Version:
  - All versions
```

# 329 - Đòn Đánh Bằng RAM (SCrypt) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mặc dù BCrypt (Bài 328) đã giúp làm chậm GPU rất nhiều so với PBKDF2 nhờ vào việc ngốn RAM. Tuy nhiên, giới Hacker đã tìm ra cách qua mặt BCrypt.
Hacker không dùng GPU máy tính thông thường nữa. Chúng bỏ ra hàng triệu đô la để thuê nhà máy ở Trung Quốc sản xuất riêng các **Chip ASIC** (Mạch tích hợp chuyên dụng). Các con chip ASIC này được thiết kế ĐỂ CHỈ LÀM ĐÚNG 1 VIỆC DUY NHẤT LÀ GIẢI MÃ BCRYPT. Chúng nhồi nhét cực nhiều RAM nhỏ vào thẳng trong nhân CPU, khiến BCrypt thất thủ trước ASIC.

Năm 2009, Colin Percival đã tạo ra **SCrypt** - Một thuật toán tàn bạo hơn BCrypt rất nhiều lần. 
Kết thúc bài học, bạn sẽ hiểu cơ chế Memory-Hard Function (Hàm ngốn RAM) đỉnh cao của SCrypt, khiến việc chế tạo chip ASIC bẻ khóa nó trở nên đắt đỏ đến mức phá sản.

---

## 2. Bản Chất Của SCrypt (Memory-Hard Function)

SCrypt không chỉ đòi hỏi CPU phải lặp lại thuật toán (CPU-bound) như PBKDF2. Nó được thiết kế là một thuật toán **Memory-hard (Nghiến RAM)**.

**Cơ chế hoạt động:**
- Khi chạy SCrypt, nó sẽ tạo ra một mảng dữ liệu rác CỰC KỲ KHỔNG LỒ (Ví dụ: 128 MB hoặc 1 GB) đẩy vào RAM.
- Sau đó, thuật toán sẽ liên tục **nhảy cóc (Random access)** đọc và ghi vào các vị trí ngẫu nhiên trong khối RAM khổng lồ đó.
- Việc nhảy cóc liên tục này khiến cho Bộ nhớ đệm (Cache L1/L2) của CPU trở nên vô dụng (Cache Miss). Máy tính bắt buộc phải lấy dữ liệu từ RAM thật (DDR4), và bị thắt cổ chai bởi tốc độ truyền tải của RAM.

**Sự thất bại của Hacker ASIC:**
Hacker muốn dùng ASIC để bẻ khóa SCrypt song song 10,000 lần/giây? 
Rất đơn giản, Hacker phải gắn **10,000 cục RAM x 128 MB = 1.2 Terabytes RAM** vào sát rạt con chip ASIC đó. 
Về mặt vật lý, việc chế tạo một con chip tích hợp hàng TB RAM băng thông cao là điều không tưởng và tốn kém hàng tỷ đô la. Hacker sẽ lỗ nặng nếu chế tạo máy đào SCrypt! (Đây cũng là lý do đồng tiền ảo Litecoin dùng SCrypt để chống lại nạn đào coin bằng ASIC).

---

## 3. Các Tham Số Của SCrypt

Khi khởi tạo SCrypt, bạn phải truyền vào 3 thông số tử thần (Thường gọi là N, r, p):
1. **N (CPU/Memory Cost):** Số mũ của 2 (VD: 16384). Tăng N sẽ làm tăng theo cấp số nhân CẢ TÀI NGUYÊN RAM LẪN CPU.
2. **r (Block Size):** Tinh chỉnh kích thước của khối RAM (Thường mặc định là 8).
3. **p (Parallelization):** Hệ số song song hóa (Thường là 1). Nếu Server của bạn có nhiều nhân CPU, bạn có thể tăng p lên để bắt SCrypt chạy đa luồng, làm giảm thời gian chờ của User thật.

*Lưu ý:* Khi cấu hình N quá cao (Ví dụ ép tốn 1GB RAM để băm 1 mật khẩu). Nếu Server bạn có 8GB RAM, mà 10 User đăng nhập cùng lúc, Server bạn sẽ chết đứng vì Full RAM! (Out of Memory). Hãy chọn N cẩn thận.

---

## 4. Dùng SCrypt Trong Spring Security

Cũng như BCrypt, SCrypt không có sẵn trong JCA mà được hỗ trợ hoàn hảo bởi Spring Security.

```java
import org.springframework.security.crypto.scrypt.SCryptPasswordEncoder;

public class SCryptDemo {
    public static void main(String[] args) {
        
        // Khởi tạo SCrypt với các thông số:
        // cpuCost = 16384, memoryCost = 8, parallelization = 1
        // Độ dài chuỗi hash = 32 bytes, độ dài salt = 16 bytes
        SCryptPasswordEncoder encoder = new SCryptPasswordEncoder(
                16384, 8, 1, 32, 16);

        String rawPass = "ToiLaHacker123";
        String hash = encoder.encode(rawPass);
        
        System.out.println("SCrypt Hash: " + hash);
        // Chuỗi sinh ra sẽ trông như thế này (Tự chứa thông số + Muối):
        // $e0801$I4O8QY1D2/J9vM6...

        boolean isMatch = encoder.matches(rawPass, hash);
        System.out.println("Hợp lệ? " + isMatch);
    }
}
```

---

## 5. Interview Questions

**1. [Lý thuyết] Phân biệt sự khác nhau giữa CPU-bound (PBKDF2) và Memory-bound (SCrypt)?**
- **Giải thích**: 
  - **CPU-bound (Phụ thuộc CPU)**: Thuật toán chỉ tốn vài Kilobytes RAM, nhưng bắt CPU chạy vòng lặp cực kì nhiều lần. Hacker dễ dàng khắc phục bằng cách mua các con chip siêu mạnh (ASIC) hoặc kết nối 1000 con GPU chạy song song (Vì tốn ít RAM nên chạy song song bao nhiêu cũng được). Điển hình là PBKDF2.
  - **Memory-bound (Phụ thuộc RAM)**: Thuật toán cố tình sinh ra cục rác khổng lồ nhồi vào RAM. Chạy chậm hay nhanh không phụ thuộc vào CPU mạnh hay yếu, mà phụ thuộc vào Tốc độ bus của RAM. Hacker dù có mua CPU mạnh tới đâu cũng bị nghẽn ở RAM. Hơn nữa, vì tốn quá nhiều RAM, Hacker không thể chạy song song 1000 luồng được (Sẽ bị thiếu RAM vật lý). Điển hình là SCrypt.

---

## 6. References & Cross References
- **See Also**: [328-BCrypt.md](328-BCrypt.md), [330-Argon2.md](330-Argon2.md) (Thuật toán kế nhiệm).
- **Concept**: Memory-hard function, ASIC Resistance.
