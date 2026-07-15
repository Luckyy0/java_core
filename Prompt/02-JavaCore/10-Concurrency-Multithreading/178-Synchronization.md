```yaml
Difficulty: Basic
Prerequisites:
  - 166-Creating-Threads
  - Memory Model Basics
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High
Production Importance: High (Nền tảng của độ tin cậy dữ liệu)
Java Version:
  - 1.0
```

# 178 - Khóa đồng bộ Monitor (Synchronization)

## 1. Learning Objective (Mục tiêu học tập)
Giả sử bạn có một tài khoản ngân hàng với số dư là 100 đồng. Ở Hà Nội, người vợ rút 100 đồng qua ứng dụng. Cùng thời điểm đó ở TP.HCM, người chồng quẹt thẻ mua đồ giá 100 đồng. Nếu hệ thống ngân hàng không có cơ chế đồng bộ dữ liệu, cả hai giao dịch có thể diễn ra đồng thời, dẫn đến tài khoản bị âm 100 đồng. Hiện tượng này gọi là **Race Condition** (Điều kiện tương tranh).

Để giải quyết vấn đề Race Condition, Java cung cấp từ khóa **`synchronized`**. Kết thúc chương này, bạn cần hiểu rõ cách hoạt động của cơ chế khóa (Monitor Lock), cũng như phân biệt được khóa trên đối tượng (Instance Lock) và khóa trên lớp (Class Lock).

## 2. Race Condition: The Root of All Evils (Nguyên nhân của lỗi đồng thời)

Mọi biến (Instance Variable / Static Variable) nằm trên bộ nhớ Heap đều có thể được truy cập đồng thời bởi nhiều luồng (Thread).

```java
// Mã nguồn có thể gây ra lỗi Race Condition:
public class BankAccount {
    private int balance = 100;
    
    public void withdraw(int amount) {
        if (balance >= amount) {      // Vị trí 1
            Thread.sleep(100);        // Mô phỏng độ trễ hệ thống
            balance = balance - amount; // Vị trí 2
        }
    }
}
```
**Vấn đề xảy ra như sau:**
1. Luồng 1 (Vợ) chạy tới Vị trí 1: Kiểm tra `100 >= 100` là hợp lệ. Ngay sau đó, hệ điều hành tạm dừng Luồng 1 (Context Switch).
2. Luồng 2 (Chồng) chạy tới Vị trí 1: Kiểm tra thấy số dư vẫn là 100 (vì Luồng 1 chưa kịp trừ). Giao dịch hợp lệ.
3. Cả hai luồng tiếp tục chạy tới Vị trí 2: Thực hiện trừ số dư hai lần, dẫn đến `balance` trở thành -100.

👉 **Cách giải quyết:** Áp dụng cơ chế khóa (Lock) cho đoạn mã này. Khi một luồng đi vào đoạn mã bảo vệ, nó sẽ chiếm giữ khóa và ngăn chặn các luồng khác truy cập cho đến khi hoàn thành và giải phóng khóa (Truy cập tuần tự).

---

## 3. The Monitor Lock Concept (Khái niệm Monitor Lock)

Khi sử dụng từ khóa `synchronized`, JVM cần sử dụng một đối tượng (Object) làm khóa. Cơ chế này được gọi là **Intrinsic Lock (Khóa nội tại)** hay **Monitor Lock**.
Mỗi đối tượng trong Java đều có sẵn một khóa (được lưu trong phần Object Header).

Quy tắc đồng bộ là các luồng phải cố gắng chiếm giữ cùng một đối tượng khóa thì mới có thể chặn lẫn nhau. Nếu các luồng đồng bộ trên các đối tượng khác nhau, chúng sẽ chạy song song và không giải quyết được Race Condition.

---

## 4. The 3 Weapon Forms (Ba cách sử dụng khóa)

### 1. Đồng bộ phương thức (Synchronized Instance Method)
```java
public synchronized void withdraw(int amount) {
    // Xử lý rút tiền
}
```
- **Khóa được sử dụng là gì?** Nó sử dụng chính đối tượng đang gọi phương thức (**`this`**).
- **Hoạt động ra sao?** Nếu Thread-1 gọi `withdraw()` trên đối tượng `A`, nó sẽ giữ khóa của `A`. Nếu Thread-2 cũng truy cập vào phương thức đồng bộ trên cùng đối tượng `A`, Thread-2 sẽ bị đưa vào trạng thái chờ (BLOCKED). Tuy nhiên, nếu Thread-2 truy cập vào một đối tượng khác `B`, nó sẽ chạy bình thường mà không bị chặn (phù hợp với trường hợp hai tài khoản độc lập).

