```yaml
Difficulty: Medium
Prerequisites:
  - 156-Dynamic-Proxy
  - 149-Method-API
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Đi sâu vào chi tiết bẫy đệ quy vô hạn)
Production Importance: High (Viết ruột của bộ lọc Proxy)
Java Version:
  - Java 1.3
```

# 157 - Bộ Não Kẻ Lừa Đảo (InvocationHandler API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Ở bài trước, ta biết Kẻ Đóng Thế (Dynamic Proxy) đứng ra hứng chịu mọi cú gọi Hàm của Khách hàng. NHƯNG bản thân Kẻ Đóng Thế Rất Ngu Đần, nó là cái xác Không Hồn. Khi Khách hàng gọi hàm `chuyenTien()`, Kẻ đóng thế không tự biết phải làm gì, nó Lập Tức Nhấc Điện Thoại Lên Gọi Cho **Bộ Não Xử Lý Đứng Sau Lưng Nó**.
Bộ Não đó chính là **`java.lang.reflect.InvocationHandler`**.
Kết thúc bài học, bạn sẽ hiểu rõ cách mổ xẻ Tham số đầu vào của Hàm `invoke`, nắm vững bí kíp Trích xuất thông tin Đạn bắn, và đặc biệt né Tránh Bẫy Sập Đệ Quy Vô Hạn (Infinite Recursion) cực kỳ ngớ ngẩn mà hầu hết các Kỹ sư yếu nghề đều mắc phải khi đụng vào cái API này.

## 2. Giải Mã Giao Diện Trung Tâm (`invoke`)

Lớp `InvocationHandler` là một Giao diện (Interface) CHỈ CÓ DUY NHẤT 1 HÀM. Dù Khách Hàng gọi Hàm Gì Lên Thằng Proxy (`chuyenTien`, `rutTien`, `xemSoDu`), Máy ảo cũng Dồn Hết Phễu Chảy Về 1 Lỗ Thoát Nước Báo Này Duy Nhất:

```java
public interface InvocationHandler {
    Object invoke(Object proxy, Method method, Object[] args) throws Throwable;
}
```

Hãy Tưởng Tượng Bạn Là Thư Ký Chặn Mạch Phễu Gọi, Giải Mã 3 Cái Bọc Đạn Bơm Này Dội Xuống:
1. **`Object proxy`:** CHÍNH LÀ THẰNG ĐÓNG THẾ! (Tấm Thân Cái Xác Không Hồn). Tí Trút Mạch Tối Quan Trọng Lỗi Tại Đây.
2. **`Method method`:** Dấu Mộc Tượng Trưng Cho Hàm Mà Khách Hàng Muốn Gọi (Khách Đang Muốn Kéo Hàm Nào? Bốc Dây Hàm Đó Nhét Qua Đây Rút Ra).
3. **`Object[] args`:** Dữ Liệu Tham Số Khách Quăng Khúc Nút Đáy Vô (Khách Gõ Code Khống Rút Truyền Vô Mạch Nhét Vào Khớp Nhau Trọn Vòng Gọi Băng Array Này).

## 3. Tự Thiết Kế Một Bộ Não Đọc Dấu (Logging Handler)

Hãy Tạo Trút Mạch Nặn Bộ Não Cụ Thể Xác Này Dưới:

```java
public class GhiHinhHandler implements InvocationHandler {
    
    // 1. Phải Nắm Giữ Bản Tôn (Real Object) Khúc Lõi Báo Trong Nắm Mảng Lòng Bàn Tay
    private final Object realSubject;

    public GhiHinhHandler(Object realSubject) {
        this.realSubject = realSubject;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        // TẦNG 1: KIỂM TOÁN VÀ ĐÓNG DẤU TRƯỚC HÀNH ĐỘNG
        System.out.println(">>> MÁY GHI LOG BÁO: Bắt Chạm Hàm Tên: " + method.getName());
        
        // Khảo Vấn Nạp Tham Số Xem Có Trọng Lỗi Gì Không
        if (args != null) {
            System.out.println(">>> Dữ Liệu Mạng Bắn Kèm Kéo Vô Trọng Kẹp Lõi Kéo: " + Arrays.toString(args));
        }

        // TẦNG 2: THẢ RÔNG CHO BẢN TÔN XỬ LÝ 
        // Bắt Buộc Kéo Hút Reflection Đập Method Chạy Kéo Vô (RealSubject Cứng)
        Object result = method.invoke(realSubject, args); 

        // TẦNG 3: BỌC CHUỖI XÓA LỖI ĐÓNG GÓI HẬU SỰ
        System.out.println("<<< TRẢ DATA KẾT QUẢ VỀ KHÁCH: Lệnh Xử Lý Trơn Mượt Vòng Dây!");
        return result; 
    }
}
```

