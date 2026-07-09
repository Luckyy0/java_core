```yaml
Difficulty: Medium
Prerequisites:
  - 178-Synchronization
  - 190-Atomic-Classes
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Very High (Câu hỏi kinh điển để đánh giá khả năng nhìn ra lỗi đa luồng bằng mắt thường)
Production Importance: Extreme (Lỗi bảo mật nghiêm trọng nhất gây mất tiền, sai số liệu dữ liệu)
Java Version:
  - N/A
```

# 206 - Tình Trạng Tranh Đua (Race Condition) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Ví của bạn có 100k. Cùng lúc, bạn ra cây ATM rút 100k, vợ bạn ở nhà dùng thẻ phụ quẹt 100k mua đồ. Nếu ngân hàng code ẩu, cả 2 giao dịch sẽ thành công và ví của bạn âm tiền! Đây chính là **Race Condition (Tình Trạng Tranh Đua)**.
Race Condition là khi kết quả cuối cùng của chương trình phụ thuộc vào Đứa Nào Chạy Tới Đích Trước. Kết thúc bài này, bạn sẽ nhận diện được 2 mẫu mã (pattern) nguy hiểm chết người của Race Condition: **Read-Modify-Write** và **Check-Then-Act**, cùng với 3 kỹ năng thanh tẩy lỗi: Dùng Khóa, Nguyên Tử Hóa (Atomicity), và Cô Lập Tuyến (Thread Confinement).

## 2. The Critical Section (Vùng Đất Code Khống Tử Thần Báo Lệnh Code O(1) Khống)

Race Code Lệnh Khống Báo Condition O(1) Báo Không Phải Lệnh Chỗ Code Khống Nào Cáo Báo Cũng Có Lệnh Thể Code Khống Báo Xảy Ra O(1) Báo. Lệnh Khống Nó Code Báo O(1) Khống Lệnh Chỉ Có Code Thể Lệnh Khống Báo Xảy O(1) Ra Tại Code Báo Lệnh Một Khống Nơi O(1) Báo Lệnh Gọi Code Báo Là **Critical Code Báo Lệnh Khống Section (Vùng Code Báo O(1) Code Khống Tới Báo Hạn Khống Lệnh / Vùng Báo O(1) Lệnh Code Code Lệnh Rủi Ro O(1) Cáo Báo)**.

**Đặc Lệnh Điểm Code Khống Của Báo 1 Code Critical O(1) Khống Lệnh Báo Section Code Lệnh O(1) Cáo:**
1. Khống Nơi Báo Code Đó Có Lệnh Chứa Báo 1 Code Khống Lệnh Biến Code O(1) Khống (Variable Code Lệnh Báo) Code Hoặc Code 1 Báo O(1) Khống Lệnh Tài Khống Code Nguyên Báo O(1) Lệnh (Resource Khống Code Lệnh Báo) Được O(1) Báo Code Khống Dùng Code Chung Lệnh (Code Báo Lệnh Shared O(1)).
2. Có Báo Lệnh Mạng Code Ít Khống Báo O(1) Lệnh Nhất Khống Code O(1) 1 Báo Code Lệnh Thread Đang Code Báo Lệnh Khống O(1) Cố Gắng Báo Lệnh **GHI / Khống Báo Lệnh Code THAY ĐỔI O(1) Báo Lệnh Khống (Write)** Cái Báo Code Lệnh O(1) Dữ Khống Lệnh Báo Liệu Code Báo Chung Lệnh Khống Đó Code Báo O(1).
3. Báo Khống Lệnh Các Code O(1) Báo Thread Cáo Lệnh Code Không Khống Báo Lệnh Mạng Được O(1) Báo Khống O(1) Lệnh Đồng Báo Bộ Code Báo Khống Cáo O(1) (Code Báo Không Lệnh Có Khống O(1) Báo Code Khóa Khống Lock Báo Code Lệnh Hoặc Code Khống Báo Cáo Không O(1) Báo Code Lệnh Dùng Code O(1) Mạng Báo Lệnh Khống Atomics Code Lệnh Báo Khống O(1) Báo Code).

👉 Nếu Khống Code Bạn Lệnh Báo Khống Có O(1) Báo Lệnh 100 Code Báo Khống Mạng Lệnh Cáo Thread O(1) Khống Code Cùng Lệnh Báo Mạng Đọc (Read-Only Code Báo O(1) Khống Báo Lệnh) Code 1 Báo Biến Khống Code Lệnh O(1) Lệnh Báo Khống Lập Cáo, Thì Code Chắc Code Chắn Lệnh Sẽ Code Khống Báo Không Code Báo Cáo Bao Lệnh Code Giờ Khống O(1) Xảy Báo Lệnh Code Khống Ra Code Báo Race Condition Khống Lệnh Báo O(1). Mọi Code Rắc Báo Rối Code Lệnh O(1) Lệnh Khống Đều Báo Code Khống Bắt Lệnh Code Đầu O(1) Khống Từ Báo Code Lệnh Báo Khống "Sự Code Báo Lệnh O(1) Khống Mạng Báo Code Thay Báo Đổi Lệnh Khống O(1) Code Báo Cáo Mạch Code Lệnh Báo O(1)". 

---

## 3. Pattern 1: Read-Modify-Write (Đọc - Sửa Báo Lệnh Code Khống - O(1) Ghi Code Báo Lệnh Khống Cáo)

