```yaml
Difficulty: Medium
Prerequisites:
  - 151-Annotation
  - 153-Custom-Annotations
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Thường xuyên được hỏi về cách phân biệt 3 loại RetentionPolicy)
Production Importance: High (Kiến thức quan trọng để viết custom annotation hoạt động đúng lúc runtime)
Java Version:
  - Java 5
  - Java 8 (`@Repeatable`)
```

# 154 - Meta-Annotations

## 1. Learning Objective (Mục tiêu học tập)
Ở Bài 153, bạn đã tạo ra annotation `@KiemTraQuyen`. Nhưng một lập trình viên mới lại đặt annotation đó **lên một biến (field)** thay vì đặt lên phương thức (method). Kết quả là logic kiểm tra quyền bị vô hiệu hóa. 
Làm sao để đảm bảo annotation được đặt đúng vị trí? Làm sao để đảm bảo annotation không bị mất đi khi ứng dụng khởi chạy?
Chúng ta cần dùng tới **Meta-Annotations** - Đây là những annotation dùng để đánh dấu lên một annotation khác.
Kết thúc bài học, bạn sẽ hiểu rõ vai trò của `@Retention`, cách giới hạn phạm vi với `@Target`, và cách kế thừa annotation bằng `@Inherited`.

## 2. Giới hạn phạm vi sử dụng (`@Target`)

Annotation không thể đặt tùy tiện. Ví dụ, annotation `@Autowired` chỉ được đặt lên biến (field) hoặc phương thức (method), không thể đặt lên class.
Sử dụng `@Target` để quy định vị trí hợp lệ:

```java
// Quy định annotation @DienAp chỉ được sử dụng trên biến (FIELD) và tham số (PARAMETER)
@Target({ElementType.FIELD, ElementType.PARAMETER})
public @interface DienAp {
    int value();
}
```
**Các phạm vi (ElementType) thường dùng:**
- `TYPE`: Sử dụng cho Class, Interface, Enum (Ví dụ `@Entity`).
- `FIELD`: Sử dụng cho biến (Field).
- `METHOD`: Sử dụng cho phương thức (Method).
- `PARAMETER`: Sử dụng cho tham số của phương thức.
- `CONSTRUCTOR`: Sử dụng cho hàm khởi tạo (Constructor).

*(Nếu bạn không định nghĩa `@Target`, annotation có thể được sử dụng ở bất kỳ đâu. Điều này có thể dẫn đến việc sử dụng sai mục đích).*

## 3. Vòng đời của Annotation (`@Retention`)

Đây là một trong những khái niệm quan trọng nhất về annotation.
Giống như biến có phạm vi hoạt động, annotation cũng có vòng đời. Bạn bắt buộc phải khai báo vòng đời cho annotation của mình.

```java
// Các annotation sử dụng trong framework thường cần vòng đời RUNTIME
@Retention(RetentionPolicy.RUNTIME) 
public @interface KiemTraQuyen { }
```

**3 loại vòng đời (RetentionPolicy):**
1. **`SOURCE`:** Annotation bị loại bỏ ngay sau khi trình biên dịch `javac` hoàn tất quá trình biên dịch (Dùng cho các công cụ phân tích mã tĩnh, ví dụ `@Override`). Trong file `.class` sẽ không còn tồn tại annotation này.
2. **`CLASS` (Mặc định):** Annotation được giữ lại trong file `.class` sau khi biên dịch. Tuy nhiên, khi máy ảo Java (JVM) chạy, annotation này sẽ bị bỏ qua. Thường chỉ dùng cho các công cụ thao tác trực tiếp với ByteCode như ASM.
3. **`RUNTIME`:** Annotation được giữ lại và tồn tại trong suốt quá trình ứng dụng chạy. Các framework có thể sử dụng **Reflection** để đọc thông tin từ các annotation này. Đây là nền tảng của các framework như Spring.

## 4. Kế thừa Annotation (`@Inherited`)

Hãy nhớ lại câu hỏi phỏng vấn số 1 ở Bài 153. 
Nếu lớp `Cha` có một annotation (`@Vip`), lớp `Con` kế thừa lớp `Cha` sẽ không tự động kế thừa annotation đó.
Để làm cho annotation có thể được kế thừa bởi các lớp con, chúng ta sử dụng `@Inherited`.

```java
@Inherited // Cho phép annotation được kế thừa bởi các lớp con
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Vip { } 

// Lúc này, nếu lớp con kế thừa lớp cha có @Vip, khi sử dụng Reflection để kiểm tra, lớp con vẫn được nhận diện là có annotation @Vip.
```

## 5. Sử dụng nhiều Annotation cùng loại (`@Repeatable` - Java 8)

Trước Java 8, tại một vị trí, bạn chỉ có thể sử dụng một annotation cụ thể một lần. Bạn không thể viết:
`@LichBay("Mon")`
`@LichBay("Fri")` (Sẽ báo lỗi biên dịch). 
Để giải quyết, bạn phải tạo một annotation chứa mảng: `@LichBayList({@LichBay("Mon"), @LichBay("Fri")})`, cấu trúc này khá dài dòng.

