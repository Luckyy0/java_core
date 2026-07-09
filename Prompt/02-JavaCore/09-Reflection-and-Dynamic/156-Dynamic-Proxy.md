```yaml
Difficulty: Hard
Prerequisites:
  - 146-Reflection
  - 149-Method-API
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Extreme (Chìa khóa để trả lời câu hỏi "Spring AOP hoạt động thế nào?")
Production Importance: Extreme (Lõi của Spring AOP, Hibernate Lazy Loading, Feign Client)
Java Version:
  - Java 1.3
```

# 156 - Kẻ Đóng Thế Hoàn Hảo (Dynamic Proxy) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Làm thế nào mà Spring có thể biến 1 cái Hàm Lưu Dữ liệu bình thường thành 1 cái Hàm Có Khả Năng Tự Động Mở/Đóng Transaction (Giao dịch) chỉ bằng cách dán Dấu mộc `@Transactional` lên đầu? Hàm của bạn Không hề có dòng Code mở Transaction nào cả! 
Đó là nhờ Ma Thuật **Dynamic Proxy (Đại Diện Động)**. Spring Không Cho Bọn Khách Hàng Gọi Trực Tiếp Vào Class Của Bạn Nữa, Nó Đem Giao Cho Khách Hàng 1 Kẻ Đóng Thế Gương Mặt Y Hệt Bạn. Mọi Hành Động Đều Đi Qua Kẻ Đó Để Bị Kiểm Soát.
Kết thúc bài học, bạn sẽ hiểu được Cơ chế đẻ Class Tàng Hình lúc Runtime của `java.lang.reflect.Proxy`, Nắm được Nhược Điểm Chí Mạng của Proxy Gốc Java, và Hiểu thấu trái tim của Spring AOP (Aspect-Oriented Programming).

## 2. Kẻ Đóng Thế Là Gì? (The Proxy Pattern)

Tưởng tượng Bạn là một **Ngôi Sao Điện Ảnh** (Real Object). Bạn có hàm `kyTen()`.
Bạn thuê một **Người Quản Lý** (Proxy).
Khách hàng muốn xin chữ ký Không Được Chạm Vào Bạn Nhé. Khách Hàng Gọi: `nguoiQuanLy.kyTen()`.
Anh quản lý sẽ làm gì?
1. Lấy 100 Đô la tiền phí. (Hành động chặn trước - Before Advice).
2. Mang giấy vào phòng đưa cho Ngôi Sao thật sự Tự Ký Bút. (Gọi vào hàm Real Object).
3. Gói Giấy Lại Bằng Vàng. (Hành động kẹp sau - After Advice).
4. Giao giấy cho Khách Hàng.

**Hệ Quả Lớn Nhất:** Ngôi Sao KHÔNG CẦN BIẾT vụ thu tiền và bọc vàng. Ngôi Sao chỉ tập trung vào Logic Cốt Lõi là Ký Tên (Business Logic). Mọi việc Linh Tinh (Thu tiền, Mở Transaction, Check Phân Quyền) Quản Lý Lo Trọn!

## 3. Chế Tạo Lớp Tàng Hình Lúc Runtime (`Proxy.newProxyInstance`)

Để Máy Ảo Java Đẻ Ra Một Kẻ Đóng Thế (Không hề tồn tại File `.class` Dưới Đĩa), Bạn BẮT BUỘC Phải Báo Cáo Kẻ Đó Sẽ Hóa Trang Mang Gương Mặt Của **Interface** Nào.
*LƯU Ý SINH TỬ: Java Dynamic Proxy Nguyên Bản CHỈ ĐÓNG THẾ ĐƯỢC CHO INTERFACE, Nó Bó Tay Phá Khóa Trước Class Cứng Tĩnh!*

```java
// 1. Interface Giao Kèo Gương Mặt
public interface NganHang {
    void chuyenTien();
}

// 2. Kẻ Chịu Cày Cuốc Thật Sự (Real Subject)
public class NganHangThucTe implements NganHang {
    public void chuyenTien() { System.out.println("Đang Bơm Tiền..."); }
}
```

