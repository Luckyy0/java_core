```yaml
Difficulty: Medium
Prerequisites:
  - Garbage Collection (WeakReference)
  - ThreadPool (Mô hình tái sử dụng luồng)
Estimated Reading Time: 30 min
Estimated Practice Time: 15 min
Interview Frequency: High (Gần như 100% khi phỏng vấn Spring Boot/Backend sẽ bị hỏi memory leak của ThreadLocal)
Production Importance: High (Trái tim của Spring Security Context, Transaction Management)
Java Version:
  - 1.2
```

# 199 - Biến cục bộ độc tuyến (ThreadLocal) (Bản bách khoa toàn thư)

## 1. Learning Objective (Mục tiêu học tập)
Làm sao để 1000 luồng (Thread) cùng sử dụng một biến có tên là `userId` mà không bao giờ bị ghi đè dữ liệu lên nhau, và cũng không cần sử dụng đến cơ chế khóa (lock-free tuyệt đối)? 
Cách tốt nhất để giải quyết tranh chấp dữ liệu là không chia sẻ dữ liệu đó. Cấp cho mỗi luồng một bản sao (copy) độc lập. Đó là nguyên lý hoạt động của **`java.lang.ThreadLocal`**. Kết thúc bài này, bạn sẽ hiểu rõ cấu trúc của `ThreadLocalMap` bên trong mỗi luồng, vai trò của `WeakReference` trong việc chống tràn bộ nhớ, và thảm họa rò rỉ bộ nhớ (memory leak) có thể xảy ra khi bạn sử dụng ThreadLocal cùng với ThreadPool.

## 2. The Illusion of Shared Memory (Ảo giác biến dùng chung)

Dựa vào cách khai báo, biến này có vẻ như là một biến toàn cục (global) dùng chung cho mọi luồng:
```java
// Thường khai báo là public static (một biến dùng chung)
public static final ThreadLocal<String> currentUser = new ThreadLocal<>();

// Khi Thread A thực thi:
currentUser.set("Dữ liệu của luồng A");

// Khi Thread B thực thi:
currentUser.set("Dữ liệu của luồng B"); 

// Khi Thread A đọc dữ liệu:
System.out.println(currentUser.get()); // Chắc chắn in ra "Dữ liệu của luồng A"
```
👉 Mặc dù mọi luồng đều gọi đến cùng một biến `currentUser`, nhưng dữ liệu đọc ra lại là dữ liệu độc lập của từng luồng. Hoàn toàn không có hiện tượng dữ liệu bị ghi đè chéo lên nhau.

---

## 3. The Secret Chamber (Mật thất `ThreadLocalMap`)

Cơ chế này hoạt động như thế nào?
Thực tế, đối tượng `ThreadLocal` không hề lưu trữ bất kỳ dữ liệu nào. Nó chỉ đóng vai trò là một khóa (key). 
Nơi thực sự chứa dữ liệu nằm bên trong chính đối tượng `Thread` đang thực thi. 
Bên trong lớp `java.lang.Thread` có một biến quan trọng:
```java
public class Thread implements Runnable {
    // Mỗi luồng đều lưu trữ một bản đồ riêng biệt:
    ThreadLocal.ThreadLocalMap threadLocals = null; 
}
```

**Hành động `currentUser.set("A")` sẽ chạy theo các bước sau:**
1. Lấy ra luồng đang chạy hiện tại (sử dụng `Thread.currentThread()`).
2. Truy cập vào `ThreadLocalMap` của luồng đó (lấy từ biến `threadLocals`).
3. Đưa vào bản đồ đó một cặp giá trị (key-value): Key chính là đối tượng `currentUser` (biến ThreadLocal), và Value là chuỗi `"A"`.

👉 Vì vậy, mỗi luồng đều có một bản đồ lưu trữ dữ liệu khác nhau, nên chúng hoàn toàn độc lập và không bao giờ bị can thiệp bởi dữ liệu của luồng khác.

