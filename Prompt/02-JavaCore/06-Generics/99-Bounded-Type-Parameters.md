```yaml
Difficulty: Medium
Prerequisites:
  - 93-Generic-Classes
  - 96-Type-Erasure
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - Java 5
```

# 99 - Tham Số Kiểu Bị Ràng Buộc (Bounded Type Parameters) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Khi bạn định nghĩa một Generic Class `class Box<T>`, chữ `T` mặc định là tự do tuyệt đối. Người ta có thể truyền vào String, Integer, hay thậm chí là một Object `Car` vô nghĩa nào đó. Nhưng nếu bạn đang viết một thuật toán Toán học, bạn CHỈ MUỐN `T` phải là Số (Number).
**Bounded Type Parameters (Tham số kiểu bị ràng buộc)** chính là hàng rào bảo vệ. Nó giới hạn biên giới của `<T>` ngay tại thời điểm **ĐỊNH NGHĨA** Lớp hoặc Phương thức.
Kết thúc bài này, bạn sẽ phân biệt được sự khác nhau giữa `<T extends X>` và `<? extends X>`, cách gom nhóm đa ràng buộc (Multiple Bounds) bằng ký hiệu `&`, và lý do Type Erasure lại yêu thích Bounded Type.

## 2. Anatomy of Bounded Type Parameters (Giải Phẫu)

**Cú pháp khai báo:**
```java
// Giới hạn chữ T BẮT BUỘC phải là Number hoặc con cháu của Number
public class MathBox<T extends Number> {
    private T value;

    public MathBox(T value) {
        this.value = value;
    }

    public double getDouble() {
        // Nhờ extends Number, ta có thể TỰ TIN GỌI HÀM của class Number!
        return value.doubleValue(); 
    }
}
```

**Mục Đích (Purpose):**
1. **Kiểm soát đầu vào:** Chặn đứng việc user khởi tạo `new MathBox<String>()` ngay lúc biên dịch.
2. **Kích hoạt hàm của Lớp Cha:** Nếu chỉ dùng `T` tự do, Compiler coi `T` là `Object`. Bạn chỉ gọi được `toString()`, `hashCode()`. Bằng cách ràng buộc `<T extends Number>`, Compiler cho phép bạn gọi toàn bộ các hàm có sẵn trong class `Number` trên đối tượng `T`.

## 3. Core Concept (Multiple Bounds - Đa Ràng Buộc)

Điều gì xảy ra nếu bạn muốn `T` vừa phải là con của `Number`, lại VỪA phải Implement interface `Comparable`? 
Java cung cấp cú pháp Đa Ràng Buộc (Multiple Bounds) bằng dấu và `&`.

```java
// T vừa là Number, vừa là Comparable
public class AdvancedMathBox<T extends Number & Comparable<T>> {
    private T value1;
    private T value2;

    public boolean isFirstBigger() {
        // Gọi được hàm compareTo của interface Comparable
        return value1.compareTo(value2) > 0;
    }
}
```

**Quy tắc Đa Ràng Buộc (Kinh Điển):**
1. Nếu bạn có vừa Class vừa Interface trong cụm `&`, **Class BẮT BUỘC PHẢI ĐỨNG ĐẦU TIÊN**.
   - ✅ Hợp lệ: `<T extends Number & Comparable>`
   - ❌ LỖI COMPILE: `<T extends Comparable & Number>`
2. Java không hỗ trợ đa kế thừa Class, do đó bạn CHỈ ĐƯỢC PHÉP có TỐI ĐA 1 Class trong cụm `&`. Phần còn lại bắt buộc phải là Interfaces.

## 4. Key Difference (Phân biệt Bounded Type và Wildcards)

Rất nhiều người mới nhầm lẫn giữa `<T extends Number>` và `<? extends Number>`.

- **`<T extends Number>` (Tham số bị ràng buộc):** Dùng ở vị trí **KHAI BÁO/ĐỊNH NGHĨA** (Định nghĩa Lớp, định nghĩa Hàm). Nó sinh ra cái tên `T` để bạn có thể gọi T, dùng T nhiều lần bên trong ruột code.
- **`<? extends Number>` (Ký tự đại diện Wildcard):** Dùng ở vị trí **SỬ DỤNG** (Khai báo biến, tham số hàm). Bạn lười không thèm đặt tên cho nó (vì có dùng lại nó đâu), chỉ biết nó là túi đồ chứa cái gì đó kế thừa Number.

