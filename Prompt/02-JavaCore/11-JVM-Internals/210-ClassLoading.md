---
Difficulty: Advanced
Prerequisites: 
  - JVM Overview
  - Bytecode Basics
Estimated Reading Time: 45 min
Interview Frequency: High
Production Importance: High
Java Version: 
  - 8
  - 11 (Module System Impact)
  - 17
---

# Phần 11: JVM Internals & Performance
# 210 - Quá trình nạp lớp (ClassLoading Subsystem)

**Mức độ quan trọng:** ★★★★★ Critical
**Lý do:** Bạn đã bao giờ gặp lỗi `ClassNotFoundException` hay thảm họa `NoClassDefFoundError` lúc deploy lên Production chưa? Tại sao Tomcat có thể chạy 10 ứng dụng khác nhau chứa 10 phiên bản thư viện Spring khác nhau mà không bị xung đột? Bí mật nằm hoàn toàn ở **Hệ thống nạp lớp (ClassLoader)**. Không hiểu cơ chế này, bạn sẽ mãi chỉ là một "Thợ gõ code" bất lực khi dự án bị lỗi thư viện.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
**ClassLoader** là một trong 3 subsystem lõi của JVM. Nó chịu trách nhiệm định vị (locate) file `.class` trên ổ cứng đĩa hoặc qua mạng, đọc cấu trúc byte nhị phân của file đó, và đưa lên vùng nhớ RAM (Method Area / Metaspace) để Execution Engine có thể sử dụng. Nói nôm na, nó giống như "Thủ thư" chuyên đi lấy sách (Bytecode) trên kệ bỏ vào phòng đọc (RAM).

### 1.2. Lịch sử & Tiến hóa
- **Trước Java 9:** ClassLoader có 3 cấp bậc rõ ràng: `Bootstrap` (nạp thư viện lõi `rt.jar`), `Extension` (nạp thư viện ở `lib/ext`), và `Application` (nạp code của bạn).
- **Từ Java 9 (Project Jigsaw - JPMS):** Java giới thiệu Module System. Thư mục `jre/lib/rt.jar` và `lib/ext` bị xóa bỏ hoàn toàn. `Extension ClassLoader` bị đổi tên thành `Platform ClassLoader`.
- **Động lực:** Việc cho phép tải Class động (Dynamic Loading) trong lúc đang chạy (Runtime) chính là thứ tạo nên sức mạnh vô đối của hệ sinh thái Java (Reflection, Spring Proxy, OSGi, Hot-swapping). Trong C/C++, code phải được liên kết (Linking) toàn bộ tại lúc Compile. 

### 1.3. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** "JVM nạp toàn bộ các file `.class` lên RAM ngay lúc khởi động chương trình."
  - *Sự thật:* Java áp dụng cơ chế **Lazy Loading** (Nạp lười biếng). Nó chỉ nạp class chứa hàm `main`. Các class khác CHỈ được nạp vào lúc nó bị gọi lần đầu tiên (khi dùng từ khóa `new` hoặc gọi hàm static). Nhờ vậy ứng dụng Java có thể tiết kiệm rất nhiều RAM lúc khởi động.
- **Hiểu lầm 2:** "Bất kỳ class nào tải lên JVM cũng là duy nhất."
  - *Sự thật:* Sự "duy nhất" (Uniqueness) của một Class trong Java không chỉ định danh bởi tên package (VD: `com.app.User`), mà được định danh bởi **Tên Class + ClassLoader đã nạp nó**. Nghĩa là 2 Custom ClassLoader có thể tải cùng một class `User` lên 2 vùng nhớ độc lập mà không hề bị xung đột!

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Vòng đời Nạp Lớp (ClassLoading Lifecycle)
Quy trình từ lúc file `.class` nằm trên đĩa đến khi chạy được chia làm 3 bước bắt buộc: **Loading -> Linking -> Initialization**.

```text
       +-----------------------------------------------------+
       |                  CLASS LOADER SUBSYSTEM             |
       +-----------------------------------------------------+
        /                         |                         \
  [1. LOADING]               [2. LINKING]              [3. INITIALIZATION]
Đọc file nhị phân         /       |       \            Gán giá trị tĩnh (static)
                       Verify  Prepare  Resolve        Chạy khối static {}
```
*(Chi tiết các bước Linking và Initialization sẽ được phân tách thật sâu ở 2 bài học tiếp theo 211 và 212. Ở chương này ta tập trung sâu vào Bước 1: Loading).*

### 2.2. Sơ đồ Kiến trúc & Phân cấp (ClassLoader Hierarchy)
JVM (từ Java 9+) có 3 bộ nạp class mặc định tạo thành cấu trúc Cây (Tree):

```text
       [ Bootstrap ClassLoader ] (Viết bằng C/C++, gốc của mọi ClassLoader)
                 ^
                 | (Ủy quyền)
       [ Platform ClassLoader  ] (Trước Java 9 gọi là Extension ClassLoader)
                 ^
                 | (Ủy quyền)
       [ Application ClassLoader ] (System ClassLoader - Nạp code của bạn ở -classpath)
                 ^
                 | (Ủy quyền)
       [ Custom ClassLoader ] (Do dev tự viết, nạp class từ Database, Network...)
```

