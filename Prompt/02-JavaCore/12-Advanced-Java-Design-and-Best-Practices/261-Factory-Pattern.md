```yaml
Difficulty: Medium
Prerequisites:
  - 255-SOLID
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: High (Cơ bản của Design Pattern)
Production Importance: High (Giấu chi tiết khởi tạo đối tượng phức tạp)
Java Version:
  - All versions
```

# 261 - Xưởng Sản Xuất (Factory Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong Java, để tạo ra một đối tượng, ta dùng từ khóa `new`. Nhưng nếu việc tạo ra đối tượng đó yêu cầu logic quá phức tạp (if-else để chọn class), việc vứt đống logic `new` đó rải rác khắp code client sẽ vi phạm OCP (Nguyên tắc Đóng/Mở).

**Factory Pattern** sinh ra để đóng gói (encapsulate) logic khởi tạo. Nó là mẫu thiết kế thuộc nhóm **Creational (Khởi tạo)** nổi tiếng nhất của GoF (Gang of Four).

Kết thúc bài học, bạn sẽ phân biệt được 3 cấp độ của Factory: Simple Factory, Factory Method, và Abstract Factory.

---

## 2. Vấn Đề Khi Tự "Lắp Ráp" Bằng Tay

Giả sử bạn cần khởi tạo dịch vụ vận chuyển.
```java
// Logic sinh ra đối tượng bị trộn lẫn vào Client Code
public class OrderService {
    public void processOrder(String type) {
        Transport transport = null;
        if (type.equals("TRUCK")) {
            transport = new TruckTransport();
            ((TruckTransport) transport).checkTirePressure(); // Cài đặt lằng nhằng
        } else if (type.equals("SHIP")) {
            transport = new ShipTransport();
        }
        
        transport.deliver();
    }
}
```
**Lỗi:** Khi công ty thêm đường Hàng Không (AIR), bạn phải nhảy vào sửa class `OrderService`. (Vi phạm OCP).

---

## 3. Cấp độ 1: Simple Factory (Xưởng Đơn Giản)

Dồn đống `if-else` dơ bẩn đó vào một class chuyên biệt gọi là Xưởng (Factory). 
*(Lưu ý: Simple Factory không phải là 1 pattern chuẩn của GoF, nhưng nó được xài nhiều nhất).*

```java
public class TransportFactory {
    // Hàm tĩnh (Static Method) chuyên làm nhiệm vụ sinh đối tượng
    public static Transport createTransport(String type) {
        if (type.equals("TRUCK")) return new TruckTransport();
        else if (type.equals("SHIP")) return new ShipTransport();
        throw new IllegalArgumentException("Unknown type");
    }
}

// Client giờ cực kì sạch sẽ
public class OrderService {
    public void processOrder(String type) {
        Transport transport = TransportFactory.createTransport(type);
        transport.deliver();
    }
}
```
*Nhược điểm:* Khi thêm Hàng Không, bạn vẫn phải sửa cái class `TransportFactory`. Vẫn vi phạm nhẹ OCP, nhưng ít ra đã giấu được nó khỏi Client.

---

## 4. Cấp độ 2: Factory Method (Phương Thức Xưởng)

Đây mới là Pattern thật sự của GoF. Thay vì dồn mọi thứ vào 1 class tĩnh (Simple Factory), ta định nghĩa một **Interface Xưởng**, và để **Lớp Con (Subclass)** tự quyết định sẽ khởi tạo Class nào.

```java
// Interface Xưởng
public interface TransportFactory {
    Transport createTransport(); // Factory Method
}

// Xưởng sản xuất xe tải
public class TruckFactory implements TransportFactory {
    @Override
    public Transport createTransport() {
        return new TruckTransport(); 
    }
}

// Xưởng sản xuất tàu thủy
public class ShipFactory implements TransportFactory {
    @Override
    public Transport createTransport() {
        return new ShipTransport();
    }
}
```

