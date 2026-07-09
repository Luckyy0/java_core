```yaml
Difficulty: Basic
Prerequisites:
  - 34-OOP-Concepts
  - 39-Polymorphism
  - 54-Collections-Overview
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Bắt buộc phải nắm để code)
Production Importance: Extreme (Không thể code Java hiện đại nếu thiếu Generics)
Java Version:
  - Java 5 (Khai sinh Generics)
  - Java 7 (Diamond Operator `<>`)
```

# 92 - Tổng Quan Về Generics (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước năm 2004 (Java 4 trở về trước), lập trình viên Java luôn sống trong nỗi ám ảnh mang tên `ClassCastException`. Mỗi lần lôi một đồ vật ra khỏi `Collection`, họ phải nhắm mắt "ép kiểu" (Casting) và cầu nguyện rằng đồ vật đó đúng là thứ họ nghĩ.
Sự ra đời của **Generics (Kiểu Dữ Liệu Tham Số Hóa)** trong Java 5 đã thay đổi lịch sử ngôn ngữ này mãi mãi.
Kết thúc bài này, bạn sẽ hiểu được động lực to lớn đằng sau sự ra đời của Generics, cách nó mang lại sự an toàn tuyệt đối lúc biên dịch (Compile-time Type Safety), và nắm bắt được các quy ước đặt tên kinh điển như `<T>`, `<E>`, `<K>`, `<V>`.

## 2. Anatomy of Generics (Giải Phẫu)

**Cú pháp khai báo cơ bản (Diamond Operator):**
```java
// Từ Java 7, trình biên dịch đủ thông minh để tự suy ra kiểu ở vế phải (Diamond <>)
List<String> names = new ArrayList<>();
```

**Mục Đích (Purpose):**
Generics sinh ra để giải quyết 2 bài toán lớn:
1. **Type Safety (An toàn kiểu dữ liệu):** Bắt lỗi sai kiểu ngay lúc gõ code (Compile-time), thay vì để ứng dụng sụp đổ lúc đang chạy (Runtime).
2. **Elimination of Casts (Loại bỏ ép kiểu thủ công):** Code sạch hơn, ngắn hơn, không còn những dòng `(String) list.get(0)` xấu xí.
3. **Generic Algorithms (Thuật toán tổng quát):** Viết một hàm `sort()` duy nhất có thể sắp xếp cả mảng String, Integer, hay User.

## 3. Core Concept (Khái Niệm Cốt Lõi: Lỗ Hổng Quá Khứ)

Để hiểu sâu Generics, ta phải quay về quá khứ xem Java 1.4 thảm họa thế nào.

**Thời kỳ Đồ Đá (Pre-Generics):**
Khi bạn tạo một `ArrayList`, bản chất nó là một mảng `Object[]`. Vì `Object` là tổ tiên của muôn loài, bạn có thể nhét BẤT CỨ THỨ GÌ vào cái túi đó.
```java
List oldList = new ArrayList();
oldList.add("Hello");     // Nhét một Chuỗi
oldList.add(new File(""));// Lỡ tay nhét một File
oldList.add(99);          // Lỡ tay nhét một Số

// Khi lấy dữ liệu ra, bạn bị ép buộc phải ÉP KIỂU (Casting) bằng tay
String s1 = (String) oldList.get(0); // Chạy tốt!
String s2 = (String) oldList.get(1); // 💥 CRASH RUNTIME: ClassCastException! File không thể ép thành String.
```

**Kỷ nguyên Hiện Đại (Generics):**
Bạn dán nhãn `<String>` cho cái túi. Trình biên dịch (Compiler) sẽ trở thành người bảo vệ gác cửa nghiêm ngặt.
```java
List<String> modernList = new ArrayList<>();
modernList.add("Hello");
// modernList.add(99); // ❌ LỖI COMPILE NGAY LẬP TỨC: Không cho phép build code!

// Không cần ép kiểu nữa
String s = modernList.get(0);
```

## 4. Key Naming Conventions (Quy Ước Đặt Tên)

Khi bạn mở mã nguồn Java, bạn sẽ thấy vô vàn các chữ cái viết hoa nằm trong dấu ngoặc nhọn `<>`. Đây không phải là ngữ pháp bắt buộc của Java, mà là **Quy ước toàn cầu (Best Practices)** để code dễ đọc:

- **`<T>` (Type):** Bất kỳ kiểu dữ liệu nào. Dùng phổ biến khi định nghĩa Class hoặc Method (VD: `class Box<T>`).
- **`<E>` (Element):** Dùng độc quyền cho các cấu trúc Tập Hợp (Collections). Đại diện cho một "Phần tử" bên trong túi (VD: `interface List<E>`).
- **`<K, V>` (Key, Value):** Dùng cho các cấu trúc Bản Đồ / Từ Điển (VD: `interface Map<K, V>`).
- **`<N>` (Number):** Dùng khi thao tác giới hạn với các con số.
- **`<S, U, V, v.v.>`:** Nếu dùng nhiều Generic Type liên tiếp nhau, người ta dùng các chữ cái lân cận `T`.

## 5. Time & Space Complexity (Chi Phí Generics)

Generics trong Java là một "Cú lừa ngoạn mục" (Chúng ta sẽ học sâu ở bài *Type Erasure*).
- **Time Complexity:** O(1). Không có bất kỳ độ trễ hay overhead nào khi ứng dụng chạy. Vì Compiler đã dịch mọi thứ về `Object` và tự động chèn lệnh Casting giùm bạn ở tầng mã máy.
- **Space Complexity:** O(1). Hoàn toàn không tốn thêm byte RAM nào để lưu trữ thông tin về `<String>` hay `<Integer>` khi chương trình đang chạy.

## 6. Memory Impact (Tác Động Bộ Nhớ & Hạn Chế)

Vì Generics không tồn tại ở lúc Runtime, Java có một HẠN CHẾ CHÍ MẠNG: **Generics KHÔNG THỂ đi kèm với Kiểu Nguyên Thủy (Primitive Types).**

*Bạn không bao giờ có thể viết:*
```java
List<int> numbers = new ArrayList<int>(); // ❌ Báo lỗi
```
*Bắt buộc phải dùng Lớp Bao Bọc (Wrapper Class):*
```java
List<Integer> numbers = new ArrayList<>(); // ✅ Hợp lệ
```
Hệ lụy của việc này là sự lãng phí Memory khủng khiếp (Memory Overhead). Một số `int` chiếm 4 bytes. Nhưng một `Integer` Object chiếm đến 16 bytes (Object Header) + 4 bytes dữ liệu = 20 bytes! Mảng `List<Integer>` 1 triệu phần tử sẽ ngốn RAM gấp 5 lần mảng `int[]`.
👉 *(Lưu ý: Dự án Project Valhalla của Java trong tương lai đang cố gắng sửa chữa khuyết điểm lịch sử này).*

## 7. Thread Safety (An Toàn Đa Luồng)

Generics là cơ chế của Trình Biên Dịch (Compile-time feature), nó thuộc về mảng **Kiểm tra Cú Pháp (Syntax & Type Checking)**. Do đó, nó hoàn toàn KHÔNG LIÊN QUAN gì đến Thread-Safety.
Một `List<String>` sinh ra bởi `new ArrayList<>()` vẫn sẽ văng `ConcurrentModificationException` như thường nếu bị hai luồng tranh cướp.

## 8. Execution Flow (Bản chất ngầm định)

Khi bạn viết:
```java
List<String> list = new ArrayList<>();
list.add("Java");
String name = list.get(0);
```

Dòng chảy biên dịch (Compilation Flow) biến code của bạn thành Bytecode y hệt như thời Java 1.4:
```java
// Bytecode Decompiled
List list = new ArrayList(); // <String> BỊ XÓA BỎ HOÀN TOÀN
list.add("Java");
String name = (String) list.get(0); // Compiler TỰ ĐỘNG CHÈN LỆNH ÉP KIỂU
```
Đây chính là khái niệm **Type Erasure (Xóa Kiểu)** - Nền tảng kiến trúc sâu sắc nhất của Java Generics.

## 9. Code Example (Thực Hành Cơ Bản)

Sức mạnh của Generics không chỉ dừng ở `Collection`. Bạn có thể tự tạo ra "Cái túi ma thuật" của riêng mình.

```java
// Một lớp Generic chấp nhận BẤT KỲ loại dữ liệu nào (Chữ T)
public class MagicBox<T> {
    private T item;

    public void pack(T item) {
        this.item = item;
    }

    public T open() {
        return this.item;
    }

    public static void main(String[] args) {
        // Hộp chứa Chuỗi
        MagicBox<String> stringBox = new MagicBox<>();
        stringBox.pack("Secret Message");
        String msg = stringBox.open(); // Không cần ép kiểu!

        // Hộp chứa Số
        MagicBox<Integer> intBox = new MagicBox<>();
        intBox.pack(999);
        Integer num = intBox.open(); // Không cần ép kiểu!
    }
}
```

## 10. Interview Questions

