# 14 - Toán tử (Operators)

## 1. Purpose

Toán tử (Operators) là những ký tự đặc biệt hướng dẫn trình biên dịch thực hiện các phép tính toán học hoặc logic. Trong Java, toán tử đóng vai trò là xương sống của mọi thuật toán xử lý dữ liệu. Chương này giúp bạn sử dụng thành thạo các toán tử từ cơ bản (Cộng trừ nhân chia) đến nâng cao (Dịch bit), đồng thời nắm bắt "Cơ chế ngắt mạch" (Short-circuiting) - một tính năng bảo mật tuyệt vời của toán tử logic.

## 2. Prerequisite

- Đã đọc `13-Data-Types.md` (Hiểu về biến và các kiểu dữ liệu cơ bản).

## 3. Overview

Trong thế giới lập trình, toán tử được chia thành nhiều nhóm:
1. **Toán tử số học (Arithmetic):** Xử lý toán học cơ bản (`+`, `-`, `*`, `/`, `%`).
2. **Toán tử gán (Assignment):** Đưa giá trị vào biến (`=`, `+=`, `-=`).
3. **Toán tử quan hệ (Relational):** So sánh giá trị, luôn trả về `true` hoặc `false` (`==`, `!=`, `>`, `<`).
4. **Toán tử logic (Logical):** Kết hợp các mệnh đề đúng/sai (`&&`, `||`, `!`).
5. **Toán tử đơn nguyên (Unary):** Tăng/giảm giá trị của chính nó (`++`, `--`).
6. **Toán tử thao tác bit (Bitwise):** Làm việc trực tiếp ở cấp độ nhị phân (`&`, `|`, `<<`, `>>`).
7. **Toán tử ba ngôi (Ternary):** Viết tắt của lệnh if-else (`? :`).

## 4. Core Concept

Bảng tóm tắt các Toán tử hay dùng:

| Loại Toán tử | Ký hiệu | Cú pháp mẫu | Mô tả |
| :--- | :--- | :--- | :--- |
| **Số học** | `+`, `-`, `*`, `/`, `%` | `a % 2` | `%` là chia lấy phần dư. Rất hay dùng để kiểm tra chẵn/lẻ. |
| **Gán** | `=`, `+=`, `-=`, `*=`, `/=` | `a += 5` | Tương đương với `a = a + 5`. Viết ngắn gọn hơn. |
| **So sánh** | `==`, `!=`, `>`, `<`, `>=`, `<=` | `a == b` | Cực kỳ cẩn thận: Khác biệt giữa 1 dấu bằng (Gán) và 2 dấu bằng (So sánh). |
| **Logic** | `&&`, <code>\|\|</code>, `!` | `(a > 5) && (b < 10)` | `&&` là VÀ (cả hai phải đúng). <code>\|\|</code> là HOẶC (một trong hai đúng là đủ). `!` là Phủ định. |
| **Đơn nguyên** | `++`, `--` | `a++` hoặc `++a` | Tăng biến lên 1 đơn vị. |
| **Ba ngôi** | `? :` | `(a > b) ? a : b` | Trả về `a` nếu điều kiện Đúng, trả về `b` nếu Sai. |

## 5. Internal Mechanism

**Cơ chế Ngắt mạch (Short-circuiting) của && và ||:**
Đây là tính năng cực kỳ thông minh của Java để tiết kiệm hiệu năng và tránh lỗi ứng dụng.
- **Đối với `&&` (AND):**
  Trong biểu thức `A && B`, nếu Java kiểm tra thấy mệnh đề **A là FALSE**, nó biết chắc chắn kết quả toàn bộ biểu thức sẽ là `false`. Do đó, nó **NGẮT MẠCH (Bỏ qua hoàn toàn việc kiểm tra mệnh đề B)**.
- **Đối với `||` (OR):**
  Trong biểu thức `A || B`, nếu Java kiểm tra thấy mệnh đề **A là TRUE**, nó biết chắc chắn toàn bộ kết quả là `true`. Nó cũng **NGẮT MẠCH (Không thèm chạy đoạn code ở mệnh đề B)**.

*Tại sao nó quan trọng?*
Nó giúp bảo vệ chương trình khỏi lỗi `NullPointerException`.
Ví dụ: `if (user != null && user.getAge() > 18)`
Nếu `user` là `null`, vế đầu trả về `false`. Ngay lập tức Java ngắt mạch, không chạy vế sau. Nhờ vậy, lỗi sập chương trình do gọi `getAge()` trên một object rỗng (null) bị ngăn chặn.

## 6. Example

**So sánh sự khác biệt kinh điển giữa tiền tố (`++a`) và hậu tố (`a++`):**

