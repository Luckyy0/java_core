```yaml
Difficulty: Medium
Prerequisites:
  - 178-Thread-Safety-Issues
  - 260-Dependency-Injection-Concept
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: High (Bắt buộc phải viết code chuẩn xác trên bảng trắng)
Production Importance: High (Rất dễ gây lỗi Memory Leak và Thread-safety)
Java Version:
  - Java 5+
```

# 263 - Kẻ Độc Tài (Singleton Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

**Singleton Pattern** là mẫu thiết kế đảm bảo một lớp (Class) chỉ có **DUY NHẤT MỘT** thể hiện (Instance) trong toàn bộ vòng đời ứng dụng và cung cấp một điểm truy cập toàn cục tới nó.

Nghe thì có vẻ đơn giản, nhưng để viết một Singleton an toàn 100% trong môi trường đa luồng (Multi-threading) lại là câu hỏi hóc búa nhất trong các buổi phỏng vấn Java. 

Kết thúc bài học, bạn sẽ nắm được 4 cách viết Singleton từ tồi đến tốt nhất, hiểu được lỗ hổng Double-Checked Locking, và tại sao Singleton lại bị coi là một **Anti-Pattern** (Mẫu phản diện) trong kiến trúc hiện đại.

---

## 2. 4 Cách Viết Singleton (Từ Cổ Chí Kim)

### Cách 1: Eager Initialization (Khởi tạo sớm)
```java
public class EagerSingleton {
    // Khởi tạo ngay khi ClassLoader tải lớp này lên RAM
    private static final EagerSingleton INSTANCE = new EagerSingleton();
    
    // Khóa Constructor không cho ai gọi new()
    private EagerSingleton() {}
    
    public static EagerSingleton getInstance() {
        return INSTANCE;
    }
}
```
**Ưu điểm:** Cực kì an toàn với Đa luồng.
**Nhược điểm:** Tốn RAM! Dù không ai gọi hàm `getInstance()`, đối tượng vẫn bị sinh ra và nằm đó choán chỗ.

### Cách 2: Lazy Initialization & Double-Checked Locking
Chỉ khởi tạo khi có người gọi lần đầu tiên.
```java
public class LazySingleton {
    // BẮT BUỘC phải có volatile để chống instruction reordering
    private static volatile LazySingleton instance;
    
    private LazySingleton() {}
    
    public static LazySingleton getInstance() {
        if (instance == null) { // Check lần 1 (Không cần lock để chạy nhanh)
            synchronized (LazySingleton.class) { // Khóa cả class
                if (instance == null) { // Check lần 2 (Đảm bảo chỉ 1 thread lọt vào)
                    instance = new LazySingleton();
                }
            }
        }
        return instance;
    }
}
```
**Ưu điểm:** Khởi tạo muộn (Lazy), an toàn đa luồng.
**Nhược điểm:** Viết quá dài dòng, dễ quên chữ `volatile` là ăn đòn.

### Cách 3: Bill Pugh Singleton (Static Inner Class) - Khuyên Dùng
Lợi dụng cơ chế của ClassLoader: Lớp lồng tĩnh (Static Nested Class) sẽ KHÔNG được tải vào bộ nhớ cho đến khi nó được gọi lần đầu tiên.
```java
public class BillPughSingleton {
    private BillPughSingleton() {}
    
    // Lớp này chỉ load khi hàm getInstance() được gọi
    private static class SingletonHelper {
        private static final BillPughSingleton INSTANCE = new BillPughSingleton();
    }
    
    public static BillPughSingleton getInstance() {
        return SingletonHelper.INSTANCE;
    }
}
```
**Ưu điểm:** Lazy load hoàn hảo, Thread-safe 100% do ClassLoader quản lý, code cực kì thanh lịch không cần `synchronized`.

### Cách 4: Enum Singleton (Tuyệt Đối Bất Tử) - Effective Java Khuyên Dùng
Tất cả 3 cách trên đều có thể bị phá vỡ (bị sinh ra 2 object) bởi **Reflection** (Hacker dùng mã ngầm mở khóa private constructor) hoặc **Serialization** (Ghi ra file rồi đọc lại). Chỉ có Enum là miễn nhiễm.
```java
public enum EnumSingleton {
    INSTANCE; // Đây chính là một object Singleton!
    
    public void doSomething() {
        System.out.println("Doing something...");
    }
}
// Cách dùng: EnumSingleton.INSTANCE.doSomething();
```
**Ưu điểm:** Chống lại được cả Reflection và Serialization.

