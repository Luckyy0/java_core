```yaml
Difficulty: Medium
Prerequisites:
  - 172-Executor
  - 168-Callable
  - 169-Future
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Extremely High
Production Importance: Critical (Dùng để đóng ngắt Server an toàn - Graceful Shutdown)
Java Version:
  - 1.5
```

# 173 - Cỗ Máy Dịch Vụ Luồng (ExecutorService Interface) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `Executor` chỉ là một khẩu súng thô sơ bắn phát một và **không có công tắc để Tắt Nguồn**, thì **`ExecutorService`** chính là một Cỗ Xe Tăng Đầy Đủ Nút Bấm.
Kết thúc chương này, bạn sẽ nắm bắt toàn bộ quyền năng quản lý Vòng Đời (Lifecycle) của một Hệ thống Bể Luồng (ThreadPool). Học cách Gửi việc có trả về (`submit`), cách Đóng cửa từ chối việc mới (`shutdown`), cách Rút dao chém chết các việc đang chạy dở (`shutdownNow`) và thiết lập Kiến Trúc Tắt Server An Toàn Gọn Gàng (Graceful Shutdown) mà mọi kĩ sư Backend phải biết.

## 2. Inheritance Hierarchy & Interface Definition

`ExecutorService` kế thừa trực tiếp từ `Executor` và nhồi thêm hàng loạt Vũ Khí Quản Lý Hạng Nặng.
```java
public interface ExecutorService extends Executor {
    // Nhóm 1: Kiểm Soát Vòng Đời (Lifecycle Control)
    void shutdown();
    List<Runnable> shutdownNow();
    boolean isShutdown();
    boolean isTerminated();
    boolean awaitTermination(long timeout, TimeUnit unit);

    // Nhóm 2: Nhận Việc Trả Data (Task Submission)
    <T> Future<T> submit(Callable<T> task);
    <T> Future<T> submit(Runnable task, T result);
    Future<?> submit(Runnable task);

    // Nhóm 3: Thực Thi Hàng Loạt Khối Khủng (Bulk Execution)
    <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks);
    <T> T invokeAny(Collection<? extends Callable<T>> tasks);
}
```

---

## 3. The 3 Weapon Arsenal (Kho Vũ Khí Bổ Sung Cốt Tủy)

### Vũ Khí 1: Cổng Bơm Trả Phiếu Hẹn `submit()`
Ở Giao Diện Cũ Mềm `Executor`, bạn gọi `execute(Runnable)`. Lính ôm việc chạy mù quáng ném đi không bao giờ trả lại bất cứ tờ giấy nào! Chết bỏ Rỗng Không!
`ExecutorService` khai sinh lệnh **`submit()`**. Nó chấp nhận Gắp Cả Cục Mìn `Callable` (Có trả Dữ liệu Cấp Tốc). Và Lập Tức Phun Ngược Lại Cho Bạn 1 Phiếu Biên Lai Nhận Hàng **`Future`** Để Dành Đi Lấy Data Nóng Hoặc Bấm Chặn Kéo Chém Hủy Ngược Về Dây!

### Vũ Khí 2: Chạy Đại Bác Gom Cụm `invokeAll()` / `invokeAny()`
- `invokeAll()`: Quăng 1 Cụm Array Chứa 10 Nhiệm Vụ Callable Xuống Máy. Máy Chặn Họng Đứng Im Màn Hình Đợi Khi Nào CẢ 10 THẰNG CHẠY XONG XUÔI, Phun Ra Đủ 10 Tờ Phiếu Trả List Ngọt Lịm. (Thích Hợp Bơm Dữ Liệu Đồng Bộ Rút Kéo Cụm Lớn Hỗ Trợ Transaction Nhóm Cứng).
- `invokeAny()`: Quăng 1 Cụm 10 Task. Bắn Nhau Chạy Đua O(1). Thằng Nào Trúng Kéo Rút Mạng Về Kết Quả Sớm Nhất, Máy Ném Chữ Đó Bắn Lên Nhả Cho Main. ĐỒNG THỜI CHÉM ĐỨT CHẾT HỦY CỔ 9 THẰNG LÍNH CÒN LẠI ĐANG CHẠY (Bằng Cờ Tín Interrupt Khống Bỏ Phí CPU). 

---

## 4. Lifecycle Management (Kiểm Soát Sinh Tử Máy Bơm)

