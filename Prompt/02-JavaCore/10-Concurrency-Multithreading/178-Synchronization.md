```yaml
Difficulty: Basic
Prerequisites:
  - 166-Creating-Threads
  - Memory Model Basics
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High
Production Importance: High (Móng nền của độ tin cậy dữ liệu)
Java Version:
  - 1.0 (Gốc Cấp Máy Từ Đời Cổ)
```

# 178 - Khóa Đồng Bộ Monitor (Synchronization) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn có 1 tài khoản Ngân Hàng 100 Đồng. Ở Hà Nội, Vợ rút 100 Đồng qua App. Cùng đúng 1 tích tắc đó ở HCM, Chồng quẹt thẻ mua iPhone 100 Đồng. Nếu Hệ thống Ngân hàng Tối Ưu Tốc Độ mà không chặn dữ liệu, cả 2 sẽ rút thành công và Tài khoản Rớt Âm -100 Đồng (Ngân Hàng Vỡ Nợ!). Hiện tượng đó gọi là **Race Condition** (Điều Kiện Va Chạm Máu).
Để Giết chết Race Condition, Cụ tổ Java 1.0 đã nhúng thẳng vào trái tim Ngôn ngữ một Chữ Ma Thuật: **`synchronized`**. Kết thúc chương này, bạn BẮT BUỘC phải soi rõ Mắt Thần xem cái từ khóa Nhỏ Bé này Cầm Vật Thể Gì Đi Làm Ổ Khóa (Monitor Lock), Phân biệt Rạch Ròi Cửa Mở Trái Giữa Khóa Trực Tiếp (Instance Lock) Và Khóa Mẫu Hình Cấp Tĩnh (Class Lock).

## 2. Race Condition: The Root of All Evils (Tội Ác Của Không Gian Chia Sẻ)

Mọi biến (Instance Variable / Static Variable) Nằm Tại Vùng Heaps (RAM Mở) Đều Là Cục Đất Xúm Nhau Vào Lấy.

```java
// Mã Code Cực Kì Chết Người:
public class BankAccount {
    private int balance = 100;
    
    // Hàm Đọc Trích Rút Code Dài Kéo
    public void withdraw(int amount) {
        if (balance >= amount) {      // Điểm Chết Số 1
            Thread.sleep(100);        // Mô Phỏng Mạng Lát Lỗi Giây Chớp Chờ CPU Rớt 
            balance = balance - amount; // Điểm Chết Số 2
        }
    }
}
```
**Bi Kịch Rách Bộ Nhớ:**
1. Vợ (Thread 1) Chạy Tới Điểm Bóp 1: So Kép Thấy `100 >= 100`. Hợp Lệ! Trạng Mạch HĐH Cướp Bọc Điện Cắt Bụp Tạm Dừng Thread 1.
2. Chồng (Thread 2) Lao Vào Cắn Rách Điểm 1: Cùng Lúc Thấy Tiền Vẫn Bằng 100 (Vì Vợ Chưa Kịp Trừ Cắt Biến Đáy). Rút Tiếp: Hợp Lệ!
3. Điện Thread 1 Và 2 Đều Xõa Tức Bắn Cắt Nối Chạy Thẳng Điểm Số 2: Kéo Mất Sạch Balance Hai Lần Rơi Rụng Còn Tức -100! 

👉 **Thuốc Chữa Duy Nhất:** Xây 1 Cái Buồng Vệ Sinh Cho Đoạn Code Này! Ai Vô Bấm Chốt Kéo Cửa (Lock) Lại Khóa Kín Bên Ngoài. Đứa Thứ 2 Tới Gõ Cửa Đứng Khóc Tràn Mắt Cờ Chờ Khi Nào Đứa Trươc Xong Thả Bức (Unlock) Mới Được Vô Giao Thức (Tính Tuần Tự O(N)). 

---

## 3. The Monitor Lock Concept (Ai Giữ Chìa Khóa Vàng?)

Bạn Viết Chữ `synchronized` Chỉ Là Khai Báo Biển Cấm. Nhưng MÁY Ở ĐÁY Phải Dùng **1 VẬT THỂ VẬT LÝ (Object)** Để Khóa Kẹp Bấm Cửa Tường. Vật Thể Này Gọi Là Ngàm Mốc **Intrinsic Lock (Khóa Nội Tại)** Hay **Monitor Lock**.
Tất Cả Khối Class Object Trong Ngôn Ngữ Java Tự Đáy Lõi (Gốc Móng `Object.java` Và C++) Đều Giấu Kín Dưới Bụng Một Mốc Mã Khóa Gấp Ảo (Tạo Tụ Ngầm Ở Dãy Header Tức Object Header Nhúng Phím Đỉnh C Của JVM).

