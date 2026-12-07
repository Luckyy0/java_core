```yaml
Difficulty: Medium
Prerequisites:
  - 135-Path
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Trọng tâm Stream đóng tài nguyên, Walk/FileVisitor và kiểm tra tồn tại)
Production Importance: Extreme (API chuẩn cho gần như mọi thao tác tệp trong ứng dụng Java 8–25)
Java Version:
  - Java 7 (NIO.2 cốt lõi)
  - Java 8 (Files.lines, Files.walk Stream)
  - Java 11–12+ (Files.readString, writeString, mismatch)
```

# 136 - Lớp tiện ích thao tác tệp `java.nio.file.Files`

## 1. Mục tiêu học tập (Learning Objective)

Nếu `Path` là tọa độ đường dẫn trên bộ nhớ, thì `java.nio.file.Files` là lớp tiện ích tập hợp các phương thức `static` thực hiện toàn bộ thao tác vật lý với hệ thống tệp của hệ điều hành (kiểm tra trạng thái, sao chép, di chuyển, xóa, đọc/ghi nhanh và duyệt cây thư mục).

Sau bài học này, bạn sẽ nắm vững:
- Các phương thức kiểm tra trạng thái, quyền hạn và CRUD với thông báo ngoại lệ tường minh.
- Khi nào dùng các hàm rút gọn (`readString`, `readAllBytes`) so với luồng lười (`Files.lines`, `Files.walk`).
- Quy tắc sống còn: **đóng `Stream` trả về từ `Files` bằng `try-with-resources`** để tránh rò rỉ File Descriptor.
- Duyệt cây thư mục lớn không tốn RAM qua `Files.walkFileTree` và `SimpleFileVisitor`.

---

## 2. Kiểm tra trạng thái, quyền hạn và thao tác tệp cơ bản

Khác với `java.io.File.delete()` chỉ trả về `false` mơ hồ khi thất bại, `Files` ném ngoại lệ chi tiết (`NoSuchFileException`, `FileAlreadyExistsException`, `DirectoryNotEmptyException`, `AccessDeniedException`) giúp chẩn đoán nguyên nhân chính xác:

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

Path file = Path.of("config/app.json");

// 1. Kiểm tra tồn tại và loại đối tượng
boolean exists = Files.exists(file);
boolean missing = Files.notExists(file); // An toàn hơn !Files.exists() (xem Q2)
boolean isRegular = Files.isRegularFile(file);
boolean isDir = Files.isDirectory(file);

// 2. Kiểm tra quyền từ góc độ tiến trình JVM hiện tại
boolean readable = Files.isReadable(file);
boolean writable = Files.isWritable(file);
boolean executable = Files.isExecutable(file);

// 3. Tạo, sao chép, di chuyển, xóa
Files.createDirectories(file.getParent()); // Tạo toàn bộ thư mục cha nếu chưa có (không lỗi nếu đã tồn tại)
Files.copy(file, Path.of("config/app-backup.json"), StandardCopyOption.REPLACE_EXISTING);
Files.move(Path.of("config/app-backup.json"), Path.of("config/app-old.json"),
    StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE);
Files.deleteIfExists(Path.of("config/app-old.json"));
```

*(Lưu ý: `StandardCopyOption.ATOMIC_MOVE` yêu cầu hệ thống tệp hỗ trợ và ném `AtomicMoveNotSupportedException` nếu di chuyển khác phân vùng/ổ đĩa; cần xử lý fallback phù hợp.)*

---

## 3. Các hàm đọc/ghi nhanh (cho tệp nhỏ) và `Files.mismatch`

Với các tệp nhỏ như tệp cấu hình (vài KB đến vài MB), `Files` tự mở, đọc/ghi, và tự đóng luồng bên trong chỉ với một lời gọi:

```java
import java.nio.charset.StandardCharsets;

// Nhị phân
byte[] raw = Files.readAllBytes(Path.of("avatar.png"));
Files.write(Path.of("avatar_copy.png"), raw);

// Văn bản từ Java 11+ (mặc định UTF-8, hỗ trợ truyền Charset tường minh)
String json = Files.readString(Path.of("config.json"), StandardCharsets.UTF_8);
Files.writeString(Path.of("config-out.json"), json, StandardCharsets.UTF_8);

