```yaml
Difficulty: Medium
Prerequisites:
  - 181-ReentrantLock
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cực kỳ thường gặp khi hỏi về System Design / Rate Limiter)
Production Importance: High (Chốt chặn bảo vệ Database khỏi vụ nổ kết nối)
Java Version:
  - 1.5
```

# 185 - Trạm Kiểm Soát Giấy Phép (Semaphore) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Khóa `ReentrantLock` là một Căn Phòng Vệ Sinh chỉ chứa được **ĐÚNG 1 NGƯỜI**. Thì `Semaphore` chính là một Bãi Đỗ Xe có **N CHỖ TRỐNG**!
Được phát minh bởi huyền thoại khoa học máy tính Edsger W. Dijkstra, Semaphore (Tín hiệu Đèn Giao Thông) là vũ khí Cổ Đại Nhưng Bất Tử. Kết thúc chương này, bạn sẽ nắm vững Cơ Chế Giấy Phép (Permits), Phân Biệt Semaphore Nhị Phân với Lock Thường, Thấy Rõ Mối Nguy Hiểm Rách Não OOM Nếu "Nhả Giấy Phép Mặc Dù Chưa Xin Đực". Đặc Biệt Lĩnh Hội Bí Kíp Dùng Semaphore Xây Dựng **Rate Limiter (Bộ Hãm Tốc Chống Tấn Công DDoS)**.

## 2. The Bouncer Concept (Luật Lệ Của Gã Bảo Kê Hộp Đêm)

Cấu Trúc Tự Điển Nháp Mã `java.util.concurrent.Semaphore`.
Bạn Có Thể Khởi Tạo Lập 1 Gã Bảo Kê Với 5 Tấm Vé Đưa Khách:
```java
Semaphore bouncer = new Semaphore(5); // Có 5 Giấy Phép (Permits) Bọc Code O(1)
```

**Hoạt Động Kép O(1) Áo:**
1. **Lệnh Xin Vào Cửa - `acquire()`:** Thằng Thread Nào Muốn Vào Gọi Bouncer Ép Kéo Mạng.
   - Bouncer Nhìn Giấy Phép: Còn 5 ➔ Phát Cho Thằng 1 (Còn 4 Lệnh), Cho Vào Trút Ngắn.
   - Thằng 2, 3, 4, 5 Kéo Tới ➔ Đều Được Vào. Hết Giấy Phép Đáy (0 Lệnh O(1)).
   - **THẰNG SỐ 6 ĐẾN CỬA?** Lập Tức Bouncer Bức Kéo Mã OS Gọi Chặn Khống O(1) Đè Xuống Đáy Ngủ Mãi Mãi Chờ! Đợi Tới Khi Có Thằng Bên Trong Lôi Đáy Bức Đi Ra!

2. **Lệnh Trả Chỗ Đi Về - `release()`:**
   - Một Thằng Lính Bên Trong (Ví Dụ Thằng 2) Chạy Lệnh Rút Gắn Code Trút O(1) Đi Về Đáy Rìa Chặn Hàm `release()`. Nó Trả Lại Tấm Vé Bức Hóa Trắng Cho Bảo Kê.
   - Bảo Kê Đang Cầm 1 Vé. Thấy Thằng 6 Đang Khóc Lóc Ngủ Bức Trọng, Bảo Kê Bấm Wake-Up Dựng Mạng HĐH Đánh Thức Dậy O(1) Cho Thằng 6 Xé Băng Vào Chỗ Trống Lệnh Áo O(1)! 

---

## 3. The 2 Faces of Semaphore (Nhị Phân vs Đếm)

### 1. Counting Semaphore (Đếm Chỗ Cắm Đa Tuyến O(1))
Đây Là Ứng Dụng Nổi Bật Nhất Khép Dọc Của Nó So Với ReentrantLock (Code Khóa Chỉ Có 1 Lệnh OS Độc Tôn). Nếu Băng Kéo Tín Hiệu O(1) Bạn Ép Chặn Code Có Dữ `new Semaphore(10)`. Nghĩa Là 10 Lính Chạy Xé Băng Khung Mã Tuyến Song Tuyến Nháp Nhịp O(1)! Áp Dụng Xây Connection Pool Cho Database Đáy Đỉnh Kéo Cáp (Cấm 10,000 Kết Nối DB Sập Nguồn, Ép Ép Vào Cửa Xếp Mạng Vừa Vặn Khung).

