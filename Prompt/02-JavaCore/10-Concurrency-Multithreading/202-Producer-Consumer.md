```yaml
Difficulty: Medium
Prerequisites:
  - 201-Concurrent-Collections
  - 178-Synchronization (wait/notify)
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Bài toán kinh điển nhất của lập trình đa luồng)
Production Importance: Extreme (Xương sống của Kafka, RabbitMQ, ThreadPool)
Java Version:
  - 1.5 (BlockingQueue)
```

# 202 - Dây chuyền sản xuất (Producer - Consumer Pattern)

## 1. Learning Objective (Mục tiêu học tập)
Thử tưởng tượng bạn là đầu bếp (Producer) chiên gà siêu nhanh (1 giây/miếng), nhưng khách hàng (Consumer) lại ăn siêu chậm (1 phút/miếng). Nếu đầu bếp cứ đưa thẳng gà cho khách, đầu bếp sẽ bị chờ đợi (block) đến khi khách ăn xong mới được chiên tiếp. Quá lãng phí CPU!
Giải pháp là đặt một khay đựng gà (Buffer/Queue) ở giữa. Đầu bếp cứ chiên và đặt vào khay rồi đi làm việc khác. Khách cứ từ từ ra khay lấy gà ăn. Đó chính là **Producer - Consumer Pattern**. Kết thúc bài này, bạn sẽ tự tay cài đặt được pattern này từ những phương pháp cơ bản nhất (`wait/notify`) cho tới hiện đại dùng **`BlockingQueue`**, đồng thời nắm được kỹ thuật **Poison Pill** để kết thúc Consumer một cách an toàn!

## 2. The Core Concept (Nguyên lý hoạt động)

**Producer-Consumer** là một design pattern dùng để giải quyết bài toán: Tốc độ sản xuất dữ liệu và tốc độ tiêu thụ dữ liệu bị lệch pha (một bên quá nhanh, một bên quá chậm).

Có 3 thành phần chính:
1. **Producer (Người sản xuất)**: Thread tạo ra dữ liệu (Data/Task).
2. **Consumer (Người tiêu thụ)**: Thread lấy dữ liệu ra để xử lý.
3. **Buffer (Vùng đệm)**: Một cấu trúc dữ liệu (thường là Queue) có kích thước giới hạn (Bounded) để chứa dữ liệu.

**Quy tắc hoạt động cơ bản:**
- Nếu vùng đệm ĐÃ ĐẦY (Buffer Full), Producer bắt buộc phải DỪNG LẠI (Block/Wait) chờ tới khi Consumer lấy bớt dữ liệu để tạo không gian trống trong vùng đệm.
- Nếu vùng đệm TRỐNG RỖNG (Buffer Empty), Consumer bắt buộc phải DỪNG LẠI (Block/Wait) chờ tới khi Producer thêm dữ liệu mới vào.

---

## 3. The Stone Age: `wait()` and `notifyAll()` (Cách tiếp cận cơ bản)

Trước Java 5, để thực hiện việc block các luồng này, bạn phải tự viết tay các cấu trúc điều khiển với hàm đồng bộ (synchronized). Điều này rất dễ gây ra deadlock nếu viết sai logic!

```java
public class StoneAgeBuffer {
    private Queue<Integer> queue = new LinkedList<>(); // Hàng đợi không an toàn cho đa luồng
    private int MAX_SIZE = 10; // Vùng đệm chỉ chứa được 10 phần tử

    // PRODUCER
    public synchronized void produce(int item) throws InterruptedException {
        while (queue.size() == MAX_SIZE) { 
            // Nếu vùng đệm đầy, Producer chuyển sang trạng thái chờ
            wait(); 
        }
        queue.add(item); // Thêm phần tử vào vùng đệm
        notifyAll(); // Đánh thức các Consumer (nếu họ đang chờ vì vùng đệm trống)
    }

    // CONSUMER
    public synchronized int consume() throws InterruptedException {
        while (queue.isEmpty()) { 
            // Nếu vùng đệm trống, Consumer chuyển sang trạng thái chờ
            wait(); 
        }
        int item = queue.poll(); // Lấy phần tử ra để xử lý
        notifyAll(); // Đánh thức Producer (nếu họ đang chờ vì vùng đệm đầy)
        return item;
    }
}
```
👉 **Khuyết điểm lớn nhất:** Dùng chung 1 khóa (`synchronized` trên hàm). Tức là tại một thời điểm, CHỈ CÓ 1 luồng ĐƯỢC thao tác VÀO vùng đệm! (Producer đang thêm phần tử thì Consumer không thể lấy phần tử ra cùng lúc). Tốc độ xử lý sẽ bị chậm đáng kể.