## 5. Execution Flow (Type Erasure Trên Bounded Types)

Bounded Type ảnh hưởng cực lớn đến quá trình Dịch mã (Type Erasure) của Compiler.
- Nếu là `<T>` tự do: Compiler xóa thành `Object`.
- Nếu là `<T extends Number>`: Compiler **XÓA THÀNH `Number`**.
- Nếu là Đa ràng buộc `<T extends Number & Comparable>`: Compiler **XÓA THÀNH KIỂU NẰM NGOÀI CÙNG BÊN TRÁI** (Tức là `Number`). Nếu bên trong ruột hàm có lệnh gọi `compareTo`, Compiler sẽ tự động chèn lệnh Ép kiểu `(Comparable)` ngay trước lệnh đó.

## 6. Time & Space Complexity
Giống hệt các tính năng Generics khác, mọi ràng buộc được giải quyết ở tầng Trình biên dịch (Compile-time).
- Runtime không hề phải làm thêm bất kỳ phép tính nào để kiểm tra biên giới. Overhead là O(1) do bị Type Erasure xóa sạch.

## 7. Memory Impact (Tối ưu hóa nhờ Biên giới)
Vì Type Erasure dịch `<T extends Number>` thành `Number`, những class sử dụng tham số này sẽ tiết kiệm được 1 lệnh Ép kiểu ngầm (Casting) từ `Object` về `Number` ở tầng Bytecode. Mã máy sinh ra ngắn gọn hơn và sát với thực tế lưu trữ bộ nhớ hơn.

## 8. Code Example (Siêu Hàm Tìm Max)

Đây là ví dụ kinh điển nhất mọi thời đại về Bounded Type Parameters trên một Generic Method. Viết một hàm tìm số lớn nhất trong mảng, nhưng mảng đó có thể chứa bất cứ thứ gì có khả năng So Sánh (Comparable).

```java
public class Algorithm {
    
    // T BẮT BUỘC phải là một kiểu có khả năng TỰ SO SÁNH với chính nó
    public static <T extends Comparable<T>> T findMax(T[] array) {
        if (array == null || array.length == 0) return null;

        T max = array[0];
        for (int i = 1; i < array.length; i++) {
            // Tự tin gọi compareTo vì ta đã có ràng buộc
            if (array[i].compareTo(max) > 0) {
                max = array[i];
            }
        }
        return max;
    }

    public static void main(String[] args) {
        Integer[] nums = {10, 5, 20};
        System.out.println(findMax(nums)); // ✅ OK (Integer kế thừa Comparable)

        String[] names = {"Alice", "Zack", "Bob"};
        System.out.println(findMax(names)); // ✅ OK (String kế thừa Comparable)
        
        // File[] files = {new File("A"), new File("B")};
        // findMax(files); // ❌ LỖI COMPILE! (File không kế thừa Comparable)
    }
}
```

## 9. Interview Questions

**1. [Kiến Trúc] Tại sao không có cú pháp `class Box<T super Integer>` (Lower Bound) khi định nghĩa tham số kiểu?**
- **Mục đích:** Đánh giá hiểu biết sâu về ranh giới Generics.
- **Giải thích / Trả lời:** Trong Java, từ khóa `super` CHỈ ĐƯỢC DÙNG cho Wildcards (`? super Integer`). Trình thiết kế ngôn ngữ Java cố tình KHÔNG hỗ trợ `<T super X>` ở cấp độ Khai báo. Tại sao? Vì nó vô nghĩa. Nếu bạn chặn dưới là `Integer`, thì T có thể là `Integer`, `Number`, `Object`. Cuối cùng T có những hàm gì? Trình biên dịch không thể biết được giới hạn trên của T là ai (ngoài Object), dẫn đến việc bạn chỉ gọi được mỗi các hàm của class `Object`. Thế thì thà dùng thẳng `<T>` (mặc định trỏ về Object) cho nhanh. Ràng buộc `extends` cung cấp cho bạn Hàm của Lớp Cha, còn ràng buộc `super` không mang lại lợi ích gọi hàm nào cả.

