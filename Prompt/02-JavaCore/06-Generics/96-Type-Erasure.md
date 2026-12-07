```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 93-Generic-Classes
Estimated Reading Time: 40 min
Estimated Practice Time: 25 min
Interview Frequency: Extreme (Câu hỏi cốt lõi nhất về cơ chế bên dưới Java Generics)
Production Importance: High (Giải thích các giới hạn runtime, overload clash và bẫy ClassCastException)
Java Version:
  - Java 5 (Type Erasure)
  - Java 16–21 LTS (Pattern Matching với Generic Types & Record Patterns)
```

# 96 - Xóa kiểu tại thời điểm biên dịch (Type Erasure) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Mặc dù bạn viết `List<String>` hay `Box<Integer>` trong mã nguồn Java, tại thời điểm thực thi (runtime), JVM lại chạy các lớp này mà không gán thông tin `<String>` hay `<Integer>` vào từng đối tượng trên Heap. Cơ chế chuyển đổi này của trình biên dịch `javac` được gọi là **Type Erasure (Xóa kiểu)**.

Kết thúc bài học này, bạn sẽ nắm vững:
- Quy trình 3 bước của Type Erasure và lý do lịch sử (tương thích nhị phân ngược từ Java 1.4 lên Java 5).
- Sự phân biệt quan trọng: thông tin nào **bị xóa trên instance** lúc runtime và thông tin nào **vẫn được giữ lại trong thuộc tính `Signature` của file `.class`** (dùng cho Reflection — Bài 103).
- Luật chính xác của toán tử `instanceof` và **Generic Record Patterns (Java 21)** theo JLS §15.20.2.

---

## 2. Cơ chế hoạt động của Type Erasure

Khi biên dịch mã nguồn Java có Generics thành Bytecode (`.class`), trình biên dịch `javac` thực hiện 3 công việc chính:

1. **Thay thế tham số kiểu bằng cận trên (Upper Bound Substitution):**
   - Nếu là tham số không ràng buộc `<T>`: thay thế `T` bằng `Object`.
   - Nếu có ràng buộc `<T extends Number>`: thay thế `T` bằng `Number`.
   - Nếu có đa ràng buộc `<T extends Number & Comparable<T>>`: thay thế `T` bằng cận đầu tiên bên trái (`Number`).
2. **Chèn lệnh ép kiểu (`checkcast`) tự động:** Ở các điểm đọc dữ liệu trả về từ thành viên generic, `javac` chèn sẵn lệnh ép kiểu về kiểu cụ thể (ví dụ `(String)`) để bảo đảm an toàn kiểu cho người gọi.
3. **Sinh Bridge Methods (Phương thức cầu nối):** Tự động tạo các phương thức ẩn (`ACC_BRIDGE`, `ACC_SYNTHETIC`) khi lớp con ghi đè phương thức từ lớp cha/interface có tham số kiểu cụ thể (chi tiết tại Bài 101).

---

## 3. Lý do lịch sử: Tương thích ngược (Backward Compatibility)

Khi Java 5 chuẩn bị ra mắt Generics năm 2004, đã tồn tại khối lượng khổng lồ thư viện và hệ thống doanh nghiệp biên dịch trên Java 1.4 trở về trước sử dụng raw types (`List`, `Map`). Nếu thay đổi định dạng JVM và Collections để ép JVM quản lý Reified Generics tách biệt ở runtime (như tạo `List<String>` không tương thích với `List`), toàn bộ mã bytecode cũ sẽ không thể tương tác trực tiếp với mã mới mà không biên dịch lại.

Lựa chọn **Type Erasure** giữ nguyên mô hình runtime của JVM để:
- Mã Java 1.4 cũ và mã Java 5+ mới chạy song song trong cùng một JVM và truyền `Collection` qua lại cho nhau được (nhờ hỗ trợ Raw Types).
- Không phát sinh hiện tượng **Code Bloat** (chỉ có 1 file `ArrayList.class` duy nhất trong Metaspace).

---

## 4. Minh họa biến đổi ở tầng Bytecode

**Mã nguồn Java:**
```java
public class Box<T> {
    private T data;
    public void set(T data) { this.data = data; }
    public T get() { return data; }
}

// Sử dụng:
Box<String> box = new Box<>();
box.set("Hello");
String s = box.get();
```

