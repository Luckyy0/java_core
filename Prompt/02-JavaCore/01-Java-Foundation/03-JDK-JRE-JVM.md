# Phần 1 - Java Foundation: 03 - JDK, JRE, JVM

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Bạn không thể trở thành Senior Java Developer, DevOps hay Software Architect nếu không hiểu rõ ranh giới giữa 3 khái niệm này. Việc nhầm lẫn chúng dẫn đến cấu hình sai server production, cài đặt thiếu công cụ debug (tools), và không hiểu vòng đời thực thi của mã nguồn.

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** Tải Java về máy nghĩa là tải JVM.
  - *Sự thật:* Bạn không bao giờ tải "độc lập" JVM. Bạn tải JDK (Java Development Kit) hoặc JRE (Java Runtime Environment), và JVM nằm ẩn bên trong đó như một trái tim thực thi.
- **Hiểu lầm 2:** Môi trường Production (Server) chỉ cần cài JRE cho nhẹ.
  - *Sự thật:* Điều này từng đúng ở Java 8. Nhưng từ Java 11, Oracle/OpenJDK đã chính thức khai tử JRE độc lập. Ngày nay, mọi người cài JDK lên server hoặc dùng công cụ `jlink` để tự custom một JRE siêu nhỏ gọi là *Custom Runtime Image*. Hơn nữa, việc có JDK trên production giúp chạy các lệnh chẩn đoán (Diagnostic commands) như `jcmd`, `jstack`, `jmap` lúc khẩn cấp.
- **Hiểu lầm 3:** Code Java chỉ chạy được trên JVM của Java.
  - *Sự thật:* Bất kỳ ngôn ngữ nào (Kotlin, Scala, Groovy) miễn là compile ra được file `.class` (Bytecode) theo đúng chuẩn JVMS thì đều chạy được trên JVM. JVM không quan tâm ngôn ngữ gốc là gì.

## 2. Real Production Problems (Bài toán thực tế)
- **Vấn đề "Command not found" trên Server Linux:** Lập trình viên ssh vào server production, gõ lệnh `jmap -heap <pid>` để xem tại sao server cạn RAM, nhưng hệ điều hành báo lỗi lệnh không tồn tại. Lý do: Server đó chỉ cài JRE (chỉ chứa engine chạy code), không cài JDK (chứa bộ development & diagnostic tools).
- **Vấn đề xung đột phiên bản (Version Mismatch):** Build code trên máy dev bằng JDK 21 (sinh ra class file phiên bản 65.0), nhưng deploy lên server cũ chỉ cài JRE 17. Ứng dụng sập ngay lúc khởi động với lỗi `UnsupportedClassVersionError`.

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao Sun Microsystems lại chia ra JDK và JRE?**
  - **Lý do thiết kế:** Tách biệt vai trò (Separation of Concerns). JRE dành cho người dùng cuối (End-users) chỉ muốn chạy phần mềm (ví dụ chơi game Minecraft) - cần dung lượng siêu nhẹ, bảo mật cao. JDK dành cho Lập trình viên - cần các công cụ nặng nề như compiler (`javac`), debugger (`jdb`), profiler.
- **Tại sao từ Java 11 lại gỡ bỏ JRE độc lập?**
  - Trong thời đại Cloud Native & Docker, việc có một bản JRE cố định (khoảng 50-100MB) chứa hàng ngàn class thư viện dư thừa (như Corba, Swing, AWT) là sự lãng phí. Thay vào đó, Java 9 đưa ra Module System (Project Jigsaw) và công cụ `jlink`. Dev giờ đây có thể tự tạo ra một JRE "đo ni đóng giày" chỉ chứa đúng các module mà ứng dụng mình dùng (có thể thu gọn xuống chỉ còn 15-30MB).

## 4. Official References
- **JLS:** Không định nghĩa JDK/JRE.
- **JVMS:** Chỉ định nghĩa máy ảo (JVM).
- **Oracle Docs:** "JDK Release Notes", "jlink tool documentation".
- **JEPs:** JEP 220 (Modular Run-Time Images).

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu

