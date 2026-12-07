```yaml
Difficulty: Basic
Prerequisites:
  - Operating System Basics (OS)
  - 163-Concurrency-Introduction
Estimated Reading Time: 35 min
Estimated Practice Time: 15 min
Interview Frequency: High
Production Importance: High (Giúp hiểu mức tiêu thụ RAM của server và thiết kế kiến trúc ứng dụng)
Java Version:
  - General Concept (OS Process & Platform Thread 1:1)
  - Java 21+ (JEP 444 - Virtual Threads M:N)
```

# 164 - Tiến trình và luồng (Process vs Thread)

## 1. Learning Objective (Mục tiêu học tập)

Trước khi khởi tạo hàng trăm hoặc hàng nghìn luồng trong Java, lập trình viên cần hiểu rõ vị trí và chi phí tài nguyên của chúng ở cấp độ hệ điều hành (OS) và máy ảo Java (JVM).

Sau khi hoàn thành bài học này, bạn sẽ nắm vững:
- Sự khác biệt về bộ nhớ và lập lịch CPU giữa **Tiến trình (Process)** và **Luồng (Thread)**.
- Ranh giới giữa vùng nhớ dùng chung (Shared Memory) và vùng nhớ riêng tư của từng luồng (Thread-private Memory) trong JVM.
- Lý do **Process Context Switch** tốn kém hơn nhiều so với **Thread Context Switch**.
- Sự khác biệt giữa **Platform Thread (1:1)** và **Virtual Thread (M:N, Java 21+ JEP 444)**, đặc biệt về cách quản lý bộ nhớ stack.

---

## 2. Core Concepts (Khái niệm cốt lõi)

### 2.1. Process (Tiến trình) là gì?

**Process** là một thực thể đang chạy của một chương trình máy tính, được hệ điều hành cấp phát môi trường thực thi độc lập.

- **Ví dụ:**
  - Khi mở trình duyệt Chrome, hệ điều hành khởi tạo một (hoặc nhiều) process của Chrome.
  - Khi chạy lệnh `java -jar app.jar`, hệ điều hành khởi tạo một process JVM riêng biệt.

**Đặc điểm cốt lõi của Process:**
- **Cô lập bộ nhớ (Isolation):** Hệ điều hành cấp cho mỗi process một không gian địa chỉ ảo (virtual address space) riêng biệt. Process này không thể tự ý đọc hoặc ghi trực tiếp vào vùng nhớ của process khác. Điều này giúp bảo vệ dữ liệu và cô lập sự cố: nếu một process gặp lỗi nghiêm trọng và dừng đột ngột, các process khác vẫn hoạt động bình thường.
- **Chi phí khởi tạo lớn (Heavyweight):** Để tạo một process mới, OS phải thiết lập bảng trang nhớ (page table), mã định danh tiến trình (PID), bảng file descriptor, biến môi trường và cấp phát tài nguyên hệ thống. Do đó, việc tạo và hủy process chậm hơn nhiều so với thread.

### 2.2. Thread (Luồng) là gì?

**Thread** là đơn vị thực thi nhỏ nhất nằm bên trong một process. Một process có thể chứa một luồng chính (`main`) hoặc rất nhiều luồng chạy đồng thời (ví dụ trong JVM có luồng xử lý request, luồng Garbage Collector, luồng JIT compiler).

