# Comparable (`java.lang.Comparable<T>`)

> **Mức độ:** Cơ bản đến Trung cấp | **Phiên bản Java:** Java 1.2+ (chuẩn hóa Generics từ Java 5+)

---

## 1. Tổng quan và bài toán cốt lõi

Một số loại dữ liệu mang sẵn một thứ tự tự nhiên mặc định rõ ràng (Natural Ordering): số nguyên tăng dần, ngày tháng theo trục thời gian, chuỗi theo thứ tự từ điển. Java cung cấp interface `java.lang.Comparable<T>` (nằm trong gói `java.lang` chứ không phải `java.util`) để lớp tự định nghĩa quy tắc so sánh mặc định đó thông qua một phương thức duy nhất:

```java
public interface Comparable<T> {
    int compareTo(T o);
}
```

Khi một lớp cài đặt `Comparable<T>`, nó tự động tương thích mà không cần truyền thêm bộ so sánh ngoài với:
- `Collections.sort(list)`, `list.sort(null)`, `Arrays.sort(array)`
- `Stream.sorted()`
- `TreeSet<T>`, `TreeMap<T, V>`, `ConcurrentSkipListSet<T>`, `PriorityQueue<T>`

---

## 2. Cách cài đặt `compareTo(T o)` chuẩn xác

### 2.1. Quy ước giá trị trả về

Lời gọi `this.compareTo(other)` phải trả về:
- **Số nguyên âm (`< 0`):** Khi `this` đứng trước (nhỏ hơn) `other`.
- **`0`:** Khi `this` ngang hàng (bằng nhau về thứ tự) với `other`.
- **Số nguyên dương (`> 0`):** Khi `this` đứng sau (lớn hơn) `other`.
- Ném `NullPointerException` nếu `other == null` (khác với `equals(null)` trả về `false`).

### 2.2. Ví dụ chuẩn thực tế: Luôn dùng `*.compare(...)` thay vì phép trừ

```java
import java.util.Objects;

public final class Version implements Comparable<Version> {
    private final int major;
    private final int minor;
    private final int patch;

    public Version(int major, int minor, int patch) {
        this.major = major;
        this.minor = minor;
        this.patch = patch;
    }

    @Override
    public int compareTo(Version other) {
        Objects.requireNonNull(other, "other version must not be null");
        // Dùng Integer.compare thay vì (this.major - other.major) để tránh tràn số
        int majorDiff = Integer.compare(this.major, other.major);
        if (majorDiff != 0) {
            return majorDiff;
        }
        int minorDiff = Integer.compare(this.minor, other.minor);
        if (minorDiff != 0) {
            return minorDiff;
        }
        return Integer.compare(this.patch, other.patch);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Version that)) return false;
        return major == that.major && minor == that.minor && patch == that.patch;
    }

    @Override
    public int hashCode() {
        return Objects.hash(major, minor, patch);
    }
}
```

Với số thực dấu phẩy động (`double`, `float`), **tuyệt đối không tự viết phép trừ rồi ép kiểu `(int)`** (vì `0.9 - 0.1` sau ép kiểu bị cắt thành `0` làm mất sự phân biệt, chưa kể giá trị `NaN` và `Infinity`), mà phải dùng `Double.compare(a, b)` hoặc `Float.compare(a, b)`.

---

## 3. Hợp đồng toán học và mối liên hệ với `equals()`

Theo đặc tả Javadoc của `Comparable`, phương thức `compareTo` bắt buộc tuân thủ 3 tính chất của quan hệ thứ tự toàn phần:
1. **Phản đối xứng (Antisymmetry):** `sgn(x.compareTo(y)) == -sgn(y.compareTo(x))` (và nếu một bên ném ngoại lệ thì bên kia cũng phải ném ngoại lệ).
2. **Bắc cầu (Transitivity):** Nếu `x.compareTo(y) > 0` và `y.compareTo(z) > 0` thì `x.compareTo(z) > 0`.
3. **Đồng đẳng (Congruence):** Nếu `x.compareTo(y) == 0` thì với mọi `z`, `sgn(x.compareTo(z)) == sgn(y.compareTo(z))`.

### Khuyến nghị quan trọng: Nhất quán với `equals()` (*Consistent with equals*)

Hợp đồng của `Comparable` **rất khuyến nghị** (dù không bắt buộc về mặt trình biên dịch):

`(x.compareTo(y) == 0) == (x.equals(y))`

**Tại sao điều này quan trọng?**
Các tập hợp dựa trên bảng băm (`HashSet`, `HashMap`) dùng `equals()` để kiểm tra trùng lặp, còn các tập hợp sắp xếp (`TreeSet`, `TreeMap`) lại dùng `compareTo() == 0`!
- **Ví dụ kinh điển ngay trong JDK (`java.math.BigDecimal`):**
  - `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` trả về **`false`** (vì khác nhau ở `scale` là 1 so với 2).
  - `new BigDecimal("1.0").compareTo(new BigDecimal("1.00"))` trả về **`0`** (cùng giá trị số học 1).
  - Hệ quả: Nếu thêm cả `"1.0"` và `"1.00"` vào `HashSet`, kích thước là **2**; nhưng nếu thêm vào `TreeSet`, phần tử thứ hai bị coi là trùng nên kích thước chỉ là **1**!

