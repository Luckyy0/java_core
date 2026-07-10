```yaml
Difficulty: Easy
Prerequisites:
  - 254-Java-Design-Principles
  - 255-SOLID
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Giúp bạn ăn điểm khi review code thực tế)
Production Importance: High (Kĩ năng cốt lõi của Senior Developer)
Java Version:
  - All versions
```

# 275 - Mùi Thối Của Code (Code Smells) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong quá trình bảo trì phần mềm, đôi khi bạn nhìn vào một đoạn code và cảm thấy "có gì đó sai sai" nhưng không biết mô tả chính xác nó là lỗi gì (bởi vì code vẫn chạy đúng). Martin Fowler và Kent Beck gọi cảm giác đó là **Code Smells (Mùi thối của code)**.

Code smell không phải là Lỗi (Bug). Nó là **dấu hiệu cảnh báo** rằng thiết kế hệ thống đang bộc lộ điểm yếu, có thể dẫn đến nợ kỹ thuật (Technical Debt) khổng lồ trong tương lai.

Kết thúc bài học, bạn sẽ gọi tên được 5 nhóm Code Smells phổ biến nhất và cách nhận diện chúng ngay từ cái nhìn đầu tiên.

---

## 2. Nhóm 1: Bloaters (Kẻ Phình To)

Đây là những class, method hoặc dữ liệu phình to đến mức không thể kiểm soát.

**1. Long Method (Hàm quá dài)**
- *Dấu hiệu:* Một hàm dài hơn 20-30 dòng, chứa hàng đống vòng lặp và logic nghiệp vụ đan xen.
- *Nguyên nhân:* Lập trình viên lười tạo hàm mới.
- *Cách khử mùi:* Cứ mỗi lần bạn định viết một dòng Comment để giải thích đoạn code tiếp theo làm gì, hãy tách đoạn code đó ra thành một hàm mới (Extract Method).

**2. Large Class (Lớp khổng lồ / God Object)**
- *Dấu hiệu:* Class chứa hàng chục thuộc tính, dài hàng ngàn dòng. Nó biết mọi thứ và làm mọi thứ.
- *Nguyên nhân:* Vi phạm Single Responsibility Principle (SRP).
- *Cách khử mùi:* Tách nó ra thành các class nhỏ hơn (Extract Class / Extract Subclass).

**3. Long Parameter List (Danh sách tham số dài)**
- *Dấu hiệu:* `void createUser(String name, int age, String address, String phone, boolean isAdmin, Date dob)` (Hơn 3 tham số là bắt đầu có mùi).
- *Cách khử mùi:* Gói các tham số đó lại thành một đối tượng (ví dụ `UserDTO`).

**4. Data Clumps (Cục dữ liệu)**
- *Dấu hiệu:* Bạn luôn thấy 3 biến `street`, `city`, `zipCode` đi liền với nhau ở rất nhiều hàm khác nhau.
- *Cách khử mùi:* Gom 3 biến đó thành một Value Object là `Address` (Xem bài 259).

---

## 3. Nhóm 2: Object-Oriented Abusers (Lạm Dụng OOP)

Đây là các đoạn code áp dụng tính năng của Hướng đối tượng một cách nửa mùa hoặc sai nguyên tắc.

**1. Switch Statements (Câu lệnh Switch-case chằng chịt)**
- *Dấu hiệu:* Một câu lệnh `switch` chứa các điều kiện phức tạp nằm rải rác khắp nơi trong mã nguồn. 
- *Nguyên nhân:* Vi phạm Open/Closed Principle (OCP).
- *Cách khử mùi:* Chuyển nó thành Đa hình (Polymorphism) bằng State Pattern hoặc Strategy Pattern.

**2. Refused Bequest (Di sản bị từ chối)**
- *Dấu hiệu:* Lớp con kế thừa từ Lớp cha, nhưng nó không thèm dùng đến 90% các phương thức hoặc thuộc tính của lớp cha. Nó thường ném `UnsupportedOperationException`.
- *Nguyên nhân:* Lớp con thực chất KHÔNG PHẢI (IS-A) Lớp cha. Kế thừa sai mục đích. (Vi phạm Liskov Substitution Principle).
- *Cách khử mùi:* Thay thế Kế thừa (Inheritance) bằng Thành phần (Composition).

---

## 4. Nhóm 3: Change Preventers (Kẻ Cản Trở Thay Đổi)

Những mùi thối này khiến cho mỗi lần bạn muốn đổi một tính năng nhỏ, bạn phải đi sửa code ở hàng chục file khác nhau.

