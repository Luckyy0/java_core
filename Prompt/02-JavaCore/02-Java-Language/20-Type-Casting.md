# 20 - Ép kiểu (Type Casting)

## 1. Purpose

Trong Java, bạn không thể tùy tiện nhét một chiếc xe tải vào một cái gara ô tô con. Các biến kiểu nguyên thủy có kích thước (số bytes) khác nhau. Chương này giải thích khái niệm **Ép kiểu (Type Casting)** - nghệ thuật chuyển đổi dữ liệu từ kiểu này sang kiểu khác. Hiểu rõ ép kiểu giúp bạn tránh được các lỗi tính toán sai lệch như mất phần thập phân hay tràn số (Overflow).

## 2. Prerequisite

- Đã đọc `13-Data-Types.md` (Hiểu kích thước của byte, int, long, double...).

## 3. Overview

Ép kiểu trong Java được chia làm 2 trường hợp chính:
1. **Ép kiểu ngầm định (Implicit Casting / Widening):** Chuyển từ kiểu dữ liệu NHỎ sang kiểu dữ liệu LỚN HƠN. Java tự động làm việc này mà không cần bạn cho phép, vì việc nhét một cái hộp nhỏ vào một cái hộp to thì chắc chắn an toàn (không bao giờ mất dữ liệu).
2. **Ép kiểu tường minh (Explicit Casting / Narrowing):** Chuyển từ kiểu LỚN sang kiểu NHỎ HƠN. Bạn đang cố ép một cái hộp to vào không gian hẹp. Java sẽ báo lỗi ngay lập tức để bảo vệ bạn. Nếu bạn thực sự muốn làm, bạn phải DÙNG VŨ LỰC (viết cú pháp ép kiểu `(type)`). Lúc này, bạn phải tự chịu trách nhiệm nếu dữ liệu bị "cắt xén" mất mát.

## 4. Core Concept

**Chuỗi thăng cấp (Widening):**
`byte` (1) -> `short` (2) -> `int` (4) -> `long` (8) -> `float` (4) -> `double` (8)
*(Lưu ý: float chỉ có 4 bytes nhưng nó biểu diễn số phẩy động nên dải giá trị của nó rộng hơn cả long 8 bytes. Do đó ép từ long sang float là Widening).*

**Cú pháp ép kiểu tường minh (Narrowing):**
`Kiểu_nhỏ biến = (Kiểu_nhỏ) giá_trị_lớn;`

## 5. Internal Mechanism

**Chuyện gì xảy ra khi bạn ép kiểu Narrowing?**
Giả sử bạn ép một số `double` là `9.78` sang `int`. 
Máy ảo JVM sẽ cực kỳ tàn nhẫn: Nó dùng dao chặt đứt toàn bộ phần thập phân (đuôi `.78`) và quăng vào thùng rác. Không có khái niệm "làm tròn" (rounding) ở đây. Kết quả bạn nhận được là số nguyên `9`. Cơ chế này gọi là **Cắt cụt (Truncation)**.
Tương tự, nếu bạn ép một số `int` quá lớn sang `byte` (chỉ chứa được tối đa 127), JVM sẽ chặt bỏ các bit thừa ở đầu, dẫn đến kết quả nhận được là một số rác (sai lệch hoàn toàn so với ban đầu).

## 6. Example

**Ví dụ về 2 loại ép kiểu:**

```java
public class TypeCastingDemo {
    public static void main(String[] args) {
        
        // 1. Ép kiểu ngầm định (Widening - Tự động)
        int myInt = 9;
        double myDouble = myInt; // Tự động nới rộng
        System.out.println(myInt);      // In ra: 9
        System.out.println(myDouble);   // In ra: 9.0

        // 2. Ép kiểu tường minh (Narrowing - Cầm tay chỉ việc)
        double pi = 3.14159;
        // int myInt2 = pi; -> Báo lỗi ngay: "Incompatible types"
        int myInt2 = (int) pi; // Ép kiểu tường minh
        System.out.println(pi);         // In ra: 3.14159
        System.out.println(myInt2);     // In ra: 3 (Đã bị chặt đứt phần thập phân)
    }
}
```

## 7. Common Mistakes

