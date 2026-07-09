# 13 - Kiểu Dữ Liệu (Data Types)

## 1. Purpose

Java là một ngôn ngữ **Định kiểu tĩnh (Statically Typed)** cực kỳ nghiêm ngặt. Khác với JavaScript hay Python (biến có thể lưu số rồi sau đó lưu chữ), ở Java, một khi bạn đã gán "Nhãn" (Kiểu dữ liệu) cho một biến, nó sẽ mang cái nhãn đó suốt đời.
Chương này giúp bạn nắm vững 8 kiểu nguyên thủy (Primitive Types) cốt lõi nhất của Java, hiểu kích thước bộ nhớ của chúng, và đặc biệt là cách né các cạm bẫy liên quan đến sai số và tràn bộ nhớ.

## 2. Prerequisite

- Đã đọc `12-Variables.md`.
- Đã nắm được khái niệm Stack và Heap ở `08-Memory-Model.md`.

## 3. Overview

Thế giới dữ liệu của Java chia làm 2 thái cực hoàn toàn đối lập:
1. **Kiểu Nguyên Thủy (Primitive Types):** Có đúng 8 kiểu. Rất đơn giản, thô sơ, nhẹ nhàng và chạy cực nhanh (lưu thẳng trên Stack). Không có thuộc tính, không có hàm (methods).
2. **Kiểu Tham Chiếu (Reference Types):** Tất cả những thứ còn lại (String, Array, Class do bạn tự tạo). Phức tạp, cồng kềnh, được cấp phát trên Heap và trỏ bằng địa chỉ.

## 4. Core Concept

**Bảng 8 Kiểu Nguyên Thủy:**

| Kiểu dữ liệu | Kích thước | Khoảng giá trị (Min - Max) | Mặc định | Dùng cho |
| :--- | :--- | :--- | :--- | :--- |
| `byte` | 1 byte (8-bit) | -128 đến 127 | 0 | Đọc ghi file nhị phân. |
| `short` | 2 bytes (16-bit) | -32,768 đến 32,767 | 0 | Rất hiếm dùng. |
| `int` | 4 bytes (32-bit) | -2 tỷ đến +2 tỷ | 0 | **Mặc định cho số nguyên.** |
| `long` | 8 bytes (64-bit) | -9 tỷ tỷ đến +9 tỷ tỷ | 0L | Số siêu lớn, ID cơ sở dữ liệu. |
| `float` | 4 bytes (32-bit) | Khoảng 7 chữ số thập phân | 0.0f | Số thực độ chính xác đơn. |
| `double` | 8 bytes (64-bit) | Khoảng 15 chữ số thập phân | 0.0d | **Mặc định cho số thực.** |
| `char` | 2 bytes (16-bit) | 0 đến 65,535 (Ký tự Unicode) | '\u0000' | Lưu 1 ký tự duy nhất (dùng ngoặc đơn `''`). |
| `boolean` | 1 bit (tùy JVM) | `true` hoặc `false` | `false` | Biến cờ (Flag), logic đúng sai. |

## 5. Internal Mechanism

**Tại sao Java không thuần Hướng đối tượng (100% OOP)?**
Trong ngôn ngữ Ruby, số `1` cũng là một Đối tượng (Object) và bạn có thể gọi hàm `1.toString()`. Tại sao Java không làm vậy?
Câu trả lời là **HIỆU NĂNG (Performance)**. 
Việc tạo ra một Object trên Heap đắt đỏ hơn gấp hàng chục lần so với việc vứt một con số nguyên thủy vào Stack. Java giữ lại 8 kiểu Primitive từ thời C/C++ để đảm bảo những phép toán cộng trừ nhân chia cơ bản nhất chạy với tốc độ tối đa của CPU. (Khi cần dùng số như một Object, Java cung cấp Wrapper Classes - Học ở bài 19).

## 6. Example

**Khai báo và Gán giá trị (Literals):**

```java
public class DataTypeDemo {
    public static void main(String[] args) {
        // 1. Số nguyên
        int age = 25; 
        
        // Chú ý: Số lớn hơn 2 tỷ (vượt quá giới hạn int) phải thêm hậu tố 'L' (Long)
        long worldPopulation = 8_000_000_000L; 
        
        // (Tính năng Java 7: Dùng dấu gạch dưới '_' để dễ đọc số nghìn/triệu)
        int salary = 1_500_000; 

        // 2. Số thực
        // Mặc định số thập phân trong Java là kiểu 'double'. 
        // Muốn ép sang 'float' phải thêm hậu tố 'f'
        float pi = 3.14f; 
        double gravity = 9.80665;

        // 3. Ký tự
        char grade = 'A'; // Phải dùng ngoặc đơn ' '. Ngoặc kép " " là dành cho String.
        char copyright = '\u00A9'; // Ký tự Unicode (In ra dấu ©)

        // 4. Logic
        boolean isJavaFun = true;
    }
}
```

