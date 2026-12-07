```yaml
Difficulty: Medium
Prerequisites:
  - 312-Symmetric-Encryption
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Lý thuyết nền tảng)
Interview Frequency: High (Hỏi về bài toán trao đổi khóa)
Production Importance: High
Java Version:
  - All versions
```

# 315 - Hai Chìa Khóa (Asymmetric Encryption) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mã hóa Đối xứng (Bài 312) vướng phải một bài toán bất khả thi (Key Distribution Problem): Làm sao để Server ở Mỹ gửi cái chìa khóa bí mật cho Điện thoại của bạn ở Việt Nam mà không bị Hacker chặn giữa đường copy lại? 

Năm 1976, khái niệm **Mã hóa Bất đối xứng (Asymmetric Encryption)** - hay còn gọi là **Mã hóa Khóa công khai (Public-Key Cryptography)** - ra đời, tạo ra một cuộc cách mạng thay đổi hoàn toàn cục diện an ninh mạng thế giới.

Kết thúc bài học, bạn sẽ hiểu nguyên lý "Ổ khóa mở" và "Chìa khóa riêng", 2 công dụng thần thánh của nó, và lý do vì sao nó lại tốn CPU đến mức chỉ được dùng trong 1 giây đầu tiên.

---

## 2. Nguyên Lý Khóa Công Khai

Mã hóa Bất đối xứng hoạt động dựa trên cơ chế: Nó KHÔNG tạo ra 1 chìa khóa. Nó tạo ra **1 CẶP KHÓA (Key Pair)** có liên kết toán học chặt chẽ với nhau:
1. **Public Key (Khóa Công Khai):** Không cần giấu. Bạn có thể in nó lên danh thiếp, dán lên Facebook, gửi cho toàn thế giới. Bất kì ai cũng có thể dùng nó.
2. **Private Key (Khóa Riêng Tư):** TUYỆT ĐỐI BÍ MẬT. Nằm im trên Server (hoặc trong KeyStore) và không bao giờ được gửi qua mạng.

**Sự kỳ diệu của Toán học (Trapdoor Function):**
- Cái gì MÃ HÓA bằng Public Key -> CHỈ CÓ THỂ GIẢI MÃ BẰNG Private Key.
- Ngược lại: Cái gì MÃ HÓA bằng Private Key -> CHỈ CÓ THỂ GIẢI MÃ BẰNG Public Key.

---

## 3. Hai Công Dụng Thần Thánh

Nhờ tính chất trên, Mã hóa Bất đối xứng giải quyết được 2 bài toán lớn nhất của Internet.

### Công dụng 1: Bảo mật thư tín (Encryption)
- **Mục đích:** Client muốn gửi mật khẩu ngân hàng cho Server một cách an toàn.
- **Cách làm:** 
  - Server vứt cái Public Key ra giữa mạng Internet. 
  - Client lấy Public Key đó, nhét mật khẩu vào rồi Đóng ổ khóa (Mã hóa). 
  - Gửi cục dữ liệu đã mã hóa qua mạng.
  - *Sự vi diệu:* Ngay cả Hacker bắt được Public Key và cục dữ liệu đó cũng KHÔNG THỂ giải mã được (Ngay cả cái máy tính vừa mã hóa cũng không thể giải mã được chính nó!).
  - CHỈ CÓ DUY NHẤT SERVER (người duy nhất cầm Private Key) mới có khả năng mở cái khóa đó ra để lấy mật khẩu.

### Công dụng 2: Chữ ký số (Digital Signature)
- **Mục đích:** Server muốn gửi 1 cái Thông báo, làm sao để Client biết CHẮC CHẮN thông báo đó là do chính Server phát hành chứ không phải Hacker giả mạo?
- **Cách làm:**
  - Server viết Thông báo, rồi lấy **Private Key của mình** Đóng ổ khóa (Ký tên) vào thông báo đó.
  - Gửi thông báo kèm ổ khóa qua mạng.
  - *Sự vi diệu:* Client lấy Public Key của Server (Mà mọi người đều biết) chọc vào cái ổ khóa đó. Nếu Ổ KHÓA MỞ RA ĐƯỢC -> Chứng tỏ 100% người Khóa ổ khóa đó phải là người cầm Private Key (Tức là Server thật). Nếu Hacker giả mạo dùng Private key dỏm của hắn, thì Public Key thật sẽ không bao giờ mở ra được.
  *(Chi tiết sẽ học ở Bài 319).*

