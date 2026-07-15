```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - 190-Atomic-Classes
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Very High (Câu hỏi kinh điển để đánh giá khả năng nhìn ra lỗi đa luồng bằng mắt thường)
Production Importance: Extreme (Lỗi bảo mật nghiêm trọng nhất gây mất tiền, sai lệch dữ liệu)
Java Version:
  - N/A
```

# 206 - Tình trạng tranh đua (Race Condition)

## 1. Learning Objective (Mục tiêu học tập)
Ví dụ bạn có 100k trong tài khoản. Cùng lúc, bạn ra cây ATM rút 100k, còn người nhà dùng thẻ phụ quẹt 100k để mua đồ. Nếu hệ thống ngân hàng không xử lý đồng bộ tốt, cả 2 giao dịch có thể đều thành công và tài khoản của bạn bị âm tiền! Đây chính là **Race Condition (Tình trạng tranh đua)**.

Race Condition xảy ra khi kết quả cuối cùng của chương trình phụ thuộc vào thứ tự thực thi của các luồng (thread). Kết thúc bài này, bạn sẽ nhận diện được 2 mẫu (pattern) phổ biến gây ra Race Condition: **Read-Modify-Write** và **Check-Then-Act**, cùng với 3 kỹ thuật khắc phục lỗi: Dùng khóa (Synchronization), Nguyên tử hóa (Atomicity), và Cô lập luồng (Thread Confinement).

## 2. The Critical Section (Vùng găng)

Race Condition không phải xảy ra ở bất kỳ đoạn mã nào. Nó chỉ có thể xảy ra tại một khu vực được gọi là **Critical Section (Vùng găng)**.

**Đặc điểm của một Critical Section:**
1. Nơi đó có chứa một biến (Variable) hoặc một tài nguyên (Resource) được dùng chung (Shared).
2. Có ít nhất một luồng (Thread) đang cố gắng **GHI / THAY ĐỔI (Write)** dữ liệu chung đó.
3. Các luồng không được đồng bộ hóa (Không có khóa Lock hoặc không dùng cơ chế Atomics).

👉 Nếu bạn có 100 luồng cùng đọc (Read-Only) một biến độc lập, thì chắc chắn sẽ không bao giờ xảy ra Race Condition. Mọi rắc rối đều bắt đầu từ việc có sự thay đổi trạng thái hoặc dữ liệu làm ảnh hưởng đến các mạch logic khác.

---

## 3. Pattern 1: Read-Modify-Write (Đọc - Sửa - Ghi)

Đây là dạng Race Condition phổ biến nhất. Lỗi này thường ẩn mình dưới một câu lệnh nhìn có vẻ vô hại: `count++`.

```java
public class ViewCounter {
    private int count = 0; // Tài nguyên chung (Shared Resource)

    // Hàm tăng lượt xem
    public void increment() {
        count++; // CRITICAL SECTION nằm ở đây! 
    }
}
```
**Bản chất của phép toán `count++`:** 
1. **Read (Đọc)**: Lấy giá trị hiện tại của `count` từ bộ nhớ chính (RAM) lên CPU.
2. **Modify (Sửa)**: Cộng thêm 1 vào giá trị vừa lấy.
3. **Write (Ghi)**: Ghi giá trị mới cập nhật trở lại RAM.

**Kịch bản xảy ra lỗi:** (Giả sử ban đầu `count = 0`)
- **Thread A** chạy đến bước **Read**, đọc được giá trị `0`. Sau đó hệ điều hành chuyển đổi ngữ cảnh (Context Switch) sang Thread B.
- **Thread B** chạy một mạch xong cả 3 bước (Read `0`, Modify thành `1`, Write `1` về lại RAM). Lúc này giá trị thực tế của `count = 1`.
- **Thread A** được hệ điều hành cấp phát CPU để chạy lại. Nó tiếp tục thực thi từ bước Modify mà không đọc lại dữ liệu. Nó lấy giá trị `0` (đã lưu tạm trước đó) + 1 = `1`. Sau đó nó ghi đè giá trị `1` vào RAM.

👉 **Kết quả:** Có hai luồng thực hiện thao tác tăng giá trị, nhưng biến `count` chỉ tăng thêm 1 đơn vị. Dữ liệu bị thất thoát do luồng này ghi đè lên kết quả của luồng kia. 

---

## 4. Pattern 2: Check-Then-Act (Kiểm tra rồi mới hành động)

Dạng Race Condition này rất hay gặp trong design pattern `Singleton` khi áp dụng kỹ thuật khởi tạo trễ (Lazy Initialization).

