# Phần 1 - Java Foundation: 06 - ClassLoader Subsystem

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Trái tim của khả năng "Mở rộng động" (Dynamic Extensibility) của Java nằm ở hệ thống ClassLoader. Nếu không có ClassLoader, Java không thể có kiến trúc Plugin, không thể có Web Server (như Tomcat/Jetty) chạy nhiều ứng dụng chung một JVM, và không thể có Spring Boot. Nắm vững ClassLoader giúp bạn tiêu diệt hoàn toàn những lỗi tồi tệ nhất ở Production như `NoClassDefFoundError` hay `Metaspace OOM`.

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** JVM nạp toàn bộ mã nguồn (`.class`) vào bộ nhớ RAM ngay khi ứng dụng khởi động để chạy cho nhanh.
  - *Sự thật:* Java áp dụng cơ chế Lazy Loading. JVM chỉ nạp những Class thực sự cần thiết khi nó được gọi đến lần đầu tiên ở runtime.
- **Hiểu lầm 2:** Hai object tạo từ cùng một class `.class` luôn luôn có thể ép kiểu (cast) cho nhau.
  - *Sự thật:* Trong JVM, một Class được định danh duy nhất (Uniqueness) bởi tổ hợp `[Tên Class (Fully Qualified Name) + Đối tượng ClassLoader đã nạp nó]`. Nếu cùng file `User.class` nhưng được nạp bởi 2 ClassLoader khác nhau, JVM coi đó là 2 class hoàn toàn độc lập, và nếu ép kiểu `User a = (User) b;` sẽ sinh ra `ClassCastException`.
- **Hiểu lầm 3:** ClassLoader chỉ đọc file từ ổ đĩa cứng.
  - *Sự thật:* ClassLoader là một Interface, nó nhận luồng byte (`byte[]`). Luồng byte này có thể đến từ ổ cứng, từ mạng (Network), sinh ra động (On-the-fly) từ bộ nhớ bằng ByteBuddy, hoặc giải mã từ một database.

## 2. Real Production Problems (Bài toán thực tế)
- **Vấn đề ClassLoader Leak (Rò rỉ bộ nhớ siêu nghiêm trọng):** Khi một Web Server (như Tomcat) deploy/undeploy liên tục một ứng dụng web (WAR) mà không khởi động lại tiến trình JVM, bộ nhớ Metaspace (hoặc PermGen cũ) sẽ phình to cho đến khi OOM (Out Of Memory). Nguyên nhân: Các Static fields hoặc ThreadLocal vẫn giữ reference mạnh tới một Object của ứng dụng cũ. Mà Object này giữ tham chiếu tới Class của nó, Class lại giữ tham chiếu tới ClassLoader cũ. Hậu quả là toàn bộ đồ thị Metaspace của lần deploy cũ không bị GC thu hồi.
- **Vấn đề JAR Hell / Version Conflict:** Hệ thống dùng Maven phụ thuộc thư viện A (dùng Log4j bản 1.0) và thư viện B (dùng Log4j bản 2.0). Ứng dụng ném `NoSuchMethodError` lúc đang chạy vì Application ClassLoader chỉ được nạp DUY NHẤT một bản Log4j, và bản đó không chứa method mà thư viện còn lại cần. OSGi framework ra đời để giải quyết bài toán này bằng cách cấp cho mỗi Bundle một ClassLoader riêng biệt.

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao Java lại có mô hình nạp ủy quyền (Parent-Delegation Model)?**
  - Vì bảo mật và tính toàn vẹn (Security & Integrity). Mô hình này yêu cầu ClassLoader con luôn phải hỏi ClassLoader cha xem đã nạp class đó chưa. Nếu chưa thì cha sẽ cố nạp, nếu cha thất bại thì con mới nạp. Điều này đảm bảo rằng người dùng không thể tự viết một class có tên `java.lang.String` để ghi đè (override) class gốc của JVM nhằm ăn cắp dữ liệu, vì Bootstrap ClassLoader (đứng trên cùng) đã nạp `String` trước mất rồi.

## 4. Official References
- **JVMS:** Chapter 5 (Loading, Linking, and Initializing).
- **Oracle Docs:** Java ClassLoader API.
- **JEPs:** JEP 261 (Module System - Thay đổi kiến trúc Extension ClassLoader từ Java 9).
- **JLS:** Section 12.2 (Loading of Classes and Interfaces).

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu

### 5.1. Định nghĩa
ClassLoader (Bộ nạp lớp) là một hệ thống con (Subsystem) của JVM có nhiệm vụ duy nhất: Tìm kiếm mã byte của các Class, đọc chúng, xác minh, phân bổ bộ nhớ cho cấu trúc tĩnh và đưa chúng vào Runtime Data Area (Metaspace).

### 5.2. Bài toán thực tế
Bạn chơi game Minecraft (viết bằng Java), bạn tải một bản "Mod" (Modification) trên mạng. Bạn ném Mod vào thư mục `mods`. Minecraft không cần khởi động lại, nó dùng một Custom ClassLoader đọc các file `.class` trong thư mục đó, nạp động vào game để sinh ra quái vật mới.

### 5.3. Vì sao Java sinh ra tính năng này
Khả năng mở rộng (Extensibility) tại Runtime là sức mạnh số 1 của ngôn ngữ chạy trên máy ảo so với ngôn ngữ biên dịch AOT (như C/C++).

### 5.4. Lịch sử hình thành
- Java 1.0 có ClassLoader để nạp Applet qua mạng.
- Java 2 định hình mô hình Parent-Delegation gồm Bootstrap -> Extension -> Application.
- Java 9 Module System (Jigsaw) thay đổi Extension thành Platform ClassLoader, và quản lý nạp class dựa trên module đồ thị thay vì classpath thuần túy.

### 5.5. Evolution qua các phiên bản
- Trước Java 9: `rt.jar` và `ext` folder là linh hồn.
- Java 9+: Xóa bỏ `rt.jar`, xóa `Extension ClassLoader`, đổi tên thành `Platform ClassLoader` nạp class theo mô đun.

### 5.6. Design Rationale
Kiến trúc cấp bậc (Hierarchical). ClassLoader được triển khai theo mô hình Composite Pattern. Mỗi ClassLoader (trừ ông Tổ Bootstrap) đều lưu một con trỏ tới ClassLoader cha.

### 5.7. JLS quy định gì
JLS định nghĩa các pha (Phases): Loading (Nạp) -> Linking (Liên kết: Gồm Verify, Prepare, Resolve) -> Initialization (Khởi tạo, chạy khối `static {}`). Bắt buộc phải thực hiện theo thứ tự này.

### 5.8. JVMS quy định gì
JVMS quy định quá trình Verification cực kỳ phức tạp để chống mã độc (như đã nói ở chương 5 Bytecode). Nếu ClassLoader nạp chuỗi byte sai định dạng, `ClassFormatError` sẽ ném ra. Nếu byte đúng nhưng logic sai, `VerifyError` ném ra.

### 5.9. Compiler xử lý thế nào
Compiler không nạp class. Nó chỉ dịch. Nhưng nó ném các metadata về các class phụ thuộc vào file class để ClassLoader ở Runtime biết mà đi tìm.

### 5.10. Bytecode được sinh ra
Opcode như `new`, `getstatic`, `invokestatic` sẽ kích hoạt quá trình "Nạp class" nếu class bị gọi tới chưa từng được nạp vào RAM. (Kích hoạt Lazy Loading).

### 5.11. JVM xử lý (Kiến trúc chuẩn từ Java 9+)
1. **Bootstrap ClassLoader:** (C++ implementation) Nạp các module cốt lõi của Java (`java.base`, `java.util`).
2. **Platform ClassLoader:** Nạp các module mở rộng (như SQL, XML).
3. **App/System ClassLoader:** Nạp các class của lập trình viên (Từ biến môi trường `-cp` hoặc `-classpath`).
4. **Custom ClassLoader:** (Do dev tự viết) Kế thừa từ `java.lang.ClassLoader`.

