```yaml
Difficulty: Medium
Prerequisites:
  - 135-Path
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Tập trung vào FileVisitor và các hàm tiện ích đọc nhanh)
Production Importance: Extreme (90% việc xử lý File thực tế hàng ngày dùng Lớp này)
Java Version:
  - Java 7 (NIO.2)
  - Java 11 (Bổ sung hàm đọc Text String)
```

# 136 - Sát Thủ Thao Tác Đĩa (java.nio.file.Files) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `Path` là Bản Đồ, thì **`Files`** chính là Cỗ Xe Tăng.
Lớp `java.nio.file.Files` là một Utility Class (Lớp Tiện ích chỉ chứa các hàm Static). Nó độc quyền nắm giữ Quyền Lực cao nhất để giao tiếp với Hệ Điều Hành vật lý.
Kết thúc bài học này, bạn sẽ vứt bỏ hoàn toàn những dòng code khởi tạo `BufferedReader` rườm rà của Bài 128 (Đối với File kích thước nhỏ). Bạn sẽ học được thuật toán duyệt Cây thư mục (FileVisitor) bá đạo để thiết kế tính năng Search File giống hệt hệ điều hành Windows, và sửa chữa tận gốc những lỗi Lấp liếm Exception của thời đại IO cũ.

## 2. API Khám Bệnh Chẩn Đoán (Checking)

Bắt bệnh chính xác từng loại quyền HĐH, không còn cái cảnh chỉ trả về True/False mù mờ.
```java
Path path = Path.of("C:/secret.txt");

// 1. Kiểm tra tồn tại đáng tin cậy
Files.exists(path); 
Files.notExists(path); // Dùng cái này an toàn hơn toán tử !Files.exists()

// 2. Chẩn đoán bản chất File
Files.isRegularFile(path); // File thật hay Symlink/Shortcut?
Files.isDirectory(path);   // Có phải Folder không?

// 3. Phân quyền Hệ điều hành (Read/Write/Execute)
Files.isReadable(path);
Files.isWritable(path);
Files.isExecutable(path); // Bắt buộc dùng trên Linux nếu muốn chạy Script .sh
```

## 3. Thao Tác Hủy Diệt và Dịch Chuyển (CRUD)

Các hàm thao tác Ổ đĩa của Lớp `Files` nay đã được ném Exception Đầy đủ.
- **Tạo:** `Files.createFile(path)`, `Files.createDirectories(path)`. (Nếu Đã có sẵn File rồi, Nó quăng `FileAlreadyExistsException` thay vì Lẳng lặng đè lên).
- **Xóa:** `Files.delete(path)`. (Quăng `NoSuchFileException` nếu tìm không thấy File, quăng `DirectoryNotEmptyException` nếu Thư mục còn chứa đồ).
- **Copy:** `Files.copy(source, target)`. 
- **Move:** `Files.move(source, target, StandardCopyOption.REPLACE_EXISTING)`. (Hỗ trợ Cờ Cấu Hình đè File, Đổi tên File).

## 4. Phép Thuật Thao Tác File Nhỏ (The Magic Shortcuts)

Nếu muốn đọc 1 File Cấu hình (Config.json) nặng 50KB. Theo Bài 126, bạn phải bọc `BufferedReader` vào `InputStreamReader` rồi vòng lặp `while(readLine)`. Code dài 10 dòng!
Lớp `Files` tặng bạn những Đường Tắt Thần Thánh (Chỉ dùng cho File nhỏ, Dưới vài chục MB). Nó Tự Động Lo việc Mở Ống nước, Đóng ống nước (Close) ẩn bên trong. Bọc Gọn trong 1 Dòng Code:

### 4.1. Đọc Ghi Nhị Phân (Hình ảnh, MP3)
```java
// Hút 1 Phát lên Mảng RAM
byte[] hinhAnh = Files.readAllBytes(Path.of("avatar.png"));

// Xả 1 Phát xuống Đĩa cứng
Files.write(Path.of("avatar_copy.png"), hinhAnh);
```

### 4.2. Đọc Ghi Văn Bản Text (Siêu tiện lợi)
```java
// Java 8: Đọc Thành List (Mỗi phần tử là 1 dòng)
List<String> lines = Files.readAllLines(Path.of("config.txt"), StandardCharsets.UTF_8);

// Java 11 Mới Nhất: Đọc Thẳng Thành Cục String (Đỉnh Cao!)
String content = Files.readString(Path.of("config.json"));

// Ghi Cục String Mới Xuống Đĩa
Files.writeString(Path.of("config2.json"), content);
```

## 5. Thuật Toán Duyệt Cây Thư Mục Khổng Lồ (FileVisitor)