```java
public class LazySingleton {
    private static LazySingleton instance; // Biến dùng chung

    public static LazySingleton getInstance() {
        if (instance == null) { // BƯỚC 1: CHECK (Kiểm tra điều kiện)
            // Có thể xảy ra Context Switch ở đây
            instance = new LazySingleton(); // BƯỚC 2: ACT (Hành động)
        }
        return instance;
    }
}
```
**Kịch bản xảy ra lỗi:**
- **Thread A** thực thi đến Bước 1, kiểm tra điều kiện và thấy `instance == null` là đúng. Khi chưa kịp thực thi Bước 2, Thread A bị hệ điều hành tạm dừng (Context Switch).
- **Thread B** bắt đầu thực thi. Khi kiểm tra điều kiện, nó vẫn thấy `instance == null` (vì Thread A chưa hoàn tất việc khởi tạo đối tượng). Thread B đi tiếp vào Bước 2 và tạo ra một đối tượng `LazySingleton` mới (gọi là Object 1).
- **Thread A** được cấp CPU để tiếp tục chạy. Vì trước đó nó đã vượt qua câu lệnh `if (instance == null)`, nó sẽ không kiểm tra lại mà chạy thẳng vào Bước 2. Kết quả là nó tạo thêm một đối tượng `LazySingleton` mới nữa (gọi là Object 2).

👉 **Kết quả:** Có 2 đối tượng khác nhau được tạo ra, phá vỡ hoàn toàn định nghĩa về việc chỉ có duy nhất một phiên bản của mẫu thiết kế Singleton. Nếu đây là đối tượng quản lý kết nối cơ sở dữ liệu, lỗi này sẽ gây ra các vấn đề nghiêm trọng.

---

## 5. The Cure (Ba phương pháp giải quyết Race Condition)

**Kỹ thuật 1: Synchronization (Đồng bộ hóa bằng khóa)**
- Sử dụng từ khóa `synchronized` hoặc đối tượng `ReentrantLock` để khóa toàn bộ khu vực Critical Section lại. Cơ chế này đảm bảo chỉ có một luồng được phép thực thi đoạn mã trong vùng găng tại một thời điểm. 
- Nhược điểm: Hiệu suất có thể bị giảm vì các luồng khác sẽ phải chờ (bị block) cho đến khi khóa được giải phóng.
```java
public synchronized void increment() { 
    count++; // An toàn 100% trong môi trường đa luồng
}
```

**Kỹ thuật 2: Atomic Variables (Nguyên tử hóa)**
- Sử dụng các lớp trong gói `java.util.concurrent.atomic` (chẳng hạn như `AtomicInteger`). Các lớp này áp dụng thuật toán CAS (Compare-And-Swap) ở cấp độ phần cứng (CPU) để đảm bảo chuỗi 3 thao tác (Đọc - Sửa - Ghi) được thực thi như một nhịp duy nhất, không thể bị gián đoạn. 
- Ưu điểm: Hiệu suất thường tốt hơn rất nhiều so với việc dùng khóa (lock-free).
```java
private AtomicInteger count = new AtomicInteger(0);
public void increment() { 
    count.incrementAndGet(); // Hoạt động Lock-Free, an toàn tuyệt đối cho đa luồng
}
```

**Kỹ thuật 3: Thread Confinement (Cô lập luồng)**
- Cách triệt để nhất để tránh các vấn đề do chia sẻ trạng thái chung là không dùng chung dữ liệu nữa!
- Bằng cách sử dụng `ThreadLocal` (xem bài 199), bạn có thể cung cấp cho mỗi luồng một bản sao dữ liệu độc lập. Khi các luồng không đụng chạm đến dữ liệu của nhau, Race Condition sẽ không bao giờ xảy ra.

---

## 6. Interview Questions

**1. [Deep] Tại sao việc sử dụng từ khóa `volatile` cho biến `count` (ví dụ: `private volatile int count = 0;`) vẫn không thể giải quyết được Race Condition trong bài toán đếm lượt xem (`count++`), mặc dù `volatile` đã đảm bảo tính hiển thị (Visibility) giữa các luồng? Việc này đã vi phạm cơ chế nào của JVM?**
- **Mục đích của câu hỏi:** Đánh giá khả năng phân biệt rõ ràng giữa tính hiển thị (Visibility) và tính nguyên tử (Atomicity) trong môi trường đa luồng.
- **Giải thích / Trả lời:** Từ khóa `volatile` chỉ giải quyết được vấn đề về Visibility (Tính hiển thị). Có nghĩa là nó đảm bảo khi một luồng ghi một giá trị mới vào biến, các luồng khác sẽ ngay lập tức nhìn thấy giá trị mới đó (không đọc lại dữ liệu cũ lưu trong CPU Cache). Tuy nhiên, lệnh `count++` KHÔNG phải là một thao tác nguyên tử (Atomic). Bản chất của `count++` là 3 thao tác rời rạc: Đọc (Read) -> Sửa (Modify) -> Ghi (Write). `volatile` không có chức năng gộp 3 thao tác này lại thành một khối thống nhất không thể bị chia cắt. Do đó, Thread A vẫn có thể bị hệ điều hành ngắt (Context Switch) ngay sau khi vừa thực hiện xong bước Đọc giá trị của `count`. Khi đó Race Condition vẫn sẽ xảy ra y như khi không dùng `volatile`. Để giải quyết triệt để bài toán này, bắt buộc phải dùng `AtomicInteger` (sử dụng thuật toán CAS ở cấp phần cứng để gộp 3 thao tác thành một nhịp nguyên tử) hoặc dùng từ khóa khóa `synchronized`.

