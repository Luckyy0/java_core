```yaml
Difficulty: Medium
Prerequisites:
  - 173-ExecutorService
  - Timer vs TimerTask
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi thường gặp: FixedRate vs FixedDelay)
Production Importance: High (Chạy cron job báo cáo, gửi email định kỳ)
Java Version:
  - 1.5
```

# 174 - Lập lịch tác vụ với ScheduledExecutorService

## 1. Mục tiêu học tập (Learning Objective)
Nếu hệ thống của bạn cần một tác vụ chạy lặp lại (ví dụ: "Mỗi 5 phút quét database một lần để gửi email báo cáo"), bạn sẽ dùng gì? Viết một vòng lặp `while(true)` và gọi `Thread.sleep(300000)` không phải là một cách tiếp cận tốt. Lớp `java.util.Timer` cũ được giới thiệu từ năm 1997 cũng có nhiều hạn chế nghiêm trọng, có thể làm hỏng toàn bộ tiến trình lập lịch chỉ vì một ngoại lệ (Exception) không được xử lý.
Đó là lý do **`ScheduledExecutorService`** ra đời. Kết thúc chương này, bạn sẽ nắm vững kỹ thuật lập lịch tác vụ trong Java. Bạn sẽ phân biệt được sự khác nhau cốt lõi giữa **`scheduleAtFixedRate`** (lặp với khoảng thời gian cố định) và **`scheduleWithFixedDelay`** (lặp với khoảng trễ cố định), cùng với những vấn đề tiềm ẩn có thể khiến cho tác vụ lập lịch của bạn bị dừng đột ngột mà không có cảnh báo.

## 2. Những hạn chế của java.util.Timer (The Legacy Timer)

Tại sao không nên dùng `java.util.Timer` cho các hệ thống hiện đại? Lớp `Timer` có hai hạn chế lớn trong thiết kế:
1. **Chỉ sử dụng một luồng (Single Thread):** `Timer` chỉ tạo ra một luồng duy nhất để thực thi tất cả các tác vụ được lập lịch. Nếu tác vụ thứ nhất chạy quá lâu (ví dụ mất 10 giây), tác vụ thứ hai dù được lên lịch chạy sau 1 giây cũng sẽ bị chặn lại và phải chờ, dẫn đến việc sai lệch thời gian thực thi của toàn bộ hệ thống.
2. **Ngừng hoạt động khi có ngoại lệ (Exception Termination):** Nếu một tác vụ ném ra ngoại lệ (`RuntimeException`) mà không được bắt bằng `try-catch`, luồng duy nhất của `Timer` sẽ bị kết thúc. Từ đó trở đi, tất cả các tác vụ đã được lên lịch khác đều sẽ không được thực thi, và hệ thống cũng không đưa ra bất kỳ thông báo lỗi nào.

👉 `ScheduledExecutorService` khắc phục những điểm yếu này bằng cách sử dụng một `ThreadPool`. Nếu một luồng bị kết thúc do ngoại lệ, hệ thống có thể phân bổ các luồng khác trong pool để tiếp tục thực thi các tác vụ, đảm bảo hoạt động định kỳ không bị gián đoạn.

---

## 3. Các phương thức lập lịch chính (The Big 3 Scheduling Methods)

`ScheduledExecutorService` (là interface con của `ExecutorService`) cung cấp 3 phương thức lập lịch cơ bản:

### 1. Lập lịch chạy một lần với `schedule`
Thực thi tác vụ một lần duy nhất sau một khoảng thời gian chờ (delay). Không lặp lại.
```java
ScheduledFuture<?> future = pool.schedule(
    () -> System.out.println("Tác vụ chạy sau 5 giây"), 
    5, TimeUnit.SECONDS
);
```

