```yaml
Difficulty: Easy
Prerequisites:
  - 255-SOLID
  - 256-Composition-vs-Inheritance
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min
Interview Frequency: High (Thường lấy ra làm ví dụ chứng minh OCP)
Production Importance: Extreme (Pattern phổ biến nhất để loại bỏ chuỗi if-else dài dằng dặc)
Java Version:
  - Java 8+
```

# 264 - Kế Hoạch B (Strategy Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Chuỗi lệnh `if-else` (hoặc `switch-case`) dài hàng trăm dòng là một "mùi thối" (code smell) kinh điển trong lập trình. Khi có yêu cầu nghiệp vụ mới, bạn phải mở file chứa đống `if-else` đó ra và sửa đổi, vi phạm nghiêm trọng **Nguyên tắc Đóng/Mở (OCP)**.

**Strategy Pattern (Mẫu Chiến lược)** sinh ra để tiêu diệt các chuỗi `if-else` này. Nó thuộc nhóm **Behavioral (Hành vi)**. Bằng cách kết hợp giữa Đa Hình (Polymorphism) và Composition (Thành phần), Strategy Pattern cho phép bạn thay đổi thuật toán hoặc hành vi của một đối tượng ngay trong lúc chạy (Runtime) mà không cần viết lệnh kiểm tra điều kiện.

Kết thúc bài học, bạn sẽ biết cách áp dụng Strategy Pattern chuẩn mực, và cách "ăn gian" dùng Lambda Expression (Java 8) để code ngắn đi gấp 10 lần.

---

## 2. Kẻ Địch: Đống If-Else Khổng Lồ

Bài toán: Viết ứng dụng tính tiền cước di chuyển.
```java
public class FareCalculator {
    public double calculateFare(String vehicleType, double distance) {
        if ("TAXI".equals(vehicleType)) {
            return distance * 15000 + 10000; // Phí mở cửa + km
        } else if ("BUS".equals(vehicleType)) {
            return 7000; // Đồng giá
        } else if ("BIKE".equals(vehicleType)) {
            return distance * 5000;
        } else {
            throw new IllegalArgumentException("Unknown vehicle");
        }
    }
}
```
**Nhược điểm:** Hôm sau sếp bắt thêm loại xe `GRAB_CAR`, `GRAB_BIKE`, bạn phải sửa trực tiếp hàm `calculateFare`. File code sẽ phình to thành hàng ngàn dòng, cực kì dễ gây bug (vi phạm OCP).

---

## 3. Triển Khai Strategy Pattern (Kiểu Kinh Điển)

**Bước 1: Rút ra Hợp đồng (Strategy Interface)**
Xác định đâu là thứ "bị thay đổi". Đó là thuật toán tính tiền.
```java
public interface FareStrategy {
    double calculate(double distance);
}
```

**Bước 2: Viết các Chiến lược Cụ thể (Concrete Strategies)**
Mỗi loại phương tiện là một Class riêng biệt.
```java
public class TaxiStrategy implements FareStrategy {
    public double calculate(double distance) { return distance * 15000 + 10000; }
}

public class BusStrategy implements FareStrategy {
    public double calculate(double distance) { return 7000; }
}

public class BikeStrategy implements FareStrategy {
    public double calculate(double distance) { return distance * 5000; }
}
```
*Lưu ý:* Khi thêm `GrabCarStrategy`, bạn tạo file mới, không hề đụng vào code cũ (Đã tuân thủ OCP).

**Bước 3: Gắn Chiến lược vào Ngữ cảnh (Context)**
Class sử dụng chiến lược (Context) sẽ chứa một biến kiểu `FareStrategy` (Composition).
```java
public class TripCostCalculator {
    private FareStrategy strategy; // Lỗ hổng để cắm Strategy vào
    
    // Tiêm chiến lược vào lúc Runtime
    public void setStrategy(FareStrategy strategy) {
        this.strategy = strategy;
    }
    
    public double execute(double distance) {
        if (strategy == null) throw new IllegalStateException();
        // Không còn if-else! Giao quyền tính toán cho Strategy đang được cắm vào.
        return strategy.calculate(distance);
    }
}
```

