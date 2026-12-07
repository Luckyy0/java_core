# Phần 1 - Java Foundation: 10 - Development Environment & Build Tools

**Mức độ quan trọng:** ★★★☆☆ Có ích
**Lý do:** Bạn có thể viết code Java bằng Notepad và dịch bằng lệnh `javac`, nhưng trong thế giới Enterprise (Doanh nghiệp), không ai làm vậy. IDE (IntelliJ/Eclipse) tăng năng suất gấp 10 lần, còn Build Tools (Maven/Gradle) là xương sống của mọi hệ thống CI/CD (Tích hợp và Triển khai liên tục). Nắm vững môi trường không chỉ giúp bạn code nhanh hơn mà còn giúp bạn cứu vãn hệ thống khỏi thảm họa "Dependency Conflict" (Xung đột thư viện).

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** Lỗi biên dịch trên IDE (IntelliJ) và lỗi biên dịch của Maven là giống nhau.
  - *Sự thật:* IDE sử dụng trình biên dịch nội bộ của riêng nó (ví dụ: Eclipse Compiler for Java - ECJ hoặc trình biên dịch ngầm của IntelliJ) để báo lỗi cú pháp theo thời gian thực (Real-time). Trong khi đó, Maven gọi trình biên dịch `javac` chuẩn của bộ JDK bạn cấu hình. Đôi khi IDE không báo lỗi nhưng gõ lệnh `mvn clean install` lại văng lỗi (hoặc ngược lại) do cấu hình JDK giữa IDE và Maven bị lệch pha.
- **Hiểu lầm 2:** Tải một thư viện (Ví dụ Spring) chỉ cần ném file `.jar` vào thư mục dự án là xong.
  - *Sự thật:* Trong các ứng dụng thực tế, Spring phụ thuộc vào Hibernate, Hibernate phụ thuộc vào Jackson, Jackson phụ thuộc vào thư viện X, Y, Z. Quá trình này gọi là Transitive Dependencies (Phụ thuộc bắc cầu). Việc quản lý thủ công hàng trăm file `.jar` là bất khả thi. Đó là lý do Maven/Gradle ra đời để tự động tải cây phụ thuộc này.
- **Hiểu lầm 3:** Maven sinh ra chỉ để tải thư viện.
  - *Sự thật:* Maven là một "Build Lifecycle Management" (Quản lý Vòng đời Triển khai). Tải thư viện chỉ là 1 khâu nhỏ. Chạy Unit Test tự động, Đóng gói (Package) ra `.war`/`.jar`, Gắn mã phiên bản (Versioning), Tạo tài liệu (Site) mới là sức mạnh thực sự của nó.

## 2. Real Production Problems (Bài toán thực tế)
- **Vấn đề JAR Hell (Xung đột Dependency):** Dự án tải thư viện `A` (yêu cầu `guava-15.jar`) và thư viện `B` (yêu cầu `guava-28.jar`). Ứng dụng vượt qua vòng Compile, chạy ngon lành ở máy Dev. Lên Production, khi một hàm gọi tới class của `guava-28`, ứng dụng văng `NoSuchMethodError` rồi sập. Nguyên nhân: JVM ClassLoader nạp `guava-15.jar` trước, và vì `guava-15` không có phương thức mới của bản 28, lỗi runtime nổ ra. Nếu không dùng lệnh `mvn dependency:tree` để tìm và diệt (Exclude) phiên bản cũ, bạn sẽ không bao giờ fix được bug này.
- **Vấn đề Environment Variables (Biến môi trường) "Tàng hình":** Cài 2 bản JDK 8 và JDK 17. Chạy trên IntelliJ chọn JDK 17, code xài `record` (tính năng mới) chạy hoàn hảo. Mở Terminal gõ `mvn clean package` lỗi banh chành `error: release version 17 not supported`. Nguyên nhân: Biến `JAVA_HOME` của hệ điều hành vẫn trỏ vào JDK 8, trong khi IDE đã chọc thẳng đường dẫn tuyệt đối vào thư mục JDK 17.

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao Maven bắt buộc thư mục source code phải nằm ở `src/main/java`?**
  - Trước khi có Maven (Thời kỳ Ant Build), mỗi dự án tự định nghĩa một cấu trúc thư mục lộn xộn (Vd: `src`, `source`, `code`). Maven ra đời mang theo triết lý **Convention over Configuration (Quy ước hơn Cấu hình)**. Bằng cách ép cả thế giới dùng chung 1 chuẩn `src/main/java`, Maven không cần một file cấu hình dài ngàn dòng để tìm thư mục chứa code nữa. Mọi lập trình viên Java đổi công ty đều mất đúng 0 giây để làm quen với cấu trúc dự án mới.

