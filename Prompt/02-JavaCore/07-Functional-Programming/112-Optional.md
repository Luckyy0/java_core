```yaml
Difficulty: Medium
Prerequisites:
  - 107-Lambda-Expressions
  - 69-NullPointerException
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Câu hỏi kinh điển về Best Practices)
Production Importance: Extreme (Thay đổi hoàn toàn cách thiết kế API trả về)
Java Version:
  - Java 8 (Cơ bản)
  - Java 9, 10, 11 (Cập nhật các hàm mới)
```

# 112 - Tùy Chọn (Optional) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Năm 1965, Sir Tony Hoare phát minh ra khái niệm `null`. 40 năm sau, ông công khai xin lỗi toàn thế giới và gọi nó là **"Sai lầm Tỷ đô" (The Billion Dollar Mistake)**. Hàng tỷ đô la thiệt hại từ các vụ sập hệ thống (Crash) chỉ vì lỗi `NullPointerException` (NPE).
Suốt 20 năm, lập trình viên Java sống trong nỗi sợ hãi với hàng ngàn dòng code `if (obj != null)`. Đến năm 2014 (Java 8), Oracle chính thức ra mắt `java.util.Optional<T>` - Chiếc áo giáp bảo vệ lập trình viên khỏi bóng ma NPE.
Kết thúc bài học này, bạn sẽ hiểu cách Optional thay đổi Tư duy thiết kế API, nắm vững các hàm chức năng như `map`, `orElse`, và quan trọng nhất: Thuộc lòng **Danh sách Những điều Tuyệt đối Cấm kỵ (Anti-patterns)** khi sử dụng Optional.

## 2. Cốt Lõi Của Optional (Nó Là Cái Gì?)

**Optional<T>** không phải là một viên đạn bạc (Silver bullet). Về bản chất, nó đơn giản chỉ là **Một Cái Hộp Bọc (Wrapper Container)**.
Cái hộp này có thể rỗng (Empty), hoặc chứa duy nhất 1 vật thể kiểu `T`.

**Mục đích Tối thượng:** 
Optional sinh ra để làm **KIỂU TRẢ VỀ CỦA MỘT HÀM (Return Type)**. Khi một hàm trả về `Optional<User>`, nó đang dõng dạc hét lên với người gọi hàm rằng: *"Này anh bạn, kết quả có thể TỒN TẠI hoặc KHÔNG TỒN TẠI. Anh bắt buộc phải chuẩn bị phương án dự phòng đi!"*.
Nó ép lập trình viên phải đối mặt với sự vắng mặt của dữ liệu ở ngay lúc Biên dịch (Compile-time), thay vì đợi đến lúc chạy bị nổ NPE.

## 3. Vòng Đời Của Chiếc Hộp (Khởi tạo - Kiểm tra - Xử lý)

### 3.1. Đóng Hộp (Creation)
- `Optional.empty()`: Tạo một chiếc hộp rỗng.
- `Optional.of(value)`: Trói chặt giá trị vào hộp. **Nguy hiểm:** Nếu bạn lỡ truyền `null` vào đây, nó NỔ NPE ngay lập tức.
- `Optional.ofNullable(value)`: **An toàn nhất**. Nếu có giá trị thì bỏ vào hộp, nếu `null` thì trả về hộp rỗng.

### 3.2. Tiêu Thụ Hộp (Consumption) - Thay thế if(null)
- `ifPresent(Consumer)`: Nếu có hàng thì chạy Lambda, nếu rỗng thì câm nín (Bỏ qua).
- *[Java 9]* `ifPresentOrElse(Consumer, Runnable)`: Nếu có hàng thì chạy Consumer, rỗng thì chạy Runnable (Hành động báo lỗi).

### 3.3. Lấy Hàng Dự Phòng (Fallback) - Kỹ năng quan trọng nhất
- `orElse(defaultValue)`: Mở hộp. Nếu có hàng lấy hàng. Nếu rỗng, lấy cái Hàng Giả (defaultValue).
- `orElseGet(Supplier)`: Giống trên, nhưng Hàng Giả được TÍNH TOÁN LƯỜI BIẾNG (Lazy) bằng Lambda. Chỉ tính khi thực sự cần.
- `orElseThrow()`: (Hàm gốc là `.get()`). Mở hộp. Rỗng thì Quăng Lỗi Banh Xác `NoSuchElementException`.

### 3.4. Dây Chuyền Biến Đổi (Transformation) - Cực Kỳ Quyền Năng
Bạn không cần mở hộp để thao tác với đồ vật bên trong. Bạn có thể chọc thẳng vào hộp bằng:
- `map(Function)`: Đưa dao vào gọt quả Táo thành miếng Táo, Optional sẽ đóng gói thành chiếc hộp chứa miếng Táo `Optional<Piece>`. Nếu hộp rỗng, nó nhún vai trả về hộp rỗng, không hề nổ lỗi!
- `filter(Predicate)`: Chọc vào kiểm tra. Nếu Táo bị hư (False), Optional tự động biến thành hộp rỗng.

