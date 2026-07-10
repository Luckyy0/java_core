```yaml
Difficulty: Hard
Prerequisites:
  - 236-Escape-Analysis
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Câu hỏi phân biệt Senior Engineer giỏi)
Production Importance: High (Quyết định zero-allocation trong hot path)
Java Version:
  - Java 6+ (HotSpot JIT)
```

# 237 - Hủy Diệt Object (Scalar Replacement) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi Escape Analysis xác định một object là **NoEscape**, JIT áp dụng tối ưu hóa mạnh nhất: **Scalar Replacement** — hoàn toàn **xóa bỏ object** và thay thế các fields của nó bằng các biến local riêng lẻ (scalar variables).

Đây là lý do vì sao code Java được viết tốt có thể **không cấp phát bộ nhớ heap nào cả** dù bề ngoài có vẻ tạo ra nhiều objects.

---

## 2. Cơ Chế: Từ Object Về Scalars

```java
// Code bạn viết:
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

public int manhattan(int x1, int y1, int x2, int y2) {
    Point p1 = new Point(x1, y1);   // NoEscape
    Point p2 = new Point(x2, y2);   // NoEscape
    return Math.abs(p2.x - p1.x) + Math.abs(p2.y - p1.y);
}
```

**Sau Scalar Replacement, JIT biên dịch thành tương đương:**
```java
// JIT "viết lại" ngầm thành (pseudo-code):
public int manhattan(int x1, int y1, int x2, int y2) {
    // Không có new Point()!
    // p1.x → scalar_p1_x
    // p1.y → scalar_p1_y
    int scalar_p1_x = x1;
    int scalar_p1_y = y1;
    int scalar_p2_x = x2;
    int scalar_p2_y = y2;
    return Math.abs(scalar_p2_x - scalar_p1_x) + Math.abs(scalar_p2_y - scalar_p1_y);
}
// → Có thể tiếp tục được tối ưu thành một phép tính thuần túy
```

**Kết quả**: **Zero heap allocation**. Không có GC pressure. Hiệu năng của C!

---

## 3. Điều Kiện Để Scalar Replacement Hoạt Động

1. **Escape Analysis phải kết luận NoEscape**.
2. **Object phải là concrete type** (không phải interface/abstract class).
3. **JIT phải đã inline** các method liên quan (thường cần Inlining trước EA).
4. **Tất cả fields phải là primitive types hoặc cũng là NoEscape objects**.

---

## 4. Stack Allocation vs Scalar Replacement

| Kỹ thuật | Mô tả | Kết quả |
| :--- | :--- | :--- |
| **Stack Allocation** | Object được allocate trên Stack thay vì Heap | Vẫn là object, nhưng không dùng heap |
| **Scalar Replacement** | Object bị phá hủy hoàn toàn, fields → scalar vars | Không có object, không có allocation |

Scalar Replacement mạnh hơn Stack Allocation và thường là kết quả cuối cùng của EA+SR tối ưu.

---

## 5. Cấu Hình

```bash
# Bật (default):
-XX:+EliminateAllocations   # Cho phép Scalar Replacement

# Kiểm tra:
-XX:+PrintEliminateAllocations  # Verbose output (debug only)
```

---

## 6. Tác Động Thực Tế: Record Types (Java 16+)

Java Records là ứng cử viên hoàn hảo cho Scalar Replacement:

```java
record Point(int x, int y) {}

public double distance(int x1, int y1, int x2, int y2) {
    var p1 = new Point(x1, y1);  // Record, likely NoEscape
    var p2 = new Point(x2, y2);  // Record, likely NoEscape
    int dx = p2.x() - p1.x();
    int dy = p2.y() - p1.y();
    return Math.sqrt(dx*dx + dy*dy);  // Sau SR: zero allocation
}
```

Project Valhalla (Value Classes) đang đưa Scalar Replacement lên một tầng cao hơn — **guaranteed** zero-overhead abstraction.

---

## 7. Interview Questions

**1. [Mã Nguồn] Viết một class `Pair<A, B>` generic và cho biết liệu JIT có thể áp dụng Scalar Replacement không. Tại sao?**
- **Giải thích**: **Phụ thuộc vào type arguments và usage**. Nếu `A` và `B` là primitive types (boxed thành Integer/Long), JIT có thể SR sau khi xác định NoEscape. Với generic types, JIT cần thực hiện type specialization thông qua JIT compilation để biết concrete types. Nếu `Pair` được store vào collection (GlobalEscape) → không SR. Nếu chỉ dùng locally trong method → có khả năng SR cao.

**2. [Kiến Trúc] Project Valhalla "Value Classes" có liên quan gì đến Scalar Replacement?**
- **Giải thích**: Value Classes (JEP 401) là "by-value" types trong Java — giống primitive types nhưng có thể có methods. JVM **đảm bảo** chúng không có object identity và có thể luôn được flatten/scalarized. Đây là hình thức **compiler-guaranteed Scalar Replacement** — không cần JIT analysis, ngay từ type system đã đảm bảo. Cực kỳ phù hợp cho mathematical types (Point, Complex, Range...).

---

## 8. References & Cross References
- **See Also**: [236-Escape-Analysis.md](236-Escape-Analysis.md), [240-Inlining.md](240-Inlining.md)
- **Future**: Project Valhalla, JEP 401 (Value Classes)
