```yaml
Difficulty: Medium
Prerequisites:
  - 255-SOLID
  - 264-Strategy-Pattern
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Hay hỏi thiết kế quy trình Đơn hàng)
Production Importance: High (Chống lại ma trận Switch-Case)
Java Version:
  - All versions
```

# 272 - Máy Trạng Thái (State Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn lập trình một Đơn Hàng (Order) bán trên Shopee. 
Đơn hàng có 4 trạng thái: Mới tạo (New) -> Đã thanh toán (Paid) -> Đang giao (Shipped) -> Hoàn thành (Done).
Nếu khách bấm nút "Hủy đơn" lúc ở trạng thái New/Paid thì được hoàn tiền. Nếu bấm hủy lúc đang Shipped thì không cho hủy. 

Nếu bạn dùng một lệnh `switch(status)` và viết đống logic chằng chịt vào trong đó, mỗi lần thêm một trạng thái mới (Ví dụ: Trạng thái Đổi Trả), bạn sẽ phải sửa TOÀN BỘ các hàm `huyDon()`, `thanhToan()` trong class Order. Vi phạm OCP trầm trọng.

**State Pattern (Mẫu Trạng thái)** thuộc nhóm Behavioral (Hành vi). Nó băm nhỏ khối lệnh `switch-case` khổng lồ đó ra, mỗi trạng thái được tách thành một Class riêng. Khi Object đổi trạng thái, nó tự động đổi Class đang phục vụ nó, khiến hành vi của Object thay đổi hoàn toàn.

Kết thúc bài học, bạn sẽ nắm được khái niệm Máy trạng thái hữu hạn (FSM) và cách tránh nhầm lẫn State Pattern với Strategy Pattern.

---

## 2. Kẻ Địch: Ma Trận Switch-Case

```java
public class Order {
    private String state = "NEW";
    
    public void cancel() {
        switch (state) {
            case "NEW":
                System.out.println("Hủy thành công.");
                state = "CANCELLED";
                break;
            case "PAID":
                System.out.println("Hủy thành công. Đang hoàn tiền...");
                state = "CANCELLED";
                break;
            case "SHIPPED":
                System.out.println("Không thể hủy khi đang giao hàng!");
                break;
            default:
                throw new IllegalStateException();
        }
    }
}
```
**Nhược điểm:** Mọi hành vi (Thanh toán, Giao hàng, Nhận hàng) đều phải viết một cái switch-case khổng lồ như vậy. Code cực kì rối rắm và khó bảo trì.

---

## 3. Triển Khai State Pattern

Thay vì dùng chuỗi String, ta biến mỗi trạng thái thành một đối tượng thực thụ.

**Bước 1: Giao diện Trạng Thái (State Interface)**
Bao gồm tất cả các hành động mà Order có thể làm.
```java
public interface OrderState {
    void pay(Order order);
    void ship(Order order);
    void cancel(Order order);
}
```

**Bước 2: Cài Đặt Trạng Thái Cụ Thể (Concrete States)**
Mỗi State chỉ lo ĐÚNG logic của riêng nó. Nó có quyền chuyển đổi Trạng thái của Order (chuyển số).
```java
// Trạng thái Mới Tạo
public class NewState implements OrderState {
    public void pay(Order order) {
        System.out.println("Thanh toán thành công!");
        order.setState(new PaidState()); // CHUYỂN TRẠNG THÁI
    }
    public void ship(Order order) {
        System.out.println("Chưa thanh toán, sao đòi giao hàng?");
    }
    public void cancel(Order order) {
        System.out.println("Đã hủy đơn.");
        order.setState(new CancelledState()); // CHUYỂN TRẠNG THÁI
    }
}

// Trạng thái Đang Giao
public class ShippedState implements OrderState {
    public void pay(Order order) { System.out.println("Đã thanh toán rồi!"); }
    public void ship(Order order) { System.out.println("Đang giao rồi!"); }
    public void cancel(Order order) {
        System.out.println("Lỗi: Hàng đang trên đường, không thể hủy!");
        // Trạng thái KHÔNG đổi.
    }
}
```

