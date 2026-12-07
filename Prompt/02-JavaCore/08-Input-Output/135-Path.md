```yaml
Difficulty: Basic
Prerequisites:
  - 134-NIO-Overview
  - 123-File
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Low đến Medium (Thường kiểm tra API hiện đại & lỗ hổng Path Traversal)
Production Importance: High (Chuẩn mực biểu diễn đường dẫn trên Java 7+)
Java Version:
  - Java 7 (NIO.2 - Paths.get)
  - Java 11+ (Path.of trực tiếp trên interface)
```

# 135 - Đường dẫn hiện đại (`java.nio.file.Path`)

## 1. Mục tiêu học tập (Learning Objective)

Lớp `java.io.File` cũ gộp chung hai trách nhiệm không liên quan: xử lý chuỗi đường dẫn và thực thi lời gọi hệ thống xuống đĩa cứng (xóa, tạo thư mục, kiểm tra quyền). Từ Java 7 (NIO.2), Java tách rạch ròi hai vai trò này theo nguyên lý trách nhiệm đơn lẻ (SRP):
- **`java.nio.file.Path`:** Chỉ đại diện cho đường dẫn logic trên bộ nhớ (bất biến - immutable), phục vụ phân tích, ghép nối, và chuẩn hóa đường dẫn hoàn toàn **không chạm vào hệ thống tệp vật lý** (trừ các hàm như `toRealPath()`).
- **`java.nio.file.Files`:** Lớp tiện ích chuyên đảm nhận toàn bộ thao tác I/O thực tế trên ổ đĩa.

Sau bài học này, bạn sẽ nắm chắc cách khởi tạo `Path` chuẩn từ Java 11+, các phép biến đổi đường dẫn (`normalize`, `resolve`, `relativize`), và kỹ thuật phòng chống **lỗ hổng Path Traversal** khi xử lý đường dẫn do người dùng cung cấp.

---

## 2. Khởi tạo `Path` (Java 7 vs Java 11+)

`Path` là một `interface` (không thể dùng `new Path(...)`), đối tượng thực tế được tạo qua factory method tùy thuộc hệ điều hành (`UnixPath` hoặc `WindowsPath`):

```java
import java.nio.file.Path;
import java.nio.file.Paths;

// Java 7 – 10: Qua lớp tiện ích Paths
Path p1 = Paths.get("projects", "java-core", "Main.java");

// Java 11+: Khuyến nghị gọi trực tiếp Path.of(...) gọn và nhất quán với List.of/Map.of
Path p2 = Path.of("projects/java-core/Main.java");
Path p3 = Path.of("projects", "java-core", "Main.java"); // Tự chèn dấu phân cách chuẩn theo OS
```

*(Lưu ý: Lệnh `Path.of(...)` chỉ tạo đối tượng chuỗi đường dẫn trên RAM, **không** kiểm tra tệp có thực sự tồn tại trên đĩa cứng hay không.)*

---

## 3. Các phép toán phân tích và chuẩn hóa đường dẫn

Mỗi đối tượng `Path` là **bất biến (immutable)**: mọi phép biến đổi đều trả về một thực thể `Path` mới.

### 3.1. Trích xuất thành phần đường dẫn

```java
Path path = Path.of("/opt/app/config/application.yml");

Path fileName = path.getFileName(); // application.yml
Path parent   = path.getParent();   // /opt/app/config
Path root     = path.getRoot();     // / (hoặc C:\ trên Windows; trả về null nếu là đường dẫn tương đối)
int count     = path.getNameCount();// 4 (opt, app, config, application.yml - không tính root)
```

### 3.2. Chuẩn hóa đường dẫn (`normalize`)

Loại bỏ các đoạn thừa như `.` (thư mục hiện tại) và xử lý `..` (lùi lên thư mục cha) ngay trên chuỗi đường dẫn:

```java
Path messy = Path.of("/opt/app/./logs/../config/app.properties");
Path clean = messy.normalize();
// Kết quả: /opt/app/config/app.properties
```

