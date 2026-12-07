```yaml
Difficulty: Medium
Prerequisites:
  - 165-Thread-Lifecycle
  - 203-Deadlock
  - 243-JVM-Diagnostics
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: High (Bắt buộc phải biết cách tìm Deadlock và CPU Hog)
Production Importance: Extreme (Công cụ số 1 để gỡ rối các sự cố treo server)
Java Version:
  - Java 5+
```

# 245 - Đóng Băng Thời Gian (jstack & Thread Dumps) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Khi hệ thống bỗng nhiên "đơ" hoàn toàn (không xử lý request, không ghi log, không crash OOM), 99% nguyên nhân là vấn đề về Threads (Luồng): Deadlock, Infinite Loop (CPU 100%), hoặc Thread Pool cạn kiệt do chờ đợi I/O.

**jstack** (hoặc `jcmd <pid> Thread.print`) là một phép thuật "đóng băng thời gian". Nó chụp lại chính xác MỌI LUỒNG đang làm gì, ở dòng code nào tại đúng thời điểm đó.

Kết thúc bài học, bạn sẽ biết cách đọc file Thread Dump, nhận diện các trạng thái Thread nguy hiểm, và kỹ thuật dò tìm dòng code gây 100% CPU.

---

## 2. Giải Phẫu Một Khối Thread Dump

Lệnh lấy thread dump: `jstack <pid> > dump.txt`

Khi mở file `dump.txt`, bạn sẽ thấy hàng trăm khối text. Mỗi khối là một Thread:

```text
"http-nio-8080-exec-1" #15 daemon prio=5 os_prio=0 cpu=123.45ms elapsed=456.78s tid=0x00007f8b9c023800 nid=0x1a2b waiting on condition  [0x00007f8b8a59f000]
   java.lang.Thread.State: WAITING (parking)
    at jdk.internal.misc.Unsafe.park(java.base@17/Native Method)
    - parking to wait for  <0x0000000085a81234> (a java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject)
    at java.util.concurrent.locks.LockSupport.park(java.base@17/LockSupport.java:341)
    at java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionNode.block(java.base@17/AbstractQueuedSynchronizer.java:506)
    ...
```

**Các thông tin quan trọng nhất:**
- `"http-nio-8080-exec-1"`: Tên Thread. Rất quan trọng để biết đây là luồng của Tomcat, Kafka, hay luồng tự tạo.
- `daemon`: Đây là luồng nền (Daemon thread).
- `prio=5`: Mức ưu tiên trong Java (mặc định 5).
- **`tid=0x...`**: ID của Thread bên trong JVM (Hex).
- **`nid=0x1a2b`**: Native ID (Hex) — Đây là ID của luồng do Hệ điều hành quản lý (LWP - Light Weight Process). Dùng số này để map với lệnh `top` của OS.
- **`State: WAITING`**: Trạng thái hiện tại của Thread (CỰC KỲ QUAN TRỌNG).

---

## 3. Các Trạng Thái (Thread State) Cần Để Mắt

1. **RUNNABLE:** Thread đang chạy code trên CPU. (Nếu quá nhiều RUNNABLE → Máy chủ quá tải CPU).
2. **BLOCKED:** Kẻ thù số 1. Thread đang chờ để lấy một khóa (lock) `synchronized` đang bị kẻ khác chiếm giữ. Thường liên quan tới Deadlock.
3. **WAITING:** Thread đang chờ vô thời hạn (ví dụ gọi `Object.wait()`, `Thread.join()`, hoặc chờ việc từ ThreadPool). Thường gặp ở các Worker Thread đang thất nghiệp.
4. **TIMED_WAITING:** Đang chờ có thời hạn (ví dụ gọi `Thread.sleep(1000)` hoặc chờ I/O Database với timeout). Rất phổ biến khi gọi External API/DB.

---

## 4. Bắt Tận Tay Kẻ Ăn Cắp CPU (High CPU Issue)

Đây là kỹ năng sinh tồn kinh điển nhất trên Production Linux:

**Tình huống:** Lệnh `top` báo tiến trình Java (PID: 1000) đang chiếm 300% CPU (ăn cứng 3 cores). Code nào đang gây vòng lặp vô hạn?

**Quy trình 4 Bước:**
1. **Tìm Thread 범 nhân (OS Level):**
   Gõ: `top -H -p 1000` (Hiển thị các Threads bên trong tiến trình 1000).
   Bạn thấy Thread có PID là **`1025`** đang ăn 99% CPU.
2. **Chuyển đổi sang Hex:**
   Đổi số 1025 (Thập phân) sang Thập lục phân (Hex).
   Có thể dùng bash: `printf "%x\n" 1025` → Kết quả: **`401`**.
3. **Chụp Thread Dump:**
   Gõ: `jstack 1000 > dump.txt`
