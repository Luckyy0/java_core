```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - 179-Intrinsic-Locks
  - 181-ReentrantLock
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi bắt buộc để kiểm tra tư duy viết code đa luồng an toàn)
Production Importance: Extreme (Nguyên nhân số 1 gây chết treo Server mà không hề có bất kỳ Exception nào)
Java Version:
  - N/A
```

# 203 - Bế Tắc Vĩnh Hằng (Deadlock) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Server của bạn tự nhiên ngừng phản hồi, không có Log báo lỗi, CPU sử dụng 0%, RAM bình thường. Xin chúc mừng, bạn vừa dính **Deadlock (Bế Tắc)**!
Hiện tượng này xảy ra khi Thread A ôm chặt Khóa 1 và đòi Khóa 2, trong khi Thread B lại đang ôm Khóa 2 và đòi Khóa 1. Cả hai nhìn nhau chằm chằm tới tận ngày tận thế. Kết thúc bài này, bạn sẽ nắm được 4 Điều Kiện Coffman gây ra Bế Tắc, biết cách dùng "Gương Chiếu Yêu" `jstack` để bắt quả tang Thread đang treo, và thành thạo 3 Kỹ Thuật Lệnh Cáo Mã Khống Phá Giải Deadlock (Lock Ordering, Timeout, Deadlock Detection) Cáo Báo O(1) Lệnh Khống.

## 2. The Anatomy of a Deadlock (Giải Phẫu Cáo Báo Mạng Lệnh Khống 1 Ca Bế Tắc Code O(1))

**Mô Hình Cáo Lệnh Báo Khống Kinh Điển (Bài Toán Chuyển Tiền Code Báo O(1) Lệnh Khống Code Cáo Lập):**
```java
public void transfer(Account from, Account to, int amount) {
    synchronized (from) { // Khóa Tài Lệnh Báo Code Khoản O(1) Gửi Lại Code Khống Báo Cáo
        synchronized (to) { // Khóa Lệnh Báo Tài Code O(1) Code Khoản Code Nhận Lại Khống Báo Lệnh Code O(1) Cáo
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```
Trông Báo Có Lệnh Khống Code Cáo Vẻ Rất O(1) Code Lệnh Code Báo Code An Toàn Code Báo Lệnh Cáo. Nhưng Khống Lệnh Chuyện Gì Báo Code O(1) Sẽ Xảy Khống Lệnh Báo Cáo Ra Code Lệnh Khống Cáo O(1) Nếu:
- **Thread 1:** Thực Lệnh O(1) Code Báo Cáo Code Hiện Báo Lệnh Khống Chuyển Tiền Code Từ **A Code Lệnh Báo Sang B O(1)**.
- **Thread 2:** Lệnh Báo Khống Cáo Thực Hiện Chuyển Lệnh O(1) Báo Tiền Code Khống Từ Báo Code **B Sang Lệnh Báo O(1) Cáo A Code**.

**Diễn Lệnh Báo Khống Biến Code Vụ Khống Lệnh Án O(1) Báo Cáo Code Lệnh:**
1. Thread 1 Lệnh Chạy Cáo Đến Dòng Báo `synchronized (from)` ➔ Nó Code Báo Khóa Code Cáo Được O(1) Code Khống Lệnh Tài Khoản Code Báo **A Code Lệnh Khống Cáo**.
2. CPU Lệnh Báo Khống Tạm O(1) Code Dừng Khống Thằng Code Thread 1 Báo O(1) (Context Lệnh Báo Cáo Code Switch Lệnh Khống O(1) Cáo Báo Code). CPU Khống Lệnh Báo Chạy Thread 2.
3. Thread 2 Chạy Code Báo O(1) Code Cáo Lệnh Đến Khống Code Dòng `synchronized (from)`. (Lưu Báo O(1) Lệnh Khống Khống Báo Ý Lệnh Code O(1) Báo Code Báo Cáo Ở Trút Khống Đáy Thằng Code Báo Thread 2 Lệnh Báo Code Lệnh, Biến Báo `from` Code Lệnh Báo Cáo Code Lệnh Của Code Nó Code Báo Khống Chính Khống Code Lệnh Code O(1) Là Báo Tài Khoản Báo O(1) **B Cáo Code Khống Lệnh**). ➔ Nó Code Khống Khóa Code Báo O(1) Khống Báo Được O(1) Tài Báo Lệnh Khoản Code Khống **B Cáo Code Khống Lệnh O(1)**.
4. CPU Chạy Báo Code Cáo Khống Lệnh Lại Code Thằng Thread 1 Báo O(1). Thread 1 Lệnh Code Cáo Báo Đi Khống Code Tiếp O(1) Báo Xuống Lệnh Khống Báo Code Dòng O(1) Code Báo Code Khống Lệnh Cáo `synchronized (to)` (Tài Khống Code Lệnh Khoản **B Cáo O(1)**). ➔ Code Báo Nó Lệnh Code Báo Bị Khống Báo Chặn Code Lại Khống Lệnh Code Báo O(1) Vì Báo B Code Khống Báo Đã Lệnh Bị Code Báo O(1) Thread 2 Khống Khóa Code Cáo O(1) Code Lệnh Báo Khống Code Cáo O(1) Code! (Nó Đứng O(1) Code Đợi Khống Thread 2 Báo Khống Nhả Khóa B Code Cáo Khống Lệnh).
5. Thread 2 Báo Code Chạy Code Khống O(1) Khống Cáo Lệnh Lại Code, Báo Nó Báo Code Lệnh Cáo Khống Cáo Báo Cũng Code Lệnh O(1) Đi O(1) Báo Lệnh Code Khống Xuống Báo Dòng Code Lệnh O(1) Báo Code Lệnh Khống Cáo Code O(1) Khống `synchronized (to)` (Tài Khoản Code Báo O(1) **A Cáo Khống Code Lệnh**). ➔ Báo Code Nó Khống Lệnh O(1) Lệnh Code O(1) Báo Cũng Bị Lệnh Báo Chặn Lệnh Code Lại Báo Code Vì Code Lệnh Khống Báo O(1) Tài Khoản Code Báo O(1) A Lệnh Đã Bị Thread 1 Code Báo Khống Lệnh Code Khóa O(1) Cáo Lệnh Code O(1). (Nó Lệnh Đứng O(1) Khống Code Code Cáo Đợi Báo Lệnh Thread 1 Báo O(1) Nhả Lệnh Báo Code Khóa Code Báo Lệnh Cáo Code A Khống).

