```yaml
Difficulty: Basic
Prerequisites:
  - 92-Generics
  - 35-Classes
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - Java 5
```

# 93 - Lớp Tổng Quát (Generic Classes) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bài trước bạn đã biết cách "sử dụng" một Class có sẵn Generics (như `ArrayList<String>`), thì bài này sẽ dạy bạn cách **"Tự chế tạo"** ra những Class mang sức mạnh đó.
**Lớp Tổng Quát (Generic Classes)** là những lớp có chứa một hoặc nhiều *Tham số Kiểu (Type Parameters)*. Thay vì viết cứng (hardcode) kiểu dữ liệu cho các thuộc tính, ta để ngỏ chúng dưới dạng các chữ cái ma thuật `<T>`, `<K>`, `<V>`.
Kết thúc bài này, bạn sẽ làm chủ cách thiết kế một Lớp tái sử dụng được cho vạn vật, hiểu được lý do tại sao biến `static` lại là kẻ thù không đội trời chung của Generics, và cách khởi tạo nhiều tham số.

## 2. Anatomy of a Generic Class (Giải Phẫu Lớp)

**Cú pháp khai báo:**
```java
// Tham số kiểu <T> được đặt ngay sau tên Class
public class Box<T> {
    private T item; // Thuộc tính sử dụng kiểu T

    public void set(T item) { this.item = item; }
    public T get() { return this.item; }
}
```

**Mục Đích (Purpose):**
Triệt tiêu sự trùng lặp mã (Code Duplication). Thay vì phải cắn răng viết 3 class khác nhau là `StringBox`, `IntegerBox`, `UserBox` (chỉ khác nhau mỗi kiểu dữ liệu của biến `item`), ta chỉ cần viết duy nhất MỘT class `Box<T>`.

## 3. Core Concept (Nhiều Tham Số Kiểu - Multiple Type Parameters)

Một Lớp không bị giới hạn số lượng tham số kiểu. Bạn có thể truyền bao nhiêu tùy thích, ngăn cách bằng dấu phẩy.
Ứng dụng nổi tiếng nhất của việc này là các lớp Bản Đồ (Map), yêu cầu 2 thành phần Khóa (Key) và Giá trị (Value).

```java
public class KeyValuePair<K, V> {
    private K key;
    private V value;

    public KeyValuePair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    // Các hàm Getters
    public K getKey() { return key; }
    public V getValue() { return value; }
}
```

**Cách khởi tạo:**
```java
// K trở thành String, V trở thành Integer
KeyValuePair<String, Integer> score = new KeyValuePair<>("Alice", 95);
```

## 4. Key Rules & Restrictions (Quy Tắc Tối Quan Trọng)

Khi thiết kế một Generic Class, bạn bị trói buộc bởi những giới hạn nghiệt ngã của Compiler:

### Quy tắc 1: Biến tĩnh (Static Fields) KHÔNG được phép dùng `<T>`
```java
public class Box<T> {
    // ❌ LỖI COMPILE! Không thể dùng T cho biến static
    private static T globalItem; 
}
```
*Tại sao?* Vì biến `static` thuộc về BẢN THÂN CÁI CLASS ĐÓ, và nó được chia sẻ chung cho mọi Object. Nếu bạn tạo `new Box<String>()` và `new Box<Integer>()`, cả 2 đều dùng chung biến tĩnh `globalItem`. Vậy `globalItem` sẽ mang kiểu `String` hay `Integer`? Java bó tay, nên cấm luôn.

### Quy tắc 2: Không thể dùng `new T()`
```java
public class Factory<T> {
    public void create() {
        // ❌ LỖI COMPILE! Type parameter 'T' cannot be instantiated directly
        T obj = new T(); 
    }
}
```
*Tại sao?* Vì tại thời điểm Runtime, `<T>` bị xóa sổ biến thành `Object` (Type Erasure). JVM không biết `T` thực sự là class nào để cấp phát vùng nhớ hay gọi đúng Constructor.

### Quy tắc 3: Không thể tạo mảng của T (`new T[]`)
```java
public class MyArray<T> {
    // ❌ LỖI COMPILE! Generic array creation
    private T[] array = new T[10]; 
}
```
*Cách lách luật (Workaround):* Ép kiểu từ mảng Object.
```java
// ✅ Bị warning, nhưng Compile thành công
private T[] array = (T[]) new Object[10]; 
```

