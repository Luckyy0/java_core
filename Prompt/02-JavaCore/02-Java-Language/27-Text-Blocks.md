# 27 - Khối văn bản (Text Blocks)

## 1. Purpose

Trước đây, lập trình viên Java rất "sợ" phải viết các câu lệnh SQL, đoạn mã HTML hay JSON trực tiếp vào code Java. Việc phải dùng dấu cộng `+` để nối chuỗi qua từng dòng, đi kèm với vô số dấu xuyệt chéo `\n`, `\"` tạo ra một mớ code rối rắm, cực kỳ dễ viết sai cú pháp.
**Text Blocks (Khối văn bản)** ra đời (chính thức ở Java 15) để giải phóng bạn khỏi sự tra tấn này. Tính năng này cho phép bạn dán nguyên xi một khối văn bản nhiều dòng vào code Java mà vẫn giữ được định dạng gốc tự nhiên nhất, giúp mã nguồn trở nên sạch sẽ và thanh lịch.

## 2. Prerequisite

- Đã học về Chuỗi ở bài `18-Strings.md` (Hiểu được cách dùng dấu nháy kép `""` và dấu nối chuỗi `+`).

## 3. Overview

**Cú pháp khai báo Text Block:**
Thay vì dùng 1 dấu nháy kép `"`, bạn dùng 3 dấu nháy kép `"""`.
Bất cứ thứ gì nằm giữa cặp `"""` này sẽ được Java "bê nguyên xi" vào bộ nhớ, bao gồm cả khoảng trắng thụt lề (indentation), dấu ngoặc kép bên trong, và dấu xuống dòng (Enter) mà không cần phải dùng ký tự thoát (Escape character) như `\n` hay `\"`.

## 4. Core Concept

**So sánh sự khác biệt Cũ và Mới:**

*Cũ (Trước Java 15): Sự tra tấn của dấu cộng*
```java
String oldJson = "{\n" +
                 "  \"name\": \"John Doe\",\n" +
                 "  \"age\": 30\n" +
                 "}";
```

*Mới (Java 15+): Sự thanh lịch của Text Blocks*
```java
String newJson = """
                 {
                   "name": "John Doe",
                   "age": 30
                 }
                 """;
```

## 5. Internal Mechanism

**Phép màu Căn lề tự động (Incidental Whitespace Removal)**
Khi bạn viết Text Block, Java Compiler cực kỳ thông minh. Nó biết rằng những khoảng trắng ở bên trái (để thụt lề cho code đẹp mặt trong IDE) là khoảng trắng thừa, không thuộc về nội dung thực sự của chuỗi.
Trình biên dịch sẽ vẽ một "Đường thẳng căn lề" (Margin line) dọc theo ký tự thụt vào ít nhất của khối văn bản, và **tự động cắt bỏ hoàn toàn** toàn bộ khoảng trắng ở bên trái đường thẳng đó.
Do đó, dù bạn thụt lề khối văn bản này 10 tab hay 2 tab trong IDE, chuỗi in ra console vẫn luôn được căn lề chuẩn xác sát lề trái, hoàn toàn không bị xô lệch.

## 6. Example

**Kết hợp với biến động bằng `.formatted()`:**

Rất hiếm khi bạn dùng Text Block chỉ để chứa chữ tĩnh. Bạn luôn cần nhúng biến vào đó. Đừng dùng dấu `+`, hãy dùng hàm `.formatted()` kết hợp với ký tự giữ chỗ (placeholder) `%s`, `%d`.

```java
public class TextBlockDemo {
    public static void main(String[] args) {
        String employeeName = "Alice";
        int salary = 5000;

        // Câu truy vấn SQL sử dụng Text Block và biến động
        String sqlQuery = """
                          SELECT id, name, salary
                          FROM employees
                          WHERE name = '%s'
                            AND salary > %d;
                          """.formatted(employeeName, salary);

        System.out.println(sqlQuery);
    }
}
```

## 7. Common Mistakes