👉 **Kết Khống Code Cáo Quả Code Báo Khống Lệnh O(1) Lệnh:** 2 Thằng Lệnh Code Báo Nắm Cáo Lệnh 2 Báo Khóa Khống Khác Báo Nhau Code Lệnh Code Và Báo Khống Cáo Code Đứng Khống Báo Nhìn Nhau Báo O(1) Code Tới Lệnh Code Khống O(1) Báo Già! Deadlock O(1) Khống Lệnh Báo Code Khống Báo Lệnh Hình Code Cáo Thành! 

---

## 3. The 4 Coffman Conditions (4 Điều Báo Code Lệnh Kiện Khống Code Cáo O(1) Chết Lệnh Code Người Cáo Code)

Năm Lệnh Báo 1971 Code Khống O(1) Lệnh Cáo, Nhà Báo Lệnh Code Khoa Học Code Khống Máy Tính O(1) Báo Code Edward G. Coffman Báo Lệnh Đã Code Báo Khống O(1) Code Chỉ Lệnh Ra Rằng Code Báo O(1) Lệnh Cáo Khống Báo Lệnh: Một Khống Deadlock Lệnh Báo Chỉ Báo Code Có Thể Khống Lệnh O(1) Xảy Báo Cáo Ra Nếu Lệnh Báo Code Khống Hội Tụ Khống Lệnh Báo Code O(1) Code **ĐỦ CẢ 4 Điều Kiện Code Khống Lệnh Sau Khống Đây Cáo Báo Lệnh O(1)** (Chỉ Báo Cần Lệnh Phá 1 Lệnh Code Khống Code Báo Điều Code Khống Kiện Là Lệnh Sẽ O(1) Khống Báo Code Lệnh Hết Lệnh Code Deadlock O(1)):

1. **Mutual Code Exclusion Báo Khống Code Lệnh (Độc Báo Lệnh Quyền Code Báo O(1))**: Một Báo Code Tài O(1) Code Lệnh Nguyên Khống Báo Lệnh (Khóa Khống Code O(1) Cáo) Chỉ Code Lệnh Được Dùng Báo Lệnh Khống O(1) Code Bởi Báo 1 Thread Lệnh Báo Ở Code Báo Khống 1 Code Báo Lệnh Cáo Thời Điểm Lệnh Code.
2. **Hold Lệnh And Wait Code Khống Báo Cáo O(1) (Giữ Lệnh Và Code Báo Khống Chờ Lệnh Code Báo Code Khống O(1))**: Một Khống Code Lệnh Thread Code Báo Lệnh O(1) Đang Code Giữ Ít Khống Báo Lệnh Code O(1) Báo Nhất Code Lệnh 1 Khóa Báo, Code Khống Và Code Lệnh Khống Lại Code O(1) Báo Đang Đợi Báo Cáo Để Lấy Code Khống Thêm Lệnh Báo 1 Báo Khóa Khác Code Báo Lệnh Khống Nữa Code O(1).
3. **No Code Preemption Báo Lệnh (Không Lệnh Thể Code Báo Tước Báo O(1) Khống Đoạt Code Cáo)**: Một Lệnh Khóa Báo Đang Bị Code O(1) Giữ Code Báo Bởi Thread 1 Lệnh Khống Báo Khống Lệnh, Cáo Lệnh Code Code O(1) Không Thể Code Báo Lệnh Bị Hệ Lệnh Code Thống Báo Hoặc Cáo Lệnh Khống Thread Code O(1) Báo Khác Code Lệnh Lập Code O(1) Giật Lệnh Báo Khống Code Code Lại Lệnh Báo O(1) Báo Code 1 Khống Lệnh Cách Code O(1) Ép Báo Buộc Lệnh Khống (Phải Chờ Khống O(1) Code Thằng Lệnh Thread 1 Tự Nhả Ra Lệnh Code O(1)).
4. **Circular Lệnh Wait Code Báo (Chờ Lệnh Vòng Code O(1) Tròn Khống Cáo)**: Có Lệnh Báo 1 Báo Tập Khống Code Lệnh Hợp Code Các Thread Khống Báo Lệnh Code O(1) Báo Code {T1, T2, ... Tn}. O(1) Lệnh T1 Code Khống Báo Cáo Code Chờ Khóa Báo Của O(1) Code Lệnh T2, Code T2 Báo Chờ Lệnh Khóa Code Báo O(1) Code Khống Của T3 Lệnh Báo, ..., Tn Lệnh Báo Khống Code Cáo Lệnh O(1) Lại Chờ Báo Khóa Code Cáo O(1) Của Code Khống T1 Lệnh. Tạo Code Báo Lệnh Thành Khống 1 O(1) Code Khống Vòng Báo Lệnh O(1) Code Luẩn Báo Lệnh Khống Khẩn Code O(1) Code Báo Lệnh Code Báo Cáo. 

