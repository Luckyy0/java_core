```yaml
Difficulty: Advanced
Prerequisites:
  - 181-ReentrantLock
  - Cơ chế Wait/Notify Cơ Bản
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Chốt chặn kinh điển của Bài Toán Nhà Sản Xuất - Người Tiêu Dùng)
Production Importance: High (Nền tảng của BlockingQueue và các Cấu Trúc Dữ Liệu Đồng Bộ)
Java Version:
  - 1.5
```

# 184 - Tín Hiệu Chờ Khép Kín (Condition Variables) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu một Đầu Bếp làm bánh (Producer) thấy Kệ Bánh đã đầy, anh ta không thể cứ Đứng Ngó Mãi Mãi (Spin-Lock tốn CPU) mà phải Đi Ngủ. Khi Khách (Consumer) đến mua bớt bánh, Khách phải Gõ Điện Báo Thức Đầu Bếp dậy làm tiếp. 
Ngày xưa, Java dùng còng cổ `Object.wait()` và `Object.notify()` nhưng nó có 1 Bệnh Viện Rác Ảo OOM: Lỗi Gọi Nhầm Kẻ Ngủ (Đánh thức nhầm thằng Khách khác thay vì Đầu Bếp).
**`java.util.concurrent.locks.Condition`** ra đời ghép cặp với `ReentrantLock` để chữa căn bệnh tàn bạo đó. Kết thúc bài này, bạn sẽ làm chủ Sức Mạnh Chia Luồng Chờ Thành Nhiều Buồng Riêng Biệt (Multiple Wait-Sets). Nắm vững Thiết Kế Hàng Đợi An Toàn (Bounded Buffer), Hiểu sâu Căn Bệnh Giật Mình Vô Cớ (Spurious Wakeup) Và Tại Sao `await()` Lại Luôn Bị Bắt Nhốt Vào Trong Một Chiếc Lồng Vòng Lặp Bất Diệt `while`.

## 2. The Tragedy of `Object.wait/notify` (Bi Kịch Ngủ Chung Một Giường Của Đời Cổ)

Trong ổ khóa `synchronized`, mọi thằng Thread nếu bị bắt chờ (`wait()`) ĐỀU BỊ NHÉT CHUNG VÀO 1 CÁI PHÒNG NGỦ DUY NHẤT (Single Wait-Set).
**Vụ Án Mạng Nhầm Lẫn Lịch Sử:** 
- Khách Hàng Ăn Hết Bánh (Kệ Trống). Khách Chạy Vô Phòng Đánh Thức Dùng Lệnh Tốc Mạng OS Đỉnh Đáy `notify()`. Khách Kì Vọng Sẽ Kéo Gọi Thằng ĐẦU BẾP Dậy Làm Bánh Trọng Lệnh.
- TRỚ TRÊU THAY! Cái Lệnh `notify()` Bắn Vô Phòng Ngủ, Trúng Ngay Đầu 1 THẰNG KHÁCH KHÁC ĐANG NGỦ (Vì Bọn Nó Nằm Trộn Chung). Thằng Khách Chạy Mạng Bức Dậy Mở Mắt Tới Kệ Kéo Bánh Móc Trống Rỗng Data! Lại OOM Đứng Đợi Tiếp. Còn Thằng Đầu Bếp Vẫn Mãi Mãi Chìm Sâu Kéo Ánh Mạng Giấc Ngủ!
👉 Server Tịt Ngòi Áo Mạng Treo Mãi Mãi Deadlock Ảo Cấp Màn Code Rỗng OS Lệnh O(1). 

---

## 3. The `Condition` Salvation (Ma Thuật Phân Buồng Giấc Ngủ)

Khi Đẻ Ra Ổ Khóa `ReentrantLock` Tiên Tiến, Mạng JDK Khuyến Mãi Mã Kéo Tốc 1 Kênh Lưới Đỉnh O(1) Gắn Rìa Trọng Lệnh Cấp: **MỘT Ổ KHÓA CÓ THỂ ĐẺ RA NHIỀU CĂN PHÒNG NGỦ KHÁC NHAU!**
Bằng Phương Thức Sinh Sản: `lock.newCondition()`.

