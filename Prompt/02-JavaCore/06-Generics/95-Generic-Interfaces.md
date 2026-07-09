```yaml
Difficulty: Medium
Prerequisites:
  - 93-Generic-Classes
  - 42-Interfaces
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: Extreme (Xương sống của kiến trúc Microservices và DAO/Repository Pattern)
Java Version:
  - Java 5
```

# 95 - Giao Diện Tổng Quát (Generic Interfaces) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Các Interface đóng vai trò là "Bản Hợp Đồng" trong Java. Nhưng nếu Bản Hợp Đồng đó bị đóng đinh cứng ngắc vào một kiểu dữ liệu duy nhất (ví dụ: `User`, `Product`), bạn sẽ phải viết hàng trăm hợp đồng giống hệt nhau cho hệ thống.
**Generic Interfaces (Giao diện tổng quát)** giải quyết triệt để vấn đề này. Nó cho phép Hợp đồng trở nên mềm dẻo, uyển chuyển, định nghĩa hành vi mà không cần quan tâm đến dữ liệu cụ thể.
Kết thúc bài này, bạn sẽ hiểu cách các thư viện vĩ đại như Spring Data JPA xây dựng cấu trúc `CrudRepository<T, ID>`, cách kế thừa (implement) một Generic Interface theo 2 trường phái khác nhau, và vì sao nó là công cụ sống còn của các Software Architect (Kiến trúc sư phần mềm).

## 2. Anatomy of a Generic Interface (Giải Phẫu Giao Diện)

**Cú pháp khai báo:**
```java
// Tham số kiểu <T> đi ngay sau tên Interface
public interface Repository<T> {
    void save(T entity);
    T findById(Long id);
    List<T> findAll();
}
```

- **Mục Đích (Purpose):** Tách bạch Hành Vi (Ví dụ: Thêm, Xóa, Sửa, Tìm kiếm) ra khỏi Đối Tượng Dữ Liệu. Code trên nói rằng: Bất cứ thứ gì cũng có thể lưu (save), nhưng là lưu cái gì thì để người lập trình tự quyết định.

## 3. Core Concept (2 Cách Kế Thừa Generic Interface)

Khi một Class quyết định ký hợp đồng với `Repository<T>`, nó có 2 con đường lựa chọn:

### Lựa chọn 1: Ký hợp đồng "Đích Danh" (Xác định kiểu cụ thể)
Lúc này, Class con sẽ MẤT ĐI tính Generic, nó trở thành một Class bình thường chuyên biệt cho một kiểu.

```java
// Xác định rõ ràng T là User
public class UserRepository implements Repository<User> {
    
    @Override
    public void save(User entity) {
        System.out.println("Lưu User vào bảng users: " + entity.getName());
    }

    @Override
    public User findById(Long id) {
        return new User(id, "John Doe");
    }

    @Override
    public List<User> findAll() {
        return new ArrayList<>();
    }
}
```

### Lựa chọn 2: Ký hợp đồng "Ủy Thác" (Tiếp tục giữ tính Generic)
Class con không thèm xác định `T` là gì, nó truyền quả bóng trách nhiệm `<T>` cho người khởi tạo ra nó.

```java
// Class con cũng mang <T> và truyền thẳng <T> đó lên cho cha
public class SqlRepository<T> implements Repository<T> {

    @Override
    public void save(T entity) {
        System.out.println("Tự động sinh lệnh INSERT INTO cho class: " + entity.getClass().getSimpleName());
    }

    @Override
    public T findById(Long id) {
        return null;
    }

    @Override
    public List<T> findAll() {
        return null;
    }
}

// Lúc dùng:
Repository<User> userRepo = new SqlRepository<>();
Repository<Product> productRepo = new SqlRepository<>();
```

## 4. Key Rules (Đa Tham Số Kiểu - Multiple Type Parameters)

Trong thực tế, một ID của Database có thể là `Long`, có thể là `String` (UUID), hoặc `Integer`. Thiết kế 1 chữ `<T>` là không đủ. Ta cần `ID`.