### 3.3. Nối đường dẫn (`resolve`) và đường dẫn anh em (`resolveSibling`)

```java
Path baseDir = Path.of("/var/data");
Path subFile = baseDir.resolve("reports/2026.csv");       // /var/data/reports/2026.csv
Path sibling = subFile.resolveSibling("2026-summary.csv");// /var/data/reports/2026-summary.csv

// LƯU Ý QUAN TRỌNG: Nếu tham số truyền vào resolve() là đường dẫn TUYỆT ĐỐI,
// resolve() sẽ TRẢ VỀ CHÍNH ĐƯỜNG DẪN TUYỆT ĐỐI ĐÓ và bỏ qua baseDir!
Path surprise = baseDir.resolve("/etc/passwd"); // Kết quả là: /etc/passwd !
```

### 3.4. Tính đường dẫn tương đối giữa hai vị trí (`relativize`)

```java
Path from = Path.of("/opt/app/src");
Path to   = Path.of("/opt/app/test/UnitTest.java");

Path relative = from.relativize(to); // ../test/UnitTest.java
```

*(Lưu ý: Cả hai `Path` truyền vào `relativize()` phải cùng loại — cả hai đều tương đối hoặc cả hai đều tuyệt đối — nếu không sẽ ném `IllegalArgumentException`.)*

---

## 4. Cảnh báo bảo mật thực chiến: Phòng chống Path Traversal

Đây là lỗ hổng bảo mật rất phổ biến (OWASP Top 10) khi ghép trực tiếp tên tệp người dùng upload/tải về vào thư mục lưu trữ của máy chủ:

```java
Path uploadRoot = Path.of("/var/app/uploads").toAbsolutePath().normalize();

// Kịch bản tấn công: userInput = "../../etc/passwd" hoặc "/etc/passwd"
public Path safeResolve(String userInput) {
    Path resolved = uploadRoot.resolve(userInput).normalize();
    if (!resolved.startsWith(uploadRoot)) {
        throw new SecurityException("Phát hiện đường dẫn thoát khỏi thư mục gốc cho phép: " + userInput);
    }
    return resolved;
}
```

Nhờ kết hợp `resolve(...)`, `.normalize()` và kiểm tra `resolved.startsWith(uploadRoot)`, mọi mưu đồ chèn `../` hoặc truyền đường dẫn tuyệt đối `/etc/passwd` đều bị chặn đứng trước khi chạm vào `Files`. *(Lưu ý không dùng `String.startsWith` thay thế, vì `/var/app/uploads-secret` khớp chuỗi tiền tố `/var/app/uploads` nhưng `Path.startsWith` kiểm tra theo từng segment thư mục nên an toàn hoàn toàn!)*

---

## 5. Chuyển đổi qua lại với `java.io.File` (Legacy Compatibility)

Khi tích hợp các thư viện cũ vẫn nhận `java.io.File`:
- `Path -> File`: `path.toFile()` (chỉ hoạt động với `Path` thuộc hệ thống tệp mặc định; nếu là `Path` trong `ZipFileSystem` ảo sẽ ném `UnsupportedOperationException`).
- `File -> Path`: `file.toPath()`.

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: `java.nio.file.Path` khắc phục điểm yếu thiết kế nào của `java.io.File`?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về Single Responsibility Principle (SRP) và thiết kế API NIO.2.
- **Giải thích / Trả lời:** `java.io.File` ôm đồm cả xử lý đường dẫn lẫn lời gọi I/O xuống đĩa (với nhiều hàm trả `boolean` không rõ lý do lỗi và phụ thuộc hành vi từng HĐH). `Path` áp dụng SRP khi tách riêng làm kiểu biểu diễn tọa độ bất biến trên bộ nhớ, cung cấp đầy đủ phép toán đường dẫn chuẩn đa nền tảng (`normalize`, `resolve`, `relativize`), còn toàn bộ I/O vật lý chuyển sang lớp `Files` với ngoại lệ tường minh. Hơn nữa `Path` là interface nên hỗ trợ hệ thống tệp ảo (như đọc bên trong file `.zip`/`.jar` hoặc hệ thống tệp in-memory `Jimfs` khi viết unit test!).
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói "`Path` là bản mới của `File`" mà không chỉ rõ sự tách biệt trách nhiệm giữa `Path` và `Files`, cũng như lợi ích hệ thống tệp ảo (`FileSystem`).
- **Điểm cộng:** Nêu được khả năng dùng `Jimfs` hoặc `FileSystems.newFileSystem` (đọc nội dung bên trong file `.zip` như một cây thư mục bình thường qua `Path` và `Files`).

