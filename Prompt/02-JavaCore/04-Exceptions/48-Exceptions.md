# 48 - Xử lý Ngoại lệ (Exceptions)

## 1. Purpose

Một phần mềm vĩ đại không phải là phần mềm không bao giờ có lỗi, mà là phần mềm **không bao giờ bị sập (Crash)** khi gặp lỗi. 
Nếu bạn cố tình chia một số cho 0, hoặc cố đọc một File không tồn tại trên ổ cứng, Java sẽ hoảng loạn và quăng ra một quả bom (Gọi là Ngoại lệ - Exception). Nếu bạn không có "Lưới hứng bom", chương trình của bạn sẽ bị tắt phụt ngay lập tức, dữ liệu người dùng bị mất trắng. Chương này hướng dẫn bạn cách giăng lưới (Cú pháp `try-catch`) để bảo vệ ứng dụng an toàn qua mọi giông bão.

## 2. Prerequisite

- Nắm vững kiến thức cơ bản về Java (Biến, Câu lệnh điều kiện, Hàm).

## 3. Overview

**Ngoại lệ (Exception) là gì?**
Nó là một Sự kiện bất thường làm gián đoạn luồng chảy bình thường của chương trình.
Trong Java, khi có lỗi xảy ra, JVM sẽ lập tức tạo ra một **Đối tượng Lỗi (Exception Object)** chứa thông tin về lỗi đó (Tên lỗi, dòng code gây lỗi) và ném nó ra ngoài (Throw).

**Cây gia phả các Lỗi:**
Đứng đầu là tổ tiên `Throwable`. Dưới nó chia làm 2 nhánh:
1. **`Error`:** Lỗi nghiêm trọng do Hệ thống hoặc Phần cứng (Ví dụ `OutOfMemoryError` do hết RAM, `StackOverflowError` do đệ quy vô tận). Lỗi này **không thể cứu chữa**, bạn đừng bao giờ cố bắt nó bằng `try-catch`.
2. **`Exception`:** Lỗi do phần mềm hoặc ngoại cảnh. Lỗi này **có thể cứu được**. Chuyên đề này chỉ tập trung vào nhánh `Exception`.

## 4. Core Concept

**Nhánh `Exception` lại được chia làm 2 phe phái đối lập:**

1. **Checked Exceptions (Ngoại lệ bị kiểm duyệt):** 
   - Xảy ra thường do các yếu tố bên ngoài (Mạng lag, File bị xóa, Database sập).
   - **Tính chất:** Bị Trình biên dịch (Compiler) soi cực kỳ gắt gao lúc bạn gõ code. Trình biên dịch SẼ ÉP BUỘC BẠN phải viết lưới hứng lỗi `try-catch`, nếu không nó sẽ báo lỗi đỏ chót không cho chạy. (Ví dụ: `IOException`, `SQLException`).

2. **Unchecked Exceptions (Ngoại lệ KHÔNG kiểm duyệt):**
   - Đều kế thừa từ class `RuntimeException`. Xảy ra do SỰ NGU NGỐC CỦA LẬP TRÌNH VIÊN (Lỗi logic). 
   - **Tính chất:** Trình biên dịch nhắm mắt làm ngơ, không ép bạn phải `try-catch`. Lỗi chỉ phát nổ lúc ứng dụng đang chạy thật (Runtime). 
   - Ví dụ: `NullPointerException` (Gọi hàm của object null), `ArithmeticException` (Chia cho 0), `ArrayIndexOutOfBoundsException` (Truy cập lố mảng).

## 5. Internal Mechanism

**Cơ chế Cuộn ngược Stack (Stack Unwinding):**
Giả sử Hàm A gọi Hàm B, Hàm B gọi Hàm C. Tại Hàm C xảy ra lỗi chia cho 0.
1. C có `try-catch` không? Không. C lập tức bị khai tử, ném quả bom lỗi văng ngược lên B.
2. B có `try-catch` không? Không. B bị khai tử, ném lỗi ngược lên A.
3. A có không? Không. Lỗi văng lên hàm `main`. Hàm `main` cũng không có. Quả bom văng ra ngoài hệ điều hành. Toàn bộ Luồng (Thread) đó bị giết chết ngay lập tức. Cửa sổ console in ra dòng chữ đỏ lòm lịch sử gọi hàm (Stack trace).

## 6. Example

**Cú pháp Giăng lưới cứu mạng (Try-Catch-Finally):**

```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;

public class ExceptionDemo {
    public static void main(String[] args) {
        
        Scanner scanner = null;
        
        // Bước 1: Bao bọc vùng rủi ro vào TRY
        try {
            File file = new File("tai_lieu_bi_mat.txt");
            scanner = new Scanner(file); // Dòng này cực kỳ nguy hiểm, có thể văng FileNotFoundException (Một Checked Exception)
            
            System.out.println("Đọc file thành công!"); // Nếu dòng trên lỗi, dòng này KHÔNG BAO GIỜ CHẠY.
            
        } 
        // Bước 2: Chuẩn bị lưới hứng CATCH
        catch (FileNotFoundException e) {
            System.out.println("Cứu! File không tồn tại! Lỗi chi tiết: " + e.getMessage());
        } 
        // Bước 3: (Tùy chọn) FINALLY - Lời trăn trối cuối cùng
        finally {
            System.out.println("Khối này LUÔN LUÔN CHẠY dù có lỗi hay không.");
            if (scanner != null) {
                scanner.close(); // Thường dùng để dọn dẹp, đóng luồng kết nối
            }
        }
        
        System.out.println("Chương trình vẫn sống sót và tiếp tục chạy!");
    }
}
```

