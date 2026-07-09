```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 38-Inheritance
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: High (Rất thường gặp khi viết API và Thư viện)
Java Version:
  - Java 5
```

# 97 - Ký Tự Đại Diện (Wildcards) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Một trong những cú sốc lớn nhất của người mới học Java là khi họ nhận ra: **`List<String>` không phải là class con của `List<Object>`**. Đặc tính này gọi là *Invariance (Bất biến)*. Nó khiến cho việc viết các hàm tổng quát (Ví dụ: Hàm in ra màn hình bất cứ loại List nào) trở nên bất khả thi nếu chỉ dùng những kiến thức Generics cơ bản.
Để giải cứu tình huống này, Java sinh ra **Ký Tự Đại Diện (Wildcard `?`)**.
Kết thúc bài này, bạn sẽ nắm bắt được ý nghĩa sâu xa của dấu chấm hỏi `<?>` thần thánh, cách mở rộng biên giới (Upper Bound) và thu hẹp biên giới (Lower Bound) của kiểu dữ liệu, chuẩn bị hành trang để tiếp thu nguyên lý PECS vĩ đại ở bài sau.

## 2. Anatomy of Wildcards (Giải Phẫu Dấu Chấm Hỏi)

Dấu chấm hỏi `?` trong Java mang ý nghĩa: **"Một kiểu dữ liệu nào đó, nhưng tôi không biết nó là gì" (Unknown Type)**.
Nó được chia làm 3 hình thái (3 cấp độ):

1. **Unbounded Wildcard (`<?>`):** Tự do tuyệt đối.
   - Ví dụ: `List<?>` -> "Một danh sách chứa một thứ gì đó".
2. **Upper Bounded Wildcard (`<? extends T>`):** Bị chặn trên.
   - Ví dụ: `List<? extends Number>` -> "Một danh sách chứa một thứ gì đó, NHƯNG thứ đó phải là Number hoặc con cháu của Number (Integer, Double...)".
3. **Lower Bounded Wildcard (`<? super T>`):** Bị chặn dưới.
   - Ví dụ: `List<? super Integer>` -> "Một danh sách chứa một thứ gì đó, NHƯNG thứ đó phải là Integer, hoặc các bậc tổ tiên của Integer (Number, Object)".

## 3. Core Concept (Khắc Phục Sự Bất Biến - Invariance)

**Bài toán:** Bạn muốn viết một hàm in ra tất cả phần tử của bất kỳ List nào.
```java
// BẠN NGHĨ (Nhưng Lỗi):
public void printList(List<Object> list) { ... }

// Khi gọi:
List<String> names = Arrays.asList("A", "B");
printList(names); // 💥 LỖI COMPILE! List<String> không ném vào được List<Object>.
```

**Cách giải quyết bằng Wildcard Unbounded (`<?>`):**
```java
// CÁCH ĐÚNG:
public void printList(List<?> list) { 
    // Dù không biết list chứa gì, nhưng chắc chắn nó là Object.
    for(Object obj : list) {
        System.out.println(obj);
    }
}

printList(names); // ✅ HỢP LỆ! List<?> chấp nhận MỌI LOẠI LIST.
```

## 4. Key Rules (Luật Giới Hạn Quyền Lực)

Dùng Wildcard mở ra cánh cửa Đa hình, nhưng đi kèm với một **Lời Nguyền Bị Mất Quyền Ghi (Mất khả năng thêm dữ liệu)**.

### Hiệu ứng của Bị chặn trên (Upper Bound - `? extends T`):
Bạn có một túi chứa các loại Trái Cây, hoặc Táo, hoặc Cam: `List<? extends Fruit>`.
- **Quyền Đọc (Read):** TUYỆT VỜI! Bạn thò tay vào bốc ra, chắc chắn 100% nó là `Fruit`. Code `Fruit f = list.get(0)` hợp lệ.
- **Quyền Ghi (Write):** BỊ CẤM TUYỆT ĐỐI! Tại sao? Vì Compiler không biết chính xác List này đang chứa Táo hay chứa Cam. Nếu nó là List Táo, mà bạn gọi `list.add(new Orange())`, hệ thống sẽ nổ tung. Do đó, Java cấm bạn `add` bất cứ thứ gì (trừ `null`).

