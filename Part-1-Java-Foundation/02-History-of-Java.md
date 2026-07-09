# Phần 1 - Java Foundation: 02 - History of Java

**Mức độ quan trọng:** ★☆☆☆☆ Chỉ để tham khảo
**Lý do:** Lịch sử của Java không giúp bạn viết code chạy nhanh hơn ngay lập tức, nhưng nó là chìa khóa duy nhất để giải thích các "quyết định thiết kế kỳ lạ", các hàm `deprecated` và triết lý "Backward Compatibility" (Tương thích ngược) định hình toàn bộ máy ảo JVM ngày nay.

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** Tính năng Type Erasure của Generics trong Java 5 là một thiết kế dở tệ so với Reified Generics của C#.
  - *Sự thật:* Đây là quyết định sống còn lúc bấy giờ. Nó giúp các file class biên dịch từ Java 1.4 vẫn có thể tải và chạy trơn tru trên JVM Java 5 mà không cần biên dịch lại, giữ vững vị thế độc tôn của Java ở mảng Enterprise.
- **Hiểu lầm 2:** Java ban đầu được thiết kế cho Web.
  - *Sự thật:* Dự án ban đầu (Oak) nhắm vào Set-top boxes (thiết bị truyền hình tương tác). Sau khi thị trường này thất bại, Netscape mới mang Java lên Web qua khái niệm Applet.

## 2. Real Production Problems (Bài toán thực tế)
- **Technical Debt từ quá khứ:** Rất nhiều công ty sử dụng các class cũ (từ Java 1.0) như `java.util.Date`, `Vector`, `Hashtable` vào hệ thống mới. Hậu quả là `Date` không thread-safe gây sai lệch dữ liệu, còn `Vector` bị lock đồng bộ quá mức làm ứng dụng nghẽn cổ chai (bottleneck) về hiệu năng.

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao Java lại có kiểu Primitive (`int`, `long`) thay vì coi mọi thứ là Object (như Smalltalk/Ruby)?**
  - **Lịch sử:** Vào năm 1995, phần cứng cực kỳ yếu. Nếu mọi biến đều là Object, JVM sẽ quá tải vì object overhead và GC liên tục. Cung cấp Primitives là một sự thỏa hiệp (compromise) vì hiệu suất để cạnh tranh với C/C++. Mãi đến Project Valhalla hiện nay mới đang cố giải quyết sự phân mảnh này.
- **Tại sao `String` lại là Immutable?**
  - **Lịch sử:** Khi Java bắt đầu phổ biến qua Applet trên trình duyệt web, tính bảo mật (Security) được đặt lên hàng đầu. Nếu `String` (dùng để lưu username, password, network URL, file path) có thể bị sửa đổi sau khi đã cấp quyền, hacker có thể dễ dàng tấn công.

## 4. Official References
- **JLS:** Phụ lục về lịch sử cú pháp.
- **Oracle Docs:** Java Version History & Release Notes.
- **Wikipedia:** History of Java.
- **JEPs:** JEP 322 (Time-Based Release Versioning) - Quyết định cách đánh số phiên bản mới.

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu (Góc nhìn Lịch sử & Tiến hóa)

### 5.1. Định nghĩa
Lịch sử Java là quá trình tiến hóa từ một ngôn ngữ hướng thiết bị nhúng (Oak - 1991) thành nền tảng Web (Applets - 1995), sau đó thống trị Server-side (J2EE/Java EE - 1999) và hiện nay là nền tảng Cloud Native/Microservices.

### 5.2. Bài toán thực tế
Mỗi thời kỳ, Java giải quyết một bài toán khác nhau:
- **1995:** Giải quyết sự đa dạng phần cứng của thiết bị qua máy ảo (WORA).
- **2004 (Java 5):** Giải quyết lỗi ép kiểu (ClassCastException) qua Generics.
- **2014 (Java 8):** Giải quyết bài toán đa nhân CPU qua Stream API và hàm Lambda.

### 5.3. Vì sao Java sinh ra tính năng này
Sự bảo thủ trong việc cập nhật ngôn ngữ giúp các ngân hàng, chính phủ và tập đoàn lớn tin tưởng. Java không chạy theo trend, Java chỉ thêm tính năng khi nó đã được chứng minh sự đúng đắn (như cách mượn Lambda từ functional languages).