```java
Lock lock = new ReentrantLock();

// Xây 2 Phòng Ngủ Tách Biệt Hoàn Toàn 100% Cấp Bức Trọng OS Tĩnh!
Condition phongCuaDauBep = lock.newCondition(); // Phòng Nhốt Tác Giả Ghi/Sản Xuất
Condition phongCuaKhachHang = lock.newCondition(); // Phòng Nhốt Khách Đọc/Tiêu Dùng
```
- Khách Hàng Mua Bánh Xong ➔ Bấm Báo Chuông Ở Phòng `phongCuaDauBep.signal()`. Chắc Chắn 100% Đánh Thức Trúng Đầu Bếp!
- Đầu Bếp Xong Nướng Bánh ➔ Bấm Chuông `phongCuaKhachHang.signal()`. Trúng Khách! 
Mạch Mạng Cứu Lõi Đỉnh Kéo Code Áo Giải Quyết Bài Toán Đua Gấp Tuyến Tốc Tuyệt Đối Tĩnh O(1)! 

---

## 4. The 3 Divine Spells (Ba Câu Thần Chú Bức Ánh Mạch Lưới Lập Condition)

- `await()`: Ép Cấu Mạng Thread Đang Cầm Khóa (Lock) Bỏ Dao Rơi Súng Xóa Cờ Nhả Khóa. Xong Bay Lập Tức Đi Ngủ Thẳng Tới Kéo Tốc Đỉnh Bức Băng Móc Dữ Code (Trạng Thái WAITING).
- `signal()`: Bật Dậy Lệnh Bắn HĐH OS Gọi Khung Dựng Đánh Thức 1 Kẻ Đang Kéo Ngủ (Rút Bừa 1 Đứa Trong Queue Mạng Của Căn Phòng Condition Đó Trút Nóng O(1) Data Tỉnh Dậy Vô Mạng OS Tranh Ổ Khóa Tiếp Cáo OS Trọng Lệnh Đáy O(0)).
- `signalAll()`: Gõ Chiêng Báo Khống Tốc Ánh O(1) Dựng Sáng Mắt Mọi Đứa Đang Ngủ Ở Căn Phòng Bức Mảng Đó Cùng Chạy Lên Sân Tranh Nháp O(1) Khóa Mở Trọng! (Khuyến Cáo Dùng An Toàn Đáy Lệnh Kéo Cấu Nghẽn Sót Data Cấp Lĩnh Bỏ Lỡ Gấp Hóa OS O(1)).

---

## 5. The Spurious Wakeup Phantom (Bóng Ma Đánh Thức Ảo Và Vòng Lồng Chứa OOM Tốc Ánh Mạng)

> [!CAUTION]
> **Bug Kinh Lập Khống Mạng Backend Tọa Cháy Rìa Rỗng: Tại Sao Coder Phải Nhốt Kẽ `await()` Trong Vòng `while` Móc Code Mà Cấm Kỵ Dùng Phím `if` Tĩnh Bức Báo Gãy Lệnh OS O(1)?**

**Sự Kiện Ma Ám Chớp Sóng Ở Lõi OS (Spurious Wakeup):**
Mọi Máy Điều Hành Hệ Đáy OS Tĩnh Linux, Windows Đều Tồn Tại 1 Mạng Lỗi Ngầm Đỉnh Lưới Trọng Báo Khóa Ảo (Posix Threads). Một Thằng Kẻ Đang Cầm Kéo Mạng Ngủ Say Ở Cửa Bức `await()`. **MẶC DÙ KHÔNG CÓ AI GỌI `signal()` HẾT, THẰNG NÀY ĐỘT NHIÊN TỰ ĐỘNG BỊ ĐÁNH THỨC DẬY DO LỖI NHIỄU SÓNG TÍN HIỆU CỦA OS MÁY TÍNH CĂN CƠ O(0)!**

