```yaml
Difficulty: Medium
Prerequisites:
  - 181-ReentrantLock
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Chốt chặn tối ưu Caching và Database)
Production Importance: High (Tối ưu tốc độ nhóm ứng dụng nặng đọc (Read-heavy))
Java Version:
  - 1.5
```

# 182 - Cơ chế phân cấp khóa Đọc - Ghi (ReadWriteLock) (Bản bách khoa toàn thư)

## 1. Learning Objective (Mục tiêu học tập)
Giả sử một bảng Tin tức có 1.000.000 người đọc cùng một lúc, nhưng chỉ có 1 tác giả thỉnh thoảng cập nhật bài viết (ghi). Nếu bạn sử dụng cơ chế khóa độc quyền như `ReentrantLock` thông thường, thì khi một người đang đọc, 999.999 người khác sẽ bị chặn lại (chỉ đọc dữ liệu nhưng cũng tự khóa lẫn nhau). Điều này làm giảm hiệu suất hệ thống một cách nghiêm trọng.

Interface **`ReadWriteLock`** ra đời để giải quyết bài toán cho các hệ thống "Nhiều đọc, ít ghi". Kết thúc bài này, bạn sẽ nắm được nguyên tắc hoạt động cốt lõi: Cho phép nhiều luồng cùng đọc dữ liệu tại một thời điểm, nhưng ngăn chặn hoàn toàn việc đọc khi có một luồng đang ghi. Đồng thời, bạn sẽ hiểu rõ về rủi ro hạ cấp và nâng cấp khóa: **Hạ cấp khóa (Downgrading) được cho phép, nhưng nâng cấp khóa (Upgrading) sẽ dẫn đến Deadlock!**

## 2. The Core Concept (Tư duy cốt lõi về tách biệt khóa)

Cấu trúc khóa độc quyền (Exclusive Lock như `ReentrantLock` hay `synchronized`) làm giảm hiệu năng của hệ thống vì gộp chung cả thao tác đọc (không thay đổi dữ liệu) và thao tác sửa (thay đổi dữ liệu) vào cùng một cơ chế khóa.

`java.util.concurrent.locks.ReadWriteLock` giải quyết vấn đề này bằng cách tách biệt cơ chế khóa thành 2 thành phần độc lập:
```java
public interface ReadWriteLock {
    Lock readLock();   // Khóa dành riêng cho luồng đọc (Read Lock).
    Lock writeLock();  // Khóa dành riêng cho luồng ghi (Write Lock).
}
```
Lớp triển khai phổ biến nhất của interface này là `ReentrantReadWriteLock`.

---

## 3. The Grand Rules of Engagement (3 quy tắc tương tác cốt lõi)

Hãy tưởng tượng dữ liệu là một chiếc bảng đen, còn Thread là các học sinh. Hệ điều hành và JVM quản lý cơ chế khóa này thông qua 3 quy tắc sau:

### 1. Quy tắc đọc đồng thời (Đọc - Đọc không xung đột)
- Nếu không có luồng nào đang giữ khóa ghi (KHÔNG CÓ AI ĐANG SỬA DỮ LIỆU), hàng ngàn luồng khác có quyền cùng lúc gọi `readLock.lock()` và **đồng thời đọc dữ liệu mà không bị chặn lại!** (Hoàn toàn không bị blocked, tối ưu hóa tốc độ đọc dữ liệu).

### 2. Quy tắc độc quyền ghi (Đọc - Ghi xung đột)
- Nếu ĐANG CÓ BẤT KỲ LUỒNG NÀO giữ khóa đọc, luồng yêu cầu khóa ghi thông qua `writeLock.lock()` sẽ bị đưa vào trạng thái chờ (Blocked). Luồng ghi PHẢI ĐỢI CHO ĐẾN KHI tất cả các luồng đọc đều đã gọi `unlock()` và giải phóng khóa. Khi đó, luồng ghi mới được phép thay đổi dữ liệu (đảm bảo tính nhất quán của dữ liệu).

