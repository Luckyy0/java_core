```yaml
Difficulty: Advanced
Prerequisites:
  - 168-Callable
  - 169-Future
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Nhưng đắt giá để chứng minh kiến thức chuyên sâu JVM)
Production Importance: High (Nền tảng vận hành ngầm của toàn bộ ThreadPool)
Java Version:
  - 1.5
```

# 170 - Lõi Chuyển Đổi Tương Lai (FutureTask) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Callable là Trà Sữa (Bên trong chứa nước Data), Future là Biên Lai (Phiếu Hẹn). Thì **`FutureTask` chính là CÁI CỐC NHỰA (Container) đựng ly trà đó**.
Chương này sẽ dắt bạn đi thẳng vào Mã Nguồn Nội Bộ (`Source Code Cấp Thấp`) Của Java. Giải mã sự lai tạp quái dị (Đa Kế Thừa Giao Diện) giúp biến một khối việc Cổ Đại (`Runnable`) mang linh hồn Hiện Đại (`Future`). Nắm vững Cỗ Máy Trạng Thái Đáy (State Machine) mà Thằng Cốc Nhựa Này Đảo Điên Bảo Vệ Dữ Liệu Chống Rách OOM Bằng Động Cơ So Sánh Khóa Phẳng (CAS Memory).

## 2. Inheritance Hierarchy & Interfaces (Gia Phả Quái Dị Bậc Nhất)

Vấn Đề Kẹt Thắt Lịch Sử Máy Ảo Java Đặt Ra Ở Bài 168: 
Máy Hệ Điều Hành `Thread` CHỈ CHẤP NHẬN NUỐT Đối Tượng Loại `Runnable`. Nó Cự Tuyệt Loại `Callable` Và Cự Tuyệt Phiếu `Future`.
Để Mở Khóa Đút Bơm Lệnh Cầm Chạy Không Cần Viết Lại Nền Tảng C++. Nhóm JDK Đẻ Ra 1 Thằng Đứng Ở Ranh Giới Giao Thoa Sức Mạnh Lai Kép:

```java
// 1. Giao Diện Chắp Vá Trái Phải
public interface RunnableFuture<V> extends Runnable, Future<V> {
    void run(); // Thằng Cha Bên Trái Ép Chữ Ký Này
}

// 2. Class Lõi Mép Chắp Vá Sinh Tổ Hợp Chạy Thực Tế
public class FutureTask<V> implements RunnableFuture<V> {
    private Callable<V> callable; // Bụng Nuốt Gọn Gọi Mã
    private Object outcome;       // Mỏ Bọc Dấu Đóng Tiền Chạy Data Xong Lưu Cốc!
    // ...
}
```

👉 **Tuyệt Phẩm Ngụy Trang Kiến Trúc:** `FutureTask` Đi Nộp Hồ Sơ Tới Sảnh Xin Máy Tính OS `Thread`. Bọn OS Nhìn Nó Ra Là Thằng `Runnable` Bình Thường, Mừng Rỡ Đóng Dấu Cho Phép Sinh Lệnh Tạo Luồng Mới C. 
Khi Chạy Xong Mã, Nhạc Trưởng Trục Main Ra Quầy Hỏi Phiếu Rút Tiền Hàng Lọc Data Chữ Gọi Hàm Chặn `get()`. Nó Trở Cờ Lật Bài Đóng Vai Quản Gia Cầm Kẹp Giữ Chặt Tờ `Future` Đưa Cất Đồ Xuống Sàn Cho Đợi Rút Sạch Tiền Lên Giỏi Hoàn Hảo Hóa! Mượt Cực Mướt Ngầm (Facade/Adapter Wrapper Pattern Chói Sáng).

## 3. Internal State Machine (7 Trạng Thái Hạt Nhân Đáy Lọc Của Cái Cốc Nhựa)

`FutureTask` Tự Sinh Ra Một Cuộc Chiến Nội Trạng Để Chặn Khóa Báo Thread Hồi Rác (Không Dùng Trạng Thái Của `Thread`).

