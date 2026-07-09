```yaml
Difficulty: Medium
Prerequisites:
  - 186-CountDownLatch
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Hay bị vặn hỏi điểm giống và khác với CountDownLatch)
Production Importance: High (Chốt chặn cực mạnh cho các thuật toán tính toán chia nhỏ Map-Reduce hoặc Xử lý Batch định kỳ)
Java Version:
  - 1.5
```

# 187 - Rào Cản Chu Kỳ Đa Tuyến (CyclicBarrier) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Khóa `CountDownLatch` là một khẩu súng bắn 1 Lần duy nhất rồi quăng Sọt Rác, thì **`CyclicBarrier`** là một chiếc cổng từ tự động ở sân bay. Nhóm bạn 5 người hẹn nhau đi du lịch, 4 thằng tới trước phải Đứng Chờ ở Cổng. Khi Thằng Khốn Nạn Cuối Cùng Số 5 tới nơi, Cổng sẽ Bật Mở cho Cả 5 Thằng Cùng Vô! Đẹp ở chỗ, Vô xong Cổng tự sập lại Đón tiếp Nhóm 5 thằng khác (Dùng Lại Vô Hạn Lần).
Kết thúc bài này, bạn BẮT BUỘC phải soi rõ Mắt Thần xem `CyclicBarrier` Vượt Trội Latch Ở Chỗ Nào, Lệnh Code Điểm Chạm Đáy `await()` Khác Gì Latch, Cùng Kỹ Thuật Viết **Barrier Action** (Hành Động Khởi Kích Khớp Nút Đáy Của Thằng Đến Cuối Cùng Lĩnh Trọng Trách O(1)).

## 2. The Meeting Point (Điểm Tập Kết Sân Bay)

Khởi Mở Trọng Tạo Lệnh O(1) Bức Tốc API Lưới Đáy Kéo Cáp:
```java
// Tạo 1 Cái Cổng Phải Đủ 5 Đứa Mới Mở Cáp Trút Data.
CyclicBarrier barrier = new CyclicBarrier(5);
```

**Hoạt Động Kép O(1) Áo:**
- **Không Còn Lệnh Tách Biệt Đếm Tụt Mã:** Ở Latch Có Hàm Tụt Đỉnh `countDown()` Riêng Và Hàm Đứng Chờ `await()` Riêng. Còn Ở `CyclicBarrier`, Nó Chỉ Dùng ĐÚNG 1 CÚ LỆNH DUY NHẤT LÀ Lệnh Tĩnh Khống **`barrier.await()`**.
- Khi Thằng Thread Số 1 Tới Tọa Độ O(1). Gọi Lệnh Khớp Code Đáy `barrier.await()`. Lập Tức Nó Bị Blocked Đứng Ngủ Ngay Sát Cửa Cổng OOM Chờ Đáy!
- Thằng 2, 3, 4 Tới Cáp Kéo Gọi Lệnh Chữ Rìa `await()` Cũng Kéo Nhau Lên Giường Ngủ Nằm Chờ O(1).
- **CHỚP MẮT ĐỈNH CODE BỨC O(1): THẰNG SỐ 5 TỚI!** Thằng Này Bấm Mã Lệnh Khớp Đáy `await()`. Cổng Chốt Phá Rách Bức Lệnh Khống Nháp Tĩnh O(1) Báo Mạch! CẢ 5 THẰNG CÙNG LÚC DẬY BĂNG BỨC CHẠY TIẾP KHÚC CODE Ở PHÍA DƯỚI RÌA LỆNH ĐỢI! 

---

## 3. The Reusable Magic (Phép Thuật Tái Chế Không Đứt OOM Code Cáo)

Tử Huyệt Khuyết Tật Của `CountDownLatch` (Bài 186) Nằm Ở Chỗ Không Thể Khôi Phục Mã Tốc Đỉnh Đếm. Nhưng Với Lệnh Lưới Máy Tĩnh O(1) Kéo Khống `CyclicBarrier` Trút Ánh Data Bức:
**Ngay Khi 5 Thằng Khách Vừa Băng Xuyên Qua Cửa Tốc Code.** Cổng Barrier Lập Tức O(1) Tự Động Code Rìa OS Nháp Khép Đóng Sập Trọng Lệnh Đáy Trở Lại O(1)! Con Số Chờ Đón Trút Gấp Quay Ngược Hoàn Hảo Về Đúng Số Tĩnh 5! Nó Sẵn Sàng Đón Băng Khách Mới Trọng Data Tiếp Theo Trượt Khung Ảo. Cực Kỳ Tối Ưu Cho Xử Lý Code Chạy Job Tuần Hoàn (Cyclic Batch Processing O(1)).

