```yaml
Difficulty: Medium
Prerequisites:
  - Hiểu toàn bộ Phase 9
Estimated Reading Time: 25 min
Estimated Practice Time: 10 min
Interview Frequency: High (Các câu hỏi về Tối ưu hóa hệ thống / Review code)
Production Importance: High (Tránh lỗi hệ thống do lạm dụng Reflection)
Java Version:
  - Mọi phiên bản
  - Java 7+ (`MethodHandles`)
```

# 162 - Reflection Best Practices (Các thực hành tốt nhất với Reflection)

## 1. Learning Objective (Mục tiêu học tập)
Reflection là một công cụ mạnh mẽ. Nó là nền tảng cho nhiều framework lớn (như Spring Framework) nhưng nếu bị lạm dụng trong code nghiệp vụ (business logic), nó có thể làm suy giảm nghiêm trọng hiệu năng và độ ổn định của hệ thống.
Bài học cuối cùng của Phase 9 này sẽ tổng hợp lại những **nguyên tắc quan trọng** khi bạn sử dụng Reflection.
Kết thúc bài học, bạn sẽ biết khi nào không nên dùng Reflection, cách sử dụng bộ nhớ đệm (cache) để tối ưu hiệu năng, xử lý ngoại lệ an toàn, và làm quen với API hiện đại, hiệu quả hơn mang tên `MethodHandles`.

## 2. Nguyên tắc 1: Không dùng Reflection cho Business Logic

**Quy tắc quan trọng:** Tuyệt đối không sử dụng Reflection để xử lý nghiệp vụ (Business Logic) ở tầng dịch vụ (Service Layer) hay tầng xử lý thuật toán.

- **Sai lầm phổ biến:** Bạn nhận tên của thuộc tính dưới dạng chuỗi (String) từ request. Thay vì viết các câu lệnh kiểm tra thông thường như `if (name.equals("age")) obj.setAge(...)`, bạn lại dùng Reflection để gọi phương thức: `clazz.getDeclaredMethod("set" + name).invoke()`.
- **Hậu quả:** Làm mất khả năng kiểm tra kiểu ở thời điểm biên dịch (compile-time) và dễ dẫn đến lỗi runtime nếu sai tên phương thức. Ngoài ra, việc này làm giảm hiệu năng đáng kể (tốn gấp 10 tới 50 lần thời gian) do JVM không thể tối ưu hóa JIT (Just-In-Time compiler) cho các lời gọi hàm động.
- **Lời khuyên:** Reflection chỉ nên được sử dụng ở tầng hạ tầng (infrastructure), chẳng hạn như khi xây dựng framework, nạp cấu hình khởi động (bootstrapping), hoặc viết thư viện ORM, JSON. Trong mã ứng dụng thông thường, hãy sử dụng các lời gọi hàm trực tiếp.

## 3. Nguyên tắc 2: Cache siêu dữ liệu (Cache Metadata)

Việc gọi `getMethod("name")` hoặc `getDeclaredField("name")` rất tốn kém vì nó cần quét toàn bộ cấu trúc của class. Nếu được thực hiện trong một vòng lặp, nó sẽ làm chậm ứng dụng đáng kể.
**Bắt buộc phải lưu trữ đệm (cache) khi sử dụng Reflection:**

```java
// Code minh họa việc cache metadata
public class JsonMapper {
    // 1. Sử dụng Map tĩnh để cache danh sách Method
    private static final Map<Class<?>, Method[]> CACHE = new ConcurrentHashMap<>();

    public static Method[] getMethods(Class<?> clazz) {
        // 2. Độ phức tạp O(1). Lấy từ cache nếu có, nếu chưa thì gọi getDeclaredMethods() 1 lần.
        return CACHE.computeIfAbsent(clazz, c -> c.getDeclaredMethods());
    }
}
```
Các framework lớn như Spring hay Hibernate đều sử dụng cơ chế lưu trữ đệm (cache) cho metadata như các class, phương thức hoặc thuộc tính ngay từ khi khởi động ứng dụng để tối ưu thời gian phản hồi.

## 4. Nguyên tắc 3: Xử lý đúng ngoại lệ (Exception Handling)

Hàm `invoke()` sẽ bọc bất kỳ ngoại lệ nào sinh ra từ phương thức đích vào trong **`InvocationTargetException`**.
Việc chỉ gọi `catch (InvocationTargetException e) { e.printStackTrace(); }` là một thói quen xấu vì nó che giấu nguyên nhân thực sự gây ra lỗi.

**Cách xử lý đúng chuẩn:**
```java
catch (InvocationTargetException e) {
    // Truy xuất và ném lại nguyên nhân thực sự (ví dụ: SQLException, NullPointerException...)
    throw new RuntimeException("Lỗi khi thực thi phương thức qua Reflection:", e.getCause());
}
```

## 5. Lựa chọn hiện đại hơn (`MethodHandles` - Java 7+)

API `java.lang.reflect.Method` đã khá cũ.
Từ Java 7, ngôn ngữ đã bổ sung package **`java.lang.invoke.MethodHandles`**. API này có hiệu năng tốt hơn và hỗ trợ an toàn kiểu (type-safe) cao hơn so với Reflection truyền thống.