**Đặc điểm cốt lõi của Thread:**
- **Chia sẻ không gian bộ nhớ (Shared Address Space):** Các thread trong cùng một process dùng chung phần lớn tài nguyên của process đó, bao gồm Java Heap, vùng nhớ code/static và các file descriptor đang mở. Nhờ vậy, hai thread có thể trao đổi dữ liệu trực tiếp qua tham chiếu đối tượng với độ trễ cực thấp mà không cần cơ chế giao tiếp liên tiến trình (IPC).
- **Rủi ro đi kèm khi dùng chung:** Vì cùng đọc/ghi vào một vùng Heap, các thread dễ phát sinh lỗi **Race Condition** nếu thiếu đồng bộ. Ngoài ra, phạm vi ảnh hưởng (blast radius) của lỗi nằm trong cùng một process: một lỗi nghiêm trọng ở mức tiến trình (như cạn kiệt bộ nhớ `OutOfMemoryError` không xử lý được hoặc lỗi ở thư viện native JNI/FFM gây segfault) có thể làm sập toàn bộ JVM process và toàn bộ các thread bên trong.
- **Chi phí tạo nhẹ hơn Process:** Tạo một thread nhanh hơn đáng kể so với tạo một process vì không cần cấp phát lại toàn bộ không gian địa chỉ ảo hay sao chép bảng tài nguyên của process.

---

## 3. Internal Mechanism (Cơ chế ánh xạ luồng trong Java)

Trong Java hiện đại (từ Java 21 LTS trở đi), tồn tại hai cơ chế ánh xạ luồng quan trọng cần phân biệt rõ:

### 3.1. Platform Thread — Mô hình 1:1 (One-to-One)
Trong HotSpot JVM truyền thống, khi gọi `new Thread(...).start()` hoặc `Thread.ofPlatform().start(...)`, JVM thực hiện system call xuống nhân hệ điều hành (`pthread_create` trên Linux/macOS hoặc `CreateThread` trên Windows) để tạo ra một **OS Kernel Thread** tương ứng.
- Mọi việc lập lịch, tạm dừng khi chờ I/O, đánh thức và chuyển đổi ngữ cảnh trên CPU đều do **OS Scheduler** điều khiển.
- Vì mỗi Java platform thread giữ chặt một OS thread, số lượng platform thread bị giới hạn bởi bộ nhớ stack và khả năng điều phối của OS.

### 3.2. Virtual Thread (Java 21+, JEP 444) — Mô hình M:N
Khi gọi `Thread.ofVirtual().start(...)`, JVM sử dụng mô hình **M:N** (nhiều virtual thread được ghép kênh lên một số ít platform thread gọi là *carrier threads*, mặc định thuộc một `ForkJoinPool` của JVM).
- JVM **không** thực hiện system call tạo OS thread mới cho mỗi virtual thread.
- Khi virtual thread thực hiện thao tác chặn (blocking I/O như đọc socket, chờ response HTTP/DB qua các API chuẩn của JDK), JVM tự động **tháo (unmount)** trạng thái thực thi của nó ra khỏi carrier thread và lưu tạm trên Java Heap, giải phóng carrier thread để chạy ngay một virtual thread khác. Nhờ vậy, thao tác chờ I/O không làm lãng phí OS thread.

---

## 4. Memory Analysis (Phân bổ bộ nhớ giữa Process và Thread)

Bên trong một JVM process, các vùng nhớ được phân chia rạch ròi giữa phần **dùng chung** và phần **riêng của từng luồng**:

### 4.1. Vùng nhớ dùng chung của Process (Shared across Threads)
- **Java Heap:** Lưu trữ toàn bộ các đối tượng được cấp phát (`new User()`, `new ArrayList<>()`, mảng...). Nếu Thread A tạo đối tượng và đưa tham chiếu vào một cấu trúc dùng chung, Thread B có thể truy cập cùng đối tượng đó trên Heap. Đây là nguồn gốc chính của các bài toán đồng bộ dữ liệu.
- **Metaspace, Code Cache & Static Variables:** Chứa metadata của class, mã bytecode/mã máy được JIT biên dịch, và các biến `static`. Vì biến `static` thuộc về class (dùng chung trong classloader/process), mọi thread truy cập biến `static` có thể thay đổi đều cần cơ chế đồng bộ an toàn.
- **File Descriptors & Sockets:** Danh sách các tệp tin và kết nối mạng đang mở thuộc về cấp độ process.

