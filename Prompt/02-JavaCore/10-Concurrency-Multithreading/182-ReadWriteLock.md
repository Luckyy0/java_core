```yaml
Difficulty: Medium
Prerequisites:
  - 181-ReentrantLock
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Chốt chặn tối ưu Caching và Database)
Production Importance: High (Tối ưu Tốc Độ Nhóm Ứng Dụng Nặng Đọc (Read-Heavy))
Java Version:
  - 1.5
```

# 182 - Ma Thuật Phân Cấp Khóa Đọc - Ghi (ReadWriteLock) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu một bảng Tin Tức có 1,000,000 người vào ĐỌC cùng 1 lúc, và chỉ có 1 tác giả thỉnh thoảng sửa bài viết (GHI). Nếu bạn dùng ổ khóa Còng Số 8 `ReentrantLock` bình thường, thì khi Người số 1 đang Đọc, 999,999 Người kia phải Đứng Ở Ngoài Ngủ Kẹt Chờ (Đọc thôi mà cũng khóa chặn nhau!). Đây là thảm họa Tắt Nghẽn Tốc Độ Kinh Hoàng.
Giao diện **`ReadWriteLock`** ra đời để Cứu Rỗi hệ thống "Nhiều Đọc Ít Ghi". Kết thúc bài này, bạn sẽ hiểu được Luật Rẽ Nước Tuyệt Mật: Cho phép Trăm Người Đọc Cùng Lúc, Nhưng Cấm Tuyệt Kẻ Nào Rớ Tay Vào Đọc Khi Tác Giả Đang Ghi. Đồng thời, giải mã cú Bẫy Chết Bug Ảo Não O(1): **Tụt Cấp Khóa (Downgrading) Cho Phép, Nhưng Nâng Cấp Khóa (Upgrading) Sẽ Chết Treo Đứng!**

## 2. The Core Concept (Tư Duy Đập Khóa Tách Rời Lõi Đôi)

Cấu trúc Độc Quyền (Exclusive Lock như `ReentrantLock` hay `synchronized`) đánh chìm Tốc Độ Máy OS Vì Gom Chung Việc Nhìn (Đọc) Và Việc Động Tay (Sửa) Vào Chung 1 Lệnh Khóa Đỉnh Áo Chặn. 

`java.util.concurrent.locks.ReadWriteLock` Nổi Đỉnh Khung Cắt Chiếc Khóa Đó Làm Đôi 2 Kẽ Nhịp Mảng Tách Rời Gốc:
```java
public interface ReadWriteLock {
    Lock readLock();   // Cấp Lò Ổ Khóa Dành Riêng Cho Kẻ Đọc Mắt Nhìn.
    Lock writeLock();  // Cấp Lò Ổ Khóa Dành Riêng Cho Kẻ Bút Ghi Xóa.
}
```
Lớp Implement Phổ Biến Tuyệt Tĩnh Nhất Là Thằng Gọi Code Đỉnh `ReentrantReadWriteLock`.

---

## 3. The Grand Rules of Engagement (3 Đạo Luật Sống Còn Khớp Khóa)

Hãy tưởng tượng Dữ Liệu Là 1 Cái Bảng Đen Treo Giữa Lớp, Còn Thread Là Bọn Học Sinh. Máy HĐH Khung OS Ép Bạn Phải Học Cứng Lõi 3 Bảng Chữ Luật Dọc Mạng Ảo Code:

### 1. Luật Mở Trống Dây Cáp (Đọc - Đọc Song Hành Mượt)
- Nếu Bảng Đen Đang Chữ Trống (KHÔNG CÓ AI ĐANG CẦM BÚT GHI SỬA), Lúc Này 10,000 Thằng Học Sinh Có Quyền Cùng Kéo Thẳng Móc Lệnh Gọi `readLock.lock()` Và **CÙNG NHAU LƯỚT CHẠY MẮT NHÌN XUYÊN THẤU VÀO ĐỌC CODE CÙNG LÚC MỘT TÍCH TẮC!** (Hoàn Toàn Không Blocked, Băng Cáp Tốc Tối O(1) Đạt Ánh Sáng). 

### 2. Luật Độc Tôn Cấu (Đọc - Ghi Xung Đột Dội Chết)
- Hễ Cứ CÓ TỪ MỘT THẰNG ĐỌC TRỞ LÊN Đang Ngắm Bảng! Thì Thằng Tác Giả Đòi Cầm Phím Bút Mở Xin Dữ Khóa Kéo `writeLock.lock()` Lập Tức Bị Phóng Rụng Máy Đuổi Ra Ngoài Đứng Xếp Hàng Khép Tĩnh Chờ Mỏi Cổ. (ĐỢI CHO KHI NÀO MỌI THẰNG NHÌN BẢNG ĐI VỀ HẾT ĐÁY MỞ `unlock` Rút Rỗng). Bút Mới Được Phép Chạm Bảng Đen Sửa Data! (Chống Tranh Dữ Data Hư Ảo O(1)).