Bài 123 lớp File cũ nếu gọi `listFiles()` ở một Ổ đĩa C chứa Hàng Triệu file con, RAM của bạn sẽ phát nổ vì nó tải Toàn bộ Cây thư mục đó lên Mảng nhớ Heap cùng 1 lúc.

NIO.2 giải quyết bài toán Duyệt Đệ Quy Bằng `Files.walkFileTree()`.
Thuật toán này **KHÔNG TẢI MẢNG**. Nó dùng kỹ thuật Sự Kiện (Event-driven). Nó đi lang thang vào rừng (Cây thư mục), Đụng Trúng 1 Cái File nào, Nó Gọi Cái Hàm Báo Cáo của bạn. Trí nhớ RAM của nó luôn duy trì ở mức Cực Tiểu O(1) độ sâu.

```java
Path startDir = Path.of("C:/Project");

// Triển khai interface SimpleFileVisitor
Files.walkFileTree(startDir, new SimpleFileVisitor<Path>() {
    
    // Mỗi khi BƯỚC CHÂN CHẠM VÀO 1 FILE THỰC TẾ
    @Override
    public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException {
        if(file.toString().endsWith(".java")) {
            System.out.println("Tìm thấy file Code: " + file.getFileName());
        }
        return FileVisitResult.CONTINUE; // Tiếp tục đi tìm!
    }

    // Khi Mở cửa BƯỚC VÀO một Thư mục
    @Override
    public FileVisitResult preVisitDirectory(Path dir, BasicFileAttributes attrs) {
        if(dir.getFileName().toString().equals("node_modules")) {
            return FileVisitResult.SKIP_SUBTREE; // Gặp Node Modules thì BỎ QUA không thèm lục lọi vào trong để tiết kiệm CPU!
        }
        return FileVisitResult.CONTINUE;
    }
});
```

*(Đây chính là cách Hệ điều hành thiết kế Thanh Search File Cực Nhanh!)*

## 6. Time & Space Complexity
- Hàm Shortcut `Files.readAllBytes()` và `Files.readString()`: Tốn RAM `O(N)` tương ứng chính xác với Kích thước File vật lý. Cực kỳ thảm họa (OutOfMemory) nếu gọi nó lên 1 File Phim nặng 10 GB. Chỉ dùng cho File Cấu hình (vài KB - MB).
- Thuật toán `walkFileTree()`: Tốn CPU Thời gian tuyến tính `O(N)` với N là số lượng File trên đĩa. Tốn RAM (Space) cực kỳ nhỏ bé `O(H)` (H là chiều sâu của thư mục). Không bao giờ Sập RAM dù ổ đĩa bự bao nhiêu!

## 7. Interview Questions

**1. [Kiến Trúc] Lợi ích của việc ném Exception cụ thể (Ví dụ NoSuchFileException) trong NIO.2 so với việc trả về Boolean (True/False) của I/O cũ là gì?**
- **Mục đích:** Tư duy Clean Code & Xử lý Ngoại lệ (Exception Handling).
- **Giải thích / Trả lời:** Việc trả về `boolean` ép Lập trình viên phải Tự đoán bệnh. Tại sao hàm `delete()` trả False? Do File không có thật? Do File bị ai đó khóa (File in use)? Hay do File nằm trong Thư mục Không Có quyền xóa (Permission Denied)? Nó không cung cấp bất cứ thông tin Hỗ trợ Gỡ Lỗi (Debugging) nào.
Việc ném Exception như `AccessDeniedException` hoặc `DirectoryNotEmptyException` mang lại Mạch Báo Lỗi Rõ Ràng (Stacktrace). Lập trình viên có thể Phân Nhánh Xử lý (Catch từng khối) để đưa ra Gợi ý sửa lỗi phù hợp cho Khách hàng trên Màn hình Ứng dụng.

**2. [Bẫy Mã Nguồn] Tại sao lại có cả hàm `Files.exists(path)` và hàm `Files.notExists(path)`? Tôi dùng toán tử phủ định `!Files.exists(path)` không được sao?**
- **Mục đích:** Độ sâu Kiến thức Thao tác I/O.
- **Giải thích / Trả lời:** Hoàn toàn KHÁC NHAU. Khi bạn giao tiếp với Hệ thống Tệp HĐH, luôn tồn tại Trạng Thái Thứ 3: **"Không Biết Chắc"** (Do Ổ cứng bị Lỗi Không Đọc Được, hoặc bị Cấm Quyền Đọc).
  - Nếu File Có Thật: `exists` = True, `notExists` = False.
  - Nếu File Chắc Chắn Bị Xóa Mất: `exists` = False, `notExists` = True.
  - Nếu File KHÔNG RÕ RÀNG (No access): `exists` = False, **VÀ `notExists` CŨNG LÀ FALSE NỐT!**
