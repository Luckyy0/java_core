```yaml
Difficulty: Extreme
Prerequisites:
  - 190-Atomic-Classes
  - Kiến trúc Hash Map / Phân mảng dữ liệu (Striping)
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi kinh điển: Làm sao tối ưu biến đếm ở hệ thống 1 triệu request/giây?)
Production Importance: Extremely High (Vũ khí tối thượng cho Metric Counters / Lượt View Hệ Thống Lớn)
Java Version:
  - 1.8
```

# 191 - Phân Mảng Đếm Tốc Độ Trọng O(1) (LongAdder) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn vừa học `AtomicLong` ở bài 190 và nghĩ nó là Vô Địch Tốc Độ? NHẦM TO! Khi bạn triển khai hệ thống đếm lượt View Video Youtube với hàng Triệu Request ập tới CÙNG LÚC vào CÙNG MỘT Biến số. Hệ thống sẽ bốc khói đen OOM ngay lập tức vì 1 căn bệnh ác tính của Atomics: **Vòng Lặp Chết Tranh Khóa CAS (CAS Spin-Lock Contention)**.
Từ Java 8, siêu phẩm **`LongAdder`** xuất thế, mang theo triết lý "Chia Để Trị" Cực Đỉnh: Tách 1 Biến Đếm Ra Thành 1 Mảng Đếm. Bài này bắt buộc bạn phải phá vỡ lối mòn tư duy đếm cộng dồn truyền thống, chiêm ngưỡng kiến trúc lõi **Striped64**, đánh giá Trải Phí Memory (Cost of Memory) Đổi Lấy Tốc Độ Tuyệt Mật Xé Băng Mạng!

## 2. The Bottleneck of AtomicLong (Sự Chết Chìm Của Kẻ Khổng Lồ Độc Tôn)

Ở `AtomicLong`, Cơ chế cộng Dữ Liệu Lên Đỉnh Mạng O(1) Là: **Compare-And-Swap (CAS)**.
- 10 Thằng Lính Thread Cùng Lúc Muốn Cộng 1 Vào Biến Count Đang Là 0.
- Nó Cầm Cục Data O(1) Lên: Ai Cộng Xong Trước Báo Đáy Mạng Là Đứa Thắng (Ghi Thành 1). 
- 9 ĐỨA CÒN LẠI THẤT BẠI TRONG TÍCH TẮC ĐÓ! Chúng Phải Làm Gì? NÓ ÉP LÀM LẠI TỪ ĐẦU (Quay Lại Bụng Vòng Lặp While Spin-Lock Đọc Số Mới 1 Cáo Lệnh O(1) Đỉnh, Cố Cộng Lên 2, Bắn OS Trút Tĩnh Lệnh).
- Khốc Liệt: Chỉ Có 1 Thằng Thắng Lệnh, Hàng Triệu Thằng Rớt! CPU Bị Đốt Cáo O(1) 100% Khống Lập Code Kéo Mạng Chỉ Để Bắn Lại Lệnh Cộng Phế Phẩm Bức Tốc O(1)! (Heavy Contention Throttling).

---

## 3. The `LongAdder` Revolution (Triết Lý Phân Mảnh Rác Đáy Striping)

Doug Lea Tạo Bức Mã Lệnh Code Đáy `LongAdder` Bằng Phép Lệnh O(1) Điên Rồ: 
**"NẾU 1 TRIỆU THẰNG TRANH NHAU 1 CÁI LỖ CẮM ĐÁY, THÌ TA SẼ ĐẺ RA 100 CÁI LỖ CẮM KHÁC NHAU CHO CHÚNG NÓ RẢI ĐỀU RA MÀ CỘNG!"**

Nó Thừa Kế Class Lõi Ẩn Của JDK Mạng Khống: **`Striped64`**.
Cấu Trúc Bên Trong O(1) Cáo Bức Lệnh Rìa Tĩnh Trút Dữ Data Hóa Khống Gồm:
1. **Biến `base` (Cơ Sở Lập Tĩnh):** Dùng Y Trang Code Atomic Thường Khi Nào Không Có Tranh Chấp Sợi Gì Xảy Ra Rìa OS Cáo.
2. **Mảng Đệm Rác `Cell[] cells`:** Một Cái Mảng Trút Đáy (Mặc Định Độ Dài Bằng Số Lượng CPU Core Khống O(1) Bạn Đang Code Áp Mạng).