### 5.1. Định nghĩa & Các thành phần cấu tạo chi tiết
- **JVM (Java Virtual Machine):** Máy ảo thực thi mã bytecode. Nó không có hình hài vật lý độc lập mà là một phần mềm (process) mô phỏng phần cứng. Các thành phần lõi của JVM bao gồm:
  - **Class Loader Subsystem:** Chịu trách nhiệm tải (Loading), liên kết (Linking - Verify/Prepare/Resolve), và khởi tạo (Initialization) các file `.class`.
  - **Runtime Data Areas:** Vùng nhớ phân bổ lúc chạy, bao gồm Method Area (Metaspace), Heap, Java Threads (Stack), Program Counter (PC) Registers, và Native Internal Threads.
  - **Execution Engine:** Cỗ máy thực thi mã, bao gồm Interpreter (Trình thông dịch), JIT Compiler (C1, C2 để biên dịch mã máy), và Garbage Collector (Thu gom rác).
  - **JNI (Java Native Interface):** Cầu nối giao tiếp với các thư viện Native (C/C++) của hệ điều hành.

- **JRE (Java Runtime Environment):** Môi trường tối thiểu để CHẠY một chương trình Java đã được biên dịch. JRE bao gồm:
  - **JVM:** Máy ảo đóng vai trò lõi thực thi.
  - **Core Libraries (Thư viện chuẩn):** Các package thiết yếu như `java.lang`, `java.util`, `java.math`, `java.io`, `java.nio`, `java.net`. (Từ Java 9+, chúng được tổ chức thành các Modules thay vì file `rt.jar`).
  - **Integration Libraries:** Các thư viện tích hợp như JDBC (Database), JNDI, RMI.
  - **User Interface Toolkit (Nếu có):** AWT, Swing, JavaFX (Dù hiện nay JavaFX đã tách rời).
  - **Deployment Technologies:** Web Start và Java Plug-in (Đã lỗi thời và bị loại bỏ ở các bản mới).

- **JDK (Java Development Kit):** Bộ công cụ toàn diện để PHÁT TRIỂN ứng dụng. JDK bao gồm toàn bộ JRE cộng thêm bộ công cụ phát triển (Development Tools):
  - **Compiler (`javac`):** Trình biên dịch mã nguồn `.java` sang `.class`.
  - **Diagnostic Tools:** Các công cụ chẩn đoán lỗi trên production như `jcmd`, `jmap` (Memory map), `jstack` (Thread dump), `jstat` (GC statistics), `jinfo`.
  - **Profiling & Monitoring:** `jconsole`, `jvisualvm` (trước đây), Java Flight Recorder (JFR), `jhsdb`.
  - **Documentation & Packaging:** `javadoc` (Tạo tài liệu HTML), `jar` (Đóng gói thư viện).
  - **REPL:** `jshell` (Công cụ test code nhanh dòng lệnh ra mắt từ Java 9).
  - **Customization:** `jlink` (Cắt gọt và đóng gói JRE siêu nhỏ).

**Công thức tổng quát:** `JDK = JVM + Core Libs + Dev Tools = JRE + Dev Tools`

### 5.2. Bài toán thực tế
Giúp định hình chuỗi cung ứng phần mềm: Máy Dev (Cài JDK) -> Sinh ra file Jar/War -> Chuyển lên Cloud (Cài JRE/JDK) -> JVM thực thi.

### 5.3. Vì sao Java sinh ra tính năng này
Sự phân mảnh này giúp tiết kiệm băng thông và bộ nhớ khi phân phối phần mềm vào thập niên 90 và 2000.

### 5.4. Lịch sử hình thành
Khái niệm tồn tại từ JDK 1.0. Tên gọi từng bị đổi rất rắc rối (Java 2 SDK, J2RE) nhưng cuối cùng chuẩn hóa lại thành JDK và JRE.

### 5.5. Evolution qua các phiên bản
- **Java 1.0 -> 8:** JRE được phát hành độc lập dưới dạng file cài `.exe`/`.tar.gz` cho người dùng cuối.
- **Java 9:** Module System thay đổi hoàn toàn cấu trúc thư mục JDK/JRE. Thư mục `rt.jar` (chứa toàn bộ core libs) huyền thoại bị xóa sổ, thay bằng file định dạng nội bộ `lib/modules`.
- **Java 11+:** Oracle và OpenJDK không còn cung cấp JRE độc lập. Lập trình viên dùng JDK hoặc tạo Custom JRE bằng `jlink`.

### 5.6. Design Rationale
Kiến trúc củ hành (Onion Architecture) của hệ sinh thái. JVM nằm cốt lõi, JRE bao bọc cung cấp thư viện chuẩn, JDK bao bọc ngoài cùng cung cấp công cụ tương tác.

