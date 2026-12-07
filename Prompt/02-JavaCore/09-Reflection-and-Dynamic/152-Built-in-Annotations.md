```yaml
Difficulty: Basic
Prerequisites:
  - 151-Annotation
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Trừ FunctionalInterface hay hỏi khi nói về Lambda)
Production Importance: High (Chống lỗi chính tả và các lỗi biên dịch)
Java Version:
  - Java 5 (`@Override`, `@Deprecated`, `@SuppressWarnings`)
  - Java 7 (`@SafeVarargs`)
  - Java 8 (`@FunctionalInterface`)
```

# 152 - Built-in Annotations

## 1. Learning Objective (Mục tiêu học tập)
Trước khi học cách tự tạo ra Annotation cho framework, ta cần tìm hiểu các annotation được tích hợp sẵn do gói `java.lang` cung cấp. Trình biên dịch (compiler) khi gặp các annotation này sẽ xử lý theo các quy tắc định sẵn.
Kết thúc bài học, bạn sẽ biết tại sao `@Override` giúp tránh các lỗi chính tả, cách ẩn các cảnh báo của compiler bằng `@SuppressWarnings`, và đảm bảo cấu trúc interface bằng `@FunctionalInterface`.

## 2. Ngăn chặn lỗi chính tả (`@Override`)

Giả sử bạn kế thừa một class cha, class cha có hàm `public void drawRectangle()`. 
Bạn muốn ghi đè (override) lại hàm đó ở lớp con. Nhưng do sơ ý, bạn gõ thành `public void drawRectagle()`. 

- **Nếu không có `@Override`:** Trình biên dịch Java sẽ cho qua. Nó tưởng bạn đang tạo ra một hàm mới hoàn toàn thuộc lớp con. Kết quả lúc runtime, khi bạn gọi hàm, ứng dụng vẫn chạy mã của hàm cha. Điều này có thể gây ra lỗi logic khó phát hiện.
- **Nếu gắn `@Override` lên trên đầu hàm:** Trình biên dịch sẽ kiểm tra khắt khe hơn. Nó sẽ tìm kiếm trong lớp cha xem có hàm nào khớp để ghi đè không. Nếu không tìm thấy, nó lập tức báo lỗi biên dịch trước khi ứng dụng chạy.

👉 *Quy tắc: Bất cứ khi nào ghi đè (override) hàm của lớp cha hay implement hàm của interface, bắt buộc phải sử dụng annotation này.*

## 3. Đánh dấu hàm lỗi thời (`@Deprecated`)

Công ty bạn có hàm `tinhTienThueCu()` đang được sử dụng rộng rãi. Giờ bạn viết ra hàm mới `tinhTienThue2024()`. Bạn không dám xóa hàm cũ ngay vì sợ làm lỗi các ứng dụng đang dùng phiên bản API cũ.
Giải pháp: Bạn đánh dấu hàm cũ bằng annotation `@Deprecated`.

```java
@Deprecated(since = "2.0", forRemoval = true) // Cảnh báo sẽ bị xóa từ phiên bản nào
public void tinhTienThueCu() { ... }
```
Hệ quả: Các lập trình viên khác trong nhóm khi sử dụng hàm `tinhTienThueCu()` trong IDE sẽ thấy tên hàm bị gạch chéo. Khi biên dịch cũng sẽ có cảnh báo để nhắc nhở chuyển sang dùng hàm mới. Điều này giúp quá trình chuyển đổi API diễn ra an toàn.

## 4. Vô hiệu hóa cảnh báo của compiler (`@SuppressWarnings`)

Đôi khi IDE và trình biên dịch liên tục hiển thị cảnh báo dù bạn biết chắc mã của mình an toàn (ví dụ: ép kiểu object về generic list). Để ẩn đi các cảnh báo này, bạn có thể dùng `@SuppressWarnings`.

```java
@SuppressWarnings("unchecked") // Ẩn cảnh báo ép kiểu
public void epKieuLieuMang() {
    List<String> list = (List<String>) getDanhSachAo(); 
}
```
*Lưu ý: Không nên lạm dụng annotation này khắp nơi vì nó có thể che giấu các lỗi tiềm ẩn. Chỉ dùng ở những vị trí bạn đã kiểm tra và chắc chắn an toàn.*

## 5. Ràng buộc kiến trúc Functional (`@FunctionalInterface` - Java 8)

Khi viết một functional interface để sử dụng với lambda expression, interface đó chỉ được phép có duy nhất một hàm trừu tượng (abstract method).
Để tránh việc các thành viên trong nhóm vô tình thêm một hàm trừu tượng thứ 2 làm hỏng cấu trúc lambda, bạn nên dùng `@FunctionalInterface`.

```java
@FunctionalInterface
public interface ClickToaDo {
    void bam(int x);
    // Nếu thêm hàm trừu tượng thứ 2, trình biên dịch sẽ báo lỗi ngay lập tức
}
```

## 6. Xử lý cảnh báo Generic Varargs (`@SafeVarargs` - Java 7)

