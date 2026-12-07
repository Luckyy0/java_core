```yaml
Difficulty: Medium
Prerequisites:
  - 238-Lock-Elimination
  - 178-Synchronization
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Hay hỏi cùng Lock Elimination)
Production Importance: High (Giải thích tại sao synchronized loop có thể nhanh hơn expected)
Java Version:
  - Java 6+ (HotSpot JIT)
```

# 239 - Gộp Ổ Khóa (Lock Coarsening) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong bài 179, bạn đã học rằng **synchronized block nhỏ tốt hơn synchronized method lớn** (để giảm thời gian giữ lock). Nhưng có một ngoại lệ thú vị: khi bạn có nhiều synchronized blocks **liên tiếp nhau** trên cùng một object, JIT có thể **gộp chúng lại** thành một block lớn — **Lock Coarsening**.

---

## 2. Cơ Chế

```java
// Code bạn viết:
public void process(StringBuffer sb) {
    synchronized(sb) { sb.append("A"); }
    synchronized(sb) { sb.append("B"); }
    synchronized(sb) { sb.append("C"); }
}
```

**Điều này tốn kém**: Mỗi `synchronized` block = acquire lock + release lock + memory barrier. 3 blocks = 3 lần acquire/release!

**Sau Lock Coarsening, JIT biên dịch thành tương đương**:
```java
public void process(StringBuffer sb) {
    synchronized(sb) {
        sb.append("A");
        sb.append("B");
        sb.append("C");
    }
    // Chỉ 1 lần acquire/release!
}
```

Với vòng lặp:
```java
// Bạn viết:
for (int i = 0; i < 1000; i++) {
    synchronized(sb) { sb.append(data[i]); }
}

// JIT có thể coarsen thành:
synchronized(sb) {
    for (int i = 0; i < 1000; i++) {
        sb.append(data[i]);
    }
}
```

---

## 3. Khi Nào Lock Coarsening Không Áp Dụng?

1. Giữa các synchronized blocks có **side effects quan trọng** (không thể gộp vì thay đổi thứ tự execution).
2. Synchronized blocks trên **objects khác nhau** (hiển nhiên không gộp được).
3. Loop quá lớn — JIT cân nhắc trade-off giữa latency và throughput.

---

## 4. Cấu Hình

```bash
-XX:+EliminateLocks  # Bật cả Lock Elimination và Lock Coarsening (default ON)
```

---

## 5. Interview Questions

**1. [Mã Nguồn] Giải thích tại sao đoạn code sau dù có 1000 lần synchronized lại có thể nhanh hơn tưởng:**
```java
for (int i = 0; i < 1000; i++) {
    synchronized(stringBuffer) { stringBuffer.append(parts[i]); }
}
```
- **Giải thích**: JIT's Lock Coarsening có thể hoist synchronized block ra ngoài loop → chỉ 1 acquire/release thay vì 1000. Đây là lý do tại sao StringBuffer trong loop đôi khi không chậm hơn StringBuilder quá nhiều dù có synchronized. Tuy nhiên, cần benchmark thực tế vì JIT optimization không được đảm bảo trong mọi tình huống.

**2. [Kiến Trúc] Lock Coarsening có thể gây ra vấn đề gì về correctness không?**
- **Giải thích**: **Về mặt lý thuyết không**, vì JIT chỉ coarsen khi an toàn về mặt semantics. Nhưng về **performance**, Lock Coarsening có thể làm tăng thời gian giữ lock → tăng contention nếu nhiều threads tranh lock đó → paradoxically làm chậm trong multi-threaded scenarios. JIT thường đủ thông minh để cân nhắc điều này, nhưng trong edge cases, nó có thể gây unexpected behavior.

---

## 6. References & Cross References
- **See Also**: [238-Lock-Elimination.md](238-Lock-Elimination.md), [178-Synchronization.md](../10-Concurrency-Multithreading/178-Synchronization.md), [240-Inlining.md](240-Inlining.md)