### 5.7. JLS quy định gì
JLS định nghĩa cú pháp mà công cụ `javac` (thuộc JDK) phải tuân thủ để biên dịch code.

### 5.8. JVMS quy định gì
JVMS quy định cách JVM (lõi) hoạt động, cách đọc file class và quản lý vùng nhớ ảo.

### 5.9. Compiler xử lý thế nào
Compiler (`javac`) KHÔNG nằm trong JVM, cũng KHÔNG nằm trong JRE. Nó hoàn toàn là một công cụ bên ngoài thuộc JDK. Khi gõ `javac`, OS tạo ra một tiến trình JVM riêng chỉ để chạy phần mềm `javac` (vì bản thân `javac` cũng được viết bằng Java!).

### 5.10. Bytecode được sinh ra
File `.class` là sản phẩm của JDK (cụ thể là `javac`). File này là "nguyên liệu đầu vào" của JRE/JVM.

### 5.11. JVM xử lý
Nó tải bytecode do JRE cung cấp (qua ClassLoader), xác minh an toàn và biên dịch (JIT) ra mã native của hệ điều hành.

### 5.12. Runtime xử lý
Trong Runtime, ranh giới JRE mờ đi, chỉ còn lại tiến trình JVM hoạt động tương tác trực tiếp với OS.

### 5.13. OpenJDK triển khai ra sao
Mã nguồn OpenJDK chứa cả code C++ (cho JVM HotSpot) và code Java (cho Core Libs và Tools). Khi build từ source, kết quả cuối cùng sinh ra cấu trúc thư mục JDK.

### 5.14. HotSpot xử lý thế nào
HotSpot là tên implementation cụ thể của lõi JVM trong OpenJDK. Nó nằm ở file tĩnh thư viện (`libjvm.so` trên Linux, `jvm.dll` trên Windows).

### 5.15. Memory thay đổi ra sao
Chạy JVM tốn khoảng vài chục MB RAM chỉ để duy trì bộ máy ảo. Các dev tools trong JDK (như `jcmd`) khi chạy sẽ tốn thêm RAM vì nó là một tiến trình JVM độc lập thứ hai.

### 5.16. GC ảnh hưởng gì
GC là một phần của JVM. Các thuật toán GC (G1, ZGC) được "đóng gói" cứng bên trong lõi JVM bằng C++. Không thể lấy JRE bản cũ và "cài thêm" ZGC bản mới.

### 5.17. Thread-safe hay không
Không liên quan trực tiếp đến cấp độ này.

### 5.18. Immutable hay Mutable
Toàn bộ `rt.jar` (trước Java 9) hay `lib/modules` (từ Java 9) là Immutable tại runtime. Bạn không thể sửa core libraries khi JVM đang chạy.

### 5.19. Hidden Cost
Việc cài nguyên JDK lên Docker Image (thường là Image `openjdk:21-jdk` nặng khoảng 400MB+) làm quá trình scale up của Kubernetes chậm do mất thời gian kéo (pull) image qua mạng.

### 5.20. Time Complexity
Không áp dụng.

### 5.21. Space Complexity
- Alpine JRE (tự build qua `jlink`): ~35MB
- Tiêu chuẩn JDK (Eclipse Temurin): ~450MB

### 5.22. CPU Cache ảnh hưởng
Không liên quan trực tiếp.

### 5.23. Cache Locality
Không liên quan trực tiếp.

### 5.24. Branch Prediction
Không liên quan trực tiếp.

### 5.25. Escape Analysis
Không liên quan trực tiếp.

### 5.26. JIT Optimization
JIT compiler (C1, C2) là một mô-đun siêu quan trọng được nhúng cứng bên trong JVM. Sự khác biệt sức mạnh giữa các hãng cung cấp JDK (Oracle, Azul, IBM) thường nằm ở việc họ tối ưu JIT Compiler trong JVM của họ như thế nào.

### 5.27. Intrinsics
JVM C++ code giữ danh sách các hàm Intrinsics. Khi JDK (code Java) gọi hàm đó, JVM sẽ chặn lại và đổi thành mã Assembly tối ưu hóa.

### 5.28. Vectorization
Không liên quan trực tiếp.