---

## 4. The WeakReference Key (Chìa khóa WeakReference)

Trong cấu trúc của `ThreadLocalMap`, có một điểm thiết kế rất quan trọng:
Key của bản đồ này (tức là đối tượng ThreadLocal) không được tham chiếu bằng một liên kết mạnh (strong reference). Nó được bọc trong một **`WeakReference`**.
```java
// Mã nguồn bên trong JDK:
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;
    Entry(ThreadLocal<?> k, Object v) {
        super(k); // Key bị bọc trong WeakReference
        value = v; // Nhưng VALUE (dữ liệu thật) VẪN LÀ STRONG REFERENCE
    }
}
```

**Tại sao phải dùng WeakReference cho Key?**
Nếu bạn giải phóng đối tượng `ThreadLocal` ở chương trình chính (ví dụ: gán `currentUser = null`). Nếu Key là một tham chiếu mạnh (strong reference), Garbage Collector (GC) sẽ không thể xóa được đối tượng `ThreadLocal` này vì nó vẫn đang được tham chiếu bên trong `ThreadLocalMap` của luồng. Việc sử dụng `WeakReference` giúp Key có thể được GC dọn dẹp khi không còn tham chiếu mạnh nào bên ngoài, mặc dù Key đó vẫn nằm trong Map (lúc đó Entry của Map sẽ có Key bằng null).

---

## 5. The ThreadPool Catastrophe (Thảm họa rò rỉ bộ nhớ với ThreadPool)

> [!CAUTION]
> Thiết kế bọc `WeakReference` cho Key là một nguyên nhân tiềm ẩn gây ra lỗi rò rỉ bộ nhớ (memory leak) nếu không được xử lý đúng cách. Đây chính là thủ phạm gây ra lỗi tràn bộ nhớ (Out Of Memory)!

**Vụ án gây ra lỗi OutOfMemory (OOM) trên máy chủ:**
1. Máy chủ (như Tomcat/Spring) sử dụng một **ThreadPool** chứa 200 luồng. Đặc tính của ThreadPool là các luồng này không bao giờ bị hủy; chúng hoàn thành công việc rồi trở về trạng thái chờ yêu cầu mới tới.
2. Một yêu cầu được gửi tới máy chủ, Luồng 1 nhận xử lý và gọi hàm `ThreadLocal.set(Một_Cục_Data_5MB)`. Cục dữ liệu 5MB này được lưu vào `ThreadLocalMap` của Luồng 1.
3. Yêu cầu xử lý xong, Luồng 1 được trả về ThreadPool và chuyển sang trạng thái chờ.
4. **Thảm họa ở đây:** Cục dữ liệu 5MB nằm trong `ThreadLocalMap` của Luồng 1 **sẽ nằm đó mãi mãi và không bao giờ bị GC dọn dẹp!** Bởi vì Value của Map là một tham chiếu mạnh (strong reference), và bản thân Luồng 1 vẫn còn sống trong ThreadPool.
5. Nếu có hàng triệu yêu cầu liên tục, các luồng trong ThreadPool sẽ tích tụ hàng ngàn cục dữ liệu rác khổng lồ. Máy chủ sẽ nhanh chóng sập vì lỗi Out Of Memory (OOM).

**👉 Giải pháp bắt buộc:**
Luôn luôn phải sử dụng khối lệnh `try / finally` khi làm việc với `ThreadLocal`. Ở khối `finally`, bạn phải chủ động dọn dẹp dữ liệu bằng lệnh `remove()`:
```java
try {
    currentUser.set("User 123"); // Đưa dữ liệu vào ThreadLocal
    // ... Chạy logic ứng dụng ...
} finally {
    currentUser.remove(); // TỐI QUAN TRỌNG! Xóa dữ liệu khỏi ThreadLocalMap
}
```

---

## 6. Interview Questions

