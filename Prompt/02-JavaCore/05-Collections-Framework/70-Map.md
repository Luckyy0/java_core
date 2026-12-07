# Map Interface (`java.util.Map<K, V>`)

> **Mức độ:** Cơ bản đến Trung cấp | **Phiên bản Java:** Java 1.2+ (tối ưu từ Java 8, `Map.of` ở Java 9, `SequencedMap` ở Java 21 LTS)

---

## 1. Tổng quan và bài toán cốt lõi

`Map<K, V>` là cấu trúc dữ liệu ánh xạ mỗi **khóa (Key)** duy nhất tới tối đa một **giá trị (Value)**. Đây là một trong những hợp đồng quan trọng nhất của Java Collections Framework, phục vụ các bài toán tra cứu nhanh như bộ nhớ đệm (cache), đếm tần suất, cấu hình tham số, hoặc ánh xạ thực thể theo định danh.

Điểm đặc biệt quan trọng cần nắm ngay từ đầu: **`Map<K, V>` không kế thừa `Collection<E>`**.
- `Collection<E>` biểu diễn một tập hợp các phần tử đơn lẻ (`List`, `Set`, `Queue`).
- `Map<K, V>` biểu diễn ánh xạ cặp **Key → Value**, nên có hợp đồng thao tác hoàn toàn khác (`put(k, v)`, `get(k)` thay vì `add(e)`). Thay vào đó, `Map` cung cấp ba góc nhìn (collection views) tương thích với `Collection`: `keySet()`, `values()`, và `entrySet()`.

Từ **Java 21 LTS (JEP 431)**, các `Map` có thứ tự xác định (như `LinkedHashMap`, `TreeMap`, `ConcurrentSkipListMap`) mở rộng thêm interface `SequencedMap<K, V>` với các thao tác chuẩn hóa cho phần tử đầu/cuối và góc nhìn đảo ngược (`firstEntry()`, `lastEntry()`, `putFirst()`, `reversed()`).

---

## 2. Kiến trúc và phân cấp thực thi phổ biến

```text
                        Map<K, V>
           /             |              \
     HashMap<K,V>   SequencedMap<K,V>   ConcurrentMap<K,V>
         |            /         \               |
   LinkedHashMap<K,V>     SortedMap<K,V>   ConcurrentHashMap<K,V>
                                 |
                           NavigableMap<K,V>
                                 |
                             TreeMap<K,V>
```

| Hiện thực (Implementation) | Thứ tự khóa | Độ phức tạp `get`/`put` | Cho phép `null` | An toàn đa luồng |
| :--- | :--- | :--- | :--- | :--- |
| **`HashMap`** | Không đảm bảo | $O(1)$ trung bình | 1 key `null`, nhiều value `null` | Không |
| **`LinkedHashMap`** | Thứ tự chèn hoặc thứ tự truy cập (LRU) | $O(1)$ trung bình | 1 key `null`, nhiều value `null` | Không |
| **`TreeMap`** | Tăng dần theo `Comparable` / `Comparator` | $O(\log N)$ | Không key `null` (thứ tự tự nhiên) | Không |
| **`ConcurrentHashMap`** | Không đảm bảo | $O(1)$ trung bình | Không cho phép key lẫn value `null` | Có (cơ chế CAS + khóa từng bucket) |

---

## 3. Khởi tạo `Map` hiện đại (Java 8 – Java 21)

### 3.1. `Map` có thể thay đổi (`HashMap`, `LinkedHashMap`, `TreeMap`)

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;

// 1. Khởi tạo rỗng thông thường (initialCapacity mặc định = 16, loadFactor = 0.75)
Map<String, Integer> scores = new HashMap<>();

