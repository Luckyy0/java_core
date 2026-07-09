# 04 - Chú thích (Annotation)

## 1. Purpose

Chương này bóc trần sự thật đằng sau những dòng code "ma thuật" như `@Autowired`, `@Entity`, hay `@Getter`. 
Nhiều Lập trình viên lầm tưởng Annotation chứa mã logic để chạy. Mục tiêu của chương này là phá vỡ ảo tưởng đó, giúp bạn hiểu rõ: Annotation bản chất chỉ là "Miếng giấy Note (Metadata)", và nó hoàn toàn vô dụng nếu thiếu đi sức mạnh của **Reflection** hoặc **Annotation Processor**.

## 2. Prerequisite

- Nắm vững cú pháp cơ bản của Java (Class, Method, Field).
- Đã từng nhìn thấy hoặc sử dụng `@Override`.

## 3. Overview

Khi làm việc với các Framework hiện đại (như Spring Boot, Hibernate, Lombok), bạn sẽ thấy file code của mình ngập tràn các ký tự `@`.
Trông chúng giống như có phép thuật: Chỉ cần dán `@RestController` lên Class, Class đó tự động biến thành một Web API. 
Sự thật phũ phàng là: **Annotation KHÔNG CHỨA BẤT KỲ LOGIC NÀO CẢ**. 
Annotation (Siêu dữ liệu - Metadata) đóng vai trò giống như việc bạn lấy một miếng giấy Note màu vàng dán lên một tài liệu. Tờ giấy đó chỉ mang ý nghĩa ĐÁNH DẤU. Cần phải có một người "đọc" tờ giấy đó, thì phép thuật mới xảy ra.

## 4. Core Concept

Có 3 nhóm Annotation phổ biến:
1. **Built-in (Tích hợp sẵn):** 
   - `@Override`: Báo cho Trình biên dịch (Compiler) biết "Này, tôi đang ghi đè hàm của class cha đấy, hãy kiểm tra lỗi chính tả tên hàm giúp tôi".
   - `@Deprecated`: Đánh dấu hàm này đã lỗi thời, không nên xài nữa.
2. **Framework-provided (Của Framework cung cấp):**
   - `@Autowired`, `@Component`, `@Table`... Dùng để đánh dấu cấu trúc ứng dụng.
3. **Custom Annotation (Tự định nghĩa):**
   - Bạn hoàn toàn có thể tự tạo ra một Annotation cho riêng mình bằng từ khóa `@interface`.

## 5. Internal Mechanism

### Cấu trúc sinh tồn của Custom Annotation
Để tự tạo một Annotation `@BaoMat`, bạn cần dùng đến **Meta-Annotation** (Annotation dán trên Annotation) để khai báo cách sinh tồn của nó. Hai Meta-Annotation quan trọng nhất là:

**1. `@Retention` (Thời gian sống): Miếng giấy này sống được bao lâu?**
- `RetentionPolicy.SOURCE`: Chết ngay sau khi biên dịch xong. Thường dùng báo lỗi cho Compiler (vd: `@Override`). Không lọt vào file `.class`.
- `RetentionPolicy.CLASS`: Tồn tại trong file `.class`, nhưng bị JVM phớt lờ lúc chạy.
- `RetentionPolicy.RUNTIME`: **SỐNG MÃI CÙNG ỨNG DỤNG**. JVM sẽ nạp nó vào RAM, cho phép bạn dùng **Reflection** để lấy thông tin ra lúc đang chạy (Spring Boot dùng loại này).

**2. `@Target` (Vị trí dán): Miếng giấy này được quyền dán ở đâu?**
- `ElementType.TYPE`: Chỉ được dán trên Class hoặc Interface.
- `ElementType.METHOD`: Chỉ được dán trên Hàm.
- `ElementType.FIELD`: Chỉ được dán trên Thuộc tính (Biến).

## 6. Example

Định nghĩa Custom Annotation:

```java
import java.lang.annotation.*;

// 1. Định nghĩa Annotation
@Retention(RetentionPolicy.RUNTIME) // Sống lúc Runtime để Reflection đọc được
@Target(ElementType.METHOD)         // Chỉ được dán lên Method
public @interface LogExecutionTime {
    String description() default "Hàm không có mô tả"; // Thuộc tính của miếng giấy
}

// 2. Sử dụng Annotation
public class MyService {
    @LogExecutionTime(description = "Hàm xử lý thanh toán")
    public void processPayment() {
        // Logic thanh toán...
    }
}
```
*Lưu ý:* Đoạn code trên vẫn CHƯA có tác dụng gì. Hàm `processPayment` chạy bình thường và không có dòng log nào được in ra, vì ta chưa viết bộ xử lý (Reflection/AOP) để "đọc" cái miếng dán `@LogExecutionTime` này.

## 7. Common Mistakes