### 5.4. Lịch sử hình thành
- **1991:** Green Team (James Gosling, Mike Sheridan, Patrick Naughton) bắt đầu dự án.
- **1995:** Ra mắt Java 1.0 (Write Once, Run Anywhere).
- **2009:** Sun Microsystems bị Oracle thâu tóm, dấy lên lo ngại, nhưng thực tế Oracle đã đầu tư khổng lồ giúp Java lột xác.

### 5.5. Evolution qua các phiên bản (Các mốc lịch sử)
- **JDK 1.1 (1997):** Inner Classes, JDBC, RMI.
- **J2SE 1.2 (1998):** Collections Framework (Cuộc cách mạng đầu tiên thay thế Vector/Hashtable).
- **J2SE 5.0 (2004):** Generics, Annotations, Autoboxing, Concurrency API (`java.util.concurrent` bởi Doug Lea).
- **Java SE 8 (2014):** Lambda, Streams, Default Methods trong Interface, Metaspace (thay thế PermGen).
- **Java SE 9 (2017):** Module System (Project Jigsaw). Bắt đầu vòng đời release 6 tháng.
- **Java SE 11 (2018):** LTS đầu tiên của kỷ nguyên mới, `var`.
- **Java SE 17 (2021):** LTS, Text Blocks, Records.
- **Java SE 21 (2023):** LTS, Virtual Threads, ZGC Generational.

### 5.6. Design Rationale
"Tương thích ngược là Thượng đế". Một chương trình biên dịch bằng JDK 1.0 năm 1995 vẫn có thể chạy trên JDK 21 mà không gặp lỗi (trừ khi gọi các hàm JVM bị gỡ bỏ).

### 5.7. JLS quy định gì
JLS phải cõng trên lưng hàng chục năm rác lịch sử. Ví dụ, từ khóa `goto` và `const` được JLS bảo lưu nhưng không bao giờ có tác dụng, để đề phòng tương lai hoặc ngăn dev dùng sai lầm từ C++.

### 5.8. JVMS quy định gì
JVMS có rất ít opcode mới được thêm vào. Ví dụ `invokedynamic` thêm vào Java 7 (để hỗ trợ Ruby/Python) chính là nền tảng để Java 8 triển khai Lambda Expression siêu nhanh, không phải tạo class vô danh (anonymous classes) tràn ngập bộ nhớ.

### 5.9. Compiler xử lý thế nào
Compiler qua thời gian tiến hóa để bọc (sugar) các tính năng mới thành bytecode cũ. (Ví dụ: switch-string từ Java 7 chỉ là chiêu trò compiler băm chuỗi thành mã hash (int) rồi dùng `lookupswitch`).

### 5.10. Bytecode được sinh ra
Opcode `invokedynamic` (JSR 292) là thay đổi lịch sử lớn nhất của tập lệnh máy ảo từ 1.0, cho phép phương thức được liên kết động tại runtime thay vì hardcode ở compile-time.

### 5.11. JVM xử lý
Năm 1995 JVM chỉ là thông dịch viên thuần túy (rất chậm). Năm 1999 HotSpot ra đời với JIT. Từ đó cấu trúc JVM thay đổi hoàn toàn, ưu tiên tối ưu hóa runtime thay vì compile time.

### 5.12. Runtime xử lý
Trong lịch sử, cấu trúc Runtime Memory đã thay đổi lớn nhất ở Java 8: Xóa bỏ `PermGen` (nằm trong Heap, hay báo lỗi `OutOfMemoryError: PermGen space` khi deploy quá nhiều) và thay bằng `Metaspace` nằm ở Native Memory (RAM của OS).

### 5.13. OpenJDK triển khai ra sao
Năm 2006, Sun Microsystems mở mã nguồn Java thành OpenJDK theo giấy phép GPL. Đây là bước ngoặt lịch sử giúp Java không bị chết chìm như một phần mềm độc quyền.

### 5.14. HotSpot xử lý thế nào
HotSpot trước đây có 2 bản: Client (-client) và Server (-server). Nhờ phần cứng mạnh lên, từ Java 8, chế độ Tiered Compilation kết hợp cả hai, tạo nên Mixed-mode hiện đại.

### 5.15. Memory thay đổi ra sao
Java ngày càng ngốn RAM qua thời gian do các abstraction khổng lồ. Tuy nhiên, Java 11 giới thiệu Compressed Oops và tối ưu String (Compact Strings) để lưu String bằng mảng `byte[]` thay vì `char[]` (2 bytes), giúp tiết kiệm tới 30% Heap cho các ứng dụng web.