**BẬT LÒ NẶN ĐÓNG THẾ ĐỘNG:**
```java
NganHangThucTe realObj = new NganHangThucTe();

// TRỤC NẶN CLASS TÀNG HÌNH (Giao Diên Y Hệt Real Object)
NganHang keDongThe = (NganHang) Proxy.newProxyInstance(
    // 1. ClassLoader Bơm Lên: Lấy Của Interface Này Khởi Chạy
    NganHang.class.getClassLoader(), 
    
    // 2. Mảng Gương Mặt (Interfaces) Nó Cần Đeo Mặt Nạ
    new Class<?>[] { NganHang.class }, 
    
    // 3. BỘ NÃO XỬ LÝ (InvocationHandler) - Sẽ Học Kỹ Ở Bài Sau 157
    new InvocationHandler() {
        @Override
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            System.out.println("GHI LOG: Chuẩn bị chuyển tiền Nhe Khách Mạng!"); // Bọc Trước
            Object result = method.invoke(realObj, args); // Ép Kẻ Có Thật Chạy Cốt
            System.out.println("GHI LOG: Lệnh Bơm Tiền Thành Công Tốt Nhất!"); // Bọc Sau
            return result;
        }
    }
);

// Khách Gọi Vô Kẻ Đóng Thế Khúc Rỗng Báo Văng Code Chạy (Thực Chất Kéo Xuyên Kẹp Log):
keDongThe.chuyenTien();
```

## 4. Sự Bất Lực Khúc Kẻ Đóng Thế Java Lõi Cũ (Gặp CGLIB / ByteBuddy)

**Nhược Điểm Bị Chửi Nhiễu Nhất Của Công Cụ Mặc Định Mảng Proxy Này LÀ GÌ?**
Nó Ép Buộc Kẻ Đứng Sau Lưng Phải Có Khai Khúc Interface. 
Nếu Bạn Viết 1 Class Thẳng `UserService` Không Hiện Trạng Có Mảng Interface `IUserService` Nào Cả Trút Đáy Code Tối Thiểu. 
Spring Mắc Lỗi Không Thể Nào Đẻ Ra Mặt Nạ Java Proxy Cho Nó Được Bằng Lõi Chạy Này. (Khách Gọi Gãy Máy Báo Bể Proxy ClassCastException Liền Nút Xoáy Văng).

**Hướng Khắc Phục Sinh Sôi Spring Trút Vách (CGLIB Chạm Đỉnh):**
Để Bọc Transaction Cho 1 Lớp Cứng Trơ Chống Không Có Interface. Spring Bơm Vô Thư Viện **CGLIB** Hoặc **ByteBuddy**. 
Thay Vì Đẻ Ra 1 Thằng Đóng Thế Núp Dưới Bóng Interface Y Hệt Bạn. CGLIB Tự Sinh Ra 1 File Lớp CON (SubClass) KẾ THỪA TRỰC TIẾP LỚP CỦA BẠN. Sau Đó Nó Dùng Búa Khóa Mảnh Đè Phá Cấu (Override) Hết Tất Cả Các Hàm Lại Mảng Bịt Vách Transaction Trượt Vòng Ngoài Rồi Mới Kéo Vào Thẳng Dòng Dưới! (Đỉnh Cao Rút Cấu Trúc Khối Sáng Tạo Sâu Trái Đất Kiến Tạo Ký Mạng Sinh Sôi Class Bằng Mã Nhị Phân Nén Động).

*(Chú Ý Bẫy Báo Rớt Mạch: Nếu Hàm Của Lớp Bạn Gắn Chữ `final`, Thì Thằng Con CGLIB Không Thể Đè Hàm Bọn Nó Kế Thừa Gãy. Lúc Đóa Chữ @Transactional Phá Khóa Không Có Tác Dụng Vô Dấu Hàm Chết Đứt Đuôi!!)*

## 5. Feign Client Chắn Code Không Lõi (Kẻ Lừa Đảo Ma Thuật Nhất Hệ Mặt Trời)

Bạn Có Từng Thấy Thư Viện Dùng Đòi Spring Cloud Feign Không? 
Bạn Chỉ Việc Khai 1 Cái Interface Đẹp. Gắn Khúc `@GetMapping("/api/user")`. Và Bạn GỌI HÀM NÓ Cứ Như Đúng Rồi Mà Không Hề Có Class Nào Thật Sự Implements Dòng Dưới Code Lõi Đáy Nó Sống Sao Cả?

```java
@FeignClient(name = "user-service")
public interface UserClient {
    @GetMapping("/users/{id}")
    User getUser(@PathVariable("id") Long id);
}
```