### Câu hỏi 2: Sự khác biệt giữa `path.normalize()`, `path.toAbsolutePath()`, và `path.toRealPath()` là gì?
- **Mục đích của câu hỏi:** Phân biệt thao tác thuần túy trên chuỗi RAM với thao tác có truy cập hệ thống tệp vật lý.
- **Giải thích / Trả lời:**
  - `normalize()`: Thuần túy xử lý chuỗi trên RAM, loại bỏ `.` và thu gọn `..`; **không** đụng ổ đĩa, không biết tệp có tồn tại hay không và không giải quyết symbolic link.
  - `toAbsolutePath()`: Ghép thêm thư mục làm việc hiện tại (`user.dir`) nếu đường dẫn ban đầu là tương đối; cũng không kiểm tra tệp có thật trên đĩa và giữ nguyên các đoạn `./..` nếu chưa gọi `normalize()`.
  - `toRealPath()`: **Chạm tới hệ thống tệp vật lý** — chuẩn hóa đường dẫn tuyệt đối, giải quyết mọi symbolic link về đường dẫn thật cuối cùng trên đĩa, và ném `IOException` (`NoSuchFileException`) nếu tệp không tồn tại.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `normalize()` tự động xác minh tệp tồn tại hoặc tự giải quyết symbolic link trên Linux.
- **Điểm cộng:** Chỉ ra một lỗ hổng kinh điển: `normalize()` thuần túy trên chuỗi có thể nhầm nếu một segment trước `..` là symbolic link! Khi kiểm tra bảo mật trên hệ thống cho phép symlink, `toRealPath()` (cho đường dẫn đã tồn tại) kết hợp `startsWith` cho kết quả đáng tin cậy nhất.

### Câu hỏi 3: Điều gì xảy ra nếu gọi `Path.of("/data/uploads").resolve("/etc/shadow")`? Vì sao `Path.startsWith` an toàn hơn `String.startsWith` khi kiểm tra Path Traversal?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức xử lý đường dẫn đầu vào không tin cậy trong bảo mật ứng dụng.
- **Giải thích / Trả lời:** Theo hợp đồng của `resolve(other)`, nếu `other` là đường dẫn tuyệt đối (`isAbsolute() == true`), kết quả trả về là chính `other` (`/etc/shadow`) chứ không ghép nối sau `/data/uploads`. Để chống Path Traversal, phải gọi `baseDir.resolve(userInput).normalize()` rồi kiểm tra `resolved.startsWith(baseDir)`. Dùng `Path.startsWith(Path)` tốt hơn `String.startsWith(String)` vì `Path.startsWith` so khớp theo **từng thành phần tên thư mục nguyên vẹn**; nhờ vậy đường dẫn `/data/uploads_backup/a.txt` sẽ trả về `false` đối với gốc `/data/uploads`, trong khi `String.startsWith("/data/uploads")` lại lọt lưới trả về `true`!
- **Sai lầm hay gặp (Điểm trừ):** Dùng `String.replace("../", "")` làm bộ lọc (dễ bị qua mặt bởi chuỗi lồng nhau như `....//` hoặc URL-encoded) hoặc dùng `String.startsWith` thiếu dấu `/` cuối.
- **Điểm cộng:** Phân tích gọn bẫy tiền tố tên thư mục trùng nhau (`/uploads` vs `/uploads_private`).