Đây Là Lõi Hạt Nhất! Một Ứng Dụng Java Sẽ Bị Treo Đóng Đinh Đèn Màn Đen Mãi Mãi Nếu Bạn Quên Cắt Cầu Dao Của Cỗ Máy `ExecutorService`. HĐH OS Không Dám Tắt Trạm Ảo Java Đợi Vì Cứ Thấy Lính Luồng Vẫn Còn Ngủ Ở Lỗ Chờ Hồ Khung!

### Phép Tắt Nhẹ Nhàng: `shutdown()` (Đóng Cửa Từ Chối Khách Mới)
Khi Gọi Lệnh Này:
1. Máy Treo Biển Đóng Cửa Không Nhận Nhiệm Vụ (Submit) Mới Nữa Cắt Phụt Cứng Vỏ (Gọi Nữa Chạm Ném `RejectedExecutionException`).
2. TÔN TRỌNG NGƯỜI CŨ: Mọi Lính Đang Bận Mải Cuốc Rạc Cày (Đang Chạy) VÀ Mọi Túi Công Việc Còn Nằm Mắc Rác Chờ Đợi Trông Ở Ống Queue ĐỀU ĐƯỢC CHO PHÉP TRÔI CHẠY TIẾP ĐẾN KHI CẠN KIỆT VIỆC (Dọn Sạch Xưởng Rỗng Xong Mới Chết).

### Phép Đập Đồ Cắt Ngắt Bão Táp: `shutdownNow()` (Rút Súng Bắn Đầu Hết)
Khi Gọi Khẩn Khốc:
1. Đóng Cửa Không Nhận Hàng Mới Nhanh.
2. VỨT THÙNG RÁC NGAY Mọi Việc Chưa Kịp Kéo Lên Trống Chạy Đang Nằm Nghẽn Ngủ Chờ Trong Ống Queue! (Nó Sẽ Góp Lại Phun Móc List Runnable Ra Bắn Trả Hàm Nhờ Người Khách Tự Ghi Log Báo Ác Gãy Đứt Ống Viết Kẹt Trả Tiền Khách Ráp Vứt Bỏ).
3. TRẢM CHẾT LÍNH ĐANG CHẠY RỞ: Bấm Chữ Kích Hoạt Tín Hiệu Interrupt Máu Lên Dây Não Của Bọn Lính Đang Mồ Hôi Dòng Chạy Ép Xoáy. Bọn Lính Nào Lệnh Ngủ Block Ngã Nấc Bức Văng Đứt Cán Ra Catch Rỗng Xóa Thẻ Trả Nút Rơi Nhịp Mạng Chết Tịt Tốc Vực Cầu Gãy Ánh Sáng! Dẹp Lò Rất Gắt Chống Treo Máy (Không Kính Nể Lịch Cũ).

### Bác Bảo Vệ Đợi Đóng Kính: `awaitTermination(long, TimeUnit)`
Khi Bạn Shutdown, 2 Hàm Chặn Ở Trên Trả Ngay Tức Chớp Lập Tức Dòng Cực Ánh Sáng (Chúng Chỉ Báo Hiệu Phân Xử Ảo Gọi Đặt Cờ Tín Hiệu Rác Bụng). Còn Máy Thực Sự Phải Tốn Giờ Dọn Mảng Ngầm Vài Giây Rã Móc. Bạn Phải Gắn Hàm Await Trực Lệ Kéo Chờ Nghe Mạch Máy Rút Yên Hắn Kéo Dọn Dẹp Không Gây Cháy Rụng Main! 

---

## 5. Execution Flow Analysis (Graceful Shutdown Pattern - Mẫu Code Chống Sập Kinh Điển)

Nếu Bạn Tắt Server (Bấm Dừng Nóng Ctrl+C Tomcat Spring). Bạn Phải Gọi Hàm Tắt Cố Máy. Code Gắn Đinh Lịch Sử Mọi Sách Ghi Nhận Gọi Mẫu Kéo:

```java
void shutdownAndAwaitTermination(ExecutorService pool) {
    pool.shutdown(); // Khóa Nhẹ Ống Đợi Rã Rác Nhúng Việc Chờ Xong Bứt. Đừng Hất Nước Ngay
    try {
        // Đứng Canh Gác 60 Giây Rút Trông Chờ Nó Dọn Nhẹ Có Xong Sạch Đẹp Ngắn Gọn Vừa Cửa Không
        if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
            pool.shutdownNow(); // Khốc Liệt! Nó Chơi Nhây Ngủ Lì Lì Quá Phút. Xách Súng Lên Trảm Khét Nóng Luôn!
            // Đợi Nhấn Xác Chặt Đầu Thêm Chút Nữa Mới Chắc Cú Thằng Rìa Mất Nhịp Chết Hẳn Khớp Rụng Cổ
            if (!pool.awaitTermination(60, TimeUnit.SECONDS))
                System.err.println("Xưởng Pool Máy Lỗi Không Thể Giết! Bug Chặn Treo Cứng Ảo Rác!");
        }
    } catch (InterruptedException ie) {
        // (Sợi Main Đang Canh Gác Lại Bị Kẻ Khác Gõ Đầu Nhắc Hủy)
        pool.shutdownNow(); // Tức Khắc Nháy Chém Giết Lò Dưới Mạch Nhanh Nhất
        Thread.currentThread().interrupt(); // Gắn Kẻ Tín Hiệu Xin Chết Ngược Lại Lưu Bước Rõ Tịch Trạng Mạch Hướng Ghi Dữ
    }
}
```

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Khung Chữ Code Sắt Hàm `submit(Runnable task)`. Rõ Ràng Hành Tý Nhồi Vào Là Runnable (Loại Rác Bẩn Không Báo Đáy Return). Tại Sao Đỉnh Hàm Này Vẫn Lọc Cấp Nhả Bắn Ra Cửa Nhận Tờ Kép Gọi `Future<?>` Khống Có Tầm Trả Rút Rác Khung Code Được Nhỉ? Rút Khống Vỏ Chờ Đợi Làm Gì Nhanh Sổ Khi Lấy Chữ Cũng Là Khung Rỗng `null` Đeo Khống 0 Ích?**
- **Mục đích của câu hỏi:** Ứng dụng Future để bắt Error & Đợi Sync (Chờ Rung Lên Cửa Cũ Không Chờ Được Lập Gãy Get Chữa Rách Móc). 
- **Giải thích / Trả lời:** Khác Lệnh Execute Chết Chìm Mãi. Dù Là Runnable Chạy Đóng Gói Nhét Chữ Null Lúc Gọi Trích Cáp `get()`. Thì Tờ Phiếu Future Vẫn Bọc Lấp Cho Ta Được 2 Đặc Tính Quyền Lực Sống Còn: MỘT LÀ Gọi Tựa Thấm Get Vẫn Bắt Trói Sợi Main Đợi Ép Luồng Chạy Việc Đó Trơn Cho Tới Giây Xong Việc Trả Null Lật Báo Hiệu "Xong Nhé!". HAI LÀ Sợi Nhạc Mạng Xóa Lỗi Khung Null Rơi Exception Vọt Catch Móc Được Ra (ExecutionException Bắt Ngược Lưới Sống Tươi Ngắn Bệnh Runnable Chết Cứng Ngầm Bất Chợt)!

**2. [System Design] Có Chuyện Kinh Hoàng Gì Rụng Kéo Cáp Bắt Ống Nghẽn Xảy Ra Nếu Bạn Sử Dụng Kích Trùng Ổ Súng Bức Lướt `invokeAll()` Ép Cho 10 Khối Thằng Lính Dùng Khối Data Hẹp Chèn Kẽ Và 1 Lính Chết Cứng Tắc Nghẽn Lọc Ổ Chờ Socket Hát Trễ Tới Lỗi Chặn Mạng Chờ Đợi Không Giới Hạn Cứ Mãi Viễn Mất Vô Tận Cực Gấp Nặng Dội Về Vách Main Đứng Kéo Gọi API Main Luồng?**
- **Mục đích của câu hỏi:** Điểm Tử Tắc Ngẽn (Head of Line Blocking) Bủa Vây Sóng Đồng Bộ Bulk Action. 
- **Giải thích / Trả lời:** Gọi Chặn Tượng Đứng Đóng Dây Đỉnh Hàm `invokeAll()` Có Tín Đặc Thù Rất Hại Kẽ Sâu: Nó Là Code Gọi **Synchronous Block Chặn Hàm** Xé Băng Cắt Ngang Mạch Main Dọc Trái Hàm Trưởng Đứng Dưới Nghe! 10 Cục Rác Thả Vô Chạy Giật Dữ. 9 Trái Xong Nhanh Mốc Trả Data 1 Mili Giây Đợi Đóng Tờ. NHƯNG 1 Thằng Rút Ngủ Đi Ổ Khóa Database Nghẽn Khóa Ngầm Đơ Lắc Wait Mãi. Bụng Thằng Main Gõ Hú Hồn Phải Đứng Kéo Block Chờ Chịu Nạn Rỗng Kẹt Băng Ánh Cả Đời Để Chờ Nốt Cục Thứ 10 Quái Đản Trả Kết Quả Về Gộp Đóng 1 Cụm Array. Main Treo Tắc Dẫn App Chết Tắc Chùm Nút Nối Cục Khách Hàng Web Ngáp Rác Hết Sổ Data Nghẽn Sụp Toàn Cấp. 
Khắc Phục: Bấm Dùng Khung Hàm Rút Súng Overload Chế Chốt Đồng Hồ Dội Mạng Khẩn `invokeAll(tasks, timeout, unit)`. Khóa Mồm Xóa Giết Thằng Chặn Lỗi Ám Khi Hết Giờ Cắt Ngắt Tốc Cấp Bách Vượt! 

