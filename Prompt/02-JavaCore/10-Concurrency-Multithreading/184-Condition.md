```yaml
Difficulty: Advanced
Prerequisites:
  - 181-ReentrantLock
  - Cơ chế Wait/Notify Cơ Bản
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Chốt chặn kinh điển của bài toán Nhà sản xuất - Người tiêu dùng)
Production Importance: High (Nền tảng của BlockingQueue và các cấu trúc dữ liệu đồng bộ)
Java Version:
  - 1.5
```

# 184 - Condition Variables (Biến Điều Kiện)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu một Producer (người sản xuất) thấy bộ đệm (buffer) đã đầy, luồng đó không thể cứ liên tục kiểm tra (vòng lặp spin-lock tốn CPU) mà cần phải chuyển sang trạng thái chờ (WAITING). Khi Consumer (người tiêu dùng) lấy bớt phần tử, Consumer cần phải gửi tín hiệu đánh thức Producer tiếp tục làm việc. 
Trước đây, Java sử dụng `Object.wait()` và `Object.notify()` nhưng phương pháp này gặp phải một hạn chế lớn: chỉ có một hàng đợi chờ (wait-set) duy nhất, dễ dẫn đến việc đánh thức nhầm luồng (ví dụ: đánh thức một Consumer khác thay vì Producer).
**`java.util.concurrent.locks.Condition`** ra đời và kết hợp với `ReentrantLock` để giải quyết triệt để vấn đề này. Kết thúc bài này, bạn sẽ nắm rõ cách chia các luồng chờ thành nhiều hàng đợi riêng biệt (multiple wait-sets). Nắm vững cách thiết kế hàng đợi đồng bộ (bounded buffer), hiểu sâu về hiện tượng đánh thức giả (spurious wakeup), và lý do tại sao `await()` luôn phải được đặt trong một vòng lặp `while`.

## 2. The Tragedy of `Object.wait/notify` (Hạn Chế Của `Object.wait/notify`)

Với khóa `synchronized`, mọi Thread khi bị yêu cầu chờ (`wait()`) đều được đưa vào chung một hàng đợi chờ duy nhất (Single Wait-Set).
**Vấn đề xảy ra:** 
- Khi Consumer lấy hết dữ liệu (bộ đệm trống), Consumer gọi `notify()` với kỳ vọng sẽ đánh thức Producer sản xuất thêm dữ liệu.
- Tuy nhiên, lệnh `notify()` chỉ chọn ngẫu nhiên một Thread trong hàng đợi chờ để đánh thức. Do Producer và các Consumer khác đều nằm chung một hàng đợi, nó có thể đánh thức nhầm một Consumer khác.
- Consumer vừa thức dậy kiểm tra thấy bộ đệm vẫn trống lại tiếp tục chờ. Trong khi đó, Producer đáng lẽ cần được đánh thức thì vẫn tiếp tục ngủ!
👉 Hệ quả: Có thể dẫn đến tình trạng treo hệ thống (deadlock) do các luồng cần thiết không được đánh thức.

---

## 3. The `Condition` Salvation (Giải Pháp Phân Chia Hàng Đợi Bằng `Condition`)

Khi `ReentrantLock` được giới thiệu, nó cung cấp một tính năng mạnh mẽ: **Một khóa có thể tạo ra nhiều hàng đợi chờ khác nhau!**
Bằng cách sử dụng phương thức: `lock.newCondition()`.

```java
Lock lock = new ReentrantLock();

// Tạo ra 2 hàng đợi chờ tách biệt hoàn toàn
Condition phongCuaDauBep = lock.newCondition(); // Hàng đợi chờ cho Producer
Condition phongCuaKhachHang = lock.newCondition(); // Hàng đợi chờ cho Consumer
```
- Khi Consumer lấy dữ liệu xong ➔ Gọi `phongCuaDauBep.signal()`. Chắc chắn 100% sẽ đánh thức đúng Producer.
- Khi Producer thêm dữ liệu xong ➔ Gọi `phongCuaKhachHang.signal()`. Chắc chắn đánh thức đúng Consumer. 
Điều này giúp giải quyết bài toán đồng bộ luồng một cách chính xác và tối ưu hiệu suất!

