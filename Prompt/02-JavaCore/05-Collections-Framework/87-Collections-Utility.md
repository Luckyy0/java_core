# Lớp tiện ích `Collections` (`java.util.Collections`)

> **Mức độ:** Cơ bản đến Trung cấp | **Phiên bản Java:** Java 1.2+ (tối ưu với factory methods Java 9–10 và `Sequenced*` wrappers ở Java 21 LTS)

---

## 1. Tổng quan và bài toán cốt lõi

`java.util.Collections` là một lớp tiện ích thuần túy (`Utility Class`) toàn bộ chứa các phương thức `static`, không thể khởi tạo đối tượng (`private Collections() {}`). Đừng nhầm lẫn giữa `Collection` (interface gốc của các cấu trúc dữ liệu tập hợp) và `Collections` (bộ công cụ thao tác thuật toán và lớp bọc bảo vệ cho tập hợp).

Các nhóm chức năng chính mà `Collections` cung cấp:
1. **Thuật toán thao tác tại chỗ:** Sắp xếp (`sort`), tìm kiếm nhị phân (`binarySearch`), đảo ngược (`reverse`), xáo trộn ngẫu nhiên (`shuffle`), hoán vị (`swap`), tìm cực trị (`min`, `max`).
2. **Các lớp bọc bảo vệ (Wrappers / Decorators):** Tạo góc nhìn chỉ đọc (`unmodifiable*`), đồng bộ hóa (`synchronized*`), kiểm tra kiểu động (`checked*`).
3. **Các tập hợp đặc biệt gọn nhẹ:** Tập hợp rỗng chia sẻ dùng chung (`emptyList`, `emptySet`, `emptyMap`), tập hợp đúng 1 phần tử (`singletonList`, `singleton`, `singletonMap`).

---

## 2. Phân tích cơ chế nội tại và các phương thức trọng yếu

### 2.1. Thuật toán sắp xếp và tìm kiếm

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

List<Integer> numbers = new ArrayList<>(List.of(40, 10, 30, 20, 50));

// 1. sort(): Từ Java 7+, ủy quyền cho List.sort() dùng thuật toán Timsort
// (kết hợp Merge Sort và Insertion Sort, độ phức tạp O(N log N) ổn định)
Collections.sort(numbers); // [10, 20, 30, 40, 50]

// 2. binarySearch(): Yêu cầu danh sách ĐÃ SẮP XẾP TĂNG DẦN theo cùng tiêu chí
// Nếu không thấy phần tử, trả về giá trị âm: (-(insertion point) - 1)
int idx = Collections.binarySearch(numbers, 30);     // 2
int missing = Collections.binarySearch(numbers, 25); // -(2) - 1 = -3
```

**Lưu ý tối ưu cho `LinkedList` trong `binarySearch`:**
Bên trong `Collections.binarySearch(list, key)`, JDK kiểm tra `if (list instanceof RandomAccess || list.size() < BINARYSEARCH_THRESHOLD)`:
- Nếu danh sách triển khai marker interface `RandomAccess` (như `ArrayList`), thuật toán truy cập theo chỉ số `list.get(mid)` trong $O(1)$ nên tổng chi phí đạt $O(\log N)$.
- Nếu truyền vào `LinkedList` lớn (không có `RandomAccess`), `Collections.binarySearch` chuyển sang duyệt tuần tự bằng `ListIterator` (`iteratorBinarySearch`), số bước so sánh vẫn là $O(\log N)$ nhưng số bước di chuyển con trỏ trên danh sách liên kết là $O(N)$ — tránh được thảm họa $O(N \log N)$ nếu gọi `get(mid)` ngây thơ, nhưng vẫn kém xa `ArrayList`.

### 2.2. Các thao tác biến đổi (`reverse`, `shuffle`, `rotate`)

```java
Collections.reverse(numbers); // Đảo ngược danh sách tại chỗ trong O(N)
Collections.shuffle(numbers); // Xáo trộn đồng đều bằng thuật toán Fisher-Yates trong O(N)
Collections.rotate(numbers, 2); // Xoay vòng các phần tử sang phải 2 vị trí
```

### 2.3. Lớp bọc bảo vệ: `unmodifiable*` vs `List.of` / `List.copyOf`

Điểm rất dễ gây bug khi dùng `Collections.unmodifiableList(sourceList)` là phương thức này **không tạo bản sao độc lập**, mà chỉ tạo một **góc nhìn chỉ đọc (read-through unmodifiable view)** bọc lấy `sourceList`:

```java
List<String> backingList = new ArrayList<>(List.of("Java", "Spring"));
List<String> unmodifiableView = Collections.unmodifiableList(backingList);