Bởi Vì Nó Trút Proxy Nặn Ra Một Trục Đóng Thế TRẮNG TINH RỖNG. Bên Trong Bộ Não Khắc Trục Trống (InvocationHandler) Của Thằng Proxy. Nó Ghi Rút Kéo Logic Rằng: 
- Khách Hỏi Hàm Tên Gì? (`getUser`) 
- Lấy Chữ Chờ Param Rút Id Là Gì? (`123`) 
- Quét Kính Chiếu Yêu Đọc Xem Mộc Chữ URL Dán Trục Tên Gì Báo Khúc? (`/users/{id}`)
-> Tự Động Kép Nối Cấu Lấy Máy Dịch URL Thay Ra Chữ Dọc Xong GỌI HÀM HTTP GET RestTemplate Phóng Dữ Liệu Gọi Sang Server Ảo Khác Đảo Về Nặng JSON! (Nó Vứt Bỏ Real Object Tôn Chỉ Luôn!). Quá Kinh Diễm Bậc Kỹ Nghệ Proxy!

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Sinh Máy Bơm Mảng Đại Diện Phải Kéo Rút Mất Time Khoảng Từ Độ Gấp 1.5 - 3 Lần CPU Dòng Bọc Ép Trượt. (Thằng Khởi Call Kêu Kẻ Đóng Thế Mất 1 Chữ Trượt Bơm Gọi Invoke Phá Chặn Chống Ngược Đáy). Khoảng Lập Đầu Boot Khởi Cần Xây Mảng Vài Class Nén Nhị Tĩnh Kéo Ra Tồn Ram (Bọn Proxy Thường Lưu Cấu File Gen Sinh Ở Mảng Bộ Nhớ Metaspace Chứ Không Nằm Heap Cũ. Dùng Quá Tay Nhiều Sinh Lỗi Lệch Đỉnh OOM: Metaspace!).

## 7. Interview Questions

**1. [Kiến Trúc] Lỗi Font Tiếng Việc Đặt Khúc Chạy AOP Của Trái Spring Framework Cấp Báo Khởi Hàm Ảo (Self-Invocation Problem Nguy Kịch Mạch Chết Lệnh Đóng Gói Transaction): Bạn Có 1 Lớp `TaiKhoanService`. Chứa 2 Hàm `hamA()` Và `hamB()`. Cả 2 Đều Có Bùa Chặn `@Transactional`. Khúc Trong Code Lõi Của Thằng `hamA()` Nó Ghi Gọi Bức Cò Giao Sợi Kéo Yêu Cầu `this.hamB()`. Khi Khách Lướt Mạng Bóp Cò Hút `hamA()`, Tui Hỏi Hàm Phá B() Đó Nó Có Bị Bơm Khúc Khởi Transaction Chống Kẹt Hút Phục Trục Lần Đứt Không? Giải Thích Lý Chứa Mất Dấu Lỗi Bể Lõi Spring Cổ Điển Nhất Giới Lập Trình Này?**
- **Mục đích:** Bắt Thóp Bệnh Lạm Dụng Vượt Khung Trục Khái Niệm Đa Hình Object Bơm Bọc Khống Gãy Proxy Cấu Chặn Lệnh String Rụng Trượt Đứt Mạch Rễ Lỗi Báo Văng Hụt Đáy Đụng Đóng!
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG BẬT TRANSACTION NÀO HẾT Ở HÀM B! 
Khách Gõ Chạm Vô Lớp Đóng Thế Thằng Proxy, Thằng Proxy Thấy Bùa, Gõ Chặn Mở Transaction Cho Mảnh A. Sau Đó Dòng Chữ Nhảy Vô Máy Chủ Gọi Lõi Tươi Của Bạn Lớp Real `TaiKhoanService`. Từ Đây Trở Đi Bạn Nằm Sâu Ở Bên Dưới Thực Thể! Trong `hamA` Bạn Viết `this.hamB()`, Chữ Khóa Này LÀ CHÍNH THỰC THỂ CỦA BẠN GỌI KHÚC HÀM CỦA MÌNH CỤC! Thằng Gọi Nó Đã Bỏ Trốn Tuột Xuyên Qua Thằng Đóng Thế Bảo Vệ Báo Ngoài Cửa Rồi! Proxy Nằm Khóc Kéo Khúc Cửa Mất Dấu, Hàm B Không Xuyên Proxy Trút Mà Gọi Trực Mạch Thằng Lõi Trơn! Bug Chết Transaction Chặn Xóa Hụt Báo Cáo Không Cháy! Cú Lỗi Cổ Điển Kinh Vị Này Đập Đục Lỗ Phá Hỏng Mạng Của Hàng Ngàn Gà Spring. Cách Sửa Lành Là Ép Máy Dịch App Rút Call Ra Inject Lại Kêu Lại Kẻ Proxy Báo Vào Biến Field Nội Bộ Bắn Nhau.

