```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 139-Selector
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Hay hỏi sự khác biệt giữa Non-blocking và Asynchronous)
Production Importance: High (Nền tảng của Reactive Programming và WebFlux)
Java Version:
  - Java 7 (NIO.2)
```

# 140 - Đầu Vào Đầu Ra Bất Đồng Bộ (Asynchronous I/O - AIO) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bài trước, chúng ta đã tung hô Kiến trúc **Selector (Non-blocking NIO)**. Nhưng thực tế, nó vẫn bắt Ông Lão (Thread) phải "Đi Tuần Tra" (Polling) liên tục để hỏi xem có Ống Nước nào rung chuông không. Đã thế, khi Ống nước rung, Ông Lão phải Xách Xô chạy lại tự tay Hút Từng Xô Nước vã cả mồ hôi.
NIO.2 (Java 7) mang đến một Phép Thuật Cảnh Giới Cao Nhất: **Asynchronous I/O (AIO)**.
Bạn đập tờ giấy có ghi Số Điện Thoại cho Đĩa Cứng (Hoặc Card Mạng): *"Mày cứ làm việc đi, chừng nào Đọc Xong hết 100MB phim, Nhấc Máy Lên Gọi Tao! Chứ tao Không Đứng Canh Mày Làm Đâu!"*.
Kết thúc bài học, bạn sẽ phân biệt rạch ròi sự khác nhau giữa Đa Hợp (Multiplexing) và Bất Đồng Bộ (Asynchronous), nắm vững cơ chế Callback (Hoàn tất Gọi lại), và tiếp xúc với Nền tảng cốt lõi của Lập trình Phản Ứng (Reactive Spring WebFlux).

## 2. AIO Khác Biệt NIO Chỗ Nào? (Tâm Lý Chiến)

- **Đồng Bộ Cổ Đại (Blocking IO):** Bạn đứng xếp hàng mua Trà Sữa. Tới lượt, Bấm Đt đợi 10 Phút đứng Cứng ngắc ngay quầy chờ nó làm Xong Đưa Ly Trà Sữa mới Được Về. (Lãng phí thời gian).
- **Không Chặn NIO (Non-Blocking - Selector):** Đặt Món Xong ra ghế ngồi. Cứ 1 Phút chạy Lên Quầy HỎI MỘT LẦN: "Trà sữa của Tui xong chưa?". Nhân viên Báo Xong, Bạn TỰ TAY Lấy Ống Hút cắm vào Uống. (Vẫn mệt vì Phải Hỏi).
- **Bất Đồng Bộ AIO (Asynchronous):** Đặt Món Xong. Đưa Cục Rung cho Tui Rồi Chạy Về Nhà Ngủ Luôn. Khi Nào Trà Sữa Xong, Quán **SHIP TẬN NHÀ**, Bấm Chuông Cửa Nhét Thẳng Ly Trà Sữa Vào Miệng. (Tuyệt Đối Rảnh Tay).

## 3. Ba Lớp Vũ Khí Mới (Asynchronous Channels)

Java 7 bổ sung Bộ Tiền Tố `Asynchronous` vào các Channel:
- `AsynchronousFileChannel` (Phép màu: Đĩa cứng giờ đây cũng Bất đồng bộ, Hủy diệt định lý "Đĩa Cứng luôn Blocking" ở Bài 139).
- `AsynchronousSocketChannel` (Client Mạng).
- `AsynchronousServerSocketChannel` (Máy Chủ).

## 4. Giao Diện Tương Lai (The Future API)

Phương pháp này Vẫn Là Bất Đồng Bộ, nhưng chưa Tới Nơi Tới Chốn. Giống việc bạn Về Nhà Ngủ, Xong Giật mình dậy tự Chạy Ra Quán Xem Tình Hình.

```java
AsynchronousFileChannel fileChannel = AsynchronousFileChannel.open(Path.of("phim.mp4"), StandardOpenOption.READ);
ByteBuffer buffer = ByteBuffer.allocate(1024);

// Ra Lệnh Đọc, NHƯNG LỆNH CHẠY XUYÊN QUA NGAY LẬP TỨC!
// Nó quăng lại 1 tờ Biên Lai (Future) đại diện cho Công việc Dưới Hậu Đài.
Future<Integer> operation = fileChannel.read(buffer, 0);

// Bạn Rảnh Tay ĐI LÀM VIỆC KHÁC trong lúc OS đang lén đọc File
System.out.println("Tui đi làm việc khác đây...");

// Lúc Nào Xong Chuyện Ngoài, Quay Lại Xét Biên Lai
// NẾU CHƯA XONG THÌ LỆNH NÀY SẼ CHẶN (BLOCK) ĐỢI CHO KHI NÀO XONG THÌ THÔI
int bytesRead = operation.get(); 
```

