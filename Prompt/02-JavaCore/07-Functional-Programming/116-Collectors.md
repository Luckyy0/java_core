```yaml
Difficulty: Advanced
Prerequisites:
  - 115-Terminal-Operations
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: High (Trọng tâm vào groupingBy, partitioningBy, toMap, teeing)
Production Importance: Extreme (Kỹ năng bắt buộc cho tổng hợp dữ liệu và báo cáo)
Java Version:
  - Java 8 (Collectors cơ bản)
  - Java 9 (filtering, flatMapping)
  - Java 10 (toUnmodifiableList, toUnmodifiableSet, toUnmodifiableMap)
  - Java 12 (teeing)
  - Java 16 (Stream.toList)
```

# 116 - Collectors trong Java (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Hàm `reduce()` phù hợp cho các phép tính tổng hợp bất biến tạo ra một giá trị mới (như cộng dồn số nguyên), nhưng nếu dùng `reduce()` để liên tục sao chép mảng khi gom phần tử vào `List`, hiệu năng sẽ suy giảm nghiêm trọng. Để giải quyết bài toán này, `Stream.collect()` áp dụng cơ chế **Mutable Reduction (Tích lũy có khả năng thay đổi trạng thái tại chỗ)** thông qua `java.util.stream.Collectors`.

Kết thúc bài học này, bạn sẽ nắm vững các nhóm `Collector` tiêu chuẩn trong JDK: thu thập thành Collection (bao gồm các hàm `toUnmodifiable*` của Java 10), nối chuỗi, phân nhóm kiểu SQL (`groupingBy`, `partitioningBy`), kết hợp downstream collectors (`filtering`, `flatMapping` Java 9), xử lý hai nhánh song song bằng `Collectors.teeing` (Java 12), và thống kê một lần duyệt (`summarizing`).

---

## 2. Nhóm 1: Thu thập thành Collection (`List`, `Set`, `Collection`)

- **`Collectors.toList()`:** Gom các phần tử vào một `List` (hiện tại thường là `ArrayList`, không cam kết bất biến).
- **`[Java 10]` `Collectors.toUnmodifiableList()` / `toUnmodifiableSet()` / `toUnmodifiableMap()`:** Tạo collection bất biến từ chối `null` (khác với `Stream.toList()` ở Java 16 vốn bất biến nhưng cho phép phần tử `null`).
- **`Collectors.toSet()`:** Gom thành `Set`, tự động loại bỏ các phần tử trùng lặp.
- **`Collectors.toCollection(Supplier)`:** Chỉ định tường minh lớp triển khai cụ thể (ví dụ `LinkedList`, `TreeSet`, `LinkedHashSet`):
  ```java
  TreeSet<String> sortedNames = stream.collect(Collectors.toCollection(TreeSet::new));
  ```

---

## 3. Nhóm 2: Nối chuỗi (`Collectors.joining`)

Thay thế vòng lặp nối chuỗi thủ công bằng `StringBuilder`, đồng thời xử lý gọn gàng dấu phân cách mà không để thừa dấu phẩy cuối:

- **`joining()`:** Nối trực tiếp các phần tử (`"ABC"`).
- **`joining(delimiter)`:** Nối kèm ký tự phân cách (`Collectors.joining(", ")` -> `"A, B, C"`).
- **`joining(delimiter, prefix, suffix)`:** Nối kèm phân cách, tiền tố và hậu tố (`Collectors.joining(", ", "[", "]")` -> `"[A, B, C]"`).

---

## 4. Nhóm 3: Phân nhóm và phân hoạch (`groupingBy` & `partitioningBy`)

Đây là nhóm công cụ thay thế hiệu quả cho các thao tác thống kê nhóm dữ liệu trong bộ nhớ tương tự `GROUP BY` của SQL.

### 4.1. `partitioningBy(Predicate)` — Chia đúng 2 nhóm (`Boolean`)
Chia Stream thành 2 danh sách ứng với khóa `true` và `false`, trả về `Map<Boolean, List<T>>`:
```java
Map<Boolean, List<Employee>> partitioned = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getAge() >= 18));
List<Employee> adults = partitioned.get(true);
```
*(Ưu điểm: Map trả về luôn chứa đủ cả 2 khóa `true` và `false`, kể cả khi một nhóm không có phần tử nào).*