---

## 4. The 3 Divine Spells (Ba Phương Thức Cốt Lõi Của Condition)

- `await()`: Yêu cầu Thread đang giữ khóa (Lock) nhả khóa ra và chuyển sang trạng thái chờ (WAITING) cho đến khi nhận được tín hiệu.
- `signal()`: Đánh thức ngẫu nhiên một Thread đang chờ trong hàng đợi của Condition tương ứng. Thread được đánh thức sẽ thoát khỏi trạng thái chờ và cạnh tranh lại để giành khóa.
- `signalAll()`: Đánh thức tất cả các Thread đang chờ trong hàng đợi của Condition. Các Thread này sẽ cùng nhau cạnh tranh khóa để tiếp tục thực thi (cần cẩn thận khi sử dụng để tránh hiện tượng thắt cổ chai).

---

## 5. The Spurious Wakeup Phantom (Hiện Tượng Đánh Thức Giả Và Vòng Lặp While Bắt Buộc)

> [!CAUTION]
> **Tại sao lập trình viên luôn phải đặt `await()` trong vòng lặp `while` mà tuyệt đối không được dùng lệnh `if`?**

**Hiện Tượng Đánh Thức Giả (Spurious Wakeup):**
Trên các hệ điều hành như Linux, Windows (dựa trên POSIX Threads), tồn tại một cơ chế gọi là đánh thức giả (Spurious Wakeup). Một Thread đang ở trạng thái chờ bởi lệnh `await()`, **mặc dù không có ai gọi lệnh `signal()`, nó vẫn có thể đột nhiên tự tỉnh dậy do tín hiệu ngầm hoặc nhiễu của hệ điều hành!**

Nếu bạn sử dụng lệnh `if` để kiểm tra điều kiện chờ:
```java
// CODE NGUY HIỂM!
if (count == 0) {
    phongCuaKhachHang.await(); 
}
// Nếu bị Spurious Wakeup, Thread sẽ tỉnh dậy (dù count vẫn bằng 0). 
// Nó sẽ tiếp tục chạy xuống dưới và thực hiện thao tác rút dữ liệu, dẫn đến lỗi NullPointerException hoặc IndexOutOfBoundsException làm gián đoạn ứng dụng!
```

**MẪU CODE BẮT BUỘC (The Mandatory While-Loop Pattern):**
```java
lock.lock();
try {
    // Phải đặt điều kiện trong vòng lặp while
    while (count == 0) { 
        phongCuaKhachHang.await(); 
        // Nếu xảy ra Spurious Wakeup, Thread tỉnh dậy nhưng sẽ quay lại kiểm tra điều kiện của vòng lặp while.
        // Thấy count vẫn bằng 0, nó sẽ tự động gọi await() và tiếp tục chờ một cách an toàn.
    }
    // Ở dưới này mới chắc chắn điều kiện (count > 0) đã được thỏa mãn để xử lý tiếp.
} finally {
    lock.unlock();
}
```

---

## 6. Real-World Architecture (Mẫu Thiết Kế BoundedBuffer)

Dưới đây là kiến trúc cốt lõi của lớp `ArrayBlockingQueue` trong thực tế. Nó cho thấy cách sử dụng `ReentrantLock` cùng với các biến `Condition` để quản lý luồng đồng bộ:

```java
class ChiecGioHang {
    final Lock lock = new ReentrantLock();
    final Condition notFull  = lock.newCondition();  // Hàng đợi cho Producer
    final Condition notEmpty = lock.newCondition();  // Hàng đợi cho Consumer
    final Object[] items = new Object[100];
    int putptr, takeptr, count;

    public void put(Object x) throws InterruptedException {
        lock.lock();
        try {
            // ĐẦY HÀNG? Producer phải chờ
            while (count == items.length) 
                notFull.await(); 
            
            // Còn chỗ ➔ Thêm dữ liệu
            items[putptr] = x;
            if (++putptr == items.length) putptr = 0;
            count++;
            
            // Có dữ liệu mới? Đánh thức Consumer!
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    public Object take() throws InterruptedException {
        lock.lock();
        try {
            // HẾT SẠCH DATA? Consumer phải chờ
            while (count == 0) 
                notEmpty.await(); 
            
            // Có dữ liệu ➔ Lấy ra
            Object x = items[takeptr];
            if (++takeptr == items.length) takeptr = 0;
            count--;
            
            // Trống 1 chỗ? Đánh thức Producer!
            notFull.signal();
            return x;
        } finally {
            lock.unlock();
        }
    }
}
```
👉 Thiết kế này giúp chia rẽ rõ ràng đối tượng cần đánh thức, tránh đánh thức sai luồng và loại bỏ hoàn toàn hiện tượng deadlock.

---

## 7. Interview Questions

**1. [Deep] Chuyện gì sẽ xảy ra nếu thay vì gọi `Condition.await()`, lập trình viên gọi nhầm thành `Condition.wait()`?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về API shadowing và việc nhầm lẫn với phương thức cơ sở của Object.
- **Giải thích / Trả lời:** Gọi `Condition.wait()` sẽ gây ra lỗi runtime `IllegalMonitorStateException`. Phương thức `wait()` là phương thức của `Object.java` và yêu cầu Thread phải giữ khóa monitor truyền thống (synchronized). `Condition` hoạt động cùng với cơ chế khóa của `ReentrantLock`, do đó lệnh `wait()` cổ điển sẽ không nhận diện được khóa này và báo lỗi. Luôn phải chú ý gọi đúng `await()`.

**2. [System Design] Nên ưu tiên sử dụng `signal()` hay `signalAll()` khi cần đánh thức luồng, và tại sao?**
- **Mục đích của câu hỏi:** Đánh giá khả năng tối ưu hóa việc đánh thức (Wake-up Throttling) và giảm tải Context-Switch.
- **Giải thích / Trả lời:** Nên ưu tiên sử dụng `signal()`. Lệnh `signal()` chỉ đánh thức một Thread duy nhất, giúp giảm đáng kể chi phí Context-Switch của hệ điều hành. Nếu có 10,000 Consumer đang chờ, việc gọi `signalAll()` sẽ đánh thức cả 10,000 luồng. Hàng ngàn luồng này sẽ đồng loạt thức dậy cạnh tranh khóa, nhưng chỉ 1 luồng thành công lấy được dữ liệu, 9,999 luồng còn lại sẽ thất bại và tiếp tục gọi `await()`. Quá trình này gây lãng phí tài nguyên CPU cực lớn (hiện tượng Thundering Herd). Chỉ dùng `signalAll()` khi logic yêu cầu thay đổi điều kiện ảnh hưởng tích cực đến nhiều Thread cùng lúc.

## 8. Exercises

- **Basic:** Tự triển khai lại cấu trúc `BoundedBuffer` ở trên. Cố tình thay vòng lặp `while(count == 0)` bằng điều kiện `if(count == 0)` và cho nhiều luồng Producer/Consumer chạy song song với cường độ cao. Hãy quan sát trên console để thấy lỗi `IndexOutOfBoundsException` sẽ xảy ra do xung đột đa luồng và Spurious Wakeup gây ra.
- **Implementation:** Xây dựng một class in ra chuỗi đa luồng theo đúng thứ tự. Có 3 luồng, mỗi luồng phụ trách in "A", "B", "C" xoay vòng liên tục ("A B C A B C..."). Sử dụng một `ReentrantLock` với 3 biến `Condition` (`roomA`, `roomB`, `roomC`) để luân phiên điều phối tín hiệu: luồng A in xong gọi `roomB.signal()`, luồng B in xong gọi `roomC.signal()`, v.v.

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** [81-BlockingQueue.md](../05-Collections-Framework/81-BlockingQueue.md).
- **Official Documentation:** [Condition Interface (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html).
