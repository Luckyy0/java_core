```yaml
Difficulty: Easy
Prerequisites:
  - 107-Equals-and-HashCode
  - 257-Immutability
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường được hỏi trong kiến trúc Domain Driven Design)
Production Importance: High (Giúp code nghiệp vụ trong sáng và dễ debug)
Java Version:
  - Java 14+ (Cho tính năng Records)
```

# 259 - Vật Thể Giá Trị (Value Objects) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong thiết kế phần mềm, đặc biệt là kiến trúc Domain-Driven Design (DDD), các đối tượng được chia làm 2 loại chính:
1. **Entity (Thực thể):** Những đối tượng có Định danh (Identity) duy nhất (Ví dụ: `User` có `id=1`. Dù User này đổi tên, đổi tuổi, nó vẫn là User đó).
2. **Value Object (Đối tượng Giá trị):** Những đối tượng **KHÔNG CẦN định danh**. Chúng ta chỉ quan tâm đến CÁC GIÁ TRỊ mà chúng mang. Nếu 2 đối tượng có cùng giá trị, chúng được coi là BẰNG NHAU (Ví dụ: Tờ tiền 100k, Tọa độ GPS `(10.0, 20.0)`, Mã màu RGB).

Kết thúc bài học, bạn sẽ hiểu rõ đặc điểm của Value Object, làm sao để tạo ra chúng, và đặc biệt là sức mạnh của `Record` (từ Java 14) sinh ra chính là để phục vụ Value Object.

---

## 2. Các Đặc Điểm Bắt Buộc Của Value Object

Một class được gọi là Value Object khi thỏa mãn 3 điều kiện:

1. **Tính Bất Biến (Immutability):** (Xem bài 257). Nếu tọa độ GPS `(10, 20)` bị dịch chuyển sang `(15, 20)`, nó không còn là chính nó nữa, nó trở thành một Tọa độ hoàn toàn mới. Vì vậy, Value Object không được phép có hàm `set()`.
2. **So sánh bằng giá trị (Value Equality):** Bắt buộc phải ghi đè (Override) hàm `equals()` và `hashCode()`. Hai tờ 100k là bằng nhau, không quan tâm nó nằm ở ô nhớ nào.
3. **Tính thay thế được (Replaceability):** Nếu muốn đổi màu của một chiếc xe từ Đỏ sang Xanh, bạn không "nhuộm" cái object Màu Đỏ, mà bạn VỨT object Màu Đỏ đi và GÁN một object Màu Xanh mới vào chiếc xe.

---

## 3. Cách Viết Value Object Kiểu Cũ (Trước Java 14)

Để viết một Value Object chuẩn, bạn phải gõ rất nhiều code Boilerplate.

```java
// Một Value Object đại diện cho Tiền Tệ
public final class Money {
    private final BigDecimal amount;
    private final String currency;

    public Money(BigDecimal amount, String currency) {
        if (amount == null || currency == null) throw new IllegalArgumentException();
        this.amount = amount;
        this.currency = currency;
    }

    public BigDecimal getAmount() { return amount; }
    public String getCurrency() { return currency; }

    // Các hàm tính toán luôn trả về đối tượng MỚI (Bất biến)
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) throw new IllegalArgumentException();
        return new Money(this.amount.add(other.amount), this.currency);
    }

    // Bắt buộc phải override equals và hashCode!
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Money money = (Money) o;
        return amount.equals(money.amount) && currency.equals(money.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(amount, currency);
    }
}
```

---

## 4. Kỷ Nguyên Mới Với Java Records (Java 14+)

Nhận thấy sự vất vả của Developer khi tạo Value Object (hoặc DTO), Java 14 giới thiệu một kiểu class mới gọi là **`record`**.

Tính năng của `record`:
- Tất cả các trường (fields) đều tự động là `private final`.
- Tự động sinh ra `Constructor`.
- Tự động sinh ra các hàm `getter` (Không có chữ get, tên hàm trùng tên biến, vd: `amount()`).
- **QUAN TRỌNG NHẤT:** Tự động override hoàn hảo `equals()`, `hashCode()` và `toString()`.

Class 30 dòng ở trên giờ chỉ còn:

```java
public record Money(BigDecimal amount, String currency) {
    // Có thể viết thêm Compact Constructor để validate dữ liệu
    public Money {
        if (amount == null || currency == null) {
            throw new IllegalArgumentException("Cannot be null");
        }
    }
    
    // Vẫn có thể định nghĩa thêm các hàm nghiệp vụ
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) throw new IllegalArgumentException();
        return new Money(this.amount.add(other.amount), this.currency);
    }
}
```

Sử dụng:
```java
Money m1 = new Money(new BigDecimal("100"), "VND");
Money m2 = new Money(new BigDecimal("100"), "VND");

System.out.println(m1.equals(m2)); // TRUE (So sánh theo giá trị)
System.out.println(m1.amount());   // In ra 100
```

---

## 5. Primitive Obsession (Ám ảnh kiểu dữ liệu nguyên thủy)

Tại sao lại phải tạo class `Money`, trong khi có thể dùng trực tiếp `BigDecimal`?

**Dấu hiệu vi phạm (Primitive Obsession):**
```java
public void transfer(String fromAccount, String toAccount, BigDecimal amount, String currency) { ... }
```
Nhìn vào hàm trên, bạn có thể truyền nhầm `amount` thành số âm (`-100`), hoặc `currency` bị sai định dạng chữ thường (`vnd`). Nghĩa là logic validate tiền tệ bị ném rải rác khắp nơi gọi hàm `transfer`.

**Giải quyết bằng Value Object:**
```java
public void transfer(String fromAccount, String toAccount, Money money) { ... }
```
Bây giờ, chỉ cần class `Money` chịu trách nhiệm duy nhất (SRP) về việc đảm bảo Tiền Tệ là hợp lệ (vd: cấm số âm, ép viết hoa "VND"). Hàm `transfer` không cần quan tâm nữa. Domain-Driven Design (DDD) cực kì khuyến khích điều này.

---

## 6. Interview Questions

**1. [Lý Thuyết] Trong Domain-Driven Design (DDD), sự khác biệt chính giữa Entity và Value Object là gì?**
- **Giải thích**: 
  - **Entity** là đối tượng có Định danh (Identity/ID). Vòng đời của nó thay đổi theo thời gian nhưng nó vẫn là chính nó. Ví dụ: Khách hàng (User) đổi địa chỉ, User đó vẫn là User có `id=1`. Việc so sánh hai Entity dùng toán tử `==` hoặc hàm `equals` so sánh ID.
  - **Value Object** không có định danh. Nó chỉ đại diện cho một mẩu thông tin mô tả đo lường. Nếu trạng thái thay đổi, nó tạo ra một khái niệm hoàn toàn mới. Ví dụ: Địa chỉ nhà (Address) gồm Tên đường, Quận, Thành phố. Hai địa chỉ có chung các thuộc tính này thì coi là bằng nhau. Value Object phải bất biến (Immutable) và override `equals/hashCode` dựa trên toàn bộ các field dữ liệu.

**2. [Kiến Trúc] Tính năng `record` trong Java có thể `extends` một class khác không? Tại sao?**
- **Giải thích**: KHÔNG. Các class khai báo bằng từ khóa `record` trong Java ngầm định được trình biên dịch kế thừa từ lớp `java.lang.Record`. Vì Java chỉ hỗ trợ đơn kế thừa (Single Inheritance) đối với class, nên `record` không thể `extends` bất kì class nào khác. Ngoài ra, `record` cũng ngầm định mang từ khóa `final`, nghĩa là không một class nào khác có thể kế thừa lại nó. (Tuy nhiên, `record` VẪN CÓ THỂ `implements` các Interfaces bình thường). Thiết kế này ép buộc `record` phải đóng vai trò là một thùng chứa dữ liệu thuần túy (Value Object) không bị phá vỡ thiết kế bởi hệ thống phân cấp kế thừa phức tạp.

---

## 7. References & Cross References
- **See Also**: [257-Immutability.md](257-Immutability.md), [107-Equals-and-HashCode.md](../03-OOP/45-Equals-HashCode.md)
- **Concept**: Domain-Driven Design (DDD) by Eric Evans, Primitive Obsession Code Smell.
