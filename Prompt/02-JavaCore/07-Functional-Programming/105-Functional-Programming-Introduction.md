```yaml
Difficulty: Basic
Prerequisites:
  - 34-OOP-Concepts
  - 46-Anonymous-Classes
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Để kiểm tra tư duy Lập trình)
Production Importance: Extreme (Thay đổi hoàn toàn phong cách code Java từ 2014)
Java Version:
  - Java 8 (Cuộc cách mạng lớn nhất lịch sử Java)
```

# 105 - Nhập Môn Lập Trình Hàm (Functional Programming Introduction) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước năm 2014, Java là một ngôn ngữ "Thuần Hướng Đối Tượng" (Pure OOP) tới mức cực đoan. Mọi thứ, dù là một hành động nhỏ nhất, đều phải được bọc bên trong một Class. Lập trình viên phải viết hàng đống code thừa mứa (Boilerplate) chỉ để truyền một "hành vi" từ chỗ này sang chỗ khác.
Sự ra đời của **Java 8 (2014)** đã tạo ra một cơn địa chấn. Nó đưa **Lập trình hàm (Functional Programming - FP)** vào Java, thay đổi vĩnh viễn cách chúng ta viết code.
Kết thúc bài này, bạn sẽ hiểu được sự khác biệt triết học giữa Lập trình Mệnh lệnh (Imperative) và Khai báo (Declarative), hiểu khái niệm "Hàm Công Dân Hạng Nhất" (First-Class Citizen), và tại sao đa lõi CPU lại ép Java phải đi theo con đường này.

## 2. Khái Niệm Cốt Lõi: Hai Trường Phái Tư Duy

Để hiểu FP, bạn phải so sánh nó với thứ mà bạn đang dùng:

### A. Lập trình Mệnh lệnh (Imperative Programming) - Tư duy "HOW"
Đây là cách bạn học Java từ bài 1 đến giờ. Bạn ra lệnh cho máy tính TỪNG BƯỚC MỘT (Làm THẾ NÀO để đạt kết quả).
*Ví dụ:* Lọc ra các số chẵn trong mảng.
```java
List<Integer> evens = new ArrayList<>();
for (int i = 0; i < numbers.size(); i++) {
    Integer n = numbers.get(i);
    if (n % 2 == 0) {
        evens.add(n); // Ra lệnh tạo biến, ra lệnh lặp, ra lệnh if, ra lệnh add
    }
}
```

### B. Lập trình Khai báo (Declarative Programming) - Tư duy "WHAT"
Đây là linh hồn của Lập trình Hàm. Bạn chỉ nói cho máy tính biết BẠN MUỐN KẾT QUẢ LÀ GÌ, còn làm như thế nào là việc của máy tính.
*Ví dụ:* (Dùng Java 8 Stream API).
```java
List<Integer> evens = numbers.stream()
                             .filter(n -> n % 2 == 0) // CHỈ MUỐN: n chia hết cho 2
                             .collect(Collectors.toList());
```

## 3. Ba Trụ Cột Của Functional Programming

Lập trình Hàm không chỉ là cú pháp ngắn gọn, nó là một bộ quy tắc toán học khắt khe:

### 1. Pure Functions (Hàm Thuần Túy)
Một hàm được coi là "Thuần túy" nếu nó thỏa mãn 2 điều kiện:
- **Cùng Đầu Vào, Luôn Ra Cùng Đầu Ra (Deterministic):** Không phụ thuộc vào bất kỳ biến toàn cục, thời gian hệ thống, hay database nào.
- **Không Gây Tác Dụng Phụ (No Side-Effects):** Hàm không được phép sửa đổi bất cứ biến nào bên ngoài, không in ra màn hình, không ghi file, không làm thay đổi trạng thái của hệ thống.
👉 *Lợi ích:* Code có thể chạy đa luồng (Multithreading) một cách an toàn tuyệt đối mà không cần dùng khóa `synchronized` (vì không ai sửa đổi dữ liệu của ai).

### 2. Immutability (Sự Bất Biến)
Trong thế giới FP lý tưởng, biến không bao giờ được phép thay đổi giá trị (Không có khái niệm Update). Nếu bạn muốn thay đổi, bạn phải TẠO RA MỘT BẢN SAO MỚI mang giá trị mới.
(Đó là lý do lớp `String` của Java là Immutable).