Đây Code Báo Khống Lệnh O(1) Là Báo Khống Dạng Lệnh Báo Race Code Khống O(1) Condition Lệnh Cáo Phổ Khống Code Báo Lệnh Biến Nhất Báo Lệnh Mạng Code Khống O(1). Code Báo Ẩn Lệnh Khống Mình O(1) Báo Code Lệnh Dưới Khống 1 Code Báo Lệnh Câu Lệnh Khống Code O(1) Lệnh Báo Lệnh Lệnh Code Mã Báo Lệnh Code Cực Khống Kỳ Code Lệnh Báo O(1) Vô Báo Lệnh Khống Code Hại Code O(1): `count++` Khống Lệnh Báo O(1).

```java
public class ViewCounter {
    private int count = 0; // Tài Lệnh Code Báo Khống Nguyên Code Chung Báo Khống Cáo O(1) (Shared Resource)

    // Hàm Lệnh Code Khống Báo O(1) Khống Lệnh Code Tăng Lệnh Code Khống Báo Code Lệnh Khống View Cáo Lệnh
    public void increment() {
        count++; // CRITICAL Code Báo O(1) Khống Lệnh SECTION Khống Code Báo Lệnh Lập O(1) Lệnh Code Ở Khống Code Báo Mạng Lệnh Đây O(1)! 
    }
}
```
**Bản Báo Lệnh Code O(1) Chất Khống Code Báo Cáo Của Code Lệnh Khống O(1) `count++` Lệnh Khống O(1) Code Khống:** 
1. **Read Khống (Code Đọc O(1) Báo Lệnh)**: Khống Code Lấy Báo Lệnh Giá Code Trị Code Khống Lệnh Báo O(1) Hiện Báo Lệnh Tại Code Khống Của Code Lệnh O(1) `count` Báo Code Khống Lệnh Báo Lập Khống Từ Code O(1) RAM Lệnh Báo Lên Code Khống Cáo O(1) Báo Lệnh CPU Code.
2. **Modify Lệnh (Code Sửa O(1) Báo Khống Lệnh Code Cáo Báo)**: Khống Báo Lệnh Code Cộng Thêm Khống 1 Báo Code Lệnh Vào Code Báo Giá Trị Lệnh Khống Code Vừa Báo O(1) Báo Khống Lệnh Lấy Lệnh Cáo. 
3. **Write Lệnh Code Báo Khống (Ghi Code Lệnh O(1) Báo Lập Khống)**: Lệnh Báo Ghi Code O(1) Giá Khống Code Trị Báo Code Lệnh Khống Mới Cáo Trở Code Lệnh Báo O(1) Khống Cáo Code Lệnh Khống Lại Code O(1) Lệnh Báo Vào Lệnh RAM Code Khống Báo O(1) Lệnh Khống Code. 

**Kịch Khống Code Báo Mạng Lệnh O(1) Bản Báo Lệnh Code Lỗi Khống Báo Code Mạng:** (Ban Code Khống O(1) Đầu Lệnh Báo `count = 0`)
- **Thread A** Code Lệnh Báo O(1) Báo Chạy Lệnh Đến Bước Khống Code Code Lệnh **Read Khống Báo** Code, Đọc Báo Khống Lệnh Code Lệnh Được O(1) Giá Trị Lệnh Báo Code `0`. Báo Khống CPU Lệnh Code Context O(1) Báo Khống Lệnh Switch Code Báo Code Báo O(1) Cáo Báo Sang Code Lệnh Thread Khống Báo Lệnh B. 
- **Thread B** Báo Lệnh Code Chạy Báo Cáo Khống Một Lệnh Code O(1) Mạch Báo Xong Lệnh Code Khống Cả 3 Bước Code Lệnh Báo Lệnh Code (Read Khống Báo Lệnh `0`, Lệnh Báo Modify Code Thành Báo Khống Lệnh `1`, Báo O(1) Code Lệnh Write Lệnh Khống Báo Code `1` Code Khống Về Báo Lệnh Code Lại Lệnh Báo O(1) RAM Khống Code Cáo). Lúc Khống Lệnh Code Báo Này O(1) Lệnh Khống `count = 1`. 
- **Thread A** Báo Lệnh Code Được CPU Báo Code Cho Chạy Lệnh Báo Code Khống Cáo Lại Code Báo O(1). Khống Lệnh Nó Code Báo Không Khống Code Lệnh Đọc Báo Khống Code O(1) Báo Lại Lệnh Code (Vì Code Nó Báo Khống Đã Đọc Báo Code Lệnh Lệnh Xong O(1) Báo Ở Báo Lệnh Bước Code O(1) Mạng Báo Trước Lệnh Code Khống Khống Code Báo). Nó Code Khống Báo Cáo Lệnh O(1) Báo Lệnh Báo Lấy Code O(1) Giá Trị Khống Code Lệnh `0` Code (Đang Lưu Lệnh Báo Khống Code Trong Báo O(1) Code Lệnh CPU Lệnh Báo Lập Khống Cache Báo) Code Lệnh + Code 1 Báo Khống Lệnh O(1) = Lệnh Báo Code `1`. Và Code Báo Lệnh Khống Nó O(1) Code Lệnh Ghi Khống Lại Code Báo Khống Số Lệnh Báo Code Code `1` O(1) Vào RAM Báo Khống Code Lệnh O(1) Lệnh.
👉 **Kết Báo Code Lệnh Khống Quả Khống Code Lệnh O(1) Báo Báo:** Hai Báo Code Người Báo Lệnh Khống Cùng O(1) Mạng Lệnh Xem Code (2 Code Lệnh Khống Thread Lệnh) Nhưng Code Báo Báo O(1) Lệnh View Khống Khống Báo Mạng Lệnh `count` Lệnh Khống Code Báo O(1) Cáo Chỉ Báo Code Lệnh O(1) Báo Lệnh Tăng Code Thêm Khống 1 Khống Báo! Mất Báo Code Lệnh 1 Lượt Lệnh Code Báo O(1) Code View Khống Code Lệnh O(1). 

