```yaml
Difficulty: Medium
Prerequisites:
  - 42-Interfaces
  - 105-Functional-Programming-Introduction
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High
Production Importance: High (Chìa khóa để viết và hiểu được Lambda Expressions)
Java Version:
  - Java 8
```

# 106 - Giao Diện Hàm (Functional Interfaces) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Làm thế nào để nhét một tính năng hoàn toàn mới (Lập trình Hàm - Lambda) vào một ngôn ngữ Hướng Đối Tượng đã 20 năm tuổi mà không làm hỏng hàng tỷ dòng code cũ?
Các kỹ sư của Java đã tìm ra một cú lừa thiên tài: **Functional Interface (Giao diện Hàm)** hay còn gọi là **SAM Type (Single Abstract Method)**.
Thay vì tạo ra một kiểu dữ liệu mới tên là "Function", họ quyết định tái sử dụng lại các Interface cũ có ĐÚNG 1 HÀM TRỪU TƯỢNG.
Kết thúc bài học này, bạn sẽ hiểu thấu đáo quy tắc "Một và chỉ Một" của Functional Interface, vai trò của Annotation `@FunctionalInterface`, và cách các hàm `default`, hàm `static` hay hàm của `Object` lách luật thành công.

## 2. Khái Niệm Cốt Lõi (Định Nghĩa SAM)

**Functional Interface (Giao diện Hàm)** là bất kỳ Interface nào có **CHÍNH XÁC MỘT (VÀ CHỈ MỘT)** phương thức trừu tượng chưa được triển khai (Abstract Method).

Cấu trúc này được gọi là **SAM (Single Abstract Method)**.

```java
// ĐÂY LÀ MỘT FUNCTIONAL INTERFACE
public interface MathOperation {
    int operate(int a, int b); // Duy nhất 1 hàm trừu tượng
}
```

Từ Java 8, bất kỳ giao diện nào thỏa mãn điều kiện SAM đều tự động biến thành Đích ngắm (Target Type) cho các Biểu thức Lambda. Nghĩa là bạn có thể dùng Lambda để khởi tạo nó thay vì phải dùng Lớp nặc danh (Anonymous Class) dài dòng.

## 3. Lời Nguyền Của Sự Bảo Vệ (@FunctionalInterface)

Nếu một ngày đẹp trời, đồng nghiệp của bạn mở `MathOperation` ra và thêm vào hàm thứ hai: `int multiply(int a, int b);`. 
BÙM! Nó không còn là SAM nữa. Toàn bộ các đoạn code dùng Lambda trỏ tới Interface này trong Project sẽ báo lỗi đỏ rực.

Để ngăn chặn thảm họa này, Java cung cấp Annotation `@FunctionalInterface`.

```java
@FunctionalInterface // Ép Trình biên dịch phải gác cổng
public interface MathOperation {
    int operate(int a, int b);
    
    // Nếu ai đó thêm hàm thứ 2 chưa triển khai:
    // void doSomethingElse(); -> ❌ COMPILER SẼ BÁO LỖI NGAY TẠI ĐÂY!
}
```
*Lưu ý:* Annotation này KHÔNG bắt buộc. Giao diện có 1 hàm tự động là SAM. Nhưng có nó, IDE và Compiler sẽ bảo vệ thiết kế của bạn.

## 4. Những Kẻ Lách Luật Hợp Pháp

Bạn nghe nói "Chỉ được phép có 1 hàm". Nhưng đoạn code dưới đây CÓ TỚI 5 HÀM mà vẫn là Functional Interface hợp lệ 100%! Tại sao?

```java
@FunctionalInterface
public interface SmartCalculator {
    
    // 1. HÀM TRỪU TƯỢNG DUY NHẤT (Được tính là 1)
    int calculate(int x, int y);

    // 2. Hàm Default (CÓ THÂN HÀM) -> KHÔNG TÍNH
    default void printResult(int result) {
        System.out.println("Result: " + result);
    }

    // 3. Hàm Static (CÓ THÂN HÀM) -> KHÔNG TÍNH
    static int getZero() {
        return 0;
    }

    // 4. Các hàm Public của lớp Object -> KHÔNG TÍNH
    @Override
    boolean equals(Object obj);

    @Override
    String toString();
}
```

**Bản chất:** Lambda Expression chỉ cần Cung cấp logic cho CÁI CHƯA CÓ (Hàm trừu tượng). 
- Các hàm `default` và `static` đã có sẵn logic (ruột hàm) rồi, Lambda không cần lo.
- Các hàm như `equals`, `toString`, `hashCode` thì mặc định lớp `Object` (tổ tiên của mọi vật) đã có sẵn rồi. 
👉 Nên Lambda cũng không cần lo! Chỉ có hàm `calculate` là bơ vơ cần Lambda ôm ấp. Vậy nên nó vẫn tính là 1 Abstract Method.

## 5. Động Lực Lịch Sử (Tại sao lại thiết kế kiểu này?)

Nếu Java tạo ra một kiểu dữ liệu mới hoàn toàn (ví dụ: `Function`), thì hàng tỷ dòng code trước Java 8 sử dụng `Runnable` (để chạy đa luồng), `Comparator` (để sắp xếp), `ActionListener` (để bắt sự kiện click chuột) sẽ trở thành đồ cổ, không thể dùng với cú pháp Lambda mới.

Bằng định nghĩa SAM, Trình biên dịch Java tự động nhận diện `Runnable` (chỉ có hàm `run()`) và `Comparator` (chỉ có hàm `compare()`) là các Functional Interface.
Thế là ngay lập tức, trong một đêm, toàn bộ thư viện Java Cổ Đại đều bỗng nhiên Tương Thích với Lambda! Đây là cú "Lột xác" vĩ đại nhất lịch sử Ngôn ngữ lập trình.