### 3. First-Class Functions (Hàm là Công Dân Hạng Nhất)
Trong OOP, Đối tượng (Object) là công dân hạng nhất: Nó có thể gán vào biến, truyền vào tham số hàm, trả về từ hàm.
Trong FP, **Hàm (Function)** cũng có quyền lợi y hệt. Bạn có thể gán một "Hành động" vào một biến, truyền "Hành động" đó cho một hàm khác xử lý. 
Hàm nhận một Hàm khác làm tham số được gọi là **Higher-Order Function (Hàm bậc cao)**.

## 4. Tại Sao Java 8 Bắt Buộc Phải Chuyển Mình? (Động Lực Lịch Sử)

Năm 2014, thế giới công nghệ thay đổi:
1. **Định luật Moore chậm lại:** Tốc độ xung nhịp CPU (GHz) không tăng nữa. Thay vào đó, Intel và AMD nhồi thêm nhiều Lõi (Multi-core) vào CPU.
2. **Khủng hoảng Concurrency (Đa luồng):** Viết code OOP đa luồng dùng `for-loop` và `synchronized` cực kỳ khó, dễ gây Deadlock và rác bộ nhớ.
3. **Giải pháp:** Functional Programming giải quyết bài toán Đa lõi cực tốt. Bằng cách dùng Hàm thuần túy và tính Bất biến, hệ thống có thể chẻ nhỏ vòng lặp ra làm 4, quăng cho 4 lõi CPU xử lý song song, rồi gộp kết quả lại (Kỹ thuật Map-Reduce) mà không bao giờ bị đụng độ biến. (Đây là tiền đề sinh ra `ParallelStream` trong Java 8).

## 5. Time & Space Complexity (Đánh Đổi Hiệu Năng)

- **Time Complexity:** Viết code bằng FP (như Stream API) đôi khi sẽ **Chậm hơn** một chút so với vòng lặp `for` truyền thống (Overhead từ việc tạo Lambda, gọi hàm trung gian). Tuy nhiên, nếu dữ liệu rất lớn và bật tính năng Song song (Parallel), FP sẽ đè bẹp `for-loop` thông thường.
- **Space Complexity:** FP có xu hướng ngốn nhiều RAM (Bộ nhớ) hơn OOP, vì nguyên tắc Bất biến (Immutability) bắt buộc hệ thống phải tạo ra các Bản sao Mới (New Objects) thay vì sửa chữa trực tiếp Object cũ. Máy ảo JVM phải dọn rác (Garbage Collection) vất vả hơn.

## 6. Lộ Trình Học Java 8 Functional

Lập trình Hàm trong Java được chia thành 4 khái niệm nền tảng (Sẽ được học sâu ở các bài sau):
1. **Functional Interfaces (Giao diện hàm):** Bước đệm ép một Hàm vào trong lốt một Interface để giữ tương thích ngược với OOP.
2. **Lambda Expressions (Biểu thức Lambda):** Cú pháp `->` giúp viết hàm nặc danh (Anonymous function) siêu ngắn gọn.
3. **Method References (Tham chiếu phương thức):** Cú pháp `::` giúp tái sử dụng các hàm đã có sẵn.
4. **Stream API:** Hệ thống thư viện xử lý tập hợp (Collections) theo phong cách Khai báo (Declarative) cực kỳ mạnh mẽ.

## 7. Interview Questions

**1. [Khái Niệm] Phân biệt Imperative Programming và Declarative Programming?**
- **Mục đích:** Kiểm tra Tư duy lập trình.
- **Giải thích / Trả lời:** Imperative (Mệnh lệnh) là việc chỉ ra cụ thể *Làm như thế nào (How)* bằng cách viết từng bước logic (tạo biến, lặp, điều kiện rẽ nhánh). Declarative (Khai báo) là việc chỉ ra *Muốn cái gì (What)*, và để cho thư viện/ngôn ngữ tự quyết định cách thực thi tối ưu nhất ở dưới nền. SQL và HTML là những ngôn ngữ Declarative nổi tiếng. Java 8 Stream API mang Declarative vào Java.

