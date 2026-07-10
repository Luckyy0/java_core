```yaml
Difficulty: Basic
Prerequisites:
  - 218-Java-Memory-Areas
  - 234-OutOfMemoryError
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường hỏi cùng với OOM, recursion questions)
Production Importance: Medium (Ít gặp hơn OOM nhưng quan trọng khi debug)
Java Version:
  - Applicable to all Java versions
```

# 235 - Vực Thẳm Đệ Quy (StackOverflowError) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

`StackOverflowError` là người anh em của OOM nhưng ít được hiểu đúng hơn. Nó xảy ra khi JVM Stack của một thread bị lấp đầy bởi quá nhiều stack frames (method call frames).

Kết thúc bài học, bạn sẽ hiểu cấu trúc JVM Stack, tại sao đệ quy vô hạn gây SOE, và cách chuẩn đoán SOE trong production (thường do đệ quy vô tình).

---

## 2. Giải Phẫu JVM Stack

Mỗi thread Java có một **JVM Stack** riêng. Stack chứa các **Stack Frames**. Mỗi method call tạo ra một Stack Frame mới:

```
Thread Stack (mặc định 512KB - 1MB):
┌───────────────────────────────┐ ← Stack Pointer (top)
│  Frame: methodC()             │  ← Method call hiện tại
│  - Local variables            │
│  - Operand stack              │
│  - Return address             │
├───────────────────────────────┤
│  Frame: methodB()             │  ← Caller của methodC
│  - Local variables            │
│  - Operand stack              │
├───────────────────────────────┤
│  Frame: methodA()             │  ← Caller của methodB
│  ...                          │
├───────────────────────────────┤
│  Frame: main()                │  ← Entry point
└───────────────────────────────┘ ← Stack Base (bottom)
```

Khi stack đầy → JVM throw `StackOverflowError`.

---

## 3. Nguyên Nhân Phổ Biến

### Nguyên Nhân 1: Đệ Quy Thiếu Base Case

```java
// BUG: Không có base case!
public int factorial(int n) {
    return n * factorial(n - 1); // Chạy mãi mãi
}
```

**Fix**:
```java
public int factorial(int n) {
    if (n <= 1) return 1;  // Base case!
    return n * factorial(n - 1);
}
```

### Nguyên Nhân 2: Chu Kỳ Vô Tình (Circular Calls)

```java
class A {
    B b;
    public String toString() {
        return "A[" + b.toString() + "]"; // Gọi B.toString()
    }
}

class B {
    A a;
    public String toString() {
        return "B[" + a.toString() + "]"; // Gọi lại A.toString() → vòng tròn!
    }
}
```

**Đây là lỗi cực phổ biến** khi override `toString()` trong Bidirectional relationships (JPA/Hibernate entities).

### Nguyên Nhân 3: Đệ Quy Quá Sâu Hợp Lệ

Đôi khi đệ quy đúng logic nhưng input quá lớn:
```java
// Tính fibonacci đệ quy với n = 100000 → SOE
public long fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2); // Stack depth = n
}
```

**Fix**: Chuyển sang iteration hoặc tăng stack size:
```java
// Giải pháp 1: Iteration (tốt nhất)
public long fib(int n) {
    if (n <= 1) return n;
    long prev = 0, curr = 1;
    for (int i = 2; i <= n; i++) {
        long next = prev + curr;
        prev = curr;
        curr = next;
    }
    return curr;
}

// Giải pháp 2: Tăng stack size thread (nếu bắt buộc dùng recursion)
Thread thread = new Thread(null, () -> {
    System.out.println(fib(100000));
}, "deep-recursion-thread", 64 * 1024 * 1024); // 64MB stack
thread.start();
```

---

## 4. Cấu Hình Stack Size

```bash
# Điều chỉnh stack size mặc định cho tất cả threads
-Xss512k   # Default: 512KB (Linux) hoặc 1MB (Windows)
-Xss2m     # Tăng lên 2MB nếu có deep recursion hợp lệ
-Xss256k   # Giảm xuống nếu tạo nhiều threads (tiết kiệm memory)
```

**Trade-off**: 
- Tăng `-Xss` → mỗi thread chiếm nhiều RAM hơn → với 1000 threads, 1MB/thread = 1GB RAM chỉ cho stacks.
- Giảm `-Xss` → ít RAM hơn nhưng dễ SOE hơn.

---

## 5. Chẩn Đoán SOE Trong Production

```bash
# SOE thường kèm theo full stack trace:
Exception in thread "main" java.lang.StackOverflowError
    at com.example.A.toString(A.java:5)
    at com.example.B.toString(B.java:5)
    at com.example.A.toString(A.java:5)  ← Lặp lại!
    at com.example.B.toString(B.java:5)  ← Circular calls!
    ... (repeating 500+ times)
```

Pattern lặp đi lặp lại trong stack trace = circular call hoặc infinite recursion.

---

## 6. Interview Questions

**1. [Mã Nguồn] Tại sao `StackOverflowError` là `Error` (không phải `Exception`)? Có nên catch nó không?**
- **Giải thích**: `StackOverflowError` extends `Error` (không phải `RuntimeException`) vì nó biểu thị một **fatal JVM condition** — khi stack đầy, JVM thường không thể tiếp tục chạy bình thường. Về lý thuyết, bạn có thể catch nó (`catch (StackOverflowError e)`) vì Java cho phép catch cả `Error`, nhưng **không nên** vì: (1) Stack vẫn có thể còn đầy sau khi catch, (2) JVM state có thể không consistent, (3) Nên fix root cause thay vì catch.

**2. [Thực Chiến] Trong JPA/Hibernate, tại sao các entities với bidirectional relationships thường gây SOE khi gọi `toString()` hoặc serialize JSON?**
- **Giải thích**: Entity A có `@OneToMany List<B>`, Entity B có `@ManyToOne A`. Khi `A.toString()` gọi `B.toString()` (để in field B), và `B.toString()` gọi lại `A.toString()` (để in field A) → vòng tròn vô hạn → SOE. Giải pháp: Dùng `@JsonManagedReference`/`@JsonBackReference` với Jackson, hoặc tránh in/serialize bidirectional relationships, hoặc dùng DTO pattern.

**3. [Kiến Trúc] Phân biệt `StackOverflowError` xảy ra ở JVM Stack và `OutOfMemoryError: unable to create new native thread`. Cả hai đều liên quan đến stack/threads nhưng khác gì nhau?**
- **Giải thích**: `SOE`: Xảy ra bên **trong** một thread đang chạy — stack của thread đó đầy (quá nhiều stack frames từ deep recursion). **Thread vẫn sống nhưng method call bị reject**. `OOM unable to create native thread`: Xảy ra khi **tạo thread mới** — OS không thể cấp memory cho thread stack mới (đã hết process memory hoặc OS thread limit). **Thread mới không được tạo**.

---

## 7. References & Cross References
- **See Also**: [234-OutOfMemoryError.md](234-OutOfMemoryError.md), [218-Java-Memory-Areas.md](218-Java-Memory-Areas.md)
- **Common Pattern**: Bidirectional JPA entity relationships, Jackson serialization cycles