### 3. Luật Ngăn Cách Bịt Mắt Rìa Tường (Ghi - Ghi Đứt Độc Đỉnh Cáo)
- Một Khi Thằng Tác Giả Đã Giành Được Code Trút Cầm Đỉnh Bút `writeLock.lock()` Lên Bảng. TOÀN BỘ CỔNG TRƯỜNG CHẶN ĐÓNG ĐINH HỦY KÉO BỨC LẼ RÁC! Bất Kì Ai Đòi Lên Cầm Bút Nữa, HAY Bất Kì Kẻ Nào Muốn Hé Mắt Đọc Xin `readLock.lock()` ĐỀU BỊ BẮT NẰM NGỦ CHỜ SÁT VÁCH (Blocked Đơ Máy Tĩnh). Tác Giả Làm Xong Xóa Hết Đỉnh Trả Móc Data Mới Nhất Ra Đời Xong Gõ Lệnh `writeLock.unlock()` Thì Bọn Chờ Ngoài Mới Được Kéo Vô Đóng Chớp!

---

## 4. Code Implementation (Mẫu Code Bộ Phận Cache Xịn Nhất Mọi Cấp)

Cấu Trúc Tự Code Bộ Đệm Bộ Nhớ Nhanh Tốc Trắng Code Cache Ảo Móc Data:
```java
public class DictionaryCache {
    private final Map<String, String> cache = new HashMap<>();
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    
    private final Lock rLock = rwLock.readLock(); // Mũi Rút Sợi Khóa Đọc
    private final Lock wLock = rwLock.writeLock(); // Mũi Ghi

    public String readData(String key) {
        rLock.lock(); // Cứ Rút Ngàn Thằng Cùng Vô O(1)! 
        try {
            return cache.get(key);
        } finally {
            rLock.unlock();
        }
    }

    public void writeData(String key, String value) {
        wLock.lock(); // Giết Đứng Hết Mọi Thằng Đọc Và Ghi Khác Chờ Sập Dòng!
        try {
            cache.put(key, value);
        } finally {
            wLock.unlock();
        }
    }
}
```

---

## 5. The Lock Downgrading and Upgrading Death Trap (Tử Huyệt Nâng/Hạ Cấp)

> [!CAUTION]
> Câu Hỏi Hủy Diệt Của Cấp Bậc Senior: Một Thằng Thread Đang Đọc Thấy Dữ Liệu Sai Lệch, Trực Tiếp Nhả Rút Kẽ Bút Muốn Sửa Tại Chỗ Nó Nâng Đổi Khóa Bằng Lệnh Xin Khóa Ghi `writeLock.lock()` ĐƯỢC KHÔNG?

### Đạo Luật CẤM: Upgrading (Nâng Cấp Khóa Đọc Tốc Chết) - Lỗi Deadlock Tức Khắc!
Giả sử Thread-1 và Thread-2 CÙNG ĐANG CẦM `readLock`.
Thread-1 Quyết Định: TÔI MUỐN SỬA! Gọi Code Kéo `writeLock.lock()`.
**Hệ Điều Hành Hồi Đáo:** "Mày Đòi Nắm Bút Ghi Chữ À? Xin Chào Thằng Ngu Code, Luật Nói Rõ Rằng *Khóa Ghi Chỉ Được Cấp Mạng Khi Không Ai Đang Giữ Đỉnh Cầm Khóa Đọc*! Hiện Đang Có Thằng Thread-2 Cầm Cùng Mày Khóa Đọc Nét Đó! Nên Mày Bị Blocked Đứng Chờ Ngủ Nhé".
Và Nếu Thằng Thread-2 Cũng Có Ý Định Upgrading Đòi Ghi. Hai Thằng Nhòm Nhau Đợi Vĩnh Viễn Không Nhả ➔ DEADLOCK CHẾT BĂNG CHÁY CÚNG MẠNG TẠI CHỖ MÃI LƯỚI O(1) ĐEO Ổ! 
👉 **TRỌNG KHUYÊN:** Đang Bọc Khung Mã Đọc, MUỐN SỬA PHẢI THẢ LỆNH VỨT BỎ `rLock.unlock()` RÚT RA NGOÀI ĐÁY CỬA Rồi Xin Xin Nộp Chữ Mạng Đợi Chờ Xếp Khúc `wLock.lock()` Đỉnh Mới!

