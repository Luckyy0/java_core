```yaml
Difficulty: Medium
Prerequisites:
  - 164-Process-vs-Thread
  - Java Thread Basics
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Extremely High (Câu hỏi kinh điển: Phân biệt Blocked và Waiting)
Production Importance: High (Dùng để đọc file Thread Dump lúc server bị treo)
Java Version:
  - 1.5 (Chuẩn hóa Enum State)
```

# 165 - Vòng đời luồng (Thread Lifecycle)

## 1. Learning Objective (Mục tiêu học tập)
Nếu một chương trình Java bị treo, lập trình viên chuyên nghiệp sẽ không ngay lập tức rút điện khởi động lại máy. Họ sẽ xuất ra một file **Thread Dump** để phân tích lỗi. Để đọc được file này, bạn bắt buộc phải am hiểu từng trạng thái trong vòng đời của một luồng (thread).
Kết thúc bài này, bạn sẽ làm chủ 6 trạng thái vòng đời của thread trong Java. Nắm rõ cách một thread chuyển từ trạng thái chờ đợi sang trạng thái chờ khóa, và hiểu tại sao hệ điều hành (OS) có cách nhìn nhận trạng thái của thread khác với máy ảo Java (JVM).

## 2. The 6 States of a Java Thread (Sáu trạng thái của luồng)

Kể từ JDK 1.5, Java định nghĩa cấu trúc Enum `Thread.State` chứa 6 trạng thái cốt lõi. Bạn gọi lệnh `thread.getState()` sẽ nhận được 1 trong 6 giá trị này.

```java
public enum State {
    NEW,
    RUNNABLE,
    BLOCKED,
    WAITING,
    TIMED_WAITING,
    TERMINATED;
}
```

### 1. NEW (Khởi tạo)
- **Định nghĩa:** Thread vừa được tạo ra bằng lệnh `Thread t = new Thread()`.
- **Tình trạng thực tế:** Đây chỉ là một đối tượng nằm trên bộ nhớ Heap của Java. JVM chưa hề yêu cầu hệ điều hành cấp phát bất cứ tài nguyên OS thread nào bên dưới. Luồng hoàn toàn chưa được chạy. 

### 2. RUNNABLE (Sẵn sàng chạy)
- **Định nghĩa:** Khi gọi phương thức `t.start()`.
- **Sự khác biệt giữa OS và JVM:** Hệ điều hành chia làm 2 trạng thái: **READY** (đang xếp hàng chờ CPU cấp phát thời gian xử lý) và **RUNNING** (đang thực thi code trên lõi CPU). Tuy nhiên, Java gộp chung cả 2 trạng thái này vào một giá trị duy nhất tên là `RUNNABLE`. 
- Tức là: Khi Java báo thread đang ở trạng thái "RUNNABLE", điều đó không có nghĩa là nó đang thực thi code trên CPU, mà có thể nó đang chờ hệ điều hành cấp phát tài nguyên xử lý. (Đây là điểm cực kì dễ gây hiểu lầm).

### 3. BLOCKED (Bị chặn)
- **Định nghĩa:** Thread muốn tiếp tục thực thi nhưng bị chặn ở một khối lệnh đang bị luồng khác giữ khóa.
- **Nguyên nhân duy nhất trong Java:** Bị chặn tại từ khóa **`synchronized`** (Monitor Lock).
- Lệnh: Khi một luồng đi vào khối lệnh `synchronized(obj)` mà có một luồng khác đang giữ khóa (lock) chưa giải phóng, OS sẽ chuyển luồng đó sang trạng thái `BLOCKED` và đứng chờ cho đến khi khóa được mở.

### 4. WAITING (Chờ đợi)
- **Định nghĩa:** Luồng đi vào trạng thái chờ vô thời hạn.
- **Nguyên nhân:** Gọi phương thức `Object.wait()`, `Thread.join()`, hoặc `LockSupport.park()`.
- Phương thức này không thiết lập thời gian chờ cụ thể. Nó sẽ chờ mãi mãi cho đến khi có một luồng khác gọi `Object.notify()` hoặc `Object.notifyAll()`. Nếu không bao giờ được đánh thức, luồng sẽ bị kẹt vĩnh viễn (gây ra hiện tượng Starvation/Deadlock).

