```yaml
Difficulty: Advanced
Prerequisites:
  - 39-Polymorphism
  - 96-Type-Erasure
Estimated Reading Time: 40 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Đòi hỏi hiểu biết rất sâu về JVM)
Production Importance: Medium (Developer hiếm khi tự tay viết nó, nhưng cần hiểu để đọc StackTrace)
Java Version:
  - Java 5
```

# 101 - Cầu Nối Bí Mật (Bridge Methods) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Khi học về bài Type Erasure (Xóa Kiểu), bạn biết rằng mọi tham số `<T>` đều biến thành `Object`. Vậy nếu Lớp Cha có hàm `set(Object)`, Lớp Con lại ghi đè (Override) bằng hàm `set(Integer)`, thì theo luật của Java, đây KHÔNG PHẢI LÀ GHI ĐÈ, mà là NẠP CHỒNG (Overloading) vì chữ ký (Signature) khác nhau.
Nếu việc ghi đè bị phá vỡ, toàn bộ tính Đa hình (Polymorphism) của Java sẽ sụp đổ.
Để cứu rỗi sai lầm này, Compiler Java đã phải dùng một "Thủ đoạn bẩn" đằng sau lưng chúng ta: **Tự động sinh ra các Phương Thức Cầu Nối (Bridge Methods)**.
Kết thúc bài này, bạn sẽ tận mắt chứng kiến những mã nguồn ẩn (Synthetic code) trong file `.class`, hiểu được tại sao đôi khi StackTrace báo lỗi trên một dòng code mà bạn "Thề là mình không hề viết", và thấu hiểu tận cùng sự vá víu của Java Generics.

## 2. Anatomy of the Problem (Lỗ Hổng Sinh Tử)

Hãy xem xét kịch bản sau:

```java
// 1. GIAO DIỆN TỔNG QUÁT
public interface Node<T> {
    void setData(T data);
}

// 2. LỚP CON KẾ THỪA
public class IntegerNode implements Node<Integer> {
    @Override
    public void setData(Integer data) { // Ghi đè hàm của Cha
        System.out.println(data);
    }
}
```

Bây giờ, hãy nhìn dưới lăng kính của Type Erasure (Sau khi Compiler dịch):

```java
// BYTECODE CỦA GIAO DIỆN (T bị xóa thành Object)
public interface Node {
    void setData(Object data);
}

// BYTECODE CỦA LỚP CON
public class IntegerNode implements Node {
    public void setData(Integer data) {
        System.out.println(data);
    }
}
```

**🔥 VẤN ĐỀ CHÍ MẠNG LỘ DIỆN:**
Giao diện `Node` yêu cầu một hàm `setData(Object)`. Nhưng lớp `IntegerNode` lại cung cấp một hàm `setData(Integer)`.
Theo quy tắc OOP, hai hàm này khác tham số, nên Lớp Con **ĐÃ THẤT BẠI TRONG VIỆC GHI ĐÈ (OVERRIDE)**. Nó chỉ là Nạp chồng (Overload). 
Nếu không Ghi đè được, Lớp Con sẽ bị báo lỗi Compile vì "Thiếu phương thức của Interface". Tính Đa hình sụp đổ!

## 3. Core Concept (Cách Compiler Trám Lỗ Hổng)

Để sửa chữa, Trình biên dịch (Compiler) sẽ LÉN LÚT tạo ra một phương thức bổ sung (Synthetic Method) bên trong class `IntegerNode` mà không báo cho bạn biết.
Phương thức này được gọi là **Bridge Method**.

Bytecode THỰC TẾ của `IntegerNode` sẽ trông như thế này:
```java
public class IntegerNode implements Node {
    
    // 1. Hàm gốc của bạn (Giữ nguyên)
    public void setData(Integer data) {
        System.out.println(data);
    }

    // 2. HÀM CẦU NỐI (Compiler lén lút sinh thêm ra)
    // - Dùng để Đóng giả (Ghi đè) hàm của Interface.
    // - Có cờ (Flag) là ACC_SYNTHETIC và ACC_BRIDGE.
    public /* bridge synthetic */ void setData(Object data) {
        // Bên trong, nó tự ép kiểu và BẮC CẦU gọi lại hàm gốc của bạn!
        this.setData((Integer) data);
    }
}
```

