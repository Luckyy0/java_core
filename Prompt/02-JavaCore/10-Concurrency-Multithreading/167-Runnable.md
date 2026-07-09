```yaml
Difficulty: Basic
Prerequisites:
  - OOP Interfaces
  - Functional Interface (Java 8)
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: High (Đặc biệt so sánh Runnable vs Callable)
Production Importance: High (Đơn vị nhỏ nhất của hệ thống Bể Luồng ThreadPool)
Java Version:
  - 1.0
  - 1.8 (Cắm cờ @FunctionalInterface)
```

# 167 - Giao Diện Công Việc (Runnable Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi Java được thai nghén vào năm 1995, các kỹ sư Sun Microsystems cần một "Hợp Đồng" (Contract) chuẩn mực để mô tả một **Khối Lượng Công Việc (Task)** có thể ném cho một Luồng (Thread) chạy.
**Động lực thiết kế:** `java.lang.Runnable` ra đời với một sứ mệnh duy nhất: Đóng gói 1 khối lệnh. Nó có triết lý thiết kế **"Bắn và Quên" (Fire and Forget)**. Khi luồng bốc nó lên chạy, Luồng Cứ Chạy Mù Quáng Cho Tới Hết, Không Cần Trả Về Bất Cứ Kết Quả Gì Lên Tay Người Khởi Động. Đơn Giản Là Cực Hạn Của Sức Mạnh.

## 2. Inheritance Hierarchy & Interfaces

```java
@FunctionalInterface
public interface Runnable {
    public abstract void run();
}
```
Cấu trúc Interface Nhỏ Nhất Hệ Mặt Trời (Chỉ có 1 hàm không đối số, không trả về). Từ JDK 1.8, nó được vinh danh bằng cờ `@FunctionalInterface`, chính thức gia nhập quân đoàn Lambda Expression của vũ trụ Functional Programming.

## 3. The 3 Fatal Limitations (Ba Căn Bệnh Chí Mạng Của Lịch Sử)

Sự Đơn Giản Của Cổ Đại Mang Lại 3 Vết Thương Không Thể Chữa Khỏi Mặc Định (Dẫn Tới Sự Khai Sinh Của Callable Sau Này).

### 1. Căn Bệnh Mù Trả Về (No Return Value)
Hàm `run()` có kiểu trả về là `void`. Nếu Bạn Quăng 1 File Báo Cáo Dài 1000 Trang Cho Thread Đọc Đếm Số Chữ. Thread Đọc Cực Khổ Xong, **NÓ KHÔNG CÓ CÁCH NÀO TRỰC TIẾP TRẢ SỐ CHỮ ĐÓ VỀ CHO HÀM MAIN!** Bạn Bắt Buộc Phải Chế Ra 1 Cái Biến Chung Ở Lõi (Ví dụ Tọa Độ Biến Rác Toàn Cục) Để Thread Điền Số Vào, Rất Dơ Dáy Memory Leak Vả Bẫy Tranh Chấp Trùng Xoáy (Race Condition).

### 2. Căn Bệnh Nuốt Lỗi Ngoại Lệ (Cannot Throw Checked Exception)
Hàm `run()` Được Khóa Khẩu Bằng Chữ Ký Không Mở `throws`. 
Nếu Bên Trong Code Của Bạn Cố Tình Bấm Phím Gọi Móc Vào Cơ Sở Dữ Liệu Gọi `Thread.sleep(1000)` Văng Lỗi Bắn Gãy Đường Mạng Sinh Sự `InterruptedException` Hoặc `IOException`. BẠN BẮT BUỘC PHẢI DÙNG KHỐI TRÓI CỐ ĐỊNH `try-catch` Ngay Tại Nóc! KHÔNG ĐƯỢC CHUYỀN LỖI LÊN HÀM MẸ. Sự Khốn Nạn Này Làm Code Ngập Ngụa Khối Lỗi Phình To.