```java
public class OperatorDemo {
    public static void main(String[] args) {
        int x = 5;
        
        // Hậu tố (a++): DÙNG TRƯỚC, TĂNG SAU
        // y sẽ được gán giá trị 5 trước, sau đó x mới tăng lên 6.
        int y = x++; 
        System.out.println("x = " + x + ", y = " + y); // x=6, y=5
        
        int a = 5;
        // Tiền tố (++a): TĂNG TRƯỚC, DÙNG SAU
        // a tăng lên 6 trước, sau đó mới gán vào b.
        int b = ++a;
        System.out.println("a = " + a + ", b = " + b); // a=6, b=6

        // Toán tử ba ngôi (Ternary)
        int age = 20;
        String status = (age >= 18) ? "Người lớn" : "Trẻ em";
        System.out.println("Trạng thái: " + status);
    }
}
```

## 7. Common Mistakes

- **So sánh Object bằng `==`:**
  Nhiều lập trình viên mới dùng `String s1 = "Hi"; String s2 = new String("Hi"); if (s1 == s2)`. 
  Lỗi nặng! Toán tử `==` dùng để kiểm tra **Địa chỉ bộ nhớ trên Stack** (xem 2 cái điều khiển có đang trỏ cùng vào 1 cái Tivi không), chứ nó KHÔNG KIỂM TRA giá trị bên trong cái Tivi (nội dung chuỗi). 
  Để so sánh giá trị nội dung của String hoặc bất kỳ Object nào, BẮT BUỘC phải dùng phương thức `.equals()` (ví dụ `s1.equals(s2)`). (Chi tiết sẽ được phân tích sâu ở bài Object).
- **Nhầm lẫn giữa `&` và `&&`:**
  `&` là toán tử thao tác trực tiếp trên Bit nhị phân (Bitwise AND), nó KHÔNG CÓ cơ chế ngắt mạch. Trong khi `&&` là toán tử logic có ngắt mạch. Đừng dùng sai ký hiệu trong lệnh `if`.

## 8. Edge Cases

- **Phép chia cho Không (0):**
  - Chia số nguyên: `int a = 5 / 0;` -> Báo lỗi `ArithmeticException` lúc Runtime, làm sập chương trình.
  - Chia số thực: `double b = 5.0 / 0.0;` -> Không báo lỗi! Nó trả về một giá trị đặc biệt là `Infinity` (Vô cực).

## 9. Performance Consideration

- Phép dịch bit (`<<`, `>>`) và các phép thao tác bit (`&`, `|`, `^`) là những phép toán được CPU xử lý với tốc độ chớp nhoáng (nhanh hơn hàng chục lần so với nhân chia thông thường).
  Ví dụ: Bạn muốn nhân một số cho 2. Viết `a * 2` sẽ chậm hơn một chút so với viết `a << 1` (Dịch tất cả các bit sang trái 1 cột, tương đương nhân 2). Do đó, trong các lõi thư viện cực kỳ cần hiệu năng (như mã hóa, thuật toán game), người ta rất ưu tiên dùng toán tử bit.

## 10. Best Practices

- **Sử dụng ngoặc đơn để làm rõ ý đồ:**
  Trình biên dịch có quy tắc Ưu tiên toán tử (Nhân chia trước, cộng trừ sau). Tuy nhiên, khi biểu thức hơi phức tạp, bạn đừng bắt đồng nghiệp phải đau đầu nhớ luật ưu tiên. Hãy bọc ngoặc đơn `()`. 
  *Kém:* `if (a + b * c > d && e == f)`
  *Tốt:* `if ( ((a + (b * c)) > d) && (e == f) )`
- **Hạn chế Toán tử 3 ngôi (Ternary) lồng nhau:**
  Viết `a ? b : (c ? d : e)` khiến người đọc nổ não. Hãy tách nó ra thành lệnh `if-else` truyền thống để code dễ bảo trì hơn.

## 11. Interview Questions

1. **Cơ chế Short-circuiting của toán tử `&&` hoạt động ra sao và ích lợi của nó?**
   *Gợi ý:* Ngắt mạch khi vế đầu là false, không chạy vế sau. Ích lợi lớn nhất là để kiểm tra `null` ở vế đầu, bảo vệ lệnh gọi hàm ở vế sau tránh khỏi `NullPointerException`.
2. **Tại sao phép tính `5.0 / 0` không gây lỗi văng chương trình (Exception) mà `5 / 0` lại bị?**
   *Gợi ý:* Tiêu chuẩn IEEE 754 cho phép toán dấu phẩy động (float/double) có định nghĩa các hằng số đặc biệt như `Infinity` (vô cực) và `NaN` (Not a Number) để biểu diễn các phép tính không hợp lệ. Còn số nguyên (int) thì không có hằng số này.
3. **Phân biệt `i++` và `++i`.**
   *Gợi ý:* `i++` lấy giá trị cũ để xài trước rồi mới tăng lên. `++i` tăng lên trước rồi lấy giá trị mới ra xài.

## 12. Exercises

1. Khai báo biến `int a = 10;`. In ra màn hình giá trị của `a++`. Nhận xét kết quả. Sau đó in ra lại biến `a`.
2. Viết đoạn code kiểm tra một năm `year` có phải là Năm nhuận hay không bằng toán tử `%` và `&&`.
   (Điều kiện năm nhuận: Chia hết cho 4 VÀ không chia hết cho 100, HOẶC chia hết cho 400).

## 13. References

- [Oracle Tutorials - Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)