Nhờ có cây cầu này:
1. `IntegerNode` đã hoàn thành nghĩa vụ Ghi đè (vì đã có hàm `setData(Object)`). Đa hình được cứu.
2. Ai gọi hàm của Interface (truyền Object vào), sẽ đi qua cây Cầu, bị Ép kiểu, và rót vào đúng hàm `Integer(data)`.

## 4. Execution Flow (Minh Họa Đa Hình)

Điều gì xảy ra khi bạn gọi Đa Hình?

```java
Node<Integer> n = new IntegerNode();
Node rawNode = n; // Cố tình gán kiểu thô (Raw Type)

rawNode.setData("Hello"); // Dùng biến Raw truyền Chuỗi String vào!
```

**Dòng chảy thực thi (Runtime):**
1. Lệnh gọi nhảy vào hàm `setData(Object data)` của biến `rawNode`.
2. Theo tính Đa hình, nó trỏ tới hàm Bridge `setData(Object data)` bên trong `IntegerNode`.
3. Hàm Bridge thực hiện lệnh: `this.setData((Integer) data);` -> Ép chữ "Hello" thành Integer.
4. 💥 **BÙM! `ClassCastException` nổ ngay lập tức bên trong Bridge Method**. Sự an toàn được bảo vệ tuyệt đối (Dù lỗi quăng ra hơi bất ngờ).

## 5. Time & Space Complexity
- **Time Complexity:** Có một độ trễ siêu nhỏ (gần như 0) vì mỗi lệnh gọi Đa hình phải nhảy thêm 1 nhịp qua Bridge Method (Method Delegation). JIT Compiler của Java thường Inlining (Gộp hàm) để triệt tiêu luôn độ trễ này.
- **Space Complexity:** Dung lượng file `.class` phình to một chút xíu vì mỗi khi bạn Override Generic Method, một hàm Bridge lại được sinh ra.

## 6. Lỗi Bí Ẩn Trong StackTrace

Nếu chương trình của bạn văng Exception, và bạn đọc Log (StackTrace) thấy dòng chữ:
`at IntegerNode.setData(IntegerNode.java:1) (Bridge method)`
Dù bạn mở source code ra và thề thốt rằng dòng số 1 chả có hàm nào như vậy, thì hãy nhớ đến bài học này. Đó là hàm vô hình do Compiler sinh ra để bảo vệ Generics.

## 7. Bridge Methods & Covariant Return Types

Cầu nối không chỉ sinh ra vì Tham Số, nó còn sinh ra vì **Kiểu Trả Về (Return Type)**.
Từ Java 5, Java cho phép Lớp Con được quyền thu hẹp Kiểu trả về (Covariant Return Type).
```java
class CloneableObj {
    public Object clone() { return new Object(); }
}

class User extends CloneableObj {
    @Override
    public User clone() { return new User(); } // Kiểu trả về thu hẹp thành User
}
```
Tại Bytecode, JVM không chấp nhận hàm Ghi đè có kiểu trả về khác nhau. Thế là Compiler lại phải đẻ ra 1 Bridge Method trả về `Object` và bắc cầu gọi hàm trả về `User`.

## 8. Thread Safety
Hoàn toàn không liên quan. Bridge Methods chỉ là thủ thuật vá víu cú pháp (Syntax workaround).

## 9. Interview Questions

**1. [Kiến Trúc] Bridge Method trong Java là gì? Tại sao phải sinh ra nó?**
- **Mục đích:** Hiểu sâu sắc về Type Erasure.
- **Giải thích / Trả lời:** Bridge Method là các phương thức ẩn (Synthetic) do Compiler tự động sinh ra trong Lớp con. Mục đích của nó là để BẢO TOÀN TÍNH ĐA HÌNH (Polymorphism) khi bị Type Erasure phá vỡ. Khi Lớp Cha bị Xóa Kiểu biến thành `Object`, Lớp Con xác định kiểu cụ thể sẽ không khớp chữ ký (Signature) với Cha. Bridge Method sinh ra hàm `Object` để ghi đè thành công Lớp Cha, bên trong nó tự ép kiểu và gọi lại hàm cụ thể của Lớp Con.

