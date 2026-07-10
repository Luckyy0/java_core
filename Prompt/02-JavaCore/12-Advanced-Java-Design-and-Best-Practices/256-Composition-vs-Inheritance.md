```yaml
Difficulty: Medium
Prerequisites:
  - 02-OOP-Concepts
  - 254-Java-Design-Principles
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: High (Câu hỏi kinh điển kiểm tra tư duy thiết kế)
Production Importance: High (Hạn chế lỗi "Fragile Base Class")
Java Version:
  - All versions
```

# 256 - Cuộc Chiến Thiết Kế (Composition vs Inheritance) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong lập trình Hướng Đối Tượng (OOP), khi muốn tái sử dụng code của một class A trong class B, bạn có 2 vũ khí:
- **Inheritance (Kế thừa):** Class B kế thừa Class A. (Mối quan hệ `IS-A` / "Là một").
- **Composition (Thành phần):** Class B chứa một thực thể của Class A bên trong nó. (Mối quan hệ `HAS-A` / "Có một").

Suốt nhiều thập kỷ, kế thừa được tung hô như "chén thánh" của OOP. Nhưng Josh Bloch (Tác giả cuốn Effective Java) đã khuyên: **Item 18: Favor composition over inheritance** (Hãy ưu tiên Composition hơn là Inheritance).

Kết thúc bài học, bạn sẽ hiểu tại sao Inheritance lại nguy hiểm (Vấn đề Fragile Base Class), phân biệt rõ IS-A và HAS-A, và cách sử dụng Composition kết hợp với Delegation (Ủy quyền) để giải quyết bài toán tái sử dụng code một cách an toàn nhất.

---

## 2. Kế Thừa (Inheritance) - Con Dao Hai Lưỡi

Kế thừa (`extends`) là một cơ chế cực kỳ mạnh mẽ, nhưng nó có những nhược điểm chí mạng khiến việc bảo trì mã nguồn lớn trở thành ác mộng.

### Nhược điểm 1: Phá vỡ tính Đóng Gói (Breaks Encapsulation)
Lớp con phụ thuộc chặt chẽ vào chi tiết cài đặt của lớp cha.
```java
// Lớp cha (Người khác viết)
class CustomHashSet<E> extends HashSet<E> {
    private int addCount = 0;
    
    @Override
    public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    
    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c); // BUG CỰC NẶNG Ở ĐÂY!
    }
    public int getAddCount() { return addCount; }
}
```
**Giải thích BUG:**
Khi bạn gọi `addAll(List.of(A, B, C))`, `addCount` cộng 3. Nhưng trong lớp cha `HashSet`, hàm `addAll()` lại duyệt qua từng phần tử và gọi hàm `add()`! Do tính đa hình, hàm `add()` BỊ OVERRIDE của lớp con được gọi lại. Kết quả: `addCount` cộng thêm 3 nữa = 6 (Double count). Lớp con sụp đổ vì chi tiết cài đặt ngầm của lớp cha!

### Nhược điểm 2: Vấn đề Lớp Cha Mong Manh (Fragile Base Class)
Bạn viết một lớp con chạy ổn định. Ngày mai, người duy trì lớp cha thêm một phương thức mới có cùng tên (nhưng khác logic) vào lớp cha. Ứng dụng của bạn bỗng nhiên bị hỏng dù bạn không đụng một dòng code nào. Lớp con quá mỏng manh trước sự thay đổi của lớp cha.

### Nhược điểm 3: Chỉ cho phép Đơn Kế Thừa (Single Inheritance)
Trong Java, một class chỉ được extends 1 class duy nhất. Nếu bạn đã kế thừa từ `JFrame`, bạn không thể kế thừa từ `Thread` nữa. Mất đi sự linh hoạt.

---

## 3. Composition (Thành phần) - Kẻ Cứu Thế

Thay vì kế thừa (A IS-A B), hãy dùng Composition (A HAS-A B).
- Chứa lớp cũ như một biến thành viên (Thành phần - Composition).
- Viết các phương thức mới và uỷ quyền (Delegation) công việc cho biến thành viên đó.

