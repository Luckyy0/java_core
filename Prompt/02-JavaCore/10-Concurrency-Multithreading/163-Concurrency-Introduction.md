```yaml
Difficulty: Basic
Prerequisites:
  - Computer Architecture Basics (CPU, RAM, OS)
  - Java Execution Model
Estimated Reading Time: 40 min
Estimated Practice Time: 0 min (Theoretical Foundation)
Interview Frequency: Extremely High (Nền tảng của 100% câu hỏi System Design / Multithreading)
Production Importance: Critical (Lỗi Concurrency có thể đánh sập cả hệ thống Ngân Hàng)
Java Version:
  - N/A (General Concept)
```

# 163 - Nhập Môn Lập Trình Đồng Thời (Concurrency Introduction) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Chương này đóng vai trò là "Cánh Cổng Địa Ngục" dẫn bạn bước vào thế giới Đa Luồng (Multithreading) của Java. 
Sau khi kết thúc bài này, bạn BẮT BUỘC phải phân biệt được rạch ròi sự khác nhau giữa **Concurrency (Đồng Thời)** và **Parallelism (Song Song)**. Hiểu được cái giá phải trả (Trade-offs) khi mở ra hòm Pandora của Multithreading. Nhận diện được ba kẻ thù nguy hiểm nhất: Race Condition, Deadlock và Memory Consistency Errors.

## 2. Prerequisites (Kiến Thức Tiền Đề Cốt Lõi)
Để hiểu Concurrency, bạn phải hiểu cách Máy tính (Phần cứng) vận hành:
- **CPU Cores:** Một CPU có thể có 1 lõi hoặc nhiều lõi (Quad-core, Octa-core). Mỗi lõi thực thi đúng 1 dòng lệnh tại 1 thời điểm vật lý.
- **Context Switch (Chuyển Ngữ Cảnh):** Quá trình Hệ Điều Hành (OS) tạm dừng công việc hiện tại của CPU, cất giữ trạng thái (State) vào RAM, và nạp một công việc khác lên CPU để chạy. Hành động này Cực Kỳ Tốn Kém Tài Nguyên (Expensive).
- **Time Slicing (Cắt Lát Thời Gian):** Ảo giác Đa Nhiệm. HĐH chia thời gian CPU thành các lát cắt mili-giây. Dù bạn chỉ có 1 Lõi CPU, bạn vẫn vừa nghe nhạc vừa gõ Word được là nhờ HĐH liên tục Context Switch giữa 2 phần mềm cực kỳ nhanh khiến mắt người tưởng là chúng chạy "Cùng Lúc".

## 3. Core Concepts (Khái Niệm Cốt Lõi)

### 3.1. Concurrency (Đồng Thời) LÀ GÌ?
Concurrency **KHÔNG PHẢI** là chạy nhiều việc cùng một lúc. 
**Concurrency là TÍNH CHẤT của CẤU TRÚC (Structure).** Nó là nghệ thuật *Thiết Kế* một chương trình bao gồm nhiều phần tử độc lập nhau, sao cho chúng có thể được xử lý chéo nhau mà không làm hỏng dữ liệu cuối cùng.
Ví dụ: 1 Người Vừa Nấu Cơm Vừa Rửa Rau. Người đó thái rau 3 giây, quay sang đảo cơm 2 giây, rồi quay lại thái rau. Hai công việc "Tiến Triển Chéo Nhau" (Interleaved) trong một khoảng thời gian, nhưng tại 1 giây cụ thể, Người Đó CHỈ ĐANG LÀM 1 VIỆC.

### 3.2. Parallelism (Song Song) LÀ GÌ?
Parallelism là **SỰ THỰC THI (Execution)**. Nó là việc Có Nhạc Trưởng điều phối Nhiều Công Nhân làm Nhiều Việc trên Nhiều Lõi CPU *Cùng Một Giây Vật Lý*.
Ví dụ: 2 Người. Một người Thái Rau, 1 người Nấu Cơm. Chạy Cùng Lúc. Yêu cầu bắt buộc: Máy tính phải có TỪ 2 LÕI CPU TRỞ LÊN. 