## 7. Common Mistakes

- **Sai lầm Newbie số 1: Bắt lỗi chung chung (Catch `Exception`)**
  Thay vì bắt đúng bệnh (Ví dụ `FileNotFoundException`), nhiều bạn lười biếng viết luôn `catch (Exception e)`. Điều này biến cái lưới của bạn thành cái lưới bắt cá mập, nó bắt luôn cả những lỗi ngớ ngẩn (`NullPointerException`). Hậu quả là bạn không bao giờ biết chương trình mình đang bị hỏng phần nào.
- **Tội ác lớn nhất: Nuốt lỗi (Swallowing Exception)**
  ```java
  try {
      docFile();
  } catch (IOException e) {
      // ĐỂ TRỐNG (KHÔNG LÀM GÌ CẢ)
  }
  ```
  Nếu có lỗi xảy ra, chương trình âm thầm im lặng đi tiếp, dữ liệu bị sai lệch mà không ai hay biết. Tội ác này phải mất hàng tuần trời để Debug. Ít nhất cũng phải ghi `e.printStackTrace();` hoặc ghi Log.

## 8. Edge Cases

**Chặn đứng khối `finally`:**
Duy nhất có 2 trường hợp khối `finally` sẽ KHÔNG CHẠY:
1. Máy chủ bị mất điện đột ngột hoặc RAM bị hỏng cứng.
2. Trong khối `try` bạn gọi lệnh `System.exit(0);` - Lệnh này mang ý nghĩa "Giết chết ngay lập tức máy ảo JVM". Lúc đó khối `finally` sẽ không kịp trăng trối.

## 9. Performance Consideration

Việc tung ra một Ngoại lệ (Throw Exception) là một hành động **SIÊU TỐN KÉM TÀI NGUYÊN (CPU)**. Bởi vì JVM phải tốn công vẽ lại toàn bộ bản đồ lịch sử gọi hàm (Stack trace).
Do đó, TUYỆT ĐỐI không dùng `try-catch` như một cấu trúc `if-else` thông thường để điều hướng logic (Ví dụ: Viết vòng lặp duyệt mảng, thay vì kiểm tra `.length`, lại để cho nó lỗi OutOfBounds rồi ném vào catch để kết thúc lặp -> Cực kỳ ngu xuẩn và chậm chạp).

## 10. Best Practices

- Đối với các lỗi logic ngớ ngẩn (Unchecked Exceptions) như `NullPointerException` (Lỗi do quên chưa xài chữ `new` mà đã gọi hàm), `ArrayIndexOutOfBoundsException`. Bạn **KHÔNG NÊN** dùng `try-catch` để bọc chúng lại. Giải pháp đúng đắn là phải sửa lại Logic Code của bạn! Hãy viết lệnh `if (obj != null)` trước khi xài. Lưới `try-catch` chỉ dành cho những tai nạn bất khả kháng.

## 11. Interview Questions

1. **Sự khác biệt giữa Checked Exception và Unchecked Exception là gì?**
   *Gợi ý:* Checked (như IOException) bị trình biên dịch soi, bắt buộc phải dùng `try-catch` hoặc `throws`. Unchecked (Kế thừa từ RuntimeException như NullPointerException) là lỗi logic, trình biên dịch không bắt ép xử lý.
2. **Khối `finally` dùng để làm gì? Nó có luôn chạy không?**
   *Gợi ý:* Dùng để dọn dẹp tài nguyên (đóng file, đóng kết nối DB). Nó luôn chạy sau khối try hoặc catch, bất kể có exception hay không. Chỉ không chạy khi gọi `System.exit()`.
3. **Tại sao không nên dùng Exceptions để kiểm soát luồng logic thông thường?**
   *Gợi ý:* Vì khởi tạo một Object Exception tốn chi phí rất lớn do phải xây dựng Stack Trace, làm ứng dụng bị chậm thê thảm.

## 12. Exercises

1. Viết một đoạn code chia 2 số nguyên, trong đó mẫu số = 0.
2. Quan sát dòng lỗi màu đỏ văng ra trên Console (Đó là `ArithmeticException`).
3. Dùng khối `try-catch` để bọc lệnh chia lại. Catch đúng cái lỗi đó, in ra thông báo tử tế: "Không thể chia cho 0 bạn ơi", và in thêm một dòng ngoài cùng để chứng minh chương trình không bị Crash.

## 13. References

- [Oracle Tutorials - Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- [Baeldung - Java Exceptions](https://www.baeldung.com/java-exceptions)
