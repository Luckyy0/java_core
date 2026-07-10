```yaml
Difficulty: Medium
Prerequisites:
  - 02-OOP-Concepts
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: High (Bắt buộc phải biết khi phỏng vấn Senior/Architect)
Production Importance: Extreme (Nền tảng để code không biến thành đống rác sau 6 tháng)
Java Version:
  - All versions
```

# 254 - Cội Nguồn Của Kiến Trúc (Java Design Principles) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Viết code chạy được là kĩ năng của Junior. Viết code mà 6 tháng sau team khác vào đọc vẫn hiểu, dễ dàng thêm tính năng mới mà không sợ sập tính năng cũ, đó là kĩ năng của Senior.

Để làm được điều đó, bạn cần tuân theo các **Design Principles (Nguyên tắc thiết kế)**. Chúng không phải là Design Patterns (Mẫu thiết kế), mà là các triết lý cốt lõi, là "kim chỉ nam" dẫn đường cho mọi Patterns.

Kết thúc bài học, bạn sẽ thấm nhuần 4 triết lý vĩ đại: **KISS, DRY, YAGNI, SoC** và hai thước đo kiến trúc **Cohesion & Coupling**.

---

## 2. Các Triết Lý Cốt Lõi (Core Philosophies)

### 2.1. KISS (Keep It Simple, Stupid)
*Giữ cho mọi thứ đơn giản và dễ hiểu.*

**Vấn đề:** Các lập trình viên thường thích thể hiện kĩ năng bằng cách viết các đoạn code quá phức tạp, dùng đệ quy lồng nhau, hoặc áp dụng Design Pattern vào một bài toán có thể giải quyết bằng 2 dòng `if-else`.
**Giải pháp:** Mã nguồn càng đơn giản, càng ít lỗi, càng dễ bảo trì.
```java
// Vi phạm KISS (Cố tỏ ra nguy hiểm)
public boolean isEven(int n) {
    return (n & 1) == 0; // Dùng Bitwise an toàn nhưng khó đọc với người mới
}

// Tuân thủ KISS
public boolean isEven(int n) {
    return n % 2 == 0; // Ai đọc cũng hiểu
}
```

### 2.2. DRY (Don't Repeat Yourself)
*Đừng lặp lại chính mình.*

**Vấn đề:** Copy-paste một đoạn code (ví dụ: logic validate email) ở 5 file khác nhau. Khi quy tắc validate thay đổi, bạn phải sửa ở 5 chỗ. Quên 1 chỗ → Bug!
**Giải pháp:** Tách đoạn code dùng chung ra một method hoặc một class Utility. Đảm bảo mỗi một "tri thức" hoặc "logic" chỉ tồn tại duy nhất ở MỘT NƠI trong hệ thống.
*(Lưu ý: Đừng lạm dụng DRY. Nếu 2 đoạn code trông giống nhau nhưng phục vụ 2 nghiệp vụ hoàn toàn khác nhau, việc gộp chúng lại sẽ dẫn đến sự phụ thuộc tồi tệ - False duplication).*

### 2.3. YAGNI (You Aren't Gonna Need It)
*Bạn sẽ không cần tới nó đâu.*

**Vấn đề:** Bệnh "tưởng tượng" (Over-engineering). Đang làm chức năng Login bằng Email, nhưng tự tưởng tượng "biết đâu sau này sếp bắt Login bằng Google/Facebook", thế là đẻ ra hàng tá Interfaces, Abstract Classes, Factory phức tạp. 6 tháng sau dự án hủy bỏ, chả ai dùng tới đống code đó.
**Giải pháp:** Chỉ lập trình những gì yêu cầu HIỆN TẠI cần. Tương lai hãy để tương lai lo (miễn là code hiện tại áp dụng đúng nguyên tắc mở/đóng).

### 2.4. SoC (Separation of Concerns)
*Tách biệt các mối quan tâm.*

**Vấn đề:** Một class `OrderService` làm quá nhiều việc: Kết nối Database, Validate dữ liệu, Gọi API thanh toán, Gửi Email, Format JSON. Nó trở thành "God Object" dài 5000 dòng.
**Giải pháp:** Chia nhỏ hệ thống thành các phần riêng biệt, mỗi phần chỉ lo đúng 1 chức năng (Ví dụ: 3-Tier Architecture tách biệt Presentation Layer, Business Layer, Data Access Layer).

---

## 3. Thước Đo Kiến Trúc: Cohesion & Coupling

Bất kỳ hệ thống phần mềm tốt nào cũng phải hướng tới mục tiêu TỐI THƯỢNG: **High Cohesion, Low Coupling (Độ gắn kết cao, Độ phụ thuộc thấp).**

### 3.1. Cohesion (Độ Gắn Kết) - Hướng Tới "HIGH"
Cohesion đo lường mức độ liên quan giữa các phương thức (methods) và thuộc tính (fields) **BÊN TRONG 1 Class**.

- **Low Cohesion (Xấu):** Class `Utility` chứa các hàm `calculateTax()`, `sendEmail()`, `formatDate()`, `hashPassword()`. Rõ ràng chúng chả liên quan gì đến nhau.
- **High Cohesion (Tốt):** Tách ra thành `TaxCalculator`, `EmailSender`, `DateFormatter`. Trong class `EmailSender` chỉ chứa các hàm liên quan chặt chẽ đến việc gửi mail (`connectSmtp()`, `buildBody()`, `send()`).

