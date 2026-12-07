```yaml
Difficulty: Hard
Prerequisites:
  - 192-CAS
  - 190-Atomic-Classes
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Dành cho Senior/Lead khi phỏng vấn System Design Lock-Free)
Production Importance: High (Chuyên dùng để fix bug khi code cấu trúc dữ liệu Lock-Free)
Java Version:
  - 1.5 (AtomicStampedReference)
```

# 207 - The ABA Problem (Vấn đề ABA)

## 1. Learning Objective (Mục tiêu học tập)

Thuật toán **CAS (Compare-And-Swap)** là nền tảng của các cấu trúc dữ liệu Lock-Free (Bài 192). Cơ chế của nó hoạt động dựa trên nguyên tắc: "Nếu dữ liệu hiện tại vẫn giống với dữ liệu cũ đã đọc trước đó (giá trị A), thì có thể an toàn cập nhật giá trị mới".

Tuy nhiên, nguyên tắc này dẫn đến vấn đề **ABA**. Ví dụ: một luồng đọc giá trị A, sau đó bị hệ điều hành tạm dừng. Trong lúc đó, các luồng khác thay đổi giá trị A thành B, rồi lại thay đổi từ B về A. Khi luồng đầu tiên thức dậy, nó kiểm tra và thấy giá trị vẫn là A, nên tin rằng chưa có sự thay đổi nào và tiếp tục thực hiện cập nhật. Thực chất, dữ liệu đã bị thay đổi trong quá trình đó nhưng CAS không nhận ra.

Kết thúc bài này, bạn sẽ hiểu cách vấn đề ABA ảnh hưởng đến các cấu trúc dữ liệu Lock-Free (đặc biệt là Stack/Queue) như thế nào, và cách sử dụng **`AtomicStampedReference`** để giải quyết triệt để.

## 2. Anatomy of the Illusion (Phân tích lỗi CAS do vấn đề ABA)

Dưới đây là một ví dụ minh họa lỗi khi sử dụng biến `AtomicInteger` mà không có cơ chế xử lý ABA:

```java
AtomicInteger balance = new AtomicInteger(100); // Số dư ban đầu là 100

public void withdraw50() {
    int expected;
    do {
        expected = balance.get(); // BƯỚC 1: Đọc giá trị hiện tại (là 100)
        // BƯỚC 2: Cố gắng trừ đi 50 (từ 100 xuống 50)
    } while (!balance.compareAndSet(expected, expected - 50)); 
}
```

**Kịch bản xảy ra lỗi ABA:**
1. **Thread 1 (Rút 50)**: Chạy đến bước 1, đọc được `expected = 100`. CPU tạm dừng Thread 1 (Context Switch).
2. **Thread 2 (Rút 50)**: Chạy một mạch và rút thành công 50. Số dư giảm từ **100 ➔ 50**.
3. **Thread 3 (Nạp 50)**: Chạy một mạch và nạp lại 50. Số dư tăng lại từ **50 ➔ 100**.
4. **Thread 1 (Tỉnh dậy)**: Tiếp tục chạy bước 2 với lệnh `compareAndSet(100, 50)`. Lệnh CAS kiểm tra và thấy số dư hiện tại đang là **100**, hoàn toàn khớp với giá trị `expected = 100` đã đọc từ trước. 
👉 Do đó, Thread 1 cập nhật thành công số dư xuống còn **50**.
👉 **Kết quả:** Thread 1 rút 50, Thread 2 rút 50, Thread 3 nạp 50. Đáng lý ra tài khoản từ 100 trừ 50, trừ 50, cộng 50 phải còn 50. Trong ví dụ toán học đơn giản này, vô tình kết quả cuối cùng vẫn đúng.

Vậy thực sự vấn đề ABA gây hại ở đâu?

---

## 3. The Stack Destruction (Sự sai lệch dữ liệu trong Stack do vấn đề ABA)

Lỗi ABA thường không gây hậu quả nghiêm trọng đối với các biến đếm (Counters), nhưng nó phá vỡ hoàn toàn cấu trúc dữ liệu đối với các cấu trúc **Lock-Free (như Stack, Queue)** sử dụng con trỏ (Pointers).