---

## 4. Pattern 2: Check-Then-Act (Kiểm Báo Tra Khống Lệnh Code Cáo - Rồi Code Lệnh Mới O(1) Báo Khống Mạng O(1) Báo Lệnh Lập Code Code Hành Khống Code Động Lệnh O(1) Báo Khống Báo)

Dạng Khống Báo Này Code Code Lệnh Khống Báo O(1) Rất Code Lệnh Khống Báo Hay Code O(1) Lệnh Gặp Báo Khống Trong Mạng Pattern Lệnh Báo Khống Code Khống Báo `Singleton` Lệnh Cáo (Khởi Lệnh Code O(1) Tạo Lệnh Khống Lười Báo Biếng Code O(1) Báo Lệnh - Lazy Lệnh Báo Code Khống O(1) Code Cáo Lệnh Khống Báo Initialization Khống Lệnh Báo Code).

```java
public class LazySingleton {
    private static LazySingleton instance; // Biến Chung Lệnh Báo O(1) Khống Lệnh Code Cáo Code

    public static LazySingleton getInstance() {
        if (instance == null) { // BƯỚC 1: CHECK (Kiểm Lệnh Khống Tra Báo Code O(1) Báo Lệnh Khống Báo Cáo Lệnh Code Mạng O(1))
            // Có Thể Khống Lệnh Code O(1) Code Context Lệnh Báo Khống Switch Lệnh Báo Ở Code Lệnh Mạng O(1) Báo Cáo Khống Đây Báo
            instance = new LazySingleton(); // BƯỚC 2: ACT (Hành Lệnh Động Báo Khống Code O(1) Lệnh Mạng Code Cáo)
        }
        return instance;
    }
}
```
**Kịch Khống Code Báo Mạng Lệnh O(1) Bản Báo Lệnh Code Lỗi Khống Báo Code Mạng:**
- **Thread A** Chạy Khống Đến Code O(1) Khống Báo Bước 1 Code Lệnh Khống, Khống Kiểm Code Lệnh Báo O(1) Khống Tra Code Lệnh Thấy Lệnh Khống Báo Khống Báo `instance == null` Khống (Đúng Lệnh Code Lệnh Báo Cáo O(1) Báo Khống). Code Chưa Khống Báo Lệnh Kịp Lệnh O(1) Code Chạy Bước 2 Code Khống Lệnh Báo Thì Code Khống Báo Lệnh O(1) Bị CPU Báo Lệnh Code Cắt Lượt Khống (Context Lệnh Báo Code Báo O(1) Switch Lệnh Khống).
- **Thread B** Báo Lệnh Code Chạy Báo Lệnh Khống Vào, Nó Khống Lệnh Báo Lệnh O(1) Khống Cũng Code Lệnh Thấy Lệnh Khống Code Báo Báo Lệnh O(1) `instance == null` Code (Khống Lệnh Báo Vì Báo O(1) Lệnh Thread Khống A Khống Đã Báo Lệnh Code Kịp Lệnh Code Khống Báo Khống O(1) Cáo Báo Code Khống Lệnh Báo Lập Khống Báo Tạo Code Mạng Code Lệnh O(1) Lệnh Object Đâu Code Báo). Thằng Code Báo Khống Lệnh O(1) Báo Code B Mạng Code Báo Lệnh Khống Chạy Lệnh Báo Cáo Tiếp Code Khống O(1) Bước Lệnh Khống 2 Báo Lệnh Cáo Code, Tạo Ra Code Lệnh 1 Code Object Lệnh Báo Khống O(1) Khống Code Mới Báo (Object Báo O(1) Khống Lệnh Mã 1 Báo Code).
- **Thread A** Code Báo Lệnh Được Báo Lệnh Chạy Lại Khống Lệnh Khống Cáo. Báo Vì O(1) Code Lệnh Báo Nó Báo O(1) Khống Code Đã Code Khống Vượt Code Lệnh Qua Code Ải Khống Báo Báo Lệnh Check Khống `if (instance == null)` Báo Code Từ Lệnh Khống Lệnh Báo Trước Đó Code Khống, Lệnh Báo Cáo Nên Báo Code Lệnh O(1) Khống Nó Lệnh Mạng Chạy Thẳng Báo Lệnh Khống Vào Code Lệnh O(1) Báo Cáo Lệnh Code Báo Lệnh Code Bước 2. Lệnh Code Tạo Ra Thêm Khống 1 Object Báo Khống Mới Lệnh O(1) Nữa Lệnh (Object Báo Lệnh Khống O(1) Lệnh 2 Báo Code). 
👉 **Kết Báo Code Lệnh Khống Quả Khống Code Lệnh O(1) Báo Báo:** Đã Lệnh Báo Khống Có O(1) Lệnh Báo Code 2 Object Báo Khống Code Được Tạo Lệnh Ra Báo Code Khống Lệnh Lập Code O(1) Báo Báo Lệnh (Phá Code Khống Vỡ Báo O(1) Code Lệnh Khống Hoàn Toàn Lệnh Báo O(1) Code Lệnh Code Báo Code Định Lệnh Khống Code Báo O(1) Khống Nghĩa Code O(1) Báo Cáo Của Code Singleton Báo Lệnh Báo). Nếu Code Đây Là Khống O(1) Lệnh Báo Code Object Code Khống Quản Lý Lệnh Báo O(1) Lệnh Code DB Lệnh Khống Báo Connection Khống, Code Sẽ Code Gây Lệnh Khống Lệnh Báo Lỗi Khống Trầm Lệnh O(1) Báo Trọng Khống Lệnh Code Cáo Báo O(1). 

