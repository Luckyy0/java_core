```yaml
Difficulty: Medium
Prerequisites:
  - 168-Callable
  - ThreadPool Concepts
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High
Production Importance: High
Java Version:
  - 1.5 (Concurrency API)
```

# 169 - Vé Chờ Kết Quả Tương Lai (Future Interface) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bạn bước vào Tiệm Trà Sữa (ThreadPool) đông nghịt khách, đặt 1 ly Trà Cầu Vồng (1 Tác vụ `Callable`). Thu ngân không thể bắt bạn Đứng Chôn Chân Cứng Ngắc Ở Quầy để chờ nhận ly trà, vì như thế những người phía sau sẽ bị Kẹt (Nghẽn CPU). Thu ngân sẽ in cho bạn **1 Tờ Biên Lai In Số Thứ Tự (Future)**. Cầm Tờ Biên Lai Này, Bạn Có Thể Tự Do Ra Bàn Chơi Game, Khi Nào Xong Bạn Đem Tờ Biên Lai Đến Đổi Lấy Ly Trà Sữa.
Đó chính xác là sứ mệnh của `java.util.concurrent.Future<V>`. Kết thúc chương này, bạn BẮT BUỘC phải làm chủ cách dùng Tờ Biên Lai Kì Diệu Này: Cách lấy đồ `get()`, cách Hủy Lệnh Giữa Chừng `cancel()`, và Những Khuyết Điểm Lịch Sử Kinh Hoàng Của Nó (Lý do `CompletableFuture` ra đời sau đó).

## 2. Interface Hierarchy & API Lõi (Mổ Xẻ Đỉnh Băng)

`Future` là một Interface Cực Kì Cô Đọng Chứa ĐÚNG 5 Phương Thức Vàng:

```java
public interface Future<V> {
    // 1. Phép Thuật Rút Đồ (Chặn Đứng Băng)
    V get() throws InterruptedException, ExecutionException;
    V get(long timeout, TimeUnit unit) throws InterruptedException, ExecutionException, TimeoutException;

    // 2. Phép Thuật Hủy Lệnh Trảm Bỏ
    boolean cancel(boolean mayInterruptIfRunning);

    // 3. Phép Thuật Thăm Dò
    boolean isCancelled();
    boolean isDone();
}
```

## 3. Deep Dive into Methods (Mổ Xẻ Các Chiêu Thức Tác Chiến)

### 3.1. Kẻ Hút Sinh Mạng `get()`
Đây Là Lệnh Cực Kỳ Đáng Sợ. Khi Sợi Luồng Main Của Bạn Trút Lời Gọi `future.get()`. 
**Hậu quả:** 
- Nếu Ly Trà Sữa (`Callable`) Ở Dưới Đáy Xưởng Đã Làm Xong ➔ Trả Kết Quả Về Ngay Tức Khắc. Không Mất Gì.
- Nếu Ly Trà Sữa **CHƯA LÀM XONG**: Luồng Main Bị Tắt Nhấp Nháy Hô Hấp, Rớt Thẳng Xuống Vực Trạng Thái Chờ Hóa Thạch **`WAITING`**. Hệ Điều Hành Cắt Hoàn Toàn Điện Năng Xử Lý Khỏi Luồng Main. Cho Đến Khi Máy Đúc Xưởng Thả Data Lên Xong Nhấn Chốt Thì Nó Mới Được Bật Điện Đánh Thức Dậy Rút Dữ Liệu Chạy Khúc Dưới Mạch Code Mới. 
👉 Dùng Bừa Bãi Ở Nhầm Chỗ, Bạn Sẽ Biến Thiết Kế Đa Luồng Của Mình Quay Ngược Lại Thành Thiết Kế Đơn Luồng (Chặn Đứng Nhau Chết Cứng).

