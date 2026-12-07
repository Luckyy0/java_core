```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
  - 148-Field-API
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: High (Cực kỳ hay hỏi về lỗi InvocationTargetException)
Production Importance: High (Thành phần cốt lõi của Spring AOP, Controller Mapping và Testing)
Java Version:
  - Java 1.1
```

# 149 - Method API

## 1. Mục tiêu học tập (Learning Objective)

Nếu `Field` dùng để truy xuất và cập nhật dữ liệu, thì **`java.lang.reflect.Method`** là công cụ để gọi thực thi các phương thức của đối tượng một cách động.
Spring Boot làm sao biết được khi một HTTP request gửi đến URL `/home`, nó phải chạy chính xác phương thức `showHomePage()` trong `HomeController`? Chính `Method.invoke()` đã thực hiện điều đó.
Kết thúc bài học, bạn sẽ biết cách tìm kiếm chính xác một phương thức dựa vào danh sách tham số (để xử lý Overloading), gọi các phương thức private, và xử lý ngoại lệ đặc thù của Reflection là `InvocationTargetException`.

## 2. Truy xuất phương thức (Getting Methods)

Giống như lớp `Field`, chúng ta có 2 phương pháp chính để lấy thông tin về phương thức:
1. `getMethods()`: Trả về toàn bộ các phương thức **`public`** (bao gồm cả các phương thức kế thừa từ lớp cha và lớp `Object` như `wait()`, `notify()`).
2. `getDeclaredMethods()`: Trả về toàn bộ các phương thức (kể cả private, protected, default) được khai báo trực tiếp trong lớp hiện tại (không bao gồm các phương thức kế thừa).

**Lưu ý với Overloading (Nạp chồng phương thức):**
Một lớp có thể có nhiều phương thức cùng tên nhưng khác danh sách tham số. Nếu bạn chỉ gọi `getDeclaredMethod("tenPhuongThuc")`, JVM sẽ báo lỗi vì không biết chính xác bạn muốn gọi phương thức nào.
Bạn bắt buộc phải cung cấp chính xác kiểu dữ liệu của các tham số:

```java
Class<?> clazz = Calculator.class;

// 1. Tìm phương thức tính tổng không có tham số:
Method m1 = clazz.getDeclaredMethod("tinhTong"); 

// 2. Tìm phương thức tính tổng có 2 tham số kiểu int: (Lưu ý sử dụng int.class)
Method m2 = clazz.getDeclaredMethod("tinhTong", int.class, int.class);

// 3. Tìm phương thức tính tổng có 1 tham số kiểu String:
Method m3 = clazz.getDeclaredMethod("tinhTong", String.class);
```

## 3. Phân tích siêu dữ liệu của phương thức (Inspecting Method Metadata)

Từ đối tượng `Method`, bạn có thể lấy được các thông tin chi tiết về phương thức đó:

```java
Method m = clazz.getDeclaredMethod("xuLyString", String.class);

System.out.println("Tên phương thức: " + m.getName());
System.out.println("Kiểu trả về (Return Type): " + m.getReturnType().getSimpleName());

// Lấy danh sách các kiểu tham số đầu vào (Parameter Types)
Class<?>[] pTypes = m.getParameterTypes();
System.out.println("Số lượng tham số: " + pTypes.length);

// Lấy danh sách các ngoại lệ có thể ném ra (Throws Exception)
Class<?>[] eTypes = m.getExceptionTypes();
```

## 4. Thực thi phương thức (Invoke)

Để thực thi một phương thức thông qua Reflection, chúng ta sử dụng phương thức **`invoke()`**.
*Lưu ý: Đối tượng `Method` chỉ là thông tin cấu trúc mô tả phương thức (không gắn với một instance cụ thể). Do đó, khi gọi `invoke()`, bạn cần truyền vào đối tượng (instance) chứa phương thức đó để thực thi.*

```java
// Lớp mục tiêu:
public class TargetClass {
    private String processData(String input) {
        return "Đã xử lý: " + input;
    }
}
```

```java
// Mã Reflection:
TargetClass instance = new TargetClass();
Method method = TargetClass.class.getDeclaredMethod("processData", String.class);

// 1. Cấp quyền truy cập cho phương thức private (Quan trọng)
method.setAccessible(true); 

// 2. Thực thi phương thức
// Tham số 1: Đối tượng để thực thi phương thức (instance).
// Tham số 2...N: Danh sách các đối số truyền vào phương thức.
Object result = method.invoke(instance, "Dữ liệu test");

// Kết quả trả về của Method.invoke() luôn là kiểu Object, do đó cần ép kiểu
System.out.println((String) result); 
// Output: Đã xử lý: Dữ liệu test
```

*(Nếu phương thức là static: Bạn không cần truyền instance cụ thể, chỉ cần truyền `null` vào tham số đầu tiên `invoke(null, args)`).*

## 5. Xử lý InvocationTargetException

**Đây là một ngoại lệ phổ biến và quan trọng khi làm việc với Method API.**
Giả sử phương thức được gọi qua Reflection phát sinh lỗi (ví dụ chia cho 0, ném ra `ArithmeticException`). 
Trong môi trường thực tế, nếu gọi mã Java thông thường, lỗi sẽ được ném ra trực tiếp.