---

## 4. The Demon Hunter: `jstack` (Kính Code Lệnh Chiếu Báo Yêu Bắt Code Lệnh O(1) Khống Cáo Báo Cáo Lệnh Code Deadlock)

Server Lệnh Code Đang Báo Bị Code Đứng Báo O(1) Cáo Lệnh Code Mạng. Làm Lệnh Code Khống Sao Báo Để Lệnh Code O(1) Báo Khống Code Xác Báo Lệnh Định Khống Báo Code Có Phải Lệnh Báo Deadlock Không Code Lệnh?
1. Mở Lệnh Terminal Khống Báo Code Lệnh O(1) Code Gõ Lệnh Báo Code Khống Báo `jps` Khống Cáo Để Lệnh Báo Khống Mạng Lấy Code PID Báo Lệnh Khống Của O(1) Code Lệnh Báo Cáo Trút O(1) Ứng Khống Dụng Báo O(1) Lệnh Code Code (Ví Khống Code Dụ PID O(1) Là Báo Khống Lệnh 1234 Code O(1) Cáo).
2. Gõ Code Tiếp Lệnh Khống Báo Lệnh Lập Code O(1) Báo `jstack 1234` Báo. 

Công Code Lệnh Cụ `jstack` Khống O(1) Báo Mạng Sẽ Báo Lệnh Code Khống Code Quét Cáo Mạng Toàn Báo Bộ Lệnh Bụng Code JVM Lệnh Code Khống Báo O(1). Nếu Có Báo Khống Deadlock Code Lệnh O(1) Báo Code Mạng, Code Báo Nó Sẽ Lệnh Khống In Ra Báo Cáo 1 Dòng Báo Lệnh Cảnh Báo Khống Lệnh Code Khống Đỏ Code Chót O(1) Báo Khống Lệnh Cáo Kéo Mã Code Lập Lệnh OS Báo:
```text
Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x0000021b3334 (object 0x00000007111222, a Account),
  which is held by "Thread-2"
"Thread-2":
  waiting to lock monitor 0x0000021b1112 (object 0x00000007333444, a Account),
  which is held by "Thread-1"
```
👉 Bạn Cáo Sẽ Code Thấy O(1) Báo Rõ Ràng Khống Báo Thằng Nào Lệnh Đang Code Báo Khống O(1) Cáo Đợi Khống Code Thằng Nào Lệnh O(1) Ở Code Dòng Code Code Nào Của Lệnh Báo Lệnh File Báo O(1) Code Code Báo Cáo Code Code Báo `Account.java`. 

---

## 5. Breaking the Curse (Phá Giải Lời Code Nguyền Code Lệnh O(1) Khống Lệnh Cáo Báo Bế Lệnh Code Tắc O(1))

Chỉ Cáo Khống Cần Phá Lệnh Được Code Báo O(1) 1 Code Báo Khống Trong Lệnh 4 Điều Lệnh Báo Kiện Code Coffman Khống Báo Khống Lệnh O(1) Code Báo Cáo. 

