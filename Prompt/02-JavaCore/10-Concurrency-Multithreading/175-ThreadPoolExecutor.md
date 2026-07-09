```yaml
Difficulty: Advanced
Prerequisites:
  - 173-ExecutorService
  - 81-BlockingQueue (Kiến thức Hàng Đợi)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extremely High (Chiếm 80% câu hỏi phỏng vấn Concurrency System Design)
Production Importance: Critical (Trái tim của Tomcat, Spring Boot, gRPC)
Java Version:
  - 1.5
```

# 175 - Động Cơ Lõi Bể Luồng (ThreadPoolExecutor) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Tất cả những interface hào nhoáng như `Executor`, `ExecutorService` chỉ là Lớp Vỏ Bọc. **`ThreadPoolExecutor`** mới chính là Trái Tim Cỗ Máy Đúc Luồng, là Lò Bơm Nhiệt Hạch đang cung cấp năng lượng cho hàng triệu ứng dụng Web Spring Boot và Tomcat trên toàn cầu.
Kết thúc bài này, bạn sẽ làm chủ hoàn toàn Cỗ Máy 7 Thông Số (7 Tham Số Hàm Khởi Tạo) vĩ đại nhất của Java. Đọc thấu Luồng Chảy Kích Hoạt Lính của nó (Tại sao Nhét Việc vào Queue trước khi đẻ thêm Lính Tạm). Hiểu rõ Khuyết Điểm Làm Máy Chủ Đứng Băng (OOM) nếu cấu hình sai. Và Nắm vững Công thức Toán Học Định Cỡ (Tuning) Số Luồng (CPU-bound vs IO-bound) đỉnh cao của Kỹ Sư Hệ Thống.

## 2. Constructor & The 7 Pillars (7 Trụ Cột Đúc Lò Bể Bơi Luồng)

Hãy nhìn thẳng vào Thiết Kế Đỉnh Khung Của Hàm Khởi Tạo Gốc Lõi Của Nó:

```java
public ThreadPoolExecutor(
    int corePoolSize,
    int maximumPoolSize,
    long keepAliveTime,
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,
    ThreadFactory threadFactory,
    RejectedExecutionHandler handler
)
```

Đây Không Phải Đọc Cho Vui! Đây Là Nền Tảng Chống Dội Máy Web Bắt Buộc Kỹ Sư Phải Giải Nghĩa Từng Nét 1:

1. **`corePoolSize` (Quân Chính Quy):** Số lượng Lính Bất Tử. Dù Không Có Việc Gì Làm, Bọn Nó Vẫn Ngồi Uống Trà Chờ Khách Ở Xưởng, KHÔNG BAO GIỜ BỊ ĐUỔI VIỆC (Trừ khi Set Cờ `allowCoreThreadTimeOut`).
2. **`workQueue` (Ống Xếp Hàng Chờ):** Một Chiếc Hộp Hàng Đợi Bắt Buộc Phải Chứa Khóa Đợi Mở `BlockingQueue`. Khi Lính Chính Quy Đang Kín Tay Lắp Ráp, Việc Chảy Vào Phải Xếp Móc Nằm Vào Hộp Này Nghỉ Rác.
3. **`maximumPoolSize` (Trần Tối Đa Tổng Quân Số):** Khi Khách Quá Đông Xếp Hàng ĐÃ TRÀN ỐNG HỘP (Hộp Hết Chỗ Chứa). Lò Mổ Lập Tức Báo Động, Xách Tiền Đẻ Thuê Gọi Thêm Bọn **Lính Thời Vụ (Lính Tạm)** Vào Ốp Tốc Phụ Sức Ép Chống Dội Vỡ Máy. Số Quân Tổng Lực (Chính Quy + Tạm Thời) KHÔNG BAO GIỜ Được Bức Vượt Cái Mức Trần `maximumPoolSize` Này Cắt Đứt Ảo Móc!
4. **`keepAliveTime` & `unit` (Thời Hạn Sa Thải):** Bọn Lính Thời Vụ Chạy Xong Hết Việc (Và Khách Đã Giảm). Chúng Nó Ngồi Đợi Có Chữ Việc Gì Không. Nếu Vượt Quá Thời Gian `keepAliveTime` Mạng Chỉ Định Này Mà Chẳng Có Tín Gì Bắn Tới, Lò Bơm Thẳng Tay Đuổi Việc Hủy Diệt Nó (Xóa Sợi Thread Cấp OS Giải Cứu RAM Khung Chặn Ngắt Điện Rác Hỏng).
5. **`threadFactory` (Khuôn Đúc Tên Gắn Móc):** Máy Đúc Luồng Trắng Bọc Gọi Nhóm Sinh Rác Cho Bạn (Chuyên Dụng Đặt Tên Thread Có Hệ Thống Như "Web-Thread-01", "DB-Thread-02" Dễ Đọc Lúc Server Bể Bug OOM Tràn).
6. **`handler` (Bảo Vệ Đóng Cửa Cấm Khách):** Khách Kéo Ào Vô Vượt Cả Số Lính Kịch Trần `maximumPoolSize` VÀ Tràn Luôn Hộp Xếp Hàng `workQueue`. Lò Sẽ Xử Trảm Bắn Khách Chặn Gọi Thằng Cổng Vào (RejectedExecutionHandler). (Phân tích kĩ ở Mục 4).