### 5.29. Performance
Không có khái niệm code chạy trên JDK nhanh hơn chạy trên JRE. Bởi vì engine cốt lõi (JVM) là một. Tuy nhiên, JVM bản Server (mặc định hiện nay) sẽ khởi động chậm nhưng peak performance rất nhanh.

### 5.30. Khi nào nên dùng
- Dùng JDK trên máy cá nhân để code (Local Development).
- Dùng `jlink` thu gọn thành Custom JRE để nhét vào Docker Image cho Production.

### 5.31. Khi nào không nên dùng
Không mang nguyên Image JDK lên Production nếu bạn khắt khe về Security. JDK có các tool như `jdb`, `jcmd` hoặc compiler, nếu hacker chiếm được quyền thực thi shell, chúng có thể lợi dụng compiler để biên dịch mã độc ngay trên server.

### 5.32. Sai lầm thường gặp
Cấu hình IDE (IntelliJ, Eclipse) trỏ nhầm vào JRE cũ (ví dụ JRE 8) thay vì JDK 21. Hậu quả là IDE không biên dịch được code do JRE không có trình `javac`.

### 5.33. Best Practices
Trong Dockerfile đa bước (Multi-stage build): Dùng image JDK ở bước `builder` để compile code thành `.jar` và sinh ra custom JRE bằng `jlink`. Sau đó ở bước `runtime`, chỉ copy file `.jar` và Custom JRE sang một image Alpine siêu trống rỗng để deploy.

### 5.34. Anti-patterns
Cấu hình `JAVA_HOME` lung tung trên máy tính, trỏ vào JRE thay vì JDK, dẫn đến các tool build như Maven/Gradle bị lỗi khi khởi động.

### 5.35. Enterprise Usage
Oracle tính phí JDK khi dùng trên production (đối với một số bản Oracle JDK), nhưng hoàn toàn miễn phí cho môi trường Dev/Test. Để né tránh giấy phép rắc rối, Enterprise hiện nay đồng loạt đổi sang dùng OpenJDK distribution (Amazon Corretto, Azul Zulu, Eclipse Temurin).

---

## 6. Phân tích Cấu trúc Thư mục & Code

Mở cấu trúc thư mục JDK 21 (trên Windows/Linux):
```text
jdk-21/
├── bin/          <-- Nơi chứa các Dev Tools (JDK Tools) và Launcher (java)
│   ├── java      (JVM Launcher - Khởi động JRE/JVM)
│   ├── javac     (Trình biên dịch - Chỉ có ở JDK)
│   ├── jcmd      (Tool chẩn đoán lỗi - Chỉ có ở JDK)
│   ├── javadoc   (Tool sinh doc - Chỉ có ở JDK)
│   └── jlink     (Tool cắt gọt JRE - Thuộc JDK)
├── conf/         <-- Các file cấu hình hệ thống (Security, Logging, Management)
├── lib/          <-- Chứa thư viện Core
│   ├── modules   (Định dạng file đặc biệt nén toàn bộ Core Libraries của Java)
│   ├── jvm.cfg   (Cấu hình HotSpot)
│   └── server/   (Chứa lõi JVM đích thực)
│       └── libjvm.so (hoặc jvm.dll) <-- TRÁI TIM CỦA JAVA NẰM Ở ĐÂY
├── include/      <-- File Header C/C++ để dùng cho JNI (Java Native Interface)
└── jmods/        <-- Chứa các module thô dùng cho jlink tạo Custom JRE
```

**Phân tích Lệnh Terminal:**
```bash
# Lệnh thuộc JDK
javac HelloWorld.java
```
1. Hệ điều hành tìm `javac` trong `/bin`.
2. Khởi tạo một process JVM mới tinh.
3. Chạy main method của class `com.sun.tools.javac.Main` (Nằm ẩn trong lib của JDK).
4. Phân tích `HelloWorld.java` và sinh ra `HelloWorld.class`. Process JVM kết thúc và chết.

```bash
# Lệnh chung (Thuộc JRE/JVM)
java HelloWorld
```
1. Hệ điều hành tìm `java` trong `/bin`.
2. Khởi tạo process JVM (load file `libjvm.so`).
3. JVM ClassLoader đọc `HelloWorld.class`.
4. Interpreter & JIT Compiler hoạt động. Ứng dụng sống.

---

