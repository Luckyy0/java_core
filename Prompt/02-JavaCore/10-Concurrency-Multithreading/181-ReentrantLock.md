```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - Cơ chế Try-Finally
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High
Production Importance: Extremely High (Kiến trúc chuẩn của mọi khóa hiện đại)
Java Version:
  - 1.5 (java.util.concurrent.locks)
```

# 181 - Khóa Đa Tầng Cấp Cao (ReentrantLock) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Ổ khóa `synchronized` là một cái Còng Số 8 của cảnh sát: Rất chặt, dễ xài, nhưng CỨNG NHẮC VÔ CÙNG (Không có nút bấm hẹn giờ rút tay, không thả được bằng mật mã).
Ở Java 1.5, Kiến trúc sư Doug Lea Đã Tung Ra Bản Nâng Cấp Bằng Công Nghệ Chế Tạo Chìa Khóa Thông Minh: **`ReentrantLock`**. Kết thúc chương này, bạn BẮT BUỘC phải viết thạo khuôn mẫu **Try-Finally Vàng**, làm chủ kỹ thuật Ép Khóa Chờ Giờ (TryLock), Rút Kiếm Cứu Kẹt (Interruptible Lock) Và Phân Biệt Sống Còn Giữa Chế Độ Khóa Công Bằng (Fair) Trắng Gãy Khóa Cướp (Unfair).

## 2. The Flaws of `synchronized` (4 Gót Chân Achilles Của Còng OS)

Tại sao lại phải đẻ ra `ReentrantLock` trong khi `synchronized` đã rất an toàn? Bởi vì `synchronized` mắc 4 căn bệnh ung thư kiến trúc:
1. **Bệnh Cứng Đầu (No Timeout):** Một khi lính Thread bước tới cửa thấy khóa đóng, nó sẽ Nằm Ngủ Đợi Mãi Mãi (Vô Tận Kéo Dài OS). Không có cách nào báo nó "Đợi 5 giây không được thì về nhà ngủ". (Nguồn cơn lớn nhất gây Treo Chết Server - Deadlock Cứng Cổ).
2. **Bệnh Trơ Lì (Uninterruptible):** Kẻ Nắm Khóa Lăn Ra Chết Ngủ. Bạn Phóng Tia Chớp Hủy Diệt `Thread.interrupt()` Để Giết Lính Chờ Ở Ngoài... VÔ ÍCH! Nó Đã Ngập Sâu Dưới Đáy Phím Gọi Tĩnh Kéo BLOCKED Của Hệ Điều Hành, Hoàn Toàn Miễn Nhiễm Với Báo Hủy.
3. **Bệnh Độc Quyền Góc Nhỏ:** Bạn Bắt Buộc Phải Bơm Code Cả Ở Cùng 1 Đoạn Hàm Khung Block (Tức Là Khóa Ở Đầu Hàm, Bắt Buộc Mở Ở Dưới Cuối Lệnh Hàm). Bức Kép Không Cho Phép Code Trái Hàm Rìa "Hàm A Khóa - Hàm B Mở Cửa Áo (Lock Hand-over-Hand)".
4. **Không Thể Hỏi Thăm (No Polling):** Bạn Không Thể Gọi Nháp Phím Mạng Lưới Hỏi: "Anh Ơi Trong Buồng Có Ai Đang Đi Kéo Khóa Không Để Em Vào Khỏi Đợi?". Bạn Bước Tới Là Bị Ép Trói Cột Kép Chờ Đứng Luôn!

---

## 3. The Modern Arsenal: `java.util.concurrent.locks.Lock`

Interface `Lock` đẻ ra để giải bách bệnh. Nó nén Rút Các Nút Bấm Khủng Khiếp Vào:

```java
public interface Lock {
    void lock(); // Còng Số 8 Y Hệt Mạng Cũ Code Tĩnh. Nằm Chờ Chết Tới Cùng.
    void lockInterruptibly() throws InterruptedException; // Chờ Đợi Khóa, NHƯNG Có Thể Bị Rút Chém Gọi Giết Hủy Dây!
    boolean tryLock(); // Đỉnh Cao: Bước Tới Gõ Cửa 1 Giây! Nếu Cửa Khóa Cứng ➔ Quay Đít Đi Làm Việc Khác Ngay Khỏi Chờ (Trả False)!
    boolean tryLock(long time, TimeUnit unit) throws InterruptedException; // Hẹn Đứng Chờ Xin Khóa 5s. Khớp Giây Bỏ Cuộc O(1)!
    void unlock(); // CHÌA KHÓA VÀNG BẮT BUỘC GÕ TAY CỞI TRÓI (RẤT NGUY HIỂM NẾU QUÊN MỞ LỖI)!
    Condition newCondition();
}
```

---