### 5.16. GC ảnh hưởng gì
- Java 1: Serial GC (Dừng ứng dụng rất lâu).
- Java 1.4: CMS GC (Giảm thời gian dừng).
- Java 9: G1 GC trở thành mặc định (Thỏa hiệp giữa throughput và pause time).
- Java 21: ZGC (Thời gian dừng dưới 1 mili-giây, bất chấp Heap 16 Terabytes).

### 5.17. Thread-safe hay không
Java 1.0 ra mắt `Vector`, `StringBuffer` mặc định thread-safe bằng cách đặt `synchronized` vào mọi hàm, khiến nó chậm kinh khủng. Lịch sử đã chứng minh điều này sai, và Java 1.2 ra mắt `ArrayList`, `StringBuilder` không thread-safe nhưng nhanh, nhường quyền kiểm soát concurrency cho lập trình viên.

### 5.18. Immutable hay Mutable
Qua các bản cập nhật, thiết kế ngôn ngữ chuyển dần từ Mutable (Java Beans) sang Immutable (Records, java.time API thay cho java.util.Date).

### 5.19. Hidden Cost
Chi phí lịch sử tốn kém nhất là Boxing/Unboxing (được giới thiệu ở Java 5). Developer lười dùng `Integer` thay cho `int`, gây ra áp lực GC khổng lồ dưới nền JVM.

### 5.20. Time Complexity
Không thay đổi nhiều theo lịch sử.

### 5.21. Space Complexity
Nhờ Compact String ở Java 9, bộ nhớ tổng thể lưu chuỗi đã giảm một nửa so với Java 8.

### 5.22. CPU Cache ảnh hưởng
Cache locality ngày càng tệ do kiến trúc CPU đa lõi ngày càng sâu, trong khi mô hình Pointer của Java 1.0 không đổi. Lịch sử đang chờ Project Valhalla giải quyết.

### 5.23. Cache Locality
Bị bỏ quên trong hàng chục năm đầu tiên, ngày nay trở thành rào cản hiệu năng lớn nhất của Java.

### 5.24. Branch Prediction
Mặc dù Java rườm rà, JIT Compiler ngày nay đã có thể bẻ gãy mọi logic vòng lặp để lừa Branch Prediction của CPU, nhờ dữ liệu thu được sau 20 năm phát triển Compiler.

### 5.25. Escape Analysis
Tính năng này được thêm vào từ Java 6 (2006) để giảm áp lực tạo Object do lối code "Cái gì cũng new" của OOP.

### 5.26. JIT Optimization
Ban đầu JIT bị nghi ngờ, ngày nay nó là vũ khí sắc bén nhất của Java, vượt trội hơn AOT ở một số kịch bản cụ thể (ví dụ: tối ưu hàm dựa trên dữ liệu thật ở runtime).

### 5.27. Intrinsics
Theo thời gian, JVM bổ sung hàng nghìn hàm intrinsic, lợi dụng các tập lệnh riêng của từng chip (Intel, ARM M1/M2) để tính mã hóa AES hay Hash nhanh gấp 10 lần code bytecode thuần.

### 5.28. Vectorization
Từ Java 16+, Vector API ra đời, đẩy mạnh tận dụng SIMD.

### 5.29. Performance
Từ ứng dụng Applet rùa bò năm 1996 đến Core Banking System xử lý hàng triệu TPS năm 2023.

### 5.30. Khi nào nên dùng
Luôn cập nhật lên phiên bản LTS mới nhất (8 -> 11 -> 17 -> 21) để nhận tối ưu hiệu năng miễn phí mà không cần sửa một dòng code nào.

### 5.31. Khi nào không nên dùng
Sử dụng các phiên bản cũ không còn hỗ trợ (như Java 6, 7) ở môi trường public do lỗ hổng bảo mật rách nát và TLS lỗi thời.

### 5.32. Sai lầm thường gặp
Cố gắng ép ứng dụng Java chạy theo phong cách của ngôn ngữ khác (C, Node) thay vì thuận theo chiều lịch sử thiết kế OOP của nó.

### 5.33. Best Practices
Nếu gặp class có tên `StringBuffer`, `Vector`, `Hashtable`, `Date`, `Calendar`, `Stack` (kế thừa Vector), hãy thay thế chúng bằng API hiện đại (`StringBuilder`, `ArrayList`, `ConcurrentHashMap`, `java.time.LocalDate`, `ArrayDeque`).

