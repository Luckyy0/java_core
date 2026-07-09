```yaml
Difficulty: Extreme
Prerequisites:
  - 96-Type-Erasure
  - 146-Reflection (Sơ lược)
Estimated Reading Time: 45 min
Estimated Practice Time: 40 min
Interview Frequency: Low (Câu hỏi phân loại Kiến Trúc Sư)
Production Importance: Extreme (Xương sống của Spring Framework, Hibernate, Jackson, Gson)
Java Version:
  - Java 5
```

# 103 - Đọc Kiểu Tổng Quát Qua Phản Chiếu (Generic Reflection) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Xuyên suốt các bài học trước, bạn được nhồi nhét quy tắc: **"Type Erasure xóa sạch mọi chữ `<T>` lúc Runtime"**. 
Nhưng nếu điều đó là đúng 100%, thì làm thế nào thư viện Gson lại biết cách biến chuỗi JSON `["A", "B"]` thành đúng mảng `List<String>`? Làm sao Spring Data JPA có thể tạo ra các bảng CSDL từ một `Repository<User, Long>`?
Sự thật là: **Type Erasure không xóa SẠCH. Nó để lại một khe cửa hẹp mang tên "Metadata" (Siêu dữ liệu)**.
Kết thúc bài học này, bạn sẽ nắm bắt được thứ ma thuật đen tối nhất của Java: Lấy lại thông tin Generics đã mất lúc Runtime bằng Reflection API, làm chủ khái niệm `ParameterizedType`, và hiểu được Design Pattern kinh điển: **Super Type Token**.

## 2. Anatomy of the Loophole (Giải Phẫu Lỗ Hổng Erasure)

Hãy ghi nhớ 2 quy tắc sinh tử này:
1. **Bị XÓA HOÀN TOÀN:** Nếu Generic thuộc về Đối Tượng (Instance). Ví dụ bạn gọi `new ArrayList<String>()`, thì ngay lúc khởi tạo, chữ `String` bốc hơi. Không có cách nào lấy lại được.
2. **Được LƯU LẠI VĨNH VIỄN:** Nếu Generic thuộc về Cấu Trúc Khai Báo (Class Signature, Field Signature, Method Signature). Ví dụ bạn khai báo Lớp `class UserRepo extends BaseRepo<User>`, hoặc biến `private List<String> list`. Trình biên dịch sẽ ghi đính kèm chữ `User` và `String` vào một khu vực tên là **Signature Attribute** bên trong file `.class`. 

## 3. Core Concept (Core API: ParameterizedType)

Để đọc được các thông tin đính kèm đó, Java 5 cung cấp một cỗ máy mới toanh trong gói `java.lang.reflect`: Interface `ParameterizedType`.
Nó đại diện cho một Kiểu dữ liệu có gắn tham số (Ví dụ: `List<String>`).
Nó cung cấp hàm sống còn: `getActualTypeArguments()`. Hàm này trả về một mảng chứa các chữ `<T>` nằm bên trong dấu ngoặc nhọn.

## 4. Execution Flow (3 Kịch Bản Khai Thác Generics)

Chúng ta sẽ bẻ khóa lấy lại Generics trong 3 kịch bản phổ biến nhất.

### Kịch Bản 1: Đọc Generics từ một Thuộc Tính (Field)
Bạn có một Class, bên trong chứa một biến `List<String> tags`. Làm sao để lấy chữ `String`?

```java
public class MyClass {
    public List<String> tags;
}

// Bẻ Khóa Bằng Reflection:
Field field = MyClass.class.getField("tags");
// Lấy Kiểu Dữ Liệu dưới dạng Generic (Trả về ParameterizedType)
Type genericType = field.getGenericType(); 

if (genericType instanceof ParameterizedType) {
    ParameterizedType pt = (ParameterizedType) genericType;
    
    // Lấy các tham số trong dấu ngoặc nhọn <...>
    Type[] typeArgs = pt.getActualTypeArguments(); 
    
    System.out.println("Kiểu Generic là: " + typeArgs[0]); // In ra: class java.lang.String
}
```

### Kịch Bản 2: Đọc Generics từ Lớp Cha (Superclass)
Đây chính là cách Spring Data JPA hoạt động! Lớp Cha `BaseRepo<T>`, Lớp Con xác định rõ ràng `UserRepo extends BaseRepo<User>`.