**2. [System Design] Phương pháp `Double-Checked Locking` (DCL) để giải quyết Race Condition trong pattern Singleton có thực sự an toàn 100% trong Java hay không? Hậu quả nếu không làm đúng là gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết sâu sắc về cơ chế Reordering của Java Memory Model (JMM).
- **Giải thích / Trả lời:** Phương pháp Double-Checked Locking (DCL) TỪNG LÀ MỘT CÁCH LÀM SAI TRONG JAVA (từ phiên bản 1.4 trở về trước). Hiện nay rất nhiều người vẫn đang nhầm lẫn và áp dụng sai cách này. Đoạn mã DCL kinh điển như sau:
```java
if (instance == null) { 
    synchronized (Singleton.class) { 
        if (instance == null) { 
            instance = new Singleton(); 
        } 
    } 
}
```
Vấn đề cốt lõi nằm ở câu lệnh `instance = new Singleton()`. Câu lệnh này không phải là một thao tác nguyên tử. Ở mức biên dịch Assembly, nó bao gồm 3 bước:
(1) Cấp phát bộ nhớ cho đối tượng.
(2) Khởi tạo đối tượng (gọi hàm Constructor).
(3) Gán địa chỉ bộ nhớ đó cho biến `instance`.
Tùy thuộc vào CPU hoặc Compiler (JIT), bước (2) và bước (3) có thể bị đảo lộn thứ tự (Instruction Reordering - xem lại bài Java Memory Model). Tức là tiến trình có thể chạy theo thứ tự (1) -> (3) -> (2). 
Nếu Thread A vừa chạy xong bước (3), tức là biến `instance` đã được gán một địa chỉ vùng nhớ (khác `null`) NHƯNG đối tượng đó chưa được khởi tạo xong hoàn toàn (chưa chạy bước 2). Ngay lúc đó, Thread B chạy tới và tiến hành kiểm tra lệnh `if (instance == null)`. Thấy biến đã khác `null`, Thread B lập tức lấy đối tượng đó ra để sử dụng (mặc dù nó chưa khởi tạo xong). Điều này sẽ dẫn tới việc ứng dụng bị crash (`NullPointerException`) hoặc hoạt động sai logic.
Để khắc phục hoàn toàn lỗi này trong Java 5 trở lên, bắt buộc phải thêm từ khóa `volatile` vào khai báo biến `instance`. Từ khóa `volatile` sẽ thiết lập rào chắn bộ nhớ (Memory Barrier), ngăn chặn sự đảo lộn thứ tự của các lệnh (Reordering).

---

## 7. Exercises

- **Basic:** Tạo một lớp có tên `RaceConditionDemo`. Viết hàm `main` khởi tạo một biến `int count = 0;`. Tạo ra 2 Thread, mỗi Thread chạy một vòng lặp 100,000 lần thực hiện lệnh `count++`. Sau khi cả 2 Thread chạy xong (dùng phương thức `join()` để chờ hoàn tất), in giá trị của biến `count` ra màn hình. Chạy thử chương trình nhiều lần, bạn sẽ thấy giá trị của `count` thường xuyên nhỏ hơn mức mong đợi là 200,000 (do lỗi Race Condition). Sau đó, hãy đổi biến `count` thành kiểu `AtomicInteger` và sử dụng hàm `incrementAndGet()` thay cho toán tử `++`. Chạy lại chương trình và bạn sẽ thấy kết quả luôn luôn đảm bảo chính xác là 200,000.
- **Implementation:** Viết một lớp có tên `SafeLazyInitialization` triển khai pattern `Singleton` theo cơ chế Lazy Initialization (chỉ khởi tạo khi cần thiết). Yêu cầu phải viết mã đảm bảo an toàn tuyệt đối trong môi trường đa luồng bằng cách sử dụng kỹ thuật **Double-Checked Locking** kèm từ khóa `volatile`. Hãy viết comment giải thích rõ ràng lý do tại sao bắt buộc phải có từ khóa `volatile` ở đây (để chống lại hiện tượng Instruction Reordering của JMM). Đây là một câu hỏi System Design kinh điển, rất hay xuất hiện trong các buổi phỏng vấn ở những công ty công nghệ lớn!

## 8. References & Cross References
- **See Also:** [178-Synchronization.md](178-Synchronization.md), [190-Atomic-Classes.md](190-Atomic-Classes.md), [195-Java-Memory-Model.md](195-Java-Memory-Model.md).
- **Prerequisites:** Double-Checked Locking.
- **Official Documentation:** [Memory Consistency Errors (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/essential/concurrency/memconsist.html).
