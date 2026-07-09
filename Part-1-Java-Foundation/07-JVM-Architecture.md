# Phần 1 - Java Foundation: 07 - JVM Architecture Overview

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Đây là tấm bản đồ toàn cảnh liên kết tất cả các khái niệm (ClassLoader, Bytecode, JIT, Memory, GC) thành một cỗ máy thống nhất. Nếu không hiểu kiến trúc tổng thể của JVM, bạn sẽ không thể thực hiện JVM Tuning (Tối ưu hóa máy ảo), không thể chẩn đoán lỗi sập server và không bao giờ vượt qua được vòng phỏng vấn System Design/Architecture cho các vị trí Senior/Architect.

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** JVM chỉ có Heap Memory và Stack Memory.
  - *Sự thật:* Thực tế kiến trúc bộ nhớ JVM (Runtime Data Areas) gồm 5 thành phần chính (Heap, Stack, PC Register, Native Method Stack, Method Area/Metaspace), ngoài ra còn có Direct Memory và Code Cache không thuộc quản lý của thông số Heap.
- **Hiểu lầm 2:** JVM hoàn toàn độc lập với hệ điều hành (OS).
  - *Sự thật:* JVM cung cấp môi trường độc lập cho *Code Java* (WORA). Nhưng bản thân JVM (HotSpot) lại phụ thuộc 100% vào hệ điều hành và phần cứng bên dưới. Nó giao tiếp mật thiết với OS Kernel để xin cấp phát RAM (mmap), xin lập lịch luồng (Pthreads trên Linux) và bắt tín hiệu ngắt (Signals).
- **Hiểu lầm 3:** Lệnh `java` tạo ra JVM, vậy tắt JVM thì ứng dụng mới tắt.
  - *Sự thật:* JVM tự động tắt (Shutdown) ngay khi tất cả các luồng không phải dạng Daemon (Non-Daemon Threads) kết thúc. Bạn không cần lệnh "tắt JVM" rành mạch nào cả.

## 2. Real Production Problems (Bài toán thực tế)
- **Vấn đề OOMKilled trên Kubernetes (K8s):** Cấu hình `-Xmx2G` (Giới hạn Heap 2GB) cho ứng dụng Java chạy trên Docker container bị giới hạn RAM 2.5GB. Vài ngày sau, Pod liên tục bị K8s bắn tín hiệu `SIGKILL` (OOMKilled) giết chết. Nguyên nhân: Kiến trúc JVM không chỉ tiêu thụ Heap. Nó cần thêm khoảng vài trăm MB cho Metaspace, Thread Stacks, Code Cache, Direct Buffer, Jvm Internal C++ structures. Tổng RAM vượt quá 2.5GB khiến OS giết process vì cạn kiệt tài nguyên vật lý, dù Heap Java vẫn còn trống rỗng. Lập trình viên không hiểu kiến trúc tổng thể sẽ không bao giờ fix được lỗi này.
- **Tắc nghẽn JNI (Java Native Interface):** Sử dụng một thư viện C++ giải mã video qua JNI. Mặc dù JVM Heap rất nhàn rỗi, nhưng hệ thống vẫn chậm chạp. Phân tích kiến trúc cho thấy việc luân chuyển dữ liệu từ Java Heap sang Native Heap (của C++) tạo ra một điểm nghẽn cổ chai (copy overhead).

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao kiến trúc JVM chia cắt hoàn toàn ClassLoader và Execution Engine?**
  - **Single Responsibility Principle (Nguyên tắc Đơn trách nhiệm):** Hệ thống tìm kiếm và xác minh định dạng lớp (.class) là công việc rủi ro bảo mật I/O cao. Cỗ máy thực thi (Execution Engine) lại là công việc tối ưu toán học tốc độ cao. Tách biệt chúng giúp Sun/Oracle dễ dàng thay máu (như thay C2 bằng Graal JIT) mà không phải viết lại bộ ClassLoader.
- **Tại sao Java Thread lại ánh xạ 1-1 với OS Thread (Platform Thread)?**
  - Trong những năm 2000, OS Thread là chuẩn mực duy nhất để tận dụng CPU đa lõi (Multicore). Thiết kế 1-1 giúp JVM không phải viết bộ lập lịch (Scheduler) phức tạp mà đẩy hẳn gánh nặng lập lịch cho OS Kernel. (Nhưng tới Java 21, quyết định này đã bị thay thế bằng Virtual Threads - M:N mapping).

## 4. Official References
- **JVMS (Java Virtual Machine Specification):** Chapter 2 (The Structure of the Java Virtual Machine) - Định nghĩa kiến trúc tiêu chuẩn mọi JVM phải tuân theo.
- **OpenJDK Source:** Thư mục `src/hotspot/share/runtime` chứa cấu trúc khởi động và vòng đời của JVM.
- **Tài liệu Oracle:** "Java Platform, Standard Edition HotSpot Virtual Machine Garbage Collection Tuning Guide".

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu (Tổng quan Kiến trúc)