Tuy nhiên, khi bạn thực thi mã qua Reflection, ngoại lệ không được ném ra trực tiếp. Thay vào đó, phương thức `invoke()` sẽ bắt lấy ngoại lệ gốc và bọc nó trong một ngoại lệ mới mang tên **`InvocationTargetException`**.
Lập trình viên khi gặp lỗi này cần trích xuất nguyên nhân gốc để debug chính xác.

```java
try {
    method.invoke(obj, args);
} catch (InvocationTargetException e) {
    // Lấy ngoại lệ gốc thực sự gây ra lỗi
    Throwable realException = e.getCause(); 
    // realException chính là ArithmeticException (Lỗi gốc)!
    System.out.println("Lỗi thực sự là: " + realException.getMessage());
}
```

## 6. Time & Space Complexity

- Việc gọi phương thức qua `.invoke()` có chi phí hiệu năng cao hơn việc gọi phương thức thông thường (thường chậm hơn từ 5 đến 10 lần). Nguyên nhân do JVM phải thực hiện kiểm tra quyền truy cập, ép kiểu động (boxing/unboxing đối với kiểu nguyên thủy) và tạo mảng `Object[]` để chứa các tham số (VarArgs). Về mặt không gian bộ nhớ (Space), các thao tác này tạo ra nhiều đối tượng tạm, làm tăng chi phí thu gom rác (Garbage Collection).

## 7. Interview Questions

**1. [Kiến trúc] Spring MVC DispatcherServlet sử dụng API nào của Java để gọi đến các phương thức Controller (ví dụ các phương thức đánh dấu `@GetMapping`) khi nhận được request từ trình duyệt?**
- **Mục đích:** Đánh giá hiểu biết về cơ chế hoạt động bên dưới của Spring MVC.
- **Giải thích / Trả lời:** Cơ chế cốt lõi chính là Reflection với phương thức `.invoke()`. Khi ứng dụng khởi động, Spring quét các phương thức có annotation `@GetMapping` và tạo ra một bảng ánh xạ (Mapping) từ URL đến đối tượng `Method` tương ứng. Khi một request HTTP đến (ví dụ URL "/api/login"), Spring sẽ tìm trong bảng ánh xạ để lấy ra `Method` tương ứng và thực thi nó thông qua câu lệnh: `handlerMethod.invoke(controllerInstance, requestData)`.

**2. [Mã nguồn] Khi sử dụng `getDeclaredMethod(name, Class<?>... parameterTypes)`, làm sao để truyền đúng kiểu tham số nguyên thủy (primitive type) như `int` mà không bị nhầm lẫn với kiểu đối tượng `Integer`, dẫn đến lỗi `NoSuchMethodException`?**
- **Mục đích:** Kiểm tra kinh nghiệm xử lý lỗi truyền tham số trong Reflection.
- **Giải thích / Trả lời:** Java Reflection phân biệt rất rõ ràng giữa kiểu nguyên thủy và kiểu tham chiếu (wrapper class). Nếu phương thức được khai báo là `public void set(int x)`, bạn bắt buộc phải truyền `int.class` vào `getDeclaredMethod("set", int.class)`. Nếu bạn truyền nhầm `Integer.class`, JVM sẽ ném ra `NoSuchMethodException` vì không tìm thấy phương thức nào khớp chính xác với kiểu `Integer`.

**3. [Thực chiến] Khi tôi sử dụng `.invoke(obj)` để gọi một phương thức có kiểu trả về là `void`, giá trị trả về của `invoke` sẽ là gì?**
- **Mục đích:** Đánh giá hiểu biết về kết quả trả về của Method API với hàm void.
- **Giải thích / Trả lời:** Phương thức `invoke()` luôn có kiểu trả về là `Object`. Khi gọi một phương thức có kiểu trả về gốc là `void`, `invoke()` sẽ trả về giá trị `null`. Nó sẽ không ném ra ngoại lệ liên quan đến kiểu trả về.

## 8. Exercises

- **Thực thi phương thức private (Bypass Access Control):**
  1. Tạo một lớp `Banking` có phương thức private: `private void transferMoney(String accountName, double amount)`. (Bên trong in ra thông báo giao dịch).
  2. Sử dụng `Class.getDeclaredMethod()` để lấy phương thức này. Truyền đúng các kiểu tham số `String.class` và `double.class`.
  3. Cấp quyền truy cập bằng `setAccessible(true)`. Khởi tạo đối tượng `Banking` và gọi phương thức bằng `invoke()`, sau đó kiểm tra kết quả in ra màn hình.
  4. Cố tình thay đổi kiểu tham số truyền vào (ví dụ truyền chuỗi thay cho số lượng) hoặc gây lỗi bên trong phương thức để quan sát và bắt ngoại lệ `InvocationTargetException`, sau đó lấy ra thông báo lỗi gốc bằng `getCause()`.

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [148-Field-API.md](148-Field-API.md).
- **Prerequisites:** [09-ClassLoader.md](../01-Java-Foundation/06-ClassLoader.md).
- **Official Documentation:** [Method API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Method.html).
