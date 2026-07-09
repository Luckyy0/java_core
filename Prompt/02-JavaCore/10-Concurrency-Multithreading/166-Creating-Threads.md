```yaml
Difficulty: Basic
Prerequisites:
  - OOP (Inheritance vs Interfaces)
  - 165-Thread-Lifecycle
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Extremely High (Đặc biệt bẫy lỗi gọi hàm run() thay vì start())
Production Importance: High
Java Version:
  - 1.0 (Lõi Thread & Runnable)
  - 1.8 (Lambda Expression)
```

# 166 - Tạo Lập Luồng (Creating Threads) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Để một đoạn code chạy song song (hoặc đồng thời) với luồng chính (`main`), bạn phải bọc nó vào một Hạt Nhân Luồng.
Bài viết này mổ xẻ tận gốc 2 cách tạo Luồng Cổ Điển nhất trong Java: **Kế thừa Class `Thread`** và **Thực thi Interface `Runnable`**. Qua đó, làm rõ tại sao giới Coder chuyên nghiệp Khinh Bỉ cách Kế thừa Class và Tôn Sùng cách dùng Interface (Nguyên lý Composition over Inheritance). Đồng thời giải thích Bug kinh điển nhất lịch sử Đa luồng: Sự nhầm lẫn giữa gọi lệnh `run()` và `start()`.

## 2. Core Concepts & Syntax (Cú Pháp Và Khái Niệm Lõi)

### 2.1. Cách 1: Kế Thừa Lớp `java.lang.Thread` (Cách Tồi Tệ)
Trực tiếp nhận Cha Con với Cỗ Máy Luồng của Java.

```java
// 1. Tạo Class Con Kế Thừa Thread
class MyWorker extends Thread {
    @Override
    public void run() {
        System.out.println("Luồng 1 đang chạy Rửa Chén: " + Thread.currentThread().getName());
    }
}

// 2. Chạy nó ở Main
public class Main {
    public static void main(String[] args) {
        MyWorker t1 = new MyWorker();
        t1.start(); // BẤM NÚT START ĐỂ BẮT ĐẦU VÒNG LUÂN HỒI
    }
}
```
**Khuyết điểm Chí Mạng:** Ngôn ngữ Java CẤM Đa Kế Thừa Class (Không Thể Có 2 Bố). Nếu `MyWorker` đã lỡ kế thừa `Thread`, nó CẢ ĐỜI KHÔNG THỂ KẾ THỪA class nào khác (Vd: `class MyWorker extends Employee, Thread` ➔ Báo Lỗi Compile). 

### 2.2. Cách 2: Bọc Cốt Giao Diện `java.lang.Runnable` (Cách Chuẩn Mực Vàng)
Tách rời Cỗ Máy Động Cơ (Thread) và Khối Lượng Hành Lý Cần Chở (Runnable Task).

```java
// 1. Gắn Huy Hiệu Công Việc Runnable
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Công Việc 2 Quét Nhà: " + Thread.currentThread().getName());
    }
}

// 2. Chạy nó ở Main
public class Main {
    public static void main(String[] args) {
        MyTask task = new MyTask(); // Khối Hành Lý
        Thread t2 = new Thread(task); // Quăng Hành Lý Vào Thùng Của Động Cơ
        t2.start(); // Khởi Động Động Cơ Mới!
    }
}
```
**Ưu Điểm Vĩ Đại:**
- Vì Java Cho Phép Implement Hàng Vạn Interface Cùng Lúc. Class `MyTask` có thể Tha Hồ Kế Thừa Bố `Employee` và Implement Thêm Interface `Serializable`, Cực Kỳ Linh Hoạt (Mở Đường Kiến Trúc).
- Tách Biệt Nhiệm Vụ Rõ Ràng. Đối Tượng Bọc Code Làm Việc (Task) Không Dính Dáng Chết Vào Cỗ Máy Phân Luồng (Thread Engine). Đây Là Tiền Đề Cực Lớn Để Đẩy Code Này Vào Lõi **ThreadPool** Hiện Đại Phân Phát Rác.

### 2.3. Cách 3: Kỷ Nguyên Lambda (Java 8+)
Vì `Runnable` là 1 Functional Interface (Chỉ Có 1 Hàm Duy Nhất Mồ Côi `run()`). Mọi Dòng Code Cồng Kềnh Khai Báo Ở Trên Được Tiêu Diệt Thành 1 Dòng Tuyệt Cú:

```java
Thread t3 = new Thread(() -> {
    System.out.println("Lambda Chém Gió Tốc Độ: " + Thread.currentThread().getName());
});
t3.start();
```

---

## 3. Internal Mechanism (Bí Mật Tầng Ngầm Móng Lệnh `start()`)

Đây là Trọng Tâm Đắt Giá Nhất Bài Này!
**CẤU TRÚC KINH ĐIỂN CỦA ĐẠI CHIẾN `start()` VS `run()`**.

Giả Sử Thằng Thực Tập Gõ Bậy Bạ Code Này Vào Hệ Thống Trọng Yếu:
```java
Thread t = new Thread(() -> {
    System.out.println("Ta Làm Vua Tên Là: " + Thread.currentThread().getName());
});
t.run(); // LẬP TRÌNH VIÊN THỰC TẬP GÕ HÀM run() THAY VÌ start()!!!
```
Máy Tính Có Chạy Không? **CÓ! ĐOẠN CODE BÊN TRONG VẪN IN RA BÌNH THƯỜNG KHÔNG VĂNG 1 EXCEPTION NÀO HẾT.**
Vậy Lỗi Ở Đâu? Lỗi Nằm Ở Chỗ **NÓ CHẠY BẰNG LUỒNG MAIN CŨ (LUỒNG GỐC), CHỨ KHÔNG ĐẺ RA LUỒNG MỚI!** Kết Cục: Mọi Thứ Bị Nghẽn Nối Đuôi Chặn Đứng Nhau, Mọi Lỗ Nỗ Lực Thiết Kế Code Đa Luồng Đổ Sông Đổ Biển Thành Đơn Luồng (Chậm Tắc Ngộp Hệ Thống).

### Bí Mật Mã Cấp Nhân (C Code) Móc Lưng Java Thread
Khi Gọi Lệnh `start()`. Mã Nguồn Mở Hotspot JVM (JDK 8) Có Viết Gì?
```java
public synchronized void start() {
    if (threadStatus != 0) throw new IllegalThreadStateException();
    // ...
    start0(); // GỌI LỆNH JNI (Native Method)
}

private native void start0(); 
```
Lệnh `start0()` Kêu Réo Thẳng Xuống Phía Ngôn Ngữ C / C++ Nằm Dưới Đáy Máy Ảo JVM. Ở Dưới Đó Nó Viết Code Gọi Hàm Phân Thân Luồng Của Hệ Điều Hành Windows/Linux (Vd Hàm `pthread_create()` Hoặc `CreateThread()`). 
Chỉ Khi Lệnh C Này Chạy Xong. HĐH Mới Cắt Cấp Cho Java Một Lãnh Địa Khung Cắt Chạy Chéo Nhau Cấp OS. Rồi Thằng HĐH Mới Ngầm Chọt Tay Bấm Gọi Ngược Lại Cái Hàm `run()` Nằm Trơ Trọi Ở Phía Trên Java Bạn Cung Cấp Để Thả Dữ Liệu Chạy Xoáy. 
👉 ĐÓ LÀ LÝ DO Bạn KHÔNG THỂ Bấm Nút Hàm Tĩnh Chết Gốc Mảng Trắng Trơn Bằng Tay Được. 

---

## 4. Performance Analysis (Cơn Bão Overhead Bố Rác)

Tạo Thread Khổ Sở Tới Mức Nào Về Mặt Cắt Giấy Tờ OS?
1. **Memory Cấp Phát Khủng:** Vừa Khởi Động `new Thread()`. Chỗ Này Mất 1MB RAM Trống Cắm Xuống Bãi Stack Chờ (Để Nhỡ Nó Gọi Hàm Đệ Quy Sâu). 
2. **Chi Phí Syscall Bò Chậm:** Gọi Hàm Xuống C OS Mất Vài Mili Giây Ép Treo Lệnh. Nếu Bạn Bắn Vào 10,000 Request Mới Tạo 10,000 Luồng, Việc Xin Phép Giấy HĐH Tốn CPU Khủng Khiếp, Đè Bẹp Hoàn Toàn Tốc Độ Của Thằng Request. 
3. Hậu Quả Áp Dụng: Ngày Nay KHÔNG AI Đi Gọi Hàm Tạo Cổ Hủ Này Trực Tiếp Bằng Tay Ở Mảng App Sản Xuất Production Rộng Rãi. Mọi Bước Đi Bắt Buộc Đổi Về Hệ Thống Lò Bơm **ExecutorService (ThreadPool)** Chuẩn Bị Sẵn Lính Bơm Vào. (Khái niệm Phân Tích Bài Sau).