## 5. Time & Space Complexity (Độ Phức Tạp)
Thiết kế Generic Class không thay đổi Big-O của các thuật toán bên trong Class đó.
Chi phí bộ nhớ (Memory) vẫn tuân thủ Type Erasure: Toàn bộ Lớp `Box<T>` sau khi biên dịch chỉ chiếm dung lượng tương đương với `Box` chứa biến kiểu `Object`.

## 6. Memory Impact (Hiện Tượng Tăng Sinh Mã - Code Bloat)
Trong C++ (với C++ Templates), khi bạn tạo `Box<int>` và `Box<string>`, trình biên dịch sẽ sinh ra 2 file nhị phân hoàn toàn khác nhau. Điều này làm phình to kích thước file (Code Bloat).
Trong Java, nhờ Type Erasure, dù bạn tạo 100 loại Box khác nhau, JVM **CHỈ TẢI LÊN RAM DUY NHẤT 1 CLASS `Box.class`**. Giúp tiết kiệm RAM vô cùng hiệu quả ở tầng Metaspace/PermGen.

## 7. Thread Safety (Cảnh Báo Đa Luồng)
Sự tồn tại của `<T>` không hề làm Lớp của bạn Thread-safe.
Nếu 2 Thread cùng truy cập vào 1 đối tượng `Box<String>` và cùng gọi `set("A")` và `set("B")`, dữ liệu vẫn sẽ bị nghiền nát (Race Condition). Bạn phải tự bổ sung từ khóa `synchronized` hoặc các loại khóa `Lock` nếu cần.

## 8. Source Code Analysis (Nhìn Thấu Bytecode)

Hãy xem đoạn code sau bị biến đổi thế nào sau khi Compile:

**Code Gốc của Bạn (Source):**
```java
public class Box<T> {
    private T item;
    public T getItem() { return item; }
}
```

**Bytecode sau khi Dịch (Decompiled):**
```java
public class Box {
    // Chữ T bị lột trần, biến thành lớp Tổ tiên (Object)
    private Object item; 
    public Object getItem() { return item; }
}
```
Bất kỳ Class Generic nào khi được sinh ra, các tham số kiểu (Unbounded) đều bị thay thế bằng `Object`. 

## 9. Code Example (Thực Hành Composition)

Generics cực kỳ mạnh mẽ khi bạn lồng ghép các lớp Generic vào nhau (Composition).

```java
// Lớp Đại lý Vận chuyển chứa 1 danh sách các Hộp
public class ShippingContainer<T> {
    // Thuộc tính là một Generic Interface (List) chứa kiểu T
    private List<Box<T>> boxes = new ArrayList<>();

    public void addBox(Box<T> box) {
        boxes.add(box);
    }

    public void printManifest() {
        System.out.println("Container has " + boxes.size() + " boxes.");
    }
}

// Ứng dụng thực tế
public class Main {
    public static void main(String[] args) {
        // Container chỉ chở Chuỗi
        ShippingContainer<String> textContainer = new ShippingContainer<>();
        
        Box<String> b1 = new Box<>(); b1.set("Book");
        Box<String> b2 = new Box<>(); b2.set("Laptop"); // Mặc dù là String nhưng dữ liệu là text "Laptop"
        
        textContainer.addBox(b1);
        textContainer.addBox(b2);
        // textContainer.addBox(new Box<Integer>()); // ❌ Compile Error! Bảo vệ an toàn tuyệt đối.
    }
}
```

## 10. Interview Questions

**1. [Kiến Trúc] Sự khác biệt giữa `class Box<T>` và việc dùng thẳng `class Box { private Object item; }` là gì, trong khi cả hai đều bị dịch thành `Object` ở Bytecode?**
- **Mục đích:** Hiểu sâu về lợi ích của Generics tại thời điểm Compile.
- **Giải thích / Trả lời:** Mặc dù Bytecode sinh ra y hệt nhau, nhưng việc dùng `Box<T>` giao cho Trình Biên Dịch (Compiler) nhiệm vụ Gác Cửa. Nó sẽ tự động kiểm tra xem dữ liệu bạn nhét vào có đúng kiểu `T` không, và TỰ ĐỘNG chèn lệnh Ép Kiểu (Casting) vào mã máy khi bạn gọi hàm `get()`. Nếu dùng `Object`, bạn phải tự kiểm tra và tự ép kiểu bằng tay, rất dễ dính `ClassCastException`.

