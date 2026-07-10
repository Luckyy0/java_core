```yaml
Difficulty: Hard
Prerequisites:
  - 400-Virtual-Threads
  - 120-ThreadPoolExecutor
  - 131-CompletableFuture
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Low (Tính năng mới)
Production Importance: High (Tương lai của lập trình đồng thời)
Java Version:
  - Java 21+ (Preview feature, cần --enable-preview)
```

# 402 - Sự Gọn Gàng Của Cấu Trúc (Structured Concurrency) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Virtual Thread làm cho việc tạo luồng trở nên siêu rẻ mạt. Bạn có thể dễ dàng tách 1 request thành 10 luồng con (Subtasks) để gọi 10 API song song.
Nhưng rắc rối bắt đầu nảy sinh:
- Điều gì xảy ra nếu Luồng Mẹ (Parent Thread) bị lỗi và kết thúc sớm? 10 Luồng Con (Child Threads) vẫn tiếp tục chạy ngầm vô thời hạn (Tạo ra hiện tượng Luồng Mồ Côi - Orphan Threads), gây lãng phí tài nguyên.
- Điều gì xảy ra nếu Luồng Con thứ 1 báo lỗi ngay lập tức? 9 Luồng Con còn lại vẫn ngoan cố chạy xong, dù kết quả cuối cùng chắc chắn sẽ là thất bại. Tại sao không Hủy (Cancel) luôn 9 luồng kia cho rảnh nợ?

Trước Java 21, để xử lý việc "Hủy chéo" này, bạn phải dùng `CompletableFuture` với cú pháp cực kỳ phức tạp.
**Structured Concurrency (Lập trình đồng thời có cấu trúc)** ra đời để biến việc quản lý vòng đời của nhiều luồng trở nên gọn gàng như một khối `if-else` thông thường.

Kết thúc bài học, bạn sẽ hiểu cách gom nhóm các luồng bằng `StructuredTaskScope` và hai mô hình xử lý lỗi kinh điển: ShutdownOnFailure và ShutdownOnSuccess.

---

## 2. Ý Tưởng Cốt Lõi (The Core Idea)

Khái niệm "Structured" lấy cảm hứng từ cấu trúc khối `{ ... }` trong lập trình tuần tự.
Khi bạn mở ngoặc `{`, mọi biến tạo ra bên trong sẽ bị hủy khi đóng ngoặc `}`.
**Structured Concurrency áp dụng nguyên lý đó cho Luồng:** Khi một Luồng Mẹ mở một "Phạm vi tác vụ" (Task Scope), mọi Luồng Con sinh ra bên trong scope đó BẮT BUỘC PHẢI KẾT THÚC (hoặc bị hủy) TRƯỚC KHI Luồng Mẹ thoát khỏi scope.

Code Java sẽ trông như thế này (Sử dụng `try-with-resources`):
```java
try (var scope = new StructuredTaskScope<Object>()) {
    // 1. Tạo các luồng con
    Subtask<String> task1 = scope.fork(() -> callApiA());
    Subtask<Integer> task2 = scope.fork(() -> callApiB());

    // 2. CHỜ TẤT CẢ luồng con hoàn thành (hoặc thất bại)
    scope.join(); 

    // 3. Xử lý kết quả (Nếu code chạy đến đây, chắc chắn các luồng con đã dừng)
    String a = task1.get();
    Integer b = task2.get();
} // 4. Đóng scope. Nếu còn luồng con nào ngoan cố chạy, nó SẼ BỊ HỦY (Interrupt) lập tức!
```

---

## 3. Hai Chiến Thuật Xử Lý Điển Hình

Class cơ bản `StructuredTaskScope` chờ TẤT CẢ các luồng hoàn thành. Nhưng trong thực tế, ta thường dùng 2 class con của nó cho 2 bài toán kinh điển:

### Chiến thuật 1: ShutdownOnFailure (Hỏng một, Hủy tất cả)
**Bài toán:** Bạn cần tổng hợp thông tin User (Lấy Profile từ DB, lấy Số dư từ API Ví, lấy Lịch sử từ API Log). Chỉ cần 1 trong 3 cái thất bại, cả Request coi như hỏng.
**Cách giải quyết:** Nếu luồng lấy Profile báo lỗi (`Exception`), ngay lập tức Gửi tín hiệu Hủy (Interrupt) luồng lấy Số dư và luồng lấy Lịch sử (Dù chúng chưa chạy xong) để tiết kiệm tài nguyên.

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<Profile> pTask = scope.fork(() -> getProfile());
    Subtask<Balance> bTask = scope.fork(() -> getBalance());

    scope.join();          // Chờ tất cả xong, HOẶC chờ đến khi có 1 cái lỗi đầu tiên
    scope.throwIfFailed(); // Nếu có luồng lỗi, quăng Exception ra đây luôn
    
    // Nếu qua được dòng trên, chắc chắn tất cả đều thành công
    return new UserData(pTask.get(), bTask.get());
}
```

### Chiến thuật 2: ShutdownOnSuccess (Thành công một, Hủy tất cả cái chậm hơn)
**Bài toán:** Trạm thời tiết cần lấy thông tin nhiệt độ. Có 3 Sensor (A, B, C) đo cùng một thứ. Sensor nào phản hồi NHANH NHẤT thì lấy kết quả của nó, HỦY các lời gọi đến 2 Sensor chậm chạp còn lại.

```java
try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {
    scope.fork(() -> getTemperatureFromSensorA());
    scope.fork(() -> getTemperatureFromSensorB());
    scope.fork(() -> getTemperatureFromSensorC());

    scope.join(); // Chờ đến khi có THẰNG ĐẦU TIÊN trả về thành công

    // Lấy kết quả của thằng nhanh nhất. 2 thằng kia đã tự động bị Interrupted!
    String fastestResult = scope.result(); 
    return fastestResult;
}
```

---

## 4. Bức Tranh Lớn Về Khả Năng Quan Sát (Observability)

Không chỉ giúp code ngắn hơn, Structured Concurrency giúp JVM tạo ra một **Cây phả hệ (Thread Tree)** rõ ràng.
Trong các công cụ phân tích luồng (Ví dụ Thread Dump, JFR), bạn sẽ thấy rõ: Luồng Mẹ A -> Đang chứa Luồng Con B và Luồng Con C.
Nếu dùng `CompletableFuture` hay `ExecutorService` cũ, luồng A, B, C hoàn toàn là người dưng nước lã (Nằm rời rạc trong Pool), cực kỳ khó để Trace khi có lỗi xảy ra.

---

## 5. Interview Questions

**1. [Thiết Kế] Tại sao `StructuredTaskScope` lại bắt buộc phải dùng với khối `try-with-resources`? Điều gì xảy ra khi khối try đóng lại?**
- **Giải thích**: 
Bắt buộc dùng `try-with-resources` để đảm bảo tính chất "Cấu trúc" (Structured).
Khi khối `try` kết thúc (cho dù kết thúc bình thường, hay do Exception quăng ra, hay do lệnh `return` sớm), phương thức `close()` của `StructuredTaskScope` sẽ TỰ ĐỘNG được gọi ngầm.
Bên trong phương thức `close()`, nó thực hiện hai hành động quyết liệt:
1. Gửi tín hiệu `Thread.interrupt()` tới TẤT CẢ các luồng con (Subtasks) vẫn còn đang chạy ngầm bên trong scope.
2. `join()` và block Luồng Mẹ cho đến khi tất cả luồng con thực sự chết hẳn.
Điều này ĐẢM BẢO TUYỆT ĐỐI rằng: Không có bất kỳ "Luồng mồ côi" nào có thể sống sót chạy rò rỉ ra bên ngoài ranh giới của khối `try`. Đây là bảo chứng cao nhất để chống rò rỉ bộ nhớ/tài nguyên trong lập trình đồng thời.

---

## 6. References & Cross References
- **See Also**: [400-Virtual-Threads.md](400-Virtual-Threads.md), [131-CompletableFuture.md](131-CompletableFuture.md).
- **Concept**: Structured Concurrency, StructuredTaskScope, ShutdownOnFailure, ShutdownOnSuccess, Thread Tree, Orphan Threads.
