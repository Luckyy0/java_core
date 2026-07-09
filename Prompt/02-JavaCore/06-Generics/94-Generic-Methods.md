```yaml
Difficulty: Medium
Prerequisites:
  - 93-Generic-Classes
  - 19-Methods
Estimated Reading Time: 35 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: High (Rất phổ biến khi viết các lớp Utility)
Java Version:
  - Java 5
```

# 94 - Phương Thức Tổng Quát (Generic Methods) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Đôi khi, bạn không muốn biến toàn bộ Lớp (Class) của mình thành Generic. Bạn chỉ muốn duy nhất MỘT hàm có khả năng "biến hình" chấp nhận mọi kiểu dữ liệu. Đặc biệt là với các hàm tiện ích `static` (Utility methods) không hề phụ thuộc vào trạng thái (state) của Object.
**Phương Thức Tổng Quát (Generic Methods)** ra đời để giải quyết vấn đề đó. Nó cho phép bạn khai báo tham số kiểu `<T>` ở cấp độ phương thức, hoàn toàn độc lập với Class.
Kết thúc bài này, bạn sẽ nắm vững cú pháp kỳ lạ của Generic Method (vì sao `<T>` lại đứng trước kiểu trả về?), hiểu về quyền năng tự Suy Luận Kiểu (Type Inference) của Trình biên dịch, và cách áp dụng nó cho các Utility Class.

## 2. Anatomy of a Generic Method (Giải Phẫu Phương Thức)

**Cú pháp khai báo:**
```java
// Tham số kiểu <T> BẮT BUỘC phải nằm TRƯỚC kiểu trả về
public <T> void printArray(T[] array) {
    for (T element : array) {
        System.out.println(element);
    }
}
```

- **Vị trí của `<T>`:** Nó là chìa khóa. Việc đặt `<T>` ngay trước kiểu trả về (`void`, `T`, `List<T>`) giúp thông báo cho Trình biên dịch biết rằng: "Này, chữ T ở phía sau không phải là 1 Class có thật đâu nhé, nó là một Tham Số Kiểu đấy!".
- **Phạm vi (Scope):** Tham số kiểu `<T>` này CHỈ CÓ HIỆU LỰC bên trong ranh giới của hàm đó. Nó biến mất ngay khi hàm kết thúc.

## 3. Core Concept (Type Inference - Ma Thuật Suy Luận Kiểu)

Khi bạn sử dụng Generic Class, bạn phải khai báo rõ ràng kiểu dữ liệu: `new Box<String>()`.
Nhưng khi gọi Generic Method, bạn (thường) KHÔNG CẦN truyền chữ `<String>` vào. Java Compiler sở hữu một thuật toán ma thuật tên là **Type Inference (Suy luận kiểu)**. Nó sẽ nhìn vào *Tham số thực tế* bạn truyền vào hàm để tự động đoán ra chữ `T` đại diện cho cái gì.

```java
// Gọi hàm (Không cần chỉ định <String>)
String[] names = {"Alice", "Bob"};
printArray(names); // Compiler nhìn thấy 'names' là String[], lập tức nó tự ngầm định T = String.

Integer[] numbers = {1, 2, 3};
printArray(numbers); // Lần này Compiler lại tự ngầm định T = Integer.
```

*Nếu Compiler bị "ngu" (rất hiếm khi), bạn có thể ép nó hiểu bằng cú pháp Type Witness:*
```java
// Gọi rõ ràng kiểu (Type Witness syntax)
this.<String>printArray(names); 
```

## 4. Key Rules (Giải Cứu Static Methods)

Ở bài `93-Generic-Classes`, ta đã biết **biến static không thể dùng `<T>` của Lớp**. Vậy nếu ta muốn viết một hàm tĩnh tiện ích (Ví dụ: `Collections.sort()`) thì phải làm sao?
**Giải pháp:** Phương thức tĩnh đó phải tự mang một Generic Type `<T>` CỦA RIÊNG NÓ!

