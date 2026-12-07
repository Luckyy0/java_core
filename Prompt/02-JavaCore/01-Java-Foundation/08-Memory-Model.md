# Phần 1 - Java Foundation: 08 - Java Memory Model (JMM)

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Kiến trúc JVM (bài 07) giải quyết câu hỏi "Dữ liệu lưu ở ĐÂU trong RAM?". Còn Java Memory Model (JMM) giải quyết câu hỏi "Khi nào một Thread nhìn thấy dữ liệu do Thread khác ghi vào?". Nếu không hiểu JMM, code đa luồng (Multi-threading) của bạn sẽ chạy lúc đúng lúc sai một cách vô hình, không thể debug, và bạn không bao giờ có thể tự viết được các cấu trúc dữ liệu đồng thời (Concurrent Data Structures) hay thiết kế hệ thống chịu tải cao an toàn.

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** JMM (Java Memory Model) chính là cấu trúc Heap và Stack của JVM.
  - *Sự thật:* Hàng triệu lập trình viên nhầm lẫn điều này. Khái niệm Heap/Stack thuộc về **JVM Architecture** (Sự sắp xếp vật lý). Còn JMM là một **Specification Luận lý (Logical Model)**. JMM định nghĩa các khế ước (contract) giữa Lập trình viên, Compiler và CPU để đảm bảo sự Nhất quán Dữ liệu (Data Consistency) khi nhiều luồng cùng thao tác.
- **Hiểu lầm 2:** Chạy code trên máy tính của mình đúng thì lên Server sẽ đúng.
  - *Sự thật:* Máy cá nhân (VD: Intel Core i7) có kiến trúc Memory Model mạnh (Strong Memory Model - x86). Khi đẩy lên Cloud chạy máy chủ ARM (Graviton của AWS), ARM dùng Weak Memory Model. Những đoạn code đa luồng thiếu từ khóa `volatile` hoặc `synchronized` sẽ lập tức chạy sai bét trên Server ARM dù test ở Local pass 100%. Lớp trừu tượng JMM sinh ra để đồng nhất sự khác biệt này.
- **Hiểu lầm 3:** Lệnh gán `int x = 1;` là nguyên tử (Atomic) và luôn luôn an toàn trong đa luồng.
  - *Sự thật:* Nó là Atomic (Không bị rách bit), nhưng nó KHÔNG Visibility (Hiển thị). Nếu Thread A gán `x = 1`, Thread B có thể sẽ cứ đọc thấy `x = 0` mãi mãi vì giá trị `1` bị kẹt lại ở L1 Cache của nhân CPU chạy Thread A mà chưa được đẩy về Main Memory (RAM).

## 2. Real Production Problems (Bài toán thực tế)
- **Vấn đề "Vòng lặp bất tử" (Infinite Loop in Prod):** Một cờ (flag) `boolean isRunning = true;` được dùng để điều khiển vòng lặp của Thread worker. Khi main thread đổi `isRunning = false;` để ra lệnh tắt, tiến trình worker vẫn chạy mãi không dừng. Dù dùng Debugger kiểm tra thấy biến đã bằng `false`. Nguyên nhân: JIT Compiler đã tối ưu hóa vòng lặp (Loop Hoisting), nó kéo biến cờ ra khỏi vòng lặp và nạp vào thanh ghi (Register) để chạy nhanh, không thèm ngó xuống RAM để cập nhật nữa.
- **Lỗi Double-Checked Locking trên Singleton:** Trong Java 1.4 trở xuống, mô hình kiểm tra `if (instance == null) { synchronized(...) { if(instance==null) new Instance(); } }` sinh ra lỗi. Nguyên nhân: Quá trình tạo đối tượng `new Instance()` bị CPU đảo lộn thứ tự lệnh (Instruction Reordering). Một Thread khác có thể lấy được con trỏ `instance` khác null nhưng trỏ tới một vùng nhớ chưa được khởi tạo các field bên trong, dẫn tới `NullPointerException` ngớ ngẩn.

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao Java phải định nghĩa JMM (JSR-133)?**
  - Trước Java, C/C++ không hề có Memory Model tiêu chuẩn (cho đến C++11). Việc viết thư viện đa luồng bằng C/C++ cực kỳ đau khổ vì mã biên dịch ra mỗi loại CPU (x86, ARM, PowerPC, SPARC) sẽ bị đảo lộn theo một kiểu khác nhau (do Hardware Reordering). Java muốn đảm bảo châm ngôn "Write Once, Run Anywhere", nó phải định nghĩa một JMM cực kỳ toán học để ép mọi JVM trên mọi CPU phải tuân thủ đúng một chuẩn duy nhất về Tính Nhìn Thấy (Visibility) và Thứ Tự Lệnh (Ordering).

## 4. Official References
- **JLS:** Chapter 17 (Threads and Locks) - Chương khó hiểu nhất và toán học nhất của JLS, định nghĩa các khế ước Happens-Before.
- **JSR:** JSR-133 (Java Memory Model and Thread Specification Revision - cập nhật lớn ở Java 5 bởi Brian Goetz và Doug Lea).
- **Sách:** "Java Concurrency in Practice" (Kinh thánh đa luồng của Brian Goetz).

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu

### 5.1. Định nghĩa
Java Memory Model (JMM) là một bộ luật quy định:
1. **Visibility (Tính hiển thị):** Khi nào thay đổi của Thread A được nhìn thấy bởi Thread B.
2. **Ordering (Tính thứ tự):** Lệnh nào được phép đảo lộn, lệnh nào bắt buộc phải chạy tuần tự.
3. **Atomicity (Tính nguyên tử):** Đảm bảo gán biến 32-bit/64-bit không bị rách bộ nhớ (Tearing).

### 5.2. Bài toán thực tế
Bạn thiết kế một biến `config` dùng chung. Làm sao đảm bảo khi luồng Admin cập nhật `config` mới, hàng nghìn luồng Worker đang phục vụ Request ngay lập tức đọc được `config` đó thay vì đọc cái cũ nằm trong CPU Cache? Bạn cần JMM (thông qua từ khóa `volatile`).

### 5.3. Vì sao Java sinh ra tính năng này
Để chống lại sự "thông minh quá đà" của Compiler và CPU. Compiler muốn đảo lệnh để tối ưu thanh ghi, CPU muốn đảo lệnh để lấp đầy Pipeline (Instruction-Level Parallelism - ILP). JMM là cái phanh kìm hãm sự xáo trộn này tại những điểm tới hạn (Critical points) trong code.

### 5.4. Lịch sử hình thành
- Java 1.0 có JMM nhưng nó chứa lỗ hổng chết người (Cho phép reordering cả biến `volatile` với biến thường).
- Java 5.0 (2004) đại tu JMM bằng JSR-133, định nghĩa khái niệm **Happens-Before** chặt chẽ, tạo tiền đề để viết thư viện `java.util.concurrent`.

### 5.5. Evolution qua các phiên bản
- Lõi Happen-Before giữ nguyên từ Java 5.
- Java 9 bổ sung `VarHandle` cung cấp khả năng can thiệp JMM sâu hơn ở cấp độ "Memory Fences" (Rào cản bộ nhớ) giống C++11.

### 5.6. Design Rationale
Khái niệm **Happens-Before (Đứng-Trước)**: Đây không phải là khái niệm về thời gian vật lý (Time), mà là khái niệm về Đảm Bảo Trạng Thái (Guarantee). Lệnh A happens-before lệnh B nghĩa là: Kết quả của A *bắt buộc phải nhìn thấy được* (visible) và *đã hoàn thành* trước khi B bắt đầu. Bất chấp thời gian vật lý A có chạy sau B do đảo lệnh đi chăng nữa, miễn là kết quả không đổi, JVM có quyền đảo.

### 5.7. JLS quy định gì
JLS Liệt kê các quy tắc Happens-Before hiển nhiên:
- **Program Order Rule:** Lệnh viết trước trong 1 luồng thì happens-before lệnh viết sau trong luồng đó.
- **Monitor Lock Rule:** Nhả lock (unlock) happens-before với lấy lock (lock) trên cùng một Monitor (đối tượng khóa).
- **Volatile Variable Rule:** Ghi (Write) vào biến `volatile` happens-before mọi lệnh Đọc (Read) biến đó về sau.
- **Thread Start Rule:** Hàm `Thread.start()` happens-before mọi hành động bên trong thread đó.
- **Thread Join Rule:** Mọi hành động trong thread happens-before hàm `Thread.join()` kết thúc thành công.

### 5.8. JVMS quy định gì
JVMS quy định mã lệnh byte không được trực tiếp chứa chỉ lệnh CPU. Sự bảo vệ JMM được thể hiện qua từ khóa cờ (flags) trong Constant Pool như `ACC_VOLATILE` hay `ACC_SYNCHRONIZED`.

### 5.9. Compiler xử lý thế nào (JIT/C2 Compiler)
JIT Compiler phân tích đồ thị luồng (Data Dependency). Nếu hai biến không liên quan nhau (`int a = 1; int b = 2;`), JIT tự do đảo chiều `b = 2` trước `a = 1` nếu điều đó làm mã máy chèn khít vào bộ đệm dòng (Pipeline) của CPU.

### 5.10. Bytecode được sinh ra
Chỉ khác biệt ở các cờ (flags). Ví dụ biến `volatile` có cờ `ACC_VOLATILE`. Khi JIT Compiler dịch class, thấy cờ này, nó sẽ chèn mã máy khóa cache (Memory Barriers) đặc biệt vào.

### 5.11. JVM xử lý (Memory Barriers / Fences)
JVM phải nhúng các "Rào Cản Bức Tường" (Memory Barriers) bằng Assembly xuống CPU.
Có 4 loại rào cản: `LoadLoad`, `StoreStore`, `LoadStore`, `StoreLoad`.
- Ví dụ rào `StoreLoad` ngăn CPU không được phép đem lệnh Đọc (ở bên dưới rào cản) chạy trước lệnh Ghi (ở bên trên rào cản). Rào cản này tốn chi phí cực lớn.

