```yaml
Difficulty: Medium
Prerequisites:
  - OOP Cơ bản (Encapsulation, Class, Object)
  - Kiến trúc JVM cơ bản (Bài 08, 09)
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Bắt buộc với Mid/Senior, đặc biệt khi dùng Spring/Hibernate)
Production Importance: Extreme (99% Framework của Java hoạt động dựa trên cơ chế này)
Java Version:
  - Java 1.1
```

# 146 - Phản Xạ Kính Chiếu Yêu (Reflection Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn định nghĩa một biến `private String password;` trong Class `User`. Bạn tự tin rằng tính Đóng gói (Encapsulation) của OOP sẽ bảo vệ nó, không ai ở bên ngoài có thể Đọc hay Ghi vào biến đó được.
Nhưng bỗng một ngày, Spring Framework nhảy vào và Lén lút Bơm dữ liệu vào biến `password` đó một cách mượt mà mà chẳng cần hàm Setter nào cả. Jackson (Thư viện JSON) cũng có thể đọc tuốt luốt các biến Private của bạn để in ra Text. Chúng dùng Ma Thuật gì vậy?
Chào mừng bạn đến với Thế Giới Của Hacker Hợp Pháp: **Reflection (Kỹ thuật Phản Xạ)**.
Kết thúc bài học, bạn sẽ hiểu bản chất Cốt Lõi của Kỹ Thuật Nội Soi Cấu Trúc Động (Dynamic Introspection), biết được tại sao nó là Trái Tim của Mọi Framework Java, và nắm được Cái Giá Phải Trả kinh hoàng về Hiệu Năng khi sử dụng nó.

## 2. Reflection Là Gì? (Kính Chiếu Yêu Của Máy Ảo)

**Theo định nghĩa chuẩn:** Reflection là khả năng một chương trình Tự Khám Phá (Examine) và Tự Chỉnh Sửa (Modify) cấu trúc, hành vi của chính nó ngay trong LÚC ĐANG CHẠY (Runtime).

Ở góc độ Lập trình bình thường (Compile-time): Khi bạn viết code `new User()`, trình biên dịch (Compiler) đã biết tỏng `User` là ai, có hàm gì.
Nhưng nếu bạn muốn gọi một cái Hàm, mà Tên Của Cái Hàm Đó lại nằm trong một Chuỗi String `"xuatBaoCao"` do Khách hàng nhập vào từ Bàn phím thì sao? Máy Ảo (JVM) làm sao có thể Gõ Code gọi hàm `obj.xuatBaoCao()` khi chương trình Đã Chạy Rồi?

**Giải pháp Reflection:**
Nó cho phép Máy Ảo (JVM) lấy "Kính Chiếu Yêu" rọi vào 1 Object mù mờ bất kỳ. Kính sẽ trả về Bản Vẽ X-Quang:
- Thằng này là Class gì?
- Nó có bao nhiêu biến? Biến nào Private, biến nào Public?
- Nó có những hàm gì? Hàm đó cần Tham số gì?
Sau khi Soi xong, Nó cho phép bạn **Chọc tay vào Bức ảnh X-Quang đó để Thao túng trực tiếp Object thật!** (Đọc/Sửa biến Private, Ép Chạy Hàm, Ép Đẻ Object Mới).

## 3. Trái Tim Của Reflection (Lớp `java.lang.Class`)

Cánh cửa Bước vào Thế giới Phản Xạ là Lớp (Class) có tên là **`Class`** (Chữ C viết hoa).
Mỗi khi JVM nạp (Load) một File `.class` của bạn lên RAM, nó TỰ ĐỘNG ĐẺ RA 1 Đối tượng (Object) thuộc kiểu `Class` để Đại diện cho Bản Vẽ X-Quang của cái File đó.
Đây là Trung Tâm Cục Tình Báo. Chỉ cần bạn Lấy được Object `Class` này, bạn Nắm Trọn Toàn Bộ Thông Tin Của Đối Tượng.

*Ví dụ đơn giản nhất về Nội Soi:*
```java
// Giả sử có Class User. Ta lấy Kính Chiếu Yêu của nó:
Class<?> clazz = User.class;

// HỎI CUNG TÌNH BÁO:
System.out.println("Tên Lớp: " + clazz.getName());
System.out.println("Tên Đơn Giản: " + clazz.getSimpleName());
System.out.println("Nó là Interface hay Class? " + clazz.isInterface());
```
*(Chi tiết về API bóc tách sẽ học ở 4 bài tiếp theo: Class, Field, Method, Constructor)*.

## 4. Bàn Tay Phá Hoại (Bypass Encapsulation)