## 7. Phần Internal
- **OpenJDK Source:** Mã nguồn của `javac` nằm ở nhánh `src/jdk.compiler`. Lõi JVM (HotSpot) bằng C++ nằm ở `src/hotspot`.
- **HotSpot:** `libjvm.so` chính là kết quả compile của thư mục `src/hotspot`.
- **JVMS:** Không đề cập đến `javac`. Máy ảo là hộp đen, nó chỉ biết nhận `.class` file và chạy.

---

## 8. Phân tích Bytecode (Không có sự khác biệt)
Bytecode độc lập hoàn toàn với JDK/JRE/JVM. Bạn có thể dùng `javac` (JDK của IBM) biên dịch ra `.class`, rồi mang file `.class` đó lên JRE của Oracle để chạy, và nó sẽ hoạt động hoàn hảo 100%.

---

## 9. Phân tích Memory (ASCII Map - Khi chạy `javac` vs chạy `java`)

```text
[ Quá trình Compile (Dùng JDK) ]          [ Quá trình Chạy (Dùng JRE/JVM) ]

+-------------------------------+         +-------------------------------+
| OS Process 1 (javac)          |         | OS Process 2 (java)           |
|                               |         |                               |
| +---------------------------+ |         | +---------------------------+ |
| | JVM (Temporary)           | |         | | JVM (Long-running)        | |
| |                           | |         | |                           | |
| | Heap: Chứa AST (Syntax    | |         | | Heap: Chứa Object của bạn | |
| |       Tree của source code| |         | |       ("Hello, JVM!")     | |
| |                           | |         | |                           | |
| | Thực thi:                 | |         | | Thực thi:                 | |
| | com.sun.tools.javac.Main  | |         | | HelloWorld.main           | |
| +---------------------------+ |         | +---------------------------+ |
+-------------------------------+         +-------------------------------+
       | Tự động tắt khi xong                  | Chạy đến khi bạn tắt
       v                                       v
 [ Sinh ra HelloWorld.class ]              [ In ra Console ]
```

---

## 10. JVM Internals (Tại sao JVM lại mô phỏng phần cứng?)
Để đạt được WORA (Write Once, Run Anywhere), JVM giả lập một CPU có tập lệnh riêng (Opcode) và giả lập một bộ nhớ RAM riêng (Heap/Stack ảo). Thay vì mã Java phải giao tiếp trực tiếp với Intel CPU / ARM CPU (điều này buộc phải biên dịch lại code), mã Java chỉ giao tiếp với "CPU giả" (JVM). Sau đó "CPU giả" này (bằng C++) sẽ phiên dịch lệnh xuống "CPU thật" tùy theo nền tảng nó đang nằm trên.

---

## 11. Garbage Collection
Nằm hoàn toàn ở tầng dưới cùng (JVM C++). JDK và JRE không có code logic liên quan đến việc quét Heap. Tuy nhiên, các công cụ của JDK như `jstat`, `jmap` cho phép can thiệp hoặc lắng nghe dữ liệu từ bộ máy GC đang chạy.

---

## 12. Concurrency Analysis
Sự tách biệt JDK/JRE không ảnh hưởng đến code đa luồng.

---

## 13. Edge Cases (Trường hợp dị biệt)
- **Lỗi `UnsupportedClassVersionError`:** Compiler `javac` ở JDK 21 biên dịch code mặc định theo version `65.0`. Nếu cố tình mang class này sang JRE 17 (chỉ hiểu tối đa `61.0`), JVM 17 sẽ từ chối tải file class để bảo vệ toàn vẹn hệ thống. (Cách fix: Khi compile dùng cờ `--release 17` ở JDK 21).

---

## 14. Best Practices
1. **Biến môi trường JAVA_HOME:** Luôn thiết lập trỏ vào gốc của thư mục JDK (ví dụ: `C:\Program Files\Java\jdk-21`).
2. **PATH:** Thêm `$JAVA_HOME/bin` vào biến PATH để có thể gõ `java` và `javac` từ bất kỳ thư mục nào trên terminal.

---

## 15. Anti-patterns
- Deploy mã nguồn (`.java`) lên Production và biên dịch nó ở trên đó. Production chỉ nên chứa Binary (`.class` hoặc `.jar`) và không được cấp quyền biên dịch.
- Chạy hệ thống lớn nhưng dùng JVM client mode (ngày nay tuy hiếm nhưng một số hệ điều hành 32bit vẫn ép JVM chạy mode này, dẫn đến hiệu năng cực thảm họa).

