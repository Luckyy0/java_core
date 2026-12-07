```yaml
Difficulty: Extreme
Prerequisites:
  - 182-ReadWriteLock
  - Tư duy Non-Blocking (Lock-Free)
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Hỏi ở mức Senior / Expert Java 8+)
Production Importance: High (Kỹ thuật quan trọng để tối ưu caching và hiệu năng trong Java)
Java Version:
  - 1.8
```

# 183 - StampedLock (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `ReadWriteLock` (bài 182) giúp tối ưu hiệu năng đọc, thì nó lại có một điểm yếu tiềm ẩn: **Starvation (Bỏ đói thread ghi)**. Nếu có quá nhiều thread đọc liên tục giữ khóa, thread ghi có thể bị chặn vô thời hạn và không bao giờ lấy được khóa để cập nhật dữ liệu.

Từ Java 8, JDK cung cấp một công cụ mạnh mẽ hơn: **`StampedLock`**. 
Sau bài học này, bạn sẽ nắm vững cơ chế **Khóa lạc quan (Optimistic Reading)** giúp đọc dữ liệu cực nhanh mà không cần block bất kỳ thread nào. Bạn cũng sẽ hiểu rõ kỹ thuật xác thực dấu (stamp validation), cũng như cách chuyển đổi linh hoạt giữa các trạng thái: Đọc lạc quan ➔ Đọc bi quan ➔ Khóa ghi một cách tối ưu.

## 2. Vấn Đề Starvation (Bỏ Đói Thread Ghi)

Giả sử bạn cần cập nhật dữ liệu:
- Dùng `ReadWriteLock`, bạn yêu cầu khóa ghi (Write Lock). 
- Hệ thống báo: "Đang có 3 thread đọc đang giữ khóa. Hãy chờ đến khi chúng đọc xong".
- Trong quá trình bạn chờ, lại có thêm hàng nghìn thread đọc khác tiếp tục yêu cầu khóa đọc (do `ReadWriteLock` cho phép nhiều người đọc cùng lúc).
- Dẫn đến tình trạng luồng đọc liên tục chiếm dụng khóa. Thread ghi bị "bỏ đói" (starvation), phải chờ đợi vô thời hạn, gây treo luồng cập nhật dữ liệu và ảnh hưởng hệ thống.

---

## 3. Ba Chế Độ Khóa Của StampedLock

`StampedLock` hoạt động bằng cách trả về một con số kiểu `long` gọi là `stamp` (dấu) mỗi khi bạn yêu cầu một thao tác khóa. Giá trị `stamp` này được dùng để giải phóng khóa hoặc kiểm tra tính hợp lệ của dữ liệu sau này.

Nó hỗ trợ 3 chế độ (modes):

### Chế Độ 1: Ghi (Writing)
- Cú pháp: `long stamp = lock.writeLock();`
- Giống khóa ghi thông thường: Độc quyền chiếm giữ khóa, chặn tất cả các thread đọc và thread ghi khác. Chỉ duy nhất một thread được phép thay đổi dữ liệu. Sau khi hoàn tất, dùng `unlockWrite(stamp)` để giải phóng khóa.

### Chế Độ 2: Đọc Bi Quan (Pessimistic Reading)
- Cú pháp: `long stamp = lock.readLock();`
- Giống với khóa đọc của `ReadWriteLock`. Cho phép nhiều thread cùng đọc dữ liệu, nhưng sẽ chặn các thread ghi. Trạng thái này an toàn nhưng vẫn có nguy cơ gây ra starvation cho thread ghi nếu số lượng thread đọc quá lớn.

### Chế Độ 3: Đọc Lạc Quan (Optimistic Reading)
Đây là cơ chế cốt lõi giúp tối ưu hiệu năng của `StampedLock`.
- Cú pháp: `long stamp = lock.tryOptimisticRead();`
- Khác biệt lớn nhất: **Thao tác này hoàn toàn không thực sự khóa bất cứ thứ gì!** Thread đọc sẽ lấy trực tiếp giá trị `stamp` hiện tại và tiếp tục đọc dữ liệu mà không cần block.
- Nó cũng **không chặn thread ghi**. Nếu trong lúc một thread đang đọc lạc quan mà có thread khác muốn ghi, hệ thống sẽ cấp quyền cho thread ghi ngay lập tức mà không bắt nó phải chờ. Điều này giải quyết triệt để vấn đề starvation.