---

## 4. Nhược Điểm Chí Mạng: Tốc Độ Rùa Bò

Trong khi thuật toán đối xứng (AES) chỉ dùng phép toán dịch bit, đảo bit vô cùng đơn giản.
Mã hóa Bất đối xứng (như RSA, ECC) sử dụng các phép toán Đại số khổng lồ (Lũy thừa, modulo của những số nguyên tố dài 2048-bits). 

CPU máy tính phải cày cuốc cực kì vất vả để làm toán. **Mã hóa Bất đối xứng CHẬM HƠN Mã hóa Đối xứng từ 1,000 đến 10,000 lần!**

**Hệ quả:**
- Không ai dùng mã hóa Bất đối xứng để mã hóa 1 bức ảnh, 1 file Video, hay toàn bộ mã HTML của 1 trang web.
- Nó chỉ được dùng ĐỂ MÃ HÓA MỘT CHUỖI VĂN BẢN RẤT NHỎ (Ví dụ: Mã hóa đúng cái mật khẩu `Pre-Master Secret` để ném cho nhau trong quá trình TLS Handshake - Xem Bài 303). 
- Sau khi trao đổi khóa tạm xong, 2 bên vứt RSA đi và quay lại dùng AES tốc độ cao.

---

## 5. Interview Questions

**1. [Lý Thuyết] Nếu Public Key có thể công khai cho tất cả mọi người, Hacker (Bob) có thể tạo ra một cặp Key của hắn, rồi gửi cái Public Key đó cho Nạn nhân (Alice) và mạo danh hắn là Ngân hàng không? Nếu có, hệ thống làm sao để chặn trò lừa này?**
- **Giải thích**: Hacker HOÀN TOÀN CÓ THỂ lừa được Alice nếu chỉ dùng thuật toán Bất đối xứng trần trụi. Hacker gửi Public Key cho Alice, bảo "Tao là Ngân hàng đây". Alice tưởng thật, mã hóa mật khẩu bằng khóa của Hacker, gửi đi. Hacker dùng Private Key của hắn để giải mã và cướp tài khoản.
Để chặn trò lừa này, **Hệ thống Chứng chỉ Số X.509 (Bài 304)** ra đời. 
Ngân hàng không tự vứt Public Key thẳng cho Alice. Ngân hàng đưa Public Key cho Cơ quan Nhà nước (CA) đóng mộc xác nhận. CA gộp Public Key và tên Ngân Hàng thành một tờ Chứng Chỉ, rồi CA dùng Private Key của CA để ký lên đó. 
Alice nhận chứng chỉ, tra vào danh sách CA mặc định trong máy tính để xem mộc CA có chuẩn không, từ đó mới dám tin Public Key trong tờ giấy đó là của Ngân hàng thật.

**2. [Toán học] Giải thích đơn giản "Hàm cửa sập" (Trapdoor function) là gì trong ngữ cảnh mã hóa Bất đối xứng?**
- **Giải thích**: Hàm cửa sập là một bài toán vô cùng dễ tính toán theo một chiều, nhưng gần như Bất khả thi để tính ngược lại, TRỪ KHI bạn có một thông tin bí mật (Cửa sập).
Ví dụ trong RSA: Việc nhân 2 số nguyên tố siêu lớn (2048 bits) với nhau để ra 1 con số khổng lồ mất 1 mili-giây. (Hàm xuôi).
Nhưng cho bạn một con số khổng lồ, bắt bạn rã ngược lại xem nó là tích của 2 số nguyên tố nào, siêu máy tính cũng phải tính mất tỷ năm. (Hàm ngược).
Tuy nhiên, nếu tôi cung cấp cho bạn 1 cái "Cửa sập" (Private Key), bài toán rã ngược bỗng nhiên được giải quyết chỉ trong 1 mili-giây. Đây là nền tảng toán học của toàn bộ thế giới bảo mật hiện nay.

---

## 6. References & Cross References
- **See Also**: [316-RSA.md](316-RSA.md) (Thuật toán thực tế), [303-SSL-TLS.md](../13-Java-Networking/303-SSL-TLS.md) (TLS Handshake).
- **Concept**: Public Key, Private Key, Key Distribution Problem.