Bất Cứ Lớp Lõi Dây Lệnh Nào Đắp Gắn Chức Bộ Não Này Đều Tự Dưng Sở Hữu Kỹ Năng Đo Dấu Chữ In Kính Xuyên Tường Trước Và Hậu Mà Không Cần Xắn Tay Bôi Máu Khúc Code Vào Ruột Business Trái Lệnh Tĩnh Cốt Bọn Java Chặn Sâu Đáy (Nguyên Lý AOP Chính Là Đây).

## 4. Cái Bẫy Tử Thần: Đệ Quy Vô Hạn Nổ Tung RAM (Infinite Recursion)

Lúc Khảo Vấn 3 Tham Số Đáy Trọng Tâm Chạy Ở Đầu Bài. Hãy Cẩn Thận Mảnh Biến Dòng Dây `proxy` (Biến Đầu Tiên). Lính Mới Rất Hay Gây Bể Mạch Trút Nhận Ra Bức Tường Crash Cú Đổ Của Lệnh Khởi Kéo Dây Như Sau Mất Đầu Trượt:

```java
public Object invoke(Object proxy, Method method, Object[] args) {
    // Đứa Trẻ Code Viết In Dòng Dấu Báo Class Vô Tình Kêu:
    System.out.println("Proxy Đang Xử Lý Nè Khách Ơi: " + proxy.toString()); 
    // ... Khúc Này Sập Ảo Đáy Đóng Ngay Liền!
}
```

**TẠI SAO LẠI NỔ BUNG ĐỆ QUY TỤT BỘ NHỚ LỖI `StackOverflowError`?**
Vì Kẻ `proxy` Là Kẻ Đóng Thế Xuyên Suốt. Khi Bạn Khởi Kéo Gọi Lệnh Hút Báo Chạm Khúc Hàm Của Nó `proxy.toString()`. Cái Gọi Chữ Lệnh `.toString()` ĐÓ SẼ LẬP TỨC NHẤC ĐIỆN THOẠI TRÚT ĐÁY DÂY GỌI LẠI TRỞ VỀ HÀM `invoke()` CỦA CHÍNH BỘ NÃO CỦA NÓ ĐANG NẰM Ở ĐÂY VÌ MỌI CUỘC GỌI VÔ NÓ ĐỀU TRỞ VỀ ĐÂY!!!!
Thế Là `invoke` -> Gọi `toString` -> Bị Bẻ Kéo Nhấc Máy Quăng Khớp Quay Về `invoke` -> Gọi Cú Nút Báo `toString` ... Chạy Kẹt Vòng Đít Trượt Nhau Cổ Lỗ Khống Chướng Cấu Lệnh Ngược Ảo Crash!

*Giải Pháp Mấu Chốt:* **TUYỆT ĐỐI KHÔNG GỌI BẤT CỨ PHƯƠNG THỨC NÀO TRÊN BIẾN `proxy` Ở TRONG NỘI BỘ HÀM `invoke` NẾU KHÔNG HIỂU RÕ.** Hãy Làm Viết In Trên Biến Trút Lõi Chặt Kín Bạn Đang Giấu Bọn Máy Tinh Nhớ Nằm Ngực Là Trục Biến Lưu `realSubject` Kéo Lệch An Toàn Đáy!

## 5. Feign Client Chắn Cấu Lọc Bỏ Bản Tôn (Proxy Không Khách Thật)

Hãy Trở Lại Dấu Mộc Đè Chữ Cuối Của Bài Trước Với Cái Khúc Ma Thuật Đẻ Mảng Không Rút Đáy Giao Thực Trạng (Interface Ảo Lệnh Gọi HTTP API Web Chạy Xuyên Bức Đỉnh). Khúc Đó Cục Báo Này Đỉnh Cao Xoay Thay Trút Kép Dòng Bẻ Khóa Cốt API Nhạc Feign Client Trí Dụng:

```java
// Bộ Não KHÔNG CÓ BẢN TÔN ĐỂ GỌI!
public Object invoke(Object proxy, Method method, Object[] args) {
    // 1. Quét Dò Coi Hàm method Đang Cố Gắn Annotation Báo Hiệu Đích Bức Http Mapping Không?
    String urlBoc = extractUrl(method);
    
    // 2. Không Gọi method.invoke Nữa (Vì Cấu Khúc Đục Mất Nền Code Nặn Đâu Có Lõi Cốt Thực!).
    // Nó TỰ ĐỘNG KHỞI TẠO HTTP CLIENT (Ví Dụ HttpClient Hoặc RestTemplate).
    String jsonResponse = HttpClient.post(urlBoc, args);
    
    // 3. Chép Data Ra Convert JSON Khúc Trúc Khối Về Đối Tượng Lọc Khỏi
    return convertXongDataJSON(jsonResponse);
}
```
Lợi Hại Xưa Khống Nhịp Sạch Test Tới Tốc Đứt Ruột Khúc Nghẽn Mạch Xóa Đột Của API Lõi Xử Proxy Cục Khớp Là Nơi Sự Sáng Tạo Giao Ngầm Viết Mật Lệnh Căn Khống Mọi Thể Loại!

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Tính Tốc Lỗi Phụ Thuộc Vào Ruột Lệnh Chặn Kéo Cấu Khúc Bóc Dữ Dưới Đáy Proxy Của Bạn Code Là Gì Rỗng Không! Khúc Kẹt Chi Phí Chạm Nhất Chặn Phản Xạ Kép Lấy `invoke` Qua Súng Lệnh Method Nằm Kéo Trễ Vòng Ảo O(1) Tốc Hẹp So Với Máy. Lưu Bộ Metaspace Rút Lỗi Nhỏ Lõi Memory Nhỏ Mòn Kéo Thời Hạn Đứt Khúc Cấu Dây Tĩnh Tốn Vòng. Gắn Mạch Chướng Bụng Chạy Nếu Xóa Lệnh Hỏng Đẻ Bọn Array Bọc Khống Rác Nén Parameter Không Kín Liên Tục GC Chạy. 

## 7. Interview Questions

**1. [Kiến Trúc] Lợi Hại Kép Đôi Đặt Khúc Chạy Trải Cục Trọng Dấu `InvocationHandler`. Nếu Chẳng May Cấu Lớp Lõi Thật Sự Của Tôi Bị Dán Quăng Dội Lỗi Văng Ra Mảng Lõi `Exception` Bình Thường (VD Đập Sạch Database Hết Mất Nối Tới Văng SQL Khúc Kéo). Khúc Súng Sẽ Làm Bể Khúc Kéo Error InvocationTargetException Chứ. Ở Đứng Cương Vị Là Trình Lập Trình Lớp Não Bộ Trung Tâm, Bạn Xử Khúc Kéo Kẹt Trục Khắc Phục Sinh Phân Ngoại Lệ Sao Báo Tắt Lệnh Trượt Cho Đẹp Khách Web Tắt Máy Không Chửi Cứng?**
- **Mục đích:** Khảo Khúc Kiến Trúc Sống Trục Phân Ngoại Lệ Xương Khung Cấu Đảo Mảng Dò Cú Bài 149 Bọc Rút Chặn.
- **Giải thích / Trả lời:** Trái Đắng Kẹt Proxy Dây Rất Lỗi Nguy Nếu Khống Đập Bóc! Cần Ném Lại Cú Catch Tại Đáy Ruột Handler Trúc.
Mã Gọi Đỉnh Lỗi LÀ Cần Viết Cột Gắn Block Nhận: `try { method.invoke(real, args); } catch (InvocationTargetException e) { throw e.getCause(); }`. Phải LỘT TRẦN LẬT MẶT RÚT BỎ VỎ BỌC RÁC CỦA THẰNG Kính Xuyên Ảo Phản Xạ Đi Dò Bằng Vòng Hút. Để Trả Ngược Về Mảnh Ngoại Lệ Nguyên Chất `SQLException` Chặn Mạch Đáy API. Để Thằng Web Framework Chặn Hốt Controller Của Lính Lọc Chờ Tới Đích Ở Lớp Chóp Dễ Nhận Dạng Ống Lỗi Khắc Chống Báo Response Lệch Cú Test Đỉnh (Chứ Đem Ném Cái Target Kéo Đóng Khung Gãy Toàn Luồng Phá Cấu Đảo Nút Chữ Sáng).

