```yaml
Difficulty: Basic
Prerequisites:
  - Computer Architecture Basics (CPU, RAM, OS)
  - Java Execution Model
Estimated Reading Time: 40 min
Estimated Practice Time: 15 min
Interview Frequency: Extremely High (Nền tảng của hầu hết câu hỏi System Design và Multithreading)
Production Importance: Critical (Lỗi concurrency có thể gây sai lệch dữ liệu hoặc treo hệ thống)
Java Version:
  - General Concept (Nền tảng độc lập phiên bản)
  - Java 21+ (JEP 444 - Virtual Threads context)
```

# 163 - Nhập môn lập trình đồng thời (Concurrency Introduction)

## 1. Learning Objective (Mục tiêu học tập)

Chương này cung cấp nền tảng cốt lõi để bước vào thế giới lập trình đồng thời và đa luồng (concurrency & multithreading) trong Java.

Sau khi hoàn thành bài học, bạn cần nắm vững:
- Phân biệt rạch ròi giữa **Concurrency (Đồng thời)** và **Parallelism (Song song)**.
- Hiểu rõ động lực và chi phí đánh đổi (trade-offs) khi chuyển từ xử lý đơn luồng sang đa luồng.
- Nhận diện ba nhóm lỗi phổ biến và nguy hiểm nhất trong lập trình đồng thời: **Race Condition**, **Deadlock** và **Memory Consistency Errors**.
- Hiểu sự khác biệt về chi phí bộ nhớ giữa **Platform Thread** truyền thống và **Virtual Thread (Java 21+, JEP 444)**.

---

## 2. Prerequisites (Kiến thức nền tảng về phần cứng và hệ điều hành)

Để hiểu bản chất của lập trình đồng thời, cần nắm cách phần cứng và hệ điều hành (OS) thực thi chương trình:

- **CPU Cores (Lõi xử lý):** Một bộ vi xử lý (CPU) hiện đại có thể chứa nhiều lõi vật lý (4, 8, 32, 64 cores hoặc nhiều hơn). Tại một thời điểm vật lý xác định, mỗi lõi (hoặc mỗi hardware thread khi bật SMT/Hyper-Threading) thực thi một luồng lệnh tại một thời điểm.
- **Context Switch (Chuyển đổi ngữ cảnh):** Quá trình hệ điều hành tạm dừng luồng đang chạy trên lõi CPU, lưu lại trạng thái thực thi (thanh ghi CPU, con trỏ lệnh, con trỏ ngăn xếp) vào bộ nhớ, rồi nạp trạng thái của một luồng khác lên lõi đó để chạy tiếp. Thao tác này tiêu tốn chu kỳ CPU và làm giảm hiệu quả bộ nhớ đệm (L1/L2 cache misses).
- **Time Slicing (Chia lát cắt thời gian):** Cơ chế điều phối của OS bằng cách chia nhỏ thời gian CPU thành các khoảng vài mili-giây (time quantum) và luân phiên cấp phát cho nhiều tác vụ. Nhờ OS chuyển đổi cực nhanh giữa các tác vụ, người dùng có cảm giác máy tính chạy nhiều phần mềm cùng lúc ngay cả trên CPU chỉ có 1 lõi.

---

## 3. Core Concepts (Khái niệm cốt lõi)

### 3.1. Concurrency (Đồng thời) là gì?

**Concurrency không đồng nghĩa với việc chạy nhiều tác vụ cùng một thời điểm vật lý.**

**Concurrency là đặc tính về cấu trúc (Structure) và thiết kế.** Đó là cách tổ chức một chương trình thành nhiều tác vụ độc lập có thể xen kẽ (interleaved) tiến độ thực hiện với nhau trong cùng một khoảng thời gian mà vẫn bảo toàn tính đúng đắn của dữ liệu.

- **Ví dụ thực tế:** Một nhân viên lễ tân khách sạn đang làm thủ tục check-in cho khách A. Khi điện thoại của khách B reo, nhân viên tạm dừng thao tác cho khách A vài giây, trả lời khách B rồi quay lại hoàn tất cho khách A. Hai công việc cùng tiến triển xen kẽ trong một khung thời gian dù chỉ có một nhân viên làm việc.

### 3.2. Parallelism (Song song) là gì?

**Parallelism là đặc tính về thực thi (Execution).** Đó là việc nhiều tác vụ thực sự được xử lý cùng một thời điểm vật lý trên nhiều lõi CPU khác nhau.