---

## 16. Interview Questions

### Junior
- **Câu hỏi:** Em muốn viết một chương trình Java, em chỉ tải JRE về máy thì có viết được không?
- **Mục tiêu:** Phân biệt cơ bản JRE và JDK.
- **Đáp án:** Viết bằng Notepad thì được, nhưng KHÔNG THỂ biên dịch từ `.java` sang `.class` vì JRE thiếu công cụ `javac`. Không biên dịch được thì không có bytecode để chạy. Do đó bắt buộc phải tải JDK để lập trình.

### Middle
- **Câu hỏi:** Tại sao một file `.class` lại có thể chạy trên cả hệ điều hành Windows và Linux mà không cần biên dịch lại?
- **Mục tiêu:** Hiểu triết lý máy ảo JVM.
- **Đáp án:** File `.class` chứa bytecode, không phải mã máy Windows (PE) hay Linux (ELF). Khi mang sang Windows, phần mềm JVM dành cho Windows sẽ thông dịch/biên dịch bytecode đó sang ngôn ngữ CPU của Windows. Khi mang sang Linux, JVM dành cho Linux làm điều tương tự. Bí quyết nằm ở chỗ JVM "che giấu" hệ điều hành bên dưới đi.

### Senior
- **Câu hỏi:** Trong quy trình CI/CD build Docker image, tại sao xu hướng hiện nay sử dụng `jlink` thay vì dùng thẳng base image `openjdk:21-jdk`?
- **Mục tiêu:** Khả năng tối ưu tài nguyên hạ tầng, bảo mật.
- **Đáp án:**
  1. Giảm kích thước image (từ 400MB xuống 30-50MB) -> Pull nhanh hơn, tốn ít ổ đĩa Cloud, scale pods nhanh hơn.
  2. Tăng bảo mật (Giảm Attack Surface): Bỏ đi các tool compiler, debugger (jdb). Hacker chui được vào shell cũng khó exploit các công cụ phát triển.
  3. Bỏ các module không dùng (VD: Corba, Desktop GUI AWT) làm sạch memory overhead của hệ thống ClassLoader.

### Architect
- **Câu hỏi:** Chúng ta có hệ thống ngân hàng Core chạy trên IBM Mainframe, backend Cloud chạy trên Linux (AMD64) và máy Dev dùng Mac ARM M2. Làm sao đảm bảo tính đồng nhất thuật toán (Floating point math, JIT optimization) giữa các môi trường?
- **Đáp án:** Thảo luận về việc JVM mặc định không đảm bảo floating-point strict (trừ phi dùng `strictfp` nhưng đã obsolete ở Java 17). Việc sử dụng các nhà cung cấp JDK khác nhau (IBM J9 trên Mainframe vs HotSpot trên Cloud) sẽ có JIT compiler khác nhau, dẫn tới timing/latency khác nhau dù output logic vẫn đúng. Giải pháp Architect là phải cô lập bài toán, tạo benchmark test JMH riêng cho mỗi vendor JDK và duy trì test liên tục trên hệ thống CI tương ứng môi trường đích.

---

## 17. Exercises (Bài tập)

**Cơ bản:**
1. Mở terminal, gõ `java -version`. Chụp màn hình và giải thích ý nghĩa các dòng in ra (như `HotSpot 64-Bit Server VM`).
2. Gõ `javac -version`. Kiểm tra sự tương đồng.
3. Tìm trên ổ cứng máy tính thư mục JDK. Chỉ ra file `java.exe` và `javac.exe` nằm ở đâu.

**Trung bình:**
1. Tạo một file `Mismatch.java`. Dùng lệnh `javac --release 21 Mismatch.java`. Cố gắng ép một JVM phiên bản Java 17 chạy class này bằng lệnh `java Mismatch` (yêu cầu máy có cài nhiều phiên bản Java). Quan sát lỗi `UnsupportedClassVersionError`.
2. Tạo ngược lại: Dùng JDK 21 biên dịch mã xuống version 11 (`javac --release 11 Mismatch.java`) và chạy bình thường trên JVM 21. Qua đó chứng minh tính "Backward Compatibility" siêu việt của JVM.

