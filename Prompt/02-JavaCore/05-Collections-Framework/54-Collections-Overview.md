```yaml
Difficulty: Easy
Prerequisites:
  - 31-OOP-Concepts
  - 39-Interfaces
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Tổng quan kiến trúc Collection, Big O, và Sequenced Collections)
Production Importance: Extreme (Nền tảng của hầu hết ứng dụng Java)
Java Version:
  - Java 1.2 (Collections Framework ra mắt)
  - Java 9 (Immutable Factory Methods `of()`)
  - Java 10 (`copyOf()`)
  - Java 21 LTS (Sequenced Collections - JEP 431)
```

# 54 - Tổng quan về Java Collections Framework (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Trước Java 1.2, các cấu trúc lưu trữ trong Java như mảng tĩnh, `Vector` và `Hashtable` hoạt động rời rạc, thiếu một bộ giao diện (interface) thống nhất. Năm 1998, Joshua Bloch thiết kế **Java Collections Framework (JCF)** nhằm chuẩn hóa các cấu trúc dữ liệu thông qua hệ thống Interface, Implementation và Algorithms dùng chung.

Kết thúc bài học này, bạn sẽ nắm được bức tranh tổng thể về 2 cây phân cấp chính (`Collection` và `Map`), **Sequenced Collections mới ở Java 21 LTS (JEP 431)**, bảng độ phức tạp Big O, nguyên tắc lập trình hướng giao diện ("Code to an interface"), và các phương thức tạo Collection bất biến từ Java 9–10.

---

## 2. Kiến trúc tổng thể của JCF (Hai cây phân cấp độc lập)

Java Collections Framework chia làm hai hệ thống phân cấp tách biệt:

### 2.1. Nhánh `java.util.Collection<E>` (Kế thừa `Iterable<E>`)
Lưu trữ tập hợp các phần tử đơn lẻ, chia làm 3 nhánh cốt lõi (cùng lớp trung gian mới `SequencedCollection` từ Java 21):
1. **`List<E>` (Danh sách có thứ tự chỉ mục):** Bảo toàn thứ tự chèn, truy cập theo vị trí `get(index)`, **cho phép trùng lặp**. Đại diện: `ArrayList`, `LinkedList`.
2. **`Set<E>` (Tập hợp phần tử duy nhất):** **Không cho phép trùng lặp** (dựa trên `equals`/`hashCode` hoặc `compareTo`). Đại diện: `HashSet`, `LinkedHashSet` (`SequencedSet`), `TreeSet` (`SortedSet` / `NavigableSet`).
3. **`Queue<E>` / `Deque<E>` (Hàng đợi):** Sắp xếp theo thứ tự chờ xử lý FIFO, LIFO hoặc ưu tiên. Đại diện: `ArrayDeque`, `PriorityQueue`, `LinkedList`.

### 2.2. Nhánh `java.util.Map<K, V>` (Không kế thừa `Collection`)
Lưu trữ các cặp ánh xạ **Khóa – Giá trị (`Key - Value`)**, trong đó khóa (`Key`) là duy nhất, còn giá trị (`Value`) có thể trùng lặp. Đại diện: `HashMap`, `LinkedHashMap` (`SequencedMap`), `TreeMap` (`SortedMap` / `NavigableMap`), `ConcurrentHashMap`.

---

## 3. Java 21 LTS: Sequenced Collections (JEP 431)

Trước Java 21, JCF thiếu một interface chung cho các collection có **thứ tự xác định (encounter order)** để lấy phần tử đầu/cuối hoặc duyệt ngược. Chẳng hạn:
- Lấy phần tử cuối của `List` dùng `list.get(list.size() - 1)`,
- `Deque` dùng `getLast()`,
- `TreeSet` dùng `last()`,
- Còn `LinkedHashSet` thậm chí không có hàm lấy phần tử cuối trực tiếp!

**JEP 431 (chính thức ở Java 21 LTS)** bổ sung 3 interface mới thống nhất toàn bộ mô hình:

```text
Collection<E>
 └── SequencedCollection<E>        (getFirst, getLast, addFirst, addLast, removeFirst, removeLast, reversed)
      ├── List<E>
      ├── Deque<E>
      └── SequencedSet<E>          (extends Set<E>, SequencedCollection<E>)
           └── SortedSet<E> -> NavigableSet<E>

Map<K, V>
 └── SequencedMap<K, V>            (firstEntry, lastEntry, pollFirstEntry, pollLastEntry, putFirst, putLast, reversed)
      └── SortedMap<K, V> -> NavigableMap<K, V>
```