- **Ví dụ thực tế:** Quầy lễ tân có hai nhân viên trực. Một người làm thủ tục check-in cho khách A, người còn lại nghe điện thoại của khách B tại cùng một giây vật lý. Yêu cầu bắt buộc của parallelism là phần cứng phải có nhiều đơn vị thực thi độc lập (từ 2 lõi CPU trở lên hoặc nhiều máy).

> [!IMPORTANT]
> **Điểm cốt lõi:** Concurrency là *xử lý nhiều việc trong cùng một cấu trúc* (dealing with lots of things at once), còn Parallelism là *thực thi nhiều việc cùng một lúc* (doing lots of things at once). Một chương trình được thiết kế theo mô hình concurrent khi chạy trên CPU 1 lõi chỉ đạt hiệu ứng xen kẽ (time slicing), nhưng khi chạy trên CPU đa lõi sẽ có thể tận dụng phần cứng để thực thi song song (parallelism) nếu không bị nghẽn bởi đồng bộ hóa.

---

## 4. Internal Mechanism & Motivations (Động lực sử dụng đa luồng)

Lập trình đơn luồng (single-threaded) dễ đọc, dễ kiểm thử và không có tranh chấp dữ liệu. Tuy nhiên, các hệ thống thực tế vẫn cần đa luồng vì ba lý do chính sau:

### 4.1. Tận dụng phần cứng đa lõi (Hardware Utilization)
Các máy chủ hiện đại thường có 16, 32 hoặc 64 lõi CPU trở lên. Nếu ứng dụng chỉ chạy trên 1 luồng duy nhất, toàn bộ khối lượng công việc bị giới hạn trên 1 lõi tại một thời điểm, bỏ phí phần lớn năng lực tính toán của máy chủ.

### 4.2. Duy trì độ phản hồi của giao diện và dịch vụ (Responsiveness)
Trong ứng dụng có giao diện (GUI) hoặc máy chủ xử lý request, nếu dùng một luồng duy nhất để thực hiện một tác vụ kéo dài (ví dụ tải tệp 5 GB hoặc gọi API chậm), toàn bộ giao diện sẽ bị treo (freeze) hoặc các request khác phải xếp hàng chờ đợi. Khi tách tác vụ nặng sang luồng nền (background thread), luồng chính vẫn tiếp tục phản hồi thao tác của người dùng.

### 4.3. Giảm lãng phí khi chờ I/O (I/O Concurrency & Latency Hiding)
Tốc độ xử lý của CPU (cỡ nano-giây) nhanh hơn rất nhiều so với thao tác đọc/ghi đĩa cứng hoặc chờ phản hồi mạng (cỡ mili-giây). Nếu một luồng đứng yên chờ I/O mà không chuyển giao CPU cho việc khác, lõi CPU sẽ rơi vào trạng thái nhàn rỗi (idle). Nhờ lập trình đồng thời, khi một tác vụ bị chặn bởi I/O, OS (đối với platform thread) hoặc JVM scheduler (đối với virtual thread trên Java 21+) sẽ đưa tác vụ khác vào thực thi trên lõi CPU đó, giúp tối ưu thông lượng toàn hệ thống.

---

## 5. Common Concurrency Hazards (Ba rủi ro cốt lõi trong lập trình đồng thời)

Đưa nhiều luồng vào cùng một tiến trình đồng nghĩa với việc phải đối mặt với ba nhóm lỗi kinh điển:

### 5.1. Tranh chấp dữ liệu (Race Condition)
Xảy ra khi kết quả của chương trình phụ thuộc vào thứ tự thực thi không xác định của các luồng khi cùng truy cập và thay đổi một dữ liệu dùng chung (shared mutable state) mà không có cơ chế đồng bộ.

Ví dụ mẫu **Read-Modify-Write** với biến số dư dùng chung `balance = 100`:
- Luồng A (rút 10) đọc `balance` là `100`, tính `100 - 10 = 90`.
- Trước khi Luồng A kịp ghi kết quả, Luồng B (rút 20) cũng đọc `balance` là `100`, tính `100 - 20 = 80`.
- Luồng A ghi `90` vào `balance`.
- Luồng B ghi đè `80` vào `balance`.
- **Kết quả:** Số dư còn `80` thay vì `70` (bị mất một cập nhật — lost update). Ngoài ra, mẫu **Check-Then-Act** (kiểm tra điều kiện rồi mới hành động mà không khóa nguyên tử) cũng gây lỗi tương tự.