**Nâng cao:**
1. Dùng lệnh `jlink` trên terminal để tạo một custom JRE siêu nhỏ chỉ bao gồm module `java.base`.
   Lệnh mẫu: `jlink --add-modules java.base --output my-custom-jre`
   Kiểm tra dung lượng thư mục `my-custom-jre`.
2. Chạy chương trình `HelloWorld` bằng lệnh `java` nằm trong thư mục `my-custom-jre/bin/` vừa tạo.

---

## 18. Challenge Project
**Dự án:** Multi-stage Dockerfile cho Microservice.
Viết một `Dockerfile`.
- Stage 1: Dùng image `maven:3.9-eclipse-temurin-21` (chứa JDK). Thực hiện `mvn clean package` để build file jar. Dùng `jlink` tạo custom JRE.
- Stage 2: Dùng base image `alpine:latest` (Không có bất kỳ cài đặt Java nào). Copy file jar và thư mục custom JRE từ Stage 1 sang. Đặt `ENTRYPOINT` sử dụng JRE thu gọn để chạy file jar.
*(Dự án này là tiêu chuẩn vàng của DevOps Java hiện đại)*.

---

## 19. FAQ
- **Tôi thấy thư mục cài đặt có tên `jre` bên trong thư mục `jdk`. Tại sao lại lồng nhau?**
  - Điều này đúng ở các phiên bản Java 8 trở xuống. JDK chứa một bản sao JRE đầy đủ để chạy các công cụ (như compiler) và chạy mã của người dùng. Từ Java 9/11, cấu trúc lồng nhau này bị xóa bỏ, tất cả gộp phẳng lại (Flatten) nhờ Module System.
- **GraalVM là JDK, JRE hay JVM?**
  - GraalVM là một bản phân phối JDK toàn diện. Nó thay thế C2 JIT Compiler cũ của HotSpot JVM bằng Graal Compiler hiện đại (viết bằng Java), mang lại hiệu năng cao hơn. Đồng thời nó có công cụ `native-image` giúp biên dịch AOT thẳng ra mã máy (loại bỏ hoàn toàn sự tồn tại của JVM lúc chạy).

---

## 20. Bảng so sánh JDK, JRE, JVM

| Tiêu chí | JVM | JRE | JDK |
| :--- | :--- | :--- | :--- |
| **Viết tắt** | Java Virtual Machine | Java Runtime Environment | Java Development Kit |
| **Nhiệm vụ**| Chạy Bytecode, quản lý RAM/CPU| Cung cấp môi trường (Thư viện) để chạy | Cung cấp công cụ để Lập trình & Biên dịch |
| **Thành phần**| Execution Engine (JIT), GC | JVM + Core Classes (`rt.jar`, Modules) | JRE + Dev Tools (`javac`, `jdb`) |
| **Khán giả** | Hệ điều hành (Mã máy) | End-user (Người dùng phần mềm) | Developer (Lập trình viên) |
| **Độc lập?** | Không (Chạy nhờ JRE/JDK) | Đã bị loại bỏ bản độc lập từ Java 11 | Bản phát hành duy nhất hiện nay |
| **Trọng lượng**| Rất nhẹ (vài chục MB core) | Trung bình (50-100MB) | Rất nặng (300-500MB) |

---

## 21. Sơ đồ ASCII Architecture (Mối quan hệ Bao bọc)

```text
 +-------------------------------------------------------------------+
 |  JDK (Java Development Kit)                                       |
 |                                                                   |
 |  +-------------------------------------------------------------+  |
 |  |  JRE (Java Runtime Environment)                             |  |
 |  |                                                             |  |
 |  |  +-------------------------------------------------------+  |  |
 |  |  |  JVM (Java Virtual Machine)                           |  |  |
 |  |  |                                                       |  |  |
 |  |  |  - ClassLoader Subsystem                              |  |  |
 |  |  |  - JIT Compiler (C1, C2)                              |  |  |
 |  |  |  - Interpreter                                        |  |  |
 |  |  |  - Garbage Collector (G1, ZGC...)                     |  |  |
 |  |  |                                                       |  |  |
 |  |  +-------------------------------------------------------+  |  |
 |  |                                                             |  |
 |  |  [ Core Libraries (java.base, java.sql, java.util...) ]     |  |
 |  |                                                             |  |
 |  +-------------------------------------------------------------+  |
 |                                                                   |
 |  [ Development Tools (javac, jdb, jcmd, jmap, jstack...) ]        |
 |                                                                   |
 +-------------------------------------------------------------------+
```

