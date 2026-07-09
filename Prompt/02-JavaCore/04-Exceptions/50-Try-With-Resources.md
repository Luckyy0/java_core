# 50 - Đóng tài nguyên tự động (Try-With-Resources)

## 1. Purpose

Một trong những quy tắc bất di bất dịch của lập trình là: "Có Mượn Thì Phải Trả". Nếu bạn Mở một File, Mở kết nối Database, hay Mở một Socket mạng, bạn BẮT BUỘC phải Đóng nó lại sau khi dùng xong (Gọi hàm `close()`).
Trước đây, việc này biến mã nguồn thành một mớ hỗn độn vì bạn phải nhét hàm `close()` vào khối `finally`. Nếu quên đóng, ứng dụng của bạn sẽ bị sập vì "Hết File Handles" (Tràn RAM/Dung lượng). 
Tính năng **Try-With-Resources** ra đời từ **Java 7** giúp tự động hóa hoàn toàn việc dọn dẹp này. Code của bạn sẽ ngắn đi phân nửa và an toàn 100%.

## 2. Prerequisite

- Đã đọc `48-Exceptions.md` (Hiểu ý nghĩa của khối `finally`).
- Đã đọc `39-Interfaces.md`.

## 3. Overview

**Cơn ác mộng của Java thời cổ đại:**
Khi đóng 1 cái File ở khối `finally`, bản thân cái hành động Đóng (`close()`) cũng có nguy cơ văng ra Lỗi (Ví dụ cái ổ cứng tự nhiên bị rút điện). Thế là bạn lại phải viết thêm một khối `try-catch` lồng BÊN TRONG khối `finally`. Code dài đến mức thảm họa.

**Giải pháp Try-With-Resources:**
Đưa trực tiếp việc khởi tạo Tài nguyên vào bên trong Dấu ngoặc đơn `()` của chữ `try`.
Khi khối `try` kết thúc (dù là chạy thành công, hay văng lỗi), Java sẽ **TỰ ĐỘNG** ngầm gọi hàm `close()` để dọn dẹp, bạn không cần viết khối `finally` nữa.

## 4. Core Concept

**Giao diện `AutoCloseable`:**
Để một đối tượng có thể nhét được vào trong ngoặc đơn của `try()`, Lớp (Class) của đối tượng đó BẮT BUỘC phải kế thừa giao diện `java.lang.AutoCloseable`. Giao diện này chỉ có đúng 1 hàm duy nhất là `void close() throws Exception`.
Đa số các class đọc ghi File hay Kết nối CSDL của Java đều đã được Oracle nâng cấp để tự động implements Interface này.

## 5. Internal Mechanism

Tính năng này thực chất là "Syntactic Sugar" (Đường cú pháp) - làm ngọt ngào cho lập trình viên. 
Khi bạn ấn nút Compile, Trình biên dịch của Java sẽ vất vả dịch đoạn mã ngắn gọn của bạn thành một mớ code Bytecode lằng nhằng y hệt như cấu trúc `try-catch-finally` ngày xưa. Tức là Hiệu năng của nó y hệt cách cũ, nhưng Code của bạn thì sạch sẽ hơn vạn lần.

## 6. Example

**So sánh 2 Kỷ nguyên Java:**

*Cách cũ (Java 6 trở về trước - Địa ngục Boilerplate):*
```java
Scanner scanner = null;
try {
    scanner = new Scanner(new File("test.txt"));
    while (scanner.hasNext()) {
        System.out.println(scanner.nextLine());
    }
} catch (FileNotFoundException e) {
    e.printStackTrace();
} finally {
    // Phải kiểm tra null rồi mới dám đóng
    if (scanner != null) { 
        scanner.close(); 
    }
}
```

*Cách mới (Từ Java 7 - Thanh lịch, Sạch sẽ):*
```java
// Đẩy việc khởi tạo vào trong ngoặc tròn của TRY
try (Scanner scanner = new Scanner(new File("test.txt"))) {
    while (scanner.hasNext()) {
        System.out.println(scanner.nextLine());
    }
} catch (FileNotFoundException e) {
    e.printStackTrace();
}
// KHÔNG CẦN FINALLY! Java tự động gọi scanner.close() ẩn ở dưới nền.
```

## 7. Common Mistakes

