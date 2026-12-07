```yaml
Difficulty: Extreme
Prerequisites:
  - 178-Synchronization
  - JVM Memory Model Basics
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Dùng để đánh giá chiều sâu hiểu biết về cơ chế khóa trong JVM)
Production Importance: High (Hiểu nguồn gốc độ trễ hệ thống do tranh chấp khóa và tương tác với Virtual Threads)
Java Version:
  - 1.6 (Giới thiệu Biased Locking và cơ chế Lock Escalation)
  - 15 (JEP 374 đánh dấu deprecated và tắt mặc định Biased Locking; bổ sung Async Monitor Deflation)
  - 21 (Giới thiệu cơ chế khóa nhẹ mới LM_LIGHTWEIGHT; lưu ý hiện tượng pinning khi dùng synchronized với Virtual Threads)
  - 24/25 (JEP 491 loại bỏ hiện tượng pinning của synchronized trên Virtual Threads; hỗ trợ tiến tới Compact Object Headers JEP 450/519)
```

# 179 - Khóa nội tại và nâng cấp khóa (Intrinsic Locks & Lock Escalation)

## 1. Learning Objective (Mục tiêu học tập)
Ở bài 178, bạn đã biết từ khóa `synchronized` sử dụng một đối tượng (`Object`) làm khóa. Nhưng chính xác thì thông tin về khóa được lưu trữ ở đâu trên đối tượng đó, và tại sao `synchronized` từng bị coi là rất chậm ở Java 1.5 nhưng lại cải thiện hiệu năng đáng kể từ Java 1.6 trở đi?

Kết thúc chương này, bạn sẽ hiểu rõ kiến trúc **Object Header** của HotSpot JVM, lộ trình tiến hóa của các cơ chế khóa nội tại qua từng giai đoạn JDK (từ **Biased Locking** đã bị loại bỏ ở JDK 18+, **Lightweight Locking** truyền thống đến **`LM_LIGHTWEIGHT`** ở JDK 21–23, **Heavyweight Locking** với `ObjectMonitor`), cơ chế **Async Monitor Deflation** từ JDK 15+, và cách **JEP 491** (JDK 24 / Java 25 LTS) giải quyết bài toán pinning của `synchronized` khi chạy trên Virtual Threads.

## 2. The Object Header (Nơi lưu trữ trạng thái khóa)

Bất kỳ một đối tượng nào khi được cấp phát trên Heap (ví dụ `new Object()`), máy ảo HotSpot JVM không chỉ lưu trữ các trường dữ liệu (instance fields) mà còn tự động gắn thêm phần dữ liệu tiêu đề gọi là **Object Header**.

Trên HotSpot truyền thống (64-bit JVM), Object Header gồm 2 thành phần chính:
1. **Mark Word:** Một từ máy (32-bit hoặc 64-bit) lưu các thông tin trạng thái của đối tượng như identity `hashCode`, tuổi thế hệ Garbage Collection (GC age), và **các bit trạng thái khóa (lock state bits)**.
2. **Klass Pointer:** Con trỏ tham chiếu tới metadata lớp (`Klass`) trong Metaspace để JVM biết đối tượng thuộc về kiểu nào. *(Với mảng sẽ có thêm 4 byte lưu độ dài mảng `array length`).*

> [!NOTE]
> **Hướng tiến hóa Compact Object Headers (Project Lilliput):** Từ JDK 24 (**JEP 450**, thử nghiệm) và JDK 25 (**JEP 519**), HotSpot bổ sung tùy chọn Compact Object Headers nhằm gộp Mark Word và Klass Pointer vào một header gọn nhẹ chỉ 64-bit để giảm tiêu thụ bộ nhớ Heap. Thiết kế lại cấu trúc khóa nhẹ (`LM_LIGHTWEIGHT`) và loại bỏ Biased Locking là các bước tiền đề quan trọng giúp thu gọn số bit trạng thái cần giữ trong Mark Word.

Khi một luồng thực thi khối lệnh `synchronized (obj)`, JVM không gọi ngay xuống hệ điều hành. Việc đầu tiên nó thực hiện là kiểm tra các bit trạng thái trong **Mark Word** của `obj` để biết khóa đang rảnh hay đang bị luồng khác giữ.

---

## 3. Lock States & Evolution Across JDK Versions (Các trạng thái khóa và sự tiến hóa qua các phiên bản JDK)