### 4.2. Vùng nhớ riêng của từng Thread (Thread-Private)
- **Thread Stack (Ngăn xếp):** Lưu trữ các stack frame tương ứng với chuỗi lời gọi hàm đang thực thi, bao gồm biến cục bộ (local variables), tham số hàm và địa chỉ trả về. Luồng này không thể trực tiếp đọc biến cục bộ trên stack của luồng khác. *(Lưu ý: Biến cục bộ kiểu nguyên thủy luôn an toàn đa luồng; với biến cục bộ kiểu tham chiếu, bản thân con trỏ nằm riêng trên stack, nhưng nếu đối tượng nó trỏ tới trên Heap bị chia sẻ giữa nhiều luồng thì đối tượng đó vẫn có thể xảy ra race condition).*
  - **Với Platform Thread:** OS mặc định **đặt trước (reserve) ~1 MB không gian địa chỉ ảo** cho mỗi thread stack (tùy hệ điều hành và cờ `-Xss`, phổ biến 1 MB trên Linux/Windows x64). Các trang RAM vật lý (RSS) được **commit lười theo nhu cầu khi chạm tới (lazy commit / demand paging)** khi stack mở rộng, nhưng nếu tạo hàng nghìn platform thread có stack sâu hoặc cộng thêm cấu trúc OS kernel, tổng RAM tiêu thụ vẫn rất lớn.
  - **Với Virtual Thread (Java 21+):** Không chiếm vùng stack OS ~1 MB; thay vào đó các **stack chunks** được lưu trữ linh hoạt trên **Java Heap** (khởi đầu chỉ từ vài trăm byte đến vài KB và co giãn tự động theo độ sâu ngăn xếp).
- **Program Counter (PC Register):** Lưu vị trí lệnh bytecode đang thực thi của riêng luồng đó (hoặc chưa xác định nếu đang thực thi native method).

---

## 5. Performance Analysis (Chi phí chuyển đổi ngữ cảnh - Context Switch)

Giả sử một lõi CPU cần chuyển luân phiên giữa hai tác vụ:

### 5.1. Thread Context Switch (Chuyển đổi giữa hai Platform Thread cùng Process)
Khi CPU dừng `Thread A` để chạy `Thread B` trong cùng một process Chrome hoặc cùng một JVM:
- Hệ điều hành chỉ cần lưu lại các thanh ghi CPU (registers), stack pointer và program counter của `Thread A`, sau đó nạp lại các thanh ghi của `Thread B`.
- Do cả hai luồng nằm trong **cùng một không gian địa chỉ ảo (cùng bảng trang nhớ Page Table)**, bộ đệm ánh xạ địa chỉ ảo sang vật lý **TLB (Translation Lookaside Buffer)** không bị vô hiệu hóa toàn bộ. Chi phí này thường nằm ở mức vài micro-giây (tuy nhiên vẫn có thể gây giảm hit rate ở L1/L2 cache nếu hai luồng làm việc trên tập dữ liệu khác nhau).
- *(Với **Virtual Thread**, việc chuyển đổi unmount/mount diễn ra hoàn toàn ở tầng user-space trong JVM, tránh được hoàn toàn system call và kernel context switch).*

### 5.2. Process Context Switch (Chuyển đổi giữa hai Process khác nhau)
Khi CPU dừng `Thread B` (của process Chrome) để chuyển sang `Thread C` (của process JVM khác):
- Ngoài việc lưu/nạp thanh ghi và trạng thái kernel, OS bắt buộc phải **chuyển đổi bảng trang nhớ ảo (Page Table / thanh ghi CR3 trên x86)** sang không gian địa chỉ của process mới.
- Thao tác này khiến bộ đệm **TLB bị xóa/vô hiệu hóa (TLB flush)** (trừ phần được giảm thiểu bởi cơ chế gắn thẻ phần cứng như PCID/ASID trên CPU hiện đại) và làm tập dữ liệu trong L1/L2 cache của process cũ trở nên vô ích, khiến process mới phải chịu nhiều cache miss và TLB miss khi mới quay lại chạy. Vì vậy, Process Context Switch đắt đỏ hơn đáng kể so với Thread Context Switch.