**Ví dụ áp dụng trên Java 21+:**
```java
List<String> items = new ArrayList<>(List.of("A", "B", "C"));
String first = items.getFirst();          // "A"
String last = items.getLast();            // "C"
List<String> reversed = items.reversed(); // View đảo ngược ["C", "B", "A"] (O(1), không copy mảng!)

LinkedHashSet<Integer> orderedSet = new LinkedHashSet<>();
orderedSet.addFirst(10);
orderedSet.addLast(20);

// Tạo bản chỉ đọc cho Sequenced Collections:
Collections.unmodifiableSequencedCollection(items);
Collections.unmodifiableSequencedMap(new LinkedHashMap<>());
```
*(Lưu ý: gọi `addFirst()` trên một collection không cho phép chèn vị trí tùy ý theo thứ tự sắp xếp như `TreeSet` hoặc trên collection bất biến sẽ ném `UnsupportedOperationException`.)*

---

## 4. Tại sao `Map` không kế thừa `Collection`?

Đây là quyết định thiết kế dựa trên **Interface Segregation Principle (ISP)** và **Liskov Substitution Principle (LSP)**:
- `Collection<E>` thiết kế cho phần tử đơn lẻ với `add(E e)`, `contains(Object o)`.
- `Map<K, V>` thao tác trên cặp `(Key, Value)` với `put(K, V)` và có 3 góc nhìn (views) tách biệt: `keySet()`, `values()`, `entrySet()`.
- Nếu ép `Map` kế thừa `Collection`, phương thức `add(E)` sẽ không phù hợp ngữ nghĩa và phải ném `UnsupportedOperationException`, phá vỡ tính nhất quán của giao diện `Collection`.

---

## 5. Bảng độ phức tạp Big O tham chiếu

| Cấu trúc dữ liệu | Truy cập / `get` | Thêm (`add` / `put`) | Xóa (`remove`) | Tìm (`contains`) | Trường hợp sử dụng chính |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ArrayList`** | `O(1)` | `O(1)` amortized cuối / `O(N)` giữa | `O(N)` | `O(N)` | Mặc định cho 90% tác vụ danh sách đọc nhiều |
| **`LinkedList`** | `O(N)` | `O(1)` đầu/cuối | `O(1)` đầu/cuối | `O(N)` | Hiếm dùng (ưu tiên `ArrayDeque` cho queue/stack) |
| **`ArrayDeque`** | `O(1)` 2 đầu | `O(1)` amortized 2 đầu | `O(1)` 2 đầu | `O(N)` | Thay thế tối ưu cho cả `Stack` lẫn `LinkedList` Queue |
| **`HashSet`** | N/A | `O(1)` trung bình | `O(1)` trung bình | `O(1)` trung bình | Kiểm tra tồn tại và loại trùng nhanh |
| **`TreeSet`** | N/A | `O(log N)` | `O(log N)` | `O(log N)` | Tập hợp duy nhất cần sắp xếp & range query |
| **`HashMap`** | `O(1)` trung bình | `O(1)` trung bình | `O(1)` trung bình | `O(1)` theo Key | Tra cứu Key–Value mặc định trong đơn luồng |
| **`TreeMap`** | `O(log N)` | `O(log N)` | `O(log N)` | `O(log N)` | Từ điển cần sắp xếp thứ tự Key hoặc tìm cận |

---

## 6. Thread Safety & Lớp Legacy cần tránh

- Ở Java 1.0, `Vector`, `Hashtable`, `Stack` đồng bộ hóa toàn bộ phương thức bằng `synchronized` thô, gây suy giảm hiệu năng nghiêm trọng khi cạnh tranh.
- Các lớp tiêu chuẩn của JCF (`ArrayList`, `HashMap`, `HashSet`, `TreeMap`) đều **không thread-safe** nhằm tối ưu hiệu năng đơn luồng (Iterator của chúng là fail-fast).
- Khi cần an toàn đa luồng, hãy dùng các cấu trúc trong `java.util.concurrent` (`ConcurrentHashMap`, `ConcurrentSkipListMap`, `CopyOnWriteArrayList`, `BlockingQueue`) thay vì `Vector` hoặc `Hashtable`.

---

## 7. Lập trình hướng giao diện & Immutable Factory Methods (Java 9–10)

### 7.1. Code to an Interface
```java
// Nên làm: khai báo bằng interface tổng quát
List<String> names = new ArrayList<>();
// Có thể chuyển implementation linh hoạt mà không đổi chữ ký hàm nhận List<String>
names = new LinkedList<>(names);
```

### 7.2. Unmodifiable Collections (`of()` Java 9 & `copyOf()` Java 10)
```java
List<String> immutableList = List.of("A", "B", "C");
Set<Integer> immutableSet = Set.of(1, 2, 3);
Map<String, String> immutableMap = Map.of("HOST", "localhost", "PORT", "8080");

