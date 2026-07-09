```yaml
Difficulty: Medium
Prerequisites:
  - 124-InputStream
  - 125-OutputStream
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Low
Production Importance: Medium (Dùng nhiều trong Game Network Protocol, TCP Sockets cấp thấp)
Java Version:
  - Java 1.0
```

# 129 - Dòng Chảy Kiểu Nguyên Thủy (Data Streams) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn có một số Nguyên Khổng Lồ `long id = 8000000000L;` và một biến boolean `boolean isVip = true;`. Bạn muốn ghi chúng xuống File để lần sau bật Máy lên thì đọc lại được ĐÚNG KIỂU DỮ LIỆU.
Nếu xài `OutputStream` thường, nó đòi Mảng Byte, bạn phải học Cách Dịch bit (`>>`, `& 0xFF`) để ép số Long 64-bit vỡ ra thành 8 mảnh Byte rời rạc. Ác mộng!
Nếu bạn xài `PrintWriter` để Ghi thành chữ "8000000000". Lần sau mở File ra, bạn phải viết thêm Code dùng hàm `Long.parseLong(...)` để ép chữ lại thành Số. Rất cồng kềnh.
Giải pháp hoàn hảo: **`DataInputStream` và `DataOutputStream`**.
Kết thúc bài học, bạn sẽ nắm được phép thuật Ghi thô Kiểu dữ liệu nguyên thủy (Primitives), hiểu cách Java chuẩn hóa Big-Endian để đảm bảo tính Đa Nền Tảng (Viết ở Win, Đọc ở Mac ngon lành), và hiểu tại sao đây là kỹ thuật xương sống cho Lập trình Game Socket TCP.

## 2. Anatomy of Data Streams (Lớp Ép Kiểu Thần Thánh)

Vẫn tuân theo Thiết Kế Lớp Bọc (Decorator Pattern), bạn bọc `DataOutputStream` bên ngoài một Luồng Ghi cơ bản.

Nó cung cấp cho bạn một nùi các Hàm Bắn Thẳng Kiểu Nguyên Thủy:
- `writeInt(int v)`: Tự xẻ số Int thành 4 Byte ném xuống đĩa.
- `writeDouble(double v)`: Tự xẻ số Double thành 8 Byte.
- `writeBoolean(boolean v)`: Ghi 1 Byte (0 hoặc 1).
- **`writeUTF(String s)`**: Kỹ thuật Ghi chữ cực dị (Sẽ giải thích bên dưới).

Tương tự khi đọc, bạn xài `DataInputStream` để gọi `readInt()`, `readDouble()`.

```java
// CODE GHI FILE DATA NHỊ PHÂN
try (DataOutputStream dos = new DataOutputStream(
        new BufferedOutputStream(new FileOutputStream("player_data.bin")))) {
    dos.writeInt(99);        // Level
    dos.writeDouble(1500.5); // HP
    dos.writeBoolean(true);  // IsVip
} // File lưu ra hoàn toàn là Nhị Phân, mở bằng Notepad sẽ thấy ký tự rác.

// CODE ĐỌC FILE LÊN
try (DataInputStream dis = new DataInputStream(
        new BufferedInputStream(new FileInputStream("player_data.bin")))) {
    // PHẢI ĐỌC ĐÚNG THỨ TỰ NHƯ LÚC GHI
    int level = dis.readInt();
    double hp = dis.readDouble();
    boolean isVip = dis.readBoolean();
    
    System.out.printf("Lv: %d, HP: %f, VIP: %b", level, hp, isVip);
}
```

## 3. Luật Bất Thành Văn: Ghi Gì Trước, Đọc Đó Trước

Nếu bạn nhìn File Nhị phân `player_data.bin` bằng Mắt Thường, bạn sẽ KHÔNG TÌM THẤY bất cứ vách ngăn (Dấu phẩy hay dấu cách) nào giữa Level và HP. Nó dính thành 1 cục mã hóa `0101` dài ngoằng.
Làm sao Hàm Đọc phân biệt được chỗ nào là Level, chỗ nào là HP?
**Nó bóc bằng Độ Dài (Size):**
- Hàm `readInt()` nhắm mắt Bốc bừa 4 Byte đầu tiên để lắp thành Số nguyên. (Level)
- Hàm `readDouble()` nhắm mắt bốc 8 Byte kế tiếp để ráp. (HP)
👉 Nếu bạn ĐỌC SAI THỨ TỰ (gọi hàm `readDouble` trước), hệ thống sẽ bốc nhầm 4 byte của Số Int, kết hợp với 4 Byte rác đằng sau... Sinh ra một Cú Lừa vĩ đại, điểm HP của bạn văng lên Mấy Tỷ (Lỗi Dữ Liệu - Data Corruption).