### 5.12. Runtime xử lý (Các giai đoạn của quá trình nạp)
1. **Loading:** Đọc byte, tạo đối tượng `java.lang.Class` (Đây là cái gương phản chiếu, nằm trên Heap) đại diện cho file đó.
2. **Linking - Verification:** Kiểm tra bảo mật byte.
3. **Linking - Preparation:** Cấp phát bộ nhớ cho các biến `static` và gán giá trị mặc định (VD: `static int x = 10;` thì lúc này `x` bằng `0`).
4. **Linking - Resolution:** Biến các tham chiếu tên (Symbolic References) trong Constant Pool thành địa chỉ con trỏ thực trên RAM (Direct References).
5. **Initialization:** Chạy khối tĩnh `static {}` và gán giá trị thực. Lúc này `x` mới bằng `10`.

### 5.13. OpenJDK triển khai ra sao
Bootstrap Loader nằm ở file C++ (hotspot/share/classfile/classLoader.cpp). Trong khi đó, Application Loader (`AppClassLoader`) lại được viết bằng chính Java. Một ví dụ kinh điển của Bootstrapping (Tự mồi bản thân).

### 5.14. HotSpot xử lý thế nào
HotSpot lưu siêu dữ liệu của class dưới định dạng con trỏ Klass (`InstanceKlass` trong C++) nằm sâu trong Metaspace.

### 5.15. Memory thay đổi ra sao
Mỗi Class được nạp sẽ sinh ra 2 khối dữ liệu:
1. Meta-data (Klass pointer C++) cất ở Native Memory (Metaspace). Khối này JIT và Interpreter đọc.
2. Object `java.lang.Class` cất ở Heap. Khối này cho Lập trình viên Java đọc (Qua Reflection API).

### 5.16. GC ảnh hưởng gì
Việc gỡ bỏ Class (Class Unloading) rất khó khăn. GC chỉ có thể Unload class nếu:
1. Toàn bộ Object của Class đó trên Heap đã chết.
2. Bản thân cái Object `java.lang.Class` trên Heap đã chết.
3. Đối tượng ClassLoader nạp ra chúng cũng đã chết (Unreachable).
Do đó, các class nạp bởi Bootstrap/AppClassLoader sẽ tồn tại vĩnh viễn (vì 2 loader này là gốc của hệ thống).

### 5.17. Thread-safe hay không
Quá trình nạp một Class được JVM đảm bảo **Thread-safe tuyệt đối**. Khối `static {}` của một class chỉ được thực thi đúng một lần trên một thread, các thread khác phải đứng đợi (Lock ngầm) cho đến khi class khởi tạo xong. Điều này tạo nên thiết kế *Thread-safe Singleton* cực kỳ nổi tiếng bằng Inner Static Class.

### 5.18. Immutable hay Mutable
Class Definition (Sau khi Linking) là Immutable trong con mắt của luồng Java thuần. Tuy nhiên công nghệ HotSwap/JRebel có thể thay thế nó ở cấp độ JVM.

### 5.19. Hidden Cost
Custom ClassLoader tốn rất nhiều Memory Overhead. Spring Boot Fat JAR dùng Custom Loader để nạp class từ các file zip lồng nhau, khiến quá trình khởi động chậm hơn một chút so với Classpath truyền thống bóc sẵn thư mục.

### 5.20. Time Complexity
Tìm kiếm class trong classpath là thao tác I/O ổ đĩa, Time complexity phụ thuộc vào độ sâu của cấu trúc thư mục (Rất chậm). Do đó ClassLoader luôn có bộ đệm (Cache) trên RAM. Lần đầu nạp mất 10ms, lần sau tốn O(1).

### 5.21. Space Complexity
Class phình to tùy theo kích thước Constant Pool và số lượng Field tĩnh.

### 5.22. CPU Cache ảnh hưởng
Không liên quan trực tiếp quá trình tải.

### 5.23. Cache Locality
Không liên quan trực tiếp.

### 5.24. Branch Prediction
Không liên quan trực tiếp.

### 5.25. Escape Analysis
Không áp dụng.

### 5.26. JIT Optimization
Class Hierarchy Analysis (CHA): JIT compiler cần biết toàn bộ cây phả hệ của Class để quyết định Inlining. Nếu ClassLoader bất thình lình nạp 1 class con, CHA sẽ phát tín hiệu bẻ gãy mã máy (Deoptimization).

### 5.27. Intrinsics
Không liên quan trực tiếp.

### 5.28. Vectorization
Không liên quan trực tiếp.