## 4. Những Lỗi Lầm Chết Người (Optional Anti-Patterns)

Optional rất tốt, nhưng nếu dùng sai chỗ, code của bạn sẽ trở thành thảm họa bộ nhớ và rối rắm hơn cả dùng `if (null)`. Dưới đây là Luật lệ (Best Practices):

❌ **Anti-pattern 1: Dùng Optional làm Thuộc tính của Lớp (Field)**
- Code xấu: `class User { private Optional<Address> address; }`
- Lý do: Optional **Không implements Serializable**. Nếu bạn làm vậy, Class User của bạn không thể Serialize xuống Ổ cứng hoặc truyền qua Mạng (Gây sập hệ thống Caching/Redis/RMI).
- Cách đúng: Vẫn khai báo `Address address`, nhưng sửa hàm Getter thành `public Optional<Address> getAddress()`.

❌ **Anti-pattern 2: Dùng Optional làm Tham số của Hàm**
- Code xấu: `public void doX(Optional<String> str)`
- Lý do: Nó ép người gọi hàm phải tạo ra những cái hộp vô nghĩa: `doX(Optional.of("Hello"))` hoặc `doX(Optional.empty())`. Code quá rườm rà.
- Cách đúng: Cứ nhận tham số String thông thường. Dùng Overloading (Hàm có tham số và hàm không tham số).

❌ **Anti-pattern 3: Gọi `.get()` mà chưa kiểm tra**
- Code xấu: `User u = optUser.get();`
- Lý do: `.get()` khi rỗng sẽ nổ `NoSuchElementException` - Thảm họa không kém gì NPE. Nếu đã dùng `.get()`, bạn phải tốn 3 dòng code `if (optUser.isPresent())`. Code này quá XẤU.
- Cách đúng: Dùng `orElse`, `orElseGet`, `orElseThrow()`.

❌ **Anti-pattern 4: Bẫy Bộ Nhớ với `orElse(new ExpensiveObject())`**
- Code xấu: `opt.orElse(new DatabaseConnection())`
- Lý do: Hàm `orElse` đánh giá tham số của nó NGAY LẬP TỨC (Eager). Dù cho cái `opt` có đầy ắp hàng hóa đi nữa, lệnh `new DatabaseConnection()` VẪN BỊ CHẠY rồi ném vào sọt rác. Hao tổn tài nguyên kinh hoàng.
- Cách đúng: Dùng `orElseGet(() -> new DatabaseConnection())`. Lambda chỉ chạy khi cái hộp rỗng.

## 5. Primitive Optionals (Cuộc Chiến Bộ Nhớ)

Optional là một cái Hộp (Object trên Heap). Nếu nó chứa một số `Integer`, nó sẽ là Cái hộp bọc bên ngoài 1 Cái hộp khác chứa con số nguyên thủy `int`. Chi phí RAM là gấp đôi!
Để tối ưu xử lý hàng triệu con số, Java cung cấp các Hộp đặc chế:
- `OptionalInt` (Chứa `int`)
- `OptionalLong`
- `OptionalDouble`
Hãy ưu tiên dùng các bản này (Ví dụ hàm `IntStream.max()` sẽ trả về `OptionalInt`).

## 6. Time & Space Complexity
- **Time Complexity:** Các hàm xử lý trong Optional chạy mất `O(1)`. Việc gọi Lambda bên trong `orElseGet` tiết kiệm CPU (Lazy evaluation).
- **Space Complexity:** Đây là điểm YẾU NHẤT của Optional. Mỗi `Optional.of` đều tạo ra một Object mới trên Heap. Việc lạm dụng Optional trong các vòng lặp hàng triệu thao tác (Hot Path) sẽ gây áp lực cực lớn lên Garbage Collector (Dọn rác). Chỉ dùng Optional làm kiểu trả về của Hàm/API, tuyệt đối tránh dùng trong ruột thuật toán cục bộ.

## 7. Execution Flow (Ví Dụ Quyền Năng)

Hãy xem cách Optional tiêu diệt Null check lồng nhau:

**Code cũ (Thảm họa):**
```java
String zipCode = "Unknown";
if (user != null) {
    Address address = user.getAddress();
    if (address != null) {
        Country country = address.getCountry();
        if (country != null) {
            zipCode = country.getZipCode();
        }
    }
}
```

**Code mới (Optional Quyền năng):**
```java
String zipCode = Optional.ofNullable(user)
    .map(User::getAddress)    // Chuyển sang Address. Rỗng -> Bỏ qua
    .map(Address::getCountry) // Chuyển sang Country. Rỗng -> Bỏ qua
    .map(Country::getZipCode) // Lấy zip. Rỗng -> Bỏ qua
    .orElse("Unknown");       // Lấy dự phòng cuối cùng
```

## 8. Interview Questions