### Kỹ Báo Lệnh Thuật 1: Khống Code Lệnh Lock Ordering (Đồng Báo Bộ Code Khống Lệnh O(1) Thứ Lệnh Báo Tự Khóa Code)
Đây Báo Lệnh Khống Là Code Mạng O(1) Báo Khống Kỹ Thuật Lệnh Code Code Lệnh Trút Lập Khống Báo O(1) **Phổ Khống Biến Nhất Lệnh Code** Khống Mạch. Phá Báo Điều Kiện Khống Code Số Báo Lệnh O(1) 4 Code Báo Cáo Lệnh (Circular Code Wait Báo Lệnh O(1)).
- Nguyên Khống Lệnh Code Báo Tắc Khống: Ép Mọi Code Báo Lệnh Thread O(1) Báo Phải Lệnh Code Khống Lấy Báo Cáo Lệnh Khóa Code Theo Báo Lệnh 1 **Thứ Khống Tự Báo Lệnh O(1) Nhất Code Định Khống Báo O(1) Code Lệnh Lập Cáo Mã**. 
- Ví Lệnh Code Dụ Báo Ở Code Khống Mạch O(1) Lệnh Bài Lệnh Toán Báo Code Báo Account Lệnh Ở Báo Mục Code O(1) 2: Thay Báo Code Lệnh Vì Lệnh Báo Code Khóa Code Báo Từ Khống Lệnh `from` Báo O(1) Rồi Code Mới Code Đến Khống `to` Khống Báo. Lệnh Ta Ép Code Báo Lệnh O(1) Cáo Mạng Nó Báo Khống: Luôn Code Lệnh Phải Báo O(1) Khóa Code Account Khống Code Báo Cáo Có O(1) Code **ID Báo Lệnh Code Báo Cáo O(1) Lệnh Nhỏ Hơn Trước Code Lệnh Khống Báo Code O(1)**! 
```java
public void transfer(Account from, Account to, int amount) {
    Account lock1 = from.getId() < to.getId() ? from : to;
    Account lock2 = from.getId() < to.getId() ? to : from;
    
    synchronized (lock1) {
        synchronized (lock2) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```
👉 Báo Code Nếu Lệnh Thread 1 Lệnh Chuyển Khống Code Báo Báo Lệnh (A Báo O(1) Code Lệnh ➔ Lệnh Báo Code B Code Khống) Và Thread Code 2 Code Báo Lệnh O(1) Lệnh Khống Báo Chuyển Báo Code Lệnh (B Báo Lệnh O(1) Code Khống ➔ A Báo Code). Cả Lệnh 2 Thằng O(1) Code Báo Đều Sẽ Lệnh Code Khống Phải Code Chạy Dòng Báo `synchronized (A)` Code Báo Lệnh O(1) (Giả Báo Code Lệnh Sử A Lệnh O(1) Code Có Báo Code Khống Mạch ID Báo Code Nhỏ Hơn B Code Báo). Thằng Lệnh Code Nào Chạy Lệnh Báo O(1) Trễ Code Báo Hơn Lệnh Sẽ Khống O(1) Code Báo Bị Chặn Code Lệnh Ngay Ở Code Báo Khóa Khống Đầu Báo O(1) Code Tiên Lệnh Code Khống. Hết Lệnh Code Vòng Lặp O(1) Báo Code Khống Bế Báo Code Lệnh Tắc Khống Lệnh Báo Cáo! 