---

## 6. Comparison Table (Bảng so sánh tổng hợp)

| Tiêu chí | Process (Tiến trình) | Platform Thread (1:1) | Virtual Thread (Java 21+, M:N) |
| :--- | :--- | :--- | :--- |
| **Định nghĩa** | Thực thể chương trình độc lập trên OS | Đơn vị thực thi trong process, gắn 1:1 với OS thread | Luồng nhẹ do JVM quản lý, chạy trên carrier platform threads |
| **Không gian bộ nhớ** | Địa chỉ ảo cô lập hoàn toàn giữa các process | Dùng chung Heap/Metaspace của process; stack riêng | Dùng chung Heap/Metaspace; stack chunks lưu trên Java Heap |
| **Bộ nhớ Stack** | Không gian nhớ riêng của cả tiến trình | OS reserve mặc định ~1 MB virtual stack (lazy-commit theo trang) | Khởi tạo vài trăm byte – vài KB trên Heap, co giãn động |
| **Chi phí khởi tạo & giới hạn** | Rất nặng; giới hạn bởi RAM/PID của OS | Trung bình; thường giới hạn vài nghìn thread hoạt động | Rất nhẹ; có thể chạy hàng trăm nghìn – hàng triệu thread I/O-bound |
| **Cô lập sự cố (Fault Isolation)** | Cao (1 process crash không làm sập process khác) | Thấp (cùng blast radius trong 1 process JVM) | Thấp (cùng blast radius trong 1 process JVM) |
| **Giao tiếp dữ liệu** | Qua IPC (Socket, Pipe, HTTP/gRPC, Shared Memory) | Trực tiếp qua biến/đối tượng trên Heap (cần đồng bộ) | Trực tiếp qua biến/đối tượng trên Heap (cần đồng bộ) |
| **Chi phí Context Switch** | Cao (đổi Page Table, ảnh hưởng TLB và CPU cache) | Trung bình (giữ nguyên Page Table, tốn kernel switch) | Rất thấp (JVM unmount/mount ở user-space cho tác vụ I/O) |

---

## 7. Best Practices & Architecture Evolution (Tiến hóa kiến trúc hệ thống)

Sự cân bằng giữa **tính cô lập của Process** và **hiệu năng chia sẻ của Thread** phản ánh trực tiếp qua lịch sử phát triển kiến trúc backend:

1. **Mô hình Process-per-request (CGI / Apache prefork thời kỳ đầu):** Mỗi request tạo hoặc gán cho một process riêng. Ưu điểm là cô lập lỗi rất tốt, nhưng tiêu tốn quá nhiều RAM và chi phí tạo process nên không đáp ứng được hàng nghìn kết nối đồng thời.
2. **Mô hình Thread-per-request với Platform Thread (Tomcat / Spring MVC truyền thống):** Dùng một JVM process chứa Thread Pool (ví dụ 200 platform thread). Các thread dùng chung Heap giúp xử lý nhanh, nhưng khi hệ thống có hàng chục nghìn kết nối chờ I/O cùng lúc, việc mỗi kết nối giữ một OS thread dễ gây nghẽn ở giới hạn thread pool. Đồng thời, vì chạy chung trong 1 JVM process, một sự cố OOM hoặc lỗi tài nguyên nghiêm trọng có thể ảnh hưởng toàn bộ ứng dụng.
3. **Microservices / Containers kết hợp Virtual Threads (Java 21+):**
   - Ở tầng kiến trúc hệ thống, phân tách các miền nghiệp vụ độc lập thành các **Process/Container riêng biệt** (Microservices) giúp đạt được **fault isolation** và mở rộng độc lập theo từng dịch vụ (chấp nhận thêm chi phí giao tiếp mạng/IPC có kiểm soát).
   - Bên trong mỗi JVM service, việc áp dụng **Virtual Threads (JEP 444)** giúp vẫn giữ được mô hình code đồng bộ dễ đọc (thread-per-request) nhưng xử lý hàng chục nghìn đến hàng trăm nghìn kết nối I/O-bound đồng thời với mức tiêu thụ bộ nhớ thấp hơn nhiều so với mô hình platform thread truyền thống.