- **Lỗi kinh điển: `5 / 2` bằng `2`**
  Rất nhiều bạn viết công thức: `double avg = 5 / 2;` và mong chờ kết quả là `2.5`. 
  Nhưng kết quả in ra lại là `2.0`. Tại sao?
  Bởi vì `5` và `2` đều là số nguyên (`int`). JVM tính toán phép chia `int / int` trước, ra kết quả là `2` (đã mất phần thập phân .5). SAU ĐÓ, số `2` mới được ép kiểu Widening thành `double` là `2.0` rồi gán vào biến `avg`. Quá muộn màng!
  *Cách sửa chuẩn xác:* Hãy ép kiểu một trong hai con số thành `double` ngay từ đầu: `double avg = (double) 5 / 2;` (Kết quả sẽ là `2.5`).

## 8. Edge Cases

- **Ép kiểu char và int:**
  Vì `char` được lưu trong RAM dưới dạng số nguyên (mã Unicode), bạn có thể ép qua ép lại rất dễ dàng.
  `int asciiCode = 'A';` (Kết quả là 65).
  `char letter = (char) 66;` (Kết quả là 'B').
- *(Sẽ học ở bài OOP)*: Ép kiểu còn dùng cho các Đối tượng (Object Casting) gồm **Upcasting** (Ép kiểu lên lớp cha - ngầm định) và **Downcasting** (Ép kiểu xuống lớp con - tường minh).

## 9. Performance Consideration

Ép kiểu các số nguyên thủy (Primitive Casting) là các chỉ thị trực tiếp trên phần cứng CPU nên chạy với tốc độ cực kỳ khủng khiếp (hầu như không tốn thời gian). 
Tuy nhiên, ép kiểu Tham chiếu (Reference Casting ở OOP) thì tốn chi phí hơn vì JVM phải kiểm tra xem việc ép kiểu có hợp lệ không (thông qua cơ chế `instanceof` chạy ngầm) để tránh lỗi văng `ClassCastException`.

## 10. Best Practices

- Hạn chế tối đa việc ép kiểu hẹp (Narrowing) nếu không thật sự chắc chắn về vùng an toàn của dữ liệu. Cố tình nhét 1 tỷ vào biến `short` sẽ tạo ra một Bug ngầm cực kỳ khó phát hiện.
- Nếu bạn cần làm tròn số thực (ví dụ 9.78 thành 10), đừng dùng ép kiểu `(int) 9.78` vì nó sẽ ra 9. Hãy sử dụng hàm chuẩn: `Math.round(9.78)`.

## 11. Interview Questions

1. **Sự khác biệt giữa Implicit Casting (Widening) và Explicit Casting (Narrowing) là gì?**
   *Gợi ý:* Widening là chuyển từ kiểu nhỏ sang lớn, được thực hiện tự động và không mất dữ liệu. Narrowing là chuyển từ lớn sang nhỏ, phải dùng cú pháp `(type)` và có rủi ro tràn số hoặc mất phần thập phân.
2. **Tại sao `float` (4 bytes) lại có thể chứa được `long` (8 bytes) trong chuỗi ép kiểu Widening?**
   *Gợi ý:* Vì kiểu `float` không lưu từng bit chính xác tuyệt đối như số nguyên. Nó sử dụng chuẩn dấu phẩy động (Floating-point) để lưu một số dưới dạng "Số cơ sở" x 10^"Số mũ". Do đó dải giới hạn hiển thị của nó rộng hơn rất nhiều so với `long` (dù bị mất đi độ chính xác ở các hàng đơn vị nhỏ).

## 12. Exercises

1. Khai báo 3 biến `int a = 8, b = 9, c = 10;`.
2. Viết công thức tính Trung bình cộng của 3 số này và lưu vào một biến `double result`.
3. In ra `result`. Đảm bảo kết quả phải in ra đúng là `9.0` (Nếu code của bạn in ra `9.0` thì bạn đã làm đúng bài này, nhưng nếu bài toán là `a=8, b=9, c=11` thì kết quả phải là `9.333...`. Hãy thử xem code của bạn đã ép kiểu đúng trước khi chia chưa?).

## 13. References

- [Oracle Java Tutorials - Type Conversions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html)
- [Baeldung - Java Type Casting](https://www.baeldung.com/java-type-casting)