## 4. Bí Mật Đa Nền Tảng (The Big-Endian Standard)

Các kiến trúc CPU trên Thế giới đọc dữ liệu ngược nhau. Chip Intel (Windows) đọc từ phải sang trái (Little-Endian). Chip Motorola (hoặc vài loại Linux/Mac cũ) đọc từ trái sang phải (Big-Endian).
Nếu bạn lưu File Nhị phân Int bằng C/C++ ở Win, mang qua Mac mở, số `1` sẽ biến thành số `16777216` vì thứ tự Byte bị đảo lộn.

Java sinh ra để "Viết 1 nơi, chạy mọi chỗ" (Write Once, Run Anywhere). Do đó, Nhóm phát triển Java đã ÉP BUỘC lớp `DataOutputStream` **PHẢI LUÔN LUÔN LƯU DỮ LIỆU THEO CHUẨN BIG-ENDIAN** (Dù máy bạn đang chạy CPU gì).
Hàm `readInt()` cũng luôn luôn dịch theo Big-Endian. Sự Đồng Bộ Tuyệt Đối này giúp File Nhị phân của Java được an toàn đi vòng quanh trái đất!

## 5. Chuỗi `writeUTF()` Kì Lạ

Nếu Ghi kiểu Nguyên Thủy thì dễ (Độ dài Byte cố định). Ghi Chữ String lại là thảm họa vì Chữ có thể Dài Ngắn tùy ý.
Làm sao `readUTF()` biết chữ đó kết thúc ở đâu để ngừng đọc? (Nhị phân không có kí hiệu \n).

Hàm `writeUTF(String)` sử dụng thủ thuật **Modified UTF-8**:
1. Đầu tiên, Nó đếm độ dài chuỗi của bạn (Ví dụ 15 ký tự byte).
2. Nó nhét số `15` đó vào **2 Byte Đầu Tiên** (Prefix).
3. Sau đó nó mới nhét nội dung của 15 chữ đó theo sau.

Đến lúc gọi `readUTF()`, máy lôi 2 Byte đầu ra đọc, nó thấy: "À, đằng sau tao có 15 byte cần thu thập". Thế là nó gắp chính xác 15 byte ráp thành String, không trượt phát nào!
*(Nhược điểm: Vì chỉ dùng 2 Byte làm Prefix, Cục String tối đa bạn ghi qua `writeUTF` không được vượt quá `65,535 Bytes` - Khoảng 65KB. Quá giới hạn nó văng Lỗi `UTFDataFormatException`).*

## 6. Time & Space Complexity
- **Time Complexity:** Trao đổi trực tiếp ở mức độ Bitwise (Dịch bit) bằng CPU, cực kỳ nhanh. Không tốn thời gian Tra Bảng Mã (Encoding) hay Phân tích chuỗi (Parsing) như JSON/CSV. `O(1)` cho mỗi primitive.
- **Space Complexity:** Kích thước File nén ở Mức Cực Tiểu. Lưu số `8000000000` ra File Text sẽ tốn 10 Ký tự (10 Byte). Lưu bằng `writeLong` chỉ tốn Cố Định 8 Byte.

## 7. Interview Questions

**1. [Lỗi Logic] Chuyện gì xảy ra nếu tôi đang dùng `DataInputStream` để đọc File, nhưng số lượng hàm `read` của tôi nhiều hơn số dữ liệu đang có trong File đĩa? (Ví dụ Ghi 2 biến, nhưng gọi lệnh Đọc 3 biến).**
- **Mục đích:** Kỹ năng xử lý End of File (EOF) đối với Binary.
- **Giải thích / Trả lời:** Trái ngược với hàm `InputStream.read()` (Trả về `-1` khi hết File). Các hàm như `readInt()` hay `readDouble()` KHÔNG THỂ trả về `-1` để báo hết File (Vì `-1` là một Số Nguyên Hợp Lệ, lỡ Data gốc là số -1 thì sao?). Do đó, Khi nó cố với tay móc dữ liệu mà Đáy File đã cạn, nó sẽ bẻ gãy chương trình và quăng thẳng một Lỗi Runtime có tên là **`EOFException`** (Báo động hết file). Lập trình viên phải để ý bắt lỗi này hoặc dùng nó làm Cờ báo hiệu ngừng vòng lặp.