**1. [Kiến Trúc] Lợi ích lớn nhất của `Optional<T>` là gì? Tại sao không dùng thẳng `if (obj == null)` cho nhanh và tiết kiệm RAM?**
- **Mục đích:** Hiểu triết lý thiết kế.
- **Giải thích / Trả lời:** `if (obj == null)` tiết kiệm RAM nhưng phụ thuộc vào SỰ KỶ LUẬT của Lập trình viên. Trình biên dịch không thể bắt lỗi bạn nếu bạn QUÊN kiểm tra null. `Optional` chuyển lỗi từ lúc chạy (Runtime NPE) sang lúc Viết Code (Compile-time). Bằng cách bắt bạn khai báo kiểu trả về là `Optional`, nó ÉP người gọi hàm phải có biện pháp đối phó (Dùng orElse, isPresent). Tuy tốn Object, nhưng đổi lại một hệ thống an toàn và tài liệu API rõ ràng.

**2. [Bẫy Thực Chiến] Sự khác biệt giữa `orElse()` và `orElseGet()`?**
- **Mục đích:** Đánh giá độ sâu kinh nghiệm.
- **Giải thích / Trả lời:** Rất nguy hiểm nếu nhầm lẫn. `orElse(T other)` đánh giá tham số ngay lập tức (Eagerly). Dù Optional đang có giá trị thật, tham số `other` vẫn bị thực thi tính toán.
Ngược lại, `orElseGet(Supplier<? extends T> other)` dùng biểu thức Lambda, nó có tính chất trì hoãn (Lazy Evaluation). Supplier chỉ được kích hoạt nếu Optional thực sự rỗng. Do đó, nếu việc sinh ra giá trị mặc định tốn kém (như gọi DB, Khởi tạo Object nặng), BẮT BUỘC phải dùng `orElseGet`.

**3. [Mã Nguồn] Tại sao lớp `Optional` lại không Implement interface `Serializable`?**
- **Mục đích:** Hiểu về Anti-Pattern.
- **Giải thích / Trả lời:** Theo Brian Goetz (Kiến trúc sư trưởng Java), `Optional` được thiết kế ĐỘC NHẤT ĐỂ LÀM KIỂU TRẢ VỀ của một phương thức. Bằng cách cố tình không implements `Serializable`, Oracle truyền một thông điệp mạnh mẽ: "Đừng bao giờ dùng Optional làm Field (biến trạng thái) trong Class Entity!". Nếu dùng, khi Framework gửi cái Class đó qua mạng, nó sẽ bị nổ lỗi Serialization.

**4. [Gotcha] Nếu tôi truyền tham số là `null` vào hàm `Optional.of(null)`, cái gì sẽ xảy ra?**
- **Mục đích:** Khác biệt giữa `.of` và `.ofNullable`.
- **Giải thích / Trả lời:** Lệnh đó sẽ ném ra `NullPointerException` (NPE) NGAY LẬP TỨC tại dòng khởi tạo. Hàm `.of()` yêu cầu một sự chắc chắn 100% dữ liệu có thật. Nếu nghi ngờ nó có thể null, BẮT BUỘC phải xài `Optional.ofNullable()`.

**5. [Thực Chiến] Trong Java 9, hàm nào được thêm vào để xử lý nhánh else mà không trả về kết quả?**
- **Mục đích:** Nắm vững phiên bản.
- **Giải thích / Trả lời:** Đó là hàm `ifPresentOrElse(Consumer, Runnable)`. Ở Java 8 chỉ có `ifPresent()` nên bạn không bắt được tình huống nó Rỗng thì in ra lỗi. Java 9 bổ sung nhánh thứ 2 (Runnable) để chạy hành động dự phòng.

## 9. Exercises

- **Basic 1:** Hãy viết một hàm `Optional<String> getEmail(int userId)`. Hàm tạo giả 1 tỷ lệ 50-50 trả về email thật hoặc `null`. Hãy bọc kết quả lại bằng `Optional.ofNullable`. 
- **Implementation:** Viết một hàm `main`, gọi cái `getEmail` ở trên. Dùng `.map()` để chuyển chuỗi email thành Mảng Tách (Split) chữ thường (Dùng Method Reference `String::toLowerCase`). Nếu rỗng, dùng `.orElseThrow()` để quăng ra lỗi `IllegalArgumentException`.
- **Debug:** Cố tình khởi tạo một class `Employee` có Field `private Optional<String> phone;`. Viết thử mã Serialization (Dùng `ObjectOutputStream`) lưu Employee xuống file. Nhìn xem IDE có cảnh báo gì không? Chạy thử xem nổ lỗi `NotSerializableException` hay không.

## 10. References & Cross References
- **See Also:** [113-Stream-API.md](113-Stream-API.md), [69-NullPointerException.md](../04-Exceptions/69-NullPointerException.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [Tired of Null Pointer Exceptions? Consider Using Java SE 8's Optional (Oracle)](https://www.oracle.com/technical-resources/articles/java/java8-optional.html).