### 5. TIMED_WAITING (Chờ có thời hạn)
- **Định nghĩa:** Tương tự như trạng thái WAITING nhưng có giới hạn thời gian chờ.
- **Nguyên nhân:** Gọi lệnh `Thread.sleep(1000)`, `Object.wait(1000)`, `Thread.join(1000)`.
- Khi hết thời gian chờ được chỉ định, luồng sẽ tự động thức dậy và chuyển về trạng thái RUNNABLE để tiếp tục thực thi, ngay cả khi không có ai gọi `notify()`.

### 6. TERMINATED (Chấm dứt)
- **Định nghĩa:** Thread đã thực thi xong toàn bộ mã trong phương thức `run()`, hoặc bị dừng đột ngột do một Exception không được xử lý (uncaught exception).
- Đây là trạng thái kết thúc vĩnh viễn. Một luồng đã hoàn thành vòng đời thì không thể khởi động lại. Việc gọi lại `start()` sẽ ném ra ngoại lệ. Nếu muốn chạy lại logic, bạn bắt buộc phải tạo một đối tượng `Thread` mới.

---

## 3. The State Machine Transition (Sơ đồ chuyển đổi trạng thái)

Luật chuyển đổi trạng thái tuân thủ nghiêm ngặt quy tắc sau:
- Từ `NEW` ➔ Chỉ có thể chuyển sang `RUNNABLE` bằng phương thức `start()`.
- Từ các trạng thái chờ đợi (`WAITING`, `TIMED_WAITING`, `BLOCKED`) không thể chuyển trực tiếp sang `TERMINATED` (ngoại trừ trường hợp có lỗi như Interrupt). Phải chuyển ngược về trạng thái `RUNNABLE` trước.
- Từ trạng thái `RUNNABLE` chuyển sang `TERMINATED` khi hoàn thành công việc hoặc gặp lỗi. 

---

## 4. Internal Mechanism Rules (Cơ chế nội tại: JVM vs OS)

Tại sao lại có tình trạng một lập trình viên bối rối báo cáo: "Server của em bị treo, CPU bằng 0, nhưng khi xuất Thread Dump thì toàn bộ luồng đều ghi chữ **`RUNNABLE`**"?

> [!WARNING]
> **Bẫy nghẽn I/O (I/O Blocking):** Khi Java thực thi thao tác đọc dữ liệu qua mạng hoặc đọc file, nếu mạng chậm hoặc ổ cứng bị treo, hệ điều hành (OS) sẽ lập tức chuyển luồng đó sang trạng thái chờ `WAITING` (hoặc Sleep theo OS) cho I/O. 
> Tuy nhiên, JVM không theo dõi các thao tác chặn cấp thấp này của hệ điều hành. Dẫn tới việc JVM vẫn đánh dấu luồng đó là **RUNNABLE** trong Thread Dump. 
> Sự khác biệt này khiến lập trình viên lầm tưởng luồng đang thực thi, trong khi thực tế nó đang chờ ở tầng phần cứng (mạng/ổ đĩa). (Đó cũng là lý do thư viện NIO (Non-blocking I/O) và sau này là Virtual Thread trong Java 21 ra đời để giải quyết vấn đề luồng bị chặn này).

---

## 5. Performance Analysis (Chi phí chuyển đổi trạng thái)

Việc chuyển đổi luồng qua lại giữa các trạng thái tiêu tốn rất nhiều tài nguyên:
- Khi luồng đang ở `RUNNABLE` và bị chuyển sang `BLOCKED` hay `WAITING`: OS bắt buộc phải thực hiện chuyển đổi ngữ cảnh (Context Switch). Quá trình này lưu trạng thái hiện tại vào RAM và dọn sạch bộ nhớ đệm L1 Cache. 
- Do đó, nếu hàng ngàn luồng cùng rơi vào trạng thái `BLOCKED`, chi phí chuyển đổi (Thrashing) sẽ làm tiêu tốn rất nhiều chu kỳ CPU. Máy tính có thể hoạt động hết công suất nhưng phần mềm lại bị treo và xử lý cực kì chậm.

---

## 6. Interview Questions

