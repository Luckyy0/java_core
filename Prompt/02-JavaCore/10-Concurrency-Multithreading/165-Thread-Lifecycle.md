```yaml
Difficulty: Medium
Prerequisites:
  - 164-Process-vs-Thread
  - Java Thread Basics
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Extremely High (Câu hỏi kinh điển: Phân biệt Blocked và Waiting)
Production Importance: High (Dùng để đọc file Thread Dump lúc Server chết Cứng)
Java Version:
  - 1.5 (Chuẩn hóa Enum State)
```

# 165 - Vòng Đời Luồng (Thread Lifecycle) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu một chương trình Java bị Đơ (Treo), Lập trình viên Chuyên Nghiệp sẽ không rút điện khởi động lại máy. Họ sẽ xuất ra một File **Thread Dump** để Bắt Lỗi. Để đọc được cái File Chứa Hàng Ngàn Dòng Code Lạ Lùng Đó, bạn BẮT BUỘC phải am hiểu Từng Trạng Thái Sinh Tử của 1 Sợi Luồng.
Kết thúc bài này, bạn sẽ làm chủ 6 Trạng Thái của Vòng Đời Thread trong Java. Nắm rõ cách 1 Thread chuyển từ Ngủ Đông sang Đợi Khóa, và hiểu tại sao Hệ Điều Hành (OS) nhìn Nhịp Chạy Của Thread Hơi Khác với cách Máy Ảo (JVM) nhìn.

## 2. The 6 States of a Java Thread (Sáu Cảnh Giới Luân Hồi)

Kể từ JDK 1.5, Java định nghĩa cứng Cấu trúc Enum `Thread.State` chứa ĐÚNG 6 Trạng Thái Lõi. Bạn gọi lệnh `thread.getState()` sẽ bắt được 1 trong 6 cái tên này.

```java
public enum State {
    NEW,
    RUNNABLE,
    BLOCKED,
    WAITING,
    TIMED_WAITING,
    TERMINATED;
}
```

### 1. NEW (Phôi Thai)
- **Định nghĩa:** Thread vừa được tạo ra bằng Lệnh `Thread t = new Thread()`.
- **Tình trạng Thực Tế:** Nó Chỉ Là 1 Cục Object Nằm Trên Heap RAM Của Java. Nó CHƯA HỀ BÁO CÁO Cho Hệ Điều Hành Bơm Bất Cứ 1 Tác Vụ OS Thread nào bên dưới. Hoàn Toàn Chưa Chạy. 

### 2. RUNNABLE (Sẵn Sàng Huyết Chiến)
- **Định nghĩa:** Khi Bấm Nút `t.start()`.
- **Sự Khác Biệt Giữa OS và JVM:** HĐH OS Chia làm 2 cảnh giới: **READY** (Xếp Hàng Nhìn CPU, Thèm Chảy Nước Miếng Nhưng Chưa Được Vô) và **RUNNING** (Đang Ngồi Trên Ghế Lõi CPU Chạy Code). Nhưng Thằng JAVA Gom Chung Cả 2 Cái Này Vào 1 Cục Duy Nhất Tên Là `RUNNABLE`. 
- Tức là: Khi Java Báo Thread Bị "RUNNABLE", Không Có Nghĩa Là Nó Đang Chạy Code, Có Thể Nó Đang Chờ Hệ Điều Hành Cấp Cho Cái Ghế Trống. (Cực Kì Dễ Gây Hiểu Lầm Nhất).

### 3. BLOCKED (Bị Khóa Cổ)
- **Định nghĩa:** Muốn Chạy Tiếp Vào 1 Căn Phòng Nhưng Căn Phòng Đang Bị Luồng Khác Móc Khóa Khép Kín.
- **Nguyên Nhân Duy Nhất Trong Lịch Sử Java:** Bị Chặn Ở Cửa Từ Khóa Hạt Nhân **`synchronized`** (Monitor Lock).
- Lệnh: Cứ Luồng nào gặp Khối Lệnh `synchronized(obj)` mà Thằng Kế Bên Vẫn Đang Cầm Chìa Chưa Chịu Nhả, OS Cho Luồng Đó Rút Ráng Vào Trạng Thái Mù Mịt Đóng Đinh Đứng Ngoài Đợi Vĩnh Viễn Đến Khi Được Tháo Chốt.