### 2.3. Góc nhìn Nội bộ: Cơ chế "Ủy quyền Cha" (Parent-Delegation Model)
Đây là quy tắc VÀNG mà bạn phải thuộc nằm lòng: **Luôn hỏi Cha trước khi tự làm**.

Khi JVM cần nạp class `com.mycompany.Main`:
1. **Application ClassLoader** nhận được yêu cầu. Nhưng nó KHÔNG tải ngay. Nó đẩy ngược lên cho cha của nó là **Platform ClassLoader**.
2. **Platform ClassLoader** cũng KHÔNG tải ngay. Nó đẩy ngược lên cho cha của nó là **Bootstrap ClassLoader**.
3. **Bootstrap** là ông nội. Nó sẽ kiểm tra trong thư mục lõi (Modules của JDK) xem có class `Main` không. Đương nhiên là Không. Nó báo lại "Tao không tìm thấy, con tự tìm đi".
4. **Platform ClassLoader** tìm trong thư mục platform. Cũng Không có. Nó báo lại cho Application ClassLoader.
5. Cuối cùng, **Application ClassLoader** mới lục lọi trong thư mục dự án của bạn (Classpath) và tìm thấy file `Main.class`. Quá trình nạp thành công!

**Tại sao phải thiết kế cồng kềnh như vậy? (Design Decision)**
- **Mục tiêu là BẢO MẬT (Security).** Giả sử một hacker viết một class độc hại và cố tình đặt tên là `java.lang.String` để lừa hệ thống. Nếu không có Parent-Delegation, class độc hại sẽ được nạp đè lên String xịn. 
- Nhờ Parent-Delegation, yêu cầu nạp `java.lang.String` luôn bị đẩy lên trên cùng. Bootstrap ClassLoader luôn luôn là kẻ tìm thấy và nạp `java.lang.String` chuẩn của Java. Class giả mạo của hacker vĩnh viễn không bao giờ được chạm tới. Bức tường bảo mật này là bất khả xâm phạm.

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Phân tích Code (Khám phá ClassLoader)
Làm sao để biết một Class được nạp bởi ai?
```java
public class ClassLoaderDemo {
    public static void main(String[] args) {
        // 1. Thử xem Object (Lõi của Java) do ai nạp?
        ClassLoader coreLoader = java.lang.Object.class.getClassLoader();
        System.out.println("Object loader: " + coreLoader); // In ra: null (Vì Bootstrap viết bằng C++ nên Java không lấy ra được object)

        // 2. Lớp Platform/Extension do ai nạp? (Ví dụ lớp SQL)
        ClassLoader platformLoader = java.sql.DriverManager.class.getClassLoader();
        System.out.println("DriverManager loader: " + platformLoader); // In ra: PlatformClassLoader

        // 3. Class của chính chúng ta do ai nạp?
        ClassLoader appLoader = ClassLoaderDemo.class.getClassLoader();
        System.out.println("My Class loader: " + appLoader); // In ra: AppClassLoader
    }
}
```

### 3.2. Viết Custom ClassLoader
Bạn có thể tự kế thừa `java.lang.ClassLoader` và ghi đè hàm `findClass(String name)`.
Việc này cực kỳ hữu ích nếu bạn muốn mã hóa (Encrypt) file `.class` trên đĩa cứng để chống ăn cắp bản quyền. Khi chạy, Custom ClassLoader sẽ đọc byte nhị phân bị mã hóa, giải mã (Decrypt) trên RAM, rồi mới nạp vào JVM.

### 3.3. Thread Context ClassLoader (TCCL)
Đây là một "lỗ hổng" thiết kế phá vỡ Parent-Delegation nguyên thủy. Các thư viện lõi (như JDBC, nạp bởi Bootstrap) lại cần gọi tới các thư viện Driver (như MySQL, nạp bởi Application). Bootstrap không thể ủy quyền XUỐNG DƯỚI cho Application được (Chỉ có con gọi cha, cha không biết con).
Giải pháp: Java thêm một biến môi trường tên là `Thread.currentThread().getContextClassLoader()`. Bootstrap sẽ chọc vào Thread hiện tại để "mượn" tạm Application ClassLoader và nạp MySQL driver lên. Lập trình framework bắt buộc phải hiểu TCCL.

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Bài toán thực tế: Nỗi ác mộng `ClassNotFoundException` vs `NoClassDefFoundError`
Hai ngoại lệ (Exceptions) nổi tiếng nhất trong lịch sử Java:
1. **`ClassNotFoundException`:** Xảy ra lúc Runtime (Chạy chương trình) khi bạn cố gắng nạp một class bằng hàm `Class.forName("com.jdbc.mysql.Driver")` nhưng JVM báo không tìm thấy cái tên này trên đĩa. Nó là `Exception` (có thể bắt bằng try-catch). Cách fix: Kiểm tra lại Maven POM có quên khai báo dependency không.
2. **`NoClassDefFoundError`:** Xảy ra chết chóc (Fatal Error). Class này HỒI XƯA lúc Compile (`javac`) thì có mặt, nên file `.class` được biên dịch thành công. Nhưng khi ứng dụng mang lên chạy (Runtime), file `.class` đó đã bị ai xóa mất, hoặc bị ClassLoader từ chối nạp (vì lỗi block static). Lỗi này làm SẬP hoàn toàn luồng đang chạy.