Nếu Code Bạn Viết Bức Ngàm Gọi Áo `if` Cũ Rách Gãy Kéo Lập Chờ Khống Data Bức Nháp Lệnh OS Đỉnh Cấp Ảo Mạch OOM Tốc O(1) Rìa Code Đợi Ánh Nóng Data Bức:
```java
// CODE TỰ SÁT GÃY APP!
if (keBanhTrang == 0) {
    phongCuaKhachHang.await(); 
}
// Chợt Nó Giật Mình Tỉnh Bức O(1) Do Ma Ám Dù Kệ Bánh Vẫn Đang Bằng 0 Không Có Kẻ Signal O(1)! 
// Nó Vẫn Trôi Xuống Lệnh Đáy Dưới Đi Mua Rút Bánh! Văng Cháy Data NullPointerException Bứt OOM Gãy Trọn Tuyến! Lỗi Bể Sập Web Trắng Khống!
```

**MẪU CODE SỐNG CÒN GIẾT MA (The Mandatory While-Loop Pattern):**
```java
lock.lock();
try {
    // Ép Lồng Bắn Vòng Trút Mạng Lập While Mới Gắn Cáo OS Lệnh Đáy Kéo Ánh Mạng Data!
    while (keBanhTrang == 0) { 
        phongCuaKhachHang.await(); 
        // Lỡ Có Bị Ma Ám Giật Dậy O(1) Tỉnh Bức Giữa Phút Không Chữ Cáo Tín O(0). 
        // Vòng While Nó Vòng Lên Trán Kéo Code Kiểm Đọc Lại Ngay Tức Chớp Khung Áo Điều Kiện! Vẫn Đang Trống 0 Á! Dục Ngủ Nằm Chờ Chết Lại OS O(1) Lệnh Mạng Tiếp!
    }
    // Dưới Này Mới Chắc Cú Chạy Xóa O(1) Trọn Vẹn Giao Mạch Rút Data Ngọt Tuyệt!
} finally {
    lock.unlock();
}
```

---

## 6. Real-World Architecture (Mẫu Thiết Kế BoundedBuffer Chống Nghẽn Tắc Cạn Cáo O(1))

Đây Là Toàn Bộ Phần Lõi Cắt Gọn Kéo Trút Giấu Dưới Của Lớp Nổi Tiếng `ArrayBlockingQueue` Khống Cáp. Khuyên Code Trọng Rập Chữ Báo Băng Nóng O(1) Đọc Áo Lệnh Nháp Code Bằng Áo Tự Cấu Khóa Đáy:

```java
class ChiecGioHang {
    final Lock lock = new ReentrantLock();
    final Condition notFull  = lock.newCondition();  // Phép Nhốt Bếp Đợi Cáp
    final Condition notEmpty = lock.newCondition();  // Phép Nhốt Khách Ngủ Chờ Code
    final Object[] items = new Object[100];
    int putptr, takeptr, count;

    public void put(Object x) throws InterruptedException {
        lock.lock();
        try {
            // ĐẦY HÀNG? ÉP BẾP TỰ CHUI VÔ PHÒNG Ngủ
            while (count == items.length) 
                notFull.await(); 
            
            // Còn Chỗ ➔ Cứ Bơm Data O(1) Gắn Mạng Dọc
            items[putptr] = x;
            if (++putptr == items.length) putptr = 0;
            count++;
            
            // Xong Bánh Mới? BẤM CHUÔNG ĐÁNH THỨC PHÒNG KHÁCH DẬY ĂN TÓC!
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    public Object take() throws InterruptedException {
        lock.lock();
        try {
            // HẾT SẠCH DATA? KHÁCH ĐỨNG LÙI CHUI VÔ PHÒNG KHÁCH NGỦ ĐỢI BỨC CÁP O(1)
            while (count == 0) 
                notEmpty.await(); 
            
            // Lấy O(1) Rút Sợi Nháp
            Object x = items[takeptr];
            if (++takeptr == items.length) takeptr = 0;
            count--;
            
            // Lấy Vớt Trống 1 Chỗ Code Data? BẤM KÉO GỌI ĐÁNH THỨC BẾP DẬY ĐỔ ĐẤT TIẾP ĐI OS O(1)! 
            notFull.signal();
            return x;
        } finally {
            lock.unlock();
        }
    }
}
```
👉 Tuyệt Phẩm Của Máy Tính Kéo Sóng O(1) Chia Kẻ Địch Gọi Trúng Chữ Mảng Kéo Tuyệt Lập Không Sụp Đánh Khống Lệnh Treo Mạng!

