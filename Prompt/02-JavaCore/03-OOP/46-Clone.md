# 46 - Sao chép Đối tượng (Cloning)

## 1. Purpose

Trong bài 33 (Objects), chúng ta đã biết rằng lệnh `Person p2 = p1;` KHÔNG HỀ tạo ra một người mới, mà chỉ tạo ra một cái tên thứ 2 (biến tham chiếu) cùng trỏ vào một Object gốc. Nếu bạn đổi tên `p2.setName("Bob")`, thì `p1` cũng lập tức biến thành Bob.
Vậy làm thế nào để tạo ra một bản sao y hệt bản chính, nhưng độc lập hoàn toàn để tha hồ chỉnh sửa mà không ảnh hưởng người kia? Đó là lúc bạn cần khái niệm **Cloning (Sao chép)**.
Bài này giải thích cách Java sao chép đối tượng và phân biệt hai kỹ thuật quan trọng nhất: **Shallow Copy (Sao chép nông)** và **Deep Copy (Sao chép sâu)**.

## 2. Prerequisite

- Đã đọc `33-Objects.md` (Hiểu về Tham chiếu bộ nhớ).
- Đã đọc `44-Object-Class.md` (Biết hàm `clone()` xuất phát từ lớp Object).

## 3. Overview

Để sao chép một đối tượng bằng cơ chế nội tại của Java, bạn phải làm 2 việc kỳ quặc:
1. Gắn nhãn giao diện `Cloneable` cho Class của bạn (Đây là một Marker Interface - giao diện rỗng không có hàm gì bên trong, chỉ mang tính chất đánh dấu).
2. Ghi đè (Override) phương thức `clone()` của lớp cha `Object`.

Tuy nhiên, hàm `clone()` mặc định của Java tiềm ẩn một CẠM BẪY khổng lồ mang tên **Shallow Copy**.

## 4. Core Concept

**Sự khác biệt giữa Shallow và Deep Copy:**

1. **Shallow Copy (Sao chép nông):**
   Nó copy lớp vỏ ngoài cùng. Với các biến nguyên thủy (`int`, `double`), nó copy giá trị sang hộp mới rất tốt. NHƯNG với các biến tham chiếu (Ví dụ một Object chứa 1 cái List hoặc 1 Object con bên trong), nó CHỈ COPY ĐỊA CHỈ TRỎ của cái List đó.
   => Hậu quả: Bạn có 2 Object lớp ngoài riêng biệt, nhưng chúng lại "Dùng chung" chung một cái List bên trong! Thêm phần tử vào List của bản sao, List của bản gốc cũng bị to ra.

2. **Deep Copy (Sao chép sâu):**
   Nó copy lớp vỏ, sau đó đi sâu vào tận cùng bên trong, lôi cái List ra, vứt cái List cũ đi, tạo một cái List mới tinh (new List), rồi copy từng phần tử thả vào. Bản gốc và bản sao tách biệt nhau 100% từ ngoài vào trong.

## 5. Internal Mechanism

Khi bạn gọi hàm `super.clone()` (Hàm gốc của lớp `Object`), JVM sử dụng cơ chế cấp thấp bằng ngôn ngữ C++ để quét (copy từng bit) từ khối vùng nhớ này sang khối vùng nhớ khác mà **Không hề gọi Hàm khởi tạo (Constructor)** của lớp đó. Cơ chế này cực kỳ nhanh, nhưng nó luôn mặc định thực thi **Shallow Copy**. Nếu muốn Deep copy, lập trình viên phải tự viết code thủ công.

## 6. Example

**Thảm họa Shallow Copy:**

```java
import java.util.ArrayList;
import java.util.List;

// Bước 1: Phải có chữ implements Cloneable
class Department implements Cloneable {
    String deptName;
    List<String> employees; // Một biến Tham chiếu (Cạm bẫy nằm ở đây)

    public Department(String deptName) {
        this.deptName = deptName;
        this.employees = new ArrayList<>();
    }

    // Bước 2: Ghi đè hàm clone
    @Override
    protected Object clone() throws CloneNotSupportedException {
        // Mặc định của Java là Shallow Copy
        return super.clone(); 
    }
}

public class CloneDemo {
    public static void main(String[] args) throws Exception {
        Department original = new Department("IT");
        original.employees.add("Alice");

        // Sao chép
        Department copy = (Department) original.clone();
        
        // Đổi tên phòng của bản sao (Là biến String - Chạy OK, độc lập)
        copy.deptName = "HR"; 
        
        // Thêm nhân viên vào bản sao
        copy.employees.add("Bob"); 

        // IN RA KẾT QUẢ KINH HOÀNG
        System.out.println(original.deptName); // Vẫn là IT (An toàn)
        System.out.println(original.employees); // Bị biến thành [Alice, Bob] !!!
        // Bản gốc bị ảnh hưởng vì cả 2 Department đang xài chung 1 cái List
    }
}
```

## 7. Common Mistakes