### 4.2. Tomcat và sự phá vỡ Parent-Delegation
Nếu Tomcat dùng chuẩn Parent-Delegation, hai ứng dụng App A (dùng Spring 4) và App B (dùng Spring 5) đặt chung trong Tomcat sẽ nổ tung! Vì Spring 4 sẽ bị nạp lên trước, và App B sẽ bị buộc phải xài Spring 4 (do ClassLoader đã lưu Cache).
**Tomcat giải quyết thế nào?**
Tomcat tự viết ra các **WebappClassLoader** tách biệt hoàn toàn cho từng dự án. Và Tomcat CỐ TÌNH LÀM NGƯỢC LẠI luật Parent-Delegation: "Tự tìm trong thư mục `WEB-INF/lib` của dự án trước, nếu không có mới hỏi Cha". Nhờ vậy, 10 dự án trong Tomcat chạy biệt lập (Isolated) hoàn toàn với nhau. Kiến trúc này biến Tomcat thành huyền thoại.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn (Interview Questions)

**Câu 1:** 
- **Câu hỏi:** Bạn hãy giải thích cơ chế Parent-Delegation (Ủy quyền cha) trong JVM? Tại sao Java lại thiết kế như vậy?
- **Mục đích:** Hiểu sâu kiến trúc bảo mật cốt lõi.
- **Trả lời:** Khi một ClassLoader muốn tải một Class, nó không tự tải ngay mà đẩy yêu cầu ngược lên gốc cây (từ Application -> Platform -> Bootstrap). Nếu ông nội không tìm thấy, ông bố mới tìm, bố không tìm thấy thì con mới tự tải. Mục đích lớn nhất là BẢO MẬT: Ngăn chặn hacker nạp một class giả mạo mang tên `java.lang.String` đè lên class lõi của hệ thống.

**Câu 2:** 
- **Câu hỏi:** Trong Java, 2 class có trùng Full Qualified Name (Cùng tên package, cùng tên class) có thể tồn tại song song trong 1 JVM được không?
- **Mục đích:** Đánh giá hiểu biết mức Senior về Class Identity.
- **Trả lời:** CÓ THỂ. Định danh duy nhất (Identity) của một class trong JVM = `[Tên Class] + [ClassLoader đã nạp nó]`. Nếu dùng 2 Custom ClassLoader độc lập để nạp cùng 1 class, JVM coi đó là 2 class hoàn toàn khác nhau. Khi cố gắng ép kiểu (Cast) giữa 2 object này, JVM sẽ ném ra lỗi `ClassCastException`.
- **Bonus:** Đây chính là cơ chế mà OSGi hoặc Micro-services (Tomcat, JBoss) sử dụng để cách ly (Isolate) môi trường cho hàng tá ứng dụng chạy chung trên 1 JVM.

**Câu 3:** 
- **Câu hỏi:** Phân biệt `ClassNotFoundException` và `NoClassDefFoundError`?
- **Trả lời:** 
  - `ClassNotFoundException`: Xảy ra khi ta CHỦ ĐỘNG gọi Reflection (`Class.forName(...)`) nhưng không tìm thấy file ở runtime. Xử lý được bằng try-catch.
  - `NoClassDefFoundError`: Lỗi lúc RUNTIME khi JVM cố gọi một class đã tồn tại ở lúc COMPILE (nên compile thành công), nhưng nay đã bốc hơi khỏi Classpath. Là `Error` của JVM, thường gây chết ứng dụng.

### 5.2. Bài tập thực hành
Tạo một Custom ClassLoader. 
1. Đặt một file `Secret.class` ở ngoài thư mục dự án (Ví dụ ổ `D:\`).
2. Viết class kế thừa `ClassLoader`, ghi đè hàm `findClass(String name)`. Dùng FileInputStream đọc nhị phân file `Secret.class` trên ổ D, đưa vào mảng byte `byte[]`.
3. Gọi hàm `defineClass(name, byte[], 0, byte[].length)` để nạp nó vào JVM.
4. Dùng Reflection gọi hàm trong class Secret đó.
Đây là nền tảng để viết hệ thống Plugin (Tải thư viện nóng mà không cần khởi động lại).

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)

### 6.1. Tài liệu tham khảo
- [JLS 12.2 - Loading of Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.2)
- [Baeldung - ClassLoaders in Java](https://www.baeldung.com/java-classloaders)

### 6.2. Cây kỹ năng (Knowledge Graph)
- **Kiến thức tiên quyết:** JVM Overview.
- **Kiến thức bài này:** Loading, Parent-Delegation, Tomcat Isolation, TCCL.
- **Bài học tiếp theo:** `211-Linking.md` (Sau khi Load class xong, JVM phải Verify và Chuẩn bị bộ nhớ cho Class đó như thế nào).

===== HẾT FILE 210 =====
