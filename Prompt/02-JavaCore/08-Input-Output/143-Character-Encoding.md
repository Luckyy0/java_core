```yaml
Difficulty: Medium
Prerequisites:
  - 126-Reader
  - 127-Writer
Estimated Reading Time: 35 min
Estimated Practice Time: 15 min
Interview Frequency: High (Trọng tâm Unicode vs UTF-8/UTF-16, char 16-bit, Surrogate Pairs và Compact Strings)
Production Importance: High (Nguyên nhân hàng đầu của lỗi font tiếng Việt Mojibake và cắt sai Emoji)
Java Version:
  - Java 1.0+ (Kiểu char 16-bit / UTF-16)
  - Java 9+ (Compact Strings JEP 254)
  - Java 18+ (UTF-8 làm Charset mặc định JEP 400)
```

# 143 - Mã hóa ký tự (`Character Encoding`), Unicode và `String` trong Java

## 1. Mục tiêu học tập (Learning Objective)

Tại sao biểu thức `"😀".length()` trong Java lại trả về **`2`** thay vì `1`? Tại sao cắt chuỗi tiếng Việt hoặc Emoji bằng `substring(0, 1)` đôi khi làm xuất hiện ký tự lỗi `` `?` ``? Và làm thế nào Java 9 giảm gần một nửa bộ nhớ Heap cho các chuỗi ASCII?

Sau bài học này, bạn sẽ nắm vững:
- Sự khác biệt cốt lõi giữa **Bảng mã trừu tượng (Unicode Code Point)** và **Định dạng mã hóa byte (Character Encoding: UTF-8, UTF-16, UTF-32)**.
- Thiết kế lịch sử của kiểu `char` 16-bit trong Java và cơ chế **Surrogate Pairs** cho ký tự ngoài mặt phẳng cơ bản (như Emoji).
- Cách đếm và cắt chuỗi an toàn theo Code Point thay vì `char`.
- Kiến trúc **Compact Strings (JEP 254 — Java 9+)** thay `char[]` bằng `byte[]` kèm cờ `coder`.

---

## 2. Phân biệt Bảng mã (Character Set / Unicode) và Mã hóa (Encoding)

Máy tính chỉ lưu trữ các dãy byte (`0` và `1`). Để biểu diễn văn bản, ta cần hai tầng quy ước tách biệt:

1. **Tầng gán mã số (Unicode Code Point):** Hiệp hội Unicode cấp cho mỗi ký tự trên thế giới một mã số định danh duy nhất (viết dạng `U+XXXX`), ví dụ:
   - `'A'` -> `U+0041`
   - `'V'`, `'ệ'` -> `'ệ'` là `U+1EC7`
   - Emoji `'😀'` -> `U+1F600` (lớn hơn giới hạn $65\,535$ của 16-bit!).
2. **Tầng mã hóa xuống dãy byte (Encoding — UTF-8, UTF-16, UTF-32):** Quy tắc chuyển đổi con số Code Point thành byte để lưu xuống đĩa hoặc truyền qua mạng:
   - **UTF-8:** Mã hóa độ dài thay đổi (1–4 byte). Ký tự ASCII tốn đúng **1 byte** (tương thích ngược hoàn toàn với ASCII), ký tự tiếng Việt có dấu thường tốn 2–3 byte, Emoji tốn 4 byte. **Chuẩn bắt buộc của Web, JSON và REST API.**
   - **UTF-16:** Dùng đơn vị 16-bit (2 byte). Các ký tự phổ thông nằm trong vùng BMP (`U+0000..U+FFFF`) tốn 2 byte; các ký tự mở rộng (`U+10000..U+10FFFF` như Emoji) cần 4 byte.
   - **UTF-32:** Cố định 4 byte cho mọi ký tự — lãng phí bộ nhớ nên hiếm dùng cho lưu trữ/truyền tải.

**Hiện tượng lỗi font (Mojibake):** Xảy ra khi chuỗi byte được **mã hóa bằng một chuẩn** (ví dụ `UTF-8`), nhưng phía đọc lại **giải mã nhầm bằng chuẩn khác** (ví dụ `ISO-8859-1` hoặc `Windows-1252`), khiến hai hoặc ba byte tiếng Việt bị tách nhầm thành các ký tự Latin lạ.

---

## 3. Thiết kế `char` 16-bit của Java và Surrogate Pairs

Năm 1995, Unicode mới chỉ dùng dải 16-bit (tối đa $65\,536$ ký tự), nên Java thiết kế kiểu nguyên thủy `char` có kích thước **16-bit không dấu (`0..65535`)** và quy định `String.length()` trả về **số lượng `char` (UTF-16 code units)** chứ không phải số ký tự nhìn thấy trên màn hình.