### 2. Lập lịch lặp lại với chu kỳ cố định (`scheduleAtFixedRate`)
Thực thi tác vụ lặp lại với một khoảng thời gian cố định. Chu kỳ này được tính từ thời điểm **bắt đầu** của tác vụ trước đến thời điểm bắt đầu của tác vụ tiếp theo, bất kể thời gian thực thi của tác vụ là bao lâu.
```java
// Chờ 1 giây trước khi chạy lần đầu. Sau đó cứ mỗi 3 giây sẽ thực thi tác vụ một lần.
pool.scheduleAtFixedRate(myTask, 1, 3, TimeUnit.SECONDS); 
```

### 3. Lập lịch lặp lại với khoảng trễ cố định (`scheduleWithFixedDelay`)
Thực thi tác vụ lặp lại với một khoảng thời gian trễ cố định. Khoảng trễ này được tính từ thời điểm **kết thúc** của tác vụ trước cho đến thời điểm bắt đầu của tác vụ tiếp theo.
```java
// Chờ 1 giây trước khi chạy lần đầu. Sau khi tác vụ hoàn thành, chờ chính xác 3 giây rồi mới thực thi lần tiếp theo.
pool.scheduleWithFixedDelay(myTask, 1, 3, TimeUnit.SECONDS);
```

---

## 4. Sự khác biệt giữa FixedRate và FixedDelay (Fixed Rate vs Fixed Delay)

Hiểu rõ sự khác biệt giữa hai phương thức này là yếu tố quan trọng để tránh các lỗi tiềm ẩn trong hệ thống.

**Tình huống:** Một tác vụ tốn **5 giây** để hoàn thành mạch lệnh. Nhưng chúng ta lại cấu hình cho nó lặp lại mỗi **3 giây**. Điều gì sẽ xảy ra trong hai chế độ `FixedRate` và `FixedDelay`?

#### Chế độ `scheduleAtFixedRate(task, 0, 3, SECONDS)`
- **Lý thuyết:** Lịch trình yêu cầu chu kỳ thực thi là 3 giây/lần.
- **Thực tế:** Mặc dù tác vụ tốn 5 giây, Java sẽ không khởi tạo ngay một luồng mới để chạy đè lên tác vụ hiện tại (nhằm tránh tình trạng tương tranh dữ liệu). Thay vào đó, tác vụ tiếp theo sẽ phải chờ tác vụ đầu tiên chạy xong. Khi tác vụ đầu tiên vừa kết thúc ở giây thứ 5, bộ lập lịch nhận ra rằng thời điểm thực thi của tác vụ thứ hai (ở giây thứ 3) đã bị trễ. Do đó, tác vụ thứ hai sẽ được **kích hoạt ngay lập tức** mà không có bất kỳ thời gian chờ nào. Điều này có thể dẫn đến hiện tượng thực thi dồn dập (burst execution), gây áp lực lớn lên tài nguyên hệ thống hoặc cơ sở dữ liệu.

#### Chế độ `scheduleWithFixedDelay(task, 0, 3, SECONDS)`
- **Lý thuyết:** Khoảng thời gian nghỉ giữa các tác vụ luôn được đảm bảo là 3 giây.
- **Thực tế:** Tác vụ mất 5 giây để thực thi. Sau khi tác vụ kết thúc hoàn toàn, hệ thống sẽ đợi thêm đúng 3 giây khoảng trễ (delay) rồi mới bắt đầu tác vụ tiếp theo. Tổng thời gian giữa hai lần bắt đầu tác vụ sẽ là 8 giây (5 + 3). Cách tiếp cận này giúp hệ thống an toàn hơn vì luôn có khoảng thời gian nghỉ ổn định, tránh việc các tác vụ bị dồn ứ.

---

## 5. Cơ chế hoạt động bên trong (Internal Mechanism)

Làm thế nào `ScheduledExecutorService` có thể quản lý và lên lịch chính xác cho hàng loạt các tác vụ khác nhau?
**Bí mật nằm ở cấu trúc dữ liệu `DelayedWorkQueue`.**

