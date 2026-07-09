# 02 - Trình nạp lớp (Class Loader Subsystem)

## 1. Purpose

Chương này đi sâu vào cửa ngõ đầu tiên của JVM: **Class Loader Subsystem (Hệ thống nạp lớp)**.
Mục tiêu là hiểu rõ quá trình JVM tìm kiếm, nạp và khởi tạo một file `.class` vào bộ nhớ. Đặc biệt, chúng ta sẽ mổ xẻ cơ chế bảo mật cực kỳ nổi tiếng của Java: **Mô hình ủy quyền (Delegation Model)**. Đây là kiến thức cốt lõi để sửa các lỗi đau đầu như `ClassNotFoundException` khi làm việc với các hệ thống lớn như Spring Boot hay Tomcat.

## 2. Prerequisite

- Nắm vững kiến trúc tổng quan ở chương `01-JVM-Architecture`.
- Phân biệt được biến `static` và biến `instance` (từ Module 02).

## 3. Overview

Khi bạn gõ lệnh `java Main`, JVM **không bao giờ** nạp tất cả hàng ngàn file `.class` (từ thư viện chuẩn và project của bạn) vào RAM cùng một lúc. Nó áp dụng triết lý **Lazy Loading (Nạp lười biếng)**: Class nào được dùng đến (bị gọi tới) thì mới được nạp.
Hệ thống nạp lớp (Class Loader Subsystem) thực hiện công việc này qua 3 giai đoạn chuẩn xác: **Loading** (Nạp) -> **Linking** (Liên kết) -> **Initialization** (Khởi tạo).

## 4. Core Concept

### Giai đoạn 1: Loading (Nạp)
- Class Loader tìm kiếm file `.class` (từ ổ cứng đĩa, từ file `.jar`, hoặc thậm chí tải qua mạng).
- Nó đọc luồng dữ liệu nhị phân (Bytecode) và tạo ra một đối tượng thuộc kiểu `java.lang.Class` trên vùng nhớ Heap để đại diện cho class đó.

### Giai đoạn 2: Linking (Liên kết)
Chia làm 3 bước nhỏ:
1. **Verify (Kiểm chứng):** Đây là bước tốn thời gian nhất. Bytecode Verifier sẽ kiểm tra xem file `.class` này có đúng định dạng an toàn không, có chứa mã độc can thiệp trái phép vào bộ nhớ không. Nếu lỗi, nó ném ra `VerifyError`.
2. **Prepare (Chuẩn bị):** JVM cấp phát bộ nhớ cho các biến `static` và gán cho chúng giá trị mặc định của hệ thống (ví dụ: `int` thành `0`, `boolean` thành `false`, `Object` thành `null`). Chú ý: Bước này CHƯA gán giá trị thật mà bạn code.
3. **Resolve (Phân giải):** JVM thay thế các tham chiếu mang tính biểu tượng (Symbolic references - kiểu như biến trỏ tới chuỗi "User") thành các địa chỉ bộ nhớ vật lý thật (Direct references).

### Giai đoạn 3: Initialization (Khởi tạo)
Lúc này, JVM mới thực thi các khối `static { ... }` và gán giá trị *thực sự* mà bạn đã khai báo cho các biến `static` (Ví dụ biến `int x = 10` thì giờ mới thực sự bằng 10, chứ không phải số 0 ở bước Prepare nữa).

## 5. Internal Mechanism

### Cây gia phả của Class Loader (The Class Loader Hierarchy)
Trong JVM không chỉ có một người nạp lớp, mà có nguyên một "Cây gia phả" gồm 3 người:

1. **Bootstrap ClassLoader (Cấp Ông nội):** 
   - Viết bằng C/C++.
   - Nhiệm vụ: Nạp các Class tối quan trọng, lõi của Java (như `String`, `Object`, `Integer`) nằm trong thư mục cài đặt JRE.