Khi Unicode mở rộng vượt mốc $65\,535$ lên hơn 1,1 triệu điểm mã:
- Những ký tự ngoài mặt phẳng cơ bản (Supplementary Characters, như Emoji `'😀' U+1F600`) phải tách thành **hai `char` ghép đôi (Surrogate Pair: High Surrogate + Low Surrogate)**.
- Hệ quả thực tế rất dễ gây bug:

```java
String smile = "😀";
System.out.println(smile.length());                         // In ra: 2 (sai nếu nghĩ là 1 ký tự!)
System.out.println(smile.codePointCount(0, smile.length())); // In ra: 1 (đúng số Unicode Code Point)

// NGUY HIỂM: Cắt nhầm giữa một cặp Surrogate Pair tạo ra chuỗi lỗi!
String broken = smile.substring(0, 1); // Chỉ lấy 1 nửa High Surrogate vô nghĩa
```

**Cách duyệt và thao tác an toàn với mọi Unicode Code Point:**

```java
String text = "Xin chào 😀";
// Duyệt từng codePoint (int 32-bit) thay vì charAt(i)
text.codePoints().forEach(cp -> {
    String ch = Character.toString(cp); // Java 11+: chuyển thẳng code point thành String
    System.out.println(ch + " -> U+" + Integer.toHexString(cp).toUpperCase());
});
```

---

## 4. Cột mốc Java 9: Compact Strings (JEP 254)

Trước Java 9, bên trong `java.lang.String` luôn lưu một mảng `private final char value[]`. Với chuỗi thuần tiếng Anh như `"configuration-key"`, mỗi ký tự ASCII chỉ dùng byte thấp và lãng phí hoàn toàn byte cao toàn số `0` — gây lãng phí ~50% bộ nhớ chuỗi trên JVM Heap.

Từ **Java 9 (JEP 254 — Compact Strings)**, JDK thay đổi cấu trúc nội bộ của `String`:

```java
// Lưu trữ nội bộ bên trong java.lang.String từ Java 9+ (khái niệm)
private final byte[] value;
private final byte coder; // LATIN1 (0) hoặc UTF16 (1)
```

- Nếu chuỗi chỉ chứa ký tự trong bảng **ISO-8859-1 / Latin-1 (`0x00..0xFF`)**: đặt `coder = LATIN1`, mỗi ký tự chỉ chiếm **1 byte** trong `byte[] value` — tiết kiệm ~50% RAM cho phần lớn key, URL, JSON field name, và log tiếng Anh.
- Nếu chuỗi chứa bất kỳ ký tự nào vượt `0xFF` (như tiếng Việt có dấu `'ệ'`, chữ Nhật, Emoji): JVM tự động đặt `coder = UTF16` và lưu dạng **2 byte/code unit** cho chuỗi đó.
- Thay đổi này hoàn toàn minh bạch với API công khai, giảm đáng kể áp lực Garbage Collector trong thực tế.

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Hiện tượng chữ tiếng Việt biến thành chuỗi ký tự lạ (Mojibake) hình thành như thế nào và làm sao ngăn chặn triệt để?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về vòng đời encode/decode giữa ứng dụng Java, HTTP, Database và hệ điều hành.
- **Giải thích / Trả lời:** Mojibake xảy ra do **lệch bộ mã hóa giữa bên ghi và bên đọc** (encode bằng Charset A nhưng decode bằng Charset B). Ví dụ chuỗi `"Tiếng"` được chuyển thành byte bằng `UTF-8` (chữ `'ế'` thành 3 byte `E1 BA BF`), nhưng phía đọc (trình duyệt thiếu `charset=UTF-8`, hoặc `FileReader` trên JDK <= 17 chạy trên Windows dùng `Windows-1252`, hoặc kết nối JDBC thiếu UTF-8) lại giải mã từng byte đó theo bảng 1-byte `ISO-8859-1`/`Cp1252`, biến 1 ký tự Việt thành 3 ký tự lạ. Cách trị triệt để: thống nhất một chuẩn **`StandardCharsets.UTF_8`** xuyên suốt từ nguồn tệp/I/O, header HTTP `Content-Type: ...; charset=UTF-8`, cấu hình JDBC/DB (`utf8mb4`), và từ Java 18+ JDK cũng mặc định `UTF-8` (JEP 400).
- **Sai lầm hay gặp (Điểm trừ):** Dùng mẹo vá tạm `new String(str.getBytes(ISO_8859_1), UTF_8)` một cách mù quáng (nếu dữ liệu gốc đã từng bị giải mã qua `REPLACE` thành ký tự `?` hoặc `\uFFFD` thì dữ liệu gốc đã mất vĩnh viễn không thể khôi phục!).
- **Điểm cộng:** Giải thích rõ khi byte lỗi đã bị chuyển thành ký tự thay thế `'?'` (0x3F) hay `'\uFFFD'`, thông tin bit ban đầu đã bị phá hủy không thể đảo ngược.