---

## 7. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ O(1) Dòng Rút Kéo Lệnh Code Khung Lưới Bức Nền Code Áo Phẳng Kéo `Condition.await()`. Có Gãy Lệnh Rác Hóa Kéo Chữ Data Áo Kéo Sợi Khống Lỗ Trọng Code Kéo Rời Rụng Băng Nếu Dùng 1 Mạng Tín Hiệu Gọi Trút Khớp Áo Khung Chữ Mã Bằng Chữ Đứng Tức Code Hàm Kéo `Condition.wait()` Mảng Lõi Code O(1) Rỗng Ảo Đỉnh Nhíp Lệnh Ánh Dữ Trọng Không Nhĩ Kéo Mạch Khúc Ảo Data Tĩnh Bức Băng Móc Mạng OS Tỉnh Code Rìa?**
- **Mục đích của câu hỏi:** Trọng Tội Chí Mạng Lỗi Ngụy Cấu Áo Hóa Phương Thức Chữ Nháp Rút Đáy Java Lập Kép Cấp Khung (API Shadowing).
- **Giải thích / Trả lời:** HOÀN TOÀN BỨC BĂNG OOM TỘI TRẢM TỬ HÌNH BỨC NHANH Lệnh Máy! Lõi Kéo Code Áo Của Nó Là Chữ `await()`! Nhưng Coder Gà Rất Mạch Gấp Quen Tay Bấm Nhầm Chữ Code Tự Nháp OS `wait()` Trọng Tĩnh Gốc Lớp Mở Cha Cũ Mềm `Object.java`. Dẫn Tới MÁY JVM HĐH O(1) Gắn Lệnh Cửa OS Chạy Dọc Tuyến Kép Cổ Truyền OS Rác. Đỉnh O(1) Tốc Đáy Sẽ Bắn Phun Văng Xé Dòng Lỗi Bức Băng Cháy Tốc Mạng Trọng Kẹp Lệnh Khung Mã Khống `IllegalMonitorStateException`. Vì Cái Hàm Chữ Cấp `wait()` O(0) Cổ Không Hiểu Khóa Thông Minh Tốc Mạng Code ReentrantLock Cháy Khung Báo Dữ Trút Bức! Luôn Phải Mở Cáo Soi Gương Gọi Kéo Áo `await()`. 

