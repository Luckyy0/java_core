```yaml
Difficulty: Basic
Prerequisites:
  - 122-IO-Overview
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Medium
Production Importance: High (Dù cũ nhưng vẫn xuất hiện trong vô số dự án Legacy)
Java Version:
  - Java 1.0 (Bị thay thế phần lớn từ Java 7 bởi java.nio.file.Path)
```

# 123 - Lớp Quản Lý File (java.io.File) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Một sự nhầm lẫn kinh điển của người mới học: *"Tạo một đối tượng `new File("test.txt")` là Máy tính sẽ ghi một file mới lên Ổ cứng"*. **Điều đó sai hoàn toàn!**
Lớp `java.io.File` thực chất chỉ là một **Đại Diện Đường Dẫn (Path Representation)**. Nó chỉ chứa cái Tên và Địa chỉ, nó KHÔNG chứa dữ liệu bên trong file, và việc dùng lệnh `new` không hề tạo ra bất cứ biến động nào trên Ổ đĩa vật lý cả.
Kết thúc bài học này, bạn sẽ nắm được cách khai thác thông tin siêu dữ liệu (Metadata) của Ổ cứng, thực hiện các thao tác quản lý (Xóa, Tạo thư mục, Đổi tên), và đặc biệt là nhận ra những khiếm khuyết chết người khiến lớp `File` bị ruồng bỏ và thay thế trong thế giới Java hiện đại.

## 2. Anatomy of java.io.File (Bản Chất Cốt Lõi)

Lớp `File` đại diện cho một đường dẫn tới Tập tin (File) HOẶC Thư mục (Directory).

```java
// KHÔNG CÓ FILE NÀO ĐƯỢC TẠO RA TRÊN Ổ CỨNG SAU LỆNH NÀY!
// Đây chỉ là một Đối tượng trên RAM chứa chuỗi ký tự "C:/data/test.txt"
File myFile = new File("C:/data/test.txt"); 
```

Bạn có thể truyền vào một đường dẫn tuyệt đối (Absolute Path - ví dụ `C:/data/test.txt`) hoặc đường dẫn tương đối (Relative Path - ví dụ `test.txt`, nó sẽ tự chèn thêm địa chỉ thư mục dự án hiện tại vào).

## 3. Các Phép Thuật Quản Trị Hệ Thống (File System Operations)

Một khi đã có "Tấm thẻ đại diện", bạn có thể ra lệnh cho Hệ điều hành. Tất cả các lệnh dưới đây đều **Chạm Trực Tiếp Vào Ổ Cứng Cơ Học (Disk I/O)**.

### 3.1. Các Lệnh Đọc Siêu Dữ Liệu (Metadata - Không đụng vào ruột file)
- `exists()`: File này có ĐANG TỒN TẠI trên ổ cứng không?
- `isFile()` / `isDirectory()`: Nó là Tập tin hay Thư mục?
- `getName()`: Lấy tên đuôi (VD: "test.txt").
- `getAbsolutePath()`: Lấy đường dẫn đầy đủ.
- `length()`: Kích thước file tính bằng **Bytes**. (Nếu là thư mục, kết quả không đáng tin cậy).
- `lastModified()`: Thời gian sửa đổi cuối (Trùng với Timestamp).

### 3.2. Các Lệnh Thay Đổi Ổ Cứng (Modification)
- **`createNewFile()`:** TẠO FILE TRỐNG MỚI. (Lệnh này mới thực sự chạm vào ổ cứng để sinh ra file. Trả về True nếu tạo thành công, False nếu file đã tồn tại).
- **`mkdir()`:** Tạo Thư mục MỚI.
- **`mkdirs()`:** Tạo một dãy Thư mục MỚI CÙNG LÚC. (VD: `new File("A/B/C").mkdirs()` sẽ tạo cả 3 thư mục lồng nhau. Rất hay dùng!).
- **`delete()`:** Xóa File hoặc Thư mục. (Lưu ý: Nếu Thư mục CÓ CHỨA ĐỒ BÊN TRONG, lệnh này sẽ thất bại trả về False. Bạn phải xóa ruột trước).
- **`renameTo(File dest)`:** Đổi tên hoặc Di chuyển file.

### 3.3. Các Lệnh Duyệt Thư Mục
Nếu biến `File` đang trỏ tới một Thư mục, bạn có thể xem bên trong nó có gì:
- **`list()`:** Trả về một Mảng Chuỗi `String[]` chứa tên các file con.
- **`listFiles()`:** Trả về một Mảng Lớp `File[]` chứa các đối tượng đại diện cho các file con.