```java
public class ArrayUtil {
    
    // ✅ HỢP LỆ! Vì <T> này được khai báo riêng cho hàm static, 
    // không liên quan gì đến <T> của Class (nếu có).
    public static <T> void swap(T[] array, int i, int j) {
        T temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
}
```
*Ghi nhớ:* Các lớp Utility nổi tiếng như `java.util.Collections`, `java.util.Arrays` chứa hàng chục Generic Method dạng static như thế này.

## 5. Time & Space Complexity (Độ Phức Tạp)
- **Time Complexity:** O(1) Overhead.
Giống như Generic Classes, Type Inference diễn ra 100% vào thời điểm Biên Dịch (Compile Time). Trình biên dịch tốn thêm mili-giây để suy luận, nhưng khi ra đến File `.class` chạy trên máy ảo (JVM), nó không hề chậm đi một chút nào.

## 6. Memory Impact (Generic Methods vs Overloading)

Hãy tưởng tượng bạn phải viết hàm in ra mảng cho 3 kiểu khác nhau nếu không có Generics:
```java
// Tốn não, tốn số dòng code (Code duplication)
public void print(Integer[] arr) { ... }
public void print(String[] arr) { ... }
public void print(Double[] arr) { ... }
```
Bằng Generic Method, bạn chỉ tốn duy nhất 1 hàm.
**Tác động bộ nhớ:** Sau Type Erasure, JVM chỉ tải lên MetaSpace duy nhất 1 phương thức nhận vào tham số `Object[] arr`. Nó giảm lượng mã Bytecode đáng kể so với việc lạm dụng Method Overloading.

## 7. Thread Safety (An Toàn Đa Luồng)
Nếu Generic Method là một hàm `static` tiện ích không chạm vào bất cứ biến toàn cục (Global state) nào (chỉ làm việc trên các tham số truyền vào như hàm `swap` ở trên), thì hàm đó là **Thread-Safe tuyệt đối (Stateless Method)**. Sự an toàn này đến từ tính chất của hàm chứ không phải vì có chứa Generics.

## 8. Source Code Analysis (Type Erasure Trên Tham Số Hàm)

Đoạn code bạn viết:
```java
public static <T> T getFirst(T[] array) {
    return array[0];
}
```
Compiler dịch thành Bytecode:
```java
// <T> biến mất. Trả về Object. Tham số thành Object[].
public static Object getFirst(Object[] array) {
    return array[0];
}
```
Và tại nơi hàm được GỌI:
```java
String first = getFirst(stringArray);
// Compiler tự động lén lút chèn ép kiểu:
String first = (String) getFirst(stringArray);
```

## 9. Code Example (Kết hợp Generic Class và Generic Method)

Một Class có thể mang `<T>` của Lớp, và trong đó lại có một hàm chứa `<E>` riêng của Hàm. Đừng nhầm lẫn chúng!

```java
public class Box<T> {
    private T item; // T thuộc về Class

    public void set(T item) { this.item = item; }
    
    // T thuộc về Class. E thuộc về Hàm (Chỉ tồn tại trong hàm này)
    // Hàm này biến đổi Item của hộp thành một List chứa các phần tử kiểu E
    public <E> List<E> mapToSomething(E elementToRepeat, int times) {
        List<E> list = new ArrayList<>();
        for(int i = 0; i < times; i++) {
            list.add(elementToRepeat);
        }
        return list;
    }
}
```

## 10. Interview Questions

**1. [Cú Pháp] Tại sao khi khai báo Generic Method, chữ `<T>` lại phải đặt trước kiểu trả về?**
- **Mục đích:** Hiểu lý do thiết kế ngữ pháp của Trình biên dịch.
- **Giải thích / Trả lời:** Trình biên dịch Java đọc code từ trái qua phải. Nếu bạn đặt `<T>` sau kiểu trả về (Ví dụ: `public T <T> methodName()`), khi Compiler đọc đến chữ `T` đầu tiên, nó sẽ hoảng hốt bóp còi báo lỗi "Class T không tồn tại". Đặt `<T>` ở trước để thông báo "Khai sinh" cho cái nhãn T, nhờ vậy kiểu trả về `T` ở đằng sau mới có ý nghĩa.