## 5. Quyền Năng Callback (CompletionHandler)

Đây mới là Đẳng Cấp Thật Sự Của AIO. 
Bạn Nhét 1 Cái Trạm Trực Tổng Đài (Callback) Vào Trong Lệnh Ra Đọc. Hệ Điều Hành Làm Việc Trong Bóng Tối Dưới Đáy Mạch. Khi Hoàn Tất 100%, Nó Dội Cú Điện Thoại (Thực thi Mã Callback) Kêu Đánh Thức 1 Lực Lượng Hỗ Trợ Dậy Xử Lý Kết Quả.

```java
AsynchronousFileChannel fileChannel = AsynchronousFileChannel.open(Path.of("phim.mp4"), StandardOpenOption.READ);
ByteBuffer buffer = ByteBuffer.allocate(1024);

// Tham số 1: Thùng Chứa
// Tham số 2: Tọa Độ Đọc
// Tham số 3: Vật Đính Kèm (Attachment - Ném Bất Cứ Đồ Chơi Gì Vào Đáy, Lúc Gọi Điện Tới Sẽ Nhận Lại Được Nó)
// Tham số 4: BỘ XỬ LÝ HOÀN TẤT (Callback)
fileChannel.read(buffer, 0, "Phiếu Nhận Đồ Khách VIP", new CompletionHandler<Integer, String>() {

    @Override
    // Nếu Việc Đọc Hoàn Tất Thành Công Mỹ Mãn Bằng 1 Phép Lạ Từ Phần Cứng
    public void completed(Integer result, String attachment) {
        System.out.println("Hệ Điều Hành Gọi Báo: Xong Rồi Sếp Ơi!");
        System.out.println("Rót Được: " + result + " Bytes.");
        System.out.println("Khách: " + attachment); // Trả lại đồ đính kèm
        // Nhớ Flip Buffer Nếu Muốn Hút Dữ Liệu
    }

    @Override
    // Nếu Cháy Nổ Ổ Đĩa Hoặc Gián Đoạn Kênh Đứt Cáp
    public void failed(Throwable exc, String attachment) {
        System.err.println("Thảm Họa Đã Xảy Ra: " + exc.getMessage());
    }
});

// THREAD GỐC (Đại Ca) Chạy Chạm Tới Đáy Rút Đi Thẳng. Không Bao Giờ Phải Cúi Chờ!
Thread.sleep(5000); // Ngủ để Chờ Phản Hồi Màn Hình Kẻo App Tắt Mất
```

## 6. Sức Mạnh Ma Sói Nằm Ở Tầng Hệ Điều Hành

Tại Sao Cùng Là Java Mà AIO Này Giỏi Vậy?
- Bộ AIO Trực Tiếp Liên Kết Vào Hệ Thống Trí Tuệ Sâu Của Nhân Kernel: Kỹ Thuật (Phần Cứng Interrupts) Có Tên LÀ **`IOCP (I/O Completion Ports)`** Trứ Danh Trên Máy Chủ Windows.
- Hoặc Kiến Trúc Tiết Kiệm Tương Đương Ở Bên Dòng Dõi Linux (`epoll` Trực Chờ Báo Động Ngầm).
Với Phương Pháp Này (Đặc Biệt Tren Windows), Lượng Bộ Nhớ Tốn Kém Của Ứng Dụng Chạm Đáy Gần Như Cứng Rỗng `0 MB` Đứt Gánh Vì Mọi Gánh Nặng Xô Xách Data Đều Nằm Ở Vùng Máy Hệ Điều Hành Quản Lý Đất Hộ!