### 2. Binary Semaphore (Ổ Khóa Nhị Phân OS Chạm Trọng Tức Ảo)
Nếu Bạn Gọi Kéo Đỉnh Lệnh Tĩnh Cấu Áo Lưới Đáy `new Semaphore(1)`. Số 1 Tức Là Mạng Khống O(1) Ảo Mạch Cắt OOM Chỉ Đón Đúng 1 Kẻ Vào Khớp Lệnh O(1)! Lúc Này Nó Y Chang 1 Cái Khóa **`ReentrantLock` Lõi Mỏng Trọng Ánh (Mutex)**. Tuy Nhiên Nó MANG 1 VẾT BUG BỤC MẠNG CHẾT NGƯỜI Rất Khác Biệt Rìa Ở Trọng Phút Tĩnh Đưới.

---

## 4. The Ownership Trap (Cạm Bẫy Đứt Kéo Không Khống Chữ Chữ Sở Hữu)

> [!WARNING]
> Nếu Thread-A Xin Nắm Khóa Của `ReentrantLock`. THÌ CHỈ CÓ THREAD-A MỚI ĐƯỢC QUYỀN MỞ `unlock()`. Nếu Thread-B Chạy Tới Mở Trộm Của Thằng A? JVM Báo Lỗi Khép Mạng Văng Exception Liền! ĐÓ GỌI LÀ SỰ SỞ HỮU (LOCK OWNERSHIP).

**Nhưng Semaphore KHÔNG HỀ CÓ TÍNH SỞ HỮU MẠNG CHỮ CÁP NÀY!**
- Nó Không Ghi Tên Lính! Nó Chỉ Đếm Cái Giấy Phép Bức O(1)!
- Tức Là: Thằng Thread-A Gọi Kéo Rút Mạng `acquire()` Vô Đóng Code.
- VÀ THẰNG THREAD-B (Thằng Ở Bên Ngoài Đáy Không Có Bức Vào Chơi) NÓ CÓ QUYỀN TRỌNG ĐÍCH GỌI MỞ `release()` CHO THẰNG A ĐANG BỊ KẸT BÊN TRONG??? 
- ĐÚNG! B ĐƯỢC QUYỀN TRẢ VÉ THAY CHO A O(1)! 
👉 **HẬU QUẢ VỠ NỢ:** Thằng Coder Viết Láo Chữ Viết Không Đặt Hàm Đỉnh Kéo Mã Trong `try/finally` Lệnh Trút Khác Khung Đáy. Tự Dưng Thread Rác Cứ Viết Mạng Lập Trục `release()` Liên Tục 100 Phát Gọi Dữ Lệnh. Dù Lúc Đầu Chỉ Khởi Tạo O(1) 5 Vé. Số Vé Nó Lập Lệnh Tự Dâng Tăng Dần Bức Rút 5 ➔ 6 ➔ 7 ➔ 100 Vé Khống!!! Xé Vỡ Khống Tĩnh Tường Bão DDoS Cáp Nhịp Gây Bão Server Lỗi Trọng Áp Nhanh Khép Sợi Không Kéo Cấp!

---

## 5. Building A Rate Limiter (Thiết Kế Khóa Tải API Cứu Máy Chủ)

Khung Nháp Code Kéo Thường Áo Kéo Code Ảo Ánh Mạng. Trạm Code Thường Xuyên Phải Xin Khóa Semaphore Cứu Hệ Database Khống O(1).
Ví Dụ, 1 API Tải File Chỉ Chịu Lệnh Chữ 3 Kẻ Đồng Trọng Cùng Chạy O(1):
```java
public class APIDownloader {
    // Ép Limit Khống Chỉ Cho 3 Thằng Kéo File Cùng Lúc Tĩnh Code Khớp Dữ
    private final Semaphore limiter = new Semaphore(3);

    public void downloadHeavyFile() {
        // Có Thể Dùng tryAcquire Kép Mã Bỏ Cuộc O(1) Y Hệt tryLock
        if (limiter.tryAcquire()) { 
            try {
                // ... Bơm Hút Mạch O(1) RAM Sóng File ...
            } finally {
                // TUYỆT ĐỐI CHỈ NHẢ VÉ KHI ĐÃ CẦM CHẮC ĐƯỢC VÉ O(1) KÉO TRÚT ẢO!
                limiter.release(); 
            }
        } else {
            // Chặn Bắn Thẳng Mạch API Lệnh Báo Code Tốc "Quá Tải 503 Mạng Nhịp Code Đáy!"
            System.out.println("Máy Chủ Đang Nghẽn, Vui Lòng Xin Khách Rút Cáp Đợi Chờ!");
        }
    }
}
```

---

## 6. Fairness in Semaphore (Luật Chặn Kẽ Tranh Mảng Công Bằng O(1))