**1. [Deep] Trình bày bản chất và sự khác biệt rõ ràng nhất giữa trạng thái `BLOCKED` và `WAITING`.**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức chuyên sâu về đa luồng.
- **Giải thích / Trả lời:** Rất trực diện rõ ràng. 
- **`BLOCKED`:** Là trạng thái luồng bị chặn ở cửa của khối lệnh `synchronized`. Luồng không tự chủ động rơi vào trạng thái này mà bị ép buộc đứng chờ cho đến khi luồng đang giữ khóa giải phóng khóa.
- **`WAITING`:** Là trạng thái luồng tự nguyện đi vào chế độ chờ vô thời hạn thông qua hàm `wait()` hoặc `join()`. Luồng tự giác nhường quyền thực thi và giải phóng khóa. Nó phải chờ cho đến khi có một luồng khác gọi `notify()` hoặc `notifyAll()` để đánh thức.
- Tóm lại: Hai trạng thái khác biệt ở chỗ `WAITING` là sự chủ động chờ đợi tín hiệu, còn `BLOCKED` là sự bị động do không lấy được khóa.

**2. [System Design] Điều gì sẽ xảy ra nếu bạn gọi lại phương thức `start()` trên một luồng đã hoàn thành và đang ở trạng thái `TERMINATED`?**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về vòng đời luồng trong JVM.
- **Giải thích / Trả lời:** Hệ thống sẽ ném ra ngoại lệ `IllegalThreadStateException`. Một luồng đã chuyển sang trạng thái `TERMINATED` thì vĩnh thực sự không thể khởi động lại. Cấm kỵ việc gọi `start()` hai lần trên cùng một đối tượng `Thread`. Máy ảo JVM không cho phép tái sử dụng đối tượng luồng để tránh lỗi trạng thái và tránh xung đột với tài nguyên hệ điều hành. Nếu muốn chạy lại, bạn bắt buộc phải tạo `new Thread()`.

**3. [Troubleshooting] Khi luồng A gọi lệnh `threadB.join()`, tại sao luồng A lại rơi vào trạng thái `WAITING` thay vì luồng B?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu sắc về ngữ nghĩa của phương thức `join()`.
- **Giải thích / Trả lời:** Phương thức này dễ gây nhầm lẫn. Khi gọi lệnh `threadB.join()` bên trong luồng A (ví dụ hàm main), ý nghĩa của nó là ép buộc luồng đang thực thi lệnh đó (luồng A) phải tạm dừng và chờ đợi. Do đó, luồng A bị chuyển sang trạng thái `WAITING`. Luồng A sẽ nằm chờ cho đến khi luồng B hoàn tất (đạt trạng thái `TERMINATED`) thì mới được đánh thức để tiếp tục thực thi đoạn code còn lại. 

**4. [Basic] Phương thức nào được sử dụng để kiểm tra trạng thái hiện tại của luồng đang thực thi?**
- **Mục đích của câu hỏi:** Xem trạng thái.
- **Giải thích / Trả lời:** `Thread.currentThread().getState()`. Hàm tĩnh `currentThread()` lấy ra đối tượng luồng hiện tại đang thực thi lệnh, sau đó phương thức `getState()` trả về trạng thái (Enum) hiện tại của luồng đó.

## 7. Exercises

- **Basic:** Tạo một `Thread` mới và in ra trạng thái của nó bằng `t.getState()` để thấy kết quả `NEW`. Sau đó gọi `t.start()` và cho luồng đó ngủ 1000ms bằng `Thread.sleep()`. Ở hàm `main`, in ra trạng thái luồng lúc này, bạn sẽ thấy `TIMED_WAITING`. Cuối cùng, sử dụng `t.join()` để chờ luồng kết thúc và in trạng thái lần cuối để thấy `TERMINATED`.
- **Implementation:** Viết mã mô phỏng trạng thái `BLOCKED`. Tạo hai luồng cùng gọi vào một khối lệnh `synchronized`. Luồng đầu tiên vào sẽ gọi `Thread.sleep()` để giữ khóa. Luồng thứ hai chạy sau sẽ bị chặn lại. In trạng thái của luồng thứ hai để quan sát được kết quả là `BLOCKED`.

## 8. References & Cross References
- **See Also:** [166-Creating-Threads.md](166-Creating-Threads.md), [167-Runnable.md](167-Runnable.md).
- **Prerequisites:** [163-Concurrency-Introduction.md](163-Concurrency-Introduction.md).
- **Official Documentation:** [Thread.State Enum (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html).