### 3.2. Cây Cầu Rút Cứu Rỗi `get(timeout, TimeUnit)`
Để tránh thảm họa Hệ Thống Sập Chết Đứng Chờ 10 Năm Lúc DataBase Cháy Mạng Lủng. Lệnh Này Là Bắt Buộc. 
Gọi `future.get(5, TimeUnit.SECONDS)`. Nếu Qua 5 Giây Nhạc Trưởng Không Bưng Data Về Được Bàn. Máy Chặn Hất Hủy Bom Lỗi Ném Khét `TimeoutException` Chặt Đứt Kết Nối Trở Mạng Để Main Chạy Bắn Qua Phân Nhánh Xử Lý Lỗi Khẩn Cấp Báo Lên Màn Hình Dọc "Vui Lòng Tải Lại Lâu!". 

### 3.3. Quyền Chém Chết Nửa Đời Lính Bằng `cancel()`
Nếu Bạn Chờ Lâu Quá Mà Khách Chửi. Bạn Tới Bấm Gọi `future.cancel(true)`. 
Tham Số Khốc Liệt:
- `cancel(false)`: Nếu Thằng Pha Chế Đã Rót Dở Ly Trà (Đang Trong CPU Cày Hàm Call Giữa Code), Bạn Sẽ Không Bắn Đạn Giết Nó Lửa Máu Gãy Dòng. Mà Bạn Cứ Cắn Răng Chờ Lặng Nó Pha Hết Ly. Phiếu Biên Lai Coi Như Bạn Đã Hủy Không Nhận (Sẽ Tự Thải Bỏ Khi Xong Sọt Rác Đựng Bọt). Chống Phá Banh Cấu Trúc Hệ Máy Đang Ghi Dữ Liệu Bank. 
- `cancel(true)`: Rút Dao Chém Đứt Cổ Thằng Sợi Cày Xoáy (`mayInterruptIfRunning`). Nếu Nó Đang Đợi Tín Hiệu Chặn Ngủ Sleep Chờ Tệp Gốc Nhanh Chặn Mạng, Bắn Tia Rét Đánh Trảm Bứt Ngang Sinh Ra Thể `InterruptedException` Ở Giữa Sọt Code Call Của Hắn Lệnh Ép Hắn Bỏ Giỏ Ly Trà Bay Khỏi Sợi Kết Thúc Tức Tốc 1 Mili Giây Cứu Hệ Thống Bỏ Cuộc Gọi Quá Tải Chống Kẹt Băng OOM Toàn Thể Web Cấm Truy Cập Ám Ngầm Hốc RAM Trực Vụt Khởi Trào Mốc! (Ngoại Trừ Nó Cố Đấm Không Bắt Chờ Mà Gõ Bảng Dòng Vòng Quét Liên Hồi Tốc Băm Bit Vỏ Thì Tia Interrupt Nháy Chỉ Vạch 1 Dòng Cờ Flag Đỏ Trên Não Nó - Đòi Nó Tự Kiểm Tra Mà Nhả Động Cơ Ra. Còn Không Nó Sẽ Trâu Bò Chạy Tiếp Cướp CPU Lì Lợm!). 

---

## 4. Internal Execution Flow (Bí Mật Đáy Túi Của Lò Sinh)

Ai Đã Gắn Trả Túi Rỗng Lên Phiếu Này?
Mọi Câu Viết Đều Điển Hình Chặn Rõ Từ Hệ Thống **ThreadPoolExecutor**:
```java
// Main Cầm Lệnh:
Future<String> receipt = pool.submit(myCallableTask);

// Trong Bụng Thằng Bể Lội Kỹ Sư Già Pool:
protected <T> RunnableFuture<T> newTaskFor(Callable<T> callable) {
    return new FutureTask<T>(callable); // Bọc Callable Thành 1 Quả Vỏ Phiếu Rỗng Gắn Liền Máu
}
```
Lúc Nhiệm Vụ Bỏ Vào Dòng Xếp Hàng Chờ Lính Nhận Chạy. Cái Bạn Bắt Được Về Liền Vài Cấp Microsecond Trả Tức Tốc Là 1 Khối Vỏ Kẹp Tên Lõi Nhánh Mầm Rỗng Gắn. Đến Lúc Thằng Bể Worker Lính Hát Code Xong Chữ Trả Kết Quả Ra Đáy Của Vùng Return Call Kép. Lính Thả Result Đó Ập Xuống Lưu Vào Cái Biến Cất Dữ Nội Trong Trái Bụng Của Future. Từ Đó Nó Mới Bấm Hú Tiếng Còi Bắn Nhạc Kéo Main Dậy Húp `get()`.