### Hiệu ứng của Bị chặn dưới (Lower Bound - `? super T`):
Bạn có một túi chứa Táo, hoặc tổ tiên của Táo (Trái Cây, Object): `List<? super Apple>`.
- **Quyền Đọc (Read):** TỒI TỆ! Bạn thò tay bốc ra, nó có thể là Apple, có thể là Fruit, cũng có thể là Object. Trình biên dịch không biết, nên nó bắt buộc trả về kiểu cao nhất là `Object`. Bạn bị mất hết các hàm riêng của Táo.
- **Quyền Ghi (Write):** TUYỆT VỜI! Vì túi này chắc chắn có thể chứa Táo, nên bạn hoàn toàn được phép gọi `list.add(new Apple())` (Thậm chí nhét con cháu của Táo vào cũng được).

*(Chi tiết về lúc nào xài cái nào sẽ được đẩy lên mức nghệ thuật ở Bài 98-PECS).*

## 5. Time & Space Complexity
Wildcard là khái niệm thuần túy thuộc về **Compile-time**.
- **Time/Space Overhead:** Hoàn toàn bằng 0. Khi chạy, Type Erasure sẽ bôi xóa toàn bộ các dấu `?`, `? extends`, `? super` trở về thành `Object` (hoặc chặn trên). Bytecode không khác biệt so với mã không dùng Wildcard.

## 6. Execution Flow (Type Erasure Trên Wildcard)

```java
// Mã Của Bạn
public void process(List<? extends Number> list) {
    Number n = list.get(0);
}

// Bytecode (Sau Erasure)
public void process(List list) {
    // Vì giới hạn trên là Number, Erasure xóa thành Number thay vì Object.
    Number n = (Number) list.get(0);
}
```

## 7. Thread Safety (Không Liên Quan)
Wildcards không mang đặc tính bảo vệ bộ nhớ chung. Nếu truyền `List<?>` vào nhiều thread, việc đồng bộ hóa bằng khóa (`synchronized`) hoặc Concurrent Collections vẫn là bắt buộc.

## 8. Ứng Dụng Trong Thực Tế (API Design)

Khi bạn viết một Thư viện hoặc một Framework cho hàng ngàn người dùng, Wildcard là bắt buộc. Điển hình là hàm `copy` của lớp `java.util.Collections`:

```java
// Copy phần tử từ src sang dest.
// src: Cần Đọc ra -> Dùng ? extends T. (Nguồn cung cấp dữ liệu T, hoặc con của T).
// dest: Cần Ghi vào -> Dùng ? super T. (Nơi chứa dữ liệu phải nhận được T).
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    // Ruột hàm copy...
}
```

## 9. Interview Questions

**1. [Khái Niệm] Đâu là điểm khác biệt lớn nhất giữa `<T>` (Type Parameter) và `<?>` (Wildcard)?**
- **Mục đích:** Phân định rõ chức năng của 2 công cụ.
- **Giải thích / Trả lời:** 
  - `<T>` (Tham số kiểu) dùng để ĐỊNH NGHĨA. (Ví dụ: Định nghĩa Class `Box<T>`, hay Hàm `public <T> T get()`). Nó đại diện cho một kiểu CHÍNH XÁC. Bạn có thể dùng `T` để khởi tạo biến, ép kiểu, làm kiểu trả về.
  - `<?>` (Wildcard) dùng để SỬ DỤNG. (Ví dụ: Làm tham số hàm `void print(List<?> list)`). Nó đại diện cho một kiểu KHÔNG XÁC ĐỊNH. Bạn không thể viết `? obj = new ?()` hay gọi hàm trả về `?`.