## 7. Time & Space Complexity
- Cấp Trình Hậu Bối (Backstage) Giải Cứu `O(N)` Tuyến Tính Xử Lý Mất Dấu Máy Ảo Mạch Chạy Nền Bằng Sợi Luồng Nhân Thread Pool Ẩn. Time Blocked Tuyệt Đối = `0`. Time Lấy Kết Quả Nhấn Hàm get() Trực Tiếp Ở Phía Ngọn Chờ Khác Biệt Nằm Khớp Nối Nơi Đợi Tới Đích Tức Là Hoàn Tất Chặn Trả (Wait Delay `O(WaitTime)`). Cấu Kiến Trúc Callback Giảm CPU Cọ Xát Xuống Còn Đúng Con Số Xung Mạch Thực Lên CPU Xử Data Mạng. Cực Nhanh, Phóng Scale Đến 500.000 Luồng Thư Rác Khách Ổn Đỉnh!

## 8. Interview Questions

**1. [Kiến Trúc] Trong Đồ Thị Tuyến Tính Sức Sống Hệ Thống. Người Ta Sẽ Ưu Tiên Lựa Chọn NIO(Selector/Reactor Pattern) Hay Ưu Tiên AIO(Proactor Pattern)? Cặp Cặp Bài Trùng Khó Chọn.**
- **Mục đích:** Sàng lọc Bảng Thiết Kế Cấu Trúc Trưởng Dự Án (Architect).
- **Giải thích / Trả lời:** Mặc Dù Nghe Tên AIO Thấy "Thảnh Thơi, Đỡ Mệt Mỏi Cực Cùng" Nhưng Sự Áp Đảo Lại Thuộc Về Phe Non-blocking NIO (Selector).
Lý Do Máu Lửa Nhất Nằm Ở Phía Hệ Trục Linux Đang Cầm Quyền Bảng Xếp Hạng Server: Máy Nhân Kernel Lõi Của Linux (Epoll) Không Có Hỗ Trợ Phần Cứng IOCP Chuyển Phái Giao Thông Gọn Gàng Của Bên Microsoft. Bộ AIO Ở Trên Linux Vẫn Phải Dùng Trò Chạy Máy Bơm Ngầm Giả Vờ (Giả Lập Bất Đồng Bộ Qua Mảng Pool Thread Mức Chìm) Nên Tốc Độ Và Khả Năng Scale Của AIO Linux Chẳng Vượt Lên Hơn Bao Nhiêu Cả So Với NIO Phơi Bày Gọi Rõ Epoll. 
Nhưng Các Framework Đồ Sộ Khổng Lồ Khát Sữa (VD Reactive Spring, C#, NodeJs) Sẽ Xây Giao Diện Thấy Nhìn Ghi Là API Callback Chạy AIO Lót Cho Kỹ Sư Cảm Nhận Phê Bất Đồng Bộ Mức Nền Tảng (Phía Rễ Sâu Dưới Gốc Chỗ Rừng Thì Tự Chúng Nó Cài Bộ Selector Quét Lọc 100%).

**2. [Mã Nguồn] Mối Nối Gửi Kèm Vật Thể (Attachment Object) Trong Hàm Callback Có Giá Trị Cấp Vốn Trí Tuệ Gì Tránh Chết Mạch? Nếu Không Truyền Thì Có Chuyện Gì Gãy Không?**
- **Mục đích:** Khảo Sát Tính Rẽ Nhánh Ký Ức (Context Passing) Mất Dấu Vết.
- **Giải thích / Trả lời:** Lệnh Ở Chỗ Main Chạy 3 Dòng Ném Gửi Yêu Cầu Ra Cửa, Xong Đại Ca Main Sẽ Đi Chơi Nơi Xa. Lúc Cú Điện Thoại Gọi Về Ở Thân Hàm `completed()`, Con Thread Quản Gia Nhận Lệnh Đó CHẢ BIẾT CUỐC GỌI NÀY LÀ CỦA THẰNG KHÁCH MẠNG NÀO CẢ (Bị Đứt Mất Ký Ức Gốc Sinh Cảnh Lệnh). Biến "Attachment" Đóng Lỗ Hổng Này: Đại Ca Ném Cục Đất Ký Ức, Lúc Gọi Lệnh Gọi Trả Nguyên Mối Lại Cho Quản Gia Nhận Biết Data Thằng Nào Với Thằng Nào Giữa Hàng Triệu Cuốc Điện Thoại Đồng Lọt Hồi Âm. Không Ném Attachment, Bạn Trực Tiếp Mò Mẫm Xử Dữ Liệu Trong Bóng Tối Hoang Mang Sai Hướng Đập Dữ Liệu Khách Kia Trả Kênh Nhầm!

**3. [Thực Chiến] Tôi Viết Lệnh Hút Bất Đồng Bộ `AioChannel.read(buffer, new CBack())`. Kế Đó Cuối Cái Dòng, Tôi Thấy Màn Hình Báo Ứng Dụng Finish Đóng Tắt Cửa Ngay Chưa Tới 1 Giây! File Chưa Thấy Chữ Nào Hiện Lên Mà Mọi Quá Trình Đã Im Ru Tắt Hết Kênh? Vì Sao Sự Tàn Bạo Sụp Đổ Kia Diễn Ra?**
- **Mục đích:** Lỗi Hụt Mạch Vòng Đời Bất Đồng Bộ (Async App Lifespan Cắt Đuôi Cụt Não).
- **Giải thích / Trả lời:** Trái Mạch Sự Dịch Chuyển Ánh Sáng! Dòng Gọi Ghi/Đọc Khởi Chạy Nền Nhanh Cú Chớp Và Mạch Luồng Gốc Trả Về Khỏi Khối. Khi Toàn Bộ Sợi Main (Gốc Cha) Đi Tới Đích Ngoặc Khép Kín `}` Và Vắng Bóng Mọi Tầng Nhiệm Vụ Liên Quan Nổi, Sức Hút Máy Chủ Trọng Lực JVM Giáng Cờ Đánh Bại Tuyên Bố Lão Bàn Đã Hết Bài - Ứng Dụng Xin Kết Thúc Rút Điện Nguồn. Kéo Theo Mạng Rừng Cấp Phát Dưới Sợi Bất Đồng Bộ (Sợi Daemod Thread Ẩn Của AIO) Bị Cắt Cổ Không Thương Tiếc Trục Xuất Bay Màu Giữa Chừng! Lời Giải Quyết Sửa: Lắp 1 Chiếc Khóa Giam Đại Ca Gốc Cho Chờ Mốc Chẳng Hạn `Thread.sleep()` Hoặc Dùng Một Khóa Đếm Chờ `CountDownLatch.await()` Ép Thượng Tầng Neo Dây Lại Cho Khúc Báo Cáo Xong Nhiệm Vụ 100% Cắt Dây Rút Lệnh Rút Gốc Bến Đỗ Xóa Máy Hoàn Chỉnh Mượt Mà.

## 9. Exercises

- **Đồng Hồ Đọc Sách Bất Chấp Không Gian Mạch Đứt Kếp Nhau Cặp Dây Giao Kết (Nổi Sóng Cặp Async):**
  1. Hãy Ra Lệnh Bơm Hàng Cho Bộ Đọc Bất Đồng Bộ `channel.read(bf, 0, null, CallBackXong);`.
  2. Bố Trí Mạch Của Lệnh Main Gốc Gắn Cho Cậu 1 Khối Vòng Lặp Xoáy In Chữ `"Tui Đang Xem Tivi..."` Trải Dài Bằng Một Khoảng Ngủ Dưỡng `sleep(50)` 10 Lần Báo!
  3. Cài Vào Thân CallBack Một Phép Ép Cảm Nhận Đồ Đổ Bộ `System.out.println("SÁCH CỦA BOSS GIAO XONG KỊP BƯỚC!!");` 
  4. Chạy File Tận Cùng Và Sốc Màn Hình Hiện Tự Dịch Đè Vào Đốt Chữ Đang Chạy Mượt Rất Đã Tivi Bị Nhồi Cái Chữ Sách Xong Chèn Vô Mép Mạch Luồn Đánh Dấu Một Chiến Thắng Tuyệt Đối Khó Nhằn Hợp Lý. Lập Trình Xuyên Sợi Siêu Ổn Đỉnh!

## 10. References & Cross References
- **See Also:** [139-Selector.md](139-Selector.md), [212-Thread-Pools.md](../10-Concurrency/212-Thread-Pools.md), [218-CompletableFuture.md](../10-Concurrency/218-CompletableFuture.md).
- **Prerequisites:** [134-NIO-Overview.md](134-NIO-Overview.md).
- **Official Documentation:** [Asynchronous I/O (Oracle)](https://docs.oracle.com/javase/8/docs/technotes/guides/io/enhancements.html#nio2).
