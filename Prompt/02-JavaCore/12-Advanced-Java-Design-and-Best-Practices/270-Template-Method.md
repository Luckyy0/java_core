```yaml
Difficulty: Medium
Prerequisites:
  - 02-OOP-Concepts (Đặc biệt là Abstract Class)
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Thường được hỏi so sánh với Strategy Pattern)
Production Importance: High (Rất phổ biến trong các Framework)
Java Version:
  - All versions
```

# 270 - Bộ Xương Lắp Ráp (Template Method) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn phải viết code cho quy trình làm 2 món đồ uống: Trà và Cà phê. 
Cả 2 đều trải qua 4 bước cơ bản:
1. Đun sôi nước.
2. Ủ trà / Pha cà phê.
3. Rót ra cốc.
4. Thêm chanh (cho Trà) / Thêm sữa (cho Cà phê).

Nếu bạn viết 2 class riêng biệt, bạn sẽ bị lặp code ở bước 1 và bước 3 (Vi phạm DRY).

**Template Method (Phương thức Khuôn mẫu)** thuộc nhóm Behavioral (Hành vi) sinh ra để giải quyết việc này. Nó định nghĩa "Bộ xương" (Skeleton) của một thuật toán trong lớp cha, và nhường việc triển khai các chi tiết (các bước còn thiếu) cho các lớp con. 

Kết thúc bài học, bạn sẽ hiểu cơ chế "Hollywood Principle", cách khóa thuật toán bằng từ khóa `final`, và phân biệt nó với Strategy Pattern.

---

## 2. Xây Dựng Khuôn Mẫu (The Template)

Sử dụng tính năng của Abstract Class trong Java, ta tạo ra một Bộ xương.

```java
// Lớp Trừu Tượng (Lớp Cha) định nghĩa Bộ Xương
public abstract class CaffeineBeverage {
    
    // ĐÂY LÀ TEMPLATE METHOD (Phương thức khuôn mẫu)
    // Đánh dấu FINAL để các lớp con KHÔNG THỂ HACK/OVERRIDE thay đổi thứ tự các bước
    public final void prepareRecipe() {
        boilWater();
        brew();         // Bước này để trống cho lớp con tự làm
        pourInCup();
        addCondiments(); // Bước này để trống
    }
    
    // Các bước dùng chung (Đã implement sẵn)
    private void boilWater() { System.out.println("Đun sôi nước..."); }
    private void pourInCup() { System.out.println("Rót ra cốc..."); }
    
    // Các bước TRỪU TƯỢNG (Bắt buộc lớp con phải làm)
    protected abstract void brew();
    protected abstract void addCondiments();
}
```

---

## 3. Lắp Ráp Chi Tiết (Subclasses)

Các lớp con (Trà và Cà phê) chỉ cần kế thừa lớp cha và điền vào chỗ trống (Implement các abstract methods).

```java
public class Tea extends CaffeineBeverage {
    @Override
    protected void brew() {
        System.out.println("Ngâm túi trà trong nước nóng");
    }
    
    @Override
    protected void addCondiments() {
        System.out.println("Thêm một lát chanh");
    }
}

public class Coffee extends CaffeineBeverage {
    @Override
    protected void brew() {
        System.out.println("Pha cà phê bằng phin");
    }
    
    @Override
    protected void addCondiments() {
        System.out.println("Thêm sữa đặc và đường");
    }
}
```

**Client sử dụng:**
```java
// Khách mua trà
CaffeineBeverage myTea = new Tea();
// Khách CHỈ ĐƯỢC PHÉP gọi hàm prepareRecipe(). Khách không được tự ý đổi thứ tự pha trà.
myTea.prepareRecipe(); 
```

---

## 4. Hook Methods (Cái Móc Mồi)

Đôi khi, lớp cha muốn cho lớp con QUYỀN LỰA CHỌN: Có thực hiện một bước hay không (Không bắt buộc). Ta dùng **Hook Method**.

Hook là một hàm có sẵn implementation mặc định (thường là rỗng hoặc return true/false). Lớp con có thể Override nó, hoặc không.