4. **Đối chiếu và Bắt quả tang:**
   Mở file `dump.txt`, search từ khóa **`nid=0x401`**.
   Bạn sẽ ngay lập tức thấy Stack trace của nó! Ví dụ:
   ```
   "Worker-Thread-1" prio=5 nid=0x401 runnable
      java.lang.Thread.State: RUNNABLE
      at com.example.MathUtils.calculatePrime(MathUtils.java:45) <- LỖI NẰM TẠI DÒNG NÀY!
      at ...
   ```
   *Bùm! Bạn đã tìm ra đúng file `MathUtils.java`, dòng `45` đang chạy vòng lặp vô hạn ăn sạch CPU.*

---

## 5. Nhận Diện Deadlock (Chết Chùm) Tự Động

Tuyệt vời thay, `jstack` có tích hợp sẵn công cụ dò tìm Deadlock ở ngay **cuối file dump**.

Nếu có Deadlock, cuộn xuống dưới cùng bạn sẽ thấy:
```text
Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x000abc (object 0x123, a java.lang.Object),
  which is held by "Thread-2"
"Thread-2":
  waiting to lock monitor 0x000def (object 0x456, a java.lang.Object),
  which is held by "Thread-1"

Java stack information for the threads listed above:
...
```
Không cần phân tích mệt mỏi, `jstack` chỉ thẳng tên thủ phạm.

---

## 6. Interview Questions

**1. [Kiến Trúc] Trong `jstack`, trạng thái `RUNNABLE` có chắc chắn 100% nghĩa là Thread đang tiêu thụ CPU không?**
- **Giải thích**: **KHÔNG**. Trạng thái `RUNNABLE` trong JVM nghĩa là luồng "sẵn sàng để chạy hoặc đang chạy trên OS". Một luồng có thể hiển thị `RUNNABLE` nhưng thực tế nó đang chờ dữ liệu từ mạng lưới (Network I/O) hoặc đọc ghi đĩa (Socket read / File read). Khi đó luồng bị OS block ở Native layer, tiêu thụ 0% CPU, nhưng JVM vẫn hiển thị nó là `RUNNABLE` (chỉ là RUNNABLE in Native). Bạn cần xem chi tiết stack trace (ví dụ kẹt ở `SocketInputStream.socketRead0`) để biết nó thực sự đang chạy tính toán hay đang kẹt chờ mạng.

**2. [Thực Chiến] App của bạn dùng Tomcat. Khi có lượng truy cập đột biến, Tomcat không phản hồi request nào nữa, CPU chỉ ở mức 5%. Bạn lấy jstack và thấy 200 luồng `http-nio-exec` đều đang ở trạng thái `WAITING` hoặc `TIMED_WAITING`. Chuyện gì đang xảy ra?**
- **Giải thích**: Đây là hiện tượng **Thread Pool Exhaustion (Cạn kiệt luồng) do kẹt I/O (choke point)**. CPU rất thấp chứng tỏ không phải tính toán nặng. 200 luồng Tomcat (số lượng max mặc định) đều đang kẹt. Xem stack trace của các luồng này, nếu thấy chúng kẹt ở đoạn gọi thư viện Database (JDBC driver `SocketRead`) hoặc gọi HTTP Client sang API đối tác, nghĩa là DB hoặc API đối tác đang bị nghẽn/chậm. Tomcat mở kết nối, chờ phản hồi (WAITING) lâu, dẫn đến hết sạch luồng nhàn rỗi để tiếp nhận request HTTP mới. Giải pháp: Set Timeout ngắn lại cho Database/HTTP Client, dùng Circuit Breaker, hoặc mở rộng Max Threads.

**3. [Công Cụ] Tại sao file jstack lại hiển thị giá trị `nid` (Native ID) dưới dạng Hex (Thập lục phân)?**
- **Giải thích**: Đây là quy ước thiết kế từ hệ thống UNIX/Linux truyền thống. Trong C/C++ và các hệ thống low-level, địa chỉ vùng nhớ và định danh tài nguyên cấp OS thường được biểu diễn bằng Hex để dễ đọc (với máy) và đồng nhất với format của Memory Dump, Core Dump OS. JVM tuân theo chuẩn này để dev dễ dàng map `nid` của Java với `LWP` (Light Weight Process ID) của OS khi phân tích core dump C/C++ hoặc dùng các công cụ OS level như `top`, `strace`.

---

## 7. References & Cross References
- **See Also**: [203-Deadlock.md](../10-Concurrency-Multithreading/203-Deadlock.md), [165-Thread-Lifecycle.md](../10-Concurrency-Multithreading/165-Thread-Lifecycle.md), [244-jcmd.md](244-jcmd.md)
- **Tools**: `top -H -p`, `fastthread.io` (Web tool để analyze file jstack cực hay).
