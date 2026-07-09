# 43 - Lớp Ẩn danh (Anonymous Classes)

## 1. Purpose

Có những lúc bạn cần tạo một Lớp (Class) implements một Interface, nhưng bạn chỉ định sử dụng lớp đó **đúng duy nhất một lần** trong toàn bộ vòng đời ứng dụng. Việc tạo hẳn một file `class .java` riêng biệt rồi đặt tên cho nó là quá cồng kềnh và làm "rác" thư mục dự án.
**Lớp Ẩn danh (Anonymous Class)** ra đời để giải quyết vấn đề này. Nó cho phép bạn Khai báo (Declare) và Khởi tạo (Instantiate) một Class **cùng một lúc** ngay tại chỗ, không thèm đặt tên cho nó. Code xong, dùng xong là vứt.

## 2. Prerequisite

- Đã đọc `39-Interfaces.md` (Hiểu cách triển khai hàm của Interface).
- Đã đọc `42-Inner-Classes.md` (Bản chất Lớp ẩn danh là một dạng đặc biệt của Lớp nội bộ).

## 3. Overview

**Hai đặc điểm nhận dạng của Lớp Ẩn danh:**
1. **Không có tên:** Bạn sẽ không bao giờ thấy từ khóa `class TenGiDo` xuất hiện.
2. **Khai báo + Khởi tạo gộp làm 1:** Bạn dùng từ khóa `new` đi kèm trực tiếp với tên của cái Interface (hoặc Lớp cha) mà bạn muốn kế thừa, rồi mở ngoặc nhọn `{}` để viết code ghi đè hàm luôn.

*Ứng dụng phổ biến nhất:* Lập trình giao diện (Bắt sự kiện khi người dùng bấm Nút - Button Clicks) hoặc Lập trình đa luồng (Tạo Thread).

## 4. Core Concept

**Cú pháp tổng quát:**
```java
InterfaceName objectName = new InterfaceName() {
    // Viết code (Override) các hàm của Interface tại đây
}; // LUÔN PHẢI CÓ DẤU CHẤM PHẨY KẾT THÚC
```

*(Lưu ý: Mặc dù bạn gõ `new InterfaceName()`, nhưng bản chất không phải là khởi tạo Interface - vì Interface không thể khởi tạo. Bản chất là Java đang âm thầm tạo ra một Lớp Vô Danh implements Interface đó, và khởi tạo Lớp vô danh đó).*

## 5. Internal Mechanism

**Lớp vô danh thì biên dịch ra file gì?**
Vì mọi Class trong Java đều phải biến thành một file `.class`, Trình biên dịch sẽ làm gì khi Lớp Ẩn danh không có tên?
Nó sẽ lấy tên của Lớp Bọc Ngoài (Outer Class) cộng với một **con số thứ tự**.
Ví dụ, nếu bạn viết 2 lớp ẩn danh bên trong `Main.java`, Trình biên dịch sẽ sinh ra 2 file:
- `Main$1.class`
- `Main$2.class`

## 6. Example

**Ví dụ: Tạo Lời chào tạm thời**

```java
// 1. Một Interface bình thường
interface Greeting {
    void sayHello();
}

public class AnonymousDemo {
    public static void main(String[] args) {
        
        // 2. TẠO LỚP ẨN DANH IMPLEMENTS GREETING
        Greeting frenchGreeting = new Greeting() {
            @Override
            public void sayHello() {
                System.out.println("Bonjour!");
            }
        }; 
        // Phải có dấu chấm phẩy ở trên vì nó kết thúc câu lệnh gán biến frenchGreeting

        // 3. Sử dụng
        frenchGreeting.sayHello();
        
        // Bạn có thể tạo ngay 1 lớp ẩn danh khác
        Greeting japanGreeting = new Greeting() {
            @Override
            public void sayHello() {
                System.out.println("Konnichiwa!");
            }
        };
        japanGreeting.sayHello();
    }
}
```

## 7. Common Mistakes

- **Sai lầm cố gắng viết Constructor:**
  Bởi vì Lớp ẩn danh không có tên, mà quy tắc sinh tử của Constructor (Hàm khởi tạo) là TÊN PHẢI TRÙNG VỚI TÊN CLASS. 
  Hệ quả tất yếu: **Lớp ẩn danh KHÔNG THỂ có Constructor**. Nếu bạn muốn chạy một đoạn code khởi tạo ngay khi Lớp ẩn danh ra đời, bạn phải dùng "Khối khởi tạo vô danh" (Instance Initializer Block - cặp dấu `{}` nằm lẻ loi trong Class).