### 5.12. Runtime xử lý
Luồng dữ liệu: RAM (Main Memory) <-> L3 Cache <-> L2 Cache <-> L1 Cache <-> Register.
Khi không có Memory Barrier, mỗi Thread có quyền ngâm (cache) dữ liệu ở L1 Cache của CPU lõi (Core) của riêng nó.

### 5.13. OpenJDK triển khai ra sao
Tệp `src/hotspot/os_cpu/linux_x86/orderAccess_linux_x86.hpp` quy định cách Rào cản được cắm xuống CPU Intel. Lệnh khóa `lock addl` thường được JVM lợi dụng để ép CPU xả (flush) Cache L1 ra L3/RAM.

### 5.14. HotSpot xử lý thế nào
HotSpot dịch biến `volatile` ra Assembly kèm theo lệnh `lock` trên kiến trúc x86 để thực thi sự nhìn thấy cưỡng bức (forced visibility).

### 5.15. Memory thay đổi ra sao
Đây là mô hình Working Memory. Mỗi thread có Working Memory (Bản sao logic của Main Memory). Biến được copy từ Main Memory vào Working Memory để tính toán, sau đó xả lại Main Memory.

### 5.16. GC ảnh hưởng gì
GC có các Thread độc lập dọn dẹp Heap. JMM quy định luồng ứng dụng và luồng GC phải đồng bộ (Safepoints) để GC có thể lấy được cái nhìn nhất quán (Consistent snapshot) về bộ nhớ. Nếu không có JMM, GC có thể dọn nhầm Object đang được luồng khác bí mật sử dụng ở thanh ghi.

### 5.17. Thread-safe hay không
Tính thread-safe bắt nguồn từ việc lập trình viên áp dụng luật JMM đúng cách bằng `volatile` và `synchronized`.

### 5.18. Immutable hay Mutable
**Sự kì diệu của biến `final` (Immutable):**
JMM Java 5 bổ sung đặc quyền cho biến `final`. Một khi hàm tạo (Constructor) kết thúc (Mũi tên sinh ra), mọi luồng trên thế giới NGAY LẬP TỨC thấy giá trị đúng của biến `final` mà không cần bất kỳ lock hay `volatile` nào. Biến `final` hoàn toàn miễn nhiễm với lỗi Data Race, nên Immutable Objects là chân ái của lập trình đa luồng.

### 5.19. Hidden Cost
Dùng `volatile` có chi phí (Hidden Cost). Nó làm mất tác dụng của Cache CPU, bắt CPU phải đọc thẳng xuống RAM (hoặc L3 Cache tùy kiến trúc Cache Coherence), làm chậm tốc độ hàng chục lần so với đọc biến local thông thường.

### 5.20. Time Complexity
Không áp dụng.

### 5.21. Space Complexity
Không áp dụng.

### 5.22. CPU Cache ảnh hưởng
CPU sử dụng giao thức MESI (Modified, Exclusive, Shared, Invalid) để đồng bộ đa lõi. Khi JMM phát lệnh Ghi vào biến `volatile`, nó bắt ép lõi CPU hiện tại bắn tín hiệu `Invalid` lên xe buýt (Bus) đến các lõi CPU khác, buộc các lõi khác phải vứt bỏ Cache cũ (Cache line invalidation) và kéo dữ liệu mới từ RAM về. Quá trình này gây ra tình trạng **Cache Miss** khốc liệt (Rất chậm).

### 5.23. Cache Locality
Bị phá vỡ nặng nề bởi JMM Sync.

### 5.24. Branch Prediction
Bị giới hạn bởi Memory Barrier. Qua rào cản, CPU phải dừng đoán trước và chờ lệnh ghi hoàn thành (Pipeline Stall).

### 5.25. Escape Analysis
Nếu JIT chứng minh được 1 biến `volatile` hoặc khối `synchronized` chỉ dùng nội bộ không thoát ra Thread khác, nó sẽ VÔ HIỆU HÓA luật JMM (Lock Elision) vì không cần phải xả cache cho cái biến chỉ mình nó dùng.

### 5.26. JIT Optimization
(Đã giải thích ở trên).

### 5.27. Intrinsics
Không liên quan.

### 5.28. Vectorization
Không liên quan.

### 5.29. Performance
Áp dụng JMM quá mức (Lock mọi thứ, Volatile mọi thứ) giết chết hiệu năng. Mã đa luồng siêu việt (như LMAX Disruptor) tận dụng JMM bằng cách đệm khoảng trống vào mảng (Padding) để chống lại hiện tượng False Sharing (Chia sẻ giả - Lỗi cực nặng khi đa luồng), tối ưu tới mức nanosecond.

### 5.30. Khi nào nên dùng
Luôn luôn phải tư duy JMM khi dùng biến Share (chia sẻ) giữa nhiều thread.

### 5.31. Khi nào không nên dùng
Đừng dùng `volatile` cho các biến cục bộ (Local Variables - vốn sinh ra ở Stack), điều này là vô nghĩa và Compiler sẽ báo lỗi.

### 5.32. Sai lầm thường gặp
Dùng `volatile int count = 0;` và để 10 luồng cùng gọi `count++`. Sai lầm kinh điển!
Biến `volatile` chỉ đảm bảo VISIBILITY (Tính nhìn thấy). Nó KHÔNG đảm bảo ATOMICITY (Tính nguyên tử) cho thao tác phức hợp (Read-Modify-Write). Phép `++` thực chất là 3 bước: Đọc `count`, Cộng 1, Ghi lại. Nên dùng `AtomicInteger` (Sử dụng lệnh Compare-And-Swap của CPU) để thay thế.