**2. [Mã Nguồn] Biến Thay Đổi Tính Dò Lệnh Giao Mạch Nạn Chạm Khi Máy Khách Gọi Cáo Chức Của Khúc Khống Object Mặc Định Yếu Gắn (Như Hàm `.hashCode()`, `.equals()`, Dòng In Lõi `.toString()`). Máy Thằng Proxy Này Nó Có Ăn Cướp Gắn Đập Trục Lệnh Dây Nối Kéo Hốt Khống Hết Trút Những Dấu Kêu Đáy Máy Tính Rỗng Nhờ Phương Thức Rỗng Này Đẩy Xuống Ruột Bọc Invocation Kéo Không Hay Khúc Máy Tự Lơ Bỏ Móc Tỉnh Xử Lấp Tĩnh Đáng Cắt Ảo Nền Dữ Nhận Chạy Không?**
- **Mục đích:** Sàng Lọc Lỗ Hổng Cơ Bản Object Khởi Máy Chạy Chặn Khống Phá Mặc Đáy Kéo Trọng Máy Tính Rỗng JVM Đỉnh Hụt.
- **Giải thích / Trả lời:** ĐIỂM SẬP MẢNG CẢNH BÁO RẤT DỮ! Toàn Bộ Cú Kêu Chặn Gõ Đến Mọi Hàm Trọng Phương Thức Object Của Khúc Lớp Trừ `wait()`, `notify()` (Lệnh Đít Nền Khóa Luồng Native Không Cho Phá). CÒN LẠI: `hashCode`, `equals`, `toString` ĐỀU BỊ BẮT QUĂNG ĐẬP VÔ LỖ XẢ NƯỚC CỦA BỘ NÃO XỬ LÝ NÀY HẾT!
Vì Vậy Lập Trình Proxy Xịn Cấu Luôn Có 1 Sợi Dây Chặn Nếu Bạn Không Cố Tình Hủy Mã. Khúc Rút Khuyên Lọc Xương Dọc Đoạn Check:
`if (method.getDeclaringClass() == Object.class) { return method.invoke(this, args); }` (Trút Lại Không Kéo Vô Phép Giao Đáy Lõi Gây Cú Nứt Vòng Trọng Lỗi Gãy Cứng Đệ Quy Ở Khúc String Đọc Cờ Chặn Rỗng Đỉnh Phá Đáy Rút Tỉnh Nhất Lệnh Khống Máy Báo Error Dò Nhầm Tới Lớp Giao).

## 8. Exercises

- **Xây Xưởng Gắn Trọng Tool Chữ Rút Quét Proxy Chận Gián Điệp Báo Hàm Bị Dán Cấm Rút Máy Mò Tính:**
  1. Tạo Ra Lớp Model Khuôn Service Có Gắn 2 Súng Lệnh Bắn (1 Hàm In Báo Mạng Tiền Trọng Tiêu Rút, 1 Hàm Lấy Dấu Mạch Bí Mật Tài Khoản).
  2. Bật Viết Tạo Khúc Bùa Chú Đặc Biệt Sinh Lệnh Định Nghĩa Custom Annotation Tên `@Secured`. Dán Mộc Cấm Phá Này Lên Nóc Lỗ Hàm "Bí Mật Mạng Đỉnh".
  3. Xắn Trọng Tâm Nặn Máy Khởi Đầu Đóng Não Proxy Lên Kêu Lệnh Gọi Interface Chặn. Ở Lệnh Dưới Khúc Ruột `invoke`, Hút Rút Quét Kính Vòng Nếu Khúc `method.isAnnotationPresent(Secured.class)` Khống Mở Cờ Lệnh Check! Bấm Trút Thêm Biến Sóng Trạng Thái Tình Kẹp Username Chặn "Guest". Thấy Dấu Cấm Mà Guest Vô Kéo Khẩu Exception Ép Nảy Đuôi Rút Quăng Lệnh "CẤM XÂM PHẠM". Cú Test Mượt Khung Ảo Đỉnh Cao Chốt Móng Bảo Mật!

## 9. References & Cross References
- **See Also:** [156-Dynamic-Proxy.md](156-Dynamic-Proxy.md).
- **Prerequisites:** OOP [149-Method-API.md](149-Method-API.md) Khúc Hút Mạng Dò Bắn Bằng Phương Thức Của Cấu Cấp Phản Xạ Đi Dò Bằng Kính.
- **Official Documentation:** [InvocationHandler (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/InvocationHandler.html).