### 5.29. Performance
Nạp quá nhiều class làm tăng thời gian Cold Start. Tính năng AppCDS (Application Class-Data Sharing) cho phép dump bộ nhớ class của JVM ra 1 file cache. Khởi động lần 2 lấy file cache đó mmap vào RAM thẳng, tăng tốc 50% thời gian boot cho Spring Boot.

### 5.30. Khi nào nên dùng Custom ClassLoader
Khi bạn viết hệ thống Plugin, hệ thống hot-reload (cập nhật code không cần tắt máy), mã hóa bảo vệ mã nguồn (Mã hóa class trên đĩa, Custom ClassLoader sẽ giải mã trên RAM lúc nạp).

### 5.31. Khi nào không nên dùng
Các ứng dụng web API thông thường, Microservices đơn giản. Dùng Custom Loader sai cách sẽ sinh ra Metaspace OOM 100%.

### 5.32. Sai lầm thường gặp
Sử dụng Reflection `Class.forName("Name")` bên trong một Plugin con để nạp thư viện từ Plugin mẹ nhưng bị văng lỗi. Giải pháp là dùng `Thread.currentThread().getContextClassLoader()` (TCCL) - một cơ chế được thiết kế chuyên trị sự bất lực của mô hình Delegation (ủy quyền một chiều từ dưới lên trên).

### 5.33. Best Practices
Nếu viết thư viện tiện ích (Utility Framework), luôn lấy Context ClassLoader của luồng hiện tại để tải resource (`.properties`, `.xml`) thay vì lấy ClassLoader của chính lớp tiện ích đó (Vì lớp tiện ích có thể được tải bởi cha, nhưng file cấu hình lại nằm ở con).

### 5.34. Anti-patterns
Cố gắng ép Bootstrap ClassLoader tải code ứng dụng của bạn bằng tham số `-Xbootclasspath/a:`. Việc hòa trộn mã người dùng vào không gian an toàn của lõi Java gây ra lỗi an ninh bảo mật (Security Manager bypass).

### 5.35. Enterprise Usage
**Tomcat Web Server:** Cấu trúc có hàng tá ClassLoader. Một Tomcat (chạy 1 tiến trình JVM) có thể chạy 3 website (WebApps). Mỗi WebApp có một `WebappClassLoader` riêng độc lập hoàn toàn. Nếu Website A dùng Spring 5, Website B dùng Spring 6, chúng không bị JAR Hell nhờ sự cô lập tuyệt đối của các ClassLoader này.

---

## 6. Phân tích Code - Mô hình Ủy quyền (Delegation)

```java
public class ClassLoaderDemo {
    public static void main(String[] args) {
        // Class tự viết -> Tải bởi AppClassLoader (System ClassLoader)
        ClassLoader myLoader = ClassLoaderDemo.class.getClassLoader();
        System.out.println("My ClassLoader: " + myLoader);

        // Class core của Java -> Tải bởi Bootstrap ClassLoader
        ClassLoader stringLoader = String.class.getClassLoader();
        System.out.println("String ClassLoader: " + stringLoader);
    }
}
```

**Output thực tế (Trên Java 21):**
```text
My ClassLoader: jdk.internal.loader.ClassLoaders$AppClassLoader@...
String ClassLoader: null
```

**Giải thích:**
Tại sao `StringLoader` trả về `null`? Vì Bootstrap ClassLoader được viết hoàn toàn bằng C++ bên trong JVM HotSpot, nó không phải là một đối tượng `java.lang.ClassLoader` của Java. Nên qua API của Java, nó được biểu diễn là `null`.

**Quá trình Nạp class thực tế (Parent-first):**
Khi gõ lệnh chạy `ClassLoaderDemo`:
1. `AppClassLoader` nhận yêu cầu nạp `ClassLoaderDemo`.
2. Theo Delegation Model, `App` đẩy ngược yêu cầu lên cha là `PlatformClassLoader`.
3. `Platform` đẩy tiếp lên ông nội là `BootstrapClassLoader`.
4. `Bootstrap` tìm trong module `java.base`. Không có! Từ chối, trả về cho `Platform`.
5. `Platform` tìm trong module mở rộng. Không có! Trả về cho `App`.
6. Cuối cùng, `AppClassLoader` lục lọi thư mục `-classpath` và tìm thấy file `ClassLoaderDemo.class`. Nó tự lấy và nạp vào bộ nhớ.

