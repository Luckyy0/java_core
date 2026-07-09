# 28 - Suy luận kiểu (`var`)

## 1. Purpose

Một trong những lời chê bai phổ biến nhất dành cho Java là nó quá "Lắm chữ" (Verbosity). 
Ví dụ, để tạo một danh sách tên, bạn phải gõ: `ArrayList<String> names = new ArrayList<String>();`. Chữ `ArrayList` bị lặp lại 2 lần một cách vô nghĩa.
Từ **Java 10**, Oracle đã giới thiệu từ khóa `var` (Local-Variable Type Inference - Suy luận kiểu cho biến cục bộ). Nó giúp bạn rút gọn code đáng kể mà vẫn không làm mất đi bản chất an toàn của Java.

## 2. Prerequisite

- Đã đọc `13-Data-Types.md`.
- Hiểu sự khác biệt giữa biến định kiểu tĩnh (Statically Typed như Java) và định kiểu động (Dynamically Typed như JavaScript, Python).

## 3. Overview

**Tính năng Suy luận kiểu:**
Bạn chỉ cần viết `var x = 10;`. Trình biên dịch (Compiler) sẽ tự động nhìn sang vế phải (`10` là số nguyên), và tự động suy luận ra vế trái phải là kiểu `int`. Nó sẽ ngầm dịch câu đó thành `int x = 10;`.

**Khẳng định quan trọng:**
`var` trong Java KHÔNG PHẢI LÀ BIẾN ĐỘNG (như `var` của JavaScript). 
Một khi Compiler đã đoán `x` là `int`, thì `x` BỊ KHÓA CHẶT KIỂU là `int` vĩnh viễn. Nếu dòng tiếp theo bạn viết `x = "Hello";`, Java sẽ báo lỗi ngay lập tức y hệt như lúc bạn xài chữ `int`.

## 4. Core Concept

**Quy định sử dụng `var`:**
Tính năng này được gọi là "Local-Variable", nghĩa là nó bị giới hạn không gian sử dụng.
- **CHỈ ĐƯỢC PHÉP:** Dùng để khai báo biến cục bộ (nằm bên trong các hàm `method`, vòng lặp `for`, hoặc khối lệnh `if/else`).
- **CẤM:** Không được dùng làm kiểu trả về của Hàm (Return type), không được dùng làm tham số của Hàm, và không được dùng để khai báo thuộc tính của Class (Field).

## 5. Internal Mechanism

**`var` hoàn toàn Vô hình lúc Runtime**
Từ khóa `var` chỉ tồn tại trong các file mã nguồn `.java` để lập trình viên gõ code cho lẹ. 
Khi bạn ấn nút Compile, Trình biên dịch (Javac) sẽ đọc và thay thế TOÀN BỘ các chữ `var` bằng kiểu dữ liệu gốc (Ví dụ thay bằng `int`, `String`, `ArrayList`).
Kết quả là file `.class` Bytecode sinh ra không hề tồn tại một chút khái niệm nào về `var`. Nó giống y chang như file Bytecode của Java 8 ngày xưa. Máy ảo JVM lúc chạy (Runtime) hoàn toàn không biết bạn đã từng dùng `var`.

## 6. Example

**Rút gọn Code với `var`:**

```java
import java.util.HashMap;

public class VarDemo {
    public static void main(String[] args) {
        
        // Cũ: Lặp lại quá nhiều chữ
        HashMap<String, Integer> map1 = new HashMap<String, Integer>();
        
        // Mới: Code thanh lịch và ngắn gọn
        var map2 = new HashMap<String, Integer>();

        // Trong vòng lặp (Rất hữu ích để code ngắn lại)
        var numbers = new int[]{1, 2, 3, 4, 5};
        for (var num : numbers) {
            System.out.println(num);
        }
    }
}
```

## 7. Common Mistakes

- **Lỗi 1: Khai báo không gán giá trị**
  *Sai:* `var name; name = "John";` -> Báo lỗi. Vì ở dòng 1 không có giá trị, Compiler bị mù, không biết phải đoán `name` là kiểu gì.
  *Đúng:* `var name = "John";`
- **Lỗi 2: Gán `null`**
  *Sai:* `var obj = null;` -> Báo lỗi. Vì `null` có thể là giá trị của String, của Array, hay bất cứ Object nào. Trình biên dịch không thể suy luận.
- **Lỗi 3: Khởi tạo mảng kiểu rút gọn**
  *Sai:* `var arr = {1, 2, 3};` -> Báo lỗi Array initializer needs an explicit target-type.
  *Đúng:* `var arr = new int[]{1, 2, 3};`

## 8. Edge Cases

- **Suy luận kiểu Interface vs Implementation:**
  Khi bạn viết `var list = new ArrayList<String>();`, Trình biên dịch sẽ đoán kiểu của `list` là `ArrayList` (Implementation), chứ nó KHÔNG đoán là `List` (Interface) như cách viết đa hình thông thường. (Chi tiết về Interface sẽ học ở bài OOP). Đa số trường hợp điều này không gây lỗi, nhưng bạn cần nắm bản chất.

## 9. Performance Consideration

(Như đã phân tích ở phần Cơ chế, từ khóa `var` có chi phí hiệu năng bằng 0 - Zero Overhead. Nó không làm ứng dụng chậm đi một mili-giây nào, cũng không ngốn thêm RAM).

## 10. Best Practices

Tôn chỉ khi dùng `var` là: **READABILITY (Tính Dễ Đọc)**. Đừng lạm dụng nó để làm khó đồng nghiệp.
- **NÊN DÙNG:** Khi kiểu dữ liệu đã hiện sờ sờ ở vế bên phải.
  `var scanner = new Scanner(System.in);` (Ai cũng biết đây là kiểu Scanner).
- **KHÔNG NÊN DÙNG:** Khi hàm trả về một giá trị mơ hồ.
  `var result = customerService.process();` (Đọc dòng code này, không ai biết result là kiểu `boolean` (thành công hay thất bại), hay là `int` (mã giao dịch), hay là đối tượng `Receipt`. Hãy dùng kiểu tường minh: `boolean result = ...`).

## 11. Interview Questions

1. **`var` trong Java 10 có biến Java thành ngôn ngữ Dynamic Typed như Python không?**
   *Gợi ý:* KHÔNG. `var` chỉ là Syntactic Sugar (cú pháp hỗ trợ viết code ngắn gọn). Trình biên dịch Java vẫn ép kiểu tĩnh (Statically typed) cho biến đó ngay lúc compile. Bạn không thể gán chuỗi vào một biến `var` đã được suy luận là số nguyên.
2. **Có thể dùng `var` để khai báo biến Global (thuộc tính của Class) được không?**
   *Gợi ý:* Không được. Bắt buộc phải là biến cục bộ (Local variable) bên trong thân hàm hoặc vòng lặp.

## 12. Exercises

1. Mở IDE, viết một hàm tạo ra danh sách sinh viên: `List<String> list = new ArrayList<>();`.
2. Sửa lệnh trên bằng từ khóa `var`.
3. Thử viết thêm dòng: `list = 10;`. Quan sát IDE sẽ gạch đít đỏ báo lỗi ngay lập tức, chứng minh rằng `var` đã khoá chết biến này dưới định dạng `List<String>`.

## 13. References

- [Oracle Tutorials - Local-Variable Type Inference](https://docs.oracle.com/en/java/javase/13/language/local-variable-type-inference.html)
- [Baeldung - Java 10 Local Variable Type Inference](https://www.baeldung.com/java-10-local-variable-type-inference)
