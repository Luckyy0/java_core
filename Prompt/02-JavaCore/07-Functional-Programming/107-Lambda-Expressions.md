```yaml
Difficulty: Medium
Prerequisites:
  - 106-Functional-Interfaces
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Hầu như phỏng vấn Java 8+ nào cũng hỏi)
Production Importance: Extreme (Bạn không thể đọc code Java hiện đại nếu không biết Lambda)
Java Version:
  - Java 8
```

# 107 - Biểu Thức Lambda (Lambda Expressions) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước Java 8, mỗi khi bạn muốn truyền một "hành động" (ví dụ: in ra màn hình) cho một Hàm, bạn phải dùng một Lớp Nặc Danh (Anonymous Class) dài tới 6 dòng code. Bắt đầu từ Java 8, mọi thứ được thu gọn lại chỉ còn đúng nửa dòng nhờ vào **Biểu thức Lambda (Lambda Expression)**.
Lambda không chỉ là cú pháp "Viết tắt cho ngầu". Đằng sau nó là một sự thay đổi tận gốc rễ về cách máy ảo JVM biên dịch mã nguồn (sử dụng lệnh `invokedynamic` thay vì sinh file `.class`).
Kết thúc bài này, bạn sẽ làm chủ mọi biến thể cú pháp của Lambda (lúc nào có ngoặc tròn, lúc nào bỏ chữ return), hiểu được sự ưu việt về bộ nhớ của nó so với Anonymous Class, và cách Trình biên dịch lén lút suy luận kiểu (Type Inference) giùm bạn.

## 2. Anatomy of a Lambda Expression (Giải Phẫu Cú Pháp)

Biểu thức Lambda là một "Hàm Vô Danh" (Anonymous Function) không có tên, không thuộc về bất kỳ Class nào.

**Cú pháp tổng quát:**
```text
(Tham số) -> { Thân hàm }
```
- **Tham số:** Danh sách các biến đầu vào, phân cách bằng dấu phẩy.
- **Mũi tên `->`:** Token đặc biệt của Java 8, dịch là "trở thành" hoặc "thực hiện".
- **Thân hàm:** Chứa mã xử lý logic.

## 3. Quá Trình Rút Gọn Cực Đoan (Extreme Shortening)

Sức mạnh của Lambda nằm ở Trình biên dịch cực kỳ thông minh. Nó có thể "Đoán" (Infer) ra rất nhiều thứ để bạn không phải gõ phím.

Hãy xem quá trình rút gọn khi triển khai Functional Interface `MathOperation (int operate(int a, int b))`:

1. **Cú pháp đầy đủ nhất (Giống hàm thường):**
```java
MathOperation add = (int a, int b) -> { return a + b; };
```

2. **Bỏ kiểu dữ liệu (Type Inference):**
Trình biên dịch nhìn vào hàm `operate` của Interface và tự đoán được a và b là `int`. Bạn không cần gõ `int`.
```java
MathOperation add = (a, b) -> { return a + b; };
```

3. **Bỏ dấu Ngoặc nhọn `{}` và chữ `return` (Nếu chỉ có 1 dòng):**
Nếu logic của bạn chỉ tốn ĐÚNG MỘT DÒNG CODE và trả về kết quả, bạn BẮT BUỘC bỏ `{}` và `return`. Nếu cố tình viết chữ `return` mà không có `{}` sẽ báo lỗi Compile.
```java
// ĐỈNH CAO RÚT GỌN:
MathOperation add = (a, b) -> a + b;
```

**Quy tắc đặc biệt với 1 Tham Số (Ví dụ `Consumer<String>`):**
Nếu hàm chỉ có đúng 1 tham số đầu vào, bạn được phép **BỎ LUÔN NGOẶC TRÒN `()`**.
```java
// In ra chuỗi
Consumer<String> printer = s -> System.out.println(s);
```

## 4. Lambda vs Anonymous Class (Cuộc Chiến Bộ Nhớ)

Nhiều người lầm tưởng: "Lambda chỉ là cú pháp viết tắt của Anonymous Class". **ĐÓ LÀ SAI LẦM LỚN NHẤT.**