---

## 7. Phần Internal
- **OpenJDK Source:** Khúc code kiểm tra tính bảo mật ủy quyền nằm ở method `java.lang.ClassLoader.loadClass(String name, boolean resolve)`.
  Logic đơn giản ngầm hiểu:
  ```java
  Class<?> c = findLoadedClass(name); // Cache check
  if (c == null) {
      if (parent != null) c = parent.loadClass(name, false); // Nhờ Cha nạp
      else c = findBootstrapClassOrNull(name);               // Nhờ Ông Nội nạp
      
      if (c == null) {
          c = findClass(name); // Cha bó tay thì con mới tự nạp
      }
  }
  return c;
  ```

---

## 8. Phân tích Memory (Sự khởi tạo Class tĩnh)
Điều kiện để pha Initialization (chạy khối `static`) được kích hoạt:
1. Dùng từ khoá `new`.
2. Đọc/Ghi một biến static của Class.
3. Gọi hàm static của Class.
4. Dùng Reflection API gọi tới Class.

Nếu bạn chỉ viết: `MyClass[] arr = new MyClass[10];`
Thì `MyClass` SẼ KHÔNG được khởi tạo (Không chạy khối static). Mảng chỉ tạo vùng chứa tham chiếu rỗng (null pointers). Sự lười biếng (Laziness) của Java tiết kiệm RAM vô địch.

---

## 9. JVM Internals (Phá vỡ mô hình Ủy Quyền)
Mô hình "Cha nạp trước" là chuẩn mực. Nhưng **Tomcat** lại thiết kế cố tình phá vỡ nó (Child-first Delegation).
Tomcat WebappClassLoader kiểm tra class cục bộ của thư mục `WEB-INF/classes` trước, nếu có thì nạp luôn, mặc kệ class đó có trong thư viện chung của Tomcat hay không. Điều này giúp developer thoải mái ghi đè version thư viện (như XML parser) trong ứng dụng của mình mà không sợ đụng độ thư viện lõi của web server.

---

## 10. Garbage Collection (Sự chết của ClassLoader)
Kịch bản rò rỉ:
Một framework tạo ra Custom ClassLoader nạp `Controller.class`.
Framework lưu đối tượng `Controller` vào biến `static Map cache` nằm ở class của System Loader.
Sau đó, Framework hủy Custom ClassLoader và tải lại class mới (để làm tính năng Hot-Reload).
Tuy nhiên, biến `static cache` bên kia vẫn giữ con trỏ đến cái Object cũ, Object cũ kéo theo `Controller.class` cũ không chết, kéo theo Custom ClassLoader cũ không chết. Metaspace tăng liên tục. GC không dọn được. Cuối cùng: `java.lang.OutOfMemoryError: Metaspace`.

---

## 11. Edge Cases (Bảo vệ an ninh)
- Tạo lớp `java.lang.String` ảo: Một developer tập sự tạo file `java/lang/String.java` trong project của mình với mã độc đánh cắp password rồi biên dịch và cấu hình classpath chạy lên.
- Kết quả: Khi chạy, nhờ cơ chế Parent-Delegation, Bootstrap ClassLoader đã nạp `java.lang.String` thực từ `rt.jar` (hoặc module jmod) ở trên cùng. File giả mạo dưới cùng (AppClassLoader) không bao giờ có cơ hội được nạp. Virus thất bại thảm hại. Đó là quyền uy của thiết kế ClassLoader.

---

## 12. Interview Questions

### Junior
- **Câu hỏi:** Em có bao giờ gặp lỗi `ClassNotFoundException` và `NoClassDefFoundError` chưa? Chúng khác nhau chỗ nào?
- **Mục tiêu:** Phân biệt lỗi compile/load vs lỗi runtime link.
- **Đáp án:** 
  - `ClassNotFoundException`: Ném ra khi cố ý tìm một class thông qua Reflection `Class.forName()` nhưng thư mục classpath không có class đó. (Là một Exception thông thường).
  - `NoClassDefFoundError`: Rất đáng sợ. Xảy ra khi class đó CÓ TỒN TẠI lúc javac biên dịch. Nhưng lúc mang lên Server chạy, vì một lý do nào đó file `.class` bị xóa đi hoặc thiếu file Jar. JVM cố nạp liên kết tĩnh (Link) và thất bại, văng Error sập hệ thống.

