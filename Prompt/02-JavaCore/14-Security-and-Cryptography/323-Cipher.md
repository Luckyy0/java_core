```yaml
Difficulty: Medium
Prerequisites:
  - 313-AES
  - 316-RSA
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Tổng hợp kiến thức lõi)
Interview Frequency: High (Thường hỏi về Thread-Safety của Cipher)
Production Importance: High
Java Version:
  - All versions
```

# 323 - Trái Tim Của Mật Mã Học (Lớp Cipher) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Cho dù bạn dùng Mã hóa Đối xứng (AES) cực nhanh hay Bất đối xứng (RSA) siêu chậm, điểm đến cuối cùng của dữ liệu đều phải chạy qua một Cỗ máy xay duy nhất: Lớp `javax.crypto.Cipher`.

Trong các bài trước, chúng ta đã dùng `Cipher` như một cái máy đen (Blackbox). Ở bài này, chúng ta sẽ bóc trần vòng đời 3 bước nghiêm ngặt của `Cipher`, cách xử lý file khổng lồ không tốn RAM, và trả lời câu hỏi sinh tử: "Có nên đưa `Cipher` làm biến static để tăng tốc độ khởi tạo không?".

Kết thúc bài học, bạn sẽ nắm vững nghệ thuật điều khiển Cỗ máy Cipher chuẩn xác và tối ưu nhất.

---

## 2. Vòng Đời 3 Bước Của Lớp Cipher

Bất kì cỗ máy `Cipher` nào cũng bị ràng buộc bởi vòng đời 3 trạng thái. Vi phạm vòng đời này sẽ ăn Exception ngay lập tức.

### Bước 1: Khởi tạo khuôn mẫu (Uninitialized)
```java
Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
```
Gọi hàm `getInstance` giống như mua một cỗ máy mới ngoài tiệm. Lúc này máy chưa cắm điện, KHÔNG THỂ mã hóa được gì.

### Bước 2: Kích hoạt (Initialized)
```java
// Cắm điện và cài số (Mã hóa hay Giải mã)
cipher.init(Cipher.ENCRYPT_MODE, secretKey, ivSpec); 
```
Hàm `.init()` BẮT BUỘC phải chạy. Nó xác định 3 tham số sống còn:
- Chế độ hoạt động (`ENCRYPT_MODE` hoặc `DECRYPT_MODE`).
- Chìa khóa (Key).
- Các tham số phụ (Như mảng IV của thuật toán CBC - Xem lại Bài 313).

### Bước 3: Vận hành (Processing)
Cỗ máy hỗ trợ 2 cách đưa dữ liệu vào: Nhét một lần (One-shot) hoặc Nhét từ từ (Streaming).

**Cách 1: One-shot (Dành cho Chuỗi ngắn, Mật khẩu, Token)**
Nhét nguyên 1 mảng byte vào hàm `.doFinal()`. Nó mã hóa xong và nhả kết quả ra lập tức. (Tuyệt đối không dùng cho File to vì sẽ nổ RAM).
```java
byte[] ketQua = cipher.doFinal(chuoiNganBytes);
```

**Cách 2: Streaming (Dành cho File hàng GB)**
- Múc từng cục 8KB ném vào hàm `.update(cuc8KB)`. Hàm này sẽ nhai từ từ và nhả ra cục 8KB đã mã hóa (Bạn ghi liền xuống ổ cứng).
- Cứ vòng lặp `update` cho đến hết File.
- KẾT THÚC BẮT BUỘC: Gọi hàm `.doFinal()` (Không truyền data). Lúc này máy sẽ xả nốt các bytes đệm (Padding) cuối cùng còn sót trong bụng nó ra. Nhờ vậy bạn mã hóa File 100GB mà chỉ tốn 8KB RAM!

---

## 3. Bản Chất Có Trạng Thái (Stateful)