**Bước 3: Lớp Context (Order)**
Order bây giờ chỉ là cái vỏ. Mọi việc nó giao hết cho Trạng thái hiện tại xử lý.
```java
public class Order {
    private OrderState state; // Trạng thái hiện tại
    
    public Order() {
        this.state = new NewState(); // Khởi tạo ban đầu
    }
    
    public void setState(OrderState state) { this.state = state; }
    
    // Uỷ quyền (Delegation) toàn bộ cho State
    public void pay() { state.pay(this); }
    public void ship() { state.ship(this); }
    public void cancel() { state.cancel(this); }
}
```

**Client sử dụng:**
```java
Order order = new Order();
order.cancel(); // Hủy được (Do đang ở NewState)

Order order2 = new Order();
order2.pay();   // Thành công -> Tự chuyển sang PaidState
order2.ship();  // Thành công -> Tự chuyển sang ShippedState
order2.cancel(); // Lỗi! (Bị ShippedState chặn lại)
```
Không còn bất kỳ lệnh `if-else` nào! Dễ dàng thêm trạng thái mới mà không sợ ảnh hưởng trạng thái cũ (Tuân thủ OCP).

---

## 4. State vs Strategy (Khác biệt cốt lõi)

Bạn sẽ thấy UML của State và Strategy giống hệt nhau (Context chứa Interface). Điểm khác biệt là **TƯ DUY**:

- **Strategy Pattern:** Lớp Context CHỦ ĐỘNG được tiêm (inject) Strategy từ bên ngoài vào (Bởi Client). Các Strategy KHÔNG BIẾT VỀ NHAU. Nếu bạn đổi từ thuật toán "Thanh toán Momo" sang "Thanh toán VNPay", đó là sự đổi luật tính toán.
- **State Pattern:** Lớp Context KHÔNG được tiêm từ ngoài vào. Bản thân các Trạng thái (State) tự biết về nhau, và **TỰ ĐỘNG CHUYỂN ĐỔI** cho nhau (Ví dụ `NewState` gọi `order.setState(new PaidState())`). Trạng thái tự quyết định số phận của Context.

---

## 5. Interview Questions

**1. [Kiến Trúc] Trong State Pattern, việc quyết định chuyển sang State tiếp theo nên được đặt ở đâu: Nằm bên trong lớp Context (Order) hay nằm bên trong các lớp Concrete State (NewState, PaidState)?**
- **Giải thích**: Cả hai cách đều có thể. 
Nếu đưa logic chuyển State vào Context, Context lại phải chứa các lệnh `if-else` để xét điều kiện chuyển (Giảm lợi ích của Pattern). 
Cách tốt nhất (và phổ biến nhất) là để cho **Concrete State tự quyết định chuyển đổi** bằng cách truyền Context (chữ `this`) vào hàm của nó, ví dụ `state.pay(this)`. Bằng cách này, State hiện tại hoàn toàn tự trị, nó xử lý xong và gọi ngược lại `context.setState(nextState)`. Máy trạng thái FSM (Finite State Machine) hoạt động rất hoàn hảo. Nhược điểm duy nhất là các Concrete State bị phụ thuộc chặt (Tight Coupling) vào Context và biết về sự tồn tại của các State khác.

**2. [Mã Nguồn] Mặc dù State Pattern loại bỏ được switch-case, nhưng nó gây ra vấn đề Class Explosion (Bùng nổ số lượng lớp). Làm sao để tối ưu hóa nếu hệ thống có hàng ngàn Order chạy đồng thời, mỗi Order lại tự sinh ra các object State (như `new PaidState()`) gây lãng phí RAM?**
- **Giải thích**: Các object Concrete State (như `PaidState`, `ShippedState`) thường **KHÔNG chứa dữ liệu nội bộ (Stateless)**, chúng chỉ chứa các hàm xử lý logic. Vì vậy, ta không nên khởi tạo lại chúng bằng từ khóa `new` mỗi khi chuyển trạng thái. Hãy biến các Concrete State này thành **Singleton** (chỉ có 1 instance duy nhất trên toàn ứng dụng). Khi Order chuyển trạng thái, thay vì gọi `new PaidState()`, ta chỉ cần gán con trỏ `this.state = PaidState.getInstance()`. Bằng cách này, dù có 1 triệu Order chạy đồng thời, hệ thống vẫn chỉ tốn vài byte RAM cho các object State.

---

## 6. References & Cross References
- **See Also**: [264-Strategy-Pattern.md](264-Strategy-Pattern.md), [255-SOLID.md](255-SOLID.md) (OCP)
- **Concept**: Finite State Machine (FSM), Stateless Singleton.