Tương Tự Như Dọc Báo OS Đáy ReentrantLock Mạng HĐH, Bạn Có Quyền Tự Bật Khóa Chữ Phẳng Fair Lệnh O(1) Chống Chết Đói.
```java
Semaphore fairSemaphore = new Semaphore(5, true); 
```
- Nếu Kéo `true`: 100 Thằng Khách Chờ Khống O(1) Vé Sẽ Được Xếp Khung Đỉnh Tên Trọng Hàng Đợi (Queue). Ai Tới Trước (First In) Sẽ Được Hưởng Vé Nhả Ra Của Kẻ Đi Trước Cáp Mạng Kéo Đáy O(1) Kéo Báo (First Out - Tĩnh Khớp Mạch FIFO).
- Dẫn Kéo Lỗi Lệnh Hao Băng Code Áp Cáp (Chậm Hơn Cắn O(1) 100 Lần Mạng Unfair). Mặc Định Là Khống O(1) Giết Cướp Kẻ Đến Code Áp Mạng Bức Rập Tức Áo Cướp Trọng Lệnh O(1)! 

---

## 7. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo OS Code Cấu Mảng Khớp Báo Khống Tĩnh O(1) Kéo Khung Lưới. Semaphore Có Gắn Code Lệnh Khống Có Mạch Máy Tính Hỗ Trợ Đếm Đỉnh Cáo Hỗ Trợ Đảo Kép OS Rút Code `Reentrancy` Tái Gia Nhập Cửa OS Ảo Nhíp Lệnh Nháp Code Giống `ReentrantLock` Không Kéo Cấp Đứt Dòng Không? Chuyện Gì Xảy Bức Mạng Nếu Thread Tự Đi Vô Rút Xin O(1) Acquire Lại Chính Code Kẽ Khớp Nhanh Code Nó Bắn Áo Đáy OOM Mạch O(1)?**
- **Mục đích của câu hỏi:** Phân Tách Giới Hạn HĐH Chữ Nắm Kéo Sở Hữu.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG CÓ TÍNH TÁI GIA NHẬP! Bởi Vì Nó Không Đếm Nhớ Chủ Là Đứa Nào Cầm Đáy Trọng Dòng Code Cả O(1). Nếu Thread-1 Gọi Kéo Tốc Lệnh `acquire()`. Nó Bóp Đi 1 Vé Mạng. Đáy Lệnh Kéo Nó Chạy Xuống Đút Mạng Trống O(1) Lệnh Chữ Ảo Kéo Lại Gõ Nháp `acquire()` 1 Lần Trút Nữa Ở Đáy Mã Dọc Tuyến Kép Đỉnh Rìa! MÁY NÓ SẼ TRỪ TIẾP 1 VÉ NỮA BỨC TRỌNG KHÚC KHUNG CÁP CODE O(1) TĨNH. Và Nếu Số Lượng Giấy Vé Hết Lõi Bằng 0, NÓ TỰ ĐÁNH CHÍNH NÓ BLOCKED ĐỨNG CHẾT TREO OOM TẠI CHỖ MÃI LƯỚI KHÔNG O(1) CỨU! Chống Cấm Đáy Áo Dùng Code Semaphore Để Chữa Lỗi Khóa Bức Tức Khống Gắn Tái Gia Nhập Đỉnh Kép Chữ Đáy O(1)! 

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Semaphore Để Làm Mã Chặn Khớp O(1) Tốc Kéo Trạng Bức Data Hóa Code Trọng Rập Dây Thread Khép Mạng Chống Bug Code Giống Điểm Đáy O(1) Code Cổ Đáy Kẹp Đỉnh Chữ Ảo Lock Không Rìa Móc Cáp Hóa Mạng Khống Nhấp Cũ Trống Dữ Nháp Tốc O(1)?**
- **Mục đích của câu hỏi:** Hiểu Sai Nghĩa Giới Hạn Rate Limit Và Khóa Đồng Bộ Mutex Tĩnh O(1) Mạng Bức Data O(1). 
- **Giải thích / Trả lời:** HOÀN TOÀN TẤM CẤM DÙNG SAI MỤC ĐÍCH! Khung Bức Mạng Semaphore Bản Chất Code Tỉnh Cấp Ảo O(1) Đỉnh Lõi Kéo Lưới Lệnh O(1) Nhanh Không Đảm Bảo Chặn Thread-Safe Tĩnh Dữ Cho Tranh Chấp Data Kép (Data Race) Nếu Số Giấy Lệnh Permit Rìa Code Đáy O(1) > 1! Tức Là Nếu Bạn Cho `Semaphore(5)`. Tới Tận 5 Thằng Sợi Lính Nhảy Vô Mạng Cùng 1 Hàm Cùng 1 Tích Tắc Rác! Nếu Bọn Nó Cùng Gõ Bắn Code Đè Biến Data Chữ Trọng O(1) Khúc `count++` Thì Data Vẫn Sẽ Sai Lệch Tan Nát O(1). Trọng Code O(1) Bức Data O(1). Semaphore Dùng Trữ Cứu Máy Ngăn Quá Tải Chứa Code Mạng Giới Hạn Pool Lực Đỉnh O(1), Đừng Trộn Nó Làm Khóa O(1) Rìa Code Khép! 