**2. [Mã Nguồn] Làm sao để biết một Method có phải là Bridge Method hay không lúc Runtime?**
- **Mục đích:** Kỹ năng Reflection.
- **Giải thích / Trả lời:** Trong lớp `java.lang.reflect.Method`, có một hàm tên là `isBridge()`. Bạn gọi `method.isBridge()` sẽ trả về `true` nếu đó là hàm bắc cầu. Ngoài ra, nó cũng thường mang cờ `isSynthetic()` (Hàm do máy sinh, không phải con người gõ).

**3. [Gotcha] Đoạn code sau có bị Lỗi Compile không: (1) Cùng tên hàm, (2) Cùng tham số, (3) KHÁC KIỂU TRẢ VỀ?**
```java
public void test(String a) {}
public int test(String a) { return 1; }
```
- **Mục đích:** Phân biệt luật Java Language và luật JVM.
- **Giải thích / Trả lời:** Trong code Java (.java), ĐÂY LÀ LỖI COMPILE! Java cấm Nạp chồng (Overload) dựa trên kiểu trả về. 
NHƯNG, dưới tầng Máy ảo JVM (.class), ĐIỀU NÀY LÀ HỢP LỆ! JVM phân biệt các hàm dựa trên MỌI THỨ (Cả Tên, Tham số lẫn Kiểu trả về). Chính nhờ kẽ hở này của JVM, Trình biên dịch mới có thể tạo ra các Bridge Methods nằm song song với hàm gốc mà không bị báo lỗi.

**4. [Bẫy] Nếu Type Erasure chỉ gây phiền toái và bắt Compiler đẻ ra cả đống Bridge Method rác, tại sao Java không từ bỏ Type Erasure đi cho rồi?**
- **Mục đích:** Thấu hiểu sự đánh đổi của Kiến trúc hệ thống.
- **Giải thích / Trả lời:** Từ bỏ Type Erasure đồng nghĩa với việc Java phải thay đổi cấu trúc Máy ảo (JVM) để JVM có thể hiểu được Generics (Reified Generics). Nếu làm vậy, hàng chục ngàn thư viện Java 1.4 cũ (không có Generics) sẽ không thể nào chạy được trên JVM mới. Triết lý sống còn của Java là "Write once, run anywhere" (Tương thích ngược 100%). Họ chấp nhận code của Compiler xấu đi một chút, để bảo vệ hệ sinh thái vĩ đại đã tồn tại trước đó.

**5. [Thực Chiến] Khi tôi Inspect mã nguồn của thư viện Spring bằng công cụ Decompiler, tôi thấy có 2 hàm y hệt nhau cùng tên `save` trong class `UserRepository`. Có phải thư viện bị lỗi không?**
- **Mục đích:** Ứng dụng thực tiễn của Bridge Method.
- **Giải thích / Trả lời:** Không hề. Đó là do công cụ Decompiler dịch thẳng từ file `.class` (Bytecode) sang mã Java. Hàm thứ nhất là hàm `save(User)` do con người viết, hàm thứ hai là `save(Object)` (Bridge Method) do Compiler sinh ra để khớp với Generic Interface `CrudRepository`.

## 10. Exercises

- **Basic:** Tạo class `Box<T>` có hàm `void set(T val)`. Lớp con `StringBox extends Box<String>` ghi đè hàm `set(String val)`. Biên dịch file này ra `.class`.
- **Implementation (Hacker):** Mở cửa sổ Terminal/Command Prompt. Dùng công cụ `javap` của JDK để tháo tung file Bytecode ở bài tập trên bằng lệnh: `javap -c -p StringBox.class`. Căng mắt ra tìm hàm `setData(java.lang.Object)`. Hãy chụp lại và ăn mừng vì bạn vừa tìm ra bí mật của Java.
- **Debug:** Trong `StringBox`, cố tình tạo một hàm mới tên là `void set(Object val)`. Lúc này Compiler sẽ văng lỗi `Name clash`. Bạn vừa tự tay xây một cái cầu, và nó đâm sầm vào cái cầu mà Compiler dự định xây! Giải thích hiện tượng.

## 11. References & Cross References
- **See Also:** [96-Type-Erasure.md](96-Type-Erasure.md).
- **Prerequisites:** [39-Polymorphism.md](../03-OOP/39-Polymorphism.md), [96-Type-Erasure.md](96-Type-Erasure.md).
- **Official Documentation:** [Bridge Methods (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/bridgeMethods.html).
