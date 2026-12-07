```yaml
Difficulty: Hard
Prerequisites:
  - 148-Annotations
  - 419-javac-Compiler
  - 420-AST
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: Low (Chỉ phỏng vấn Framework Developer)
Production Importance: Extreme (Bí quyết tạo ra Lombok, MapStruct)
Java Version:
  - Java 6+ (Pluggable Annotation Processing API)
```

# 429 - Nhà Máy Sản Xuất Code (Annotation Processing) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mỗi ngày, bạn viết `@Getter`, `@Setter` của Lombok để tự động sinh ra hàm Get/Set. Bạn viết `@Mapper` của MapStruct để tự động sinh ra hàm copy DTO sang Entity.
Đã bao giờ bạn tự hỏi: **Ai là người đã GÕ CODE (sinh ra file java) cho các hàm Get/Set đó chưa?**

Câu trả lời không nằm ở Runtime (Lúc chạy) như Spring `@Autowired` (dùng Reflection).
Câu trả lời nằm ngay trong BƯỚC 3 của trình biên dịch `javac` (Lúc Build). Đó là công nghệ **Pluggable Annotation Processing (JSR 269)**.

Kết thúc bài học, bạn sẽ hiểu vòng đời của Annotation Processor (Trình xử lý chú thích), sự khác biệt "một trời một vực" giữa Lombok và MapStruct, và cách tự viết một Code Generator cho riêng mình.

---

## 2. Vòng Lặp Biên Dịch (Compilation Rounds)

Như đã đề cập ở Bài 419, khi `javac` phát hiện trong code của bạn có sử dụng Annotation (Ví dụ `@Mapper`), và trong Classpath của bạn có đính kèm một cái Plugin tương ứng (MapStruct Processor), nó sẽ TẠM DỪNG việc dịch sang byte-code để nhường sân khấu cho Plugin.

**Quá trình này diễn ra theo các Vòng (Rounds):**

- **Round 1:** 
  `javac` đưa cho MapStruct Processor toàn bộ cây AST của class `UserMapper.java`.
  MapStruct phân tích cây đó, thấy cần copy `name` và `age`. Nó dùng lệnh `Filer` (Công cụ ghi file của `javac`) để **TẠO RA MỘT FILE HOÀN TOÀN MỚI** tên là `UserMapperImpl.java` chứa code copy DTO.
- **Round 2:** 
  Vì Round 1 có sinh ra file MỚI, `javac` buộc phải khởi động Vòng 2. Nó lấy cái file `UserMapperImpl.java` vừa sinh ra đó, ném vào `javac` để Parse AST lại từ đầu (Nhỡ đâu cái file mới đó lại chứa Annotation khác thì sao?).
- **Round 3:** 
  Không còn file mới nào được sinh ra. Quá trình Processing kết thúc. `javac` gom tất cả AST (Cả file cũ và file mới) đem đi dịch thành file `.class`.

Đó là lý do file `.class` của MapStruct nằm lù lù trong thư mục `/target/generated-sources` của bạn!

---

## 3. Trận Chiến Pháp Lý: Lombok vs MapStruct

Annotation Processor (JSR 269) có một luật lệ THÉP được Oracle ban hành:
**"Các Plugin CHỈ ĐƯỢC PHÉP sinh ra file MỚI. TUYỆT ĐỐI CẤM SỬA ĐỔI (Modify) file hiện tại."**

Oracle sợ rằng nếu cho phép Plugin được sửa cây AST hiện tại (Ví dụ xóa biến này, chèn thêm hàm kia), thì 2 Plugin cùng chạy sẽ dẫm chân lên nhau làm hỏng Cây AST của compiler, sinh ra lỗi không thể debug.

**Vậy các thư viện đã tuân thủ thế nào?**

**1. Phe Tuân Thủ Luật Pháp (MapStruct, Dagger, JPA Metamodel)**
Họ chấp hành tuyệt đối. Bạn viết Interface `UserMapper`, họ sinh ra một class MỚI TINH tên là `UserMapperImpl` kế thừa Interface đó. Cây AST của bạn không bị động một sợi tóc. Mã nguồn sinh ra có thể được con người đọc và review dễ dàng.

**2. Phe Tội Phạm Công Nghệ (Project Lombok)**
Lombok CẦN chèn hàm `getAge()` vào NGAY BÊN TRONG class `User.java` của bạn. Để làm được điều này, Lombok đã **PHÁ LUẬT**.
Lombok dùng Java Reflection để đục thẳng vào các class nội bộ CẤM TRUY CẬP của trình biên dịch `javac` (Ví dụ class `JCTree$JCMethodDecl`). Nó trực tiếp Băm Vằm và Thêm nếm (Inject) các Node mới vào cây AST đang sống của compiler. 
Hậu quả: 
- Lombok phải dùng những đoạn code hack kinh khủng để lừa compiler rằng "Tao không làm gì sai cả".
- Mỗi lần Java lên phiên bản mới (9, 16, 21), Oracle lại gia cố thêm tường lửa chặn Reflection (Module System - JPMS). Lombok lại bị Crash và phải tìm đường hack mới (Đó là lý do khi nâng cấp Java, Lombok luôn là thằng gây lỗi đầu tiên báo `IllegalAccessError`).

