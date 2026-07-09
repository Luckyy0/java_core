# 42 - Lớp Nội bộ (Inner Classes)

## 1. Purpose

Giả sử bạn thiết kế một lớp `BệnhViện` (Hospital), và một lớp `KhoaKhámBệnh` (Department). Rõ ràng Khoa Khám Bệnh không thể tồn tại độc lập lơ lửng ngoài đường được, nó BẮT BUỘC phải nằm bên trong một Bệnh Viện cụ thể.
Để biểu diễn mối quan hệ "Sinh ra để thuộc về nhau" này, Java giới thiệu **Inner Class (Lớp nội bộ)**. Đây là một Class được viết chui vào bên trong một Class khác, không có từ khóa `static`. Tính năng này mang lại cho Inner Class một **Đặc quyền tối thượng**: Nó có thể nhìn xuyên thấu và sử dụng mọi dữ liệu riêng tư (`private`) của lớp bọc ngoài nó.

## 2. Prerequisite

- Đã đọc `33-Objects.md` (Cách dùng từ khóa `new`).
- Đã đọc `41-Nested-Classes.md` (Bức tranh tổng quan về các lớp lồng nhau).

## 3. Overview

**Inner Class (Lớp bên trong không tĩnh)** là một thành viên của Lớp bên ngoài (Outer Class), giống hệt như một biến hay một hàm.
Đặc điểm sống còn của nó: **Một Object của Inner Class KHÔNG THỂ tồn tại nếu không có một Object của Outer Class sinh ra nó.**
Ví dụ: Bạn không thể tạo ra một cái "Động cơ" (Engine) nếu chưa có một "Chiếc xe" (Car) để gắn nó vào. 

## 4. Core Concept

**Đặc quyền Vô cực:**
Inner Class có quyền truy cập trực tiếp vào TẤT CẢ các thành phần của Outer Class (kể cả những biến được đánh dấu là `private` kín đáo nhất).

**Cú pháp Khởi tạo dị biệt:**
Vì Inner Class gắn chặt với Object bên ngoài, bạn không thể dùng lệnh `new Inner()` bình thường. Bạn phải mượn tay Object ngoài để khởi tạo nó:
`OuterClass.InnerClass innerObj = outerObject.new InnerClass();`

## 5. Internal Mechanism

**Phép thuật gì giúp Inner Class thấy được biến private của Outer Class?**
Khi bạn viết code gộp 2 lớp vào nhau, lúc Compile (Biên dịch), JVM sẽ tách chúng ra thành 2 file Bytecode riêng biệt: `Outer.class` và `Outer$Inner.class`.
Nhưng JVM đã bí mật gài một con bọ (hidden reference) vào file `Outer$Inner.class`. Cụ thể, trình biên dịch tự động thêm một biến tham chiếu ẩn tên là `this$0` vào Inner Class. Biến này luôn luôn trỏ ngược ra Object của Outer Class đã sinh ra nó. Nhờ sợi dây liên kết ngầm này, Inner Class có thể lấy được bất kỳ dữ liệu nào của Lớp ngoài.

## 6. Example

**Ví dụ: Tài khoản Ngân hàng và Lịch sử Giao dịch**

```java
// Lớp ngoài: Tài khoản Ngân hàng
public class BankAccount {
    private String ownerName;
    private double balance; // Biến private!

    public BankAccount(String ownerName, double balance) {
        this.ownerName = ownerName;
        this.balance = balance;
    }

    // Lớp bên trong: Giao dịch
    // Một Giao dịch chỉ có ý nghĩa khi nó nằm trong một Tài khoản cụ thể.
    public class Transaction {
        private String type;
        private double amount;

        public Transaction(String type, double amount) {
            this.type = type;
            this.amount = amount;
        }

        public void printReceipt() {
            // INNER CLASS XÀI TRỰC TIẾP BIẾN PRIVATE 'ownerName' VÀ 'balance' CỦA LỚP NGOÀI!
            System.out.println("Chủ TK: " + ownerName);
            System.out.println("Giao dịch: " + type + " " + amount);
            System.out.println("Số dư hiện tại: " + balance);
        }
    }
}

// Hàm chạy
public class InnerClassDemo {
    public static void main(String[] args) {
        // 1. Phải tạo Lớp ngoài (Tài khoản) trước
        BankAccount myAccount = new BankAccount("Alice", 5000);

        // 2. Cú pháp dị biệt: Dùng object 'myAccount' gọi chữ 'new' để tạo Giao dịch
        BankAccount.Transaction t1 = myAccount.new Transaction("Nạp tiền", 1000);
        
        t1.printReceipt();
    }
}
```

## 7. Common Mistakes