- **Lỗi kinh điển: Quên `@Retention(RetentionPolicy.RUNTIME)`**
  Rất nhiều bạn tập tành tự viết Custom Annotation, sau đó viết hàm Reflection để đọc. Nhưng chạy mãi vẫn báo `null`.
  *Lý do:* Nếu không khai báo `@Retention`, mặc định Java sẽ dùng `RetentionPolicy.CLASS`. Miếng dán bị JVM ném vào sọt rác lúc chạy. Do đó, Reflection không thể tìm thấy nó.

## 8. Edge Cases

- **Ma thuật thực sự: Annotation Processor lúc Compile (Lombok)**
  Nếu việc đọc Annotation lúc Runtime bằng Reflection làm ứng dụng bị chậm đi, thì thư viện **Lombok** (`@Getter`, `@Setter`) chọn một con đường khác cực kỳ thông minh: **Annotation Processing API**.
  Nó can thiệp trực tiếp vào giai đoạn biên dịch (Compile time) của javac. Nó đọc các miếng dán `@Getter` ở dạng Source code, sau đó TỰ ĐỘNG SINH RA CÁC HÀM GETTER BẰNG BYTECODE nhét thẳng vào file `.class`. Lúc chạy Runtime, ứng dụng không cần tốn 1 tí millisecond nào để xử lý, vì các hàm Getter đã nằm sẵn trong Bytecode rồi!

## 9. Performance Consideration

- **Overhead (Chi phí) của Reflection:**
  Việc các Framework như Spring dùng Reflection quét các class để tìm `@RestController` hay `@Autowired` tốn rất nhiều CPU. 
  Để tối ưu tốc độ, Spring Boot sử dụng chiến thuật: Nó quét toàn bộ Classpath **1 LẦN DUY NHẤT** vào thời điểm Khởi động ứng dụng (Startup), và Cache lại cấu trúc đó vào RAM (ApplicationContext). Nhờ vậy, khi có Request tới, ứng dụng chạy rất mượt mà. Đổi lại, bạn sẽ thấy thời gian khởi động (Startup time) của Spring Boot hơi lâu (vài giây).

## 10. Best Practices

- **Đừng sa đà vào "Annotation Hell":**
  Vì tính tiện lợi, nhiều Lập trình viên tự viết quá nhiều Custom Annotation để che giấu logic nghiệp vụ phức tạp. Hậu quả là code trở thành một "Hộp đen ma thuật". Người vào sau bảo trì dự án nhìn thấy cái hàm chỉ có chữ `@DoMagic` và không thể tìm thấy code xử lý nằm ở đâu! 
  Lời khuyên: Chỉ nên dùng Annotation cho các logic cắt ngang (Cross-cutting concerns) như: Ghi Log, Kiểm tra quyền (Security), Giao dịch (Transaction). Logic nghiệp vụ (Business Logic) phải được viết ra rõ ràng (Explicit code).

## 11. Interview Questions

1. **Bản chất của Annotation trong Java là gì? Nó có thể chứa đoạn code thực thi bên trong không?**
   *Gợi ý:* Bản chất chỉ là Siêu dữ liệu (Metadata). Không hề chứa dòng code thực thi nào. Nó cần một trình xử lý (như Reflection lúc Runtime, hoặc Annotation Processor lúc Compile-time) để đọc và thực thi logic.
2. **Giải thích sự khác nhau giữa `RetentionPolicy.SOURCE` và `RetentionPolicy.RUNTIME`.**
   *Gợi ý:* `SOURCE` chỉ tồn tại trong file mã nguồn .java, bị loại bỏ ngay khi biên dịch xong thành .class (vd: `@Override`). `RUNTIME` tồn tại trong file .class và được JVM tải vào bộ nhớ, cho phép đọc được bằng Reflection lúc chương trình đang chạy.
3. **Thư viện Lombok (`@Data`, `@Getter`) hoạt động dựa trên cơ chế nào? Có phải là Reflection không?**
   *Gợi ý:* KHÔNG phải Reflection. Lombok sử dụng Annotation Processor can thiệp vào pha biên dịch (Compile-time) để sinh trực tiếp Bytecode tương ứng vào file `.class`.

## 12. Exercises

**Thử làm Framework xịn xò (Dùng Reflection đọc Annotation):**
1. Định nghĩa `@ValidEmail` (Nhớ cấp `@Retention(RUNTIME)` và `@Target(FIELD)`).
2. Tạo class `User` với field `String email;` và dán `@ValidEmail` lên đó.
3. Viết class `Validator`. Tạo hàm `public boolean validate(Object obj)`.
4. Trong hàm `validate`, dùng `obj.getClass().getDeclaredFields()` để lấy tất cả các thuộc tính. Dùng vòng lặp kiểm tra `field.isAnnotationPresent(ValidEmail.class)`. Nếu có, lấy giá trị của field đó ra (bằng `field.get(obj)`). Kiểm tra xem chuỗi có chứa ký tự `"@"` hay không. Nếu không, in ra màn hình: "Email không hợp lệ!".

## 13. References

- [Oracle Java Documentation - Annotations](https://docs.oracle.com/javase/tutorial/java/annotations/)
- [Baeldung - Creating Custom Annotations in Java](https://www.baeldung.com/java-custom-annotation)