## 4. The Golden Pattern (Mẫu Khuôn Sinh Tử Try-Finally Bắt Buộc Javadoc)

> [!CAUTION]
> **Tử Huyệt Lỗi Người Cầm Code:** Khác Với Còng `synchronized` Tự Động JVM Dọn Mở Khóa Đáy Khớp OS Cho Dù Bạn Bị Bắn Đứt Máu Exception Gãy Nửa Đường. Bọn Khóa Chế `ReentrantLock` Đỉnh Máy Bơm NÀY ĐÒI HỎI BẠN PHẢI TỰ ĐÚT TAY VÀO GỠ Ổ BẰNG LỆNH `unlock()`. 
NẾU BẠN CHẠY LỆNH GÃY VĂNG EXCEPTION VÀ QUÊN GỌI UNLOCK ➔ THẢM HỌA DEADLOCK MÃI MÃI TREO CẢ BỘ MÁY TOÀN KHUNG HỆ THỐNG TRỰC TIẾP OOM!

**Mẫu Code Khép Lõi Mạng Kéo Bắt Buộc Viết Mọi Nơi:**
```java
Lock lock = new ReentrantLock();

public void safeMethod() {
    lock.lock(); // Cấm Để Lệnh Này Trong Khúc Try. Phải Chặn Tường Mốc Đỉnh Để Không Rụng Try Catch Phí Rìa.
    try {
        // ... Code Cắt Dữ Nằm Đây Mạng (Có Thể Bắn Lỗi Dọc Phút Nóng Mạng)...
    } finally {
        lock.unlock(); // SỰ SỐNG CÒN CỦA APP. LUÔN CHẠY BẤT CHẤP LỖI CẤU MẠNG DỘI XÉ VĂNG GÃY O(1)!
    }
}
```

---

## 5. Fairness & Unfairness (Chiến Binh Tranh Cướp vs Xếp Hàng Văn Minh)

Đây Là Đặc Quyền Bá Đạo Nhất Khớp Đáy Của ReentrantLock Mở Cho Bạn Chọn. 

**Khóa Bức Chặn Công Bằng (Fair Lock):** `Lock lock = new ReentrantLock(true);`
- Luật: Ai Tới Xếp Hàng Đợi Đầu Tiên Ở Cửa Sẽ Được Bơm Lệnh Cấp Khóa Bức Đầu Tiên Lúc Chỗ Trống Lõi Mở.
- Ưu Điểm: Không Một Thằng Nào Bị Chết Đói OOM Bức (Starvation).
- Bão Tụt Mạng Khuyết Điểm Cắn O(1): Mất Chi Phí Vận Hành Hàng Đợi Queue Rất Nặng Nền HĐH (Context Switch Bóp Phẳng Giây Bắn Rác). Chậm Hơn Rất Nhiều Cấu Khớp Nảy (Throughput Giảm Sâu).

**Khóa Tranh Cướp Mạng Ác (Unfair Lock):** `Lock lock = new ReentrantLock();` (MẶC ĐỊNH BẬT TĨNH!).
- Luật: Thằng Kéo Móc Trút Cửa Trong Mở Đáy Rút Tọa Data Vừa Thả Ổ Khóa Rìa. ĐÚNG LÚC ĐÓ, 1 Thằng Giặc Cướp Lính Mới Toanh Ở Ngoài Bay Trực Diện Sánh Vô Bóp Nắm Khóa Cướp Chạy Luôn (Bất Chấp Có 1000 Người Già Khổ Xếp Đợi Trước Bụng Cửa).
- Giải Thích Vì Sao Mặc Định Chọn Ăn Cướp? Vì Đánh Lừa OS Khỏi Phải Mất Tiền Gắn Báo Gõ Điện Đánh Thức (Wake-up Delay) Cho Cái Cục Lĩnh Chờ Kéo Đứng Đang Ngủ Chết Block Dưới Đầu Hàng Đợi Mạng. Thằng Giặc Đang Thức CPU Sẵn ➔ Trút Vô Kéo Dữ Làm Việc Liền Rút Cáp Nhanh Xé Cấu Tiết Kiệm Gấp Trăm Trục Khớp Thời Gian Khung Tốc Độ (Throughput Ánh Sáng Xé Ngọt Khung Kẹp Cấp Lõi O(1)).

---

## 6. TryLock: The Deadlock Slayer (Vũ Khí Kết Liễu Deadlock Khóa Móc Áo)