### 5.1. Định nghĩa (3 Trụ Cột)
Kiến trúc JVM bao gồm 3 khối khổng lồ hợp thành:
1. **ClassLoader Subsystem:** (Bộ nạp) Đọc `.class`, rà soát, ném metadata lên RAM.
2. **Runtime Data Areas:** (Bộ nhớ) Tổ chức lưu trữ dữ liệu lúc chạy (Bao gồm Heap, Stack, Metaspace...).
3. **Execution Engine:** (Cỗ máy thực thi) Chạy bytecode, JIT biên dịch, GC dọn rác.

### 5.2. Bài toán thực tế
Giúp định hình sơ đồ chẩn đoán (Diagnostic tree). Ví dụ: Lỗi tràn bộ nhớ -> Khoanh vùng Runtime Data Area. Lỗi chậm khởi động -> Khoanh vùng Execution Engine (JIT). Lỗi không tìm thấy file -> Khoanh vùng ClassLoader.

### 5.3. Vì sao Java sinh ra tính năng này
Máy ảo cần có kiến trúc (Architecture) tương tự như một chiếc máy tính thật (Có ổ cứng nạp data, có RAM lưu data, có CPU xử lý).

### 5.4. Lịch sử hình thành
Kiến trúc 3 khối này đã ổn định từ phiên bản 1.2. Mọi thay đổi lớn (như xóa bỏ PermGen) đều chỉ là tinh chỉnh bên trong khối Runtime Data Areas.

### 5.5. Evolution qua các phiên bản
- Lõi kiến trúc không đổi.
- Java 8: Thay thế PermGen bằng Metaspace (Chuyển vùng nhớ Class từ Heap sang Native Memory OS).
- Java 9: Modularize (Mô-đun hóa) ClassLoader.
- Java 21: Mở rộng kiến trúc Thread cho Execution Engine bằng Virtual Threads.

### 5.6. Design Rationale (Sự mở rộng qua JNI)
Bên cạnh 3 khối chính, còn có Khối thứ 4 là **Native Method Interface (JNI)** và **Native Method Libraries**. JNI sinh ra để giúp Java không bị cô lập. Nếu JVM thiếu một tính năng tương tác sâu vào OS (ví dụ: giao tiếp cổng COM, Bluetooth, gọi hàm Windows API), Java có thể bám víu vào C++ thông qua JNI.

### 5.7. JLS quy định gì
JLS không định nghĩa kiến trúc JVM. JLS chỉ mô tả ngôn ngữ Java.

### 5.8. JVMS quy định gì
JVMS quy định TÊN VÀ VAI TRÒ của 5 vùng nhớ (Heap, Method Area, JVM Stack, PC Register, Native Method Stack). Bất kỳ công ty nào viết JVM (như IBM, Oracle) phải tuân thủ việc tồn tại 5 vùng này, nếu không sẽ vi phạm Specification. Nhưng JVMS KHÔNG bắt buộc cách triển khai (Implement). (Ví dụ: Bạn viết JVM dùng mảng C++ làm Heap hay dùng B-Tree làm Heap là quyền của bạn, miễn là nó thỏa mãn JVMS).

### 5.9. Compiler (`javac`) xử lý thế nào
Compiler độc lập, đứng ngoài kiến trúc JVM Runtime.

### 5.10. Bytecode được sinh ra
Bytecode là dữ liệu luân chuyển (Data flow) đi từ ClassLoader -> Method Area -> Execution Engine.

### 5.11. JVM xử lý (Vòng đời của JVM Process)
- Khởi động: Gọi JNI `JNI_CreateJavaVM`.
- Hoạt động: Sinh ra luồng chính (`main`).
- Kết thúc: Khi hàm `main` kết thúc HOẶC gọi `System.exit()`.

### 5.12. Runtime xử lý (Chi tiết 5 vùng nhớ cơ bản)
1. **Method Area (Metaspace hiện nay):** Lưu siêu dữ liệu (Class metadata, hằng số, mã JIT). Chia sẻ giữa mọi luồng (Shared).
2. **Heap:** Lưu Object và Mảng (Arrays). Chia sẻ giữa mọi luồng (Shared). Nơi hoạt động của GC.
3. **Java Threads Stack (JVM Stack):** Lưu Frame, biến cục bộ (Local variables). KHÔNG chia sẻ. Mỗi luồng có một Stack riêng biệt.
4. **Program Counter (PC) Register:** Lưu địa chỉ lệnh bytecode đang thực thi. (Giống thanh ghi IP của CPU thật). Mỗi luồng một PC riêng.
5. **Native Method Stack:** Giống JVM Stack nhưng dành riêng cho các lệnh gọi hàm C/C++ bằng JNI.