- **Lỗi gọi trực tiếp chữ `new` từ hàm `main` tĩnh:**
  Nếu trong hàm `main`, bạn viết `Transaction t = new Transaction()`, Java sẽ báo lỗi đỏ chót: *"An enclosing instance that contains Transaction is required"*.
  Vì hàm `main` là hàm `static` (không thuộc về ai cả), nó không có Object Tài khoản nào trong tay để truyền sự sống cho Object Giao dịch. Bạn BẮT BUỘC phải tạo Object ngoài trước, rồi gọi `outerObj.new Inner()`.

## 8. Edge Cases

**Đụng độ tên biến (Shadowing):**
Chuyện gì xảy ra nếu Lớp ngoài có biến `int x = 10`, và Lớp trong cũng khai báo `int x = 20`? 
Khi đó ở Lớp trong, nếu bạn in chữ `x`, nó sẽ lấy số 20 (Biến gần nhất thắng). 
Nếu bạn muốn lấy số 10 của Lớp ngoài từ bên trong Lớp trong, bạn phải dùng cú pháp đặc biệt: **`OuterClass.this.x`**.

```java
class Outer {
    int x = 10;
    class Inner {
        int x = 20;
        void print() {
            System.out.println("x của Inner: " + this.x); // 20
            System.out.println("x của Outer: " + Outer.this.x); // 10
        }
    }
}
```

## 9. Performance Consideration

**Bóng ma Rò rỉ bộ nhớ (Memory Leak) - RẤT NGUY HIỂM!**
Như đã nói ở phần Cơ chế, Inner Class luôn chứa một con trỏ (`this$0`) bám chặt lấy Outer Class. 
Giả sử Lớp ngoài là cái `MyActivity` (Một màn hình của ứng dụng Android) có kích thước khổng lồ 50MB trên RAM. Lớp trong là một luồng chạy ngầm tải ảnh.
Nếu bạn tắt màn hình (đáng lẽ 50MB kia phải bị dọn dẹp), NHƯNG luồng tải ảnh (Inner Class) vẫn đang chạy, nó sẽ giữ chặt con trỏ trỏ về màn hình cũ. Hậu quả: Garbage Collector (Kẻ dọn rác) không dám dọn màn hình cũ vì nghĩ nó vẫn đang được xài. Ứng dụng của bạn bị **Rò rỉ 50MB RAM**. Làm vài lần như vậy, điện thoại sẽ đơ và Crash.

## 10. Best Practices

- **Quy tắc Vàng của IntelliJ IDEA:** 
  Nếu bạn tạo một Inner Class, nhưng trong suốt quá trình code, Lớp bên trong đó **KHÔNG HỀ ĐỤNG CHẠM GÌ** đến các biến hay hàm của Lớp bên ngoài, thì HÃY NGAY LẬP TỨC gắn chữ `static` vào cho nó (biến nó thành Static Nested Class - Bài 41). 
  Việc gắn chữ `static` sẽ cắt đứt cái "sợi dây tham chiếu ngầm", giải phóng nó khỏi sự phụ thuộc vào Object Lớp ngoài, giúp ứng dụng không bao giờ bị Rò rỉ bộ nhớ (Memory Leak).

## 11. Interview Questions

1. **Làm thế nào để tạo một Object của Inner (non-static) Class từ bên ngoài?**
   *Gợi ý:* Bắt buộc phải có một instance của Outer Class trước. Cú pháp: `Outer.Inner obj = outerInstance.new Inner();`
2. **Inner Class có thể truy cập được các thành viên (member) có mức bảo vệ `private` của Outer Class không? Tại sao?**
   *Gợi ý:* CÓ. Vì ở cấp độ bytecode, trình biên dịch tự động truyền một tham chiếu ẩn (thường gọi là `Outer.this`) vào bên trong Inner Class, giúp nó nhìn thấy toàn bộ Lớp ngoài.
3. **Tại sao việc sử dụng Inner Class lại có nguy cơ gây Memory Leak (Đặc biệt trong Android)?**
   *Gợi ý:* Vì sợi dây liên kết ngầm (implicit reference) giữ chặt Outer Object. Nếu Inner Object có vòng đời (lifecycle) dài hơn Outer Object, nó sẽ ngăn không cho Garbage Collector thu hồi Outer Object.

## 12. Exercises

1. Viết Class `Library` có thuộc tính `private String libraryName = "City Library"`.
2. Bên trong nó, viết class `Book` có hàm `printLocation()` in ra: "Sách này nằm ở " + libraryName.
3. Ra hàm `main` ở class khác, làm các thủ tục cần thiết để in được dòng chữ đó ra màn hình.

## 13. References

- [Oracle Tutorials - Nested Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/nested.html)
- [Baeldung - Java Nested Classes](https://www.baeldung.com/java-nested-classes)