2. **Extension ClassLoader / Platform ClassLoader (Cấp Cha):**
   - Viết bằng Java.
   - Nhiệm vụ: Nạp các Class mở rộng (Extension libraries).
3. **Application / System ClassLoader (Cấp Con):**
   - Nhiệm vụ: Nạp các Class do chính lập trình viên chúng ta viết (như `Main`, `User`) nằm trong thư mục dự án (CLASSPATH).

### Mô hình Ủy quyền (Delegation Model)
Để đảm bảo an ninh, JVM dùng cơ chế Ủy quyền kép (Parent-Delegation).
**Quy tắc:** Khi Application ClassLoader nhận được yêu cầu nạp `java.lang.String`, nó **KHÔNG ĐƯỢC** nạp ngay. Nó bắt buộc phải đẩy yêu cầu lên cho thằng Cha (Extension). Thằng Cha cũng không nạp, mà đẩy tiếp lên Ông nội (Bootstrap).
Chỉ khi Ông nội tìm không thấy, Cha mới tự tìm. Nếu Cha tìm không thấy, lúc đó Con mới được tự nạp.
*Tại sao?* Để ngăn chặn Hacker tự tạo một file độc hại tên là `java.lang.String` nằm trong thư mục dự án để đánh tráo class gốc của hệ thống. Nhờ có ủy quyền, Ông nội (Bootstrap) sẽ luôn tìm thấy và nạp class gốc trước, bỏ qua class giả mạo.

## 6. Example

Đoạn code sau dùng để kiểm chứng cây gia phả Class Loader:

```java
public class ClassLoaderTest {
    public static void main(String[] args) {
        // 1. In ra ClassLoader của Class do chúng ta viết (Main)
        ClassLoader myLoader = ClassLoaderTest.class.getClassLoader();
        System.out.println("ClassLoader của ClassLoaderTest: " + myLoader);
        // In ra: jdk.internal.loader.ClassLoaders$AppClassLoader (App ClassLoader)

        // 2. In ra ClassLoader của lớp Cha (Cha của AppClassLoader)
        ClassLoader parentLoader = myLoader.getParent();
        System.out.println("ClassLoader cha: " + parentLoader);
        // In ra: jdk.internal.loader.ClassLoaders$PlatformClassLoader (Platform/Ext ClassLoader)

        // 3. In ra ClassLoader của thư viện lõi (String)
        ClassLoader coreLoader = String.class.getClassLoader();
        System.out.println("ClassLoader của java.lang.String: " + coreLoader);
        // In ra: null 
        // LÝ DO: Bootstrap ClassLoader được viết bằng C++ (native), 
        // Java không thể trả về một Object Java cho nó, nên hiển thị là null.
    }
}
```

## 7. Common Mistakes

- **Nhầm lẫn `ClassNotFoundException` và `NoClassDefFoundError`:**
  - `ClassNotFoundException`: Xảy ra trong giai đoạn **Loading**. ClassLoader tìm nát đĩa cứng cũng không thấy file `.class` đâu (ví dụ: Quên add file `.jar` chứa driver MySQL vào thư viện dự án).
  - `NoClassDefFoundError`: Xảy ra ở giai đoạn **Initialization**. Tức là lúc Compile (biên dịch) thì file `.class` CÓ TỒN TẠI. Nhưng lúc chạy, vì một lý do nào đó (khối `static {}` bị lỗi crash, hoặc thư viện bị xóa lúc runtime), JVM không thể khởi tạo class đó thành công, dẫn đến class đó chết yếu.
- **Tạo Custom Class trùng tên với Java Core:**
  Người mới học tạo một file tên là `String.java` trong package của mình. Chương trình biên dịch vẫn thành công. Nhưng lúc chạy bị lỗi hoặc logic kỳ lạ, do Delegation Model khiến JVM luôn chọn nạp `java.lang.String` thật từ Bootstrap Loader thay vì class của bạn.

## 8. Edge Cases