## 4. Execution Flow (Tại sao lại Ném Lỗi Vô Tổ Chức?)

Bất kỳ lệnh nào chạm vào ổ cứng cũng có nguy cơ thất bại (Do mất điện, rút USB, phân quyền Admin hệ điều hành).

Đáng buồn thay, `java.io.File` thiết kế khả năng Báo Lỗi cực kỳ **Thiếu Tôn Trọng Lập Trình Viên**:
```java
boolean isDeleted = myFile.delete();
if (!isDeleted) {
    // TẠI SAO LẠI XÓA THẤT BẠI? Chịu!
    // Không có Exception nào văng ra. Phương thức chỉ lẳng lặng trả về False.
}
```
Việc nó chỉ trả về `false` mà không ném ra Exception cụ thể (như `AccessDeniedException` hay `DirectoryNotEmptyException`) khiến việc Debug trên Server Linux trở thành địa ngục. Bạn không biết là do bạn thiếu quyền Root, hay do có tiến trình khác đang khóa File.

## 5. Sự Sụp Đổ Của Một Đế Chế (Tại sao File bị thay thế?)

Sự thiết kế nghèo nàn của lớp `File` đã khiến Oracle tạo ra `java.nio.file.Path` ở Java 7 để phế truất nó.
Nhược điểm chí mạng của `java.io.File`:
1. **Error Handling tồi tệ:** Đa số trả về boolean (true/false) như phân tích ở trên, không có nguyên nhân rõ ràng.
2. **Không hiểu Metadata hiện đại:** Không thể bóc tách Quyền File của Linux (Read/Write/Execute), Không thể lấy Chủ sở hữu (Owner).
3. **Mù lòa với Symlink (Shortcut):** Không có khái niệm Symbolic Link. Lớp File sẽ nhầm lẫn Shortcut với File thật.
4. **Hiệu năng duyệt thư mục kém:** Hàm `listFiles()` ném toàn bộ cây thư mục vào RAM cùng lúc. Nếu thư mục có 1 triệu file, chương trình vỡ RAM (OutOfMemory).

## 6. Time & Space Complexity
- Khởi tạo đối tượng `new File()`: Tốn CPU và RAM ngầm định tương tự tạo Object String. Không đụng Ổ cứng `O(1)`.
- Chạy hàm `length()`, `exists()`: Tốn vài mili-giây Disk I/O `O(1)` (Gọi xuống Kernel Hệ Điều Hành).
- Gọi hàm `listFiles()`: Bắt buộc Hệ Điều Hành phải quét sạch bảng MFT (Trên Windows NTFS), cấp phát Mảng lớn vào Heap. Tốn Time `O(N)` và Space `O(N)` (Vô cùng nặng nề nếu thư mục khổng lồ).

## 7. Interview Questions

**1. [Khái Niệm] Khi chạy lệnh `File f = new File("secret.txt");`, hệ điều hành có tạo ra một file vật lý trên đĩa cứng không? Tại sao?**
- **Mục đích:** Kiểm tra kiến thức nền tảng cơ bản nhất.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG! Lệnh `new` chỉ tạo ra một Object trên bộ nhớ RAM của Máy Ảo Java. Lớp `File` chỉ đóng vai trò như một "Chiếc bản đồ" chứa đường dẫn chỉ đường. Muốn thực sự tác động lên Đĩa Cứng để tạo ra file rỗng vật lý, lập trình viên phải gọi hàm `f.createNewFile()` hoặc sử dụng các Luồng Ghi (OutputStream) để đẩy dữ liệu vào đường dẫn đó.

**2. [Mã Nguồn] Sự khác biệt giữa hàm `mkdir()` và `mkdirs()` là gì? Khi nào nên dùng cái nào?**
- **Mục đích:** Kỹ năng thực chiến khi build cấu trúc dự án.
- **Giải thích / Trả lời:** Cả 2 đều dùng để tạo Thư mục. Nhưng `mkdir()` (Make Directory) rất mỏng manh: Nó chỉ tạo được 1 cấp độ thư mục cuối cùng, và yêu cầu TẤT CẢ thư mục cha phải ĐÃ TỒN TẠI. Nếu gọi `new File("A/B/C").mkdir()` mà `A/B` chưa có sẵn trên đĩa, nó sẽ trả về false và không làm gì cả.
`mkdirs()` (Make Directories - có chữ S) thì cực kỳ bá đạo: Nó sẽ tạo thư mục `C`, nếu thiếu `B` nó tự tạo `B`, thiếu `A` nó tự tạo `A`. Luôn luôn dùng `mkdirs()` trong thực tế để tránh Bug liên đới.

