```yaml
Difficulty: Medium
Prerequisites:
  - OOP Cơ bản (Encapsulation, Class, Object)
  - Kiến trúc JVM cơ bản (Bài 08, 09)
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Bắt buộc với Mid/Senior, đặc biệt khi dùng Spring/Hibernate)
Production Importance: Extreme (99% Framework của Java hoạt động dựa trên cơ chế này)
Java Version:
  - Java 1.1
```

# 146 - Tổng quan về Reflection trong Java (Reflection Overview)

## 1. Mục tiêu học tập (Learning Objective)
Bạn định nghĩa một biến `private String password;` trong class `User`. Theo tính đóng gói (Encapsulation) của lập trình hướng đối tượng (OOP), các thành phần bên ngoài không thể truy cập hoặc thay đổi biến này trực tiếp.
Tuy nhiên, trong thực tế, Spring Framework có thể tự động gán dữ liệu vào biến `password` mà không cần hàm setter. Tương tự, Jackson (thư viện JSON) cũng có thể đọc các biến private để thực hiện tuần tự hóa (serialization). Cơ chế đằng sau khả năng này chính là **Reflection**.
Kết thúc bài học, bạn sẽ hiểu bản chất cốt lõi của Reflection (Introspection) trong Java, lý do tại sao nó là nền tảng của nhiều framework phổ biến, và những đánh đổi về hiệu năng khi sử dụng tính năng này.

## 2. Reflection là gì?

**Theo định nghĩa chuẩn:** Reflection là một API trong Java cho phép chương trình tự kiểm tra (examine) và chỉnh sửa (modify) cấu trúc cũng như hành vi của nó tại thời điểm chạy (runtime).

Ở giai đoạn biên dịch (compile-time): Khi bạn khởi tạo một đối tượng như `new User()`, trình biên dịch (compiler) đã xác định rõ `User` là lớp nào và có những phương thức gì.
Tuy nhiên, nếu bạn cần gọi một phương thức dựa trên một chuỗi văn bản (ví dụ: tên phương thức `"xuatBaoCao"` được truyền vào từ cấu hình hoặc người dùng), JVM cần một cơ chế để xác định và thực thi phương thức đó một cách động.

**Giải pháp Reflection:**
Reflection cung cấp khả năng để JVM phân tích một đối tượng bất kỳ tại thời điểm chạy. Nó cho phép trích xuất các thông tin cấu trúc của đối tượng:
- Tên và kiểu của lớp.
- Danh sách các thuộc tính (kể cả private hay public).
- Danh sách các phương thức và tham số tương ứng.
Sau khi phân tích, Reflection cho phép bạn **thao tác trực tiếp với đối tượng đó** (đọc/ghi thuộc tính private, gọi phương thức, hoặc khởi tạo đối tượng mới) mà không cần biết cấu trúc của nó tại thời điểm biên dịch.

## 3. Nền tảng của Reflection (Lớp java.lang.Class)

Điểm bắt đầu để sử dụng Reflection là lớp **`java.lang.Class`**.
Mỗi khi JVM nạp (load) một tệp `.class` vào bộ nhớ, nó sẽ tự động tạo ra một đối tượng kiểu `Class` để đại diện cho cấu trúc của lớp đó.
Thông qua đối tượng `Class` này, bạn có thể truy xuất toàn bộ thông tin meta (metadata) của đối tượng.

*Ví dụ cơ bản về sử dụng Reflection:*
```java
// Lấy đối tượng Class đại diện cho User:
Class<?> clazz = User.class;

// Truy xuất thông tin của lớp:
System.out.println("Tên lớp: " + clazz.getName());
System.out.println("Tên đơn giản: " + clazz.getSimpleName());
System.out.println("Đây là Interface hay Class? " + clazz.isInterface());
```
*(Chi tiết về API sẽ được đề cập ở các bài tiếp theo: Class, Field, Method, Constructor)*.

## 4. Bỏ qua tính đóng gói (Bypass Encapsulation)

Một tính năng đáng chú ý của Reflection là khả năng **bỏ qua cơ chế kiểm soát truy cập của OOP**, cho phép thao tác với cả các thành viên `private` hoặc `protected`.