### 5.33. Best Practices
Nếu một biến chỉ được 1 luồng Ghi (Writer), nhưng nhiều luồng Đọc (Readers), hãy dùng `volatile`. Nếu có nhiều luồng cùng Ghi, bắt buộc phải dùng `synchronized` hoặc các Class trong `java.util.concurrent.atomic`.

### 5.34. Anti-patterns
Viết Singleton bằng Double-Checked Locking nhưng QUÊN từ khóa `volatile` ở biến Instance. Quá trình khởi tạo sẽ rò rỉ (Leak partially constructed object) dưới mắt của các Thread khác.

### 5.35. Enterprise Usage
Gói `java.util.concurrent` (ConcurrentHashMap, Phaser, CountDownLatch) được Doug Lea viết hoàn toàn dựa trên các khai thác lõi của JMM (bằng `Unsafe.compareAndSwap` và `volatile`). Các cấu trúc dữ liệu Non-blocking (Lock-free) của hệ thống Core Banking sống dựa vào nền tảng này.

---

## 6. Phân tích Code - The Invisible Bug (Lỗi Tàng Hình)

```java
public class JMMDemo {
    private static boolean stopRequested = false;

    public static void main(String[] args) throws InterruptedException {
        
        Thread backgroundThread = new Thread(() -> {
            int i = 0;
            // Vòng lặp đọc biến stopRequested liên tục
            while (!stopRequested) { 
                i++; 
            }
            System.out.println("Worker stopped. Processed: " + i);
        });
        
        backgroundThread.start();
        
        Thread.sleep(1000); // Main thread chờ 1 giây
        
        // Ra lệnh dừng
        stopRequested = true; 
        System.out.println("Main thread requested stop.");
    }
}
```

**Kịch bản xảy ra khi chạy (đặc biệt trên Server / Mode -server):**
1. Màn hình in ra `"Main thread requested stop."`
2. Nhưng chương trình... chạy vô tận, không bao giờ in ra `"Worker stopped"`, không bao giờ tắt.

**Phân tích nguyên nhân (JIT Compiler Reordering & Visibility):**
Khi luồng Background chạy lâu, JIT Compiler C2 nhúng tay vào. Nó thấy biến `stopRequested` trong vòng lặp `while` không hề bị thay đổi bởi bản thân luồng Background. Dưới góc nhìn Single-thread (Đơn luồng) của JIT, việc chạy xuống RAM đọc biến này hàng triệu lần mỗi giây là NGU NGỐC.
Nó tự ý tối ưu mã (Hoist) thành dạng:
```java
if (!stopRequested) { // Đọc 1 lần duy nhất ném vào Register
    while (true) {
        i++;
    }
}
```
Main thread gán `stopRequested = true;` ở Main Memory (RAM). Luồng Background đang chạy say sưa bằng dữ liệu Cache trên thanh ghi Register, KHÔNG BAO GIỜ NHÌN THẤY giá trị mới. Lỗi Tàng Hình!

**Giải pháp JMM:**
Sửa thành: `private static volatile boolean stopRequested = false;`
Từ khóa `volatile` kích hoạt Rào cản (Memory Barrier). JIT Compiler bị cấm tối ưu biến này. CPU bắt buộc phải xả Cache, mỗi lần lặp vòng `while` đều phải chạy ra L3 Cache/RAM để đọc trạng thái mới nhất. Bug được fix!

---

## 7. Phần Internal
- **OpenJDK Source:** Bên trong JIT Compiler C2 (file `src/hotspot/share/opto/compile.cpp`), có một bộ phân tích đồ thị ngầm (Implicit graph analyzer) quét qua các node `Load`/`Store`. Nếu gặp Node có chứa Flag `Volatile`, nó chặn đứng các nỗ lực tối ưu "Loop Hoisting" hay "Dead Store Elimination".

---

## 8. Sơ đồ ASCII Architecture (Mô hình Trừu tượng JMM)

```text
    [ Luồng A (Thread A) ]                     [ Luồng B (Thread B) ]
             |                                          |
    +--------v----------+                      +--------v----------+
    | Working Memory A  |                      | Working Memory B  |
    | (CPU 1 L1 Cache / |                      | (CPU 2 L1 Cache / |
    |  Registers)       |                      |  Registers)       |
    |                   |                      |                   |
    | Biến X = 0        |                      | Biến X = 0        |
    +--------+----------+                      +--------+----------+
             |                                          |
(1. Đọc RAM) v (3. Ghi Xuống - Xả Cache)  (4. Cache B)  v (2. Đọc RAM)
             |   (NẾU LÀ VOLATILE)         bị Invalid   |
             |                                          |
    +--------+------------------------------------------+----------+
    |            Main Memory (RAM Dùng Chung - Shared)             |
    |                                                              |
    |                     Biến X = 1 (Bản gốc)                     |
    +--------------------------------------------------------------+
```