> [!IMPORTANT]
> **Chân Lý:** Bạn có thể Viết 1 Chương Trình Concurrency Cực Kì Đỉnh Cao, nhưng nếu chạy trên 1 CPU Lõi Đơn (Single-core), nó sẽ KHÔNG BAO GIỜ Parallel (Song Song). Nó chỉ Time Slicing. Tuy nhiên, nếu bạn mang phần mềm đó sang CPU Đa Lõi, nó sẽ tự động Bùng Nổ Thành Parallelism. 

---

## 4. Internal Mechanism & Motivations (Động Lực Đa Luồng)

Tại sao lại phải code Đa Luồng cho khổ, trong khi Code Đơn Luồng (Single-Thread) chạy từ trên xuống dưới dễ Debug ngàn lần?

### Động Lực 1: Tận dụng Phần Cứng (Utilization)
Ngày nay, CPU Server đều 32 Cores, 64 Cores. Nếu bạn viết code Đơn Luồng. Ứng dụng của bạn chỉ chạy chết còng lưng trên 1 Core số 0. Còn 63 Cores còn lại ngồi Nhịp Đùi Uống Trà. Phí phạm tài nguyên hàng nghìn Đô-la.

### Động Lực 2: Tốc Độ Phản Hồi (Responsiveness)
Tưởng tượng Giao diện UI Đơn Luồng. Khi bạn bấm nút "Tải File 5GB", nguyên cái Cửa Sổ Phần Mềm Sẽ Bị Đơ Băng Cứng Ngắc (Freeze) cho đến khi Tải Xong, bạn không thể bấm nút Cancel. 
Với Multithreading, 1 Luồng (Background Thread) đi tải File, 1 Luồng (UI Thread) vẫn Lắng Nghe Chuột Bàn Phím Của Bạn. Mượt mà.

### Động Lực 3: I/O Asynchronous (Giảm Chờ Đợi Ổ Cứng/Mạng)
CPU Xử lý phép tính mất 1 Nano giây. Đọc 1 File Cấp Data Từ Ổ Cứng mất 10,000,000 Nano giây. Nếu luồng hiện tại cứ chôn chân đứng chờ Ổ cứng xoay đĩa, CPU sẽ bị Lãng Phí (Idle). Với Concurrency, OS sẽ cho Luồng đó Đi Ngủ (Blocked), và Kéo 1 Luồng Khác Lên CPU Để Chạy Tạm. Lợi ích tối đa hóa.

---

## 5. The Dark Side of Concurrency (Những Bóng Ma Đa Luồng)

Cánh cổng Concurrency luôn chào đón bằng 3 con quái vật đáng sợ nhất ngành Khoa Học Máy Tính.

### Quái vật 1: Tranh Chấp Dữ Liệu (Race Condition)
Xảy ra khi 2 Luồng CPU *Cùng Đọc Khối Data, Cùng Xử Lý, Và Cùng Ghi Đè Trở Lại* theo một Lịch Trình Thời Gian Xui Xẻo Không Kiểm Soát.
Ví dụ: Biến Tài Khoản `Balance = 100`.
- Luồng A (Rút 10) ➔ Đọc 100 ➔ Tính Còn 90.
- Luồng B (Rút 20) ➔ Đọc 100 (Vì A chưa kịp lưu 90) ➔ Tính Còn 80.
- Luồng A Ghi Đè 90.
- Luồng B Ghi Đè 80.
👉 Kết quả thực tế Tài khoản còn 80. Lẽ ra phải còn 70! Ngân hàng phá sản vì mất 10 đồng.

### Quái vật 2: Khóa Chết (Deadlock)
Sự Cứng Đầu Chết Người. 
Luồng A đang ôm Chìa Khóa Dao, và Đứng Đợi Luồng B Nhả Chìa Khóa Thớt.
Luồng B đang ôm Chìa Khóa Thớt, và Đứng Đợi Luồng A Nhả Chìa Khóa Dao.
Kết Quả: Hai thằng nhìn nhau tới lúc Cúp Điện Vũ Trụ. Hệ thống Server Treo Toàn Tập, RAM Không Lên, CPU 0%, nhưng Đơ Đứng Đứng Không Trả Lời.

