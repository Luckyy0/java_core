# 45 - Cặp bài trùng Equals và HashCode

## 1. Purpose

Trong Java, toán tử `==` chỉ dùng để kiểm tra xem hai biến có trỏ chung vào **một địa chỉ bộ nhớ** hay không. Nhưng trên thực tế, bạn thường xuyên muốn hỏi: "Hai object SinhVien này tuy khác vùng nhớ, nhưng có mang chung mã số sinh viên (giống nhau về mặt dữ liệu) hay không?".
Đó là lúc bạn cần đến cặp bài trùng `equals()` và `hashCode()`. 
Chương này là một trong những chương **QUAN TRỌNG NHẤT** để tránh những Bug logic cực kỳ thảm khốc khi làm việc với Danh sách (Collections) trong Java.

## 2. Prerequisite

- Đã đọc `44-Object-Class.md` (Hiểu nguồn gốc của các hàm này).
- Đã đọc `14-Operators.md` (Hiểu toán tử `==`).

## 3. Overview

**1. Phương thức `equals()`:**
Nhiệm vụ của nó là so sánh **NGỮ NGHĨA (Logical equality)**. Bạn tự định nghĩa thế nào là "bằng nhau". Ví dụ: Hai nhân viên được coi là bằng nhau nếu chung số CMND.

**2. Phương thức `hashCode()`:**
Nhiệm vụ của nó là dùng một thuật toán băm (Hash) để nghiền nát dữ liệu của Object ra thành **MỘT SỐ NGUYÊN (int)** duy nhất. Số nguyên này đóng vai trò như "Mã số định danh nhanh".

*Quy tắc sinh tử (The Contract):* Nếu bạn Override `equals()`, bạn **BẮT BUỘC** phải Override `hashCode()`.

## 4. Core Concept

**Hợp đồng (The HashCode Contract) của Java quy định:**
1. Nếu hai object gọi `equals()` trả về `true`, thì `hashCode()` của chúng **PHẢI** trả về con số giống hệt nhau.
2. Nếu hai object gọi `equals()` trả về `false`, `hashCode()` của chúng *không bắt buộc* phải khác nhau (hiện tượng này gọi là Hash Collision - Đụng độ băm, càng ít xảy ra càng tốt).
3. Nếu bạn gọi hàm `hashCode()` nhiều lần trên 1 object, nó phải luôn trả về 1 số cố định (miễn là dữ liệu bên trong object chưa bị đổi).

## 5. Internal Mechanism

**Tại sao phải cần `hashCode()`? Nó hoạt động ở đâu?**
Nó được sử dụng đắc lực nhất trong các cấu trúc dữ liệu cực nhanh như `HashSet` hay `HashMap`.
Giả sử bạn có 1 triệu User. Khi bạn gọi lệnh `set.contains(userA)` để tìm kiếm. 
Thay vì phải lôi hàm `equals()` ra so sánh `userA` với 1 triệu User khác (quá chậm, độ phức tạp O(n)), Java làm như sau:
1. Tính `userA.hashCode()` (Ví dụ ra số `155`).
2. Nhảy thẳng đến cái Hộp (Bucket) số 155 trong bộ nhớ RAM. (Tốc độ ánh sáng O(1)).
3. Nếu Hộp 155 trống không -> Kết luận ngay: Không tìm thấy!
4. Nếu Hộp 155 có chứa vài User, lúc này Java mới lôi hàm `equals()` ra để so sánh lướt qua vài người trong cái hộp đó. Tốc độ tìm kiếm tăng lên hàng vạn lần.

Đó là lý do nếu bạn ghi đè `equals()` (để User giống nhau), nhưng bạn QUÊN ghi đè `hashCode()`. Hai User giống nhau sẽ sinh ra 2 mã Hash ngẫu nhiên khác nhau và bị ném vào 2 cái hộp khác nhau. Lệnh `contains()` sẽ đi tìm nhầm hộp và báo lỗi False (Không tìm thấy), dẫn đến sập toàn bộ logic phần mềm.

## 6. Example

**Cách ghi đè đúng chuẩn mực (Sử dụng tiện ích `Objects` của Java 7):**

```java
import java.util.Objects;

public class Employee {
    private String id; // Khóa chính (Dùng để so sánh)
    private String name; // Không nên dùng để so sánh vì tên có thể trùng

    public Employee(String id, String name) {
        this.id = id;
        this.name = name;
    }

    // 1. Ghi đè equals
    @Override
    public boolean equals(Object o) {
        // Tối ưu 1: Nếu trỏ chung 1 vùng nhớ -> true luôn cho nhanh
        if (this == o) return true; 
        
        // Tối ưu 2: Nếu thằng kia là null hoặc khác Class -> Khỏi so sánh, false luôn
        if (o == null || getClass() != o.getClass()) return false; 
        
        // 3. Ép kiểu và so sánh dữ liệu thực sự (Chỉ so sánh ID)
        Employee employee = (Employee) o;
        return Objects.equals(id, employee.id);
    }

    // 2. Ghi đè hashCode (Bắt buộc đi kèm)
    @Override
    public int hashCode() {
        // Băm thuộc tính ID thành 1 số nguyên
        return Objects.hash(id); 
    }
}
```