**2. [Gotcha] Nếu một Class đã là `class Utils<T>`, và trong class đó có hàm `public <T> void doSomething(T arg)`. Chuyện gì sẽ xảy ra?**
- **Mục đích:** Khái niệm "Type Shadowing" (Che khuất kiểu).
- **Giải thích / Trả lời:** Đoạn code biên dịch thành công nhưng cực kỳ nguy hiểm (Bad Practice). Chữ `<T>` của phương thức sẽ GHI ĐÈ (Shadow) chữ `<T>` của Class. Tức là tham số `arg` truyền vào hàm có thể là `Integer`, dù Class được khởi tạo là `Utils<String>`. Hậu quả rất khó lường. Best practice là dùng chữ cái khác cho hàm (như `<E>` hoặc `<U>`).

**3. [Kiến Trúc] Type Inference (Suy luận kiểu) hoạt động ra sao nếu tôi truyền 2 đối số khác kiểu vào hàm `public <T> T pick(T a, T b)`?**
- **Mục đích:** Ranh giới của Compiler Inference.
- **Giải thích / Trả lời:** Nếu bạn gọi `pick("Hello", 99)`, chữ `T` lúc này sẽ bị ép vào đường cùng. Nó không thể là String, không thể là Integer. Do đó, Compiler sẽ leo lên cây kế thừa (Inheritance Tree) để tìm ra *Lớp cha chung gần nhất* của cả 2. Trong trường hợp này, lớp cha chung của String và Integer là `Object` và `Serializable`. Kiểu T sẽ bị suy luận lỏng lẻo thành `Serializable` hoặc `Object`. Nó có thể làm mất đi lợi ích "An toàn chặt chẽ" của Generics.

**4. [Bẫy] Đoạn code sau có hợp lệ không? `public <T> void createArray() { T[] arr = new T[10]; }`**
- **Mục đích:** Giới hạn của tham số kiểu do Type Erasure.
- **Giải thích / Trả lời:** KHÔNG HỢP LỆ! Giống như bài trước, Type Erasure đã tàn phá `<T>` thành `Object` lúc Runtime. JVM không thể nào gọi lệnh `new` cho một cái bóng ma không rõ hình thù. Phải tạo mảng Object rồi ép kiểu: `(T[]) new Object[10]`.

**5. [Khái Niệm] Hàm tĩnh (Static Method) có được phép sử dụng tham số `<T>` của Lớp Generic không? Tại sao?**
- **Mục đích:** Nắm vững phạm vi Scope.
- **Giải thích / Trả lời:** Tuyệt đối không! `<T>` của Lớp chỉ được sinh ra gắn liền với Sinh mạng của một Đối tượng (Instance) lúc gọi hàm `new`. Phương thức tĩnh (Static) tồn tại trước cả khi bất kỳ đối tượng nào ra đời, do đó nó không thể biết `<T>` của object là gì. Static method bắt buộc phải định nghĩa riêng tham số `<T>` cho chính nó.

## 11. Exercises

- **Basic:** Tạo class `MathUtils`. Viết một Generic Method static có tên `toArray` nhận vào 2 tham số `T first`, `T second` và trả về một List chứa 2 tham số đó. Gọi hàm với 2 số Integer và 2 Chuỗi String.
- **Implementation:** Viết một phương thức `public static <T> void reverseList(List<T> list)` để đảo ngược vị trí các phần tử trong danh sách. (Gợi ý: Dùng vòng lặp quét một nửa độ dài, sau đó hoán đổi `list.get(i)` và `list.get(size - i - 1)`).
- **Refactoring:** Hãy tìm một class tiện ích cũ của bạn từng viết bằng Method Overloading (3, 4 hàm cùng tên nhưng khác kiểu dữ liệu), và viết lại thành 1 Generic Method duy nhất. 

## 12. References & Cross References
- **See Also:** [95-Generic-Interfaces.md](95-Generic-Interfaces.md), [96-Type-Erasure.md](96-Type-Erasure.md).
- **Prerequisites:** [93-Generic-Classes.md](93-Generic-Classes.md).
- **Official Documentation:** [Generic Methods (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/methods.html).