**Bytecode tương đương (sau Type Erasure):**
```java
public class Box {
    private Object data;
    public void set(Object data) { this.data = data; }
    public Object get() { return data; }
}

// Tại điểm gọi:
Box box = new Box();
box.set("Hello");
String s = (String) box.get(); // Compiler tự động chèn lệnh ép kiểu
```

Trường hợp có **Bounded Type (`<T extends Number>`)**:
```java
public class MathBox<T extends Number> {
    private T value;
    public double doubleValue() { return value.doubleValue(); }
}
// Sau Erasure -> field `private Number value;` (thay vì Object) nên gọi thẳng `Number.doubleValue()`.
```

---

## 5. Điều gì bị xóa và điều gì vẫn được giữ lại?

Một hiểu lầm phổ biến là *"Type Erasure xóa sạch mọi dấu vết Generics khỏi file `.class`"*. Thực tế cần phân biệt rạch ròi 2 mức:

1. **Bị xóa ở tầng Instance lúc Runtime:**
   - Khi thực thi `new ArrayList<String>()`, bản thân object `ArrayList` trên Heap **không lưu** thông tin phần tử là `String`. Gọi `list.getClass()` chỉ trả về `ArrayList.class`, giống hệt `new ArrayList<Integer>()`.
   - Không thể viết `new T()`, `new T[10]`, hoặc `static T field`.
2. **Vẫn được lưu lại trong `.class` (`Signature` attribute):**
   - Trong khai báo lớp (`class UserRepo extends BaseRepo<User>`), khai báo field (`private List<String> tags`), hoặc chữ ký tham số/trả về của method (`public Map<String, Integer> getScores()`), `javac` **vẫn ghi giữ** metadata Generics vào thuộc tính **`Signature`** của file `.class` để trình biên dịch ở module khác và Reflection API đọc được (chi tiết tại Bài 103).

---

## 6. Quy tắc chính xác của `instanceof` và Generic Record Patterns (JLS §15.20.2)

### 6.1. Khi nào `instanceof` với Generics hợp lệ và khi nào bị lỗi biên dịch?
Theo đặc tả ngôn ngữ Java (JLS §15.20.2), toán tử `instanceof` **không** được phép kiểm tra thông tin kiểu không tồn tại ở runtime (non-reifiable type), **trừ khi kiểu tĩnh (static type) của biến đang kiểm tra đã chứng minh được tham số kiểu đó chắc chắn hợp lệ**:

```java
// 1. HỢP LỆ (Biên dịch thành công!):
// Vì kiểu tĩnh của `list` đã là List<String>, nên nếu thực sự là ArrayList thì chắc chắn phải là ArrayList<String>.
List<String> list = new ArrayList<>();
if (list instanceof ArrayList<String> arrList) {
    // Hợp lệ cả dạng instanceof truyền thống lẫn Pattern Matching!
}

// 2. LỖI COMPILE:
// Vì kiểu tĩnh là Object, tại runtime JVM không thể phân biệt ArrayList<String> với ArrayList<Integer>.
Object obj = getUnknownObject();
// if (obj instanceof ArrayList<String>) { } // Lỗi: illegal generic type for instanceof

// CÁCH ĐÚNG khi kiểm tra từ Object / Raw type: dùng Unbounded Wildcard `<?>`
if (obj instanceof ArrayList<?> anyList) {
    System.out.println("Là ArrayList kích thước: " + anyList.size());
}
```

### 6.2. `[Java 21 LTS]` Generic Record Patterns
Tương tự với Record Patterns (JEP 440):
```java
record Box<T>(T value) {}

void inspect(Box<String> typedBox, Object unknownObj) {
    // Hợp lệ: `typedBox` đã có kiểu tĩnh Box<String>
    if (typedBox instanceof Box<String>(var str)) {
        System.out.println(str.toUpperCase());
    }

    // Với `Object`: phải dùng Box<?> (hoặc suy luận type parameter từ wildcard)
    if (unknownObj instanceof Box<?>(var val)) {
        System.out.println("Giá trị bên trong: " + val);
    }
}
```

---

## 7. Time & Space Complexity

- **Time Overhead:** Phát sinh thêm một lệnh ép kiểu (`checkcast`) cực nhẹ tại điểm đọc dữ liệu; JIT Compiler (C2) thường tối ưu hóa và loại bỏ phần kiểm tra dư thừa ở hot paths.
- **Space Overhead:** `O(1)` — không lưu metadata kiểu trên từng instance, và chỉ nạp một lớp bytecode duy nhất cho mọi biến thể tham số kiểu.

---

## 8. Thread Safety