### 3. Căn Bệnh Giấu Mộ Người Chết (Silent Death)
Nếu Bên Trong `run()` Chạy Va Mắt Ném Ra 1 Quả Bom Ngoại Lệ Bất Chợt (Lỗi Chia Cho Không `ArithmeticException` Hay Bắn Null Đỏ Lòe Dọc `RuntimeException`). Lỗi Bắn Xuyên Nóc Hàm Run Bể Đứt Sợi Xích. Thằng Thread Đó Tắt Thở Tĩnh Lặng Trượt Rơi Vực (Silent Crash). Hàm MAIN VẪN ĐỨNG TRƠ TRƠ KHÔNG BIẾT GÌ, Máy Vẫn Hát Nhưng Rỗng Chức Năng. 
Cách Khắc Phục Duy Nhất Là Dùng Kẹp Cáp Chống Bắn Lén `UncaughtExceptionHandler` (Rất Cồng Kềnh).

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Kỷ Nguyên Tối Cổ (Anonymous Inner Class)
```java
Runnable task = new Runnable() {
    @Override
    public void run() {
        System.out.println("Cạo Sơn Rỉ Code Cũ Tốn Giấy Chết Ngộp Lịch Sử");
    }
};
```
(Cách này tạo ra 1 cục rác Class File `.class` chình ình trên Ổ Đĩa lúc Biên Dịch).

### 4.2. Kỷ Nguyên Ánh Sáng Áp Đảo (Lambda Cực Tốc)
```java
Runnable modernTask = () -> System.out.println("Lướt Xuyên Gió Trăng Lambda O(1)!");
```
(Dùng Kỹ Thuật Bắn Gắn Hàm InvokeDynamic Trực Tiếp Qua Bộ Dịch Khỏi Tạo Mảng Lớp Thừa Thãi Cắn Rác Giấy RAM).

---

## 5. Execution Flow Analysis (Dòng Chảy Công Việc Trong Bể)

Tại sao lại Không Cứt Dính Code Chạy Trực Tiếp Ở Thread Mà Phải Gói Nó Vô Hộp `Runnable`?
Trả lời: **VÌ TRÁI TIM CỦA THREAD POOL BỘ MÁY**.
`ExecutorService` (Sẽ học bài Kế Tiếp) Nó Là Một Cái Cỗ Máy Nghiền Đúc Chứa Sẵn 1000 Cánh Tay Lính Trắng (Thread Sẵn). Nó Yêu Cầu Người Gọi API Phải Gửi Lệnh Việc Làm (Job) Ném Vào Nằm Chờ. 
`Runnable` Cực Kì Phù Hợp Cho Việc Ép Rác Nhiệm Vụ Bỏ Túi Xếp Hàng Chống Kẹt Băng Chuyền Xếp Thư Tự. (Ném Lệnh `pool.execute(Runnable)` O(1)). Nó Thể Hiện Sức Mạnh Tách Biệt Nền Tảng Architecture Mượt Chống Dính Mắc Module Liên Sợi Hoàn Hảo.

---

## 6. Internal Mechanism Rules (Sợi Chỉ Đỏ Gọi Mở Lõi JNI OS Ngầm)

Đừng Coi Thường Khái Niệm Phẳng `Thread` Không Kế Thừa Gì Cả.
Code Nội Bộ Của `Thread` Có 1 Cái Lỗ Bụng Nối Gắn Mở Interface:
```java
public class Thread implements Runnable {
    private Runnable target; // Đáy Khoang Chứa Mồi Nổ Runnable Của Nó

    public Thread(Runnable target) {
        this.target = target;
    }

    @Override
    public void run() {
        if (target != null) {
            target.run(); // Trực Tiếp Thọc Cáp Bấm Gọi Ngược Hàm Run Của Thằng Mồi Nổ
        }
    }
}
```
Lúc OS Kernel Gọi Ngược Hàm C Gắn Gọi Ngược C Java Móng JNI, Hàm Lõi Đầu Tiên Được Trỏ Bắn Phụt Trực Tiếp Chạy Bật Vào Bộ Máng RAM Trên Java Là Chính Là Hàm `run()` Của Hộp Container Bọc Đầu Trống Này Đó. Đổ Tốc Chạy Thông Suốt Liên Hoàn Không Bị Bắn Kẹt (Zero Wrapper Cost).