---

## 4. Cơ Chế Xác Thực (Validation) Trong Khóa Lạc Quan

**Vấn đề:** 
Vì `tryOptimisticRead` không thực sự chặn thread ghi, nên có khả năng trong lúc luồng A đang đọc nhiều biến dữ liệu, luồng B xen vào thay đổi giá trị của một phần các biến đó. Điều này có thể khiến luồng A đọc phải một trạng thái dữ liệu không nhất quán (data inconsistency).

👉 **Giải pháp: Bắt buộc sử dụng hàm `validate()`**
Nguyên tắc của "Lạc quan" là: "Cứ tiến hành đọc dữ liệu, sau đó kiểm tra lại giá trị `stamp` xem trong lúc mình đọc, có thread nào khác thực hiện khóa ghi (Write Lock) làm thay đổi dữ liệu hay không".

**Mẫu code kinh điển của StampedLock:**
```java
public class BalanceData {
    private double balance = 1000;
    private final StampedLock sl = new StampedLock();

    public double getBalanceOptimistic() {
        // 1. Lấy stamp cho phép đọc lạc quan (Không khóa ai cả)
        long stamp = sl.tryOptimisticRead();
        
        // 2. Sao chép dữ liệu vào biến local
        // (Lúc này có thể có luồng write xen vào sửa dữ liệu)
        double currentBalance = balance; 

        // 3. XÁC THỰC LẠI STAMP
        // Hàm validate trả về false NẾU VÀ CHỈ NẾU đã có một luồng khác lấy được writeLock kể từ lúc tryOptimisticRead được gọi.
        if (!sl.validate(stamp)) {
            // Lạc quan thất bại (có luồng khác đã thay đổi dữ liệu). 
            // ➔ Chuyển sang dùng ĐỌC BI QUAN (Pessimistic Read) để đảm bảo tính chính xác.
            stamp = sl.readLock(); 
            try {
                currentBalance = balance; // Lúc này đã có khóa đọc an toàn, không sợ bị ghi đè
            } finally {
                sl.unlockRead(stamp);
            }
        }
        
        // Trả về dữ liệu chính xác
        return currentBalance; 
    }
}
```

---

## 5. Converting Lock Modes (Chuyển Đổi Chế Độ Khóa)

Trong `ReadWriteLock`, việc nâng cấp (upgrading) từ khóa đọc lên khóa ghi rất dễ gây ra deadlock. `StampedLock` hỗ trợ hàm `tryConvertToWriteLock(stamp)` để thử nâng cấp. Nếu thành công, nó trả về một `stamp` mới (khác 0). Nếu thất bại, nó trả về `0L` thay vì gây treo deadlock, giúp bạn chủ động viết code xử lý nhả khóa cũ và xin khóa ghi mới.

```java
public void upgradeExample() {
    long stamp = lock.readLock(); // Đang giữ khóa đọc
    try {
        while (balance < 500) {
            // Thử nâng cấp lên khóa ghi
            long ws = lock.tryConvertToWriteLock(stamp); 
            if (ws != 0L) { 
                // Nâng cấp thành công
                stamp = ws; // Cập nhật stamp hiện tại sang stamp ghi
                balance += 100; // Thay đổi dữ liệu
                break;
            } else {
                // Nâng cấp thất bại do có luồng khác đang giữ khóa
                // Phải nhả khóa đọc ra và xin lại khóa ghi từ đầu
                lock.unlockRead(stamp);
                stamp = lock.writeLock(); // Đợi để lấy khóa ghi an toàn
            }
        }
    } finally {
        lock.unlock(stamp); // Hàm unlock chung, tự động nhận diện khóa đang giữ dựa vào stamp
    }
}
```

---

## 6. Interview Questions