**2. [Gotcha] Khai báo `private static T globalItem;` trong Generic Class bị cấm. Tại sao?**
- **Mục đích:** Bẫy kinh điển.
- **Giải thích / Trả lời:** Biến `static` thuộc về Lớp, không thuộc về Đối Tượng (Instance). Trong khi đó, tham số kiểu `<T>` chỉ được định hình khi ta KHIỂN TẠO đối tượng (ví dụ: `new Box<String>()`). Nếu biến là static, mọi object `<String>`, `<Integer>` đều phải chia sẻ chung nó, gây mâu thuẫn kiểu dữ liệu vô phương cứu chữa.

**3. [Mã Nguồn] Có thể dùng `instanceof` với tham số kiểu Generic không? VD: `if (obj instanceof T)`**
- **Mục đích:** Hiểu về giới hạn Runtime của Type Erasure.
- **Giải thích / Trả lời:** KHÔNG THỂ! Sẽ văng lỗi Compile. Vì tại Runtime, `T` không hề tồn tại (Nó đã bị Type Erasure xóa sạch). Toán tử `instanceof` chạy lúc Runtime nên nó không biết `T` là cái gì để so sánh. Bạn cũng không thể viết `if (obj instanceof List<String>)`, mà chỉ có thể viết `if (obj instanceof List<?>)`.

**4. [Hiệu Năng] C++ Templates tạo ra nhiều file nhị phân cho các kiểu khác nhau, Java Generics thì dùng Type Erasure. Cách nào tốt hơn?**
- **Mục đích:** Đánh giá hiểu biết thiết kế ngôn ngữ (Language Design Trade-offs).
- **Giải thích / Trả lời:** C++ Templates mang lại hiệu năng cao nhất (Không cần ép kiểu ngầm, giữ được Primitive Type) nhưng trả giá bằng "Code Bloat" (phình to dung lượng chương trình) và tốn thời gian biên dịch cực lâu. Java Type Erasure giữ cho dung lượng file `.class` nhỏ gọn, tiết kiệm bộ nhớ MetaSpace, nhưng đánh đổi bằng việc không hỗ trợ Primitive Types và mất thông tin phản chiếu (Reflection) lúc Runtime. Không có cái nào tốt tuyệt đối, chỉ là sự đánh đổi.

**5. [Design] Tham số kiểu `<T>` trong định nghĩa Class có thể có giới hạn không? (Ví dụ tôi chỉ muốn T là số)**
- **Mục đích:** Mở đường cho bài học Bounded Type Parameters.
- **Giải thích / Trả lời:** Có thể. Bạn không nhất thiết để `T` tự do. Bạn có thể ràng buộc nó bằng cú pháp `class Box<T extends Number>`. Khi đó, chỉ những class con của `Number` (như Integer, Double) mới được phép truyền vào. Nó giúp bạn gọi được các hàm của `Number` trên biến `item`.

## 11. Exercises

- **Basic:** Tạo một lớp `Triple<T, U, V>` chứa 3 giá trị (Left, Middle, Right). Viết các hàm getter, setter. Trong hàm `main`, khởi tạo nó với 3 kiểu khác biệt: `<String, Integer, Boolean>`.
- **Implementation:** Viết một lớp `GenericStack<E>` mô phỏng Ngăn xếp bằng cách nội hàm một `ArrayList<E>`. Viết hàm `push(E e)`, `E pop()`, `E peek()`, và `boolean isEmpty()`.
- **Debug:** Cố gắng khởi tạo một mảng Generic bằng tay: `E[] arr = new E[10];` bên trong class. Nhìn thấy lỗi đỏ của IDE, sau đó khắc phục bằng cách khai báo mảng `Object[] arr = new Object[10];` và ép kiểu. 

## 12. References & Cross References
- **See Also:** [94-Generic-Methods.md](94-Generic-Methods.md).
- **Prerequisites:** [92-Generics.md](92-Generics.md).
- **Official Documentation:** [Generic Types (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/types.html).
