```yaml
Difficulty: Medium
Prerequisites:
  - 151-Annotation
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Thường hỏi về quy tắc khai báo thuộc tính của annotation)
Production Importance: High (Kỹ năng bắt buộc để viết custom framework / validate input)
Java Version:
  - Java 5
```

# 153 - Tự định nghĩa Annotation (Custom Annotations)

## 1. Learning Objective (Mục tiêu học tập)
Bạn đã sử dụng các annotation có sẵn của Java (`@Override`) và của framework (`@Autowired`). Vậy khi bạn muốn tạo ra một annotation tùy chỉnh cho dự án của mình thì sao?
Ví dụ: Bạn muốn tạo một annotation **`@KiemTraQuyen`**. Bất kỳ phương thức nào được gắn annotation này, hệ thống sẽ tự động kiểm tra quyền truy cập của người dùng. Để làm được điều đó, bước đầu tiên là phải biết cách **tạo ra một custom annotation**.
Kết thúc bài học, bạn sẽ nắm rõ cú pháp khai báo (dùng từ khóa `@interface`), quy tắc về các thuộc tính (elements), tại sao không được trả về kiểu object, và cách sử dụng thuộc tính đặc biệt `value()`.

## 2. Khai báo Custom Annotation (`@interface`)

Cách tạo ra một annotation tùy chỉnh rất giống với việc tạo một interface, chỉ cần thêm ký tự `@` vào trước từ khóa `interface`:

```java
public @interface KiemTraQuyen {
    // Không khai báo thuộc tính = Marker Annotation.
    // Tương tự như @Override
}
```

## 3. Khai báo thuộc tính (Elements)

Một annotation thường đi kèm với dữ liệu (metadata).
Ví dụ: `@RequestMapping(path = "/home", method = "GET")`. Các biến `path` và `method` được gọi là thuộc tính (elements).
Cú pháp khai báo thuộc tính của annotation được viết dưới dạng một phương thức:

```java
public @interface ColumnDB {
    
    // Khai báo thuộc tính 'name' kiểu String
    String name(); 
    
    // Cung cấp giá trị mặc định bằng từ khóa default
    int length() default 255; 
    
    boolean isUnique() default false;
}
```

**Cách sử dụng annotation vừa tạo:**
```java
// Truyền giá trị cho các thuộc tính khi sử dụng
@ColumnDB(name = "user_name", length = 50, isUnique = true)
private String userName;

// Các thuộc tính có giá trị mặc định có thể được bỏ qua
@ColumnDB(name = "age") // length sẽ nhận giá trị 255, isUnique là false
private int age;
```

## 4. Đặc quyền của thuộc tính `value()`

Nếu annotation của bạn chỉ yêu cầu truyền vào một thuộc tính duy nhất, bạn nên đặt tên thuộc tính đó là **`value`**. Java hỗ trợ cú pháp rút gọn cho thuộc tính này:

```java
public @interface BangCSDL {
    String value();
}
```
Khi sử dụng, bạn có thể bỏ qua tên thuộc tính và truyền trực tiếp giá trị vào:
```java
@BangCSDL("USERS") // Rút gọn cho @BangCSDL(value = "USERS"), tương tự như @Table("USERS") trong JPA
public class UserEntity { }
```

## 5. Quy định về kiểu dữ liệu của thuộc tính

Bạn không thể sử dụng bất kỳ kiểu dữ liệu nào làm thuộc tính cho annotation. Trình biên dịch có các quy định chặt chẽ:
**Các kiểu dữ liệu hợp lệ cho thuộc tính:**
1. Kiểu nguyên thủy (int, float, boolean...).
2. Kiểu `String`.
3. Kiểu `Class`.
4. Enum.
5. Một annotation khác (Annotation lồng nhau).
6. Mảng 1 chiều của bất kỳ kiểu nào trong 5 kiểu trên.

**Các kiểu dữ liệu không hợp lệ (gây lỗi biên dịch):**
- Không được dùng các Collection như `List`, `Map`, hoặc các Object tùy chỉnh.
- Không được phép gán giá trị `null` cho thuộc tính (kể cả dùng `default null`). Thay vào đó, có thể dùng giá trị mặc định như chuỗi rỗng `""`.