---

## 4. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Phân biệt `Comparable` và `Comparator`? Khi nào nên cài đặt `Comparable` trên một lớp?
- **Mục đích của câu hỏi:** Đánh giá khả năng phân định trách nhiệm giữa hành vi nội tại của đối tượng và chiến lược sắp xếp bên ngoài.
- **Giải thích / Trả lời:** `Comparable<T>` nằm trong `java.lang`, được chính lớp `T` triển khai để mô tả **thứ tự tự nhiên duy nhất, hiển nhiên** của đối tượng (ví dụ `Money` theo mệnh giá, `Version` theo số phiên bản, `LocalDate` theo ngày). `Comparator<T>` nằm trong `java.util`, tách rời khỏi lớp `T` để phục vụ nhiều cách sắp xếp khác nhau tùy màn hình/nghiệp vụ hoặc cho lớp thư viện ngoài không thể chỉnh sửa mã nguồn. Không nên gán `Comparable` cho một đối tượng mà khái niệm "lớn hơn/nhỏ hơn tự nhiên" không rõ ràng (ví dụ lớp `User`: theo `id`, theo `name`, hay theo `createdAt`?).
- **Sai lầm hay gặp (Điểm trừ):** Cố ép mọi entity nghiệp vụ như `User` hay `Order` implements `Comparable` theo một trường tùy tiện, khiến người đọc code khác dễ hiểu nhầm khi dùng trong `TreeSet` hoặc `sorted()`.
- **Điểm cộng:** Chỉ rõ `Comparator` luôn thắng thế khi truyền tường minh vào `Collections.sort(list, comparator)` hoặc `new TreeMap<>(comparator)`, ngay cả khi lớp phần tử đã implements `Comparable`.

### Câu hỏi 2: Vì sao viết `return this.id - other.id;` trong `compareTo` là thói quen nguy hiểm?
- **Mục đích của câu hỏi:** Kiểm tra sự cẩn trọng đối với biên giá trị số nguyên (`Integer.MIN_VALUE`, `Integer.MAX_VALUE`) và `long`/`double`.
- **Giải thích / Trả lời:** Phép trừ hai số nguyên có dấu trong Java có thể tràn số (integer overflow). Nếu `this.id = -2_000_000_000` và `other.id = 2_000_000_000`, biểu thức `this.id - other.id` tràn khỏi giới hạn 32-bit `[-2^31, 2^31 - 1]` và cho ra kết quả **dương**, kết luận sai rằng số âm lớn hơn số dương và phá vỡ tính bắc cầu của Timsort. Với `long` thì thậm chí còn không ép thẳng về `int` an toàn được. Giải pháp chuẩn là luôn dùng `Integer.compare(this.id, other.id)` hoặc `Long.compare(...)`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ chỉ số âm ít gặp trong ID tự tăng dương nên dùng phép trừ cho gọn — vẫn sai nếu ID bằng `0` trừ số âm, hoặc khi dùng làm `Comparator` cho chênh lệch thời gian/nhiệt độ/số dư.
- **Điểm cộng:** Giải thích luôn bẫy tương tự với `double`: `(int) (0.9 - 0.1)` bị làm tròn về `0`, làm `compareTo` tưởng hai số khác nhau là bằng nhau!

### Câu hỏi 3: Điều gì xảy ra nếu đưa một đối tượng KHÔNG triển khai `Comparable` vào `new TreeSet<>()` hoặc gọi `Collections.sort(list)`?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về kiểm tra kiểu tĩnh (compile-time) so với kiểm tra lúc chạy (runtime) của các cấu trúc cây trong Java.
- **Giải thích / Trả lời:**
  - `Collections.sort(List<T> list)` có ràng buộc generic `<T extends Comparable<? super T>>` ngay ở chữ ký phương thức, nên trình biên dịch sẽ **báo lỗi biên dịch (compile-time error)** ngay lập tức nếu `T` không triển khai `Comparable`.
  - Ngược lại, `new TreeSet<MyObj>()` (constructor không tham số) **vẫn biên dịch thành công** vì lý do tương thích ngược từ trước Java 5 khi cho phép truyền `Comparator` hoặc các phần tử cùng tự triển khai `Comparable`. Tuy nhiên, ngay khi gọi `treeSet.add(new MyObj())` lúc chạy (thậm chí ngay phần tử đầu tiên trong các bản JDK hiện đại để fail-fast), JVM ép kiểu sang `Comparable` và ném **`ClassCastException`** tại runtime.