### 5.34. Anti-patterns
Từ chối cập nhật JDK vì sợ lỗi hệ thống. Việc giậm chân tại Java 8 có thể khiến doanh nghiệp tốn tiền duy trì server gấp đôi so với Java 21 do chi phí RAM và CPU footprint.

### 5.35. Enterprise Usage
Oracle quyết định thu phí JDK, nhưng OpenJDK cứu cánh. Ngày nay, các ngân hàng xài Eclipse Temurin, Amazon Corretto hoàn toàn miễn phí nhưng vẫn đảm bảo sức mạnh tuyệt đối.

---

## 6. Phân tích Code Lịch sử (Tàn dư cũ và Hiện đại)

```java
import java.util.*;

public class HistoryEvolution {
    public static void main(String[] args) {
        // Java 1.0 - Lỗi thời (Mặc định Synchronized, Chậm)
        Vector<String> vector = new Vector<>();
        vector.addElement("Cổ đại");

        // Java 1.2 - Collections Framework (Nhanh, Không Synchronized)
        List<String> list = new ArrayList<>();
        list.add("Trung đại");

        // Java 5 - Generics & For-each
        for (String item : list) {
            System.out.println(item);
        }

        // Java 8 - Lambda & Stream
        list.forEach(System.out::println);
        
        // Java 11 - var keyword (Giảm Boilerplate)
        var modernList = List.of("Hiện đại", "Tương lai");
    }
}
```

**Phân tích từng dòng & Keyword:**
- `Vector`: Ký ức đau buồn. Mọi method đều có `synchronized`, nếu dùng trong Single Thread, JVM vẫn phải kiểm tra lock liên tục. (Dù C2 JIT sau này có Lock Elision nhưng vẫn chậm).
- `ArrayList`: Array linh động, giải phóng lập trình viên khỏi Lock. Trở thành class được dùng nhiều nhất trong lịch sử Java.
- `Generics (<String>)`: Compile-time check. Sang Bytecode, `String` bị xóa bỏ thành `Object` (Type Erasure) và tự động sinh mã ép kiểu (`checkcast`).
- `var`: Trình biên dịch suy luận kiểu, không thay đổi bytecode.

---

## 7. Phần Internal
- **OpenJDK Source:** Khởi tạo `java.util.Vector` vẫn còn nguyên mã nguồn `public synchronized void addElement` cho mục đích tương thích ngược. Mở source code `ArrayList` bạn sẽ thấy nó hoàn toàn không có `synchronized`.
- **HotSpot:** Xử lý `forEach(System.out::println)` sẽ invoke opcode `invokedynamic` thay vì gọi method trực tiếp.

---

## 8. Phân tích Bytecode (Tác động của `invokedynamic`)
Khi dùng Lambda ở Java 8+, bytecode không tạo class giả. Nó dùng:
`invokedynamic #18,  0             // InvokeDynamic #0:accept:()Ljava/util/function/Consumer;`
Điều này giúp trì hoãn việc liên kết phương thức đến khi chạy thực tế qua cơ chế `CallSite` của JVM, tiết kiệm bộ nhớ Class Loader cực lớn so với Inner Class truyền thống.

---

## 9. Phân tích Memory (Sự ra đời của Metaspace)

```text
       [ Java 7 (Cũ) ]                 [ Java 8+ (Mới) ]
+---------------------------+    +---------------------------+
| Heap Memory               |    | Heap Memory               |
| +-----------------------+ |    | +-----------------------+ |
| | Young Gen (Eden/Surv) | |    | | Young Gen             | |
| +-----------------------+ |    | +-----------------------+ |
| +-----------------------+ |    | +-----------------------+ |
| | Old Gen               | |    | | Old Gen               | |
| +-----------------------+ |    | +-----------------------+ |
| +-----------------------+ |    +---------------------------+
| | PermGen (Metadata)    | |    
| | - Dễ bị đầy sinh OOM  | |    +---------------------------+
| +-----------------------+ |    | NATIVE MEMORY (OS RAM)  | |
+---------------------------+    | +-----------------------+ |
                                 | | Metaspace (Metadata)  | |
                                 | | - Tự mở rộng theo RAM | |
                                 | +-----------------------+ |
                                 +---------------------------+
```
Việc xóa bỏ PermGen là quyết định lịch sử giải quyết triệt để lỗi sập server khi undeploy/redeploy các ứng dụng web cồng kềnh (Tomcat/WebLogic) liên tục.

