```yaml
Difficulty: Easy
Prerequisites:
  - 308-Java-Security-Architecture
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Lý thuyết nền tảng)
Interview Frequency: Medium
Production Importance: High
Java Version:
  - All versions
```

# 312 - Chìa Khóa Trao Tay (Symmetric Encryption) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mã hóa 2 chiều (Mã hóa và Giải mã) được chia làm 2 trường phái lớn: **Mã hóa Đối xứng (Symmetric)** và **Mã hóa Bất đối xứng (Asymmetric)**.

Trong bài học này, chúng ta sẽ tìm hiểu về người anh cả: Mã hóa Đối xứng. Nó là phương pháp mã hóa lâu đời nhất trong lịch sử nhân loại (Bắt nguồn từ Mật mã Caesar thời La Mã cổ đại). 
Tuy cổ điển, nhưng nhờ tốc độ tính toán cực kỳ khủng khiếp, nó vẫn đang gánh vác 99% lượng dữ liệu truyền tải trên toàn cầu hiện nay (Bao gồm cả bộ phim Netflix bạn vừa xem tối qua).

Kết thúc bài học, bạn sẽ hiểu ưu nhược điểm của Mã hóa Đối xứng, và phân biệt được 2 cơ chế xử lý cốt lõi: Block Cipher và Stream Cipher.

---

## 2. Mã Hóa Đối Xứng Là Gì?

Trong mật mã học đối xứng, người Gửi và người Nhận phải sử dụng **CÙNG MỘT CÁI CHÌA KHÓA DUY NHẤT** (Shared Secret Key).
- Người Gửi dùng chìa khóa đó để khóa (Mã hóa) dữ liệu.
- Người Nhận dùng CHÍNH chìa khóa đó để mở (Giải mã) dữ liệu.

Ví dụ: Bạn zip một thư mục báo cáo lương và đặt mật khẩu là `123456`. Gửi file zip đó cho sếp. Sếp muốn mở ra xem thì bắt buộc cũng phải gõ pass `123456`. (WinRAR chính là mã hóa đối xứng AES).

### Ưu điểm tuyệt đối: Tốc độ
Toán học của Mã hóa đối xứng rất đơn giản (Chủ yếu là các phép toán XOR, dịch bit). Một chiếc CPU điện thoại bình thường cũng có thể mã hóa/giải mã hàng Gigabytes dữ liệu mỗi giây mà không hề bị nóng máy. Nó **nhanh hơn hàng ngàn lần** so với Mã hóa Bất đối xứng.

### Nhược điểm tử huyệt: Bài toán phân phối khóa
Làm sao để Sếp biết mật khẩu là `123456`?
- Nếu bạn nhắn tin mật khẩu qua Zalo, nhân viên IT của Zalo có thể đọc lén.
- Nếu bạn hét to trong phòng họp, nhân viên khác nghe thấy.
Nói cách khác, **việc chia sẻ cái Chìa khóa duy nhất đó qua môi trường mạng là không an toàn**. (Đó là lý do người ta phải sáng chế ra Mã hóa Bất đối xứng RSA để trao đổi khóa - Học ở Bài 303 và 315).

---

## 3. Hai Cơ Chế Hoạt Động (Block vs Stream)

Mã hóa đối xứng được chia làm 2 họ dựa trên cách nó "Nhai" dữ liệu.

### 1. Block Cipher (Mã hóa theo khối)
- **Cách hoạt động:** Dữ liệu thô (Ví dụ 1 File) sẽ bị chặt ra thành các cục (Block) bằng nhau. Ví dụ cục 16 Bytes (128 bits). Hàm mã hóa sẽ nuốt trọn 16 Bytes này, nhai 1 lần, rồi nhả ra 16 Bytes đã mã hóa. Sau đó mới nhai cục tiếp theo.
- **Đại diện tiêu biểu:** **AES** (Chuẩn quốc tế hiện tại), **DES** (Chuẩn đã chết).
- **Vấn đề:** Nếu File của bạn dài 17 Bytes. Cục đầu tiên nhét vừa 16 Bytes. Cục thứ hai bị dư 1 Byte, còn 15 Bytes trống. Cỗ máy Block Cipher sẽ CẤM CHẠY nếu cục không đầy! Do đó, người ta đẻ ra khái niệm **Padding (Đệm)** - Tự động độn thêm dữ liệu rác vào cuối để cho tròn khối trước khi mã hóa.

