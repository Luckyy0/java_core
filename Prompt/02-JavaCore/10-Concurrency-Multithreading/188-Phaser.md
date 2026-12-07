```yaml
Difficulty: Extreme
Prerequisites:
  - 186-CountDownLatch
  - 187-CyclicBarrier
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Low (Chỉ hỏi ở vị trí Senior, System Architect)
Production Importance: High (Chuyên dùng để điều phối Server đa giai đoạn với các tác vụ thêm/bớt liên tục)
Java Version:
  - 1.7
```

# 188 - Phaser (Đồng bộ hóa đa giai đoạn động)

## 1. Learning Objective (Mục tiêu học tập)

`CountDownLatch` và `CyclicBarrier` (Bài 186, 187) đều có một hạn chế chung: **số lượng luồng tham gia được cố định ngay từ đầu (tĩnh)**. 
Nếu khởi tạo `new CyclicBarrier(5)`, nhưng trong quá trình chờ đợi có một luồng bị hủy tác vụ, hoặc có thêm luồng mới muốn tham gia, hệ thống có thể rơi vào trạng thái chờ vĩnh viễn (deadlock).

Từ Java 7, JDK giới thiệu một công cụ mạnh mẽ mang tên **`Phaser`**. Kết thúc bài này, bạn sẽ nắm được khả năng **đăng ký và hủy đăng ký động (dynamic registration / deregistration)** trong thời gian chạy. Đồng thời, hiểu được các khái niệm quan trọng như: Phase (giai đoạn) và phương thức `arriveAndAwaitAdvance()`. Đây là một công cụ đồng bộ hóa vô cùng linh hoạt.

## 2. The Dynamic Superpower (Khả năng đăng ký động)

Với các công cụ như Latch hay Barrier, số lượng luồng tham gia được khóa chặt khi khởi tạo.
Ngược lại, **Phaser** cho phép số lượng luồng chờ được thay đổi linh hoạt trong quá trình chạy.

```java
// Tạo một Phaser với số lượng luồng tham gia ban đầu là 0
Phaser phaser = new Phaser(); // Hoặc truyền số lượng khởi điểm: new Phaser(3);

// Một luồng mới đăng ký tham gia:
phaser.register(); // Tăng số lượng luồng chờ lên 1

// Hoặc đăng ký tham gia cho 3 luồng cùng lúc:
phaser.bulkRegister(3);
```

---

## 3. The 3 Core Actions of a Phaser (Ba hành động cốt lõi của Phaser)

Thay vì chỉ cung cấp một phương thức `await()` chặn luồng như các công cụ khác, Phaser cung cấp 3 hành động chính:

### Hành động 1: Báo cáo hoàn thành và tiếp tục (Non-blocking Arrive)
- **Lệnh:** `phaser.arrive();`
- **Ý nghĩa:** Tương tự `countDown()` của CountDownLatch. Phương thức này thông báo rằng luồng hiện tại đã hoàn thành công việc ở giai đoạn (phase) này. Sau đó, nó không chờ các luồng khác mà tiếp tục thực thi các tác vụ phía dưới.

### Hành động 2: Báo cáo hoàn thành và chờ giai đoạn kế tiếp (The Barrier Action)
- **Lệnh:** `phaser.arriveAndAwaitAdvance();`
- **Ý nghĩa:** Tương tự `await()` của CyclicBarrier. Phương thức này thông báo luồng đã hoàn thành giai đoạn hiện tại và tự chặn (block) để chờ cho đến khi tất cả các luồng khác (đã đăng ký) cũng gọi phương thức hoàn thành. Khi mọi luồng đã hoàn tất, Phaser sẽ chuyển sang giai đoạn tiếp theo.

### Hành động 3: Báo cáo hoàn thành và hủy đăng ký (Deregister)
- **Lệnh:** `phaser.arriveAndDeregister();`
- **Ý nghĩa:** Cho phép một luồng thông báo đã hoàn thành giai đoạn hiện tại và đồng thời rút khỏi danh sách chờ của Phaser. Tổng số lượng luồng cần chờ sẽ được giảm đi 1. Điều này giúp ngăn chặn tình trạng deadlock nếu có một luồng không thể tiếp tục tham gia vào các giai đoạn sau.