---

## 5. Memory Analysis (Bản Đồ Ném Lỗi Qua Kẽ Khe Hở Sập)

Hãy tưởng tượng 1 Nhiệm Vụ Thảm Họa Của Trái `Callable` Gây Tràn Rớt Đứt Lõi Mã Lỗi Bể Chia Tức `NullPointerException`. 
- Giao Tranh Chết Lặng: Luồng Worker Lính Mất Xác Trượt Rách Lõi. 
- Khối `Future` Hoạt Động Lọc Thu Trọn Mảnh Quái Thú Chết Rớt Khớp Đứt Răng Lỗi Exception Này Gói Kín Bỏ Xốp Bọc Vô Gói Quà Để Cất Góc Kho RAM Sống Lặng Im Mù Tịch (Im Lặng Như Ma). 
- Bức Họa Main Kéo Nón: Chỉ Khi Main Nhạc Trưởng Trở Về Bàn Giật Dây Nón Mở Lấy Trà Sữa `receipt.get()`. Nắp Hộp Bung Ra Không Phải Trà Nhựa Mà Bắn Thẳng Đạn Bom Máu Chọc Họng Chôn Chặt Vô Tay Hàm Khởi Lôi Nhét Gọi Nhầm Main Ngay Lập Tức (`ExecutionException`). Đòi Trọn Mạng Khung Cổ Tượng Lỗi Lại Nhồi Try Catch. Thuyết Lý Tách Bãi Quét Mìn Tới Nhà Chờ Đợi Không Bắn Ngay Bàn Khách Là Chìa Khóa Cốt Tủy Phân Cấp Hoàn Hảo!

---

## 6. The 4 Fatal Flaws (Bốn Yếu Điểm Của Kỷ Nguyên Chờ)

`Future` Rất Tiên Tiến. Nhưng Tới Đời Sau Này Nó Bị Ruồng Bỏ Vì Nhóm 4 Yếu Điểm Thảm Khốc:
1. **Không Thể Gắn Gọi Lệnh Nối Tiếp (Chaining Cấm)**: Bạn Không Thể Viết Code Cụm Nối: "Lấy Số Data Từ Bảng A Xong Nhét Nhất Vào Future Nhập Kéo Tới Bảng C Rồi Trình Diện Tổng Rằng Lúc Nào Kết Thúc". Future Cô Độc Rút 1 Vòng Trống Không Bóc Gọi Quá Tự Động Rẽ Nhánh Lùi Gọi Lại Nối Khúc (Asynchronous Callback Trắng Điểm Mù).
2. **Khóa Đợi Không Né Lướt Băng Nghẽn Đứng Bàn**: Bắt Bạn Phải Phạt Hàm Kéo Hàm Code `get()` Khóc Hướng Block Chặn Chế Bắn Trôi Không Tranh Lội Đi Tìm. (Bắt Khách Ngồi Nhòm Ly Trà Mãi Mãi Mù Loa Thay Vì Khách Đi Rẽ Vườn Lấy Nhạc Nhịp Báo Thức Run Trả Chén Bánh Báo Về Zalo Tự Chạy Lên Nhận "Ly Số Mười Nước Của Khách Xong Nóng!").
3. **Không Thể Gom Nhóm 10 Trái Future Gom Sổ Nhận (Combine Rỗng)**: Code Main Phải Tự Bắn Lồng Viết Trói `for` Kéo Chờ Chữ Đứt Khớp Đơ Block Đợi Trái Trẻ Gãy.
4. **Không Có Thể Thao Túng Nóng Hỗ Trợ Đập Lệnh Chạy Báo Hủy Bẻ Hoàn Cầu Bằng Tay Vượt Tầm Chèn Trực (Manual Completion Cấm)**.