- **Cố nhét một Object không phải là Tài nguyên vào `try()`:**
  Bạn tạo ra một Class `Student`, rồi gõ `try (Student s = new Student())`. Trình biên dịch sẽ tát một cái báo lỗi đỏ chót: *Incompatible types: Student cannot be converted to AutoCloseable*. Chỉ những Class có khả năng Tự-Đóng mới được cho vào.

## 8. Edge Cases

**Hiện tượng Lỗi bị đè bẹp (Suppressed Exceptions):**
Đây là câu hỏi cực khó dành cho các Senior. Giả sử:
1. Bên trong thân khối `try` văng ra lỗi số 1 (Ví dụ: `ArithmeticException`).
2. Luồng chạy bị ngắt, Java tự động nhảy đi chạy lệnh `close()`. Nhưng xui thay, lúc Đóng File lại văng ra lỗi số 2 (`IOException`).
*Hỏi: Lỗi nào sẽ bay ra Console cho người dùng?*
*Trả lời:* Ở cách code cũ (finally), lỗi 2 (Đóng file) sẽ ĐÈ BẸP lỗi 1 (Lỗi nghiệp vụ gốc), khiến bạn mất dấu vết thật sự của Bug. 
Nhưng nhờ **Try-With-Resources**, Java vô cùng thông minh: Nó sẽ tung ra Lỗi 1 (Lỗi gốc), đồng thời "Giấu" lỗi số 2 đi (Suppressed). Nếu bạn muốn, bạn có thể gọi `e.getSuppressed()` để lấy ra danh sách các lỗi bị giấu này. Nhờ vậy, Bug gốc không bao giờ bị chôn vùi.

## 9. Performance Consideration

Việc sử dụng Try-With-Resources KHÔNG LÀM CHẬM ứng dụng đi một mili-giây nào so với cách viết `finally` thông thường.
Ngược lại, nó CỨU ỨNG DỤNG CỦA BẠN khỏi tình trạng tràn RAM (Memory Leak) do việc con người thường xuyên "não cá vàng" quên mất việc gọi hàm `close()`.

## 10. Best Practices

- Kể từ ngày hôm nay, **TUYỆT ĐỐI KHÔNG SỬ DỤNG** khối `finally` để đóng tài nguyên (Close resources) nữa. Bất cứ khi nào bạn thao tác với File (I/O), Cơ sở dữ liệu (JDBC Connections, ResultSet), hay Giao tiếp Mạng (Sockets), BẮT BUỘC phải dùng `try-with-resources`.
- Bạn có thể khai báo NHIỀU tài nguyên cùng lúc, phân cách bằng dấu chấm phẩy `;`.
  `try (Scanner s1 = new Scanner(file1); Scanner s2 = new Scanner(file2))`
  Khi đóng, Java sẽ đóng ngược từ dưới lên (s2 đóng trước, rồi mới đến s1).

## 11. Interview Questions

1. **Điều kiện để một đối tượng có thể được sử dụng trong khối `try-with-resources` là gì?**
   *Gợi ý:* Class của đối tượng đó phải implements interface `java.lang.AutoCloseable` (hoặc `java.io.Closeable`).
2. **Khái niệm Suppressed Exceptions trong Try-With-Resources là gì?**
   *Gợi ý:* Là các Exception xảy ra trong quá trình tự động `close()`. Chúng bị "đè nén" (suppressed) để nhường chỗ cho Exception gốc (Exception ném ra từ trong khối try) được bay lên, tránh việc mất dấu vết của Bug thật sự.

## 12. Exercises

1. Hãy tự tạo một Class mang tên `CaiCua` (Cái cửa). 
2. Cho nó `implements AutoCloseable`. Hệ thống sẽ ép bạn ghi đè hàm `close()`. Bên trong hàm đó, in ra dòng chữ: *"Cánh cửa đang tự động khép lại..."*.
3. Ra hàm `main`, tạo một khối `try (CaiCua cua = new CaiCua())`. Bên trong khối `try`, in ra: *"Tôi đang ở trong phòng"*.
4. Chạy chương trình và quan sát xem hàm `close()` có tự động chạy không dù bạn không hề gọi nó.

## 13. References

- [Oracle Tutorials - The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- [Baeldung - Java Try-with-Resources](https://www.baeldung.com/java-try-with-resources)