### Câu hỏi 4: Tại sao `Paths.get(...)` được bổ sung thêm `Path.of(...)` từ Java 11?
- **Mục đích của câu hỏi:** Kiểm tra sự cập nhật ngôn ngữ Java qua các bản LTS.
- **Giải thích / Trả lời:** Từ Java 8+, interface được phép chứa `static` method. Khi NIO.2 ra mắt ở Java 7, Java chưa hỗ trợ static method trong interface nên buộc phải tạo lớp tiện ích phụ `Paths` chứa `Paths.get(...)` (tương tự cặp `Collection` – `Collections`). Sang Java 11, Oracle thêm `Path.of(...)` trực tiếp vào interface `Path` để đồng bộ với quy ước factory method hiện đại (`List.of`, `Set.of`, `Map.of`) và cho phép dần không cần import thêm lớp `Paths` nữa (`Paths.get` giờ chỉ gọi ủy quyền lại cho `Path.of`).
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `Path.of()` và `Paths.get()` khác nhau về thuật toán phân tích đường dẫn.
- **Điểm cộng:** Nhớ đúng lý do lịch sử là **Java 8 cho phép static method trong interface**, mở đường cho `Path.of` ở Java 11.

### Câu hỏi 5: Nếu gọi `Path.of("config.json").getParent()` thì kết quả là gì?
- **Mục đích của câu hỏi:** Kiểm tra bẫy `NullPointerException` phổ biến khi xử lý đường dẫn tương đối đơn cấp.
- **Giải thích / Trả lời:** Kết quả trả về là **`null`** chứ không phải thư mục hiện tại `"."`! Vì đường dẫn chỉ có một thành phần tên (`getNameCount() == 1`) và không có gốc/thư mục cha nào trong chuỗi biểu diễn. Nếu code sau đó viết ngay `Files.createDirectories(path.getParent())` mà không kiểm tra `parent != null` (hoặc không gọi `.toAbsolutePath()` trước), chương trình sẽ ném `NullPointerException`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `getParent()` tự trả về thư mục làm việc hiện tại hoặc `Path.of(".")`.
- **Điểm cộng:** Nêu ngay thói quen an toàn: luôn chuyển `.toAbsolutePath()` hoặc kiểm tra `if (parent != null) Files.createDirectories(parent)` trước khi thao tác tạo thư mục cha.

---

## 7. Bài tập thực hành (Exercises)

1. **Thực hành `normalize`, `resolve`, `relativize`:**
   - Cho `String raw = "/home/dev/../admin/./reports/../logs/app.log"`. Hãy tự tính bằng tay đường dẫn chuẩn hóa rồi đối chiếu với `Path.of(raw).normalize()`.
   - Tính đường dẫn tương đối từ `/var/www/app/public` tới `/var/www/app/config/db.yml` bằng `relativize`.
2. **Xây dựng bộ lọc bảo vệ tải tệp an toàn:** Viết phương thức `Path resolveUserFile(Path rootDir, String requestedFile)` kiểm tra chống lại cả đầu vào chứa `../`, đầu vào tuyệt đối `/etc/passwd`, và thư mục gần giống tên như `../rootDir_secret/key.txt`.
3. **Thử nghiệm `getParent()`:** Chạy thử `Path.of("notes.txt").getParent()` so với `Path.of("notes.txt").toAbsolutePath().getParent()` để ghi nhớ cách phòng tránh `NullPointerException`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Path](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html)
- [Oracle Java Tutorials: Path Operations](https://docs.oracle.com/javase/tutorial/essential/io/pathOps.html)
- Xem thêm: [Files](136-Files.md), [File (Legacy)](123-File.md), [NIO Overview](134-NIO-Overview.md)
