```yaml
Difficulty: Medium
Prerequisites:
  - 143-Character-Encoding
  - 138-Buffer
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Trọng tâm StandardCharsets, JEP 400 UTF-8 mặc định và CharsetDecoder)
Production Importance: High (Phòng tránh lỗi font giữa các môi trường OS và xử lý dữ liệu byte lỗi an toàn)
Java Version:
  - Java 1.4+ (java.nio.charset.Charset)
  - Java 7+ (StandardCharsets)
  - Java 18+ (JEP 400 - UTF-8 làm defaultCharset trên mọi OS)
```

# 144 - Bộ xử lý bảng mã (`java.nio.charset.Charset`)

## 1. Mục tiêu học tập (Learning Objective)

Để chuyển đổi qua lại giữa thế giới nhị phân (`byte[]` / `ByteBuffer`) và thế giới ký tự (`String` / `CharBuffer`), Java cung cấp lớp trừu tượng **`java.nio.charset.Charset`**. Trong lịch sử Java trước phiên bản 18, việc phụ thuộc ngầm vào bảng mã mặc định của hệ điều hành từng gây ra vô số lỗi vỡ font tiếng Việt khi chuyển ứng dụng từ macOS/Linux sang Windows.

Sau bài học này, bạn sẽ nắm vững:
- Lý do thay thế chuỗi `"UTF-8"` bằng hằng số `StandardCharsets.UTF_8` (Java 7+).
- Nguồn gốc sự cố `Charset.defaultCharset()` trước Java 18 và bước ngoặt **JEP 400 (UTF-8 by Default — Java 18+ / 21 LTS / 25 LTS)**.
- Cách dùng **`CharsetDecoder` / `CharsetEncoder`** với `CodingErrorAction` để phát hiện dữ liệu nhị phân sai định dạng và giải mã an toàn theo từng chunk `ByteBuffer`.

---

## 2. Từ chuỗi `"UTF-8"` tới `StandardCharsets` (Java 7+)

Trước Java 7, khi chuyển chuỗi sang byte bằng tên bảng mã dạng `String`, trình biên dịch bắt buộc phải xử lý ngoại lệ checked `UnsupportedEncodingException` vì có thể gõ sai tên bảng mã lúc viết code:

```java
// Cách cũ trước Java 7: rườm rà và dễ gõ nhầm "UTF8" / "UTF-8"
try {
    byte[] oldBytes = "Xin chào".getBytes("UTF-8");
} catch (java.io.UnsupportedEncodingException e) {
    throw new IllegalStateException(e);
}

// Chuẩn từ Java 7+: Dùng StandardCharsets — an toàn kiểu biên dịch, không cần try-catch
import java.nio.charset.StandardCharsets;

byte[] utf8Bytes = "Xin chào".getBytes(StandardCharsets.UTF_8);
String decoded   = new String(utf8Bytes, StandardCharsets.UTF_8);
```

`StandardCharsets` cung cấp sẵn 6 bảng mã bắt buộc có mặt trên mọi JVM (`US_ASCII`, `ISO_8859_1`, `UTF_8`, `UTF_16BE`, `UTF_16LE`, `UTF_16`). Với các thao tác I/O thông thường, hãy luôn chỉ định tường minh `StandardCharsets.UTF_8`.

---

## 3. Lỗi lịch sử `Charset.defaultCharset()` và bước ngoặt Java 18 (JEP 400)

Khi dùng các API không truyền `Charset` (như `new FileReader("data.txt")`, `new FileWriter("out.txt")`, `"abc".getBytes()`, `new String(bytes)`), JVM sử dụng `Charset.defaultCharset()`:
- **Trên Java <= 17:** `Charset.defaultCharset()` phụ thuộc vào biến môi trường và hệ điều hành (macOS/Linux hiện đại thường là `UTF-8`, trong khi Windows tiếng Anh/Việt lại dùng `windows-1252` hoặc `Cp1258`). Do đó code chạy tốt trên máy dev macOS có thể bị vỡ dấu tiếng Việt ngay khi chạy trên máy hoặc server Windows! (Cách khắc phục trước Java 18 là truyền tường minh `StandardCharsets.UTF_8` vào mọi API I/O hoặc đặt `-Dfile.encoding=UTF-8`).
- **Từ Java 18+ (JEP 400 — UTF-8 by Default, có hiệu lực trong Java 21 LTS và 25 LTS):** Oracle chuẩn hóa **`Charset.defaultCharset()` mặc định luôn là `UTF-8` trên mọi hệ điều hành**, trừ khi người vận hành cố tình truyền cờ tương thích cũ `-Dfile.encoding=COMPAT`. *(Lưu ý: nếu thư viện bạn viết có thể chạy trên cả môi trường JVM cũ hơn 18 hoặc hệ thống có cấu hình JVM flags tùy biến, vẫn luôn truyền `StandardCharsets.UTF_8` tường minh!)*