Bây giờ, nếu muốn thêm Hàng Không, bạn tạo một class mới `AirFactory`. Không đụng 1 dòng code nào của `TruckFactory` hay Client! Hoàn toàn tuân thủ OCP.

---

## 5. Cấp độ 3: Abstract Factory (Xưởng Trừu Tượng)

Factory Method giải quyết việc sinh ra 1 ĐỐI TƯỢNG (Ví dụ: 1 chiếc Xe Tải).
**Abstract Factory** giải quyết việc sinh ra một **GIA ĐÌNH (Family) CÁC ĐỐI TƯỢNG** liên quan với nhau.

*Ví dụ:* Game chiến thuật có Hệ "Người" và Hệ "Quái". Hệ Người xây NhàNgười và QuânNgười. Hệ Quái xây NhàQuái và QuânQuái. Chúng không được lẫn lộn.

```java
// Interface của Xưởng Trừu Tượng
public interface RaceFactory {
    Unit createUnit();
    Building createBuilding();
}

// Xưởng Hệ Người (Đảm bảo chỉ sinh ra đúng bộ của Người)
public class HumanFactory implements RaceFactory {
    public Unit createUnit() { return new HumanSoldier(); }
    public Building createBuilding() { return new HumanCastle(); }
}

// Xưởng Hệ Quái
public class OrcFactory implements RaceFactory {
    public Unit createUnit() { return new OrcGrunt(); }
    public Building createBuilding() { return new OrcCave(); }
}

// Chạy game
RaceFactory myFactory = new HumanFactory(); // Thay bằng OrcFactory nếu người chơi chọn Orc
Unit u = myFactory.createUnit();
Building b = myFactory.createBuilding();
// u và b vĩnh viễn tương thích với nhau!
```

---

## 6. Interview Questions

**1. [Lý Thuyết] Sự khác biệt cốt lõi giữa Factory Method và Abstract Factory là gì?**
- **Giải thích**: 
  - **Factory Method** sử dụng cơ chế **Kế thừa (Inheritance)**. Nó có một phương thức tạo đối tượng (create) và phó mặc quyền quyết định sinh ra đối tượng nào cho các Lớp Con (Subclasses). Nó chỉ tập trung vào việc tạo ra MỘT loại sản phẩm duy nhất.
  - **Abstract Factory** sử dụng cơ chế **Thành phần (Composition)**. Nó cung cấp một interface để sinh ra một TẬP HỢP (Family) các đối tượng có liên quan chặt chẽ với nhau (Ví dụ GUI Mac vs GUI Windows) mà không cần chỉ định rõ lớp cụ thể. Abstract Factory bản thân nó thường chứa nhiều Factory Method bên trong.

**2. [Mã Nguồn] Trong JDK có rất nhiều lớp áp dụng Factory Pattern. Hãy kể tên một vài ví dụ phổ biến và cho biết nó thuộc loại Factory nào.**
- **Giải thích**: 
  - `java.util.Calendar.getInstance()`: Đây là một ví dụ của Simple Factory (Static Factory Method). Tùy thuộc vào Locale truyền vào, nó sẽ sinh ra `BuddhistCalendar`, `JapaneseImperialCalendar` hay `GregorianCalendar`.
  - Phương thức `iterator()` của giao diện `java.lang.Iterable`: Đây là một ví dụ của Factory Method kinh điển. Collection (như ArrayList, HashSet) đóng vai trò là "Factory" sinh ra các đối tượng Iterator (như Itr của ArrayList, hay KeyIterator của HashSet).
  - `java.sql.Connection.createStatement()`: Đây cũng là Factory Method.

---

## 7. References & Cross References
- **See Also**: [260-Dependency-Injection-Concept.md](260-Dependency-Injection-Concept.md), [255-SOLID.md](255-SOLID.md)
- **Books**: Design Patterns: Elements of Reusable Object-Oriented Software (GoF).