### 5.2. Khóa chết (Deadlock)
Xảy ra khi hai hay nhiều luồng giữ tài nguyên của nhau và chờ đợi vòng tròn không bao giờ kết thúc:
- Luồng A giữ khóa `Lock1` và chờ lấy `Lock2`.
- Luồng B giữ khóa `Lock2` và chờ lấy `Lock1`.
- **Hệ quả:** Cả hai luồng đều bị chặn vĩnh viễn ở trạng thái chờ. Mức sử dụng CPU của hai luồng này về ~0%, nhưng các luồng xử lý nghiệp vụ bị treo cứng và không thể trả kết quả.

### 5.3. Lỗi nhất quán bộ nhớ và tính khả kiến (Memory Consistency / Visibility Errors)
Để thu hẹp khoảng cách tốc độ giữa CPU và RAM, phần cứng sử dụng hệ thống bộ nhớ đệm phân cấp (**L1, L2, L3 Cache**), cùng với **store buffer** và cơ chế tối ưu hóa sắp xếp lại lệnh (**Instruction Reordering**) của trình biên dịch/JIT/CPU.

Nếu hai luồng chạy trên hai lõi khác nhau cùng thao tác với một biến dùng chung `isStop = false` mà **không có rào cản đồng bộ hợp lệ** (như `volatile`, `synchronized`, `Lock` hoặc lớp `Atomic*`):
- JIT compiler có thể tối ưu hóa bằng cách giữ bản sao `isStop` trong thanh ghi CPU của lõi chạy vòng lặp `while (!isStop)`.
- Hoặc giá trị `isStop = true` do Luồng A ghi chưa được đẩy qua store buffer hoặc chưa tạo quan hệ **Happens-Before** theo Java Memory Model (JMM) sang Luồng B.
- **Hệ quả:** Luồng B có thể tiếp tục nhìn thấy `isStop == false` và rơi vào vòng lặp vô tận dù Luồng A đã cập nhật biến này.

---

## 6. Memory Analysis & Thread Models (Chi phí bộ nhớ và mô hình luồng)

Đa luồng không miễn phí về bộ nhớ và chi phí điều phối. Trong Java hiện đại, cần phân biệt rõ hai mô hình luồng:

### 6.1. Platform Thread (Luồng nền tảng truyền thống — 1:1)
Khi khởi tạo luồng theo cách truyền thống (`new Thread(...)` hoặc `Thread.ofPlatform()`), JVM tạo một **Platform Thread** ánh xạ **1:1** với một OS kernel thread.
- **Bộ nhớ Stack:** Trên các hệ điều hành 64-bit phổ biến (như Linux/Windows x64), OS thường **đặt trước (reserve)** khoảng **~1 MB không gian địa chỉ ảo** cho stack của mỗi thread (cấu hình qua tham số `-Xss`). Các trang nhớ RAM vật lý thực tế (RSS) được **cấp phát theo nhu cầu khi chạm tới (lazy commit / demand paging)** khi độ sâu lời gọi hàm tăng lên, nhưng vẫn đi kèm chi phí cấu trúc dữ liệu trong OS kernel, guard pages và các trang nhớ đã commit.
- **Giới hạn mở rộng:** Nếu khởi tạo hàng nghìn platform thread hoạt động cùng lúc, tổng không gian stack, bộ nhớ kernel và chi phí context switch giữa các OS thread (CPU thrashing) sẽ tăng nhanh, dễ dẫn đến `OutOfMemoryError: unable to create native thread` hoặc suy giảm mạnh thông lượng hệ thống.