**Giả sử ta có một Lock-Free Stack (Cấu trúc LIFO - Vào sau ra trước):**
Stack đang có 2 Node: `[ A ] -> [ B ]`. Đỉnh của Stack (Top) đang trỏ vào `A`.

**Thread 1 (Muốn lấy `A` ra khỏi Stack bằng lệnh Pop):**
```java
Node expectedTop = top.get(); // Đọc được expectedTop là `A`
Node newTop = expectedTop.next; // Đọc được newTop là `B`
// Chuẩn bị chạy CAS(A, B) thì bị tạm dừng
```

**Thread 2 (Thay đổi cấu trúc Stack):**
1. Thực hiện lệnh Pop để lấy `A` ra. (Lúc này Stack còn `[ B ]`). 
2. Thực hiện lệnh Pop để lấy tiếp `B` ra. (Lúc này Stack rỗng `[ ]`).
3. Thực hiện lệnh Push để thêm một Node mới tên là `C` vào. (Lúc này Stack là `[ C ]`).
4. Cuối cùng: Nó Push lại phần tử `A` cũ vào Stack. (Lúc này Stack là `[ A ] -> [ C ]`). Đỉnh Stack lại trỏ về `A`.

**Thread 1 (Tỉnh dậy):**
Nó tiếp tục chạy lệnh `compareAndSet(A, B)`. Lệnh CAS kiểm tra và thấy đỉnh Stack vẫn đang là `A`. CAS trả về `true`! Sau đó nó cập nhật đỉnh Stack thành `B`.
👉 **KẾT QUẢ:** Đỉnh Stack bị cập nhật thành `B` (Một phần tử đã bị Thread 2 xóa khỏi Stack từ trước). Trong khi đáng lẽ ra đỉnh Stack phải là `C`. Toàn bộ dữ liệu của phần tử `C` đã bị mất hoàn toàn. Lỗi ABA đã phá vỡ hoàn toàn cấu trúc dữ liệu của Stack trong trường hợp này.

---

## 4. The Antidote: `AtomicStampedReference` (Giải pháp sử dụng `AtomicStampedReference`)

Lỗi ABA xảy ra vì CAS chỉ kiểm tra giá trị (Value) của dữ liệu. Để khắc phục, ta cần kiểm tra thêm một thông tin nữa được gọi là **phiên bản của dữ liệu (Version/Stamp)**.

Mỗi lần cập nhật giá trị, ta không chỉ thay đổi giá trị, mà còn phải tăng số phiên bản (Stamp) lên 1. 

```java
// Khởi tạo biến nguyên tử với giá trị ban đầu là `A` và phiên bản (stamp) là `1`
AtomicStampedReference<String> atomicStr = new AtomicStampedReference<>("A", 1);

public void doWork() {
    String expectedRef = atomicStr.getReference(); // Đọc dữ liệu (là `A`)
    int expectedStamp = atomicStr.getStamp(); // Đọc phiên bản (là `1`)

    // ... Bị tạm dừng ... Luồng khác thay đổi dữ liệu từ A -> B -> A 
    // Dữ liệu đã quay về `A`, nhưng phiên bản của nó hiện tại đã tăng lên `3`! 

    // Tỉnh dậy và chạy lệnh CAS
    boolean success = atomicStr.compareAndSet(
        expectedRef, "B", // Cập nhật từ A sang B 
        expectedStamp, expectedStamp + 1 // Cập nhật phiên bản từ 1 lên 2 
    );
    // KẾT QUẢ: success = false! 
    // Vì dù giá trị vẫn là `A`, nhưng phiên bản mong đợi (1) không còn khớp với phiên bản hiện tại (3). 
}
```
👉 `AtomicStampedReference` đã ngăn chặn được việc cập nhật dữ liệu sai lệch của Thread 2. Thread 1 sẽ biết được cập nhật thất bại để chạy lại vòng lặp đọc dữ liệu với phiên bản mới. Vấn đề ABA được giải quyết triệt để.

---

## 5. Interview Questions