### 5.13. OpenJDK triển khai ra sao
Tất cả 5 vùng nhớ trên được cấp phát (allocate) bằng C++ memory management. Heap thường được cấp phát nguyên một mảng byte khổng lồ liền kề (`mmap`) lúc khởi động để bảo toàn hiệu năng, trong khi Stack được lấy trực tiếp từ POSIX Threads (pthreads) của hệ điều hành.

### 5.14. HotSpot xử lý thế nào
HotSpot gom chung Method Area và Constant Pool thành khái niệm "Metaspace" đưa ra vùng RAM ngoài (Off-heap) giúp quản lý độc lập với Heap.

### 5.15. Memory thay đổi ra sao
Sự phân mảnh (Fragmentation) chỉ xảy ra ở Heap và Metaspace. JVM Stack không bao giờ bị phân mảnh (bởi tính chất LIFO đẩy vào rút ra nguyên khối liên tiếp).

### 5.16. GC ảnh hưởng gì
GC chỉ quét rác ở **Heap**. Nó có thể dọn dẹp **Method Area** (Metaspace) nhưng rất hiếm khi dọn. GC TUYỆT ĐỐI KHÔNG can thiệp vào Stack hay PC Register (Stack tự hủy frame khi hàm `return`).

### 5.17. Thread-safe hay không
- Heap và Method Area: **Không Thread-safe**. Cần có khóa (`synchronized`/Lock) khi nhiều luồng thao tác.
- Stack, PC Register, Native Stack: **Thread-safe tuyệt đối**. Do chúng là tài sản tư hữu (Private) của riêng một luồng, không ai có quyền đọc/ghi vào chúng ngoại trừ chính luồng đó.

### 5.18. Immutable hay Mutable
Không áp dụng trực tiếp cho kiến trúc.

### 5.19. Hidden Cost (Cái giá của tài nguyên)
Mỗi Thread (Luồng) sinh ra tốn mặc định 1MB RAM cho Stack (trên OS 64-bit). Nếu ứng dụng tạo 2000 OS Threads, nó "bốc hơi" 2GB RAM chỉ để duy trì bộ nhớ rỗng cho Stack trước khi làm bất cứ nghiệp vụ nào.

### 5.20. Time Complexity
Không áp dụng.

### 5.21. Space Complexity
`Tổng RAM tiến trình = Heap + Metaspace + (Số luồng * 1MB) + Code Cache + Direct Memory + JVM Overhead`.

### 5.22. CPU Cache ảnh hưởng
CPU làm việc cực nhọc để đồng bộ vùng nhớ Heap (Shared memory) giữa các L1/L2 cache của đa lõi (Multicore CPU) bằng các giao thức Cache Coherence (MESI). Trái lại, Stack memory siêu thân thiện với CPU Cache.

### 5.23. Cache Locality
Không áp dụng trực tiếp.

### 5.24. Branch Prediction
Không áp dụng trực tiếp.

### 5.25. Escape Analysis
Nhắc lại sức mạnh JIT: Đưa một Object từ vùng Shared (Heap) xuống vùng Private (Stack). Tại sao JIT lại làm vậy? Vì để thoát khỏi gánh nặng của Heap (GC và Non-thread-safe) sang sự nhẹ nhàng của Stack (Zero-GC và Thread-safe implicitly). Phân tích kiến trúc giúp ta nhìn thấu hành vi này.

### 5.26. JIT Optimization
Execution Engine sở hữu 2 Compiler (C1, C2) chạy ngầm (Background threads) bòn rút CPU. Do đó, đừng bao giờ để Docker Container chạy Java 100% CPU Limit, luôn phải dự phòng (Headroom) cho các luồng JIT và GC hoạt động.

### 5.27. Intrinsics
C++ native methods nằm ở Execution Engine.

### 5.28. Vectorization
Thuộc Execution Engine.

### 5.29. Performance
Nút thắt cổ chai kiến trúc lớn nhất là sự trao đổi data (Data passing) giữa Java Heap và Native (C++) qua JNI. Mọi byte phải được sao chép (copy) qua lại ranh giới để đảm bảo JVM kiểm soát GC.

### 5.30. Khi nào nên dùng
Luôn luôn phải hiểu kiến trúc này khi cài đặt tham số khởi động (JVM Args) cho ứng dụng production.

### 5.31. Khi nào không nên dùng
Không áp dụng.

### 5.32. Sai lầm thường gặp
Bị ám ảnh với việc Tuning Heap (`-Xmx`) mà quên mất các vùng nhớ khác. Rất nhiều sự cố Server treo cứng là do Code Cache bị đầy (JIT dừng hoạt động) hoặc Metaspace bị cấu hình quá hẹp.

### 5.33. Best Practices
Nếu dùng Docker/K8s, hãy cấu hình tham số `-XX:MaxRAMPercentage=75` thay vì set cứng `-Xmx`. Điều này giúp JVM tự tính toán Heap chiếm 75% RAM của Container, chừa 25% cho Stack, Metaspace, C++ overhead, đảm bảo không bao giờ bị OOMKilled bởi Linux Kernel.