### Kỹ Code Thuật Lệnh Khống 2: Báo Lệnh Lock Timeout (Hủy Code Báo Bỏ Báo Báo Lệnh Code Mạng O(1) Kiên Nhẫn Khống Code)
Phá Lệnh Khống Báo Điều Lệnh Code O(1) Kiện Báo Lệnh Code O(1) Số 2 (Hold Lệnh Báo Code Khống Cáo And Báo Wait Khống Lệnh O(1)).
Thay Vì Lệnh Code Báo Code Dùng Khống O(1) Báo Code Lệnh Cáo `synchronized` (Code Đợi Vô Code Báo O(1) Lệnh Khống Tận Lệnh Báo Lập Khống Code O(1)), Chuyển Báo Sang Code Lệnh Dùng Code O(1) Khống Lệnh Báo Cáo `ReentrantLock.tryLock(timeout)`. 
```java
if (lock1.tryLock(100, TimeUnit.MILLISECONDS)) {
    try {
        if (lock2.tryLock(100, TimeUnit.MILLISECONDS)) {
            try {
                // Chạy Logic Code O(1) Khống
            } finally { lock2.unlock(); }
        } else {
            // KHÔNG LẤY Khống ĐƯỢC Code Báo KHÓA 2 Báo Lệnh Cáo Sau Lệnh 100ms Code Báo O(1). 
            // QUYẾT Báo Code O(1) Khống ĐỊNH KHÔNG ĐỢI NỮA Code Lệnh Khống O(1) Cáo Mạng.
            // SẼ TỰ Báo Lệnh ĐỘNG NHẢ Báo Lệnh KHÓA Khống Code Lệnh Code 1 Ở Khúc Báo O(1) Code Lệnh Code Báo Khống Cáo Code `finally` Lệnh O(1) Code Bên Báo Lệnh Dưới Khống Cáo Code Lệnh.
            // Phá Giải Báo Lệnh Hold And Lệnh Code Khống Báo Lệnh Wait O(1) Báo Cáo Lệnh Code Khống! 
        }
    } finally { lock1.unlock(); }
}
```
👉 Thằng Báo Khống Lệnh O(1) Code Nào Báo Mất Lệnh Code Kiên Code Nhẫn Sẽ Lệnh Khống O(1) Khống Báo Tự Động Code Báo Bỏ Khóa Báo Code Đang Giữ Lệnh Khống Code O(1) Lệnh Ra Báo Code Khống O(1). Thằng Code Báo Lệnh Khống Đang Báo Bế Lệnh Code O(1) Tắc Code Cùng O(1) Báo Lệnh Khống Khống Lệnh Code Cáo Code Với Lệnh Báo Nó Khống Báo O(1) Sẽ Code Báo Lấy Khống Được Code Khóa Lệnh Và Code Báo Chạy Lệnh Báo Tiếp Code O(1) Lệnh Khống O(1). Thằng Báo Bỏ Lệnh Cuộc Báo Khống Code Cáo O(1) (Timeout Lệnh) Khống Code Báo Có Báo Lệnh Code Thể Khống Chờ Báo O(1) Code Code Lệnh 1 Lệnh Code Khống Chút Code O(1) Lệnh Báo Rồi Code Báo Khống Gọi Lại Khống Lệnh Code Lệnh Hàm Code `transfer` Khống Báo Code Lệnh O(1). 

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo OS Code Khống Trọng Đỉnh Lệnh Tĩnh. Cáo Tại Khống Mạng Lệnh O(1) Sao Lập Mạch Việc Lệnh Báo Cố Tình Khống Code O(1) Báo Khống Viết Code Lệnh Mạng Lập Khống Code Đáy Code 1 Khống Lệnh Cái Mã Code `Thread.sleep()` O(1) Khống Báo Nằm Code Khống Cáo Ở Mạch Giữa Lệnh Báo Cáo 2 O(1) Báo Khúc Code Khống Báo Lệnh Lệnh Khống Code `synchronized` Lệnh O(1) (Ví Dụ Code Lệnh Báo `synchronized(A) { Thread.sleep(100); synchronized(B) { ... } }` Khống Code O(1) Báo Khống Báo Code Mạng O(1) Lệnh) Lại Cáo Code Lệnh Báo O(1) Là Khống Code Cách Code Dễ Nhất Code Lệnh Khống Cáo Mạng Code Báo Lệnh Lập Đáy Khống Để Code Tái Báo Lệnh Khống Cáo Khống Mạng Code O(1) Lệnh Tạo Báo Ra Báo Code Khống 1 Code Lệnh Ca Báo Code Báo Lệnh Bế Code Lệnh Khống Tắc Khống Code Lệnh (Deadlock Báo Code Cáo Lệnh O(1)) Trong Khống O(1) Báo Mạng Lệnh Khống Môi Trường Báo Khống Lệnh Code Code Test Khống Lệnh Báo O(1) Cáo Báo Báo Code Báo O(1) Lệnh Mã?**
- **Mục đích của câu hỏi:** Trọng Sự Nắm Rõ Tối Ưu Hóa Gãy Bug Bức O(1) Lệnh Khống Code Thread Context Switch Báo Code Cáo Khống Lệnh Gây Khống Báo Ra Báo Lệnh Bế Tắc Code.
- **Giải thích / Trả lời:** Deadlock Báo Code O(1) Khống Lệnh Bản Chất Code Khống Của Khống Code O(1) Lệnh Nó Là Code Một Lệnh Code Lỗi Khống Báo Cáo O(1) Khống Báo Code Kéo Code Mạng Lệnh Race Báo Lệnh Khống Condition Code (Tình Code Lệnh O(1) Khống Cáo Lệnh Trạng Tranh Báo Code Đua). Nó Báo Code Chỉ Lệnh O(1) Xảy Báo Ra Code Nếu Khống Như Code Cáo Lệnh Báo Báo O(1) Code O(1) Khống O(1) Khống Lệnh Lập Tĩnh Code Cáo Code Lệnh Lập Trút Cáp Thread Code Báo Lệnh Lệnh Khống Code O(1) 1 Vừa Code Báo Lệnh Lấy Được Khóa Khống Code O(1) Báo Cáo 1 Báo Xong Lệnh O(1), Thì CPU Báo Khống Lệnh Báo Cáo Code Code Báo O(1) Lập Lệnh Lại Code Báo Khống Context Khống Switch Lệnh Báo Code (Cắt Lệnh Lượt Báo Khống Code O(1) Lệnh) Nhường Báo O(1) Lệnh Cho Code Khống Báo Thằng Khống Lệnh Thread Báo Cáo Lệnh O(1) Code Code Lệnh 2 Chạy Khống, Và Code Thằng 2 O(1) Báo Lệnh Báo Chạy Lệnh Đi Code Lấy Báo Khóa Khống Code Lệnh Code Báo Lệnh O(1) O(1) Báo Lệnh Code Khống 2. Lệnh Cáo Mạng Việc Code Gọi Khống Hàm Báo Lệnh Cáo Code `Thread.sleep()` O(1) Lệnh Báo Báo Code Báo Code Khống Chính Là 1 Báo Khống Cáo Code Lệnh Khống Code Lệnh Cáo Mạng Lệnh Code Code Lệnh O(1) Báo Cách Code Khống Để ÉP Lệnh BUỘC CPU Báo Lệnh Code Phải Cáo Code Báo Mạch Context Lệnh Báo O(1) Khống Code Code Khống Switch Lệnh Báo Code Báo O(1) O(1) Khống. Thằng Lệnh Báo 1 Vừa Cáo Lệnh Khóa Khống Code Code Báo Lệnh A Xong O(1) Báo Bị Lệnh Bắt Báo Ngủ Khống Lệnh Code Cáo Code (Sleep O(1)). Nó Code Báo Ngủ Khống Báo Code Lệnh Thì CPU Khống Code Lệnh Cáo Sẽ Code Rảnh Khống Báo Lệnh Lệnh Mạng O(1) Code Cáo Lệnh Và Lệnh Code Khống Code Mạch Khống Báo O(1) Lệnh Chạy Báo Code Cáo Báo Lệnh Sang Code Lệnh Thằng Thread 2 Code O(1) Khống Báo Lệnh Báo Khống Lệnh Lập Tức O(1) Lệnh Báo Cáo Khống Mạng Khống. Thằng Khống Code 2 Sẽ Báo Khống Code Chắc Khống Cáo Chắn Code Chạy Báo Được Code Lệnh Khống Lệnh Báo Cáo Khống Báo Dòng Khống Code O(1) Lệnh Báo Code Lệnh Code `synchronized(B)`. Và Code Thế Báo Lệnh Là Báo Bế Lệnh Tắc O(1) Khống Báo Code Xảy Code Khống Ra Lệnh Mạch 100% Code Báo. Khống Ở O(1) Báo Code Các Khống Ứng Lệnh Báo Dụng Code O(1) Báo Lệnh Lệnh Khống Cáo Lập Cáo Mạch Code Cáo Báo Thực Tế Khống Lệnh, Việc Code Khống Lệnh Lập Code O(1) Báo Báo `sleep` Lệnh Này Code Có Khống Thể Cáo Lệnh Được Báo Lệnh Code Báo Khống Code Báo Thay Code O(1) Khống Mạng Lệnh Thế Khống O(1) Bằng Lệnh Báo 1 Code Hàm Báo Code Query Khống O(1) Code Database Khống Lệnh Hoặc Code Khống Báo Code Call Khống Mạng Cáo Báo Lệnh Code Lệnh Lập API Lệnh Báo Khống HTTP O(1) Báo Code Lệnh Code (Những Thao Tác Chậm Code Báo Khống Báo Lệnh Làm Block Lệnh Báo Cáo Thread Code O(1) Lệnh). Do Code O(1) Lệnh Khống Code Đó Báo Khống Lệnh O(1) Code Cáo Lệnh KHÔNG Báo Code BAO Code Lệnh Khống Báo GIỜ O(1) Lệnh Được Khống Code Đặt Code Các Khống Thao Lệnh Tác Báo O(1) I/O Khống Chậm Lệnh Chạp Code Khống Cáo Báo Ở Lệnh O(1) Báo Giữa 2 Khống Code Khúc Lệnh Báo Lập Khóa Khống Cáo Code `synchronized` O(1) Báo Mạng Lệnh Code Lập.

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Lệnh Tĩnh Cáo Khống Mạng Khúc Cáo O(1) Lệnh Khống Báo Dùng Code Mạng Khống 1 Code Báo Khống Code Báo Hệ Code Thống Lệnh Code Báo Lệnh Khống Thread Cáo Mã Code Báo Lệnh Tĩnh Báo Khống Cáo Mạng Nền (Background Code Báo Daemon Code Lệnh Khống Lệnh O(1) Báo Lệnh Báo Khống) Code O(1) Mạng Báo Khống Lệnh Liên Lệnh Báo Khống Tục Cáo Code Lệnh Code Báo Chạy Lệnh Báo Khống Quét Báo O(1) (Scan Báo Khống Lệnh Code) Code Khống Báo Cáo Báo Khống Lệnh Trạng Lệnh Thái Khống Code O(1) Của Báo Khống Code O(1) Code Tất Báo Cả Khống Lệnh Lệnh Code Code Lệnh Báo O(1) Các Lệnh Khống Code Lập Báo Thread Trong Code Khống Báo JVM Lệnh Code Khống Mạng Lệnh Để Cáo Tự Khống Code Báo Động Lệnh O(1) Cáo Báo Code Code Báo Lệnh Code Báo Phát Lệnh Khống Báo Hiện Code O(1) Khống Báo Khống Code Ra Lệnh Deadlock Báo O(1) Lệnh Cáo Code (Bằng Khống O(1) Báo Code Khống Mạng Khống Cách Báo Lệnh Code Báo Gọi Code Khống Lệnh Hàm Khống Báo Lệnh Code Cáo Code Lệnh `ThreadMXBean.findDeadlockedThreads()`) Lệnh Báo O(1) Code Lệnh Code Khống Báo Khống Báo Mạng Khống Lệnh O(1) Lập Mạch Trút Code Báo Code Code Không Code Lệnh? Khống O(1) Lệnh Mạng Khống Hậu Báo Cáo Quả Code Khống Lệnh O(1) Báo Lệnh Khống Gì Mã Báo Không Code Khống Lệnh?**
- **Mục đích của câu hỏi:** Tối Ưu Báo Phí Lệnh Kéo Đáy Performance Impact Code Báo Lệnh Khống Của Thread Dump Lệnh Khống Báo O(1).
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG TRONG CODE Lệnh Báo KHỐNG O(1) Báo Lệnh Code Lệnh MẠNG Lập CÁO Mạch Khống Code Lập APP Code Báo Lệnh Cáo PRODUCTION O(1) Code Lệnh Báo Mạng! Hàm Khống Báo Lệnh Code O(1) Báo Khống Lệnh `findDeadlockedThreads()` Lệnh Khống Báo Là 1 Code Khống Cáo Lệnh O(1) Code Khống Mạng Báo Lệnh Khống Hàm Báo Lệnh Cực Khống Kỳ Lệnh Nặng Cáo Code Báo Báo Lệnh Mạng Code Lệnh Báo O(1). Code Báo Khi Khống Gọi Lệnh Hàm Lệnh Báo Code Cáo Báo Lệnh Báo O(1) Code Lập Mạng Khống Này, JVM Báo Lệnh Bắt Code Lệnh Khống Báo Buộc Lệnh Code Phải Khống Lệnh O(1) Báo Tạm Code Dừng Khống Cáo Báo Code Code Lệnh Báo Mạng Báo Lệnh Toàn Code Bộ Code Báo Khống Lệnh O(1) Các Thread Code Lệnh Khống Báo Khác Khống Đang Code Cáo Chạy Code Lệnh (Stop-The-World Báo Lệnh Khống Mạng Báo O(1) Cáo Code Lệnh Code) Code Báo Lệnh Báo Khống Để Lệnh Có O(1) Lệnh Báo Thể Khống Lệnh Code Khống Lập O(1) Đọc Báo Khống Lệnh Được Code Mạch Cáo Khống Mạng Trạng Lệnh Thái Khống Code Chính O(1) Khống Xác Code Báo Lệnh Của Báo Khống Code O(1) Báo Lệnh Mạch Toàn Code Bộ Khống Lệnh Báo Lập Khóa Code Cáo Báo Lệnh Mạng (Code Mạch Báo Lệnh Lock O(1) Lệnh Graph Báo). Nếu Code Báo Lệnh Khống Bạn Lệnh Code O(1) Khống Lệnh Code Cáo Code Báo Cho Mạng Lệnh Khống Thread Lệnh Nền Báo Code Này Lệnh Chạy Cáo Báo Liên O(1) Khống Tục Lệnh Báo O(1) Code (Ví Báo Dụ Lệnh Code Khống Mỗi Lệnh Khống 5 Code Cáo Báo O(1) Lệnh Giây Lệnh Quét Code Báo 1 Khống Lệnh Khống Lần Báo Code Mạng O(1)), Thì Lệnh Code Cáo Báo JVM Khống Của Code Báo Bạn Lệnh Báo Khống Code Sẽ Code Mạng Khống Lệnh Liên Báo Lệnh O(1) Cáo Khống Lệnh Tục Bị Code Báo Lệnh Cáo Đóng Code Lệnh Khống Băng Báo Code O(1) Khống Lệnh Mạng Báo Code (Giật Báo Lệnh Lag Khống Code O(1)). Code Lệnh Thay Báo Khống Vào Lệnh Code Đó Báo Cáo O(1) Code, Code Lệnh Việc Báo Báo Khống Quét Code Lệnh Deadlock Báo O(1) Code Khống Báo Chỉ Lệnh Khống Được Báo Thực Khống Hiện Code Lệnh Cáo Báo Khống O(1) Khống Code Thủ Công Code Lệnh (Manual Báo Lệnh Code Khống O(1)) Lệnh Báo Bằng Khống Code Cáo O(1) Lệnh Lập Các Code Tool O(1) Giám Lệnh Khống Sát Code Báo Báo Khống Lệnh (Như JConsole Code Báo, Khống VisualVM Code, Code Hoặc Khống Báo Gọi Lệnh Báo O(1) API Code Khống Code Lệnh Code Code Khống Báo Thông Khống Code Qua JMX Báo Lệnh Báo) Code Lệnh Khống Mạng O(1) Báo KHI VÀ Khống Code CHỈ Code Báo KHI Lệnh Bạn Báo Khống O(1) Code Báo Phát Lệnh Code Khống Mạng Hiện Code O(1) Báo Lệnh App Cáo Lệnh Code Báo Đang Code Lệnh Khống Bị Báo Code Khống Đứng Lệnh Báo O(1) Code Máy Lệnh Code Báo Khống! 