`Cipher` là một cỗ máy **Có trạng thái (Stateful)**. 
Điều đó nghĩa là gì? Trong lúc bạn đang vòng lặp nhét data bằng hàm `.update()`, cái máy `Cipher` nó ÂM THẦM GHI NHỚ các bytes đệm thừa của vòng trước, ghi nhớ bảng XOR của thuật toán CBC để tính tiếp cho vòng sau.

Tức là cái bụng của `Cipher` chứa đầy rác bộ nhớ nội bộ đang tính toán dở dang.

Chỉ khi nào bạn nhấn nút `.doFinal()` thành công, nó nhả hết kết quả ra, thì cái máy `Cipher` mới **TỰ ĐỘNG LÀM SẠCH BỤNG MÌNH (Reset)** để quay về vạch xuất phát, sẵn sàng cho công việc của một khách hàng mới.

---

## 4. Interview Questions

**1. [Thiết Kế/Đa Luồng] Hàm `Cipher.getInstance()` chạy khá chậm (Do phải quét các Provider). Tôi quyết định tối ưu bằng cách tạo một biến `public static final Cipher myCipher = Cipher.getInstance("AES");` và gọi `.init()` một lần duy nhất lúc bật Server, rồi cho toàn bộ 1000 Thread của Request dùng chung. Thiết kế này có đúng không? Hậu quả là gì?**
- **Giải thích**: 
Thiết kế này SAI HOÀN TOÀN và gây hậu quả thảm khốc về bảo mật và chức năng!
Lý do: Lớp `Cipher` **KHÔNG THREAD-SAFE**. Như đã phân tích ở Mục 3, `Cipher` có lưu trạng thái (State) ở bên trong.
Nếu Thread A (User 1) đang gọi `.update()` để mã hóa đoạn đầu của file A, trạng thái của Cipher đang chứa dở dang dữ liệu file A. Ngay lúc đó Thread B (User 2) nhảy vào gọi `.update()` ném data file B vào. 
Kết quả: `Cipher` sẽ trộn lẫn lộn dữ liệu của User 1 và User 2 với nhau! Mã hóa sinh ra sẽ bị hỏng toàn bộ, giải mã ra chuỗi rác. Hơn nữa, việc gọi `.init()` liên tục sẽ làm Reset máy mã hóa của các luồng đang chạy dở.
**Cách fix:** Tuyệt đối KHÔNG DÙNG BIẾN TĨNH cho Cipher. Hãy khởi tạo `Cipher` mới cho mỗi Thread (Mỗi Request). Nếu thực sự muốn tối ưu, dùng `ThreadLocal<Cipher>` để mỗi luồng có 1 cái máy riêng biệt.

**2. [Sự cố bảo mật] Tôi đang dùng vòng lặp `.update()` để mã hóa 1 File lớn. Đang mã hóa nửa chừng thì Server mất điện (Hoặc văng Exception) nên hàm `.doFinal()` chưa bao giờ được gọi. Điều này có làm rò rỉ khóa bảo mật không?**
- **Giải thích**: Không làm lộ khóa bảo mật. Khóa (Secret Key) vẫn an toàn.
Tuy nhiên, nó gây ra **Rò rỉ bộ nhớ (Memory Leak)** nếu bạn đang lưu cái đối tượng `Cipher` đó làm biến cục bộ của một Class sống lâu (Long-lived object). Vì hàm `.doFinal()` có tác dụng phụ (Side-effect) là Reset và giải phóng bộ nhớ bên trong của Cipher. Nếu chưa gọi `doFinal`, các bytes rác đệm vẫn nằm kẹt trong RAM.
*(Tất nhiên, File đầu ra của bạn sẽ bị hỏng và không thể giải mã được vì thiếu khúc đuôi Padding).*

---

## 5. References & Cross References
- **See Also**: [308-Java-Security-Architecture.md](308-Java-Security-Architecture.md) (Kiến trúc Provider JCA), [124-InputStream.md](../08-Input-Output/124-InputStream.md) (Đọc stream file lớn).
- **Concept**: Thread-safety, Stateful vs Stateless, Block cipher padding.