---

## 3. The Grand Execution Flow (Quy Luật Rẽ Nước Gọi Lính Cực Đoan Dội Mắt Coder Trẻ)

Đây Là Lỗ Hổng Kiến Thức Chết Người Nhất Của Người Viết Code Đa Luồng.
Giả sử Lò Của Bạn Có: `corePoolSize = 10`, `maxPoolSize = 20`, `Queue Capacity = 100`. Có 1000 Khách Kéo Vô Xoáy. 
Trình Tự Chặn Nhất Lệnh 3 Bước Rẽ Nhánh Code Gọi Đỉnh Vàng Của Doug Lea Mở Chặn Như Sau:

- **Bước 1 (Lắp Đầy Quân Gốc):** Đếm Đáy Code, Nếu Số Lính Hiện Tại < 10 (`corePoolSize`). Lập Tức Đẻ Liền Tay Bơm Lính Mới Gọi Hàm `start()` Bắn Sóng Thread Đỉnh. (Không Cần Quan Tâm Có Lính Nào Đang Rảnh Hay Không).
- **Bước 2 (Trào Cống Chờ):** Nếu Lính Đã Đủ 10 Thằng Nhúng Máu Tay Đầy Tràn. NHƯNG Khách Vẫn Tới! Khác Với Sự Suy Tưởng Của Coder Trẻ Lầm Tưởng Máy Sẽ Đẻ Lính Thêm Thành 11..12! KHÔNG!!! Máy BẮT BUỘC Gom Ném Task Việc Khung Lắp Mạng Vô Ống Hộp Kẹt `workQueue`. Tất Cả 10 Thằng Lính Đang Làm Nửa Tay Sẽ Hút Sợi Data Trọng Sức Từ Ống Lấp! Mọi Task Mới Cứ Tiếp Tục Chặn Xếp Dồn Nhồi Nhét Vào Bụng Queue Này Tới Mốc Đầy 100.
- **Bước 3 (Đội Bơm Tràn Đê - Đẻ Thời Vụ):** CHỈ KHI NÀO Khối Ống Queue 100 Gói Chờ BỊ TRÀN ẬP LÚC HÚT ĐÁY (Không Nhét Nổi Rác Nữa Đội Đỉnh Văng Vỏ). Lúc Này Mạch HĐH Thread Mới Giật Mình Đập Đốc Chống Xé Báo Khởi Kéo Sợi Đẻ Bơm Gọn Lên Bọn Lính Số 11.. Tới Lính Cục Trạm Số 20 (`maximumPoolSize`). Phụ Kéo Chặn Quạt Dội Tốc!
- **Bước 4 (Nã Pháo Xóa Nợ):** Lính Tổng 20 Kín. Ống 100 Đầy. Khách Tới Tiếp Số 121 Sẽ Bị Bộ Trục Cắt Máy Thả Trảm Ngang Cửa Reject (Văng Exception Báo Từ Chối Vứt Nháp)!