Trước Java 6, `synchronized` luôn ánh xạ trực tiếp tới cơ chế Monitor Lock của hệ điều hành (mutex/futex), đòi hỏi chuyển đổi ngữ cảnh (context switch) tốn kém ở mỗi lần tranh chấp. Từ Java 6, HotSpot áp dụng chiến lược **Lock Escalation (Nâng cấp khóa)** theo mức độ cạnh tranh (contention), lưu trạng thái trực tiếp trong Mark Word.

### Trạng thái 0: Không khóa (Unlocked / Lock-Free)
Mark Word ở trạng thái bình thường (2 bit cuối thường là `01` ở mô hình truyền thống), không có luồng nào đang giữ khóa trên đối tượng này.

### Trạng thái 1 (Lịch sử JDK 6 – JDK 14): Khóa thiên vị (Biased Locking)
- **Bối cảnh ra đời (JDK 6):** Thời kỳ đầu Java (với các lớp đồng bộ hóa đơn luồng cũ như `Vector`, `Hashtable`, `StringBuffer`), nhiều khối `synchronized` thực tế chỉ được truy cập lặp đi lặp lại bởi **một luồng duy nhất** mà không có cạnh tranh. Khi đó, HotSpot đặt trạng thái Mark Word thành **Biased** (`101`), ghi thẳng thread ID vào Mark Word bằng một lần `CAS` đầu tiên. Những lần vào lại khối `synchronized` sau đó từ cùng một luồng chỉ cần so sánh thread ID mà không cần thêm thao tác nguyên tử nào.
- **Lý do suy giảm và bị loại bỏ (JEP 374):**
  1. Các ứng dụng hiện đại sử dụng phổ biến thread pool, `ArrayList`, `ConcurrentHashMap` và kiến trúc xử lý đồng thời; việc một đối tượng chỉ gắn với một luồng duy nhất trong suốt vòng đời ngày càng hiếm.
  2. Khi có luồng thứ hai truy cập hoặc khi ứng dụng gọi `Object.hashCode()` / `System.identityHashCode()`, JVM buộc phải thực hiện thu hồi khóa thiên vị (**Biased Lock Revocation**), thường đòi hỏi phải dừng các luồng tại **Safepoint** (gây độ trễ khó lường).
  3. Mã nguồn quản lý Biased Locking trong HotSpot rất phức tạp và cản trở các cải tiến kiến trúc mới như thu gọn Object Header.
- **Mốc phiên bản quan trọng:**
  - **JDK 6:** Giới thiệu và bật mặc định (`-XX:+UseBiasedLocking`).
  - **JDK 15 (JEP 374):** Đánh dấu **deprecated** và **tắt mặc định** (`UseBiasedLocking` mặc định là `false`).
  - **JDK 18+:** **Loại bỏ hoàn toàn** Biased Locking cùng các cờ cấu hình liên quan khỏi HotSpot JVM.

### Trạng thái 2: Khóa nhẹ (Lightweight Locking)
Khi chưa có tranh chấp kéo dài hoặc chỉ có hai luồng lần lượt truy cập (hoặc tranh chấp rất ngắn), JVM sử dụng **Lightweight Lock** ở tầng user-space dựa trên lệnh phần cứng nguyên tử `CAS (Compare-And-Swap)` thay vì đưa luồng vào trạng thái ngủ ở kernel.

Cơ chế này đã có sự nâng cấp lớn giữa các bản JDK hiện đại:

1. **Stack-Locking truyền thống (`LM_LEGACY`, JDK 6 – JDK 21):**
   - Khi luồng đi vào khối `synchronized`, JVM tạo một `Lock Record` ngay trên stack frame của luồng đó, sao chép nội dung Mark Word ban đầu vào (gọi là *Displaced Mark Word*).
   - Sau đó JVM dùng lệnh `CAS` để ghi con trỏ trỏ tới `Lock Record` trên stack vào Mark Word của đối tượng (2 bit cuối chuyển thành `00`).
   - Nếu có luồng khác cố giành khóa trong lúc đang bị giữ, luồng đến sau có thể thực hiện **Adaptive Spinning** (quay vòng kiểm tra ngắn trong user-space) với kỳ vọng luồng giữ khóa sẽ thoát ra nhanh chóng, tránh chi phí context switch.