## 7. Common Mistakes

- **So sánh Chuỗi (String) bằng `==`:**
  Lỗi ngu ngốc và phổ biến nhất mọi thời đại. String là một Object. Nếu bạn viết `if (str1 == str2)`, bạn đang so sánh địa chỉ bộ nhớ. Lúc chạy lúc đúng, lúc sai (do cơ chế String Pool). LUÔN LUÔN dùng `str1.equals(str2)` để so sánh nội dung chuỗi.
- **Tự viết thuật toán `hashCode` bằng tay:**
  Bạn tự cộng trừ nhân chia các biến để ra số `int`. Thuật toán của bạn quá lởm dẫn đến 90% các Object đều bị sinh ra số Hash giống nhau (Hash Collision). Hệ quả: Toàn bộ Object bị ném vào chung 1 cái Hộp (Bucket). Lúc này `HashSet` mất đi sức mạnh tìm kiếm O(1) và biến thành một cái List chậm chạp bình thường (O(n)). Hãy nhường việc này cho hàm chuẩn `Objects.hash(...)`.

## 8. Edge Cases

- **Đụng độ Hash (Hash Collision):**
  Bạn có biết chữ `"FB"` và chữ `"Ea"` trong Java đều sinh ra cùng một mã HashCode là `2236`? 
  Điều này hoàn toàn bình thường vì số `int` có giới hạn (khoảng 4 tỷ số), mà lượng Object trên đời là vô hạn, kiểu gì cũng bị trùng mã Hash. 
  Khi 2 chữ này bị ném vào cùng 1 Hộp (Bucket 2236), Java sẽ phải dùng đến hàm `equals()` để phân biệt chúng.

## 9. Performance Consideration

Hàm `hashCode()` bị gọi **CỰC KỲ NHIỀU LẦN** (Mỗi lần bạn put/get dữ liệu vào Map/Set, hoặc mỗi lần Map tự động mở rộng kích thước).
- TUYỆT ĐỐI không bỏ các trường dữ liệu khổng lồ (ví dụ mảng Byte chứa ảnh Avatar) vào hàm `hashCode()`. Nó sẽ làm đứng hệ thống.
- Chỉ đưa vào những trường "Định danh" (Như ID, Username, Email) để băm.

## 10. Best Practices

- **Quy tắc Bất di bất dịch:** Đừng bao giờ gõ tay 2 hàm này. Hãy để IDE (Alt + Insert -> `equals() and hashCode()`) làm việc đó cho bạn, hoặc dùng thư viện Lombok (Annotation `@EqualsAndHashCode`). Máy móc viết luật luôn chuẩn xác và không bao giờ dính lỗi `NullPointerException`.
- Tránh đưa các biến có thể thay đổi (Mutable variables) như `address`, `age` vào hàm `hashCode()`. Tại sao? Nếu bạn bỏ Object vào `HashSet`, sau đó bạn lấy Object ra sửa lại tuổi (age), mã Hash bị đổi. Lần sau bạn ra lệnh cho Set đi tìm Object đó, nó sẽ tìm không thấy! (Gây ra Rò rỉ bộ nhớ ảo).

## 11. Interview Questions

1. **Nếu bạn ghi đè `equals()` nhưng không ghi đè `hashCode()`, hệ quả là gì?**
   *Gợi ý:* Vi phạm Hợp đồng Object. Các cấu trúc dữ liệu băm (HashMap, HashSet) sẽ hoạt động sai hoàn toàn. Bạn add 2 Object có dữ liệu giống hệt nhau vào Set, kết quả Set sẽ lưu cả 2 bản (Vì mã Hash khác nhau nên Set tưởng là 2 Object khác nhau), phá vỡ tính chất "Không chứa phần tử trùng lặp" của Set.
2. **Hàm `equals()` trả về `true` thì `hashCode()` có bắt buộc bằng nhau không? Và ngược lại?**
   *Gợi ý:* `equals()` true => `hashCode()` PHẢI bằng nhau. (Luật bắt buộc).
   `hashCode()` bằng nhau => `equals()` KHÔNG BẮT BUỘC bằng nhau. (Hiện tượng Đụng độ mã băm - Hash collision).

## 12. Exercises

(Khuyến nghị code thật trên IDE)
1. Tạo class `User` có `id` (int). **Chưa ghi đè** bất kỳ hàm gì.
2. Khai báo `Set<User> set = new HashSet<>();`.
3. Tạo 2 biến `User u1 = new User(1);` và `User u2 = new User(1);`.
4. Gọi `set.add(u1); set.add(u2);`. In ra `set.size()`. (Bạn sẽ thấy size = 2 dù 2 người này cùng ID).
5. Quay lại class `User`, dùng IDE tự động sinh ra cặp `equals` và `hashCode` dựa trên `id`.
6. Chạy lại chương trình. Quan sát size bây giờ chỉ còn 1 (Set đã nhận diện được sự trùng lặp).

## 13. References

- [Effective Java by Joshua Bloch - Item 10, 11](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Baeldung - Java equals() and hashCode()](https://www.baeldung.com/java-equals-hashcode-contracts)