```java
public abstract class CaffeineBeverage {
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        // Dùng Hook để kiểm tra xem có muốn thêm gia vị không
        if (customerWantsCondiments()) { 
            addCondiments();
        }
    }
    
    // Đây là HOOK (Có cài đặt mặc định là true)
    protected boolean customerWantsCondiments() {
        return true; 
    }
    
    protected abstract void brew();
    protected abstract void addCondiments();
    // ...
}

// Cà phê đen (Lớp con override Hook để từ chối thêm sữa)
public class BlackCoffee extends CaffeineBeverage {
    @Override
    protected void brew() { System.out.println("Pha cafe đen"); }
    
    @Override
    protected void addCondiments() { /* Dù sao cũng không bị gọi */ }
    
    @Override
    protected boolean customerWantsCondiments() { // Móc nối vào Hook!
        return false; // Ép hệ thống bỏ qua bước thêm gia vị
    }
}
```

---

## 5. Nguyên Lý Hollywood (The Hollywood Principle)

Triết lý cốt lõi của Template Method được gọi là **Nguyên lý Hollywood: "Don't call us, we'll call you" (Đừng gọi cho chúng tôi, chúng tôi sẽ gọi cho bạn)**.

Khi bạn đi casting phim ở Hollywood, đạo diễn bảo bạn về nhà, khi nào cần họ sẽ chủ động gọi. 
Trong Template Method: Lớp cha (Đạo diễn) kiểm soát hoàn toàn luồng đi của thuật toán. Lớp con (Diễn viên) không được phép gọi lớp cha để "lái" chương trình theo ý mình. Lớp cha sẽ **chủ động gọi** các hàm của lớp con (brew, addCondiments) khi đến đúng thời điểm thích hợp. 

Điều này đảm bảo kiến trúc hệ thống không bị "thối rữa" do các lớp cấp thấp (low-level) lạm quyền chỉ đạo các lớp cấp cao (high-level).

---

## 6. Interview Questions

**1. [Kiến Trúc] So sánh Template Method Pattern và Strategy Pattern? Khi nào dùng cái nào?**
- **Giải thích**: Cả hai đều đóng gói thuật toán, nhưng cách tiếp cận hoàn toàn đối lập.
  - **Template Method** sử dụng cơ chế **Kế thừa (Inheritance)**. Thuật toán được định sẵn 1 bộ khung cứng nhắc ở lớp cha, lớp con chỉ được thay đổi một số tiểu tiết. Mức độ tái sử dụng code tĩnh (static) cao (vì dùng chung các hàm ở lớp cha). Tuy nhiên, vì dùng kế thừa nên bị bó buộc, không thể thay đổi thuật toán lúc Runtime.
  - **Strategy Pattern** sử dụng cơ chế **Thành phần (Composition)**. Toàn bộ thuật toán được bọc vào 1 interface và tiêm vào hệ thống (Giống như cắm ổ USB). Nó linh hoạt tuyệt đối, có thể tráo đổi thuật toán ngay lúc Runtime (cắm/rút USB liên tục). Tuy nhiên, các class Strategy độc lập với nhau nên không chia sẻ code (có thể bị lặp code).
Lựa chọn: Hãy luôn ưu tiên Strategy (Favor composition over inheritance). Chỉ dùng Template Method khi có một Quy trình chuẩn mực, cố định, dài dòng và muốn khóa (final) quy trình đó lại để lớp con không thể sửa đổi (ví dụ: Quy trình Render của một Component trong UI Framework).

**2. [Mã Nguồn] Bạn từng thấy Template Method được sử dụng ở đâu trong Spring Framework hoặc Java Core?**
- **Giải thích**: 
  - Trong Spring, nhóm class có tên kết thúc bằng chữ "Template" thường áp dụng pattern này (Ví dụ: `JdbcTemplate`, `RestTemplate`). Mặc dù cấu trúc hơi lai tạp (dùng kèm với Callback interface thay vì Inheritance thuần), nhưng ý tưởng cốt lõi là giống hệt: `JdbcTemplate` lo phần "Bộ xương" (Mở connection, Xử lý Exception, Đóng connection - quá nhàm chán), còn dev chỉ cần truyền vào phần "Chi tiết" (Câu lệnh SQL và cách map ResultSet).
  - Trong Java Core, phương thức `java.util.Collections.sort()` hoặc `Arrays.sort()` có thể coi là một Template Method. Bộ xương là thuật toán TimSort, còn chi tiết (cách so sánh lớn bé) được phó mặc cho hàm `compareTo` mà user Override trong class của họ.

---

## 7. References & Cross References
- **See Also**: [264-Strategy-Pattern.md](264-Strategy-Pattern.md), [256-Composition-vs-Inheritance.md](256-Composition-vs-Inheritance.md)
- **Concept**: Hollywood Principle, Inversion of Control (IoC).