2. **New Lightweight Locking (`LM_LIGHTWEIGHT`, JDK 21+ / mặc định từ JDK 22–23):**
   - Được giới thiệu làm tùy chọn thử nghiệm trong **JDK 21** (`-XX:LockingMode=2`) và trở thành **mặc định từ JDK 22/23** (thay thế `LM_LEGACY`).
   - **Điểm cải tiến cốt lõi:** JVM không còn ghi con trỏ stack frame (`Lock Record`) đè vào Mark Word nữa. Thay vào đó, mỗi luồng duy trì một cấu trúc **Lock Stack** riêng (lưu danh sách các đối tượng mà luồng đang khóa nhẹ), còn Mark Word chỉ giữ cờ bit trạng thái *fast-locked* một cách gọn gàng.
   - **Lợi ích:** Giảm số lần đọc/ghi `Displaced Mark Word`, xử lý khóa đệ quy (reentrant locking) đơn giản hơn, tách rời cấu trúc stack frame khỏi Mark Word và tạo nền tảng trực tiếp cho Project Lilliput (Compact Object Headers — JEP 450/519).

### Trạng thái 3: Khóa nặng (Heavyweight Locking / `ObjectMonitor`)
- **Bối cảnh:** Khi tranh chấp vượt ngưỡng (ví dụ nhiều luồng cùng giành khóa, luồng đang giữ khóa thực hiện tác vụ lâu, hoặc có lời gọi `obj.wait()` / `notify()` đòi hỏi quản lý wait set), khóa nhẹ không còn hiệu quả do spin-lock sẽ gây lãng phí CPU.
- **Cơ chế nâng cấp (Inflation):**
  1. JVM cấp phát hoặc liên kết một cấu trúc **`ObjectMonitor`** trong bộ nhớ C++ của HotSpot và cập nhật Mark Word trỏ tới `ObjectMonitor` đó (2 bit trạng thái là `10`).
  2. `ObjectMonitor` quản lý chủ sở hữu hiện tại (`_owner`), danh sách luồng chờ lấy khóa (`_cxq`, `_EntryList`), và tập luồng chờ điều kiện (`_WaitSet`).
  3. Luồng không giành được khóa sẽ bị đẩy sang trạng thái `BLOCKED`, giao cho hệ điều hành tạm dừng (mutex/futex) cho tới khi được đánh thức khi chủ sở hữu thoát khối `synchronized`, phát sinh chi phí context switch.

---

## 4. Monitor Deflation & Virtual Threads Pinning (Thu hồi Monitor bất đồng bộ và Virtual Threads)

### Phá bỏ lầm tưởng "One-Way Street" (Async Monitor Deflation từ JDK 15+)
Một hiểu nhầm phổ biến trong các tài liệu Java cũ là: *"Khóa khi đã nâng cấp lên Heavyweight (`ObjectMonitor`) sẽ tồn tại ở mức này vĩnh viễn cho tới khi đối tượng bị Garbage Collector thu hồi."*

Thực tế:
- **Trước JDK 15:** Việc thu hồi `ObjectMonitor` rảnh rỗi (Monitor Deflation) có tồn tại nhưng chỉ chạy đồng bộ bên trong **Safepoint** (Global Safepoint Cleanup). Do các safepoint ngắn hoặc lượng monitor lớn có thể gây pause time đáng kể, nhiều tài liệu thường giản lược thành quy luật một chiều.
- **Từ JDK 15 trở đi (Async Monitor Deflation):** HotSpot đưa vào một luồng nền chuyên biệt là **`MonitorDeflationThread`**. Luồng này thực hiện kiểm tra và **thu hồi (deflate) một cách bất đồng bộ** các `ObjectMonitor` đang không còn cạnh tranh (không có `_owner` và không có luồng chờ trong `_EntryList` / `_WaitSet`), khôi phục Mark Word của đối tượng về trạng thái chưa khóa (Unlocked) mà **không cần Stop-The-World Safepoint** và tránh tích tụ bộ nhớ `ObjectMonitor` dư thừa.

Như vậy, vòng đời khóa trong JVM hiện đại là **hai chiều có điều kiện**: có thể nâng cấp (inflate) khi contention tăng cao, và được thu hồi an toàn (deflate) khi contention kết thúc.

### `synchronized` và Virtual Threads (Java 21 vs Java 24/25 LTS)
Sự xuất hiện của **Virtual Threads** (JEP 444 trong Java 21 LTS) đã làm lộ rõ một giới hạn kiến trúc của `ObjectMonitor` truyền thống:

- **Vấn đề Pinning ở Java 21 LTS:** Ở JDK 21–23, cơ chế `synchronized` gắn quyền sở hữu `ObjectMonitor` trực tiếp với OS platform thread (carrier thread) chứ không gắn với Virtual Thread. Nếu một Virtual Thread đi vào khối `synchronized` rồi thực hiện tác vụ blocking (như I/O mạng, truy vấn DB, hoặc `Thread.sleep`), Virtual Thread đó **không thể unmount** khỏi carrier thread — hiện tượng này gọi là **pinning**. Nếu nhiều Virtual Thread đồng thời bị pin, toàn bộ carrier thread pool (`ForkJoinPool`) có thể bị nghẽn.
  - Trên JDK 21, giải pháp tạm thời là thay `synchronized` bằng `ReentrantLock` cho các khối mã có chứa thao tác I/O/blocking (và sử dụng JFR event `jdk.VirtualThreadPinned` để chẩn đoán; lưu ý cờ `-Djdk.tracePinnedThreads` chỉ mang tính tạm thời ở JDK 21 và đã bị gỡ bỏ ở JDK 24).
- **Giải pháp triệt để ở JDK 24 (JEP 491) và Java 25 LTS:**
  - **JEP 491 (*Synchronize Virtual Threads without Pinning*)** viết lại cơ chế `ObjectMonitor` của HotSpot để Virtual Thread có thể **sở hữu monitor độc lập với carrier thread** và **tự động unmount** khỏi carrier thread khi chờ monitor (`BLOCKED`), chờ `Object.wait()`, hoặc thực hiện các thao tác blocking bên trong khối `synchronized`.
  - Nhờ JEP 491 (tích hợp sẵn trong **Java 25 LTS**), lập trình viên có thể sử dụng `synchronized` tự nhiên với Virtual Threads mà không bị pinning (ngoại trừ trường hợp gọi xuống mã native qua JNI). Tuy nhiên, để giữ thông lượng cao (throughput), bạn vẫn nên giữ vùng găng (critical section) bên trong `synchronized` ngắn gọn nhất có thể để tránh hiện tượng xếp hàng tuần tự giữa hàng nghìn Virtual Threads trên cùng một khóa.

---

## 5. Interview Questions

**1. [Basic] Có lỗi đồng bộ hóa nghiêm trọng nào tiềm ẩn trong đoạn code sau không? `private Integer count = 0; public void increment() { synchronized (count) { count++; } }`**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về yêu cầu bất biến của tham chiếu đối tượng dùng làm khóa trong `synchronized` và hành vi autoboxing của kiểu wrapper.
- **Giải thích / Trả lời:** Đoạn code trên hoàn toàn không an toàn đa luồng (thread-safe). Khi thực thi `count++`, trình biên dịch Java dịch thành `count = Integer.valueOf(count.intValue() + 1);`. Do `Integer` là lớp bất biến (immutable), phép gán này làm tham chiếu `count` trỏ sang một đối tượng `Integer` mới trong bộ nhớ Heap. Hậu quả là Thread-1 đang giữ monitor trên đối tượng `Integer(0)` rồi đổi `count` sang `Integer(1)`, khiến Thread-2 đi vào ngay sau đó lại lấy khóa trên đối tượng `Integer(1)` hoàn toàn khác. Hai luồng cùng chạy đồng thời vào vùng găng, gây ra race condition và mất dữ liệu cập nhật. Cách sửa đúng là dùng một biến khóa riêng bất biến về tham chiếu (`private final Object lock = new Object();`) hoặc dùng `AtomicInteger`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ trả lời chung chung "không nên khóa trên biến thay đổi giá trị" mà không giải thích được cơ chế autoboxing `Integer.valueOf(...)` tạo ra đối tượng mới; hoặc nhầm lẫn rằng `synchronized` tự động khóa theo tên biến thay vì khóa theo thực thể đối tượng tại địa chỉ bộ nhớ mà biến đang trỏ tới.
- **Điểm cộng (Bonus / How to impress):** Chỉ ra thêm hiệu ứng phụ tinh tế của `IntegerCache` (`-128` đến `127`): không những khóa bị đổi đối tượng liên tục, mà nếu dùng `Integer` nằm trong dải cache làm khóa còn có nguy cơ chia sẻ nhầm cùng một thực thể monitor với các đoạn code hoàn toàn không liên quan trong cùng JVM (dẫn đến false contention hoặc deadlock chéo), và trong tương lai **Project Valhalla** (Value Classes) việc dùng `synchronized` trên wrapper class như `Integer` sẽ hoàn toàn không được phép.

