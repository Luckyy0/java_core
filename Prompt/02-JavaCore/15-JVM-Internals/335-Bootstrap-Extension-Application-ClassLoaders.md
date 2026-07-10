```yaml
Difficulty: Medium
Prerequisites:
  - 333-Class-Loader-Subsystem
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Bản chất hệ thống)
Interview Frequency: Extreme (Câu hỏi kinh điển: Mô hình Ủy quyền - Delegation Model)
Production Importance: High (Tránh xung đột thư viện thư mục lib)
Java Version:
  - All versions (Từ Java 9, Extension ClassLoader được đổi tên thành Platform ClassLoader)
```

# 335 - Ba Cấp Độ Hải Quan (Delegation Model Của ClassLoader) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn có ý đồ đen tối: Bạn tạo một Class tự chế đặt tên là `java.lang.String`. Trong đó bạn chèn thêm một đoạn mã độc chuyên ăn cắp mật khẩu. Bạn biên dịch nó thành `String.class` rồi nhét vào dự án Spring Boot của bạn.
Câu hỏi: Khi ứng dụng chạy, JVM sẽ ưu tiên tải cái class `String` (Hàng nhái) của bạn, hay nó tải class `String` (Hàng thật) của hệ điều hành Java?

Câu trả lời là: Hàng nhái của bạn sẽ BỊ VỨT BỎ KHÔNG THƯƠNG TIẾC. 
Đó là nhờ vào hệ thống 3 cấp độ ClassLoader và cơ chế **Ủy quyền phân cấp (Parent Delegation Model)**.

Kết thúc bài học, bạn sẽ hiểu rõ 3 ông Hải quan tải lớp của JVM làm việc với nhau như thế nào để bảo vệ tính toàn vẹn của ngôn ngữ.

---

## 2. Ba Ông Trùm ClassLoader

JVM được trang bị sẵn 3 ClassLoader (3 cấp Hải quan) có cấp bậc từ cao xuống thấp:

### 1. Bootstrap ClassLoader (Ông Trùm - Cấp Tối Cao)
- **Nhiệm vụ:** Tải các Class cốt lõi làm nên nền tảng ngôn ngữ Java (như `String`, `Integer`, `Object`, `Thread`).
- **Phạm vi tìm kiếm file:** Nó chỉ lục lọi trong thư mục siêu VIP: `JRE/lib` (Cụ thể là file `rt.jar`).
- **Đặc điểm:** Nó được viết bằng C/C++ (chìm sâu trong lõi JVM). Nếu bạn dùng lệnh `String.class.getClassLoader()`, Java sẽ trả về `null` vì bạn không có quyền nhìn thấy ông Trùm này!

### 2. Extension ClassLoader (Cấp Trung Ương)
- **Nhiệm vụ:** Tải các thư viện tiện ích bổ sung (Extension) của Java. *(Từ Java 9 trở đi, nó được đổi tên thành **Platform ClassLoader** do cơ chế Modules).*
- **Phạm vi tìm kiếm file:** Thư mục `JRE/lib/ext`.
- **Đặc điểm:** Viết bằng Java. Kế thừa từ `Bootstrap ClassLoader`.

### 3. Application ClassLoader (Cấp Địa Phương / System ClassLoader)
- **Nhiệm vụ:** Tải TẤT CẢ các Class do Lập trình viên tự code (như `Customer.class`) và các thư viện bên ngoài bạn tải từ Maven (nằm trong file `.jar`).
- **Phạm vi tìm kiếm file:** Biến môi trường `CLASSPATH` (Hoặc thư mục dự án hiện tại của bạn).
- **Đặc điểm:** Viết bằng Java. Là ClassLoader mặc định bạn hay tiếp xúc nhất.

---

## 3. Mô Hình Ủy Quyền (Parent Delegation Model)

Khi code của bạn chạm đến dòng `new Customer()`. Đây là cách 3 ông hải quan làm việc (Vô cùng quan trọng):