- **Quên dấu chấm phẩy ở cuối:** Vì cú pháp của nó nhìn rất giống một cái Hàm có ngoặc nhọn `{ ... }`, lập trình viên hay quên dấu `;` ở cuối, dẫn đến báo lỗi cú pháp.

## 8. Edge Cases

**Lỗi biến Effectively Final:**
Giống như mọi loại Lớp lồng nhau khác, nếu Lớp ẩn danh muốn sử dụng một biến cục bộ nằm ngoài hàm `main` (ví dụ `int count = 10;`), thì biến đó bị ép vào trạng thái **"Effectively Final"** (Nghĩa là dù không ghi chữ `final`, nhưng bạn KHÔNG ĐƯỢC PHÉP thay đổi giá trị của nó nữa).
Nếu bạn cố tình viết `count++` ở ngoài, hoặc bên trong Lớp ẩn danh, Java sẽ chửi: *"Variable 'count' is accessed from within inner class, needs to be final or effectively final"*. Lý do là để bảo vệ tính nhất quán của dữ liệu (Thread-safety).

## 9. Performance Consideration

(Tương tự như Inner Class).
Lớp ẩn danh chứa một tham chiếu ngầm trỏ ra Lớp bọc ngoài nó. Nếu bạn tạo Lớp ẩn danh và lưu trữ nó lâu dài (Ví dụ: Đăng ký một Listener sự kiện), nó sẽ bám lấy Lớp ngoài, ngăn Garbage Collector dọn dẹp, gây **Memory Leak**. Đặc biệt trong Android, rò rỉ bộ nhớ từ Anonymous Class là căn bệnh kinh niên.

## 10. Best Practices

- **Sự thay thế vĩ đại của Lambda Expressions:**
  Kể từ Java 8, nếu Lớp ẩn danh của bạn đang implement một Interface chỉ có ĐÚNG 1 HÀM DUY NHẤT (Functional Interface), thì **BẠN KHÔNG NÊN DÙNG Anonymous Class**. Nó quá dài dòng (Boilerplate code). HÃY DÙNG Lambda Expressions (Sẽ học ở Bài 78).
  Ví dụ trên có thể viết lại gọn gàng thành:
  `Greeting frenchGreeting = () -> System.out.println("Bonjour!");` (Tuyệt đẹp và không tốn 1 file .class nào!).
- **Khi nào thì VẪN PHẢI DÙNG Anonymous Class?** Khi bạn cần kế thừa một Interface có TỪ 2 HÀM TRỞ LÊN, hoặc bạn cần kế thừa một Abstract Class (Lambda không hỗ trợ Abstract Class).

## 11. Interview Questions

1. **Một Anonymous Class có thể implements nhiều Interface cùng lúc được không?**
   *Gợi ý:* KHÔNG. Nó chỉ có thể implements ĐÚNG 1 Interface, hoặc extends ĐÚNG 1 Class. Cú pháp `new InterfaceName()` không cho phép bạn viết thêm Interface thứ 2.
2. **Anonymous Class có Constructor không? Tại sao?**
   *Gợi ý:* Không. Constructor phải có tên giống tên Class. Nhưng Anonymous Class là lớp Vô danh (Không có tên), nên việc định nghĩa Constructor là bất khả thi về mặt cú pháp.
3. **Tại sao Java lại sinh ra Lambda Expressions khi đã có Anonymous Class?**
   *Gợi ý:* Lambda sinh ra để rút gọn sự cồng kềnh (verbosity) của Anonymous Class khi làm việc với Functional Interfaces (những Interface chỉ có 1 hàm abstract), đồng thời cải thiện hiệu năng (không sinh ra file .class phụ).

## 12. Exercises

1. Viết một Interface `Clickable` có hàm `void onClick(String buttonName);`.
2. Trong hàm `main`, tạo một Lớp ẩn danh cài đặt Interface này.
3. Gọi hàm `onClick("Nút Đăng Ký")`.
4. (Nếu bạn đã biết trước về Lambda), thử tự làm bài này bằng Lambda xem nó ngắn gọn đến mức nào.

## 13. References

- [Oracle Tutorials - Anonymous Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html)
- [Baeldung - Java Anonymous Classes](https://www.baeldung.com/java-anonymous-classes)