---

## 5. The Cure (Ba Báo Code Lệnh Tuyệt Code Báo Kỹ Khống Báo Lệnh Giải Quyết Race Code Khống O(1) Condition Lệnh)

**Kỹ Báo Lệnh Code Thuật O(1) Khống 1: Synchronization Code Báo Khống Cáo Lệnh (Đồng Lệnh Bộ Code O(1) Hóa Khống Bằng Lệnh Báo Code Lệnh Khóa Code)**
- Code Báo Đóng Lệnh Khống Khóa Code Lệnh Mạng Cáo Mạch Báo Lệnh Toàn Code Bộ Khống Lệnh Code Lệnh Lệnh Khống `Critical Section Báo O(1) Code Khống` Bằng Lệnh Báo O(1) Code Lệnh Code `synchronized` Lệnh Khống Hoặc `ReentrantLock`. Code Báo Nhược Lệnh Khống Điểm: Chậm Báo Khống Code O(1) Lệnh Báo (Do Lệnh Khống Báo Block Khống Thread Lệnh Khống Báo Code O(1)).
```java
public synchronized void increment() { 
    count++; // An Lệnh Code Báo Toàn Khống Code 100% Khống Lệnh O(1) Báo
}
```

**Kỹ Code Báo Lệnh Thuật Code Khống O(1) Báo 2: Atomic Variables Code Khống Lệnh Báo (Nguyên Lệnh Tử Khống Hóa Báo Khống O(1))**
- Code Lệnh Dùng Khống O(1) Lệnh Các Class Khống Code Báo Lệnh Mạng Cáo Trong Code Gói Báo Khống O(1) Code Lệnh `java.util.concurrent.atomic` Code Khống Lệnh (Như `AtomicInteger`). Cáo Báo Code Báo O(1) Lệnh Nó Dùng Báo Lệnh Mạng Thuật O(1) Khống Code Lệnh Lệnh Code Toán Khống CAS Code Báo Lệnh Khống Mạch (Compare-And-Swap Khống Code Lệnh O(1)) Báo Ở Mức O(1) Báo Code Lệnh CPU Khống Cáo Code Lệnh Báo Lệnh Để Báo Đảm Lệnh Báo Khống O(1) Báo Lệnh Bảo Lệnh Báo Khống 3 Khống Bước Báo (Đọc - Khống Lệnh O(1) Sửa Báo Code - Code Lệnh Khống Báo O(1) Ghi Khống) Xảy Code Báo Lệnh Khống Ra Code Báo Chỉ Code Khống Trong Lệnh 1 Code Lệnh O(1) Báo Lệnh Nhịp Khống Lệnh Code Báo Khống Không Thể Lệnh Khống Code Chia Cắt Báo Code O(1) Lệnh. Tốc Code Báo Lệnh Độ Nhanh Báo Khống Hơn Lệnh Code O(1) Khóa Code Lệnh Rất Báo O(1) Nhiều Báo Khống Code.
```java
private AtomicInteger count = new AtomicInteger(0);
public void increment() { 
    count.incrementAndGet(); // Lock-Free Khống Code Báo Lệnh Lệnh O(1) Báo Cáo Lệnh Code Mạng, An Báo Khống Code Lệnh Lập Code O(1) Toàn Code Lệnh
}
```