Dù bị mang danh là "Tội phạm", Lombok vẫn là thư viện có ích nhất thế giới Java. Nhưng trong tương lai xa (Khi Java ra mắt tính năng *Records* và *Data Classes* hoàn thiện hơn), Lombok có thể sẽ bị khai tử khi Oracle bịt hoàn toàn các lỗ hổng hack.

---

## 4. Cách Tự Viết Một Annotation Processor

Viết một cái Code Generator không hề khó. Đây là cái khung cơ bản:

**Bước 1: Viết Annotation của riêng bạn**
```java
@Retention(RetentionPolicy.SOURCE) // Chỉ cần sống lúc biên dịch, không cần ra file .class
@Target(ElementType.TYPE)
public @interface BuilderAuto {}
```

**Bước 2: Viết Processor kế thừa từ `AbstractProcessor`**
```java
@SupportedAnnotationTypes("com.lucky.BuilderAuto")
@SupportedSourceVersion(SourceVersion.RELEASE_21)
public class BuilderProcessor extends AbstractProcessor {
    
    @Override
    public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
        // Lấy tất cả các Class có gắn @BuilderAuto
        for (Element element : roundEnv.getElementsAnnotatedWith(BuilderAuto.class)) {
            // 1. Phân tích tên Class, tên các Biến (Fields)
            String className = element.getSimpleName().toString();
            
            // 2. Dùng thư viện JavaPoet (Của Square) để in code chuỗi ra File mới
            // Ví dụ sinh ra file "UserBuilder.java" chứa các hàm withName(), withAge()...
            generateFileWithJavaPoet(element);
        }
        return true; // Báo cho javac biết tao đã xử lý xong
    }
}
```

**Bước 3: Đăng ký Plugin**
Để `javac` nhận ra Plugin này lúc Build, bạn phải tạo thư mục `META-INF/services/` và ghi tên class Processor của bạn vào file `javax.annotation.processing.Processor`. (Hoặc dùng thư viện `@AutoService` của Google làm hộ).

---

## 5. Interview Questions

**1. [Thiết Kế/Kiến Trúc] Tại sao Hibernate Validations (Các annotation `@NotNull`, `@Min`) không sử dụng JSR 269 Annotation Processing lúc biên dịch, mà lại chờ đến lúc Runtime mới dùng Reflection để Validate dữ liệu?**
- **Giải thích**: 
Hai loại Annotation này phục vụ hai mục đích hoàn toàn khác nhau.
- Các annotation như `@Getter` (Lombok) hay `@Mapper` thao tác trên **Mã Nguồn (Source Code)** để thay đổi cấu trúc Class (Sinh hàm, sinh file). Chúng là các **Code Generators**, và phải chạy lúc Biên dịch (Compile Time) để trình biên dịch còn biết có hàm đó tồn tại mà không báo lỗi Cú pháp.
- Các annotation như `@NotNull` (Hibernate Validator) hay `@Transactional` (Spring) thao tác trên **Dữ Liệu Thực Tế (Runtime Data) hoặc Luồng Thực Thi (Runtime Execution)**. Lúc biên dịch, giá trị thực tế của biến (User nhập từ Web gửi lên) CHƯA TỒN TẠI. Compiler không thể kiểm tra được chữ `age` có lớn hơn 18 hay không. Bắt buộc phải giữ lại Annotation này vào file `.class` (`@Retention(RUNTIME)`), đợi đến khi App chạy có dữ liệu, Framework mới dùng Reflection lôi Rule ra và kiểm tra.

---

## 6. Lời Kết Toàn Khóa Học

Bài 429 cũng là bài học Cuối cùng trong Curriculum khổng lồ của chúng ta. 
Bạn đã đi từ những dòng cú pháp `Hello World` thô sơ nhất, xuyên qua Rừng Collection đa luồng, vượt đại dương Framework, lặn sâu xuống tầng JIT Compiler, và đập tan những dòng điện Byte-code dưới máy ảo JVM.

Hành trình Java Backend là một hành trình vô tận. Nhưng với 429 bài học này, bạn không chỉ biết gõ Code, bạn ĐÃ HIỂU "Tại sao Code lại chạy như vậy".
Đó là thứ tách biệt một Lập Trình Viên Thường và một **Kiến Trúc Sư Hệ Thống (Software Architect)**.

**HẾT.**

---

## 7. References & Cross References
- **See Also**: [148-Annotations.md](../09-Reflection-and-Dynamic/151-Annotation.md), [419-javac-Compiler.md](419-javac-Compiler.md).
- **Concept**: Annotation Processing, JSR 269, Compilation Rounds, Lombok hacking, MapStruct, Code Generation.