---

## 4. The Modern Era: `BlockingQueue` (Kỷ nguyên hiện đại)

Từ Java 5, thư viện `java.util.concurrent` cung cấp một công cụ tuyệt vời tên là **`BlockingQueue` (Hàng đợi có khả năng block)**.
Nó tự động xử lý các cơ chế `wait()` và `notifyAll()` ở bên dưới bằng các thuật toán tối ưu (như lock striping hoặc non-blocking).

Bạn chỉ cần nhớ 2 phương thức quan trọng:
1. **`put(item)`**: Thêm phần tử vào. Nếu Queue đầy, nó TỰ ĐỘNG BLOCK (chờ đợi).
2. **`take()`**: Lấy phần tử ra. Nếu Queue trống, nó TỰ ĐỘNG BLOCK (chờ đợi).

**Hai cấu trúc dữ liệu phổ biến của `BlockingQueue`:**
- **`ArrayBlockingQueue`**: Sử dụng mảng để lưu trữ (phải khai báo kích thước ngay từ đầu). Chạy rất nhanh nhưng phải biết trước giới hạn kích thước. Dùng 1 khóa `ReentrantLock` chung cho cả thao tác đọc và ghi (giống cách cơ bản ở trên nhưng hiệu suất tốt hơn).
- **`LinkedBlockingQueue`**: Dùng danh sách liên kết. Có thể không giới hạn kích thước (Unbounded). Điểm tối ưu nhất: **NÓ DÙNG 2 KHÓA ĐỘC LẬP!** Một khóa cho `put()` và một khóa khác cho `take()`. Nghĩa là Producer vừa thêm phần tử vào, Consumer vẫn có thể lấy phần tử cũ ra CÙNG LÚC!

---

## 5. The Elegant Shutdown: Poison Pill (Kỹ thuật dừng luồng an toàn)

**Vấn đề lớn nhất của pattern này:** Khi nào thì Consumer dừng lại? 
Consumer thường chạy trong một vòng lặp vô tận `while(true) { queue.take(); }`. Nếu Producer đã hoàn thành công việc (không sản xuất nữa), Consumer sẽ bị kẹt mãi mãi ở hàm `take()`! 
Nếu bạn dùng `thread.interrupt()` để ép dừng, có thể gây mất dữ liệu nếu tiến trình đang xử lý dở dang một tác vụ.

**Kỹ thuật xử lý an toàn - Poison Pill:**
Khi Producer hoàn thành công việc, nó sẽ đẩy vào cuối vùng đệm một đối tượng đặc biệt (ví dụ một chuỗi tên là `POISON_PILL`). Consumer cứ lấy dữ liệu ra xử lý bình thường. Khi lấy trúng đối tượng đặc biệt này, nó hiểu rằng đã hết dữ liệu. Khi đó nó tự động thoát vòng lặp bằng lệnh `break;` một cách an toàn nhất!

```java
public class ModernProducerConsumer {
    // Vùng đệm chứa tối đa 100 phần tử
    private static final BlockingQueue<String> queue = new ArrayBlockingQueue<>(100);
    // Đối tượng Poison Pill
    private static final String POISON_PILL = new String("EOF"); 

    public static void main(String[] args) {
        // PRODUCER
        Thread producer = new Thread(() -> {
            try {
                for (int i = 0; i < 50; i++) {
                    queue.put("Dữ liệu " + i); 
                }
                // Hoàn thành công việc, thêm phần tử kết thúc
                queue.put(POISON_PILL); 
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        // CONSUMER
        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    String item = queue.take(); // Lấy dữ liệu ra
                    if (item == POISON_PILL) { // Nếu là đối tượng kết thúc
                        System.out.println("Producer đã nghỉ, Consumer cũng dừng!");
                        break; // Tự thoát vòng lặp an toàn! 
                    }
                    System.out.println("Đang xử lý: " + item);
                }
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        producer.start();
        consumer.start();
    }
}
```

---

## 6. Interview Questions