- **Custom ClassLoader (Trình nạp lớp tự tạo):**
  Trong Java, bạn hoàn toàn có thể tự viết một ClassLoader bằng cách `extends java.lang.ClassLoader`. Kỹ thuật này được dùng ở các "đại gia" như Spring, Tomcat server. Ví dụ: Tomcat cho phép nhiều ứng dụng web chạy chung trên một server. Nó dùng Custom ClassLoader để chia tách (Isolate) vùng nhớ. Nhờ đó, App 1 có thể xài Spring 3.0, App 2 xài Spring 5.0 mà không bị đánh nhau (xung đột phiên bản).

## 9. Performance Consideration

- **Quá trình Verify rất "đắt đỏ":**
  Việc quét từng dòng bytecode để kiểm tra mã độc tốn khá nhiều CPU. Đây là nguyên nhân khiến tốc độ khởi động (Cold Start) của Java bị chậm hơn các ngôn ngữ khác.
- Trong quá trình phát triển (Dev phase), người ta thỉnh thoảng dùng flag `-Xverify:none` để tắt cái này đi cho ứng dụng khởi động nhanh (Chỉ dùng khi Dev, CẤM dùng trên Production vì rủi ro bảo mật khổng lồ).

## 10. Best Practices

- **Thấu hiểu Classpath:** 
  Hầu hết các lỗi liên quan đến ClassLoader đều xuất phát từ việc cấu hình `CLASSPATH` sai. Trong Enterprise, thay vì tự quản lý Classpath bằng tay, chúng ta sử dụng các công cụ Build Tools (như Maven hoặc Gradle) để tự động hóa việc tải `.jar` và setup đường dẫn.
- **Không phá vỡ mô hình ủy quyền:**
  Nếu bạn có viết Custom ClassLoader, đừng bao giờ phá vỡ mô hình Parent-Delegation trừ phi bạn hiểu chính xác 100% rủi ro bảo mật (như Tomcat đã làm).

## 11. Interview Questions

1. **Mô tả 3 bước của Class Loader Subsystem?**
   *Gợi ý:* Loading (Nạp bytecode từ ổ cứng lên RAM), Linking (Kiểm chứng, Chuẩn bị bộ nhớ cho biến static, Phân giải tham chiếu), Initialization (Chạy khối static và gán giá trị thực).
2. **Giải thích Delegation Model (Mô hình ủy quyền) của ClassLoader. Tại sao lại cần nó?**
   *Gợi ý:* Nguyên tắc đẩy yêu cầu từ dưới lên trên (App -> Ext -> Bootstrap). Mục đích tối thượng là Bảo mật (Security) và Tránh trùng lặp (Uniqueness) để các class hệ thống không bị thay thế trái phép.
3. **Phân biệt `ClassNotFoundException` và `NoClassDefFoundError`?**
   *Gợi ý:* `Exception` xảy ra khi thực sự không có file `.class` (vd dùng `Class.forName` sai tên). `Error` xảy ra khi lúc compile thì có, nhưng lúc runtime thì class khởi tạo bị lỗi hoặc file bị mất.

## 12. Exercises

**Bắt lỗi NoClassDefFoundError:**
1. Tạo một class `BadClass`. Bên trong nó viết một khối static cố tình gây lỗi:
   ```java
   public class BadClass {
       static {
           int x = 10 / 0; // Cố tình chia cho 0
       }
   }
   ```
2. Trong hàm `main` của file khác, hãy bọc `try-catch` và gọi `new BadClass();`.
3. Chạy chương trình. Bạn sẽ thấy JVM không ném ra Exception thông thường, mà sẽ bắn ra lỗi cực mạnh ở tầng Initialization. Quan sát kỹ stacktrace để phân biệt sự đáng sợ của lỗi liên quan đến Initialization.

## 13. References

- [JLS - Chapter 12: Execution](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html)
- [Baeldung - Class Loaders in Java](https://www.baeldung.com/java-classloaders)