### 2. Đồng bộ phương thức tĩnh (Synchronized Static Method)
```java
public static synchronized void printBankName() {
    // Xử lý dữ liệu chung
}
```
- **Khóa được sử dụng là gì?** Phương thức tĩnh không thuộc về một thể hiện cụ thể, nên nó không thể dùng `this`. JVM sẽ sử dụng đối tượng `Class` làm khóa (cụ thể là `BankAccount.class`).
- **Phạm vi chặn:** Phương thức này khóa trên toàn bộ cấu trúc lớp. Dù bạn có tạo ra hàng vạn đối tượng (`BankAccount`), tất cả các luồng truy cập vào phương thức tĩnh này đều phải dùng chung một khóa `BankAccount.class`. Điều này có thể làm giảm hiệu suất nghiêm trọng do các luồng bị ép chạy tuần tự.

### 3. Đồng bộ khối lệnh (Synchronized Block) (Cách tối ưu hiệu suất)
Việc đồng bộ toàn bộ phương thức có thể làm chậm hệ thống vì nó giữ khóa trong thời gian dài. Thực hành tốt nhất là chỉ đồng bộ những đoạn mã thực sự cần thiết.

```java
public void complexTask() {
    // Phần công việc không thay đổi dữ liệu dùng chung (Có thể chạy song song)
    System.out.println("Xử lý dữ liệu đầu vào");

    // Chỉ sử dụng khóa ở vị trí thay đổi dữ liệu dùng chung
    synchronized(this) { // <--- Tự xác định đối tượng làm khóa
        balance -= amount;
    }
}
```
- **Tối ưu:** Giảm thời gian giữ khóa, cải thiện hiệu năng.
- **Tính đóng gói:** Bạn có thể tạo một đối tượng riêng để làm khóa (`private final Object lock = new Object();`) thay vì dùng `this`. Việc này ngăn chặn các thành phần bên ngoài can thiệp vào khóa của đối tượng gốc, tránh tình trạng treo hệ thống do sử dụng chung khóa.

---

## 5. Reentrancy (Khóa tái nhập)

> [!NOTE]
> Nếu bạn đồng bộ phương thức A, và bên trong A lại gọi phương thức B (phương thức B cũng được đồng bộ bằng cùng một khóa). Liệu hệ thống có bị Deadlock do luồng tự chặn chính nó không?

**Đáp án: Không hề!**
Java hỗ trợ cơ chế **Lock Reentrancy** (Khóa tái nhập).
Nếu một luồng đang giữ khóa và yêu cầu chính khóa đó một lần nữa, JVM sẽ nhận diện được luồng hiện tại đã sở hữu khóa. Khóa sẽ sử dụng một bộ đếm (counter) để theo dõi số lần vào. Mỗi lần vào, biến đếm tăng thêm 1. Khi thoát khỏi khối đồng bộ, biến đếm giảm 1. Khi biến đếm về 0, khóa mới thực sự được giải phóng để các luồng khác có thể sử dụng.

---

## 6. The Heavy Price of `synchronized` (Chi phí của đồng bộ hóa)

Sử dụng `synchronized` đảm bảo an toàn luồng (Thread-safe) nhưng có chi phí hiệu năng lớn:
1. **Chi phí Context Switching (Chuyển đổi ngữ cảnh):** Khi một luồng không thể lấy được khóa, hệ điều hành sẽ chuyển trạng thái của luồng sang **`BLOCKED`**. Quá trình này lưu trữ trạng thái hiện tại và loại bỏ luồng khỏi hàng đợi CPU. Khi khóa được mở, hệ điều hành lại phải đánh thức luồng và nạp lại trạng thái. Việc chuyển đổi qua lại này rất tốn tài nguyên so với các thuật toán thông thường và làm giảm hiệu suất.
2. **Không thể ngắt (Uninterruptible):** Nếu một luồng giữ khóa và rơi vào vòng lặp vô tận, các luồng khác đang chờ khóa sẽ bị kẹt vĩnh viễn (BLOCKED) mà không có cách nào hủy bỏ yêu cầu chờ khóa.