---

## 10. JVM Internals (Thay đổi qua thời gian)
Từ một bộ thông dịch "đọc từng dòng" ở năm 1995, JVM tiến hóa thành cỗ máy phức tạp nhất loài người từng viết ra. Hệ thống Profiler của JVM ngày nay có thể đếm xem nhánh if/else nào chạy 90% số lần, và biên dịch mã giả định luôn chạy nhánh 90% đó.

---

## 11. Garbage Collection (Sự tiến hóa)
GC từng là nỗi ác mộng của Java (The Stop-the-world Curse). Các phiên bản cũ dừng ứng dụng (Freeze) vài giây để gom rác. Điều đó khiến Java không dùng được cho HFT (Giao dịch tần suất cao). Ngày nay, ZGC (Java 21) cho phép chạy xuyên qua Terabytes rác mà ứng dụng không bị khựng lại quá 1 mili-giây nhờ thuật toán Colored Pointers.

---

## 12. Concurrency Analysis (Lịch sử)
- **Cổ đại (1.0):** `Thread`, `synchronized`, `wait`, `notify`. Code dễ bị deadlock.
- **Trung đại (5.0):** JSR-166 ra mắt `java.util.concurrent`. `ExecutorService`, `Lock`, `ConcurrentHashMap`. Kỷ nguyên vàng.
- **Hiện đại (8.0):** `CompletableFuture` mượn từ JavaScript promise.
- **Cách mạng (21):** `Virtual Threads` (Project Loom), thay đổi hoàn toàn kiến trúc thread-per-request sang non-blocking trong suốt (transparent).

---

## 13. Edge Cases (Di sản quá khứ)
- Sử dụng `Thread.stop()` hoặc `Thread.suspend()`: Các hàm này có từ Java 1.0 nhưng bị đánh dấu `@Deprecated(forRemoval=true)` vì chúng gây deadlock kinh khủng (Thread chết khi chưa kịp nhả lock).
- Sử dụng hàm tạo `new Integer(5)` thay vì `Integer.valueOf(5)`: Hàm tạo đã bị deprecate từ Java 9 vì nó phá vỡ cơ chế Integer Cache (-128 đến 127).

---

## 14. Best Practices
Hãy luôn hướng về tương lai. Dùng `java.time` thay thế `java.util.Date`. Dùng `var` khi kiểu dữ liệu đã quá hiển nhiên. Dùng `Records` thay thế Java Beans (Lombok) cho các Data Transfer Objects (DTO).

---

## 15. Anti-patterns
"Chúng ta luôn code thế này từ thời Java 7". Tâm lý ngại đổi mới dẫn đến việc viết Stream API theo kiểu For-loop, hoặc cố dùng `synchronized` thay vì `ConcurrentHashMap`.

---

## 16. Interview Questions

### Junior
- **Câu hỏi:** Kể tên 2 API đã lỗi thời (deprecated) hoặc thiết kế sai lầm từ thời Java cổ đại và API nào thay thế chúng hiện nay?
- **Mục tiêu:** Kiểm tra xem sinh viên có dùng kiến thức cũ rích trên mạng không.
- **Đáp án:** `java.util.Vector` -> `ArrayList`. `java.util.Date` -> `java.time.LocalDate/LocalDateTime`. `StringBuffer` -> `StringBuilder`.

### Middle
- **Câu hỏi:** Tại sao `String` được thiết kế là Immutable ngay từ đầu?
- **Mục tiêu:** Hiểu sâu về bảo mật và thiết kế cốt lõi.
- **Đáp án:** An toàn Thread (Thread-safe implicitly), dùng làm Key cho HashMap an toàn (Hash không bao giờ đổi), String Pool tiết kiệm memory, và cốt lõi nhất: Bảo mật (Không bị sửa thông tin nhạy cảm ở runtime).

### Senior
- **Câu hỏi:** Generics Type Erasure sinh ra do Backward Compatibility. Nó gây ra hậu quả gì ở runtime?
- **Mục tiêu:** Hiểu giới hạn của Java Compiler.
- **Đáp án:** Ở runtime, JVM không biết list đang chứa kiểu gì (`List<String>` hay `List<Integer>` đều biến thành `List<Object>`). Hậu quả là không thể làm những việc như: `new T()`, hay `if (obj instanceof List<String>)` (lỗi compile).