### 4.2. `groupingBy(Function)` — Gom nhóm theo tiêu chí tùy ý
Chia các phần tử thành `Map<K, List<T>>` theo hàm phân loại (classifier):
```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));
```
*(Lưu ý: Khác với `partitioningBy`, `groupingBy` không chấp nhận classifier trả về giá trị `null`; nếu key có thể `null`, cần xử lý trước hoặc dùng `Optional`).*

---

## 5. Nhóm 4: Downstream Collectors (Xử lý hậu kỳ trên từng nhóm)

Mỗi hàm `groupingBy` hoặc `partitioningBy` đều có phiên bản nhận thêm một `Collector` thứ hai (downstream collector) để tổng hợp dữ liệu bên trong từng nhóm thay vì chỉ trả về `List`:

```java
// Đếm số lượng nhân viên theo từng phòng ban
Map<String, Long> headCount = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ));
```

Các downstream collector thường dùng:
- `Collectors.summingInt(...)`, `averagingDouble(...)`, `maxBy(Comparator)`: Tính tổng, trung bình, cực trị theo nhóm.
- `Collectors.mapping(mapper, downstream)`: Biến đổi phần tử trước khi chuyển vào collector con.
- **`[Java 9]` `Collectors.filtering(predicate, downstream)`:** Khác với `.filter()` đặt trước `groupingBy`! Khi đặt `filtering` làm downstream, các nhóm không có phần tử nào thỏa điều kiện **vẫn được giữ lại khóa với danh sách rỗng `[]`**, thay vì bị mất luôn khóa phòng ban đó khỏi `Map`.
- **`[Java 9]` `Collectors.flatMapping(mapper, downstream)`:** Làm phẳng collection lồng nhau trong từng nhóm ngay bên trong `groupingBy`.

---

## 6. Nhóm 5: Thống kê tổng hợp & Hai nhánh song song (`summarizing` & `teeing`)

### 6.1. `summarizingInt` / `summarizingLong` / `summarizingDouble`
Tính đồng thời `count`, `sum`, `min`, `average`, `max` chỉ trong **một lần duyệt duy nhất**:
```java
IntSummaryStatistics stats = employees.stream()
    .collect(Collectors.summarizingInt(Employee::getSalary));

System.out.println("Cao nhất: " + stats.getMax());
System.out.println("Trung bình: " + stats.getAverage());
```

### 6.2. `[Java 12]` `Collectors.teeing(c1, c2, merger)`
Cho phép dẫn dữ liệu qua **hai collector độc lập trong cùng một lần duyệt**, rồi dùng hàm `merger` (BiFunction) gộp kết quả của cả hai:
```java
record MinMax(int min, int max) {}

MinMax range = numbers.stream().collect(
    Collectors.teeing(
        Collectors.minBy(Integer::compareTo),
        Collectors.maxBy(Integer::compareTo),
        (minOpt, maxOpt) -> new MinMax(minOpt.orElse(0), maxOpt.orElse(0))
    )
);
```

---

## 7. Execution Flow (Bản chất Mutable Reduction của `collect()`)

Khác với `reduce()` tạo giá trị mới bất biến ở mỗi bước, `collect()` sử dụng container có thể thay đổi trạng thái (như `ArrayList`, `StringBuilder`, `HashMap`):

1. **Sequential Stream:** Gọi `supplier()` 1 lần để tạo container duy nhất, liên tục gọi `accumulator()` cập nhật phần tử vào container đó (tránh tạo rác trung gian), và gọi `finisher()` ở bước cuối nếu cần chuyển đổi kiểu kết quả.
2. **Parallel Stream:** Mỗi luồng con tạo một container riêng qua `supplier()`, tích lũy độc lập mà không tranh chấp lock, cuối cùng các kết quả con được hợp nhất bằng `combiner()`.

---

## 8. Interview Questions