### Câu hỏi 2: Tại sao `"😀".length()` bằng `2` trong Java và cách cắt hoặc giới hạn độ dài chuỗi (như kiểm tra `maxLength = 10` ký tự cho bình luận) thế nào cho đúng?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực chiến về UTF-16 `char`, Surrogate Pairs và xử lý ký tự đa ngôn ngữ/Emoji.
- **Giải thích / Trả lời:** Kiểu `char` và `String.length()` của Java đo theo đơn vị **UTF-16 code unit (16-bit)** chứ không phải ký tự Unicode (Code Point). Ký tự ngoài vùng BMP (`> U+FFFF`) như Emoji `😀` (`U+1F600`) được biểu diễn bằng một cặp Surrogate (2 `char`), nên `length()` trả về `2`. Nếu cắt bằng `str.substring(0, max)` tại ranh giới giữa High Surrogate và Low Surrogate sẽ tạo ra một ký tự hỏng không hợp lệ (invalid UTF-16) có thể làm lỗi parser XML/JSON hoặc database. Cách đúng để đếm là `str.codePointCount(0, str.length())`, và khi cắt phải dùng `str.offsetByCodePoints(0, maxCodePoints)`!
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nhớ dùng `codePointCount` để đếm, nhưng lúc cắt vẫn gọi `substring(0, max)` (vẫn có nguy cơ chém đôi Emoji!).
- **Điểm cộng:** Biết giới thiệu thêm khái niệm **Grapheme Cluster** (ví dụ cờ quốc gia, Emoji gia đình ghép bởi ZWJ `\u200D`, hoặc chữ `'á'` viết dạng tổ hợp NFD gồm `'a'` + dấu sắc `'\u0301'` gồm 2 code point — Java 20+ hỗ trợ `BreakIterator.getCharacterInstance()` hoặc regex `\X` trong `Pattern` để đếm đúng "ký tự mắt người nhìn thấy"!).

### Câu hỏi 3: Kiến trúc `Compact Strings` từ Java 9 thay đổi gì bên trong `java.lang.String` và liệu điều đó có làm `String` dùng UTF-8 bên trong không?
- **Mục đích của câu hỏi:** Phá bỏ ngộ nhận phổ biến về Compact Strings (rất nhiều ứng viên nhầm Latin-1 với UTF-8!).
- **Giải thích / Trả lời:** Từ Java 9 (JEP 254), `String` đổi mảng lưu trữ từ `char[]` sang `byte[]` kèm 1 byte cờ `coder`. Nếu toàn bộ ký tự nằm trong dải Latin-1 (`0..255`), `coder = LATIN1` (1 byte/ký tự); nếu có dù chỉ 1 ký tự `> 255` (ví dụ tiếng Việt hoặc Emoji), toàn bộ chuỗi dùng `coder = UTF16` (2 byte/code unit). Lưu ý: **Compact Strings dùng `LATIN1` và `UTF16`, KHÔNG phải UTF-8!** Lý do Java giữ `LATIN1`/`UTF16` cố định độ rộng code unit thay vì UTF-8 là để giữ thao tác `charAt(i)` đạt độ phức tạp **$O(1)$** (truy cập thẳng `value[i]` hoặc `2*i`), trong khi UTF-8 có độ dài thay đổi 1–4 byte không thể truy cập ngẫu nhiên theo chỉ số `charAt(i)` trong $O(1)$.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định Java 9 chuyển nội bộ `String` sang lưu bằng UTF-8.
- **Điểm cộng:** Giải thích chính xác lý do **duy trì `charAt(i)` $O(1)$** khiến JDK chọn cặp `LATIN1`/`UTF16` thay vì UTF-8!