### Quái vật 3: Mù Thông Tin (Memory Consistency / Visibility)
Bộ não CPU chạy quá nhanh nên nó có 1 Vùng Nhớ Đệm (L1/L2 Cache) cho Từng Lõi.
Luồng A Chạy Ở Lõi 1, Sửa `isStop = true` trong Cache Lõi 1 của nó. Nó Lười chưa đẩy xuống RAM Gốc.
Luồng B Chạy Ở Lõi 2, Cứ Nhòm Xuống RAM Gốc, Thấy `isStop` Vẫn Bằng False! 
Luồng B Chạy Vòng Lặp Vô Tận Cả Đời! (Dù Luồng A Đã Ra Lệnh Dừng Bằng Mã Trái Tim Của Nó).

---

## 6. Memory Analysis & Hardware (Bộ Nhớ và Phần Cứng)
**Đa Luồng Không Có Miễn Phí! (Not Free!)**
Mỗi khi bạn gọi Lệnh `new Thread()`. Hệ điều hành Cắn Ngay Lập Tức **1MB RAM** chỉ để Tạo Khung Ngăn Xếp (Thread Stack) chứa các Hàm Sắp Gọi Của Luồng Đó.
Nếu bạn Sinh Ra 1000 Luồng ➔ Cắn Ngay 1GB RAM Chỉ Cho Việc Chuẩn Bị Khung Nhớ (Chưa hề lưu Dữ Liệu Mảng/Code).
Nếu 1000 Luồng Này Đánh Nhau Tranh Cướp 1 Cái CPU Core. CPU Phải Phân Thân: 1000 Lần Báo Cáo Chuyển Đổi Bối Cảnh (Context Switch). Tốn Hàng Tỷ Chu Kỳ Xử Lý Phí Phạm (CPU Thrashing). Máy Chậm Rì Hoặc Chết Cứng OOM.

---