*(Đây là lý luận tại sao CẦN `volatile` để đồng bộ đường số 3 và số 4. Nếu không có `volatile`, bước 3 nằm im trên Working Memory A mãi mãi).*

---

## 9. Phân tích JMM và Lệnh Đảo lộn (Reordering)

Ví dụ đoạn mã:
```java
int a = 1; // Lệnh 1
int b = 2; // Lệnh 2
```
Compiler hoặc CPU có quyền đảo chạy lệnh 2 trước lệnh 1, vì `a` và `b` không có quan hệ dữ liệu (Data Dependency).
Nhưng:
```java
int a = 1; // Lệnh 1
int b = a + 1; // Lệnh 2
```
JMM bảo vệ tính toàn vẹn luồng đơn (As-if-serial Semantics). Lệnh 2 có Data Dependency với lệnh 1. Cấm tuyệt đối đảo lộn (Vì đảo lộn thì kết quả sẽ sai ngay trong 1 luồng).

*Vấn đề là Data Dependency chỉ quan tâm nội bộ 1 luồng. Nó mù mịt với Data Dependency Xuyên Luồng.*

---

## 10. JVM Internals (Phân tách Xuyên Luồng - Memory Barriers)
Bốn rào cản cốt lõi của JMM:
- **LoadLoad Barriers:** Đảm bảo luồng đọc lệnh 1 xong mới được đọc lệnh 2.
- **StoreStore Barriers:** Đảm bảo lệnh Ghi 1 được xả về RAM, xong mới tới lệnh Ghi 2.
- **LoadStore Barriers:** Đảm bảo lệnh Đọc xong mới được Ghi lệnh tiếp theo.
- **StoreLoad Barriers:** Rào chắn tối thượng, nặng nề nhất. Ngăn chặn lệnh Ghi 1 bị đảo với Đọc 2. (Từ khóa `volatile` chèn rào cản StoreLoad này đằng sau mỗi phép ghi, ép CPU phải đồng bộ hoàn toàn bộ nhớ - Full Memory Fence).

---

## 11. Garbage Collection (SafePoint và JMM)
JVM cần tạm dừng mọi luồng (Stop The World - STW) để làm GC. Tuy nhiên, nó không thể rút điện cái phụp để bắt Thread dừng ngay giữa chừng vì có thể lệnh máy đang chạy dở dang (ví dụ ghi 32 bit trong 64 bit). JMM quy định các Điểm An Toàn (SafePoints). Các luồng Java thỉnh thoảng (tại vòng lặp hoặc sau khi gọi hàm) sẽ ngó xem có cờ "Stop" của GC không. Nếu có, nó tự động neo bộ nhớ an toàn và đầu hàng (Yield). GC an tâm thu gom mà không sợ JMM bị hỏng trạng thái.

---

## 12. Concurrency Analysis (Sự kì diệu của Happens-Before)
Quy tắc **Bắc Cầu (Transitivity)** trong Happens-Before:
Nếu A Happens-Before B.
Và B Happens-Before C.
Thì A chắc chắn Happens-Before C.

Ứng dụng thực tế: Đẩy dữ liệu an toàn.
```java
// Thread 1
map.put("key", "data");    // (A)
volatile boolean ready = true; // (B) - Ghi Volatile

// Thread 2
if (ready) {               // (C) - Đọc Volatile
    String d = map.get("key"); // (D)
}
```
Phân tích Toán học JMM:
- (A) Happens-Before (B) [Program Order Rule].
- (B) Happens-Before (C) [Volatile Variable Rule: Ghi Happens-Before Đọc].
- (C) Happens-Before (D) [Program Order Rule].
=> Hệ quả bắc cầu: (A) Happens-Before (D).
=> Tuyên bố JMM: Khi Thread 2 qua được chốt (C) và vào (D), CÓ TRỜI CŨNG ĐẢM BẢO RẰNG Thread 2 SẼ ĐỌC ĐƯỢC CHÍNH XÁC "data" từ Map, mặc dù bản thân đối tượng Map không hề `volatile` hay `synchronized`.
*(Đó là sức mạnh toán học và tư duy của JMM. Bạn dùng 1 biến volatile làm lính canh gác cho một vùng dữ liệu khổng lồ đằng sau).*

---

## 13. Edge Cases (Word Tearing - Rách từ 64-bit)
Trong đặc tả JMM Java, phép Gán và Đọc với các kiểu dữ liệu 32-bit (`int`, `float`, tham chiếu object) là nguyên tử (Atomic).
NHƯNG, với dữ liệu 64-bit (`long`, `double`), JVM 32-bit có quyền thực hiện phép gán bằng 2 lệnh thao tác 32-bit cắt đôi. Hậu quả: Thread A đang gán dở 32-bit đầu, Thread B chui vào đọc, sinh ra một con số ghép nối rác rưởi (Word Tearing).
Giải pháp: Ở máy 32-bit (hoặc cấu hình lạ), phải thêm từ khóa `volatile` trước biến `long` và `double` để ép JMM đảm bảo tính Atomic 64-bit.

---

