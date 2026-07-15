```yaml
Difficulty: Medium
Prerequisites:
  - 181-ReentrantLock (Fairness)
  - 166-Creating-Threads (Thread Priority)
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Thường dùng để hỏi sâu về ReentrantLock Fair vs Non-Fair)
Production Importance: High (Nguyên nhân gây ra tình trạng Request bị Timeout vô lý dù Server đang rảnh rỗi)
Java Version:
  - N/A
```

# 205 - Chết đói CPU (Starvation)

## 1. Learning Objective (Mục tiêu học tập)
Giả sử bạn có một Thread dọn rác (garbage collector) chạy ngầm. Trạng thái của nó là `RUNNABLE`, nó không bị khóa `Deadlock`, cũng không bị xoay vòng `Livelock`. Tuy nhiên, nó vẫn không được thực thi trong một thời gian dài! Hiện tượng này được gọi là **Starvation (Chết đói tài nguyên)**.

Starvation xảy ra khi một Thread liên tục bị từ chối cấp phát tài nguyên CPU để thực thi, do CPU đã ưu tiên toàn bộ tài nguyên cho các Thread khác. Kết thúc bài học này, bạn sẽ nắm được 2 nguyên nhân chính gây ra tình trạng Starvation (thiết lập Thread Priority không hợp lý và sử dụng Unfair Lock), cùng với cách khắc phục bằng **Fair Lock (Khóa công bằng)** và phân tích đánh đổi về hiệu năng khi áp dụng cơ chế này.

## 2. Anatomy of Starvation (Giải phẫu hiện tượng Starvation)

**Định nghĩa:** Starvation (Chết đói tài nguyên) là hiện tượng một luồng (Thread) thường xuyên (hoặc vĩnh viễn) bị hệ điều hành (OS Scheduler) từ chối cấp phát CPU để thực thi.

**Nguyên nhân số 1: Thiết lập Thread Priority (Độ ưu tiên của luồng) không hợp lý**
Java cho phép thiết lập mức độ ưu tiên (Priority) cho một Thread từ 1 (`MIN_PRIORITY`) đến 10 (`MAX_PRIORITY`). 
Nhiều lập trình viên có thói quen thiết lập mức độ ưu tiên thấp (Priority = 1) cho các Thread làm nhiệm vụ dọn dẹp hệ thống, nhằm nhường CPU cho các Request chính. 
👉 Hậu quả: Nếu các Request chính (Priority = 5) liên tục được gửi đến server với số lượng lớn, hệ điều hành sẽ luôn ưu tiên CPU cho các Request này. Khi đó, Thread dọn dẹp ở mức ưu tiên thấp sẽ phải chờ đợi vô thời hạn và dẫn đến tình trạng Starvation.

**Nguyên nhân số 2: The Unfair Lock (Khóa không công bằng)**
Hãy xem xét đoạn mã sau:
```java
// Đây là cơ chế khóa mặc định của Java (Không công bằng - Unfair Lock)
ReentrantLock lock = new ReentrantLock(); // hoặc dùng từ khóa 'synchronized'

public void doWork() {
    lock.lock(); 
    try {
        // Thực thi các tác vụ nhanh chóng
    } finally {
        lock.unlock();
    }
}
```
**Tại sao cơ chế này lại gây ra Starvation?**
1. Giả sử có 100 Thread đang ở trạng thái chờ đợi được cấp khóa tại dòng `lock.lock()`. Thread `A` là luồng đã chờ lâu nhất (ví dụ: 10 phút).
2. Khi Thread hiện tại đang giữ khóa gọi `unlock()` để giải phóng khóa.
3. Đúng lúc đó, một Thread `B` hoàn toàn mới vừa được tạo và gọi `lock.lock()`.
4. JVM sẽ **cấp khóa ngay lập tức cho Thread `B`** mà không quan tâm đến 100 Thread khác đang chờ đợi trong hàng đợi!
👉 JVM ưu tiên cấp phát khóa cho Thread nào đang "tỉnh táo" (đang chạy) để tối ưu tốc độ xử lý. Do đó, Thread `A` sẽ phải tiếp tục chờ đợi. Nếu các luồng mới như `B` liên tục xuất hiện và chiếm khóa, `A` sẽ rơi vào trạng thái Starvation. Từ khóa `synchronized` của Java cũng hoạt động với cơ chế tương tự.

---

## 3. The Remedy: Fair Locks (Cách khắc phục bằng Khóa công bằng)