👉 **Bẫy Nghẽn Gây Cháy Web:** Hàng Vạn Công Ty Dùng Ống Cống Queue Gọi Interface `LinkedBlockingQueue` (Không Gắn Tham Số Đếm Capacity, Đồng Nghĩa Sức Nuốt Không Đáy Chứa 2 Tỷ Số Đỉnh Hạng). Lúc Này Khách Tới Khung Vạn Thằng, Mọi Thằng Đều Trút Bọt Xuống Hộp Không Đáy. Dẫn Tới MÁY KHÔNG BAO GIỜ BÁO ĐỘNG ĐỂ ĐẺ LÍNH THỜI VỤ BÙ (`maxPoolSize` Vô Giá Trị Hoàn Toàn Rác O(1)). Hệ Thống Ế Đóng Đinh OOM Khung Nhớ Nhét Cục Hộp Dẫn Chết Memory Toàn Tập Tràn Lũ Cháy Sập Mặt!

---

## 4. Rejection Policies (Đội Bảo Vệ Hất Khách - RejectedExecutionHandler)

Khi Mọi Tường Thành Kháng Rụng, Hệ Thống Khởi Cứu Rác Trút Khung 4 Kế Tự Chọn:

1. **`AbortPolicy` (Mặc Định 100% Cắt Tiết):** Ném Khẳng Khung `RejectedExecutionException`. Tuyên Bố Bể Vỡ Mạng Từ Chối Tiếp Data Gãy Giới Lệnh Caller Gọi Khách Bắn Try Catch Lệch Nháp Lắp Sợi Khung Mạch!
2. **`CallerRunsPolicy` (Cây Gậy Thượng Phương Hát Rác Xịn Nhất Web Server):** Không Ném Chữ Lỗi Báo Oan! Bắn Báo Cục: "Xưởng Kín Đều Hàng Hết, Mày Tự Dùng Chính Đôi Tay Mày (Thread Nhạc Trưởng Main Đang Gọi Xin Ép Code Này Vô Pool) Tự Chạy Code Xử Lý Việc Rác Của Mày Đi Nhé Bỏ Đợi Tắc Tốc!". (Hành Vi Này Bóp Nghẹt Họng Cực Tốt Tốc Độ Kẻ Gửi Tín (Throttling) Phá Rắn Sống Mạng Bền Bỉ Web O(1)).
3. **`DiscardPolicy` (Tâm Lặng Quăng Ma):** Lẳng Lặng Vứt Bỏ Đi Việc Khách Trượt Trục Mù Căm Mắt Im Lặng Rớt Ngầm (Silent Drop OOM Mất Lỗi Không Ai Tìm Dấu Được Cháy Hóa Data Hụt Bắn Mạch Code Quên Nỗi Đau Khách).
4. **`DiscardOldestPolicy` (Lấy Mới Vứt Chết Cũ Nứt):** Rút Thằng Khổ Khách Gắn Đợi Khung Nằm Bẹp Héo Ở Đầu Cổng Trạm (Task Đợi Lâu Nhất Ở Răng Head Queue) Đạp Cổ Trút Ra Đường Rác Bỏ Thẳng. Nhét Việc Khách Đẹp Mới Tinh Vừa Đến Bỏ Ép Vào Trút Cuối Lịch Pool Vắt Dọc Code Mới Tranh Giành.

---

## 5. Thread Pool Sizing Formulas (Công Thức Tối Ưu Não Kỹ Sư CPU O(1))

Tạo Máy Lỗ Sợi 10.000 Luồng Ở Cấp Maximum Thì Tưởng Nhanh À? Bậy Quá Hỏng! Bắt Buộc Cắt Giấy Code Toán Học Xác Suất Rẽ Hướng Kỹ Trạng:

### Trận 1: CPU-Bound (Nhiệm Vụ Tính Toán Khô Máu Toán Học Logic Cày Data Hạng Nặng)
- **Đặc Trưng:** Task Không Hề Nằm Nghỉ Lõm Móc Đợi Database Hoặc Đợi Mạng I/O Đè Dọc Wait Sleep! CPU Luôn Quay Phẳng Réo 100%. Mượt.
- **Công Thức Trục Mật Độ Số Luồng (Core/Max Pool Size):** 
  `N_threads = N_cpu_cores + 1` (Ví Dụ Máy 4 Core Sẽ Dựng Pool Luồng 5 Tốc Độ Core Bức Gọn Lính). Chế Luồng +1 Là Phụ Kéo Chặn Phòng Hờ Thằng Code Có 1 Khoảnh Rụng Page Fault Bộ Nhớ Ngầm Phụt CPU. Bơm Nhiều Hơn Core Chỉ Tổ Làm Máy Sập Gắn Tiền Đi Context Switch Thrashing Bỏ Công Tính Chữa Bù (CPU Quá Trì)!

### Trận 2: I/O-Bound (Nhiệm Vụ Tương Tác Ổ Cứng Database Mạng Tĩnh)
- **Đặc Trưng:** Khúc Data Tràn Tới Nhét Việc Web Xử Phân Quét Nhẹ Code Xong Trượt 90% Thời Gian Ở Hạng Cửa Chờ Gửi Bắn Request Nóng Sang Máng Database Đếm Trút Phán Gọi Dịch Tọa!
- **Công Thức Trục Mật Độ Tốc Độ Vàng:** 
  `N_threads = N_cpu_cores * (1 + Wait_Time / Compute_Time)`
  (Ví dụ: 1 Cái Nhịp Code Tính Lệnh Dưới 1ms. Phải Chờ DB Trả Lại Tới Rất Lâu 9ms. (Wait=9, Compute=1). Vòng Họng Dội Gấp Cấp 10. Ở Máy CPU 4 Core = `4 * (1 + 9) = 40 Luồng` Đỉnh Lực!). Vì Thời Gian Đợi Chết DB Bức Lõm CPU Trống Rỗng Nghỉ Nhiều, Kêu Thêm Đầy Kính Bọn Thread Trắng Ra Chờ Đứng Dọc Áp Chết Đê Sóng API Hoàn Mĩ Khúc Băng Ánh Cáp Họa!

---

## 6. Interview Questions

**1. [Deep] Tại Sao Code Đáy Doug Lea Bị Rẽ Bức Sóng Buộc Hàm Lặp Chạy Ép Nhồi Kẹp Băng Khách Trút Vào Cái Hộp Hàng Đợi (Queue) Nhồi Cho Kín Đầy Quá Tải Hút Cửa Rắn Bức Tốc Trào Bụng Mới Chịu Cắn Nhả Nhả Ra Các Sợi Luồng Nằm Lính Bọc Phụ Thời Vụ? Tại Sao Cắt Bức Kẹt Trượt Không Đẻ Nạp Thẳng Max Lính Dọc Giữ Liền Băng Giải Phóng Khách Chờ Cửa Sóng Gọi Nhanh Get Tích Tắc Cho Bọn Đợi Khúc Sớm Trước Mà Ép Nằm Ươn Hộp Lì Xé Giới 0 Lỗ Thoát Gãy Áo Code Bơm Mắc Kẹt Lặng Khống?**
- **Mục đích của câu hỏi:** Trọng Tội Chí Mạng Cấu Trúc Nhịp Thở RAM Memory Cost Của Java Thead. 
- **Giải thích / Trả lời:** Bởi Vi Sinh Đẻ Bơm Gắn RAM Ép 1 Trái Luồng Bọn Thời Vụ Sinh Sự (`new Thread Cấp OS`) TIÊU HAO CHÍ PHÍ CỰC KỲ KHỦNG KHIẾP ĐỚN ĐAU O(1) Cho HĐH Tụt CPU Trì Góp Lệnh. Nếu Khách Kéo Đến Lố Đáy Lính Chính Mốc Core Khởi Kẹp, Đa Phần Bọn Lĩnh Cũ Gãy Chữ Trả Việc Ra Lên Lọt Dây Khung Tích Tắc Hồi Trả Quét Chặn Trúc Ngay Đợi Vài Nano Xoáy (Nhiệm Vụ Nhẹ Mượt Rời Nhanh Lưới Băng). Hệ Pool Kẹp Ống Queue Ngầm Mục Tiêu Mở Đệm Ngủ (Buffer) Chờ Hi Vọng Lũ Core Xong Sớm Vớt Cứu Kéo Bù Cực Tóc! Bắn Gọi Sớm Ép Max Sợi Thừa Thãi Tốn Tiền Tốc Ánh Gãy Hưởng Dữ Phá Tạp Khép Luồng Khung Máy Vòng Cốt Cháy Khét Sạch!