```java
// T là Entity, ID là kiểu của khóa chính
public interface CrudRepository<T, ID> {
    void save(T entity);
    T findById(ID id);
}

// Khi implement "Đích Danh":
public class OrderRepository implements CrudRepository<Order, String> {
    @Override
    public Order findById(String uuid) {
        // Tìm Order theo UUID kiểu String
        return new Order();
    }
    // ...
}
```
*Ghi chú:* Đây chính xác là cách Spring Data JPA thiết kế các Interface huyền thoại của họ.

## 5. Time & Space Complexity
Giống như Generic Classes, Interfaces cũng bị Trình biên dịch xóa xổ tham số kiểu vào thời điểm Runtime (Type Erasure).
- **Time/Space Overhead:** O(1). Không có độ trễ hay lãng phí RAM lúc chạy. Mọi chữ `<T>` trong Interface `Repository` sẽ biến thành `Object`.

## 6. Memory Impact (Triệt Tiêu Code Rác)
Nhờ Generic Interface, thay vì có 50 file `XXXRepository.class` khác nhau cho 50 bảng trong CSDL (Database) mà ruột hàm y hệt nhau, bạn chỉ cần 1 file `SqlRepository.class` duy nhất tải lên MetaSpace của JVM. Nó giải phóng bộ nhớ và khiến mã nguồn siêu sạch sẽ (DRY - Don't Repeat Yourself).

## 7. Execution Flow (Tại Runtime chuyện gì xảy ra?)
Khi bạn dùng: `Repository<User> userRepo = new SqlRepository<>();` và gọi `userRepo.findById(1L)`, mã máy sẽ chạy như thế nào?
1. Interface `Repository` và class `SqlRepository` sau khi biên dịch không hề biết về chữ `User`. Hàm `findById` trả về kiểu `Object`.
2. Trình biên dịch lén lút chèn một lệnh ép kiểu ở nơi bạn Hứng dữ liệu.
3. Bytecode thực tế chạy: `User user = (User) userRepo.findById(1L);`

## 8. Ứng Dụng Khủng Khiếp Của Generic Interfaces (JDK Core)

Hầu hết các Interface cốt lõi nhất của Java hiện đại đều là Generic Interface:
- **`Comparable<T>`**: Thay vì so sánh `Object`, Java 5 giúp ta so sánh chính xác `T`. (`public int compareTo(T o)`)
- **`Iterable<T>`**: Trả về `Iterator<T>` để duyệt bất cứ loại danh sách nào bằng vòng lặp for-each.
- **Toàn bộ hệ sinh thái Functional Programming (Java 8)**:
  - `Supplier<T>`: Hàm sinh ra đối tượng T (Không đầu vào, Đầu ra là T).
  - `Consumer<T>`: Hàm tiêu thụ đối tượng T (Đầu vào là T, Không đầu ra).
  - `Predicate<T>`: Hàm kiểm tra (Đầu vào là T, Trả về boolean).
  - `Function<T, R>`: Hàm biến đổi (Đầu vào là T, Biến thành R).

## 9. Interview Questions

**1. [Kiến Trúc] Khi tôi định nghĩa `class UserRepo implements CrudRepository<User, Long>`, chữ `User` và `Long` có bị xóa bởi Type Erasure không?**
- **Mục đích:** Bẫy kinh điển về Type Erasure.
- **Giải thích / Trả lời:** KHÔNG HẲN BỊ XÓA HẾT! Mặc dù bản thân class `CrudRepository` gốc vẫn bị dịch thành Object. Nhưng vì `UserRepo` là một Class có thật, và nó xác định ĐÍCH DANH kiểu kế thừa, Trình biên dịch sẽ DÀNH RA (Lưu lại) một siêu dữ liệu (Metadata) bên trong file `UserRepo.class` gọi là Signature Attribute. Thông qua Reflection (`getGenericInterfaces()`), bạn hoàn toàn CÓ THỂ ĐỌC ĐƯỢC chữ `User` và `Long` lúc Runtime. Đây là lỗ hổng lớn nhất (và hữu ích nhất) của Type Erasure!

**2. [Coding] Có thể tạo một Interface vừa Generic vừa là Functional Interface (Chỉ có 1 hàm trừu tượng) được không?**
- **Mục đích:** Kết nối kiến thức Java 8.
- **Giải thích / Trả lời:** Hoàn toàn được và rất mạnh. Ví dụ: `@FunctionalInterface public interface Transformer<T, R> { R transform(T input); }`. Nó kết hợp sự uyển chuyển của Generics và sự ngắn gọn của Lambda Expression.

**3. [Khái Niệm] Nếu tôi implements một Generic Interface nhưng QUÊN KHÔNG truyền tham số `<T>` thì sao? (Ví dụ: `class MyRepo implements Repository`)**
- **Mục đích:** Cảnh báo về Raw Types.
- **Giải thích / Trả lời:** Code vẫn sẽ biên dịch thành công (do tính tương thích ngược với Java 4), nhưng nó trở thành **Raw Type (Kiểu Thô)**. Hàm `save(T entity)` sẽ bị giáng cấp xuống thành `save(Object entity)`. Bạn đã vứt bỏ tấm lá chắn an toàn của Generics và có thể hứng chịu `ClassCastException` nếu truyền sai kiểu dữ liệu. Sẽ có Warning "Unchecked operation" hiện lên để cảnh báo bạn.

**4. [Design Pattern] Mẫu thiết kế nào hưởng lợi lớn nhất từ Generic Interfaces?**
- **Mục đích:** Tư duy hệ thống / System Design.
- **Giải thích / Trả lời:** **DAO (Data Access Object) Pattern** và **Repository Pattern**. Chúng dùng Generic Interfaces để tạo ra một BaseRepository chung cho thao tác C.R.U.D (Tạo, Đọc, Sửa, Xóa). Thay vì lặp code cho từng Entity, các Developer chỉ cần tạo interface con kế thừa Base và truyền T vào, giảm 80% lượng code Boilerplate thao tác với cơ sở dữ liệu.

**5. [Cú Pháp] Nếu Class cha là Generic, Class con kế thừa nó có bắt buộc phải giữ nguyên chữ `<T>` không? VD: Cha là `Repository<T>`, con là `class SqlRepo<E> implements Repository<E>`?**
- **Mục đích:** Hiểu về định danh biến.
- **Giải thích / Trả lời:** Hoàn toàn hợp lệ. Chữ `<T>` hay `<E>` chỉ là tên định danh (Placeholder). Khi class con dùng `<E>` và truyền `<E>` đó lên cho cha, Trình biên dịch sẽ hiểu "Bất cứ kiểu dữ liệu nào mà E đại diện, hãy đưa kiểu đó cho T của Cha". Nó giống như việc bạn truyền biến `x` vào hàm nhận tham số tên là `y`.

## 10. Exercises

- **Basic:** Tạo interface `Transformer<T, R>` với hàm `R transform(T input)`. Viết 1 class `StringToInt` implements đích danh interface này (`T`=String, `R`=Integer) giúp chuyển Chuỗi thành Chiều dài chuỗi.
- **Implementation:** Viết Generic Interface `Cache<K, V>` với 2 hàm `void put(K key, V value)` và `V get(K key)`. Sau đó viết class `MemoryCache<K, V>` implements nó, dùng 1 `HashMap<K, V>` nội bộ để lưu trữ.
- **Architecture (Khó):** (Mô phỏng Spring Data JPA). Tạo Base Interface `Repository<T, ID>`. Tạo class `AbstractRepository<T, ID>` implements Base Interface này, viết ruột hàm in ra Console "Saving entity". Cuối cùng tạo `UserRepository extends AbstractRepository<User, Long>`, và chỉ với 1 dòng khai báo đó, bạn có trong tay toàn bộ hàm lưu User!

## 11. References & Cross References
- **See Also:** [94-Generic-Methods.md](94-Generic-Methods.md), [42-Interfaces.md](../03-OOP/42-Interfaces.md).
- **Prerequisites:** [93-Generic-Classes.md](93-Generic-Classes.md).
- **Official Documentation:** [Generic Types & Interfaces (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/types.html).
