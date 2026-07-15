```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - 179-Intrinsic-Locks
  - 181-ReentrantLock
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi bắt buộc để kiểm tra tư duy viết code đa luồng an toàn)
Production Importance: Extreme (Nguyên nhân số 1 gây treo Server mà không hề có bất kỳ Exception nào)
Java Version:
  - N/A
```

# 203 - Deadlock

## 1. Learning Objective (Mục tiêu học tập)

Server của bạn đột ngột ngừng phản hồi, không có log báo lỗi, CPU sử dụng 0%, RAM bình thường. Rất có thể bạn đang gặp phải hiện tượng **Deadlock (Bế tắc)**.
Hiện tượng này xảy ra khi Thread A đang giữ Khóa 1 và chờ đợi Khóa 2, trong khi Thread B lại đang giữ Khóa 2 và chờ đợi Khóa 1. Cả hai luồng đều chờ đợi lẫn nhau vô thời hạn. Kết thúc bài học này, bạn sẽ nắm được 4 điều kiện Coffman gây ra deadlock, biết cách sử dụng công cụ `jstack` để phát hiện các luồng (thread) đang bị treo, và thành thạo các kỹ thuật để giải quyết deadlock (Lock Ordering, Timeout, Deadlock Detection).

## 2. The Anatomy of a Deadlock (Giải phẫu một ca bế tắc)

**Mô hình kinh điển (Bài toán chuyển tiền):**
```java
public void transfer(Account from, Account to, int amount) {
    synchronized (from) { // Khóa tài khoản gửi
        synchronized (to) { // Khóa tài khoản nhận
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```
Đoạn code trên trông có vẻ rất an toàn. Nhưng chuyện gì sẽ xảy ra nếu:
- **Thread 1:** Thực hiện chuyển tiền từ **A sang B**.
- **Thread 2:** Thực hiện chuyển tiền từ **B sang A**.

**Diễn biến vụ việc:**
1. Thread 1 chạy đến dòng `synchronized (from)` ➔ Nó khóa được tài khoản **A**.
2. CPU tạm dừng Thread 1 (Context Switch) và chuyển sang chạy Thread 2.
3. Thread 2 chạy đến dòng `synchronized (from)`. (Lưu ý ở luồng này, biến `from` chính là tài khoản **B**). ➔ Nó khóa được tài khoản **B**.
4. CPU chuyển lại chạy Thread 1. Thread 1 đi tiếp xuống dòng `synchronized (to)` (Tài khoản **B**). ➔ Nó bị chặn lại vì tài khoản B đã bị Thread 2 khóa (nó phải đứng đợi Thread 2 nhả khóa B).
5. Thread 2 chạy tiếp, nó cũng đi xuống dòng `synchronized (to)` (Tài khoản **A**). ➔ Nó cũng bị chặn lại vì tài khoản A đã bị Thread 1 khóa (nó phải đứng đợi Thread 1 nhả khóa A).

👉 **Kết quả:** 2 luồng đang giữ 2 khóa khác nhau và đứng chờ lẫn nhau vô thời hạn. Deadlock hình thành!

---

## 3. The 4 Coffman Conditions (4 Điều kiện Coffman gây ra Deadlock)

Năm 1971, nhà khoa học máy tính Edward G. Coffman đã chỉ ra rằng: Một deadlock chỉ có thể xảy ra nếu hội tụ **ĐỦ CẢ 4 Điều kiện sau đây** (Chỉ cần phá vỡ 1 điều kiện là sẽ giải quyết được deadlock):

1. **Mutual Exclusion (Độc quyền)**: Một tài nguyên (khóa) chỉ được dùng bởi 1 thread ở 1 thời điểm.
2. **Hold And Wait (Giữ và Chờ)**: Một thread đang giữ ít nhất 1 khóa, và lại đang đợi để lấy thêm 1 khóa khác.
3. **No Preemption (Không thể tước đoạt)**: Một khóa đang bị giữ bởi Thread 1 không thể bị hệ thống hoặc thread khác tước đoạt một cách ép buộc (phải chờ Thread 1 tự nhả ra).
4. **Circular Wait (Chờ vòng tròn)**: Có 1 tập hợp các thread {T1, T2, ... Tn}. T1 chờ khóa của T2, T2 chờ khóa của T3, ..., Tn lại chờ khóa của T1. Tạo thành một vòng lặp chờ đợi lẫn nhau.