**1. [Deep] Tại sao không sử dụng `AtomicMarkableReference` (dùng 1 biến `boolean` để đánh dấu) mà phải dùng `AtomicStampedReference` (dùng 1 biến `int` để đếm số lần cập nhật) để giải quyết lỗi ABA? Nếu dùng `AtomicMarkableReference` thì kịch bản nào sẽ tiếp tục gây ra lỗi ABA?**
- **Mục đích của câu hỏi:** Đánh giá khả năng hiểu rõ sự khác biệt giữa hai lớp Atomic này trong gói `java.util.concurrent.atomic`.
- **Giải thích / Trả lời:** `AtomicMarkableReference` sử dụng một biến `boolean` (đúng/sai) để đánh dấu xem đối tượng đã bị thay đổi hay chưa. Vì nó chỉ có 2 trạng thái, nên rất dễ gặp phải lỗi ABA trong các kịch bản bị thay đổi lặp lại. Ví dụ: Ban đầu dữ liệu là `A` với trạng thái đánh dấu là `false`. Thread 2 đổi từ `A` sang `B` và đổi trạng thái thành `true`. Sau đó Thread 3 đổi lại từ `B` sang `A` và đổi trạng thái về lại `false`. Lúc này, nếu Thread 1 tỉnh dậy kiểm tra, thấy dữ liệu vẫn là `A` và trạng thái đánh dấu vẫn là `false`, lệnh CAS sẽ tiếp tục thành công sai lệch. Do đó, chỉ có `AtomicStampedReference` (sử dụng một số nguyên tăng dần cho mỗi lần thay đổi) mới đảm bảo không bao giờ bị trùng lặp lại phiên bản cũ, giúp giải quyết hoàn toàn lỗi ABA.

**2. [System Design] Có nên dùng một `AtomicStampedReference` để thay thế hoàn toàn cho `synchronized` nhằm giải quyết mọi lỗi Race Condition trong ứng dụng hay không? Hậu quả là gì nếu áp dụng sai cách?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về phạm vi áp dụng của thuật toán Lock-Free và các lớp Atomic.
- **Giải thích / Trả lời:** Hoàn toàn không được phép áp dụng như vậy. `AtomicStampedReference` (và các lớp Atomic khác) chỉ giải quyết được Race Condition trên một biến duy nhất. Nếu logic nghiệp vụ của bạn yêu cầu cập nhật đồng thời từ 2 biến trở lên (ví dụ: chuyển tiền cần trừ tiền ở tài khoản A và cộng tiền vào tài khoản B cùng lúc), bạn không thể dùng `AtomicStampedReference` (vì thuật toán Lock-Free không thể khóa để cập nhật đồng thời nhiều biến ở cùng một thời điểm). Trong trường hợp đó, bạn bắt buộc phải sử dụng `synchronized` hoặc `ReentrantLock`. Sử dụng thuật toán Lock-Free sai ngữ cảnh sẽ làm sai lệch toàn bộ logic nghiệp vụ.

## 7. Exercises

- **Basic:** Tạo class `ABADemo`. Viết một chương trình tái hiện lại lỗi ABA. Tạo một biến `AtomicInteger balance = new AtomicInteger(100)`. Tạo 3 luồng (Thread): Thread 1 đọc giá trị `100` rồi tạm dừng bằng cách ngủ `100ms`, sau đó thức dậy chạy lệnh `compareAndSet(100, 50)`. Thread 2 chạy lệnh `compareAndSet(100, 50)` ngay lập tức. Thread 3 ngủ `50ms` (đợi Thread 2 chạy xong) rồi chạy lệnh `compareAndSet(50, 100)`. Chạy chương trình và in ra kết quả của Thread 1 xem nó có cập nhật thành công hay không.
- **Implementation:** Tạo class `ABAFixer`. Sao chép lại đoạn mã gây lỗi ABA ở bài Basic. Sửa lại toàn bộ bằng cách sử dụng `AtomicStampedReference`. Chạy lại chương trình và quan sát xem Thread 1 lúc này có còn bị cập nhật thành công sai lệch nữa hay không.

## 8. References & Cross References
- **See Also:** [192-CAS.md](192-CAS.md), [190-Atomic-Classes.md](190-Atomic-Classes.md).
- **Prerequisites:** [Lock-Free Algorithms].
- **Official Documentation:** [AtomicStampedReference (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicStampedReference.html).