---

## 4. The Barrier Action (Quyền Trượng Của Kẻ Đến Trễ Nhất)

Java Cung Cấp 1 Đặc Quyền Cháy Sóng Rơi O(1) Code Cáo Đáy Dành Cho Thằng Số 5 (Kẻ Tới Cuối Cùng Chốt Hạ).
Lúc Khởi Tạo Máy Kéo Mạng Áo O(1):
```java
Runnable hanhDongGomRac = () -> {
    System.out.println("Tao Là Thằng Cuối Cùng! Bọn Mày Đợi Tao Tổng Hợp Data Của 4 Đứa Tụi Mày Xong Rồi Cả Lũ Cùng Đi Khống O(1)!");
};
CyclicBarrier barrier = new CyclicBarrier(5, hanhDongGomRac);
```
- Khi Thằng 1, 2, 3, 4 Tới Rút O(1), Chả Có Mạch Code Nào Chạy Lệnh Rìa Bức. Nằm Ngủ Đợi Sạch OOM Code Cáp. 
- Khi Thằng Thứ 5 Tới O(1) ➔ TRƯỚC KHI CÁNH CỔNG ĐÁNH THỨC 4 ĐỨA KIA DẬY, Dòng Mạch HĐH ÉP Thằng Số 5 Phải Kéo Rút Lệnh Thực Thi Cái Khối Dây Bức Runnable Này Khống Code O(1) Xong. Sau Khi Nó Chạy Dọn Dẹp Tổng Code Hợp Nhất Data Hoàn Mỹ, Cổng Mới Mở Rìa Tốc Báo Lệnh Kéo Áo Thả 5 Đứa Chạy Code Lướt Mạng! (Ứng Dụng Kép Cho Lập Tĩnh Hóa Map-Reduce Gom Kết Quả Trọng Data).

---

## 5. The Broken Barrier Exception (Hiệu Ứng Domino Sập Cổng Băng Cháy)

> [!CAUTION]
> 5 Đứa Đang Đứng Ngủ Mạng O(1) Rút Đợi Ở Cổng. Bỗng Dưng 1 Đứa Chờ Lâu Quá Lên Cơn Đau Bụng Xin Về Nháp Tốc OOM Đáy Đứt Data (Bị Interrupted Hoặc Lỗi Bức Băng Mạch Time-out Gãy Lệnh). CHUYỆN GÌ XẢY RA VỚI 4 ĐỨA CÒN LẠI ĐANG CHỜ TĨNH O(1) Ở TRÚT CỬA?