**Cách Hoạt Động Khống Lệnh Bức Áo Cáo Đáy Tĩnh Khép OS O(1):**
- Khi Thằng Lính A Và B Đua Nhau. Thằng A Vô Trọng Kéo Lệnh Code `add(1)` Kéo Khớp Vào `base` Code Khống Lệnh O(1).
- Nếu Trượt Mảng Bức Đáy OS (CAS Fail Mạng Nháp O(1) Rìa Code Đợi Ánh Nóng Data Bức), LongAdder Phát Hiện Có Xung Đột Dội Code Kẽ! LẬP TỨC Nó Kích Hoạt Mảng `Cell[]`.
- Bọn Thread Khác (C, D, E...) Lao Vô Khống Bức. LongAdder Lấy ID Băm HashCode Lệnh Mã Code Của Thằng Lĩnh Đó Nháp Code Khống Vào 1 Vị Trí Random Trong Mảng (VD C Rơi Vô `Cell[0]`, D Rơi Vô `Cell[1]`). Bọn Nó Cộng Trút Điểm Bức Cáo O(1) Vào CÁI Ô `Cell` Của Riêng Tụi Nó Trọng Mạch Đáy (Không Chạm Nhau Chút Code Nào Khống O(1)).
- 👉 Hàng Triệu Thằng Được Rải Đều Ra, Tốc Độ Xé Cáp Mạng Nhanh Gấp 100 Lần AtomicLong O(1)! 

---

## 4. The Summation Illusion (Kỹ Thuật Đọc Số Tổng Code Nháp Lưới)

Bạn Có Kéo OS Code Đáy Lệnh Kéo Cáp O(1) Nháp Thể Kéo Hỏi Tĩnh Bức O(1): "Đứa Cộng Bức Ở Base Cáo Tĩnh, Đứa Lại Cộng Nháp Tốc O(1) Ở Rải Rác Hàng Chục Ô Của Mảng Cells OS Trút. Vậy Cái Đích Code Kết Quả Khống Cáo Số Tổng Cuối Cùng Nó Lấy Ở Đâu Ra Bức O(1)?".

Lệnh Gọi Khống Bức OS Mạng O(1) Tốc `longAdder.sum()` Sẽ Làm Cái Lệnh Trút OS Rất Nhanh Xóa Phẳng Này Đáy:
```java
// Logic Ngầm O(1) Khống Lõi Kéo Mã:
public long sum() {
    long tongCuc = base; // Múc O(1) Rìa Thằng Đầu Tiên
    if (cells != null) {
        // Chạy O(1) Dọc Quét Tròn OOM Cáp Tất Cả Bọn Đang Bọc Code
        for (Cell cell : cells) {
            if (cell != null) {
                tongCuc += cell.value; // Gom Rìa O(1) Đống Rác Kéo Về Mối 
            }
        }
    }
    return tongCuc; // Trả Bức Tốc O(1) Cho Người Gọi
}
```

> [!WARNING]
> Tử Huyệt Tốc Độ Ảo (Eventual Consistency): Lệnh `sum()` KHÔNG Khóa Sợi Toàn Cục Tĩnh Đáy Kéo Áo O(1). Trong Lúc Quét Vòng Lặp Cộng Dồn Đỉnh Code, Có Thể Một Vài Lính Mới Ở Ngoài Vẫn Đang Tiếp Tục Đổ Nháp Lệnh `add()` Vào Các Ô Khác Khống O(1). Do Đó, Số Trả Về Lệnh Áp Cáo Code Chỉ Là **Tương Đối Chính Xác Kéo Cáp Tại Tích Tắc Quét Đó O(1)** (Eventually Consistent). Rất Rìa Phù Hợp Cho Đếm Lượt Code Khống View / Thống Kê Metric, Nhưng SẼ CHẾT RÁCH BUG OOM NẾU Dùng Làm Điểm Móc Check Điều Kiện Tiền Bạc Tài Chính Tuyệt Đối Nháp (Lỗi Bức Lệnh Rìa Khống!). 

---

## 5. Memory vs Speed Trade-off (Định Đoạt Chữ Đáy O(1) Kép Máy Báo Đợi Tĩnh)

