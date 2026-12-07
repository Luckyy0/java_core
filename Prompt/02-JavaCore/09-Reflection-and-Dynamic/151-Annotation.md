```yaml
Difficulty: Basic
Prerequisites:
  - OOP cơ bản
  - 146-Reflection (Tùy chọn, để hiểu cơ chế Runtime)
Estimated Reading Time: 20 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường hỏi về bản chất của Annotation là gì)
Production Importance: High (Chữ '@' xuất hiện dày đặc trong mọi framework Java)
Java Version:
  - Java 5
```

# 151 - Tổng quan về Annotation

## 1. Learning Objective (Mục tiêu học tập)
Nếu bạn đã từng dùng Spring Boot, Hibernate, hay đơn giản là code Java Core, bạn chắc chắn đã nhìn thấy những từ bắt đầu bằng dấu `@` như `@Override`, `@Entity`, `@Controller`, `@Autowired`.
Chúng được gọi là **Annotation (Chú thích)**.
Nhưng nếu bạn nghĩ Annotation có khả năng "thực thi lệnh" (ví dụ nghĩ rằng `@Autowired` tự biết đi lấy dữ liệu tiêm vào) thì bạn đã hoàn toàn sai lầm!
Kết thúc bài học, bạn sẽ hiểu thấu bản chất tĩnh của Annotation. Nó chỉ là metadata (siêu dữ liệu). Bạn sẽ phân biệt được 3 tầng xử lý Annotation (Compiler, Build Tool, và Runtime).

## 2. Bản chất của Annotation là gì?

**Định nghĩa:** Annotation là siêu dữ liệu (Metadata - Dữ liệu mô tả về code). Nó cung cấp thông tin về chương trình, nhưng nó **không phải là một phần logic của chương trình đó**.
Nghĩa là: **Bản thân Annotation không thực thi bất cứ một hành động nào!**

Hãy tưởng tượng code của bạn là một thùng hàng.
Bạn dán lên thùng hàng một nhãn dán (Annotation) ghi chữ: **`@DeVo`**.
Nhãn dán đó có tự động bảo vệ được thùng hàng không? Không!
Nhãn dán chỉ mang tính chất cung cấp thông tin. Phải có một người vận chuyển (công cụ xử lý - processor) đọc được nhãn dán đó, anh ta mới ra quyết định bê nhẹ nhàng.
Nếu không có công cụ xử lý, nhãn dán chỉ là đoạn text vô tác dụng.

Trong Java, chữ `@Autowired` đặt trên một biến không tự động tiêm dữ liệu (dependency injection). Nó chỉ nằm đó. Lúc ứng dụng khởi chạy, Spring Boot (công cụ xử lý) sẽ sử dụng Reflection để quét các class. Khi thấy biến nào có gắn `@Autowired`, Spring Boot sẽ lấy dữ liệu phù hợp và tiêm vào đó thông qua Reflection API (ví dụ: `field.set()`).

## 3. Ba nhóm xử lý Annotation

Tùy vào cấu hình vòng đời của Annotation (`@Retention` - học ở bài sau), Annotation sẽ chỉ tồn tại cho tới một giai đoạn nhất định. Có thể chia ra 3 nhóm công cụ xử lý Annotation:

### Nhóm 1: Trình biên dịch (Compiler)
Những Annotation sinh ra chỉ để cung cấp thông tin cho trình biên dịch (`javac`) khi biên dịch mã nguồn.
Ví dụ: **`@Override`**.
Khi Compiler đọc thấy `@Override`, nó sẽ kiểm tra lớp cha xem có phương thức nào khớp tên và tham số không. Nếu lớp cha không có phương thức đó, Compiler sẽ báo lỗi: Lập trình viên đã viết sai tên phương thức, hoặc phương thức không tồn tại ở lớp cha.
*(Sau khi biên dịch xong, Compiler có thể loại bỏ `@Override`. Nó không cần thiết phải tồn tại trong file bytecode .class).*

### Nhóm 2: Các công cụ build và sinh code (Build Tools / Annotation Processors)
Bạn sử dụng thư viện **Lombok** (`@Data`, `@Getter`, `@Setter`).
Bản thân Lombok không chạy ở lúc ứng dụng đang chạy (Runtime). Lombok hoạt động ở giai đoạn biên dịch (Compilation). Khi bạn biên dịch, Annotation Processor của Lombok phát hiện `@Getter` được gắn trên class. Nó tự động sinh ra mã nguồn các phương thức getter và chèn thẳng vào file `.class`. Khi ứng dụng chạy ở Runtime, các Annotation này thường không còn tồn tại nữa.