---

## 8. Interview Questions

**1. [Basic] Giao tiếp giữa 2 thread trong cùng một ứng dụng Java và giao tiếp giữa 2 process độc lập (ví dụ Java service gọi sang database hoặc service khác) khác nhau thế nào về cơ chế và hiệu năng?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về mô hình bộ nhớ dùng chung của thread so với ranh giới cô lập của process (IPC).
- **Giải thích / Trả lời:**
  - Hai **thread trong cùng một JVM process** chia sẻ chung Java Heap, nên có thể trao đổi dữ liệu trực tiếp thông qua tham chiếu đối tượng hoặc cấu trúc dữ liệu đồng thời (như `BlockingQueue`, `ConcurrentHashMap`) chỉ tốn vài nano-giây truy cập bộ nhớ (nhưng bắt buộc phải đồng bộ đúng cách theo JMM).
  - Hai **process độc lập** bị OS cô lập không gian địa chỉ ảo, không thể đọc trực tiếp bộ nhớ của nhau. Chúng buộc phải giao tiếp qua cơ chế **IPC (Inter-Process Communication)** như TCP socket, HTTP/gRPC, pipe hoặc shared memory. Quá trình này đòi hỏi tuần tự hóa dữ liệu (serialization thành JSON/Protobuf/byte stream), chuyển dữ liệu qua kernel network stack và giải tuần tự hóa ở bên nhận, nên độ trễ cao hơn nhiều (từ hàng chục micro-giây đến hàng mili-giây).
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng hai thread trong cùng JVM giao tiếp với nhau bằng socket hoặc không giải thích được vai trò của serialization và OS kernel boundary khi giao tiếp giữa hai process.
- **Điểm cộng (Bonus / How to impress):** Đề cập rằng dù truyền dữ liệu trong cùng process nhanh hơn rất nhiều, lập trình viên vẫn phải tính đến chi phí đồng bộ (lock contention, volatile/CAS, false sharing); còn trong giao tiếp liên tiến trình (IPC), bên cạnh serialization overhead còn có rủi ro lỗi mạng/partial failure đòi hỏi timeout và retry an toàn.

**2. [Basic] Giả sử một hàm API Controller có biến cục bộ `int total = 0;`. Khi 1.000 thread gọi hàm đó cùng lúc, biến `total` có bị Race Condition không? Nếu thay bằng một biến tham chiếu đối tượng thì sao?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng phân biệt vùng nhớ Thread Stack và Shared Heap.
- **Giải thích / Trả lời:**
  - Biến cục bộ nguyên thủy `int total = 0;` **không bao giờ bị Race Condition**. Mỗi thread sở hữu một **Thread Stack** riêng biệt. Khi 1.000 thread gọi cùng một phương thức, JVM tạo ra 1.000 stack frame độc lập, mỗi frame chứa một bản sao `total` riêng. Không thread nào chạm được vào biến `total` trên stack của thread khác.
  - Tuy nhiên, nếu thay bằng biến tham chiếu `User u = userCache.get(id);` thì cần cẩn trọng: **biến con trỏ `u`** nằm riêng trên Thread Stack của từng luồng, nhưng **đối tượng `User` thực sự** nằm trên **Java Heap dùng chung**. Nếu nhiều thread cùng lấy ra tham chiếu trỏ tới cùng một đối tượng `User` trên Heap và thay đổi trạng thái của nó mà không đồng bộ, Race Condition vẫn xảy ra bình thường.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn rằng chỉ cần khai báo biến bên trong phương thức (local variable) thì mọi dữ liệu liên quan đều 100% thread-safe, bỏ qua trường hợp đối tượng được lấy từ shared cache/static field hoặc bị *escape* ra ngoài phương thức.
