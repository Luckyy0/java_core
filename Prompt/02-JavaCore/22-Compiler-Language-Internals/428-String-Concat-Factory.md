```yaml
Difficulty: Hard
Prerequisites:
  - 137-String-Pool
  - 138-StringBuilder-Buffer
  - 425-invokedynamic
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Medium (Hỏi xoáy về tối ưu chuỗi)
Production Importance: High (Hiểu tại sao không cần StringBuilder ở Java mới)
Java Version:
  - Java 9+ (JEP 280)
```

# 428 - Ma Thuật Nối Chuỗi (String Concat Factory) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bao nhiêu năm nay, sách giáo khoa dạy Java nào cũng ghi một câu châm ngôn: *"Tuyệt đối không dùng dấu `+` để nối chuỗi trong vòng lặp hoặc nối quá nhiều biến. Hãy dùng `StringBuilder`"*.

Sự thật là trước Java 9, trình biên dịch `javac` sẽ dịch `a + b + c` thành một cái `StringBuilder` ẩn (Syntactic Sugar - Bài 424). Vấn đề là nếu nối 3 biến, nó `new StringBuilder()`, dùng xong vứt. Nếu vòng lặp 1 triệu lần, nó sinh ra 1 triệu cái `StringBuilder` rác, làm GC nổ tung.

Nhưng từ **Java 9 (Năm 2017) với JEP 280**, quy tắc này ĐÃ THAY ĐỔI HOÀN TOÀN. Java áp dụng vũ khí nguyên tử `invokedynamic` vào việc nối chuỗi!

Kết thúc bài học, bạn sẽ hiểu JEP 280 làm thay đổi bộ mặt của thao tác phổ biến nhất thế giới như thế nào, và khi nào thì bạn CHÍNH THỨC có thể vứt bỏ `StringBuilder`.

---

## 2. Kẻ Thay Thế StringBuilder (JEP 280)

Xem xét đoạn mã sau:
```java
public String makeMessage(String name, int age) {
    return "User: " + name + ", Age: " + age;
}
```

**Từ Java 8 trở về trước:**
`javac` dịch đoạn code trên thành:
```java
// Byte-code Decompiled
return new StringBuilder()
    .append("User: ").append(name)
    .append(", Age: ").append(age)
    .toString();
```
(Nhược điểm: Rất nhiều mảng byte rác được cấp phát bên trong `StringBuilder`).

**Từ Java 9 trở đi:**
`javac` vứt bỏ hoàn toàn vụ sinh mã cồng kềnh trên. Nó chỉ sinh ra **ĐÚNG MỘT LỆNH BẰNG CHỮ (invokedynamic)**.
Lệnh INDY này mang theo 1 chuỗi công thức (Recipe): `User: \u0001, Age: \u0001`.
Và nó nhờ cái Xưởng (Factory) tên là **`StringConcatFactory.makeConcatWithConstants`** để hoàn thiện.

---

## 3. StringConcatFactory Làm Việc Thế Nào?

Lúc JVM chạy, gặp lệnh INDY, `StringConcatFactory` bắt đầu vận hành (Chỉ 1 lần duy nhất cho mỗi dòng code nối chuỗi):

1. Nó phân tích công thức: Cần nối 2 String tĩnh ("User: ", ", Age: ") với 2 biến động (name, age).
2. Nó kiểm tra xem biến nào là Kiểu nguyên thủy (Primitive: `int` age) và biến nào là Object. 
3. Nếu dùng `StringBuilder` cũ, khi nối số `int`, hệ thống phải chuyển `int` sang Chuỗi (Gây tốn RAM) rồi mới append. Nhưng `StringConcatFactory` thì dùng những thuật toán cấp thấp của C++ (Nằm sâu dưới JVM) để nhét trực tiếp cái số `int` đó thành các ký tự ASCII vào thẳng cái Mảng byte của String đích, không thèm qua bước đệm tạo chuỗi phụ!
4. Cuối cùng, nó trả về một `MethodHandle` (Một đường ống siêu tốc) để lệnh INDY gọi. Những lần chạy sau, INDY cứ thế nhét dữ liệu vào đầu ống, đầu kia văng ra String mới. Rác sinh ra gần như bằng **ZERO**.