```java
public abstract class BaseRepo<T> {}
public class UserRepo extends BaseRepo<User> {} // Khai báo Đích Danh

// Bẻ Khóa Từ Lớp Con:
// Hàm này trả về Kiểu Của Lớp Cha kèm theo Generics
Type superType = UserRepo.class.getGenericSuperclass();

if (superType instanceof ParameterizedType) {
    ParameterizedType pt = (ParameterizedType) superType;
    Type[] typeArgs = pt.getActualTypeArguments();
    
    System.out.println("Entity đang được quản lý: " + typeArgs[0]); // In ra: class User
}
```

### Kịch Bản 3: Super Type Token (Ma Thuật Thư Viện JSON)
Nếu bạn gọi hàm Parse JSON: `mapper.readValue(json, List.class);`, thư viện sẽ trả về `List<LinkedHashMap>` (Vì nó không biết phải ép phần tử thành gì).
Bạn cần truyền chữ `String` vào hàm cho thư viện. Nhưng `List<String>.class` là một cú pháp **Lỗi Compile** trong Java (Vì erasure).
Làm sao để truyền cả khối `List<String>` vào làm tham số?
**Giải pháp:** Tạo một Class ẩn danh KẾ THỪA một Lớp Cha, và nhét chữ `List<String>` vào làm Generics của Lớp Cha đó! (Lợi dụng Kịch Bản 2).

```java
// Lớp Cha Trừu Tượng
public abstract class TypeReference<T> {}

// TẠO OBJECT ẨN DANH: Cú pháp ngoặc nhọn ở cuối có nghĩa là TẠO MỘT CLASS CON MỚI!
TypeReference<List<String>> typeToken = new TypeReference<List<String>>() {};

// Nhờ có Class Con mới này, chữ List<String> đã bị khóa vĩnh viễn vào Signature.
// Thư viện Jackson/Gson sẽ dùng Kịch bản 2 để móc chữ String ra!
```
*Đây là Design Pattern mang tên "Super Type Token" do Neal Gafter sáng tạo, là bí kíp chấn phái của giới thiết kế Thư viện Java.*

## 5. Time & Space Complexity
- **Time Complexity:** O(N) Overhead. Reflection luôn chậm. Việc tìm kiếm Field, Method, và soi các Attribute trong cấu trúc JVM tốn hàng ngàn chu kỳ CPU. Tuy nhiên, các Framework thường chỉ quét 1 lần lúc Khởi động ứng dụng (Startup) rồi lưu vào Bộ nhớ đệm (Cache) nên tác động lúc Runtime gần như bằng 0.
- **Space Complexity:** Dung lượng file `.class` lưu các thông tin Signature Attribute vô cùng nhỏ (vài chục bytes).

## 6. Memory Impact
Vì thông tin Generics được đính kèm vào định nghĩa Class, nó được tải lên phân vùng **Metaspace (hoặc PermGen ở Java cũ)**. Nó sống cùng sinh mạng với ứng dụng, không bị dọn dẹp bởi Garbage Collector thông thường.

## 7. Thread Safety (An Toàn Reflection)
Việc sử dụng Reflection API để đọc thông tin (Read-only) là hoàn toàn Thread-Safe. 

## 8. Interview Questions

**1. [Kiến Trúc] Type Erasure xóa thông tin Generics. Vậy tại sao thư viện Jackson vẫn có thể Parse một chuỗi JSON thành `List<User>` chính xác?**
- **Mục đích:** Kiểm tra ranh giới của Type Erasure.
- **Giải thích / Trả lời:** Type Erasure CHỈ XÓA Generics trên đối tượng cụ thể (Instance). Nhưng nó LƯU LẠI (Retain) thông tin Generics trong cấu trúc Lớp (Khai báo Field, Khai báo Method, Khai báo Kế thừa) dưới dạng Metadata trong file class. Thư viện Jackson sử dụng một kỹ thuật gọi là "Super Type Token" (`new TypeReference<List<User>>(){}`). Kỹ thuật này tạo ra một Class con ẩn danh, ghi đè kiểu Generics của Class cha là `List<User>`. Jackson sau đó dùng Reflection API (`getGenericSuperclass`) để đọc ngược lại Metadata này và biết được đích xác phần tử là class `User`.