- **Điểm cộng (Bonus / How to impress):** Liên hệ khái niệm **Thread Confinement** (cô lập hoàn toàn đối tượng vừa `new` bên trong luồng và không để tham chiếu thoát ra ngoài) và **JIT Escape Analysis** (nếu đối tượng không thoát khỏi luồng/phương thức, JIT có thể tối ưu bằng Scalar Replacement hoặc cấp phát không cần đồng bộ).

**3. [Deep] Tại sao Process Context Switch lại tốn kém hơn Thread Context Switch ở cấp độ hệ điều hành và phần cứng CPU? Cơ chế chuyển đổi của Virtual Thread khác gì?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về phần cứng (TLB, CPU cache, Page Table) và mô hình thực thi user-space của Virtual Threads.
- **Giải thích / Trả lời:**
  - Khi chuyển đổi giữa **hai Platform Thread cùng process**, OS chỉ lưu và khôi phục tập thanh ghi CPU, con trỏ ngăn xếp và con trỏ lệnh. Cả hai thread dùng chung không gian địa chỉ ảo nên bảng trang nhớ (**Page Table**) không đổi và bộ đệm ánh xạ địa chỉ **TLB** vẫn giữ nguyên giá trị hợp lệ.
  - Khi chuyển đổi giữa **hai Process khác nhau**, OS phải thay đổi bảng trang nhớ ảo đang hoạt động (ví dụ cập nhật thanh ghi `CR3` trên kiến trúc x86), dẫn đến việc **TLB bị vô hiệu hóa/flush** (hoặc giảm hiệu lực nếu không khớp PCID/ASID) và tập dữ liệu L1/L2 cache hiện tại bị thay thế bởi working set của process mới. Các lần truy cập bộ nhớ đầu tiên sau switch sẽ chịu nhiều TLB miss và cache miss.
  - Còn đối với **Virtual Thread (Java 21+)**, khi gặp tác vụ I/O chặn, việc tháo (unmount) continuation ra khỏi carrier platform thread và gắn virtual thread khác vào diễn ra hoàn toàn ở tầng **user-space trong JVM**, không cần OS kernel chuyển đổi thread (không tốn kernel context switch).
- **Sai lầm hay gặp (Điểm trừ):** Chỉ trả lời chung chung "vì process lớn hơn thread" mà không giải thích được sự khác biệt về **không gian địa chỉ ảo (Page Table) và TLB**, hoặc nói nhầm rằng Thread Context Switch hoàn toàn không có chi phí nào (thực tế vẫn tốn kernel switch và có thể gây L1/L2 cache miss).
- **Điểm cộng (Bonus / How to impress):** Nêu chính xác cơ chế **TLB flush vs ASID/PCID** ở CPU hiện đại, phân biệt *direct cost* (lưu/nạp registers, thực thi kernel scheduler) và *indirect cost* (cache pollution, TLB miss), và giải thích vai trò user-space continuation của Virtual Thread.

