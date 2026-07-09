# 02 - Khởi tạo đối tượng (Constructor)

## 1. Purpose

Chương này giải thích cơ chế **Constructor (Hàm tạo/Hàm khởi tạo)** trong Java. 
Mục tiêu cốt lõi của Constructor không phải là để cấp phát bộ nhớ (việc đó do từ khóa `new` làm), mà là để **đảm bảo đối tượng luôn được sinh ra với một trạng thái (state) hợp lệ**. 
Trong môi trường Enterprise, kiểm soát chặt chẽ quá trình khởi tạo đối tượng là bước phòng thủ đầu tiên chống lại các lỗi hệ thống (như NullPointerException hay dữ liệu rác).

## 2. Prerequisite

- Đã đọc chương `01-Class-and-Object`.
- Hiểu cách dùng từ khóa `new` để tạo Object trên Heap.

## 3. Overview

Khi bạn gọi `new User();`, dấu ngoặc đơn `()` ở cuối chính là lời gọi đến Constructor.
Constructor là một khối mã đặc biệt:
- Có tên **trùng khớp chính xác** với tên Class.
- **Không có kiểu trả về** (Kể cả `void`).

Công việc của nó là dọn dẹp, thiết lập các giá trị ban đầu cho các thuộc tính (fields) ngay sau khi bộ nhớ Heap được cấp phát, trước khi đối tượng được giao lại cho biến tham chiếu trên Stack.

## 4. Core Concept

### 4.1. Default Constructor (Constructor mặc định)
Nếu bạn viết một Class mà KHÔNG có bất kỳ Constructor nào, trình biên dịch (javac) sẽ tự động chèn một Constructor trống (không tham số) vào file `.class`.
```java
public class User {
    // Không viết gì cả, trình biên dịch tự thêm:
    // public User() { super(); }
}
```

### 4.2. Parameterized Constructor (Constructor có tham số)
Khi đối tượng của bạn bắt buộc phải có dữ liệu để tồn tại, hãy dùng Constructor có tham số.
```java
public class User {
    String username;
    
    // Nếu đã viết Constructor này, Java KHÔNG tự sinh Default Constructor nữa.
    public User(String name) {
        username = name;
    }
}
```

### 4.3. Từ khóa `this`
`this` là một tham chiếu (reference) trỏ tới **chính đối tượng hiện tại đang thực thi code**. Nó thường được dùng để giải quyết sự nhập nhằng (Shadowing) khi tên tham số truyền vào trùng với tên thuộc tính của Class.
```java
public User(String username) {
    this.username = username; // this.username là thuộc tính của class, username kia là tham số
}
```

### 4.4. Constructor Overloading (Nạp chồng Constructor)
Bạn có thể có nhiều Constructor trong cùng một Class, miễn là danh sách tham số (số lượng, kiểu dữ liệu) của chúng phải khác nhau.
```java
public User() { ... }
public User(String username) { ... }
public User(String username, int age) { ... }
```

## 5. Internal Mechanism

Chuyện gì xảy ra sâu bên trong JVM khi lệnh `new User("Alice")` được chạy?

1. **Allocation (Cấp phát):** JVM tìm vùng nhớ trống trên Heap và cấp phát bộ nhớ cho đối tượng `User`.
2. **Zeroing (Làm sạch):** Mọi thuộc tính của đối tượng lập tức bị gán giá trị 0 (với số), `false` (với boolean) hoặc `null` (với object).
3. **Init blocks (Khối khởi tạo tĩnh/động):** Các khối `{...}` khai báo trực tiếp trong class sẽ được chạy.
4. **Constructor Execution:** Cuối cùng, Constructor `User(String)` của bạn mới được gọi để đè giá trị thực sự (vd "Alice") lên dữ liệu.

*Lưu ý:* Constructor không tạo ra đối tượng. Nó chỉ *định hình* (initialize) đối tượng đã được tạo.

## 6. Example

Giả sử bạn thiết kế một class `BankAccount`. Bạn không muốn ai đó tạo ra một tài khoản mà không có số tài khoản. 

```java
public class BankAccount {
    private String accountNumber;
    private double balance;

    // Bắt buộc phải có Account Number khi tạo mới
    public BankAccount(String accountNumber) {
        if (accountNumber == null || accountNumber.isEmpty()) {
            throw new IllegalArgumentException("Số tài khoản không được để trống!");
        }
        this.accountNumber = accountNumber;
        this.balance = 0.0; // Khởi tạo số dư an toàn
    }

    // Overloading: Dành cho khách VIP, tạo tài khoản và nạp sẵn tiền
    public BankAccount(String accountNumber, double initialDeposit) {
        this(accountNumber); // Gọi lại Constructor bên trên bằng this() để tái sử dụng logic kiểm tra
        this.balance = initialDeposit;
    }
}
```

## 7. Common Mistakes