**2. [Kiến Trúc] Thế nào là một Pure Function (Hàm thuần túy)? Lợi ích lớn nhất của nó?**
- **Mục đích:** Hiểu nguyên lý cốt lõi của FP.
- **Giải thích / Trả lời:** Hàm thuần túy thỏa 2 điều kiện: Luôn trả về cùng một kết quả nếu đầu vào giống nhau, và Không gây Tác dụng phụ (Không sửa biến toàn cục, không tương tác hệ thống ngoài). Lợi ích lớn nhất của nó là **Khả năng Test cực dễ (Unit Testing)** và **An toàn tuyệt đối trong môi trường Đa luồng (Thread-safe)** vì nó không chia sẻ trạng thái (Share State) với bất kỳ luồng nào.

**3. [Thực Chiến] Đánh giá hàm sau có phải Pure Function không: `public int add(int a, int b) { System.out.println(a); return a + b; }`?**
- **Mục đích:** Kiểm tra độ nhạy bén với khái niệm Side Effect.
- **Giải thích / Trả lời:** KHÔNG PHẢI. Dù kết quả `a + b` luôn cố định, nhưng việc gọi `System.out.println` tương tác với Console (Màn hình hệ thống I/O). Đây được coi là một **Side-Effect (Tác dụng phụ)**. Trong Lập trình Hàm thuần túy nghiêm ngặt (Như ngôn ngữ Haskell), thao tác này sẽ làm mất tính thuần túy của hàm.

**4. [Thiết Kế] Tại sao Java không hỗ trợ FP từ đầu mà phải đợi đến tận năm 2014 (Java 8) mới có?**
- **Mục đích:** Hiểu lịch sử ngôn ngữ.
- **Giải thích / Trả lời:** Vào thập niên 90 khi Java ra đời, C++ và Lập trình Hướng Đối Tượng (OOP) đang thống trị thế giới. Khái niệm Mô phỏng thế giới thực bằng các Lớp (Class) và Đối tượng (Object) rất dễ tiếp cận. FP (khi đó đại diện bởi LISP, ML) bị coi là quá hàn lâm và khó học. Mãi đến khi thời đại Big Data (Dữ liệu lớn) và Multi-core CPU (Đa lõi) bùng nổ, OOP lộ rõ điểm yếu về xử lý đồng thời (Concurrency), Java mới buộc phải tích hợp FP để sinh tồn.

**5. [Khái Niệm] Trong Java, Hàm (Function) có thực sự là "Công dân hạng nhất" (First-class citizen) như trong JavaScript không?**
- **Mục đích:** Hiểu về bản chất kiến trúc JVM.
- **Giải thích / Trả lời:** Không hoàn toàn. Trong JavaScript, bạn thực sự có thể tạo 1 hàm và quăng nó đi muôn nơi. Nhưng trong Java (ngay cả Java 21 hiện nay), Hàm VẪN KHÔNG PHẢI LÀ OBJECT ĐỘC LẬP. Mọi biểu thức Lambda hay Tham chiếu hàm trong Java bản chất đều được Trình biên dịch lén lút bọc vào bên trong một **Object thuộc một Interface cụ thể (Functional Interface)**. Java chỉ giả lập FP chứ không phải ngôn ngữ FP thuần túy.

## 8. Exercises

- **Tư duy 1:** Dưới góc nhìn Declarative, bạn sẽ mô tả việc "Pha một ly cà phê sữa đá" như thế nào? (Không dùng các bước chi tiết).
- **Tư duy 2:** Hãy tìm trong mã nguồn dự án hiện tại của bạn một Hàm (Method) có tính chất Pure Function. Giải thích tại sao nó Pure. (Gợi ý: Tìm các hàm static như Math.max, hay các hàm Utils thao tác chuỗi cục bộ).
- **Refactoring (Nháp):** Viết trên giấy 2 đoạn code giả (Pseudocode) để lọc ra các học sinh trên 18 tuổi từ danh sách. 1 đoạn dùng vòng lặp for (Imperative). 1 đoạn dùng các từ khóa mang tính mệnh đề như `filter`, `collect` (Declarative). So sánh độ dễ đọc.

## 9. References & Cross References
- **See Also:** [106-Functional-Interfaces.md](106-Functional-Interfaces.md), [113-Stream-API.md](113-Stream-API.md).
- **Prerequisites:** [34-OOP-Concepts.md](../03-OOP/31-OOP-Concepts.md).
- **Official Documentation:** Java 8 in Action (Book by Raoul-Gabriel Urma).