## 6. Time & Space Complexity (Độ phức tạp)
- Việc định nghĩa và sử dụng custom annotation không ảnh hưởng đáng kể đến độ phức tạp thời gian hay không gian khi ứng dụng chạy. Việc gắn annotation chỉ đơn thuần thêm metadata vào file `.class` trong quá trình biên dịch, sau đó các công cụ hoặc framework sẽ dùng Reflection để đọc và xử lý các thông tin này.

## 7. Interview Questions (Câu hỏi phỏng vấn)

**1. [Kiến trúc] Khi gắn một annotation lên lớp cha (superclass), lớp con (subclass) kế thừa từ nó có được thừa hưởng annotation đó không?**
- **Mục đích:** Kiểm tra kiến thức về tính kế thừa của annotation trong Java.
- **Giải thích / Trả lời:** Mặc định, annotation được gắn trên lớp cha sẽ không được kế thừa sang lớp con. Khi framework dùng Reflection để kiểm tra, nó sẽ không thấy lớp con có chứa annotation của lớp cha. Để một annotation có thể được thừa hưởng, bạn phải sử dụng meta-annotation `@Inherited` đánh dấu lên annotation mà bạn định nghĩa.

**2. [Mã nguồn] Tại sao Java không cho phép thuộc tính của annotation mang kiểu dữ liệu object phức tạp (như User, Map) mà chỉ giới hạn ở kiểu nguyên thủy, String, Enum và Class?**
- **Mục đích:** Kiểm tra sự hiểu biết về cách trình biên dịch xử lý và lưu trữ annotation trong bytecode.
- **Giải thích / Trả lời:** Annotation không phải là đối tượng (object) được khởi tạo bằng từ khóa `new` tại thời điểm chạy (runtime). Khi biên dịch thành file `.class`, các giá trị thuộc tính của annotation được lưu trữ trực tiếp dưới dạng dữ liệu tĩnh bên trong Constant Pool. Trình biên dịch chỉ có thể lưu tĩnh các kiểu dữ liệu nguyên thủy, chuỗi, class hoặc enum (dưới dạng hằng số). Nếu cho phép các đối tượng phức tạp, JVM sẽ phải khởi tạo object ở thời điểm nạp class, gây khó khăn cho việc đóng gói và lưu trữ metadata.

**3. [Thực chiến] Nếu một annotation có nhiều thuộc tính, ta có thể bỏ qua tên biến `value` và truyền nhiều giá trị vào trực tiếp được không (ví dụ `@RequestMapping("home", "GET")`)?**
- **Mục đích:** Đánh giá hiểu biết về cách sử dụng cú pháp thuộc tính mặc định `value`.
- **Giải thích / Trả lời:** Không thể. Cú pháp này sẽ gây lỗi biên dịch. Quy tắc là bạn chỉ được phép bỏ qua tên thuộc tính (như `value = `) khi và chỉ khi bạn truyền giá trị duy nhất cho thuộc tính `value` đó (các thuộc tính khác nếu có phải đã dùng giá trị mặc định). Khi truyền từ hai giá trị trở lên, bạn bắt buộc phải chỉ định rõ tên từng thuộc tính, ví dụ: `@RequestMapping(path = "home", method = RequestMethod.GET)`.

## 8. Exercises (Bài tập)

- **Xây dựng Validation Framework kiểm tra độ dài chuỗi:**
  1. Tạo custom annotation `@MaxLength` với một thuộc tính duy nhất `value` kiểu `int`, có giá trị mặc định là `255`.
  2. Tạo lớp model `User` có biến `String password` được gắn annotation `@MaxLength(8)`.
  3. Chuẩn bị cho phần thực hành bài học sau về Reflection để quét qua thuộc tính `password`, lấy ra giá trị của `@MaxLength` và viết logic kiểm tra (validation) độ dài chuỗi trước khi lưu.

## 9. References & Cross References (Tài liệu tham khảo)
- **See Also:** [154-Meta-Annotations.md](154-Meta-Annotations.md), [155-Annotation-Processing.md](155-Annotation-Processing.md).
- **Prerequisites:** [151-Annotation.md](151-Annotation.md) (Kiến thức cơ bản về annotation).
- **Official Documentation:** [Declaring an Annotation Type (Oracle)](https://docs.oracle.com/javase/tutorial/java/annotations/declaring.html).