### Middle
- **Câu hỏi:** Em viết một hàm `static` để cấu hình database, tại sao hàm này lại an toàn (Thread-safe) trong môi trường nhiều thread cùng truy cập hệ thống lúc khởi động?
- **Mục tiêu:** Hiểu quy trình Initialization của ClassLoader.
- **Đáp án:** Bởi vì pha Initialization (thực thi khối `<clinit>` - class initialization) của một class được máy ảo JVM đảm bảo hoàn toàn thread-safe ở cấp độ native C++. Chỉ một luồng đầu tiên được phép chạy mã tĩnh, các luồng khác sẽ bị chặn chờ. Kỹ thuật này tạo ra Singleton siêu việt "Initialization-on-demand holder idiom".

### Senior
- **Câu hỏi:** Trong các hệ thống cũ dùng JNDI hay JDBC Driver Manager, lõi JVM (Bootstrap) cần nạp các Driver được code bởi Oracle/MySQL nằm tít ở dưới AppClassLoader. Nhưng theo luật, Cha (Bootstrap) không thể nhìn thấy class do Con (App) nạp. Java giải quyết nghịch lý này bằng cơ chế gì?
- **Mục tiêu:** Hiểu về SPI (Service Provider Interface) và TCCL.
- **Đáp án:** Mặc dù Cha không thể nhìn xuống Con. Nhưng JDK cung cấp cơ chế **TCCL (Thread Context ClassLoader)**. Một class lõi ở Bootstrap có thể gọi `Thread.currentThread().getContextClassLoader()` để vay mượn bộ nạp của luồng hiện tại (thường chính là AppClassLoader) từ đó xuyên phá luật lệ, nạp ngược các Class Driver của database ở tầng dưới lên.

### Architect
- **Câu hỏi:** Nêu kiến trúc của OSGi framework. OSGi khắc phục triệt để vấn đề "JAR Hell" của Java truyền thống bằng cấu trúc ClassLoader như thế nào?
- **Đáp án:** Java truyền thống dùng 1 mảng phẳng (Flat classpath). Nghĩa là mọi thư viện jar bị nén chung lại ở AppClassLoader. Nếu có 2 bản jar khác version sẽ bị đè class (Class Shadowing). OSGi giải quyết bằng cách: Bỏ mảng phẳng đi. Hệ thống định hình dưới dạng **Đồ thị (Graph Network)**. Mỗi thư viện (Bundle) sở hữu một ClassLoader hoàn toàn biệt lập của riêng nó. Nếu Bundle A cần dùng hàm của Bundle B, ClassLoader của A sẽ ủy quyền ngang hàng (Peer Delegation) sang ClassLoader của B (thông qua khai báo Import-Package trên Manifest). Qua đó một hệ thống có thể chạy song song 10 phiên bản Log4j mà không bao giờ xung đột.

---

## 13. Exercises (Bài tập)

**Cơ bản:**
1. Viết hàm `main` in ra tên của ClassLoader nạp các class sau: `ArrayList`, `SQLDate` (hoặc `javax.sql.DataSource`), và một Class bạn tự viết. (Kiểm chứng Bootstrap, Platform và AppClassLoader).

**Trung bình:**
1. Giả lập một lỗi `NoClassDefFoundError`. 
   Cách làm: Viết class `A` gọi hàm class `B`. Compile cả hai bằng `javac`. Sau khi có 2 file class, xoá file `B.class` bằng tay đi. Chạy `java A`. Nhìn lỗi báo lên màn hình.

**Nâng cao:**
1. Viết một `CustomClassLoader` kế thừa `ClassLoader`.
2. Ghi đè hàm `findClass(String name)`. Trong hàm này, đọc một file `.class` mã hóa bằng XOR từ ổ cứng thành mảng `byte[]`. Chạy giải mã XOR trên RAM. Cuối cùng gọi `defineClass(...)` truyền mảng byte sạch vào để trả ra Class cho JVM.
3. Hoàn thành kỹ thuật bảo mật phần mềm đỉnh cao.

---

