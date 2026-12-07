```yaml
Difficulty: Medium
Prerequisites:
  - 93-Generic-Classes
  - 39-Interfaces
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: Extreme (Nền tảng của Collections, Functional Interfaces, Repository/DAO Pattern, Sealed ADTs)
Java Version:
  - Java 5 (Generic Interfaces)
  - Java 8 (`@FunctionalInterface` với Generics)
  - Java 17+ (`sealed` Generic Interfaces & Pattern Matching)
```

# 95 - Giao diện tổng quát (Generic Interfaces) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Interface trong Java định nghĩa bản hợp đồng hành vi mà các lớp triển khai phải tuân thủ. Nếu gắn cứng kiểu dữ liệu cụ thể (ví dụ `User`, `Product`) vào Interface, bạn sẽ phải lặp lại hàng chục Interface giống hệt nhau về cấu trúc. **Generic Interfaces** tách bạch phần hành vi khỏi kiểu dữ liệu cụ thể bằng tham số kiểu (`<T>`, `<T, ID>`).

Kết thúc bài học này, bạn sẽ nắm vững:
- Hai cách triển khai (implement) một Generic Interface (chỉ định kiểu cụ thể vs giữ nguyên tính Generic).
- Thiết kế đa tham số kiểu (`CrudRepository<T, ID>`).
- Vai trò của Generic Interfaces trong JDK chuẩn (`Comparable<T>`, `Iterable<T>`, `Function<T, R>`) và thiết kế hiện đại với **`sealed` Generic Interfaces (Java 17–21 LTS)** để mô hình hóa Algebraic Data Types (ADTs).

---

## 2. Cấu trúc khai báo và 2 cách triển khai

```java
public interface Repository<T> {
    void save(T entity);
    T findById(Long id);
    List<T> findAll();
}
```

Khi một class `implements` một Generic Interface, có 2 cách phổ biến:

### Cách 1: Chỉ định kiểu cụ thể (Concrete Type Implementation)
Lớp con cố định luôn kiểu `T` cho toàn bộ hợp đồng (tính generic kết thúc ở lớp con này):
```java
public class UserRepository implements Repository<User> {
    @Override
    public void save(User entity) {
        System.out.println("Lưu User: " + entity.getName());
    }

    @Override
    public User findById(Long id) {
        return new User(id, "Alice");
    }

    @Override
    public List<User> findAll() {
        return List.of();
    }
}
```
*(Lúc biên dịch, compiler giữ thông tin `Repository<User>` trong `Signature` attribute của `UserRepository.class` và tự động sinh **Bridge Method** — xem Bài 101 & 103 — để giữ nguyên đa hình sau Type Erasure).*

### Cách 2: Tiếp tục giữ tính Generic (Delegating Type Parameter)
Lớp con giữ tham số kiểu `<T>` và chuyển tiếp lên cho interface cha:
```java
public class InMemoryRepository<T> implements Repository<T> {
    @Override
    public void save(T entity) {
        System.out.println("Lưu entity thuộc lớp: " + entity.getClass().getSimpleName());
    }

    @Override
    public T findById(Long id) { return null; }

    @Override
    public List<T> findAll() { return List.of(); }
}

Repository<User> userRepo = new InMemoryRepository<>();
Repository<Product> productRepo = new InMemoryRepository<>();
```

---

## 3. Đa tham số kiểu & Giao diện chức năng (`@FunctionalInterface`)

Trong thực tế (như Spring Data JPA), kiểu khóa chính `ID` có thể là `Long`, `UUID`, hoặc `String`:
```java
public interface CrudRepository<T, ID> {
    void save(T entity);
    Optional<T> findById(ID id);
}

public class OrderRepository implements CrudRepository<Order, UUID> {
    @Override
    public void save(Order entity) { /* ... */ }

    @Override
    public Optional<Order> findById(UUID id) {
        return Optional.empty();
    }
}
```

Ngoài ra, hầu hết các giao diện quan trọng của JDK đều là Generic Interfaces:
- **`Comparable<T>`**, **`Comparator<T>`**, **`Iterable<T>`**, **`Collection<E>`**, **`Map<K, V>`**.
- Toàn bộ gói `java.util.function` (Java 8+): **`Predicate<T>`**, **`Consumer<T>`**, **`Supplier<T>`**, **`Function<T, R>`** — kết hợp Generics với Lambda Expressions.

---

## 4. `[Java 17–21 LTS]` Generic Sealed Interfaces & Algebraic Data Types (ADTs)

Từ Java 17 (chính thức `sealed` classes) và Java 21 (Pattern Matching for `switch`), kết hợp `sealed interface` với Generics và `record` tạo ra kiểu dữ liệu tổng hợp cực kỳ an toàn (Sum Types / Result Pattern) không cần dùng nhánh `default`:

```java
public sealed interface Result<T> permits Result.Success, Result.Failure {
    record Success<T>(T data) implements Result<T> {}
    record Failure<T>(String errorCode, String message) implements Result<T> {}
}

// Xử lý triệt để (Exhaustive switch) ở Java 21+:
String formatResult(Result<Integer> result) {
    return switch (result) {
        case Result.Success<Integer>(var val) -> "Thành công: " + val;
        case Result.Failure<Integer>(var code, var msg) -> "Lỗi " + code + ": " + msg;
    }; // Không cần default vì trình biên dịch biết Result<T> chỉ có đúng 2 subtype!
}
```

---

## 5. Time, Space, Memory & Execution Flow

- **Runtime Overhead:** Không phát sinh chi phí phụ ở runtime (`O(1)`). Mọi tham số kiểu trong định nghĩa Interface gốc được xóa về `Object` (hoặc bound).
- **Memory Impact:** Giảm số lượng file `.class` trùng lặp trong Metaspace khi dùng chung một implementation như `InMemoryRepository<T>`.
- **Bridge Methods trong Execution Flow:** Khi `UserRepository` triển khai `save(User)`, trình biên dịch sinh thêm một bridge method ẩn `save(Object)` gọi chuyển tiếp sang `save((User) obj)` để tương thích với bytecode `Repository.save(Object)`.

---

## 6. Interview Questions

**1. [Internal] Khi định nghĩa `class UserRepo implements CrudRepository<User, Long>`, thông tin `User` và `Long` có bị xóa hoàn toàn lúc runtime không?**
- **Mục đích của câu hỏi:** Phân biệt erasure trên instance và metadata trên class declaration.
- **Giải thích / Trả lời:** Không bị xóa hoàn toàn khỏi classfile. Dù thân interface bị erase về `Object`, khai báo kế thừa đích danh trên `UserRepo` vẫn được `javac` ghi lại trong thuộc tính **`Signature`** của file `UserRepo.class`. Nhờ vậy lúc runtime, các framework (như Spring Data JPA, Hibernate, Jackson) có thể dùng Reflection `UserRepo.class.getGenericInterfaces()` ép kiểu về `ParameterizedType` để lấy đúng `User.class` và `Long.class`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời tuyệt đối rằng "Type Erasure xóa sạch mọi thông tin Generics trong toàn bộ file `.class` nên không bao giờ đọc lại được lúc runtime".
- **Điểm cộng (Bonus / How to impress):** Chỉ ra giới hạn ngược lại: nếu khởi tạo `new InMemoryRepository<User>()`, tham số `User` trên instance đó mới thực sự bị xóa vì biến không tạo một lớp con kế thừa cụ thể.

**2. [Gotcha] Chuyện gì xảy ra nếu một lớp cố gắng `implements` cùng một Generic Interface hai lần với hai tham số kiểu khác nhau (ví dụ `class Foo implements Comparable<Foo>, Comparable<Bar>`)?**
- **Mục đích của câu hỏi:** Hiểu hậu quả trực tiếp của Type Erasure đối với kế thừa đa giao diện.
- **Giải thích / Trả lời:** **Lỗi biên dịch ngay lập tức (`interface Comparable cannot be inherited with different arguments`)!** Lý do là sau Type Erasure, cả `Comparable<Foo>` và `Comparable<Bar>` đều bị rút gọn thành cùng một raw interface `Comparable` với cùng phương thức `int compareTo(Object)`, dẫn tới xung đột chữ ký và không thể phân biệt bridge method ở runtime.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng Java cho phép implement cả hai vì trông `compareTo(Foo)` và `compareTo(Bar)` có vẻ là hai hàm overload khác tham số.
- **Điểm cộng (Bonus / How to impress):** Liên kết quy tắc này sang cả kế thừa gián tiếp: một lớp `Sub` cũng không thể `extends Base<String>` nếu `Sub` lại `implements GenericIfc<Integer>` mà cả hai cùng trỏ về một tổ tiên `GenericIfc` chung với type arguments khác nhau.