// Java 10: tạo bản sao bất biến từ một Collection/Map có sẵn
List<String> snapshot = List.copyOf(names);
```
> [!CAUTION]
> Các collection tạo bởi `List.of()`, `Set.of()`, `Map.of()`, `copyOf()` đều **bất biến cấu trúc**, **không chấp nhận phần tử/khóa/giá trị `null`** (ném `NullPointerException`), và mọi thao tác thay đổi (`add`, `remove`, `put`, `set`, `sort`) đều ném `UnsupportedOperationException`.

---

## 8. Interview Questions

**1. [Basic] Sự khác biệt cốt lõi giữa `List`, `Set` và `Map` là gì?**
- **Mục đích của câu hỏi:** Kiểm tra nền tảng về các họ cấu trúc dữ liệu trong Java.
- **Giải thích / Trả lời:** `List` quản lý tập phần tử theo thứ tự chỉ mục và cho phép phần tử trùng lặp. `Set` đảm bảo tính duy nhất của phần tử (không cho phép trùng theo `equals`/`compareTo`). `Map` lưu trữ các cặp khóa–giá trị (`Key-Value`) trong đó khóa là duy nhất, còn giá trị có thể trùng lặp.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời `Set` hoàn toàn không có thứ tự (thực tế `LinkedHashSet` giữ thứ tự chèn và `TreeSet` giữ thứ tự sắp xếp, cả hai đều là `SequencedSet`).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới phân cấp **Sequenced Collections (`SequencedCollection`, `SequencedSet`, `SequencedMap`)** từ Java 21 LTS chuẩn hóa hành vi đầu/cuối/đảo ngược.

**2. [Architecture] Tại sao `Map` không implement `Collection`?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về thiết kế OOP (ISP và LSP).
- **Giải thích / Trả lời:** `Collection` mô hình hóa tập hợp đơn phần tử với hợp đồng `add(E)`, `contains(Object)`, `iterator()` duyệt từng phần tử. `Map` mô hình hóa quan hệ ánh xạ 2 thành phần `(Key, Value)` thông qua `put(K, V)`. Nếu ép `Map` kế thừa `Collection`, các phương thức như `add(E)` sẽ vô nghĩa và buộc phải ném `UnsupportedOperationException`, phá vỡ nguyên lý thay thế Liskov và phân tách giao diện.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `Map` có kế thừa `Collection` hoặc `Iterable` (thực tế phải gọi `map.entrySet()`, `keySet()`, hoặc `values()` mới duyệt được).
- **Điểm cộng (Bonus / How to impress):** Chỉ ra rằng trong `Map`, `entrySet()` là một `Set<Map.Entry<K, V>>`, `keySet()` là một `Set<K>`, còn `values()` là một `Collection<V>` (vì value có thể trùng nhau) — nối cầu sang hệ `Collection` thông qua Collection Views.

**3. [Performance] Khi nào nên chọn `ArrayDeque` hoặc `LinkedList` thay cho `ArrayList`?**
- **Mục đích của câu hỏi:** Phân tích Big O thực tế và CPU cache locality.
- **Giải thích / Trả lời:** Trong ~90% trường hợp (truy cập ngẫu nhiên, duyệt tuần tự, thêm ở cuối), `ArrayList` nhanh hơn `LinkedList` đáng kể nhờ mảng liên tiếp thân thiện với CPU cache và ít tốn bộ nhớ node. Chỉ nên cân nhắc `LinkedList` nếu cần vừa là `List` vừa thường xuyên thêm/xóa đầu-cuối (hoặc xóa ngay tại vị trí con trỏ `ListIterator` đang đứng); còn nếu chỉ cần cấu trúc **Stack (LIFO) hoặc Queue (FIFO)** thì **`ArrayDeque`** vượt trội cả `LinkedList` lẫn `Stack` cũ!
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng "LinkedList luôn nhanh hơn ArrayList ở mọi thao tác chèn/xóa giữa mảng" (quên mất bước tìm tới vị trí giữa vẫn tốn `O(N)` traversal!).
- **Điểm cộng (Bonus / How to impress):** Phân tích overhead RAM trên HotSpot 64-bit: mỗi node của `LinkedList` phải cấp phát một object `Node` (Header + 3 con trỏ `item`, `next`, `prev` ~ 24–32 bytes) dẫn đến pointer chasing và nhiều cache miss.

**4. [Legacy vs Modern] Vì sao `Vector`, `Hashtable` và `Stack` không còn được khuyến khích dùng trong Java hiện đại?**
- **Mục đích của câu hỏi:** Đánh giá khả năng chọn đúng cấu trúc đồng thời hiện đại.
- **Giải thích / Trả lời:** `Vector`, `Hashtable` và `Stack` dùng từ khóa `synchronized` trên toàn bộ phương thức (Coarse-Grained Locking), khiến mọi luồng đọc/ghi phải xếp hàng qua một khóa duy nhất ngay cả trong ứng dụng đơn luồng. Ngoài ra `Stack extends Vector` làm lộ thao tác chọc vào giữa mảng (`get(i)`), phá vỡ tính đóng gói LIFO. Hiện nay: dùng `ArrayList`/`HashMap`/`ArrayDeque` cho đơn luồng, và **`ConcurrentHashMap` (CAS + per-bin `synchronized` + `CounterCell[]`)**, `CopyOnWriteArrayList`, hoặc `ConcurrentLinkedDeque` cho đa luồng.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `Vector` nhanh ngang `ArrayList` ở đơn luồng hoặc vẫn mô tả `ConcurrentHashMap` Java 8+ dùng Segment Lock Striping của Java 7.
- **Điểm cộng (Bonus / How to impress):** Nêu ví dụ cụ thể về hợp đồng nguyên tử kép: ngay cả với `Vector`, đoạn `if (!vec.isEmpty()) vec.remove(0)` vẫn bị race condition nếu thiếu khóa bao ngoài!

**5. [Java 9–21] Sự khác nhau giữa `Collections.unmodifiableList(list)`, `List.of(...)` (Java 9) và `SequencedCollection.reversed()` (Java 21)?**
- **Mục đích của câu hỏi:** Kiểm tra khả năng phân biệt Unmodifiable View vs Structural Immutable Collection.
- **Giải thích / Trả lời:** `Collections.unmodifiableList(original)` chỉ tạo một **lớp vỏ chỉ đọc (read-only view)** bọc lấy `original` — nếu code khác vẫn giữ tham chiếu `original` và gọi `original.add(...)`, view cũng bị thay đổi theo! Ngược lại, `List.of(...)` và `List.copyOf(...)` tạo tập hợp **bất biến thực sự** không thể sửa từ bất kỳ tham chiếu nào và cấm phần tử `null`. Còn `reversed()` ở **Java 21 (JEP 431)** trả về một **view đảo ngược** (nếu collection gốc mutable, chỉnh sửa trên `reversed()` sẽ phản ánh ngược về collection gốc, chi phí `O(1)` không copy!).
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `Collections.unmodifiableList(list)` tạo bản sao bất biến tách biệt hoàn toàn khỏi `list` gốc, hoặc tưởng `list.reversed()` của Java 21 copy mảng sang danh sách mới.
- **Điểm cộng (Bonus / How to impress):** Phân biệt hành vi `List.copyOf(coll)`: nếu `coll` đã là một `ImmutableCollections` tạo bởi `List.of`/`copyOf`, `List.copyOf` trả về **chính instance đó trong `O(1)`** mà không sao chép thừa!

---

## 9. Exercises

- **Basic (`Code to an Interface`):** Viết một hàm `void printAll(Collection<String> items)` và lần lượt truyền vào một `ArrayList`, `HashSet`, `ArrayDeque` và `List.of(...)` để quan sát tính đa hình.
- **Implementation (`Immutable Traps`):** Khởi tạo `List<String> mutable = new ArrayList<>(List.of("A", "B"));`, tạo view `unmodifiableList(mutable)` và bản sao `List.copyOf(mutable)`. Thêm `"C"` vào `mutable` và in cả 3 ra để kiểm chứng sự khác biệt giữa Unmodifiable View và Immutable Copy.
- **Java 21 (`Sequenced Collections`):** Sử dụng `LinkedHashSet` và `LinkedHashMap` trên JDK 21+ để thực hành `addFirst()`, `getLast()`, `putFirst()`, và `reversed()` — thử gọi `set.reversed().removeFirst()` để quan sát cơ chế view hai chiều.

---

## 10. References & Cross References

- **See Also:** [57-List.md](57-List.md), [66-Set.md](66-Set.md), [70-Map.md](70-Map.md), [75-ConcurrentHashMap.md](75-ConcurrentHashMap.md).
- **Prerequisites:** [31-OOP-Concepts.md](../03-OOP/31-OOP-Concepts.md), [39-Interfaces.md](../03-OOP/39-Interfaces.md).
- **Official Documentation:**
  - [Collections Framework Overview (Oracle JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-overview.html)
  - [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)