**Từ Java 8:**
Hỗ trợ tính năng lặp lại annotation thông qua `@Repeatable`, cho phép bạn sử dụng cùng một annotation nhiều lần tại một vị trí.

```java
// 1. Tạo một container để chứa các annotation
public @interface LichBayContainer { LichBay[] value(); }

// 2. Gắn @Repeatable vào annotation và chỉ định container
@Repeatable(LichBayContainer.class)
public @interface LichBay { String value(); }

// Bây giờ bạn có thể sử dụng nhiều annotation cùng loại một cách rõ ràng:
@LichBay("Mon")
@LichBay("Fri")
public void bayLuon() { ... }
```

## 6. Time & Space Complexity
- Quá trình xử lý các meta-annotation chủ yếu diễn ra ở giai đoạn biên dịch và không gây ảnh hưởng đến hiệu suất runtime. Nó không tốn thêm thời gian hoặc bộ nhớ khi ứng dụng chạy. Chi phí hiệu suất chỉ phát sinh khi bạn sử dụng Reflection để quét và đọc các annotation ở runtime (ví dụ dùng `clazz.isAnnotationPresent()`), độ phức tạp thời gian khi tìm kiếm annotation là O(N).

## 7. Interview Questions

**1. Annotation `@Override` trong JDK được khai báo với `@Retention(RetentionPolicy.SOURCE)`. Tại sao lại sử dụng `SOURCE` mà không phải `RUNTIME`? Tại sao máy ảo không cần dùng nó để kiểm tra tính hợp lệ của việc ghi đè phương thức?**
- **Mục đích:** Kiểm tra hiểu biết về tối ưu hóa bộ nhớ và vòng đời của annotation.
- **Giải thích / Trả lời:** Mục đích duy nhất của `@Override` là giúp lập trình viên và trình biên dịch (compiler) phát hiện lỗi gõ sai tên phương thức hoặc sai tham số khi ghi đè phương thức của lớp cha. Nó giúp ngăn chặn lỗi cú pháp ngay từ giai đoạn biên dịch.
Khi mã nguồn đã được biên dịch thành file `.class`, tính đa hình (Polymorphism) và cơ chế Virtual Method Table (VTable) của JVM sẽ tự động xử lý việc gọi phương thức ghi đè mà không cần bất kỳ thông tin nào từ annotation `@Override`. Nếu đặt là `RUNTIME`, nó sẽ chiếm dụng bộ nhớ vô ích vì JVM không cần đến nó.

**2. Nếu sử dụng `@Target({ElementType.METHOD})` để giới hạn annotation (ví dụ `@RequestMapping` trong Spring MVC) chỉ được đặt trên phương thức. Tuy nhiên, một lập trình viên lại đặt nó lên một phương thức `private`. Theo bạn, `@Target` có chặn được việc đặt annotation lên phương thức `private` không?**
- **Mục đích:** Kiểm tra sự hiểu biết về giới hạn của `@Target` đối với phạm vi truy cập (visibility modifiers).
- **Giải thích / Trả lời:** Trình biên dịch sẽ cho phép việc này! `@Target` chỉ kiểm tra loại phần tử (element type) mà annotation được áp dụng (trong trường hợp này là Method). Nó hoàn toàn không quan tâm đến phạm vi truy cập (visibility modifier như `public`, `private`, `protected`). 
Do đó, trình biên dịch `javac` sẽ không báo lỗi. Ở runtime, Spring vẫn có thể tìm thấy và gọi phương thức `private` này nhờ vào Reflection (sử dụng `setAccessible(true)`). Tuy nhiên, thực hành tốt là nên đặt trên phương thức public cho rõ ràng.

## 8. Exercises

- **Xây dựng framework validation đơn giản sử dụng Reflection và Meta-Annotations:**
  1. Tạo custom annotation `@CamSoAm` với `@Retention(RetentionPolicy.RUNTIME)` và `@Target(ElementType.FIELD)`.
  2. Tạo class model `DiemSo` với biến `int diemTinHoc`, đánh dấu biến này bằng annotation `@CamSoAm`. Khởi tạo giá trị âm cho biến này (ví dụ: -5).
  3. Viết phương thức sử dụng Reflection (`getDeclaredFields`) để duyệt qua các biến của đối tượng. Sử dụng `isAnnotationPresent(CamSoAm.class)` để kiểm tra. Nếu tìm thấy biến có annotation và giá trị `< 0`, hãy ném ra một ngoại lệ `IllegalArgumentException` với thông báo "Giá trị không được là số âm!".

## 9. References & Cross References
- **See Also:** [155-Annotation-Processing.md](155-Annotation-Processing.md).
- **Prerequisites:** [153-Custom-Annotations.md](153-Custom-Annotations.md).
- **Official Documentation:** [Annotations (Oracle)](https://docs.oracle.com/javase/tutorial/java/annotations/index.html).