Khi hàm của bạn sử dụng tham số varargs (dấu `...`) với generic type: `public final void lamGiDo(List<String>... lists)`. 
Trình biên dịch sẽ hiển thị cảnh báo về khả năng gây ô nhiễm vùng nhớ heap (heap pollution) do tính chất type erasure của generic kết hợp với varargs. 
Nếu bạn chắc chắn mã của mình an toàn và không gây lỗi, bạn có thể thêm `@SafeVarargs` vào trước định nghĩa hàm để ẩn cảnh báo này.

## 7. Time & Space Complexity
- Các annotation tích hợp sẵn của trình biên dịch (built-in compiler annotations) đều hoạt động ở thời điểm biên dịch (compile time). Thời gian kiểm tra của trình biên dịch có độ phức tạp O(1) với mỗi annotation. Ở lúc runtime, các annotation này bị loại bỏ (với policy SOURCE) hoặc không gây tác động thêm, do đó không tốn thêm RAM hay CPU. Điều này giúp tăng cường an toàn khi biên dịch mà không ảnh hưởng hiệu năng chương trình.

## 8. Interview Questions

**1. [Mã Nguồn] Việc sử dụng annotation @Override có thực sự BẮT BUỘC không? Nếu không dùng thì có hậu quả gì không?**
- **Mục đích:** Đánh giá hiểu biết về clean code và rủi ro tiềm tàng trong bảo trì mã nguồn.
- **Giải thích / Trả lời:** Hoàn toàn không bắt buộc. JVM vẫn tự động thực hiện tính đa hình nếu tên hàm, kiểu trả về và tham số khớp hoàn toàn. Hậu quả của việc không dùng là dễ gây lỗi khi refactor.
Ví dụ: Lớp cha có hàm `public void connect(String user)`. Lớp con ghi đè hàm đó. Sau này lớp cha đổi chữ ký thành `connect(String user, String pass)`. Nếu hàm con không có `@Override`, trình biên dịch sẽ tưởng đó là một hàm mới của lớp con và không báo lỗi. Quá trình chạy tính đa hình sẽ không gọi vào lớp con mà gọi vào lớp cha, dẫn đến lỗi logic ứng dụng.

**2. [Kiến Trúc] Annotation @SuppressWarnings có phạm vi hoạt động (scope) như thế nào? Đặt nó ở cấp độ lớp (class level) có ảnh hưởng gì không?**
- **Mục đích:** Hiểu về phạm vi áp dụng của annotation.
- **Giải thích / Trả lời:** Bạn đặt nó ở phần tử nào, nó sẽ áp dụng cho phần tử đó và tất cả các khối mã con bên trong. Nếu đặt ở cấp độ hàm, nó ẩn cảnh báo của hàm. NẾU ĐẶT Ở CẤP ĐỘ LỚP, NÓ SẼ ẨN TẤT CẢ CÁC CẢNH BÁO BÊN TRONG LỚP ĐÓ. Best practice là chỉ sử dụng @SuppressWarnings ở phạm vi nhỏ nhất có thể (ví dụ: gắn trực tiếp vào biến hoặc phương thức đang bị cảnh báo) thay vì gắn ở cấp độ lớp, để tránh bỏ lỡ các cảnh báo hợp lệ ở các hàm khác.

**3. [Thực Chiến] Trình biên dịch yêu cầu @FunctionalInterface chỉ được phép có 1 abstract method. Vậy nếu thêm các default method hoặc static method vào trong interface đó thì có bị lỗi không?**
- **Mục đích:** Phân biệt abstract method và các loại method khác trong interface từ Java 8.
- **Giải thích / Trả lời:** Không hề bị lỗi. Định nghĩa functional interface chỉ giới hạn có đúng 1 abstract method (hàm không có thân hàm). Các hàm có thân như `default` method hoặc `static` method được phép thêm vào thoải mái. Annotation `@FunctionalInterface` chỉ kiểm tra số lượng abstract method. Ví dụ: `Comparator` trong Java có một hàm abstract duy nhất nhưng có rất nhiều default method như `thenComparing`.

## 9. Exercises

- **Thực hành với @Override (Trải nghiệm lợi ích của việc kiểm tra biên dịch):**
  1. Tạo ra lớp cha `BaoVe` có hàm `public void khoaCua() { System.out.println("Khóa nút"); }`. 
  2. Tạo một lớp con `BaoVeSieuCap` kế thừa lớp cha. Cố ý viết sai tên hàm thành `public void KhoaCua() { System.out.println("Khóa rút thông minh"); }` (chữ K viết hoa). Tạo đối tượng đa hình và gọi hàm `khoaCua` để xem lỗi logic khi hệ thống gọi hàm của lớp cha.
  3. Thêm annotation `@Override` vào trước hàm `KhoaCua()` của lớp con. Hãy quan sát trình biên dịch báo lỗi và sửa lại cho đúng tên hàm để cảm nhận sự hỗ trợ của compiler trong việc đảm bảo tính đúng đắn của ứng dụng.

## 10. References & Cross References
- **See Also:** [107-Lambda-Expressions.md](../07-Functional-Programming/107-Lambda-Expressions.md), [151-Annotation.md](151-Annotation.md).
- **Prerequisites:** OOP [38-Inheritance.md](../03-OOP/35-Inheritance.md).
- **Official Documentation:** [Predefined Annotations (Oracle)](https://docs.oracle.com/javase/tutorial/java/annotations/predefined.html).