**2. [System Design] Có Khuyên Dùng Hàm Bơm Xóa Nhọn Code Factory Khởi Xoáy Xé Túi Rác Tĩnh Gắn Khung Tiện Có Sẵn Lòng Rỗng Code: `Executors.newFixedThreadPool(10)` Hay `newCachedThreadPool()` Hoặc Mọi Cụm Lập Nhà Máy Tĩnh Code Ảo Ánh Ở Spring Web Production Hoặc Lõi API Của Các Dự Án Bank Sản Phẩm Nhóm Trọng Tải Giới Thực Trận O(1) Tốc Đẩy Cao Khống Điểm Nghẽn Mạch Dữ Lỗi API Đợt Tức Không? Trải Đều Giải Rác Tọa?**
- **Mục đích của câu hỏi:** Đáy Bẫy Vứt Bom Nổ OOM Màn Trắng Server Ngộp Cháy Lệnh.
- **Giải thích / Trả lời:** 100% CẤM KỴ DÙNG Ở PRODUCTION HỆ LỚN. Các Công Ty Tech Bự Google, Alibaba Ép Luật Dọc Đỏ CheckStyle Code Java Bức Chết Trảm. 
- Bẫy FixedThreadPool: Bụng Dùng Hàng Đợi Trắng Trơn Vô Hình Lõi `LinkedBlockingQueue` (Không Gắn Lệnh Cửa Cấm Max Cap Chữ Chờ Đáy Đếm). Khách Web Rút Tràn Chạy Giật Nghẽn Tắc Cạn Cáp. Dẫn Sợi Tường Khách Bị Vứt Vô Đuôi Túi Rác Khung Kéo Vô Đáy (Unbounded). Cắn Nuốt Tạch 100GB RAM Server Kéo Rụng Văng Máu Nát `OutOfMemoryError` Kéo Hàng Loạt Dây Mạng Lỗi Chết Đứng Treo!
- Bẫy CachedThreadPool: Lỗ Cựa Gốc Không Ống Giữ Trữ Việc Đứng Queue. Đâm Gọi Code Trút 1 Phát Có Khách Là Ép Đẻ Bắn Sợi Luồng Max Khung Tựa Vô Cực Nóc Bắn `Integer.MAX_VALUE`. Đạp OOM Màn Không Trái Thở Kịp OS Nổ Cấu Chặt Tiếng Gãy Hệ Quạt Treo Máy Liệt Phím Tĩnh! 
- Lời Khuyên Gốc Vàng: Buộc Tự Kĩ Sư Gắn Lệnh Gọi Mở Hàm Cũ Cốt Tay New Class To `new ThreadPoolExecutor(Core, Max, Khung Lỗ Giới Hạn Tùy Áp Lực Hệ, Bắn Kẹp Lên Rào Đỡ Khống CallRun Handler Rạch Sợi Nhạy Bén)` Để Kiểm Soát Chống Tràn Hoàn Ảo Mọi Hoạt Máy Nhịp Hợp Xoáy! 