Lý do Reflection bị coi là "Hacker Hợp Pháp" vì nó có quyền Năng **Xuyên Thủng Rào Chắn OOP**. Bất chấp từ khóa `private`, `protected`.

```java
public class Vault {
    private int secretCode = 9999; // Bí mật bị Khóa Kín
}
```

```java
// CODE HACKER DÙNG REFLECTION
Vault myVault = new Vault();
Class<?> clazz = myVault.getClass();

// 1. Chỉ Điểm Đích Danh Biến Private
Field secretField = clazz.getDeclaredField("secretCode");

// 2. PHÉP THUẬT: ÉP BUỘC PHÁ KHÓA BẢO VỆ
secretField.setAccessible(true); 

// 3. THAO TÚNG: Lấy Trộm Giá Trị / Sửa Chữa Đè Giá Trị Mới (Đổi Mật Khẩu Thành 1234)
secretField.set(myVault, 1234); 
```
Lệnh **`setAccessible(true)`** chính là Đòn bẩy quyền lực tối thượng. Nó ra lệnh cho Máy ảo Tắt Chức Năng Kiểm Tra Quyền Truy Cập (Access Control Checks) đối với Biến này. Xóa Bỏ hoàn toàn Khái Niệm OOP.

## 5. Ứng Dụng Đỉnh Cao (Tại Sao Phải Dùng Chơi Trò Nguy Hiểm Này?)

Nếu Lập trình viên bình thường hiếm khi cần Xuyên Tường, thì Những Nhà Thiết Kế Framework lại Sống Nhờ Nó.

- **Dependency Injection (Spring IOC, Guice):** Khi bạn dán chữ `@Autowired` lên 1 biến Private, Spring dùng Reflection để lục lọi Object, mở khóa Private và tự động Bơm Instance vào biến đó cho bạn.
- **ORM - Database Mapping (Hibernate, JPA):** Hibernate bốc 1 dòng dữ liệu trong CSDL, dùng Reflection chọc vào Class `Entity` của bạn để Bơm thẳng Data từ DB vào các Thuộc tính (Bất kể bạn có viết Setter hay không).
- **JSON Serialization (Jackson, Gson):** Chúng lướt qua toàn bộ biến Của Lớp để Đổi thành chữ Text JSON mà không cần bạn phải cấu hình tay từng dòng `obj.getName()`.
- **Unit Testing (JUnit, Mockito):** Chạy các hàm `@Test` được chỉ định động. Bơm Mock Object vào Biến Private để giả lập Test.

## 6. Time & Space Complexity (Nỗi Đau Hiệu Năng)

Cái giá của Quyền Lực là Tốc Độ!

- **Time Complexity:** 
  - Gọi hàm bằng Cú click thường: 1 Nano-giây. JVM đã Tối Ưu Hóa (JIT Compiler) gắn chết Tọa Độ Hàm.
  - Gọi hàm bằng Reflection: Tốn Thêm 5 - 10 Lần CPU! JVM phải Mò Mẫm Chuỗi Tên Hàm -> Kiểm Tra Quyền (Security Check) -> Kiểm Tra Kiểu Tham Số Bằng Mắt (Type Casting) -> Mới Cho Chạy. Quá nhiều Bước Lòng Vòng Động Lực Học.
- **Space Complexity:** Bọn Phản Xạ Sinh ra Rất Nhiều Object Ảo (Mảng Biến `Method[]`, `Field[]`) Bơm đầy Rác lên Heap Memory. Rất Tốn Kém!

## 7. Interview Questions

**1. [Kiến Trúc] Trong lập trình Hướng Đối Tượng (OOP), tính Đóng Gói (Encapsulation) là Tôn Chỉ Tối Cao. Vậy Tại sao Cha đẻ Java lại cho phép Reflection sinh ra Lệnh `setAccessible(true)` để Đập Vỡ Cái Tôn Chỉ Tối Cao đó?**
- **Mục đích:** Sàng lọc Tư duy Cấp Kiến trúc sư (Trade-off).
- **Giải thích / Trả lời:** OOP sinh ra để Bảo Vệ Lập trình viên Tầng Trên (Business Logic) khỏi việc Sờ Mó Nhầm Lẫn gây Bug. Nhưng đối với Lập trình viên Tầng Dưới (System Framework/Library Builder), họ Cần Quyền Lực Siêu Nhiên. Nếu không có lệnh Xuyên Tường, Các Framework (Spring/Hibernate) BẮT BUỘC Phải Ép Khách Hàng Viết Cả Trăm Hàm Getter/Setter Public Cho Mọi Biến Entity thì Framework mới bơm Data được. Điều đó phá vỡ Clean Code và làm Code Base phình to vĩ đại (Boilerplate). Sự Thỏa Hiệp: Java Cung Cấp Cửa Hậu (Backdoor) cho Framework chạy mượt, nhưng Trách nhiệm Không Lạm dụng thuộc về Lập trình viên. (Hơn nữa, Tới Java 9+ Module System, Cửa Hậu Này Bắt Đầu Bị Khóa Lại Gắt Gao Hơn Bằng Chế Độ Đóng Gói Module Cứng Ngắc Xuyên Tường Trừ Phi Được Mở Cờ Khai Báo).