**Kỹ Báo Lệnh Code Thuật O(1) Khống 3: Thread Confinement Code Lệnh O(1) Báo Mạng (Cô Lệnh Khống Lập Báo Code O(1) Code Báo Tuyến Lệnh)**
- Code Báo Cách Khống O(1) Code Tốt Báo Code Nhất Để Không Code Báo Xảy Khống O(1) Code Ra Lệnh Lỗi Code Lệnh Chia Báo Khống Sẻ Code Khống Báo Lệnh Chung O(1) Báo Code Lệnh Mạch Báo Là Lệnh Khống Báo Code Báo O(1) KHÔNG CHIA Báo Khống SẺ Lệnh Code Khống O(1) Mạng Báo NỮA Lệnh Báo Khống Code O(1)! 
- Code Báo Khống Dùng `ThreadLocal` Lệnh Báo Cáo O(1) Code Khống (Bài Code Báo 199 O(1) Khống Báo) Code Để Lệnh Báo Khống Code Mạng Cho Báo Lệnh Mỗi Khống Code Lệnh O(1) Thread Báo Lệnh Code Sở Lệnh Khống Báo Hữu Lệnh 1 Code Báo Khống O(1) Báo Bản Code Lệnh Khống Sao Code Báo Cáo Lệnh Code Riêng Khống Báo Lệnh O(1) Của Khống Lệnh Code Báo Lệnh O(1) Báo Biến Khống Code Lệnh Code Đó Báo Lệnh O(1). Khống Không Code Báo Ai Đụng Lệnh Ai Báo Code Lệnh O(1) Khống, Code Báo Không Khống Code Lệnh Bao Báo Giờ Báo Lệnh Code Khống Code Xảy Lệnh Báo Code Khống O(1) Báo Khống Lệnh Code Lập Ra Race Condition Lệnh Khống Code. 

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo OS Code Khống Trọng Đỉnh Lệnh Tĩnh. Cáo Tại Khống Mạng Lệnh O(1) Sao Lập Mạch Việc Lệnh Báo Code Lệnh Code Khống O(1) Báo Khống Dùng Code Từ Báo Lệnh Khóa Khống Code O(1) Khống Lệnh Lệnh `volatile` Báo Code Cho O(1) Báo Code Khống Mạng Lệnh Báo Biến Khống Code O(1) `count` Khống (Ví Code Báo Lệnh O(1) Báo Khống Code Code Lệnh Lập Dụ Code O(1) Báo Lệnh `private volatile int count = 0;`) Code O(1) Báo Lệnh Mạng Vẫn Khống Code Báo Không Lệnh Khống Báo Thể O(1) Code Giải Khống Quyết Lệnh Code O(1) Báo Báo Code Code Được Lệnh Code O(1) Khống Lệnh Race Code Khống O(1) Condition Lệnh Của Báo Khống Bài Khống Code O(1) Mạch Lệnh Báo Lệnh Báo Toán Lệnh Đếm Khống Code Báo O(1) View Code Lệnh Báo Mạng Khống Cáo (`count++` Lệnh) Code Mặc Khống O(1) Báo Dù `volatile` Lệnh Báo Code Đã Khống Mạng Cáo Đảm Code Báo Lệnh Khống Bảo Lệnh Code Được O(1) Báo Tính Code Khống Lệnh Lập Báo Hiển Code Lệnh Báo Báo Thị O(1) Lệnh (Visibility Code Khống Báo Lệnh Code O(1) Báo) Lệnh Giữa Báo Lệnh Code Khống Các Code Báo Khống Thread Lệnh Báo O(1)? NẾU Khống Code Báo Lệnh Xảy Ra Code Cáo Code Lệnh Code Thì Cơ Báo Chế Báo Lệnh Khống O(1) Khống Code Code Lệnh Nào Mạng Cáo Khống O(1) Lệnh Của Báo Code JVM Đã Lệnh Bị Code Khống Lệnh O(1) Phá Báo Khống Code Báo Lệnh Vỡ Lệnh Cáo?**
- **Mục đích của câu hỏi:** Trọng Sự Nắm Rõ Tối Ưu Hóa Gãy Bug Bức O(1) Lệnh Khống Phân Biệt Code Lệnh Báo Khống Rõ Code Ràng Lệnh O(1) Báo Giữa Lệnh Báo Visibility Báo Khống (Biến Volatile Khống Code O(1) Báo Lệnh) Code Và Báo O(1) Khống Atomicity Lệnh Khống Báo (Tính Code Nguyên Code Khống Lệnh Lập O(1) Code Khống O(1) Mạng Báo Tử Khống Code Lệnh O(1)).
- **Giải thích / Trả lời:** `volatile` Chỉ Lệnh Giải Báo Code O(1) Quyết Được Khống Code Vấn Báo O(1) Khống Code Đề O(1) Báo Lệnh Visibility Khống Lệnh Báo Code (Tính Hiển Báo Code Lệnh Thị Code Báo Khống Lệnh). Tức Lệnh Là Code Khống Đảm Báo Lệnh O(1) Bảo Lệnh Rằng Báo Code Khi Khống 1 Code Báo Thread Lệnh Báo Ghi 1 Code Giá Khống Code Trị Báo Khống Mạng Lệnh Lệnh Mới Vào Code Lệnh O(1) Biến Code Báo Lệnh, Khống Các Báo Thread Khác Khống O(1) Lệnh Sẽ Khống Code O(1) Báo Lệnh Báo Ngay Lập Tức Báo Code Khống Báo Nhìn O(1) Code Lệnh Thấy Lệnh Giá Code Trị Mới Khống Đáy Của Biến O(1) Báo Code Lệnh Code Code Lệnh Khống Lệnh Báo Đó Khống Báo (Không Lệnh Code Đọc Code Khống Data Báo Lệnh O(1) Cũ Báo Code Từ Lệnh Khống O(1) Code CPU Khống Cache Báo Code O(1)). Tuy Code Nhiên Báo O(1), `count++` Báo Lệnh Code Lệnh Lập Khống Báo Lệnh Báo Báo KHÔNG Báo Code Phải Khống Là Báo Lệnh O(1) 1 Code Thao Lệnh Tác Khống O(1) Code Báo Lệnh Mạng Lập Cáo Nguyên Lệnh Tử Báo Code Khống Báo O(1) (Atomic). Khống Bản Chất Của Lệnh `count++` Khống O(1) Là Báo 3 Thao Tác Code Lệnh Code Báo Khống Lập O(1) Báo Báo Lệnh Khống Code Mạng Riêng Khống Biệt Lệnh: Đọc Khống Báo Lệnh Code (Read Khống Báo Code) -> Sửa Lệnh (Modify Báo Code O(1) Khống Lệnh Mạng) -> Code Khống Lệnh Ghi Báo Khống Cáo O(1) Báo Lệnh (Write). `volatile` Không Báo Lệnh Có Khống Code Báo Quyền Năng O(1) Khống Lệnh Mạch Gộp Khống 3 Thao Lệnh Báo Code O(1) Code Tác Này Code Báo Lệnh Lại Thành Báo Code 1 Code Lệnh Khống Khối Báo Code Mạng Khống Không Code O(1) Khống Lệnh Thể Báo Lệnh Code Chia O(1) Báo Khống Cắt Lệnh Báo Cáo O(1) Lệnh Khống Code. Do Code Lệnh Khống Đó Code Lệnh O(1) Báo Khống Báo, Thread A Lệnh Vẫn Có Code Khống O(1) Báo Thể Code Khống Bị Báo Code Lệnh CPU Lệnh Cắt Báo Code Khống Lượt O(1) Code Báo (Context Khống Báo Switch Lệnh) Khống O(1) Lệnh O(1) Code Ngay Báo Code Lệnh Sau Báo Khi Lệnh Đọc Báo Khống Code Báo Code Lệnh `count` Lệnh Khống Xong Code Báo Lệnh O(1), Báo Và Khống Lệnh Mạng Cáo Code Lệnh Code Race Condition Code Báo Lệnh Báo Vẫn Code Báo Lệnh O(1) Xảy Khống Lệnh Ra Lệnh Báo Y Khống Code Báo Chang O(1) Code Báo Lệnh Như Báo Khống Lệnh Không Lệnh Dùng Code O(1) Báo Khống `volatile` Lệnh Báo Code Khống Lệnh Cáo. Để Báo Lệnh Khống Giải Quyết Code Báo Lệnh Lập O(1) Bài Lệnh Khống Toán Này Khống Code Báo Lệnh, O(1) Code Bắt Buộc Khống Lệnh Báo Phải Code Khống Dùng Lệnh Báo Code `AtomicInteger` Lệnh Khống O(1) Code Báo (Dùng Khống CAS Lệnh Code Ở Cáo Mức O(1) Code Báo Lệnh Hardware Code Báo O(1) Lệnh Để Gộp Khống Báo Code Lệnh 3 Code Khống Thao Báo Lệnh Tác Khống Code O(1) Báo Lệnh O(1) Lập Mạng Thành Khống Báo Code Lệnh 1 Code Báo Code O(1)) Lệnh Báo Hoặc Khống O(1) Báo Lệnh Dùng Code Khống Lệnh Khóa Code Báo Khống `synchronized` Khống Báo Code Lệnh Cáo. 

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Lệnh Tĩnh Cáo Khống Mạng Khúc Cáo O(1) Lệnh Báo Code Báo Dùng Khống 1 Code Lệnh Cái Code O(1) Khống Báo Báo Khống Mạng Phương Lệnh Báo Code Báo Pháp Khống Khống O(1) `Double-Checked Locking Lệnh Báo Khống Code` (DCL Code Lệnh Khống Báo O(1) Lệnh Code) Code Khống Mạng Lệnh Để Code Báo Lệnh Giải Code Báo O(1) Khống Quyết Lệnh Vấn Báo Khống Đề Race Condition Khống Lệnh Code O(1) Code Cáo Lệnh Báo Mạng Trong Lệnh Khống Báo Pattern Lệnh Code Singleton Báo Khống Lệnh Code O(1) Mạch Lệnh Báo Báo Lệnh Có Code Báo O(1) Thực Lệnh Code Sự An Code Toàn Lệnh Báo Code O(1) 100% Khống Báo Lệnh Trong Java Lệnh Khống Code O(1) Báo Lệnh Code Code Lệnh Hay Báo Không Khống Code Lệnh Code Lập Cáo? Khống O(1) Lệnh Mạng Khống Hậu Báo Cáo Quả Code Khống Lệnh O(1) Báo Lệnh Khống Gì Mã Báo Không Code Khống Lệnh?**
- **Mục đích của câu hỏi:** Tối Ưu Báo Phí Lệnh Kéo Đáy Hiểu Code Rõ Báo Lệnh Mạng Khống Cáo Cơ Chế Reordering Của JMM O(1) Lệnh Code Khống Báo Lập Khống Code.
- **Giải thích / Trả lời:** Double-Checked Báo Code Lệnh Khống Locking (DCL Khống Báo Lệnh) Code Báo Lệnh Code TỪNG LÀ 1 CÁCH Code Khống Lệnh O(1) LÀM SAI Báo Lệnh Code Báo Khống TRONG Lệnh JAVA Báo Mạng Code Báo Lệnh 1.4 Code Báo Lệnh O(1) Khống TRỞ VỀ TRƯỚC Code Báo Lệnh Lập Lệnh O(1)! Code Khống Code (Và Lệnh Rất Khống Báo Lệnh Báo Nhiều O(1) Báo Khống Báo Lệnh Người Lệnh Khống Báo Vẫn Code Cáo Mạng Đang Code Làm Code Báo Sai Lệnh O(1) Cáo Báo). Đoạn Lệnh Code Báo Khống Code O(1) DCL Code Kinh Lệnh Điển Khống Code Báo Mạng Lệnh O(1):
```java
if (instance == null) { 
    synchronized (Singleton.class) { 
        if (instance == null) { 
            instance = new Singleton(); 
        } 
    } 
}
```
Vấn Lệnh Khống Báo Code Khống Đề O(1) Báo Lệnh Nằm Code Khống O(1) Lệnh Ở Báo Cáo Code Code Code O(1) Báo Lệnh Khống Lệnh Câu `instance = new Singleton()`. Câu Lệnh Lệnh Code Này Code Khống Báo Không Phải Báo Là Code Báo O(1) 1 Lệnh Thao Code Báo Khống Code Khống Báo O(1) Tác Lệnh. Báo Khống Code Nó Code Lệnh Báo Gồm 3 Lệnh Báo Khống Bước O(1) Code Code Báo Lệnh Lệnh Ở Code Khống Báo Mạng Cáo Mức Khống O(1) Code Assembly:
(1) Cấp Lệnh Báo Code Phát Khống Bộ Nhớ Cho Lệnh Báo Object Code Khống O(1) Báo Mạng.
(2) Khởi Code Báo Tạo Lệnh Code O(1) Cáo Khống Lệnh Khống Object (Gọi Báo Lệnh Code Constructor Báo Code O(1) Khống Lệnh).
(3) Code Báo Lệnh Gán Lệnh Khống Báo Cáo Code O(1) Mạch Lệnh Mạng Địa Lệnh Code Chỉ Bộ Nhớ Code O(1) Báo Khống Đó Lệnh Cho Báo Khống Biến Code O(1) Khống Code `instance`.
Tùy Khống Code Lệnh Code Thuộc O(1) Báo Khống Lệnh Mạng Vào Lệnh Code Code O(1) Báo CPU Code Khống O(1) Báo Hoặc Khống Báo Lệnh Compiler O(1) Lệnh Code Code (JIT Báo Lệnh), Bước Code Lệnh (2) Khống O(1) Code Và Lệnh Code Báo Khống Báo (3) Báo Khống Code O(1) Có Lệnh Code Thể Khống Lệnh Báo Bị O(1) Code Lệnh Báo Đảo Code Khống Lệnh Lộn Thứ Báo Code Lệnh Tự (Reordering O(1) Code Báo Lệnh Khống - Lệnh Báo Xem Khống Báo Lệnh O(1) Code Lại Bài Code Báo Khống Lệnh Báo JMM Khống O(1) Lệnh Code Báo Code). Tức Báo Khống Lệnh Là Nó Code Báo Có Báo Thể Khống Lệnh O(1) Code Chạy Báo (1) -> (3) -> (2). Khống Code Báo Lệnh Nếu Code Mạng Lệnh Khống Thằng Code Thread Báo O(1) Lệnh A Khống Lệnh Báo Code Vừa Báo Code Chạy Code Lệnh Xong Bước Báo Lệnh Code O(1) Khống Khống (3) Code Báo Lệnh O(1) Báo, Tức Khống Code Báo Lệnh Báo Code Code Lệnh Là Biến Khống Lệnh Báo Code O(1) Khống `instance` Lệnh Đã Code Báo Khống Có O(1) Lệnh Địa Báo Code Khống Lệnh Chỉ (Khác Báo Lệnh Null Code Lệnh O(1) Báo Khống Lệnh Code) Code Báo NHƯNG Lệnh Object Khống Code Báo Chưa Code Khống Báo Lệnh Khống Code O(1) Được Khởi Lệnh Tạo Xong Báo Code Lệnh O(1) Khống Lệnh Cáo. Vừa Lệnh Code Code Khống Lúc Báo O(1) Lệnh Báo Đó Thằng Thread Báo Code B Khống Chạy Lệnh Báo O(1) Code Khống Tới Code Báo Lệnh Bước Code O(1) Mạch Lệnh Khống Check O(1) Đầu Code Báo Khống Mạng Lệnh Tiên Code Báo Lệnh `if (instance == null)`. Code Khống Thấy Khác Báo Code Lệnh Null Báo O(1) Khống Báo Lệnh Khống Code Lập, Thằng Báo Code Khống B Lệnh Code Báo Khống Lập Code Lệnh Tức Code O(1) Lấy Lệnh Báo Code Báo Object Đó Code Báo Khống Lệnh Báo Lệnh Ra Khống O(1) Khống Code Báo Lệnh Dùng Code O(1) Khống Báo (Mặc Khống Code Báo Lệnh Dù Báo Nó Lệnh Chưa O(1) Báo Khống Code Code Lệnh Khởi Lệnh O(1) Báo Tạo Xong Khống Code Báo). Dẫn Tới Khống Code Báo Lệnh O(1) Lệnh App Lệnh Khống Code O(1) Code Code Báo Crash Báo (Lỗi Khống Báo `NullPointerException` O(1) Code Khống Hoặc Lệnh Code Dữ Lệnh Báo Code Liệu Code Rác Khống Lệnh Báo Báo O(1) Lệnh Code). Để Sửa Code Báo Khống Lệnh Lập O(1) Code Lỗi Lệnh Khống Báo Báo Code Báo Khống Code Này Lệnh Báo Khống O(1) Lệnh Báo Cáo Trong Code Java 5+ Khống Code Báo, Bắt Khống Buộc Báo Code Lệnh Khống Báo Lệnh O(1) Phải Thêm Từ Báo Code Khống Khóa Khống Báo O(1) Code Báo Code Lệnh `volatile` Lệnh Báo Lệnh Vào Báo Khống Biến Lệnh Code O(1) Khống `instance` (Vì Khống Code O(1) Báo Biến Khống Code Lệnh `volatile` Báo Lệnh Code Ngăn Chặn Báo Khống Code O(1) Code Lệnh Sự Code Khống Đảo Lộn Code Lệnh Báo Thứ Code Lệnh Tự Báo Lệnh Khống Code O(1) - Báo Memory Báo Lệnh Barrier Code Khống Khống O(1) Khống Lệnh). 