## 14. Best Practices
Nếu viết code liên quan đến số đếm, thống kê (metric counters), đừng dùng `synchronized` quá đắt đỏ, hãy dùng biến `LongAdder` (Java 8+). Nó là cực phẩm của Doug Lea, chia nhỏ (Striped) biến đếm ra nhiều biến Cell phụ dựa trên luồng đang gọi để triệt tiêu sự tranh chấp Lock ở cấp độ phần cứng (False Sharing).

---

## 15. Anti-patterns
Cố viết cấu trúc dữ liệu Lock-Free bằng cách nhét `volatile` vô tội vạ khắp nơi. Bạn sẽ không bao giờ thông minh hơn các chuyên gia viết thư viện JUC (`java.util.concurrent`). Nếu cần Concurrent Map, hãy xài `ConcurrentHashMap`, tuyệt đối không tự viết thuật toán đồng bộ cây băm. Sự lạm dụng Volatile làm hỏng CPU Cache và Code chạy chậm như rùa.

---

## 16. Interview Questions

### Junior
- **Câu hỏi:** Khác biệt cốt lõi nhất giữa `volatile` và `synchronized` là gì?
- **Mục tiêu:** Phân biệt 2 khái niệm lớn nhất của Multi-threading.
- **Đáp án:** `volatile` nhẹ hơn, chỉ đảm bảo tính Hiển Thị (Visibility) và cấm Đảo lệnh (Reordering), KHÔNG đảm bảo tính nguyên tử (Atomicity) cho thao tác phức hợp (VD `i++`). Trái lại, khối `synchronized` mạnh hơn, đảm bảo CẢ BA: Visibility, Reordering và Atomicity (Chỉ 1 luồng được vào), nhưng đắt đỏ hơn vì phải xin khóa của OS (Context Switch).

### Middle
- **Câu hỏi:** Giải thích hiện tượng Instruction Reordering (Đảo lệnh) do Compiler hoặc CPU gây ra. Tại sao nó lại làm hỏng Singletons bằng phương pháp Double Checked Locking (DCL)?
- **Mục tiêu:** Nắm được căn bệnh ung thư của OOP xưa.
- **Đáp án:** Khởi tạo Object gồm 3 bước: 1) Cấp RAM trống, 2) Gọi Constructor nhét dữ liệu vào, 3) Gán con trỏ vào biến. JIT/CPU có quyền đảo bước 2 và 3 (thành 1 -> 3 -> 2).
Trong DCL, luồng A chạy bước 1, rồi 3 (biến `instance != null`). Lúc này luồng A bị CPU switch. Luồng B vào hàm, thấy `instance != null` liền lấy về xài, trong khi bước 2 chưa chạy (dữ liệu trong Object trống rỗng). Luồng B gọi `instance.doSomething()` -> Văng NullPointerException. Fix bằng cách thêm `volatile` vào biến `instance`.

### Senior
- **Câu hỏi:** Trong gói JUC, Class `AtomicInteger` sử dụng tính năng CAS (Compare-And-Swap) dưới nền. Giải thích tại sao CAS hoạt động hiệu quả hơn `synchronized` khi tranh chấp thấp (Low Contention), nhưng lại thảm họa khi tranh chấp cao (High Contention)?
- **Mục tiêu:** Hiểu cơ chế Lock-Free phần cứng.
- **Đáp án:** CAS là vòng lặp vô tận chọc xuống lệnh hợp ngữ CPU (`cmpxchg`) yêu cầu kiểm tra vùng nhớ xem đúng giá trị kỳ vọng không thì mới ghi đè. Ở tranh chấp thấp, các thread đổi giá trị cái một và đi qua cực nhanh (không tốn Context Switch của OS). Ở tranh chấp cực cao (1000 threads gõ vào), 999 thread sẽ hụt, nó nằm trong vòng lặp `while` xoay đi xoay lại nướng CPU lên 100% (gọi là CPU Spin/Thrashing).

### Architect
- **Câu hỏi:** Tại sao khái niệm "False Sharing" (Chia sẻ giả) trên CPU Cache Line lại là kẻ thù số 1 của hiệu năng hệ thống HFT (Giao dịch cao tần) code bằng Java? Cách khắc phục?
- **Đáp án:** JMM không tránh được đặc tính vật lý của CPU. CPU Cache (L1) kéo dữ liệu từ RAM lên theo từng dòng (Cache Line), mỗi dòng 64 bytes. Nếu lập trình viên thiết kế một mảng 2 biến `volatile long a` và `volatile long b` nằm cạnh nhau (mỗi cái 8 bytes), chúng sẽ lọt thỏm vào chung 1 Cache Line. 
Luồng 1 ghi biến `a`, theo MESI Protocol, toàn bộ Cache Line 64 byte đó bị đánh dấu Invalid. Luồng 2 đang cần đọc biến `b` (dù không liên quan gì `a`) ở Core CPU khác cũng bị ép phải vứt Cache đi và kéo lại từ RAM (Cache Miss). Hệ thống lag khủng khiếp dù 2 luồng thao tác 2 biến khác nhau.
Cách fix: Chèn các biến rác (Padding) giữa `a` và `b` để đẩy chúng xa nhau ra khỏi khoảng cách 64 bytes, hoặc dùng `@Contended` Annotation (Java 8). Đạt peak performance cực đỉnh.

