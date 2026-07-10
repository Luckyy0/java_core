```yaml
Difficulty: Medium
Prerequisites:
  - 256-Composition-vs-Inheritance
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Thường được hỏi khi phân tích thư viện Java I/O)
Production Importance: High (Mở rộng tính năng mà không làm bùng nổ số lượng Subclass)
Java Version:
  - All versions
```

# 266 - Búp Bê Nga (Decorator Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Tưởng tượng bạn đang code một tiệm Trà Sữa. Khách gọi "Trà đen".
Sau đó khách gọi "Trà đen + Trân châu". Bạn tạo class `TraDenTranChau extends TraDen`.
Sau đó khách gọi "Trà đen + Trân châu + Phô mai". Bạn tạo class `TraDenTranChauPhoMai`.
Vài ngày sau tiệm có 10 loại trà và 20 loại Topping. Bạn sẽ phải tạo ra hàng ngàn Class kế thừa nhau (Class Explosion)!

**Decorator Pattern (Mẫu Trang trí)** thuộc nhóm **Structural (Cấu trúc)**, cho phép bạn "mặc thêm áo" (thêm tính năng/trách nhiệm) cho một đối tượng ngay trong lúc chạy (Runtime) mà không cần phải dùng đến Kế thừa (Subclassing).

Kết thúc bài học, bạn sẽ hiểu cấu trúc "Búp bê Nga" (Matryoshka) của Decorator, và nhận ra nó chính là xương sống của toàn bộ thư viện `java.io` mà bạn hay dùng.

---

## 2. Giải Cứu Tiệm Trà Sữa

Thay vì dùng kế thừa (`extends`), ta sẽ dùng Composition (Chứa một đối tượng bên trong) kết hợp với Đa hình.

**Bước 1: Tạo Component Cốt lõi (Món chính)**
```java
public interface Beverage {
    String getDescription();
    double cost();
}

public class BlackTea implements Beverage {
    public String getDescription() { return "Trà Đen"; }
    public double cost() { return 20000; }
}
```

**Bước 2: Tạo Lớp Decorator Cơ Sở (Kẻ Mặc Áo)**
Đặc điểm của Decorator là nó VỪA LÀ `Beverage` (IS-A), lại VỪA CHỨA `Beverage` (HAS-A).
```java
// Lớp này là trừu tượng, mục đích là để bọc (wrap) một Beverage khác
public abstract class ToppingDecorator implements Beverage {
    protected Beverage beverage; // Đối tượng bị bọc (Nằm bên trong búp bê)
    
    public ToppingDecorator(Beverage beverage) {
        this.beverage = beverage;
    }
}
```

**Bước 3: Các Decorator Cụ Thể (Topping)**
```java
public class Pearl extends ToppingDecorator {
    public Pearl(Beverage beverage) { super(beverage); }
    
    @Override
    public String getDescription() {
        return beverage.getDescription() + ", Trân châu"; // Cốt lõi + Lớp áo
    }
    
    @Override
    public double cost() {
        return beverage.cost() + 5000; // Tiền món chính + Tiền Topping
    }
}

public class Cheese extends ToppingDecorator {
    public Cheese(Beverage beverage) { super(beverage); }
    
    public String getDescription() { return beverage.getDescription() + ", Phô mai"; }
    public double cost() { return beverage.cost() + 8000; }
}
```

**Bước 4: Sử Dụng (Lồng Búp Bê Nga)**
```java
// Khách mua Trà Đen
Beverage order = new BlackTea();

// Thêm Trân châu (Bọc order vào trong Pearl)
order = new Pearl(order);

// Thêm Phô mai (Bọc order tiếp vào trong Cheese)
order = new Cheese(order);

System.out.println(order.getDescription()); // "Trà Đen, Trân châu, Phô mai"
System.out.println(order.cost()); // 20000 + 5000 + 8000 = 33000
```
Tuyệt vời! Bạn có thể thêm bao nhiêu Topping tùy thích, thậm chí thêm 2 lần Trân châu `new Pearl(new Pearl(new BlackTea()))` mà không cần đẻ thêm bất kỳ Subclass mới nào!