## 7. Common Mistakes

- **Lỗi Tràn số (Overflow):**
  Bạn khai báo `int x = 2147483647;` (Max của int). Bạn thực hiện `x = x + 1;`. Java sẽ không ném ra bất kỳ lỗi nào! Nó sẽ quay vòng (wrap around) biến `x` thành số âm: `-2147483648`. Lỗi này cực kỳ nguy hiểm trong lập trình thuật toán hoặc ngân hàng vì nó âm thầm làm sai lệch kết quả mà không hề crash chương trình.
- **Tính toán tiền tệ bằng `double`:**
  `double a = 0.1; double b = 0.2; System.out.println(a + b);` 
  Kết quả in ra KHÔNG PHẢI LÀ `0.3`, mà là `0.30000000000000004`. 
  Vì kiểu `double` biểu diễn số dưới dạng nhị phân dấu phẩy động (Floating point IEEE 754), nó không thể biểu diễn chính xác các số thập phân. **TUYỆT ĐỐI KHÔNG dùng float/double để tính Tiền bạc.** Hãy dùng `BigDecimal` (Sẽ học ở bài sau).

## 8. Edge Cases

**Kiểu `char` bản chất là Số nguyên:**
Vì `char` chỉ lưu mã Unicode của ký tự, nên nó có thể mang đi tính toán.
```java
char a = 'A'; // Mã ASCII là 65
char b = (char) (a + 1); // Cộng 1 thành 66
System.out.println(b); // In ra 'B'
```

## 9. Performance Consideration

- **Đừng dùng `short` hay `byte` để tiết kiệm RAM một cách mù quáng:**
  Trên các CPU 32-bit và 64-bit hiện đại, đơn vị xử lý bộ nhớ chuẩn là 4 bytes (int). Khi bạn khai báo 1 biến `byte`, CPU vẫn nạp nó vào một khối thanh ghi 32-bit, do đó tốc độ tính toán bị chậm đi do phải chuyển đổi ép kiểu. Luôn dùng `int` cho số nguyên đếm thông thường.
- `byte` và `short` chỉ thực sự tiết kiệm RAM khi bạn khởi tạo **MẢNG (Array)**. Mảng `byte[1_000_000]` chỉ tốn 1MB RAM, còn `int[1_000_000]` tốn tới 4MB. 

## 10. Best Practices

- Luôn dùng tiếp vĩ ngữ in HOA cho kiểu Long (Ví dụ: `1000L` thay vì `1000l`) để tránh nhầm lẫn chữ `l` (e-lờ) với số `1` (Một).
- Sử dụng dấu gạch dưới `_` cho các con số lớn để tăng tính rõ ràng của Code (Readability).

## 11. Interview Questions

1. **Tại sao Java được gọi là ngôn ngữ Strongly Typed (Định kiểu mạnh)?**
   *Gợi ý:* Vì mọi biến phải được khai báo kiểu dữ liệu rõ ràng. Trình biên dịch sẽ kiểm tra nghiêm ngặt kiểu dữ liệu. Bạn không thể gán một chuỗi (String) vào một biến kiểu `int`.
2. **Kích thước của kiểu `int` trong Java là bao nhiêu? Nó có thay đổi trên hệ điều hành 64-bit không?**
   *Gợi ý:* Luôn luôn là 4 bytes (32-bit). Java được thiết kế độc lập nền tảng (WORA), nên kích thước kiểu nguyên thủy bị khóa cố định, không phụ thuộc vào hệ điều hành (khác với ngôn ngữ C).
3. **Tại sao bạn không nên dùng `double` để tính toán tiền tệ?**
   *Gợi ý:* Do hiện tượng sai số thập phân phân của chuẩn dấu phẩy động IEEE 754.

## 12. Exercises

1. Viết code in ra giá trị nhỏ nhất và lớn nhất của kiểu `int` bằng cách sử dụng hằng số có sẵn của Wrapper class: `System.out.println(Integer.MIN_VALUE);` và `Integer.MAX_VALUE`.
2. Viết code: `int a = Integer.MAX_VALUE; a = a + 1; System.out.println(a);` và quan sát kết quả tràn số kinh hoàng.

## 13. References

- [Oracle Java Tutorials - Primitive Data Types](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)
- [Baeldung - Primitive Data Types in Java](https://www.baeldung.com/java-primitives)