## 4. Official References
- **Apache Maven:** Maven POM Reference (`pom.xml` Specification).
- **Gradle Docs:** Gradle Build Lifecycle.
- **JEPs:** Không liên quan đến JLS/JVMS, Build tool là công cụ ngoài.

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu (Build Tools & Workspace)

### 5.1. Định nghĩa
Development Environment bao gồm: Bộ phát triển (JDK), Trình soạn thảo thông minh (IDE - IntelliJ/Eclipse/VSCode), và Công cụ tự động hóa bản dịch (Build Tools - Maven/Gradle) giúp chuẩn hóa toàn bộ quá trình từ mã nguồn ra tệp thực thi.

### 5.2. Bài toán thực tế
Bạn vừa join dự án 500,000 dòng code. Nếu không có Build Tool, sếp bắt bạn lên mạng tải bằng tay 300 cái file thư viện `.jar` ném vào thư mục `lib`, sau đó gõ lệnh `javac -cp ...` dài 50 mét trên Terminal. Bạn sẽ nộp đơn xin nghỉ việc ngay lập tức. Maven giải quyết việc đó bằng 1 cú click.

### 5.3. Vì sao Java sinh ra tính năng này
Hệ sinh thái mã nguồn mở của Java quá khổng lồ (Maven Central có hàng chục triệu tệp Jar). Bắt buộc phải có một công cụ quản lý thư viện tập trung (Giống như `npm` của Nodejs, `pip` của Python).

### 5.4. Lịch sử hình thành
- **Make/Ant (2000):** Viết script build bằng XML nhưng phải định nghĩa từng lệnh (compile, copy), không có quản lý thư viện.
- **Maven (2004):** Cuộc cách mạng. Định nghĩa Vòng đời (Lifecycle) và tải thư viện tự động (Dependency Management) từ Internet.
- **Gradle (2012):** Sinh ra để vượt qua sự cứng nhắc của định dạng XML trong Maven, sử dụng ngôn ngữ Groovy/Kotlin DSL để viết kịch bản build mềm dẻo hơn (Rất phổ biến bên Android).

### 5.5. Evolution qua các phiên bản
- Maven 2 -> Maven 3: Tối ưu hóa tải song song (Parallel downloads).
- Gradle: Dần chuyển từ Groovy sang Kotlin DSL để có Type-safe.

### 5.6. Design Rationale (POM.xml - Trái tim của Maven)
Project Object Model (POM) mô tả toàn bộ cấu hình dự án, plugin, và dependencies dựa trên tọa độ GAV (GroupId, ArtifactId, Version). GAV là hệ tọa độ chuẩn giúp định danh duy nhất mọi file `.jar` trên thế giới Java.

### 5.7. JLS quy định gì
JLS không hề biết đến sự tồn tại của IDE hay Maven.

### 5.8. JVMS quy định gì
JVMS chỉ quan tâm file `.class`. Việc Maven nén hàng nghìn file `.class` thành file `.jar` (Java ARchive) thực chất là định dạng nén `.zip` có thêm thư mục `META-INF`. JVM hỗ trợ đọc thẳng class từ file zip này.

### 5.9. Compiler (`javac`) xử lý thế nào
Maven bao bọc (wrap) lời gọi tới `javac` thông qua Plugin `maven-compiler-plugin`. Plugin này nhận cấu hình (`<source>17</source>`) từ `pom.xml` và sinh ra lệnh gọi `javac` tương ứng ở hậu trường.

### 5.10. Bytecode được sinh ra
Bytecode được Maven tập kết gọn gàng vào thư mục `target/classes`.