### 3.2. Coupling (Độ Phụ Thuộc) - Hướng Tới "LOW"
Coupling đo lường mức độ phụ thuộc **GIỮA CÁC Class với nhau**.

- **Tight Coupling (Xấu):** Class A "biết" quá nhiều về nội bộ của Class B. Nếu sửa B, A lập tức báo lỗi compile.
```java
class OrderService {
    // Tight Coupling: Khởi tạo trực tiếp bằng từ khóa "new"
    // Nếu MySQLRepository đổi tên hàm, OrderService chết theo.
    // Không thể test OrderService nếu không có MySQL.
    private MySQLRepository db = new MySQLRepository(); 
}
```

- **Loose Coupling (Tốt):** Class A và B giao tiếp với nhau qua hợp đồng (Interface) thay vì implementation cụ thể.
```java
class OrderService {
    // Loose Coupling: Dựa vào Abstraction (Interface)
    // Ai đưa cái gì vào cũng được (Dependency Injection), miễn là thỏa mãn interface.
    private DatabaseRepository db;
    
    public OrderService(DatabaseRepository db) {
        this.db = db;
    }
}
```

---

## 4. Interview Questions

**1. [Lý Thuyết] Phân biệt giữa Design Principles (Nguyên tắc thiết kế) và Design Patterns (Mẫu thiết kế)?**
- **Giải thích**: 
  - **Design Principles** (như SOLID, DRY, KISS) là những triết lý, những lời khuyên mang tính định hướng, trừu tượng, không gắn với bất kì ngôn ngữ hay cấu trúc code cụ thể nào. Nó chỉ dẫn bạn MỤC TIÊU của một kiến trúc tốt.
  - **Design Patterns** (như Singleton, Factory, Observer) là những giải pháp cụ thể, đã được chứng minh và đóng gói sẵn để giải quyết các vấn đề lặp đi lặp lại. Patterns chính là công cụ để thực thi các Principles (Ví dụ: Dùng Strategy Pattern để thực thi nguyên tắc OCP trong SOLID).

**2. [Thực Chiến] Bạn thấy hai đoạn code ở tính năng Thanh toán và tính năng Hủy đơn hàng có chung một đoạn logic `if-else` tính phí dịch vụ giống hệt nhau. Dựa vào nguyên tắc DRY, bạn quyết định gom chúng lại thành 1 hàm dùng chung. Vài tháng sau, sếp yêu cầu: "Chỉ tăng phí dịch vụ khi Hủy đơn hàng, còn Thanh toán giữ nguyên". Việc gom chung của bạn giờ lại thành thảm họa. Bạn đã hiểu sai nguyên tắc DRY ở điểm nào?**
- **Giải thích**: Tôi đã nhầm lẫn giữa **Trùng lặp logic (True Duplication)** và **Trùng lặp ngẫu nhiên (False/Accidental Duplication)**. Nguyên tắc DRY nói về việc không lặp lại "Kiến thức/Nghiệp vụ" (Knowledge). Mặc dù code tính phí của Thanh toán và Hủy đơn ngẫu nhiên giống nhau ở thời điểm hiện tại, nhưng chúng phục vụ 2 luồng nghiệp vụ (Business concerns) hoàn toàn khác nhau, và có vòng đời thay đổi (Reason to change) khác nhau. Việc ép chúng vào chung một hàm đã vi phạm nguyên tắc SoC (Separation of Concerns), tạo ra Tight Coupling vô lý. Bài học: Thà để lặp code (WET - Write Everything Twice) còn hơn tạo ra sự trừu tượng sai lầm (Wrong Abstraction).

**3. [Kiến Trúc] "High Cohesion, Low Coupling". Hãy lấy một ví dụ thực tế trong đời sống để giải thích khái niệm này cho một người không biết lập trình.**
- **Giải thích**: 
  - **High Cohesion (Gắn kết cao trong nội bộ):** Giống như một cái Tivi. Mọi linh kiện bên trong Tivi (màn hình, loa, chip xử lý hình ảnh) đều hợp tác chặt chẽ với nhau để phục vụ ĐÚNG MỘT mục đích duy nhất: Phát hình ảnh và âm thanh. Tivi không chứa máy nướng bánh mì hay máy giặt bên trong.
  - **Low Coupling (Phụ thuộc thấp ra bên ngoài):** Tivi giao tiếp với Đầu đĩa DVD hoặc Cục phát Wifi thông qua một cổng HDMI chuẩn hóa (chính là Interface). Tivi không cần biết bên trong Đầu DVD hoạt động thế nào. Ngày mai bạn rút Đầu DVD ra, cắm máy PlayStation vào, Tivi vẫn hoạt động hoàn hảo. Đó là Low Coupling.

---

## 5. References & Cross References
- **See Also**: [255-SOLID.md](255-SOLID.md), [260-Dependency-Injection-Concept.md](260-Dependency-Injection-Concept.md)
- **Books**: "Clean Architecture" by Robert C. Martin (Uncle Bob), "The Pragmatic Programmer" by Andrew Hunt.