Cấu trúc hàng đợi này được cài đặt dựa trên **Min-Heap (Hàng đợi ưu tiên theo thời gian)**. Tất cả các tác vụ được đưa vào hệ thống sẽ được sắp xếp theo thời điểm cần thực thi. Tác vụ nào có thời gian chạy gần nhất sẽ nằm ở vị trí ưu tiên cao nhất trong hàng đợi. Các luồng (worker threads) trong pool chỉ cần liên tục lấy tác vụ ở phần đầu của hàng đợi (khi thời điểm thực thi đến) để chạy. Việc sử dụng Min-Heap giúp bộ lập lịch tìm kiếm và lấy tác vụ ra một cách hiệu quả với độ phức tạp `O(log N)` mà không cần phải duyệt qua toàn bộ danh sách tác vụ.

---

## 6. Lỗi tiềm ẩn: Tác vụ ngừng hoạt động im lặng (The Silent Death Trap)

> [!CAUTION]
> **Vấn đề phổ biến nhất:** Bạn thiết lập một tác vụ dọn dẹp database định kỳ mỗi 10 phút bằng `scheduleAtFixedRate`. Thời gian đầu, hệ thống hoạt động bình thường. Nhưng vài ngày sau, tác vụ này đột nhiên dừng lại hoàn toàn. Máy chủ và các luồng khác vẫn hoạt động tốt nhưng tác vụ lập lịch không bao giờ chạy lại, và đặc biệt là không hề có bất kỳ log lỗi nào xuất hiện trên console!

**Nguyên nhân gốc rễ:** 
Quy tắc hoạt động của `ScheduledExecutorService` quy định rằng: 
*"Nếu một tác vụ ném ra một ngoại lệ không được xử lý (uncaught exception), toàn bộ các lần thực thi tiếp theo của tác vụ đó sẽ bị hủy bỏ và không bao giờ chạy lại."*
Ngoại lệ ném ra trong tác vụ sẽ được đóng gói lại bên trong `FutureTask` (đóng vai trò là kết quả trả về `outcome`). Nếu chúng ta không lấy object `Future` trả về ra để kiểm tra, ngoại lệ đó sẽ bị "nuốt chửng" một cách im lặng. Do đó, tác vụ ngừng lặp lại mà không để lại dấu vết gì.

👉 **Cách khắc phục:**
Mọi đoạn mã thực thi bên trong tác vụ lập lịch (`Runnable` hoặc `Callable`) đều **bắt buộc** phải được bao bọc bởi một khối `try-catch (Throwable t)` ở vòng ngoài cùng. Đảm bảo rằng mọi ngoại lệ đều được ghi log hoặc xử lý hợp lý, không để chúng văng ra ngoài tác vụ và lọt tới tầng luồng của pool.

---

## 7. Câu hỏi phỏng vấn (Interview Questions)

**1. [Deep] Hầu hết đều khuyên dùng `ScheduledExecutorService` thay vì `java.util.Timer` cũ do vấn đề về luồng và xử lý ngoại lệ. Tuy nhiên, ngoại trừ việc sử dụng thread pool, có lợi thế kỹ thuật chuyên sâu nào khác khiến `ScheduledExecutorService` trở nên an toàn hơn `Timer`, đặc biệt là khi liên quan đến đồng hồ hệ thống?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về cách xử lý thời gian (thời gian tuyệt đối vs thời gian tương đối).
- **Giải thích / Trả lời:** `Timer` sử dụng đồng hồ hệ thống `System.currentTimeMillis()` (thời gian tuyệt đối) để lên lịch thực thi. Do đó, nếu có sự thay đổi thời gian trên hệ điều hành (ví dụ: quản trị viên lùi đồng hồ hệ thống lại một ngày, hoặc đồng bộ thời gian NTP gây ra bước nhảy thời gian), các tác vụ hẹn giờ của `Timer` sẽ bị loạn và thực thi sai lịch.
Ngược lại, `ScheduledExecutorService` sử dụng `System.nanoTime()` (thời gian tương đối đo lường theo chu kỳ CPU). Giá trị này liên tục tịnh tiến bất kể đồng hồ hệ điều hành thay đổi ra sao. Điều này giúp bộ lập lịch hoạt động ổn định và có độ chính xác cao không bị ảnh hưởng bởi đồng hồ hệ điều hành.