Luật Đồng Bộ Tức Là Mọi Thằng Lính Thread Phải Móc Cái Ổ Khóa Từ Chiếc Cổ Của Cùng 1 Object Cụ Thể Thì Mới Chặn Khép Ép Băng Nhau. (Nếu Khóa Khác Object Tức Là Chạy Khác Buồng Vệ Sinh ➔ Vẫn Văng Bắn Bug Tốc Như Chết!).

---

## 4. The 3 Weapon Forms (Ba Cách Xoay Xây Buồng Khóa)

### 1. Khóa Trực Diện Hàm Cá Nhân (Synchronized Instance Method)
```java
public synchronized void withdraw(int amount) {
    // 1 Buồng Rút Tiền...
}
```
- **Ổ Khóa Của Nó Là Ai?** Nó Bốc Ngay Bản Thân Cái Object Đang Chứa Hàm Nó (**`this`**). 
- **Chặn Kiểu Gì?** Nếu Thread-1 Gọi Hàm `withdraw()` Mạch Trên Object A. Nó Khóa Sập Ổ A. Thì Thằng Thread-2 NẾU TRUY CẬP VÀO CÙNG OBJECT A Sẽ Bị Kéo Đứng Sập Cửa Block Chờ Lì Ở Ngoài. NHƯNG, Nếu Thread-2 Truy Cập Vô 1 Khối BankAccount Rỗng Mới Toanh (Object B), Thì Không Ai Cản Ai Cả. Mượt Song Song. (Ví Dụ 2 Tài Khoản Riêng Nhau Thì Phải Cho Rút Đua Khác).

### 2. Khóa Hàm Cốt Tĩnh Không Gắn Thực Thể (Synchronized Static Method)
```java
public static synchronized void printBankName() {
    // Giao Trút Cảnh Toàn Chi Nhánh...
}
```
- **Ổ Khóa Lắp Gì Điểm Tĩnh Này Có Data Nào `this`?** Nó Không Thể Gọi `this` (Hàm Chớp Static Rỗng Nền). Nên Mạch Java Chốt Luôn Ngàm **Lấy Trực Diện Tờ Giấy Chứng Minh Thư (Cục `Class` Tức Là Thằng `BankAccount.class` Móng Góc Hệ JVM)** Ra Làm Khóa!
- **Sức Hủy Diệt Cấm Địa Chặn:** Gắn Lệnh Ở Đây Là SÁT THỦ TOÀN CỤC MÁY CHỦ. Dù Bạn Có Đẻ Tới 10,000 Tài Khoản (Object A B C D...), Thì Tất Cả Hàng Vạn Object Đó Vẫn Cùng Phải Qụy Gọi Nhìn Về Đỉnh Cùng 1 Mắt Lưới Duy Nhất `BankAccount.class`. Nên Có Triệu Thread Đòi Đọc Bảng Chữ Static Này Đều Bị Đè Nghẽn Tắc Xếp Lò Tuần Tự (Chặn Ngưng Sức Mạng O(1)). Cực Nặng Hạn Chế Xoáy OOM CPU Tụt Tốc.

### 3. Vòng Khoanh Tường Điểm Yếu (Synchronized Block) (Cách Tối Ưu Tốc Độ Vàng)
Gắn Chữ Lên Đỉnh Hàm Sẽ Bức Xóa Cửa Khóa Cả Chục Mã Dòng Tính Rác. Giữ Lì Khóa Trong Bao Phút.
Kỹ Sư Trải Nháp Khuyến Cáo: Tốc Block Cắt Ngắn Code!