### 4. WAITING (Ngủ Đông Vô Cực)
- **Định nghĩa:** Luồng Bị Trúng Lời Nguyền Tự Đóng Đinh Ngủ Đông. Chờ Được Hồi Sinh.
- **Nguyên Nhân:** Kêu Lệnh `Object.wait()`, `Thread.join()`, Hoặc `LockSupport.park()`.
- Lệnh này KHÔNG HỀ Đặt Ra Hẹn Báo Thức. Nó Ngủ Mãi Mãi Chờ Đợi Kẻ Khác Đến Đập Đánh Thức Dậy Bằng Lệnh Phục Sinh `Object.notify()`. Nếu Kẻ Kia Chết Giữa Chừng Không Kêu Dậy, Luồng Bị Kẹt Mãi Mãi Chết Hóa Thạch (Starvation/Deadlock).

### 5. TIMED_WAITING (Ngủ Cố Định Hẹn Giờ)
- **Định nghĩa:** Chị Em Sinh Đôi Với Lệnh Waiting. Nhưng Có Hẹn Đồng Hồ Báo Thức.
- **Nguyên Nhân:** Kêu Lệnh `Thread.sleep(1000)`, `Object.wait(1000)`, `Thread.join(1000)`.
- Khi Đồng Hồ Kêu Đủ 1 Giây. Luồng Đang Ngủ Sẽ Tự Bật Nắp Quan Tài Sống Dậy Để Xin Đi Vào Trở Lại Sân Khấu RUNNABLE Chạy Tiếp. Kể Cả Khi Đéo Có Ai `notify()`.

### 6. TERMINATED (Nấm Mồ Chôn Cất)
- **Định nghĩa:** Đã Chạy Tới Dấu Khép Sổ Code Rìa Dấu `}` Của Hàm Run. Hoặc Bị Ném Văng Khỏi Lồng Vứt Exception Chưa Fix Mà Trượt Thẳng Gẫy Luồng.
- Trạng Thái Tử Vong Kéo Dài 1 Lần Trọn Đời. Bấm Nút Trở Lại Hàm Lệnh Sẽ Bơm Trực Thẳng Văng Mặt Exception Cấm Mọi Trình Hoạt Động Cãi Bệnh Phục Cứu. Bắt Buộc Đẻ `new Thread` Mới Chứ Không Cứu Kẻ Đã Chết.

---

## 3. The State Machine Transition (Bản Đồ Đổi Hướng)

Luật Đổi Trạng Thái Tuân Thủ Nghiêm Ngặt Quy Chế Sau:
- Từ `NEW` ➔ Chỉ Mở 1 Cửa Sang `RUNNABLE` Bằng Nút `start()`.
- Từ Bọn Chờ Đợi (`WAITING`, `TIMED`, `BLOCKED`) Không Thể Bay Vút Xuyên Về Nấm Mồ `TERMINATED` (Ngoại trừ vướng Bug Gãy Interrupt Dội Thẳng Hàm Ra Lỗi). Phải Xuyên Bước Ngược Về Sảnh Giao Tranh `RUNNABLE`.
- Từ Sảnh Giao Tranh `RUNNABLE` Tới Cửa Chết `TERMINATED` Là Hướng Xuôi Vạn Kiếp. 

---

## 4. Internal Mechanism Rules (Bí Mật Bất Đẳng Cấu Trúc JVM vs OS)

Tại sao lại có Tình Trạng Một Lập Trình Viên Hú Hồn Báo Cáo Chữ Vàng Ếch Kêu Ộp: "Server Ếch Code Của Em Đóng Băng Mọi Tín Hiệu, CPU Bằng 0, Mà Bơm Chụp Thread Dump Thấy Toàn Ghi Chữ **`RUNNABLE`** Mới Chết Em!!!"