Mã Nguồn Của Nó Có Sẵn 7 Con Số Ngầm Chạy Gắn Gãy:
```java
private volatile int state; // Biến Xuyên Mạng Chặn Cực Nhạy Khóa Non-Block Bơm Cache Lõi
private static final int NEW          = 0;
private static final int COMPLETING   = 1;
private static final int NORMAL       = 2;
private static final int EXCEPTIONAL  = 3;
private static final int CANCELLED    = 4;
private static final int INTERRUPTING = 5;
private static final int INTERRUPTED  = 6;
```
1. **`NEW`:** Trái Bơm Mới Ráp Xong Kẹp Chờ Thả Chạy. (Đợi Nhét Vô Lò Mổ).
2. **`COMPLETING`:** Lính Đang Hát Gõ Mã Chạy Bụng Hàm Callable Mới Vừa Xong Trút Data, Chuẩn Bị Đóng Gói Nhét Data Vô Cốc Đáy outcome Chặn RAM. Bước Rìa Lưng Chừng.
3. **`NORMAL`:** Nhét Data Hoàn Mĩ Xong Sạch Đẹp Ngọt Không Lỗi. Phiếu Gọi Main Tự Giật Dậy Ăn Data Cười To!
4. **`EXCEPTIONAL`:** Lính Bị Rụng Văng Máu Ngoại Lệ Crash. Ném Nguyên Cục Error Trùm Túi Bọc Dục Góc `outcome`.
5. **`CANCELLED` / `INTERRUPTED`:** Main Đấm Chặn Hủy. Giết Băm Gọi Ánh Sáng Xanh Phụt Xóa Bỏ Sổ.

---

## 4. Execution Flow Analysis (Hành Trình Sinh Chuyển Nội Lệnh Từ Đáy Hàm Run)

Bạn có Tò Mò Rằng Thực Chất Cái Phương Thức Cổ Hủ Của `Runnable` (Tức Là Phương Thức `run()`) Bên Trong Chứa Ma Thuật Gì Của Cục FutureTask? Hãy Tách Vỏ!

```java
// Mô phỏng Giản Đơn Code Nguồn Lõi Của FutureTask.java (JDK)
public void run() {
    if (state != NEW) return; // Chặn Ép Không Cho Thằng Luồng Nào Rớ Nhấn Gọi Chạy Khống Lần 2 Kéo Chết Data
    
    try {
        Callable<V> c = callable; // Bốc Súng Ra
        V result = c.call(); // 👉 BÓP CÒ! CHẠY GỌI CODE DATA BÊN TRONG! (Thread Lính Bị Nhốt Ơ Đây Mất Vài Giây)
        
        set(result); // Xong Xa Ống Dẫn Ép Ngược Phun Lên outcome (Trạng Thái Xoay Tức NORMAL)
    } catch (Throwable ex) {
        setException(ex); // Chết Rụng Bắn Lỗi? Cất Móc Thùng Đựng Vào outcome Giấu Nhẹm! (Trạng Thái Tức EXCEPTIONAL)
    }
}
```
**Phân Tích Cục Bộ Cực Sốc:**
Nếu Bạn Để Ý Mắt Kỹ, Mã Ngoại Lệ Thảm Sát Xuyên Trời (Throwable Ném Xóa Kể Cả OOM Hay Sập Class Cứng Khung Không Thể Cản) BỊ GÓI TUYỆT KÍN TRONG BỤNG TRY CATCH Này! Thằng Lính Này Rút Dao Tự Tử Vỡ Trái Tim Trong Đáy Hàm `call()`, Nhưng Cục `FutureTask` Đứng Cười Khẩy Gắp Xác Nhét Kho Đóng Gạch. Không Một Vết Máu Xé Toạc Xuyên Lên Bắn Chết Hệ Điều Hành Nhờ Cú Chặn Thấm Thấu `setException()`. Lỗi Được Cất Giữ Tĩnh Lặng Như Lò Lạnh Xác! Chờ Main Gọi Lệnh Phép Rút Đứng Sát Quan Tài `get()` Mới Trút Ồ Ạt Ra Trán Mặt Main. 

---

## 5. Thread Safety Mechanism (Kho Vũ Khí So Sánh Kẹp Đồng Bộ CAS Lock-Free)

Câu Chuyện Đắt Giá: Bể Pool Bắn Cùng 1 Lệnh Job FutureTask Cho 2 Thằng Lính Tranh Chạy Giật (Lỗi Người Gõ API Vô Tình 2 Lần Xin Vô Nhóm). Bọn Chúng Tranh Giành Chấm Gõ Vào Dòng Chạy `run()` Đòi Sửa Data Tường Đáy `outcome`. Bắn Chết Data.
Làm Sao Khối FutureTask Trống Rỗng Này Bảo Vệ Giữ Yên Toàn Mạng Thread-Safe?
👉 **Không Hề Xài Lệnh Đồng Bộ `synchronized` Kém Cỏi Khóa OS Màng Nặng Trì!**
Tác Giả JDK (Bậc Thầy Doug Lea) Đã Dùng 1 Thanh Đao Rút Rời Đáy Tầng Máy Khung Phần Cứng Assembly: Lệnh Khóa Hạt Nhân Nguyên Tử Siêu Khối So Sánh Gắn Xoáy O(1) Đỉnh Lõi **`CAS (Compare-And-Swap)`** Thần Thánh Của Unsafe (Chi Tiết Hẹn Gặp Lại Mổ Rộng CAS Tại Các Chương 19X Low-Level Học Điên Cuồng Nhất Phía Dưới). 
Thằng Nào Tới Khớp Dấu Mảnh Cờ Đóng Nhất Không Đụng Mảnh Thằng 2, Đánh Bắn Chéo Dòng Trượt Nháy Trùng Rụng Dây Block Gọi Sập Sườn Băng Chữ Bị Hất Đứng Đi Rửa Rác, Không Kẹt Cổ Đè Thread Cướp Core Bóp Ngộp Nghẹt Đẩy CPU Nháy Nhiệt Khủng Hoảng Phí Cổ Cửa Tường Lock Bức Bãi Chặn Rác Ổ! 