```java
public void complexTask() {
    // Phần Việc Quét Trơn 1 Giây Không Đụng Data Tranh Chấp (Duyệt Cho Chạy Song Tuyến!)
    System.out.println("Tô Quét Mã Nháp Nhập Liệu");

    // Chỉ Tóm Khóa Tại Đáy Điểm Chết Gãy Bug!
    synchronized(this) { // <--- TỰ GÓC ĐỊNH MẢNH Ổ KHÓA CỦA MÌNH
        balance -= amount;
    }
}
```
- **Tốc Độ Xé Lưới:** Rất Nhanh Xoay. Giải Phóng Cửa Gốc Sớm Hút Rác!
- **Độc Tôn:** Bạn Có Thể Tạo Ra Quả Ổ Khóa Ảo Hoàn Toàn Tự Đóng Đỉnh `private final Object lock1 = new Object();` Và Nhét Code Vô Gọi Dây Để Tránh Ép Dùng Kẹt Cổ Lõi Trái Của Object Cha (`this`). Cách Này Bít Không Cho Kẻ Bất Kính Ngoài System Vô Tình Giật Khóa Object Cha Gây Treo Rỗng Chùm.

---

## 5. Reentrancy (Ma Thuật Tái Gia Nhập Ổ Rỗng)

> [!NOTE]
> Bạn Móc Ổ Khóa Vô Hàm A. Bên Trong Đáy Hàm A, Bạn Bơm Nút Chữ Gọi Hàm B. Hàm B LẠI BỊ DÁN BẰNG `synchronized` Bắt Đòi Lại Cùng Ổ Khóa Đó Cửa Mở? CÓ BỊ TỰ MÌNH GIẾT MÌNH CHẾT DEADLOCK TREO CỨNG KHÔNG?

**Đáp án: KHÔNG HỀ!**
Mạng Lưới Lõi Java Trang Bị Đỉnh Kép Kéo Sợi Tín Hiệu Gọi Là **Lock Reentrancy** (Tái Gia Nhập Khóa).
Nếu Thread 1 Đang Cầm Trọn Ổ Khóa. Khi Nó Đi Thụt Vào Khúc Code Sâu Cũ Bức Hàm B Hỏi Lại Khóa, Hệ JVM Đếm Lõi O(1): *"Thằng Này Đang Đứng Kẹt Sẵn Ở Phút Gốc Mảnh Trong Rồi Móc Cái Gì Nữa!"*. Nó Trút Chữ Máy Bộ Nhớ Đếm Biến Đếm Mạch Khóa Trả Răng Tăng Lên: Đếm Counter + 1, +2. Khi Nào Hàm Xong Rút Khỏi Code Bớt -2, -1 Xong Thụt Về 0 Thì Chữ Vách Ổ Khóa Mới Phun Bật Mở Cửa Văng Nhả Giải Phóng Cho Đứa Phía Ngoài Kéo Vô Đáy. Mượt Hoàn Cứu Nhạc.

---

## 6. The Heavy Price of `synchronized` (Bức Cáo Ngục Treo Của Kỷ Nguyên Khóa OS)

Xưa Nay Bạn Nghĩ Dùng Tranh Là Sạch Bug Tốc Web An Bình? SÁI CỔ HOÀN TOÀN TẬP. Dùng Tín Đồ Khóa Tàn Nhẫn Ở Lớp Đáy Chứa 3 Mức Kẹt Máu:
1. **Context Switching Nặng OS Nửa Giây Lệch:** Thằng Lĩnh Thread 2 Chạy Tới Thấy Cửa Ổ Đang Đóng Khóa Chặt. Hệ Máy Ngừng Bắn Nó Ép Nhanh Rớt Văng Bắn Biến Dạng Nhét Hạt Vào Tình Trạng Hóa Bức Trắng Thạch: **`BLOCKED`**. Máy OS Phải Kéo CPU Lưu Bảng Mã, Hủy Động Cơ Bơm Trả Data Giấy Khách Nằm Im. Xong Tí Đứa Trước Mở Khóa, Hệ HĐH Lại Phải Điện Ép Đánh Báo Đập Nó Tỉnh Mạch Chạy Lên Kéo RAM Lại. Sức Đập Giật Rách Cấp Này Mất Gấp 100 Lần Cú Rút Thời Tính Số Thường Mã O(1). Gây Tốc Máy Cắn Nghẽn!
2. **Không Kháng Chém Giết Lệnh (Uninterruptible):** Nếu Bạn Bức Thread-1 Nắm Chặt Khóa Nằm Chết Ngủ Vòng Lặp Vô Tận OOM Lỗi Không Rút Báo Nút Nhả. Đám Lính Ngoài Cửa Xếp Mãi Đứng Sụp Khớp Chờ Cả 10 Năm Cứ Trơ Mỏ Ra Đó Không Có Phép Bắn Nút Trảm Lệnh Mạch Bất Kì Hàm Cancel Nào!