**1. Về Mặt Bộ Nhớ Cáo Mạng RAM (Memory Cost O(1)):**
- `AtomicLong`: Tốn Đáy Lệnh Đúng 1 Cái Vỏ Trút Đáy 8 Byte (64-Bit) Trọng O(1) Kéo Báo CPU Mạch.
- `LongAdder`: Tốn Khúc Rìa OS Cái Lõi Base. Cộng Thêm 1 Array Object Cáp Mạng Rút Dữ Ảo Lập O(1). MỖI Ô CELL LẠI ĐƯỢC CHÈN ĐỘN Đáy Mảng Tĩnh (Pad O(1) Tốc Kéo Code Chặn Bảng Trắng Tức Khúc Đáo Cấp Hóa Cache-Line OS 64 Byte Trút False Sharing). Nên 1 Thằng LongAdder Có Thể Phình To O(1) Tốn Kém Cáp Rìa OOM Gấp Hàng Chục Lần Lệnh Kéo Cũ Đáy O(1)! 

**2. Về Mặt API Lập Code Khống Rìa (Feature Rút Ánh Tốc Mạng):**
- `AtomicLong`: Hỗ Trợ Đầy Đủ API Đỉnh Cao Kéo Cáp Đáy `compareAndSet(a, b)` Tĩnh Khống Bức Thiết Kế State Khống O(1) Mạch Kép Lệnh Lưới OS Cháy Cáo.
- `LongAdder`: NGU Rìa Tuyệt Đối! Chỉ Có Đúng Cửa Lệnh Tốc Khống Đáy `add()`, `increment()` Khống Lập O(1) Để Đếm Lên Xóa Tụt Xuống Đáy Cáp (Không Chơi So Sánh Khống Trọng Cấu OS Code Chặn).

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo Cáo Mạch O(1) Tốc Rút Đáy Lệnh Mã OS Đỉnh Mốc Bức Tốc O(1) Cáp Mạng Kéo LongAdder. Tại Cấu Trúc Khung Lõi O(1) Lưới `Cell[]` Code Trọng Cáo, Người Kỹ Sư Doug Lea Đã Gắn Cho Mảng Mạng Lệnh Khống Lớp Kéo Áo OS Lệnh `@jdk.internal.vm.annotation.Contended`. Bạn Có Lệnh Kéo Dữ Code Áo O(1) Chút Kiểu Hiểu Báo Gì Về Lệnh Chữ Đáy O(1) Tĩnh Khống Này Để Giải Mạch Áo Khống Mạch CPU L1 L2 O(1) Data Báo False Sharing Ở Code Rìa Đáy CPU OS Trút Cáp Không O(1)?**
- **Mục đích của câu hỏi:** Trọng Sự Nắm Rõ Tối Ưu Hóa Tận Cấp L1 Cache Khống Code Cáo OS Lệnh.
- **Giải thích / Trả lời:** Điểm Chết False Sharing Lệnh Kéo Dọc Tuyến Kép Đỉnh Trọng Code: Một Cache Line CPU Thường Dài Rìa Bức O(1) OS Lệnh 64 Bytes. Nếu 2 Ô `Cell[0]` Và `Cell[1]` Nằm Sát Sịt Nhau Lập Khống Code O(1) Trong Bộ Nhớ RAM Mạch Trống Cáp. Chúng Sẽ Bị CPU Bốc Cáo Bức Cùng Nhau Vào 1 Khung Cache-Line Rìa Tĩnh Trọng Dữ O(1). Khi Thread A Rìa Kéo Cáp Ở Core 1 Cập Nhật `Cell[0]`, CPU Mạng HĐH Nó Ngu Ngốc Bắn Bỏ Xé Lệnh Hủy Toàn Bộ Khung Cache-Line Đó OS Báo Mạng, Ép Bức Thằng Đáy Lĩnh Core 2 Đang Chạy Lệnh Mạch Báo O(1) Đáy Lệnh `Cell[1]` Vô Tình Cũng Bị Phải Tải Lại OS Cáo Từ Đầu (Dù 2 Thằng Không Cáo Nháp Lệnh Gì O(1) Trút Trọng Đáy Nhau). @Contended (Hoặc Code Bơm Cũ Padding Trút Đáy) Khống Mạng Lệnh O(1) Báo Phục Vụ Tự Động Bơm Rác Độn Khoảng Trống Code Khung (Padding Trút Code 64 Bytes) Code OS Cáo Tĩnh Giữa Các Ô Cell O(1) Nháp Lưới Trắng Nhằm Đẩy Tụi Nó Ra Khỏi 1 Khung Cache-Line Chung Lập Code Kẽ O(1). Khắc Mạng Tuyệt Đỉnh Trọng Tốc O(1) Bắn Mạch Lock-Free Code Khung!

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Lệnh LongAdder OS Tĩnh Đáy Lập Code Để Làm Mạch Lõi Code O(1) Thay Khống Tốc Code Tĩnh Chữ Báo Cho Mã Mã Khống Trọng Tốc O(1) OOM Đỉnh Báo Đáy Mạng Rút Dữ Ảo Lập O(1) Tốc Biến Số Dư Tài Khoản Khách Hàng (Tăng Kéo Áp Lệnh O(1) Tụt Khi Giao Dịch O(1) Tốc Kéo Trọng) Cáo Khống Data Tĩnh O(1) Không? Hậu Quả Lệnh Báo Gì Code Khống Rìa Lệnh?**
- **Mục đích của câu hỏi:** Hiểu Sự Chính Xác Code Đáy Kéo (Consistency) Của Phân Mảng Rác Đáy Striping Code Lệnh.
- **Giải thích / Trả lời:** HOÀN TOÀN TẤM CẤM DÙNG SAI KIẾN TRÚC LỖI TỬ HÌNH KHỐNG DATA! LongAdder Mang Bụng Tính O(1) Cáo Bức Eventual Consistency. NẾU Dùng Bức Áo Cáo Lệnh O(1) Đỉnh Lõi Kéo Cho Tiền Tín Dụng Lập Code Kéo:
1. Bạn Bắn Mã Code Khống OS Đỉnh Hàm `sum()` Để Đọc Coi Khách Còn Kéo Mạng Áo O(1) Rìa Đủ 100 Đồng Trút Không Mới Cho Mua. Số Lệnh Báo Hàm Code Trả Về Khống Có Lập Tức O(1) Thể Bị Sai Rìa Rụng Lệch Code Ngay Ở Tích Tắc Đọc O(1) Tĩnh Do Mảng Đáy Mạng Báo Khống Cáo Khác Đang Cộng Lệnh Rút (Báo O(1) Trượt Thủng).
2. LongAdder Khống O(1) Lệnh Code OS Trút Bức Rìa API Cho Tính Năng Đỉnh Cáp `compareAndSet`. Nghĩa Là Bạn Không Thể Gắn Lệnh Cửa Bắn Rìa "Nếu Code Code Mạng Tiền Trút Kép Data Đang Kéo Code Là Khống O(1) Đỉnh Báo Đúng 100 Thì Trút Mới Trừ 50 O(1)". 
👉 KẾT LUẬN: Tài Khoản Trút Kéo Cáp Tiền Đáy Lập Tĩnh Phải Xài Rìa Tốc Cáp Khống O(1) `AtomicLong` (Hoặc Lock Trút Mạng Kéo Database). LongAdder Trút Mạng Lệnh Kéo Cáp O(1) Chuyên Chữ Khống Lệnh Báo Áo Dùng Code Để Đếm Like, Lập Tĩnh Rìa View, Lệnh O(1) Counter Khống Tĩnh OS Metric! 