---

## 6. Performance & Usage Best Practices

1. **Khuyên Dùng:** Nếu bạn Cố Mò Viết Mã Lớp Cấp Cơ Bản Bằng Tay Đi Bóp Trực Diện Nắn Gọi Lệnh `new FutureTask(call)` Rùi Thả Đút Thread Thì Bạn Đang Sống Lùi Tại Thế Kỷ Trung Cổ (Nó Bị Mắc Bệnh Nặng Của Nhóm Gắn Tự Tạo Cháy Ngập Rác). Trực Bật Đóng `ExecutorService` Nã Pháo Lên Lò. Thằng Nhạc Trưởng Hồ Sẽ Tự Bọc Quả Hộp Nhựa Chuyển `FutureTask` Ngầm Cho Bạn Ở Cấp Máy Và Ném Xuống Mặt Bạn Phôi Khung Interface Mẹ `Future` Giấu Nhẹ Tên Lõi Xấu Này Mờ Mã Xa Nhất Có Thể Góp Sức Code Tinh Sạch Tuyệt Mảng Sống O(1)! 
2. **Tác Dụng Kéo Lỗ Lọc Khi Mắc Nợ Tự Viết Khung Tranh Đồ Án HĐH Vi Tính Khung Trục Trì Trệ Rìa (Cấu Trúc Tự Code Pool Phân Tích Lỗ Trống OS Engine)**: Bắt Buộc Dùng Trọng Lõi Thằng Này Mới Wrap Code Trực Khớp Luân Chuyển Tốc Nổ!

---

## 7. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Đáy Lõi `RunnableFuture<V>` Nối Rễ Bám 2 Bố Thằng `Runnable` Và Thằng `Future<V>`. Tại Sao Bố Của Cả JVM Là Cha Đẻ Doug Lea Phải Xây Tạo Lớp Đa Trùng Chéo Mặt `FutureTask` Mày Mò Rắc Rối Lai Nửa Hồn Nửa Dơi Dính Vậy Mới Chạy Xong Mạch? Giải Cứu Dòng Nén Dây Thắt Hẹp Nào Khóa Lưới Rễ Chỗ Đó?**
- **Mục đích của câu hỏi:** Nguyên lý Kiến trúc Bridge Adapter/Facade Bóp Nghẽn API Không Nối Liền.
- **Giải thích / Trả lời:** Trái Mìn Gốc Sâu Là Cấu Trúc Máy Tính Thread Cổ Xưa Khởi Tổ OS Bắt Buộc Sống 1 Đời Nuốt Interface Trơn Không Cửa Kín `Runnable` Đâm Nút Không Thay Đổi (Nếu Viết Lại Sập Banh Khung Móng Tòa Nhà JDK Dưới Đít Trái Đất Tương Thích Ngược Bản 1.0 Chết Cháy Các Tập Đoàn Khổng Lồ Sập Mặt). 
Mà Thằng Callable Cục Trả Dữ Liệu Vàng Rất Mới Mẻ Nổ Đời Phía Sau Lại Không Có Khúc Đuôi Nào Khớp Cái Khóa Kéo Răng Cưa Thread Đó Được. Nên Doug Lọc Khớp Khung Lưới Sinh Hạt Bọc Nhựa Này "Đưa Mặt Cũ Nhờ Nuốt Vô Lỗ OS Đấm Động Cơ (Nó Lên Vai Diễn Runnable)" - Khi Ra Cửa Lấy Gạo Lại Lộ Bụng Giấu Vàng Cho Người Rút Bát Tiền Mới (Nó Hóa Thân Rút Đỉnh Phiếu Chờ Future Gọi Xin Trả Góp Get). Đây Là Kỹ Thuật Bọc Tín Mã Cấp Hệ Xuyên Ánh Độc Nhất Nhịp Gọn Lịch Sử (Adapter Vĩ Đại Lót Dép Vượt Đầm Lầy).