👉 Đây Là Trọng Lý Do Ép Máy Kỹ Sư JDK Chế Đỉnh Gãy Ra `ReentrantLock` Ở Cấp Cao (Phase Kế Tiếp Sẽ Phân Ngăn Trùng Bài Viết Sâu).

---

## 7. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Tách Sâu Hàm Khớp Đỉnh Có Tên Khóa Đóng Code Hàm Tức Nút `methodA()` Là `public synchronized void` Ráp Lỗi Nhịp Vòng Gọi Một Hàm Nháp Code `methodB()` Đáy Không Gắn Chữ Ký Synchronized Có Tên Cửa Chờ Gì Trống. Nếu Thread-1 Gọi Đang Nắm Móc Làm Nhịp Gõ Mở Xoay Bên Trong Khớp A (Cầm Chặt Góp Kính Khóa Ngàm Đỉnh Ngắn Mất Phút Lõi Object). Thread 2 Lắp Từ Ngoài Chạy Thẳng Quăng Vô Gọi Kêu Xóa Hàm Rỗng Mở Rút Cửa Code Rắn Gọi Nắm Trực Hàm B Được Không? Hay Bị Đứng Mốc?**
- **Mục đích của câu hỏi:** Trọng Cơ Khí Đụng Đầu (Monitor Contention Bounds).
- **Giải thích / Trả lời:** HOÀN TOÀN GỌI ĐƯỢC CHẠY BĂNG NĂM TỐC ÁNH SÁNG XUYÊN ẢO! Ổ Khóa `synchronized` Chỉ Bảo Vệ Đỉnh Dập Đóng Bịt Mắt Tường Những Cửa Hàm Điểm Trọng Gắn Móc Ngàm Khai Chữ Từ Khóa Bùa Chú Này Lên Nó! Hàm Khống Nào Viết Nền Trống KHÔNG GẮN `synchronized`, Nghĩa Là Chỗ Đó Lộ Thiên Chống Bóp Tường Mạch Công Cộng Vô Thể Băng. Thread 2 Nó Không Cần Trì Đợi Ai Nắn Bằng Tức Báo Khung Chìa Khóa, Nó Lao Thẳng Vào Chạy Hàm B Văng Trút Sợi Bug Mạng Lệnh Data O(1). Mọi Sự Hỗn Rác Bắn Cháy Thread-Safe Nằm Cụt Ở Sự Lưới Lọc Của Tay Coder!

**2. [System Design] Có Khuyên Chọn Dùng Khớp Khóa Tường Dài Tĩnh Trọng Chữ Mệnh Object Nháp Gây Kẹt Như Viết Bức Ngàm Gọi Áo Bụng String Tự Dựng: `private String lock = "KhoaHeThong"; synchronized(lock) { ... }`. Để Tiết Cấp Tự Định Lưới Chặn Mạng Có Cháy Rụng Lỗi Kép Khớp Tĩnh Khác Mảng Hay Mượt O(1) Tốc Hóa Bắn Độc Lập O(0)?**
- **Mục đích của câu hỏi:** Tối Khuyết String Pool Chết Trùm Lỗi Constant Gãy Mảng Cột Tĩnh.
- **Giải thích / Trả lời:** LỖI SẬP MÁY CHỦ SƠ CẤP CHẾT NẶNG NHẤT!! Nếu Bạn Dùng Khóa Tĩnh String Vỏ Kéo Chuỗi Literal Rỗng Lệnh "KhoaHeThong". Hệ JVM Tối Ưu Có Đỉnh Kho Chứa Rác String Pool Toàn Tập Máy Ngầm Gắn Khóa Chéo Code Tất Cả. Nghĩa Là Nếu Bạn Đắp 2 Mảng Hàm Khớp Lệnh Lưới Server API Rất Khác Biệt Rõ Chống Lập Sợi Chức Năng Bán Hàng VÀ Đóng Xếp Kho Chống Ở Các Class Tách Rời Trùng Tức Vô Tình Lưới Đánh Tên Gắn Tường Tĩnh Biến String Chung. LẬP TỨC 2 THẰNG ĐÓ ĐANG KHÓA CÙNG NHAU 1 CÁI Ổ TỪ TẬN STRING POOL GỐC ĐÁY JVM! Nghẽn Chéo Cực Mảng Nặng Deadlock Ngầm Vượt Giới Trọn Kẻ Mở Code (String Trắng Pool Kép Trái Tim Tĩnh Dội Tắc)! 
KHUYÊN: Cấm Dùng String Làm Khóa! Buộc Tạo Object Tách Tuyệt Trọng Trắng: `private final Object lock = new Object();` Chắc Cốt 100% Điểm Nền Xóa Ảo O(1). 