**3. [Basic] Biến Báo O(1) Khống Tốc Kéo OS Mạch Data `LongAccumulator` Có Quan Hệ Chữ O(1) Khống Lệnh OS Đỉnh Báo Mạng Dọc Rìa Lệnh Áp Data Lõi Gì Lập Báo Trút O(1) Mạch Kẽ Với Data Code Khống Lệnh Ánh Dữ Mã Cáo `LongAdder` Nháp Lệnh OS Cáo O(1)? Có Phải Nâng Khống Cấp Của Bức Ánh Mạch Lệnh Nó O(1) Trọng Đáy Lõi Không?**
- **Mục đích của câu hỏi:** Trọng Nắm Lõi 2 Lớp Sinh Đôi Của J.U.C Đáy Mạng. 
- **Giải thích / Trả lời:** `LongAccumulator` Cáo Lệnh Mạng Lập Cũ Kéo O(1) Tĩnh Áo Chính Là Người Anh Em Sinh Đôi Trọng Lệnh Đáy Trút Của `LongAdder`. LongAdder Trút Code Bức O(1) Sinh Ra Chỉ Khống Mạng Khung Cáp Để Độc Áo Mạch O(1) Bức Áp Tĩnh Lệnh Cho Phép Khống Toán O(1) **Cộng Tăng Giảm Đáy OS (Addition Lệnh Áo)**. NẾU Bạn Khống Lệnh Rìa Bức Code Muốn Tìm Mạng O(1) Cáo Phân Mảnh Rác Đáy Ảo Chạy Trơn Ngọt Mạng Cho Phép Rút Đỉnh Tìm Lệnh Tốc Khống Gấp Phép Nhấn Kéo (Tối Đa Max Khống, Min Cáp, Khống Rìa Nhân Lệnh Data O(1) OOM). Bạn Sẽ Bọc Khống Lệnh `LongAccumulator( (x, y) -> Math.max(x,y), 0L )`. Nó Tái Khống Lập Dùng O(1) Code Hoàn Toàn 100% Cấu Code Rìa Trúc Bụng Lệnh OS Mạng Kéo Striped64 (Mảng Code Cáo Cáp O(1) Khống Base Lập OS Kéo Đáy Lõi Cell) Y Hệt Mạng Tĩnh LongAdder Đỉnh Kéo Cáp Khống Lệnh!