Tốc độ Benchmark: JEP 280 làm cho toán tử `+` nhanh hơn `StringBuilder` viết tay từ 3-4 lần, và tiết kiệm RAM rác lên tới 5 lần!

---

## 4. Vậy Tôi Có Được Vứt Bỏ StringBuilder Không?

**Câu trả lời là: Nửa Đúng, Nửa Sai.**

**TRƯỜNG HỢP ĐÚNG (NÊN VỨT BỎ): Nối chuỗi liền một mạch.**
```java
// ĐỪNG VIẾT THẾ NÀY NỮA
StringBuilder sb = new StringBuilder();
sb.append("Hi ").append(user.getName()).append(", you have ").append(msgCount).append(" messages.");
return sb.toString();

// HÃY VIẾT THẾ NÀY (Nhờ Java 9+)
return "Hi " + user.getName() + ", you have " + msgCount + " messages.";
```
Tốc độ toán tử `+` bây giờ vô địch, code lại vô cùng dễ đọc.

**TRƯỜNG HỢP SAI (VẪN BẮT BUỘC DÙNG StringBuilder): Nối chuỗi trong Vòng lặp.**
```java
// TỘI ÁC TÀY TRỜI (Kể cả Java 21)
String result = "";
for (String word : words) {
    result = result + word; // INDY vẫn bị gọi N lần, và tạo ra N String mới (Bất biến)
}
```
Mặc dù INDY tối ưu việc gộp `a + b`, nhưng nó **KHÔNG THỂ DỰ ĐOÁN** được vòng lặp chạy bao nhiêu lần. Cứ mỗi lần lặp, vòng lặp tạo ra một object String mới, vứt String cũ đi. Độ phức tạp bộ nhớ là O(N^2).
Với vòng lặp, **BẮT BUỘC** bạn vẫn phải khai báo `StringBuilder` ở ngoài vòng lặp, và dùng `.append()` bên trong.

---

## 5. Interview Questions

**1. [Ngôn Ngữ/Hiệu Năng] Bạn viết một dòng code nối chuỗi `String sql = "SELECT * FROM users " + "WHERE id = " + userId;`. Nếu tôi compile đoạn code này bằng JDK 8, sau đó mang file `.class` qua chạy trên máy ảo JDK 11, nó có được hưởng lợi từ tính năng `invokedynamic` không?**
- **Giải thích**: 
**KHÔNG! Lại là vấn đề Future-proofing của Java.**
- Bản chất `invokedynamic` (INDY) là do **Trình biên dịch `javac`** gắn vào file `.class`.
- File `.class` biên dịch từ JDK 8 đã bị dính chặt với mã byte-code `new StringBuilder()`. Khi mang sang JDK 11, máy ảo JDK 11 vẫn đọc cái byte-code cũ đó, và nó VẪN KHỞI TẠO `StringBuilder` (Chậm).
- Để hưởng lợi, bạn BẮT BUỘC phải **BIÊN DỊCH LẠI (Re-compile)** từ Source code `.java` lên thành file `.class` mới bằng công cụ `javac` của JDK 9 trở lên. Lúc này `javac` mới chịu chèn lệnh INDY vào file `.class`. 
Ngược lại, nếu bạn compile bằng JDK 11 (Có INDY), bạn vĩnh viễn không thể mang file `.class` đó chạy ngược trên Máy ảo Java 8 (Sẽ văng lỗi UnsupportedClassVersionError).

---

## 6. References & Cross References
- **See Also**: [138-StringBuilder-Buffer.md](../02-Java-Language/18-Strings.md), [425-invokedynamic.md](425-invokedynamic.md).
- **Concept**: StringConcatFactory, JEP 280, Syntactic Sugar transition to invokedynamic.
