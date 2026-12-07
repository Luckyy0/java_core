# Comparator (`java.util.Comparator<T>`)

> **Mức độ:** Cơ bản đến Trung cấp | **Phiên bản Java:** Java 1.2+ (nâng cấp mạnh thành Functional Interface từ Java 8+)

---

## 1. Tổng quan và bài toán cốt lõi

Khi viết một lớp dữ liệu (ví dụ `Product`, `Employee`), lớp đó thường chỉ có tối đa **một** thứ tự sắp xếp tự nhiên mặc định (qua `Comparable`). Tuy nhiên trên thực tế, nghiệp vụ luôn đòi hỏi sắp xếp linh hoạt theo nhiều tiêu chí hoàn toàn khác nhau:
- Trang thương mại điện tử: sắp xếp sản phẩm theo giá tăng dần, giá giảm dần, đánh giá cao nhất, hoặc mới nhất.
- Cần sắp xếp các lớp của thư viện bên thứ ba mà ta không có quyền sửa mã nguồn để gắn `Comparable`.

`Comparator<T>` giải quyết bài toán này theo **Strategy Pattern** (mẫu thiết kế chiến lược): tách rời hoàn toàn quy tắc so sánh ra khỏi đối tượng bị so sánh. Từ Java 8, `Comparator` được đánh dấu `@FunctionalInterface` và bổ sung hàng loạt phương thức tiện ích (`comparing`, `thenComparing`, `reversed`, `nullsFirst`, `comparingInt`...) giúp viết bộ so sánh nối chuỗi rõ ràng và an toàn hơn hẳn.

---

## 2. Khởi tạo và tiến hóa cú pháp qua các phiên bản Java

### 2.1. Từ Anonymous Class đến Lambda và Method Reference (Java 8+)

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Product(String name, int price, double rating) {}

List<Product> products = new ArrayList<>(List.of(
    new Product("Laptop", 1500, 4.8),
    new Product("Mouse", 25, 4.5),
    new Product("Keyboard", 25, 4.9)
));

// 1. Cách cũ trước Java 8 (dài dòng)
Comparator<Product> legacyComparator = new Comparator<Product>() {
    @Override
    public int compare(Product p1, Product p2) {
        return Integer.compare(p1.price(), p2.price());
    }
};

// 2. Cách hiện đại Java 8+: Method Reference + Chuỗi thenComparing
Comparator<Product> modernComparator = Comparator
    .comparingInt(Product::price)
    .thenComparing(Comparator.comparingDouble(Product::rating).reversed())
    .thenComparing(Product::name);

products.sort(modernComparator);
```

### 2.2. Các phương thức tiện ích quan trọng của `Comparator`

1. **`comparingInt` / `comparingLong` / `comparingDouble`:** Tránh tạo đối tượng hộp (`Integer`, `Double` autoboxing) trong suốt quá trình sắp xếp hàng trăm nghìn phần tử.
2. **`reversed()`:** Đảo ngược thứ tự của bộ so sánh đứng ngay trước nó. Lưu ý vị trí gọi `reversed()` trong chuỗi `thenComparing` để tránh đảo ngược nhầm tiêu chí phụ.
3. **`nullsFirst(...)` và `nullsLast(...)`:** Bọc an toàn khi danh sách hoặc trường dữ liệu có thể chứa `null` mà không văng `NullPointerException`:

```java
// Đưa sản phẩm null hoặc tên null xuống cuối danh sách
Comparator<Product> nullSafeByName = Comparator.nullsLast(
    Comparator.comparing(Product::name, Comparator.nullsLast(String::compareToIgnoreCase))
);
```

4. **Bộ so sánh có sẵn:** `Comparator.naturalOrder()`, `Comparator.reverseOrder()`, `String.CASE_INSENSITIVE_ORDER`.

---

## 3. Hợp đồng `compare(o1, o2)` và các lỗi nghiêm trọng hay gặp

Phương thức `int compare(T o1, T o2)` phải trả về:
- Số nguyên **âm** (`< 0`) nếu `o1` đứng trước `o2`.
- **`0`** nếu `o1` bằng `o2` về mặt thứ tự.
- Số nguyên **dương** (`> 0`) nếu `o1` đứng sau `o2`.

### 3.1. Cạm bẫy 1: Tràn số nguyên (Integer Overflow) khi dùng phép trừ

```java
// NGUY HIỂM: Phép trừ trực tiếp gây tràn số (Integer Overflow)
// Ví dụ: o1.price() = -2_000_000_000, o2.price() = 2_000_000_000
// Kết quả -2B - 2B tràn thành số DƯƠNG -> đảo lộn hoàn toàn thứ tự!
Comparator<Product> buggy = (p1, p2) -> p1.price() - p2.price();

