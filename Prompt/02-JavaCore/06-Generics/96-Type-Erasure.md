```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 93-Generic-Classes
Estimated Reading Time: 45 min
Estimated Practice Time: 20 min
Interview Frequency: Extreme (Câu hỏi kinh điển nhất về Generics)
Production Importance: High (Nguồn gốc của mọi lỗi ClassCastException bí ẩn)
Java Version:
  - Java 5
```

# 96 - Xóa Kiểu (Type Erasure) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Generics trong Java thực chất là một "Cú Lừa Ngoạn Mục". Khi mã nguồn Java của bạn được biên dịch, toàn bộ các chữ `<String>`, `<Integer>` bóng bẩy mà bạn viết đều bị bốc hơi không thương tiếc. Máy ảo Java (JVM) chạy ứng dụng của bạn mà không hề biết Generics là gì.
Sự tàn phá đó được gọi là **Type Erasure (Xóa Kiểu)**. 
Tại sao những bộ óc vĩ đại của Sun Microsystems lại chọn một giải pháp kỳ cục như vậy thay vì giữ lại Generics như C# hay C++? 
Kết thúc bài này, bạn sẽ thấu hiểu sự hy sinh vĩ đại vì "Tính tương thích ngược" (Backward Compatibility), nhìn thấu lớp mã máy Bytecode bị ép kiểu, và lý giải được vì sao bạn không bao giờ được gọi `new T()` hay `List<int>`.

## 2. Anatomy of Type Erasure (Giải Phẫu Cơ Chế)

**Type Erasure** là quá trình tự động của Java Compiler (Trình biên dịch `javac`). Nó thực hiện 3 bước tàn nhẫn sau:
1. **Quét và Xóa:** Tìm tất cả các tham số kiểu `<T>`, `<E>` và XÓA BỎ chúng.
2. **Thay thế bằng Object (Hoặc Bound):** Nếu `<T>` đứng một mình tự do, nó thay bằng `Object`. Nếu bị ràng buộc `<T extends Number>`, nó thay bằng `Number`.
3. **Chèn ép kiểu (Insert Casts):** Ở những nơi bạn lấy dữ liệu ra, Compiler lén lút chèn các lệnh Ép kiểu `(String)`, `(Integer)` vào mã máy để bảo vệ an toàn cho bạn.

## 3. Core Concept (Sự Hy Sinh Vì Tương Thích Ngược)

Năm 2004, Java 5 ra mắt Generics. Lúc đó, trên thế giới đã có hàng tỷ dòng code Java 1.4 đang chạy rầm rập trong các ngân hàng, doanh nghiệp (Sử dụng Raw Type như `List list = new ArrayList()`).
Nếu Sun Microsystems sửa máy ảo JVM để ép nó phải phân biệt `List<String>` và `List<Integer>`, thì **toàn bộ mã nguồn cũ sẽ bị phá vỡ không thể chạy được trên máy ảo mới**.
Để giải quyết bài toán lịch sử đó, họ quyết định: **Giữ nguyên máy ảo JVM**. Generics chỉ tồn tại ở tầng Compile. Code mới (Java 5) biên dịch xong sẽ biến thành mã máy y hệt code cũ (Java 1.4). Nhờ vậy, máy ảo JVM 5 có thể chạy trộn lẫn cả code 2004 và code 1999 mà không hề bị sụp đổ!

## 4. Execution Flow (Dòng Chảy Xóa Kiểu Trong Mã Máy)

Hãy xem Trình Biên Dịch thực hiện màn ảo thuật của nó:

**Code Gốc (Java 5+):**
```java
public class Box<T> {
    private T data;
    public void set(T data) { this.data = data; }
    public T get() { return data; }
}

// Lúc gọi:
Box<String> box = new Box<>();
box.set("Hello");
String s = box.get();
```

**Mã Máy Bytecode (Sau khi Xóa Kiểu):**
```java
public class Box { // Mất <T>
    private Object data; // T biến thành Object
    public void set(Object data) { this.data = data; }
    public Object get() { return data; }
}

// Lúc gọi:
Box box = new Box(); // Mất <String>
box.set("Hello");
// Compiler TỰ ĐỘNG CHÈN LỆNH CỦA JAVA 1.4:
String s = (String) box.get(); 
```

👉 *Bản chất của Type Erasure:* Nó biến Generics từ một công cụ của Hệ Thống thành một công cụ Hỗ Trợ Đánh Máy (Syntax Sugar) giúp dev không phải tự gõ chữ `(String)`.

## 5. Time & Space Complexity
- **Time Overhead:** Rất nhỏ (Việc ép kiểu tốn 1 lệnh CPU).
- **Space Overhead:** O(1). Khác với C++ Templates sinh ra nhiều file Binary cho từng kiểu (gây Code Bloat), Java Generics sinh ra duy nhất 1 file `.class` dùng chung cho mọi đối tượng. Nó vô cùng tiết kiệm RAM.

## 6. Memory Impact (Mất Mát Trí Nhớ - Type Forgetting)

Vì toàn bộ `<T>` biến thành `Object`, nó dẫn đến hàng loạt hệ lụy đau thương về mặt lập trình:
1. **Không thể dùng Type Information ở Runtime:**
   ```java
   List<String> list = new ArrayList<>();
   // ❌ LỖI COMPILE! (Vì lúc Runtime làm gì có String mà kiểm tra)
   if (list instanceof ArrayList<String>) { } 
   ```
2. **Quá trình Reflection mù lòa:** Bạn gọi `list.getClass()` nó chỉ trả về `ArrayList.class` chứ không hề biết bên trong chứa kiểu gì.
3. **Giới hạn Lớp Bao Bọc (Wrapper):** Vì `<T>` biến thành `Object`, nên nó không thể chứa Primitive Type như `int`. Phải dùng `Integer`, tốn gấp 4 lần RAM.