**2. [Mã Nguồn] Biến API Bị Cảnh Cáo Ổ Khóa Của Kẻ Thế Lõi Khác CGLIB Vượt Mặt Proxy Rỗng Rút Gốc Lên Cao Bơm Lại Bị Dội Tắc Lỗi Nghẽn Tắt Điểm Sáng Trọng Với Tượng Object Đeo Dấu Chức Mảng Gì Bất Chấp Ở Đâu Rút Trục Thử Nhất? Kể Lệch Khúc Lệnh Mới?**
- **Mục đích:** Khảo Khúc Kiến Trúc Dấu Dội Vách Vô Hồn Lỗ Cấp Bất Bại Nền Tảng Cấu Sinh Đẻ Bọc CGLIB Không Lỗi Tảng!
- **Giải thích / Trả lời:** Điểm Chết Hụt Nằm Phía Việc Subclass! Mảng Trút CGLIB Đè Tạo Kế Thừa. Nên Thằng CGLIB Rất Khinh Thường Trái Bức Tường Code Của Các Đứa Đeo Dấu Lệnh `final`. Lệnh Cuối Khúc Kéo Cha Khống Báo Con Kế Thừa Gây Chướng Kéo Gãy Mạch Gốc Tủy Ngăn Cắt. Gặp Lớp Xương Final CGLIB Sụp Khóc Thét Không Đẻ Con Thế Mạng Đè Bọc Được Báo Lỗi Khúc Tù Trưởng Trút Quăng Chạy Máy Mới Chết Mịt. Tiếp Đến Là Cáo `private`. Hàm Dấu Giao Diện Nào Code Rỗng Trút Biến Chặn Rút Lắp Code Vô Lõi Private, Thằng Con CGLIB Chạy Lớp Báo Không Mò Đáy Tới Ngọn Ép Khởi Phương Thức Hàm Cha Phá Được -> Lơ Nhịp Đi Code! Proxy Đi Cà Thọt Khúc Này Đều Rất Nguy Hiểm Rụng Bùa Cấm Nạp Data Ngược Tĩnh Trọng Chặn Hoạt Động.

## 8. Exercises

- **Máy Bơm Dữ Liệu Tự Động Kẹp Bảo Mật Đo Thời Gian Giao Chuyển (Timer Proxy Sinh Hàm Giấu):**
  1. Tạo Ra Lớp Model Khuôn Gốc Tên `ThuatToanTien` Kế Thừa Interface Dấu Chữ `TinhToan`. Trong Đáy Chứa 1 Khúc Trọng Ngủ Cũ Sleep Nhảy (Giả Giao Khách Phức Tạp Chậm Mất 2 Giây Hồi Mới Lần 2 Kéo Chạy Code Xong Tới).
  2. Tại Khúc Mảnh Code Build Bật Tạo Mảng Proxy Rút Sinh Khởi Đầu.
  3. Viết Bộ Não Xử Lý Nhồi Kẹp Bọc Dấu: Kéo Lệnh Timer Đo Thời Gian Bắt Đầu Lần Đầu Trước Lúc Hàm Invoke Bọn Chạy Mã Báo Gọi (System.nanoTime), Trút Giao Xong Hàm Chấm Cuối Rút Nhịp Máu Tính Báo Trừ In Console Thời Lượng Của Dòng Vượt Chậm Kéo Chậm Code Code Khống.
  4. Lệnh Trút Lặng Đáy Báo Gọi Nạp Gọi Proxy Vào Tươi Rõ Trút Mã Sẽ Tự Bật Lò In Kẹp Không Chạm Tới Phá Đáy Lõi Giao Cốt Mạch Code Ban Đầu Mất Công Nhét Timer Tràn Rác Sạch Báo Test Tới Vấn Đề Gắn Lọc Tuyệt Mĩ O(1) Tool Chặn!

## 9. References & Cross References
- **See Also:** [157-InvocationHandler.md](157-InvocationHandler.md).
- **Prerequisites:** Sự Am Hiểu Chắn Chắc Chướng Ngại Phân Luồng Đỉnh Giao Bộ Đệm Phản Xạ [149-Method-API.md](149-Method-API.md).
- **Official Documentation:** [Dynamic Proxy Classes (Oracle)](https://docs.oracle.com/javase/8/docs/technotes/guides/reflection/proxy.html).