**2. [Intermediate] Tại sao từ Java 6 `synchronized` có hiệu năng tiệm cận `ReentrantLock`, nhưng từ Java 15 đến Java 18 JVM lại quyết định loại bỏ Biased Locking?**
- **Mục đích của câu hỏi:** Đánh giá sự nắm vững về cơ chế Lock Escalation trong HotSpot và lý do kỹ thuật đằng sau các JEP hiện đại (không học vẹt kiến thức Java 6–8 lỗi thời).
- **Giải thích / Trả lời:** Ở Java 6, JVM tối ưu `synchronized` bằng cơ chế nâng cấp khóa gồm Biased Locking, Lightweight Locking (dùng CAS) và Heavyweight Locking (`ObjectMonitor`), giúp trường hợp ít cạnh tranh không phải chuyển xuống kernel mode. Tuy nhiên, đến **JDK 15 (JEP 374)**, Oracle đánh dấu deprecated và tắt mặc định Biased Locking, sau đó **loại bỏ hoàn toàn ở JDK 18**. Hai lý do chính là: (1) ứng dụng hiện đại thường dùng thread pool và các collection không đồng bộ hoặc concurrent (`ConcurrentHashMap`), nên giả định "chỉ một luồng truy cập trọn đời" ít xảy ra; (2) khi xảy ra tranh chấp hoặc gọi `identityHashCode()`, chi phí thu hồi khóa thiên vị (**Safepoint Revocation**) gây độ trễ cao và sự phức tạp của mã nguồn Biased Locking cản trở quá trình tối ưu hóa HotSpot.
- **Sai lầm hay gặp (Điểm trừ):** Vẫn khẳng định Biased Locking đang bật mặc định trên Java 17/21 và khuyên ứng viên bật cờ `-XX:+UseBiasedLocking` để tối ưu hiệu năng; hoặc nhầm rằng `synchronized` nhanh hơn `ReentrantLock` trong mọi tình huống tranh chấp cao.
- **Điểm cộng (Bonus / How to impress):** Phân tích rõ việc gọi `obj.hashCode()` (identity hash code) ghi đè bit vào Mark Word nên lập tức vô hiệu hóa khả năng dùng Biased Locking trên đối tượng đó, đồng thời liên hệ việc xóa bỏ Biased Locking đã giải phóng bit trạng thái trong Mark Word cho **Project Lilliput (Compact Object Headers)**.

**3. [Deep] Nhận định "Khóa khi đã nâng cấp lên Heavyweight (`ObjectMonitor`) thì không bao giờ giảm cấp xuống lại được" có còn đúng trong các phiên bản JDK hiện đại không?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực tế về vòng đời `ObjectMonitor` và tính năng Async Monitor Deflation của HotSpot từ JDK 15+.
- **Giải thích / Trả lời:** Nhận định đó đã lỗi thời. Trước JDK 15, HotSpot chỉ thu hồi `ObjectMonitor` rảnh tại điểm dừng toàn cục (Safepoint), khiến nhiều người lầm tưởng khóa bị kẹt vĩnh viễn ở trạng thái nặng. Tuy nhiên, từ **JDK 15 trở đi**, HotSpot giới thiệu **Async Monitor Deflation** chạy trên một luồng nền riêng biệt là **`MonitorDeflationThread`**. Khi một `ObjectMonitor` không còn luồng nào sở hữu và không còn luồng nào đang chờ trong hàng đợi (`EntryList`/`WaitSet`), `MonitorDeflationThread` sẽ thu hồi monitor đó một cách an toàn ngoài safepoint và khôi phục Mark Word của đối tượng về trạng thái chưa khóa (Unlocked). Cơ chế này giúp giải phóng bộ nhớ `ObjectMonitor` và loại bỏ độ trễ safepoint pause.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định chắc nịch quy luật "One-Way Street" tuyệt đối không bao giờ hạ cấp khóa cho đến khi object bị GC thu gom.
- **Điểm cộng (Bonus / How to impress):** Giải thích được cơ chế đồng bộ tinh tế trong HotSpot: để tránh race condition giữa luồng ứng dụng muốn vào khóa và `MonitorDeflationThread` đang deflate, HotSpot sử dụng biến đếm contention/protocol ba bước đánh dấu `DEFLATING` trong `ObjectMonitor` bằng CAS, đảm bảo không làm mất luồng đang đến sau mà vẫn tránh được Global Safepoint.