---

## 4. The Phases Concept (Khái niệm Giai đoạn)

Tên gọi `Phaser` bắt nguồn từ khái niệm **Phase (Giai đoạn)**.
- Hoạt động của nó tương tự như các vòng (round) trong một quy trình đa bước. Giai đoạn số 0 bắt đầu với một số lượng luồng tham gia nhất định.
- Khi tất cả các luồng đã đăng ký báo cáo hoàn thành bằng các phương thức `arrive...()`, Phaser sẽ tự động tăng số Phase lên 1, 2, 3...
- Bạn có thể ghi đè (override) phương thức `onAdvance(int phase, int registeredParties)` để quyết định xem có nên tiếp tục sang giai đoạn tiếp theo hay kết thúc quá trình đồng bộ (trả về `true` sẽ chấm dứt Phaser).

**Mã nguồn minh họa:**
```java
import java.util.concurrent.Phaser;

public class PhaserDemo {
    public static void main(String[] args) {
        Phaser phaser = new Phaser(1); // Luồng main giữ 1 đăng ký ban đầu

        for(int i = 0; i < 3; i++) {
            phaser.register(); // Đăng ký thêm 1 luồng tham gia
            new Thread(() -> {
                System.out.println("Luồng " + Thread.currentThread().getId() + " đã xong bước 1 (Phase 0)");
                phaser.arriveAndAwaitAdvance(); // Báo cáo hoàn thành và chờ các luồng khác

                System.out.println("Luồng " + Thread.currentThread().getId() + " đã xong bước 2 (Phase 1)");
                phaser.arriveAndAwaitAdvance();
            }).start();
        }

        // Luồng main điều phối
        System.out.println("Main: Đã hoàn thành công việc ở Phase 0");
        phaser.arriveAndAwaitAdvance(); // Chờ tất cả luồng hoàn thành Phase 0 để chuyển sang Phase 1

        System.out.println("Main: Đã hoàn thành công việc ở Phase 1, tiến hành rút lui");
        phaser.arriveAndDeregister(); // Hủy đăng ký, để các luồng con tự chờ nhau ở các Phase sau
    }
}
```

---

## 5. Phaser vs CyclicBarrier

> [!TIP]
> Tại sao đã có CyclicBarrier (có thể tái sử dụng) mà vẫn cần Phaser?

1. **Khả năng chịu lỗi và tính linh hoạt (Fault Tolerance):** Trong CyclicBarrier, nếu một luồng gặp lỗi hoặc bị gián đoạn, toàn bộ rào cản sẽ bị phá vỡ. Với Phaser, nếu một luồng không thể tiếp tục, nó có thể gọi `arriveAndDeregister()` để rút lui. Điều này giúp giảm tổng số lượng luồng cần chờ mà không gây ảnh hưởng đến quá trình đồng bộ của các luồng còn lại.
2. **Cho phép đăng ký muộn (Late Joiners):** CyclicBarrier yêu cầu số lượng luồng cố định ngay khi khởi tạo. Phaser cho phép các luồng đăng ký tham gia vào bất kỳ thời điểm nào trong vòng đời của nó thông qua `phaser.register()`.

---

## 6. Interview Questions

**1. [Deep] Khi một luồng đang chờ ở `phaser.arriveAndAwaitAdvance()`, nó có thể bị ngắt (interrupt) bằng `Thread.interrupt()` giống như `await()` của CyclicBarrier hay CountDownLatch không?**
- **Mục đích của câu hỏi:** Hiểu sự khác biệt về trạng thái chặn không thể bị ngắt (Uninterruptible blocking).
- **Giải thích / Trả lời:** KHÔNG THỂ BỊ NGẮT. Phương thức `arriveAndAwaitAdvance()` là **không thể ngắt (Uninterruptible)**. Khi một luồng gọi phương thức này và vào trạng thái chờ, việc gọi `Thread.interrupt()` sẽ không làm nó ném ra ngoại lệ `InterruptedException`. Thay vào đó, nó sẽ tiếp tục chờ và đánh dấu trạng thái interrupt để xử lý sau. Nếu bạn muốn một trạng thái chờ có thể bị ngắt, bạn bắt buộc phải sử dụng phương thức `awaitAdvanceInterruptibly(phase_id)`.