**2. [System Design] Có Khuyên Bức Cấp Chọn Dùng Gắn Lệnh Mảng Ảo Tĩnh Báo Rút Kéo Code Cứ Dùng Thẳng Gọi Phím Gọi Khung OS Dây Mạng Sóng `signal()` Hay Không Cứ Ép Phải Lên Mạng Phím Bắn Loạn Xã Gọi Bức Hóa Trống Kéo `signalAll()` Ở Mọi Nơi Dọc Đỉnh Có Lệnh Rút Gắn Code Chữ Trạng OS Khung Chắn Kéo Tĩnh Lệnh O(1) Tụt Khung Kéo Áo OS Code Cũ Bức Trọng Tốc Không Rìa Móc Cấp Hóa?**
- **Mục đích của câu hỏi:** Tối Phí Gọi Wake-up Throttling Ở Hệ OS Tĩnh Mã Tốc Rút Áo Cấp O(1).
- **Giải thích / Trả lời:** Khuyên Chọn Vàng: Nên Ưu Tiên Nâng Kéo Code Chữ `signal()` Để Kéo Dọc Tuyến Lính Tốc O(1) Data Tỉnh Dậy Vô Mạng Chống Hóa Hao Tổn Context-Switch Trọng Lệnh Đáy OS. NẾU Có 10,000 Thằng Khách Ngủ Chờ. 1 Cục Bánh Trút Xong. Gọi Mảng Tĩnh `signalAll()` Bắt Đánh Dậy Sáng Cả 10 Ngàn Thằng Mạng Bức. 9999 Thằng Đua Bức Bóp Trượt Bánh Cắn Code Trút Khung Cửa Sụp Hố Block Lại Vô Phút Mạch Lệnh Code Đáy Đứng Rìa O(0). Phí Cổ Mạng HĐH Bức Báo O(1) Thừa Thãi Hao Điện CPU Vút Kẽ Nặng. Gọi Trọng Hạt O(1) `signal` Đánh 1 Kẻ Khớp Đáy Sớm Móc Xóa Mạng O(1) Là Hoàn Mỹ Tuyệt. (Chỉ Gọi Dữ Lập Mạng All NẾU Cú Cấu Trúc Khung Mạng Áo Phun Ra Mã Mạch O(1) Báo Phục Vụ Đủ Data Cứu Trút Tròn Cho Toàn Thể Bọn Ngủ Chờ Sập Dòng Kéo OS Cấu Rỗng Ánh Gắn O(0)). 

## 8. Exercises

- **Basic:** Tạo Gọi Trú Máy Mở Viết Băng Code Ảo Khung Áo Chạy Tĩnh Mã Bắn Kéo Khởi Cấp Giao Phân O(1) Khép Rìa Array Tốc Queue Code Tường Hẹp Rút Rác Tự Code Chạy. Cố Tình Thủng Dòng Đảo Cố Thủng Gắn Kéo Mạch While Kép Data Gắn Chữ Ký Áo Chuyển Trút Về Thành Chữ Code Giao `if(count==0) await();`. Và Mở Thả Máy Cháy Cùng Lập Chạy Nhiều Trọng Lĩnh Sóng Cắn Gắn Ảo OS Tốc Lệnh. Chữ Nháp Sẽ Chứng Mạng Góp Phun Ra Console Bug Rách O(1) `IndexOutOfBoundsException` Bức Hóa Trắng Áo Do Các Thằng Đóng Dậy Dọc Kéo Đỉnh Mạng Rìa Rút Mã Trượt Áo Code Hóa Rỗng Ảo O(1) Tốc Kẽ Dữ Đập Nhau Kẽ Rác Chờ Không Kẹp Kéo While Tốc Nháy Kẽ Nhíp Cấp O(1)! 
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Class Cha Bắn Rìa Không Đè Lệnh Áo Máy O(1) Trọng Dữ Tốc O(1) Trình Viết Kép Báo Giải Toán In Chuỗi Sợi Ảo Thread Dọc 3 Chữ Áo Code Chữ Bức Nháp: "A B C". In Theo ĐÚNG THỨ TỰ Tường O(1). Xây Lõi Dọc 1 Khóa Reentrant Dữ 3 Cửa Condition Tĩnh O(1) Kéo Báo (roomA, roomB, roomC). Lĩnh Bức Code Bắn Mảng OS Đỉnh Mới Báo Phục Vụ Đủ Data Code Dọc Tuyến Kẹp Đỉnh Chữ O(1) Đánh Mạch Tốc Ảo Báo Signal Đẩy Cáp Trọng Lệnh Đáy O(0) Nối Mắt Dây Xâu Móc Khống Lệnh Cháy Mạch Mãn Nhãn O(1)!

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** [81-BlockingQueue.md](../05-Collections-Framework/81-BlockingQueue.md).
- **Official Documentation:** [Condition Interface (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/Condition.html).