## 14. Challenge Project
**Dự án:** Hot-Reloading Tiêu Chuẩn.
- Viết 1 class vòng lặp vô hạn `while(true)`. Cứ 2 giây, nó dùng một hàm Reflection tạo instance mới của `com.mycompany.Worker` và gọi hàm `doWork()`.
- Chú ý: Tại mỗi chu kỳ, khởi tạo MỚI một CustomClassLoader trỏ tới thư mục bên ngoài project chứa file `Worker.class`.
- Trong lúc chương trình đang chạy, bạn ra ngoài sửa code `Worker.java`, dùng terminal biên dịch đè lên file `.class` cũ.
- Trên màn hình vòng lặp đang chạy, chu kỳ tiếp theo sẽ in ra đoạn code mới bạn vừa sửa mà không cần tắt ứng dụng. Chúc mừng, bạn vừa viết ra lõi của JRebel / Spring DevTools!

---

## 15. FAQ
- **Java Module System (Jigsaw) ở Java 9 ra đời có thay đổi ClassLoader không?**
  - Có. Extension ClassLoader bị khai tử, thay bằng Platform ClassLoader. Và từ Java 9, AppClassLoader không chỉ nạp theo Classpath nữa, nó đọc theo Module Path và nạp cấu trúc đóng gói (Encapsulation) cực kì mạnh. Cha vẫn ủy quyền, nhưng cách tìm class chuyển thành tra cứu cây Đồ thị Module thay vì mò mẫm thư mục.
- **Tại sao tôi dùng Tomcat mà khi sửa code java lại bắt phải khởi động lại Server?**
  - Mặc dù Tomcat có Custom ClassLoader, nhưng HotSwap của JVM chỉ cho phép nạp đè 1 class nếu bạn "Sửa nội dung thân hàm (Method body)". Nếu bạn thêm biến mới, xóa hàm đi, hoặc cấu trúc class bị đổi, JVM sẽ từ chối nạp đè và báo `HotSwap failed`. Bạn buộc phải Restart Tomcat.

---

## 16. Bảng so sánh Cấu trúc Tải Class

| Tiêu chí | Khởi tạo tĩnh (Tĩnh) | Custom ClassLoader (Động) |
| :--- | :--- | :--- |
| **Cách dùng** | `new MyClass()` | `loader.loadClass("MyClass").newInstance()`|
| **Khả năng thay thế code**| Không thể. File nạp chết trong RAM | Có thể. Hủy Loader cũ, nạp Loader mới |
| **Bảo mật** | Không mã hóa được | Dễ dàng nhét code giải mã AES vào |
| **Độ khó** | O(1) Dễ | Khó. Dễ rò rỉ Metaspace Leak |

---

## 17. Sơ đồ ASCII Architecture (Mô hình Ủy Quyền ClassLoader - Java 9+)

```text
       (Yêu cầu Nạp một Class đi TỪ DƯỚI lên TRÊN)
       
              [ Bootstrap ClassLoader ]  (Đỉnh tháp - Native C++)
              / (Nạp java.base, java.util...)
             /
       (Ủy quyền) <-------------------- (Trả kết quả)
           /                                 \
 [ Platform ClassLoader ] (Được coi là Root của thế giới Java API)
        / (Nạp java.sql, java.xml...)         \
       /                                       \
 (Ủy quyền) <---------------------------- (Trả kết quả)
     /                                           \
[ Application ClassLoader ] (Bộ nạp mặc định cho mã Dev)
    / (Nạp thư mục target/classes, maven libs...) \
   /                                               \
 (Ủy quyền) <-------------------------------- (Trả kết quả)
 /                                                   \
[ Custom ClassLoader ] (Của Tomcat, OSGi, Plugins...) (Tùy chọn)
 (Tải từ Database, Network, Encrypted File...)
 
```

---

## 18. Liên kết kiến thức

### Kiến thức tiên quyết
- `03-JDK-JRE-JVM.md`: JRE chứa bộ Core Library mà Bootstrap sẽ tải lên.
- `04-Compilation-Execution.md`: Compiler sinh ra Class, ClassLoader là kẻ tiêu thụ.
- `05-Bytecode.md`: Biết định dạng ClassFormat mà ClassLoader phải rà soát qua Verifier.

### Kiến thức đã sử dụng
- Hierarchy, Metaspace, GC (Class Unloading), JVM.