// Java 12+: Tìm vị trí byte đầu tiên khác nhau giữa 2 tệp (-1L nếu giống hệt nhau)
long diffByteIndex = Files.mismatch(Path.of("a.bin"), Path.of("b.bin"));
```

**Cảnh báo bộ nhớ:** `readAllBytes()`, `readAllLines()`, và `readString()` nạp **toàn bộ nội dung tệp lên Heap**. Tuyệt đối không dùng các hàm này cho tệp log hoặc video hàng trăm MB / hàng GB vì sẽ gây `OutOfMemoryError`.

---

## 4. Xử lý tệp lớn và duyệt cây thư mục lớn (`Files.lines`, `walk`, `walkFileTree`)

### 4.1. Đọc từng dòng theo luồng lười với `Files.lines(path)`

```java
// QUAN TRỌNG: Bắt buộc dùng try-with-resources để đóng File Descriptor của OS!
try (var lines = Files.lines(Path.of("/var/log/app-5gb.log"), StandardCharsets.UTF_8)) {
    long errorCount = lines
        .filter(line -> line.contains("ERROR"))
        .count();
    System.out.println("Số dòng lỗi: " + errorCount);
}
```

### 4.2. Duyệt cây thư mục: `Files.walk` vs `Files.walkFileTree`

- **`Files.walk(startDir)` (Java 8+):** Trả về `Stream<Path>` cực gọn cho các bộ lọc đơn giản; **bắt buộc bọc trong `try-with-resources`** và cẩn thận ngoại lệ I/O khi vào thư mục bị cấm quyền (`AccessDeniedException`).
- **`Files.walkFileTree(startDir, visitor)` (Java 7+):** Dùng mẫu thiết kế Visitor (`SimpleFileVisitor<Path>`), cho phép điều khiển luồng sâu hơn như bỏ qua thư mục không cần quét (`SKIP_SUBTREE`), dừng ngay lập tức khi tìm thấy (`TERMINATE`), và xử lý gọn lỗi quyền truy cập trong `visitFileFailed(...)`:

```java
import java.io.IOException;
import java.nio.file.FileVisitResult;
import java.nio.file.SimpleFileVisitor;
import java.nio.file.attribute.BasicFileAttributes;