**4. [Deep] Khi tạo 10.000 Platform Thread trong Java, bộ nhớ stack hoạt động như thế nào dưới góc độ Virtual Memory và RAM vật lý? Virtual Threads (JEP 444) thay đổi điều này ra sao?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết thực tế về cơ chế cấp phát stack của OS (`reserve` vs `lazy commit`), nguyên nhân gây `OutOfMemoryError`, và kiến trúc của Java 21 Virtual Threads.
- **Giải thích / Trả lời:**
  - Trên HotSpot JVM 64-bit, mỗi Platform Thread mặc định được OS **đặt trước (reserve) ~1 MB không gian địa chỉ ảo** cho thread stack (có thể chỉnh bằng `-Xss`). Nhờ cơ chế **demand paging (lazy commit)** của OS hiện đại, OS chưa cấp phát toàn bộ 1 MB RAM vật lý ngay lúc `start()` mà chỉ cấp phát các trang nhớ (thường 4 KB/trang) khi độ sâu call stack chạm tới. Dù vậy, với 10.000 platform thread, chỉ riêng các trang đã chạm tới, cấu trúc quản lý ở OS kernel và áp lực lên bảng định tuyến của OS scheduler cũng đủ gây quá tải RAM/CPU hoặc lỗi `OutOfMemoryError: unable to create native thread` (hoặc chạm ngưỡng `ulimit`/`pids.max`).
  - **Virtual Threads (Java 21+, JEP 444)** loại bỏ sự phụ thuộc 1:1 vào OS thread và stack ~1 MB cho mỗi tác vụ: stack của virtual thread được lưu thành các **stack chunk objects trên Java Heap**, ban đầu rất nhỏ (vài trăm byte đến vài KB) và tự mở rộng/thu hẹp theo nhu cầu. Nhờ vậy, hàng trăm nghìn virtual thread có thể cùng tồn tại cho bài toán **I/O-bound**.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định cứng nhắc rằng gọi `new Thread().start()` sẽ ngay lập tức chiếm cố định 1 MB RAM vật lý (RSS), hoặc cho rằng dùng Virtual Threads thì có thể tăng tốc bài toán CPU-bound vượt qua giới hạn số lõi CPU.
- **Điểm cộng (Bonus / How to impress):** Trình bày được cách dùng `jcmd <pid> VM.native_memory summary` (Native Memory Tracking - NMT) để đo thực tế vùng `Thread` (phân biệt *reserved* vs *committed* memory), đồng thời nhắc đến lưu ý *pinning* với `synchronized` ở Java 21–23 và cải tiến ở Java 24 (JEP 491).

**5. [System Design] So sánh kiến trúc Monolith (1 JVM process lớn với nhiều thread) và Microservices (nhiều process/container độc lập) dưới góc nhìn "Process vs Thread". Khi nào không nên vội tách thành nhiều Process?**
- **Mục đích của câu hỏi:** Kết nối kiến thức nền tảng OS (Process vs Thread) với quyết định kiến trúc hệ thống thực tế.
- **Giải thích / Trả lời:**
  - **Monolith (1 Process, nhiều Thread):** Mọi module chạy chung trên một JVM process và chia sẻ cùng một Heap. Ưu điểm là gọi hàm giữa các module cực nhanh (in-memory call, không tốn mạng hay serialization), giao dịch ACID đơn giản và vận hành gọn nhẹ. Nhược điểm là thiếu **fault isolation** (một bug gây `OutOfMemoryError` hoặc cạn kiệt connection/thread ở một module có thể làm treo hoặc sập cả hệ thống) và khó scale riêng lẻ từng phân hệ có tải khác nhau.
  - **Microservices (Nhiều Process/Container):** Mỗi service chạy trong một process/container cô lập bộ nhớ ở tầng OS. Nếu dịch vụ báo cáo bị OOM, dịch vụ thanh toán vẫn sống (tăng khả năng chịu lỗi và scale độc lập). Đổi lại, giao tiếp giữa các service phải đi qua mạng/IPC (tăng độ trễ, tốn serialization, phát sinh lỗi mạng, cần cơ chế Saga/Outbox cho nhất quán phân tán, tăng độ phức tạp vận hành).
  - **Khi nào không nên tách nhiều Process:** Khi team nhỏ, ranh giới nghiệp vụ chưa ổn định, hoặc độ trễ gọi nội bộ phải cực thấp; khi đó **Modular Monolith** (tách module chặt chẽ trong code nhưng chạy trong một process) thường là lựa chọn hiệu quả hơn, kết hợp thêm sức khỏe/bulkhead và Virtual Threads (Java 21+) để tối ưu hiệu năng.