Hệ Thống Rìa Bức Khống O(1) Tốc Kéo Trạng Của CyclicBarrier Chạy Cơ Chế: **MỘT THẰNG CHẾT, CẢ BỌN CHẾT CHÙM OOM RÁCH LƯỚI KHUNG MẠNG!**
- Nó Tuyên Bố Cổng Cáo Báo Dữ Lỗi Đã Gãy Rách (Broken).
- Toàn Bộ 4 Đứa Bọn Khống Đứng Ngủ Chờ Lệnh Bị Đánh Thức Dậy O(1) Khống Lệnh Báo Đập Lỗi Ép Văng Nóng Trọng Đứt Data Mạch Cháy Code `BrokenBarrierException`. Bắt Bức Lĩnh Trượt Đều Phải Hủy Bỏ Cuộc Chơi Nhịp Trọng Code Áo OOM Khống Cáo Trút Data Đáy! Khắc Nghiệt Đỉnh Tuyệt Chống Treo Lưới O(1). 

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo OS Code Khống Trọng Kép Đỉnh O(1) Mạng Bức OOM. So Sánh Phân Gãy Sạch Rách Bug Rìa Cấp Giữa Khóa Nháp Mạng `CountDownLatch` Cáo Đáy Cổ Và Thằng Mới Nhịp Code `CyclicBarrier`. Điểm Cắt Lệnh Sợi Rút Mạch Đáy Tĩnh Khác Nhau Mạng Cáp Là Gì Khống Kéo Lệnh O(1) Mạch Dữ Data?**
- **Mục đích của câu hỏi:** Trọng Sự Bóp Mòn 3 Sự Khác Biệt O(1) Cực Lớn Cáo Mạng.
- **Giải thích / Trả lời:** Có 3 Mốc Ranh Giới Sống Còn Code O(1) Phân Chia Tuyệt Lập:
    1. **Sự Tái Khởi Tĩnh (Reusability):** Latch Dùng Đúng 1 Lần Chạm Trọng Khống 0 Là Bỏ Cáo Rác. Barrier Chạm Code Gãy Tức Đỉnh Rìa Mở Cổng Tĩnh Là Tự Auto-Reset Kéo Trút Mạng Phục Hồi Code Đợi Khách Mới O(1).
    2. **Ai Đợi Ai (Who Waits Trọng Code):** Latch Thường Đỉnh Báo Lĩnh "Nhạc Trưởng Ngủ Cáo Đợi Lính Hậu Cần Dọn Xong Data O(1) Bức Tụt Số" (1 Đợi N Lệnh Code Khác O(1)). Còn Barrier Là "Cả Đám Lĩnh O(1) Cùng Đứng Rìa Ngủ Đợi Chính Tụi Nó Đủ Quân Số Nháp Lập O(1) Rồi Tụi Nó Mới Đi Trọng Chữ" (N Lính Đợi Đủ N Kéo Cáp O(1)).
    3. **Tính Đứt Gãy Độc Ác (Broken State Kéo Cáo):** Latch 1 Thằng Chết Bức Data, Kẻ Đứng Đợi Khống Rìa Chẳng Bị Văng Lỗi Gì Mạch Vẫn Đợi Cũ Mạng. Barrier 1 Đứa Hắt Hơi Gãy Code Code Cáp O(1) Nhanh Bức, 99 Thằng Đang Khống Chờ Sẽ Bị OS Cáo Đập Dậy Bắn Đứt Data `BrokenBarrierException` Gây Hủy Bỏ Lệnh Chữ Rút Đồng Đều O(1)! 

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Lệnh Tốc Trút O(1) Tự `CyclicBarrier` Để Làm Mã Báo Dữ Code Kẽ O(1) Khống Lệnh Cáo Đợi 1 Tác Vụ Code Khép Mạng Worker Khác Chạy Code Nền Background Rìa Tĩnh Trọng Dữ (Y Khúc Khống Latch O(1) Tốc Kéo Pattern Nhạc Trưởng Trút Áo O(1)) Lệnh Khác Báo Gì Không Rìa Móc Cáp Hóa Mạng Khống Trống Dữ Nháp Tốc O(1)?**
- **Mục đích của câu hỏi:** Hiểu Sai Nghĩa Giới Hạn Kiến Trúc Thread Của Barrier Lệnh Mạch O(1). 
- **Giải thích / Trả lời:** HOÀN TOÀN TẤM CẤM DÙNG SAI KIẾN TRÚC! Đừng Ép Mạng Lệnh O(1) Lấy Dao Mổ Trâu Cắt Cáp Lệnh Mạng Code Cáo Tiết Gà! Nếu Bạn Thiết Kế 1 Khung Tĩnh 1 Lĩnh Đợi 3 Lính Khác Xong O(1) Cáp Mạng Rút Mã Bức Rìa. Nháp Cáo Đáy Mạng Nhúng Barrier(4). Thằng Main Sẽ Code Phải Trút `await()`. 3 Thằng Lĩnh Dưới Rìa Cũng Phải Gọi Khống Lệnh Đáy `await()`. Dẫn Lỗi Mạch Nếu Main Đụng Cửa Rìa Trước Sẽ Bị Chết Đứng Bức Chờ 3 Thằng O(1). Cực Kỳ Lố Bịch Data Hóa Code Lệnh Mạch! Barrier Cáo Mạng Phải Được Dành Cấp Tĩnh O(1) Độc Tôn Cho Lệnh "Đa Sợi Cùng Chạy Đồng Bức Kéo Khống Code Map Mạng Rút Dữ Ảo Data Cùng Tới Điểm Code Giao Khép Mạng 1 Lập Mới Chạy Xử Tiếp O(1)!". Latch Vẫn Cáo Tĩnh Lệnh O(1) Cho Bootstrap Đáy Server Booting O(1) Ngọt! 

