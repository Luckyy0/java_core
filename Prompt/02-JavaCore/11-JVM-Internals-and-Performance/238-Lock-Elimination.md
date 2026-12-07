```yaml
Difficulty: Medium
Prerequisites:
  - 236-Escape-Analysis
  - 178-Synchronization
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: High (Cặp đôi với Lock Coarsening, hỏi nhiều về synchronized performance)
Production Importance: High (Giải thích tại sao synchronized đôi khi gần như free)
Java Version:
  - Java 6+ (HotSpot JIT)
```

# 238 - Khóa Biến Mất (Lock Elimination) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Một trong những hiểu lầm phổ biến nhất: **"Dùng `synchronized` luôn luôn tốn kém"**. Điều này chỉ đúng một phần.

JIT compiler có thể **hoàn toàn loại bỏ** (`eliminate`) các locks không cần thiết thông qua kỹ thuật **Lock Elimination** — một tối ưu hóa dựa trên Escape Analysis.

---

## 2. Cơ Chế: Khi Nào Lock Bị Xóa?

Nếu một object được `synchronized` trên đó là **thread-local** (NoEscape) → không có thread nào khác có thể access nó → **lock hoàn toàn vô nghĩa** → JIT xóa bỏ lock.

```java
// Code bạn viết:
public String buildString(String[] parts) {
    StringBuffer sb = new StringBuffer();  // StringBuffer có synchronized methods!
    for (String part : parts) {
        sb.append(part);  // synchronized method call
    }
    return sb.toString();  // synchronized method call
}
```

**Phân tích**: `sb` là **NoEscape** (chỉ dùng locally, return là String không phải StringBuffer). Vì vậy JIT có thể:
1. Nhận ra: không thread nào khác có thể access `sb`.
2. **Xóa toàn bộ synchronized overhead** của StringBuffer.
3. Kết quả: `StringBuffer` trong method local này **nhanh như StringBuilder** (không có sync).

---

## 3. Ví Dụ Thực Tế: Vector vs ArrayList

```java
// Vector có synchronized methods, ArrayList thì không
// Nhưng trong method local:
public int sumVector(int[] data) {
    Vector<Integer> v = new Vector<>();  // NoEscape
    for (int d : data) v.add(d);        // synchronized - sẽ bị eliminate!
    int sum = 0;
    for (int x : v) sum += x;
    return sum;
}

// JIT có thể optimize thành hiệu năng tương đương ArrayList
// vì tất cả synchronized locks đều bị eliminate!
```

---

## 4. Cấu Hình

```bash
-XX:+EliminateLocks   # Default ON
-XX:-EliminateLocks   # Tắt để benchmark

# Xem locks bị eliminate:
-XX:+PrintEliminateLocks  # Debug only
```

---

## 5. Giới Hạn

- Chỉ hoạt động khi object là **NoEscape** theo Escape Analysis.
- Nếu object được pass vào method khác không được inline → JIT không chắc chắn → không eliminate.
- `synchronized(this)` trong instance method: `this` thường là **ArgEscape hay GlobalEscape** → **KHÔNG** bị eliminate.

---

## 6. Interview Questions

**1. [Thực Chiến] Tại sao `StringBuffer` trong Java thường có hiệu năng tương đương `StringBuilder` dù có synchronized methods?**
- **Giải thích**: Trong hầu hết use cases, `StringBuffer` được tạo ra locally trong một method và không escape ra ngoài. JIT's Lock Elimination nhận ra điều này và **xóa bỏ toàn bộ synchronized overhead**. Kết quả: hiệu năng tương đương StringBuilder. Tuy nhiên, nếu StringBuffer được dùng across threads (shared state), Lock Elimination sẽ không áp dụng và synchronized overhead có ý nghĩa thực sự.

**2. [Kiến Trúc] Lock Elimination chỉ áp dụng cho `synchronized`. Nó có áp dụng cho `ReentrantLock` không?**
- **Giải thích**: **Không**, Lock Elimination của JIT **chỉ** biết về `synchronized` (intrinsic locks) vì đây là JVM primitive. `ReentrantLock` là Java library code — JIT không có kiến thức đặc biệt về nó để eliminate. Đây là một lý do khác (ngoài flexibility) tại sao `synchronized` đôi khi outperform `ReentrantLock` trong một số microbenchmarks — EA + Lock Elimination có thể làm synchronized gần như free.

---

## 7. References & Cross References
- **See Also**: [239-Lock-Coarsening.md](239-Lock-Coarsening.md), [236-Escape-Analysis.md](236-Escape-Analysis.md), [178-Synchronization.md](../10-Concurrency-Multithreading/178-Synchronization.md)