**Client sử dụng:**
```java
TripCostCalculator calculator = new TripCostCalculator();

calculator.setStrategy(new TaxiStrategy()); // Lắp chiến lược Taxi
System.out.println(calculator.execute(10)); // 160.000

calculator.setStrategy(new BikeStrategy()); // Rút Taxi ra, cắm chiến lược Bike vào
System.out.println(calculator.execute(10)); // 50.000
```
Tuyệt vời! Hành vi thay đổi linh hoạt ngay trong lúc chạy (Runtime) mà không cần kế thừa (Inheritance). Đây chính là minh chứng sống cho nguyên tắc **"Favor composition over inheritance"** (Bài 256).

---

## 4. Tối Ưu Bằng Java 8 Lambda (Ăn Gian)

Mặc dù Strategy rất hay, nhưng việc tạo ra hàng chục Class chỉ để chứa 1 hàm duy nhất khiến thư mục code bị rác (Class Explosion).
Vì `FareStrategy` chỉ có đúng 1 hàm (Functional Interface), ta có thể vứt bỏ hoàn toàn Bước 2 bằng Lambda!

```java
// Bỏ qua hoàn toàn các file TaxiStrategy, BusStrategy...
TripCostCalculator calculator = new TripCostCalculator();

// Định nghĩa chiến lược bằng Lambda On-the-fly
calculator.setStrategy(distance -> distance * 15000 + 10000); // Taxi
System.out.println(calculator.execute(10));

calculator.setStrategy(distance -> 7000); // Bus
System.out.println(calculator.execute(10));
```

Hoặc dùng `Map` để biến chuỗi String ("TAXI") thành Strategy một cách linh hoạt (Cấu hình bằng Enum):
```java
Map<String, FareStrategy> strategies = new HashMap<>();
strategies.put("TAXI", dist -> dist * 15000 + 10000);
strategies.put("BUS", dist -> 7000);
// Sau này lấy ra xài: strategies.get("TAXI").calculate(10);
```

---

## 5. Interview Questions

**1. [Thiết kế] State Pattern và Strategy Pattern có biểu đồ UML và cấu trúc code gần như giống hệt nhau (Context chứa một Interface). Làm sao để phân biệt bản chất của hai mẫu thiết kế này?**
- **Giải thích**: 
  - **Strategy Pattern** dùng để bọc "Thuật toán" hoặc "Cách thức giải quyết vấn đề". Sự lựa chọn thuật toán nào (ví dụ thanh toán bằng Momo hay VNPay) thường do **Client (Người dùng) quyết định** và truyền vào Context. Thuật toán thường không bị thay đổi tự động trong nội bộ Context.
  - **State Pattern** dùng để biểu diễn "Trạng thái" của một cỗ máy (Ví dụ Đơn hàng: Khởi tạo -> Đang giao -> Hoàn thành). Sự chuyển đổi trạng thái thường do **chính nội bộ các đối tượng State hoặc Context tự định đoạt** dựa trên một sự kiện kích hoạt (Ví dụ: Nhận được tiền -> tự chuyển sang Đang giao). Client không được phép tự do chèn State vào lúc runtime theo ý thích.

**2. [Mã Nguồn] Hãy kể tên một ví dụ kinh điển nhất của Strategy Pattern đã được sử dụng ngay trong thư viện chuẩn của Java Core?**
- **Giải thích**: Ví dụ kinh điển nhất là phương thức `Collections.sort(List<T> list, Comparator<? super T> c)`.
Ở đây, thuật toán sắp xếp bên trong hàm `sort` là cố định (vd: TimSort). Nhưng tiêu chí để so sánh 2 đối tượng (lớn hơn, nhỏ hơn hay bằng nhau) lại thay đổi tùy thuộc vào nghiệp vụ. Thay vì viết if-else, Java cho phép Client truyền một interface `Comparator` (Đây chính là Strategy) vào. Hàm `sort` sẽ gọi `c.compare()` để quyết định thứ tự. Điều này cho phép sắp xếp theo vô hạn các kiểu khác nhau mà không cần sửa code của hàm `sort`.

---

## 6. References & Cross References
- **See Also**: [255-SOLID.md](255-SOLID.md) (OCP), [256-Composition-vs-Inheritance.md](256-Composition-vs-Inheritance.md), [118-Functional-Interfaces.md](../07-Functional-Programming/106-Functional-Interfaces.md)
- **Books**: Head First Design Patterns (Strategy Pattern là pattern đầu tiên được giới thiệu).