// 2. Từ Java 19+: Khởi tạo sẵn đúng kích thước tránh rehash sớm
// HashMap.newHashMap(100) tự tính capacity = (int) Math.ceil(100 / 0.75)
Map<String, Integer> preSized = HashMap.newHashMap(100);
Map<String, Integer> ordered = LinkedHashMap.newLinkedHashMap(100);
```

### 3.2. `Map` bất biến (`Map.of` và `Map.ofEntries` từ Java 9+, `Map.copyOf` từ Java 10+)

```java
// Cú pháp gọn cho tối đa 10 cặp Key-Value (bất biến thực sự, không cho phép null)
Map<String, Integer> httpStatuses = Map.of(
    "OK", 200,
    "CREATED", 201,
    "NOT_FOUND", 404
);

// Với nhiều hơn 10 cặp Key-Value: dùng Map.ofEntries + Map.entry
Map<String, String> mimeTypes = Map.ofEntries(
    Map.entry("json", "application/json"),
    Map.entry("html", "text/html"),
    Map.entry("png", "image/png")
);

// Tạo bản sao bất biến từ một Map có sẵn (Java 10+)
Map<String, Integer> snapshot = Map.copyOf(scores);
```

**Lưu ý quan trọng:** `Map.of(...)` và `Map.copyOf(...)` ném `NullPointerException` nếu có key hoặc value là `null`, và ném `UnsupportedOperationException` nếu gọi `put`, `remove`, hoặc `clear`.

---

## 4. Phân tích chuyên sâu các phương thức cốt lõi

### 4.1. Thao tác CRUD cơ bản (`put`, `get`, `remove`, `containsKey`, `containsValue`)

- **`V put(K key, V value)`**:
  - Chèn cặp `(key, value)` hoặc ghi đè giá trị cũ nếu `key` đã tồn tại.
  - Trả về giá trị cũ gắn với `key`, hoặc `null` nếu trước đó chưa có ánh xạ (hoặc giá trị cũ bản thân là `null` trong `HashMap`).
- **`V get(Object key)`** và **`V getOrDefault(Object key, V defaultValue)`**:
  - Lưu ý chữ ký nhận `Object` thay vì `K` để duy trì tương thích ngược trước khi Java có Generics (Java 5).
  - Nếu `get(key)` trả về `null` trên `HashMap`, chưa thể kết luận key không tồn tại hay key tồn tại với giá trị `null`; hãy kiểm tra bằng `containsKey(key)` khi cần phân biệt rõ.
- **`V remove(Object key)`** và **`boolean remove(Object key, Object value)`**:
  - Phiên bản 2 tham số chỉ xóa khi khóa khớp với đúng giá trị kỳ vọng (rất hữu ích khi viết logic an toàn trạng thái).
- **`boolean containsKey(Object key)`** vs **`boolean containsValue(Object value)`**:
  - `containsKey` tận dụng hàm băm hoặc cây nhị phân nên đạt $O(1)$ hoặc $O(\log N)$.
  - `containsValue` phải duyệt tuần tự mọi giá trị nên tốn $O(N)$; tránh gọi bên trong vòng lặp lớn.

### 4.2. Ba góc nhìn tập hợp (`keySet()`, `values()`, `entrySet()`)

Các phương thức này trả về **view trực tiếp (backed views)** liên kết với `Map` gốc chứ không sao chép dữ liệu mới:
- Mọi thay đổi trên `Map` sẽ phản ánh ngay sang các view, và gọi `remove()` trên `Iterator` của view cũng sẽ xóa phần tử khỏi `Map` gốc.
- Ngược lại, gọi `add()` hoặc `addAll()` trên các view này sẽ ném `UnsupportedOperationException` vì không thể thêm key rời rạc mà thiếu value (hoặc ngược lại).

```java
// Cách duyệt chuẩn và hiệu năng tốt nhất: duyệt qua entrySet()
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

### 4.3. Các phương thức hàm hóa từ Java 8+ (`putIfAbsent`, `computeIfAbsent`, `merge`)

Các phương thức này giúp loại bỏ mã lặp kiểm tra `null` và xử lý chuẩn hơn trên `ConcurrentMap`:

```java
Map<String, List<String>> grouped = new HashMap<>();

// 1. computeIfAbsent: CHỈ khởi tạo ArrayList mới nếu key chưa có (lazy evaluation)
// So với putIfAbsent(key, new ArrayList<>()) luôn cấp phát danh sách thừa kể cả khi key đã tồn tại
grouped.computeIfAbsent("backend", k -> new ArrayList<>()).add("Java");

// 2. merge: cộng dồn tần suất rất gọn và an toàn null
Map<String, Integer> wordCount = new HashMap<>();
List<String> words = List.of("java", "loom", "java", "generics");
for (String word : words) {
    wordCount.merge(word, 1, Integer::sum);
}
```

**Cạm bẫy cần tránh với `computeIfAbsent`:**
- Nếu hàm mapping trả về `null`, không có cặp nào được đưa vào `Map`.
- Trong `computeIfAbsent` của `HashMap` hoặc `ConcurrentHashMap`, tuyệt đối không sửa đổi cùng `Map` đó bên trong lambda mapping (trong `ConcurrentHashMap` có thể gây `IllegalStateException` hoặc deadlock bin).

### 4.4. `Map.Entry<K, V>` và các bộ so sánh tiện ích

`Map.Entry` đại diện cho một cặp khóa-giá trị và cung cấp các phương thức tĩnh tạo `Comparator` tiện dụng từ Java 8:

```java
// Sắp xếp các entry theo value giảm dần, nếu bằng value thì theo key tăng dần
scores.entrySet().stream()
    .sorted(Map.Entry.<String, Integer>comparingByValue().reversed()
        .thenComparing(Map.Entry.comparingByKey()))
    .forEach(e -> System.out.println(e.getKey() + ": " + e.getValue()));
```

---

## 5. Thực hành tốt và các lỗi thường gặp

1. **Ưu tiên khóa bất biến (Immutable Keys):** Khi dùng đối tượng tự định nghĩa làm Key trong `HashMap`/`LinkedHashMap`, mọi trường tham gia `hashCode()` và `equals()` phải bất biến (`final`). Nếu sửa thuộc tính của Key sau khi `put`, vị trí bucket bị lệch và bạn không thể `get` hoặc `remove` phần tử đó nữa (gây rò rỉ bộ nhớ logic).
2. **Chọn `HashMap.newHashMap(expectedSize)` (Java 19+) hoặc tính đúng `initialCapacity`:** Tránh cấp phát `new HashMap<>(100)` với kỳ vọng chứa đúng 100 phần tử không resize, vì ở ngưỡng $100 \times 0.75 = 75$ phần tử, `HashMap` sẽ thực hiện rehash lên 256 bucket. `HashMap.newHashMap(100)` xử lý công thức này chính xác giúp bạn.
3. **Không lạm dụng `containsKey` trước `put` hoặc `get` khi có API phù hợp:** Thay `if (!map.containsKey(k)) map.put(k, defaultVal)` bằng `map.putIfAbsent` hoặc `computeIfAbsent`, đặc biệt khi viết code đồng thời hoặc xử lý dữ liệu lồng nhau.

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Vì sao `java.util.Map` không kế thừa `java.util.Collection`?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về thiết kế hướng đối tượng và sự khác biệt bản chất giữa tập hợp đơn trị và cấu trúc ánh xạ cặp khóa-giá trị.
- **Giải thích / Trả lời:** `Collection<E>` mô hình hóa một nhóm phần tử đơn lẻ với các hợp đồng như `add(E)`, `contains(Object)`, `iterator()` trả về từng `E`. Ngược lại, `Map<K, V>` mô hình hóa quan hệ hàm hai thành phần `(Key -> Value)` với tính duy nhất nằm ở Key nhưng giá trị gắn kèm là Value. Nếu `Map` kế thừa `Collection`, câu hỏi "`add(x)` nhận vào kiểu gì, `contains(x)` kiểm tra key hay entry, `iterator()` duyệt qua gì?" sẽ trở nên mơ hồ và phá vỡ nguyên lý thay thế Liskov. Thay vào đó, `Map` tách ba góc nhìn tương thích `Collection` qua `keySet()`, `values()`, và `entrySet()`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời máy móc "vì `Map` là root interface riêng" mà không giải thích được xung đột hợp đồng phương thức (`add`, `contains`, `size`, kiểu dữ liệu).
- **Điểm cộng:** Chỉ ra thêm `SequencedMap` trong Java 21 LTS (JEP 431) cũng song song với `SequencedCollection` mà vẫn giữ kiến trúc tách biệt hai nhánh này.