**1. Tại sao `StampedLock` không implement interface `Lock` hoặc `ReadWriteLock`, và nó có hỗ trợ Reentrancy (tái gia nhập) không?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về đặc tính quan trọng nhất của `StampedLock` là không hỗ trợ Reentrancy.
- **Giải thích / Trả lời:** Điểm đặc trưng của `StampedLock` là **nó hoàn toàn không hỗ trợ reentrancy (không có tính tái gia nhập)**. 
Nếu một thread vừa xin thành công `writeLock()`, và trong quá trình thực thi, thread đó lại tiếp tục gọi `writeLock()` một lần nữa (ví dụ do đệ quy hoặc gọi hàm lồng nhau), chính thread đó sẽ tự chặn bản thân (deadlock). Việc loại bỏ logic theo dõi tính reentrancy giúp `StampedLock` giảm chi phí tính toán đi rất nhiều, mang lại tốc độ thực thi vượt trội. Tuy nhiên, lập trình viên phải tự cẩn trọng không gọi lồng các hàm khóa.

**2. Có nên thay thế hoàn toàn `ReentrantReadWriteLock` bằng `StampedLock` ở mọi nơi không? Trade-off của việc sử dụng đọc lạc quan là gì?**
- **Mục đích của câu hỏi:** Đánh giá kỹ năng System Design và đánh giá ưu/nhược điểm (trade-off) giữa retry cost và locking.
- **Giải thích / Trả lời:** Hoàn toàn không nên lạm dụng `StampedLock`. 
Cơ chế đọc lạc quan yêu cầu hàm `validate()`. Nếu hệ thống có số lượng tác vụ ghi quá lớn (write-heavy), `validate()` sẽ liên tục trả về `false`, khiến thread đọc phải fallback về chế độ Đọc bi quan (`readLock()`). Việc thực hiện các thao tác xác thực và thử lại nhiều lần (retry) sẽ tiêu tốn đáng kể tài nguyên CPU. `StampedLock` chỉ thực sự tỏa sáng trong các kịch bản **tỉ lệ đọc vượt trội hơn ghi (read-mostly)** và yêu cầu hiệu năng tối đa, ví dụ như cache cấu hình, bộ nhớ trong (in-memory caching), nơi mà dữ liệu được đọc hàng triệu lần nhưng thỉnh thoảng mới bị cập nhật một lần.

**3. Khi gọi `long stamp = sl.tryOptimisticRead()`, có trường hợp nào hàm này trả về giá trị `0L` không? Ý nghĩa của nó là gì?**
- **Mục đích của câu hỏi:** Hiểu về giá trị trả về của các hàm kiểm tra trạng thái khóa.
- **Giải thích / Trả lời:** Có, hàm có thể trả về `0L`. 
Điều này xảy ra nếu ngay tại thời điểm bạn gọi `tryOptimisticRead()`, đang có một thread khác nắm giữ khóa ghi (Write Lock). Trả về `0L` nghĩa là không thể thiết lập phiên đọc lạc quan hợp lệ lúc này. Việc sử dụng `0L` cho hàm `validate(stamp)` ngay sau đó cũng sẽ trả về `false`. Do đó, quy trình fallback về sử dụng khóa đọc bi quan vẫn sẽ hoạt động trơn tru.

## 7. Exercises

- **Basic:** Tạo một chương trình sử dụng `StampedLock`. Viết luồng đọc sử dụng phương pháp Đọc lạc quan (`tryOptimisticRead`) để lấy dữ liệu. Mô phỏng việc xử lý dữ liệu lâu bằng cách dùng `Thread.sleep` ngắn ngay sau khi lấy biến nội bộ. Cùng lúc đó, sinh ra một luồng thứ 2 gọi `writeLock()` để cập nhật dữ liệu. In ra console kết quả của hàm `validate()` (sẽ ra `false`). Viết logic chuyển hướng (fallback) về khóa đọc bi quan để lấy đúng dữ liệu.
- **Implementation:** Viết một cơ chế cache nội bộ có sử dụng hàm nâng cấp khóa `tryConvertToWriteLock()`. Xử lý đúng kịch bản hàm nâng cấp trả về `0L` bằng cách nhả khóa đọc (`unlockRead`), đợi lấy khóa ghi (`writeLock`), thực hiện ghi và đảm bảo dữ liệu luôn được an toàn trong block `finally`.

## 8. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [182-ReadWriteLock.md](182-ReadWriteLock.md).
- **Prerequisites:** Tư duy Non-Blocking (Lock-Free), Kháng contention.
- **Official Documentation:** [StampedLock API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/StampedLock.html).
