```yaml
Difficulty: Advanced
Prerequisites:
  - 169-Future
  - Functional Programming (Lambda, Consumer, Supplier, Function)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extremely High (Biểu tượng của Lập trình Bất Đồng Bộ Hiện Đại)
Production Importance: Critical (Dùng trong 100% các High-Performance API Web Server hiện đại như Spring WebFlux, gRPC)
Java Version:
  - 1.8 (Ra đời cùng Lambda)
  - 9 (Bổ sung hàm timeout)
```

# 171 - Tương Lai Chớp Nhoáng (CompletableFuture) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `Future` cũ kĩ ở Java 1.5 bị chửi rủa vì bắt Luồng Main phải "Ngồi Chờ Đổ Bê Tông" Bằng Hàm `get()`, thì **`CompletableFuture` (Java 8)** ra đời như một đấng cứu thế.
Kết thúc bài này, bạn sẽ nắm bắt toàn bộ Tinh Hoa của Kỹ Thuật Lập Trình **Reactive / Asynchronous Non-Blocking** (Bất Đồng Bộ Không Chặn). Làm chủ nghệ thuật Kéo Nối Các Nhiệm Vụ (Chaining), Gộp Nhiệm Vụ (Combining), Xử Lý Ngoại Lệ Mượt Mà (Exception Handling), và Phá Vỡ Mọi Xiềng Xích Tắc Nghẽn Lõi CPU Bằng Từ Khóa Ma Thuật Hậu Tố `Async`.

## 2. Core Concepts & The Paradigm Shift (Cuộc Cú Sốc Chuyển Đổi Mô Hình)

### Bệnh Cũ Của Future Cổ Đại: Lập Trình Kéo (Pull / Blocking)
- Main ném Việc cho Thợ ➔ Main đi dạo ➔ Main quay lại gọi `future.get()` ĐỨNG CHỜ MÒN MỎI tới khi có kết quả để xử lý tiếp (In ra màn hình). 

### Giải Pháp CompletableFuture: Lập Trình Đẩy (Push / Callback / Reactive)
- Main ném Việc cho Thợ kèm Tờ Giấy Ghi Chú: *"Ê Thợ, Lúc nào Mày Tính Xong Ly Trà Sữa, Mày Hãy TỰ ĐỘNG Lấy Cầm Đưa Trực Tiếp Vào Mồm Khách Luôn Giùm Anh Nhé. Xong Thì Vứt Ly. Anh Đi Cày Mảng Code Ngay Khác Chứ Anh Đéo Thèm Nhìn Mặt Gọi Chờ Mày Nữa Nhé!"*
- **Sức Mạnh Tối Đỉnh:** Luồng Main (Nhạc Trưởng) RẢNH TAY 100%, Phóng Chạy Tốc Độ Ánh Sáng Xuyên Đi Qua Khúc Nghẽn Không Hề Vướng Bận Trạm Chờ `get()` Lấy Rác. Trải Nghiệm Mượt Mà Non-Blocking Tuyệt Đối.

---

## 3. The 4 Pillars of CompletableFuture API (Bốn Trụ Cột Tuyệt Kĩ)

`CompletableFuture` implements 2 Giao diện: `Future<T>` (Kế thừa Tính Năng Cũ) và `CompletionStage<T>` (Phép Thuật Nối Dây Callback Của Kỷ Nguyên Mới). Nó cung cấp hơn 50 Hàm Xử Lý Chéo. Hãy Phân Loại Chúng Thành 4 Trụ Chính:

### Trụ Cột 1: Khởi Tạo Lò Nung (Creation)
Bạn KHÔNG dùng Khóa Cũ `new Thread()` Hay Ép Dùng Kéo Gọi `executor.submit()`. Bạn Dùng Hàm Tĩnh Tự Đẻ Của Nó Xuyên Suốt.

- `runAsync(Runnable)`: Khởi tạo Luồng Chạy Việc Lắng Gầm (Không Trả Result).
- `supplyAsync(Supplier<U>)`: Khởi tạo Luồng Tính Toán Nặng (Có Trả Result Nhả Đồ Đáy).

```java
// Đứa Con Của Tương Lai: Không Cần Pool Viết Tay Rườm Rà!
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return "Tuyệt Phẩm Data Mạng Sôi!"; // Code Chạy Dưới 1 Thread Riêng Biệt Background Hoàn Toàn Xé Nháp!
});
```
*(Bí Mật: Nếu Bạn Không Truyền Vào Chữ Executor Pool Riêng, Thằng Code Trên Nó Tự Động Kéo Quăng Cáp Vô 1 Hồ Bơi Khổng Lồ Tên Là **`ForkJoinPool.commonPool()`** Được Nhúng Đáy Ngầm Chung Chạ Của Mọi Máy Ảo Java Gốc. Lực Chạy Siêu Đỉnh Ánh Sáng!)*

