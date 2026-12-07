```yaml
Difficulty: Advanced
Prerequisites:
  - 36-Polymorphism
  - 96-Type-Erasure
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Kiểm tra hiểu biết sâu về JVM bytecode & Type Erasure)
Production Importance: Medium (Quan trọng khi đọc StackTrace, Reflection và phân tích bytecode)
Java Version:
  - Java 5+
```

# 101 - Phương thức cầu nối (Bridge Methods) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Khi học về Type Erasure (Bài 96), bạn biết rằng tham số kiểu `<T>` bị xóa về `Object` (hoặc cận trên). Điều này dẫn đến một vấn đề kỹ thuật thú vị: nếu interface cha `Node<T>` sau khi erase có phương thức `setData(Object data)`, còn lớp con `IntegerNode implements Node<Integer>` ghi đè bằng `setData(Integer data)`, thì trong bytecode hai chữ ký này **khác nhau hoàn toàn** (Overload chứ không phải Override!).

Để bảo toàn tính đa hình (Polymorphism) mà vẫn giữ nguyên Type Erasure, trình biên dịch `javac` tự động sinh ra **Bridge Methods (Phương thức cầu nối)** gắn cờ `ACC_BRIDGE` và `ACC_SYNTHETIC`. Kết thúc bài học này, bạn sẽ hiểu cách `javac` tạo Bridge Method, cách kiểm tra bằng `javap -c -p`, cách phát hiện qua Reflection (`isBridge()`), và trường hợp Bridge Method sinh ra do Covariant Return Types.

---

## 2. Vấn đề đứt gãy Đa hình do Type Erasure

Xét đoạn mã Java chuẩn sau:
```java
public interface Node<T> {
    void setData(T data);
}

public class IntegerNode implements Node<Integer> {
    @Override
    public void setData(Integer data) {
        System.out.println("Set integer: " + data);
    }
}
```

Nếu chỉ áp dụng Type Erasure thuần túy lên từng kiểu:
```java
// Interface sau Erasure:
public interface Node {
    void setData(Object data);
}

// Lớp con nếu không có Bridge Method:
public class IntegerNode implements Node {
    public void setData(Integer data) { ... } // Tham số là Integer, KHÔNG KHỚP Object!
}
```
Trong JVM, chữ ký hàm phân biệt dựa trên kiểu tham số. Nếu thiếu hàm `setData(Object)`, lớp `IntegerNode` không thực sự triển khai hợp đồng của `Node`, dẫn tới gãy hoàn toàn cơ chế gọi đa hình qua interface `Node`.

---

## 3. Cơ chế giải quyết của Compiler: Synthetic Bridge Method

Để giữ cho tính đa hình hoạt động chính xác, `javac` âm thầm chèn thêm một **Bridge Method** vào `IntegerNode.class`:

```java
// Biểu diễn bytecode thực tế của IntegerNode:
public class IntegerNode implements Node {

    // 1. Phương thức gốc bạn viết
    public void setData(Integer data) {
        System.out.println("Set integer: " + data);
    }

    // 2. Bridge Method do javac tự sinh (mang cờ ACC_BRIDGE và ACC_SYNTHETIC)
    public /* bridge synthetic */ void setData(Object data) {
        // Ép kiểu tại runtime và bắc cầu gọi sang hàm gốc của lớp con
        this.setData((Integer) data);
    }
}
```

### Kiểm tra thực tế bằng `javap -c -p IntegerNode.class`
Khi chạy công cụ `javap -v` hoặc `javap -c -p`, bạn sẽ thấy 2 phương thức cùng tên `setData`:
- `public void setData(java.lang.Integer);`
- `public void setData(java.lang.Object);` có flags: **`ACC_PUBLIC, ACC_BRIDGE, ACC_SYNTHETIC`**, bên trong chứa chỉ thị `checkcast java/lang/Integer` rồi `invokevirtual setData:(Ljava/lang/Integer;)V`.

---

## 4. Execution Flow & Bẫy trong StackTrace

Xét tình huống trộn Raw Type với đa hình:
```java
Node<Integer> node = new IntegerNode();
Node rawNode = node; // Gán qua Raw type (cảnh báo unchecked)

rawNode.setData("Hello"); // Gọi setData(Object) thông qua đa hình
```
**Luồng thực thi tại runtime:**
1. Lời gọi `rawNode.setData("Hello")` gọi tới `Node.setData(Object)` trên đối tượng `IntegerNode`.
2. JVM điều phối động (dynamic dispatch) vào Bridge Method `IntegerNode.setData(Object)`.
3. Bên trong Bridge Method, lệnh `(Integer) data` thực thi trên chuỗi `"Hello"` và lập tức ném **`ClassCastException`**.
4. StackTrace lúc này có thể hiển thị lời gọi đi qua chính `IntegerNode.setData(IntegerNode.java:1)` — đó là lý do đôi khi bạn thấy StackTrace trỏ tới dòng số 1 của class dù dòng 1 là khai báo `package`/`class`.