### 5.34. Anti-patterns
Khai báo quá nhiều biến hằng số `static final String` hoặc sinh động quá nhiều Class (Proxy) khi chạy, dẫn đến bóp nghẹt Metaspace (Cái chết của Method Area).

### 5.35. Enterprise Usage
Các công ty làm Cloud / PaaS (Nền tảng cho thuê chỗ chạy Java) lợi dụng triệt để kiến trúc này. Bằng cách can thiệp vào ClassLoader (Ngăn chặn khách hàng đọc class của nhau), và giới hạn Thread Stack, họ có thể nhồi nhét hàng nghìn tenant (khách hàng) vào chung 1 máy chủ vật lý an toàn tuyệt đối.

---

## 6. Phân tích Code - Dấu vết Kiến trúc qua Code

```java
public class ArchitectureDemo {                     // -> Đưa vào Method Area (Metaspace)
    
    // Static variable -> Cất tại Method Area
    private static final String APP_NAME = "MyJVM"; 
    
    // Hàm main -> Cấp phát Frame 1 trên Main Thread Stack
    public static void main(String[] args) {        
        
        // Local variable 'a' -> Nằm trên Stack (Frame 1)
        int a = 10;                                 
        
        // Object 'user' -> Bản thân con trỏ 'user' nằm ở Stack (Frame 1)
        // Dữ liệu thực sự (new User()) -> Nằm ở Heap
        User user = new User("Alice");              
        
        // Gọi hàm -> Cấp phát Frame 2 trên Main Thread Stack
        user.doWork(a);                             
    }
}

class User {                                        // -> Method Area
    private String name;                            // -> Heap (nằm trong User object)
    
    public User(String name) { this.name = name; }
    
    public void doWork(int value) {
        // Biến 'value' -> Nằm trên Stack (Frame 2)
        // ... thực thi bytecode bởi Execution Engine ...
    }
}
```

**Phân tích sự luân chuyển giữa các vùng nhớ:**
1. **ClassLoader** nạp `ArchitectureDemo` và `User` vào **Metaspace**.
2. Khi OS chạy, **Execution Engine** tạo 1 Thread có 1 **PC Register** chỉ vào dòng đầu tiên của `main`.
3. Lệnh `new User` xin cấp phát vùng nhớ từ **Heap**. Khởi tạo chuỗi "Alice" (chuỗi này nằm trong String Pool thuộc **Heap**).
4. Hàm `doWork` chạy, JVM đẩy một Frame mới vào **JVM Stack** của Thread. Khi chạy xong, Frame lập tức bị Pop (hủy bỏ) khỏi Stack, biến `value` bốc hơi khỏi RAM trong 0 mili-giây.

---

## 7. Phần Internal
- **OpenJDK Source:** Khai báo cấu trúc bộ nhớ nội bộ nằm ở `src/hotspot/share/memory`. Bạn sẽ thấy các class C++ như `Universe` (vũ trụ khởi sinh JVM), `Space` (các vùng Heap).

---

## 8. Sơ đồ ASCII Architecture (Tấm bản đồ tổng thể tối thượng)

```text
 +------------------------------------------------------------------------------------------+
 |  Máy Ảo Java (Java Virtual Machine - HotSpot)                                            |
 |                                                                                          |
 |  +------------------------------------------------------------------------------------+  |
 |  |  CLASSLOADER SUBSYSTEM                                                             |  |
 |  |  [ Loading (Đọc) ] -> [ Linking (Kiểm duyệt, Gán chuẩn) ] -> [ Init (Khởi tạo) ]   |  |
 |  +--------------------+---------------------------------------------------------------+  |
 |                       | (Đổ cấu trúc metadata vào Memory)                                |
 |                       v                                                                  |
 |  +------------------------------------------------------------------------------------+  |
 |  |  RUNTIME DATA AREAS (Bộ Nhớ JVM)                                                   |  |
 |  |                                                                                    |  |
 |  |   [ THREADS RIÊNG (PRIVATE) ]             [ DÙNG CHUNG (SHARED) ]                  |  |
 |  |  +------------+------------+---------+   +-------------------+------------------+  |  |
 |  |  | JVM STACK  | PC REG     | NATIVE  |   | HEAP              | METHOD AREA      |  |  |
 |  |  | (Khung hàm)| (Chỉ lệnh) | STACK   |   | (Lưu đối tượng)   | (Class, Hằng số) |  |  |
 |  |  +------------+------------+---------+   |                   | (Metaspace)      |  |  |
 |  |  (Mỗi Thread có 1 cụm Private riêng)     | - Young Gen       |                  |  |  |
 |  |                                          | - Old Gen         | [ Code Cache ]   |  |  |
 |  |                                          +-------------------+------------------+  |  |
 |  +-----------------------+----------------------------------+-------------------------+  |
 |                          |                                  |                            |
 |                          | (Đọc/Ghi dữ liệu)                | (Lấy mã lệnh bytecode)     |
 |                          v                                  v                            |
 |  +------------------------------------------------------------------------------------+  |
 |  |  EXECUTION ENGINE (Cỗ máy xử lý)                                                   |  |
 |  |                                                                                    |  |
 |  |  +--------------------+  +----------------------+  +----------------------------+  |  |
 |  |  | Interpreter        |  | JIT Compiler (C1/C2) |  | Garbage Collector (GC)     |  |  |
 |  |  | (Thông dịch chậm)  |  | (Biên dịch Native)   |  | (Dọn dẹp Heap Memory)      |  |  |
 |  |  +--------------------+  +----------------------+  +----------------------------+  |  |
 |  +-----------------------+------------------------------------------------------------+  |
 |                          |                                                               |
 |  +-----------------------v------------------------------------------------------------+  |
 |  |  JNI (Java Native Interface) & Native Libraries (.so, .dll)                        |  |
 |  +------------------------------------------------------------------------------------+  |
 +------------------------------------------------------------------------------------------+
```

