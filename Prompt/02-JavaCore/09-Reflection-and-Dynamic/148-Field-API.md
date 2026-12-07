```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
  - 147-Class-API
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Thường xoay quanh câu hỏi chọc phá Private và Lấy Generic Type)
Production Importance: High (Nền tảng của các công cụ Sinh JSON, ORM Database Mapping)
Java Version:
  - Java 1.1
```

# 148 - Field API

## 1. Learning Objective (Mục tiêu học tập)
Nếu đối tượng `Class` đại diện cho thông tin cấu trúc của một lớp, thì đối tượng **`java.lang.reflect.Field`** đại diện cho một thuộc tính (field/variable) cụ thể trong lớp đó.
Mỗi đối tượng `Field` đại diện cho một biến thành viên (member variable) duy nhất của một lớp. Nó cho phép bạn truy xuất siêu dữ liệu (tên biến, kiểu dữ liệu), và cung cấp khả năng đọc hoặc ghi dữ liệu ngay cả với các thuộc tính private.
Kết thúc bài học, bạn sẽ phân biệt rõ ràng giữa `getFields()` và `getDeclaredFields()`, nắm vững phương thức `setAccessible`, và học cách lấy thông tin kiểu Generic (Generic Type) tại runtime - điều mà thường bị xóa bỏ bởi cơ chế Type Erasure.

## 2. Lấy thông tin các thuộc tính (Getting fields)

Từ đối tượng `Class`, bạn có thể truy xuất các thuộc tính. Có 2 nhóm phương thức khác nhau:

**1. Lấy tất cả thuộc tính public (`getFields`)**
- `clazz.getFields()`: Trả về mảng tất cả các thuộc tính **`public`** của lớp hiện tại và toàn bộ thuộc tính `public` của các lớp cha kế thừa (không bao gồm private).
- `clazz.getField("tenBien")`: Lấy chính xác 1 thuộc tính `public` theo tên.

**2. Lấy tất cả thuộc tính được khai báo trong lớp (`getDeclaredFields`)**
- `clazz.getDeclaredFields()`: Trả về mảng tất cả các thuộc tính được khai báo trong lớp hiện tại (bao gồm `public`, `private`, `protected`, default). Tuy nhiên, phương thức này không trả về các thuộc tính của lớp cha.
- `clazz.getDeclaredField("tenBien")`: Lấy một thuộc tính được khai báo trong lớp hiện tại theo tên.

```java
Class<?> clazz = User.class;
// Truy xuất thuộc tính private:
Field passwordField = clazz.getDeclaredField("password"); 
```

## 3. Truy xuất siêu dữ liệu của thuộc tính (Inspecting field metadata)

Khi đã có đối tượng `Field`, bạn có thể lấy các thông tin chi tiết của nó:

```java
Field f = clazz.getDeclaredField("age");

System.out.println("Tên biến: " + f.getName()); // age

// Trả về đối tượng Class của kiểu dữ liệu:
Class<?> type = f.getType(); 
System.out.println("Kiểu của biến: " + type.getSimpleName()); // int

// Lấy các modifier (static, final, transient...)
int modifiers = f.getModifiers();
System.out.println("Có phải là final không? " + Modifier.isFinal(modifiers));
```

## 4. Đọc và ghi giá trị của thuộc tính (Reading & writing values)

Kỹ thuật này được sử dụng phổ biến trong các framework như Hibernate ORM (gán dữ liệu từ SQL vào model mà không cần gọi hàm setter).
Lưu ý: Đối tượng `Field` chỉ đại diện cho cấu trúc của thuộc tính, không lưu trữ dữ liệu thực tế. Do đó, khi gọi hàm get() hoặc set(), bạn bắt buộc phải truyền vào một đối tượng thực thể (instance) chứa giá trị tương ứng.

```java
User thietMocLan = new User("Lan", 25);
Field ageField = User.class.getDeclaredField("age");

// 1. Bỏ qua kiểm tra giới hạn truy cập (nếu là thuộc tính private)
ageField.setAccessible(true);

// 2. Đọc giá trị của thuộc tính
// Lấy giá trị tuổi từ đối tượng thietMocLan
Object value = ageField.get(thietMocLan); 
System.out.println("Giá trị lấy được: " + value); // 25

// 3. Thay đổi giá trị của thuộc tính
// Thay đổi giá trị tuổi thành 18, bỏ qua việc không có hàm setter.
ageField.set(thietMocLan, 18); 
System.out.println("Giá trị sau khi thay đổi: " + thietMocLan.getAge()); // 18
```

*(Lưu ý về kiểu nguyên thủy: Nếu thuộc tính là kiểu `int`, hãy dùng `ageField.setInt(obj, 18)` thay vì truyền object để tránh chi phí autoboxing).*

## 5. Truy xuất thông tin kiểu Generic

Tại thời điểm biên dịch (compile-time), Java kiểm tra kiểu Generic rất nghiêm ngặt.
Ví dụ, với khai báo biến: `List<String> danhsach;`.
Tuy nhiên, tại thời điểm thực thi (runtime), cơ chế Type Erasure sẽ loại bỏ thông tin tham số kiểu, biến đổi kiểu thành `List` thông thường.
Làm thế nào để các thư viện (như Jackson) có thể biết được đây là `List<String>` thay vì `List<Object>` để phân tích cú pháp JSON chính xác?

**Giải pháp bằng cách sử dụng Reflection API để lấy kiểu dữ liệu Generic của thuộc tính:**

