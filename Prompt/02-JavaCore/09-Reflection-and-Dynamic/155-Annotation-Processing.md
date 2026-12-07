```yaml
Difficulty: Hard
Prerequisites:
  - 151-Annotation
  - 154-Meta-Annotations
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Dành cho Senior/Architect, chuyên sâu về tối ưu hiệu năng)
Production Importance: High (Công nghệ cốt lõi đứng sau Lombok, MapStruct, Dagger)
Java Version:
  - Java 6 (Pluggable Annotation Processing API - JSR 269)
```

# 155 - Annotation Processing (Sinh code lúc biên dịch - Compile-Time)

## 1. Learning Objective (Mục Tiêu Học Tập)
Chúng ta đã biết Reflection hỗ trợ các Framework bằng cách đọc Annotation lúc Runtime (lúc ứng dụng đang chạy). Nhược điểm lớn của Reflection là **hiệu suất thấp**. Quá trình này tiêu tốn CPU và ném ra các lỗi `Exception` trong thời gian chạy thay vì bắt lỗi ngay lúc biên dịch.
Vậy làm sao Lombok có thể tự động sinh ra hàm `get/set` mà không làm giảm hiệu suất của ứng dụng? Làm sao MapStruct sinh ra code chuyển đổi dữ liệu một cách tối ưu?
Các thư viện này sử dụng **Annotation Processing (Trình xử lý Annotation lúc biên dịch)**.
Kết thúc bài học, bạn sẽ hiểu được cơ chế hook (móc nối) vào trình biên dịch `javac`, vòng đời sinh file động (rounds), và ưu điểm cốt lõi: chuyển toàn bộ xử lý tính toán từ lúc chạy (runtime) về lúc biên dịch (compile-time).

## 2. API Pluggable Processing là gì? (JSR 269)

Từ Java 6, Oracle cung cấp một cơ chế mở rộng cho trình biên dịch `javac`. Khi bạn chạy lệnh `javac` (hoặc build trên IDE), thay vì biên dịch trực tiếp ra file `.class`, trình biên dịch sẽ kiểm tra các bộ xử lý (processor) được cấu hình:
Trình biên dịch sẽ gọi các Processor đã đăng ký để xử lý các Annotation trong mã nguồn. Các Processor này có thể tạo ra các file code mới, sau đó trình biên dịch sẽ tiếp tục biên dịch cả các file mới này.

**Cơ chế hoạt động (Vòng lặp Rounds):**
1. **Round 1:** Trình biên dịch thu thập tất cả các Annotation có trong source code và truyền chúng cho các Processor tương ứng của framework.
2. **Processor xử lý:** Khi Processor nhận diện Annotation `@Builder`, nó sử dụng Elements API (tương tự Reflection nhưng hoạt động lúc biên dịch) để phân tích cấu trúc class. Sau đó, nó tạo ra một file Java mới, ví dụ `UserBuilder.java`, và lưu vào thư mục sinh code.
3. **Round 2:** Trình biên dịch tiến hành biên dịch các file Java mới vừa được tạo ra.
Quá trình này lặp đi lặp lại cho đến khi không có file mới nào được sinh ra thêm.

**Giới hạn của Annotation Processing API:**
Bạn **chỉ được phép tạo ra file mới** (Generate new files). Bạn **không được phép sửa đổi code** trong file hiện tại (ví dụ: không được tự động thêm hàm `setAge()` trực tiếp vào file `User.java`).
*(Đó là lý do MapStruct hay Dagger2 yêu cầu bạn khai báo Interface, sau đó chúng tự sinh ra một file implementation chứa logic. Về phần Lombok, thư viện này can thiệp trực tiếp vào file gốc thông qua một cơ chế phi tiêu chuẩn, sẽ được phân tích ở phần sau).*

## 3. Cài đặt một Processor (AbstractProcessor)

Để tạo một Annotation Processor, bạn cần kế thừa lớp `AbstractProcessor`:

```java
// Chỉ định Annotation cần xử lý
@SupportedAnnotationTypes("com.project.KiemTraQuyen") 
// Chỉ định phiên bản Java hỗ trợ
@SupportedSourceVersion(SourceVersion.RELEASE_8)
public class KiemTraQuyenProcessor extends AbstractProcessor {

    @Override
    public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
        
        // 1. Quét các thành phần được gắn Annotation
        for (Element element : roundEnv.getElementsAnnotatedWith(KiemTraQuyen.class)) {
            
            // Kiểm tra xem Annotation có được gắn đúng vị trí (Field) hay không
            if (element.getKind() != ElementKind.FIELD) {
                // In ra thông báo lỗi biên dịch trực tiếp tại vị trí không hợp lệ
                processingEnv.getMessager().printMessage(
                    Diagnostic.Kind.ERROR, 
                    "Annotation này chỉ được phép gắn trên Field!", 
                    element
                );
            }
            
            // Nếu hợp lệ: Sử dụng thư viện như JavaPoet để sinh ra file .java mới
        }
        return true; // Trả về true để báo hiệu các Annotation đã được xử lý xong
    }
}
```

## 4. Cơ chế hoạt động nội bộ của Lombok

JSR 269 quy định rằng Annotation Processor không được sửa đổi file mã nguồn có sẵn. Vậy làm thế nào Lombok có thể tự động thêm các hàm `getter` và `setter` trực tiếp vào class `User.class` khi sử dụng Annotation `@Data`?
**Bởi vì Lombok can thiệp trực tiếp vào AST (Abstract Syntax Tree).**
Khi trình biên dịch quét mã nguồn, nó tạo ra một cây cú pháp trừu tượng (AST). Lombok tận dụng các API nội bộ không công khai của trình biên dịch (như javac của Oracle hoặc ECJ của Eclipse) để ép kiểu và bổ sung các node mới (chẳng hạn như phương thức) trực tiếp vào cây AST trước khi quá trình sinh bytecode diễn ra.
Điều này là một cách tiếp cận phi tiêu chuẩn (non-standard). Nó khiến Lombok dễ gặp lỗi tương thích mỗi khi có phiên bản Java mới ra mắt, do cấu trúc API nội bộ của trình biên dịch có thể thay đổi, đòi hỏi Lombok phải thường xuyên cập nhật để vá lỗi.

## 5. Độ phức tạp thời gian và không gian (Hiệu suất)

- **Runtime Complexity (Lúc runtime):** Tốc độ gọi hàm là `O(1)`. Hiệu năng đạt mức tối đa do code đã được sinh ra và biên dịch từ trước, tương đương với việc bạn tự viết code thủ công. Quá trình này không tiêu tốn bộ nhớ để lưu trữ các metadata của Reflection, giúp tránh rủi ro memory leak.
- **Compile-Time Complexity (Lúc compile):** Thời gian biên dịch sẽ tăng lên do trình biên dịch phải thực hiện thêm các vòng lặp (rounds) để sinh code mới và biên dịch lại. Độ phức tạp thời gian khi build tỷ lệ thuận với số lượng Annotation cần xử lý.

## 6. Interview Questions

**1. [Kiến trúc] Trong việc map dữ liệu (DTO Mapping), bạn nên chọn MapStruct hay ModelMapper để chuyển đổi dữ liệu giữa Entity và DTO nhằm đạt hiệu suất cao nhất? Tại sao?**
- **Mục đích:** Đánh giá hiểu biết về hiệu năng giữa cơ chế sinh code tĩnh và cơ chế Reflection.
- **Giải thích / Trả lời:** Nên chọn MapStruct. ModelMapper sử dụng Reflection vào lúc runtime để tự động ánh xạ các trường, điều này làm giảm hiệu năng đáng kể khi xử lý số lượng lớn dữ liệu và có thể ném ra lỗi runtime nếu cấu hình sai. Ngược lại, MapStruct sử dụng **Annotation Processing** để sinh ra mã nguồn tĩnh (các phương thức getter/setter thông thường) vào lúc biên dịch. Việc gọi hàm trực tiếp mang lại tốc độ `O(1)`, nhanh hơn nhiều so với Reflection. Ngoài ra, bất kỳ lỗi ánh xạ nào cũng sẽ được phát hiện ngay tại thời điểm biên dịch thay vì runtime.

