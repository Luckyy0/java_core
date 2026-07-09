```yaml
Difficulty: Basic
Prerequisites:
  - 167-Runnable
  - Generics
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: High
Production Importance: High
Java Version:
  - 1.5 (Generics & Concurrency API)
  - 1.8 (Cờ @FunctionalInterface)
```

# 168 - Giao Diện Tính Toán (Callable Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Suốt 10 năm từ 1995 đến 2004, hệ sinh thái Java chìm trong sự ngột ngạt của `Runnable`. Hàng triệu Coder phải viết các mảng Rác Biến Toàn Cục (Global Variables) rất bẩn chỉ để ép Thread trả về dữ liệu (vì hàm `run()` trả về `void` và nuốt chửng lỗi).
Đến Java 5 (Năm 2004), Cuộc cách mạng Concurrency bùng nổ cùng với sự ra đời của **Generics**. Đội ngũ JDK đã thiết kế ra một bản Nâng Cấp Tuyệt Trọng của Runnable, mang tên **`java.util.concurrent.Callable<V>`**. 
Sứ mệnh của nó: Cho phép MỘT CÔNG VIỆC CHẠY ĐA LUỒNG có khả năng TRẢ VỀ DỮ LIỆU CÓ KIỂU (Generics V) và CÔNG KHAI NÉM NGOẠI LỆ (Throws Exception) Lên Chờ Hàm Mẹ Bắt Bớ!

## 2. Inheritance Hierarchy & Interfaces

```java
@FunctionalInterface
public interface Callable<V> {
    /**
     * Computes a result, or throws an exception if unable to do so.
     */
    V call() throws Exception;
}
```
Cấu trúc cực kì vĩ đại vì nó giải quyết Dứt Điểm sự yếu kém cổ đại.

## 3. Healing The Wounds (Liều Thuốc Tiên Chữa Bệnh Cho Runnable)

Hãy nhìn vào Chữ Ký `V call() throws Exception;`. Nó mang 2 thanh kiếm đâm thủng 2 căn bệnh của Cổ Đại.

### Cứu Thế 1: Xóa Sổ Căn Bệnh Mù Trả Về (Returns `V`)
Bạn dùng Generic `Callable<Integer>`. Hàm `call()` bắt buộc trả về `Integer`. 
Thay vì Lén Lút Điền Điểm Số Qua Rìa Biến Ngoại Như `Runnable`, Bạn Chỉ Việc Dõng Dạc Return Thẳng Tại Hàm Lõi Của Sợi. Dữ Liệu Sẽ Được Gói Kín Trả Sạch Sẽ Về Cho Dòng Mã Trưởng Main Đang Đứng Rút Tiền Chờ Mua Mạng Ở Lớp Gọi Hàm Ngầm Dây Cáp (Thông qua Object `Future`). Cắt Đứt Tận Gốc Sự Tắc Nghẽn Giao Tiếp Mạng Bộ Nhớ Tranh Chấp! (Không ai cần Share Dữ Liệu Toàn Cục Nữa).

### Cứu Thế 2: Mở Cổng Ném Lỗi Quang Minh (Throws Exception)
Bởi vì Chữ Ký đã mở cờ `throws Exception`. Khối Code Xử Lý Bên Trong Hàm `call()` Được Quyền Thoải Mái Bóc Đứt Các Dòng Lỗi Đọc File `IOException` Hay Kết Nối Mạng Chậm Nút Nghẽn Bể Mà KHÔNG BỊ TRÓI BUỘC Ép Dùng `try-catch` Ngay Tại Trận Địa! Khối Ngoại Lệ Đó Trượt Xuyên Không Qua Băng Chuyền Dội Vút Lên Tay Thằng Chờ Đón Main Tự Xử Trí Dọn Rác Theo Thiết Kế Gọn Gàng Đỉnh Cao Nhất Lịch Sử Java.

---

## 4. Internal Mechanism & Usage Block (Bế Tắc Của Callable Và Chiếc Chìa Khóa)

