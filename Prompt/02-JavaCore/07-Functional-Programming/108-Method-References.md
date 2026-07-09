```yaml
Difficulty: Medium
Prerequisites:
  - 107-Lambda-Expressions
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High
Production Importance: High (Viết code sạch và chuyên nghiệp)
Java Version:
  - Java 8
```

# 108 - Tham Chiếu Phương Thức (Method References) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Biểu thức Lambda là công cụ "rút gọn" Lớp nặc danh, thì **Method References (Tham chiếu phương thức)** lại là công cụ "rút gọn" của Biểu thức Lambda.
Bạn sẽ gặp rất nhiều trường hợp mà cái Lambda bạn vừa nai lưng ra gõ `x -> System.out.println(x)` thực chất CHỈ LÀ GỌI LẠI MỘT HÀM ĐÃ TỒN TẠI ở đâu đó. Sẽ thật lố bịch nếu phải gõ lại danh sách tham số `x` và mũi tên `->` chỉ để chuyển tiếp (Forward) cái tham số đó.
Tham chiếu phương thức với cú pháp kinh điển 4 dấu chấm `::` sinh ra để giải quyết sự lố bịch đó. 
Kết thúc bài này, bạn sẽ phân biệt được 4 thể loại Tham chiếu (đặc biệt là loại số 3 hack não nhất), và biến những đoạn code Lambda nhìn như "công nhân gõ phím" thành một tác phẩm nghệ thuật.

## 2. Giải Phẫu Cú Pháp (Anatomy of `::`)

Khi một Lambda chỉ làm duy nhất một việc: **Lấy tham số đầu vào và ném nó thẳng vào một Hàm có sẵn**, bạn có thể thay thế nó bằng Cú pháp Tham chiếu.

**Cú pháp tổng quát:**
```text
LớpHoặcĐốiTượng :: TênHàm
```
- Không có ngoặc đơn `()`. Bạn chỉ đang truyền "Con trỏ hàm" (địa chỉ của hàm) đi, chứ không HÀNH ĐỘNG GỌI HÀM ở thời điểm đó.
- Cú pháp `System.out::println` tương đương với `x -> System.out.println(x)`.

## 3. Bốn Hình Thái Của Tham Chiếu (The 4 Types)

### 1. Tham chiếu Hàm Tĩnh (Static Method)
Cú pháp: `ClassName::staticMethodName`
- **Ví dụ Lambda:** `(x, y) -> Math.max(x, y)`
- **Ví dụ Tham chiếu:** `Math::max`
*Giải thích:* Vì hàm `max` là tĩnh, ta gọi thẳng từ Tên Lớp. Tham số đầu vào sẽ tự động khớp vào hàm `max`.

### 2. Tham chiếu Hàm Thể Hiện của Một Đối Tượng Cụ Thể (Instance Method of a Particular Object)
Cú pháp: `instance::instanceMethodName`
- Bạn có một Biến (Object) đã tồn tại (Ví dụ cái máy in).
- **Ví dụ Lambda:** `x -> printer.print(x)`
- **Ví dụ Tham chiếu:** `printer::print`
*Giải thích:* Ở đây `System.out` là một biến static trứ danh của Java. `System.out::println` chính là thuộc loại số 2 này!

### 3. Tham chiếu Hàm Thể Hiện Của Một Đối Tượng "BẤT KỲ" Nhưng Biết Trạng Thái (Instance Method of an Arbitrary Object of a Particular Type)
🔥 *Lưu ý: Đây là loại cực kỳ khó hiểu cho người mới học!*
Cú pháp: `ClassName::instanceMethodName` (Giống hệt loại 1, nhưng hàm lại không phải static!).
- **Hoàn cảnh:** Khi tham số ĐẦU TIÊN của Lambda lại CHÍNH LÀ ĐỐI TƯỢNG BỊ GỌI HÀM.
- **Ví dụ Lambda:** `(String s) -> s.toLowerCase()` (Sử dụng gọi hàm trên chính thằng `s`).
- **Ví dụ Tham chiếu:** `String::toLowerCase`
*Tại sao hợp lệ?* Trình biên dịch thông minh hiểu rằng: "À, vì `toLowerCase` không phải hàm tĩnh, nên chắc chắn lúc chạy, nó sẽ lấy tham số đầu tiên truyền vào (một chuỗi String) làm ĐỐI TƯỢNG để gọi hàm!".
*Ví dụ có 2 tham số:* `(String a, String b) -> a.compareTo(b)` rút gọn thành `String::compareTo`. Tham số `a` làm chủ gọi, tham số `b` làm đối số.

### 4. Tham chiếu Hàm Khởi Tạo (Constructor Reference)
Cú pháp: `ClassName::new`
- Rút gọn việc khởi tạo bằng lệnh `new`.
- **Ví dụ Lambda:** `() -> new ArrayList<String>()`
- **Ví dụ Tham chiếu:** `ArrayList::new`
*(Bài tiếp theo số 109 sẽ đi sâu hoàn toàn vào loại thứ 4 này).*

## 4. Execution Flow (Bí Mật Compile-time)

Giống hệt như Lambda Expression.
Khi Compiler gặp một dòng `list.forEach(System.out::println)`, nó sẽ:
1. Xác nhận Target Type (Consumer).
2. Kiểm tra hàm `println(Object)` có trùng khớp tham số vào-ra (Signature) với hàm `accept(T)` của Consumer không? Khớp!
3. Chuyển đổi mã nguồn này thành lệnh `invokedynamic` trong Bytecode y chang như Lambda. Không có Lớp Nặc Danh nào được tạo ra, không mất chi phí hiệu năng Runtime.

## 5. Cạm Bẫy Trùng Lặp (Ambiguity)