```java
// Khai báo trong lớp dữ liệu:
// private List<String> userNames;

Field field = DataClass.class.getDeclaredField("userNames");
System.out.println("Kiểu dữ liệu bị xóa (erasure): " + field.getType()); // java.util.List

// Lấy thông tin kiểu Generic
Type genericType = field.getGenericType();
if (genericType instanceof ParameterizedType) {
    ParameterizedType pType = (ParameterizedType) genericType;
    Type[] typeArgs = pType.getActualTypeArguments();
    System.out.println("Tham số kiểu của List là: " + typeArgs[0]); // java.lang.String
}
```
Nhờ phương thức `getGenericType()`, các thư viện như Jackson có thể lấy lại được thông tin cấu trúc Generic vốn bị che khuất bởi Type Erasure.

## 6. Time & Space Complexity

- Sử dụng Reflection (như hàm `field.set()`) tốn nhiều chi phí hiệu năng hơn so với việc gán biến trực tiếp. Điều này do phải trải qua nhiều bước kiểm tra an toàn (security checks) và kiểm tra kiểu động tại runtime. Việc gọi hàm qua Reflection có thể chậm hơn nhiều lần so với gọi trực tiếp. Các framework hiện đại thường sử dụng công nghệ thao tác mã byte (bytecode manipulation, như ASM, CGLIB) để sinh ra mã Java trực tiếp, tối ưu hóa hiệu năng vòng lặp. 

## 7. Interview Questions

**1. [Kiến trúc] Spring Framework hỗ trợ annotation @Value để tiêm (inject) giá trị vào các biến, kể cả các biến final. Bằng cách nào Reflection có thể thay đổi giá trị của một biến final tại runtime?**
- **Mục đích:** Kiểm tra hiểu biết về khả năng can thiệp sâu của Reflection vào giới hạn ngôn ngữ.
- **Giải thích / Trả lời:** Từ khóa `final` thông thường sẽ ngăn chặn mọi phép gán giá trị sau khi đã khởi tạo. Tuy nhiên, các framework có thể sử dụng cơ chế nội bộ của Reflection để can thiệp. Đầu tiên, họ gọi `field.setAccessible(true)` để vượt qua giới hạn private. Sau đó, họ lấy đối tượng `Field` đại diện cho thuộc tính "modifiers" bên trong class `java.lang.reflect.Field`. Cuối cùng, họ thay đổi giá trị của "modifiers" này để loại bỏ cờ `final`. Khi cờ `final` đã bị xóa bỏ trong dữ liệu nội bộ, Reflection có thể thực hiện hàm `.set()` để ghi đè giá trị mà không bị ném ngoại lệ. (Lưu ý: kỹ thuật này có thể không hoạt động hoặc bị hạn chế trên các phiên bản Java mới do hệ thống module).

**2. [Mã nguồn] Phương thức `getDeclaredField()` chỉ tìm kiếm các thuộc tính được khai báo trong lớp hiện tại, không bao gồm các thuộc tính của lớp cha. Làm thế nào để lấy được toàn bộ thuộc tính, bao gồm cả các thuộc tính private kế thừa từ lớp cha?**
- **Mục đích:** Kiểm tra kỹ năng xử lý thao tác với lớp cha thông qua Reflection.
- **Giải thích / Trả lời:** Bạn không thể dùng một hàm duy nhất để lấy tất cả. Bạn cần sử dụng vòng lặp: bắt đầu từ lớp hiện tại, gọi `.getDeclaredFields()` và lưu kết quả vào một danh sách. Sau đó, chuyển sang lớp cha bằng phương thức `clazz.getSuperclass()`. Lặp lại quá trình này cho đến khi lớp cha là `null` hoặc `Object.class`. Cuối cùng, tổng hợp các thuộc tính thu thập được từ tất cả các cấp độ kế thừa.

**3. [Thực chiến] Khi làm việc với thuộc tính static thông qua `Field.get(obj)`, chúng ta có bắt buộc phải truyền vào một đối tượng thực thể (instance) hợp lệ không?**
- **Mục đích:** Kiểm tra hiểu biết về cách Reflection xử lý các thuộc tính cấp độ lớp (static).
- **Giải thích / Trả lời:** Thuộc tính static phụ thuộc vào lớp, không phụ thuộc vào bất kỳ đối tượng cụ thể nào (instance). Do đó, bạn không cần phải truyền một object vào hàm `get()` hay `set()`. Thay vào đó, bạn có thể truyền tham số `null` (ví dụ: `field.get(null)`). Reflection API được thiết kế để tự động bỏ qua object này và thao tác thẳng trên lớp tĩnh.

## 8. Exercises

- **Bài tập thực hành: Tự động gán dữ liệu (Dependency Injection cơ bản):**
  1. Tạo một lớp model, ví dụ: `class SinhVien { private String hoTen; private int diemSo; }` (không có các phương thức getter/setter).
  2. Viết một phương thức injection sử dụng Reflection: `public static void napData(Object obj, Map<String, Object> dataBaseMap)`.
  3. Xây dựng nội dung hàm: Lấy `obj.getClass()`, lặp qua tất cả `getDeclaredFields()`. Với mỗi thuộc tính, gọi `setAccessible(true)`. Kiểm tra nếu tên thuộc tính trùng với key trong Map, hãy gán giá trị tương ứng từ Map vào đối tượng.
  4. Viết hàm main để kiểm thử và in kết quả ra màn hình (console) để xác nhận việc truyền dữ liệu thành công.

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [149-Method-API.md](149-Method-API.md).
- **Prerequisites:** [100-Recursive-Type-Bounds.md](../06-Generics/100-Recursive-Type-Bounds.md) - Ôn tập lại kiến thức về Type Erasure.
- **Official Documentation:** [Field API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Field.html).