---

## 22. Kiến thức liên kết

### Kiến thức tiên quyết
- Chương `01-Introduction.md`: Hiểu mục tiêu Write Once, Run Anywhere.

### Kiến thức đã sử dụng
- Compiler, Bytecode, Môi trường chạy (Runtime).

### Kiến thức sẽ học tiếp
- `04-Compilation-Execution.md`: Đào sâu vào cách `javac` và JVM tương tác chi tiết lúc compile và lúc runtime.
- `06-ClassLoader.md`: Tìm hiểu cách bộ nạp class (phần lõi của JVM) kéo các thư viện từ JRE lên RAM.

### Liên hệ với Spring Framework
Khi khởi động ứng dụng Spring Boot bằng lệnh `java -jar app.jar`, Spring Boot dựa vào JRE để truy cập toàn bộ class chuẩn (như Networking để mở port 8080 Tomcat). Bản thân gói `jar` của Spring Boot đã chứa một Tomcat web server nhúng sẵn (Embedded), nên bạn không cần cài server rời lên JRE như ngày xưa.

### Liên hệ với Microservices & K8s
Kiến trúc Microservices chuộng sự siêu nhẹ (feather-weight). Sự ra đời của `jlink` cắt gọt JRE trong JDK 11+ là cứu cánh tuyệt vời để Java không bị hụt hơi so với Go trong hệ sinh thái container (Docker/K8s). Việc hiểu để không bê nguyên cục JDK lên K8s là kiến thức bắt buộc của DevOps.

---

## 23. Evolution
Sự tiến hóa lớn nhất: Sự phình to và thu nhỏ của JRE. Ở thập niên 2000, Sun muốn JRE cài trên mọi máy tính như Flash Player, nên họ nhồi nhét mọi thứ (kể cả thư viện UI vẽ nút bấm Desktop). Khi Cloud lên ngôi, JRE quá cồng kềnh. Oracle đã sửa sai xuất sắc bằng Jigsaw (Java 9), chia cắt Java thành hàng chục Module nhỏ rời rạc (Base, SQL, XML, Logging), trả lại tự do cho hệ sinh thái phân phối phần mềm.

## 24. Source Code Walkthrough
Nếu bạn tìm mã nguồn của `javac` trong kho OpenJDK (tại `src/jdk.compiler/share/classes/com/sun/tools/javac/Main.java`), bạn sẽ ngạc nhiên vì nó... là code Java bình thường. Việc Java có thể dùng chính nó để biên dịch chính nó gọi là Self-hosting (hay Bootstrapping). Để build được phiên bản JDK 21 lần đầu tiên, họ dùng JDK 20 để biên dịch source code CỦA JDK 21.

## 25. Hands-on Lab
- **Lab debug Production (Diagnostic Tools):**
  1. Viết một vòng lặp vô hạn đơn giản và chạy nó bằng lệnh `java`.
  2. Bật một terminal khác, dùng tool của JDK: gõ lệnh `jcmd`. Nó sẽ liệt kê Process ID (PID) của đoạn code bạn đang chạy.
  3. Gõ tiếp: `jcmd <PID> Thread.print` để lấy Thread Dump. Đây là thao tác sống còn của một kỹ sư Backend khi server bị treo cứng (Deadlock). Khẳng định sức mạnh của JDK tool.

## 26. Enterprise Case Study
**Bảo mật hệ thống Ngân Hàng:** Trong đợt kiểm tra PCI-DSS (Tiêu chuẩn bảo mật dữ liệu thẻ thanh toán), bộ phận Security Scan phát hiện ứng dụng thanh toán của ngân hàng chứa công cụ compiler (`javac`) trên máy chủ public. Việc này vi phạm quy tắc "Chỉ triển khai những gì thực sự cần thiết". Đội kỹ thuật phải sửa Dockerfile, dùng `jlink` build Custom JRE loại bỏ công cụ compile, vá lỗ hổng bảo mật cấp cao, đồng thời tiết kiệm 80% dung lượng ổ cứng.

## 27. Knowledge Graph
*(Cây kỹ năng)*
`Java Concept`
  --> **`03-JDK-JRE-JVM`**
     --> `jlink Custom JRE (DevOps)`
     --> `Diagnostic Tools (jcmd, jmap)`
     --> `Module System`

===== HẾT FILE 03 =====