### Câu hỏi 2: Tại sao `String` và `Integer` thường được chọn làm key của `Map` tốt hơn các đối tượng mutable?
- **Mục đích của câu hỏi:** Đánh giá sự nắm vững hợp đồng `equals()`/`hashCode()` và tác động hiệu năng băm trong thực tế.
- **Giải thích / Trả lời:**
  1. **Tính bất biến (Immutability):** Sau khi đã chèn vào `HashMap`, giá trị băm và trạng thái bình đẳng của `String`/`Integer` không bao giờ đổi, bảo toàn đúng vị trí bucket ban đầu.
  2. **Chuẩn mực `equals`/`hashCode`:** Chúng cài đặt đúng hợp đồng chuẩn trong JDK.
  3. **Tối ưu bộ nhớ đệm `hash`:** Riêng `String` cache giá trị `hash` sau lần tính đầu tiên, nên những lần tra cứu lặp lại đạt $O(1)$ không cần duyệt lại toàn bộ mảng ký tự.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói "vì `String` nhanh" mà quên lý do cốt lõi là tính bất biến tránh thất lạc bucket sau khi chèn.
- **Điểm cộng:** Đề cập đến việc các `record` trong Java 16+ giúp tạo composite key bất biến kèm sẵn `equals()`/`hashCode()` chuẩn mà không phải tự viết boilerplate.

### Câu hỏi 3: Vì sao duyệt `Map` bằng `entrySet()` thường hiệu quả hơn `keySet()` kết hợp `map.get(key)`?
- **Mục đích của câu hỏi:** Kiểm tra nhận thức về chi phí thuật toán bên trong vòng lặp khi thao tác với cấu trúc `Map`.
- **Giải thích / Trả lời:** Khi duyệt qua `keySet()` rồi gọi `map.get(key)` ở mỗi bước:
  - Với `HashMap`: bước lặp đầu đã có sẵn node `Entry` bên trong iterator, nhưng `map.get(key)` lại phải tính lại `hash(key)`, tìm bucket, và so sánh `equals` lần thứ hai.
  - Với `TreeMap`: `keySet()` tốn $O(N)$ để duyệt cây, nhưng mỗi lần gọi `get(key)` lại phải tìm kiếm lại từ gốc mất $O(\log N)$, đẩy tổng độ phức tạp từ $O(N)$ lên $O(N \log N)$.
  Duyệt qua `entrySet()` truy cập trực tiếp cả `key` và `value` từ cùng một node đã đứng sẵn, chỉ mất $O(N)$ một lần duyệt.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ hai cách hoàn toàn tương đương về độ phức tạp trên mọi `Map`, bỏ qua trường hợp `TreeMap` bị nâng từ $O(N)$ lên $O(N \log N)$.
- **Điểm cộng:** Nêu luôn tình huống ngoại lệ khi chỉ cần duy nhất danh sách key mà không đụng đến value thì dùng `keySet()`, hoặc nếu dùng `forEach((k, v) -> ...)` cũng tránh được cấp phát thao tác lookup thừa.

