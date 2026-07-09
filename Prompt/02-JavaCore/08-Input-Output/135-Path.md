```yaml
Difficulty: Basic
Prerequisites:
  - 134-NIO-Overview
  - 123-File
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Low (Thường kiểm tra sự am hiểu API hiện đại)
Production Importance: High (Mọi dự án Java 8+ đều dùng Path thay cho File)
Java Version:
  - Java 7 (NIO.2)
  - Java 11 (Cập nhật hàm tĩnh)
```

# 135 - Đường Dẫn Hiện Đại (java.nio.file.Path) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Ở Bài 123, chúng ta đã chỉ trích lớp `java.io.File` vì thiết kế cổ đại của nó (Nuốt exception, trộn lẫn thao tác Ổ đĩa vật lý với Thao tác Chuỗi ký tự, Lẫn lộn Symlink).
Để chuộc lỗi, Java 7 (Gói cập nhật NIO.2) tung ra một Cặp Bài Trùng để phế truất Lớp File:
- Lớp **`Path`**: CHỈ LÀM DUY NHẤT một việc là Xử Lý Chuỗi Ký Tự Đường Dẫn (Nối đường dẫn, Lấy thư mục cha). Tuyệt đối không đụng vào Ổ cứng vật lý.
- Lớp **`Files`** (Bài 136): CHỈ LÀM DUY NHẤT một việc là Ra Lệnh Cho Ổ Cứng (Copy, Xóa, Tạo).
Sự Bóc tách Trách nhiệm (Single Responsibility) này tạo nên Kiến trúc Hoàn hảo.
Kết thúc bài học, bạn sẽ biết cách sử dụng Lớp `Path` để chơi đùa với các cấu trúc thư mục lắt léo chứa đầy dấu `/.././` một cách mượt mà và đa nền tảng nhất.

## 2. Khởi Tạo Path (Vứt bỏ lệnh `new`)

`Path` là một Interface, nên bạn không thể gọi `new Path()`. Bạn phải dùng một Lớp Tiện ích (Factory) để đẻ ra nó.

**Trước Java 11 (Dùng lớp `Paths` - Có chữ s):**
```java
// Tạo đường dẫn từ Chuỗi
Path p1 = Paths.get("C:/Project/JavaCore/Main.java");

// Ghép nhiều thành phần (Tự động chèn dấu Xuyệt / chuẩn xác)
Path p2 = Paths.get("C:", "Project", "JavaCore", "Main.java"); 
```

**Từ Java 11 trở lên (Dùng trực tiếp hàm tĩnh của Giao diện):**
```java
// Oracle khuyên dùng cách này cho Code Sạch hơn
Path p3 = Path.of("C:/Project/JavaCore/Main.java");
```

*(Lưu ý: Giống `java.io.File`, các lệnh trên KHÔNG HỀ kiểm tra xem File có thật trên đĩa hay không, nó chỉ cấp phát bộ nhớ RAM lưu Chuỗi).*

## 3. Các Phép Thuật Cắt Ghép Đường Dẫn

`Path` sở hữu sức mạnh xử lý Chuỗi Toán học Đỉnh cao mà lớp `File` cũ không có.

### 3.1. Phân Tích Thông Tin Cơ Bản
Cho `Path p = Path.of("C:/JavaCore/src/Main.java")`:
- `p.getFileName()`: Trả về tên `Main.java`.
- `p.getParent()`: Trả về `C:/JavaCore/src`.
- `p.getRoot()`: Trả về `C:/`.
- `p.getNameCount()`: Trả về số lượng Nút (Node) = 3 (gồm JavaCore, src, Main.java). Đếm Không tính Thư mục Root.

### 3.2. Chuẩn Hóa Lỗ Hổng (`normalize`)
Bạn có một đường dẫn mù mắt do User nhập vào chứa toán tử lùi `..` (Lùi về cha) và toán tử hiện tại `.` (Đứng im):
`Path p = Path.of("C:/JavaCore/./bin/../src/Main.java");`
Lớp `File` cũ bó tay. Lớp `Path` giải quyết trong 1 nốt nhạc:
```java
Path cleanPath = p.normalize();
// Kết quả ảo diệu: C:/JavaCore/src/Main.java
```
Nó đã tự triệt tiêu cái `./` vô nghĩa, và tự dùng cái `../` để chém chết thư mục `bin` liền trước nó.

### 3.3. Nối Đường Dẫn (`resolve`)
Bạn có Địa chỉ Nhà (Thư mục gốc). Và bạn có Tên Đứa Con (Đường dẫn Tương đối). Bạn muốn gọi Đứa con về nhà.
```java
Path home = Path.of("C:/JavaCore");
Path child = Path.of("src/Main.java");

Path full = home.resolve(child);
// Kết quả: C:/JavaCore/src/Main.java (Nó tự chèn thêm dấu / cực chuẩn)
```
*(Nếu đứa con lại là một Tên Hỗn Lá mang Đường dẫn Tuyệt đối `C:/Virus.exe`, hàm resolve sẽ lập tức TRẢ VỀ Đứa con và Bỏ Rơi thằng Cha. Đây là tính năng chống Bug cực thông minh).*

### 3.4. Khoảng Cách Giữa Hai Thế Giới (`relativize`)
Chức năng này để tính Tọa Độ (Đường Đi) từ Điểm A sang Điểm B.
```java
Path A = Path.of("C:/JavaCore/src");
Path B = Path.of("C:/JavaCore/test");

Path duongDi = A.relativize(B);
// Kết quả: ../test 
// Giải nghĩa: Từ Thư mục A, muốn qua Thư mục B thì: Lùi lại 1 bước ra Cha (../) rồi Đi vào thư mục test.
```