Files.walkFileTree(Path.of("project"), new SimpleFileVisitor<>() {
    @Override
    public FileVisitResult preVisitDirectory(Path dir, BasicFileAttributes attrs) {
        if ("node_modules".equals(dir.getFileName().toString())
                || ".git".equals(dir.getFileName().toString())) {
            return FileVisitResult.SKIP_SUBTREE; // Tiết kiệm I/O bằng cách bỏ qua cả cây con
        }
        return FileVisitResult.CONTINUE;
    }

    @Override
    public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) {
        if (file.getFileName().toString().endsWith(".java")) {
            System.out.println(file);
        }
        return FileVisitResult.CONTINUE;
    }

    @Override
    public FileVisitResult visitFileFailed(Path file, IOException exc) {
        System.err.println("Không đọc được " + file + ": " + exc.getMessage());
        return FileVisitResult.CONTINUE; // Bỏ qua thư mục lỗi quyền thay vì sập toàn bộ quá trình duyệt
    }
});
```

*(Chi phí bộ nhớ của `walkFileTree` chỉ là $O(H)$ với $H$ là độ sâu thư mục, không nạp danh sách hàng triệu tệp vào RAM cùng lúc như `File.listFiles()`.)*

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Tại sao NIO.2 `Files` chọn ném các ngoại lệ cụ thể thay vì trả về `boolean` như `java.io.File`?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về xử lý lỗi (exception handling) và chẩn đoán sự cố I/O.
- **Giải thích / Trả lời:** Phương thức kiểu cũ như `file.delete()` trả về `false` khiến ứng dụng không thể biết lý do thực sự: tệp không tồn tại, đang bị tiến trình khác khóa, thư mục chưa rỗng, hay thiếu quyền truy cập. `Files.delete(path)` ném từng ngoại lệ cụ thể (`NoSuchFileException`, `DirectoryNotEmptyException`, `AccessDeniedException`, `IOException`), giúp lập trình viên bắt đúng nhánh phục hồi hoặc ghi log gỡ lỗi rõ ràng trên production.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời chung chung "vì Java mới thích dùng Exception" mà không chỉ ra sự mù mờ của giá trị trả về `boolean`.
- **Điểm cộng:** Biết khi nào nên dùng `Files.deleteIfExists(path)` (không ném `NoSuchFileException` nếu tệp vốn chưa có, nhưng vẫn ném `DirectoryNotEmptyException` hoặc `AccessDeniedException` nếu xóa thất bại thật).

### Câu hỏi 2: Vì sao JDK cung cấp cả `Files.exists(path)` lẫn `Files.notExists(path)`? Dùng `!Files.exists(path)` có tương đương `Files.notExists(path)` không?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức sâu về trạng thái thứ ba ("không xác định") của hệ thống tệp OS.
- **Giải thích / Trả lời:** Không tương đương! Trong giao tiếp hệ thống tệp, có 3 trạng thái thực tế: (1) Chắc chắn tồn tại (`exists=true`, `notExists=false`), (2) Chắc chắn không tồn tại (`exists=false`, `notExists=true`), và (3) **Không thể xác định** (ví dụ không có quyền duyệt thư mục cha hoặc lỗi thiết bị I/O — khi đó **cả `exists` và `notExists` đều trả về `false`**!). Nếu viết `if (!Files.exists(path))` để suy ra tệp không tồn tại rồi tạo mới, code sẽ hiểu nhầm trạng thái thứ 3 là "tệp chưa có".
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định `Files.notExists(p)` chỉ là hàm viết tắt của `!Files.exists(p)`.
- **Điểm cộng:** Nhấn mạnh thêm về lỗi **TOCTOU (Time-of-Check to Time-of-Use)**: giữa bước `Files.notExists(p)` và `Files.createFile(p)` một tiến trình khác có thể chen vào tạo tệp, nên tốt nhất là gọi thẳng thao tác nguyên tử (`Files.createFile` hoặc `StandardOpenOption.CREATE_NEW`) và bắt `FileAlreadyExistsException`.

### Câu hỏi 3: Cần đếm số dòng lỗi trong một tệp log nặng 5 GB mà không tràn RAM Heap. Nên viết như thế nào và cần lưu ý bẫy tài nguyên nào?
- **Mục đích của câu hỏi:** Kiểm tra kỹ năng xử lý tệp lớn và quản lý tài nguyên File Descriptor với Java Stream.
- **Giải thích / Trả lời:** Tuyệt đối không dùng `Files.readAllLines(path)` vì hàm này tải toàn bộ nội dung vào `List<String>` trên Heap gây `OutOfMemoryError`. Thay vào đó dùng **`Files.lines(path)`** trả về `Stream<String>` đọc lười từng dòng một với bộ nhớ gần như hằng số. **Lưu ý sống còn:** khác với `list.stream()`, stream trả về từ `Files.lines`, `Files.list`, `Files.walk`, và `Files.find` giữ mở một **OS File Handle / DirectoryStream** bên dưới, nên **bắt buộc phải đặt trong `try-with-resources`** (`try (Stream<String> s = Files.lines(path)) { ... }`), nếu không ứng dụng chạy lâu ngày sẽ cạn `ulimit` ("Too many open files").
- **Sai lầm hay gặp (Điểm trừ):** Biết dùng `Files.lines(path).filter(...).count()` nhưng viết trần không bọc `try-with-resources`.
- **Điểm cộng:** Chỉ rõ cả `Files.list(dir)` và `Files.walk(dir)` đều giữ tài nguyên OS cần đóng tương tự `Files.lines(path)`.

### Câu hỏi 4: Khi nào nên chọn `Files.walkFileTree` thay cho `Files.walk`?
- **Mục đích của câu hỏi:** So sánh hai cơ chế duyệt cây thư mục trong NIO.2 ở mức sử dụng thực tế.
- **Giải thích / Trả lời:** `Files.walk` trả về `Stream<Path>`, rất tiện kết hợp lọc bằng Stream API. Tuy nhiên `Files.walk` có hai điểm yếu: (1) nếu đụng một thư mục con bị lỗi quyền (`AccessDeniedException`), luồng Stream có thể bị ngắt giữa chừng ném `UncheckedIOException`; (2) không dễ cắt bỏ việc đi vào cả một nhánh thư mục lớn như `node_modules` hoặc `.git` trước khi nó bị duyệt qua. `Files.walkFileTree` với `SimpleFileVisitor` giải quyết triệt để hai vấn đề trên nhờ `preVisitDirectory` trả về `FileVisitResult.SKIP_SUBTREE` (tránh tốn I/O stat toàn bộ nhánh con), `TERMINATE` để dừng tức thì, và `visitFileFailed` để ghi log rồi tiếp tục an toàn.
- **Sai lầm hay gặp (Điểm trừ):** Không biết `Files.walk` có thể gãy khi gặp một thư mục con không đủ quyền đọc hoặc dùng `.filter(p -> !p.toString().contains("node_modules"))` (lọc *sau khi* OS đã duyệt toàn bộ tệp bên trong `node_modules`!).
- **Điểm cộng:** Chỉ rõ điểm khác biệt hiệu năng thực sự giữa `.filter(...)` trên `Files.walk` (vẫn duyệt qua mọi nhánh rồi mới loại bỏ kết quả) và `FileVisitResult.SKIP_SUBTREE` (không hề bước vào thư mục đó).

### Câu hỏi 5: Thao tác `Files.delete(dir)` với một thư mục đang chứa tệp con có thành công không? Cách xóa đệ quy một thư mục trong Java là gì?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết thực hành thường gặp khi dọn dẹp thư mục tạm hoặc workspace.
- **Giải thích / Trả lời:** `Files.delete(dir)` sẽ **ném `DirectoryNotEmptyException`** nếu thư mục còn chứa bất kỳ tệp hoặc thư mục con nào. JDK không có một hàm đơn `Files.deleteRecursively(dir)` tích hợp sẵn để tránh xóa nhầm dây chuyền nguy hiểm. Hai cách chuẩn để xóa đệ quy là:
  1. Dùng `Files.walkFileTree` xóa từng tệp trong `visitFile` rồi xóa thư mục rỗng trong `postVisitDirectory` (tối ưu nhất, kiểm soát lỗi tốt).
  2. Hoặc dùng `try (var walk = Files.walk(dir)) { walk.sorted(Comparator.reverseOrder()).forEach(...); }` để đảm bảo xóa con trước khi xóa cha.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `Files.delete(dir)` xóa luôn cả thư mục lẫn tệp con bên trong, hoặc dùng `Files.walk(dir)` mà quên `.sorted(Comparator.reverseOrder())` (gặp cha trước con nên xóa thất bại!).
- **Điểm cộng:** Giải thích lý do phải đảo thứ tự `Comparator.reverseOrder()` hoặc xóa trong `postVisitDirectory` (vì luôn phải xóa tệp lá trước rồi mới xóa được thư mục cha).

---

## 6. Bài tập thực hành (Exercises)

1. **Đọc/ghi cấu hình bằng Java 11+ & `Files.mismatch`:** Tạo hai tệp văn bản với `Files.writeString`, sửa 1 ký tự trong tệp thứ hai rồi dùng `Files.mismatch(p1, p2)` để xác nhận chỉ số byte khác biệt đầu tiên.
2. **Dọn dẹp thư mục với `SimpleFileVisitor`:** Tạo một thư mục tạm `sandbox` chứa nhiều tầng thư mục con gồm tệp `.log` và `.txt`. Dùng `Files.walkFileTree` để chỉ xóa các tệp `.log` nhưng giữ lại toàn bộ `.txt` và cấu trúc thư mục, đồng thời thử bỏ qua thư mục `protected_keep` bằng `FileVisitResult.SKIP_SUBTREE`.
3. **Thống kê tệp log an toàn bộ nhớ:** Sinh một tệp văn bản khoảng 100.000 dòng, dùng `try (var lines = Files.lines(path))` để đếm số dòng khớp mẫu và chứng minh tài nguyên được đóng tự động sau khối `try`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class Files](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html)
- [Oracle Java Tutorials: File I/O (Featuring NIO.2)](https://docs.oracle.com/javase/tutorial/essential/io/fileio.html)
- Xem thêm: [Path](135-Path.md), [NIO Overview](134-NIO-Overview.md), [Stream API](../07-Functional-Programming/113-Stream-API.md)