---

## 5. Comparison Table (Đấu Trường So Sánh Cách Tạo Luồng)

| Tiêu chí | Kế thừa lớp `Thread` (Extend) | Đóng bọc `Runnable` (Implement) |
|----------|-------------------------------|---------------------------------|
| Thiết kế Cấu trúc | Cứng ngắc. Khóa chết đường Cưới Cha Khác do Java Cấm Đa Kế Thừa. | Siêu Uyển Chuyển (Composition). Thoải Mái Cưới Ai Tùy Thích. |
| Phân mảnh Rác Sinh Chế | Dính Chết Chặt Nhiệm Vụ Vào Động Cơ Chạy Luồng (Coupling Nặng). | Hành Lý Công Việc Tách Rời Hẳn Động Cơ Đu Đẩy Mượt Cáp (Loosely Coupled). |
| Trọng Lực Bơm Xoáy ThreadPool | Chết Dính Tịt. Lò Đúc Không Nhận Thùng Có Máy Tự Động. | Lò Đúc ThreadPool Bơm Nát Hàng Ngàn Gói Chờ Mượt Mà. Mọi Hàm API Của Java Phải Đút Hộp Runnable Này Trơn Láng. |

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Thấy Đoạn Code Này Chạy Báo Bug OOM Treo Màn Hình. Bạn Khóc Giải Cứu Thế Nào Khi Bạn Hiểu Thread 1 Lệnh Và Gọi Main? Đoạn Lệnh `t.run()` Ngang Hàm Main Đó Nếu Nó Lặp `while(true)` Thì Đoạn Code B Bên Dưới `t.run()` Có Bao Giờ Được Chạy Không?**
- **Mục đích của câu hỏi:** Sai Lầm Run Và Start Cực Độc Sóng Bẫy Treo Code Main Ẩn.
- **Giải thích / Trả lời:** Nếu Lập Trình Viên Đánh Trượt Khớp Tay Bấm Nút Gọi Nhầm Hàm Cùi Trơn Đuột Bụng Bỏ Khóa `t.run()` Vào Lõi. Nó Trực Tính KHÔNG HỀ Tạo Luồng Mới Nào Cả. Luồng Mẹ MAIN Chạy Tới Dòng Đó Bị Bơm Xoáy Đổ Rác Lao Chìm Hẳn Vào Vòng Lặp Vô Cực Nằm Trọn Ở Trong Hàm Run Đó Mãi Mãi Vĩnh Viễn Treo Không Lối Thoát Lộ Điện. Code Mọi Đoạn Dòng Logic Hệ Thống Ở Ngay Dưới Dòng Chặn Đó Vĩnh Viễn Cúp Điện Tịt Đen Cấm Bước Vào Cửa Lên Kế Hoạch.
Cách Cứu Cực Dễ: Mở Máy Sửa Rõ Lệnh `t.run()` Biến Hóa Phép Về Đúng Quy Chế Của OS Khai Trận Cờ Hiệu Phân Nhanh Bằng Lệnh Dốc Đỉnh Mã Đóng Tự Động Đảo Nhịp Nén Cắt Lớp Phôi OS: `t.start()`. Lúc Này Luồng Mới Rẻ Cây Chạy Nhánh Của Nó. Luồng Main Mẹ Đi Qua Bước Phăng Phăng Gõ Vào Lõi Cụm Chạy Phía Dưới Xuyên Suốt Hệ Dây.