**2. [Mã Nguồn] Biến Phản Xạ có chữ `getDeclaredField` và `getField`. Đâu là Điểm Chết Khác Biệt Nhau Hoàn Toàn Giữa Chúng?**
- **Mục đích:** Kiểm Tra Thuộc Tính Cơ Bản Nhất Của API Reflection.
- **Giải thích / Trả lời:** 
  - `getField("name")`: CHỈ TÌM TỚI những Biến **`public`**. Nhưng Nó Có Khả Năng Rà Soát Lên Tận Đỉnh Lớp Cha (Kế Thừa).
  - `getDeclaredField("name")`: Tìm Tuốt Luốt Mọi Thể Loại Biến (`private`, `protected`, `public`) Bất Chấp Quyền Lực. NHƯNG Nó CHỈ TÌM TRONG LỚP HIỆN TẠI (Local Class). Của Thằng Cha Nó Không Lục!
  Nếu Lấy Súng `getDeclaredField` Bắn Bừa Lên Class Con, Chết Văng Exception Nếu Mật Mã Nằm Ở Cấp Cha! Lỗi Gây Crash Dàn Lưới Rất Đau Buồn!

**3. [Thực Chiến] Bạn Đang Review Code Của Mấy Bạn Lính Mới (Junior). Cậu Ta Muốn Lấy Giá Trị Enum Từ Bàn Phím Client Nhập, Cậu Ta Dùng Hàm Class Phản Xạ `.getMethod("name").invoke()` Liên Tục Để Kiểm Tra Tên Enum Trong Vòng Lặp Phục Vụ 1000 Khách 1 Giây! Bạn Sẽ Đưa Lời Mắng Nhiếc Khắc Cốt Ghi Tâm Nào?**
- **Mục đích:** Tư Duy Hiệu Năng Bị Hủy Diệt Do Dùng Giao Cắt Trâu.
- **Giải thích / Trả lời:** Dùng Phản Xạ Vào Core Vòng Lặp Của Ứng Dụng Khách Hàng (Business Logic) Là Tội Ác Lập Trình. Cú Gọi `.getMethod` Hay `.invoke` Mỗi Nhịp Mất 1 Mảng Nặng Thời Gian Bằng Gấp 5-20 Lần Code Viết Thẳng `Enum.valueOf(text)`. Phản Xạ Chỉ Nên Nằm Ở Rìa Khung Mạng Khởi Động Đóng Gói Hoặc Làm Công Cụ Setup Hệ Thống Ban Đầu Khi App Bật (Bootstrapping). Mắng Rằng: Đem Giấu Ngay Đồ Chơi Ma Thuật Về Rừng, Viết Lại Cấu Trúc Khối `if/else` Hoặc `Map/Enum` Sạch Gọn Gấp Cho Tốc Độ Luồng Xử Lý Giải Trí Nhanh Thốc.

## 8. Exercises

- **Siêu Đạo Chích Kính X-Quang:**
  1. Hãy Thiết Kế Class `KhoBau` Có 1 Biến `private String matMa = "VoCuc123"`. Đừng Cho Hàm Get Mật Mã Ra Ngoài Bất Cứ Đâu! 
  2. Tại Class Hàm Main Khác Của Bạn Đang Cầm 1 Biến Mới `KhoBau r = new KhoBau()`. Làm Thử Tài Hacker Cạy Cửa Rương: Tìm Class Phản Xạ, Móc Method GetDeclared Lòi Tên Cục `matMa`. Lấy Cây Búa Đập Vỡ Rào Chắn Phá OOP (`setAccessible(true)`). 
  3. Xong Đoạt Rút Chữ Bí Mật In Chữ Hiện Lên Dàn Kênh Chắn Console Trắng Án Không Kịp Chớp Mắt!

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [151-Annotation.md](151-Annotation.md).
- **Prerequisites:** [08-Bytecode.md](../01-Java-Foundation/08-Bytecode.md), [34-OOP-Concepts.md](../03-OOP/34-OOP-Concepts.md).
- **Official Documentation:** [The Reflection API (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/reflect/index.html).