**1. [Cơ Bản] Mục đích chính của Generics trong Java là gì?**
- **Mục đích:** Kiểm tra kiến thức nền.
- **Giải thích / Trả lời:** Generics sinh ra với 2 mục đích tối thượng: (1) Cung cấp sự an toàn kiểu dữ liệu lúc biên dịch (Compile-time Type Safety), giúp phát hiện lỗi sai kiểu ngay lúc gõ code thay vì chờ ứng dụng crash lúc runtime. (2) Loại bỏ việc ép kiểu thủ công (Casting) mệt mỏi và rủi ro.

**2. [Cú Pháp] Ký hiệu `List<String> list = new ArrayList<>();` gọi là gì? Từ phiên bản Java nào nó ra đời?**
- **Mục đích:** Nắm bắt lịch sử và tính năng Java.
- **Giải thích / Trả lời:** Cặp dấu ngoặc nhọn rỗng `<>` ở vế phải được gọi là **Diamond Operator (Toán tử kim cương)**. Nó được giới thiệu từ **Java 7**. Mục đích của nó là Type Inference (Tự động suy luận kiểu), giúp lập trình viên không cần lặp lại chữ `<String>` ở vế phải, làm code ngắn gọn hơn.

**3. [Kiến Trúc] Tại sao Java không cho phép dùng kiểu nguyên thủy (như `int`, `double`) làm tham số Generic (ví dụ `List<int>`)?**
- **Mục đích:** Đánh giá hiểu biết về Type Erasure.
- **Giải thích / Trả lời:** Vì cơ chế cốt lõi của Java Generics là Type Erasure (Xóa Kiểu). Lúc biên dịch ra Bytecode, chữ `<T>` bị xóa bỏ và ép ngược về kiểu tổ tiên là `Object`. Vì `Object` là một Reference Type (Con trỏ), nó chỉ có thể trỏ tới các Đối Tượng trên Heap, không thể chứa được giá trị Nguyên Thủy (Primitive) nằm trên Stack (như `int` hay `double`). Do đó bắt buộc phải dùng Lớp Bao Bọc (Wrapper Classes như `Integer`, `Double`).

**4. [Bẫy Lỗi] Đoạn code sau có báo lỗi biên dịch không? `List<Object> list = new ArrayList<String>();`**
- **Mục đích:** Trắc nghiệm tính Đa hình (Polymorphism) trong Generics.
- **Giải thích / Trả lời:** SẼ BÁO LỖI COMPILE! Đây là lỗi kinh điển nhất. Mặc dù `String` kế thừa `Object`, nhưng `List<String>` **KHÔNG HỀ KẾ THỪA** `List<Object>`. Generics trong Java mang tính chất Invariant (Bất biến). Nếu cho phép khai báo như vậy, bạn có thể gọi `list.add(new Integer(5))` (vì biến là List<Object>), gây hỏng toàn bộ mảng ArrayList<String> ban đầu.

**5. [Thực Chiến] Bạn có một biến kiểu cũ `List oldList = new ArrayList()`. Bạn lấy oldList gán cho biến `List<String> newList = oldList;`. Chuyện gì sẽ xảy ra?**
- **Mục đích:** Hiểu về Raw Types và cảnh báo của trình biên dịch.
- **Giải thích / Trả lời:** Đoạn code vẫn biên dịch thành công và chạy được (Vì tính tương thích ngược của Java). Tuy nhiên, Trình biên dịch sẽ ném ra một cảnh báo vàng (Warning) có tên là: `Unchecked assignment`. Đây là quả bom nổ chậm, vì nếu trong `oldList` lỡ chứa một số `Integer`, khi bạn gọi `newList.get(0)`, ứng dụng sẽ sụp đổ với `ClassCastException` dù bạn đang dùng Generics. *Best practice: Tuyệt đối không dùng Raw Types.*

## 11. Exercises

- **Basic:** Tạo một class `Pair<K, V>`. Class này chứa 2 thuộc tính private là `key` (kiểu K) và `value` (kiểu V). Viết constructor, getter, setter. Trong hàm main, tạo một Pair chứa `<String, Integer>` đại diện cho tên sinh viên và điểm số.
- **Debug:** Viết đoạn code tạo ra 1 `List` không có Generics (Raw Type). Nhét vào đó 1 chữ "Hello" và 1 số 10. Dùng vòng lặp For-Each: `for(String s : list)` để in ra màn hình. Quan sát ứng dụng sụp đổ (Crash) để nhớ mãi lý do tại sao Generics ra đời.

## 12. References & Cross References
- **See Also:** [93-Generic-Classes.md](93-Generic-Classes.md), [96-Type-Erasure.md](96-Type-Erasure.md).
- **Prerequisites:** [39-Polymorphism.md](../03-OOP/39-Polymorphism.md).
- **Official Documentation:** [Generics (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/index.html).