```java
public class Vault {
    private int secretCode = 9999; // Thuộc tính private
}
```

```java
// Mã nguồn sử dụng Reflection để can thiệp vào thuộc tính private
Vault myVault = new Vault();
Class<?> clazz = myVault.getClass();

// 1. Chỉ định thuộc tính private
Field secretField = clazz.getDeclaredField("secretCode");

// 2. Bỏ qua kiểm tra truy cập
secretField.setAccessible(true); 

// 3. Thao tác: Lấy hoặc thay đổi giá trị (đổi mã thành 1234)
secretField.set(myVault, 1234); 
```
Phương thức **`setAccessible(true)`** chỉ thị cho JVM bỏ qua việc kiểm tra quyền truy cập (access control checks) đối với thành phần này, qua đó cho phép thao tác trực tiếp với các biến bị ẩn bởi tính đóng gói.

## 5. Ứng dụng thực tế của Reflection

Mặc dù lập trình viên ứng dụng ít khi cần truy cập trực tiếp vào biến private, Reflection lại là cốt lõi trong việc xây dựng các thư viện và framework động.

- **Dependency Injection (Spring IoC, Guice):** Khi bạn gắn annotation `@Autowired` vào một thuộc tính private, Spring sử dụng Reflection để phân tích đối tượng, thay đổi quyền truy cập và tự động tiêm (inject) instance tương ứng vào thuộc tính đó.
- **ORM - Database Mapping (Hibernate, JPA):** Hibernate truy xuất dữ liệu từ cơ sở dữ liệu và sử dụng Reflection để gán dữ liệu vào các thuộc tính của class `Entity` (ngay cả khi không có hàm setter).
- **JSON Serialization (Jackson, Gson):** Các thư viện này tự động quét qua cấu trúc của lớp bằng Reflection để chuyển đổi đối tượng sang định dạng JSON mà không cần lập trình viên phải gọi thủ công từng phương thức getter.
- **Unit Testing (JUnit, Mockito):** Các framework kiểm thử sử dụng Reflection để tìm và thực thi tự động các phương thức có annotation `@Test`, hoặc inject các đối tượng mock vào các thuộc tính private.

## 6. Đánh đổi về mặt hiệu năng (Performance Cost)

Sử dụng Reflection mang lại sự linh hoạt nhưng đi kèm với chi phí về mặt hiệu năng.

- **Thời gian thực thi (Time Complexity):** 
  - Gọi phương thức thông thường được JVM (và JIT Compiler) tối ưu hóa rất tốt ở mức mã máy.
  - Gọi phương thức thông qua Reflection chậm hơn đáng kể (thường tốn kém hơn 5 đến 10 lần). Nguyên nhân là do JVM phải thực hiện tìm kiếm chuỗi (tên phương thức), kiểm tra quyền truy cập (security checks), và kiểm tra, ép kiểu tham số tại thời điểm chạy (type checking & casting) trước khi có thể thực thi.
- **Tiêu thụ bộ nhớ (Space Complexity):** Khi sử dụng Reflection, JVM phải sinh ra và lưu trữ nhiều đối tượng cấu trúc như mảng `Method[]`, `Field[]`, làm tăng việc sử dụng bộ nhớ Heap và tạo gánh nặng thêm cho quá trình dọn rác (Garbage Collection).

## 7. Câu hỏi phỏng vấn thường gặp (Interview Questions)

**1. [Kiến trúc] Trong lập trình Hướng đối tượng (OOP), tính Đóng gói (Encapsulation) là một nguyên tắc quan trọng. Tại sao Java lại cho phép Reflection sử dụng lệnh `setAccessible(true)` để vượt qua nguyên tắc này?**
- **Mục đích:** Đánh giá tư duy thiết kế hệ thống (Trade-off).
- **Giải thích / Trả lời:** OOP giúp bảo vệ luồng logic nghiệp vụ (business logic) để tránh những thao tác sai lầm lên dữ liệu. Tuy nhiên, ở tầng framework và thư viện (System/Framework level), các nhà phát triển cần một cơ chế linh hoạt để thao tác trên đối tượng một cách tổng quát. Nếu không có `setAccessible(true)`, các framework như Spring hay Hibernate sẽ phải yêu cầu lập trình viên viết các phương thức getter/setter public cho mọi thuộc tính. Điều này dẫn đến lượng lớn mã boilerplate, phá vỡ tính nguyên bản của domain model. Vì vậy, Java cung cấp cơ chế này như một sự đánh đổi (trade-off) để hỗ trợ framework, nhưng cũng yêu cầu lập trình viên ứng dụng hạn chế lạm dụng. (Lưu ý: Từ Java 9 với Module System, cơ chế này đã bị giới hạn chặt chẽ hơn thông qua tính năng đóng gói module, yêu cầu phải được cấp quyền rõ ràng mới có thể truy cập qua Reflection).