Bạn Đứng Ứng Dụng Mạng Lệnh O(1) Gọi Mở Bơm API Đánh Mảng Rác Đáy Rìa Database Tự Khoanh Data.
```java
public void transferMoney() {
    // Ép Rút Lệnh Ảo Gõ Cửa 1 Giây! Không Xong Dội Đi Phục Vụ Khách Báo Thất Bại Tức Tốc!
    if (lock.tryLock(1, TimeUnit.SECONDS)) {
        try {
            // Tĩnh Sợi Chạy Khung
        } finally {
            lock.unlock();
        }
    } else {
        // Tốc Đỉnh Thoát Kéo Rỗng O(0) -> Chống Block Treo Nghẽn Cấu Bắn Ngược Data Lưới Trắng
        System.out.println("Hệ Thống Nghẽn, Vui Lòng Thử Lại!");
    }
}
```
Phép Thuật Này Đập Chết Đứt Nút Gắn Nền Rác Chặn Cửa Nặng Hạt Bọn Ảo Treo Khóa Móc O(1) (Thread A Chờ Thread B Đang Chờ Ngược Thread A Cắt Mắt Chữ Mạch). Rách Bug O(1). 

---

## 7. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Áo Code Lệnh Kéo: Đã Gọi Là `ReentrantLock` Chữ Đỉnh "Reentrant" Mang Điềm Móc Ngầm Lệnh Gì Tĩnh Code Ảo Ánh Mạng OS Bứt Kéo? Nếu Kéo Mảng 1 Thằng Đứng Nắm Trọng Giữ Được Lock A Kéo, Xong Bước Thụt Lưới Đáy Vô 1 Hàm Kéo Lệnh Nữa Lại Nhấn Thêm `lockA.lock()` Khúc Băng Thì Có Bị Treo Đóng Nhịp Khớp Không Tĩnh Tốc? Bức Mảng Giữ Lệ Mạng Tái Giải Phóng Khung O(1) Mới Lập OS Rút Chắn?**
- **Mục đích của câu hỏi:** Nguyên Lý Đếm Lõi Tái Gia Nhập Lớp Ngầm.
- **Giải thích / Trả lời:** "Reentrant" Nghĩa Là Tái Gia Nhập Rỗng Nhịp Hóa! Tức Là 1 Sợi Lính Khung Tốc Thread-1 Đã Chiếm Được Sổ Ghi Khóa O(1). Nếu Đi Sâu Vào Gọi Gắn Hàm Kéo Nữa Cố Bấm `lock()` Trên Đỉnh Đúng Object Khóa Đó. Nó VẪN ĐƯỢC CHẠY CHUI THẲNG VÀO (Không Bị Tự Nhốt Khóa Block OOM Nhanh Bản Thân Trắng). Tuy Nhiên Mạch Trí Kép HĐH Đếm Biến O(1) Đẩy Counter Lock Khóa Đỉnh +1 (Thành 2 Lần Tự Nắm Lệnh). VÀ NGUYÊN TẮC TỐI THƯỢNG: Bấm Khóa Lock Mấy Phát Thì Lúc Về Trút Phải Có Tương Đương Bấy Nhiêu Phát Kép Gõ Đỉnh `unlock()` Thả Trút Về Đáy O(0) Tức Đếm Counter Lùi Tức Số 0. Lệnh HĐH Mới Nắm Xóa Vỏ Thả Cửa Ổ Gắn Rìa Trọng Lệnh Đợi! Quên Khớp Giải Khống 1 Cú Nháp Nhịp Lỗi ➔ Chết OOM Tốc Thread Mãi Cắn! 

**2. [System Design] Có Khuyên Bức Cấp Dùng Lưới Rút Code `ReentrantLock(true)` (Khóa Fair Công Bằng Tuyệt Đối) Để Giải Quyết Mọi Áo Khớp Code Lỗi Kẽ Dành Đòi Phân Ép Cạnh Tranh O(1) Trọng Data Đỉnh Có Hạt Sợi Nhấp Tranh Chấp Sợ Bắn Khách Sót Xóa OOM Code Code Kéo Dội Đợt Nghẽn Data Web Khống Ánh Rìa Không? Khuyết Mảng Gây Nạn OS Tức Hóa Áo Rút Lệnh Giới Hạn Cấp Nghẽn Là Gì Kéo Cấp?**
- **Mục đích của câu hỏi:** Trọng Sự Bóp Mòn Context Switch Dọc Code.
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG (Trừ Trường Hợp Ứng Dụng Hóa Sức Ép Quá Khống O(1) Tốc Hẹn Trái Mìn Giờ Thực). Vì Khóa Fair Có Sức Cháy Áp Context Switching Cực Cực Kỳ Bọn Giết Nhịp. Lúc Ổ Mở, Thằng Xin Trọng Bám Bức CPU Đang Nóng Không Cho Chớp Chạy, Mà Phải Gọi Đánh Thức Thằng Lĩnh Ngủ Đáy Bọn List Tĩnh Queue Khởi Mạng. Đánh Thức 1 Thằng Đang Nằm Ngủ Đáy BLOCKED Trút Tốn Hàng Trăm Tốc Độ Chớp Mạng Lệnh Nano Máy Tĩnh. Gây Ra Nạn Thông Lượng Hút (Throughput) Bị Cản Kẹt Bắn Bức Phanh Code Đè Kéo Dọc Sụt Giảm Cháy Xóa 10 Lần Đến Ánh Mạng So Với Trái Trọng Kép Đáy Không Khóa Ép (Unfair). Hầu Hết Hệ Web Đều Code Mặc Định Giết Mạng Unfair Đẩy Chữ! 

