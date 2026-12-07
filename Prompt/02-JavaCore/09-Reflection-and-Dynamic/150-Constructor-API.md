```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
  - 147-Class-API
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cực kỳ hay hỏi về việc dùng Reflection phá vỡ mẫu thiết kế Singleton)
Production Importance: High (Cốt lõi của việc khởi tạo đối tượng (instantiation) trong các thư viện Serialization như Jackson, Gson)
Java Version:
  - Java 1.1
```

# 150 - Constructor API

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn có nhớ nguyên tắc thiết kế Singleton kinh điển: "Sử dụng constructor `private` để ngăn chặn việc khởi tạo đối tượng (object) từ bên ngoài"?
Tuy nhiên, lớp **`java.lang.reflect.Constructor`** có thể vượt qua giới hạn đó. Nó cung cấp cơ chế khởi tạo đối tượng (instantiation) thông qua Reflection, cho phép bạn gọi một constructor cụ thể, truyền tham số và tạo ra đối tượng bất chấp constructor đó là `public` hay `private`, và có tham số hay không.
Kết thúc bài học này, bạn sẽ hiểu rõ tại sao `Class.newInstance()` bị deprecated, cách Reflection có thể phá vỡ pattern Singleton, và cách các thư viện JSON (như Jackson, Gson) khởi tạo các đối tượng từ chuỗi văn bản.

## 2. Lấy Danh Sách Constructor (Getting Constructors)

Lưu ý quan trọng đầu tiên: **Constructor không bao giờ được kế thừa** (class con không thể kế thừa constructor của class cha).
Có 2 phương thức chính để lấy danh sách constructor (chỉ khác nhau ở phạm vi truy cập - access modifier):

1. `getConstructors()`: Trả về mảng các constructor có phạm vi truy cập là **`public`**.
2. `getDeclaredConstructors()`: Trả về mảng TẤT CẢ các constructor được khai báo trong class (**`private`**, `protected`, `public`, default).

**Lấy Constructor Theo Tham Số (Tương tự Overloading ở Method):**
Một class có thể có nhiều constructor (overloading), do đó chúng ta cần truyền đúng kiểu tham số để lấy ra constructor mong muốn:

```java
Class<?> clazz = SecretBox.class;

// Tìm constructor không tham số (No-args constructor):
Constructor<?> c1 = clazz.getDeclaredConstructor(); 

// Tìm constructor có 2 tham số với kiểu dữ liệu int và String:
Constructor<?> c2 = clazz.getDeclaredConstructor(int.class, String.class);
```

## 3. Kiểm Tra Thông Tin Constructor (Inspecting Constructors)

Tương tự như API của Method, bạn có thể kiểm tra các cấu trúc và thông tin của Constructor:

```java
Constructor<?> c = clazz.getDeclaredConstructor(String.class);

// Tên của constructor luôn là tên đầy đủ (fully qualified name) của class chứa nó
System.out.println("Tên constructor: " + c.getName()); // com.app.SecretBox

System.out.println("Số lượng tham số: " + c.getParameterCount());

// Lấy danh sách các Exception mà constructor này có thể ném ra (throws)
Class<?>[] exceptions = c.getExceptionTypes();
```

## 4. Khởi Tạo Đối Tượng Bằng `newInstance`

Việc khởi tạo đối tượng thông qua `Constructor.newInstance()` là phương pháp hiện đại thay thế cho `Class.newInstance()`.

```java
// Giả sử class áp dụng pattern Singleton (chỉ cho phép tạo 1 instance duy nhất)
public class TheSingleton {
    private TheSingleton() { // Constructor được đặt là private
        System.out.println("Đối tượng đang được khởi tạo!");
    }
}
```

```java
// Sử dụng Reflection để phá vỡ Singleton:
Class<?> clazz = TheSingleton.class;
Constructor<?> constructor = clazz.getDeclaredConstructor();

// 1. Thay đổi quyền truy cập để bỏ qua giới hạn private
constructor.setAccessible(true);

// 2. Khởi tạo một đối tượng mới
// Truyền tham số vào tương ứng nếu constructor yêu cầu (ở đây là không tham số)
Object hackedInstance = constructor.newInstance(); 
// Kết quả: Dòng chữ "Đối tượng đang được khởi tạo!" xuất hiện lần 2. Singleton đã bị phá vỡ!
```

## 5. Tại sao `Constructor.newInstance()` thay thế cho `Class.newInstance()`?

Nhắc lại điểm đã bàn ở bài 147 về `Class.newInstance()`. Tại sao việc chuyển qua sử dụng `Constructor.newInstance()` lại được khuyến khích?
Lý do là `Constructor.newInstance()` sẽ **bọc tất cả** những ngoại lệ xảy ra bên trong constructor vào một ngoại lệ duy nhất là **`InvocationTargetException`**.
Điều này giúp việc quản lý lỗi dễ dàng hơn. Lập trình viên có thể dùng `getCause()` để lấy ra ngoại lệ thực sự bên trong và xử lý logic tương ứng.
Nó tránh được tình trạng ứng dụng bị crash bất ngờ, đặc biệt là khi khởi động các framework như Spring. Việc bọc các exception giúp phân biệt rõ ràng giữa các lỗi Checked và Unchecked, tránh làm dừng đột ngột chuỗi khởi tạo hệ thống.

## 6. Time & Space Complexity
- **Time Complexity:** Việc khởi tạo đối tượng bằng `newInstance()` thông qua Reflection chậm hơn khoảng 5-10 lần so với việc dùng từ khóa `new` trực tiếp, tương tự như độ trễ của `Method.invoke()`. Tuy nhiên, JVM và JIT compiler cũng có những cơ chế tối ưu caching cho Reflection API, giúp giảm thiểu overhead. 
- **Space Complexity:** Không tiêu thụ quá nhiều bộ nhớ đáng kể. Có thể sinh ra một số object phụ như mảng tham số hoặc các đối tượng exception (như `InvocationTargetException` nếu có lỗi), nhưng Garbage Collector (GC) có thể dễ dàng dọn dẹp chúng một cách nhanh chóng.