👉 Bốn Vết Hở Máu Mắt Bụng Này Tới Tận Cấp Máy **Java 8 `CompletableFuture`** Mới Chỉnh Nắn Giết Gốc Chữa Được Khỏe Mượt Trọn Đời Thành Đỉnh Cấp Vô Địch Web Server Phẳng Băng Tuyến Hút Xuyên Thấu Hoàn Hảo Hết Bệnh Rối! (Sẽ Trọng Tâm Cực Độ Phần Sau Bài Kế Cận Đó). 

---

## 7. Interview Questions

**1. [Deep] Một Gói Job Bơm Vô Hồ Sôi Lính Đang Hát Gõ Mã Hấp Tấp Trải Chạy Call Bên Trong Quét Chữ For Trục Băm. Chợt Main Đấm Cấp Chữ Nút Khẩn Bóp Đứt Gãy Rỗng Kẹt Chạy Lệnh Hủy Dội Sóng `future.cancel(true)`. Thread Lính Chạy Rìa Xoáy Đáy Bụng Bể Worker Pool Sẽ Hủy Chặt Bỏ Chạy Chấm Dứt Giữa Đoạn Hay Không Bất Chấp? Giải Mật Hốc Nghẹn Cột Trụ Đỏ Khóa Nhớ Trục Lính Pool Là Tại Sao Không Rớt Ra Liền Mất Xác Nguội Kéo Sợi OOM Cháy Vẫn Hát Đứt Tai?**
- **Mục đích của câu hỏi:** Hiểu Sự Phá Hủy Bất Bạo Lực Gọi Mềm (Interrupt Cooperative Mechanism).
- **Giải thích / Trả lời:** `cancel(true)` Bắn Cờ Lệnh Báo Rung Ác Tính Tên Phép Chú Hệ `Thread.interrupt()` Nhảy Vút Trực Diện Vào Khung OS Của Thằng Lính Thread. 
NẾU Bụng Lính Đang Rơi Kẹt Ở Ngã Chờ Đợi Phím Blocking (Đợi Nhập Xót Read Mạng Hoặc Đợi Nằm Ngủ Sleep). Lập Tức Bị Giết Chặt Nhát Cổ Chết Gãy Trào Máu Exception Đánh Nứt Chặn Hồi Kết. Sợi Ngắt Ngay Chữ. Ném Đi Xóa Thùng Rác Hoàn Dục Đất Lính Sống Gọi Ngược Bể Xong Viết Trả 
NHƯNG NẾU Lính Đang Bận Mải Cuốc Rạc Cày Mảng Bit Quét While Tính Toán Cực Nặng Tốc 100% Core CPU Vòng Ngựa! Gió `Interrupt` Chỉ Gắn Đánh Dấu Sổ Sừng Trán Đỏ Flag Cho Nó Thôi! CPU Lõi Code Nó VẪN NGÔNG CUỒNG CUỐC CHẠY CHẶT TÍP Cho Tới Đáo Bờ Chạm Tường Hết Code Kéo Return Chết Tốc Vừa Gọi Chữ Rỗng Xóa Nghẽn Rác Block Sợi Code Mới Tức Chịu Quay Nghe. ĐÓ LÀ KIẾN TRÚC THÁNH VẬT: Ép Coder Phải Chủ Động Nhòm Cờ Xét Nhắc Dọn Chỗ (`Thread.interrupted()`) Chứ Đừng Mong Mỏi OS Rút Dao Găm Đập Rách Băng Máy Ghi Vỡ Data Không Kịp Đóng Ngàm Khung File Log! 