**2. [Mã nguồn] Trong API Reflection, sự khác biệt giữa `getDeclaredField` và `getField` là gì?**
- **Mục đích:** Kiểm tra kiến thức về các phương thức cơ bản của Reflection.
- **Giải thích / Trả lời:** 
  - `getField("name")`: Chỉ tìm các thuộc tính có từ khóa **`public`**. Phương thức này có khả năng quét và tìm kiếm ở cả các lớp cha (kế thừa).
  - `getDeclaredField("name")`: Tìm tất cả các thuộc tính (`private`, `protected`, `public`, `default`). Tuy nhiên, phương thức này **chỉ tìm trong lớp hiện tại** (lớp khai báo trực tiếp) mà không tìm ở các lớp cha.
  Việc sử dụng `getDeclaredField` để lấy thuộc tính kế thừa từ lớp cha sẽ dẫn đến lỗi (ném ra ngoại lệ `NoSuchFieldException`).

**3. [Thực chiến] Trong một ứng dụng xử lý vòng lặp với tần suất cao (ví dụ xử lý 1000 request/giây), một lập trình viên sử dụng Reflection (`.getMethod("name").invoke()`) để kiểm tra hoặc ánh xạ dữ liệu Enum từ request. Bạn sẽ đưa ra nhận xét gì trong quá trình review code?**
- **Mục đích:** Kiểm tra tư duy tối ưu hóa hiệu năng ứng dụng.
- **Giải thích / Trả lời:** Việc sử dụng Reflection bên trong các đoạn code xử lý luồng nghiệp vụ cốt lõi hoặc vòng lặp có tần suất gọi cao là một thiết kế tồi. Gọi phương thức qua `.getMethod().invoke()` tiêu tốn nhiều tài nguyên hơn rất nhiều (có thể gấp 5-20 lần) so với việc gọi trực tiếp bằng `Enum.valueOf(text)` hoặc thao tác hướng đối tượng thông thường. Reflection chỉ nên được sử dụng ở tầng cấu hình hệ thống, quá trình khởi động ứng dụng (bootstrapping), hoặc các thư viện nền tảng, thay vì dùng cho các đoạn code đòi hỏi xử lý nhanh (performance-critical). Đoạn code này cần được refactor lại bằng cách gọi thẳng phương thức hoặc sử dụng cấu trúc `Map` để tra cứu hiệu quả.

## 8. Bài tập thực hành (Exercises)

- **Bài tập 1: Truy cập thuộc tính private thông qua Reflection:**
  1. Thiết kế một class `KhoBau` chứa 1 thuộc tính `private String matMa = "VoCuc123"`. Không định nghĩa phương thức getter nào cho thuộc tính này.
  2. Tại hàm `main` của một lớp khác, khởi tạo một đối tượng: `KhoBau r = new KhoBau()`. Hãy sử dụng Reflection để lấy đối tượng `Class` tương ứng, sau đó sử dụng phương thức `getDeclaredField` để tham chiếu đến biến `matMa`. Thiết lập cờ `setAccessible(true)` để vượt qua giới hạn đóng gói.
  3. Đọc giá trị của biến `matMa` từ đối tượng `r` và in kết quả ra màn hình console để kiểm chứng.

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [151-Annotation.md](151-Annotation.md).
- **Prerequisites:** [08-Bytecode.md](../01-Java-Foundation/05-Bytecode.md), [34-OOP-Concepts.md](../03-OOP/31-OOP-Concepts.md).
- **Official Documentation:** [The Reflection API (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/reflect/index.html).