---

## 4. The Demon Hunter: `jstack` (Phân tích lỗi Deadlock bằng `jstack`)

Khi server đang bị treo, làm sao để xác định có phải do deadlock hay không?
1. Mở Terminal gõ lệnh `jps` để lấy PID của ứng dụng Java (Ví dụ PID là 1234).
2. Gõ tiếp lệnh `jstack 1234`.

Công cụ `jstack` sẽ quét toàn bộ trạng thái của JVM. Nếu có deadlock, nó sẽ in ra cảnh báo:
```text
Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x0000021b3334 (object 0x00000007111222, a Account),
  which is held by "Thread-2"
"Thread-2":
  waiting to lock monitor 0x0000021b1112 (object 0x00000007333444, a Account),
  which is held by "Thread-1"
```
👉 Bạn sẽ thấy rõ ràng luồng nào đang đợi luồng nào, ở dòng code nào của file `Account.java`.

---

## 5. Breaking the Curse (Phá giải Deadlock)

Chỉ cần phá được 1 trong 4 điều kiện Coffman là có thể tránh được deadlock.

### Kỹ thuật 1: Lock Ordering (Đồng bộ thứ tự khóa)
Đây là kỹ thuật phổ biến nhất để phá vỡ điều kiện số 4 (Circular Wait).
- Nguyên tắc: Ép mọi thread phải lấy khóa theo một thứ tự nhất định.
- Ví dụ ở bài toán chuyển tiền (mục 2): Thay vì khóa `from` rồi mới đến `to`, ta ép hệ thống luôn phải khóa tài khoản có **ID nhỏ hơn trước**!
```java
public void transfer(Account from, Account to, int amount) {
    Account lock1 = from.getId() < to.getId() ? from : to;
    Account lock2 = from.getId() < to.getId() ? to : from;
    
    synchronized (lock1) {
        synchronized (lock2) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```
👉 Nếu Thread 1 chuyển tiền (A ➔ B) và Thread 2 chuyển tiền (B ➔ A), cả 2 luồng đều sẽ khóa theo thứ tự ưu tiên ID nhỏ hơn. Luồng nào chạy trễ hơn sẽ bị chặn ngay ở khóa đầu tiên. Vòng lặp bế tắc không còn tồn tại!

### Kỹ thuật 2: Lock Timeout (Hủy bỏ chờ đợi)
Kỹ thuật này dùng để phá điều kiện số 2 (Hold And Wait).
Thay vì dùng `synchronized` (chờ đợi vô thời hạn), chuyển sang dùng `ReentrantLock.tryLock(timeout)`.
```java
if (lock1.tryLock(100, TimeUnit.MILLISECONDS)) {
    try {
        if (lock2.tryLock(100, TimeUnit.MILLISECONDS)) {
            try {
                // Chạy logic
            } finally { lock2.unlock(); }
        } else {
            // KHÔNG LẤY ĐƯỢC KHÓA 2 sau 100ms. 
            // QUYẾT ĐỊNH KHÔNG CHỜ NỮA.
            // TỰ ĐỘNG NHẢ KHÓA 1 Ở phần `finally` bên dưới.
            // Phá vỡ điều kiện Hold And Wait!
        }
    } finally { lock1.unlock(); }
}
```
👉 Luồng nào chờ quá thời gian (timeout) sẽ tự động bỏ khóa đang giữ ra. Luồng đang bị bế tắc cùng với nó sẽ lấy được khóa và chạy tiếp. Luồng bị timeout có thể chờ một lúc rồi thực hiện gọi lại hàm `transfer`.

---

## 6. Interview Questions