### 3. Quy tắc độc quyền tuyệt đối (Ghi - Ghi và Ghi - Đọc xung đột)
- Khi một luồng đã giành được khóa ghi `writeLock.lock()`, TOÀN BỘ các luồng khác đều bị chặn. Bất kỳ luồng nào muốn ghi thêm hoặc luồng nào muốn đọc `readLock.lock()` ĐỀU PHẢI CHỜ (Blocked). Sau khi luồng ghi hoàn tất công việc, cập nhật dữ liệu và gọi `writeLock.unlock()`, các luồng đang chờ mới được phép tiếp tục tiến trình của mình.

---

## 4. Code Implementation (Triển khai code bộ đệm Cache)

Cấu trúc xây dựng một bộ đệm (Cache) tối ưu hiệu suất sử dụng ReadWriteLock:
```java
public class DictionaryCache {
    private final Map<String, String> cache = new HashMap<>();
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    
    private final Lock rLock = rwLock.readLock(); // Khóa đọc
    private final Lock wLock = rwLock.writeLock(); // Khóa ghi

    public String readData(String key) {
        rLock.lock(); // Nhiều luồng có thể vào cùng lúc
        try {
            return cache.get(key);
        } finally {
            rLock.unlock();
        }
    }

    public void writeData(String key, String value) {
        wLock.lock(); // Chặn tất cả luồng đọc và luồng ghi khác
        try {
            cache.put(key, value);
        } finally {
            wLock.unlock();
        }
    }
}
```

---

## 5. The Lock Downgrading and Upgrading Death Trap (Cạm bẫy khi nâng/hạ cấp khóa)

> [!CAUTION]
> Câu hỏi nâng cao: Nếu một Thread đang giữ khóa đọc, phát hiện dữ liệu cần cập nhật, nó có thể trực tiếp gọi `writeLock.lock()` để nâng cấp lên khóa ghi ngay lúc đó được không?

### Hành vi BỊ CẤM: Upgrading (Nâng cấp khóa) - Dẫn đến Deadlock!
Giả sử Thread-1 và Thread-2 CÙNG ĐANG GIỮ `readLock`.
Thread-1 quyết định muốn sửa dữ liệu nên gọi `writeLock.lock()`.
**Cơ chế hoạt động:** Khóa ghi chỉ được cấp khi KHÔNG CÓ luồng nào đang giữ khóa đọc. Hiện tại Thread-2 vẫn đang giữ khóa đọc, do đó Thread-1 sẽ bị đưa vào trạng thái chờ (Blocked).
Nếu Thread-2 cũng có ý định nâng cấp lên khóa ghi và gọi `writeLock.lock()`, cả hai luồng sẽ chờ đợi lẫn nhau vĩnh viễn không thể giải phóng khóa ➔ DẪN ĐẾN DEADLOCK NGAY LẬP TỨC!
👉 **NGUYÊN TẮC:** Khi đang giữ khóa đọc, NẾU MUỐN SỬA DỮ LIỆU, BẠN PHẢI GIẢI PHÓNG KHÓA ĐỌC bằng `rLock.unlock()` trước, sau đó mới yêu cầu cấp khóa ghi bằng `wLock.lock()`.

### Hành vi ĐƯỢC PHÉP: Downgrading (Hạ cấp khóa)
Khi một luồng đang giữ khóa ghi `writeLock`, nó được phép gọi thêm `readLock.lock()` để lấy khóa đọc, sau đó mới gọi `writeLock.unlock()` để giải phóng khóa ghi. Cơ chế này gọi là hạ cấp khóa (Downgrading). Điều này đảm bảo rằng luồng hiện tại vẫn giữ quyền đọc và nhìn thấy dữ liệu chính xác mà nó vừa cập nhật, trong khi cho phép các luồng khác bắt đầu vào đọc dữ liệu.

---

## 6. Interview Questions