// unmodifiableView.add("Kafka"); // -> Ném UnsupportedOperationException

// BẪY NGẦM: Thay đổi backingList vẫn làm unmodifiableView thay đổi theo!
backingList.add("Kafka");
System.out.println(unmodifiableView); // [Java, Spring, Kafka]
```

**Tiến hóa từ Java 9 đến Java 21 LTS:**
- **Java 9 (`List.of`, `Set.of`, `Map.of`):** Tạo tập hợp **bất biến thực sự (unmodifiable & detached)**, không cho phép `null`, không có danh sách nền bên dưới để bị sửa lén.
- **Java 10 (`List.copyOf`, `Set.copyOf`, `Map.copyOf`):** Tạo bản sao bất biến độc lập từ một collection có sẵn (nếu nguồn đã là tập hợp bất biến từ `List.of` thì trả về chính nó không tốn thêm bộ nhớ copy).
- **Java 21 LTS (JEP 431):** Bổ sung `Collections.unmodifiableSequencedCollection(...)`, `unmodifiableSequencedSet(...)`, và `unmodifiableSequencedMap(...)` nhằm giữ nguyên giao diện `Sequenced*` khi bọc chỉ đọc.

### 2.4. Tập hợp rỗng và tập hợp một phần tử (`emptyList`, `singletonList`)

```java
// Trả về danh sách rỗng bất biến chuẩn khi hàm không có dữ liệu (tránh trả về null)
public List<String> findTags(long articleId) {
    if (articleId <= 0) {
        return Collections.emptyList(); // Dùng chung 1 singleton rỗng, 0 tốn bộ nhớ mới
    }
    return List.of("java", "collections");
}

// Tập hợp gọn chỉ chứa đúng 1 phần tử (rất tiện truyền vào API nhận Collection như removeAll)
List<String> single = Collections.singletonList("ADMIN");
```

### 2.5. Lớp bọc đồng bộ hóa (`synchronizedList`, `synchronizedMap`)

```java
List<String> syncList = Collections.synchronizedList(new ArrayList<>());