**Trường hợp 1: Dùng Anonymous Class (Code Cũ)**
```java
Runnable r = new Runnable() {
    @Override public void run() { System.out.println("Hello"); }
};
```
👉 *Hậu quả:* Khi biên dịch, Trình biên dịch tạo ra một file vật lý trên ổ cứng tên là `YourClass$1.class`. Nếu bạn viết 100 cái Anonymous Class, bạn có 100 file. Khi chạy (Runtime), JVM phải tốn bộ nhớ cấp phát (Load) 100 cái Class đó lên Metaspace, vô cùng nặng nề.

**Trường hợp 2: Dùng Lambda (Code Mới)**
```java
Runnable r = () -> System.out.println("Hello");
```
👉 *Sự Kì Diệu:* Khi biên dịch, **KHÔNG CÓ FILE `.class` NÀO ĐƯỢC SINH RA**. Trình biên dịch chỉ âm thầm chuyển đoạn mã `System.out.println` thành một `private static method` nằm ẩn ngay bên trong Lớp của bạn. Tại vị trí khai báo `r = ...`, nó chèn một lệnh Bytecode đặc biệt của JVM tên là `invokedynamic`.

## 5. Execution Flow (Bí Mật Của `invokedynamic` & `LambdaMetafactory`)

Khi Máy Ảo (JVM) chạy đến dòng lệnh Lambda có chứa `invokedynamic`, chuyện gì xảy ra?
1. Lệnh `invokedynamic` gọi một "Nhà Máy" ở dưới tầng lõi JVM tên là `LambdaMetafactory`.
2. Nhà máy này sẽ LẬP TỨC CHẾ TẠO ra một Class triển khai Interface `Runnable` Động ngay trên RAM (Trong bộ nhớ) bằng thư viện sinh mã (ASM).
3. Class sinh động này sẽ Bắc Cầu (Delegate) lệnh gọi `run()` vào cái hàm `private static` mà Compiler giấu sẵn ở bước trên.
4. Ở các lần lặp sau, nó lấy luôn instance trong Cache ra xài, bỏ qua bước khởi tạo.

*Lợi ích:* Tiết kiệm hàng tá dung lượng Ổ Cứng, giảm tải cho ClassLoader lúc khởi động, JVM tối ưu hóa mã siêu tốc (JIT Optimization).

## 6. Lời Nguyền "this" Trong Lambda

Sự khác biệt về kiến trúc dẫn đến khác biệt về con trỏ `this`.
- Trong Anonymous Class, `this` trỏ tới bản thân cái lớp Nặc Danh đó.
- Trong Lambda, `this` **TRỎ TỚI LỚP CHA BAO BỌC NÓ** (Enclosing Class). Bởi vì Lambda KHÔNG PHẢI LÀ CLASS, nó không có `this` của riêng mình. Điều này gọi là *Lexical Scoping*.

## 7. Time & Space Complexity
- **Time Complexity:** 
  - Lần khởi chạy đầu tiên (Cold Start): Lambda chậm hơn Anonymous Class một chút xíu (khoảng vài mili-giây) do JVM phải chạy "Nhà máy" sinh mã động.
  - Từ lần chạy thứ 2 trở đi (Warm up): Lambda nhanh tương đương, hoặc NHANH HƠN Anonymous Class do dễ được JVM Inlining tối ưu hóa.
- **Space Complexity:** Lambda tiết kiệm bộ nhớ Metaspace đáng kể nhờ việc không load trước hàng ngàn file `.class`.

## 8. Interview Questions

**1. [Kiến Trúc] Lambda Expression trong Java có thực sự chỉ là Syntactic Sugar (Cú pháp viết tắt) cho Anonymous Class không?**
- **Mục đích:** Sàng lọc Developer có chiều sâu kiến trúc.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG. Dù kết quả trả về nhìn giống nhau, nhưng cơ chế dưới gầm (Under the hood) hoàn toàn khác biệt. Anonymous Class sinh ra file `.class` vật lý lúc Compile. Lambda KHÔNG sinh file `.class`, nó dùng Bytecode `invokedynamic` để hoãn việc tạo class cho đến tận lúc Runtime bằng `LambdaMetafactory`. Lambda cũng có Lexical Scoping (con trỏ `this` trỏ ra lớp bao bọc nó) thay vì tự mang `this` riêng như Anonymous Class.