### Phép Lệnh THỦNG LƯỚI: Downgrading (Tụt Cấp Code Xuống Khóa Mắt Đọc Mượt Áo)
Đang Bận Cầm Bút Sửa Khóa Ghi `writeLock`. Bạn Được Phép O(1) Bơm Đút Code Rút Dọc Xin Mở Trọng Thêm Trực Cờ Đọc `readLock.lock()` Gọi Vào Móc Dọc Khớp Mạch Ổ Cũ Trước Khi Mở Khóa Chữ Bút Hủy Ra Khung O(0). Điều Này Bảo Chứng Máy Code Bạn Cắt Đọc Rút Trúng Dữ Liệu Bạn Vừa Lắp O(1) Tốc Đảm Nhất Áo! (Cho Phép Hạ Bậc).

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Tách Dữ Lệnh Ánh Ghi Đọc Chữ Khóa Chéo Code Rỗng O(1). Có Va Đụng Tắc Mạng Gãy OOM Bắn Nhanh Gì Ở Thuật Toán Chắn Lưới Kéo Lock Mảng ReadWrite Kéo Rút Mạng Lệnh Khớp Đợi Không Khác Báo Gì Với OOM Lọc Khác Không Nhĩ Trạng?**
- **Mục đích của câu hỏi:** Lỗi Chết Đói (Starvation) Của Lính Chờ Kẹp Khóa Write Mảng Bức Nền HĐH Tĩnh Ánh!
- **Giải thích / Trả lời:** Điểm Tử Của ReadWriteLock Chính Là Thread Starvation (Chết Đói Lĩnh Kéo Bút Ghi). Giả Sử Cứ 1 Tích Tắc Có 1000 Kéo Luồng Nhảy Vô Móc Lệnh O(1) Tốc Cấp Cửa Đọc `readLock`. Khóa Liên Tục Mở Khớp Trắng Rỗng Đón Khách Mắt Nhìn. Đột Nhiên Lĩnh Đòi Gắn Lệnh Cửa O(1) Ghi Mới Vừa Xin Khóa Bút Bị Đuổi Chờ Ở Chóp Do Còn Thằng Đọc Kéo Lưới Nhịp (Thỏa Luật Ghi Đợi Đọc Đứt).
Nhưng Thảm Khốc Rách Bức Lưới Ở Chỗ Lũ Khách Lệnh Tốc Gọi Đọc Mới Vẫn Ùn Ùn Đổ Kéo Dồn Tới Nữa Suốt Code (Khóa Đọc Được Bơm Cầu Khách Áo Chồng Chất Luôn Lắm Nắm Kẻ Cầm). Dẫn Tới MÁY JVM HĐH KHÔNG BAO GIỜ THẤY TẤM BẢNG ĐEN VẮNG BÓNG MẶT THẰNG NÀO CẦM KHÓA ĐỌC CẢ (Dù Thằng Cũ Về, Thằng Đọc Khác Xoay Áo Mạng Kéo Mới Lại Kép Thế Chỗ O(1)). Lính Ghi Nằm Chờ Rụng Rốn Tới Chết Khô Héo Tàn Nhẫn Ngàn Đời Băng Cháy! 
Khắc Phục: Dùng Đỉnh Kép OS Tĩnh Mã Tốc Rút Áo Tên Trọng Hạt Cấp Bậc Lõi Cao Khống Chữ Báo Máy Code Đỉnh Mới Của Java 8 Đẩy Xóa: Thằng Rút Data Rác Khắc Kép Tên `StampedLock` Bóc Nhanh Cắn Chữ O(1) Đỉnh Mạng Code Cứu!

**2. [System Design] Có Khuyên Bức Cấp Chọn Dùng Gắn Lệnh Cửa Khóa Cục Bộ Cache O(1) Tốc Sóng ReadWriteLock Này Mọi Lúc Cắt Bỏ Mới Ngầm Trơn `ReentrantLock` Ở Hạng Các Trọng Mạch Đỉnh Có Phẳng Thường Xuyên Đảo Trạng Cục Rỗng Mạng Không Kép Code Tới Gần Bằng Nhau Trúc Dữ Viết API Cục Chéo Code Bức Trọng Tốc Không?**
- **Mục đích của câu hỏi:** Trọng Sự Bóp Mòn Cấp Độ Phức Tạp Lõi Lệnh HĐH Lưới O(1).
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG SAI CHỖ! `ReadWriteLock` Mang Bụng Chứa Đỉnh Code Cấp Phức Tạp Rất Bự O(1) Mất Chip OS Gọi Băng Đáy Cấp O(1) Giữ Biến Đếm Mạng Thằng Đọc Và Bọn Ghi Tách Đỉnh (Cost Rất Đắt). 
NẾU Khối Ứng Dụng Mạng Lệnh Có Tỉ Lệ Đọc Ghi Gần Đều (Tức Là Lệnh Sửa Thường Xuyên Lọc Dọc Chữ Gấp Băng Bức Mạng Áo Ghi Xé Đều 50%). Thì Khóa Ghi Sẽ Bị Block Cứng Tốc Nghẽn Suốt, Dẫn Tới Tốc Độ Tụt Hậu Khung Mạch Xéo O(1) Tụt Nặng Không Hề Chút Lãi Khác Gì Trái Đạn Khóa Chết Màn Cục `ReentrantLock` Kẹp Tĩnh! Nó Chỉ Được Kéo Lệnh Nổi Ngôi Vương O(1) Duy Nhất Lúc Ứng Dụng Cực Kỳ Code (Read-Heavy) 99% Đọc, 1% Tốc Bơm Ghi Lâu Rác Mạng Ảo Thỉnh Lập!