---

## 3. Decorator Trong Thư Viện Chuẩn Java I/O

Nếu bạn từng đọc file trong Java, bạn chắc chắn đã thấy cú pháp này:

```java
InputStream in = new FileInputStream("test.txt"); // Món chính
in = new BufferedInputStream(in);                 // Thêm Topping: Bộ đệm (Đọc nhanh hơn)
in = new GZIPInputStream(in);                     // Thêm Topping: Giải nén
```

Tại sao những người tạo ra Java không viết một class `BufferedGZIPFileInputStream`?
Vì nếu làm vậy, họ sẽ phải tạo ra hàng ngàn class cho mọi tổ hợp kết hợp giữa các tính năng Đọc file, Đọc mảng byte, Đọc mạng, Bộ đệm, Nén dữ liệu, Mã hóa dữ liệu... Thay vào đó, dùng Decorator Pattern giúp họ thiết kế linh hoạt tuyệt đối.

---

## 4. Phân Biệt Decorator vs Proxy vs Strategy

Ba Pattern này cấu trúc code lồng nhau gần giống hệt nhau, nhưng MỤC ĐÍCH khác hẳn:
- **Strategy:** Lựa chọn **THUẬT TOÁN** (Cách làm) cho đối tượng. (Vd: Chọn đi Taxi hay Xe bus). Strategy không "chồng chất" lên nhau được.
- **Decorator:** Mặc thêm **TÍNH NĂNG MỚI** cho đối tượng mà không làm thay đổi bản chất. (Vd: Trà sữa thêm Trân châu). Decorator có thể lồng nhau vô hạn (Búp bê Nga).
- **Proxy:** Kiểm soát **QUYỀN TRUY CẬP** vào đối tượng (Vd: Trạm kiểm soát vé). Proxy thường không thêm tính năng nghiệp vụ mới, mà nó "giả danh" đối tượng thật để kiểm tra quyền, đếm số lần gọi, hoặc tải dữ liệu chậm (Lazy load).

---

## 5. Interview Questions

**1. [Kiến Trúc] Dựa trên nguyên lý nào của SOLID mà Decorator Pattern được đánh giá cao hơn so với việc sử dụng Kế thừa (Inheritance) để mở rộng tính năng?**
- **Giải thích**: Decorator giải quyết bài toán của **OCP (Open/Closed Principle)** và triết lý **"Favor composition over inheritance"**. Khi muốn thêm tính năng mới, nếu dùng kế thừa, ta buộc phải mở mã nguồn hoặc sinh ra rất nhiều Subclass dẫn đến Class Explosion. Bằng cách dùng Composition (Lớp Decorator bọc lấy Lớp Cốt lõi), ta mở rộng tính năng bằng cách tạo ra các class Decorator hoàn toàn mới (Open for extension) mà không hề chạm vào hay sửa đổi mã nguồn của class cũ (Closed for modification). 

**2. [Mã Nguồn] Mặc dù Decorator Pattern rất mạnh mẽ, nhưng nó có một nhược điểm gây khó chịu cho Developer khi debug. Đó là nhược điểm gì?**
- **Giải thích**: Nhược điểm lớn nhất là nó sinh ra **quá nhiều đối tượng nhỏ lắt nhắt (Many little objects)** lúc runtime. Khi lồng 5-6 lớp Decorator vào nhau (như trong Java I/O), nếu có lỗi xảy ra, Stack Trace in ra sẽ vô cùng dài và phức tạp, lập trình viên phải lần mò qua từng lớp Wrapper để tìm ra đâu là object thực sự ném ra lỗi. Ngoài ra, việc lồng nhau quá nhiều gây khó khăn trong việc khởi tạo nếu không có sự hỗ trợ của các mẫu như Builder hay Factory.

---

## 6. References & Cross References
- **See Also**: [256-Composition-vs-Inheritance.md](256-Composition-vs-Inheritance.md), [264-Strategy-Pattern.md](264-Strategy-Pattern.md), [269-Proxy-Pattern.md](269-Proxy-Pattern.md)
- **Concept**: Open/Closed Principle (OCP), Structural Design Patterns.