### 2. Stream Cipher (Mã hóa theo luồng)
- **Cách hoạt động:** Giống như một dòng suối chảy liên tục. Nó không cần chặt khối, cũng không cần đệm (No Padding). Hàm mã hóa sẽ ăn từng Byte một (hoặc từng bit một) và nhả ra ngay lập tức.
- **Đại diện tiêu biểu:** **ChaCha20** (Thuật toán siêu việt do Google hậu thuẫn), **RC4** (Đã chết).
- **Ưu điểm:** Cực kỳ phù hợp cho các thiết bị di động cấu hình yếu, IoT, hoặc Livestreaming (Băng thông đến đâu giải mã đến đó, không cần chờ gom đủ khối).

---

## 4. Ứng Dụng Trong Thực Tế

- **Bảo vệ ổ cứng:** BitLocker (Windows) hay FileVault (Mac) sử dụng AES để mã hóa toàn bộ ổ cứng vật lý. Tốc độ cao giúp bạn không cảm thấy độ trễ khi copy file.
- **Bảo vệ kết nối (HTTPS/TLS):** Sau khi bắt tay xong, toàn bộ dữ liệu Web được mã hóa bằng AES hoặc ChaCha20 (Bài 303).
- **Lưu trữ bảo mật trong Database:** Trong Java, nếu bạn muốn lưu Thẻ tín dụng, Số căn cước công dân vào DB, bạn sẽ phải dùng Class `Cipher` cấu hình chạy thuật toán AES để mã hóa đối xứng.

---

## 5. Interview Questions

**1. [Thiết Kế] Tại sao Google lại thúc đẩy việc thay thế AES bằng thuật toán ChaCha20 trên các thiết bị di động Android đời cũ?**
- **Giải thích**: AES là một Block Cipher mạnh, nhưng toán học của nó đòi hỏi nhiều xung nhịp CPU. Các dòng chip Intel/AMD hiện đại và điện thoại Flagship có tích hợp sẵn tập lệnh phần cứng (AES-NI) giúp giải mã AES bằng phần cứng cực nhanh không tốn Pin.
Nhưng trên các điện thoại Android giá rẻ, chip xử lý không có phần cứng hỗ trợ AES. Việc giải mã AES bằng phần mềm làm máy cực kỳ nóng và ngốn Pin. ChaCha20 là một Stream Cipher, toán học của nó đơn giản hơn rất nhiều. Chạy bằng phần mềm thuần túy trên chip cùi bắp, ChaCha20 nhanh gấp 3 lần AES mà vẫn đảm bảo độ an toàn tương đương. (Hiện tại chuẩn TLS 1.3 hỗ trợ cả AES và ChaCha20).

**2. [Mã Nguồn] Nếu tôi có đoạn code Java: `Cipher c = Cipher.getInstance("AES");`, hệ thống sẽ chạy AES theo cơ chế Block Cipher. Vậy nếu dữ liệu đầu vào của tôi không chia hết cho 16 bytes thì Java xử lý thế nào?**
- **Giải thích**: 
Khi gọi `getInstance("AES")`, đằng sau lớp vỏ, Java mặc định sẽ ngầm hiểu thành cấu hình đầy đủ là `AES/ECB/PKCS5Padding`.
Trong đó, **PKCS5Padding** chính là thuật toán Đệm. Nó sẽ tự động tính toán số bytes còn thiếu để tròn khối 16 bytes, và nhét các bytes ảo vào cuối cùng trước khi mã hóa. Khi giải mã, Java cũng tự động phát hiện ra các bytes đệm này và cắt vứt chúng đi, trả lại cho bạn chuỗi nguyên vẹn ban đầu. Nếu bạn không muốn Java tự độn thêm, bạn phải cấu hình tường minh là `AES/ECB/NoPadding`, nhưng lúc này ném data bị lẻ khối vào nó sẽ văng Exception.

---

## 6. References & Cross References
- **See Also**: [313-AES.md](313-AES.md) (Thực hành code AES), [315-Asymmetric-Encryption.md](315-Asymmetric-Encryption.md) (Mã hóa bất đối xứng).
- **Concept**: Block Cipher vs Stream Cipher, Padding, Symmetric Key.