- **Vô tình biến Constructor thành Method:**
  ```java
  public void User() { ... } // Có chữ void! Đây KHÔNG PHẢI là Constructor nữa.
  ```
  Lúc này `new User()` sẽ gọi Default constructor do Java tự sinh, còn hàm `void User()` trở thành một hàm bình thường, không bao giờ tự động chạy.
- **Tưởng Default Constructor luôn tồn tại:**
  Nếu bạn đã viết `public User(String name)`, thì lệnh `new User();` sẽ báo lỗi biên dịch, vì Default Constructor đã biến mất. Bạn phải tự viết tay lại `public User() {}` nếu muốn dùng.

## 8. Edge Cases

- **Cú pháp `this()` (Constructor chaining):**
  Bạn có thể dùng `this(...)` để gọi một Constructor khác trong cùng class (để tránh lặp code). **Tuy nhiên, lệnh `this()` bắt buộc phải là dòng code ĐẦU TIÊN trong Constructor.**
- **Private Constructor:**
  Thường thì Constructor mang từ khóa `public`. Nhưng nếu bạn đặt nó là `private`, không ai từ bên ngoài class có thể dùng chữ `new` để tạo đối tượng này được. Kỹ thuật này được dùng phổ biến trong:
  - **Singleton Pattern:** Đảm bảo toàn bộ ứng dụng chỉ có đúng 1 Object tồn tại (vd `DatabaseConnection`).
  - **Utility Class:** Chứa toàn các hàm `static` (vd class `Math` của Java), không cho phép tạo Object vô nghĩa.

## 9. Performance Consideration

- **Không đưa xử lý nặng vào Constructor:**
  Quá trình khởi tạo đối tượng (Object Instantiation) cần diễn ra siêu tốc. Nếu bạn bỏ các logic nặng nề như gọi Database, đọc file (I/O), hay gọi API qua mạng vào trong Constructor, ứng dụng của bạn sẽ bị "treo" mỗi khi gọi từ khóa `new`. 
  Hơn nữa, nếu logic nặng sinh lỗi (Exception), Object đang được tạo dở dang sẽ bị hủy bỏ, để lại trạng thái rác. 
  *Lời khuyên:* Hãy để Constructor cực kỳ nhẹ nhàng (chỉ gán biến). Đẩy logic nặng sang một hàm khác (vd `init()`) hoặc dùng **Factory Pattern**.

## 10. Best Practices

- **Nguyên lý Fail-Fast:** Constructor là nơi hoàn hảo để kiểm tra tính hợp lệ của dữ liệu (Validation). Nếu ai đó truyền số tuổi âm (`age < 0`) vào `new User(age)`, hãy ném ra `IllegalArgumentException` NGAY LẬP TỨC. Đừng để một Object mang dữ liệu "bẩn" tồn tại trong hệ thống.
- **Dùng Builder Pattern thay cho Constructor quá nhiều tham số:**
  Nếu class của bạn có Constructor với 5, 10 tham số (Telescoping Constructor), người đọc code sẽ loạn trí không biết tham số thứ 3 là ngày sinh hay mã bưu điện. Trong Enterprise, hãy dùng **Builder Pattern** (thường thông qua Annotation `@Builder` của Lombok) để khởi tạo đối tượng rõ ràng hơn.

## 11. Interview Questions

1. **Sự khác biệt giữa `this` và `this()` là gì?**
   *Gợi ý:* `this` là một biến tham chiếu trỏ tới đối tượng hiện tại. `this()` là lời gọi đến một Constructor khác trong cùng class (Constructor chaining).
2. **Constructor có tính kế thừa (Inheritance) không? Có Override được không?**
   *Gợi ý:* Không. Constructor không thuộc về thành viên kế thừa. Bạn không thể Override constructor của class cha (nhưng bạn phải gọi nó bằng `super()`).
3. **Chuyện gì xảy ra nếu tôi đặt kiểu trả về là `int` cho một hàm có tên trùng với tên Class?**
   *Gợi ý:* Trình biên dịch không báo lỗi, nhưng nó sẽ coi đó là một phương thức bình thường (Method) chứ không phải Constructor.

## 12. Exercises

**Bài tập thiết kế (Design):**
1. Viết một class `Product` (Sản phẩm) gồm các thuộc tính: `id` (int), `name` (String), `price` (double).
2. Khai báo 2 Constructor:
   - Constructor 1: Nhận vào `id`, `name`, `price`. Kiểm tra nếu `price < 0` thì ném lỗi.
   - Constructor 2: Nhận vào `id` và `name`. Sử dụng `this(...)` để gọi Constructor 1 và mặc định `price = 0.0`.
3. Khai báo một Private Constructor mặc định `private Product()` để xem IDE báo lỗi gì khi cố tình gọi `new Product()` từ hàm `main`.

## 13. References

- [JLS - Chapter 8.8: Constructor Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.8)
- [Effective Java - Item 1: Consider static factory methods instead of constructors](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/)
- [Effective Java - Item 2: Consider a builder when faced with many constructor parameters](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/)