### Câu hỏi 4: Tại sao một cột `VARCHAR(10)` trong cơ sở dữ liệu đôi khi nhận được chuỗi Java có `str.length() == 8` nhưng lại báo lỗi vượt độ dài, hoặc lưu được `"😀"` nhưng mất dấu tiếng Việt tùy collation?
- **Mục đích của câu hỏi:** Liên kết kiến thức Unicode/UTF-8 giữa tầng Java và tầng Database (`utf8` vs `utf8mb4` trong MySQL/MariaDB, byte vs char length).
- **Giải thích / Trả lời:** Có hai nguyên nhân kinh điển: (1) Nếu cột DB định nghĩa theo **số byte** (ví dụ `VARCHAR2(10 BYTE)` trong Oracle) chứ không phải số ký tự, 8 chữ tiếng Việt UTF-8 có thể chiếm tới 16–24 byte và bị từ chối; (2) Trong MySQL cổ điển, charset tên là `utf8` (thực chất là `utf8mb3`) chỉ hỗ trợ tối đa 3 byte/ký tự (vùng BMP), nên mọi Emoji 4 byte (UTF-8) hoặc Surrogate Pair đều bị ném lỗi khi chèn — bắt buộc phải dùng **`utf8mb4`** mới hỗ trợ đầy đủ 4 byte Unicode.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nghĩ đến độ dài `String.length()` trong Java mà không phân biệt `BYTE` vs `CHAR` hay `utf8` (3-byte) vs `utf8mb4` (4-byte).
- **Điểm cộng:** Phân biệt chuẩn `utf8mb4` so với `utf8mb3` và biết chuẩn hóa chuỗi tiếng Việt tổ hợp vs dựng sẵn bằng `java.text.Normalizer` (`Form.NFC`) khi so sánh/tìm kiếm chuỗi.

### Câu hỏi 5: Tại sao hai chuỗi `"á"` nhìn trên màn hình giống hệt nhau nhưng `"á".equals(...)` đôi khi trả về `false`? Cách xử lý là gì?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực tế về Unicode Normalization (NFC vs NFD — rất hay gặp với bộ gõ macOS / tên tệp tiếng Việt).
- **Giải thích / Trả lời:** Trong Unicode, ký tự có dấu tiếng Việt như `'á'` có hai cách biểu diễn hợp lệ:
  - **Dựng sẵn (NFC - Precomposed):** 1 code point duy nhất `U+00E1` (`length() == 1`).
  - **Tổ hợp (NFD - Decomposed, macOS HFS+/APFS hay dùng cho tên tệp):** 2 code point liên tiếp gồm `'a'` (`U+0061`) + dấu sắc kết hợp (`U+0301`) (`length() == 2`).
  Mắt người thấy giống nhau, nhưng mảng byte bên trong khác nhau hoàn toàn nên `equals()`, `HashMap` lookup, hoặc so sánh tên tệp thất bại. Giải pháp là chuẩn hóa đầu vào về một dạng thống nhất bằng `java.text.Normalizer.normalize(input, Normalizer.Form.NFC)` trước khi lưu hoặc so sánh.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng chỉ bị khoảng trắng ẩn ở hai đầu (`trim()`) hoặc khác bảng mã ASCII/UTF-8.
- **Điểm cộng:** Nhớ đúng lớp `java.text.Normalizer` và trường hợp thực tế từ tên tệp upload trên macOS sang Linux/Windows.

---

## 6. Bài tập thực hành (Exercises)

1. **Thí nghiệm Code Point và cắt chuỗi an toàn:** Với chuỗi `String s = "Java 😀 Core";`, in ra `s.length()`, `s.codePointCount(0, s.length())`, và thử dùng `s.offsetByCodePoints(0, 6)` để cắt an toàn đúng 6 ký tự Unicode mà không làm vỡ Emoji.
2. **Thí nghiệm Unicode NFC vs NFD cho tiếng Việt:** So sánh `"á"` (`\u00E1`) với `"a\u0301"` bằng `.equals()`, kiểm tra `.length()`, rồi chuẩn hóa cả hai bằng `Normalizer.normalize(..., Normalizer.Form.NFC)` và so sánh lại.
3. **Quan sát Compact Strings (tùy chọn với JOL / Memory):** Kiểm tra kích thước bộ nhớ ước tính hoặc số byte mã hóa khi dùng `getBytes(StandardCharsets.ISO_8859_1)` vs `getBytes(StandardCharsets.UTF_8)` cho chuỗi `"Hello"` và `"Xin chào"`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [Oracle JDK 21 Documentation: Class Character](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html)
- [Oracle JDK 21 Documentation: Class Normalizer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Normalizer.html)
- [JEP 254: Compact Strings](https://openjdk.org/jeps/254)
- Xem thêm: [Reader](126-Reader.md), [Writer](127-Writer.md), [Charset](144-Charset.md)