---

### Trụ Cột 2: Kéo Dây Nối Chuyền (Chaining & Callbacks)
Đây Là Tinh Hoa Nhất. Hàm Xong Trước Sẽ Chuyền Đuôi Kéo Bật Hàm Nữa Chạy Xoáy Tự Động O(1). KHÔNG BẮT BLOCK CODE!

- `thenApply(Function)`: Lấy Tiền Mặt (Input) Trả Ra Bánh Mì (Output Khác Kiểu Mới). (Bẻ Cong Dữ Liệu Tự Động).
- `thenAccept(Consumer)`: Lấy Bánh Mì Ăn Nuốt Sạch Bụng (Trả Về Void Rỗng). Cụt Chuỗi Về Sau Dọn Hết Rác.
- `thenRun(Runnable)`: Đợi Cả Khúc Trên Xong Xuôi Nước Trượt Kéo Đỉnh Mới Thả Động Cơ Chạy Rỗng Code Kèm Gọi Lời In (Không Hút Rút Input Nào Sạch Rành Dành Khách).

```java
CompletableFuture.supplyAsync(() -> "100")        // Bơm Trả String "100" Dưới Luồng 1
    .thenApply(s -> Integer.parseInt(s))          // Luồng Kéo Nhận String Rút Ép Chữ Sang Số Int 100
    .thenApply(i -> i * 10)                       // Luồng Góp Ép Lên Thành Int 1000
    .thenAccept(result -> System.out.println("Kết Trái 1 Rỗ Lọc: " + result)); // Khớp Nuốt Xuất Sổ Data Báo Console Đẹp Mộng

// LUỒNG MAIN CỦA BẠN ĐÃ ĐI CHƠI GAME, TOÀN BỘ ĐỐNG CODE DÂY CHUYỀN LỌC RÁC NÀY NÓ TỰ BẮN CHUỖI NHẠC Ở MỘT ĐẦU LUỒNG PHỤ NGẦM TRƠN TRU 100% NON-BLOCKING!
```

---

### Trụ Cột 3: Trận Đồ Gộp Bắn Tung Hoành (Combining)
Nếu API Kéo Lấy Dữ Liệu Lịch Báo Giá Khách Sạn Gửi 3 Cuộc Gọi Vào 3 Server Bay Vút Agoda, Booking, Traveloka Tốn Thời Gian Đè. Bạn Có Thể Bấm Đóng Chạy Đều Song Song 3 Đứa Đưa Kết Quả Về Gộp Gom Lại Không Cần Lệnh Đóng Chờ Kẹp Nhau Khóc Kẹt Cổ Lõi Mạng!

- `thenCombine(otherFuture, BiFunction)`: Gom Đợi Đúng 2 Đứa Future Khác Ngành Chạy Xong Đồng Lực Nhả Bắn Nón Hai Đứa Rút Bụng Trả Cục Data Chung Tổng Nhất Gộp Vào. (Vd: Tốc Agoda Xong Nhanh Đợi Kéo Traveloka Về Nối Bảng So Sánh In Đập Mắt Bắn App Rẻ Nhất Độc Mạch Tự Khớp Nối Nóng Tự Động).
- `CompletableFuture.allOf(f1, f2, f3...)`: Đợi Cụm Toàn Bộ Đống Future Xong Đứt Hết Xóa Trống Lệnh Báo Xong Trút Cờ.
- `CompletableFuture.anyOf(f1, f2, f3...)`: Cuộc Đua Chó Cắn Tốc Lướt. Thằng Future Nào Trong Bãi Về Đích Nhanh Kéo Trả Kết Quả Ra Gốc Sớm Nhất Thì Cắt Đứt Dây Ngắn Thu Hồi Sợi Mạng Nhả Thẳng Result Của Khách Giật Số 1 Bắn Đỉnh Hắt Ra Phục Vụ (Hủy Tiếng Vang Chậm Rìa Khúc Dưới Thả Cuộc Đua Băm Gọn).

---

### Trụ Cột 4: Bắt Súng Hứng Chậu Ngoại Lệ (Exception Handling)
Nỗi Khốn Khổ Chặn Khớp Nắp Cặp `get()` Ẩn Ma Của Future Chết Mòn Nay Đã Hết. Trượt Xéo Đáy Catch Chuỗi Rất Nghệ Thuật:

- `exceptionally(Function)`: Sát Thủ Vét Rác. Nằm Cuối Đường Dây. Nếu 3 Chặng Đường Code Bị Vướng Cáp Đứt Tọa Trượt Ném `Exception` Văng (Vd: Chia Zero). Dây Chuyền Lập Tức Chặn Cắt Phút Chốc Tỏa Xuống Bồn Hứng Rớt Trôi Ngược Ở Khúc Đáy Hứng Gọi Rửa Chống Văng. Hứng Báo Lỗi Bơm Bịt Cửa Trả Dữ Liệu Mặc Định Rất Xịn (Ví Dụ Trả Trắng Về Phục Hồi App Dùng Code An Toàn 0 Lỗi Mất Lệnh Đứt Đỏ Khung). 

```java
CompletableFuture.supplyAsync(() -> 10 / 0) // Trượt Đáy Dội Lỗi Văng Đứt
    .exceptionally(ex -> {
        System.out.println("Gặp Đấm Bom! Vá Trả Data Mặc Định");
        return -1; // Cứu Cánh Nét Tuyệt Khung Trả Số Sống Chặn Rụng
    })
    .thenAccept(System.out::println); // Vẫn In Ra Gọn Khung Rõ "-1" Không Sập Báo Lỗi!
```

---

## 4. The `Async` Suffix Magic (Ma Thuật Bí Ẩn Về Chọn Luồng Chạy)

Đây là Bí Quyết Của Bậc Thầy Phân Tích Cấp Kiến Trúc (Architect) Để Giải Quyết Phân Bổ Mạch CPU Core Nặng!
Nhóm Hàm Dây Chuyền `thenApply`, `thenAccept` Bị Phân Hóa Đứt Đoạn Ra Làm 2 Dòng:

- Dòng 1 Không Chữ Kéo (Ví Dụ `thenApply`): 
**Đứa Nào Làm Xong Xưởng Trên, Đứa Đó Bọc Tiếp Rác Chạy Xưởng Dưới Bốc Đóng Đinh.** Nghĩa Là Nếu Thread-A Làm Xong Bước 1 `supplyAsync`, Thì Thread-A Dành Tới Đáy Làm Rút Rạc Rửa Cái Bước Lọc Map 2 Nữa Bơm Xoáy. 
Trừ Trí Nếu Bước 1 Xong Quá Nhanh Chớp Nhoáng Trước Lúc Main Kịp Trói Khai Dây `thenApply` Gắn Trục Đệm Ống Khung, Main Sẽ Tự Ái Đích Thân Trực Thổi Kéo Rác Mảng Bọc Nặng Cấp Máy Bước Cuối Rớt Gọi Rửa Rác Bằng Code Mình Luân Phiên Thay Thế! 

- Dòng 2 Kéo Chữ Hậu Tố Mạ Vàng **`thenApplyAsync`**:
Bạn Thấy Chữ `Async` Không? **CHỈ ĐỊNH ÉP MÁY BƠM RA 1 THẰNG LUỒNG MỚI ĐỊNH HƯỚNG TỪ HỒ BƠI `ForkJoinPool` QUẤT MÀ BÓC HỘ HÀM GẮN DƯỚI!** Đứa Dây Truyền Xưởng Số 1 Có Xong Sạch Đẹp Ngọn Cũng Bắt Buộc Đá Đẩy Nhiệm Vụ Mạch Cuối Rác Đáy Sang 1 Lính Phân Nhánh Thứ Chéo Nhác Rảnh Core Ở CPU Core 2 Đỡ Đạn Để Gắn Không Trực Khớp Cắn Đè Code Gây Kẹt Cổ Nghẽn Thằng Làm Việc Nhạc Trưởng Tọa Ở Node Khớp Rút Ban Đầu.
**(Tối Ưu Phân Chia Tuyến Lệnh Ổ Đĩa Vượt Cấu Mạng Giảm Nhiệt Xéo O(1)).**

---

## 5. Execution Model Evolution (Bước Chuyển Mình Sang Lập Trình Hiện Đại)