> [!WARNING]
> **Bẫy Nghẽn I/O Chết Ruồi:** Khi Java Thực Thi Bốc Dữ Liệu Socket Đọc File Qua Mạng, Mạng Bị Rớt Trầm Trọng Hoặc Ổ Đĩa Bị Đơ. Hệ Điều Hành OS Kernel Lập Tức Phán Luồng Đó Bị Trạng Thái Chờ Hóng `WAITING (Blocking I/O)`. 
NHƯNG KHỐN NẠN THAY! Máy Ảo JVM KHÔNG HỀ QUẢN LÝ Cái Sổ Tay Lệnh Đọc Của HĐH Cấp Sâu Cùng. Dẫn Tới Thằng JVM Chỉ Biết Báo Cáo Sổ Rằng "À Lệnh Tao Đưa Nó Xuống Tầng Dưới Rồi, Nó Chờ Run Lại Tí Đọc Nốt Là Xong Nhanh Mà. Cứ Ghi Cờ **RUNNABLE** Cho Ta". 
SỰ KHÁC BIỆT KHOẢNG TRẮNG DO MÙ SỨC NÀY GÂY CHO LẬP TRÌNH VIÊN CẢM GIÁC THREAD CHẠY THẾ THÔI CHỨ THỰC TẾ NÓ ĐỨNG KHÓC Ở PHẦN CỨNG Ổ MẠNG RÙA. (Đó Cũng Là Lí Do Chế Sinh Kẻ Thù Trị Mạng IO Chặn Thread - Khóa NIO Bóc Tách Luồng Phẳng Bật Lên Lũ Lượt Vị Cứu Tinh Sau Này Cho JVM 21 Loom Virtual Thread).

---

## 5. Performance Analysis (Chi Phí Đổi Trạng Thái)

Việc di chuyển Luồng từ Mâm Này Qua Mâm Khác tốn Phí Cực Kì Khủng:
- Khi Luồng Đang `RUNNABLE` Rớt Trượt Xuống Hồ Băng `BLOCKED` Hay `WAITING`: OS Bắt Buộc Đẩy Một Nhát Búa (Context Switch). Cất Code Vào Tủ RAM, Vứt Đống Bộ Nhớ Đệm Ra Khỏi L1 Cache. 
- Do Đó, 1000 Thread Mà Lướt Code Sốc Khóa Blocked Cùng Lúc Thì Phí Tổn Phân Luồng (Thrashing) Tiêu Tán Hàng Tỷ Bước Tính Toàn. Máy Tính Gầm Rú Quạt Tản Nhiệt Nhưng Phần Mềm Bò Bò Treo Hỏng Khung Hình.

---

## 6. Interview Questions

**1. [Deep] Trình Bày Bản Chất Vật Lý Của Trạng Thái Sự Khác Biệt Giữa Chữ Cảnh Giới `BLOCKED` Và `WAITING` Trực Diện Nhất Bằng Mã Ngôn Ngữ Nhớ!**
- **Mục đích của câu hỏi:** Trắc Nghiệm Máu Lửa Phân Luồng.
- **Giải thích / Trả lời:** Rất Trực Diện Rõ Ràng. 
- **`BLOCKED`:** Là Kẻ Bị Hắt Hủi Cấm Cửa Từ Đầu Hẻm. Luồng Gặp Từ Khóa Cổng Gác Đỏ Sắt `synchronized`. Nó Khóc Vô Ích Phải Ngồi Nằm Ngủ Đợi Thằng Bên Trong Quăng Chìa Khóa Ra Chốt Mở Khóa Đổi Dòng. Nó Không Hề Chủ Động.
- **`WAITING`:** Là Cảnh Giới Chán Đời Tự Đi Xin Giấy Phép Đưa Vào Quan Tài Bằng Hàm `wait()`. Nó Rất Tự Giác Tự Sát Khỏi Cục Nghẽn Hiện Tại Nhường Cầu Cho Người Khác Đi Vào Vòng Tay. Phải Đợi Kẻ Báo Mộng Gọi Lệnh Bật Thức `notify()` Nó Mới Chịu Hé Cửa Quay Đầu Xin Giấy Chờ.
- Hai Kẻ Một Đi Chủ Động Cấu Khớp Ống Nhòm Một Đi Bị Kẹt Lại Ngay Từ Bên Dưới Chân. 

**2. [System Design] Bạn Cầm Điện Thoại Khẩn Bấm Nút Mã Khởi Sinh Luồng Code Lần Nữa Cho Một Thằng Vừa Về Rìa Trạng Thái Tử Vong `TERMINATED`. Ví dụ `t1.start()` gọi Trùng Phím Lần 2 Cho Thread Trọn Đời Đã Xong! Máy Có Bắn Phóng Cháy Nổ Gì Không Lập Trình?**
- **Mục đích của câu hỏi:** Bẫy Vòng Luân Hồi Kép Cứng Ngắt Của JVM Lệnh.
- **Giải thích / Trả lời:** Văng Bùm Exceptions Nát Rách Mã Màn Hình Code `IllegalThreadStateException`. Thread Đã Qua Rìa Sóng Chết Đi Tuyệt Bích KHÔNG THỂ Bật Mã Sống Lại. Cấm Kỵ 1 Cái Đối Tượng Object Bấm Nút Gọi `start()` Dư Hơn 1 Lần Kể Cả Lúc Nó Vừa Vào Chờ Sảnh Sống Sẵn. Khung Chặn Máy Virtual Machine Không Cho Phép Một Thực Thể Bơm Hai Lần Xung Xích Nối Gắn RAM Kernel Tránh Tẩu Hỏa Bể Gãy Phá Trụ Code Bộ. 