### Câu hỏi 4: Viết đoạn logic đếm tần suất từ trong danh sách bằng `Map` sao cho tối ưu và giải thích vì sao nên dùng `merge()` thay cho `containsKey()`?
- **Mục đích của câu hỏi:** Kiểm tra khả năng áp dụng các phương thức hàm hóa JDK 8+ và giảm số lần tra cứu bucket.
- **Giải thích / Trả lời:**
  ```java
  Map<String, Integer> freq = new HashMap<>();
  for (String word : words) {
      freq.merge(word, 1, Integer::sum);
  }
  ```
  Cách cũ dùng `if (freq.containsKey(w)) freq.put(w, freq.get(w) + 1)` thực hiện tới 3 lần định vị key (`containsKey`, `get`, `put`) và không an toàn nếu chuyển sang `ConcurrentHashMap` (race condition read-modify-write). `merge(word, 1, Integer::sum)` chỉ tìm bucket một lần duy nhất: nếu key chưa có hoặc đang map tới `null`, nó gán `1`; nếu đã có giá trị cũ `oldVal`, nó tính `Integer.sum(oldVal, 1)` và cập nhật tại chỗ.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `getOrDefault(w, 0) + 1` kết hợp `put` và lầm tưởng nó nguyên tử (atomic) trên `ConcurrentHashMap`.
- **Điểm cộng:** Giải thích đúng ngữ nghĩa đặc biệt của `merge`: nếu hàm remapping trả về `null`, `merge()` sẽ **xóa bỏ** key khỏi `Map`.

### Câu hỏi 5: Giá trị trả về `null` từ `map.put(k, v)` có chắc chắn nghĩa là key `k` trước đó chưa tồn tại trong `Map` không?
- **Mục đích của câu hỏi:** Kiểm tra sự nắm chắc các trường hợp biên (edge cases) của hợp đồng `Map` với giá trị `null`.
- **Giải thích / Trả lời:** Không chắc chắn với các `Map` cho phép value `null` như `HashMap` hoặc `LinkedHashMap`. Giá trị trả về `null` của `put(k, v)` xảy ra trong hai tình huống:
  1. Khóa `k` chưa từng có trong `Map`.
  2. Khóa `k` đã tồn tại từ trước và giá trị gắn với nó lúc đó chính là `null`.
  Muốn phân biệt hai trường hợp này khi cần, phải kiểm tra `containsKey(k)` trước khi `put`. Ngược lại, trên `ConcurrentHashMap` hoặc `Map.of(...)`, vì giá trị `null` bị cấm tuyệt đối nên `put` trả về `null` chắc chắn đồng nghĩa key chưa tồn tại.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định `put` trả về `null` luôn đồng nghĩa với lần chèn mới đầu tiên.
- **Điểm cộng:** Liên hệ ngay tới sự khác biệt thiết kế của `ConcurrentHashMap` (cấm `null` để tránh nhập nhằng `get(k) == null` trong môi trường đa luồng, nơi giữa `containsKey` và `get` có thể đã xảy ra thay đổi trạng thái).

---

## 7. Bài tập thực hành (Exercises)

1. **Bộ đếm và xếp hạng từ khóa (Java 8+ Streams & `Map`):** Đọc một danh sách chuỗi văn bản, chuẩn hóa chữ thường, đếm tần suất bằng `Map.merge`, và in ra Top 5 từ xuất hiện nhiều nhất (nếu cùng tần suất thì sắp theo bảng chữ cái).
2. **Xây dựng bộ nhớ đệm nhóm dữ liệu lồng nhau:** Dùng `Map<String, Map<String, List<Order>>>` để gom danh sách đơn hàng theo `region` rồi theo `category` bằng `computeIfAbsent`, không viết câu lệnh `if (map.get(...) == null)` thủ công.
3. **Thí nghiệm bẫy Key mutable:** Tạo lớp `MutableKey` có trường `id` không `final`, đưa vào `HashMap`, thay đổi `id` rồi quan sát kết quả gọi `map.get(key)`, `map.containsKey(key)` và duyệt qua `map.entrySet()`. Sửa lại bằng Java `record` bất biến để khắc phục triệt để.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Map<K,V>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html)
- [Oracle JDK 21 Documentation: Interface Map.Entry<K,V>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.Entry.html)
- [Oracle JDK 21 Documentation: Interface SequencedMap<K,V>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html)
- Xem thêm: [Collection Interface](56-Collection.md), [HashMap](71-HashMap.md), [TreeMap](73-TreeMap.md), [ConcurrentHashMap](75-ConcurrentHashMap.md), [Comparator](88-Comparator.md)