**3. [Basic] Một Sổ Lịch Lệnh ExecutorService Bị Bức Chặn Trút Viết Lệnh Báo Code Đáy Nhấn Nút Chết Kêu Ám Lệnh Bơm Ngắt Kéo `shutdownNow()`. Trút Kết Quả Hàm Dội Ra List Gấp Sổ Code `List<Runnable>`. List Hạt Chữ Nghĩa Của Nó Có Đóng Dữ Thể Gì Kẹp Đạn Cắt Khớp Bứt Trong Đó Góp Vào?**
- **Mục đích của câu hỏi:** Cấu trúc cứu rác sau khi Hủy Gấp Trạm OS.
- **Giải thích / Trả lời:** Nó Chỉ Chứa Nhặt Giữ Lại Bọn Mồi Nhọn Task Vừa Ném Xuống Còn Khớp **XẾP HÀNG TRONG HỘP CHỜ ỐNG QUEUE (Chưa Tới Lượt Chạy Dịch Dọc Môi Băng)**. Thằng Code Vớt Hàm Trút Gọi Trả Ra Hộp Cho Phép Bạn In Nhật Ký Phản Lưu Hoặc Lấy Lệnh Cất Đáy Đẩy Sang Database Trữ Giữ Mai Máy Sống Khởi Động Đổ Vô Pool Lọc Xếp Chạy Đền Bù Chấp Bù! NÓ KHÔNG CHỨA Thằng Lính Đang Chạy Lở Dở Viết Giữa Đáy Nhịp Bị Chém Cắt Interrupt Hủy. (Thằng Bị Đứt Phải Tự Bắn Log Chết).

## 7. Exercises

- **Basic:** Tạo Mở Mã Code Bắn Kêu Thẳng Ống Khung Bể Pool Tráng New Xong Gõ Cho 3 Mồi Callable Sleep 2 Giây Chữ In Báo Mạng Xong. Nhấn Rẽ Gọi Khép Nghẽn Bấm Bịt Rác `shutdown()` Trượt Ngay Dưới Dòng Rỗng Bơm Gắn Submit Báo Code! Thử Dốc Submit Thêm Lần Trái Mồi Thứ 4 Xem Sập Đáy Nhận Chữ Rác Reject Cháy Mắt Nghẽn Lệnh Trúc Quát Văng Đỏ Khép Tường Rào "Pool Tử Chặn Dây" 
- **Implementation:** Chép Copy Mã Khung Dạng Trút Code Hàm Graceful Shutdown Vào 1 Dự Án Lõi Tạo Mẫu Nhỏ Lớp. Ném Kẹt Trái Mìn Viết While (true) Điếc Mạng Ở Task. Gọi Bóp Shutdown Xem Thử Nhóm ShutdownNow Gọi Dội Nóng Rớt Văng Báo Error Interrupt Bắn Kêu Máu Rụng Màn Có Dội Quán In Try Rõ Rực Chữa Áp Não Vạch Báo Giết Lính Chặn Áp Lệnh Sóng Phối Trực Dòng Hết Hay Không Bằng Lệnh Log Chấm Bắn Đứt Phanh Sạch.

## 8. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md), [169-Future.md](169-Future.md).
- **Official Documentation:** [ExecutorService Javadoc (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html).