Bạn có thể tạo ra lỗi Compile nếu Trình biên dịch bị lú (bối rối) không biết bạn đang gọi hàm nào khi có Overloading (Nạp chồng).

```java
public class StringUtils {
    // Hàm tĩnh
    public static void process(String s) { }
    // Hàm thể hiện
    public void process() { }
}

// Trong code, bạn viết:  Consumer<String> c = StringUtils::process;
```
Trình biên dịch đứng hình! Nó không biết bạn muốn:
- `s -> StringUtils.process(s)` (Gọi hàm tĩnh - Loại 1).
- `s -> s.process()` (Lấy tham số s để gọi hàm thể hiện - Loại 3).
👉 *Kết quả:* Lỗi Ambiguous method reference.

## 6. Time & Space Complexity
Method Reference và Lambda Expression là "anh em song sinh" dưới góc độ máy ảo JVM.
- **Time Complexity:** Hoàn toàn bằng với Lambda. (Overhead rất nhỏ ở lần đầu tiên tạo LambdaMetafactory).
- **Space Complexity:** Gọn nhẹ, không sinh file `.class`.

## 7. Interview Questions

**1. [Kiến Trúc] Sự khác biệt về hiệu năng giữa Method Reference và Lambda Expression là gì?**
- **Mục đích:** Kiểm tra sự ngộ nhận.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG CÓ SỰ KHÁC BIỆT. Method Reference chỉ là Syntactic Sugar (Cú pháp cho đẹp) dành cho Trình Biên Dịch. Khi Compile ra Bytecode, cả hai đều quy về chung 1 con đường là sử dụng chỉ thị `invokedynamic` để gọi nhà máy `LambdaMetafactory`. Hiệu năng chạy và cấp phát bộ nhớ RAM là giống hệt nhau. Bạn chọn dùng cái nào chỉ dựa trên Độ Dễ Đọc (Readability) của code.

**2. [Mã Nguồn] `System.out::println` thuộc nhóm Method Reference nào?**
- **Mục đích:** Phân loại.
- **Giải thích / Trả lời:** Nó thuộc nhóm số 2: "Tham chiếu hàm thể hiện của một Đối tượng đã tồn tại". Vì `out` là một biến (thuộc kiểu PrintStream) đang sống tĩnh trong lớp `System`. Ta lấy ĐỐI TƯỢNG `out` để trỏ tới hàm `println`.

**3. [Bẫy Type 3] Tại sao `String::length` lại hợp lệ cho một `Function<String, Integer>`, trong khi `length()` là một hàm không nhận tham số nào (No-args)?**
- **Mục đích:** Hiểu sâu về Tham chiếu Loại 3 (Hack não nhất).
- **Giải thích / Trả lời:** Giao diện `Function<String, Integer>` yêu cầu 1 hàm nhận vào String và trả về Integer. Ở cú pháp `String::length`, trình biên dịch nhận ra `length` là hàm Thể hiện (Instance method), nó KHÔNG CẦN đối số. Nhưng ĐỂ GỌI ĐƯỢC hàm thể hiện, nó PHẢI CÓ một Object chủ! Do đó, Trình biên dịch đã lén bắt cóc cái tham số String đầu vào (của interface Function) để biến thành Object Chủ.
Đoạn code chạy sẽ là: `tham_số_String_vào.length()`. Trả về `Integer`. Hoàn toàn khớp!

**4. [Thực Chiến] Tôi viết Lambda `(x) -> doProcess(x)` và rút gọn thành `this::doProcess`. Có hợp lệ không?**
- **Mục đích:** Scope và Lexical Confinement.
- **Giải thích / Trả lời:** Hoàn toàn Hợp Lệ! Từ khóa `this` và `super` trong Java bản chất cũng là những "Biến Object đã tồn tại" (Nhóm Tham chiếu số 2). Việc dùng `this::doProcess` cực kỳ phổ biến để gọi một hàm nội bộ khác trong cùng một class khi dùng cùng API Stream.

**5. [Clean Code] Tôi có Lambda: `(x) -> { x.update(); System.out.println(x); }`. Tôi có rút gọn thành Method Reference được không?**
- **Mục đích:** Giới hạn của cú pháp.
- **Giải thích / Trả lời:** KHÔNG THỂ. Method Reference CHỈ HOẠT ĐỘNG nếu bên trong bụng Lambda của bạn có **DUY NHẤT 1 LỆNH GỌI HÀM**. Ở đây bạn có tận 2 lệnh (vừa update vừa in). Bạn bắt buộc phải giữ nguyên khối code Lambda, hoặc tách 2 thao tác đó thành 1 hàm riêng rồi gọi Tham chiếu tới hàm riêng đó.

## 8. Exercises

- **Basic 1:** Cho `List<String> list = Arrays.asList("apple", "banana", "cat");`. Hãy viết 3 dòng code để duyệt list in ra phần tử (dùng `forEach`): Dòng 1 dùng Anonymous Class, Dòng 2 dùng Lambda, Dòng 3 dùng Method Reference. Thấy rõ sự rút gọn từ 6 dòng xuống 20 ký tự.
- **Implementation:** Viết hàm Lambda `BiPredicate<String, String> isPrefix = (str, prefix) -> str.startsWith(prefix);`. Hãy chuyển nó thành Method Reference. Thuộc nhóm nào?
- **Debug:** Khai báo hàm tĩnh: `static void print(Object o) { ... }` và `static void print(String s) { ... }`. Thử tạo `Consumer<String> c = MyClass::print;`. Nhìn Compiler báo lỗi Ambiguous (Nhập nhằng) và giải thích tại sao. (Vì hàm nào cũng xơi được String).

## 9. References & Cross References
- **See Also:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [109-Constructor-References.md](109-Constructor-References.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md).
- **Official Documentation:** [Method References (Oracle)](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html).