**2. [Mã nguồn] Khi debug một Annotation Processor, nếu bạn sử dụng `System.out.println("...")`, kết quả log thường không hiển thị trong quá trình build. Làm thế nào để in ra thông báo lỗi chính xác khi viết Processor?**
- **Mục đích:** Kiểm tra kiến thức về API tương tác với môi trường trình biên dịch.
- **Giải thích / Trả lời:** Trình biên dịch sẽ không chuyển hướng standard output (System.out) ra console giao diện một cách chuẩn xác trong mọi IDE/môi trường build. Để in ra thông báo hoặc báo lỗi trong Annotation Processor, bạn phải sử dụng đối tượng Messager thông qua `processingEnv.getMessager().printMessage(...)`. API này cho phép đính kèm cảnh báo (Warning) hoặc lỗi (Error) trực tiếp vào đoạn mã đang xử lý, và nếu là cấp độ Error, quá trình biên dịch sẽ bị dừng lại một cách hợp lệ.

**3. [Khái niệm] Khi tạo một Annotation dành riêng cho Annotation Processing sinh code, bạn nên cấu hình `@Retention` là gì? Có cần dùng tới mức `RUNTIME` không?**
- **Mục đích:** Đánh giá hiểu biết về vòng đời của Annotation (RetentionPolicy).
- **Giải thích / Trả lời:** Hoàn toàn không cần đặt ở mức `RUNTIME`. Vì Annotation Processing chỉ hoạt động tại thời điểm biên dịch, nên cấu hình tối ưu nhất là `@Retention(RetentionPolicy.SOURCE)`. Với thiết lập này, Annotation sẽ bị loại bỏ hoàn toàn khỏi file `.class`, giúp giảm thiểu dung lượng bytecode và không gây tiêu tốn bộ nhớ vào lúc runtime. Bạn chỉ dùng `RUNTIME` nếu Annotation đó đồng thời được sử dụng bởi các framework khác yêu cầu Reflection lúc ứng dụng đang chạy.

## 8. Exercises

- **Xây dựng một Annotation Processor để sinh mô hình Builder (Tương tự một phần của Lombok @Builder):**
  1. Tạo một Annotation tùy chỉnh có tên `@TaoBuilder`.
  2. Khai báo một lớp `BuilderProcessor extends AbstractProcessor`. Triển khai phương thức `process` để tìm kiếm tất cả các class được đánh dấu Annotation này và phân tích danh sách các trường (fields) bên trong class đó.
  3. Sử dụng API để xử lý chuỗi văn bản (hoặc tốt nhất là dùng thư viện JavaPoet) để tự động tạo cấu trúc mã nguồn. Cú pháp sinh ra sẽ tương tự như: `public class ThuocTinhBuilder { private int age; public ThuocTinhBuilder age(int val) {this.age = val; return this;} }`. Sau đó dùng Filer API để lưu file mới này vào hệ thống.
  4. Dùng lệnh `javac` để biên dịch dự án và xác nhận rằng hệ thống đã tự động sinh ra một class Builder độc lập với hiệu suất `O(1)`.

## 9. References & Cross References
- **See Also:** [154-Meta-Annotations.md](154-Meta-Annotations.md).
- **Prerequisites:** Hiểu rõ vòng đời của ứng dụng và sự khác biệt giữa thời điểm biên dịch (Compile-time) và thời điểm chạy (Runtime) trong hệ sinh thái Java.
- **Official Documentation:** [Annotation Processing Tool (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.compiler/javax/annotation/processing/Processor.html).
