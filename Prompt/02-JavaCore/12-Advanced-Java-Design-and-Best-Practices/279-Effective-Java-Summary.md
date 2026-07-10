```yaml
Difficulty: Hard
Prerequisites:
  - 02-OOP-Concepts
  - 254-Java-Design-Principles
Estimated Reading Time: 20 min
Estimated Practice Time: Life-time
Interview Frequency: Extreme (Câu hỏi "Bạn đã đọc sách Effective Java chưa?" là kinh điển)
Production Importance: Extreme (Kinh thánh của lập trình viên Java)
Java Version:
  - Tất cả các phiên bản (Bản Edition 3 bao phủ đến Java 9)
```

# 279 - Kinh Thánh Java (Effective Java Summary) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sách **"Effective Java"** của Joshua Bloch (một trong những kĩ sư trưởng thiết kế nên Java Core tại Sun Microsystems) được coi là cuốn "Kinh Thánh" mà bất kì lập trình viên Java Senior nào cũng phải nằm lòng. Sách không dạy cú pháp, sách dạy TƯ DUY TỐI ƯU.

Sách gồm 90 nguyên tắc (Items). Bài học này sẽ cô đọng lại 10 nguyên tắc cốt lõi, xương máu nhất, có giá trị ứng dụng cao nhất trong thực tế, giúp bạn né tránh những "cái bẫy" thiết kế được giăng sẵn trong Java.

Kết thúc bài học, bạn sẽ có cái nhìn bao quát về triết lý thiết kế của ngôn ngữ Java và cách trả lời các câu hỏi phỏng vấn cấp độ Senior.

---

## 2. Chương 2: Tạo và Hủy Đối Tượng (Creating & Destroying Objects)

**Item 1: Hãy cân nhắc dùng Static Factory Methods thay vì Constructors.**
- Đừng dùng `new User("admin", "123")`. Hãy dùng `User.createAdminUser("admin", "123")`.
- Lợi ích: Hàm Factory CÓ TÊN (giúp code dễ đọc), không bắt buộc phải luôn tạo object mới mỗi lần gọi (giúp Cache/Singleton), và có thể trả về các Lớp con (Subtype).

**Item 2: Dùng Builder Pattern khi có quá nhiều tham số khởi tạo (Xem bài 262).**

**Item 3: Biến class thành Singleton bằng Enum (Xem bài 263).**

**Item 8: Tránh dùng `finalizer` và `cleaner`.**
- Java tự động thu gom rác (Garbage Collection). Bạn không thể biết khi nào hàm `finalize()` bị gọi. Đôi khi nó KHÔNG BAO GIỜ bị gọi. Đừng bao giờ nhét logic đóng kết nối Database vào hàm `finalize()`. Hãy dùng khối `try-with-resources`.

---

## 3. Chương 3: Phương Thức Chung Của Mọi Lớp (Methods Common to All Objects)

Vì mọi Class trong Java đều kế thừa từ `java.lang.Object`, bạn phải ghi đè (Override) các hàm của nó một cách chuẩn mực.

**Item 10: Hãy tuân thủ hợp đồng nghiêm ngặt khi Override hàm `equals()`.**
- Nếu class là Value Object, bạn phải override `equals` (Xem bài 259). Hợp đồng của `equals` đòi hỏi: Phản xạ (Reflexive), Đối xứng (Symmetric), Bắc cầu (Transitive), và Nhất quán (Consistent). Viết sai hàm `equals`, class của bạn khi cho vào `HashSet` sẽ bị lỗi điên khùng.

**Item 11: LUÔN LUÔN override `hashCode()` khi override `equals()`.**
- Nếu 2 object được coi là `equals`, chúng PHẢI có cùng mã `hashCode`. Nếu bạn quên điều này, bạn gán object đó làm Khóa (Key) trong `HashMap`, object đó sẽ vĩnh viễn bị kẹt (lost) không thể lấy ra được (Xem bài 107).

---

## 4. Chương 4: Các Lớp và Giao Diện (Classes and Interfaces)

**Item 15: Cố gắng giới hạn tối đa quyền truy cập (Minimize Accessibility).**
- Đây là cốt lõi của tính Đóng gói (Encapsulation). Luôn bắt đầu mọi biến và hàm bằng `private`. Chỉ mở thành `package-private`, `protected` hoặc `public` khi có lý do chính đáng. Che giấu cấu trúc bên trong là chìa khóa để bảo trì phần mềm.