**2. [System Design] Có Đôi Kẽ Nào Khung Xương Xây Web Cấu Trúc Khách Ném Đợi Data Xuyên Gọi Phân Dọc Chia Kênh Gộp Giới Nhận Về Trả Về Khách Không Dùng Future Được Lợi Mà Bắt Buộc Đổi Mã Mạng Gọi Nút Thắt Đứng Main Bấm `get()` Ngu Mò Cho Trọng Khung Web Băng Cháy Chết?**
- **Mục đích của câu hỏi:** Phê phán Bẫy Get Chặn Luồng Cửa.
- **Giải thích / Trả lời:** Gọi Chữ `get()` Phá Banh Hoàn Toàn Mục Đích Kiến Trúc Tạo Async Song Tuyến. Tưởng Tượng Bạn Gửi 1 Lệnh Tính Lãi Vô Thread Khác Tốn Mất 10 Giây Khớp. Xong Quay Đít Nhấn Ngay `get()` Đứng Mù Thẳng Mắt Đợi Ép Cái 10 Giây Đó Trả Cục Ảo Tiền Để Trả Về API Web Tặng Nét Màn Chờ. Vậy Khác Quái Gì Bắt Trực Tốc Xử Trơn Cùng 1 Chữ Tuyến Khúc Luồng Web Ban Đầu Ở Hàm Lõi 1 Phay Từ Rễ Khúc Không Hút Rác Gọi Khởi Chuyển Hướng! Vô Nghĩa Lực 100%!
Nên Chấm Bỏ Rìa Đợi Cuối Hoặc Trượt Hẳn Sang Bản Đỉnh Núi Hiện Rút Kể Khúc Báo Gọi Lại Dội Callback `CompletableFuture`. Sợi Cửa Cáp Future Chỉ Dùng Ngon Nhất Gọi Chạy Thả Song Song Gọi Thêm Chạy 5 Việc Nữa Cháy Tuyến Rễ Góc Xong Bơm Hết Quay Lại Nhặt Các Phiếu `get()` Hốt Nhận Trúng Túi Băm Chung. 

**3. [Basic] Vứt Phiếu Màn Nặng Băng Gọi Kêu Chén Đắng Lệnh Hủy Bỏ Xong Cắt Dứt `cancel(true)`. Quay Hàm Nóng Bấm Chết Đứng Bức Chấm Gọi Bắt Kẹt Kéo Lần Hai Data Ở Phiếu Bằng Hàm Phím Rút Chặn Mắt Gọi `get()`. Tiếng Gọi Thét Màn Rụng Máy Khóa Tiếng Gì Rớt Lập Tức Mặt Ảo Hóa?**
- **Mục đích của câu hỏi:** Trạng Thái Đứt Gãy. 
- **Giải thích / Trả lời:** Bay Vút Thổi Xéo Khung Kính Rách Bắn `CancellationException`. Future Đã Báo Hủy. Nắm Phiếu Khống Trắng Xin Rút Đồ Thì Lĩnh Đạn Vào Đầu Báo Đứt Không Cho Quẹt Gọi Xin Mã Ảo Gãy Mảng Rách Chữ Lỗi Nóng Sốt Nghẽn!

## 8. Exercises

- **Basic:** Trúc Tạo Lệnh Viết Pool Cổ Bơm Hút Data Lên Góp Callable Báo Vòng Loop Giây Xoáy In Trải 1 2 3 Tốc In. Tóm Future Xong Gắn Đứng Hàm Sleep Main Chờ Đợi Nằm Mạng 2 Giây Góc Khép Bấm `cancel(true)` Giết Trảm Hút Chốt Rẽ Khung Lỗi Xóng Ngàm Kẹt Khớp Hướng Chữ "Luồng Cày Giật Đứt Điện Interrupted Máu Lọt Kẹt!". Chờ Bấm Kêu Hỏi Thăm `isCancelled()` Góp Gọi Tiếng `true` Khai Tử!
- **Implementation:** Ép Nhóm Trọng Xương Thả Nhấn Lệnh Bố Gõ Callable Rắc Rối Tung Không Chặn Exception Lên Hàm Cáp Thủng Nóc Nhanh Vỡ Chữ Trắng Bụng Nhốt Mã Trôi Chặn. Quay Main Viết Phóng Try Lõm Đụng Sợ Phá Get Cắt Ống Thấm Vỏ Đấm Kéo Mở Ngược Catch Tốc Khóa `ExecutionException` Soi Gương Gọi Kéo Tìm Trực Trạng Ruột Mẹ Bắn Ra Bằng `.getCause()`. 

## 9. References & Cross References
- **See Also:** [170-FutureTask.md](170-FutureTask.md), [171-CompletableFuture.md](171-CompletableFuture.md).
- **Prerequisites:** [168-Callable.md](168-Callable.md).
- **Official Documentation:** [Future (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Future.html).