**4. [Deep] Cơ chế Lightweight Locking mới (`LM_LIGHTWEIGHT`) từ JDK 21–23 khác gì so với Stack-Locking truyền thống, và nó mang lại lợi ích gì cho kiến trúc JVM?**
- **Mục đích của câu hỏi:** Đánh giá khả năng theo sát kiến trúc nội bộ của HotSpot hiện đại (JDK 21–25 LTS).
- **Giải thích / Trả lời:** Trong Stack-Locking truyền thống (`LM_LEGACY`), mỗi lần khóa nhẹ, luồng phải sao chép Mark Word gốc vào `Lock Record` trên stack frame và dùng CAS để ghi con trỏ trỏ về stack frame đó vào Mark Word của đối tượng. Cách làm này buộc Mark Word phải đủ rộng để chứa con trỏ địa chỉ stack và làm phức tạp việc nén header. Với **`LM_LIGHTWEIGHT`** (tùy chọn ở JDK 21, mặc định từ JDK 22/23), mỗi luồng lưu danh sách các đối tượng đang giữ khóa vào một **Lock Stack** cục bộ của riêng luồng đó, còn Mark Word của đối tượng chỉ cần lưu trạng thái khóa gọn gàng chứ không chứa con trỏ stack. Nhờ vậy, JVM giảm thao tác ghi/đọc trên stack, đơn giản hóa kiểm tra đệ quy (reentrant) và giải phóng không gian bit trong Mark Word để triển khai **Compact Object Headers (JEP 450/519)**.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn `LM_LIGHTWEIGHT` là phiên bản đặt tên lại của Biased Locking, hoặc nghĩ rằng nó sử dụng OS mutex thay vì CAS.
- **Điểm cộng (Bonus / How to impress):** Giải thích được cách `LM_LIGHTWEIGHT` phối hợp với `ObjectMonitor` inflation: nếu một luồng khác thấy đối tượng đang ở trạng thái fast-locked bởi thread A, nó không thể đọc trực tiếp Lock Stack của thread A một cách an toàn nếu không phối hợp, nên HotSpot cho phép inflate lên `ObjectMonitor` với trạng thái owner tạm thời (anonymous owner) và thread A sẽ tự hoàn tất việc cập nhật `_owner` khi mở khóa hoặc tái nhập.

**5. [System Design] Khi vận hành hệ thống high-concurrency dùng Virtual Threads trên Java 21 LTS và có lộ trình nâng cấp lên Java 25 LTS, bạn xử lý rủi ro từ từ khóa `synchronized` như thế nào?**
- **Mục đích của câu hỏi:** Đánh giá tư duy kiến trúc hệ thống thực chiến liên quan đến khả năng mở rộng của Virtual Threads qua các phiên bản LTS.
- **Giải thích / Trả lời:** Trên **Java 21 LTS (JEP 444)**, nếu Virtual Thread gọi các tác vụ I/O blocking (DB query, HTTP call, `Thread.sleep`) bên trong khối `synchronized`, Virtual Thread sẽ bị **pin** vào carrier thread (platform thread), làm cạn kiệt pool `ForkJoinPool` của carrier threads và đánh mất lợi thế mở rộng. Do đó trên Java 21, chiến lược thiết kế là: (1) chỉ dùng `synchronized` cho các vùng găng thuần CPU ngắn trong bộ nhớ; (2) thay thế bằng `ReentrantLock` ở các đoạn bảo vệ tác vụ I/O hoặc kéo dài; (3) giám sát sự kiện JFR `jdk.VirtualThreadPinned` trong staging/production. Khi nâng cấp lên **Java 24+ / Java 25 LTS**, **JEP 491** cho phép Virtual Thread unmount khỏi carrier thread ngay cả khi đang ở trong khối `synchronized`, nên các thư viện cũ dùng `synchronized` không còn gây pinning (trừ JNI). Tuy vậy, về mặt thiết kế hệ thống, vẫn không nên giữ bất kỳ loại khóa nào (kể cả `ReentrantLock` hay `synchronized`) trong lúc gọi mạng/DB kéo dài vì sẽ tạo nút cổ chai tuần tự hóa thông lượng (contention bottleneck).
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng "lên Java 25 (JEP 491) rồi thì có thể bọc lời gọi HTTP/DB vào trong `synchronized` thoải mái mà không ảnh hưởng hiệu năng", nhầm lẫn giữa việc *hết pinning* (không chặn carrier thread) với *giảm contention* (nhiều request vẫn phải xếp hàng chờ cùng một khóa). Cũng hay gặp lỗi vẫn đề xuất cờ `-Djdk.tracePinnedThreads=full` trên JDK 24/25 dù cờ này đã bị xóa.
- **Điểm cộng (Bonus / How to impress):** Phân biệt được 3 lớp ảnh hưởng: (1) Pinning trên JDK 21 (fix bằng `ReentrantLock` / nâng cấp JEP 491), (2) Native/JNI pinning vẫn tồn tại ngay cả trên JDK 25, và (3) Thundering herd / contention trên cùng một monitor khi có hàng trăm nghìn Virtual Threads — đề xuất kỹ thuật sharding lock, `Semaphore` để kiểm soát concurrency tới DB/downstream thay vì dùng monitor toàn cục.

