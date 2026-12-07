```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - 180-volatile
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cực kỳ thường gặp khi bị ép tối ưu hiệu năng không dùng Lock)
Production Importance: High (Bộ xương sống của lập trình Lock-Free tốc độ cao)
Java Version:
  - 1.5
```

# 190 - Các lớp Atomic (Atomic Classes)

## 1. Learning Objective (Mục tiêu học tập)
Nếu được hỏi: Làm sao để 10 luồng cùng cộng biến `int count = 0` lên 1000 mà không bị sai số? Nhiều lập trình viên sẽ ngay lập tức sử dụng từ khóa `synchronized`. Mã có thể chạy đúng, nhưng tốc độ sẽ giảm đáng kể do các luồng phải chờ đợi lẫn nhau.

Từ Java 1.5, gói **`java.util.concurrent.atomic`** ra đời để hỗ trợ lập trình **Lock-Free (Không sử dụng khóa)**. Thay vì sử dụng cơ chế khóa của hệ điều hành (OS) để ép các luồng phải chờ đợi, các lớp atomic tận dụng các chỉ thị phần cứng (hardware instructions) ở mức CPU. Kết thúc bài này, bạn sẽ hiểu rõ tại sao toán tử `count++` không an toàn trong môi trường đa luồng, nắm vững cơ chế hoạt động của 4 lớp cơ bản (`AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference`), và cách sử dụng các API này để đạt hiệu suất cao với độ phức tạp O(1).

## 2. The `count++` Deception (Vấn đề của phép cộng thông thường)

Nhiều lập trình viên lầm tưởng rằng toán tử `count++` là một thao tác nguyên tử (atomic - không thể bị chia cắt).
**Thực tế:** CPU xử lý lệnh này thành 3 thao tác hoàn toàn rời rạc:
1. **READ (Đọc):** Lấy giá trị của biến `count` từ bộ nhớ chính lên thanh ghi (Ví dụ: đọc giá trị là 10).
2. **MODIFY (Sửa đổi):** Tăng giá trị đó lên 1 (Thành 11).
3. **WRITE (Ghi):** Ghi kết quả mới đè lên vùng bộ nhớ cũ.

👉 **Vấn đề Data Race (Race Condition):** Luồng A vừa đọc giá trị 10 (Bước 1) thì bị hệ điều hành tạm dừng (context switch). Luồng B chạy và thực hiện trọn vẹn 3 bước, tăng giá trị từ 10 lên 11 và ghi vào bộ nhớ. Lúc này, luồng A tiếp tục chạy với giá trị cũ là 10 đang lưu trong thanh ghi, nó tăng lên 11 và ghi đè kết quả của B. Kết quả cuối cùng bị mất đi một lần tăng do sự chồng chéo dữ liệu giữa các luồng.

---

## 3. The `Atomic` Arsenal (Các lớp Atomic cơ bản)

Thay vì sử dụng cơ chế block luồng ở mức hệ điều hành làm giảm hiệu suất, các lớp atomic thực hiện các thao tác nguyên tử. Một thao tác nguyên tử sẽ thực hiện trọn vẹn quá trình đọc-sửa-ghi mà không bị ngắt quãng bởi các luồng khác.

Bốn lớp atomic được sử dụng phổ biến nhất:
```java
AtomicInteger count = new AtomicInteger(0);    // Xử lý nguyên tử đối với kiểu int
AtomicLong money = new AtomicLong(100L);       // Xử lý nguyên tử đối với kiểu long
AtomicBoolean flag = new AtomicBoolean(false); // Xử lý nguyên tử đối với cờ boolean
AtomicReference<User> userRef = new AtomicReference<>(new User("Tĩnh")); // Cập nhật nguyên tử một tham chiếu đối tượng
```

---

## 4. Unlocking the Speed API (Các phương thức API quan trọng)

Dưới đây là các phương thức chính để thao tác nguyên tử (ví dụ với `AtomicInteger`, các lớp khác có cấu trúc tương tự).

### Các phương thức tính toán nguyên tử:
- `incrementAndGet()`: Tăng giá trị lên 1 rồi trả về kết quả mới (Tương đương `++count`).
- `getAndIncrement()`: Lấy giá trị hiện tại rồi mới tăng lên 1 (Tương đương `count++`).
- `addAndGet(int delta)`: Cộng thêm một lượng tùy ý vào giá trị hiện tại và trả về kết quả.

### Cơ chế so sánh và cập nhật (CAS):
- `compareAndSet(int expect, int update)`: **Trái tim của lập trình Lock-Free!** Phương thức này kiểm tra xem giá trị hiện tại trong bộ nhớ có đúng bằng giá trị kỳ vọng (`expect`) hay không. NẾU BẰNG ➔ Cập nhật thành giá trị mới (`update`). NẾU KHÁC ➔ Không làm gì cả và trả về false. Cơ chế này giúp cập nhật dữ liệu an toàn mà không cần khóa (Bài 191 sẽ đi sâu vào thuật toán CAS).

### Các phép toán phức tạp (Từ Java 8):
- `accumulateAndGet(int x, IntBinaryOperator op)`: Cho phép truyền vào một biểu thức Lambda (Ví dụ: hàm nhân hai số). CPU sẽ thực thi phép toán này một cách nguyên tử dựa trên giá trị hiện tại và tham số `x`. Phương thức này cung cấp sự linh hoạt cao, tương tự như `updateAndGet(x -> x * 2)`.

---

## 5. Under The Hood: The Magic of `Unsafe` (Cơ chế hoạt động bên dưới)

> [!TIP]
> Nếu xem mã nguồn của lớp `AtomicInteger`, bạn sẽ KHÔNG THẤY bất kỳ từ khóa `synchronized` nào.