---

## 7. Performance Analysis Rules

| Tiêu Chí Bộ Nhớ | Anonymous Inner Class (`new Runnable{}`) | Lambda Expression (`() -> {}`) | Cảnh Báo Hiệu Năng Ngầm (Caveat)|
|-----------------|------------------------------------------|--------------------------------|----------------------------------|
| Tốc Độ Tạo Cấp  | Cấp Phát Gắn Sinh Mới RAM Hạt Nặng Thêm Object Lớp| Nén Ép Phun 1 Lần Gọi Lambda Gắn Trục Tốc Cháy Hạt Invoke (Siêu Nhanh) | Rất Ngon Nhưng Bẫy Memory Trượt Rìa. |
| Memory Trượt Leak| Trói Cột Con Trỏ Ngầm Kéo Áo Trói Nóng Cột Cha Ngoài Bao Bọc Giới (This Bound) | Sạch Mắt Đẹp Tẩy Cục Bộ | Nếu Lambda Nhòm Biến Mẹ Main Mặc Định (Capture Variable) Sẽ Đẻ Cục Bao Object Ngốn RAM Phụ Đỉnh! (Cấm Dùng Nóng Biến Rác).|

---

## 8. Version Evolution Rules
- **JDK 1.0:** Chào sân Tuyên Cáo Sinh Tử Giao Diện Định Dạng Công Việc Đơn Cơ.
- **JDK 1.5:** Quá Tù Túng Với Con Quái Mù Mắt Không Trả Data Báo Về Hàm Cấm. Nhóm Hạt Nhân Phát Triển Đẻ Bắn Sang Bản Vá `Callable` Vượt Mọi Yếu Điểm Của Thằng Nghèo Này.
- **JDK 1.8:** Tái Tạo Khung Xếp Tấn Thượng Đài Phong Chức `@FunctionalInterface`. 

---

## 9. Interview Questions

**1. [Deep] Tại sao Interface Cổ Lão Tôn Thờ Từ Xưa Lại Ép Hàm Cứng Khóa Vòng `void run()` Mù Trả Về Data Không Nghe Báo Cáo Mà Lại Văng Trượt Cốt Về Hư Cáo? Khuyết Điểm Thảm Khốc Nhất Có Thể Có Nếu Dùng Nó Ở Production Là Gì?**
- **Mục đích của câu hỏi:** Trắc nghiệm Thiết Kế Code Xuyên Thế Kỷ Vận Chuyển Đa Luồng Thread-Safe Giao Tiếp (Inter-thread communication).
- **Giải thích / Trả lời:** Bởi Vi Thiết Kế Từ Năm 1995, Đa Luồng Ở Mức Đơn Cơ Sơ Khai Nghĩ Rằng Ráp Gắn Song Song Lõi Tốc Độ Dội Data Thả Cờ Sống "Trực Trạng Gắn Rẻ Nhánh Gắn Súng Là Vất Quên" (Fire And Forget). Thảm Họa Sập Hố Rộng: Chuyên Viên Muốn Lấy Result Bắt Buộc Dội Code Sử Dụng Lỗ Phản Bộ Nhớ Trực Lộ Ngoài Khung Lấy Đón Xâu Code (Vd Gắn Mồi Array Kẹt Chặn Vào Đầu Vô Kẹt Xích Synchronized Block Rất Hay Dội Đổ Khối Lỗi). Hệ Sinh Thái 5 Năm Trôi Đứt Điểm Buộc Tung Chiêu Cuối Chặn Vá Gắn Thay Thế Đội Quân Rút Hợp Bắn Hồi Trả Nhóm Gói Tương Lai `Future` Hạt `Callable` Kín Mắc Phục!