---

## 17. Exercises (Bài tập)

**Cơ bản:**
1. Viết mã tái hiện lỗi Tàng Hình (Visibility bug) như mục số 6 trong bài.
2. Thêm `volatile` và xác nhận bug biến mất.

**Trung bình:**
1. Viết một bộ đếm `counter` dùng chung cho 10 Thread, mỗi Thread vòng lặp chạy phép `counter++` 100,000 lần.
2. Cho in kết quả cuối cùng. In ra nhiều lần, quan sát số lượng bị hụt đi (VD: Không bao giờ đủ 1,000,000). Giải thích tại sao (Data Race).
3. Đổi biến thành `AtomicInteger`, lặp lại và thu kết quả chuẩn xác 1,000,000.

**Nâng cao:**
1. Viết hàm tạo Singleton áp dụng mẫu Double-Checked Locking (DCL) chính xác với từ khóa `volatile`.
2. Dùng công cụ JITWatch để xem mã Assembly sinh ra và tìm dòng lệnh `lock addl` (Chính là rào cản StoreLoad Barrier do `volatile` sinh ra ở kiến trúc x86).

---

## 18. Challenge Project
**Dự án:** RingBuffer Không Khóa (Lock-Free Bounded Queue).
Viết một cấu trúc hàng đợi (Queue) vòng tròn (RingBuffer) dành riêng cho 1 Producer (Người sản xuất) và 1 Consumer (Người tiêu thụ). Tuyệt đối không được dùng chữ `synchronized`, `Lock`, hoặc `AtomicInteger`. 
Chỉ được dùng mảng `Object[]` và 2 con trỏ `int head, tail` có đánh dấu `volatile`.
Nghiên cứu nguyên lý Happens-Before để lập trình. Đo tốc độ chèn và rút của nó so với `ArrayBlockingQueue` chuẩn của Java. Hệ thống của bạn chắc chắn sẽ nhanh gấp hàng chục lần vì zero-lock.
*(Dự án này là trái tim của framework tài chính LMAX Disruptor lừng danh).*

---

## 19. FAQ
- **Tôi có thể dùng biến `ThreadLocal` thay cho JMM đồng bộ không?**
  - Khác biệt hoàn toàn mục đích. Cần dùng chung dữ liệu (Share Data) thì phải có JMM đồng bộ. Nếu dữ liệu của thằng nào thằng nấy xài (Thread Confinement) thì dùng `ThreadLocal`, nó loại bỏ hoàn toàn cái bóng của JMM vì không có Data Race.
- **Tại sao Java lại sinh ra class `AtomicReference` trong khi tôi đã có biến `volatile Object`?**
  - Biến `volatile Object` chỉ đảm bảo mọi Thread thấy bạn trỏ tới Object mới nhất. Nhưng thao tác "Nếu đang trỏ Object A thì mới đổi thành Object B" thì không nguyên tử (Atomic). `AtomicReference.compareAndSet()` dùng hardware CAS ép sự so sánh và thay đổi đó thành một nhát chém duy nhất (Atomicity).

---

## 20. Bảng so sánh Cơ chế Đồng bộ

| Tiêu chí | Cờ `volatile` | Từ khóa `synchronized` | Biến `Atomic*` (CAS) |
| :--- | :--- | :--- | :--- |
| **Bảo đảm Hiển Thị (Visibility)** | CÓ (Luôn tươi mới) | CÓ (Lúc Unlock -> Lock) | CÓ (Bản chất xài volatile) |
| **Bảo đảm Trật tự (Ordering)**| CÓ (Cắm rào cản) | CÓ (Bảo vệ khối block) | CÓ |
| **Bảo đảm Nguyên tử (Atomicity)** | KHÔNG | CÓ | CÓ (Cấp độ phần cứng) |
| **Độ trễ (Latency Context Switch)**| Zero | Khá Cao (Nếu tranh chấp) | Cực Thấp (Tốc độ CPU) |
| **Bài toán áp dụng** | Biến cờ (Flag State) | Bảo vệ cấu trúc phức tạp| Đếm số, gán đổi con trỏ |

---

## 21. Sơ đồ ASCII Architecture (Double-Checked Locking Chuẩn)

```text
    // Quy trình DCL đúng với Happens-Before (Lý luận Toán học JMM)

    private static volatile Singleton instance; // (1) CHÚ Ý

    public static Singleton getInstance() {
        if (instance == null) {                 // (2)
            synchronized (Singleton.class) {    // (3)
                if (instance == null) {         // (4)
                    instance = new Singleton(); // (5) 
                }
            }
        }
        return instance;
    }
```
**Phân tích Lỗi Nếu THIẾU Volatile ở (1):**
- Bước 5 gồm: (5.1) Cấp phát RAM -> (5.2) Gọi Constructor -> (5.3) Gán vô biến `instance`.
- CPU đảo: (5.1) -> (5.3) -> (5.2).
- Luồng B tới dòng (2), thấy `instance != null` (do 5.3 đã chạy), trả về một vỏ Object chưa chạy Constructor. Chết chương trình!
- Có Volatile ở (1): Sinh ra Barrier cấm CPU mang (5.3) lên chạy trước (5.2). Bug bị bóp chết từ trong nôi.