## 7. Interview Questions

**1. [Kiến Trúc] Lệnh `setAccessible(true)` trong Reflection có thể phá vỡ tính đóng gói và khởi tạo nhiều instance của class Singleton. Làm cách nào để thiết kế Singleton an toàn và ngăn chặn được việc khởi tạo trái phép từ Reflection?**
- **Mục đích:** Kiểm tra hiểu biết về Design Pattern, cách thức hoạt động của Reflection và các kỹ thuật phòng thủ trong Java.
- **Giải thích / Trả lời:** Có 2 cách chính để phòng ngừa việc khởi tạo Singleton qua Reflection:
  1. *Sử dụng kiểm tra trạng thái trong Constructor (Defensive Constructor)*: Bên trong constructor của Singleton, thêm đoạn kiểm tra. Ví dụ: `if (instance != null) { throw new RuntimeException("Không được phép khởi tạo thêm instance của Singleton!"); }`. Khi Reflection gọi constructor này, nó sẽ ném ra ngoại lệ và chặn việc tạo đối tượng mới.
  2. *Sử dụng Enum Singleton (được đề xuất bởi Joshua Bloch)*: Thay vì dùng `class`, hãy sử dụng `enum`, ví dụ: `public enum Singleton { INSTANCE; }`. Khi sử dụng Reflection để cố ý gọi `newInstance()` lên Enum, JVM sẽ chặn lại từ lõi và ném ra lỗi `IllegalArgumentException: Cannot reflectively create enum objects`. Đây là cách an toàn và tối ưu nhất để thiết kế Singleton trong Java.

**2. [Mã Nguồn] Tại sao đôi khi việc tìm constructor không tham số bằng Reflection (ví dụ `.getDeclaredConstructor()`) lại ném ra lỗi `NoSuchMethodException` dù class đó biên dịch bình thường?**
- **Mục đích:** Kiểm tra kiến thức về luật tạo Default Constructor của compiler Java và sự khác biệt giữa code tĩnh (compile-time) với lỗi ở lúc chạy (run-time) khi dùng Reflection.
- **Giải thích / Trả lời:** Nguyên nhân xuất phát từ quy tắc tạo constructor của Java compiler: Nếu bạn **không khai báo** bất kỳ constructor nào, compiler sẽ tự động tạo ra một Default Constructor không tham số. Khi đó, Reflection lấy constructor không tham số sẽ thành công. 
Tuy nhiên, nếu bạn đã khai báo ít nhất một constructor có tham số (ví dụ constructor nhận vào kiểu `int`), compiler sẽ **không** tự động tạo constructor không tham số nữa. Khi Reflection cố gắng lấy một constructor rỗng, nó sẽ không tìm thấy và ném ra `NoSuchMethodException`. 
Do đó, best practice khi làm việc với Reflection hoặc các thư viện JSON là luôn chủ động khai báo tường minh một constructor không tham số (No-args constructor) cho các class Data/Entity.

**3. [Thực Chiến] Khi sử dụng thư viện Jackson để parse JSON `{"ten": "Lan"}` thành đối tượng `User`, tôi gặp lỗi thiếu Default Constructor. Làm sao để giải quyết gọn nhất mà không cần thêm annotation `@JsonCreator` vào các constructor có tham số?**
- **Mục đích:** Giải quyết lỗi phổ biến khi thao tác với JSON binding framework và Reflection.
- **Giải thích / Trả lời:** Jackson và các thư viện JSON mapping sử dụng Reflection API, đặc biệt là `getDeclaredConstructor()` không tham số để khởi tạo đối tượng trước khi gán các thuộc tính. Để giải quyết, nguyên tắc tiêu chuẩn là: Mọi class Entity/Model nên khai báo một constructor không tham số rỗng (ví dụ: `public User() {}`). Bạn có thể tạo thêm bao nhiêu constructor có tham số tùy ý, miễn là constructor mặc định vẫn tồn tại. Việc này giúp Jackson khởi tạo thành công đối tượng mà không cần phải sử dụng các annotation như `@JsonCreator`, giúp code sạch sẽ hơn. Bạn cũng có thể dùng thư viện như Lombok với annotation `@NoArgsConstructor` để tự động hóa việc này.

## 8. Exercises

- **Xây dựng chức năng sao chép đối tượng động (Dynamic Object Cloning):**
  1. Tạo class Model `MayBay` có constructor 2 tham số (tên, sức chứa).
  2. Viết một phương thức `public Object copyObject(Object origin)`. Hàm này dùng Reflection để lấy Class của đối tượng gốc, sau đó tìm constructor phù hợp để khởi tạo đối tượng mới (sử dụng constructor không tham số, hoặc đọc danh sách kiểu dữ liệu của field để matching với constructor có tham số).
  3. Viết code test thử quá trình clone đối tượng mà không cần implement interface `Cloneable`. Sau khi đối tượng mới được khởi tạo, hãy dùng Reflection để sao chép toàn bộ giá trị từ các thuộc tính của đối tượng gốc sang đối tượng bản sao. Quản lý việc xử lý các ngoại lệ (Exception) một cách chuẩn xác.

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [149-Method-API.md](149-Method-API.md).
- **Prerequisites:** OOP [37-Constructors.md](../03-OOP/34-Constructors.md) Hiểu rõ quy luật sinh Default Constructor của Java Compiler.
- **Official Documentation:** [Constructor API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Constructor.html).