Nếu bạn dùng `!Files.exists()`, kết quả Phủ Định của (False) sẽ ra True. Bạn Lầm Tưởng Rằng File Chắc Chắn Đã Bị Xóa. Bạn lấy Tên đó đi Khởi tạo File Mới -> Bùm Lỗi Cấm Quyền Truy Cập (Access Denied). Hàm `notExists` sinh ra để Triệt Tiêu Cái Bẫy Trạng Thái Thứ 3 này.

**3. [Thực Chiến] Tôi phải đếm số Dòng của 1 File Log nặng 5GB. Tôi dùng lệnh `Files.readAllLines(path).size()` và Server báo cháy sập ngay lập tức vì Tràn RAM Heap. Giải pháp Hữu hiệu nhất ở đây là gì?**
- **Mục đích:** Đánh giá kỹ năng chọn Công cụ xử lý Siêu Dữ Liệu (Big Data).
- **Giải thích / Trả lời:** Hàm `readAllLines` đã tải TOÀN BỘ 5GB đó VÀO MỘT CÁI LIST TRÊN RAM.
Để xử lý File Siêu Lớn, BẮT BUỘC phải dùng luồng Chảy lướt qua thay vì Nuốt chửng. Giải pháp tối ưu nhất là Dùng Stream API kết hợp với NIO.2: **`Files.lines(path)`**. Lệnh này Trả về một **`Stream<String>`** xử lý Lazy (Lười biếng). Nó đọc từng Dòng 1, đếm xong rồi Vứt ra Khỏi RAM. Lệnh sẽ sửa thành `Files.lines(path).count()`. Thời gian chạy có thể lâu, nhưng Lượng RAM Tiêu Tốn Vĩnh Viễn bằng `0`.

**4. [Thiết Kế] Tại sao `Files.walkFileTree` lại bắt ta Trả về Cờ `FileVisitResult` (Ví dụ `CONTINUE` hoặc `SKIP_SUBTREE`)?**
- **Mục đích:** Khảo sát Tư duy Thiết kế Event-Driven.
- **Giải thích / Trả lời:** Trái với hàm Duyệt đệ quy Tự tạo chỉ cắm đầu quét qua mọi thứ, Cờ Result mang lại khả năng KIỂM SOÁT LUỒNG (Flow Control) Mức Độ Cao cho người gọi. Giả sử Bạn muốn tìm File `MatKhau.txt`. Khi bạn tìm thấy nó ở Thư mục A, bạn có quyền Trả về cờ `TERMINATE`. Cỗ máy sẽ LẬP TỨC DỪNG TOÀN BỘ QUÁ TRÌNH DUYỆT (Hủy duyệt Hàng triệu File dư thừa sau đó). Cờ `SKIP_SUBTREE` giúp Tiết Kiệm CPU bằng cách Tắt chức năng chui sâu vào 1 Thư mục vô ích (Như Thùng Rác Recycle Bin hoặc Node_modules).

## 8. Exercises

- **String IO Practice:** Tạo file `hello.txt` bằng Notepad có chữ "Hello World". Viết code Java 11 dùng `Files.readString` đọc nó. Sau đó Nối thêm chữ " It's Me", rồi dùng `Files.writeString` đè file mới xuống ổ cứng. Rất gọn gàng!
- **Virus Scanner (Sát thủ Diệt File):**
  - Tạo 1 Thư mục `Sandbox`. Trong đó có ném lộn xộn các File Hình Ảnh `.jpg` và File Văn Bản `.txt`.
  - Viết thuật toán Dùng `Files.walkFileTree` dạo chơi vào Thư mục `Sandbox`.
  - Nếu Gặp Bất cứ File nào Tận cùng Đuôi là `.txt` (Dùng `file.toString().endsWith()`). HÃY GỌI LỆNH `Files.delete(file)` TRỰC TIẾP TRONG HÀM `visitFile`.
  - Mở File Explorer ra, kiểm tra thành quả, mọi file Text đã bị Bay Màu, chỉ còn lại Hình ảnh!

## 9. References & Cross References
- **See Also:** [135-Path.md](135-Path.md), [113-Stream-API.md](../07-Functional-Programming/113-Stream-API.md).
- **Prerequisites:** [134-NIO-Overview.md](134-NIO-Overview.md).
- **Official Documentation:** [File Operations (Oracle)](https://docs.oracle.com/javase/tutorial/essential/io/fileio.html).