**1. [Kiến trúc] So sánh cơ chế bộ nhớ giữa `Stream.reduce()` và `Stream.collect()` khi nối 100.000 chuỗi String?**
- **Mục đích của câu hỏi:** Đánh giá khả năng tránh sai lầm hiệu năng `O(N^2)` khi tích lũy dữ liệu.
- **Giải thích / Trả lời:** `reduce()` được thiết kế theo hướng immutable: nếu viết `reduce("", String::concat)`, mỗi bước lặp sẽ tạo một đối tượng `String` mới dài hơn trước, dẫn tới độ phức tạp thời gian và sao chép bộ nhớ lên mức `O(N^2)`. Ngược lại, `collect(Collectors.joining())` sử dụng mutable reduction: nó tạo một `StringBuilder` dùng chung trên mỗi phân vùng (tối đa `O(N)` bộ nhớ), chỉ `append()` tại chỗ và chuyển sang `String` đúng một lần ở `finisher()`.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `reduce()` cho các tác vụ xây dựng `List` hoặc `String` dài vì nghĩ mọi thao tác Stream đều tối ưu như nhau.
- **Điểm cộng (Bonus / How to impress):** Giải thích cách `StringBuilder::append` giúp tránh cấp phát lại quá nhiều lần, và trong `parallelStream()` mỗi thread dùng `StringBuilder` riêng trước khi `combiner` gộp lại.

**2. [Java 16+] Điểm khác biệt giữa `stream.toList()`, `Collectors.toList()` và `Collectors.toUnmodifiableList()`?**
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về các lựa chọn đóng gói List hiện đại và bẫy `null` / `UnsupportedOperationException`.
- **Giải thích / Trả lời:** `Collectors.toList()` (Java 8) trả về `List` khả biến (thường là `ArrayList`) và chấp nhận `null`. `Collectors.toUnmodifiableList()` (Java 10) trả về `List` bất biến và **cấm `null`** (ném `NullPointerException`). `Stream.toList()` (Java 16) trả về `List` bất biến, **cho phép `null`**, viết gọn hơn và cấp phát chính xác kích thước mảng ngay khi stream có đặc tính `SIZED`.
- **Sai lầm hay gặp (Điểm trừ):** Vẫn cố gọi `list.add(...)` hoặc `Collections.sort(list)` trên kết quả trả về từ `stream.toList()`.
- **Điểm cộng (Bonus / How to impress):** Lưu ý rằng khi viết API public trả về kiểu cụ thể cần mutate về sau, hãy dùng `Collectors.toCollection(ArrayList::new)` thay vì tin vào giả định ngầm rằng `Collectors.toList()` luôn trả về `ArrayList` mutable.

**3. [Gotcha] Sự khác biệt giữa `stream.filter(pred).collect(groupingBy(fn))` và `stream.collect(groupingBy(fn, filtering(pred, toList())))` (Java 9)?**
- **Mục đích của câu hỏi:** Kiểm tra tư duy xử lý nhóm dữ liệu rỗng trong báo cáo thống kê.
- **Giải thích / Trả lời:** Đặt `.filter()` trước `groupingBy` sẽ loại bỏ phần tử ngay từ đầu; nếu toàn bộ nhân viên của phòng `"HR"` không đạt điều kiện, phòng `"HR"` sẽ **biến mất hoàn toàn** khỏi `Map` kết quả. Ngược lại, dùng downstream `Collectors.filtering(...)` thực hiện lọc sau khi đã chia nhóm, nên phòng `"HR"` **vẫn xuất hiện trong `Map`** với value là danh sách rỗng `[]`.
- **Sai lầm hay gặp (Điểm trừ):** Không biết `Collectors.filtering` tồn tại nên phải duyệt qua toàn bộ danh sách nhóm để điền khóa thiếu vào `Map`.
- **Điểm cộng (Bonus / How to impress):** Nhắc tới cặp đôi song hành của Java 9 là `Collectors.flatMapping()`, cũng giữ lại được nhóm rỗng tương tự `filtering()`.