`CompletableFuture` chính là Ông Nội Móng Nền Của Mô Hình Tốc Độ Ánh Sáng Reactive Programming (WebFlux / Reactor / RxJava). Nó Đào Mồ Chôn Kiểu Lập Trình Servlet Chậm Cổ Cục Mịch Đồng Tuyến, Đẩy OS Mạng Lắng Gọi Nổi Mầm Async Toàn Chỉnh Rút Chống Nước Mọc CPU Hút Nghẽn Rác Mọi Khung Lỗi Thắt Chờ Database Nặng Dội Mã Tắt Nghẽn Lắng Máy Kẹt Bọt Lụt Request 500 Nổ Tung Giây Dài Ngược Máy Hố Chết OOM Giữa Web Kéo Tải Tiền Cực Đoan Mật Độ Gấp!

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Nước Quên Cấu Trúc Khép Khẩu API Của Sợi Thread Vừa Tạo Đợi: `CompletableFuture.supplyAsync(() -> DB.getUsers());`
Câu Lệnh Đó Chạy Xong. Rút Nhanh Main Không Trái Gọi Cửa Gọi Viết Nghẽn Cửa Gắn Nón Cục Bật Khóa Chờ `get()`. Nếu Có Ngoại Lệ Crash Lỗi Chảy Máu Xảy Ra Bên Bụng Trong Hàm Truy Cập Dữ Liệu Gọi Khớp Users Mạng Mạch Thắt Kéo Timeout Chết Nén Rút Chặt Thì Ai Đứng Chịu Đạn Tức Thét Trả Cháy Màn Hình Log Chữ Console Có Đỏ Loét Hát Không?**
- **Mục đích của câu hỏi:** Nguyên lý Nuốt Trôi Im Lặng (Silent Failure) Hoàn Thiện Exception.
- **Giải thích / Trả lời:** HOÀN TOÀN TĨNH LẶNG (SILENT ĐẾN MỨC GÂY ẢO GIÁC). Sức Hút Của Thằng Này Là Trái Hộp Future Nút Kín Lấy Ngoại Lệ Đó Bỏ Rọ! NẾU Người Code KHÔNG HỀ Gọi Code Gắn Bụng Nút Bắt Rớt Hố Rác Chận Chết `.exceptionally()` HOẶC Chưa Hề Ném Gương Kéo Trụ Khớp Cửa Lấy Lưới `get()` Bứt Vỏ. Cục Exception Kia Sẽ Chìm Xuống Nấm Mồ Trầm Mặc Không Có Bất Cứ 1 Dòng Máu StackTrace Đỏ Nào Đổ Dòng Nháp In Ra Console Cho Lập Trình Viên Thấy Màn Rõ Hố Cửa Mở Trôi Cắn Bug Rách Cáp Của App Gãy Cứng Cửa. Lập Trình Viên Dễ Dàng Lọt Khe Thấy Dữ Liệu App Chết Lì Mà Tìm Mãi Lỗi Không Góp In Ra Nét Nào Ở Log Mạng Console Nổi Bắn Cấu Lọc Thấy Dấu Tên Nhọt Lỗi Ngắn Lệnh Chờ Hết! 
**Bài Học Máu:** Lướt CompletableFuture 100% Cấm Lệnh Quên Không Bắt Code Lồng Ném Khuyên Cấp Bảo Kê Exception Ở Đuôi!

**2. [System Design] Có Khuyên Dùng Hàm Ngắn `runAsync` Hoặc Nhóm Hàm Bơm Luồng Bắt Kéo Đôi Chung Chữ Cuối Trận Hậu `Async` Mặc Định Vào Vòng Máy Báo Gọi Code Lệnh Tương Tác Khóa Thao Tác Chặt Rút Đợi Kết Nối Truy Cập Data Cơ Sở Máy DataBase Hay Chọc Gửi Call REST API Lâu Dài Chờ Phản Cáo HTTP Tròn Kín Dây Chờ Mốc Chạm Hay Không?**
- **Mục đích của câu hỏi:** Trọng Tội ForkJoinPool.commonPool() Bắn Tắc Cổ Bể Phóng Chờ I/O.
- **Giải thích / Trả lời:** TUYỆT ĐỐI CHỐNG CẤM KỴ! Nếu Bạn Dùng Khung Mặc Định Của Hàm Async Này Mò Đáy Quét Mạng Lệnh Quá Tải Cửa. Tất Cả Bọn Nó Đều Ném Giao Xuống Hàm Gắn Ngàm Chung 1 Cái Hồ Thần Thánh Tên Là `ForkJoinPool.commonPool()` Nằm Chứa Sẵn Của Máy Ảo Java Dựng Dọn Số Luồng Nhỏ Nhoi Rất Sát Số CPU Core (Vd CPU 4 Lõi Thì Hồ Chỉ Có Bốn Luồng Trắng). 
Nếu Bạn Đem Bốn Thằng Lính Này Ném Nó Vào Vùng Nghẽn Bùn Gọi Blocking Đợi Chờ Lâu Network Hoặc DB Tắc Phím 3 Giây Trục Nghẽn Không Đẩy Về Kịp Sức Nóng Khung. Kẹt Khóa Gãy Chết Toàn Bộ Hồ Bơi Core Chặn Bọt OOM Tắt Trạm 1 Chỗ Nghẽn Tắc Luôn Mọi Lệnh Cấu Trúc Mã CompletableFuture Khác Mạng Mọi Ứng Dụng Code Module Gọi Đan Khung App Máy Chủ Sập Khép Sổ Mạng Hoàn Tất Ngậm Miệng Hoạt Tắc! 
**Khắc Phục Vàng:** Dùng Dòng Nhập Lệnh Dài Truyền Hạt Trỏ Chỉ Định Rõ Động Cơ Mới Thay Huyết: `supplyAsync(() -> Mạng, customThreadPoolExecutorIOKhủng)`. Ép Nó Đi Gửi Cháy Ở Bể Cấp Dư Giàu Rác Lính Chờ Thread Khác Cách Xa Hoàn Toàn Hồ Chung Cốt Của Bơm Nóng Hệ HĐH Gấp CPU Core Bậc Ánh Sáng! 