**Sửa lại ví dụ CustomHashSet bằng Composition:**
```java
class CustomHashSet<E> { // KHÔNG extends HashSet nữa!
    private final Set<E> s; // HAS-A Set (Composition)
    private int addCount = 0;
    
    public CustomHashSet(Set<E> s) {
        this.s = s;
    }
    
    // Delegation (Ủy quyền): Gọi thẳng vào Set s
    public boolean add(E e) {
        addCount++;
        return s.add(e);
    }
    
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return s.addAll(c); // Sẽ không bị double count nữa! Vì s là HashSet gốc!
    }
    
    public int getAddCount() { return addCount; }
}
```

**Ưu điểm của Composition:**
- An toàn tuyệt đối: Không bị ảnh hưởng bởi chi tiết bên trong của Set (Bảo toàn Encapsulation).
- Linh hoạt Runtime: Trong constructor, bạn truyền vào `HashSet`, hay `TreeSet`, hay `LinkedHashSet` đều chạy tốt (Strategy Pattern). Nếu dùng kế thừa, code bị chết cứng lúc Compile time.

---

## 4. Vậy Khi Nào Nên Dùng Inheritance?

Không phải Inheritance vô dụng. Hãy chỉ dùng nó khi thỏa mãn các điều kiện khắt khe sau:

1. **Mối quan hệ "IS-A" (Là một) thực sự hợp lý theo thế giới thực.** (VD: Cat IS-A Animal).
2. **Lớp con muốn phơi bày toàn bộ API của lớp cha cho Client.** (Nếu lớp con chỉ muốn lấy một vài hàm của lớp cha để xài lén, HÃY DÙNG COMPOSITION).
3. **Lớp cha được thiết kế rõ ràng và có chủ đích cho việc kế thừa.** (Các class này thường là `abstract`, được comment kĩ càng về cách nó dùng các override methods nội bộ).

*Nguyên tắc vàng ở Java:* Lớp nào không được thiết kế cho kế thừa, hãy dán thẻ `final` cho nó (Ví dụ class `String` của Java là `final`).

---

## 5. Interview Questions

**1. [Lý Thuyết] Nguyên tắc "Favor composition over inheritance" có ý nghĩa gì? Lấy một ví dụ thực tế.**
- **Giải thích**: Nguyên tắc này khuyên rằng, khi muốn tái sử dụng code, hãy ưu tiên dùng kỹ thuật Composition (HAS-A) kết hợp với Delegation thay vì dùng Inheritance (IS-A) bằng `extends`. Lý do là Inheritance tạo ra sự phụ thuộc quá chặt (tight coupling) phá vỡ tính đóng gói, dễ gây lỗi Fragile Base Class. Ví dụ: Nếu muốn tạo một Stack từ một Vector. Nếu Stack extends Vector (như Java đời đầu làm), Stack sẽ kế thừa các hàm như `insertElementAt(index, item)`, cho phép chèn phần tử vào giữa Stack (Phá vỡ nguyên tắc LIFO của Stack!). Lẽ ra Stack nên dùng Composition (Chứa một biến `Vector` bên trong) và chỉ mở ra hàm `push()`, `pop()` để uỷ quyền cho Vector thực hiện.

**2. [Kiến Trúc] Trong Java, tại sao không hỗ trợ đa kế thừa (Multiple Inheritance) đối với Class, nhưng lại hỗ trợ với Interface? Dùng Composition có giải quyết được bài toán đa kế thừa không?**
- **Giải thích**: Java không hỗ trợ đa kế thừa Class để tránh "Diamond Problem" (Vấn đề hình kim cương). Nếu Class C kế thừa từ A và B, mà cả A và B đều có chung một method `run()` đã được cài đặt, trình biên dịch sẽ không biết C nên thừa kế hàm `run()` của A hay của B. Interface thì khác, trước Java 8, interface không có hàm cài đặt, C có thể implement A và B rồi tự viết đè hàm `run()` của chính C nên không có nhập nhằng. Bằng cách dùng **Composition**, một Class C có thể chứa cả biến của class A và biến của class B bên trong nó, rồi tùy ý ủy quyền (Delegate) method nào cho biến A hay biến B, hoàn toàn giải quyết được bài toán đa kế thừa một cách an toàn và tường minh.

---

## 6. References & Cross References
- **See Also**: [254-Java-Design-Principles.md](254-Java-Design-Principles.md), [255-SOLID.md](255-SOLID.md)
- **Books**: "Effective Java" (Item 18) by Joshua Bloch.