### 5.11. JVM xử lý
Khi chạy ứng dụng từ IDE, IDE sẽ tự động sinh ra một tham số `-classpath` cực dài, ghép toàn bộ thư mục thư viện `.jar` trong kho lưu trữ của Maven (Mặc định ở `~/.m2/repository`) chuyển cho JVM nạp (ClassLoader).

### 5.12. Runtime xử lý
Hoàn toàn không liên quan đến Build Tool. Build Tool kết thúc nhiệm vụ khi app bắt đầu chạy (ngoại trừ khi dùng lệnh `mvn spring-boot:run`).

### 5.13. OpenJDK triển khai ra sao
OpenJDK chỉ cung cấp bộ Tools (`javac`, `jar`, `javadoc`). Maven tự tải về và gọi các tool này.

### 5.14. HotSpot xử lý thế nào
Không liên quan.

### 5.15. Memory thay đổi ra sao (Build Tool Memory)
Các dự án khổng lồ cần rất nhiều RAM để biên dịch (AST Tree sinh ra trong lúc javac chạy). Nếu gặp lỗi `OutOfMemoryError` lúc BUILD, phải cấu hình biến môi trường `MAVEN_OPTS="-Xmx2g"` để cấp thêm RAM cho tiến trình chạy Maven.

### 5.16. GC ảnh hưởng gì
GC dọn rác của tiến trình Maven.

### 5.17. Thread-safe hay không
Maven 3+ hỗ trợ tính năng Parallel Build (chạy nhiều module cùng lúc) với cờ `mvn -T 1C clean install` (Chạy đa luồng, 1 luồng mỗi core CPU). Điều này yêu cầu cấu trúc của dự án không bị phụ thuộc vòng (Circular Dependency).

### 5.18. Immutable hay Mutable
Các bản release trên Maven Central (VD: `1.0.0`) là **Immutable (Bất biến)** tuyệt đối. Một khi đã đẩy lên chợ mạng (Central), bạn không bao giờ được phép sửa đổi file `.jar` đó. Nếu code sai, bắt buộc phải nâng version thành `1.0.1`.
(Ngoại trừ Snapshot version `1.0-SNAPSHOT` là mutable dùng cho môi trường dev).

### 5.19. Hidden Cost
Kích thước thư mục m2 (`~/.m2/repository`). Máy tính của một lập trình viên Java có thể tốn từ 5GB đến 20GB ổ cứng chỉ để lưu trữ rác thư viện dồn ứ qua nhiều năm nếu không được dọn dẹp thường xuyên.

### 5.20. Time Complexity
Quá trình Resolve Dependency (Tìm kiếm và tải thư viện) của Maven là duyệt cây (Tree Traversal). Độ phức tạp tăng theo số lượng thư viện.

### 5.21. Space Complexity
Ứng dụng Spring Boot có thể nặng 100MB, trong đó code của bạn 1MB, 99MB còn lại là thư viện từ Maven.

### 5.22. CPU Cache ảnh hưởng
Biên dịch dự án to rất ngốn CPU do tạo Object quá nhiều.

### 5.23. Cache Locality
Không áp dụng.

### 5.24. Branch Prediction
Không áp dụng.

### 5.25. Escape Analysis
Không áp dụng.

### 5.26. JIT Optimization
Quá trình Build không dùng JIT nhiều vì nó chạy luồng ngắn (Short-lived process). Gradle tối ưu bằng tính năng "Gradle Daemon" (Giữ một JVM chạy ngầm trên nền OS không tắt) để JIT kịp hâm nóng và tối ưu code build, giúp các lần compile sau nhanh gấp đôi.

### 5.27. Intrinsics
Không liên quan.

### 5.28. Vectorization
Không liên quan.

### 5.29. Performance (Maven vs Gradle)
Gradle dùng Incremental Build (Chỉ build lại file bị sửa code thay vì build lại cả cục như Maven cũ), nên thời gian build của Gradle trong dự án to (ví dụ Android) nhanh hơn Maven từ 2-10 lần.

### 5.30. Khi nào nên dùng Maven
Dự án Web Backend tiêu chuẩn. Cấu trúc XML tuy nhàm chán nhưng cứng nhắc, ai đọc cũng hiểu ngay. Đề cao sự ổn định (Stability).