## 7. Performance Analysis (Phân Tích Hiệu Năng)
Định luật Amdahl (Amdahl's Law) vĩ đại tuyên bố: 
*"Việc thêm CPU Cores Không Thể Làm Ứng Dụng Nhanh Lên Vô Hạn. Tốc Độ Tối Đa Bị Bóp Nghẹt Bởi Phần Trăm Code Phải Chạy Tuần Tự (Nút Thắt Cổ Chai Lock)."*

| Kịch Bản | Đơn Luồng (Single) | Đa Luồng (Multi) | Giải Thích Đánh Đổi (Trade-off) |
|----------|--------------------|------------------|---------------------------------|
| Tính Toán Thuần Túy (Quét Mảng Tỷ Số) | 10 Giây | 2.5 Giây (Trên 4 Cores) | **Cực Đỉnh**. Data không chung đụng, Chia để Trị Tuyệt Vời. |
| Ghi Log File Chung Nhau | 2 Giây | 10 Giây | **Cực Tồi Tệ**. Bọn Đa Luồng Đè Nhau Đợi Xin Khóa Ghi Ổ Cứng, Tốn Chi Phí Switch Cổ Chai. |
| Quản Lý Database Rút Tiền | O(1) An Toàn | O(N) Nguy Hiểm Bùng Bug | Mất Thêm 30% CPU Chỉ Để Chạy Trọng Tài Khóa (Locks/Mutex). |

---

## 8. Best Practices (Quy Tắc Vàng)

1. **Khuyên Dùng:** Nếu Vấn Đề Có Thể Giải Quyết Tuyến Tính Bằng 1 Luồng Trong Thời Gian Chấp Nhận Được ➔ **HÃY CODE ĐƠN LUỒNG**. Nó An Toàn Và Không Có Bug! Đừng đem Dao Mổ Trâu Đi Giết Gà.
2. **Khuyên Dùng:** Hạn Chế Chia Sẻ Trạng Thái (Shared Mutable State). Đây Là Chân Lý Của Đa Luồng. Cố gắng thiết kế Bọn Luồng Chạy Hoàn Toàn Cách Ly (Stateless hoặc Immutable Objects). Ai Cầm Đồ Của Người Nấy Làm, Cuối Cùng Gom Lại Bằng Hàm Map-Reduce.
3. **Cấm:** TUYỆT ĐỐI CẤM Tạo `new Thread()` Vô Hạn Theo Số Lượng Người Dùng Mạng. Phải Bắt Buộc Sử Dụng **Bể Luồng (Thread Pool)** Chặn Trần Bơm Luồng Để Tránh Tràn RAM.

---

## 9. Interview Questions

**1. [Deep] Phân biệt rạch ròi Concurrency và Parallelism. Hãy Lấy 1 Ví dụ Đời Sống Không Lập Trình?**
- **Mục đích của câu hỏi:** Nắm bắt tư duy kiến trúc.
- **Giải thích / Trả lời:** Concurrency (Đồng Thời) là Khả Năng Giải Quyết (Deal with) nhiều việc cùng lúc. Parallelism (Song Song) là Khả Năng Làm Thực Tế (Do) nhiều việc cùng lúc.
Ví dụ Đời Thường: Một Nhân viên Lễ Tân Đứng Quầy Khách Sạn. Đang check-in cho Khách A. Có Chuông Điện Thoại Của Khách B Ré. Lễ Tân Xin Lỗi Khách A 3 Giây, Cầm Máy Trả Lời Khách B "Chờ em 1 Phút", Rồi Cúp Máy Đảo Về Làm Tiếp Cho Khách A. Đó là Concurrency (Nhiều việc Cắt Nhau Nhịp Nhàng Chứ Không Bỏ Quên). Mặc Dù Lễ Tân Chỉ Có 1 Bộ Não (1 Core).
Nếu Bổ Sung Thêm 1 Lễ Tân Nữa Mới Tuyển. 1 Người Check-in, 1 Người Nghe Điện. Cùng 1 Giây Cả 2 Việc Trôi Chảy. Đó Mới Là Parallelism!
- **Điểm cộng:** Nhấn mạnh rằng Parallelism bắt buộc Đòi Hỏi Phần Cứng Support (Nhiều Cores/Nhiều Máy). Còn Concurrency là Thuật Toán Kiến Trúc Có Thể Chạy Trên Bất Cứ Đâu Kể Cả Intel Pentium Đời Cổ.

**2. [System Design] Bạn quyết định Chuyển 1 Vòng Lặp Xử Lý Danh Sách 10.000 Hóa Đơn Sang Đa Luồng Bằng Tách Nó Làm 10 Luồng Bơm. Nhấn Run Cảm Thấy Tốc Độ Chậm Rì Thậm Chí Lâu Hơn Ngày Xưa. Lỗi Là Gì?**
- **Mục đích của câu hỏi:** Chi phí Đa Luồng (Context Switch Overhead).
- **Giải thích / Trả lời:** Đây Là Lỗi Sai "Đánh Đổi Nhỏ Nhặt" (Oversubscription & Overhead). Phải Phân Tích: Việc Xử Lý 1 Hóa Đơn Trọng Tải Nặng Hay Nhẹ? Nếu Phép Tính Vòng Lặp Quá Nhỏ Bé (Chỉ Là Cắt Chuỗi Hoặc Tính Tổng). Thì Việc CPU Bỏ Hàng Tỷ Tỷ Xung Nhịp Chỉ Để Điều Động Lính Khởi Tạo 10 Cái Khung Nhớ Luồng, Rút Khóa Xung Đột Đồng Bộ Sẽ LỚN HƠN Gấp 100 Lần Số Thời Gian Dùng Để Xử Lý Phép Tính Đó! Hậu Quả: Hệ Thống Dành Mất 90% Tài Nguyên Vào Quản Lý Điều Dưỡng (Thread Overhead) Và 10% Vào Làm Việc. Không Phải Cứ Phóng Đa Luồng Là Nhanh Hơn. 

**3. [Basic] Khi bạn thiết kế chương trình đa luồng, làm sao giải quyết Con Quái Vật Thứ 1: Race Condition (Tranh Chấp Kẻ Đè Nhau)?**
- **Mục đích của câu hỏi:** Kiến Thức Cơ Bản Về Synchronization.
- **Giải thích / Trả lời:** Sử dụng Từ Khóa `synchronized` Hoặc Các Ổ Khóa `ReentrantLock` Dể Khoanh Vùng Hàm Rút Tiền Thành 1 Khu Vực Cấm (Critical Section). Chỉ Cho Phép Lần Lượt Từng Luồng Đi Vào. Các Luồng Khác Bắt Buộc Bị Xếp Hàng Ngủ Chờ Bên Ngoài Cho Đến Khi Khóa Mở Nhả. 

**4. [Deep] Bạn Code: `volatile boolean isDone = false;` để chống Lỗi Nhìn Mù (Memory Consistency). Kể tên Cơ Chế Chặn Xui Xẻo Nào Của CPU Bị Vô Hiệu Hóa Bởi Lệnh Này?**
- **Mục đích của câu hỏi:** JMM (Java Memory Model) Cache Flush.
- **Giải thích / Trả lời:** CPU Cấp Lõi Có Thói Quen Cực Kì Ích Kỷ. Biến Nào Đang Xài, Nó Kéo Lên Trữ Lại Ở CPU L1 Cache. Không Màng Đồng Bộ Xuống RAM Để Tăng Tốc Độ Xử Lý O(1). Từ khóa `volatile` Vô Hiệu Hóa Lớp Cache L1 Của Cái Biến Đó Trực Trạng. Nó Ra Lệnh Cấm Cache. Bắt Buộc CPU Lõi 1 Mỗi Khi Ghi Phải Phụt Lệnh Ghi Xuyên Thẳng Xuống RAM (Main Memory Flush). Lõi 2 Đọc Bắt Buộc Rút Ống Từ RAM Lên Để Chắc Chắn Nhận Tin Tức Nóng Hổi Nhất! Tốn Tốc Độ Nhưng Cứu Mạng Sống Mù Tòa.

**5. [System Design] Có Chắc 1 Hệ Thống Không Có Lỗi Code Data Nào (Thread Safe 100%) Là 1 Hệ Thống An Toàn? Có Kẻ Thù Nào Rình Rập Khác Không?**
- **Mục đích của câu hỏi:** Deadlock & Starvation.
- **Giải thích / Trả lời:** Thread-Safe Không Hề Báo Đảm Ứng Dụng Hoạt Động! Code Cẩn Thận Gắn 1 Tỷ Cái Ổ Khóa Chồng Lên Nhau Dễ Cực Kì Dẫn Tới Chết Đứng Băng Hỏa (Deadlock) Như Ví Dụ Dao Và Thớt! Hệ Thống Cứng Ngắc Không Lỗi Mà Không Trả Dữ Liệu! Hoặc Nặng Nề Hơn, Hiện Tượng Chết Đói (Starvation) Một Luồng Phụ Chậm Chạp Trọng Tải Thấp Bị Đám Luồng Cao Bự Liên Tục Chen Hàng Tranh Mất Khóa Trong 10 Ngày Không Được Phát Hàm Chạy Mất Mạng!

## 10. Exercises

- **Basic:** Tạo Biến `int counter = 0;`. Viết 2 Thread. Mỗi Thread gọi Lệnh `counter++` Vòng Lặp 10,000 Lần Chạy Song Song Cùng Lúc (Start Cùng Giây). Ép Khối Try Catch Ngủ `Thread.sleep` Chờ Khớp. In `counter` Ra Màn Hình Phỏng Đoán Cảm Nhận Số In Không Bao Giờ Tròn 20,000 Và Hao Hụt Nhảy Múa Ngẫu Nhiên Điên Dại Để Nếm Trải Đau Thương Đầu Đời Multithread.
- **Implementation:** Tham Khảo Thêm Về Bể Phóng Thread Dùng Chặn Trần Rác OOM Server Trong Chuỗi Tiếp Theo Của Khóa Học Này. 

## 11. References & Cross References
- **See Also:** [164-Process-vs-Thread.md](164-Process-vs-Thread.md), [206-Race-Condition.md](206-Race-Condition.md).
- **Prerequisites:** Architecture CPU, Memory OS Context.
- **Official Documentation:** [Java Concurrency Tutorial (Oracle)](https://docs.oracle.com/javase/tutorial/essential/concurrency/).