**2. [Gotcha] Khai báo `<T extends ClassA & ClassB>` có hợp lệ không? Tại sao?**
- **Mục đích:** Kiểm tra quy tắc đa ràng buộc.
- **Giải thích / Trả lời:** KHÔNG HỢP LỆ. Java là ngôn ngữ Đơn Kế Thừa (Single Inheritance) đối với Class. Bạn không bao giờ có thể tạo ra một Lớp nào vừa kế thừa ClassA lại vừa kế thừa ClassB được. Do đó Compiler cấm ngay lập tức. Đa ràng buộc chỉ cho phép tối đa 1 Class (phải nằm ở vị trí đầu tiên), và n cái Interfaces phía sau.

**3. [Mã Nguồn] Trong Đa Ràng Buộc `<T extends Number & Runnable>`, Type Erasure sẽ biến `T` thành cái gì?**
- **Mục đích:** Hiểu thuật toán của Type Erasure.
- **Giải thích / Trả lời:** Trình biên dịch Java xử lý sự lười biếng bằng cách lấy CHỮ ĐẦU TIÊN BÊN TRÁI. Nghĩa là `T` sẽ bị Erasure biến thành `Number`. Bất kỳ lúc nào bạn gọi hàm `run()` của `Runnable` trên biến đó, Compiler sẽ tự động chèn 1 lệnh ép kiểu lén lút: `((Runnable) t).run()`. Đây là lý do Java ép Class phải đứng trước Interface trong cú pháp `&`.

**4. [Basic] Ràng buộc `<T extends Object>` có khác gì `<T>` không?**
- **Mục đích:** Lý thuyết cơ bản.
- **Giải thích / Trả lời:** Hoàn toàn giống hệt nhau. Khi bạn viết `<T>`, Java ngầm hiểu đó là `<T extends Object>`.

**5. [Thực Chiến] Bạn có hàm `static <T extends Number> void print(T num)`. Nếu gọi `print(new Integer(5))`, biến T sẽ là kiểu gì?**
- **Mục đích:** Type Inference kết hợp Bounded Types.
- **Giải thích / Trả lời:** Nhờ Type Inference, Trình biên dịch nhìn thấy tham số thực tế là `Integer`, nó sẽ gán `T = Integer`. Và nó kiểm tra xem `Integer` có extends `Number` không? Có. Thế là hợp lệ. Code sẽ được compile thành công.

## 10. Exercises

- **Basic:** Tạo class `Car` và `Bike`. Tạo interface `Engine`. Cho 2 class implement `Engine`. Sau đó, tạo một generic class `Garage<T extends Engine>`. Thử tạo 1 object Garage chứa Car, 1 object Garage chứa Bike. Cuối cùng thử tạo Garage chứa `String` và nhìn thấy lỗi.
- **Implementation:** Viết một hàm static `printListIfMatch` nhận vào 2 tham số: Một `List<T>` và một đối tượng `T target`. Bằng Generic Method, hãy giới hạn `T` bắt buộc phải `extends Comparable<T>`. Hàm sẽ duyệt mảng, nếu `list.get(i).compareTo(target) == 0`, in phần tử đó ra.
- **Architecture (Khó):** Tạo một Interface `Identifiable` có hàm `Long getId()`. Tạo một Interface `Auditable` có hàm `String getCreatedBy()`. Viết một class Base `Entity` implement cả 2 interface trên. Tạo một Generic Method `<T extends Identifiable & Auditable> void saveLog(T entity)` và gọi cả 2 hàm lấy ID và lấy Người Tạo.

## 11. References & Cross References
- **See Also:** [100-Recursive-Type-Bounds.md](100-Recursive-Type-Bounds.md).
- **Prerequisites:** [97-Wildcards.md](97-Wildcards.md), [96-Type-Erasure.md](96-Type-Erasure.md).
- **Official Documentation:** [Bounded Type Parameters (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/bounded.html).