### Nhóm 3: Các Framework xử lý ở Runtime (Runtime Reflection)
Đây là nhóm phổ biến nhất trong các Framework: Annotation không bị xóa bởi Compiler, mà được giữ lại trong bytecode của file `.class`. Lúc ứng dụng đang chạy, các Framework (như Spring, Hibernate) sẽ dùng Reflection API để quét các Annotation này.
Ví dụ: `@Entity` của Hibernate; `@Controller`, `@RequestMapping("/api")` của Spring Web. Framework tìm kiếm các Annotation này thông qua Reflection để khởi tạo Bean, ánh xạ endpoint của API, hoặc định nghĩa các bảng trong cơ sở dữ liệu.

## 4. Time & Space Complexity
- Việc sử dụng Annotation hầu như không tốn thêm không gian lưu trữ (Space Complexity: O(1)). Tốc độ quét Annotation khi ứng dụng khởi chạy có thể chậm hơn một chút do phải sử dụng Reflection để tìm kiếm các class và phương thức được đánh dấu (chẳng hạn Spring tốn thời gian quét `@Controller` khi khởi động server). Tuy nhiên, sau khi quét xong, các Framework thường lưu kết quả vào bộ đệm (cache), nên khi chạy thực tế ở Runtime (ví dụ khi gọi API), tốc độ xử lý là O(1) nhờ truy xuất từ cache, không gây ảnh hưởng lớn đến hiệu năng.

## 5. Interview Questions

**1. [Khái niệm] Khi một lập trình viên nói rằng: "Annotation `@Transactional` rất mạnh, nó tự động mở transaction, và tự động rollback khi gặp ngoại lệ!" Hãy giải thích bản chất hoạt động của Annotation này.**
- **Mục đích:** Xóa bỏ tư duy "Annotation tự thực thi logic".
- **Giải thích / Trả lời:** Annotation `@Transactional` bản thân nó không làm gì cả! Kẻ thực sự xử lý transaction là Spring AOP (Aspect-Oriented Programming). Spring quét các class, tìm phương thức được đánh dấu `@Transactional`. Sau đó, Spring sử dụng Dynamic Proxy để bọc một lớp áo quanh phương thức đó. Lớp proxy này sẽ tự động gọi lệnh mở transaction trước khi thực thi phương thức, và thực hiện commit hoặc rollback dựa trên kết quả trả về. Annotation chỉ là dấu hiệu để Spring biết cần phải áp dụng Proxy vào đâu.

**2. [Mã nguồn] Khi bạn sử dụng Annotation `@Deprecated` trên một phương thức, điều gì sẽ xảy ra? Annotation này thuộc nhóm xử lý nào trong 3 nhóm đã học?**
- **Mục đích:** Hiểu về các Annotation có sẵn (built-in) của Java.
- **Giải thích / Trả lời:** `@Deprecated` thuộc nhóm 1: Trình biên dịch (Compiler) xử lý.
Khi Compiler quét thấy bạn đang gọi đến một phương thức hoặc class được đánh dấu `@Deprecated` (đã lỗi thời và có thể bị xóa trong tương lai), Compiler sẽ không báo lỗi ngăn chặn biên dịch (Error), mà chỉ đưa ra cảnh báo (Compiler Warning). Các IDE như IntelliJ sẽ dựa vào thông tin này để gạch ngang tên phương thức, giúp lập trình viên nhận biết phương thức này không nên được sử dụng nữa.

## 6. Exercises

- **Thực hành với `@Deprecated`:**
  1. Tạo ra một class `HackerCode`. Viết một phương thức `public void runSuperFast()`. Gắn Annotation `@Deprecated` lên trên phương thức đó.
  2. Tại hàm `main`, khởi tạo đối tượng và gọi phương thức: `HackerCode hc = new HackerCode(); hc.runSuperFast();`. Bạn sẽ thấy IDE gạch ngang lời gọi hàm. Tuy có cảnh báo khi biên dịch (Warning), nhưng khi chạy ứng dụng (Runtime), phương thức vẫn thực thi và in ra kết quả bình thường.

## 7. References & Cross References
- **See Also:** [152-Built-in-Annotations.md](152-Built-in-Annotations.md), [153-Custom-Annotations.md](153-Custom-Annotations.md).
- **Prerequisites:** OOP [38-Inheritance.md](../03-OOP/35-Inheritance.md) để hiểu về ghi đè phương thức (Override).
- **Official Documentation:** [Annotations (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/java/annotations/index.html).