- **Quên implements `Cloneable`:** Bạn cất công viết hàm `clone()`, nhưng khi gọi chạy lại bị văng lỗi `CloneNotSupportedException`. Lý do là Java bắt buộc bạn phải dán cái nhãn `Cloneable` lên Class để báo cho JVM biết: "Tôi cho phép anh clone tôi". (Một thiết kế khá tồi của Java đời đầu).
- **Lầm tưởng `clone()` là an toàn tuyệt đối:** Rất nhiều bạn nghĩ cứ `clone()` là ra một bản sao xài thoải mái không sợ hư bản gốc. Đến lúc sếp bắt đền vì dữ liệu ngân hàng sai lệch mới biết mình dính Shallow Copy.

## 8. Edge Cases

**Cách tự viết Deep Copy bằng tay:**
Để giải quyết bài toán trên, trong hàm `clone()`, bạn phải tự tay copy thêm cái List:
```java
@Override
protected Object clone() throws CloneNotSupportedException {
    Department copy = (Department) super.clone(); // Copy vỏ
    
    // Tự tạo một List mới tinh, copy nạp dữ liệu cũ vào, và gắn lại cho bản copy
    copy.employees = new ArrayList<>(this.employees); 
    
    return copy;
}
```
Việc này sẽ trở thành cơn ác mộng nếu Class của bạn chứa 10 Class con, và mỗi Class con lại chứa hàng chục Class cháu. Bạn sẽ phải viết `clone` bằng tay lồng nhau hàng chục tầng!

## 9. Performance Consideration

Như đã nói, hàm `super.clone()` cực nhanh vì nó không chạy Constructor. 
Tuy nhiên, vì nó sinh ra quá nhiều lỗi logic (Shallow copy), giới lập trình viên thường dùng một mẹo (Trick) khác để làm Deep Copy: **Dùng thư viện JSON**.
Bạn dùng thư viện Gson/Jackson, biến Object gốc thành một chuỗi JSON (Ví dụ: `{"name":"IT", "employees":["Alice"]}`). Sau đó bạn lại dịch chuỗi JSON đó thành một Object mới. Cách này tách biệt 100% nhưng tốc độ xử lý **rất chậm** vì phải xử lý chuỗi (String parsing).

## 10. Best Practices

**LỜI KHUYÊN TỪ CÁC CHUYÊN GIA (Joshua Bloch - Effective Java):**
Hãy tránh xa hàm `clone()` và giao diện `Cloneable`. Cấu trúc của chúng chứa quá nhiều rủi ro. 
Nếu bạn cần tạo bản sao, hãy sử dụng kỹ thuật **Copy Constructor** (Hàm khởi tạo sao chép).

*Cách viết Copy Constructor an toàn:*
```java
public class User {
    private String name;
    private List<String> roles;

    // Constructor bình thường
    public User(String name, List<String> roles) { ... }

    // COPY CONSTRUCTOR (Tự mình lôi các thuộc tính ra truyền vào)
    public User(User original) {
        this.name = original.name;
        // Deep copy danh sách ngay tại đây
        this.roles = new ArrayList<>(original.roles); 
    }
}
// Khi cần sao chép: User copy = new User(originalUser);
```
Code rất sạch, rõ ràng, không lo ném Exception vô nghĩa và không bị dính Shallow Copy ngầm định!

## 11. Interview Questions

1. **Shallow Copy và Deep Copy khác nhau như thế nào?**
   *Gợi ý:* Shallow chỉ copy thuộc tính tầng ngoài cùng, các thuộc tính dạng Tham chiếu (Object/Collection) bên trong vẫn trỏ về chung 1 bộ nhớ với bản gốc. Deep copy thì nhân bản triệt để tất cả các Object từ ngoài vào trong, tạo thành 2 hệ thống độc lập 100%.
2. **Làm thế nào để thực hiện Deep Copy nhanh nhất (không dùng clone)?**
   *Gợi ý:* Dùng thuật toán Tuần tự hóa (Serialization - Ghi ra mảng Byte rồi đọc lại), hoặc serialize thành chuỗi JSON rồi deserialize ngược lại. Hoặc dùng Copy Constructor do tự tay mình thiết kế.
3. **Tại sao hàm `clone()` lại không được khuyên dùng trong Java hiện đại?**
   *Gợi ý:* Vì nó phá vỡ cơ chế Constructor khởi tạo tự nhiên của Java, bắt buộc phải ép kiểu ngược lại, phải xử lý Exception thừa thãi, và tiềm ẩn rủi ro Shallow Copy kinh điển phá hỏng dữ liệu.

## 12. Exercises

(Dùng lại bài toán Department ở Mục 6)
1. Hãy sửa code ở mục 6 bằng cách KHÔNG DÙNG hàm `clone()`.
2. Tạo một Copy Constructor cho lớp `Department`. Trong đó xử lý tạo `new ArrayList` để tách biệt cái List nhân viên ra.
3. Khởi tạo đối tượng copy bằng `new Department(original)` và thêm nhân viên "Bob" vào bản copy để chứng minh bản gốc không bị lây nhiễm.

## 13. References

- [Effective Java by Joshua Bloch - Item 13: Override clone judiciously](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Baeldung - Deep Copy in Java](https://www.baeldung.com/java-deep-copy)