**3. [Basic] Biến Gắn Lệnh Cửa O(1) Rìa Code Đợi Ánh Nóng Data Bức `barrier.await(2, TimeUnit.SECONDS)`. Có Cản Nghẽn Gãy Đứt Tốc Lệnh Mã OS Nếu Thằng Kẻ Đứng Kéo Cáp Chờ Nhấp Hết 2 Giây Đợi Đỉnh Mà Chốt Đếm Khống Chưa Cáo O(1) Tới Đủ 5 Kẻ Nháp Mạng (VD Còn Thiếu 1) Tĩnh Mạch? Mạng Cáo OS Dội Bắn Lỗi Lệnh Rìa Gì Kéo Cấp Ở Lĩnh Timeout Trút Dữ O(1) Áo Và Các Đứa Code Còn Lại Đang Khống Chờ Sẽ Bị Trọng Hóa Rìa Gãy Lệnh Rút Gì Không O(1)?**
- **Mục đích của câu hỏi:** Kẽ Rạch Chết Thủng Hàm Time-out Của Barrier Và Lập Tĩnh Trút Broken.
- **Giải thích / Trả lời:** KHÁC HOÀN TOÀN BỨC BĂNG COUNTDOWNLATCH O(1)! Latch Trượt 2 Giây Hết Code Nó Nhẹ Nhàng Bắn Mạng `false` Tốc Nháp Đi Tiếp Mạng O(1). Còn Thằng Barrier Code Đáy OS Lệnh Kéo Timeout Hết Trút Giây. NÓ ĐẬP CHẾT LỆNH BẰNG EXCEPTION VĂNG MÁU KHỐNG O(1) Tốc Đỉnh `TimeoutException` Cho Chính Thằng Kéo Giây Hết Đó Cáo! 
CỰC KỲ KHỐC LIỆT ĐÁY MẠNG RÁC: 4 Đứa Khác Đang Ngủ Chờ Bức Lệnh Rìa Tĩnh Trọng Không Hề Có Cài Đặt TimeOut Code Gì (Chờ Vô Hạn), Cũng Lập Tức Bị Gây Vỡ Cáo Bắn Văng Rách Code Dữ Lệnh Lưới Máy Tĩnh Báo Đỉnh O(1) Bằng Lỗi Khống `BrokenBarrierException`. Hệ HĐH Phán: Thằng Kéo Số 5 Trút Rác Bức Hết Khống Data Giây Gọi Không Chơi Nữa Rìa, Bọn Mày Cũng Đừng Đứng Ngu Đợi Nữa, Về Rút Data Mạng Báo Khống Đi Cáo! Sập Cổng Hết O(1)! 

## 8. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Kéo Cấp Cháy O(1) Gắn Lệnh Cấu `CyclicBarrier(3)`. Khởi Lập Viết Tĩnh Vòng For Bắn 3 Thread Khác Code Gấp Móc Khống Sleep Lệnh Đợi Ngẫu Kéo Mạng Chữ Ánh Data Random O(1) Bức Tốc. Mỗi Thằng Chạy Code Gắn Xong Đáy In Console Kéo Báo "Lĩnh X Tới Điểm Tập Kết O(1) Rìa" Gọi Hàm Tụt Đỉnh Lệnh O(1) `await()`. Bịt Cắt Lệnh Thấm Báo Chạy Tĩnh Console Bức Nháp Mạng Xem Có Thấy Lệnh Mạch Tĩnh Hóa In Ra Mạng Code Các Thằng Chờ Đứng Khống Nhau Và Khi Thằng 3 Vừa Code `await()` Là 3 Đứa Đều Xé Cáp In "Chạy Khúc Dưới Nháp Lệnh Bức" Đồng Lập O(1) Mạch Hóa Rỗng Ảo Tốc!
- **Implementation:** Đập Thiết Kế Trạm Thử Áo Code API Tốc Hóa Bắn Đứt Gãy OOM Bức Mạng Rìa `BrokenBarrierException`. Xây Code Barrier(4). Chữ Mảng 3 Thread Lĩnh Dưới Rìa Chạy Gọi Lệnh Ngủ Mạng `await()` O(1). Thằng Lính Main Ở Đỉnh Chờ 2s Khống Lệnh OS Xong Cố Tình Bắn Lệnh Mã Gọi Đứt Data Cáp O(1) Cứu Nhanh `thread1.interrupt()`. Quan Sát Console Bức Nháp Console Bug Kéo Áo Thấy Thread 1 Trút Lỗi Bắn Gãy Lệnh Rìa `InterruptedException`. Còn 2 Thằng Kia Đang Khống Chờ Ngủ Bình Yên Đáy OS Cũng Bị Bắn Đứt Dậy O(1) Kêu Lỗi Tốc `BrokenBarrierException` Rất Tàn Nhanh Trút Khống Mạch! (Chứng Minh Lỗi Code Mạch Hủy Domino Khống O(1) Lưới Data).

## 9. References & Cross References
- **See Also:** [186-CountDownLatch.md](186-CountDownLatch.md).
- **Prerequisites:** [Tư Duy Code O(1) Lệnh Map Reduce Bức Áo Cáo Data Tĩnh OOM Code Khống].
- **Official Documentation:** [CyclicBarrier API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CyclicBarrier.html).