Type Erasure là bước chuyển đổi mã nguồn của trình biên dịch trước khi chạy nên không ảnh hưởng hay cung cấp cơ chế bảo vệ đa luồng nào.

---

## 9. Interview Questions

**1. [Architecture] Type Erasure là gì và tại sao Java không dùng Reified Generics giống C#?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết nền tảng về đánh đổi thiết kế ngôn ngữ của Java.
- **Giải thích / Trả lời:** Type Erasure là quá trình trình biên dịch xóa bỏ tham số kiểu `<T>` (thay bằng `Object` hoặc bound đầu tiên), chèn sẵn các lệnh ép kiểu (`checkcast`), và sinh bridge methods để tạo bytecode tương thích với JVM cũ. Sun Microsystems chọn hướng này vào năm 2004 (Java 5) để đảm bảo **tương thích nhị phân ngược (binary backward compatibility)** cho hệ sinh thái Java 1.4 khổng lồ đã tồn tại, đồng thời tránh Code Bloat như C++ Templates. C# ra mắt sau nên sớm bổ sung hỗ trợ Reified Generics trực tiếp vào CLR từ .NET 2.0.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời rằng JVM hoàn toàn không thể làm Reified Generics về mặt kỹ thuật, thay vì hiểu đó là sự đánh đổi để giữ tương thích ngược và giảm kích thước bytecode.
- **Điểm cộng (Bonus / How to impress):** Đề cập tới thuộc tính `Signature` vẫn được giữ trong file `.class` cho declarations (nền tảng của Reflection/Spring/Jackson) và định hướng của **Project Valhalla**.

**2. [Gotcha] Hai phương thức sau nằm chung một lớp có biên dịch được không? Tại sao?**
```java
public void print(List<String> list) {}
public void print(List<Integer> list) {}
```
- **Mục đích của câu hỏi:** Kiểm tra hệ quả của Type Erasure đối với Method Overloading.
- **Giải thích / Trả lời:** **Lỗi biên dịch (`name clash: both methods have same erasure`)!** Sau khi áp dụng Type Erasure, cả hai phương thức đều có chữ ký bytecode giống hệt nhau là `print(Ljava/util/List;)V`. JVM không phân biệt được chúng lúc liên kết lời gọi nên `javac` chặn lỗi ngay từ khi biên dịch.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng hai kiểu `List<String>` và `List<Integer>` khác nhau nên có thể overload bình thường.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra ngoại lệ thú vị: hai phương thức có tham số erasure trùng nhau vẫn không hợp lệ trong Java, ngay cả khi cố thay đổi kiểu trả về — trong khi ở tầng JVM `.class`, trình biên dịch lại dùng sự khác biệt về kiểu trả về để đặt Bridge Methods cạnh hàm gốc (xem Bài 101).

**3. [JLS / Gotcha] Trong đoạn `List<String> list = new ArrayList<>();`, câu lệnh `if (list instanceof ArrayList<String>)` có bị lỗi biên dịch không?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu chính xác JLS §15.20.2 thay vì học vẹt "cấm dùng Generics với instanceof".
- **Giải thích / Trả lời:** **Không lỗi — biên dịch và chạy hoàn toàn hợp lệ!** Lý do là kiểu tĩnh của `list` đã là `List<String>`, nên theo hệ thống kiểu của Java, bất kỳ instance `ArrayList` nào gán vào biến `list` đều đã được đảm bảo (hoặc an toàn không cần kiểm tra thêm `<String>` tại runtime) chỉ cần kiểm tra `checkcast`/`instanceof ArrayList` ở runtime. Câu lệnh chỉ bị cấm khi kiểm tra đối với tham số kiểu không chứng minh được từ kiểu tĩnh, ví dụ `Object obj = ...; if (obj instanceof ArrayList<String>)`.
- **Sai lầm hay gặp (Điểm trừ):** Học thuộc lòng máy móc "mọi câu lệnh `instanceof` chứa `<String>` đều báo lỗi compile".
- **Điểm cộng (Bonus / How to impress):** Giải thích cách viết chuẩn khi nhận vào `Object`: dùng `if (obj instanceof ArrayList<?> al)` (với wildcard `<?>` là reifiable type theo JLS) hoặc kết hợp **Record Pattern** `if (obj instanceof Box<?>(var v))` ở Java 21+.