**1. Shotgun Surgery (Phẫu thuật bằng súng hoa cải)**
- *Dấu hiệu:* Bạn vừa thêm một loại Thuế mới, và bạn phải mở 5 class khác nhau (Order, Invoice, Report, Database) ra để gõ thêm đúng 1 dòng if. Code rải rác như đạn súng hoa cải.
- *Nguyên nhân:* Tính liên kết quá chặt (Tight Coupling) và Cohesion thấp. 1 Trách nhiệm bị chia ra nhiều class.
- *Cách khử mùi:* Gom những tính năng rải rác đó về chung 1 class duy nhất (Move Method / Move Field).

**2. Divergent Change (Thay đổi phân kỳ)**
- *Dấu hiệu:* Bất cứ khi nào bạn sửa thuật toán Tính toán, bạn phải mở file `Order` ra. Bất cứ khi nào bạn sửa UI in hóa đơn, bạn cũng phải mở file `Order` ra. File `Order` bị thay đổi vì quá nhiều lý do khác nhau.
- *Nguyên nhân:* Vi phạm SRP (Một class làm nhiều việc).
- *Cách khử mùi:* Tách lớp `Order` thành `OrderCalculator` và `OrderPrinter`.

*(Lưu ý: Shotgun Surgery là 1 nguyên nhân sửa nhiều class. Divergent Change là nhiều nguyên nhân sửa 1 class).*

---

## 5. Nhóm 4: Dispensables (Đồ Bỏ Đi)

Những thứ vô dụng, không có cũng không sao, chỉ làm rác mã nguồn.

**1. Comments (Ghi chú rác / Khử mùi xịt phòng)**
- *Dấu hiệu:* Hàm chứa một đoạn code rối rắm như canh hẹ, và tác giả viết một đoạn Comment dài 10 dòng ở trên cùng để giải thích nó làm gì.
- *Nguyên tắc:* Cố gắng viết code dễ hiểu đến mức không cần comment. "Don't comment bad code, rewrite it".

**2. Duplicate Code (Mã lặp lại)**
- *Dấu hiệu:* Ctrl+C, Ctrl+V ở 2 hàm khác nhau.
- *Hậu quả:* Vi phạm DRY. Khi sửa logic, sửa hàm này mà quên sửa hàm kia.
- *Cách khử mùi:* Extract Method, kéo phương thức đó lên lớp cha (Pull Up Method).

**3. Dead Code (Mã chết)**
- *Dấu hiệu:* Biến khai báo nhưng không dùng. Hàm private không ai gọi tới. Khối lệnh `if (false)` hoặc code nằm sau chữ `return`.
- *Cách khử mùi:* XÓA NGAY LẬP TỨC. Nếu sợ mất code, đã có Git lo. Đừng bao giờ Comment code lại rồi để đó.

---

## 6. Interview Questions

**1. [Lý Thuyết] Khái niệm "Primitive Obsession" (Ám ảnh nguyên thủy) là gì? Tại sao nó lại là một Code Smell?**
- **Giải thích**: Primitive Obsession là thói quen lạm dụng các kiểu dữ liệu nguyên thủy (int, string, double) để lưu trữ mọi thứ thay vì tạo ra các Class (Object) chuyên biệt. Ví dụ: Dùng `String phoneNumber` thay vì tạo `class PhoneNumber`, hay dùng `int status` thay vì `enum Status`. 
Nó là Code Smell bởi vì: (1) Nó không có ý nghĩa nghiệp vụ (Domain meaning). (2) Nó phát tán logic kiểm tra tính hợp lệ (Validation) đi khắp nơi. Thay vì hàm `PhoneNumber.isValid()`, bạn phải viết đoạn Regex kiểm tra số điện thoại ở 10 class khác nhau mỗi khi xài cái biến String đó.

**2. [Thực chiến] Bạn tìm thấy một Code Smell trong project hiện tại. Có phải lúc nào cũng nên lao vào Refactor (Cải tiến) nó ngay lập tức không?**
- **Giải thích**: KHÔNG. Có 3 trường hợp không nên refactor ngay:
  (1) Không có Unit Test bao phủ (Test Coverage thấp). Sửa code lúc này có nguy cơ gây ra Bug cho hệ thống đang chạy ổn định.
  (2) Dead Code / Tính năng bị bỏ đi: Đoạn code đó thối nhưng nó nằm ở tính năng không ai dùng tới nữa, hoặc sắp bị vứt bỏ ở phase sau. Việc dành thời gian sửa nó là lãng phí.
  (3) Hạn chót (Deadline) sát nút: Refactor là một khoản đầu tư dài hạn. Trong thời điểm cháy nhà, hãy để lại thẻ `// TODO: Refactor this smell` hoặc ghi vào backlog thay vì làm nổ tung cả ứng dụng trước giờ release.

---

## 7. References & Cross References
- **See Also**: [254-Java-Design-Principles.md](254-Java-Design-Principles.md), [276-Refactoring.md](276-Refactoring.md)
- **Books**: "Refactoring: Improving the Design of Existing Code" by Martin Fowler.