> [!WARNING]
> **Bi Kịch Bị Cự Tuyệt Bởi Máy Ảo:** Bạn Có 1 Cái Task Rất Mượt Bằng `Callable`. Bạn Bọc Nó Bằng `new Thread(myCallable)`. Máy Ảo Compiler Java VẢ NGAY VÀO MẶT BẠN 1 CÚ LỖI ĐỎ CHÓT TỪ CHỐI DỊCH MÃ!

Tại sao? 
Bởi vì Trái Tim Lõi Phân Luồng Ngàn Đời Lịch Sử Của Gốc C HĐH (Class `Thread`) **CHỈ BIẾT NẮM LẤY TAY CỦA `Runnable`**. Class `Thread` Không Hề Biết `Callable` Là Thằng Nào Cả! (Constructor của Thread Nhận Mọi Dòng Object Bọc Kín Giao Diện Runnable Mà Thôi).

Vậy Làm Sao Để Chạy `Callable` Ra Sợi Luồng Mới Dây Khung?
**Bắt Buộc Phải Dùng Lò Đúc Gắn Khớp (Băng Chuyền Trung Gian). Có 2 Đám Kĩ Thuật Sau:**

### Cách 1: Dùng Bộ Cáp Chuyển Đổi Đơn Tuyến `FutureTask` (Manul Khó Nhọc)
`FutureTask` là 1 Lớp Thiên Tài Mang Dòng Máu Lai 2 Cửa. Nó Đích Thân Đội Mũ `Runnable` Để Đi Xin Nước Thằng Máy Cấp Thread. Đồng Thời Bụng Nó Nuốt Lấy Quả Bom Mìn `Callable`.
```java
// 1. Tạo Gói Việc Nặng Có Trả Data.
Callable<Integer> task = () -> {
    System.out.println("Đang Xử Lý Gói Đa Luồng Của Tao Rất Nguy Hiểm");
    Thread.sleep(2000); 
    return 100;
};

// 2. Nhét Gọi Nó Vào Ống Cáp Đệm FutureTask (Vì FutureTask Là Runnable)
FutureTask<Integer> futureTask = new FutureTask<>(task);

// 3. Đút Cáp Bọc Ngoài Này Cho Động Cơ Luồng Chạy
Thread t = new Thread(futureTask);
t.start(); // Khởi Chạy!

// 4. Thread Main Đứng Rút Lấy Tiền Kẹp Dữ Liệu Gọi Cáp Trả
Integer result = futureTask.get(); // Lệnh Chặn Đứng Main Đợi Lấy Kết Quả 100!
System.out.println("Lấy Tiền Xong: " + result);
```

### Cách 2: Dùng Sức Mạnh Súng Bắn Nhạc Trưởng Mạng ThreadPool (Hiện Đại Cực Tốc)
Không Chơi Kẹp Gọi Nối Đi Tay Dây Khung. Dốc Đổ Hết Hàng Nghìn Quả Bơm Lệnh Này Vô Pool Hồ Hút.
```java
ExecutorService pool = Executors.newFixedThreadPool(2);
// Ném Quả Mìn Xuống Hồ Sâu. Máy Trả Lại Cái Phiếu Sổ Nhận Data Gọi Tên Là Future
Future<Integer> receipt = pool.submit(() -> { return 500; });

Integer data = receipt.get(); // Trả Phiếu Để Xin Lại Tiền
```

---

## 5. Comparison Table (Đấu Trường Callable vs Runnable)