### 5.31. Khi nào nên dùng Gradle
Khi cần viết các kịch bản build siêu phức tạp (If/Else, gọi API, thao tác File), hoặc làm Mobile (Android) do Google bảo kê.

### 5.32. Sai lầm thường gặp
Tải chung mã nguồn `.class` đã build từ máy tính chạy Windows, ném qua Linux (Server) chạy. Mặc dù Java là Đa nền tảng (WORA), nhưng đôi khi sự khác biệt về bảng mã (UTF-8 vs CP1252) trên OS khiến Build lỗi. Tốt nhất: Chỉ copy mã nguồn `.java` lên Server và để máy chủ CI/CD (Jenkins/GitLab CI) tự Build ra file tệp `.jar`.

### 5.33. Best Practices
Trong `pom.xml`, sử dụng `<dependencyManagement>` ở cấp độ dự án cha (Parent POM) để cố định chặt chẽ Version của tất cả các thư viện con. Tránh việc module A dùng bản 1.0, module B dùng bản 2.0 âm thầm phá nát hệ thống ở runtime.

### 5.34. Anti-patterns
Khai báo `<version>LATEST</version>`. Cực kỳ tai hại. Mỗi lần bạn gõ `mvn package`, nó tự chọc ra mạng lấy bản mới nhất (Có thể có Breaking changes không tương thích). Code chạy ngon hơm qua, hôm nay sụp đổ vô cớ (Non-deterministic Build).

### 5.35. Enterprise Usage
Các công ty Enterprise (Bank, Telco) cấm tiệt lập trình viên tải `.jar` trực tiếp từ Internet (Maven Central) do lo ngại virus/mã độc cấy vào thư viện (Supply Chain Attack). Họ dựng một server "Nexus" hoặc "Artifactory" nội bộ. Lập trình viên trỏ file `settings.xml` vào server nội bộ này, và công ty toàn quyền quét Virus các thư viện trước khi cho phép lập trình viên kéo về máy.

---

## 6. Phân tích Code - Giải Phẫu `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="...">
    <modelVersion>4.0.0</modelVersion>

    <!-- Tọa độ GAV (Định danh của chính dự án bạn) -->
    <groupId>com.mycompany.app</groupId>
    <artifactId>my-awesome-app</artifactId>
    <version>1.0-SNAPSHOT</version> 
    <!-- SNAPSHOT ám chỉ bản Dev đang phát triển, được phép ghi đè lên repository -->

    <!-- Cấu hình chuẩn hóa Compiler cho Maven -->
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- Nơi nhét mọi phụ thuộc -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.1.2</version>
        </dependency>
        
        <!-- Thư viện Test chỉ cần lúc test, không mang lên Production (Scope) -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>5.9.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

**Scope của Dependency (Cực Kì Quan Trọng Để Tiết Kiệm RAM cho Server):**
- `compile` (Mặc định): Đóng gói thẳng vào file JAR cuối, xài ở cả Dev lẫn Prod.
- `provided`: Đóng gói KHÔNG có nó. Ví dụ bạn code Servlet, thư viện `servlet-api` đã có sẵn ở trong Tomcat Server rồi. Dùng `provided` để báo Maven "Đừng bọc nó vào gói Jar của tôi, vì lên server Tomcat sẽ cho tôi mượn bộ này".
- `test`: Chỉ nạp vào ClassLoader khi chạy lệnh `mvn test`. Lên Prod sẽ rỗng. Giúp gói JAR siêu nhẹ.

---

## 7. Phần Internal
- Mọi khoá học Java đều thiếu phần này: Thực chất, Maven tải thư viện về nhét vào một cái hố sâu vô hình ở thư mục máy cá nhân (`C:\Users\Name\.m2\repository` trên Win, `~/.m2/repository` trên Linux). Rất nhiều lỗi lạ (Corrupted Zip File) do mạng chập chờn tải file bị hỏng 1/2 chừng, IDE không bao giờ báo lỗi đỏ, nhưng build bị sập nát bét. Cách giải quyết vật lý bạo lực nhưng hiệu quả nhất: Bật ổ cứng lên, Delete hoàn toàn thư mục `.m2/repository`, cho Maven kéo mạng tải lại từ đầu (Vài trăm MB)!