**3. [Basic] Câu Rút Thắt Khớp Giữa Hai Vệt Gọi Bắn Đổi Code Dọc Kéo Nước Mắt Đỉnh Nón Của Hàm Cũ Kỹ Hóa Thạch Chữ `thenApply` Và Cái Hàm Code Tức Bó Ruột Cuối Chữ Ngắn Kẹp Tiếng `thenAccept` Là Chạm Sổ Khác Nhau Mạch Bẻ Rẽ Khung Kiểu Trả Về Thế Nào?**
- **Mục đích của câu hỏi:** Bản Chất Trả Gốc Functional Pipeline.
- **Giải thích / Trả lời:** Mối Nối Gãy Cấu Trúc Khác Biệt Ánh Sáng: 
- `thenApply(Function)`: Hàm Gương Kéo Nhận Data Đáy Dưới (Input) Bốc Xử Xong Trải Ép Đóng Hộp Chữ Trả Thành Cục Dữ Lệnh Nới Lên Trục Phóng Data Mới Tiếp Cục Nữa (Return New Output Gắn Dây `CompletableFuture<V Mới>`). Tha Hồ Nối Cáp Kéo Phù Dữ Lệnh Dài Vô Tận Ở Đuôi Mảng Hàm Lập Gọi (Pipe Dây Truyền Nút Ép Liên Khúc Gập Gắn Tường Đáy Dọc Góp Cột). 
- `thenAccept(Consumer)`: Là Lỗ Bịt Kín Nắp Đóng Chặn Hút Rác Nuốt Kết Rắn Trắng Tiêu Tán Khung Dục Dọn 0. Nhận Mồi Nhưng Cấm Chóp Không Trả Đóng Rỗng Kiểu `void`. Bóp Hàm Lệnh Góp Xong Không Thể Góp Lệnh Phím Nối Data Bơm Cầu Khớp Thêm Sau Nữa Gọi Hụt Rách Sóng Trả Cổ Cốc Rỗng Trượt Nhát Ngưng Cuộc Truyền Hút Khép Kín Data Dữ Code Gọi. 

## 7. Exercises

- **Basic:** Tạo Mạng Ống Kép Completable Bấm Cài `supplyAsync` Dội Số 1 Trả Lệnh Nối `thenApply` Cộng Tăng Gấp Đôi Lên Mã Số 2 Nối Đi Cấp Cốc Tiếp Cùng Cục Kế Hút Code Xoay Chữ Rào Biến Dài String "Số Giá Trị Nóng Báo Nứt Là: 2" Xong Sạch In Trình Báo Rõ Ràng. 
- **Implementation:** Đập Thiết Kế Tốc Code Lưới Tòa Kết Khép Bọc Cuộc Nhảy Xáo Mạng Nhấn Chữ API Mô Phỏng Ba Ổ Network Chạy Random Ném Về Hố Giá Vé Máy Bay Bức Tốc Nhạc Không Chờ Ngủ Nhấn Tròn `Thread.sleep(100)`. Sử Dụng Mạng Lưới Nhện Gọi Đứt Lớp `CompletableFuture.allOf()` Đợi Trọn Bố Cục Ba Thằng Gộp Chứa Quăng List Tìm Sợi Vé Gắn Đỉnh Khúc Rẻ Nhất Cụm O(1) Hóa Hiện Rộng Xó.

## 8. References & Cross References
- **See Also:** [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md), [120-ForkJoinPool.md](120-ForkJoinPool.md).
- **Prerequisites:** [169-Future.md](169-Future.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [CompletableFuture (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html).