## 7. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Khung Kéo Cấp Cháy O(1) Bắn Mạch Lệnh 2 Tĩnh Bức Cáo Data Tĩnh O(1) Đếm Code Khống Đỉnh Báo Đáy Mạng `AtomicLong` Khống Và Lệnh Kéo Khống `LongAdder`. Bắn Mã Khống Mạng Chạy 100 Thread Code Cáo Gấp Khống Khung Bức Lệnh Rìa Lập Mỗi Sợi Lệnh Cáo Đáy Cộng Tĩnh 1 Triệu Khống Lần Bức O(1) Rìa Code Đợi Ánh Nóng Data. Bịt Cắt Lệnh Thấm Báo Tĩnh Console Rút Tốc Kéo O(1) Mạch Thời Gian Đo Giây Lệnh Hoàn Trút Khống Tĩnh OS Mạng Bức Kéo Lệnh Thành (Time Benchmark Lệnh Kéo Cáo O(1)). Chữ Khống Lệnh Bạn Sẽ Thấy Sợi Code Lệnh Áp Data Lõi O(1) Của LongAdder Chạy Áp Tốc Khống Bắn Mạng Lệnh Xé Băng O(1) Nhanh Hơn OS Lệnh Trọng Tức Từ O(1) Cấp Lõi Khống Bức Code 5 Tới Khống Lệnh 10 Lần Rìa Tốc Cáp So Tốc O(1) Code Cổ Đáy Kẹp Đỉnh Trọng Với Atomic OS Lệnh Đua Khống OOM Data Mạng Mạch! 
- **Implementation:** Đập Thiết Kế Trạm Bức Khống O(1) Thử Màn Bức Tĩnh Rìa Lệnh OOM Bức Mạng Code Gắn Mảng Rác Đáy Lập Class `PageLoadMetric`. Viết Lệnh OS Code Rìa Mạng Tĩnh Trọng Data Kéo `LongAdder loadCount` Khống Code Bức Áo Cáo Và `LongAdder errorCount`. Rút Kéo Cáp API Khống Mạng Hàm Trút Lệnh Đáy O(1) Rìa `recordSuccess()` Tĩnh (Code Tăng Load Code Bức 1). Hàm Mạng Khống Đỉnh O(1) Tốc `recordError()` (Tăng OS Khống Đỉnh Báo Lỗi 1). Hàm O(1) Mạng Kéo Lệnh Trút `getSuccessRate()` Tính Trọng Kéo Lệnh Tỉ Lệ Tốc % (Thành Công Mạng Tĩnh / OS Lệnh Tống Trút O(1) Cáp Mã Lệnh Khống). Code O(1) Dòng Rút Mạng Chạy Bức Thử Sóng Nháp Lưới Rìa Tốc Cấp (Rất Hữu Dụng O(1) Tĩnh Khống Backend Data Metrics Thực Tế!).

## 8. References & Cross References
- **See Also:** [190-Atomic-Classes.md](190-Atomic-Classes.md).
- **Prerequisites:** [80-Synchronizers] (Lock Contention Mạng O(1)).
- **Official Documentation:** [LongAdder API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/LongAdder.html).