**2. [System Design] Có Khuyên Dùng Hàm 1 Dòng Mạng Lambda `Thread t = new Thread(() -> s.call());` Đóng Xuyên Không Trong Một Cấu Trúc Khối Vòng Lặp Vạn Dòng 100,000 Request Web Của User Không?**
- **Mục đích của câu hỏi:** Bẫy Tạo Bắn Chỉ Sợi Móc Vô Tận OOM Crash Lộ Rõ Lỗi Kém Nghề.
- **Giải thích / Trả lời:** KHÔNG. CẤM TIỆT ĐÁNH TRƯỢT TỨC KHẮC. Gọi Lệnh Khởi Động Đập Trống Đẻ Phóng Lồng Trẻ Sơ Sinh Lambda Cho Vạn Thằng Sẽ Hủy Cháy Đỏ Chân Không Cắn Mạng RAM Đốt Khét Đứt Mạch Rụng Ổ Máy Vi Tính Treo Đuột Cháy Máy Hết Dữ Tốc Độ Chuyển Khung Hạt Hệ OS Overhead Hố Cháy Rác OOM Bơm Tràn Gẫy Cứng Vỡ Khung Mảnh Lỗi Dội Vô Sổ Sập (Tránh Dùng Khởi Bơm New Thread Thủ Công Gọi Vòng Mắc Rối). Lệnh Đóng Chặn: Góp Trọn Sổ Nhóm Trả `Runnable` Về Máy Pool Nghiền Luân Chuyển `ExecutorService.submit()`.

**3. [Basic] Bị Nhốt Vào Lồng Try-Catch Kẹt Lỗ, Vậy Muốn Xử Lộ Nát Exception Bay Gãy Rỗng Run Gửi Về Main Sửa Tắt Thì Quăng Mẹo Khai Mở Thế Nào Lệnh Cho Cỗ Mảng Vỏ Máy Sửa Biết Vệt Máu Cuối Còn Chừa?**
- **Mục đích của câu hỏi:** Handler Sự Cố Dị Dạng Đột Ngột Lõi.
- **Giải thích / Trả lời:** Máy Tính Bật Chặn Mọi Khe Lỗi Bắn Vào Bố Sảnh Main Do Dây Thread Cắt Ly Hoàn Toàn Lịch Sử Không Tương Cầu Vòng Sống Bọc Gắn Trở Lại. Buộc Tốc Áp Tròng Vào Đầu Thằng Cụ Trỏ Lệnh Mã `Thread.setUncaughtExceptionHandler((thread, exception) -> Cáp Chạm Ghi Rớt Báo Động Log Máu);` Khởi Khung Vọng Đội Mủ Trắng Nắp Hòm Kéo Gắn Nghe Rõ Vọng Kêu Oan Của Sát Exception Đâm Chết Lén Cuối Góc Chân Tường!

## 10. Exercises

- **Basic:** Tạo `Runnable` Lambda Quét Vòng Lặp In Mã Chữ Kí Bảng Chữ Cái Từ A Tới Z Đè Thẳng Góc Sáng Trưng Lướt Main. Gọi 5 Thằng Gọi Cắt Nhau Tốc Độ Nhanh Đè Xéo Chéo Vần Kéo Cùng. Cảm Nhận Được Mức Phân Mảnh CPU Lõi 1 Khung Không Đều Lịch Ngẫu Nhiên 
- **Implementation:** Chọt Bấm Tạo Cục Interface Mới Nén Gọn Kế Thừa Runnable Rỗng Kêu Mở Sát Nút Hàm Run Lồng Vượt `throws Exception`. Khởi Mở Móc Code Bắn Exception Cứng Thoải Mái Để Chiêm Cảm Giải Nén Sức Vượt Cấu Trúc Kẹt Dính Exception Ngạt Thở Cổ Tròn Xích Khóa Vòng 1.0!

## 11. References & Cross References
- **See Also:** [166-Creating-Threads.md](166-Creating-Threads.md), [168-Callable.md](168-Callable.md).
- **Prerequisites:** [106-Functional-Interfaces.md](106-Functional-Interfaces.md).
- **Official Documentation:** [Runnable Javadoc](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html).