**1. [Deep] Tại sao `LinkedBlockingQueue` có thể dùng 2 khóa độc lập (`putLock` và `takeLock`) cho thao tác đọc và ghi chạy song song, trong khi `ArrayBlockingQueue` chỉ dùng 1 khóa chung (`lock`) cho cả đọc và ghi?**
- **Mục đích của câu hỏi:** Kiểm tra sự am hiểu về cấu trúc dữ liệu Array so với Linked Node.
- **Giải thích / Trả lời:** Điểm hạn chế của `ArrayBlockingQueue` nằm ở cấu trúc MẢNG (Array). Khi bạn thêm phần tử vào cuối mảng và lấy phần tử ra từ đầu mảng, bản chất là bạn đang thao tác trên CÙNG MỘT OBJECT. Nếu bạn không khóa toàn bộ mảng lại, việc thao tác đồng thời (thêm và xóa) sẽ gây ra race condition, làm sai lệch các chỉ số và kích thước của hàng đợi. Còn đối với `LinkedBlockingQueue`, nó sử dụng danh sách liên kết. Mỗi phần tử là một Node độc lập, nằm rời rạc trên bộ nhớ. Quá trình thêm phần tử chỉ cần khóa Node cuối cùng (Tail). Quá trình lấy dữ liệu ra chỉ cần khóa Node đầu tiên (Head). Hai thao tác này hoàn toàn không liên quan gì tới nhau nên có thể xử lý song song!

**2. [System Design] Có nên dùng `LinkedBlockingQueue` với kích thước không giới hạn để làm hàng đợi lưu trữ các request từ khách hàng gửi vào server hay không? Hậu quả là gì?**
- **Mục đích của câu hỏi:** Tối ưu bộ nhớ và tránh lỗi Out of Memory.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG NÊN DÙNG SIZE KHÔNG GIỚI HẠN! Nếu bạn không đặt sức chứa giới hạn (Capacity) cho queue, kích thước tối đa của nó sẽ là `Integer.MAX_VALUE` (hơn 2 tỷ phần tử). Trong thực tế, nếu tốc độ nhận request của server quá nhanh (ví dụ bị tấn công DDoS hoặc chạy Flash Sale), trong khi các luồng xử lý lại hoạt động chậm (do query database lâu), hàng đợi sẽ phình to không ngừng. Khi đó, server sẽ nhanh chóng bị quá tải bộ nhớ, dẫn đến lỗi Out Of Memory (OOM) và làm sập toàn bộ hệ thống! Thiết kế chuẩn là LUÔN PHẢI ĐẶT KÍCH THƯỚC GIỚI HẠN (ví dụ 1000). Khi queue đã đầy, nó sẽ chủ động từ chối (reject) các request mới để bảo vệ server!

## 7. Exercises

- **Basic:** Tạo class `ProducerConsumerDemo`. Tạo 1 hàm `main` chứa hàng đợi `LinkedBlockingQueue<String> queue = new LinkedBlockingQueue<>(5);`. Tạo 3 luồng Producer chạy vòng lặp 10 lần, mỗi lần đẩy chuỗi `"Data"` vào Queue bằng phương thức `put`. Tạo 2 luồng Consumer chạy vòng lặp vô tận dùng `take` để lấy phần tử ra in. Ở luồng Producer cuối cùng, hãy đẩy 2 đối tượng `"POISON_PILL"` vào Queue để kết thúc an toàn 2 luồng Consumer! Chạy thử và quan sát chương trình kết thúc thành công (không bị kẹt).
- **Implementation:** Thiết kế class `FileLogWriter`. Yêu cầu: thiết kế hệ thống ghi log xuống file (I/O) đảm bảo an toàn đa luồng. Cung cấp hàm `public void log(String message)`. Hàm này sẽ được hàng ngàn thread gọi cùng lúc. Thay vì dùng khóa `synchronized` trực tiếp tại hàm này (rất chậm), hãy dùng mô hình Producer-Consumer. Trong hàm `log`, bạn chỉ việc đẩy message vào hàng đợi `ArrayBlockingQueue`. Tạo duy nhất 1 luồng Consumer chạy nền (background thread), liên tục lấy log từ Queue ra và ghi xuống file. Lúc này, bạn đã thiết kế xong một kiến trúc ghi log tương tự Log4j!

## 8. References & Cross References
- **See Also:** [201-Concurrent-Collections.md](201-Concurrent-Collections.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [178-Synchronization.md](178-Synchronization.md).
- **Official Documentation:** [BlockingQueue (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html).