```java
// Sử dụng MethodHandles thay vì Method.invoke thông thường:
MethodHandles.Lookup lookup = MethodHandles.lookup();

// Xác định kiểu chữ ký phương thức (ví dụ trả về String, tham số int)
MethodType type = MethodType.methodType(String.class, int.class); 
MethodHandle mh = lookup.findVirtual(User.class, "chuyenDoi", type);

// Thực thi phương thức. JVM có thể tối ưu hiệu năng lời gọi này tương đương với code trực tiếp.
String result = (String) mh.invokeExact(obj, 100); 
```
*Lưu ý: Dù `MethodHandle` tối ưu tốt hơn `Method` cũ, cú pháp của nó lại phức tạp hơn. Reflection thông thường vẫn được sử dụng phổ biến khi cần triển khai đơn giản, trong khi `MethodHandles` thích hợp cho các framework hoặc những nơi ưu tiên khắt khe về tốc độ thực thi.*

## 6. Time & Space Complexity
- Độ phức tạp thời gian khi khởi tạo và gọi qua API `invoke()`: Chậm hơn lời gọi hàm trực tiếp từ 2 đến 10 lần. Sử dụng `setAccessible(true)` cũng tốn thêm tài nguyên để kiểm tra quyền truy cập. Ngay cả khi đã lưu đệm (cache) (truy xuất O(1)), nó vẫn gặp hiện tượng suy giảm hiệu suất nhẹ do quá trình bọc/mở kiểu (boxing/unboxing) biến nguyên thủy vào mảng đối tượng (`Object[]`).
- Lời khuyên chung: Hãy đánh giá kỹ sự ảnh hưởng hiệu năng và ưu tiên cấu trúc code minh bạch trước khi quyết định dùng Reflection.

## 7. Interview Questions

**1. Các framework đều sử dụng Reflection, nhưng điều đó làm giảm hiệu năng khởi động. Có cách nào để một framework tránh sử dụng Reflection không?**
- **Mục đích:** Đánh giá sự hiểu biết của kỹ sư về các xu hướng kiến trúc framework hiện đại và khái niệm Compile-time code generation.
- **Trả lời:** Các framework truyền thống như Spring phụ thuộc mạnh vào Reflection ở thời điểm runtime. Tuy nhiên, xu hướng các framework hiện đại (như **Quarkus** hoặc **Micronaut**) đang dần loại bỏ Reflection ở thời điểm runtime. Thay vào đó, chúng sử dụng Annotation Processing (JSR 269) để sinh mã nguồn (code generation) từ bước biên dịch (build time). Cách tiếp cận này giúp giảm đáng kể thời gian khởi động ứng dụng và tối ưu hóa bộ nhớ, đồng thời tương thích rất tốt với việc biên dịch ứng dụng thành Native Image thông qua GraalVM (vì native image khó xử lý Reflection tĩnh).

**2. So với API Reflection thông thường, MethodHandles có bỏ qua được các quy tắc kiểm soát truy cập (Access Control - ví dụ như private field/method) thông qua `setAccessible(true)` một cách tự do không?**
- **Mục đích:** Đánh giá hiểu biết sâu về cơ chế bảo mật của `MethodHandles` so với API Reflection cũ.
- **Trả lời:** Không. `MethodHandles` tuân thủ các quy tắc bảo mật của máy ảo Java (JVM) một cách nghiêm ngặt. Khi bạn gọi `MethodHandles.lookup()`, quyền truy cập được cấp dựa trên ngữ cảnh của lớp gọi lời hàm đó. Nó chỉ có thể thao tác với những phương thức mà lớp gọi có quyền truy cập thông thường (public của lớp khác, hoặc private của chính lớp đó). Để vượt qua được kiểm soát truy cập như `setAccessible(true)` của Reflection, bạn vẫn phải dùng API Reflection truyền thống để mở quyền trước, sau đó mới dùng hàm `unreflect` để chuyển đổi đối tượng `Method` đó sang thành `MethodHandle`.

## 8. Exercises

- **Bài tập tốt nghiệp Phase 9: Viết một hệ thống Dependency Injection (IoC) mini bằng Reflection.**
  1. Tạo một Annotation tùy chỉnh có tên là `@Inject` và thiết lập sử dụng cho thuộc tính (Field).
  2. Tạo lớp `IoCContainer`. Viết phương thức `public static void injectDependencies(Object bean)`. Sử dụng `.getDeclaredFields()` để quét các trường của đối tượng được truyền vào.
  3. Duyệt qua các trường, nếu tìm thấy trường nào có đánh dấu `@Inject`, gọi `setAccessible(true)` để có quyền truy cập vào trường private.
  4. Dùng `field.getType()` để lấy kiểu của trường, sau đó tạo một đối tượng mới bằng cách sử dụng phương thức khởi tạo mặc định (ví dụ `getConstructor().newInstance()`).
  5. Sử dụng hàm `.set()` của `Field` để gán đối tượng vừa khởi tạo vào thuộc tính của `bean`.
  6. Kiểm thử: Tạo một lớp `AccountController` chứa một trường `AccountService` được đánh dấu bằng `@Inject`. Khởi tạo `AccountController`, gọi `IoCContainer.injectDependencies(controller)`, sau đó kiểm tra xem `AccountService` đã được tự động tiêm (inject) thành công hay chưa. Bài tập này giúp bạn hiểu rõ cơ chế đằng sau một phần nhỏ của Spring Framework.

## 9. References & Cross References
- **See Also:** [161-Modules-and-Reflection.md](161-Modules-and-Reflection.md).
- **Prerequisites:** [151-Annotation.md](151-Annotation.md), [148-Field-API.md](148-Field-API.md).
- **Official Documentation:** [MethodHandles (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/MethodHandles.html).