### 6.2. Virtual Thread (Java 21+, JEP 444 — M:N)
Từ **Java 21 (JEP 444)**, JVM cung cấp **Virtual Thread** (`Thread.ofVirtual()`), ánh xạ **M:N**: hàng trăm nghìn đến hàng triệu virtual thread được JVM lập lịch trên một nhóm nhỏ các carrier platform thread (mặc định dùng `ForkJoinPool`).
- **Bộ nhớ Stack:** Thay vì gắn chặt với một vùng stack OS ~1 MB cố định, trạng thái ngăn xếp của virtual thread được lưu dưới dạng **stack chunks / continuation frames trên Java Heap**, chỉ tiêu tốn vài trăm byte đến vài KB lúc khởi tạo và tự động co giãn theo call stack.
- **Phạm vi phù hợp:** Virtual thread tối ưu cho các tác vụ **I/O-bound** (chờ mạng, truy vấn database, gọi microservice) vì khi virtual thread gọi I/O chặn, JVM tạm tháo (unmount) stack chunk ra khỏi carrier thread để carrier thread phục vụ virtual thread khác mà không cần OS context switch. Ngược lại, virtual thread **không làm tác vụ CPU-bound chạy nhanh hơn số lõi CPU vật lý**.
- **Lưu ý phiên bản JDK:** Trên Java 21–23, cần tránh giữ I/O chặn bên trong khối `synchronized` để hạn chế hiện tượng *pinning* (giữ chặt carrier thread); từ **Java 24 (JEP 491)**, hạn chế pinning với `synchronized` đã được giải quyết ở tầng JVM.

---

## 7. Performance Analysis (Phân tích hiệu năng và Định luật Amdahl)