**2. [System Design] Bên Trong Cái Khúc Chặn Mắc Nghẹn Thẳng Thớt Hàm Máu `run()` Của Cái Cục `FutureTask` Đó Ẩn Khung Bức Khép Nhốt Try Catch Ép Cụp Chặn Toàn Bọn Exception Ớn Lạnh! Bỏ Cấp Khóa Đóng Sập Đứt Rác Mã Xó Này Ảnh Hưởng Chí Mạng Code Trọng Thần Trạng Sống ThreadPool Nào Không Ngừng Đập? Lệnh Im Lặng Vứt Kho OOM Lặng Kéo Quá Ngâm Ma Hóa Ảo Đâu Sẽ Văng Ra Dữ Lửa Tắt Mặt Nếu Gặp Kẻ Đón Bật `get()` Gấp Kịp Code Cứu Chạy?**
- **Mục đích của câu hỏi:** Luân Hồi Trả Báo ExecutionException Xé Vỡ Khống Khung Giữ Yên Rác Trôi Sóng Cháy Kín (Silent Crash Hóa Chữa Gãy Ngầm).
- **Giải thích / Trả lời:** Nếu Lính Thread Đang Lướt Gọi Mã Nổ Xong Nát Sập Exception. NẾU FutureTask Không Dựng Kẽ Tường Chắn Bao Catch Bọc Kín Nhét Vô Hộp Nhựa Giữ Tĩnh Lặng Lại Kín Ở Lỗ `outcome`. Bắn Cứ Kéo Nhảy Đỏ Vụt Ra Sợi Gương Mảnh Trượt Chạy Luồng! ➔ Thread Lính Bơm Hồ Worker Pool Trúng Đạn Trọng Thương Gẫy Đứt Cỗ Chạy, Chết Ngạt Rời Bỏ Bể Cướp Đi Mất Trắng 1 Chiến Binh CPU Bọc Bể Lò Gây Bể Hao Mòn Thợ Bơm Chặn (Thiếu Lính Cày Nghẽn CPU Pool Rớt Dây). 
Do Đóng Chặn Nên Thợ Bơm Hoàn Toàn Vẫn Lướt Trọn Giấc Nghĩ Xong Task Khạc Nước Miếng An Bình Mạng Rẽ Khung Chạy Nhanh Đi Lấy Job Gói 2! Lỗi Chỉ Phục Kích Mờ Đục Chờ Đúng Thằng Main Phơi Tay Bấm Bật Kéo Dây Sát Dưới `get()`. Lúc Này Cú Trượt Cát Exception Vừa Văng Vụt Thẳng Rớt `ExecutionException` Cản Mắt Thằng Chờ Vừa Ôm Nguyên Hiện Trạng Vết Dấu `.getCause()` Chụp Bão Nổ Rõ Sạch Không Suy Xuyển Băng Rụng (Hoàn Toàn Lưu Sạch Hiện Trường Kẻ Chết). Mọi Nét Bảo Trọng Tốc Hỏa! 

## 8. Exercises

- **Basic:** Nhào Trực Chế Viết Code Vòng Bao Nhốt Thùng Mới Trực Diện Bọc Nhựa Gọi Nhấn Tay Trái Lệnh Trượt `new FutureTask<>(() -> {System.out.println("Tái Nổi Chóp"); return 99;})`. Xong Chế Kẹp Đầu OS Ảo Nhốt Cục `new Thread(futureTask).start();`. Trải Nháp Nhấn Phím Khóa Góc Đảo Hàm `futureTask.isDone()` Căng Tròn So Kẹp Trước Lúc Nhấn Đứt Gọi `get()` Lấy 99 Khung Chờ Lụm Ngọt Rất Xướng Lớp Xương Bao Khớp Cũ!
- **Implementation:** Đâm Ngược Tìm Lỗi Bức Bông Mở Mã Nguồn Nút Nổi Code Gốc Chuột Kính Lúp Của Khung `FutureTask.java` Trong JDK. Kéo Dò Mắt Tìm Hàm Khống `run()` Tróc Vạch Coi Kẽ Hở Rõ Mòng Ranh Khúc Cục Đóng Đinh Try Catch Nuốt Mát Nhẹ Không Gợn Sóng Của Doug Lea Kỹ Sư Trùm Soi Cầu Exception Hứng Mịn Đuôi Mã. 

## 9. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md), [169-Future.md](169-Future.md).
- **Official Documentation:** [FutureTask Javadoc (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/FutureTask.html).