---

## 8. Sơ đồ ASCII Architecture (Vòng Đời Của Maven)

Quá trình chạy lệnh thần thánh: `mvn clean install`

```text
  [ clean ] ----> Xóa sạch thư mục /target (chứa các rác từ lần build cũ)

  (Bắt đầu Vòng đời mặc định - Default Lifecycle)
     |
     v
  [ validate ] -> Kiểm tra syntax cấu trúc pom.xml
     |
     v
  [ compile ] --> Maven gọi JDK `javac`, nạp code từ `src/main/java` sinh ra file `.class` thả vào `target/classes`.
     |
     v
  [ test ] -----> Chạy Unit Test tự động (Dùng thư viện ở `src/test/java`). 
                  *Nếu 1 Test Fail -> Maven BÁO LỖI VÀ NGỪNG BUILD NGAY LẬP TỨC!*
     |
     v
  [ package ] --> Cuộn đống `.class` và resources thành file `my-awesome-app-1.0.jar`
     |
     v
  [ verify ] ---> Kiểm tra tích hợp chéo
     |
     v
  [ install ] --> HÀNH ĐỘNG CỐT LÕI: Sao chép cái `jar` vừa nén vào cái kho `~/.m2/repository` 
                  trong máy nội bộ, để sau này Project B của bạn có thể khai báo Dependency dùng 
                  lại Code của Project A (my-awesome-app).
```

---

## 9. Phân tích Memory (Sự tốn kém I/O)
IntelliJ ngốn rất nhiều RAM (Khoảng 2GB-4GB) vì tính năng **Indexing** (Lập chỉ mục). IntelliJ quét toàn bộ source code của bạn, quét LUÔN cả bytecode trong hàng ngàn file `.jar` mà Maven tải về, đưa cấu trúc Class vào cây tìm kiếm nhị phân ngầm trên RAM. Từ đó khi bạn gõ `Ctrl + Space`, nó nhả gợi ý Autocomplete trong 1 mili-giây.

---

## 10. JVM Internals (Định dạng cấu trúc Classpath - `java -cp`)
Lệnh chạy một chương trình Java nhiều thư viện vô cùng đáng sợ. Nó dài như sau:
`java -cp ".;lib/guava.jar;lib/spring.jar;lib/hibernate.jar..." com.mycompany.Main`
Kể từ Java 9, nếu hệ thống áp dụng Jigsaw (Mô-đun), `-cp` được thay bằng `--module-path` (hoặc `-p`), báo cho ClassLoader phải chạy cơ chế kiểm soát gói (Encapsulation) khép kín, an toàn hơn.

---

## 11. Edge Cases (Bẫy bóng đen - Shadowing)
Có hai lớp cùng mang tên `com.utils.StringUtils`. Lớp 1 do bạn tự viết. Lớp 2 đến từ thư viện Apache Commons Lang kéo bằng Maven.
Java ClassLoader sẽ nạp Class nào?
**Trả lời:** Tuỳ thuộc vào thứ tự chuỗi xuất hiện trong biến môi trường `-cp`. Do Maven quyết định thuật toán sắp xếp (Alphabetical), kết quả nạp cực kỳ khó đoán. Lời khuyên: Đừng bao giờ đặt tên package trùng với tên package chuẩn của các thư viện lớn.

---

## 12. Interview Questions

### Junior
- **Câu hỏi:** Em cấu hình biến môi trường `JAVA_HOME` để làm gì?
- **Mục tiêu:** Hiểu biết cơ bản về Hệ Điều Hành.
- **Đáp án:** Hệ điều hành và các công cụ như Maven, Tomcat không biết bộ JDK cài ở ổ C hay ổ D. Chúng quy ước với nhau sẽ lên hệ điều hành tìm kiếm biến môi trường `JAVA_HOME`. Cấu hình biến này trỏ vào thư mục gốc của JDK (VD: `C:\Program Files\Java\jdk-21`) giúp các Build tool tự mò vào thư mục con `bin` để gọi `javac`.