- **Sai lầm hay gặp (Điểm trừ):** Đoán cả `TreeSet` lẫn `Collections.sort` đều báo lỗi biên dịch giống nhau, hoặc tưởng `TreeSet` chỉ báo lỗi từ phần tử thứ 2 trở đi (thực tế `TreeMap.put` kiểm tra ngay phần tử đầu tiên khi root còn `null` bằng `Comparable<? super K> k = (Comparable<? super K>) key; k.compareTo(key);`).
- **Điểm cộng:** Nắm được chi tiết `TreeMap`/`TreeSet` ép kiểu tự so sánh ngay ở phần tử đầu tiên để phát hiện lỗi sớm thay vì đợi đến phần tử thứ hai.

### Câu hỏi 4: Thứ tự tự nhiên (`Comparable`) mặc định của một `enum` trong Java hoạt động như thế nào?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức sâu về `java.lang.Enum` và rủi ro bảo trì khi sắp xếp bằng `enum`.
- **Giải thích / Trả lời:** Lớp cha trừu tượng `java.lang.Enum<E>` triển khai `Comparable<E>` với phương thức `compareTo` được đánh dấu **`final`** (không thể override!), hoạt động bằng cách so sánh trực tiếp giá trị **`ordinal()`** — tức thứ tự hằng số được khai báo trong mã nguồn `enum` (`return this.ordinal - other.ordinal;`, an toàn vì `ordinal >= 0`).
- **Sai lầm hay gặp (Điểm trừ):** Tưởng có thể override `compareTo()` ngay trong `enum`, hoặc tưởng `enum` được sắp xếp mặc định theo tên chữ cái (`name()`).
- **Điểm cộng:** Nếu cần sắp xếp `enum` theo một trường nghiệp vụ (như mức độ ưu tiên hoặc tên hiển thị), ta không sửa được `compareTo()` nên phải viết `Comparator` (ví dụ `Comparator.comparing(Priority::name)`).

### Câu hỏi 5: Vì sao hợp đồng `Comparable` khuyên `compareTo == 0` nên nhất quán với `equals()`, và hậu quả cụ thể nếu vi phạm trên `TreeSet`/`TreeMap` là gì?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về sự khác biệt hợp đồng giữa `Set`/`Map` chuẩn và `SortedSet`/`SortedMap`.
- **Giải thích / Trả lời:** Đặc tả tổng quát của `Set` và `Map` phát biểu rằng hai khóa/phần tử bằng nhau được xác định qua `equals()`. Nhưng `TreeSet` và `TreeMap` dùng `compareTo()` để duy trì cây tìm kiếm nhị phân và phát hiện trùng lặp. Nếu `a.compareTo(b) == 0` mà `a.equals(b) == false` (như trường hợp `BigDecimal("1.0")` vs `"1.00"`), tập hợp sẽ hành xử trái ngược nhau giữa `HashSet` (giữ 2 phần tử) và `TreeSet` (giữ 1 phần tử), dễ gây lỗi logic khó đoán khi lập trình viên đổi hiện thực từ `HashSet` sang `TreeSet` qua cùng interface `Set`.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `TreeSet` cũng gọi `equals()` sau khi so sánh `compareTo()`.
- **Điểm cộng:** Biết trường hợp ngoại lệ có chủ đích ngay trong JDK chuẩn là `BigDecimal`, và cách khắc phục khi cần giữ độ chính xác hiển thị mà vẫn so giá trị hoặc khi cần tie-breaker.

---

## 5. Bài tập thực hành (Exercises)

1. **Cài đặt `Comparable` an toàn cho `Employee`:** Tạo lớp `Employee(String department, int level, String name)` triển khai `Comparable<Employee>` sao cho sắp xếp theo `department` tăng dần, cùng phòng ban thì `level` giảm dần, cùng `level` thì `name` tăng dần; đồng thời cài đặt `equals()` và `hashCode()` nhất quán hoàn toàn với `compareTo()`.
2. **Thí nghiệm `BigDecimal` trong `HashSet` vs `TreeSet`:** Tạo hai đối tượng `BigDecimal("2.5")` và `BigDecimal("2.50")`, thêm vào một `HashSet` và một `TreeSet`, sau đó in kích thước của cả hai để quan sát trực tiếp sự không nhất quán giữa `equals` và `compareTo`.
3. **Thử nghiệm `TreeSet` với lớp không có `Comparable`:** Thử tạo một `TreeSet<Object>` rồi thêm một đối tượng bình thường (không implements `Comparable`) ngay ở phần tử đầu tiên để quan sát `ClassCastException`, sau đó sửa lại bằng cách truyền `Comparator` vào constructor của `TreeSet`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Comparable<T>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html)
- Xem thêm: [equals() và hashCode()](../03-OOP/45-Equals-HashCode.md), [Comparator](88-Comparator.md), [TreeSet](69-TreeSet.md), [TreeMap](73-TreeMap.md)