**2. [Kiến Trúc] Sự khác biệt giữa `ObjectOutputStream` (Lưu Object) và `DataOutputStream` (Lưu Primitive) là gì?**
- **Mục đích:** Khảo sát tính kế thừa và mục đích sử dụng I/O.
- **Giải thích / Trả lời:** `DataOutputStream` là lớp Mẹ nguyên thủy, chỉ nhai được các Kiểu Cơ Bản (`int`, `double`, `boolean`) và String. Lập trình viên phải tự bóc tách Object ra thành từng trường (field) để ghi bằng tay, mất thời gian, dễ sai thứ tự.
`ObjectOutputStream` (Bài 130) KHỦNG HƠN. Nó chụp toàn bộ bức tranh của 1 Object (Class chứa hàng chục thuộc tính phức tạp lồng nhau) rồi "Đóng Gói Gửi Đi" trong 1 Nốt Nhạc (Bằng cơ chế Serialization). Dĩ nhiên, File xuất ra của ObjectStream sẽ phình to hơn rất nhiều do phải cõng thêm cả MetaData (Tên Class, ID Phiên Bản) so với việc ghi Data thô.

**3. [Thực Chiến] Tôi viết 1 con Game Online. Server bằng Java, Client bằng Unity (C#). Tôi dùng Server Java `DataOutputStream.writeInt(100)` bắn gói tin xuống cho C#. Game C# nhận được số `1677721600` (Rác). Lỗi do đâu?**
- **Mục đích:** Kiểm tra kiến thức về Big-Endian trong Giao tiếp mạng Xuyên Ngôn Ngữ.
- **Giải thích / Trả lời:** Lỗi Big-Endian vs Little-Endian kinh điển. Java Server Mặc định luôn nhét số `100` thành 4 Byte THEO CHIỀU Big-Endian và gửi qua Network. 
Thằng Client Unity (C#) chạy trên Windows (CPU Intel), hàm đọc byte mặc định của .NET (như `BinaryReader`) lại bốc 4 byte đó ráp theo chiều NGƯỢC LẠI (Little-Endian). Kết quả số bị đảo lộn vỡ nát. Để Fix: Lập trình viên C# phải viết thêm hàm Đảo Byte (Array.Reverse) sau khi nhận mảng, Hoặc Java Server phải dùng `ByteBuffer` của thư viện NIO (Thay vì IO cũ) để Ép Cờ Little-Endian trước khi gửi (Sẽ học ở Bài 138 Buffer).

## 8. Exercises

- **Save/Load Game Data:** Tạo 1 Game nhỏ. Tạo 3 biến: `gold = 1500`, `name = "Hero"`, `unlockedLevels = 5`.
  - Tạo 1 hàm `saveGame()` dùng `DataOutputStream` ghi 3 biến này xuống file `save.dat`.
  - Chạy hàm save. Sau đó Đóng Project, Xóa trắng giá trị 3 biến đi.
  - Tạo hàm `loadGame()`, dùng `DataInputStream` lấy 3 giá trị đó nhồi lại vào 3 biến, và In ra màn hình xem Phép Thuật Hồi Sinh dữ liệu.
- **The Reverse Bug:** Trong code `loadGame()` ở trên, bạn hãy cố tình viết SAI THỨ TỰ. Dòng 1 ghi ra `gold (int)`, dòng 2 ghi `name (String)`. Lúc load, bạn cố tình viết `dis.readUTF()` trước, rồi mới `dis.readInt()`. Chạy thử và xem Máy Ảo Java Gào thét ném Exception bằng những dòng máu đỏ như thế nào! (Bắt buộc phải học cách nhìn Bug).

## 9. References & Cross References
- **See Also:** [130-Object-Serialization.md](130-Object-Serialization.md), [138-Buffer.md](138-Buffer.md).
- **Prerequisites:** [124-InputStream.md](124-InputStream.md), [125-OutputStream.md](125-OutputStream.md).
- **Official Documentation:** [Data Streams (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/essential/io/datastreams.html).