// CẨN TRỌNG: Từng lệnh đơn (add/get) được khóa bằng mutex, nhưng DUYỆT BẰNG ITERATOR vẫn KHÔNG an toàn
// nếu không tự bọc khối synchronized thủ công bên ngoài!
synchronized (syncList) {
    for (String item : syncList) {
        System.out.println(item);
    }
}
```

---

## 3. So sánh các chiến lược tạo tập hợp chỉ đọc / an toàn

| Cách tạo | Thay đổi qua biến trả về | Thay đổi qua list gốc ảnh hưởng? | Cho phép phần tử `null` | Phiên bản Java |
| :--- | :--- | :--- | :--- | :--- |
| `Collections.unmodifiableList(list)` | Ném `UnsupportedOperationException` | **Có** (chỉ là view) | Tùy list gốc | Java 1.2+ |
| `Arrays.asList(a, b)` | Chặn `add`/`remove`, **cho phép `set(i, x)`** | **Có** (liên kết mảng gốc) | Có | Java 1.2+ |
| `List.of(a, b)` | Ném `UnsupportedOperationException` | Không (độc lập hoàn toàn) | **Không** (ném `NullPointerException`) | Java 9+ |
| `List.copyOf(list)` | Ném `UnsupportedOperationException` | Không (sao chép phòng thủ) | **Không** (ném `NullPointerException`) | Java 10+ |

---

## 4. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: `Collections.sort()` sử dụng thuật toán gì và vì sao Java chọn thuật toán đó thay vì Quicksort?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về tính ổn định sắp xếp (stability), độ phức tạp trường hợp xấu nhất và bản chất dữ liệu thực tế.
- **Giải thích / Trả lời:** Với tập hợp đối tượng (`List<T>` / `Object[]`), JDK sử dụng **Timsort** (từ Java 7+, thay thế Merge Sort thuần trước đó), độ phức tạp $O(N \log N)$ ở trường hợp trung bình lẫn xấu nhất, và đạt tới $O(N)$ nếu dữ liệu đã có sẵn các đoạn được sắp xếp tự nhiên (runs). Java dùng Dual-Pivot Quicksort cho mảng nguyên thủy (`int[]`, `double[]`) vì không quan tâm tới tính ổn định khi hai số `5` và `5` giống nhau hoàn toàn, còn đối với đối tượng tham chiếu, chuẩn API Java bắt buộc sắp xếp phải **ổn định (stable)** để giữ nguyên thứ tự tương đối của các phần tử bằng nhau theo khóa phụ — điều Quicksort không đảm bảo nếu không tốn thêm chi phí đáng kể.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời `Collections.sort()` dùng Quicksort cho mọi kiểu dữ liệu.
- **Điểm cộng:** Chỉ rõ chi phí đánh đổi bộ nhớ tạm của Timsort có thể lên tới $O(N)$ (hoặc $N/2$ tham chiếu tạm tùy pha merge) để đổi lấy tính ổn định và tốc độ cao trên dữ liệu thực tế đã bán sắp xếp.

### Câu hỏi 2: Tại sao các phương thức tìm kiếm của dịch vụ nên trả về `Collections.emptyList()` hoặc `List.of()` thay vì trả về `null`?
- **Mục đích của câu hỏi:** Kiểm tra tư duy thiết kế API phòng thủ (Defensive API Design) giúp giảm `NullPointerException`.
- **Giải thích / Trả lời:** Trả về `null` buộc mọi nơi gọi hàm đều phải nhớ kiểm tra `if (result != null)` trước khi lặp `for (var item : result)` hoặc mở `.stream()`. Nếu quên một chỗ duy nhất, ứng dụng sập với `NullPointerException`. Trong khi đó `Collections.emptyList()` (hay `List.of()` trên Java 9+) đều trả về tham chiếu tới một đối tượng hằng tĩnh có sẵn trong JDK, **không tốn thêm chi phí cấp phát bộ nhớ trên Heap**, và bên gọi lặp qua ngay an toàn với 0 phần tử.
- **Sai lầm hay gặp (Điểm trừ):** Lo ngại rằng trả về danh sách rỗng làm tốn bộ nhớ mỗi lần gọi hàm (không biết chúng là singleton tĩnh bất biến).
- **Điểm cộng:** Phân biệt rõ: nếu hàm có hợp đồng "có thể không tồn tại thực thể" (tìm theo ID đơn lẻ), hãy dùng `Optional<T>`; còn với hàm trả về tập hợp nhiều phần tử, trả về collection rỗng tốt hơn cả `Optional<List<T>>` và `null`.

### Câu hỏi 3: Vì sao khi dùng `Collections.synchronizedList(list)`, ta vẫn phải tự đặt khối `synchronized (syncList)` bao quanh vòng lặp `for-each`?
- **Mục đích của câu hỏi:** Kiểm tra nhận thức về *compound actions* và giới hạn của cơ chế khóa từng phương thức đơn lẻ.
- **Giải thích / Trả lời:** `SynchronizedList` chỉ đặt `synchronized (mutex)` lên từng lời gọi đơn lẻ như `get(i)`, `add(e)`, hay `iterator()`. Tuy nhiên, toàn bộ quá trình duyệt `Iterator` gồm hàng loạt lệnh `hasNext()` và `next()` rời rạc không được bọc trong một khóa liên tục. Nếu một luồng khác chen vào `add()` hoặc `remove()` giữa các bước lặp, `modCount` thay đổi và vòng lặp sẽ ném `ConcurrentModificationException` (chưa kể lỗi race condition kiểm tra-rồi-thao-tác như `if (!list.contains(x)) list.add(x)`). Vì thế Javadoc bắt buộc người dùng giữ khóa `synchronized (syncList)` suốt toàn bộ khối duyệt.
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng `Collections.synchronizedList` làm cho mọi thao tác phức hợp và vòng lặp tự động an toàn đa luồng.
- **Điểm cộng:** Đề xuất các lựa chọn hiện đại tốt hơn tùy tình huống: `CopyOnWriteArrayList` (nếu đọc cực nhiều, ghi rất ít) hoặc `ConcurrentHashMap` / `ConcurrentLinkedQueue` thay vì dùng wrapper đồng bộ thô kiểu cũ.

### Câu hỏi 4: `Collections.binarySearch` xử lý khác biệt thế nào khi nhận vào `ArrayList` so với `LinkedList`?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về marker interface `java.util.RandomAccess` và thiết kế tối ưu thuật toán trong JDK.
- **Giải thích / Trả lời:** `Collections.binarySearch` kiểm tra `list instanceof RandomAccess`:
  - `ArrayList` đánh dấu `implements RandomAccess`, nên gọi `indexedBinarySearch` sử dụng `list.get(mid)` trực tiếp ($O(1)$ mỗi bước, tổng $O(\log N)$).
  - `LinkedList` không triển khai `RandomAccess` (nếu danh sách lớn hơn ngưỡng `BINARYSEARCH_THRESHOLD = 5000`), JDK chuyển sang `iteratorBinarySearch`, giữ một con trỏ `ListIterator` duy nhất dịch qua lại giữa các bước để giảm số lần duyệt từ gốc. Nhờ vậy số lần so sánh là $O(\log N)$ nhưng chi phí di chuyển con trỏ vẫn là $O(N)$, vẫn chậm hơn hẳn `ArrayList`.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `Collections.binarySearch` trên `LinkedList` đạt $O(\log N)$ giống hệt `ArrayList`, hoặc ngược lại tưởng `LinkedList` luôn bị rơi vào $O(N \log N)$ vì hàm `get(mid)`.
- **Điểm cộng:** Biết chính xác ý nghĩa của marker interface `RandomAccess` và biết cách chính mình dùng `instanceof RandomAccess` khi viết thuật toán dùng chung cho `List<T>`.

### Câu hỏi 5: Khi cần một `Map` dùng chung cho nhiều luồng, tại sao `ConcurrentHashMap` vượt trội hơn hẳn `Collections.synchronizedMap(new HashMap<>())`?
- **Mục đích của câu hỏi:** So sánh khóa toàn cục (coarse-grained lock) với khóa phân mảnh / lock-free đọc (fine-grained / lock-striping).
- **Giải thích / Trả lời:** `Collections.synchronizedMap` sử dụng một đối tượng `mutex` duy nhất bọc ngoài toàn bộ `HashMap`. Kể cả hai luồng chỉ cần **đọc đồng thời** hai khóa khác nhau hoặc ghi vào hai bucket hoàn toàn không liên quan, chúng vẫn phải xếp hàng chờ lần lượt qua cùng một ổ khóa — khả năng mở rộng trên CPU đa nhân gần như bằng 0. Trong khi đó, `ConcurrentHashMap` (từ Java 8+) cho phép thao tác đọc hoàn toàn không cần khóa (nhờ mảng `Node` và trường `val`/`next` dùng `volatile`) và khi ghi chỉ khóa ở mức từng bucket riêng lẻ (CAS cho node đầu rỗng, `synchronized` cục bộ trên đúng node đầu bucket khi có đụng độ), cho phép hàng chục luồng thao tác song song hiệu quả.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `synchronizedMap` và `ConcurrentHashMap` khác nhau mỗi tên gọi hoặc khác nhau ở việc cho phép `null`.
- **Điểm cộng:** Nhắc thêm rằng `synchronizedMap` có Iterator fail-fast yêu cầu tự khóa ngoài khi duyệt, còn `ConcurrentHashMap` có Iterator weakly consistent và các phương thức nguyên tử như `computeIfAbsent`, `merge`.

---

## 5. Bài tập thực hành (Exercises)

1. **Thí nghiệm View vs Snapshot bất biến:** Tạo một `ArrayList` chứa tên 3 ngôn ngữ, tạo `view = Collections.unmodifiableList(src)` và `snapshot = List.copyOf(src)`. Sau đó thêm một phần tử mới vào `src` và in cả hai biến ra để kiểm chứng sự khác biệt.
2. **Đo tốc độ `Collections.binarySearch`:** Tạo một `ArrayList<Integer>` và `LinkedList<Integer>` cùng chứa 1.000.000 số nguyên đã sắp xếp, thực hiện 1.000 lần `Collections.binarySearch` và đo thời gian để quan sát tác động của `RandomAccess`.
3. **Ứng dụng `shuffle` và `subList`:** Viết bộ chia bài 52 lá chuẩn (không trùng lá, dùng `Collections.shuffle`), chia cho 4 người chơi mỗi người 13 lá bằng góc nhìn `subList` rồi sao chép độc lập bằng `List.copyOf` để tránh lỗi giữ tham chiếu tới danh sách lớn.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class Collections](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html)
- [Oracle JDK 21 Documentation: Interface RandomAccess](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/RandomAccess.html)
- Xem thêm: [Collection Interface](56-Collection.md), [ArrayList](58-ArrayList.md), [LinkedList](59-LinkedList.md), [ConcurrentHashMap](75-ConcurrentHashMap.md), [Comparator](88-Comparator.md)