**Item 17: Hãy giảm thiểu Tính Thay Đổi (Minimize Mutability).**
- Lớp Bất biến (Immutable) dễ thiết kế, dễ sử dụng, an toàn khi đa luồng (Thread-safe) và không bao giờ gặp lỗi lạ. Luôn cố gắng đánh dấu class là `final` và các biến là `private final` (Xem bài 257).

**Item 18: Ưu tiên dùng Composition (Thành phần) thay vì Inheritance (Kế thừa).**
- Kế thừa (extends) vi phạm tính đóng gói. Lớp con phụ thuộc chặt chẽ vào chi tiết bên trong của Lớp cha. Khi lớp cha cập nhật, lớp con sụp đổ (Fragile Base Class). Hãy dùng Composition kết hợp với Delegation (Xem bài 256).

**Item 19: Hãy thiết kế và viết Tài liệu (Document) cho việc Kế thừa, nếu không làm được thì CẤM kế thừa.**
- Nếu class của bạn không sinh ra để được người khác kế thừa (ví dụ class Tiện ích), hãy dán chữ `final` cho nó để đóng chặt nó lại.

---

## 5. Chương 7: Cú Pháp và Hàm (Lambdas, Methods)

**Item 42: Ưu tiên dùng Lambda thay cho Anonymous Classes.**
- Đừng viết `new Runnable() { public void run() {...} }`. Hãy dùng `() -> {...}`.

**Item 50: Luôn tạo Bản Sao Phòng Thủ (Defensive Copies) khi cần thiết.**
- Client là kẻ thù. Bất kì tham số Mutable nào truyền vào class của bạn (như `Date`, `ArrayList`), hãy Clone nó trước khi sử dụng. Bất kì tham số Mutable nào bạn trả ra, hãy trả về bản Clone. Đừng làm lộ (Leak) nội tạng của class ra ngoài (Xem bài 258).

**Item 58: Ưu tiên dùng vòng lặp For-Each thay cho vòng lặp For truyền thống.**
- `for (Element e : list)` không chỉ ngắn hơn `for (int i=0; i<list.size(); i++)`, mà nó còn ngăn chặn hoàn toàn lỗi tràn viền (IndexOutOfBounds) và che giấu việc dùng Iterator.

---

## 6. Interview Questions

**1. [Kiến Trúc] (Từ Item 62 trong sách) Tại sao sách Effective Java lại khuyên "Tránh lạm dụng String" (Avoid strings where other types are more appropriate)?**
- **Giải thích**: String sinh ra để chứa văn bản. Nhưng nhiều lập trình viên quá lười biếng, dùng String để chứa mọi thứ:
  - Thay vì Enum, họ dùng String chứa trạng thái: `"NEW"`, `"PAID"`. -> Gây lỗi typo (chữ thường chữ hoa).
  - Thay vì Class, họ dùng String gộp dữ liệu: `String user = "Bob#18#hanoi"`. -> Lấy tuổi bằng cách `user.split("#")[1]` (Code thối, Dễ crash).
  - Thay vì Integer, họ để String cho giá trị số.
Lạm dụng String tước đi khả năng kiểm tra kiểu lúc Compile-time (Type-safety), tốn bộ nhớ (parsing) và gây rác mã nguồn. Hãy tạo Value Object!

**2. [Mã Nguồn] (Từ Item 1) Trong Java Core, bạn hãy liệt kê 2 hàm Static Factory Method rất nổi tiếng và cho biết tại sao người thiết kế thư viện lại không dùng Constructor `new`?**
- **Giải thích**: 
  - (1) `String.valueOf(...)`: Hàm này có thể nhận vào boolean, int, char, object. Tên của nó diễn đạt đúng mục đích "lấy giá trị chuỗi". Nếu dùng constructor `new String(int)`, nó không toát lên được ý nghĩa bằng.
  - (2) `EnumSet.of(a, b)` hoặc `List.of(1, 2, 3)`: Các hàm Factory này CÓ THỂ ĐỔI KIỂU TRẢ VỀ (Subtypes) dựa trên số lượng tham số. Ví dụ `EnumSet.of` trả về `RegularEnumSet` nếu kích thước nhỏ hơn 64, và `JumboEnumSet` nếu lớn hơn 64. Nếu dùng constructor `new EnumSet()`, bạn bị ép chết vào 1 class, không thể tối ưu hóa hiệu năng ngầm bằng việc thay đổi class con dưới gầm như Factory.

---

## 7. References & Cross References
- **See Also**: [256-Composition-vs-Inheritance.md](256-Composition-vs-Inheritance.md), [257-Immutability.md](257-Immutability.md), [258-Defensive-Copying.md](258-Defensive-Copying.md)
- **Books**: "Effective Java" (3rd Edition) by Joshua Bloch.