**1. [Deep] Dựa vào thiết kế của `ThreadLocalMap`, tại sao Java không thiết kế cả Key và Value đều là `WeakReference` để tránh hoàn toàn tình trạng rò rỉ bộ nhớ (memory leak)?**
- **Mục đích của câu hỏi:** Đánh giá sự am hiểu về Garbage Collection và đặc tính của `WeakReference`.
- **Giải thích / Trả lời:** Nếu Value cũng được thiết kế là `WeakReference`, thì dữ liệu của bạn (ví dụ cục dữ liệu 5MB) có thể dễ dàng bị Garbage Collector dọn dẹp bất cứ lúc nào, vì nó không có tham chiếu mạnh nào khác ngoài bản đồ (map). Điều này dẫn đến việc dữ liệu bị mất tích đột ngột giữa chừng khi ứng dụng vẫn đang xử lý luồng công việc (chưa xử lý xong yêu cầu nhưng dữ liệu đã bị dọn dẹp sạch). Do đó, Value bắt buộc phải là tham chiếu mạnh (strong reference). Và vì thế, lập trình viên phải chủ động gọi `remove()` để tránh rò rỉ bộ nhớ.

**2. [System Design] Có nên dùng `ThreadLocal` để truyền dữ liệu (như thông tin phiên đăng nhập) giữa luồng chính (Main Thread) và các luồng con (Worker Thread) do luồng chính tạo ra không? Hệ quả là gì?**
- **Mục đích của câu hỏi:** Hiểu chính xác vòng đời và phạm vi hoạt động của `ThreadLocal` giữa các luồng.
- **Giải thích / Trả lời:** Hoàn toàn không nên. Đúng như tên gọi, `ThreadLocal` là **độc tuyến (local to thread)**. Điều đó có nghĩa là nếu luồng chính lưu trữ dữ liệu, luồng con sẽ không thể thấy dữ liệu đó. Khi luồng con mở `ThreadLocalMap` của nó, nó sẽ không thấy bất kỳ dữ liệu nào của luồng chính vì chúng độc lập với nhau. Để giải quyết bài toán truyền dữ liệu từ luồng cha sang luồng con, Java cung cấp một lớp khác tên là `InheritableThreadLocal` (sẽ được tìm hiểu ở các bài sau).

## 7. Exercises

- **Basic:** Tạo một lớp có tên `SimpleDateFormatBug`. Khai báo một biến `static SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");`. Khởi tạo 10 luồng chạy đồng thời và cùng gọi `sdf.parse("2026-07-09")`. Bạn sẽ quan sát thấy chương trình ném ra ngoại lệ (Exception) vì `SimpleDateFormat` không an toàn (thread-safe) trong môi trường đa luồng. Hãy sửa lỗi này bằng cách sử dụng `ThreadLocal<SimpleDateFormat>` để mỗi luồng có một phiên bản `SimpleDateFormat` riêng, giúp chương trình chạy mượt mà mà không xảy ra lỗi.
- **Implementation:** Xây dựng một lớp `UserContextHolder` để giả lập cơ chế làm việc của Spring Security. Khai báo `private static final ThreadLocal<String> userHolder = new ThreadLocal<>();`. Viết các phương thức `setUserId`, `getUserId`, và `clear()` (gọi lệnh remove). Viết một bộ lọc (Filter) (dùng vòng lặp while để giả lập chu kỳ xử lý request). Trong bộ lọc này, gọi `setUserId` ở đầu vòng lặp và sử dụng khối `try / finally` để đảm bảo phương thức `clear()` luôn được gọi ở cuối mỗi vòng lặp.

## 8. References & Cross References
- **See Also:** [200-InheritableThreadLocal.md](200-InheritableThreadLocal.md).
- **Prerequisites:** [Garbage Collection (WeakReference)].
- **Official Documentation:** [ThreadLocal API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/ThreadLocal.html).