---

## 22. Kiến thức liên kết

### Kiến thức tiên quyết
- Chương `07-JVM-Architecture.md`: Đã hiểu khác biệt giữa Cấu trúc Vật lý và Logical.
- Kiến thức CPU căn bản: Cache L1/L2/L3, Registers.

### Kiến thức đã sử dụng
- Compiler Optimization, C2 JIT, JMM, Hardware Cache Coherence.

### Kiến thức sẽ học tiếp
- `10-Development-Environment.md` và sau đó nhảy sang Phần Concurrency nâng cao (`Phần 10 - Concurrency & Multithreading`) nơi 100% tài liệu liên đới về JMM sẽ tái ngộ bạn.

### Liên hệ với Java Multithreading Frameworks
Mọi ExecutorService, Future, BlockingQueue đều xoay quanh JMM. Khi bạn nhét 1 Runnable vào Queue (Thread A), và Thread Pool (Thread B) lôi ra chạy. Sự bàn giao biến từ Thread A cho Thread B được JUC ngầm định áp dụng luật Happens-Before bằng phép nhả/lấy lock nội bộ bên trong Queue. Lập trình viên đứng ngoài cứ thấy nó chạy mà không cần hiểu toán học JMM.

### Liên hệ với Kafka Client
Kafka Java Producer batch dữ liệu từ nhiều luồng gọi `send()`. Nền tảng luồng của Kafka dùng cấu trúc Lock-Free Concurrent để trộn message cực nhanh vào bộ đệm RAM mà không phải cản trở (Block) các luồng đẩy data.

---

## 23. Evolution
Nửa đầu thế kỷ 21, định nghĩa đa luồng bị thả nổi và là cơn ác mộng của C++. Việc Java (2004) đi tiên phong ra mắt chuẩn JSR-133 đã dạy cho thế giới cách xây dựng toán học Formal Memory Model. C++11 phải cúi đầu học tập bộ quy tắc C++ Memory Model rất giống cách Java tiếp cận. JMM là bản tuyên ngôn hiến pháp độc lập của ngôn ngữ bậc cao thoát khỏi sự xáo trộn của tầng silicon phần cứng.

## 24. Source Code Walkthrough
Bên trong `java.util.concurrent.atomic.AtomicInteger`. Mở hàm `getAndIncrement()`.
Bạn sẽ thấy nó gọi cái biến thần thánh `U.getAndAddInt(this, VALUE, 1)`. Biến `U` chính là `sun.misc.Unsafe`. Lớp Unsafe là cửa hậu (backdoor) chọc thẳng mã native C++ của JVM. Nó sử dụng lệnh phần cứng vòng lặp Compare-And-Swap. Đọc mã nguồn này mang lại cảm giác giác ngộ vì bạn chạm tới đáy của Java ở tầng CPU.

## 25. Hands-on Lab
- **Lab Jcstress (Đo lường sự tàn khốc của phần cứng):**
  1. Tải tool `jcstress` của OpenJDK. Đây là dự án cực xịn để bắt lỗi Data Race (Hàng ngàn nhà nghiên cứu JVM dùng nó).
  2. Viết Test case có Reordering trong `jcstress`.
  3. Bật lệnh chạy, công cụ này sẽ vắt kiệt máy tính của bạn (Spike 100% CPU tất cả các lõi L1/L2 Cache), tạo ra các cuộc cạnh tranh (Contention) khủng khiếp. Cuối cùng nó in ra Report cho bạn thấy: Đoạn code của bạn đã bị CPU Intel đảo luồng sinh ra sai số 1500 lần trên 5 triệu lần chạy thử. Bạn sẽ không bao giờ dám code đa luồng bừa bãi nữa.

## 26. Enterprise Case Study
**Thiết kế Disruptor ở sàn giao dịch LMAX Exchange:**
Hệ thống sàn chứng khoán LMAX cần xử lý 6 triệu đơn hàng/giây trên một Thread duy nhất (để cấm Data Race mà vẫn nhanh). Nhưng một Thread đó vẫn phải giao tiếp với luồng Ghi Nhật Ký (Journaling) và Mạng (Network). Thay vì dùng Java `BlockingQueue` cực kỳ chậm, tác giả Martin Thompson đã viết ra LMAX Disruptor. Ông khéo léo dùng **JMM Cache Line Padding** (Nhét các biến vô dụng long p1, p2, p3 vào để lấp đầy Cache Line), ngăn chặn **False Sharing**. Tốc độ truy xuất giữa các Core của Disruptor nhanh đến mức tiệm cận độ trễ vật lý của ánh sáng truyền giữa silicon của 2 lõi CPU. Đây là đỉnh cao nhất của kỹ nghệ Java Concurrency Performance tính đến thời điểm hiện tại.

## 27. Knowledge Graph
*(Cây kỹ năng)*
`Hardware CPU & OS`
  --> **`08-Java Memory Model`**
     --> `Visibility & Ordering (Happens-Before)`
     --> `Volatile & CPU Memory Fences`
     --> `Lock-Free Programming (CAS)`

===== HẾT FILE 08 =====