Các lớp Atomic gọi trực tiếp đến các chỉ thị phần cứng của CPU thông qua lớp **`sun.misc.Unsafe`**:
- Nó sử dụng địa chỉ bộ nhớ trực tiếp của biến.
- Tận dụng chỉ thị hợp ngữ của CPU (Ví dụ: lệnh `CMPXCHG` trên kiến trúc x86).
- CPU sẽ đảm nhận việc so sánh và ghi dữ liệu trong đúng 1 chu kỳ xung nhịp. Không có luồng nào có thể xen ngang vào quá trình này. Điều này mang lại hiệu suất rất cao và hoàn toàn Lock-Free.

---

## 6. Interview Questions (Câu hỏi phỏng vấn)

**1. [Deep] Vấn đề gì có thể xảy ra nếu sử dụng `AtomicInteger` để làm bộ đếm (counter) trong môi trường có hàng triệu request đồng thời? Liệu nó có luôn tốt hơn `synchronized` không?**
- **Mục đích của câu hỏi:** Hiểu về hạn chế của vòng lặp Spin-Lock trong điều kiện tải cực cao (Heavy Contention).
- **Giải thích / Trả lời:** KHÔNG LUÔN TỐT HƠN. Các lớp Atomic xử lý rất nhanh trong điều kiện tải nhẹ hoặc trung bình (Light Contention). TUY NHIÊN, nếu có hàng triệu luồng cùng gọi `incrementAndGet()` đồng thời trên một biến duy nhất, cơ chế CAS bên dưới sẽ liên tục thất bại. Hệ quả là các luồng sẽ rơi vào vòng lặp vô tận (Spin-Lock) để thử nghiệm lại. Điều này dẫn đến việc CPU phải làm việc liên tục ở mức 100% nhưng không mang lại kết quả, gây lãng phí tài nguyên nghiêm trọng. Ở trạng thái tải cực cao, `synchronized` có thể tốt hơn vì nó yêu cầu hệ điều hành đưa các luồng chờ vào trạng thái ngủ (Sleep/Waiting), tránh lãng phí chu kỳ CPU. (Để tối ưu bộ đếm đưới tải cao, nên dùng `LongAdder` - Bài 193).

**2. [System Design] Có nên dùng `AtomicReference` để chứa một đối tượng lớn (như User) và kỳ vọng rằng việc thay đổi các thuộc tính bên trong đối tượng đó sẽ an toàn (Thread-safe) hay không?**
- **Mục đích của câu hỏi:** Phân biệt giữa tham chiếu nguyên tử và trạng thái của đối tượng.
- **Giải thích / Trả lời:** HOÀN TOÀN SAI LẦM. Lớp `AtomicReference` chỉ đảm bảo tính nguyên tử cho **DUY NHẤT CON TRỎ ĐỊA CHỈ** của đối tượng. Việc gọi `userRef.set(newUser)` là an toàn. NHƯNG nếu bạn lấy đối tượng ra và thay đổi dữ liệu bên trong bằng hàm `userRef.get().setName("New Name")`, thao tác này hoàn toàn KHÔNG an toàn và dễ dẫn đến Data Race. Để dữ liệu bên trong an toàn, đối tượng được đưa vào `AtomicReference` phải là đối tượng bất biến (Immutable Object).

**3. [Basic] Biến lưu trữ giá trị bên trong `AtomicInteger` có đặc điểm gì về mặt hiển thị bộ nhớ (Visibility) so với biến `volatile`?**
- **Mục đích của câu hỏi:** Hiểu mối quan hệ giữa các lớp Atomics và từ khóa volatile.
- **Giải thích / Trả lời:** HOÀN TOÀN TƯƠNG ĐƯƠNG VỀ TÍNH NĂNG VISIBILITY! Biến lưu trữ giá trị bên trong các lớp Atomic đều được khai báo với từ khóa `volatile` (Ví dụ: `private volatile int value;`). Nhờ vậy, chúng không chỉ đảm bảo tính nguyên tử (Atomicity) cho các thao tác đọc/ghi, mà còn kế thừa 100% tính năng hiển thị bộ nhớ (Visibility) và chống sắp xếp lại lệnh (Instruction Reordering) từ từ khóa `volatile`.

## 7. Exercises (Bài tập)

- **Basic:** Tạo một biến `AtomicInteger count = new AtomicInteger(0);`. Tạo 10 luồng, mỗi luồng gọi hàm `count.incrementAndGet()` 1000 lần. Chờ cho tất cả các luồng chạy xong ở luồng `main` và in ra `count.get()`. Bạn sẽ luôn nhận được kết quả chính xác là `10000` mà không bị mất dữ liệu do Race Condition. Hãy thử làm tương tự với biến `int` thông thường để so sánh (kết quả thường sẽ bị mất mát dữ liệu và nhỏ hơn 10000).
- **Implementation:** Tự thiết kế một lớp `RateLimiterLockFree` sử dụng `AtomicInteger counter = new AtomicInteger(5)`. Viết phương thức `boolean tryAcquire()`. YÊU CẦU: KHÔNG sử dụng từ khóa `synchronized` hay lớp `Lock`. Sử dụng vòng lặp `while` kết hợp với phương thức `compareAndSet` để kiểm tra, nếu `counter > 0` thì giảm đi 1 và trả về `true`, nếu bằng 0 thì trả về `false`. (Đây là cách tự triển khai vòng lặp Spin-Lock với CAS, một kỹ thuật sẽ được học ở bài 191).

## 8. References & Cross References
- **See Also:** [191-CAS-Algorithm.md](192-CAS.md), [193-LongAdder.md](191-LongAdder.md).
- **Prerequisites:** [180-volatile.md](180-volatile.md).
- **Official Documentation:** [java.util.concurrent.atomic API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/package-summary.html).