**4. [Coding] Nếu không thể gọi `new T[]`, làm thế nào tạo một mảng có kiểu `T[]` đúng chuẩn cho thư viện?**
- **Mục đích của câu hỏi:** Kiểm tra kỹ năng thiết kế mảng tổng quát an toàn.
- **Giải thích / Trả lời:** Có 2 cách chuẩn: (1) Nếu phải trả ra mảng `T[]` thật sự với đúng kiểu runtime (như `List.toArray(T[] a)` hoặc `Collection.toArray(IntFunction<T[]> generator)` từ Java 11), hãy nhận `Class<T>` và cấp phát bằng `Array.newInstance(clazz, size)`, hoặc nhận hàm khởi tạo `IntFunction<T[]> generator` (ví dụ `String[]::new`); (2) Nếu chỉ dùng nội bộ bên trong một cấu trúc dữ liệu đóng kín (như `ArrayList` dùng `Object[] elementData`), tạo `Object[]` rồi ép kiểu khi đọc ra phần tử, tuyệt đối không trả thẳng `(T[]) new Object[n]` ra ngoài API công khai vì sẽ gây `ClassCastException` cho người gọi!
- **Sai lầm hay gặp (Điểm trừ):** Đề xuất viết `public static <T> T[] createArray(int n) { return (T[]) new Object[n]; }` rồi gán kết quả vào `String[] arr = createArray(5)` — dòng gán sẽ ném `ClassCastException` ngay tại điểm gọi!
- **Điểm cộng (Bonus / How to impress):** Nhắc tới `Collection.toArray(IntFunction<T[]>)` trong Java 11+: `list.toArray(String[]::new)` — vừa sạch vừa reified an toàn 100%.

**5. [Comparison] Tại sao mảng (`String[]`) có thể phát hiện lỗi gán sai kiểu bằng `ArrayStoreException` lúc runtime, còn `List<String>` lại không?**
- **Mục đích của câu hỏi:** Phân biệt **Reified Arrays** vs **Erased Generics**.
- **Giải thích / Trả lời:** Mảng trong Java mang tính **Reified** (biết chính xác kiểu phần tử tại runtime: `String[].class` khác `Object[].class`) và **Covariant** (`String[]` là kiểu con của `Object[]`). Do đó `Object[] arr = new String[2]; arr[0] = 10;` biên dịch được và bị JVM ném `ArrayStoreException` ngay lúc gán. Ngược lại, Generics mang tính **Erased** (trên instance mất `<String>`) và **Invariant** — nên nếu trộn kiểu thông qua raw type, JVM không biết đối tượng `ArrayList` vốn là `<String>` lúc ghi, mà chỉ nổ `ClassCastException` khi đọc ra ép kiểu.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn thuật ngữ "Mảng là bất biến (Invariant)" hay "Mảng cũng bị Type Erasure".
- **Điểm cộng (Bonus / How to impress):** Kết nối tới lý do **Effective Java Item 28 ("Prefer lists to arrays")**: mảng phát hiện lỗi muộn lúc runtime (`ArrayStoreException`), còn Generics kết hợp List phát hiện ngay lúc compile.

---

## 10. Exercises

- **Basic (`Overload Name Clash`):** Thử viết hai phương thức `void handle(List<String> a)` và `void handle(List<Double> a)` trong cùng một lớp, quan sát lỗi biên dịch `same erasure` và giải thích nguyên nhân.
- **Implementation (`instanceof` JLS vs Generic Array Bug):**
  1. Thử nghiệm `List<String> s = new ArrayList<>(); boolean ok = s instanceof ArrayList<String>;` so với `Object o = s; boolean fail = o instanceof ArrayList<String>;` để kiểm chứng quy tắc JLS §15.20.2.
  2. Thử viết hàm `(T[]) new Object[n]` trả về ra ngoài `String[] arr = badArray(5);` để tận mắt thấy `ClassCastException` tại điểm nhận, sau đó sửa bằng `IntFunction<T[]> generator` (`String[]::new`).

---

## 11. References & Cross References

- **See Also:** [101-Bridge-Methods.md](101-Bridge-Methods.md), [102-Heap-Pollution.md](102-Heap-Pollution.md), [103-Generic-Reflection.md](103-Generic-Reflection.md), [30-Pattern-Matching.md](../02-Java-Language/30-Pattern-Matching.md).
- **Prerequisites:** [92-Generics.md](92-Generics.md).
- **Official Documentation:**
  - [Type Erasure (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
  - [JLS §15.20.2 Type Comparison Operator instanceof](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.20.2)