Cách khắc phục rất đơn giản: Bắt buộc JVM phải cấp khóa theo cơ chế **hàng đợi công bằng (First In First Out - FIFO)**. Thread nào đợi lâu nhất sẽ được cấp khóa trước tiên.

Không thể dùng `synchronized` để giải quyết vấn đề này vì nó luôn là khóa không công bằng. Chúng ta cần sử dụng `ReentrantLock` với tham số `fair = true`.

```java
// Tham số TRUE = Hàng đợi công bằng (Fair Lock)
ReentrantLock lock = new ReentrantLock(true); 

public void doWork() {
    lock.lock(); 
    try {
        // Thực thi tác vụ
    } finally {
        lock.unlock();
    }
}
```
👉 Bằng cách này, Thread `A` chắc chắn sẽ được cấp khóa trước Thread `B` (vì đã đến trước), từ đó chấm dứt tình trạng Starvation.

---

## 4. The Deadly Cost of Fairness (Cái giá của sự công bằng)

> [!CAUTION]
> TẠI SAO TẤT CẢ CÁC KHÓA TRONG JAVA (Bao gồm cả ReentrantLock lẫn synchronized) MẶC ĐỊNH ĐỀU LÀ KHÓA KHÔNG CÔNG BẰNG (UNFAIR LOCK)?

Bởi vì **Khóa công bằng (Fair Lock) có thể chạy chậm hơn hàng chục đến hàng trăm lần so với Khóa không công bằng (Unfair Lock)**!

**Lý do đằng sau sự sụt giảm hiệu năng:**
1. Khi sử dụng Fair Lock, một Thread `B` mới đến gọi `lock.lock()`. JVM kiểm tra và thấy Thread `A` đang ở trạng thái chờ (`BLOCKED` hoặc `WAITING`) trong hàng đợi.
2. JVM sẽ ngay lập tức đẩy Thread `B` vào trạng thái `BLOCKED` để nhường lượt cho `A`. Điều này tạo ra một pha **Context Switch (Chuyển đổi ngữ cảnh)** làm tốn kém rất nhiều tài nguyên CPU.
3. Sau đó, JVM tiến hành đánh thức Thread `A`. Quá trình đánh thức một Thread từ trạng thái ngủ sang trạng thái sẵn sàng chạy tiêu tốn khoảng **vài microseconds**.
4. Trong suốt khoảng thời gian vài microseconds chờ đợi Thread `A` tỉnh dậy, CPU hoàn toàn rảnh rỗi và không có Thread nào được thực thi. Đây là sự lãng phí chu kỳ CPU cực kỳ lớn.

**Ngược lại, với Unfair Lock (Khóa không công bằng):**
Khi Thread `B` tiến vào và thấy khóa đang trống (do Thread `A` chưa kịp tỉnh dậy để nhận khóa), Thread `B` sẽ lập tức lấy khóa và thực thi mã ngay. CPU hoàn toàn không bị bỏ trống bất kỳ khoảnh khắc nào.

👉 Mặc định, Java chấp nhận việc một số Thread có thể phải chờ đợi lâu hơn đôi chút để đổi lấy **hiệu suất tổng thể (throughput) cao nhất** cho toàn bộ hệ thống. Bạn chỉ nên dùng `Fair Lock` khi yêu cầu nghiệp vụ bắt buộc các giao dịch (transaction) phải được xử lý theo đúng thứ tự tuyệt đối (First In First Out), chẳng hạn như hệ thống đấu giá.

---

## 5. Interview Questions

**1. [Deep] Tại sao hệ điều hành (OS) không thiết kế một cơ chế để tự động phát hiện một Thread đang bị Starvation và tự động tăng Priority của nó lên để giải cứu? Nếu có, tại sao Starvation vẫn xảy ra trong Java?**
- **Mục đích của câu hỏi:** Kiểm tra sự am hiểu về cách OS Scheduler hoạt động và bản chất nguyên nhân thực sự gây ra Starvation trong Java.
- **Giải thích / Trả lời:** Trên thực tế, hầu hết các hệ điều hành hiện đại (Windows, Linux) **ĐÃ CÓ** cơ chế này! Nó được gọi là **Priority Aging (Lão hóa độ ưu tiên)**. Khi OS Scheduler thấy một luồng phải chờ quá lâu (kể cả khi nó có mức độ ưu tiên thấp), hệ điều hành sẽ tự động nâng tạm thời mức độ ưu tiên của luồng đó lên để nó được thực thi. Sau khi chạy xong, độ ưu tiên lại được hạ về mức cũ.
Tuy nhiên, trong môi trường đa luồng của Java, việc một Thread bị "chết đói" thường không xuất phát từ mức Priority thấp, mà đến từ việc **tranh giành khóa (Unfair Lock)**. Khi một Thread bị đẩy vào trạng thái `BLOCKED` hoặc `WAITING` để chờ khóa, Priority của nó dù có được tăng lên mức 10 thì nó cũng không thể thực thi cho đến khi luồng giữ khóa nhả khóa ra. Quyền quyết định đánh thức Thread nào hoàn toàn thuộc về bộ quản lý Lock (Monitor) của JVM, và mặc định bộ quản lý này sử dụng thuật toán không công bằng. JVM không hỗ trợ cơ chế Aging cho quá trình tranh chấp khóa!