// CHUẨN XÁC: Luôn dùng Integer.compare hoặc Comparator.comparingInt
Comparator<Product> safe = Comparator.comparingInt(Product::price);
```

### 3.2. Cạm bẫy 2: Lỗi mất tính chất toán học gây crash Timsort

Nếu bộ so sánh vi phạm tính đối xứng (`sgn(compare(a, b)) == -sgn(compare(b, a))`), tính phản xạ (`compare(a, a) == 0`), hoặc tính bắc cầu (`a < b` và `b < c` phải suy ra `a < c`), thuật toán Timsort trong `List.sort()` / `Arrays.sort()` có thể phát hiện ra mâu thuẫn khi trộn dữ liệu lớn và ném ngoại lệ **`IllegalArgumentException: Comparison method violates its general contract!`**.

### 3.3. Cạm bẫy 3: Nhất quán với `equals()` trong `TreeSet` / `TreeMap`

Trong `TreeSet` hoặc `TreeMap`, hai khóa được coi là **trùng nhau** khi `comparator.compare(k1, k2) == 0`, bất chấp `k1.equals(k2)` trả về `false`. Ví dụ nếu khởi tạo `new TreeSet<>(Comparator.comparingInt(Product::price))` thì hai sản phẩm khác tên nhưng cùng giá `25` sẽ bị coi là trùng nhau và sản phẩm sau bị từ chối thêm vào `TreeSet`! Hãy luôn thêm khóa phụ duy nhất (tie-breaker) bằng `.thenComparing(...)` nếu muốn giữ cả hai.

---

## 4. So sánh nhanh `Comparable` vs `Comparator`

| Tiêu chí | `Comparable<T>` (`java.lang`) | `Comparator<T>` (`java.util`) |
| :--- | :--- | :--- |
| **Vị trí cài đặt** | Nằm ngay bên trong lớp dữ liệu `T` | Tách thành lớp/lambda riêng bên ngoài `T` |
| **Phương thức chính** | `int compareTo(T other)` | `int compare(T o1, T o2)` |
| **Số lượng tiêu chí** | Chỉ 1 thứ tự tự nhiên duy nhất | Không giới hạn số chiến lược sắp xếp |
| **Chỉnh sửa mã nguồn `T`** | Bắt buộc sửa được mã nguồn lớp `T` | Không cần đụng vào mã nguồn lớp `T` |
| **Tiện ích kết hợp (Java 8+)** | Không có chuỗi phương thức phụ trợ | Có `comparing`, `thenComparing`, `reversed`, `nullsFirst` |

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Sự khác biệt bản chất và nguyên tắc thiết kế giữa `Comparable` và `Comparator` là gì?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về thiết kế OOP (Natural Ordering vs Strategy Pattern).
- **Giải thích / Trả lời:** `Comparable<T>` định nghĩa một "thứ tự tự nhiên" gắn liền nội tại với chính kiểu dữ liệu (như `String` theo từ điển, `LocalDate` theo dòng thời gian, `Integer` theo giá trị số). Lớp `T` trực tiếp triển khai `compareTo(T)`. Ngược lại, `Comparator<T>` hiện thực Strategy Pattern nằm tách biệt ngoài lớp `T`, cho phép tạo bao nhiêu quy tắc sắp xếp tùy ý theo ngữ cảnh nghiệp vụ (theo giá, theo điểm đánh giá, không phân biệt hoa thường) và áp dụng được cho cả các lớp trong thư viện bên thứ ba không thể sửa code.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nhớ tên hàm (`compareTo` 1 tham số vs `compare` 2 tham số) mà không giải thích được tình huống ứng dụng từng loại.
- **Điểm cộng:** Chỉ rõ trong các cấu trúc tự sắp xếp (`TreeSet`, `TreeMap`, `PriorityQueue`), `Comparator` truyền qua constructor luôn được ưu tiên ghi đè `Comparable` mặc định của phần tử.

### Câu hỏi 2: Khi sắp xếp chuỗi người dùng không phân biệt hoa thường, cần lưu ý gì giữa `String.CASE_INSENSITIVE_ORDER`, `Collator` và `null`?
- **Mục đích của câu hỏi:** Kiểm tra sự tỉ mỉ về quốc tế hóa (i18n / Locale) và xử lý `null` thực tế.
- **Giải thích / Trả lời:** `String.CASE_INSENSITIVE_ORDER` so sánh theo mã Unicode đơn giản (`Character.toLowerCase`), rất nhanh nhưng **không hiểu quy tắc bảng chữ cái theo ngôn ngữ** (ví dụ tiếng Việt có dấu `'đ'`, `'ă'`, `'ê'` hoặc dấu thanh sẽ bị xếp sau `'z'` theo bảng mã ASCII/Unicode). Với dữ liệu tiếng Việt hoặc đa ngôn ngữ hiển thị cho người dùng, nên dùng `java.text.Collator.getInstance(Locale.forLanguageTag("vi-VN"))`. Ngoài ra cần bọc bằng `Comparator.nullsLast(...)` nếu danh sách có khả năng chứa chuỗi `null`.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `(a, b) -> a.toLowerCase().compareTo(b.toLowerCase())` vừa cấp phát hai chuỗi tạm ở mỗi bước so sánh, vừa nổ `NullPointerException` nếu gặp `null`, vừa sai thứ tự dấu tiếng Việt.
- **Điểm cộng:** Lưu ý rằng `String.CASE_INSENSITIVE_ORDER` không hoàn toàn nhất quán với `equals()` (`"java"` bằng `"JAVA"` theo comparator nhưng `equals()` trả `false`), nên cần cẩn trọng nếu đưa làm khóa của `TreeMap`.

### Câu hỏi 3: Vì sao bộ so sánh viết cẩu thả đôi khi chỉ ném ngoại lệ `"Comparison method violates its general contract!"` trên môi trường Production mà lúc test đơn vị nhỏ lại không gặp?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về hợp đồng toán học của bộ so sánh và ngưỡng kích hoạt của Timsort.
- **Giải thích / Trả lời:** Timsort sử dụng Insertion Sort cho các mảng nhỏ (dưới `MIN_MERGE = 32` phần tử) nên thường không kích hoạt bước kiểm tra mâu thuẫn phức tạp trong pha trộn nhánh. Khi lên production với hàng nghìn bản ghi, pha trộn nhánh của Timsort kiểm tra trực tiếp tính phản xạ/đối xứng/bắc cầu và ném `IllegalArgumentException` nếu phát hiện vi phạm (ví dụ hay gặp nhất là quên kiểm tra trạng thái `==` trả về `0`, dùng sai toán tử `<` vs `<=` khi trả về `-1`/`1`, so sánh `double` có `NaN` bằng hiệu, hoặc dữ liệu bị thay đổi trường dùng để sort trong lúc đang sort!).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ lỗi này là bug của JDK hoặc chỉ xảy ra khi có `null`.
- **Điểm cộng:** Nhấn mạnh quy tắc bất biến trong khi sắp xếp: tuyệt đối không thay đổi trạng thái trường được dùng để so sánh của đối tượng trong quá trình `sort()`, hoặc dùng hàm không tất định (`Math.random()`) bên trong `compare()`.

### Câu hỏi 4: Cách viết bộ so sánh nhiều cấp (multi-level sorting) với `thenComparing` có bẫy nào khi kết hợp với `reversed()`?
- **Mục đích của câu hỏi:** Kiểm tra kỹ năng đọc hiểu thứ tự thực thi chuỗi phương thức của Java 8 `Comparator`.
- **Giải thích / Trả lời:** `.reversed()` đảo ngược **toàn bộ chuỗi `Comparator` đứng trước nó**, không chỉ tiêu chí ngay trước đó.
  - Ví dụ: `Comparator.comparing(Product::price).thenComparing(Product::name).reversed()` sẽ đảo ngược **cả `price` lẫn `name`** (giá giảm dần VÀ tên giảm dần).
  - Nếu muốn giá giảm dần nhưng tên tăng dần (A -> Z), phải viết `Comparator.comparing(Product::price).reversed().thenComparing(Product::name)` (hoặc `Comparator.comparing(Product::price, Comparator.reverseOrder()).thenComparing(Product::name)`).
- **Sai lầm hay gặp (Điểm trừ):** Đặt `.reversed()` ở cuối chuỗi rồi ngạc nhiên khi tiêu chí phụ cũng bị đảo ngược theo.
- **Điểm cộng:** Giới thiệu dạng 2 tham số `Comparator.comparing(keyExtractor, keyComparator)` như `Comparator.comparing(Product::name, Comparator.nullsLast(Comparator.reverseOrder()))` vì rất sạch sẽ và ít tốn chi phí đảo lộn hơn gọi `.reversed()` lồng nhau nhiều tầng.

### Câu hỏi 5: Vì sao nên ưu tiên `Comparator.comparingInt(Employee::age)` thay vì `Comparator.comparing(Employee::age)`?
- **Mục đích của câu hỏi:** Kiểm tra ý thức tối ưu bộ nhớ (tránh autoboxing thừa) trong các đường dẫn nóng (hot path).
- **Giải thích / Trả lời:** Nếu `Employee::age` trả về kiểu nguyên thủy `int`, dùng `Comparator.comparing(Employee::age)` nhận vào `Function<Employee, Integer>`, ép trình biên dịch sinh mã **autoboxing** tạo mới đối tượng `Integer` mỗi lần trích xuất khóa ở mọi bước so sánh ($O(N \log N)$ lần gọi). Với danh sách lớn, hàng triệu đối tượng `Integer` tạm ngoài vùng cache (`-128..127` hoặc thuộc tính `long`/`double`) sẽ làm tăng áp lực rác cho GC. Dùng `Comparator.comparingInt` (nhận `ToIntFunction<Employee>`) thao tác trực tiếp trên `int` nguyên thủy và dùng `Integer.compare`, hoàn toàn không sinh rác boxing.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng hai hàm chỉ là cách viết khác nhau và hiệu năng giống hệt nhau.
- **Điểm cộng:** Mở rộng tương tự cho `comparingLong` (rất quan trọng với timestamp/ID) và `comparingDouble`.

---

## 6. Bài tập thực hành (Exercises)

1. **Sắp xếp đơn hàng đa tiêu chí an toàn `null`:** Tạo `record Order(String id, BigDecimal amount, Instant createdAt, String customerName)`. Viết một `Comparator<Order>` sắp xếp theo `amount` giảm dần (xử lý `null` xuống cuối), nếu cùng `amount` thì theo `createdAt` cũ nhất lên trước, sau cùng theo `customerName` không phân biệt hoa thường.
2. **Tái hiện lỗi tràn số và sửa bằng `Integer.compare`:** Tạo danh sách hai sản phẩm có giá `Integer.MIN_VALUE` và `100`, thử sắp xếp bằng `(a, b) -> a.price() - b.price()` để thấy kết quả bị đảo ngược, rồi sửa lại bằng `Comparator.comparingInt`.
3. **`TreeSet` mất phần tử do thiếu tie-breaker:** Thử đưa 3 `Product` có tên khác nhau nhưng trùng giá vào `new TreeSet<>(Comparator.comparingInt(Product::price))`, kiểm tra kích thước `TreeSet` thu được, sau đó thêm `.thenComparing(Product::name)` để giữ đủ cả 3 sản phẩm.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Comparator<T>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html)
- Xem thêm: [Comparable](89-Comparable.md), [Collections Utility](87-Collections-Utility.md), [TreeMap](73-TreeMap.md), [TreeSet](69-TreeSet.md)