## 7. Thread Safety (Không Liên Quan)
Type Erasure là quá trình biến đổi cú pháp trong lúc build code. Nó không thay đổi hay mang lại bất kỳ yếu tố Thread-safe nào.

## 8. Source Code Analysis (Ngoại Lệ Của Sự Xóa Bỏ - Bounded Types)

Nếu bạn không để `<T>` tự do, mà ép nó có 1 biên giới (Bound), Compiler sẽ Xóa về cái Biên đó thay vì về `Object`.

**Code Gốc:**
```java
public class MathBox<T extends Number> {
    private T value;
    public double doubleValue() {
        return value.doubleValue();
    }
}
```

**Mã Máy Bytecode (Sau khi Xóa Kiểu):**
```java
public class MathBox {
    private Number value; // Thay vì Object, nó trở thành Number!
    public double doubleValue() {
        return value.doubleValue(); // Hàm này chạy hợp lệ vì Number có hàm này.
    }
}
```

## 9. Interview Questions

**1. [Kiến Trúc] Type Erasure là gì? Tại sao Java không thiết kế Generics thực sự (Reified Generics) giống C#?**
- **Mục đích:** Đánh giá hiểu biết cốt lõi về thiết kế hệ thống ngôn ngữ.
- **Giải thích / Trả lời:** Type Erasure là quá trình Compiler xóa bỏ các tham số kiểu (thay bằng Object) và tự động chèn lệnh ép kiểu vào bytecode để JVM chạy được. Java chọn cách này vì lý do Tương Thích Ngược (Backward Compatibility). Nếu thay đổi kiến trúc máy ảo để giữ lại Generics (như C# ra mắt muộn hơn nên làm được), hàng triệu dự án Java cũ sẽ đổ vỡ. Đổi lại, Java tiết kiệm được kích thước file `.class` (Code Bloat).

**2. [Bẫy Code] Có 2 hàm sau trong cùng 1 class. Có lỗi compile không? Tại sao?**
```java
public void print(List<String> list) {}
public void print(List<Integer> list) {}
```
- **Mục đích:** Hiểu hệ quả của Erasure lên Method Overloading.
- **Giải thích / Trả lời:** LỖI COMPILE NGAY LẬP TỨC. Đây là lỗi `name clash`. Theo Type Erasure, sau khi dịch ra bytecode, cả hai hàm trên đều biến thành `public void print(List list)`. Chúng trở thành 2 hàm giống y hệt nhau, vi phạm quy tắc Overloading của Java. 

**3. [Mã Nguồn] Có cách nào "lách luật" Type Erasure để tạo một mảng Generic không (`new T[]`)?**
- **Mục đích:** Kinh nghiệm vượt rào cản.
- **Giải thích / Trả lời:** Trực tiếp `new T[10]` là bị cấm. Cách thông dụng nhất là truyền đối tượng `Class<T>` vào từ bên ngoài lúc khởi tạo. Dùng Reflection của lớp `Array` để cấp phát: `T[] arr = (T[]) Array.newInstance(typeClass, 10);`. Đây là cách an toàn và đúng đắn nhất để ép JVM cấp vùng nhớ cho một kiểu chưa xác định.

**4. [Gotcha] Đoạn code `List<String> list = new ArrayList<>();` chạy đến Runtime, nếu gọi `list.getClass().getName()`, nó in ra gì?**
- **Mục đích:** Kiểm tra kiến thức Reflection cơ bản.
- **Giải thích / Trả lời:** Nó in ra `java.util.ArrayList`. Hoàn toàn không có chữ `String` nào ở đây cả. Type Erasure đã xóa mọi bằng chứng về `String`.

**5. [Khái Niệm] Type Erasure có áp dụng cho mảng tĩnh (Array) không? (Ví dụ `String[]`)**
- **Mục đích:** Phân biệt Array và Generics.
- **Giải thích / Trả lời:** Không! Mảng tĩnh trong Java có tính chất Reified (Tồn tại thực sự). Một mảng `String[]` luôn biết nó là mảng String lúc Runtime và sẽ quăng lỗi `ArrayStoreException` nếu bạn cố nhét 1 số Integer vào. Chính vì mảng giữ kiểu (Reified) còn Generics mất kiểu (Erasure) nên chúng rất kị nhau và khó kết hợp.

## 10. Exercises

- **Basic:** Thử tạo 2 hàm Overload `void doJob(List<Double> lst)` và `void doJob(List<String> lst)`. Nhìn thấy lỗi đỏ chót của IDE. Bọc nó vào comment và giải thích lý do lỗi bằng 1 câu.
- **Debug:** Viết đoạn code tạo `ArrayList<Integer>`. Cố tình dùng một Raw Type List trỏ vào mảng đó, nhét 1 Chuỗi String vào. Sau đó gọi hàm `get()` gán vào biến Integer để chứng kiến khoảnh khắc Compiler lừa bạn, chèn lệnh ép kiểu `(Integer)` gây nổ Runtime Exception.
- **Refactoring:** Tạo một class `GenericFactory<T>`. Viết hàm `T createInstance(Class<T> clazz)` và dùng Reflection (`clazz.getDeclaredConstructor().newInstance()`) để né tránh lệnh `new T()` bị cấm.

## 11. References & Cross References
- **See Also:** [101-Bridge-Methods.md](101-Bridge-Methods.md), [103-Generic-Reflection.md](103-Generic-Reflection.md).
- **Prerequisites:** [92-Generics.md](92-Generics.md).
- **Official Documentation:** [Type Erasure (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html).