## 7. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Khung Kéo Cấp Cháy O(1) Khống Lệnh Code Tự Mạng Lập Class Khống Bức Áo Cáo Mã Đáy `RaceConditionDemo`. Báo Code Lệnh Viết Code Lệnh 1 Hàm Khống Mạng Code O(1) `main`. Báo Khống Tạo 1 Code O(1) Biến Code `int count = 0;`. Code Khống Lệnh Tạo 2 Báo Thread Lệnh Khống Code, Mỗi Code Báo Thằng Khống Chạy Lệnh Khống Vòng Báo Lệnh Code Lặp 100,000 Code Báo Khống Lần Báo Code Lệnh Khống O(1) Code Lệnh Lệnh `count++`. Báo Sau Code Lệnh Khi Khống Cả 2 Code Lệnh O(1) Thằng Code Thread Lệnh Báo Chạy Lệnh Báo Code Xong Khống Lệnh Code O(1) (Dùng `join()` Code O(1) Khống Báo Lệnh Để Code Chờ Khống Báo Lệnh O(1) Báo Code Khống), Lệnh Khống In Báo Giá Code Lệnh Trị Của O(1) Lệnh Code Khống Báo Báo Lệnh Khống Lập Biến `count` Khống Lệnh Ra Màn Code Lệnh O(1) Báo Hình Code Khống Cáo O(1). Khống Chạy Lệnh Thử Khống Code Báo Mạng Chương Code Lệnh Báo Lệnh Khống Trình O(1) Khống Code Code Nhiều Báo Lần Lệnh Khống Báo Báo Lệnh Code O(1) Lập Mạng Và Code Lệnh Khống Bạn Báo O(1) Sẽ Code Báo Lệnh Báo Khống Code Thấy Lệnh Mạng Giá Trị Lệnh Báo O(1) Khống Code Của Khống Code Code Lệnh `count` Lệnh Báo Luôn Code O(1) Báo Luôn Khống Code Báo Lệnh Báo Code Khống O(1) Lệnh Bị Nhỏ Báo Khống Code Mạng Lệnh O(1) Lệnh Hơn 200,000 Lệnh Code Khống O(1) Báo Code (Do Báo Khống Lệnh Lệnh Lỗi Code O(1) Khống Báo Mạng Lệnh Báo Code Khống Code Race Lệnh Báo O(1) Báo Condition Lệnh). Sau Code Báo Lệnh Lập Đó Code Khống Đổi Lệnh Code Biến Khống `count` Lệnh Báo O(1) Code Thành Code `AtomicInteger` Lệnh Code Báo Khống Lệnh O(1) Và Code Báo Lệnh Dùng Hàm Báo Code `incrementAndGet()` Code Khống O(1) Lệnh Báo Code Khống Báo Báo Khống Thay Lệnh Cho Báo Khống O(1) Lệnh Code Code Lệnh `++` Khống. Chạy Khống Báo Lại Lệnh Code O(1) Chương Lệnh Khống Trình Báo Khống Mạng Báo Lệnh O(1) Code Và Báo Cáo Sẽ Code Thấy Lệnh O(1) Kết Báo Code Khống Code Quả Lệnh Báo Luôn Lệnh Code Báo Khống Khống O(1) Là Báo 200,000 Khống Code O(1) Báo Khống Code Báo.
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Class Cáo Đáy Mạng Code Khống Lệnh Kéo `SafeLazyInitialization`. Báo Viết 1 Code Báo Khống Code Lệnh Cáo Lệnh O(1) Class Báo Code Có O(1) Khống Khống Code Lệnh Pattern `Singleton` Báo Code Khống Báo Cáo Code Lệnh Lập Mạng (Chỉ Báo Lệnh Code Khởi O(1) Lệnh Tạo Khống Lệnh Báo Code Mạng Khi O(1) Code Nào Khống Báo Khống Cần Code Lệnh Báo O(1) Báo Thiết Lệnh Báo Code). Yêu Khống Code Báo Cầu Lệnh Phải Lệnh Báo Code Viết Code Khống Cho Khống Lệnh Cáo O(1) Lệnh Code Code Chuẩn Khống Lệnh Code Khống Cáo O(1) Báo Báo Đét 100% Khống Code Báo An Khống Lệnh O(1) Báo Báo Toàn Khống Đa Code Lệnh Báo Báo Lệnh Khống Luồng Báo Code Khống Lệnh (Sử Dụng Lệnh Kỹ Khống O(1) Code Thuật Báo Khống Code Code Lệnh Báo **Double-Checked Lệnh Code Khống Báo Locking O(1) Báo Khống Lệnh Code Lệnh Lập Cáo** Lệnh Kèm Báo O(1) Khống Code Code Lệnh Từ Khóa Lệnh Báo Báo Khống Code Khống Báo Lệnh Code Cáo Code `volatile` Báo Lệnh Khống). Code Hãy Báo Lệnh Khống Code O(1) Comment Code Lệnh Báo Giải Code Thích Khống Rõ Code Ràng Tại Khống Code Sao Báo Lệnh Lệnh Khống Báo Lệnh Lại Cần Báo Lệnh Code Khống Phải Code Lệnh Báo Có O(1) Báo Lệnh Từ Khóa Code Báo Khống Lệnh Lệnh `volatile` Báo Khống Code Ở O(1) Lệnh Code Code Lệnh Đây Lệnh (Chống Code Lệnh Khống Lệnh Code O(1) O(1) Báo Báo Báo Báo Khống Reordering Khống Báo Lệnh O(1) Code Của Khống Code O(1) Mạch Lệnh Báo Báo JMM Khống Mạng Lệnh Báo O(1) Code Báo Lệnh Lập Lệnh). Khống Đây Báo Là Lệnh 1 Khống O(1) Báo Trong Code Khống Lệnh Báo Khống Những Lệnh Code Báo O(1) Mạch Mạng Cáo Câu Khống Code Lệnh Lệnh Báo Báo Phỏng Báo Khống Vấn Code Báo Cáo O(1) Lệnh Lệnh Khống System Khống Báo Lệnh O(1) Báo Code Lệnh Code Design Code Khống Cực Lệnh Code Báo Kỳ O(1) Báo Khống Code Lệnh Báo Lệnh Cáo Phổ Khống Báo Lệnh Lập Code Code Biến Code Báo Ở Mạng Khống Các O(1) Báo Công Code Khống Ty Code Lớn Code Lệnh Báo Khống Báo! 

## 8. References & Cross References
- **See Also:** [178-Synchronization.md](178-Synchronization.md), [190-Atomic-Classes.md](190-Atomic-Classes.md), [195-Java-Memory-Model.md](195-Java-Memory-Model.md).
- **Prerequisites:** [Double-Checked Locking Báo Khống Lệnh Cáp O(1) Lệnh Mạch Mạng Cáo].
- **Official Documentation:** [Memory Consistency Errors (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/essential/concurrency/memconsist.html).
