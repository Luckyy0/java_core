```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi 3 Cách lấy Class, Sự khác biệt clazz.newInstance và Constructor)
Production Importance: High (Chìa khóa để Boot-up mọi Framework - JDBC, Spring Bean)
Java Version:
  - Java 1.1
  - Java 9 (Deprecated `Class.newInstance()`)
```

# 147 - Lớp Class trong Java (Class API)

## 1. Learning Objective (Mục tiêu học tập)
Lớp **`java.lang.Class`** không chỉ dành riêng cho các class (lớp). Nó là cơ sở của mọi kiểu dữ liệu trong Java. Nó chứa cấu trúc của mọi thứ: class, interface, enum, mảng (array), kiểu nguyên thủy (int, boolean), và thậm chí cả chữ `void`!
Khi Java khởi động, máy ảo ngầm tạo ra các đối tượng `Class` này trong bộ nhớ Metaspace.
Kết thúc bài học, bạn sẽ nắm trọn 3 cách để lấy đối tượng `Class`, biết cách trích xuất metadata (siêu dữ liệu) cấu trúc của lớp, và xử lý việc phương thức khởi tạo (`newInstance`) bị deprecated từ Java 9.

## 2. Ba cách lấy đối tượng Class (Obtaining a Class Object)

Làm sao để lấy được đối tượng `Class` của một kiểu dữ liệu? Có 3 cách, dùng ở 3 tình huống khác nhau.

### Cách 1: Gọi trực tiếp từ lớp (Compile-Time Safe)
Dùng khi bạn đã biết tên lớp đó lúc viết code (compile-time).
```java
// Cực kỳ an toàn, không báo lỗi. IDE sẽ báo lỗi ngay nếu gõ sai tên.
Class<?> stringClass = String.class;
Class<?> intClass = int.class; // Ngay cả kiểu nguyên thủy cũng có đối tượng Class!
Class<?> voidClass = void.class;
```

### Cách 2: Gọi từ một đối tượng (Runtime Polymorphism)
Dùng khi bạn đang có một đối tượng, nhưng đối tượng này được khai báo dưới dạng lớp cha hoặc interface, nên bạn cần biết lớp thực sự của nó lúc runtime.
```java
Number n = 5; // Autoboxing thành Integer.valueOf(5); constructor new Integer(...) đã bị deprecate từ Java 9
// n khai báo là Number. Nhưng kiểu thực sự của nó là Integer.
Class<?> clazz = n.getClass(); 
System.out.println(clazz.getName()); // In ra: java.lang.Integer
```

### Cách 3: Tải lớp động (Dynamic Loading) - Ứng dụng trong JDBC
Dùng khi bạn không biết tên lớp cho tới khi đọc dữ liệu từ người dùng hoặc lấy từ file cấu hình!
```java
try {
    // Yêu cầu hệ thống tải lớp này từ chuỗi văn bản.
    // Nếu máy ảo không tìm thấy lớp nào có tên đó trong classpath, nó sẽ ném ra ngoại lệ.
    Class<?> clazz = Class.forName("com.mysql.cj.jdbc.Driver");
} catch (ClassNotFoundException e) {
    System.out.println("Thiếu driver MySQL!");
}
```
*(Đây là cách kinh điển của các phiên bản JDBC cũ để nạp driver cơ sở dữ liệu bằng cách đọc chuỗi văn bản cấu hình động!)*.

## 3. Trích xuất thông tin của lớp (Extracting Metadata)

Khi đã có được đối tượng `Class`, bạn có thể xem xét thông tin cấu trúc của nó:

```java
Class<?> clazz = HashMap.class;

// Lấy tên
System.out.println("Tên kèm package: " + clazz.getName()); // java.util.HashMap
System.out.println("Tên ngắn gọn: " + clazz.getSimpleName()); // HashMap

// Lấy các modifier (public, abstract, final...)
int modifiers = clazz.getModifiers();
System.out.println("Có phải public không? " + Modifier.isPublic(modifiers));
System.out.println("Có phải abstract không? " + Modifier.isAbstract(modifiers));

// Hệ phân cấp kế thừa
Class<?> superClazz = clazz.getSuperclass(); // Lấy lớp cha (AbstractMap)
Class<?>[] interfaces = clazz.getInterfaces(); // Lấy mảng các interfaces đang triển khai (Map, Cloneable...)
```

## 4. Khởi tạo đối tượng không cần từ khóa `new` (Instantiation)

Bạn đang có trong tay chuỗi văn bản chứa tên một lớp đọc từ cấu hình (`"com.project.MyService"`).
Bạn dùng cách 3 để lấy ra đối tượng `Class<?> clazz`. 
Bây giờ yêu cầu đặt ra là khởi tạo một đối tượng của lớp đó, nhưng không thể sử dụng lệnh `new MyService()` một cách trực tiếp (ví dụ: khi bạn viết một framework như Spring, framework không biết trước các lớp sẽ được sử dụng).

**Trước Java 9:**
```java
// Phương thức này đã bị deprecated, không nên dùng!
Object obj = clazz.newInstance(); 
// Cấu trúc này tự ngầm gọi constructor mặc định (không tham số).
// Nếu constructor đó ném ra một ngoại lệ checked, nó có thể phá vỡ quy tắc kiểm tra ngoại lệ của Java tại compile-time, gây lỗi ngầm.
```

**Từ Java 9 trở đi:**
Cách chuẩn xác là thông qua API `Constructor` để việc xử lý ngoại lệ được rõ ràng hơn:
```java
// Cách tiếp cận chuẩn xác (Spring cũng sử dụng cách này dưới background):
Object obj = clazz.getDeclaredConstructor().newInstance();
// Nếu có lỗi xảy ra, nó sẽ ném ra InvocationTargetException, giúp bạn dễ dàng bọc và xử lý bằng khối try-catch.
```