---

## 9. Phân tích Memory (Sự khác biệt giữa Metaspace và Heap)
- **Metaspace:** Nằm ngoài kiểm soát của Xmx (Off-heap). Dùng RAM gốc của OS (Native Memory). Nếu đầy, hệ điều hành cạn RAM, toàn bộ server chết lâm sàng (căng hơn cả Heap OOM).
- **Heap:** Nằm trong vòng vây của `-Xmx` (Vùng an toàn). Tràn Heap thì JVM tự ném Exception rồi vỡ quy trình phần mềm (Ứng dụng sập), nhưng Hệ Điều Hành vẫn khỏe re.
=> Bài học thiết kế: Để Metaspace thả rông `MaxMetaspaceSize=Unlimited` trên K8s là hành vi tự sát hệ thống cấp doanh nghiệp.

---

## 10. JVM Internals (Phân tách Stack & Heap)
**Tại sao cần cả hai? Sao không gộp chung?**
Stack quản lý luồng thực thi (Logic - Các biến cục bộ sống ngắn hạn), quản lý bằng thanh ghi SP (Stack Pointer) thao tác O(1).
Heap quản lý chia sẻ dữ liệu (Data - Sống dài hạn), cấp phát phức tạp, cần GC can thiệp.
Sự phân tách này mang lại lợi thế hoàn hảo: Tốc độ gọi hàm siêu nhanh (Stack) và Dữ liệu dùng chung an toàn, uyển chuyển (Heap).

---

## 11. Garbage Collection (Sự thật về System.gc)
Khi gọi `System.gc()`, GC Engine sẽ duyệt qua Graph đối tượng trên Heap. Bất kỳ đối tượng nào KHÔNG được tham chiếu (Reachability) bởi một gốc (GC Root) thì sẽ bị xóa.
**GC Root bao gồm những ai ở trong Kiến trúc JVM?**
1. Các biến cục bộ (Local Variables) đang nằm sống nhăn trên **JVM Stack**.
2. Các biến Static lưu trong **Method Area**.
3. Các con trỏ JNI lưu trong **Native Method Stack**.
*(Đó là lý do bạn không thể GC thu hồi một object nếu hàm `main` chưa kết thúc, vì biến của `main` trên Stack chính là GC Root bảo vệ đối tượng).*

---

## 12. Concurrency Analysis (Vấn đề Thread Stack Size)
Kích thước mỗi Stack Thread được quy định bởi cờ `-Xss`.
Nếu set `-Xss2M` (2 Megabytes): Bạn có thể chạy đệ quy rất sâu (Ít rủi ro StackOverflowError). Nhưng ứng dụng có 1000 Threads sẽ ngốn 2GB RAM.
Nếu set `-Xss256k` (256 Kilobytes): Tiết kiệm RAM đáng kể. 1000 Threads chỉ tốn 256MB RAM. Đổi lại, hàm đệ quy hoặc các Framework sinh Proxy lồng nhau quá sâu (Spring/Hibernate) rất dễ văng `StackOverflowError`. Việc cấu hình là một nghệ thuật cân bằng (Trade-off).

---

## 13. Edge Cases (Bất thường kiến trúc)
- **Direct Memory (NIO):** Khi sử dụng thư viện `java.nio.ByteBuffer.allocateDirect()`, bộ nhớ sẽ không được cấp phát trên Heap, cũng không trên Stack. Nó chọc thẳng màng bảo vệ JVM, xin RAM vật lý (Off-heap) từ hệ điều hành (giúp Netty và Kafka chạy network siêu tốc vì bỏ qua khâu chép data từ Heap). Vùng này bị giới hạn bởi `-XX:MaxDirectMemorySize`. Tràn vùng này văng `OutOfMemoryError: Direct buffer memory`.