**3. [Coding] Có thể tạo một Interface vừa là Generic Interface vừa là `@FunctionalInterface` không?**
- **Mục đích của câu hỏi:** Kết nối Generics với Lập trình hàm từ Java 8+.
- **Giải thích / Trả lời:** Hoàn toàn hợp lệ và là nền tảng của gói `java.util.function` (như `Function<T, R>`, `Comparator<T>`). Điều kiện duy nhất của `@FunctionalInterface` là interface chỉ có **đúng một phương thức trừu tượng (SAM)** (chưa tính các phương thức `default`, `static`, hoặc phương thức trùng chữ ký public của `java.lang.Object`).
- **Sai lầm hay gặp (Điểm trừ):** Đếm cả các hàm `default` (như `andThen`, `compose` trong `Function<T, R>`) hay `equals(Object)` trong `Comparator<T>` và tưởng rằng interface đó không phải functional interface.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng dù functional interface mang tính generic, một **generic method đơn lẻ** bên trong interface không thể được cài đặt bằng biểu thức Lambda trong Java (Java không hỗ trợ cú pháp generic lambda `() -> <T> ...`); lambda chỉ gắn với tham số kiểu khai báo ở cấp độ interface.

**4. [Design] Khi viết lớp triển khai `class SqlRepo<E> implements Repository<E>`, tên tham số kiểu `<E>` ở lớp con có bắt buộc giống chữ `<T>` ở interface cha không?**
- **Mục đích của câu hỏi:** Hiểu đúng về phạm vi định danh của Type Parameter.
- **Giải thích / Trả lời:** Không bắt buộc. Tên tham số kiểu (`T`, `E`, `ENTITY`) chỉ mang tính cục bộ trong phạm vi khai báo của mỗi kiểu, tương tự tên tham số trong hàm. Điều quan trọng duy nhất là `<E>` của lớp con được truyền vào vị trí đối số của interface cha (`Repository<E>`). Tuy nhiên, để code dễ bảo trì, nên giữ quy ước đặt tên thống nhất và có ngữ nghĩa (như `<T, ID>`).
- **Sai lầm hay gặp (Điểm trừ):** Hiểu nhầm rằng chữ `T` có ý nghĩa toàn cục nên lớp con bắt buộc phải dùng đúng tên `T`.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới trường hợp lớp con vừa truyền tiếp kiểu cha vừa thêm ràng buộc chặt hơn: `class NumberRepo<N extends Number> implements Repository<N>` — hoàn toàn hợp lệ và hay dùng trong thiết kế thư viện.

**5. [Modern Java] Kết hợp `sealed` Generic Interface với `record` (Java 17–21+) mang lại lợi ích gì trong thiết kế hệ thống?**
- **Mục đích của câu hỏi:** Đánh giá khả năng áp dụng thiết kế hướng dữ liệu (Data-Oriented Programming) trong Java hiện đại.
- **Giải thích / Trả lời:** Cho phép mô hình hóa **Algebraic Data Types (Sum Types)** an toàn tuyệt đối (ví dụ `Result<T>` chỉ có `Success<T>` hoặc `Failure<T>`, hoặc `TreeNode<T>` chỉ có `Leaf<T>` hoặc `Branch<T>`). Khi dùng kèm `switch` Pattern Matching (Java 21), trình biên dịch tự động kiểm tra tính bao phủ (exhaustiveness): nếu về sau có ai thêm một subtype thứ ba vào `permits`, mọi câu lệnh `switch` thiếu xử lý trường hợp mới sẽ báo lỗi compile ngay lập tức.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `sealed interface` nhưng vẫn giữ nhánh `default -> ...` trong `switch`, vô tình che mất lỗi compile khi bổ sung biến thể mới.
- **Điểm cộng (Bonus / How to impress):** Phân tích sự kết hợp cùng **Record Patterns** (JEP 440) để bóc tách trực tiếp `case Result.Success<Order>(var order) when order.isPaid() -> ...`.

---

## 7. Exercises

- **Basic:** Tạo `@FunctionalInterface public interface Transformer<T, R> { R transform(T input); }` và triển khai lớp `StringLengthTransformer implements Transformer<String, Integer>`.
- **Implementation:** Xây dựng cặp `Generic` interface `Cache<K, V>` (`put`, `get`, `evict`) và lớp triển khai `InMemoryCache<K, V>` sử dụng `ConcurrentHashMap<K, V>` nội bộ.
- **Modern Java (`sealed` ADT):** Thiết kế `sealed interface ValidationResult<T>` với hai nhánh `record Valid<T>(T value)` và `record Invalid<T>(List<String> errors)`. Viết hàm xử lý kết quả bằng `switch` Pattern Matching (Java 21) không có nhánh `default`.

---

## 8. References & Cross References

- **See Also:** [94-Generic-Methods.md](94-Generic-Methods.md), [101-Bridge-Methods.md](101-Bridge-Methods.md), [26-Sealed-Classes.md](../02-Java-Language/26-Sealed-Classes.md).
- **Prerequisites:** [93-Generic-Classes.md](93-Generic-Classes.md), [39-Interfaces.md](../03-OOP/39-Interfaces.md).
- **Official Documentation:** [Generic Types (Oracle Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/generics/types.html)