**2. [Bẫy Lỗi] Đoạn code này có hợp lệ không: `List<?> list = new ArrayList<String>(); list.add("Hello");`**
- **Mục đích:** Đánh giá hiểu biết Lời nguyền quyền Ghi.
- **Giải thích / Trả lời:** KHÔNG HỢP LỆ (Lỗi Compile ở dòng 2). Dòng 1 hợp lệ vì `List<?>` nhận mọi túi đồ. Nhưng ngay khi nó biến thành túi `?`, Java Compiler đóng băng quyền `add()`. Bởi vì biến `list` đang đại diện cho "Một thứ gì đó không biết", nếu lỡ nó đang trỏ tới một túi `ArrayList<Integer>` (điều hoàn toàn hợp lệ) mà bạn lại `add("Hello")` thì sẽ hỏng mất mảng. Do đó, cấm tuyệt đối add dữ liệu (trừ `null`).

**3. [Cấu Trúc] Tại sao Java không hỗ trợ `<? super T>` ở cấp độ Class (Ví dụ: `class Box<? super String>`)?**
- **Mục đích:** Ranh giới của Wildcard.
- **Giải thích / Trả lời:** Wildcard chỉ được dùng trong Biến, Tham số hàm, Kiểu trả về. Nó TUYỆT ĐỐI CẤM dùng để định nghĩa tên Class. Định nghĩa Class thì phải dùng cái tên cụ thể (`<T>`).

**4. [Kiến Trúc] Trong Wildcard, tại sao `? extends T` (Upper Bound) lại cho quyền Đọc (Read) mà không cho Ghi (Write)?**
- **Mục đích:** Sơ bộ chuẩn bị cho PECS.
- **Giải thích / Trả lời:** Khi túi chứa "T, hoặc con cháu của T". Khi bốc ra (Read), dù là con cháu nào thì theo tính đa hình (Polymorphism), nó LUÔN CÓ THỂ gán cho một biến kiểu `T`. Rất an toàn. Ngược lại khi nhét vào (Write), bạn không biết chính xác túi này đang giữ mảng chuyên biệt cho thằng con nào. Ví dụ túi là `List<Dog>`, bạn không thể nhét một con `Cat` vào chỉ vì cả hai đều là `extends Animal`. Java khóa quyền Ghi.

**5. [Thực Chiến] Đôi khi ta thấy `List<Object>` và `List<?>`. Chúng có gì khác nhau khi làm tham số của một hàm?**
- **Mục đích:** Phân biệt Invariance và Wildcard.
- **Giải thích / Trả lời:** 
  - `void print(List<Object> list)`: Rất hà khắc. Hàm này CHỈ NHẬN vào duy nhất một cái túi khai báo chính xác chữ `<Object>`. Truyền túi `List<String>` sẽ bị chửi sấp mặt.
  - `void print(List<?> list)`: Vô cùng thân thiện. Hàm này nhận BẤT CỨ cái túi nào bạn truyền vào. Đổi lại, khi xài bên trong hàm, bạn chỉ có thể lấy dữ liệu ra dạng `Object` và không được add thêm gì.

## 10. Exercises

- **Basic:** Khai báo một hàm `void processNumbers(List<? extends Number> list)`. Trong `main`, khởi tạo 2 list: 1 `List<Integer>` và 1 `List<Double>`. Truyền cả hai vào hàm `processNumbers` để thấy tính đa hình của Wildcard. Thử truyền `List<String>` để thấy Compiler gác cổng ra sao.
- **Implementation:** Viết một hàm `static double sumOfList(List<? extends Number> list)`. Dùng vòng lặp for lấy từng con số ra, cộng dồn giá trị `n.doubleValue()` và trả về kết quả.
- **Debug:** Viết khai báo: `List<? super Integer> list = new ArrayList<Number>();`. Thử gọi hàm `list.add(10);` (Hợp lệ). Sau đó thử gọi hàm `list.add(10.5);` (Một số Double) và xem lỗi gì xảy ra (Vì nó chỉ chấp nhận nhét Integer hoặc lớp con của Integer vào).

## 11. References & Cross References
- **See Also:** [98-PECS.md](98-PECS.md).
- **Prerequisites:** [38-Inheritance.md](../03-OOP/38-Inheritance.md), [92-Generics.md](92-Generics.md).
- **Official Documentation:** [Wildcards (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html).