---

## 4. `CharsetDecoder` & `CharsetEncoder` cho NIO và kiểm tra dữ liệu chặt chẽ

Khi dùng `new String(bytes, StandardCharsets.UTF_8)`, nếu dãy byte chứa chuỗi UTF-8 hỏng, JDK **tự động âm thầm thay thế** byte hỏng bằng ký tự thay thế `\uFFFD` (``) mà không báo lỗi!

Trong giao tiếp NIO ở mức thấp (giải mã `ByteBuffer` từ mạng hoặc tệp tải lên cần kiểm tra nghiêm ngặt tính hợp lệ dữ liệu), ta dùng **`CharsetDecoder`** và cấu hình **`CodingErrorAction`**:

```java
import java.nio.ByteBuffer;
import java.nio.CharBuffer;
import java.nio.charset.CharacterCodingException;
import java.nio.charset.CharsetDecoder;
import java.nio.charset.CodingErrorAction;
import java.nio.charset.StandardCharsets;

CharsetDecoder decoder = StandardCharsets.UTF_8.newDecoder()
    .onMalformedInput(CodingErrorAction.REPORT)      // Báo lỗi ngay nếu dãy byte sai chuẩn UTF-8
    .onUnmappableCharacter(CodingErrorAction.REPORT);// Báo lỗi nếu gặp ký tự không ánh xạ được

ByteBuffer invalidUtf8 = ByteBuffer.wrap(new byte[] { (byte) 0xFF, (byte) 0xFE });
try {
    CharBuffer chars = decoder.decode(invalidUtf8);
} catch (CharacterCodingException e) {
    System.err.println("Dữ liệu đầu vào không phải UTF-8 hợp lệ: " + e.getMessage());
}
```

### Ba chế độ `CodingErrorAction`

- **`REPORT`:** Ném `MalformedInputException` / `UnmappableCharacterException` (khuyên dùng khi kiểm định dữ liệu nhập hoặc parser nghiêm ngặt).
- **`REPLACE`:** Thay thế byte lỗi bằng ký tự thay thế mặc định (`\uFFFD` khi decode) — hành vi ngầm của `String(byte[], Charset)`.
- **`IGNORE`:** Bỏ qua âm thầm byte lỗi — rất dễ làm mất mát dữ liệu một cách im lặng.

### Giải mã luồng `ByteBuffer` phân mảnh (Incremental Decoding)

Khi đọc một tệp lớn bằng `FileChannel` theo từng khối `ByteBuffer` (ví dụ mỗi khối 4 KB), một ký tự tiếng Việt 3 byte có thể bị **cắt đôi** nằm cuối khối 1 và đầu khối 2! Nếu gọi `StandardCharsets.UTF_8.decode(buf)` độc lập cho từng khối, 2 byte bị cắt dở ở cuối khối 1 sẽ bị báo lỗi ``! Cách chuẩn là dùng một `CharsetDecoder` stateful giữ trạng thái dở dang bằng `decoder.decode(inBuf, outCharBuf, endOfInput)`, sau đó gọi `inBuf.compact()` để giữ lại phần byte dở chờ khối tiếp theo.

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: `JEP 400 (Java 18)` thay đổi điều gì liên quan đến `Charset.defaultCharset()` và có cần truyền `StandardCharsets.UTF_8` nữa không?
- **Mục đích của câu hỏi:** Đánh giá cập nhật kiến thức Java 18–25 LTS và thói quen lập trình phòng thủ.
- **Giải thích / Trả lời:** JEP 400 đặt **`UTF-8`** làm `Charset.defaultCharset()` mặc định trên mọi nền tảng (Windows, Linux, macOS), thay vì phụ thuộc vào OS locale như thời Java <= 17. Tuy nhiên, ta **vẫn nên truyền tường minh `StandardCharsets.UTF_8`** ở những API hỗ trợ (như `Files.readString`, `getBytes`, `InputStreamReader`) vì: (1) mã nguồn thể hiện rõ ràng ý định thiết kế, (2) không bị gãy nếu chạy trong môi trường JVM có cờ `-Dfile.encoding=COMPAT`, và (3) riêng `System.out` / `System.err` / `Console` vẫn có thể dùng bảng mã gốc của thiết bị đầu cuối (`native.encoding` / `stdout.encoding`) trên một số bản/cấu hình Windows chứ không phải mọi stream console đều giống tệp!
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng từ Java 18+ mọi I/O (kể cả terminal `System.out` trên Windows cũ) đều tự động hoàn hảo 100% hoặc không biết tới JEP 400 và vẫn bảo mọi phiên bản Java đều lấy OS default charset.
- **Điểm cộng:** Biết phân biệt `file.encoding` (UTF-8 mặc định theo JEP 400) với `native.encoding` / `stdout.encoding` dùng cho Console trên Windows.