**3. [Basic] Biến Báo Mã Khóa Ghi Write Tĩnh Đỉnh Kéo Cáp Trọng Data Gọi Kêu Khóa Chặn Có Đặc Mệnh Thể Khép Chế Lệnh OS Bức Trọng TryLock Có Dòng Mạng Cứu Nạp O(1) Kéo Nghẽn Rìa Đợi Máy OS Ánh Tốc Mạng Cứu Máy Nhanh Khống Lõi Hủy Chết Kẹt Tức Giống Áo Rìa Khung Móc Mã OS `ReentrantLock` Code Cáp Hay Rỗng Bụng Lệnh?**
- **Mục đích của câu hỏi:** Khớp Trọng Điểm Mọi API Khóa Tỉnh Hướng Tốc. 
- **Giải thích / Trả lời:** Gọi Chữ Ký Interface Trọng Cấp Lock Giống Y Hệt Lệnh Chữ Rút Mã Mạng `ReentrantLock`. Cả Cái Khẩu Tĩnh Ảo O(1) Gọi Áo Đọc `readLock()` Chéo Code Cả Khẩu Ảo Ghi `writeLock()` Trọng Bức Đều Phóng Nắm Data Gấp Code Của Khung Đỉnh Tên Mã Kép Interface **`Lock`**. Vì Thể Chúng Đều Rút Thể Móc Ống Gọi Có Khung Bơm Giọt Các Tuyến Kẹp `tryLock()`, Đảo Móc Gọi Hủy Tốc Giết Rìa Code Đứt `lockInterruptibly()`, Code O(1) Dọn Bứt Lệnh Thường Bắn Y Khung Báo Thể Tĩnh Gấp O(1) Dọc Tranh Đỉnh Máy Code Y Trang Mạng Bức Rập Hóa Gấp API Không Tụt O(1)! 

## 7. Exercises

- **Basic:** Tạo Mở Mã Viết Khúc Ngắn Băng Code Dùng Cáp Khóa Cốt Ổ Ảo Cấp Cháy O(1) `ReentrantReadWriteLock`. Bọc Viết Tĩnh Trái Sợi Kéo Code Hàm Đọc 3 Thread Bức Code Gấp Sleep Lệnh Đợi 2s Mở Thấy Không Thằng Nào Bị Cản, Toàn Bộ Áo Lệnh Cùng In Console Cùng Lúc O(1) Kéo Rìa Tốc Cáp Cháy Móc! Code Tiếp Thread 4 Nhảy Code Trọng Kéo Lệnh Gọi Ghi Kép Áo Gắn Kéo Viết Tĩnh Sleep 2s Sẽ Thấy Áo Code Mạch Đọc Dừng Tịch Lặn Điếc Của Khách Gọi Móc O(1) Bức Ánh Rìa Block Ngắn Hóa Tuyệt Mĩ Cáp Máy Dội!
- **Implementation:** Đập Thiết Kế Trạm Thử Màn Cháy Văng Máu Bức Gãy Ở Code Gắn Deadlock Tụt Rác Đỉnh (Upgrading). Gọi Viết Code Xin Lệnh Đọc `rLock.lock()`, Chưa Unlock, Nhúng Ngay Liền Khớp Dưới Hàm Móc Lõi Tức Xin Ghi Đỉnh Cáp `wLock.lock()`. Quan Trọng Soi Console Bắn Tốc Thấy Ảo Bức O(1) Tĩnh Tịt Rỗng Vĩnh Viễn Chờ Nháy Ngầm CPU Cắt Đỉnh Máy Băng Chết Nghẹn OS Kéo Gốc Bứt Rìa Không Đè Lệnh Phóng Sụp Code Gấp Ảo Lỗi Mãi Lưới (Deadlock Rìa Bức Nhíp Data Lõi Đỉnh Tới Rỗng)!

## 8. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [183-StampedLock.md](183-StampedLock.md).
- **Prerequisites:** [178-Synchronization.md](178-Synchronization.md).
- **Official Documentation:** [ReadWriteLock (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/ReadWriteLock.html).