- **Lỗi cú pháp bắt buộc:** Ký hiệu `"""` mở đầu BẮT BUỘC phải đi kèm với một dấu xuống dòng (Enter) ngay sau đó. Bạn KHÔNG THỂ viết chữ ngay phía sau nó.
  *Sai:* `String a = """Hello`; -> Trình biên dịch chửi ngay.
  *Đúng:* 
  ```java
  String a = """
             Hello""";
  ```
- **Lỗi nhầm lẫn với String Pool:** Nhiều người thắc mắc Text Block có gì đặc biệt ở bộ nhớ Heap không? Câu trả lời là KHÔNG. Sau khi Compile (biên dịch), Text Block biến thành một đối tượng `String` bình thường và được nhét thẳng vào **String Pool** (Khu lưu trữ chuỗi tái sử dụng) trên Heap giống hệt như chuỗi `""` truyền thống.

## 8. Edge Cases

**Ký tự Escape Mới (`\` và `\s`):**
Java 15 bổ sung thêm 2 ký tự thoát đặc biệt dành riêng cho Text Blocks:
1. `\` (Nối dòng): Nếu bạn đang gõ một câu siêu dài trong Text Block, bạn muốn gõ Enter xuống dòng trong IDE cho code dễ đọc, NHƯNG bạn lại KHÔNG MUỐN đoạn text khi in ra bị xuống dòng. Hãy đặt dấu `\` ở cuối dòng. JVM sẽ gỡ bỏ lệnh Enter đó.
2. `\s` (Giữ khoảng trắng): Trình biên dịch mặc định gọt bỏ toàn bộ khoảng trắng dư thừa ở cuối các dòng (Trailing whitespaces). Nếu bạn cố tình muốn in ra các khoảng trắng ở cuối dòng, hãy dùng `\s`.

## 9. Performance Consideration

(Như đã phân tích, Text Block có Performance hoàn toàn tương đương với String thông thường. Không hề có rủi ro về mặt hiệu năng).

## 10. Best Practices

- Luôn sử dụng Text Block khi bạn phải viết các chuỗi định dạng đa dòng như: JSON, HTML, SQL, XML.
- Khi lồng biến động vào Text Block, hãy ưu tiên dùng phương thức `String.formatted()` để giữ cho cấu trúc khối văn bản không bị cắt nát bởi các dấu cộng nối chuỗi.

## 11. Interview Questions

1. **Sự khác biệt về cách cấp phát bộ nhớ giữa Text Block (`"""`) và String thường (`""`) là gì?**
   *Gợi ý:* KHÔNG CÓ SỰ KHÁC BIỆT NÀO HẾT. Text Block chỉ là một thứ "Cú pháp đẹp" (Syntactic sugar) cho lập trình viên. Khi biên dịch ra Bytecode (.class), chúng đều trở thành biến String thông thường và được quản lý bởi String Pool trên Heap.
2. **"Incidental whitespace removal" trong Text Block là gì?**
   *Gợi ý:* Là thuật toán của Compiler tự động nhận diện và gọt bỏ các khoảng trắng thụt lề vô giá trị ở bên trái khối văn bản, giúp giữ nguyên định dạng của chuỗi khi in ra mà không làm hỏng cấu trúc lề code trong IDE.

## 12. Exercises

1. Mở IDE, viết một khối Text Block chứa 1 JSON Object biểu diễn một Sinh viên (Có tên, tuổi, ngành học).
2. Dùng `.formatted()` để thay thế tên sinh viên bằng một biến truyền vào.
3. Thử thụt lề (bấm Tab) khối Text Block đó lùi sâu vào bên trong xem khi `System.out.println` nó có bị thụt lề sai ở Console không? (Bạn sẽ thấy nó vẫn được căn lề trái chuẩn xác).

## 13. References

- [Oracle Java Language Updates - Text Blocks](https://docs.oracle.com/en/java/javase/15/text-blocks/index.html)
- [Baeldung - Text Blocks in Java 15](https://www.baeldung.com/java-text-blocks)