1. **Nhận lệnh:** `Application ClassLoader` (Ông Địa Phương) là người đầu tiên nhận được yêu cầu tìm file `Customer.class`.
2. **ỦY QUYỀN LÊN TRÊN (Đẩy trách nhiệm):** Ông Địa Phương RẤT LƯỜI. Thay vì tự đi tìm, ổng đẩy hồ sơ lên cho sếp của ổng là `Extension ClassLoader` (Ông Trung Ương).
3. **Ủy quyền tiếp:** Ông Trung Ương cũng lười, lại đẩy hồ sơ lên cho sếp tối cao là `Bootstrap ClassLoader` (Ông Trùm).
4. **Kiểm tra từ trên xuống:**
   - **Ông Trùm Bootstrap:** Đi mò trong thư mục `JRE/lib`. Không thấy `Customer.class`. Ổng trả hồ sơ xuống cho cấp dưới.
   - **Ông Trung Ương Extension:** Đi mò trong thư mục `JRE/lib/ext`. Cũng không thấy. Trả hồ sơ xuống cho cấp dưới.
   - **Ông Địa Phương Application:** Bây giờ hết chỗ đùn đẩy rồi. Ổng đành mò vào `CLASSPATH` (Thư mục dự án của bạn). Tén Tèn! Thấy file `Customer.class`. Ổng liền load nó vào RAM.

**=> Quy luật: LUÔN ƯU TIÊN KIỂM TRA TỪ CẤP CAO NHẤT TRƯỚC.**

---

## 4. Trả Lời Câu Hỏi Ở Đầu Bài (Hack `java.lang.String`)

Bây giờ bạn code class `java.lang.String` hàng nhái.
1. Ông Địa Phương nhận yêu cầu, đẩy lên Trung Ương, Trung Ương đẩy lên Bootstrap.
2. **Ông Trùm Bootstrap** mò vào thư mục `JRE/lib/rt.jar`. BÙM! Ổng CÓ THẤY cái file `String.class` (HÀNG THẬT) của Java. 
3. Ổng LẬP TỨC load cái Hàng Thật đó vào RAM, rồi đóng hồ sơ báo Cáo Thành Công!
4. Các ông cấp dưới không được quyền load nữa. File `String.class` hàng nhái của bạn nằm ở `CLASSPATH` sẽ **BỊ BỎ QUA VĨNH VIỄN**.

**=> KẾT LUẬN:** Nhờ mô hình Ủy quyền từ dưới lên trên, các Class lõi của Java (Nằm trong Bootstrap) LUÔN LUÔN được ưu tiên load trước tiên. Hacker không bao giờ có thể ghi đè (Override/Spoofing) các class nền tảng của hệ thống!

---

## 5. Interview Questions

**1. [Kiến Trúc] Khi nào thì một ClassLoader trả về lỗi `ClassNotFoundException`?**
- **Giải thích**: 
Áp dụng đúng mô hình Ủy quyền: Khi Application đẩy lên Extension -> Extension đẩy lên Bootstrap. Bootstrap tìm không thấy trả về Extension. Extension tìm không thấy trả về Application. Cuối cùng, chính tay Application mò vào `CLASSPATH` của hệ thống cũng KHÔNG TÌM THẤY nốt! Lúc này không còn ai để đùn đẩy nữa, Application ClassLoader sẽ giơ cờ trắng và ném ra ngoại lệ `ClassNotFoundException`.

**2. [Thực chiến] Tính năng "Hot Swap" hoặc "DevTools" của Spring Boot (Lưu file là code tự cập nhật mà không cần khởi động lại cả Server) hoạt động dựa trên nguyên lý nào của ClassLoader?**
- **Giải thích**: 
Nguyên tắc của JVM: Một ClassLoader CHỈ ĐƯỢC LOAD MỘT CLASS MỘT LẦN DUY NHẤT. Nó không bao giờ chịu đọc lại file `.class` dù bạn có sửa file đó trên ổ cứng.
Để làm được Hot Swap, Spring Boot DevTools dùng một "Mẹo": Nó chia Application ClassLoader thành **2 ClassLoader riêng biệt**:
- *Base ClassLoader:* Chuyên load các thư viện file `.jar` (Những thứ chả bao giờ thay đổi).
- *Restart ClassLoader:* Chuyên load các file `.class` do bạn đang tự code.
Mỗi khi bạn Save file, thay vì bắt ClassLoader cũ đọc lại (Điều bất khả thi), Spring Boot sẽ **GIẾT CHẾT** luôn cái `Restart ClassLoader` cũ đó (Kéo theo mọi class bạn code trong RAM bị chết theo), và tạo ra một cái `Restart ClassLoader` MỚI TOANH. Cái mới này sẽ load lại file `.class` vừa sửa. Quá trình này diễn ra cực nhanh vì thư viện nặng (Base) không hề bị reload.

---

## 6. References & Cross References
- **See Also**: [333-Class-Loader-Subsystem.md](333-Class-Loader-Subsystem.md), [336-Custom-ClassLoader.md](336-Custom-ClassLoader.md).
- **Concept**: Parent Delegation Model, Hot Reloading, Bootstrap ClassLoader.