**1. [Deep] Tại sao việc cố tình đặt lệnh `Thread.sleep()` nằm giữa 2 khối `synchronized` (Ví dụ `synchronized(A) { Thread.sleep(100); synchronized(B) { ... } }`) lại là cách dễ nhất để tái tạo Deadlock trong môi trường test?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về Thread Context Switch và nguyên nhân gây ra Deadlock.
- **Giải thích / Trả lời:** Bản chất của deadlock là một lỗi liên quan đến Race Condition (Tình trạng tranh đua). Nó chỉ xảy ra nếu Thread 1 vừa lấy được khóa thứ 1, thì CPU thực hiện Context Switch nhường cho Thread 2 chạy, và Thread 2 đi lấy khóa thứ 2. Việc gọi hàm `Thread.sleep()` chính là cách ép buộc CPU phải thực hiện Context Switch. Khi Thread 1 vừa khóa A xong thì bị tạm ngủ, CPU sẽ chuyển sang chạy Thread 2 ngay lập tức. Lúc này Thread 2 chắc chắn khóa được B, và thế là deadlock xảy ra 100%. Ở các ứng dụng thực tế, hàm `sleep` này tương đương với một tác vụ truy vấn cơ sở dữ liệu hoặc gọi API HTTP (những thao tác I/O làm block thread). Do đó, KHÔNG BAO GIỜ đặt các thao tác I/O chậm chạp ở giữa 2 khối khóa `synchronized`.

**2. [System Design] Có nên dùng 1 luồng chạy ngầm (Background Daemon Thread) liên tục quét (scan) trạng thái của tất cả các luồng trong JVM để tự động phát hiện deadlock (bằng cách gọi hàm `ThreadMXBean.findDeadlockedThreads()`) không? Hậu quả là gì?**
- **Mục đích của câu hỏi:** Tối ưu hóa hiệu năng và hiểu về chi phí của Thread Dump.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG NÊN DÙNG TRONG MÔI TRƯỜNG PRODUCTION. Hàm `findDeadlockedThreads()` là một hàm cực kỳ tốn tài nguyên. Khi gọi hàm này, JVM bắt buộc phải tạm dừng toàn bộ các luồng đang chạy khác (Stop-The-World) để có thể đọc được chính xác trạng thái của toàn bộ các khóa (Lock Graph). Nếu bạn cho luồng nền này chạy liên tục (ví dụ mỗi 5 giây quét 1 lần), thì ứng dụng của bạn sẽ liên tục bị đứng (lag). Thay vào đó, việc phân tích deadlock chỉ nên được thực hiện thủ công bằng các công cụ giám sát (như JConsole, VisualVM, hoặc gọi API qua JMX) KHI VÀ CHỈ KHI bạn phát hiện hệ thống đang có dấu hiệu bị treo.

## 7. Exercises

- **Basic:** Tạo class `DeadlockCreator`. Viết 2 hàm: `methodA` (khóa object X, gọi `Thread.sleep(100)`, rồi khóa object Y) và `methodB` (khóa object Y, gọi `Thread.sleep(100)`, rồi khóa object X). Tạo 2 luồng chạy đồng thời 2 hàm này. Chạy chương trình. Mở Terminal lên, gõ lệnh `jps` để lấy PID và gõ `jstack <PID>` để xem log và tìm thông báo "Found one Java-level deadlock".
- **Implementation:** Tạo class `SafeAccountTransfer`. Copy lại đoạn mã gây deadlock của bài toán chuyển tiền. Sửa lại hàm `transfer` bằng cách áp dụng kỹ thuật **Lock Ordering (Đồng bộ thứ tự khóa)** đã được học ở phần 5. Viết hàm `main` chạy 1000 luồng thực hiện chuyển tiền chéo nhau liên tục để chứng minh deadlock đã được giải quyết triệt để.

## 8. References & Cross References
- **See Also:** [179-Intrinsic-Locks.md](179-Intrinsic-Locks.md), [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** Thread Dump.
- **Official Documentation:** [Troubleshooting Deadlocks (Oracle)](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/tooldescr014.html).