### Câu hỏi 2: Khác biệt khi sử dụng `CodingErrorAction.REPORT` so với `REPLACE` và `IGNORE` trong `CharsetDecoder` là gì?
- **Mục đích của câu hỏi:** Kiểm tra tư duy bảo toàn tính toàn vẹn dữ liệu (Data Integrity) khi xử lý tệp/gói tin bên ngoài.
- **Giải thích / Trả lời:** `IGNORE` xóa bỏ âm thầm các chuỗi byte không hợp lệ khiến nội dung bị hụt mất ký tự mà người dùng không hề hay biết (ví dụ mất dấu hoặc mất ký tự trong tên tài khoản). `REPLACE` giữ dấu vết bằng ký tự thay thế (`\uFFFD`), làm sai lệch dữ liệu nếu không kiểm tra lại. `REPORT` dừng lại và ném `CharacterCodingException`, cho phép hệ thống từ chối sớm tệp tải lên sai định dạng (ví dụ khách hàng upload CSV lưu bằng Windows-1252 thay vì UTF-8) thay vì lưu dữ liệu lỗi vào cơ sở dữ liệu.
- **Sai lầm hay gặp (Điểm trừ):** Mặc định `CharsetDecoder` dùng `REPORT` (thực tế khi gọi `charset.decode(bb)` trực tiếp dùng `REPLACE`; bản `newDecoder()` mặc định mới là `REPORT`!).
- **Điểm cộng:** Nhớ chính xác chi tiết tinh tế trong JDK: `StandardCharsets.UTF_8.decode(byteBuffer)` (hàm tiện ích) dùng `REPLACE`, còn `StandardCharsets.UTF_8.newDecoder()` mặc định khởi tạo với `REPORT`!

### Câu hỏi 3: Vì sao tệp CSV UTF-8 xuất từ Excel/Notepad đôi khi đọc vào Java bằng `Files.readAllLines` lại có một ký tự lạ không nhìn thấy ở đầu dòng đầu tiên làm hỏng parse header?
- **Mục đích của câu hỏi:** Kiểm tra kinh nghiệm xử lý sự cố **UTF-8 BOM (Byte Order Mark)** rất phổ biến ngoài thực tế.
- **Giải thích / Trả lời:** Một số phần mềm Windows (như Excel khi chọn *CSV UTF-8* hoặc Notepad cũ) chèn thêm 3 byte **`EF BB BF`** ở đầu tệp để đánh dấu UTF-8 (gọi là UTF-8 BOM, tương ứng ký tự Unicode `\uFEFF`). Trong Java, `UTF_8` decoder không tự động tước bỏ BOM; nên ký tự đầu tiên của dòng 1 trở thành `"\uFEFFid,name"` thay vì `"id,name"`! Dù nhìn in ra màn hình gần như vô hình, phép so sánh `"id".equals(columns[0])` vẫn trả `false`! Cách xử lý chuẩn: kiểm tra dòng/ký tự đầu tiên xem có `startsWith("\uFEFF")` thì cắt bỏ (`substring(1)`), hoặc dùng `BOMInputStream` (Apache Commons IO) / cấu hình Jackson CSV.
- **Sai lầm hay gặp (Điểm trừ):** Gọi `.trim()` với hy vọng cắt được BOM — **bẫy lớn:** `String.trim()` chỉ xóa các ký tự có mã `<= '\u0020'`, không xóa `\uFEFF`! (Ngay cả `String.strip()` trong Java 11+ cũng giữ `\uFEFF` vì `\uFEFF` không còn được xem là Unicode whitespace thông thường theo `Character.isWhitespace`!).
- **Điểm cộng:** Chỉ ra chính xác **`trim()` và `strip()` đều không xóa được `\uFEFF`**, bắt buộc kiểm tra tường minh `startsWith("\uFEFF")`.