**2. [Mã Nguồn] `ParameterizedType` là gì? Hàm nào quan trọng nhất của nó?**
- **Mục đích:** Nắm bắt Core API của Reflection Generics.
- **Giải thích / Trả lời:** Nó là một giao diện trong gói `java.lang.reflect` đại diện cho một kiểu dữ liệu có chứa tham số Generics (Ví dụ `Map<String, Integer>`). Hàm quan trọng nhất của nó là `getActualTypeArguments()`, trả về một mảng chứa các tham số kiểu (Ví dụ mảng chứa `String.class` và `Integer.class`).

**3. [Thực Chiến] Đoạn code `List<String> list = new ArrayList<>();` chạy đến Runtime. Bằng cách dùng Reflection soi vào đối tượng `list`, tôi có thể móc được chữ `String` ra không?**
- **Mục đích:** Hiểu về Runtime Instance Erasure.
- **Giải thích / Trả lời:** KHÔNG THỂ! Đây là án tử của Generics. Khi khởi tạo `new ArrayList<>()`, thông tin `String` bị ném đi hoàn toàn. Mọi kỹ thuật Reflection đều vô dụng trên biến `list` (Nó chỉ là Object). Bạn CHỈ LẤY ĐƯỢC nếu biến `list` đó được khai báo dưới dạng Thuộc Tính (Field) của một Class khác, lúc đó bạn gọi `field.getGenericType()` mới lấy được.

**4. [Gotcha] Sự khác nhau giữa `Class.getSuperclass()` và `Class.getGenericSuperclass()`?**
- **Mục đích:** Phân biệt Java Cổ Đại và Hiện Đại.
- **Giải thích / Trả lời:** `getSuperclass()` có từ thời Java 1.0, nó trả về kiểu thô (Raw Type) của lớp cha (Chỉ lấy được tên class). Còn `getGenericSuperclass()` ra đời ở Java 5, nó trả về đối tượng `Type`, bao gồm cả tên lớp cha LẪN toàn bộ các tham số Generics đi kèm (nếu có). 

**5. [Thiết Kế] Tại sao lại gọi là Design Pattern "Super Type Token" (Lệnh bài siêu kiểu)?**
- **Mục đích:** Kiến thức Design Pattern nâng cao.
- **Giải thích / Trả lời:** Ngày xưa, để truyền một kiểu dữ liệu cho hàm tạo Object, người ta truyền `Class<T>` (Ví dụ truyền `User.class` - gọi là Type Token). Nhưng Type Token không thể bọc được Generics (Bạn không thể truyền `List<User>.class`). Do đó, người ta phát minh ra trò "Tạo Lớp Con Ẩn Danh Kế Thừa Lớp Cha Generics". Cái Lớp Con này hoạt động như một "Lệnh Bài" giữ chặt thông tin Generics không cho Erasure xóa đi. Nên nó được gọi là Super (Kế thừa) Type Token.

## 9. Exercises

- **Basic:** Tạo class `Database`. Bỏ vào đó 1 biến `public Map<String, Integer> cache;`. Trong hàm main, dùng `Database.class.getField("cache")`, lấy ra `getGenericType()`, ép kiểu sang `ParameterizedType` và in ra phần tử vị trí số 0 và số 1 của hàm `getActualTypeArguments()`.
- **Implementation:** Xây dựng một mini framework Dependency Injection. Tạo abstract class `Injectable<T>`. Tạo class `UserService extends Injectable<UserRepository>`. Viết code trong hàm khởi tạo (Constructor) của `Injectable` lấy được chữ `UserRepository.class` và dùng hàm `newInstance()` để tự động khởi tạo Repository.
- **Debug:** Trong bài tập trên, hãy tạo 1 lớp `UserService` nhưng KHÔNG truyền Generics (Raw Type: `class UserService extends Injectable`). Code của bạn sẽ bị sụp đổ `ClassCastException` khi cố ép `getGenericSuperclass()` về `ParameterizedType`. Hãy thử để chiêm ngưỡng lỗi.

## 10. References & Cross References
- **See Also:** [156-Dynamic-Proxy.md](../09-Reflection-Annotation/156-Dynamic-Proxy.md), [161-Modules-and-Reflection.md](../09-Reflection-Annotation/161-Modules-and-Reflection.md).
- **Prerequisites:** [96-Type-Erasure.md](96-Type-Erasure.md).
- **Official Documentation:** [ParameterizedType (Java Platform SE 8 )](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/ParameterizedType.html).