---

## 3. Lời Nguyền Anti-Pattern

Dù Enum Singleton rất hoàn hảo, nhưng trong kiến trúc hiện đại, người ta coi việc TỰ VIẾT Singleton là một **Anti-Pattern (Mẫu thiết kế XẤU)**. Tại sao?

1. **Che Giấu Phụ Thuộc (Hidden Dependencies):** Bất kì class nào cũng có thể gọi `EnumSingleton.INSTANCE` một cách lén lút. Người đọc code không thể biết class A phụ thuộc vào class B nếu chỉ nhìn vào Constructor.
2. **Kẻ Thù Của Unit Test:** Singleton duy trì trạng thái TOÀN CỤC (Global state). Nếu Test Case 1 thay đổi trạng thái của Singleton, Test Case 2 chạy sau sẽ nhận trạng thái rác và bị fail. Bạn không thể Mock (làm giả) một Singleton dễ dàng được.
3. **Vi Phạm SRP (Single Responsibility Principle):** Lớp Singleton vừa phải lo việc nghiệp vụ của nó, vừa phải tự quản lý vòng đời khởi tạo (tự `new` chính nó) -> Ôm đồm 2 việc.

---

## 4. Giải Pháp Hiện Đại: Spring IoC

Ngày nay, chúng ta dùng **Dependency Injection (DI)** (Bài 260).
Bạn thiết kế class bình thường, KHÔNG dùng private constructor, KHÔNG chứa biến tĩnh (static).
Bạn giao class đó cho Spring. Spring sẽ TỰ ĐỘNG chỉ khởi tạo nó đúng 1 lần (Singleton Bean) và tiêm nó cho bất kì ai cần. 

Lúc này, class vẫn là Singleton trong ngữ cảnh ứng dụng, nhưng vẫn cực kì dễ Test và tuân thủ SOLID.

---

## 5. Interview Questions

**1. [Mã Nguồn] Trong kỹ thuật Double-Checked Locking, nếu bạn bỏ quên từ khóa `volatile` ở biến `instance`, điều tồi tệ nhất có thể xảy ra là gì?**
- **Giải thích**: Nếu không có `volatile`, trình biên dịch JIT và CPU có quyền **Reorder Instructions (Sắp xếp lại thứ tự lệnh)** để tối ưu tốc độ. Câu lệnh `instance = new LazySingleton();` bản chất gồm 3 bước: (1) Cấp phát bộ nhớ, (2) Chạy constructor để gán dữ liệu, (3) Trỏ con trỏ `instance` vào vùng nhớ đó. 
Bởi vì reordering, bước 3 có thể xảy ra TRƯỚC bước 2! Lúc này con trỏ `instance != null` nhưng object vẫn là một vùng nhớ "rỗng" chưa chạy xong constructor. Đúng lúc đó, Thread B nhảy vào hàm `getInstance()`, check thấy `instance != null` nên nó lấy luôn cái object "rỗng" đó ra xài và ném ra lỗi `NullPointerException` cực kì khó hiểu. Từ khóa `volatile` ngăn chặn hành vi reordering này (Memory Barrier).

**2. [Thực Chiến] Làm sao Hacker có thể dùng Java Reflection để phá vỡ Singleton (ví dụ cách Bill Pugh), và làm sao để ngăn chặn nó?**
- **Giải thích**: Bằng Reflection, hacker có thể làm điều sau:
```java
Constructor<BillPughSingleton> constructor = BillPughSingleton.class.getDeclaredConstructor();
constructor.setAccessible(true); // Phá vỡ khóa private
BillPughSingleton instance2 = constructor.newInstance(); // Tạo ra instance thứ 2!
```
Để ngăn chặn, ta phải sửa mã nguồn của lớp Singleton, vứt ném lỗi ở Constructor nếu instance đã tồn tại:
```java
private BillPughSingleton() {
    if (SingletonHelper.INSTANCE != null) {
        throw new RuntimeException("Cannot create multiple instances!");
    }
}
```
Hoặc dùng Enum Singleton, vì đặc tả của Java cấm dùng Reflection để khởi tạo Enum.

---

## 6. References & Cross References
- **See Also**: [260-Dependency-Injection-Concept.md](260-Dependency-Injection-Concept.md)
- **Books**: Effective Java (Item 3: Enforce the singleton property with a private constructor or an enum type).