---

## 14. Best Practices
Thiết lập JVM cơ bản cho Production:
```bash
java -Xms2g -Xmx2g \                 # Khóa cứng Heap (Tránh Resize Overhead)
     -XX:MaxMetaspaceSize=256m \      # Tránh rò rỉ Metaspace sập OS
     -Xss512k \                       # Tối ưu RAM cho Thread
     -XX:+HeapDumpOnOutOfMemoryError \ # Phao cứu sinh để phân tích
     -jar app.jar
```

---

## 15. Anti-patterns
"Tune quá đà". Có hàng trăm tham số `-XX` ngầm của JVM. Đừng đi cóp nhặt các cấu hình tối ưu của hệ thống HFT (Tài chính) hay Hadoop nhét vào Microservice Web CRUD của bạn. "Premature optimization is the root of all evil".

---

## 16. Interview Questions

### Junior
- **Câu hỏi:** Phân biệt Memory Heap và Memory Stack trong Java?
- **Mục tiêu:** Kiểm tra hiểu biết cốt lõi 2 vùng RAM.
- **Đáp án:** 
  - Stack: Chứa khung hàm (Frame), biến Primitive nội bộ, con trỏ. Sống theo vòng đời của luồng (Thread-private). Không bao giờ cần dọn rác (Zero GC).
  - Heap: Chứa Objects và Arrays. Dùng chung cho mọi luồng (Shared). Sống dai, cần Garbage Collector (GC) dọn dẹp.

### Middle
- **Câu hỏi:** Khi tôi tạo một chuỗi `String s = "Hello"`, dữ liệu "Hello" nằm ở đâu trong kiến trúc bộ nhớ JVM?
- **Mục tiêu:** Hiểu về String Pool và Method Area.
- **Đáp án:** Theo Java 8+, `String Pool` nằm trong Heap. Bản thân biến tham chiếu `s` nằm trên Stack. Object `String` (giữ mảng byte "Hello") nằm ở Heap (cụ thể là vùng nhớ String Pool).

### Senior
- **Câu hỏi:** Giải thích hiện tượng Metaspace OutOfMemoryError. Cái gì được lưu ở đó và tại sao nó lại đầy?
- **Mục tiêu:** Hiểu kiến trúc ClassLoader và Method Area.
- **Đáp án:** Metaspace (Off-heap) lưu siêu dữ liệu (Class metadata), Bytecode, Constant Pool. Nó thường đầy khi ứng dụng rò rỉ ClassLoader (do Reload ứng dụng web không sạch, ThreadLocal giữ tham chiếu), hoặc do dùng CGLIB/ByteBuddy sinh ra hàng vạn class proxy động (như thao tác JSON Serialize ngớ ngẩn tạo mỗi object 1 class) mà không tái sử dụng.

### Architect
- **Câu hỏi:** Tôi có 1 API gọi xuống Database mất 2 giây (I/O Bound). Lưu lượng 5000 Request/giây. Với mô hình OS Thread ánh xạ 1-1 của JVM truyền thống, kiến trúc này có khả thi không? Đưa ra giải pháp.
- **Đáp án:** Không khả thi. Vì để xử lý 5000 req/s với 2 giây I/O, số lượng luồng đang chạy đồng thời tối thiểu phải là 10,000 Threads (Định luật Little). Kiến trúc JVM với 1 OS Thread = 1MB Stack sẽ ngốn 10GB RAM chỉ cho Stack Memory, chưa kể Context Switching (Chuyển đổi ngữ cảnh OS) giữa 10k luồng sẽ khiến CPU nghẹt thở (CPU Thrashing).
- **Giải pháp:** 1) Chuyển sang Reactive Programming (Spring WebFlux/Netty) - Kiến trúc Event Loop dùng lượng nhỏ Thread (bằng số Core CPU) đẩy việc chờ vào I/O Epoll của OS. 2) Nâng cấp lên Java 21 dùng Virtual Threads - Hàng triệu luồng ảo chia sẻ vài chục Carrier Thread OS (Giải quyết hoàn toàn vấn đề Memory Stack cồng kềnh).

---

## 17. Exercises (Bài tập)

**Cơ bản:**
1. Chạy chương trình bất kỳ bằng lệnh `java -XX:+PrintFlagsFinal -version | grep -i stack`. Ghi lại kích thước mặc định của cờ `ThreadStackSize` (Tức `-Xss`).

**Trung bình:**
1. Viết một hàm đệ quy vô hạn:
   ```java
   void recurse(int count) {
       System.out.println(count);
       recurse(count + 1);
   }
   ```