**2. [System Design] Bạn có một tác vụ định kỳ để gọi một API mạng, và thời gian hoàn thành tác vụ là không cố định (có lúc nhanh, có lúc API phản hồi chậm mất tới 10 giây). Yêu cầu hệ thống cần có thời gian nghỉ giữa các lần gọi để tránh quá tải cho phía nhận. Bạn sẽ dùng phương thức `FixedRate` hay `FixedDelay`? Tại sao?**
- **Mục đích của câu hỏi:** Cách áp dụng `FixedRate` và `FixedDelay` vào các tình huống thực tế.
- **Giải thích / Trả lời:** Chắc chắn phải dùng `scheduleWithFixedDelay`. Với các lời gọi mạng có độ trễ thay đổi, việc dùng `scheduleAtFixedRate` có thể gây ra hiện tượng tích tụ tác vụ nếu thời gian API phản hồi lớn hơn chu kỳ gọi. Lượng tác vụ bị tồn đọng này sẽ thực thi dồn dập ngay sau khi tác vụ trước hoàn thành, gây ra áp lực rất lớn lên hệ thống hoặc quá tải bộ nhớ (OOM). 
Trong khi đó, `FixedDelay` đảm bảo hệ thống luôn có một khoảng nghỉ ổn định sau khi tác vụ hiện tại hoàn thành, bất kể thời gian xử lý tác vụ là nhanh hay chậm.

**3. [Basic] Khi giao một tác vụ cho `ScheduledExecutorService`, làm thế nào chúng ta có thể kiểm soát tác vụ đó từ bên ngoài (ví dụ: muốn hủy lịch lặp lại của nó giữa chừng)?**
- **Mục đích của câu hỏi:** Hiểu cách tương tác và lấy kết quả thông qua đối tượng `Future` trả về.
- **Giải thích / Trả lời:** Các phương thức lên lịch (`schedule`, `scheduleAtFixedRate`, `scheduleWithFixedDelay`) đều trả về một đối tượng **`ScheduledFuture`**. Bằng cách lưu giữ tham chiếu của đối tượng này, lập trình viên có thể tác động vào lịch trình của tác vụ, bao gồm việc gọi phương thức `cancel()` để hủy bỏ việc thực thi các lần lặp tiếp theo của tác vụ đó một cách chủ động.

## 8. Bài tập thực hành (Exercises)

- **Cơ bản:** Tạo một `ScheduledExecutorService` đơn giản để in ra một chuỗi văn bản. Thử nghiệm thiết lập cấu hình `FixedRate` là 1 giây, nhưng bên trong thân tác vụ, dùng `Thread.sleep(2000)` để mô phỏng tác vụ chạy mất 2 giây. Quan sát console để thấy hiện tượng các tác vụ không chạy đè lên nhau, nhưng lại cố gắng chạy dồn dập (chạy bù) ngay lập tức sau khi khoảng thời gian `sleep` kết thúc.
- **Nâng cao:** Mô phỏng hiện tượng lỗi im lặng (Silent death). Viết một tác vụ lập lịch `FixedDelay` lặp lại mỗi 3 giây, trong đó ném ra một `RuntimeException` một cách ngẫu nhiên. Quan sát việc tác vụ bị dừng hoàn toàn sau lần phát sinh lỗi mà không xuất hiện dấu vết nào trên màn hình console. Sau đó, cải thiện mã nguồn bằng cách bọc khối lệnh trong thân tác vụ bằng `try-catch(Throwable t)`, in ra log khi có lỗi và quan sát rằng tác vụ vẫn tiếp tục được lập lịch chạy vào những lần tiếp theo.

## 9. Tài liệu tham khảo (References & Cross References)
- **See Also:** [173-ExecutorService.md](173-ExecutorService.md).
- **Prerequisites:** [167-Runnable.md](167-Runnable.md).
- **Official Documentation:** [ScheduledExecutorService (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ScheduledExecutorService.html).