---

## 5. Bridge Methods cho Covariant Return Types

Bridge Method không chỉ sinh ra vì Generics, mà còn xuất hiện từ Java 5 cho **Covariant Return Types** (lớp con ghi đè với kiểu trả về hẹp hơn lớp cha):

```java
class BaseFactory {
    public Object create() { return new Object(); }
}

class UserFactory extends BaseFactory {
    @Override
    public User create() { return new User(); } // Kiểu trả về thu hẹp từ Object -> User
}
```

Trong Java source code, bạn không được phép viết 2 hàm cùng tên, cùng tham số nhưng khác mỗi kiểu trả về. Tuy nhiên, **JVM bytecode phân biệt method descriptor bao gồm cả Return Type** (`()Ljava/lang/Object;` khác với `()LUser;`). Nhờ đặc điểm này của JVM, `javac` có thể đặt cả hàm `User create()` và bridge method `Object create()` (gọi lại `User create()`) song song bên trong `UserFactory.class`!

---

## 6. Time, Space & Thread Safety

- **Time Complexity:** Tốn thêm 1 bước chuyển tiếp lời gọi hàm ảo cực nhỏ khi gọi qua kiểu cha/interface erased; JIT Compiler (C2) dễ dàng **inline** trực tiếp Bridge Method trong hot path nên chi phí gần như bằng 0.
- **Space Complexity:** Mỗi phương thức ghi đè generic/covariant phát sinh thêm một entry phương thức nhỏ trong `.class`.
- **Thread Safety:** Không liên quan tới đồng bộ đa luồng.

---

## 7. Interview Questions

**1. [Internal] Bridge Method là gì và tại sao trình biên dịch `javac` bắt buộc phải sinh ra nó?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết gắn kết giữa Type Erasure và Polymorphism trong JVM.
- **Giải thích / Trả lời:** Bridge Method là phương thức ẩn (`ACC_BRIDGE`, `ACC_SYNTHETIC`) do trình biên dịch tự sinh trong lớp con khi lớp con ghi đè một phương thức generic của lớp cha/interface (với kiểu tham số cụ thể hơn) hoặc ghi đè với Covariant Return Type. Mục đích là để bảo toàn tính đa hình (dynamic dispatch) ở tầng JVM sau khi Type Erasure đã chuyển chữ ký hàm ở lớp cha thành `Object` hoặc bound.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng Bridge Method được viết thủ công bởi lập trình viên hoặc được JVM tạo động lúc chạy (thực tế là `javac` tạo sẵn lúc compile vào file `.class`).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới tác dụng phụ của Bridge Method trong ví dụ Raw Type: nhờ lệnh `checkcast` bên trong Bridge Method mà dữ liệu sai kiểu bị chặn ngay khi gọi qua raw reference thay vì lọt sâu vào logic bên trong lớp con.

**2. [Reflection] Khi quét `clazz.getDeclaredMethods()` bằng Reflection, tại sao thỉnh thoảng ta thấy 2 phương thức trùng tên cùng tồn tại và làm sao lọc bỏ Bridge Method?**
- **Mục đích của câu hỏi:** Xử lý sự cố thực tế khi viết framework, AOP, hoặc Reflection scanner.
- **Giải thích / Trả lời:** Vì `getDeclaredMethods()` trả về toàn bộ phương thức trong file `.class`, bao gồm cả các Bridge Method và Synthetic Method do compiler sinh ra (ví dụ vừa thấy `setData(Integer)` vừa thấy `setData(Object)`). Để nhận biết và bỏ qua chúng, gọi `method.isBridge()` (hoặc `method.isSynthetic()`).
- **Sai lầm hay gặp (Điểm trừ):** Viết thư viện validation hoặc Spring controller scanner qua Reflection nhưng quên lọc `!method.isBridge()`, dẫn tới xử lý/gắn route trùng lặp hoặc gắn nhầm kiểu `Object` lên metadata.
- **Điểm cộng (Bonus / How to impress):** Nêu tên lớp tiện ích **`BridgeMethodResolver`** nổi tiếng trong Spring Framework — được tạo ra chuyên để giải mã ngược từ một Bridge Method về đúng phương thức gốc nhằm đọc chính xác annotations (`@Transactional`, `@GetMapping`) khai báo trên hàm gốc!