### Câu hỏi 4: Khi đọc dữ liệu văn bản qua `FileChannel` theo từng `ByteBuffer` cố định (ví dụ 1024 byte), làm sao tránh làm gãy một ký tự tiếng Việt 3 byte nằm vắt ngang ranh giới giữa hai lần đọc?
- **Mục đích của câu hỏi:** Đánh giá năng lực lập trình NIO kết hợp xử lý Charset thực chiến.
- **Giải thích / Trả lời:** Nếu mỗi lần đọc xong gọi thẳng `StandardCharsets.UTF_8.decode(buf)` rồi `buf.clear()`, những byte dở dang của một ký tự đa byte ở cuối chunk sẽ bị coi là *malformed* và biến thành `\uFFFD`. Cách xử lý chuẩn:
  1. Tạo một `CharsetDecoder` dùng chung suốt quá trình đọc và gọi `decoder.decode(byteBuf, charBuf, false)` (`endOfInput = false`).
  2. Hàm này tự dừng lại ngay trước các byte dở dang ở cuối `byteBuf`, để nguyên `position` tại đầu dãy byte dở đó.
  3. Gọi `byteBuf.compact()` để dồn 1–3 byte dở dang về đầu buffer chờ chunk tiếp theo nối tiếp vào sau!
  4. Ở chunk cuối cùng (EOF), gọi `decode(..., true)` và `decoder.flush(charBuf)`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ chỉ cần tăng kích thước buffer lên lớn hơn là hết bị cắt ngang (sai — dù 4 KB hay 64 KB thì ranh giới chunk vẫn có xác suất rơi vào giữa một ký tự tiếng Việt 3 byte hoặc Emoji 4 byte!).
- **Điểm cộng:** Biết giải thích trọn vẹn 4 bước `decode(in, out, false)` -> `compact()` -> `decode(in, out, true)` -> `flush(out)`.

### Câu hỏi 5: Khi cấu hình JDBC URL (như MySQL/PostgreSQL) và HTTP API cho ứng dụng Java hỗ trợ đa ngôn ngữ/Emoji, cần đồng bộ `Charset` ở những điểm nào?
- **Mục đích của câu hỏi:** Kiểm tra tư duy End-to-End Encoding Pipeline.
- **Giải thích / Trả lời:** Để không bị lỗi mã hóa ở bất kỳ mắt xích nào, cần đồng bộ đồng nhất `UTF-8` trên toàn chuỗi đi của dữ liệu: (1) File nguồn / thuộc tính đọc ghi trong Java dùng `StandardCharsets.UTF_8`; (2) HTTP Request/Response header khai báo `Content-Type: application/json; charset=UTF-8`; (3) JDBC driver và kết nối sử dụng UTF-8 (ví dụ MySQL cần `utf8mb4` ở cấp database/table/column để chứa đủ Emoji 4 byte); và (4) JSON/HTML serializer (Jackson mặc định dùng UTF-8).
- **Sai lầm hay gặp (Điểm trừ):** Chỉ sửa mỗi code Java đọc/ghi tệp mà bỏ quên charset của cột DB (`utf8mb3` vs `utf8mb4`) hoặc HTTP header.
- **Điểm cộng:** Nhấn mạnh vai trò của `utf8mb4` khi lưu dữ liệu người dùng có Emoji hoặc ký tự hiếm.

---

## 6. Bài tập thực hành (Exercises)

1. **Tái hiện lỗi Mojibake và kiểm tra dữ liệu bằng `CharsetDecoder`:** Mã hóa chuỗi `"Kiểm tra dữ liệu tiếng Việt 😀"` sang `byte[]` theo `StandardCharsets.UTF_8`. Thử giải mã nhầm sang `ISO_8859_1`, sau đó viết một `CharsetDecoder` cấu hình `CodingErrorAction.REPORT` để bắt ngoại lệ khi truyền vào mảng byte UTF-8 bị cắt mất byte cuối.
2. **Xử lý chuỗi UTF-8 bị cắt ngang qua hai `ByteBuffer`:** Tạo mảng byte UTF-8 của `"Việt"`, đặt vào một `ByteBuffer` 2 byte trước và 3 byte sau, sau đó giải mã bằng `decoder.decode(in, out, false)` + `in.compact()` để chứng minh chữ `'ệ'` ghép lại nguyên vẹn không bị biến thành `\uFFFD`.
3. **Tạo và xử lý UTF-8 BOM:** Tạo tệp CSV bắt đầu bằng `EF BB BF` + `"id,name\n1,An"`, đọc bằng `Files.readAllLines(path, StandardCharsets.UTF_8)` và viết hàm helper loại bỏ BOM an toàn ở đầu dòng đầu tiên.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class Charset](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/charset/Charset.html)
- [Oracle JDK 21 Documentation: Class StandardCharsets](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/charset/StandardCharsets.html)
- [JEP 400: UTF-8 by Default](https://openjdk.org/jeps/400)
- Xem thêm: [Character Encoding](143-Character-Encoding.md), [Buffer](138-Buffer.md), [Reader](126-Reader.md)