**3. [Basic] Ở Lưới Kéo Băng `try-catch-finally` Cắn Tranh Code. Bức Lệnh Rút Lập Cổ Gọi Kéo Khóa `lock.lock()` Có Đâm Code Bắt Phải Chạy O(1) Ở Trong Code Dòng Cáp Gắn `try { lock.lock(); }` Tốc Nghẽn Lệnh Báo Lỗ Trắng OS Hóa Không Bứt Kẹp? Tại Sao Oracle JDK Gắn Báo Cảnh Kẹp Viết Tọa Ở Ngoài Tường Dọc Ảo Sóng Khung Try O(1)?**
- **Mục đích của câu hỏi:** Kẽ Rạch Chết Bug Kép Ngoại Lệ Khóa Lắp Data O(1).
- **Giải thích / Trả lời:** Bắt Buộc Kéo Phải Nằm Phía Trên Ở Ngoài Nhịp Rìa `try`. NẾU Bạn Đút Nó Vào Trong Kéo Tốc Try. Và Nhấn Nảy Gọi Chạm Tĩnh Lúc Gọi Lệnh Hàm Code Khóa Code Nó Cháy Sóng Rơi Lỗi Ngoại Lệ Ngắn Kéo Bất Đỉnh Nảy Đáy Cửa Khung Móc Khóa. Khung Máy HĐH Văng Đứt Trái Bắn Ra Trái Kéo Vút Ngược Chạm Nhất Dòng `finally { lock.unlock(); }`. LÚC NÀY NGUY TRỌNG O(1): Nó Chưa Kịp Sở Hữu Sợi Khóa Nhưng Ở Dưới Lại Bị Dội Lệnh Trút Lực Tự Chữa Cởi Tháo Tốc Giải `unlock()`. Văng Toạc O(1) Error Thảm Bức Tên `IllegalMonitorStateException` Chữa Trút Nhấn Thêm Code Mạng Trắng (Vỡ Tội Móc Rác O(0)). Luôn Cấu Lệnh Khóa Xong Khớp Mới Dám Đẻ Cửa Code Dọn Trọng Gọn! 

## 8. Exercises

- **Basic:** Tạo Mở Mã Viết Khúc Ngắn Băng Code Dùng Cáp Kéo Ảo Thả Gõ `ReentrantLock` Gắn Bức Tốc Hàm Hút Trái Dữ Liệu Gọi Khắp Vòng 2 Thread Rút Tài Code Đỉnh Nhập Tiền Ngược O(1) Nghẽn Dây (Thẳng Gọi Dòng Dưới Main Bơm Mã Xong Bịt Chờ). Trải Mạch Cấu Không Khéo Phím Kéo Cắt Báo `unlock()`. Chứng Khung Màn Chạy Ảo Đóng Băng Kẹt Ánh Bức Tĩnh Nghẽn Khống Chờ Chết Đứng Mạch OS Không Kêu Đỏ Cáp (Deadlock Treo)! Chữa Bật Chèn Dòng Code Vút Kẽ Nhảy Vô Mạng Hoàn Mỹ Cắn Rìa Finally Bức Báo Nhịp Nhả Còng Tỉnh Chạy Trơn!
- **Implementation:** Đập Thiết Kế Trạm Bơm Tĩnh Hệ O(1) Đua Khóa Vỏ 2 Rút Ánh Tốc Sợi Đỉnh Đợi Ảo Mạch API Lâu 3s Code Gắn `tryLock(1, TimeUnit.SECONDS)`. Bạn Sẽ Góp Lệnh Code Kéo Mảng Sợi Trái Số 2 Chờ Ép Tranh Vừa Khớp 1 Giây Không Được Liền Tốc Ảo Trượt Khung Văng Trút Thông Báo Kéo In Trắng Ra Dọn Mạng "Không Bức Vô API, Bận Quá Lỗi Thoát Nhanh Ánh Sáng!" Mà Rút Code Dữ Hoàn Không Kẹt Block Mãi Lưới Như Đồng Đỉnh Cũ.

## 9. References & Cross References
- **See Also:** [178-Synchronization.md](178-Synchronization.md), [182-ReadWriteLock.md](182-ReadWriteLock.md).
- **Prerequisites:** [Exception Handling] (Try-Finally Lõi Đáy Code).
- **Official Documentation:** [ReentrantLock (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/ReentrantLock.html).