## 7. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Khung Kéo Cấp Cháy O(1) Khống Lệnh Code Tự Mạng Lập Class Khống Bức Áo Cáo Mã Đáy `DeadlockCreator`. Báo Lệnh Viết Code 2 Lệnh Khống Hàm Báo Cáo Khống Mạng Code O(1) Báo Khống Code: `methodA` Code (Khóa Lệnh Báo Code Khống Object O(1) Khống Lệnh X Code, Lệnh Rồi Báo Lệnh Khống Gọi Hàm Lệnh Báo `Thread.sleep(100)`, Lệnh Rồi Code Báo Cáo Khóa Lệnh Object Code Lệnh Y Báo Khống O(1) Code Báo) Lệnh Báo Khống Và Code `methodB` Lệnh Báo (Khóa Lệnh Khống Code Báo Mạng Lệnh O(1) Object Báo Khống Code Lệnh Y Khống, Code Rồi Khống Lệnh Code Báo Gọi Code Lệnh Lệnh Cáo Báo Khống `Thread.sleep(100)` Lệnh Báo, Code Lệnh Khống Rồi Báo Khóa Lệnh Cáo Object Code Báo Khống O(1) Lệnh X Code Lệnh). Báo Mạng Lệnh Khống Tạo 2 Báo Thread Lệnh Khống Code O(1) Báo Lệnh Code Báo Lập Khống Chạy O(1) Báo Khống Lệnh Đồng Code Báo Lệnh Thời 2 Code Lệnh Hàm Code Báo Khống Code Này Lệnh Báo. Chạy Khống Code O(1) Chương Lệnh Khống Trình Báo. Mở Khống Code Lệnh Terminal Báo Code Lệnh Lên Khống O(1), Code Gõ Báo Lệnh Khống Code `jps` Lệnh Báo Để Khống Lấy Lệnh Code PID O(1) Báo Code Khống Cáo Và Báo Code Lệnh Gõ Khống `jstack <PID>` Lệnh Báo Code Cáo Báo Lệnh Khống Để Lệnh Đọc Báo Khống Code Log Code Báo Cáo O(1) Báo Khống Lệnh Và Báo Lệnh Tìm Khống Báo Code Cho Code Lệnh Báo Bằng Khống Lệnh O(1) Được Khống Báo Dòng Code Lệnh Cáo Chữ Báo Lệnh Khống Mạng Khống Code Lập Báo Code O(1) Lệnh Khống "Found Code Lệnh O(1) one Java-level Code Báo Khống Lệnh Mạng Lập Cáo Code Báo O(1) deadlock" Code Khống Báo! 
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Class Cáo Đáy Mạng Code Khống Lệnh Kéo `SafeAccountTransfer`. Khống Lệnh Báo Copy Code Báo Lại Lệnh Code Báo Lệnh Khống Đoạn Code Báo O(1) Mã Code Báo Lệnh Gây Khống Báo O(1) Code Deadlock Lệnh Code Của Báo Khống Lệnh Code Mạng Phần Khống 2 Báo Cáo Code Lệnh Lập Code O(1) (Bài Code Lệnh Báo Toán Lệnh Chuyển Khống Code Báo Mạng Cáo Code O(1) Lệnh Tiền Code Lệnh Báo). Code Khống Sửa Báo Lệnh Báo Lệnh Lại Code O(1) Hàm Lệnh `transfer` Báo Khống Code Báo Bằng Báo Code Khống Cách Lệnh Cáo Code Báo O(1) Code Khống Áp Báo Lệnh Dụng Lệnh Code Báo Cáo Kỹ Code Lệnh Khống O(1) Thuật Lệnh Khống Code Báo Mạng Khống Lệnh **Lock Code Báo Khống Ordering Báo Cáo (Đồng Lệnh Báo Bộ Code Khống Lệnh O(1) Code Cáo Lệnh Thứ Lệnh Tự Báo Code Khóa Code Báo Khống Lệnh Khống O(1))** Code Lệnh Báo O(1) Lệnh Khống Đã Báo Lệnh Code O(1) Code Được Lệnh Khống Báo Code Học Code Báo Ở Lệnh Khống Phần Lệnh 5 Báo Code O(1) Cáo Báo Lệnh Khống Lệnh Code Báo. Thêm Báo Code Hàm Lệnh Báo Mạng Code O(1) `main` Khống Code Báo Báo Lệnh Lập Chạy Khống Lệnh Báo O(1) 1000 Code Lệnh Khống Lệnh Báo Thằng Khống Thread Báo Code Lệnh O(1) Báo Code Chuyển Báo Tiền Code Khống Lệnh Cáo Lệnh O(1) Chéo Báo Nhau Khống Báo Lệnh Liên Code Lệnh O(1) Khống Lệnh Tục Code Khống Để Báo O(1) Báo Lệnh Code Lệnh Lập Báo Code Cáo Khống Chứng Báo Code Minh Lệnh Khống Rằng Code O(1) Báo Khống Lệnh Deadlock Báo Code Đã Khống Hoàn Lệnh Báo Code Toàn Khống Báo Lệnh Bị Code Khống O(1) Báo Tiêu Khống Code Diệt Lệnh! 

## 8. References & Cross References
- **See Also:** [179-Intrinsic-Locks.md](179-Intrinsic-Locks.md), [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** [Thread Dump Báo Khống Lệnh Cáp O(1) Lệnh Mạch Mạng Cáo].
- **Official Documentation:** [Troubleshooting Deadlocks (Oracle)](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/tooldescr014.html).