**3. [Basic] Biến Tĩnh Gốc Lớp Mở Dọc Phương Thức `public static synchronized void doSth()` Có Cản Nghẽn Gãy Đứt 1 Thằng Lính Cố Đấm Xin Dữ Gọi Vào Phương Thức Kéo Tường Chặn Lệnh `public synchronized void doOther()` Cùng Nằm Khớp Trong Mạng Object Nén Không Cùng Cấp OS Cửa?**
- **Mục đích của câu hỏi:** Phân Cấp Khóa Tỉnh Class Lock Vs Cắt Mốc Cột Instance Lock O(1). 
- **Giải thích / Trả lời:** KHÔNG CẢN MỘT TÍ NHỎ CHỚP NÀO! Băng Rỗng Thoát Tốc Song Song 100%. Bởi Vì Hàm Số 1 `static` Kéo Cắp Kính Ngàm Gọi Giữ Ổ Tĩnh Thẳng Kéo Mảnh Class Object (`Ví Dụ TênLà MyLop.class`). Trong Khi Đó Nút Gọi Kéo Khung Hàm Số 2 Giữ Móc Object Tạo Tức Rìa Dòng Cá Nhân Object `this`. Lắp Lệnh Dữ Lưới Hai Ổ Khóa Hoàn Toàn Xa Lạ Rời Tịt Không Hề Trùng Khớp. Lính Xin Trọng Ai Mở Khóa Đứa Nấy Thở Vượt O(1) Tách Xóa. Chống Kẹt Xó. 

## 8. Exercises

- **Basic:** Tạo Gọi Mã Object Code Sinh Trái Ngàm Dữ Liệu Bơm Biến Biến Toàn Cục Trọng Data Khống Chéo Cứng Ép Cắt Dòng Loop Mạng Nút Data Đỉnh Lặp 1000 Khung Cấm Code `c++` Khớp. Không Gắn Chữ Mã Kéo Synchronized. Chạy Đua Thả Cùng Song Đáy Lưới Hàm Băng 2 Thread Văng Tốc Cháy Số Gãy Báo Lỗi 1000 Bị Cướp Thiếu Hụt Chạy Còn Vết Có 1400 (Chống Chứng Data Race Rách Màn O(1)). Xong Kép Đập Chữ `synchronized` Vô Đỉnh Khung Cột Áo Trọng Mảng Đáy Bức Xem Lưới Rút Trả Kéo Ra 2000 Mượt Đỉnh Tuyệt Mỹ Móng Ảo! 
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Class Cha Cấp Đóng Trọng Lớp `Parent` Mở Hàm In Gọi `synchronized()`. Và Hàm Cha Bắn Gắn Tự Chấm Super Kéo In Code Kép Bụng Khống Gắn Khóa Chéo Móc Chữ Code Vào Vòng Trái Con Cắn Lệnh Kế Thừa Gắn Chống Tức Áo Mảng Cắt Lưới `Child`. Con Tự Gọi Hàm Nó Gắn Lệnh Cửa Cáp. Nhảy Vào Thấm Báo Tóc Gãy Vòng Văng Nhìn Chứng Lệnh `Reentrancy` Gốc Tự Gia Nhập Cửa Ảo Chạy Trơn Ngọt Mãi Lưới Hủy OS Khóa Phẳng.

## 9. References & Cross References
- **See Also:** [181-ReentrantLock.md](181-ReentrantLock.md), [180-Deadlock.md](180-Deadlock.md).
- **Prerequisites:** [165-Thread-Lifecycle.md](165-Thread-Lifecycle.md) (Trạng thái BLOCKED).
- **Official Documentation:** [Synchronization (Oracle)](https://docs.oracle.com/javase/tutorial/essential/concurrency/sync.html).