**3. [JVM vs Java] Tại sao trong mã nguồn `.java` không được viết hai hàm cùng tên, cùng tham số và chỉ khác kiểu trả về, nhưng bên trong file `.class` lại tồn tại song song `User create()` và `Object create()`?**
- **Mục đích của câu hỏi:** Phân biệt quy tắc của Java Language Specification (JLS) và JVM Specification (JVMS).
- **Giải thích / Trả lời:** Theo luật ngôn ngữ Java (JLS), chữ ký phương thức (method signature) chỉ tính tên và danh sách kiểu tham số — không tính kiểu trả về — để tránh nhập nhằng khi người gọi bỏ qua kết quả trả về (`factory.create();`). Tuy nhiên, ở tầng JVM bytecode (JVMS), nhận diện phương thức (method descriptor) bao gồm cả **kiểu trả về** (`()LUser;` và `()Ljava/lang/Object;`). Chính nhờ sự khác biệt này, `javac` có thể phát hành cả hai phương thức vào cùng một file `.class` cho Bridge Methods và Covariant Return Types mà JVM verifier vẫn chấp nhận hợp lệ.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai rằng "trình biên dịch đổi tên hàm bridge thành một tên khác như `create$bridge`" (tên hàm vẫn giữ nguyên y hệt, chỉ khác descriptor!).
- **Điểm cộng (Bonus / How to impress):** Khuyến khích dùng `javap -c -p` kiểm chứng hai descriptor hoàn toàn giống tên `setData` hoặc `create`.

**4. [Language Design] Tại sao Java chấp nhận sinh thêm Bridge Methods và giữ Type Erasure thay vì bỏ Type Erasure hoàn toàn?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về đánh đổi kiến trúc và tương thích nhị phân ngược.
- **Giải thích / Trả lời:** Bỏ Type Erasure đòi hỏi thay đổi định dạng JVM để hỗ trợ Reified Generics, có nguy cơ phá vỡ **tương thích nhị phân ngược (Binary Backward Compatibility)** — khiến hàng triệu dòng bytecode/thư viện Java 1.4 cũ không tương tác mượt mà được với các collection và interface mới ở Java 5+. (Lưu ý: tách biệt rạch ròi khái niệm *Binary Backward Compatibility* với *Write Once, Run Anywhere* — tức tính đa nền tảng OS/CPU của bytecode!). Java chấp nhận sự phức tạp bổ sung ở `javac` (như Bridge Methods) để bảo vệ hệ sinh thái bytecode và giữ Metaspace gọn nhẹ.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn *Binary Backward Compatibility* (tương thích qua các phiên bản JDK) với *Write Once, Run Anywhere* (tính đa nền tảng).
- **Điểm cộng (Bonus / How to impress):** Đề cập tới việc JVM hiện đại xử lý Bridge Methods rất hiệu quả nhờ JIT inlining, nên cái giá runtime gần như bằng 0.

**5. [Debug] Vì sao StackTrace khi xảy ra `ClassCastException` đôi khi báo lỗi tại dòng số 1 của class (nơi chỉ có khai báo `public class ...`)?**
- **Mục đích của câu hỏi:** Kỹ năng đọc hiểu và truy vết lỗi trong production logs.
- **Giải thích / Trả lời:** Các phương thức tổng hợp do trình biên dịch sinh ra (`ACC_BRIDGE`, `ACC_SYNTHETIC`) không tương ứng với một dòng code cụ thể nào trong tệp `.java` gốc, nên bảng ánh xạ số dòng (`LineNumberTable`) thường gán nó về dòng khai báo lớp (dòng 1) hoặc vị trí gần nhất. Khi lời gọi qua Raw Type đi xuyên qua Bridge Method và thất bại ở lệnh `checkcast`, StackTrace sẽ hiển thị đúng dòng giả định này.
- **Sai lầm hay gặp (Điểm trừ):** Hoang mang cho rằng file `.class` bị lệch bản build với mã nguồn khi thấy stack trace báo dòng số 1 không có code.
- **Điểm cộng (Bonus / How to impress):** Nêu cách dùng `javap -l -c -p` để kiểm tra bảng `LineNumberTable` và xác nhận ngoại lệ phát sinh ngay trong Bridge Method.

---

## 8. Exercises

- **Basic:** Tạo `interface Box<T> { void put(T t); }` và `class StringBox implements Box<String>`. Biên dịch rồi dùng `javap -c -p StringBox` để quan sát cả hai hàm `put(String)` và bridge method `put(Object)` với cờ `ACC_BRIDGE, ACC_SYNTHETIC`.
- **Implementation (Reflection Filter):** Dùng Reflection duyệt qua `StringBox.class.getDeclaredMethods()`, in ra tên hàm, tham số, kết quả `m.isBridge()`, và `m.isSynthetic()`.
- **Debug (`Raw Type` Exception):** Tạo `Box<String> b = new StringBox(); Box raw = b; raw.put(Integer.valueOf(42));` để quan sát StackTrace ném `ClassCastException` từ chính Bridge Method.

---

## 9. References & Cross References

- **See Also:** [96-Type-Erasure.md](96-Type-Erasure.md), [103-Generic-Reflection.md](103-Generic-Reflection.md), [95-Generic-Interfaces.md](95-Generic-Interfaces.md).
- **Prerequisites:** [36-Polymorphism.md](../03-OOP/36-Polymorphism.md), [96-Type-Erasure.md](96-Type-Erasure.md).
- **Official Documentation:** [Effects of Type Erasure and Bridge Methods (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/bridgeMethods.html)