**1. [Deep] Nhược điểm lớn nhất của ReadWriteLock là gì? Có nguy cơ dẫn đến tình trạng Starvation (chết đói) hay không?**
- **Mục đích của câu hỏi:** Đánh giá sự hiểu biết về rủi ro Starvation của luồng ghi trong hệ thống chịu tải cao.
- **Giải thích / Trả lời:** Điểm yếu chí mạng của `ReadWriteLock` chính là Thread Starvation (chết đói luồng ghi). Giả sử hệ thống nhận được hàng ngàn yêu cầu đọc liên tục lấy `readLock`. Hệ thống liên tục mở cửa cho các luồng đọc mới. Khi có một luồng yêu cầu `writeLock`, nó sẽ bị chặn lại và chờ vì luôn có ít nhất một luồng đang đọc (theo quy tắc luồng ghi phải đợi luồng đọc kết thúc).
Nếu các yêu cầu đọc cứ tiếp tục đến và đè lên nhau, JVM sẽ không bao giờ thấy thời điểm nào vắng bóng luồng đọc. Kết quả là luồng ghi bị đẩy vào trạng thái chờ đợi vĩnh viễn (Starvation) không thể thực thi.
Khắc phục: Từ Java 8, chúng ta có thể sử dụng `StampedLock`, một cơ chế khóa tối ưu hơn hỗ trợ đọc lạc quan (Optimistic Reading) để tránh triệt để tình trạng luồng ghi bị "chết đói".

**2. [System Design] Có nên luôn luôn sử dụng ReadWriteLock để thay thế ReentrantLock nhằm tối ưu hiệu năng không? Khi nào thì việc sử dụng nó lại làm giảm hiệu suất?**
- **Mục đích của câu hỏi:** Hiểu về chi phí quản lý (overhead) của ReadWriteLock và biết cách chọn cấu trúc khóa phù hợp.
- **Giải thích / Trả lời:** KHÔNG NÊN LẠM DỤNG! `ReadWriteLock` có độ phức tạp nội bộ cao và tốn chi phí quản lý trạng thái luồng đọc/ghi đáng kể (overhead). 
NẾU ứng dụng có tỷ lệ đọc và ghi xấp xỉ nhau (ví dụ 50% đọc, 50% ghi), luồng ghi sẽ liên tục làm gián đoạn luồng đọc, khiến toàn bộ hệ thống bị tắc nghẽn liên tục. Lúc này, hiệu năng của `ReadWriteLock` thậm chí còn tệ hơn cả `ReentrantLock`. Cơ chế này CHỈ THỰC SỰ HIỆU QUẢ với các ứng dụng Read-heavy (ví dụ: 99% đọc, 1% ghi), nơi dữ liệu ít khi thay đổi nhưng được truy xuất liên tục.

**3. [Basic] Các phương thức hỗ trợ quản lý khóa của ReadWriteLock có giống với ReentrantLock không? Có thể sử dụng tryLock hoặc lockInterruptibly không?**
- **Mục đích của câu hỏi:** Nắm vững cấu trúc API của khóa trong Java. 
- **Giải thích / Trả lời:** Hoàn toàn giống. Cả `readLock()` và `writeLock()` của `ReadWriteLock` đều trả về một đối tượng implement interface **`Lock`** (giống với `ReentrantLock`). Vì vậy, chúng hỗ trợ đầy đủ các phương thức như `tryLock()` (thử lấy khóa, không được thì bỏ qua), `lockInterruptibly()` (lấy khóa nhưng có thể bị ngắt), giúp lập trình viên xử lý linh hoạt và ngăn chặn các tình trạng Deadlock hay chờ đợi quá lâu.

## 7. Exercises

- **Basic:** Viết một chương trình ngắn sử dụng `ReentrantReadWriteLock`. Tạo 3 Thread gọi hàm đọc, bên trong có `Thread.sleep(2000)`. Quan sát console để thấy cả 3 Thread không bị chặn lẫn nhau và in ra kết quả cùng lúc. Sau đó tạo Thread thứ 4 gọi hàm ghi (cũng sleep 2s) và chạy đồng thời để thấy các Thread đọc bị chặn lại cho đến khi Thread ghi hoàn thành.
- **Implementation:** Viết code mô phỏng tình trạng Deadlock do Upgrading khóa. Tạo một Thread gọi `rLock.lock()`, sau đó chưa unlock mà gọi tiếp ngay `wLock.lock()`. Chạy chương trình và kiểm tra trạng thái Thread bị block vĩnh viễn, dẫn đến chương trình bị treo (Deadlock) để hiểu rõ rủi ro của việc nâng cấp khóa.

## 8. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [183-StampedLock.md](183-StampedLock.md).
- **Prerequisites:** [178-Synchronization.md](178-Synchronization.md).
- **Official Documentation:** [ReadWriteLock (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html).