| Tiêu Chí Quyết Định | `java.lang.Runnable` (1995) | `java.util.concurrent.Callable` (2004) |
|---------------------|-----------------------------|----------------------------------------|
| **Chữ Ký Hàm Tâm**  | `void run()`                | `V call() throws Exception`            |
| **Loại Dữ Liệu Trả Về** | `void` (Mù Đặc Không Data, Fire and Forget) | Trả Về Kiểu `<V>` Theo Yêu Cầu Gắn Generic Nhập Vào. |
| **Báo Ngoại Lệ Check**| Cấm Đội Ngoại Lệ Khỏi Vòng Kẹp Nhốt Code `try-catch`. | Phóng Rộng Kênh Kéo Ném Lỗi Trả Lùi Về Bắt Ở Nhạc Trưởng Bấm Lệnh Bơm Chạy.|
| **Tương Thích OS Hạt**| Khớp Khít Với `new Thread(runnable)`. Trực Diện. | Không Thể Khớp `Thread`. Đòi Bộ Điều Hướng Đệm Trung Gian Như `FutureTask` Hoặc Pool. |
| **Vai Trò Kiến Trúc** | Code Xử Lý Chạy Gầm Chìm Chờ Rác Lắng Ngầm (Job Background Mù). | Xử Lý Công Việc Hóa Dữ Liệu Tính Tiền Kéo Kết Quả Ngay Tắp Lự (Task Processing). |

---

## 6. Interview Questions

**1. [Deep] Bạn Code Gọi 1 Khối Việc Bằng Callable Xong Bấm Gọi Executor Bơm Chạy. Khối Việc Xảy Ra NullPointerException Phá Cỡ Đứt Dây Luồng Sập. Lỗi Kia Sẽ Nhảy Đi Đâu? Có Làm Chết Chương Trình Crash Đỏ Màn Hình Log Console Ngay Tức Khắc Không? Lập Trình Viên Đón Chặn Ở Đâu?**
- **Mục đích của câu hỏi:** Trắc Nghiệm Đáy Cơ Khí Cơ Cấu Ném Gắn Exception Qua Đường Cáp Ống.
- **Giải thích / Trả lời:** Điểm Độc Tôn Của Callable Khác Lạc Gãy Vỡ Silent Crash Của Runnable Nằm Ở Đường Băng Chuyền Dội Mã Gấp.
Lúc Sợi Luồng Nhánh Bị Bắn Đứt Nghẽn Gãy Vỡ Vì Trái Bơm Ngoại Lệ Bên Trong Hàm `call()`. Hệ Máy Xúc Tĩnh Lặng Lấy Quả Bom Lỗi Đó Nhét Vào Khung Phiếu Trả Lại `Future`. 
**SỰ ĐÁNG SỢ LÀ:** Log Màn Hình Báo Console Hoàn Toàn TĨNH LẶNG (Không Crash Đỏ Rách Mắt Ngay Tức Thời Như Lệnh Thường Bắn Main Bật Nắp Quan Tài).
Chỉ Khi Nào Hàm Mẹ (Main Hoặc Thread Trưởng) Dùng Phiếu Chờ `Future` Nhấn Mở Rút Cửa Gọi Lệnh **`receipt.get()`**. Lập Tức Quả Bom Chờ Bị Mở Bơm Bung Xé Ra Đập Khét Đạn `ExecutionException` Bọc Hết Nguyên Nhân Cốt Tủy Thằng Null Đứt Cáp Vào Mắt Kẻ Cầm Nắm Phiếu Rút Thưởng Đoạn Code Đứng Trực Nơi Xin Data. 

**2. [System Design] Có Cần Phải Đổi Toàn Bộ Runnable Của Server Thành Lệnh Callable Hết 100% Cấu Trúc Để Cho "Hiện Đại, Tốt Hơn" Nhất Là Vấn Đề Try Catch Mã Hay Không?**
- **Mục đích của câu hỏi:** Đánh Giá Tính Chọn Lọc Công Cụ Của Kỹ Sư Thiết Kế. 
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG VÀ CỰC KỲ SAI LẦM NẾU LÀM NHƯ VẬY. Tôn Chỉ Là: Callable Chỉ Chế Sinh Cho MỤC ĐÍCH CÓ SỐ DATA ĐẦU RA. 
Nếu Nhiệm Vụ 100,000 File Lắng Rác (Ví Dụ Server Rảnh Rỗi Gom Lượm Chuyển Nhật Ký Ghi Đĩa Xóa File Trống Không Cần Hồi Báo Tình Trạng Bắt Ai Nhận Tình Báo File Quét). Dùng Callable Trả Về Mảnh Boolean Cờ Hiệu Phí Phạm Sức Nặng Ép Tạo Gọi Lưu Phiếu Mã `Future` Vô Ích Đứng Giữ Tải Trọn RAM. Phải Đóng Bằng `Runnable` Cực Rẻ Giấy O(1) Đẩy Sâu Dưới Gầm Tự Đi Xử Tự Giết Xóa Nhịp Nhàng. Tự Xử Lỗi Bắt Code Bằng Sức Lọc Riêng. Đừng Đem Súng Đại Bác Đóng Đinh Muỗi.