## 6. Time & Space Complexity (Nhẹ hơn Anonymous Class)

Trước Java 8, bạn dùng Lớp nặc danh (Anonymous Class) để khởi tạo Interface. Việc này sinh ra một file `.class` vật lý trên ổ cứng (ví dụ `MyClass$1.class`).
Với Functional Interface kết hợp Lambda, Java sử dụng lệnh `invokedynamic` trong Bytecode. Nó không sinh ra file `.class` vật lý nào cả, mà JVM sẽ tự động đẻ ra các lớp ở trong bộ nhớ RAM lúc Runtime (Metaspace). 
- **Time/Space:** Tốc độ khởi động nhanh hơn, tiết kiệm ổ cứng hơn, rác bộ nhớ ít hơn so với Anonymous Class. (Chi tiết sẽ phân tích ở bài Lambda).

## 7. Thread Safety
Bản thân Functional Interface chỉ là cái Khung (Contract). Có an toàn đa luồng hay không phụ thuộc 100% vào nội dung code Lambda mà bạn bơm vào cái khung đó (Có dùng biến toàn cục không? Có chia sẻ dữ liệu không?).

## 8. Interview Questions

**1. [Kiến Trúc] Functional Interface là gì? Tại sao Java không tạo ra một từ khóa mới như `function` để định nghĩa Hàm?**
- **Mục đích:** Đánh giá hiểu biết sâu về Lịch sử và Thiết kế.
- **Giải thích / Trả lời:** Functional Interface là Interface có duy nhất một Abstract Method (SAM - Single Abstract Method). Java chọn cách này thay vì tạo kiểu dữ liệu mới để Tương Thích Ngược (Backward Compatibility). Nhờ vậy, các interface cũ từ tận năm 1995 như `Runnable`, `Callable`, `FileFilter` tự nhiên biến thành Functional Interface và có thể dùng được ngay lập tức với Lambda Expression mà không cần đập đi viết lại.

**2. [Cú Pháp] Annotation `@FunctionalInterface` có bắt buộc không? Chuyện gì xảy ra nếu tôi gán nó vào Interface có 2 Abstract method?**
- **Mục đích:** Hiểu vai trò của Trình biên dịch.
- **Giải thích / Trả lời:** Hoàn toàn KHÔNG bắt buộc. Một interface có 1 abstract method sẽ tự động được Compiler coi là Functional. Tuy nhiên, nó được khuyến khích sử dụng (Best Practice) để giao tiếp rõ ràng ý định thiết kế. Nếu gán nó vào interface có 2 abstract method hoặc 0 abstract method, Compiler sẽ báo lỗi Đỏ (Compile Error) ngay lập tức, ngăn chặn việc biên dịch.

**3. [Bẫy] Interface `Comparator<T>` có 2 hàm chưa triển khai là `int compare(T o1, T o2);` và `boolean equals(Object obj);`. Tại sao nó vẫn là Functional Interface hợp lệ?**
- **Mục đích:** Nắm vững quy tắc "Kẻ lách luật".
- **Giải thích / Trả lời:** Trình biên dịch loại trừ (không đếm) bất kỳ hàm Abstract nào mà trùng tên và tham số với các hàm `public` của lớp `java.lang.Object`. Vì mọi đối tượng được tạo ra trong Java (kể cả từ Lambda) đều ngầm định kế thừa `Object`, nên hàm `equals` chắc chắn ĐÃ ĐƯỢC TRIỂN KHAI bởi Object. Do đó, hàm thực sự cần triển khai chỉ còn lại một mình `compare`. Nó thỏa mãn quy tắc SAM.

**4. [Thiết Kế] Tôi có 1 Functional Interface `A`. Kế thừa `interface B extends A`. Vậy `B` có phải là Functional Interface không?**
- **Mục đích:** Hiểu về Kế thừa Interface.
- **Giải thích / Trả lời:** Có, `B` vẫn là Functional Interface nếu B không định nghĩa thêm bất kỳ hàm Abstract nào khác. Vì lúc này B kế thừa chính xác 1 hàm Abstract từ A.

**5. [Thực Chiến] Trình bày ngắn gọn cú pháp Lambda để triển khai Interface `Predicate<String>` (Có hàm `boolean test(String s)`) kiểm tra chuỗi rỗng.**
- **Mục đích:** Làm nóng cho bài Lambda.
- **Giải thích / Trả lời:** Dựa vào SAM, Trình biên dịch biết chỉ có 1 hàm `test(String)`. Ta viết: `Predicate<String> isEmpty = s -> s.isEmpty();`.

## 9. Exercises

- **Basic 1:** Tạo một interface `StringFormatter` chứa hàm `String format(String input);`. Gắn `@FunctionalInterface`. Thử thêm 1 hàm `default void print()` xem có lỗi không? Thử thêm 1 hàm `void error()` xem có lỗi không?
- **Basic 2:** Mở mã nguồn của JDK, gõ tìm lớp `java.lang.Runnable`. Đọc source code xem Java có gắn `@FunctionalInterface` lên nó không? Làm tương tự với `java.util.concurrent.Callable`.
- **Implementation:** Khởi tạo interface `StringFormatter` ở trên bằng Anonymous Class (Lớp nặc danh cũ của Java 7) với nội dung viết hoa toàn bộ chuỗi. In ra kết quả để tự nhắc bản thân rằng: Tương lai Lambda sẽ thay thế đống code Boilerplate xấu xí này.

## 10. References & Cross References
- **See Also:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Prerequisites:** [42-Interfaces.md](../03-OOP/39-Interfaces.md).
- **Official Documentation:** [Functional Interfaces (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/FunctionalInterface.html).