2. Chạy hàm với lệnh: `java -Xss128k`. Ghi lại con số cao nhất in ra màn hình trước khi văng `StackOverflowError` (Vd: 1100).
3. Chạy lại hàm với lệnh: `java -Xss2m`. So sánh kết quả đệ quy (Vd: tăng lên 25000). Rút ra kết luận về mối quan hệ giữa Stack Size và độ sâu lời gọi hàm.

**Nâng cao:**
1. Giả lập một lỗi `OutOfMemoryError: Metaspace`.
   Gợi ý: Dùng thư viện CGLIB hoặc ByteBuddy đặt trong vòng lặp `while(true)` để sinh ra liên tục các Class Proxy ngẫu nhiên. Cấu hình chạy ứng dụng với cờ `-XX:MaxMetaspaceSize=32m`. Quan sát cái chết hệ thống.

---

## 18. Challenge Project
**Dự án:** Trình Giám Sát Sức Khỏe JVM Tí Hon (Mini JVM Monitor).
Sử dụng bộ API `java.lang.management` (JMX). Viết một đoạn code Java chạy nền (Thread). Cứ mỗi 3 giây, in ra giao diện Terminal các thông số Kiến Trúc:
- `Heap Memory`: X MB (Used) / Y MB (Max)
- `Non-Heap Memory` (Tương đương Metaspace/CodeCache): Z MB
- `Active Threads`: T
Bắn các dữ liệu này ra định dạng JSON tĩnh vào một file log.
*(Đây là phiên bản thô sơ nhất của hệ thống Prometheus/Grafana giám sát JVM).*

---

## 19. FAQ
- **Program Counter (PC Register) trong JVM làm gì? Tại sao không dùng PC của CPU thật?**
  - PC Register của JVM giữ dòng lệnh bytecode tiếp theo mà luồng cần chạy. JVM không thể dùng thanh ghi PC (EIP/RIP) của CPU thật vì 1 CPU phải chia sẻ thời gian (Time-slicing) cho hàng nghìn Thread OS, khi Thread bị OS hoán đổi (Switch), JVM cần PC Register ảo để nhớ mình đang chạy đến dòng lệnh Bytecode nào, để sau khi được OS lập lịch lại còn biết đường chạy tiếp.
- **Có bao giờ 1 đối tượng được tạo ở Stack thay vì Heap không?**
  - Về mặt lý thuyết (JLS/JVMS): KHÔNG. Mọi đối tượng tạo bằng `new` đều ở Heap. Về mặt thực tế nội bộ bên dưới (Execution Engine): CÓ. Nếu Escape Analysis (C2 Compiler) phân tích đối tượng không lọt ra ngoài hàm, nó sẽ xé lẻ đối tượng (Scalar Replacement) cất trên thanh ghi hoặc Stack để triệt tiêu GC.

---

## 20. Bảng so sánh 5 Vùng Bộ Nhớ

| Vùng nhớ | Loại | Lưu trữ gì? | Lỗi thường gặp (Exception) | Dọn dẹp |
| :--- | :--- | :--- | :--- | :--- |
| **Heap** | Shared (Dùng chung) | Object (Đối tượng), Array (Mảng) | `OOM: Java heap space` | GC (Thường xuyên) |
| **Metaspace (Method Area)**| Shared | Class metadata, Bytecode, Pool | `OOM: Metaspace` | GC (Hiếm khi) |
| **JVM Stack** | Private (Mỗi Thread) | Frame (Biến cục bộ, operand stack) | `StackOverflowError` | Tự động pop (O(1)) |
| **PC Register** | Private | Địa chỉ lệnh bytecode | (Không bị lỗi bao giờ) | Cập nhật O(1) |
| **Native Method Stack** | Private | Frame khi gọi JNI (hàm C++) | `StackOverflowError` | Do C++ quản lý |

---

## 21. Sơ đồ Data Flow Kiến Trúc (Luồng dữ liệu một đối tượng)

```text
 (Biên dịch)         (Lưu cấu trúc)                    (Khởi tạo dữ liệu)
 [ Code.java ] ----> [ Metaspace (Class Metadata) ] 
                            |
                            | (Khi gặp lệnh `new`)
                            v
                     [ Heap Memory ]  <------------- (Object thô chiếm RAM)
                            |
                            | (Lưu tham chiếu vào biến cục bộ)
                            v
                     [ JVM Stack (Thread 1) ] <----- (Biến trỏ vào Heap)
```

---

## 22. Kiến thức liên kết

### Kiến thức tiên quyết
- OS Basics (Cách hệ điều hành cấp phát bộ nhớ mmap, Thread Pthreads).
- `03-JDK-JRE-JVM.md` (Hiểu ranh giới vật lý).

### Kiến thức đã sử dụng
- Metaspace, GC Root, Stack, JIT Escape Analysis.