**2. [System Design] Có nên sử dụng `ReentrantLock(true)` (Fair Lock) để đồng bộ hóa truy cập vào một đối tượng dữ liệu chia sẻ (ví dụ: in-memory cache) của ứng dụng Web, nhằm đảm bảo mọi request đều được phục vụ công bằng hay không? Hậu quả sẽ là gì?**
- **Mục đích của câu hỏi:** Đánh giá khả năng tối ưu hiệu suất (Throughput) của hệ thống.
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG TRỪ KHI NGHIỆP VỤ BẮT BUỘC! Việc áp dụng Fair Lock ở đây sẽ khiến **thông lượng (Throughput) của toàn bộ hệ thống sụt giảm thảm hại (có thể giảm từ 10 đến 100 lần)**. 
Nguyên nhân là để đảm bảo tính công bằng, mọi Thread đến sau đều phải bị đẩy vào trạng thái `BLOCKED` nếu có Thread khác đang chờ trước đó. Quá trình tạm dừng (Context Switch Out) và đánh thức (Context Switch In) tiêu tốn một lượng khổng lồ chu kỳ CPU. Trong thời gian chờ đánh thức, CPU bị bỏ rỗng vô ích. 
Trái lại, với Unfair Lock, một Request mới đến có thể đoạt khóa ngay lập tức và thực thi mà không mất chi phí Context Switch, giúp CPU liên tục làm việc ở hiệu suất cao. Bạn chỉ nên dùng Fair Lock khi nghiệp vụ yêu cầu tính thứ tự nghiêm ngặt (ví dụ: hàng đợi lệnh giao dịch chứng khoán, ai đến trước khớp lệnh trước).

## 7. Exercises

- **Basic:** Tạo một class có tên `FairVsUnfairDemo`. Viết một tác vụ `Runnable` thực thi một vòng lặp 10 lần. Trong mỗi lần lặp, tiến hành lấy khóa bằng `lock.lock()`, in ra màn hình thông điệp `Tên của Thread - Vòng lặp số X`, sau đó giải phóng khóa bằng `lock.unlock()`. Khởi tạo 5 Thread chạy chung tác vụ này. Chạy thử chương trình với `new ReentrantLock(false)` (khóa mặc định). Quan sát kết quả output để thấy có những Thread sẽ in liên tục 10 dòng (do vừa nhả khóa ra lại lập tức đoạt lại được ngay). Sau đó, chuyển sang dùng `new ReentrantLock(true)` (khóa công bằng), chạy lại chương trình và quan sát sự thay đổi. Bạn sẽ thấy 5 luồng lần lượt thay phiên nhau in output một cách rất đều đặn.
- **Implementation:** Xây dựng một class tên là `StarvationCreator`. Viết code sinh ra 1 Thread chuyên làm nhiệm vụ ghi log (đặt tên là `Logger`), thiết lập độ ưu tiên cho nó ở mức `Thread.MIN_PRIORITY`. Tiếp theo, tạo ra 5 Thread khác (đặt tên là `Worker`) và thiết lập Priority của chúng là `Thread.MAX_PRIORITY`. Cho cả 6 Thread này cùng tranh giành một khóa chung bằng khối lệnh `synchronized`. Luồng nào lấy được khóa sẽ in tên của mình ra màn hình. Khi chạy thử chương trình, bạn sẽ thấy Thread `Logger` gần như không thể in được bất kỳ dòng nào, vì nó liên tục bị chiếm quyền tranh khóa bởi 5 Thread `Worker` (đây chính là ví dụ thực tế của Starvation).

## 8. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [166-Creating-Threads.md](166-Creating-Threads.md).
- **Prerequisites:** [Context Switch].
- **Official Documentation:** [Starvation and Livelock (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/essential/concurrency/starvelive.html).
