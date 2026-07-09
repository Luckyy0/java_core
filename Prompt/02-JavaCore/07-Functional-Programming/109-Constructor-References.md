```yaml
Difficulty: Medium
Prerequisites:
  - 107-Lambda-Expressions
  - 108-Method-References
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Medium
Production Importance: High (Rất thường dùng với API Stream để gom dữ liệu)
Java Version:
  - Java 8
```

# 109 - Tham Chiếu Khởi Tạo (Constructor References) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Tham chiếu Phương thức (Method Reference) dùng để gọi các hàm thông thường, thì **Constructor Reference (Tham chiếu Hàm Khởi Tạo)** sinh ra để chuyên trị một từ khóa duy nhất: `new`.
Trong lập trình FP với Stream API, bạn sẽ liên tục gặp nhu cầu biến đổi dữ liệu thô thành các Đối tượng Java (ví dụ lấy danh sách String ID biến thành danh sách đối tượng User), hoặc khởi tạo mảng động.
Kết thúc bài này, bạn sẽ nắm vững cú pháp `Class::new`, hiểu được khả năng "đoán mò" (Inference) đáng sợ của Compiler khi Class có nhiều hơn 1 Constructor (Nạp chồng), và cách dùng nó để tạo ra Factory Pattern cực kỳ tao nhã.

## 2. Anatomy of Constructor References (Giải Phẫu Cú Pháp)

Cú pháp tổng quát:
```text
TênLớp :: new
```

**Hoàn cảnh:** Bạn có một Lambda Expression mà phần Thân hàm CHỈ CÓ MỘT MỤC ĐÍCH DUY NHẤT là gọi từ khóa `new` để tạo đối tượng rồi trả về luôn.

Ví dụ: 
- Lambda: `() -> new User()`
- Tham chiếu rút gọn: `User::new`

## 3. Các Hình Thái Suy Luận Của Compiler (Inference Rules)

Một Lớp (Class) có thể có rất nhiều Constructor (Hàm khởi tạo). Cái thì không có tham số, cái thì 1 tham số, cái thì 2 tham số. Vậy khi ta viết `User::new`, JVM sẽ gọi cái nào?
**Câu trả lời:** Trình biên dịch sẽ nhìn vào Giao Diện Đích (Target Functional Interface) để suy ra.

### 1. Gọi Constructor rỗng (No-args)
Giao diện đích là `Supplier<User>` (Giao diện chuyên Cung cấp). Nó không có tham số đầu vào, nhưng đòi trả về 1 Object.
```java
Supplier<User> factory = User::new; 
User u = factory.get(); // Trình biên dịch LẬP TỨC GỌI Constructor rỗng: new User()
```

### 2. Gọi Constructor 1 tham số
Giao diện đích là `Function<String, User>` (Nhận vào 1 String, trả về User).
```java
Function<String, User> factory = User::new;
User u = factory.apply("John"); // Compiler LẬP TỨC GỌI Constructor: new User("John")
```
*Lưu ý:* Nếu lớp `User` KHÔNG có Constructor nào nhận `String`, Compiler báo lỗi ngay lúc bạn gõ `User::new`.

### 3. Gọi Constructor 2 tham số
Giao diện đích là `BiFunction<String, Integer, User>` (Nhận 1 String, 1 Integer, trả về User).
```java
BiFunction<String, Integer, User> factory = User::new;
User u = factory.apply("John", 25); // GỌI: new User("John", 25)
```

## 4. Đặc Nhiệm Tham Chiếu Mảng (Array Constructor Reference)

Khi dùng Java Stream, đôi lúc bạn phải ép danh sách về thành mảng tĩnh (Array). Tạo một đối tượng thường thì dùng `Class::new`. Vậy tạo Mảng thì dùng gì?
**Cú Pháp Mảng:** `KiểuMảng[]::new`

```java
// Lambda Cũ (Nhận vào số lượng N, trả ra 1 mảng size N)
IntFunction<int[]> arrayMaker = size -> new int[size];

// Tham Chiếu Rút Gọn
IntFunction<int[]> fastArrayMaker = int[]::new;

// Tạo ra mảng 10 phần tử
int[] myArray = fastArrayMaker.apply(10); 
```
*Ứng dụng thực tế cao nhất:* Dùng trong `stream().toArray(String[]::new)`. Trình biên dịch sẽ đếm số phần tử trong stream và tự động gọi cái Constructor mảng này giùm bạn.

## 5. Factory Pattern Thời Hiện Đại

Trước Java 8, để tạo Factory, bạn phải viết 1 cụm Class/Switch Case dài dòng.
Bây giờ, bạn có thể lưu "Bản Đồ Cấu Trúc" bằng Constructor References vào trong một cấu trúc `Map`.

```java
public class VehicleFactory {
    // Bản đồ lưu trữ các "Con trỏ Hàm Khởi Tạo"
    static Map<String, Supplier<Vehicle>> map = new HashMap<>();

    static {
        map.put("CAR", Car::new);
        map.put("BIKE", Bike::new);
    }

    public static Vehicle create(String type) {
        Supplier<Vehicle> factory = map.get(type.toUpperCase());
        if(factory != null) return factory.get();
        throw new IllegalArgumentException("Unknown type");
    }
}
```
*Lợi ích:* Không cần If-Else / Switch. Mã nguồn ngắn gọn, O(1) Time complexity để lookup, mở rộng cực kỳ dễ dàng (Chỉ cần put thêm vào Map).