## 4. Cây Cầu Nối Về Kỷ Nguyên Cổ Đại

Nếu trong Dự án Cũ (Legacy) của bạn có một cái Hàm Khốn Nạn BẮT BUỘC phải truyền vào Kiểu `java.io.File`. Bạn làm sao?
Giao tiếp giữa Mới và Cũ cực kỳ dễ dàng:
- Đổi từ Path Mới sang File Cũ: `path.toFile()`
- Đổi từ File Cũ sang Path Mới: `file.toPath()`

## 5. Time & Space Complexity
- Mọi hàm của `Path` đều là thao tác cắt ghép Chuỗi Ký Tự (`String`).
- Cấu trúc ngầm định của nó là một Mảng các Chuỗi nhỏ.
- **Time Complexity:** Các thuật toán Nhảy `..` hay Chèn `/` tốn `O(N)` vòng lặp chữ với CPU tốc độ Nano-giây. HOÀN TOÀN KHÔNG CHẠM VÀO ĐĨA CỨNG (No System Call).
- **Space Complexity:** `O(1)` Tốn thêm vài Byte RAM tạo Object mới, vì mọi thao tác trên Path đều sinh ra một Đối Tượng `Path` mới (Tính Bất Biến - Immutable).

## 6. Interview Questions

**1. [Kiến Trúc] Lớp `Path` của NIO.2 và Lớp `File` của Java cũ khác nhau ở Điểm Cốt Lõi nào về mặt Trách Nhiệm Thiết Kế (Responsibility)?**
- **Mục đích:** Đánh giá độ nhạy cảm với Clean Code & SOLID.
- **Giải thích / Trả lời:** Điểm cốt lõi là sự vi phạm Nguyên Tắc Trách Nhiệm Đơn Lẻ (Single Responsibility Principle) của Lớp `File` cũ. Lớp `File` vừa ôm đồm xử lý Chuỗi ký tự (Như đổi tên, cắt tên), vừa ôm đồm thao tác Phím Lệnh Hệ Điều Hành (Gọi xóa đĩa, Mở I/O Disk). Điều này làm nó rất mập mạp và hay sinh lỗi lấp liếm.
`Path` Mới chia cắt triệt để: `Path` chỉ đại diện Tọa Độ trên RAM (Thao tác toán học chuỗi siêu nhanh). Những lệnh Nguy Hiểm Đụng Chạm Đĩa Cứng bị Đẩy Hết Sang Một Lớp Tiện Ích Tách Biệt là `java.nio.file.Files`. 

**2. [Mã Nguồn] Đường dẫn Tương Đối (Relative) và Tuyệt Đối (Absolute) là gì? Nếu tôi dùng `Path.of("config.json").toAbsolutePath()` thì JVM lấy gốc ở đâu để ghép vào?**
- **Mục đích:** Kỹ năng Debug Môi trường Triển khai.
- **Giải thích / Trả lời:** 
  - Tuyệt đối là đường dẫn Đủ Căn Cước (Khởi đầu bằng Ổ đĩa `C:/` hoặc Root Linux `/`). Nó dẫn đến đúng 1 File duy nhất trên HĐH.
  - Tương đối là đường dẫn Thiếu cội nguồn (Bắt đầu bằng tên thư mục chữ thường). Nó chỉ có ý nghĩa khi ĐƯỢC CHÈN vào một Thư Mục Cha nào đó.
  - Khi gọi `.toAbsolutePath()`, Máy ảo Java sẽ Tự Động lấy Gốc là THƯ MỤC LÀM VIỆC HIỆN TẠI (Current Working Directory). Nó chính là Nơi (Đường dẫn) MÀ BẠN GÕ LỆNH `java -jar` để bật App của bạn lên. 

**3. [Thực Chiến] Tôi viết 1 hàm Xóa File. Tôi truyền vào `Path.of("C:/Virus.exe")` và gọi hàm `path.normalize()`. Vậy là con Virus có biến mất trên Ổ cứng không?**
- **Mục đích:** Nhấn mạnh tính chất Offline của Path.
- **Giải thích / Trả lời:** KHÔNG CÓ BẤT CỨ ĐIỀU GÌ XẢY RA TRÊN Ổ CỨNG. `normalize()` chỉ là hành động Chỉnh Sửa Phông Chữ (Bỏ bớt dấu / lố bịch) ngay trên RAM máy tính. Lớp `Path` bị vô hiệu hóa mọi quyền năng Giao tiếp Ổ cứng. Muốn Hủy Diệt con Virus kia, bạn phải bắt lớp Sát Thủ là `Files.delete(path)` chạy!

## 7. Exercises

- **String Parsing Race:**
  - Định nghĩa 1 biến String rối rắm `String uri = "/home/admin/../guest/./downloads/../music/song.mp3";`
  - Nếu bằng mắt thường, hãy tính xem đường dẫn cuối cùng thực chất File bài hát nằm ở Thư mục nào? (Gợi ý: Lùi về guest, rồi lùi ra rễ, rồi chui vào music).
  - Dùng `Path.of(uri).normalize()` để xem Máy Ảo Java suy luận Tọa Độ cuối cùng có Trùng với Suy luận bằng tay của bạn Không!
- **Bridge Builder:** Hãy tạo đối tượng `java.io.File` đại diện cho "test.txt". Ép nó thành `Path` (Dùng hàm `.toPath()`). In `AbsolutePath` của nó ra. Xem HĐH gán thư mục Gốc nào cho Project của bạn.

## 8. References & Cross References
- **See Also:** [136-Files.md](136-Files.md), [123-File.md](123-File.md).
- **Prerequisites:** [134-NIO-Overview.md](134-NIO-Overview.md).
- **Official Documentation:** [Path Operations (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/essential/io/pathOps.html).