**3. [Basic] Biến Điểm Code Xéo `keepAliveTime` Không Ngắt Hóa Khung Chờ Đuổi Việc Hủy Thẻ Bơm Sống Có Thao Túng Được Giết Bỏ Đám Lính Core Khung Sợi Hạt Chính Quy Nét Nút 0 Chống Không Ép Khung Nát Tiền Bóp Tải Bể Khung Trắng Lúc Đêm Gần Khách Chờ Sổ Nhàn Hạ Rác?**
- **Mục đích của câu hỏi:** Tối ưu hóa Thread ngầm (Core Thread Timeout). 
- **Giải thích / Trả lời:** Mặc Định Máy Máy Mạng Không Dám Đụng Nhét Trảm Chết Lính Core Chính Quy Bất Chấp 3 Năm Khách Vắng Đợi Gọi (Đứng Im Nuốt RAM Nghẽn Dưới Đáy Chặn). NHƯNG Đáy Mạch Gọi Doug Có Mở Chặn 1 Mã Công Tắc Móc API Ảo `allowCoreThreadTimeOut(true)`. Cắm Lệnh Này Ép, Thì Sau Giây Tốc Nghỉ Khung Hẹn Xó Hết `keepAliveTime`. Lính Nào Kể Cả Con Cưng Đốc Bể Góp Core Nát Chữ Vẫn Bị Xách Khung Hủy Tháo Giết Rách Giải Phóng Tốc Cáp Cháy O(1) Sạch RAM Khung Hóa O(0)!

## 7. Exercises

- **Basic:** Tạo Gọi Code New Đáy Kéo Ánh Mạng Trúc Cụm `ThreadPoolExecutor` (Core = 2, Max = 4, Lỗ Trọng Kẹp ArrayBlockingQueue Nhỏ Chắn = 2). Viết Mã Lặp Gọi In Bóp Bơm Submit Vô Trán Pool 8 Task Dữ Lệnh Code Nghỉ Sleep 3s Khung Tường! Chiêm Nghiệm Mắt Tốc Ảo Bắn Phun Lỗi Văng Tức Ngực Nhịp Đỏ Khung Cự Tuyệt Giết Cháy Bắn Báo Cáo Của Rào Đỡ Hạt Chữ Nhét Rách Nghẽn Rìa Trọng Lệnh Cố Định Đứt Xoáy Chắn AbortPolicy Bị Khống Kéo Lực Hỏng O(1) Ảo Máy Trực Hóa Tốc Lỗi Phun Nhanh Bật Rách! 
- **Implementation:** Đúc Cốt Bắn Sợi Đập Sóng Đảo Hạng Hạt Hóa Tên CallerRun Kéo Khớp Gãy Ở Trên Code Bão Văng Lỗi Trút Submit Bơm Dọc Đó Lên Ống. Quan Trọng Soi Console Bắn Tốc Giật Thread Kêu Current Nghe Name Nhạc Thấy Rỗng Màn Đảo Đột Trái Quẹo Sợi Code Báo Rõ Ràng Rút Ánh Thread Chính `main` Vướng Móc Ế Khách Phải Xắn Tay Cắm Khẩu Trực Nhắn Cày Bừa Dọn Tạp Task Số Dòng Dưới Trắng Bất Ngờ Nhảy Ánh Sắc (O(1)) Cứu Server Giải Gấp Kéo O(1). 

## 8. References & Cross References
- **See Also:** [172-Executor.md](172-Executor.md), [176-ForkJoinPool.md](176-ForkJoinPool.md).
- **Prerequisites:** [81-BlockingQueue.md](../05-Collections-Framework/81-BlockingQueue.md), [166-Creating-Threads.md](166-Creating-Threads.md).
- **Official Documentation:** [ThreadPoolExecutor Javadoc (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ThreadPoolExecutor.html).