**3. [Bẫy] Tôi gọi lệnh `myDir.delete()` để xóa một Thư mục. Lệnh chạy mượt mà không văng Exception, nhưng mở ổ đĩa ra Thư mục vẫn còn đó. Chuyện gì xảy ra?**
- **Mục đích:** Bắt lỗi "Nuốt Exception" vô học của Lớp File.
- **Giải thích / Trả lời:** Có 2 lý do chính: 
  1. Thư mục `myDir` KHÔNG RỖNG. Nó đang chứa file con bên trong. Lớp File của Java 1.0 không hỗ trợ Xóa Đệ Quy (Xóa cả cha lẫn con một lần).
  2. Ứng dụng Java không có quyền Admin (Quyền xóa) trên thư mục đó.
Bản chất của lớp File là nuốt Lỗi và trả về giá trị `boolean`. Vì bạn không gắn lệnh vào một câu lệnh điều kiện `if (!myDir.delete()) { print("Lỗi"); }` nên bạn lầm tưởng nó chạy mượt.

**4. [Thiết Kế] Tại sao Oracle lại khuyên chuyển sang dùng lớp `java.nio.file.Path` thay cho lớp `java.io.File` truyền thống? Lớp File có điểm yếu gì lớn?**
- **Mục đích:** Kiểm tra sự cập nhật công nghệ và Kiến trúc Hệ thống.
- **Giải thích / Trả lời:** Lớp File có quá nhiều lỗi thiết kế từ thời cổ đại (Năm 1995): 
  - Khả năng xử lý Lỗi (Exception handling) kém, chỉ trả về true/false.
  - Hàm `listFiles` nhét toàn bộ thư mục vào RAM, làm sập hệ thống (OutOfMemory) nếu xử lý các Folder lớn chứa hàng triệu Log files.
  - Mù lòa trước Symbolic Link (Shortcut của Hệ điều hành), dễ gây ra vòng lặp vô tận (Infinite Loop) khi duyệt Cây thư mục lồng nhau.
  - Không đọc được Quyền (Permissions - Chmod của Linux), không kiểm tra Owner.
  => Do đó `java.nio.file.Path` và lớp tiện ích `Files` ra đời trong Java 7 để fix toàn bộ đống nợ kỹ thuật (Tech Debt) này.

## 8. Exercises

- **Tự kỷ Ám thị:** Viết một đoạn code Java. Tạo đối tượng `File f = new File("ghost.txt")`. Gọi `System.out.println(f.exists());`. Dự đoán nó ra False. Sau đó gọi `f.createNewFile()`, in lại `f.exists()`, dự đoán ra True.
- **Thuật toán Đệ quy (Bài tập Kinh Điển):** Viết một hàm `void deleteFolderAndContents(File folder)`. Hãy kiểm tra nếu nó là Folder, gọi `listFiles()` để lấy mảng File con. Dùng vòng lặp for duyệt mảng, nếu thằng con lại là Folder thì gọi đệ quy chính cái hàm này (Gọi lại chính mình). Nếu là File thì gọi lệnh `delete()`. Cuối hàm gọi `delete()` cho thằng `folder` chính. Chúc mừng, bạn vừa fix được điểm yếu không thể xóa Thư mục chứa đồ của Java IO!
- **Hacking Tên File:** Tìm cách dùng lớp File để in ra màn hình "Dung lượng tính bằng Megabytes" của một tấm ảnh to (Gợi ý: Lấy `length()` chia cho `1024 * 1024`). Tiếp theo, mổ xẻ lấy được cái đuôi mở rộng (Extension) của bức ảnh đó, ví dụ chữ "jpg" từ "avatar.jpg". (Dùng Substring).

## 9. References & Cross References
- **See Also:** [124-InputStream.md](124-InputStream.md), [135-Path.md](135-Path.md).
- **Prerequisites:** [122-IO-Overview.md](122-IO-Overview.md).
- **Official Documentation:** [Class File (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/File.html).