### Middle
- **Câu hỏi:** Giải thích khái niệm "Transitive Dependency" (Phụ thuộc bắc cầu) trong Maven và cách giải quyết xung đột bằng `<exclusions>`?
- **Mục tiêu:** Kỹ năng sinh tồn ở môi trường Production (Fix JAR Hell).
- **Đáp án:** Transitive Dependency là khi Project của bạn `->` cần Lib A `->` Lib A lại cần Lib B. Maven sẽ tự tải B về. Rủi ro xảy ra khi Project `->` cần Lib C `->` C lại cần Lib B (Nhưng khác version). Maven sẽ áp dụng luật "Gần nhất chiến thắng" (Nearest definition). Để chủ động fix, mình vào thẻ khai báo Lib A, thêm block `<exclusions>` rồi khai báo bỏ qua Lib B. Từ đó ép toàn bộ hệ thống phải xài Lib B do Lib C kéo về.

### Senior
- **Câu hỏi:** Phân biệt vòng đời `mvn package` và `mvn install`. Khi nào dùng lệnh nào? Nếu tôi muốn deploy lên môi trường Production, tôi có nên dùng `mvn install` trên Server chạy thật (Linux) không?
- **Mục tiêu:** Hiểu luồng Release phần mềm.
- **Đáp án:** 
  - `package`: Đóng gói class thành file `.jar/war` thả vào thư mục `target` của chính dự án đó.
  - `install`: Gọi chạy toàn bộ bước của `package`, và thêm bước copy tệp `.jar` đó nhét vào hòm chứa cục bộ `~/.m2` ở máy đang gõ lệnh, giúp các dự án khác trên cùng máy tính có thể gọi nó.
  - **Trên Server Production:** TUYỆT ĐỐI KHÔNG mang mã nguồn và gõ Maven để build trên máy chủ Production (Tốn RAM, rác ổ cứng, rủi ro biên dịch sai do môi trường chệch). Máy chủ Prod chỉ nhận file `.jar` đã được build sẵn từ máy chủ Jenkins (CI), và chỉ gõ lệnh `java -jar` để chạy.

### Architect
- **Câu hỏi:** Maven tải hàng ngàn thư viện dựa trên SHA-1 (Checksum). Đã có nghiên cứu cho thấy thuật toán băm SHA-1 có tỷ lệ đụng độ (Collision) và có thể bị giả mạo. Phân tích rủi ro bảo mật Supply Chain nếu một Hacker sửa file thư viện gốc trên Maven Central bằng một file chứa mã độc có cùng mã SHA-1? Làm sao thiết kế hệ thống build an toàn chống lại điều này?
- **Đáp án:** Hacker có thể lừa Maven vì quá trình kiểm tra toàn vẹn tải xuống của Maven cổ điển phụ thuộc nhiều vào md5/sha1. Giải pháp phòng thủ lớp mây (Enterprise cấp tiến): 
  1) Chuyển toàn bộ check sang SHA-256 (hoặc GPG Signature Verify qua plugin).
  2) Dùng công cụ Snyk hoặc OWASP Dependency-Check cắm vào Phase `verify` của Maven. Nếu nó quét mã byte thấy signature của mã độc đã công bố trên CVE (Common Vulnerabilities), nó sẽ Bẻ gãy (Fail) luôn quá trình Build (Đèn đỏ CI/CD).
  3) Chặn ra Internet, ép build thông qua Nexus Repository có lớp quét tường lửa.

---

## 13. Exercises (Bài tập)

**Cơ bản:**
1. Cài đặt JDK (17 hoặc 21). Mở Command Line gõ `javac -version` để chắc chắn biến `JAVA_HOME` đã hoạt động.
2. Tải và giải nén Apache Maven. Cài biến `M2_HOME`. Gõ `mvn -v`.

**Trung bình:**
1. Tạo dự án Java thuần bằng Command (Không dùng IDE):
   Gõ `mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false`.
2. Truy cập thư mục, gõ `mvn clean package`.
3. Chạy ứng dụng bằng lệnh: `java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App`.

**Nâng cao:**
1. Mở IDE, thêm plugin `maven-shade-plugin` vào `pom.xml`. Cấu hình nó.
2. Mục đích của Shade Plugin là bóp toàn bộ (Unzip) mọi file `.jar` phụ thuộc, nhét chung vào một file Jar khổng lồ duy nhất (Gọi là Fat-JAR hay Uber-JAR). Sau đó chạy `java -jar` cực nhàn (Đây chính là bí kíp khởi thủy tạo nên kiến trúc Spring Boot).