**4. [Gotcha] Hàm `Collectors.toMap(User::getId, Function.identity())` sẽ gặp lỗi gì nếu dữ liệu nguồn bị trùng khóa (key) hoặc value bằng `null`?**
- **Mục đích của câu hỏi:** Tránh các crash phổ biến nhất trong production khi dùng `Collectors.toMap`.
- **Giải thích / Trả lời:** Thứ nhất, nếu có 2 phần tử trùng key, hàm 2 tham số sẽ ném **`IllegalStateException: Duplicate key`**. Phải truyền thêm tham số thứ 3 là `mergeFunction`, ví dụ `(oldVal, newVal) -> oldVal` (hoặc `newVal`). Thứ hai, `Collectors.toMap` dùng `Map.merge()` phía dưới nên nếu value là `null`, nó sẽ ném **`NullPointerException`**! Nếu value có thể null, cần dùng `collect(HashMap::new, (m, e) -> m.put(...), HashMap::putAll)`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nhớ lỗi trùng key mà bỏ qua lỗi `NullPointerException` khi value bằng `null` trong `Collectors.toMap`.
- **Điểm cộng (Bonus / How to impress):** Nêu rõ tham số thứ 4 của `Collectors.toMap(keyMapper, valMapper, mergeFn, mapFactory)` cho phép chỉ định kiểu `Map` cụ thể như `LinkedHashMap::new` (giữ thứ tự) hoặc `TreeMap::new` (sắp xếp theo key).

**5. [System Design] Khi cần tính đồng thời giá trị nhỏ nhất, lớn nhất, tổng và trung bình trên một luồng dữ liệu lớn không thể duyệt 2 lần (ví dụ đọc một lần từ socket/file), giải pháp chuẩn của Stream API là gì?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng áp dụng single-pass collection (`summarizing` và `teeing`).
- **Giải thích / Trả lời:** Vì Stream chỉ dùng được một lần, không thể gọi `min()`, `max()`, `average()` riêng lẻ trên cùng một Stream. Nếu là các thống kê số học cơ bản, dùng `Collectors.summarizingInt` / `summarizingLong` / `summarizingDouble` (hoặc `IntStream.summaryStatistics()`) để gom toàn bộ trong 1 pass. Nếu cần kết hợp 2 phép tính tổng hợp tùy biến khác nhau (ví dụ tổng hợp danh sách hợp lệ và đếm bản ghi lỗi cùng lúc), dùng **`Collectors.teeing()` (Java 12)**.
- **Sai lầm hay gặp (Điểm trừ):** Chuyển toàn bộ dữ liệu vào `List` trung gian rồi tạo 2–3 Stream riêng biệt để tính, gây tốn RAM `O(N)` không cần thiết.
- **Điểm cộng (Bonus / How to impress):** Liên hệ tới bài toán vừa tính tổng tiền vừa tìm đơn hàng có giá trị cao nhất bằng `Collectors.teeing(Collectors.summingBigDecimal(...), Collectors.maxBy(...), SummaryRecord::new)`.

---

## 9. Exercises

- **Basic:** Cho `List<String> names = List.of("apple", "banana", "cat", "dog", "elephant");`. Dùng `Collectors.groupingBy(String::length)` để gom nhóm các từ theo độ dài.
- **Implementation (`partitioningBy` + `teeing`):** Cho `List<Integer> nums = List.of(1, 2, 3, 4, 5, 6);`.
  1. Dùng `Collectors.partitioningBy(n -> n % 2 == 0, Collectors.summingInt(Integer::intValue))` để tính tổng chẵn và tổng lẻ.
  2. Dùng `Collectors.teeing` (Java 12+) để tính trung bình cộng bằng cách chia kết quả `summingDouble` cho `counting()` chỉ trong một lần duyệt Stream.
- **Debug (`Collectors.toMap`):** Tạo danh sách chứa 2 đối tượng `User` có cùng `id = 1`. Thử gọi `Collectors.toMap(User::id, User::name)` để quan sát `IllegalStateException`, sau đó sửa bằng merge function và cung cấp `LinkedHashMap::new` ở tham số thứ 4.

---

## 10. References & Cross References

- **See Also:** [117-Custom-Collectors.md](117-Custom-Collectors.md), [115-Terminal-Operations.md](115-Terminal-Operations.md).
- **Prerequisites:** [113-Stream-API.md](113-Stream-API.md).
- **Official Documentation:** [Collectors (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html)