**3. [Basic] Vì Sao Ta Không Đi Đường Thẳng Mà Cấu Trúc Lại Đưa Hàm C Kẹp Java Thread Chống Không Nhận Cửa Callable Vô Gọi Trực Tiếp Lịch Sử? Sao Không Nâng Cấp JDK Thêm Constructor Thread Mới?**
- **Mục đích của câu hỏi:** Lịch Sử Phân Tách Thiết Kế Cấp C.
- **Giải thích / Trả lời:** Mã Đáy HĐH System Trực Mạch Tạo Chạy OS Thread Chỉ Hiểu Duy Nhất Vận Hành Cơ Trạng Hàm Nhảy Phẳng Tĩnh 0 Truyền Trả Kiểu Tới Hàm Mẹ Sáng (Bản Ngã Thread Chỉ Là Điểm Chết Dòng Code Con Trỏ Phá Rối Nảy Song Song, Không Có Tính Liên Kết Mạng Lưới Rút Nối Giữa Các Đỉnh Hàm Memory Tầng Sâu Nhau Cùng Chỗ Của Con Trỏ Gọi Bức). 
Tức Là Khi Bạn Tạo Sợi Tách Nền Không Gian Chạm Song Bức Chéo Đỉnh, Thì Không Còn Gái Cha Hay Luồng Gọi Trưởng Cắt Đường Kẻ Cạnh Nhau Trực Mức Bắn Lệnh Xin Return Ở Giây Chạy. Muốn Lấy Data Mốc Lưới Buộc Phải Chế Túi Khung Kép Chia Sẻ Độc Cầu Chung Nối Rút Trả Nối Rắn Giao Hẹn. Cục Lớp `FutureTask` Bóc Giải Chặn Chính Việc Dơ Đó. Đừng Vá Hư Máy C.

## 7. Exercises

- **Basic:** Tạo Kẹp Mạng `FutureTask` Trói `Callable<String>` Code Bụng Ngủ Kích 2 Giây Đảo Code Trả Về Dòng Lời "Tôi Đã Ngủ Sướng Lợi!". Thả Nó Trượt Lệnh OS Tốc Động Cơ Mới Mẻ Nhất. Cắm `System.out.println("Xin Xỏ Vết Tiền Đợi: ")` Và Mã Chặn `task.get()`. In Ra Sẽ Thấy Tức Trạng Main Bị Ếm Bùa Đợi Khóa 2 Giây! 
- **Implementation:** Khai Triển Cố Thọc Lệnh Khóa Bom Đứt `throw new IOException()` Giữa Bụng Hàm Call Và Kéo Không Gian Ở Gọi Rút Nón Get Không Try Catch, Bạn Sẽ Được Đấm Xem Bóng Tối Của Khối Gãy Gói Wrap Lỗi `ExecutionException` Cực Ảo Xuyên Kênh Tường Tầng 1 Main Đỏ Tím.

## 8. References & Cross References
- **See Also:** [167-Runnable.md](167-Runnable.md), [169-Future.md](169-Future.md).
- **Prerequisites:** [92-Generics.md](92-Generics.md).
- **Official Documentation:** [Callable (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Callable.html).