### Architect
- **Câu hỏi:** Giám đốc công nghệ yêu cầu nâng cấp hệ thống lõi từ Java 8 lên Java 21. Là Architect, bạn chỉ ra rủi ro và cách khắc phục nào về mặt JVM internals?
- **Đáp án:** 
  1. Mô-đun hóa (Jigsaw) từ Java 9 có thể bẻ gãy các thư viện dùng Reflection hack vào nội bộ JDK (như `sun.misc.Unsafe`). Cần chạy mode `--add-opens` trong quá trình migration.
  2. G1GC (hoặc ZGC) thay thế ParallelGC ở Java 8 có thể làm giảm Throughput thuần túy mặc dù Pause Time cực tốt, cần test benchmark cẩn thận.
  3. Cần cập nhật toàn bộ thư viện Bytecode manipulation (ASM, ByteBuddy, Spring, Hibernate) để hỗ trợ format class của Java 21.

---

## 17. Exercises (Bài tập)

**Cơ bản:**
1. Viết code dùng class `java.util.Date` và chứng minh nó có thể bị thay đổi giá trị (Mutable).
2. Viết lại bài 1 sử dụng `java.time.LocalDate` và chứng minh nó là Immutable.
3. So sánh thời gian thực thi của `Vector` và `ArrayList` khi cùng `add` 10 triệu phần tử trên 1 luồng.

**Trung bình:**
1. Tìm hiểu lệnh khởi chạy JVM của một dự án cũ chạy Java 8 có chứa cấu hình `-XX:MaxPermSize=256m`. Chạy lệnh đó trên JDK 21 xem cảnh báo (Warning) của JVM là gì.
2. Dùng Reflection gọi hàm bị cấm truy cập từ Java 9 (cố tình import package `sun.*`).

**Nâng cao:**
1. Quan sát bytecode của đoạn mã dùng Generic `List<String> list = new ArrayList<>()`. Kiểm chứng lệnh `checkcast` mà trình biên dịch phải chèn vào khi lấy dữ liệu ra khỏi list.

---

## 18. Challenge Project
**Dự án:** Trình kiểm tra nợ kỹ thuật (Technical Debt Scanner).
Viết một chương trình Java đơn giản sử dụng ASM Library hoặc Java Reflection, quét qua một file `.class` (hoặc `.jar`). Nếu phát hiện code sử dụng `Vector`, `Hashtable`, `StringBuffer` hoặc `java.util.Date`, chương trình in ra cảnh báo "Phát hiện mã cổ đại!".

---

## 19. FAQ
- **Java đã 30 năm tuổi, liệu nó có chậm chạp và cũ kỹ so với Rust hay Go?**
  - Cú pháp có thể dài dòng hơn, nhưng lõi JVM là một kiệt tác kỹ thuật. Hiệu suất ở runtime của Java (sau khi JIT warm-up) luôn nằm trong top ngôn ngữ lập trình nhanh nhất thế giới cho backend.
- **Có nên học Java 8 nữa không?**
  - Không. Hãy học trực tiếp Java 21. Java 8 đã là di sản (Legacy). Dù công ty bắt làm Java 8, việc học kiến trúc hiện đại giúp bạn có tư duy thiết kế tốt hơn.

---

## 20. Bảng so sánh tiến hóa

| Tính năng | Java Cổ đại (1.0 - 1.4) | Java Trung Đại (5 - 8) | Java Hiện Đại (9 - 21) |
| :--- | :--- | :--- | :--- |
| **Bao đóng kiểu** | Đúc ép bằng tay `(String)` | Generics (`<String>`) | `var`, Type Inference |
| **Đa luồng** | `Thread`, `synchronized` | `java.util.concurrent` | Virtual Threads (Loom) |
| **Xử lý luồng data** | `for`, `while` | Lambda, Streams | Pattern Matching |
| **Bộ thu gom rác** | Serial, CMS | Parallel, G1 | ZGC, Shenandoah |
| **Kiến trúc mã** | JAR khổng lồ | JAR hell | Java Platform Module (JPMS)|

---

## 21. Sơ đồ ASCII Architecture (Lịch sử tiến hóa Memory)