**2. [System Design] Có nên sử dụng Phaser để thay thế hoàn toàn cho CountDownLatch và CyclicBarrier trong các hệ thống mới không?**
- **Mục đích của câu hỏi:** Đánh giá hiệu năng và tính ứng dụng của Phaser so với các công cụ cũ.
- **Giải thích / Trả lời:** NÊN SỬ DỤNG. Tài liệu Oracle khuyên dùng Phaser vì nó linh hoạt và có thể thay thế hoàn toàn cho cả CountDownLatch và CyclicBarrier. Ví dụ, để giả lập mô hình một luồng chờ nhiều luồng khác của CountDownLatch, luồng main khởi tạo `Phaser p = new Phaser(1);`, các luồng con gọi `p.register()` và lúc hoàn thành gọi `p.arriveAndDeregister()`. Cuối cùng luồng main gọi `p.arriveAndAwaitAdvance()`. 
Tuy nhiên, sự linh hoạt của Phaser đi kèm với chi phí (overhead) về bộ nhớ và xử lý nội bộ cao hơn so với CountDownLatch. Nếu bài toán chỉ yêu cầu đồng bộ tĩnh một lần duy nhất với hiệu năng tối đa, CountDownLatch vẫn là sự lựa chọn đơn giản và nhanh gọn.

**3. [Basic] Số lượng luồng tối đa có thể đăng ký vào một đối tượng Phaser có giới hạn không, hay có thể gọi `register()` bao nhiêu lần cũng được?**
- **Mục đích của câu hỏi:** Hiểu về giới hạn kỹ thuật nội bộ của cấu trúc dữ liệu Phaser.
- **Giải thích / Trả lời:** CÓ GIỚI HẠN. Cấu trúc nội bộ của Phaser sử dụng một biến kiểu `long` (64-bit) duy nhất để quản lý các trạng thái đồng thời (số lượng luồng tham gia, số lượng luồng đã hoàn thành, và ID của phase). Do cách biểu diễn bitmask, giới hạn tối đa của số lượng bên tham gia được hỗ trợ là **65,535 (2^16 - 1)**. Nếu bạn cố gắng đăng ký luồng thứ 65,536 bằng `register()`, nó sẽ ngay lập tức ném ra ngoại lệ `IllegalStateException`.

## 7. Exercises

- **Basic:** Khởi tạo một đối tượng `Phaser(1)` tại luồng main. Viết một vòng lặp tạo ra 3 luồng con. Bên trong luồng con, gọi `phaser.register()`. Mỗi luồng thực hiện in ra console một thông báo và gọi `arriveAndDeregister()` để hủy đăng ký. Luồng main gọi `arriveAndAwaitAdvance()` để chờ. Chạy thử nghiệm để quan sát luồng main chờ đến khi cả 3 luồng con hoàn thành và rút lui thì luồng main mới tiếp tục thực thi.
- **Implementation:** Tạo một lớp kế thừa `Phaser`. Ghi đè phương thức `onAdvance(int phase, int registeredParties)` để in ra thông điệp: "Đã hoàn thành Phase [phase]! Số lượng luồng tham gia còn lại: [registeredParties]". Chạy mô phỏng qua nhiều giai đoạn (phase). Ở một phase nhất định, cho một luồng gọi `arriveAndDeregister()` để rút khỏi tiến trình. Quan sát kết quả in ra từ `onAdvance` để thấy rõ sự thay đổi số lượng luồng qua từng phase và cách Phaser điều phối.

## 8. References & Cross References
- **See Also:** [186-CountDownLatch.md](186-CountDownLatch.md), [187-CyclicBarrier.md](187-CyclicBarrier.md).
- **Prerequisites:** Bài 80 - Đồng bộ hóa (J.U.C Synchronizers).
- **Official Documentation:** [Phaser API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Phaser.html).