## 6. Time & Space Complexity
Giống hệt như Lambda và Method References.
- Không sinh file `.class`.
- Sử dụng `invokedynamic` tại thời điểm Runtime để liên kết đến hàm Constructor thực sự. Hiệu năng vượt trội và tiết kiệm bộ nhớ Metaspace.

## 7. Interview Questions

**1. [Kiến Trúc] Trong cú pháp `User::new`, làm thế nào Trình Biên Dịch biết nên gọi Constructor nào nếu lớp `User` có tận 5 Constructor khác nhau?**
- **Mục đích:** Hiểu thuật toán Type Inference (Suy luận kiểu).
- **Giải thích / Trả lời:** Trình biên dịch không nhìn vào `User` để quyết định, nó nhìn vào kiểu biến ĐÍCH (Target Type) mà `User::new` đang được gán cho. Nếu gán cho `Supplier<User>` (Interface không tham số), nó gọi Constructor rỗng. Nếu gán cho `Function<Integer, User>` (Interface nhận 1 Integer), nó sẽ quét Lớp User xem có Constructor nào nhận `Integer` không, nếu có nó gọi, nếu không nó văng Lỗi Compile.

**2. [Mã Nguồn] Cú pháp để tạo tham chiếu một mảng 2 chiều là gì? (Ví dụ: `int[][]`)**
- **Mục đích:** Thử thách khả năng vận dụng ngữ pháp.
- **Giải thích / Trả lời:** Cú pháp y hệt mảng 1 chiều, chỉ cần thêm ngoặc: `int[][]::new`. Lúc gọi hàm `apply(N)`, nó sẽ tạo ra mảng 2 chiều có kích thước `N` dòng (ví dụ `new int[N][]`).

**3. [Thực Chiến] Tôi viết `Supplier<MyClass> maker = MyClass::new;` và bị lỗi Compile. Dù tôi kiểm tra kỹ MyClass KHÔNG có bất kỳ hàm khởi tạo (constructor) nào cả. Tại sao lại lỗi?**
- **Mục đích:** Bẫy kinh điển kết hợp OOP và FP.
- **Giải thích / Trả lời:** Khi một Lớp không có hàm khởi tạo nào, Java sẽ tặng cho nó một Hàm Khởi Tạo Mặc Định (Default Constructor) KHÔNG THAM SỐ. Tức là `MyClass::new` khớp hoàn hảo với `Supplier`. Lỗi xảy ra nếu MyClass chứa MỘT Constructor CÓ THAM SỐ (ví dụ `MyClass(int x)`). Lúc đó Default Constructor bị Java tước mất, và MyClass không còn hàm rỗng nữa -> `Supplier` không thể liên kết được.

**4. [Thiết Kế] Tại sao lại gọi là Constructor "Reference" (Tham chiếu) chứ không phải là Constructor "Call" (Lời gọi hàm)?**
- **Mục đích:** Hiểu ranh giới giữa Khai Báo và Thực Thi (Lazy Evaluation).
- **Giải thích / Trả lời:** Khi bạn gõ `Class::new`, Object ĐÓ CHƯA HỀ ĐƯỢC TẠO RA. Bạn chỉ đang gói "Bản Đồ Chỉ Đường Tới Lò Đúc" (Địa chỉ của hàm khởi tạo) và trao nó cho người khác. Khái niệm này gọi là Lazy Evaluation (Đánh giá lười biếng). Object chỉ thực sự được đúc ra từ bộ nhớ RAM khi (và chỉ khi) có ai đó kích hoạt hàm (Ví dụ gọi hàm `get()` hay `apply()`).

**5. [Cú Pháp] Tôi có lớp nội bộ `InnerClass` (Non-static) nằm trong lớp `OuterClass`. Làm sao tạo Constructor Reference cho `InnerClass`?**
- **Mục đích:** Giới hạn của cú pháp.
- **Giải thích / Trả lời:** KHÔNG THỂ viết `InnerClass::new` một cách đơn giản nếu nó không phải là static. Vì để tạo được một Non-static Inner Class, JVM bắt buộc phải có đối tượng `OuterClass` chủ trước. Trình biên dịch không hỗ trợ cú pháp truyền đối tượng chủ vào Method Reference cho khởi tạo. Bạn buộc phải dùng Lambda thông thường: `() -> outerObj.new InnerClass()`. 

## 8. Exercises

- **Basic 1:** Viết 1 class `Employee` có 2 tham số: `String name, Double salary`. Tạo Constructor cho nó. Dùng `BiFunction` và Constructor Reference để khởi tạo 1 nhân viên mới.
- **Implementation:** Bạn có danh sách `List<Integer> list = Arrays.asList(1, 2, 3)`. Dùng hàm `stream().map(...)` để biến từng số nguyên thành 1 đối tượng `class Box { int number; }`. Dùng Lambda trước, sau đó rút gọn thành Constructor Reference. Cuối cùng, dùng `stream().toArray(...)` để biến kết quả về thành mảng `Box[]`.
- **Debug (Thử Thách):** Viết class `MathUser` có 2 Constructor: `MathUser(int a)` và `MathUser(Integer a)`. Viết `Function<Integer, MathUser> f = MathUser::new;`. Hỏi Trình Biên Dịch chọn hàm nào? Có bị lỗi "Ambiguous" (Nhập nhằng) không? Chạy thử để xem trình biên dịch giải quyết bế tắc ra sao. (Trả lời: Hàm có kiểu Object `Integer` sẽ được ưu tiên do Auto-boxing rules).

## 9. References & Cross References
- **See Also:** [108-Method-References.md](108-Method-References.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md).
- **Official Documentation:** [Method References (Oracle)](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html).