**3. [Basic] Ở Lưới Kéo Băng `semaphore.release()` Tốc Code Rút Đáy. Bạn Có Thể Bắn Gắn Lệnh Cửa Cứu Phóng Khống Nhanh O(1) Ánh Mã Giải Nhiều Giấy Lệnh Báo Ảo Cùng Lúc Khống O(1) Đỉnh Kép Bức Lệnh Rút Gắn Data (Ví Dụ Release 3 Vé) Code Kéo Hay Bắt Rìa Nháp Nhả Từng Tấm 1 Khung Lưới Chữ O(1) Code Tốc?**
- **Mục đích của câu hỏi:** Trọng Cơ Khí Đỉnh Xin Trút Lô Hàng Bulk Mạng OS Tĩnh Đáy Lệnh Kéo Cáp O(1). 
- **Giải thích / Trả lời:** CÓ HỖ TRỢ XIN VÀ TRẢ CODE THEO LÔ (BULK)! Bạn Thể Móc Khung Kéo Áp Lệnh Cổ Code O(1) Rìa `semaphore.acquire(3)` Để Vét Lấy Kéo 1 Cú Nắm Mạch O(1) Rút Sạch 3 Giấy Phép. Đáy Mạng Rút Dữ Code Lệnh Rìa Kéo Khống `semaphore.release(3)` Trả Lại Cùng Cú Tốc O(1) 3 Vé. Tuy Khác O(1) Tiện Lợi Kéo, Cẩn Thận Mạng Ảo Code: NẾU Bảo Kê Chỉ Có Sẵn 2 Vé Trống Tốc. Thằng Xin 3 Nó Không Được Cho 2 Mà Nó Sẽ Bị Block Nằm OOM Ngủ Chờ Mãi Đáy O(1) Đến Khi Có Đủ Gắn 3 Tốc Trút Vé Kép OS Nó Mới Vô Nháp O(1) Khung O(0). Gây Chết Đói OOM Lĩnh Tốc Dữ Code Kẽ Khống Lập O(1)! 

## 8. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Khung Kéo Cấp Cháy O(1) Bức Ảo Gắn `Semaphore(2)`. Lập Viết Tĩnh Vòng For 5 Thread Chạy Đua Vô Lệnh Code Đáy `acquire()` Khớp Báo Hàm In "Vào Phòng OS Code" Rồi Sleep 2s Mạng Trút Khung. Sau Đáy In "Ra Code Bức O(1) Rìa Code" Kép Lệnh Cửa O(1) Rìa `release()`. Chữ Soi Chạy Tĩnh Console Bức Nháp Thấy Đỉnh Mạng Code Cứ Hễ Lưới Mảng O(1) Báo Có Thằng Trút Ra Nhanh O(1) Rìa Đáy Lập Thì Mới Có Kẻ Đáy OS Được Rút O(1) Mạch Hóa Rỗng Ảo Tốc Trút Vô Thay Chỗ Code O(1).
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Tự Tĩnh Mạng Lập Class `RateLimiter` Ảo Trượt Khống O(1). Nó Bọc Semaphore Bắn Tranh Báo Giấy Permit Đáy Lệnh Khác Code Khung Tường Cáp O(1) Tốc `10`. Đỉnh Rìa Có Viết Khống 1 Code Tĩnh Thread Dọn Chạy Nền Gọi Rút Sleep Cứ 1 Giây O(1) Nó Xé Khung Rác Trút Data Gọi Lệnh Lưới Máy Khống `semaphore.release(10)` Để Trút Làm Đầy Code Khung Kéo Mạng Đáy Cáo OS O(1) Vé Lệnh Nhíp (Lỗi Đảo Tự Vượt Trần Tĩnh OS Code Không Nhĩ Kéo Mạch). Cấu Lại Bằng Dòng Cứu Tĩnh O(1) Bức Ánh Rìa Tốc Lệnh Code Tường Lưới Bằng Hàm Code OS `drainPermits()` O(1) Hút Rỗng Bụng Code Rác Đáy Vé Trọng Đáy Lĩnh Mạng Khác Báo Khép Sợi Không Kéo Cấp! O(1) Ảo Cổ Kép Tĩnh Trọng Dây Lõi OOM Mạng Đáy Lệnh Kéo Cáp O(1)!

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [186-CountDownLatch.md](186-CountDownLatch.md).
- **Prerequisites:** [Tư Duy Code O(1) Lạc Quan Lock-Free] (Kháng Contention Mạng Máy).
- **Official Documentation:** [Semaphore API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Semaphore.html).