**Định luật Amdahl (Amdahl's Law)** chỉ ra giới hạn tăng tốc lý thuyết khi song song hóa một chương trình:

$$S(N) = \frac{1}{(1 - p) + \frac{p}{N}}$$

Trong đó $p$ là tỷ lệ công việc có thể chạy song song, $(1 - p)$ là tỷ lệ công việc bắt buộc chạy tuần tự, và $N$ là số lõi CPU. Dù $N$ tiến tới vô cực, mức tăng tốc tối đa cũng không thể vượt quá $\frac{1}{1 - p}$. Nếu $20\%$ chương trình phải chạy tuần tự (ví dụ chờ một khóa chung), hệ thống không bao giờ nhanh hơn gấp 5 lần dù có thêm hàng trăm lõi CPU.

| Kịch bản | Đơn luồng | Đa luồng | Đánh đổi (Trade-off) |
| :--- | :--- | :--- | :--- |
| **Tính toán thuần túy, dữ liệu phân tách độc lập** (ví dụ tính tổng mảng lớn trên 4 lõi) | 10 giây | ~2.5 - 3 giây | **Hiệu quả cao.** Ít giao tiếp giữa các luồng, tận dụng tốt đa lõi. |
| **Ghi log vào một tệp chung có khóa tuần tự** | 2 giây | 5 - 10 giây | **Chậm hơn.** Các luồng tranh chấp khóa ghi I/O, phát sinh chi phí context switch và xếp hàng chờ khóa. |
| **Cập nhật liên tục một biến/dòng dữ liệu nóng** | Ổn định | Chậm và dễ lỗi nếu khóa sai | **Contention cao.** Tốn thêm chi phí đồng bộ (locks/CAS, cache-line bouncing) làm giảm thông lượng. |

---

## 8. Best Practices (Nguyên tắc thiết kế thực tế)

1. **Giữ đơn giản khi có thể:** Nếu xử lý đơn luồng đã đáp ứng tốt yêu cầu về thời gian phản hồi và thông lượng, không nên đưa đa luồng vào để tránh phức tạp hóa mã nguồn và phát sinh lỗi khó tái hiện.
2. **Hạn chế chia sẻ trạng thái có thể thay đổi (Shared Mutable State):** Thiết kế tác vụ theo hướng phi trạng thái (stateless), dùng đối tượng bất biến (immutable objects), hoặc cô lập dữ liệu theo từng luồng rồi tổng hợp kết quả ở bước cuối.
3. **Không tạo `new Thread()` không giới hạn theo từng request:**
   - Với **Platform Thread**, luôn sử dụng `ExecutorService` / `ThreadPoolExecutor` có giới hạn số luồng và hàng đợi (bounded pool & queue) để tránh cạn kiệt bộ nhớ và CPU thrashing.
   - Với **Java 21+ cho tác vụ I/O-bound**, có thể dùng `Executors.newVirtualThreadPerTaskExecutor()` (không dùng pool tái sử dụng virtual thread), đồng thời kết hợp `Semaphore` hoặc cơ chế giới hạn kết nối (connection pool / rate limit) để không làm quá tải database hoặc dịch vụ đích.

---

## 9. Interview Questions

**1. [Basic] Phân biệt Concurrency và Parallelism. Hãy lấy một ví dụ thực tế ngoài lập trình và một ví dụ trong phần mềm.**
- **Mục đích của câu hỏi:** Kiểm tra tư duy nền tảng về cấu trúc xử lý đồng thời so với thực thi song song trên phần cứng.
- **Giải thích / Trả lời:**
  - **Concurrency (Đồng thời)** là cách thiết kế và cấu trúc chương trình để nhiều tác vụ có thể cùng tồn tại và tiến triển xen kẽ nhau (interleaving) trong cùng một khoảng thời gian. Một CPU 1 lõi vẫn chạy được chương trình concurrent thông qua time slicing.
  - **Parallelism (Song song)** là việc thực thi nhiều tác vụ tại cùng một thời điểm vật lý, bắt buộc phải có nhiều đơn vị thực thi phần cứng (CPU đa lõi hoặc nhiều máy).
  - *Ví dụ thực tế:* Một nhân viên vừa nhận đơn vừa pha chế xen kẽ là concurrency; hai nhân viên một người nhận đơn, một người pha chế cùng lúc là parallelism. Trong Java, một web server dùng 1 thread event loop phục vụ xen kẽ nhiều kết nối là concurrent; `ForkJoinPool` chia mảng 10 triệu phần tử chạy đồng thời trên 8 CPU cores là parallel.
- **Sai lầm hay gặp (Điểm trừ):** Đánh đồng concurrency và parallelism là một, hoặc cho rằng cứ tạo nhiều thread trên máy 1 lõi là chương trình đang chạy song song thực sự.
- **Điểm cộng (Bonus / How to impress):** Trích dẫn chính xác định nghĩa của Rob Pike (*"Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once"*), đồng thời chỉ ra rằng một chương trình thiết kế theo mô hình concurrent tốt có thể tự mở rộng sang parallel khi triển khai trên CPU đa lõi nếu giảm được điểm nghẽn khóa dùng chung.

**2. [Basic] Khi nhiều luồng cùng thực hiện thao tác rút tiền `balance -= amount;` trên một biến dùng chung, vì sao xảy ra Race Condition và các cách khắc phục cơ bản là gì?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về tính không nguyên tử của thao tác Read-Modify-Write và các công cụ đồng bộ căn bản.
- **Giải thích / Trả lời:** Phép tính `balance -= amount` không phải một thao tác đơn lẻ nguyên tử (atomic), mà gồm ba bước: đọc `balance` từ bộ nhớ, thực hiện phép trừ trong thanh ghi CPU, rồi ghi giá trị mới lại. Nếu hai luồng cùng đọc giá trị cũ trước khi một luồng ghi xuống, bản ghi sau sẽ ghi đè kết quả của bản ghi trước (lost update). Để khắc phục, cần bọc vùng găng (critical section) bằng `synchronized` hoặc `ReentrantLock` để đảm bảo tại một thời điểm chỉ có một luồng được thực thi, hoặc dùng kiểu nguyên tử như `AtomicLong` / `AtomicInteger` (dựa trên cơ chế CAS - Compare-And-Swap) đối với biến đơn lẻ.
- **Sai lầm hay gặp (Điểm trừ):** Đề xuất thêm từ khóa `volatile` cho biến `balance` và cho rằng `volatile` giải quyết được `balance -= amount` hoặc `count++`. Thực tế `volatile` không đảm bảo tính nguyên tử (atomicity) cho phép đọc-sửa-ghi.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ hai mẫu gây Race Condition phổ biến là **Read-Modify-Write** (`count++`, `balance -= amount`) và **Check-Then-Act** (`if (!map.containsKey(k)) map.put(k, v)`), đồng thời giải thích khi nào dùng khóa (`synchronized`/`ReentrantLock` khi cần bảo vệ nhiều biến liên quan theo invariant) và khi nào dùng lớp `Atomic*`.

**3. [Deep] Khi khai báo `volatile boolean isDone = false;` để khắc phục lỗi visibility giữa các luồng, `volatile` có "tắt L1 cache" để ép đọc/ghi xuyên thẳng xuống RAM không? Cơ chế thực sự diễn ra như thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết chính xác về Java Memory Model (JMM), Memory Barriers và giao thức đồng bộ cache của phần cứng CPU.
- **Giải thích / Trả lời:** **Không.** Từ khóa `volatile` **không vô hiệu hóa L1/L2/L3 cache** của CPU và cũng không bỏ qua cache để đọc/ghi trực tiếp xuống RAM cho mỗi lệnh. Cơ chế chính xác diễn ra qua ba lớp:
  1. **Lớp ngôn ngữ / JMM (JSR-133):** `volatile` thiết lập quan hệ **Happens-Before** giữa thao tác ghi (`volatile write`) và các thao tác đọc sau đó (`volatile read`). Điều này cấm trình biên dịch/JIT tối ưu hóa bằng cách cache giá trị biến trong thanh ghi CPU suốt vòng lặp (compiler hoisting) và ngăn chặn **instruction reordering** băng qua ranh giới đọc/ghi `volatile`.
  2. **Lớp JVM / Tập lệnh CPU (Memory Barriers):** JIT compiler chèn các **Memory Barriers / Fences** với ngữ nghĩa **Acquire-Release** (chẳng hạn `StoreStore` + `StoreLoad` barrier xung quanh lệnh ghi `volatile`, và `LoadLoad` + `LoadStore` barrier sau lệnh đọc `volatile`; trên kiến trúc x86-64 TSO, `volatile write` thường phát sinh một `StoreLoad` barrier như `lock addl` hoặc `mfence`). Barrier buộc CPU xả dữ liệu từ store buffer ra hệ thống cache theo đúng thứ tự.
  3. **Lớp phần cứng (Cache Coherence Protocols):** CPU vẫn đọc và ghi thông qua L1/L2/L3 cache, nhưng giao thức đồng bộ cache như **MESI / MOESI** tự động đảm bảo tính nhất quán giữa các cache của từng lõi: khi một lõi ghi vào cache line và thực thi barrier, các bản sao của cache line đó trên lõi khác bị đánh dấu `Invalid` (hoặc đồng bộ trạng thái), buộc lõi khác phải lấy dữ liệu cập nhật nhất khi đọc.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai phổ biến là "`volatile` tắt L1 cache" hoặc "ép CPU đọc trực tiếp từ RAM chính mỗi lần truy cập", hoặc nhầm lẫn rằng `volatile` đảm bảo luôn thread-safe cho cả `count++`.
- **Điểm cộng (Bonus / How to impress):** Trình bày rõ vai trò của store buffer / invalidate queue đối với lý do cần `StoreLoad` barrier, liên hệ ví dụ **Double-Checked Locking Singleton** (nơi thiếu `volatile` có thể khiến luồng khác nhìn thấy tham chiếu đối tượng đã gán nhưng chưa chạy xong constructor), và nhấn mạnh `volatile` chỉ bảo đảm *visibility* và *ordering*, không bảo đảm *atomicity* cho thao tác phức hợp.

**4. [Deep] So sánh chi phí bộ nhớ và cơ chế thực thi giữa Platform Thread và Virtual Thread (Java 21+, JEP 444). Vì sao tạo 10.000 Platform Thread có thể gây sự cố nhưng 100.000 Virtual Thread lại khả thi?**
- **Mục đích của câu hỏi:** Đánh giá kiến thức hiện đại về mô hình luồng của JVM, quản lý bộ nhớ stack ở OS vs Heap, và giới hạn của Virtual Threads.
- **Giải thích / Trả lời:**
  - **Platform Thread** ánh xạ 1:1 với OS kernel thread. Mỗi thread được OS **đặt trước (reserve) ~1 MB không gian địa chỉ ảo** cho stack (thường mặc định 1 MB trên Linux/Windows x64, cấu hình qua `-Xss`), được **commit RAM vật lý theo từng trang nhớ khi sử dụng (lazy commit / demand paging)**, cộng thêm chi phí cấu trúc dữ liệu ở OS kernel và chi phí kernel context switch. Tạo 10.000 platform thread tiêu tốn lượng lớn vùng nhớ stack/kernel và dễ gây cạn kiệt giới hạn native thread (`OutOfMemoryError`) hoặc CPU thrashing.
  - **Virtual Thread (Java 21+, JEP 444)** ánh xạ M:N trên một nhóm nhỏ carrier platform threads (`ForkJoinPool`). Ngăn xếp gọi hàm của virtual thread được lưu dưới dạng **stack chunks / continuations trên Java Heap**, chỉ chiếm vài trăm byte đến vài KB khi mới tạo và co giãn động. Khi gặp thao tác I/O chặn, JVM unmount virtual thread khỏi carrier thread mà không chặn OS thread hay tốn OS context switch. Nhờ đó, hệ thống có thể duy trì hàng trăm nghìn đến hàng triệu virtual thread cho tác vụ **I/O-bound**.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ rằng OS luôn cấp phát cứng ngay 1 MB RAM vật lý ngay thời điểm gọi `new Thread()`, hoặc hiểu nhầm Virtual Thread giúp xử lý tác vụ tính toán CPU-bound nhanh hơn Platform Thread.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ *virtual address space reservation* với *physical page lazy commit (RSS)*, lưu ý hiện tượng *thread pinning* khi chạy I/O chặn bên trong `synchronized` trên Java 21–23 (và đã được khắc phục trong **Java 24, JEP 491**), đồng thời nhấn mạnh không nên gộp chung virtual thread vào fixed thread pool mà dùng `Executors.newVirtualThreadPerTaskExecutor()` kèm `Semaphore` để bảo vệ downstream.

**5. [System Design] Bạn tách vòng lặp xử lý 10.000 hóa đơn từ 1 luồng sang 10 luồng, nhưng khi chạy thực tế lại chậm hơn chạy đơn luồng. Những nguyên nhân nào có thể gây ra hiện tượng này và cách xử lý?**
- **Mục đích của câu hỏi:** Kiểm tra năng lực chẩn đoán hiệu năng thực tế (oversubscription, contention, Amdahl's Law, hardware cache effects).
- **Giải thích / Trả lời:** Có bốn nguyên nhân chính cần kiểm tra:
  1. **Task granularity quá nhỏ (Thread overhead > Work):** Nếu mỗi hóa đơn chỉ xử lý phép tính rất nhẹ (vài nano-giây hoặc micro-giây), chi phí tạo 10 thread mới, lập lịch, context switch và đồng bộ kết quả lớn hơn nhiều so với tổng thời gian tính toán tuần tự.
  2. **Lock Contention (Tranh chấp khóa chung):** Nếu cả 10 luồng cùng ghi vào một danh sách đồng bộ, một biến đếm có `synchronized`, hoặc ghi cùng một connection DB/file có khóa, phần lớn thời gian luồng bị chặn để xếp hàng chờ khóa (bị giới hạn bởi Định luật Amdahl).
  3. **CPU Oversubscription:** Nếu máy chỉ có 2 hoặc 4 lõi CPU nhưng bạn chạy hàng chục/hàng trăm thread tính toán nặng (CPU-bound), OS phải context switch liên tục làm tốn chu kỳ CPU và làm nguội L1/L2 cache.
  4. **False Sharing:** Nếu các luồng cập nhật các phần tử độc lập nhưng nằm cạnh nhau trong cùng một CPU cache line (thường 64 bytes), các lõi phải liên tục đồng bộ cache line qua giao thức MESI, làm sụt giảm nghiêm trọng thông lượng.
  - *Cách xử lý:* Đo bằng benchmark (như JMH) và profiler; gộp tác vụ nhỏ thành các lô lớn hơn (batching/chunking) phù hợp với số lõi CPU; loại bỏ shared lock bằng cách để mỗi luồng gom kết quả cục bộ rồi merge cuối cùng; với bài toán đếm contention cao có thể dùng `LongAdder` hoặc `@Contended`.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định "cứ thêm thread là tự động nhanh hơn theo tỷ lệ số thread" hoặc vội tăng số thread lên 100 để hy vọng cải thiện tốc độ.
- **Điểm cộng (Bonus / How to impress):** Kết hợp giải thích từ **Định luật Amdahl** (phần tuần tự quyết định trần speedup), phân biệt rõ **CPU-bound sizing** (số thread xấp xỉ số lõi CPU) với **I/O-bound sizing**, và đề cập đến **JMH** + **False Sharing** (`LongAdder` / cache line 64 bytes).

**6. [System Design] Một hệ thống đã đảm bảo thread-safe 100% (không Race Condition, không sai lệch dữ liệu) liệu đã chắc chắn an toàn và ổn định trong production chưa? Cần đề phòng những rủi ro nào khác?**
- **Mục đích của câu hỏi:** Đánh giá góc nhìn vận hành production về liveness failures và cạn kiệt tài nguyên (thread exhaustion).
- **Giải thích / Trả lời:** **Chưa.** *Safety* (không sai dữ liệu / thread-safe) không đồng nghĩa với *Liveness* (hệ thống vẫn tiếp tục tiến triển và phản hồi yêu cầu). Một hệ thống thread-safe vẫn có thể ngừng hoạt động trong production do:
  1. **Deadlock:** Các luồng khóa chặt tài nguyên của nhau theo vòng tròn, làm hệ thống treo vĩnh viễn dù không làm hỏng dữ liệu.
  2. **Livelock:** Các luồng không bị block mà liên tục thay đổi trạng thái để nhường nhau (ví dụ hai luồng cùng nhả khóa và thử lại đồng thời), tiêu tốn CPU nhưng không xử lý được công việc nào.
  3. **Starvation (Đói tài nguyên):** Một luồng ưu tiên thấp hoặc luồng chậm liên tục bị các luồng khác chiếm mất khóa (ví dụ non-fair lock) hoặc CPU, dẫn tới không bao giờ được thực thi.
  4. **Resource / Thread Pool Exhaustion:** Dùng `Executors.newCachedThreadPool()` hoặc hàng đợi không giới hạn (`LinkedBlockingQueue` mặc định không bounded) khiến lượng thread hoặc task tăng đột biến khi downstream chậm, dẫn tới tràn bộ nhớ (OOM) hoặc timeout hàng loạt (cascading failure).
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng chỉ cần gắn `synchronized` lên mọi phương thức là hệ thống sẽ hoàn toàn an toàn trong production.
- **Điểm cộng (Bonus / How to impress):** Phân biệt rõ **Safety properties** (*"nothing bad happens"*) và **Liveness properties** (*"something good eventually happens"*), nêu cách phòng tránh thực tế như khóa theo thứ tự nhất quán (lock ordering), sử dụng `tryLock(timeout)` có backoff + jitter, dùng bounded thread pool + `CallerRunsPolicy`/reject policy rõ ràng, và áp dụng timeout/circuit breaker cho mọi lời gọi I/O.

---

## 10. Exercises

- **Basic (Quan sát Race Condition và cách khắc phục):**
  1. Tạo một lớp `RaceConditionDemo` có biến dùng chung `static int counter = 0;` (hoặc đối tượng `Counter` có trường `int count = 0`).
  2. Khởi tạo 2 thread (sau đó thử tăng lên 10 thread), mỗi thread chạy vòng lặp tăng `count++` đúng `10_000` lần.
  3. Dùng `t.join()` ở luồng `main` để chờ tất cả các thread hoàn tất (tránh dùng `Thread.sleep()` để canh thời gian), sau đó in giá trị `count` ra màn hình. Chạy nhiều lần để quan sát kết quả thực tế thường nhỏ hơn giá trị kỳ vọng (`20_000` hoặc `100_000`) do thao tác read-modify-write không nguyên tử.
  4. Sửa lại bằng `synchronized` hoặc `AtomicInteger` và kiểm chứng kết quả luôn chính xác sau nhiều lần chạy.

- **Implementation / Debug (Thử nghiệm Visibility Error và giới hạn tài nguyên):**
  1. **Tái hiện lỗi visibility:** Tạo biến `private static boolean stopRequested = false;` (chưa có `volatile`). Cho một worker thread chạy vòng lặp `while (!stopRequested) { /* tăng biến đếm cục bộ */ }`. Từ luồng `main`, ngủ `100ms` rồi gán `stopRequested = true;`. Chạy chương trình trên JVM 64-bit chế độ mặc định (Server JIT) và quan sát xem worker thread có bị treo vòng lặp vô tận không. Sau đó thêm từ khóa `volatile` cho `stopRequested` và chạy lại để đối chiếu.
  2. **Thiết kế giới hạn luồng:** Viết đoạn mã giả lập xử lý 500 tác vụ I/O bằng `Executors.newFixedThreadPool(16)` và đối chiếu với `Executors.newVirtualThreadPerTaskExecutor()` (trên JDK 21+), sử dụng `try-with-resources` để tự động đóng executor sau khi hoàn tất.

---

## 11. References & Cross References

- **See Also:** [164-Process-vs-Thread.md](164-Process-vs-Thread.md), [180-volatile.md](180-volatile.md), [195-Java-Memory-Model.md](195-Java-Memory-Model.md), [203-Deadlock.md](203-Deadlock.md), [206-Race-Condition.md](206-Race-Condition.md).
- **Prerequisites:** Computer Architecture Basics (CPU, RAM, OS), Java Execution Model.
- **Official Documentation:**
  - [Lesson: Concurrency (The Java Tutorials - Oracle)](https://docs.oracle.com/javase/tutorial/essential/concurrency/)
  - [Class Thread (Java SE 21 & JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
  - [JEP 444: Virtual Threads (OpenJDK)](https://openjdk.org/jeps/444)