👉 Đây là lý do JDK cung cấp `ReentrantLock` ở các phiên bản sau để hỗ trợ các cơ chế khóa linh hoạt hơn (sẽ được trình bày ở chương sau).

---

## 7. Interview Questions

**1. [Deep] Giả sử phương thức `methodA()` được khai báo là `public synchronized void` và gọi một phương thức `methodB()` không có từ khóa `synchronized`. Nếu Thread-1 đang thực thi `methodA()`, Thread-2 có thể gọi trực tiếp `methodB()` được không? Có bị chặn lại không?**
- **Mục đích của câu hỏi:** Hiểu phạm vi bảo vệ của Monitor Lock.
- **Giải thích / Trả lời:** Hoàn toàn có thể gọi trực tiếp mà không bị chặn. Khóa `synchronized` chỉ bảo vệ và chặn các luồng cố gắng truy cập vào đoạn mã đã được đánh dấu bằng `synchronized` (sử dụng cùng khóa). Các đoạn mã không có `synchronized` vẫn mở cho bất kỳ luồng nào truy cập.

**2. [System Design] Có nên sử dụng chuỗi (`String`) để làm khóa đồng bộ không? Ví dụ: `private String lock = "KhoaHeThong"; synchronized(lock) { ... }`.**
- **Mục đích của câu hỏi:** Hiểu về String Pool và rủi ro dùng đối tượng chung làm khóa.
- **Giải thích / Trả lời:** Tuyệt đối không nên! Nếu bạn sử dụng String literal, JVM sẽ lưu trữ chuỗi đó trong String Pool. Điều này có nghĩa là mọi đoạn mã trong toàn bộ ứng dụng nếu vô tình dùng chuỗi "KhoaHeThong" làm khóa đều sẽ chia sẻ chung một khóa. Các luồng ở những logic hoàn toàn độc lập sẽ chặn lẫn nhau, hoặc nghiêm trọng hơn là gây ra Deadlock hệ thống. Khuyến nghị: Chỉ sử dụng đối tượng độc lập (`private final Object lock = new Object();`) để làm khóa.

**3. [Basic] Phương thức tĩnh `public static synchronized void doSth()` có chặn một luồng khác truy cập vào phương thức `public synchronized void doOther()` trên cùng một đối tượng không?**
- **Mục đích của câu hỏi:** Phân biệt Class Lock và Instance Lock.
- **Giải thích / Trả lời:** Không chặn. Cả hai luồng sẽ chạy song song vì chúng dùng hai khóa khác nhau. Phương thức tĩnh (`static`) sử dụng khóa là đối tượng lớp (`MyClass.class`), trong khi phương thức thể hiện sử dụng khóa là đối tượng thực thể (`this`). Vì dùng hai ổ khóa hoàn toàn độc lập, chúng không cản trở nhau.

## 8. Exercises

- **Basic:** Tạo một biến toàn cục. Khởi tạo 2 luồng cùng sử dụng vòng lặp 1000 lần để tăng biến đếm đó (không dùng `synchronized`). Chạy chương trình để quan sát hiện tượng Data Race (kết quả cuối cùng thường nhỏ hơn 2000). Sau đó, thêm `synchronized` để bảo vệ việc tăng biến và đảm bảo kết quả luôn là chính xác 2000.
- **Implementation:** Xây dựng cấu trúc kế thừa: lớp `Parent` có một phương thức `synchronized`, lớp `Child` ghi đè phương thức đó, cũng khai báo `synchronized` và bên trong gọi `super.method()`. Khởi chạy luồng để gọi phương thức của lớp con nhằm quan sát cách Reentrancy (Khóa tái nhập) hoạt động một cách trơn tru giữa lớp con và lớp cha trên cùng một đối tượng khóa.

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [180-Deadlock.md](180-Deadlock.md).
- **Prerequisites:** [165-Thread-Lifecycle.md](165-Thread-Lifecycle.md) (Trạng thái BLOCKED).
- **Official Documentation:** [Synchronization (Oracle)](https://docs.oracle.com/javase/tutorial/essential/concurrency/sync.html).