- **Sai lầm hay gặp (Điểm trừ):** Tuyệt đối hóa Microservices là luôn tốt hơn Monolith trong mọi hoàn cảnh mà bỏ qua chi phí IPC, distributed transactions, network latency và chi phí RAM cơ sở cho nhiều JVM process.
- **Điểm cộng (Bonus / How to impress):** Phân tích rõ sự đánh đổi giữa **Fault Isolation & Independent Scaling** (lợi thế của multi-process) với **Zero-Serialization Latency & Operational Simplicity** (lợi thế của single-process / Modular Monolith), và biết cách dùng *bulkhead / thread pool isolation* ngay trong một JVM process để giảm blast radius khi chưa cần tách microservice.

---

## 9. Exercises

- **Basic (Kiểm chứng Process ID và Thread ID trong Java):**
  1. Tạo lớp `ProcessVsThreadDemo`. Trong hàm `main`, in ra PID của JVM process hiện tại bằng `ProcessHandle.current().pid()`.
  2. Khởi tạo một Platform Thread (`Thread.ofPlatform().name("worker-platform").start(...)`) và một Virtual Thread (`Thread.ofVirtual().name("worker-virtual").start(...)`). Bên trong mỗi luồng, in ra `ProcessHandle.current().pid()`, `Thread.currentThread().getName()`, `Thread.currentThread().threadId()`, và `Thread.currentThread().isVirtual()`. Quan sát thấy cả ba luồng (`main`, platform, virtual) đều nằm trong cùng một PID nhưng có `threadId()` riêng biệt.
  3. Dùng `ProcessBuilder` khởi chạy một tiến trình hệ thống ngắn (ví dụ `java -version` hoặc một lệnh in PID như `echo` / tiến trình Java con) và in ra `process.pid()` để thấy hệ điều hành cấp một PID hoàn toàn khác cho tiến trình mới.

- **Implementation / Debug (Đối chiếu bộ nhớ dùng chung vs riêng và Platform Thread vs Virtual Thread):**
  1. **Thử nghiệm Shared Heap vs Thread Stack:** Khai báo một biến dùng chung `static int sharedCounter = 0;` và một biến cục bộ `int localCounter = 0;` bên trong phương thức `runTask()`. Cho 100 thread cùng gọi `runTask()` lặp `1_000` lần (mỗi lần cộng `1` vào cả hai biến) rồi `join()`. Quan sát `localCounter` của mỗi luồng luôn bằng `1_000`, trong khi `sharedCounter` thường nhỏ hơn `100_000` do dùng chung bộ nhớ Heap/Static.
  2. **Đo lường mở rộng 10.000 tác vụ I/O-bound (Java 21+):**
     - Viết một hàm giả lập tác vụ chờ mạng bằng `Thread.sleep(Duration.ofMillis(500))`.
     - Chạy `10_000` tác vụ đó bằng `Executors.newFixedThreadPool(200)` (Platform threads) và đo tổng thời gian hoàn thành (khoảng ~25 giây).
     - Chạy cùng `10_000` tác vụ đó bằng `Executors.newVirtualThreadPerTaskExecutor()` (Virtual threads) trong khối `try-with-resources` và đo lại tổng thời gian (khoảng ~0.5 - 1 giây).
     - (Nâng cao): Khởi chạy ứng dụng với cờ `-XX:NativeMemoryTracking=summary` và dùng lệnh `jcmd <pid> VM.native_memory summary` để quan sát vùng bộ nhớ `Thread` giữa hai phương án.

---

## 10. References & Cross References

- **See Also:** [163-Concurrency-Introduction.md](163-Concurrency-Introduction.md), [165-Thread-Lifecycle.md](165-Thread-Lifecycle.md), [166-Creating-Threads.md](166-Creating-Threads.md).
- **Prerequisites:** Operating System Basics (OS Process, Virtual Memory, Context Switch).
- **Official Documentation:**
  - [Processes and Threads (The Java Tutorials - Oracle)](https://docs.oracle.com/javase/tutorial/essential/concurrency/procthread.html)
  - [Class Thread (Java SE 21 & JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
  - [Class ProcessBuilder (Java SE 21 & JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ProcessBuilder.html)
  - [JEP 444: Virtual Threads (OpenJDK)](https://openjdk.org/jeps/444)