---

## 14. Challenge Project
**Dự án:** Quản trị Version (CI/CD mô phỏng).
1. Khởi tạo một Multi-module Maven project (Gồm 1 dự án Cha - Parent, chứa 2 dự án con là `Core` và `Web`).
2. Ở `Core`, tạo một lớp dùng chung. Ở `Web`, gọi lớp đó. Định cấu hình Dependency để `Web` móc nối vào `Core`.
3. Đẩy lên Github. Cấu hình GitHub Actions (CI cơ bản).
4. Viết script YAML yêu cầu GitHub: Hễ có Commit đẩy lên nhánh `main`, hệ thống tự mở một máy chủ Ảo (Ubuntu), cài JDK 17, gõ `mvn clean test`. Nổ tick xanh nếu Pass.
*(Hoàn thành xong bạn đã chạm 1 ngón tay vào nghề DevOps).*

---

## 15. FAQ
- **Tại sao Intelli-J IDEA lại phải lập chỉ mục (Indexing) tốn RAM đến vậy? Sao VS Code nhẹ hơn nhiều?**
  - Đổi lại tốc độ thao tác của bạn. Khi bạn muốn Đổi tên (Refactor Rename) một Method, IntelliJ tìm kiếm (search) dựa vào cây AST nhị phân trong RAM nên nó đổi chuẩn xác 100% trong nháy mắt. VSCode sử dụng tìm kiếm chuỗi văn bản thuần túy (Grep-like) hoặc qua Language Server giao tiếp qua kệnh rỗng, rất nhẹ nhàng nhưng nếu Refactor hệ thống 500k dòng code sẽ rất rủi ro. Dùng IDE hạng nặng là lựa chọn khôn ngoan cho Java.

---

## 16. Bảng so sánh Maven vs Gradle

| Tiêu chí | Apache Maven | Gradle |
| :--- | :--- | :--- |
| **Ngôn ngữ thiết lập**| XML (Khai báo - Declarative) | Groovy/Kotlin (Lập trình - Scripting) |
| **Độ khó học** | O(1) Đơn giản, cực chuẩn mực | Khó. Logic if/else phức tạp, khó đoán |
| **Tốc độ Build** | Chậm (Phải quét toàn bộ cây) | Siêu nhanh (Bộ đệm ẩn, Incremental build)|
| **Hệ sinh thái** | Áp đảo bên nhánh Server (Spring)| Áp đảo bên Android Development |
| **Thêm logic tự tạo** | Khó (Phải tự viết Java Plugin riêng)| Cực dễ (Viết thẳng hàm Groovy vào script)|

---

## 17. Liên kết kiến thức
- Kết thúc phần 1. Kiến thức Build Tool này cung cấp hành trang để các chương sau bạn kéo mã nguồn tự chạy dễ dàng, thay vì còng lưng dịch bytecode thủ công.

### Kiến thức sẽ học tiếp (Chuyển sang Phần 2 - Object Oriented)
Toàn bộ phần cơ bản `Java Foundation` (Kiến trúc nền) đã đi đến hồi kết. Bạn đã biết: Java ảo hóa OS bằng `JVM` (Bài 3), Dịch bằng `javac` thành `Bytecode` (Bài 4, 5), Máy ảo nạp lên RAM bằng `ClassLoader` (Bài 6), Phân bổ vùng nhớ nhờ `Architecture` (Bài 7), Quản lý đa luồng bằng `JMM` (Bài 8), và dọn rác bằng `GC` (Bài 9).

Ở phần tiếp theo, chúng ta quay trở lại mặt đất (Application Level). Bước vào **Phần 2: OOP & Cấu Trúc Lõi**, phân tích cái xương sống tạo nên sự thanh lịch của Java (Encapsulation, Polymorphism, Interfaces) - Tại sao 30 năm qua, OOP vẫn sống khỏe dù các mô hình FP (Hàm) tấn công dữ dội.

===== HẾT FILE 10 =====