**2. [System Design] Tại Sao Thiết Kế Của Mọi Cuốn Sách Giáo Khoa Lịch Sử Cao Cấp Nhất Cuộc Đời Clean Code OOP Nhấn Trọng Điểm Đi Dập Khóa `Runnable` Tuyên Chiến Hạ Lệnh Tiêu Hủy Việc Gắn Cắm Code Trược Kế Thừa Kéo Đuôi Lớp Luồng Thread Vào Đít Lớp Hiện Trạng Của Ứng Dụng Khách Hàng Mình Viết (Ví Dụ Thằng Chuyển Phân Tích Tính Tiền Nợ Hóa Đơn Lương `class SalaryCalculator extends Thread`)?**
- **Mục đích của câu hỏi:** Nguyên Tắc Clean Architecture Kép Gắn (Composition over Inheritance).
- **Giải thích / Trả lời:** Thẩm mỹ Kiến Trúc: Lớp `SalaryCalculator` Bản Ngã Là Kẻ Tính Tiền Kế Toán Toán Học Logic Nghiệp Vụ Chứ Nó Không Có Sinh Ra Hình Trái Cây Luồng Thread Của Máy Tính Ảo Hệ Điều Hành Nhúng Mạng Điện. Bắt Ép Ép Trái Nợ Kế Toán Của Kế Toán Trở Thành Đứa Con Trực Tiếp Của Dòng Máu Mẹ Máy Xúc Phân Luồng Thread Hệ Cứng Là Vi Phạm Cốt Lõi Tách Trách Nhiệm SRO (Single Responsibility Principle) Đấm Thẳng Phá Bỏ Sức Mạnh Tách Rời. Đóng `Runnable` Ép Code Nhiệm Vụ Vô Đúng Quy Chế Trách Nhiệm. Về Sau Nhạc Trưởng Quẳng Nắm Gói Này Vô Pool Khác Dễ Dàng Không Bị Khóa Thắt Tròng Cổ.

**3. [Basic] Tạo Thread Bằng Lambda Rất Đẹp Vòng Chữ Gắn Khớp. Nhưng Có Thể Bấm Gọi 2 Lần Hàm Khởi Rung Chạy Nhảy `start()` Ở Đúng 1 Thread Lambda Đẹp Trắng Ấy Mở Rộng 2 Luồng Không Bắn Nhau Bug Gãy Hay Rụng Exceptions Gì Xảy Bơm Lên Cảnh?**
- **Mục đích của câu hỏi:** Trạng Thái Vòng Lặp Cuộc Đời.
- **Giải thích / Trả lời:** KHÔNG. Ăn Trọn Máy Ném Vỡ Kính Rụng Dây Phanh `IllegalThreadStateException`. Mỗi Trái Object Thread Tạo Dù Rụng Hay Lambda Bơm Bọc Thì Chỉ Mang Đúng Trọng Số Mệnh Bấm `start()` 1 Lần Duy Nhất Đi Thẳng Theo Sợi Đời Nó. Cố Xoáy 2 Lần Máy Chặn Vỡ Mặt! 

## 7. Exercises

- **Basic:** Tạo Dòng Class Code Kế Thừa Trực Tiếp Bố Thread Chạy Vòng 3 Lần Ghi Ra Chuỗi In. Tạo Khối Thứ 2 Bằng Áo Bọc Giao Diện Lambda Tròn Vuông Chạy Vòng Đan Chéo Nhau Dưới Code Thằng Main Thả Xuất Bấm Nút Lệnh Hàm Còi Khởi Tạo `start()`. In Cùng Khúc Gộp Thread.currentThread().getName() Để Xem Tốc Độ Thằng Nào Chạy Mượt Móng Chéo Rối Loạn Mắt.
- **Implementation:** Chọc Quấy Lệnh Xóa Bấm Rỗng Kẻ Đuôi Gọi Run Trống Chạy Đè Xem Số Đếm Bằng Đôi Mắt Rõ Sự Kẹt Hàng Cứng Chết Hóc Của Kẻ Kẹt Phím Hàm Rỗng Cửa Mẹ Của Nó Bị Block Không Quát Tháo Báo Hại Lỗi Cả. 

## 8. References & Cross References
- **See Also:** [165-Thread-Lifecycle.md](165-Thread-Lifecycle.md), [175-ThreadPoolExecutor.md](175-ThreadPoolExecutor.md).
- **Prerequisites:** [40-Abstraction.md](40-Abstraction.md), [107-Lambda-Expressions.md](107-Lambda-Expressions.md).
- **Official Documentation:** [Thread Class (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.html), [Runnable Interface (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html).