```text
    Java 1.0 đến Java 7                  Java 8 đến Hiện tại
    
 +-------------------------+          +-------------------------+
 | Heap Memory             |          | Heap Memory             |
 |                         |          |                         |
 | +---------------------+ |          | +---------------------+ |
 | | Eden Space          | |          | | Eden Space          | |
 | +---------------------+ |          | +---------------------+ |
 | +---------------------+ |          | +---------------------+ |
 | | Survivor Space      | |          | | Survivor Space      | |
 | +---------------------+ |          | +---------------------+ |
 | +---------------------+ |          | +---------------------+ |
 | | Tenured (Old) Gen   | |          | | Tenured (Old) Gen   | |
 | +---------------------+ |          | +---------------------+ |
 | +---------------------+ |          +-------------------------+
 | | PermGen (Classes)   | |              (Tách biệt hoàn toàn) 
 | | [String Pool Cũ]    | |          +-------------------------+
 | +---------------------+ |          | Native Memory (OS)      |
 +-------------------------+          | +---------------------+ |
         (Giới hạn, dễ OOM)           | | Metaspace           | |
                                      | | [Class Metadata]    | |
                                      | +---------------------+ |
                                      +-------------------------+
                                         (Dùng cạn RAM thì thôi)
```

---

## 22. Kiến thức liên kết

### Kiến thức tiên quyết
- Đã đọc chương `01-Introduction.md`.

### Kiến thức đã sử dụng
- Generics, GC, Threading, Memory Model, Bytecode, JDK Versioning.

### Kiến thức sẽ học tiếp
- `03-JDK-JRE-JVM.md`: Nhận diện rõ 3 khái niệm thường bị nhầm lẫn nhất.
- `04-Compilation-Execution.md`: Hiểu chi tiết quá trình biên dịch ngày nay so với xưa.

### Liên hệ với Spring Framework
Spring Framework là nhân chứng sống cho lịch sử Java. Spring 1.0 dùng toàn XML vì Java ngày đó chưa có Annotations (Java 5). Spring 3.0 bắt đầu chuyển sang Annotations. Spring 5.0 (WebFlux) chạy theo xu hướng Reactive để cứu vãn Thread IO. Spring 6 / Boot 3 hiện tại bắt buộc tối thiểu Java 17 để tận dụng tối đa sức mạnh thế hệ mới.

### Liên hệ với Hibernate
Hibernate ra đời vì JDBC cổ điển quá khủng khiếp để viết và quản lý. Nhưng việc ánh xạ (Mapping) từ Object Relational Model (ORM) lại phải dùng Type Erasure của Java Generics khiến nội bộ Hibernate phải sử dụng rất nhiều Proxy (CGLib) và Reflection.

---

## 23. Evolution
Bài này chính là chương nói về Sự tiến hóa (Evolution) của ngôn ngữ, cho thấy triết lý "Không bỏ rơi bất cứ đoạn code cũ nào" của Sun/Oracle. Đổi lại, Compiler và JVM phải cõng rất nhiều nợ kỹ thuật (Technical Debt) để che giấu sự cũ kỹ cho lập trình viên.

## 24. Source Code Walkthrough
Nếu bạn mở lớp `java.lang.Object`, bạn sẽ thấy các hàm `wait()`, `notify()`. Đây là di sản của thập niên 90 khi Java muốn mọi đối tượng đều có thể trở thành Monitor Lock cho thiết kế đa luồng. Ngày nay nó bị coi là một anti-pattern về thiết kế (God Object), nhưng không bao giờ xóa được nữa.

## 25. Hands-on Lab
- **Lab phân tích tàn dư:** 
  1. Viết code dùng `@Deprecated` (như `new Integer(10)`).
  2. Dùng lệnh `javac -Xlint:deprecation` để xem cách trình biên dịch nhắc nhở bạn về quá khứ.

## 26. Enterprise Case Study
Khi Twitter nâng cấp nền tảng từ Java 8 lên Java 11, họ gặp lỗi vỡ vụn (break) hàng loạt vì Java 11 đã loại bỏ vĩnh viễn các module `java.se.ee` (như JAXB, JAX-WS) ra khỏi bộ JDK chuẩn. Việc gọt giũa này giúp JDK nhẹ hơn trên Docker, nhưng buộc doanh nghiệp phải khai báo thư viện bổ sung vào Maven một cách thủ công.

## 27. Knowledge Graph
*(Cây kỹ năng)*
`01-Introduction` 
   --> **`02-History-of-Java`** 
      --> `Backward Compatibility` 
      --> `JVM Evolution (Metaspace, JIT)` 
      --> `Legacy API vs Modern API`

===== HẾT FILE 02 =====