### Kiến thức sẽ học tiếp
- `08-Memory-Model.md`: Khác biệt lớn. "JVM Architecture" là kiến trúc VẬT LÝ trong bộ nhớ. Còn "Java Memory Model" (JMM) là kiến trúc LUẬN LÝ (Logic) quy định cách CPU Cache (L1, L2) đồng bộ biến khi đa luồng chạy song song! (Hàng triệu developer nhầm 2 khái niệm này).
- `09-Garbage-Collection.md`: Zoom cận cảnh vào vùng Heap.

### Liên hệ với Java EE / Jakarta EE
Các hệ thống Application Server cũ (WebLogic, JBoss) rất nặng nề vì chúng nạp hàng trăm thư viện EJB (Enterprise Java Beans) vào Metaspace ngay cả khi ứng dụng chưa chạy, đồng thời tạo lượng lớn Thread dự phòng ở JVM Stack, khiến RAM tốn 1GB-2GB cho một "Hello World". Khái niệm "Tuning JVM" ra đời và kiếm ra hàng đống tiền cho các chuyên gia tư vấn.

### Liên hệ với Docker / Containerization
Trước Java 10, JVM bị "mù" khi chạy trong Docker. Nó chọc xuống OS, đọc RAM của Server vật lý (ví dụ 64GB) rồi cấu hình Default Heap bằng 1/4 RAM (16GB), trong khi Docker chỉ cấp cho nó 2GB. Hậu quả là Container bị "OOMKilled" liên tục ngay phút đầu tiên. Từ Java 10 (và backport về 8u191), tham số `+UseContainerSupport` ra đời, giúp JVM nhận diện chính xác cgroups của Docker. Đây là bước tiến vĩ đại đưa JVM lên Cloud.

---

## 23. Evolution
Sự phình to của Metaspace (trước đây là PermGen) là kết quả của việc Java ngày càng "Động" (Dynamic). Từ một ngôn ngữ tĩnh chặt chẽ (1995), các Framework đã lợi dụng Reflection và Sinh Bytecode tự động (CGLIB) ở runtime để làm Framework dễ dùng hơn (Magic). Đổi lại, Metaspace liên tục phình to. Oracle đã phải xóa bỏ PermGen nằm cứng nhắc ở trong Heap và thay bằng Metaspace nằm ngoài OS RAM để giải phóng giới hạn này ở Java 8.

## 24. Source Code Walkthrough
Nếu bạn tò mò JVM Thread tạo ra thế nào, hãy đọc file C++ `src/hotspot/os/linux/os_linux.cpp` trong OpenJDK. Hàm `os::create_thread` gọi trực tiếp API `pthread_create` của nhân (Kernel) Linux để sinh ra Thread. Sự liên đới cứng nhắc này chứng minh 1 Java Thread 100% là 1 OS Thread (tính đến trước Project Loom). Nó không hề ảo diệu như Goroutines của Golang.

## 25. Hands-on Lab
- **Lab Diagnostics (Bác sĩ máy ảo):**
  1. Chạy một ứng dụng Spring Boot bất kỳ trên máy.
  2. Bật Terminal, gõ `jmap -histo <PID> | head -n 20`. (Tool soi Heap). Lệnh này sẽ in ra Top 20 Class đang chiếm dụng Instance nhiều nhất trên **Heap Memory**. (Thường là `byte[]`, `char[]`, `String`).
  3. Bật Terminal, gõ `jcmd <PID> VM.metaspace`. Lệnh này soi thẳng vào **Metaspace**, cho biết ClassLoader nào đang ngốn bao nhiêu RAM metadata.
  4. Bạn vừa làm công việc của một Server Admin thứ thiệt nhờ hiểu rõ kiến trúc.

## 26. Enterprise Case Study
**Cassandra Database (Viết bằng Java):**
Cassandra là hệ thống cơ sở dữ liệu phân tán khổng lồ (Apple xài 100,000 node Cassandra). Cơ sở dữ liệu thì bộ nhớ (Cache) phải vô cùng lớn (hàng chục GB/node). Nếu bỏ 30GB Cache vào Heap, thuật toán GC của Java sẽ bị "đóng băng" (Stop-The-World pause) mất vài chục giây để dọn rác, khiến database offline chớp nhoáng.
Để lách luật kiến trúc, các kỹ sư Cassandra sử dụng **Off-heap (Direct Memory)** qua JNI (`sun.misc.Unsafe`) để cấp phát 30GB RAM vượt ra khỏi tầm phủ sóng của Heap GC. Họ tự viết code C-style (tự cấp phát, tự free) ngay trong Java để duy trì hiệu năng cực hạn mà vẫn dùng được hệ sinh thái Java. Đây là đỉnh cao của việc lách luật kiến trúc JVM.

## 27. Knowledge Graph
*(Cây kỹ năng)*
`Java Virtual Machine`
  --> **`07-JVM Architecture`**
     --> `Thread Stack vs Heap`
     --> `Metaspace OutOfMemory`
     --> `Docker JVM Ergonomics`

===== HẾT FILE 07 =====