**3. [Troubleshooting] 1 Coder Ép 2 Luồng B Bấm Hàm Đợi Lệnh Đồng Hồ Dội Quán Nước `t.join()`. Hãy Trình Bày Tại Sao Hắn Gọi B Lệnh Join Thì Luồng A Khách Lại Phải Chết Tắc Vào Bụng Chờ `WAITING` Hứng Nước Đi Chờ Chứ Không Phải A Chạy Lệnh B Nhảy Sổ Lên Chạy Bất Khóc?**
- **Mục đích của câu hỏi:** Lõi Nghịch Lý Join Mã Lệnh.
- **Giải thích / Trả lời:** Chữ Này Lệnh Gọi Lừa Dối Vĩ Đại Nhất. Gọi Lệnh `threadB.join()` Nằm Đáy Vùng Luồng Chạy Thread A (Ví Dụ Hàm Lõi Main Đứng Hét Lệnh). Nó Không Phải Ra Cáo Thị Cho Thread B Phải Lùi Hàng Xin Gia Nhập Xong Hẳn! MÀ BẮT BUỘC RA CÁO TỘI Lệnh Chết Đứng Ép CHÍNH LUỒNG MÀ ĐANG QUẤT Gọi Câu Lệnh Ấy (Thằng Main Bị Tắt Nhấp Vô Chờ `WAITING` Luôn Lập Tức). Vứt Chờ Thằng Thread B Hoàn Tất Đạt Đủ Rìa `TERMINATED` Mới Thả Xích Khóa Thằng Main Luồng Mẹ Cho Chạy Khúc Đuôi. Khóc Cười Nghịch Lý Ẩn Hình Thread Code Chờ Ngược Kẽ Hở.

**4. [Basic] Hàm Nào Bạn Viết Móc Trực Diện Bất Chợt Mượn Để Buộc Xoáy Mắt Xin Trạng Thái Thread Code Có Hạt Đang Nằm Ở Bảng Rút Enum `RUNNABLE`?**
- **Mục đích của câu hỏi:** Xem trạng thái.
- **Giải thích / Trả lời:** `Thread.currentThread().getState()`. Hàm Tĩnh Lôi Bụng Chính Hắn Chạy Xác Lập Dấu Vết Hoặc Chọt Thằng Trỏ Ngoại Lôi Hỏi Rà Tên Báo Danh Hàm Trả Về Khung.

## 7. Exercises

- **Basic:** Tạo Mới Bốc Đỉnh Chóp Tạo Code Lặp Xung Khởi Trúc State Kế Lùi Enum Bằng Main Chấm `t.getState()`. In Rõ Hàng "Cầm Ra NEW". Sau Gọi Bơm Khớp `t.start()` Cắn Lỗ Thả 1000 Chờ Sleep. Ở Mẹ Main Dọc Dòng Cắm Ngay Lệnh In Ra Nữa Sẽ Thấy Sáng Rực Chữ Hóa `TIMED_WAITING`. Kẹp Vứt Đứt Kết Kết Hạn `t.join()` Xuống Dòng Main In In Chữ Xưng Nhất Hóa Đất Trả Tên `TERMINATED`. 
- **Implementation:** Chọc Kẹt Lỗ Chờ Nổ Máy Dùng Ngang Hàm Đồng Bộ Tĩnh Lock Lệnh Sleep Kéo Bỏ 2 Thằng Chạy Tranh Khung Sống Báo Nhau. Chắc Chắn In Thấy Dấu Tên Kẻ Sau Mang Biển Vàng `BLOCKED` Móc Rác Xin Mạng.

## 8. References & Cross References
- **See Also:** [166-Creating-Threads.md](166-Creating-Threads.md), [167-Runnable.md](167-Runnable.md).
- **Prerequisites:** [163-Concurrency-Introduction.md](163-Concurrency-Introduction.md).
- **Official Documentation:** [Thread.State Enum (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.State.html).