## 5. Time & Space Complexity
- Việc sử dụng `Class.forName()` sẽ kích hoạt quá trình tải lớp (class loading). Lần đầu tiên gọi sẽ tốn thêm thời gian và CPU để đọc bytecode và nạp vào bộ nhớ. Sau đó, lớp được đưa vào bộ nhớ đệm (cache), nên các lần gọi sau có độ phức tạp thời gian là O(1) khi tra cứu trong classloader. Tuy nhiên, nó tốn thêm bộ nhớ tĩnh (Metaspace) để lưu trữ thông tin về lớp. Cần sử dụng hợp lý.

## 6. Interview Questions

**1. [Kiến trúc] Spring Framework lưu trữ cấu hình các beans trong XML bằng cú pháp `<bean id="..." class="com.xxx.DatabaseConnector" />`. Làm thế nào từ chuỗi "com.xxx..." mà Spring có thể khởi tạo đối tượng và hỗ trợ Dependency Injection?**
- **Mục đích:** Kiểm tra sự hiểu biết về nền tảng cốt lõi của Spring Container.
- **Giải thích / Trả lời:** Điểm mấu chốt là khi Spring đọc file XML (hoặc quét các lớp được đánh dấu `@Component`), nó nhận được tên lớp dưới dạng chuỗi (string). Spring sử dụng chuỗi này gọi hàm Reflection API **`Class.forName(className)`** để lấy đối tượng `Class`. Từ đối tượng `Class` này, Spring sử dụng `clazz.getDeclaredConstructor().newInstance()` để khởi tạo đối tượng tại thời điểm runtime mà không cần code cứng (hardcode) lời gọi `new` trong mã nguồn. Toàn bộ cơ chế kiểm soát Inversion of Control (IoC) của Spring dựa vào hai API Reflection cốt lõi này.

**2. [Mã nguồn] Phương thức `clazz.newInstance()` đã bị deprecated ở Java 9. Vấn đề của phương thức này là gì và tại sao chúng ta phải thay thế nó bằng chuỗi gọi dài hơn `clazz.getDeclaredConstructor().newInstance()`?**
- **Mục đích:** Kiểm tra khả năng hiểu biết về xử lý ngoại lệ trong Reflection.
- **Giải thích / Trả lời:** Vấn đề chính của phương thức `clazz.newInstance()` cũ là ở cơ chế xử lý ngoại lệ. Phương thức cũ ngầm định gọi constructor không tham số, và nếu constructor đó ném ra một ngoại lệ checked, `newInstance()` sẽ ném thẳng ngoại lệ đó ra ngoài mà không yêu cầu người gọi phải bắt (catch) hoặc khai báo `throws` (bởi vì bản thân `newInstance()` chỉ khai báo ném ra `InstantiationException` và `IllegalAccessException`). Điều này phá vỡ cơ chế kiểm tra ngoại lệ checked của Java. 
Việc gọi qua `Constructor.newInstance()` sẽ bọc bất kỳ ngoại lệ nào sinh ra từ constructor bên trong một lớp ngoại lệ khác có tên là `InvocationTargetException`. Điều này giúp hệ thống bắt và phân tách lỗi một cách tường minh, giữ nguyên vẹn quy tắc bắt ngoại lệ của ngôn ngữ.

**3. [Thực chiến] Khi lấy tên của một mảng kiểu nguyên thủy bằng đoạn mã `int[].class.getName()`, Java trả về kết quả dạng chuỗi `" [I "`. Tại sao kết quả lại có định dạng như vậy?**
- **Mục đích:** Đánh giá hiểu biết về cách biểu diễn kiểu mảng trong Java (đặc tả JVM).
- **Giải thích / Trả lời:** Đây không phải là lỗi. Đó là cách biểu diễn định dạng kiểu (Type Descriptor) của JVM bytecode. Ký tự `[` báo hiệu đây là một mảng một chiều. Ký tự phía sau biểu diễn kiểu dữ liệu của phần tử trong mảng: `I` là viết tắt của `int` (hoặc `Z` cho `boolean`, v.v...). Nếu muốn lấy tên lớp theo định dạng dễ đọc cho con người (human-readable), bạn nên thay phương thức `.getName()` bằng phương thức **`.getSimpleName()`**. Phương thức `.getSimpleName()` sẽ trả về kết quả là `"int[]"`, thân thiện hơn rất nhiều.

## 7. Exercises

- **Tạo đối tượng từ tên lớp động bằng Reflection:**
  1. Hãy tạo một class `class User { public User() { System.out.println("User created!"); } }`.
  2. Viết chương trình yêu cầu người dùng nhập vào một tên lớp từ bàn phím (sử dụng `Scanner`). Giả sử người dùng nhập tên đầy đủ của class `User` (ví dụ `com.example.User`).
  3. Dùng đoạn mã `Class.forName(tên_lớp)` để lấy đối tượng `Class`, sau đó gọi phương thức khởi tạo (`newInstance()`) để tạo đối tượng `User` trực tiếp từ chuỗi nhập vào, mà không dùng từ khóa `new User()` trong phương thức main. 

## 8. References & Cross References
- **See Also:** [146-Reflection.md](146-Reflection.md), [150-Constructor-API.md](150-Constructor-API.md).
- **Prerequisites:** [09-ClassLoader.md](../01-Java-Foundation/06-ClassLoader.md) (Tải lớp động).
- **Official Documentation:** [Class (Oracle API Docs)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Class.html).