---

## 6. Exercises

- **Basic:** Thêm thư viện **JOL (`org.openjdk.jol:jol-core`)** vào dự án và dùng `ClassLayout.parseInstance(obj).toPrintable()` để in cấu trúc Object Header trên JDK 21 hoặc JDK 25. So sánh các bit trạng thái trong Mark Word ở 3 thời điểm:
  1. Đối tượng vừa được khởi tạo (Unlocked).
  2. Đối tượng đang nằm trong khối `synchronized (obj)` chỉ có 1 luồng truy cập (Lightweight Lock).
  3. Đối tượng sau khi gọi `obj.hashCode()` và đi vào khối `synchronized` (quan sát sự khác biệt vị trí lưu identity hashCode ở các bản JDK có `LM_LEGACY` vs `LM_LIGHTWEIGHT`).
- **Implementation:** *(Lưu ý quan trọng về phiên bản JDK: Biased Locking đã bị tắt mặc định ở JDK 15 theo JEP 374 và **bị gỡ bỏ hoàn toàn từ JDK 18 trở đi**; cờ `-XX:+UseBiasedLocking` không còn tồn tại trên JDK 18/21/25. Không cố gắng tái hiện Biased Locking trên các JDK hiện đại).*
  Hãy viết chương trình trên **JDK 21 hoặc JDK 25** mô phỏng quá trình **nâng cấp khóa từ Lightweight Lock lên Heavyweight Lock (`ObjectMonitor`)** và quan sát bằng JOL:
  1. Tạo một đối tượng `final Object lock = new Object()`.
  2. Cho Thread-1 vào `synchronized (lock)` và gọi `ClassLayout.parseInstance(lock).toPrintable()` (ghi nhận trạng thái Lightweight Lock).
  3. Dùng `CountDownLatch` để điều phối cho Thread-2 cùng cố giành `synchronized (lock)` trong khi Thread-1 giữ khóa (ví dụ `Thread.sleep(500)`). In lại Mark Word sau khi tranh chấp xảy ra để quan sát sự chuyển đổi sang trạng thái **inflated (`ObjectMonitor`)**.
  4. *(Mở rộng)* Chạy lại chương trình trên JDK 21 với `-XX:LockingMode=1` (Legacy Stack-Locking) và `-XX:LockingMode=2` (`LM_LIGHTWEIGHT`) để đối chiếu sự thay đổi của các bit trong Mark Word.

---

## 7. References & Cross References
- **See Also:** [178-Synchronization.md](178-Synchronization.md), [181-ReentrantLock.md](181-ReentrantLock.md), [195-Java-Memory-Model.md](195-Java-Memory-Model.md), [400-Virtual-Threads.md](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md), [401-Carrier-Threads.md](../19-Virtual-Threads-Project-Loom/401-Carrier-Threads.md).
- **Official JEPs & Documentation:**
  - [JEP 374: Deprecate and Disable Biased Locking (JDK 15)](https://openjdk.org/jeps/374)
  - [JEP 491: Synchronize Virtual Threads without Pinning (JDK 24)](https://openjdk.org/jeps/491)
  - [JEP 450 & JEP 519: Compact Object Headers (JDK 24 / 25)](https://openjdk.org/jeps/519)
  - [HotSpot Synchronization Architecture (OpenJDK Wiki)](https://wiki.openjdk.org/display/HotSpot/Synchronization)
  - [Object Javadoc (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html)