**2. [Cú Pháp] Đoạn mã sau bị lỗi ở đâu? `Function<String, Integer> length = s -> { s.length(); };`**
- **Mục đích:** Bẫy cú pháp (Rất hay hỏi lúc thi chứng chỉ).
- **Giải thích / Trả lời:** Hàm `Function` yêu cầu KIỂU TRẢ VỀ (Integer). Trong Lambda, nếu bạn đã mở Dấu Ngoặc Nhọn `{}`, bạn **BẮT BUỘC** phải có từ khóa `return`. Lỗi ở đoạn code là thiếu chữ return. Sửa thành đúng là: `s -> { return s.length(); }` hoặc bỏ hẳn ngoặc nhọn: `s -> s.length()`.

**3. [Thực Chiến] Nếu tôi muốn Lambda trả về `void` nhưng thân hàm gọi một hàm trả về `String` thì sao? (Ví dụ: `Consumer<String> c = s -> list.add(s);` với hàm `add` trả về boolean).**
- **Mục đích:** Hiểu về Type Compatibility.
- **Giải thích / Trả lời:** Hoàn toàn hợp lệ! Trình biên dịch Java đủ thông minh để biết rằng dù `add()` ném ra một kết quả `boolean`, nhưng Interface của bạn (`Consumer`) không cần kết quả đó (`void`). Nó sẽ tự động vứt bỏ (discard) kết quả boolean đi. Code biên dịch trơn tru.

**4. [Hiệu Năng] Tôi dùng một Biểu thức Lambda trong vòng lặp 1 triệu lần `for(int i) { Runnable r = () -> doX(); }`. Có phải tôi đang tạo ra 1 triệu cái Object không?**
- **Mục đích:** Khảo sát tối ưu hóa Lambda (Capturing vs Non-Capturing).
- **Giải thích / Trả lời:** Phụ thuộc vào việc Lambda có dùng biến bên ngoài không! Ở đây Lambda `() -> doX()` không sử dụng (Capture) bất cứ biến cục bộ nào bên ngoài nó (Nó là Non-Capturing Lambda). Trong trường hợp này, `LambdaMetafactory` sẽ TỐI ƯU HÓA bằng cách tạo ra duy nhất MỘT Singleton Object và tái sử dụng nó 1 triệu lần. Tốn đúng 1 Object! Nếu dùng Anonymous Class, bạn sẽ chết chắc với 1 triệu cái Object mới.

**5. [Gotcha] Đoạn code này đúng hay sai? Tại sao? `Object obj = () -> System.out.println("Hello");`**
- **Mục đích:** Hiểu về Target Typing.
- **Giải thích / Trả lời:** LỖI COMPILE NGAY LẬP TỨC. Lambda KHÔNG CÓ KIỂU DỮ LIỆU. Nó cần một Mục Tiêu (Target Type) là một **Functional Interface** để dựa dẫm vào (Trình biên dịch phải nhìn vào Interface để soi hàm `run` hay hàm gì, trả về cái gì). `Object` không phải là Functional Interface, nó là Class, Compiler không biết Lambda này thuộc Interface nào. Cách sửa: Bọc ép kiểu `Object obj = (Runnable) () -> System.out.println("Hello");`.

## 9. Exercises

- **Basic 1:** Cho interface `interface MyMath { int process(int a, int b); }`. Viết 4 phiên bản Lambda gán cho 4 biến từ Cú pháp đầy đủ nhất (Có type, ngoặc nhọn, return) đến Cú pháp rút gọn tận cùng.
- **Implementation:** Viết một đoạn code: `List<String> names = Arrays.asList("John", "Alice", "Bob");`. Gọi hàm `names.sort(...)` và truyền vào một Lambda để sắp xếp mảng theo Độ Dài của chuỗi (Chiều dài chữ). (Gợi ý: Dùng `s1.length() - s2.length()`).
- **Khám phá JVM (Khó):** (Dành cho sự tò mò). Tạo file Java đơn giản chứa `Runnable r = () -> {};`. Compile file đó. Sau đó dùng terminal gõ lệnh `javap -c -p MyClass.class`. Bạn sẽ tận mắt nhìn thấy 1 phương thức có chữ `lambda$main$0` (Đây là chỗ Compiler giấu code) và từ khóa `invokedynamic` kinh điển.

## 10. References & Cross References
- **See Also:** [108-Method-References.md](108-Method-References.md), [110-Variable-Capture.md](110-Variable-Capture.md).
- **Prerequisites:** [106-Functional-Interfaces.md](106-Functional-Interfaces.md).
- **Official Documentation:** [Lambda Expressions (Oracle)](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html).
