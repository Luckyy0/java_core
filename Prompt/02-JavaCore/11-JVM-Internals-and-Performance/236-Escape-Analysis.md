```yaml
Difficulty: Hard
Prerequisites:
  - 215-JIT-Compiler
  - 218-Java-Memory-Areas
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: High (Câu hỏi Senior/Principal - tại sao local var nhanh hơn instance var?)
Production Importance: High (Hiểu để viết JIT-friendly code)
Java Version:
  - Java 6+ (HotSpot JIT)
```

# 236 - Phép Thuật Thoát Xác (Escape Analysis) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bạn có biết rằng không phải mọi object trong Java đều được tạo ra trên **Heap**? JIT compiler có một phép thuật gọi là **Escape Analysis** — khả năng phân tích xem một object có "thoát" ra ngoài scope của method không. Nếu không thoát, JIT có thể tối ưu hóa cực mạnh.

Kết thúc bài học, bạn sẽ hiểu 3 mức độ "thoát" của object, tại sao Escape Analysis là nền tảng của Stack Allocation và Scalar Replacement, và cách viết code để tận dụng tối ưu hóa này.

---

## 2. Ba Mức Độ Escape

JIT phân loại objects theo mức độ "thoát" (escape):

### NoEscape (Không Thoát)
Object chỉ được dùng **trong method**, không truyền ra ngoài, không return:

```java
public int compute(int x, int y) {
    Point p = new Point(x, y);  // p KHÔNG thoát
    return p.x + p.y;           // Chỉ dùng locally
}
```

→ JIT có thể **loại bỏ hoàn toàn** object allocation (Scalar Replacement).

### ArgEscape (Thoát Qua Argument)
Object được truyền vào method khác nhưng method đó không giữ lại:

```java
public void process(Point p) {
    System.out.println(p.x); // print dùng p nhưng không lưu
}

public void compute() {
    Point p = new Point(1, 2);
    process(p);  // p thoát vào method nhưng không bị giữ
}
```

→ JIT có thể stack allocate hoặc partial optimization.

### GlobalEscape (Thoát Toàn Cầu)
Object được return, lưu vào static field, hoặc gán cho field của object khác:

```java
public Point createPoint() {
    return new Point(1, 2);  // p thoát ra ngoài method!
}
```

→ Object **phải** được allocate trên Heap. Không thể tối ưu.

---

## 3. Cơ Chế Phân Tích

JIT thực hiện **intra-procedural analysis** (phân tích trong method) và **inter-procedural analysis** (phân tích cross-method khi inline):

```java
// Với Escape Analysis + Inlining:
public int totalDistance(int x1, int y1, int x2, int y2) {
    Point a = new Point(x1, y1);  // Không thoát
    Point b = new Point(x2, y2);  // Không thoát
    
    // Sau khi Scalar Replacement, JIT có thể biến thành:
    // return Math.abs(x2 - x1) + Math.abs(y2 - y1);
    // Không có heap allocation nào cả!
    return Math.abs(b.x - a.x) + Math.abs(b.y - a.y);
}
```

---

## 4. Bật/Tắt và Kiểm Tra

```bash
# Bật (default): 
-XX:+DoEscapeAnalysis

# Tắt (để benchmark sự khác biệt):
-XX:-DoEscapeAnalysis

# Xem phân tích:
-XX:+PrintEscapeAnalysis  # Verbose, chỉ dùng debug
```

**Benchmark ví dụ** (JMH):
```
With EA:     ~2 ns/op   (no heap allocation)
Without EA:  ~15 ns/op  (GC pressure, heap allocation)
```

---

## 5. Giới Hạn Của Escape Analysis

- JIT chỉ phân tích được khi **method đã được JIT compiled** (threshold thường 10,000 invocations).
- Không phân tích được qua **reflection** hay **JNI calls**.
- **Polymorphism** (virtual dispatch) có thể làm JIT không biết chắc method nào được gọi → không inlining → không EA.
- Nếu method quá lớn (> 35 bytecodes mặc định), JIT không inline → mất cơ hội EA.

---

## 6. Interview Questions

**1. [Kiến Trúc] "Mọi object trong Java đều được allocate trên Heap." Câu này đúng không?**
- **Giải thích**: **Sai** (kể từ Java 6+). Với Escape Analysis và Stack Allocation/Scalar Replacement, JIT có thể hoàn toàn eliminate việc heap allocation cho NoEscape objects. Object "sống" dưới dạng scalar values trong registers hoặc trên JVM Stack. Câu nói đúng hơn là: "Mọi object được *khai báo* new, nhưng JIT có thể optimize away việc heap allocation."

**2. [Thực Chiến] Bạn viết code tạo nhiều small Point objects trong hot path. Làm sao biết JIT có đang áp dụng Escape Analysis không?**
- **Giải thích**: Cách 1: Dùng JMH benchmark với và không có `-XX:+DoEscapeAnalysis`, so sánh throughput và GC pressure (JMH có `-prof gc` để đo allocation rate). Cách 2: `jcmd <PID> VM.native_memory` xem allocation stats. Cách 3: `-XX:+PrintCompilation -XX:+PrintInlining` để xem JIT có inline method và áp dụng EA không.

---

## 7. References & Cross References
- **See Also**: [237-Scalar-Replacement.md](237-Scalar-Replacement.md), [240-Inlining.md](240-Inlining.md), [215-JIT-Compiler.md](215-JIT-Compiler.md)
- **JEP**: Project Valhalla (Value Types) — sẽ mở rộng Escape Analysis lên toàn bộ type system