### Kiến thức sẽ học tiếp
- `07-JVM-Architecture.md`: Lắp ghép ClassLoader vào 2 module khổng lồ còn lại của JVM là Execution Engine và Runtime Data Areas.

### Liên hệ với Spring Boot
Fat JAR của Spring Boot là một sự ảo thuật. Hệ thống ClassLoader chuẩn của Java không thể đọc file `.class` nằm bên trong một file `.jar` lại nằm bên trong một file `.jar` bọc ngoài. Spring Boot cung cấp một `LaunchedURLClassLoader` tự chế, giải nén ảo các luồng byte trực tiếp trong RAM để lách luật, giúp bạn chạy cả hệ thống khổng lồ bằng một lệnh duy nhất: `java -jar app.jar`.

### Liên hệ với Hibernate
Hibernate scan hàng chục ngàn Entity lúc khởi động. Nếu ClassLoader chậm hoặc bị Cache Miss liên tục, việc boot hệ thống sẽ tiêu tốn hàng phút.

---

## 19. Evolution
Bài toán ClassLoader là bài toán nhức nhối bậc nhất lịch sử Java khi phải chạy các ứng dụng khổng lồ kiểu Enterprise (Java EE) với hàng trăm EAR/WAR file chồng chéo. Hệ thống Module System (Jigsaw) ra đời vào Java 9 là câu trả lời của Oracle nhằm sắp xếp lại đống bùng nhùng này, ép lập trình viên khai báo `module-info.java` rõ ràng xem ai được quyền nhìn thấy class của ai. Dù chịu rất nhiều gạch đá vì làm hỏng vô số thư viện cũ, Jigsaw thực sự đã cứu lấy tương lai bảo mật và thu gọn kích thước của Java.

## 20. Source Code Walkthrough
Bên trong OpenJDK `java.lang.ClassLoader`. Bạn sẽ thấy hai hàm cốt lõi quan trọng là `loadClass()` và `findClass()`. `loadClass()` luôn được đóng băng logic (thường không cho phép Override an toàn) để đảm bảo mô hình ủy quyền Parent-Delegation không bị lập trình viên vô danh viết đè phá hủy. Nếu bạn viết Custom ClassLoader, quy chuẩn yêu cầu bạn phải Override phương thức `findClass()` để chỉ định "cách" nạp luồng Byte, chứ không được sửa "luật" nạp.

## 21. Hands-on Lab
- **Lab Memory Leak (Cẩn thận treo máy):**
  1. Viết vòng lặp `while(true)` sinh ra liên tục CustomClassLoader và ép nó nạp class qua Reflection (như bài 14 Challenge).
  2. Dùng biến `-XX:MaxMetaspaceSize=32m` để ép giới hạn RAM Metaspace siêu nhỏ.
  3. Bật thêm JVisualVM xem đường bay của bộ nhớ.
  4. Khoảng 3 giây sau, chương trình văng Exception `OutOfMemoryError: Metaspace`. Bài học cực kỳ trực quan về việc Class Object cũng là Dữ liệu (Metadata) ngốn RAM như mọi Object thông thường.

## 22. Enterprise Case Study
**Kiến trúc Eclipse IDE:** Eclipse IDE từng là một tượng đài về hiệu năng và quản lý plugin so với Netbeans/IntelliJ thời xưa. Kiến trúc cốt lõi của Eclipse là **Equinox (Một bản sinh của OSGi)**. Hàng trăm plugin như Git, Maven, Java Editor, Python Editor hoạt động hoàn toàn độc lập, có thể bật tắt tải động (Dynamic loading) ngay tại Runtime. Tất cả là nhờ việc mỗi Plugin là một OSGi Bundle sở hữu ClassLoader và màng bọc bộ nhớ riêng, nếu Plugin Python bị treo Crash lỗi `NoClassDefFound`, Eclipse IDE vẫn hoạt động bình thường, thay vì kéo toàn bộ bộ nhớ JVM chết chùm.

## 23. Knowledge Graph
*(Cây kỹ năng)*
`Java Virtual Machine`
  --> **`06-ClassLoader Subsystem`**
     --> `Parent-Delegation Model`
     --> `Custom ClassLoading (Plugins)`
     --> `Metaspace Memory Limits`

===== HẾT FILE 06 =====
