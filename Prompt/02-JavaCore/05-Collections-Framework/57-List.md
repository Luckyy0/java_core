```yaml
Difficulty: Basic
Prerequisites:
  - Collection Interface
  - Iterable Interface
Estimated Reading Time: 30 min
Estimated Practice Time: 1 hour
Interview Frequency: Very High
Production Importance: Critical
Java Version:
  - 8
  - 9
  - 10
  - 21
```

# 54 - Lớp Giao Diện Danh Sách (List Interface)

## 1. Purpose
`java.util.List` là một Interface cốt lõi trong Java Collections Framework. Nó đại diện cho một **Danh sách có thứ tự (Ordered Collection)** hay còn gọi là một *Chuỗi (Sequence)*. Khác với `Set`, `List` cho phép người dùng kiểm soát chính xác vị trí (Index) mà mỗi phần tử được chèn vào, và đặc biệt: **Nó cho phép chứa các phần tử trùng lặp (Duplicates)**.

Mục đích sinh ra `List` là để cung cấp một Abstraction (Lớp trừu tượng) thay thế cho Mảng tĩnh (Raw Array) truyền thống, mang lại khả năng thao tác linh hoạt với kích thước động, nhưng vẫn giữ nguyên tính chất truy cập qua chỉ số (Index-based access).

## 2. Design Motivation
Tại sao chúng ta cần `List` khi đã có `Collection`?
Interface `Collection` cung cấp các hành vi chung (như `add`, `remove`, `size`), nhưng nó **thiếu hoàn toàn khái niệm về Vị trí (Position/Index)**.
Bạn không thể nói với `Collection`: *"Hãy lấy cho tôi phần tử thứ 5"*. `List` ra đời để giải quyết bài toán đó bằng cách bổ sung trục tọa độ số nguyên (Integer Index) chạy từ `0` đến `size() - 1`. Nhờ có Index, `List` mang lại những năng lực đặc quyền:
- **Random Access:** Truy cập ngẫu nhiên siêu tốc (với `ArrayList`).
- **Bidirectional Iteration:** Duyệt danh sách tiến và lùi thông qua `ListIterator`.
- **View Sub-ranging:** Cắt lấy một khúc danh sách nhỏ (SubList) mà không cần sao chép dữ liệu.

## 3. Hierarchy & Generic Declaration

**Generic Declaration:**
```java
public interface List<E> extends Collection<E>
// Từ Java 21 trở đi:
// public interface List<E> extends SequencedCollection<E>
```

**Inheritance Hierarchy:**
`Iterable<E>` ➔ `Collection<E>` ➔ `SequencedCollection<E>` (Java 21+) ➔ **`List<E>`**

**Known Core Implementers (Các Class triển khai chính):**
- `ArrayList`: Mảng động (Mặc định được dùng nhiều nhất).
- `LinkedList`: Danh sách liên kết kép.
- `Vector`: Mảng động an toàn đa luồng (Legacy - Đồ cổ).
- `Stack`: Cấu trúc LIFO kế thừa từ Vector (Legacy).
- `CopyOnWriteArrayList`: Mảng an toàn đa luồng hiện đại cho tác vụ đọc nhiều ghi ít.

## 4. Method Categories (Phân tích Method Cốt lõi)

`List` kế thừa toàn bộ Method của `Collection` và bổ sung thêm các Method đặc quyền liên quan đến Index.

### 4.1. Positional Access (Truy xuất qua Vị trí)
- `E get(int index)`: Lấy phần tử.
- `E set(int index, E element)`: Ghi đè phần tử, trả về phần tử cũ.
- `void add(int index, E element)`: Chèn chèn phần tử, đẩy các phần tử phía sau lùi lại 1 bước.
- `E remove(int index)`: Xóa phần tử tại vị trí.

**🔍 Deep Dive: `void add(int index, E element)`**
- **Purpose:** Chèn dữ liệu vào một vị trí cụ thể.
- **Parameters:** `index` (0 đến `size()`), `element` (Phần tử cần chèn).
- **Exceptions:** Ném `IndexOutOfBoundsException` nếu `index < 0 || index > size()`.
- **Time/Space Complexity:** 
  - `ArrayList`: **O(N)** Thời gian (Vì phải dùng `System.arraycopy` dời toàn bộ phần tử phía sau lùi lại). Space **O(1)** (trừ khi kích hoạt dãn nở mảng O(N)).
  - `LinkedList`: **O(N)** Thời gian (Tốn thời gian dò dẫm con trỏ từ đầu mảng đến vị trí `index`). Space **O(1)**.
- **Edge Cases:** Cho phép `index == size()`, lúc này hàm tương đương với lệnh `add(element)` - chèn vào cuối mảng.

### 4.2. Search (Tìm kiếm)
- `int indexOf(Object o)`: Tìm vị trí xuất hiện ĐẦU TIÊN (trả về -1 nếu không có).
- `int lastIndexOf(Object o)`: Tìm vị trí xuất hiện CUỐI CÙNG.

### 4.3. List View (Khung nhìn)
- `List<E> subList(int fromIndex, int toIndex)`: Lấy một khúc của mảng.

**🔍 Deep Dive: `List<E> subList(int fromIndex, int toIndex)`**
- **Purpose:** Trả về một **View (Khung nhìn)** từ `fromIndex` (Bao gồm) đến `toIndex` (Không bao gồm).
- **Return Value:** Nó KHÔNG tạo ra một List mới chứa dữ liệu copy. Nó trả về một Object đại diện trỏ thẳng vào vùng nhớ của mảng gốc.
- **Memory Impact (CẢNH BÁO NGUY HIỂM):** Nếu bạn có một mảng 1.000.000 phần tử. Bạn gọi `subList(0, 10)` và giữ lại List nhỏ này. Garbage Collector (Trình dọn rác) sẽ **KHÔNG THỂ** giải phóng mảng 1 triệu phần tử kia (Memory Leak). Vì Sublist vẫn đang âm thầm cầm tham chiếu (Reference) tới mảng gốc!
- **Edge Cases:** Nếu bạn chỉnh sửa Sublist, mảng gốc bị thay đổi theo. Nếu bạn chỉnh sửa mảng gốc (Thêm/Xóa), việc truy cập vào Sublist sau đó sẽ văng lỗi `ConcurrentModificationException`.

### 4.4. Factory Methods (Khởi tạo Nhanh - Java 9+)
- `List.of(E... elements)`: Tạo mảng Bất biến (Immutable) tuyệt đối. Không cho phép chứa giá trị `null`.
- `List.copyOf(Collection<? extends E> coll)` (Java 10): Copy collection thành list bất biến.

## 5. Iteration & Spliterator

**1. ListIterator (Đặc quyền của List):**
- Hàm `listIterator()` trả về `ListIterator<E>` (Interface con của `Iterator`).
- Sức mạnh: Có hàm `hasPrevious()` và `previous()` giúp **duyệt ngược từ dưới lên**.
- Có hàm `add(E)` và `set(E)` cho phép Thêm/Sửa phần tử trực tiếp ngay trong quá trình duyệt mà không làm Crash ứng dụng.

**2. Spliterator (Duyệt song song):**
- Trả về bởi `list.spliterator()`.
- Với `List`, Spliterator luôn luôn mang thuộc tính (Characteristics): `Spliterator.ORDERED` (Bảo đảm thứ tự), `SIZED` và `SUBSIZED` (Biết trước kích thước chính xác).

## 6. Thread Safety & Fail-Fast

- **Thread Safety:** Bản thân Interface `List` không có quy định về Thread-safe. Các triển khai mặc định như `ArrayList` và `LinkedList` là **KHÔNG an toàn trong đa luồng**. Nếu nhiều luồng cùng đụng vào, dữ liệu sẽ nát.
- **Fail-Fast:** Nếu bạn dùng Vòng lặp For-Each (bản chất là Iterator) để duyệt List, và lén gọi hàm `list.add()` hay `list.remove()` từ bên ngoài, Iterator sẽ lập tức ném ra lỗi `ConcurrentModificationException`. Cơ chế này gọi là "Fail-Fast" - Chết ngay lập tức để bảo vệ tính nhất quán của dữ liệu.
- **Cách khắc phục:** 
  1. Dùng `Collections.synchronizedList(new ArrayList<>())`.
  2. Dùng `CopyOnWriteArrayList` cho hiệu năng đọc cao.

## 7. Version Evolution (Lịch sử Tiến hóa)

- **JDK 1.2:** Lần đầu ra mắt cùng với Collections Framework.
- **JDK 8:** 
  - Bổ sung Default Method `sort(Comparator)`: Tự sắp xếp chính nó mà không cần gọi `Collections.sort()`.
  - Bổ sung Default Method `replaceAll(UnaryOperator)`: Thay thế toàn bộ phần tử theo một logic (Ví dụ chuyển tất cả chữ thành in hoa).
- **JDK 9:** Bổ sung `List.of(...)`. Bước ngoặt lớn loại bỏ sự phụ thuộc vào `Arrays.asList()`.
- **JDK 10:** Bổ sung `List.copyOf()`.
- **JDK 21:** `List` chính thức implements `SequencedCollection`. Mang lại 4 hàm cực kỳ hữu ích mà không cần ép kiểu về LinkedList: `getFirst()`, `getLast()`, `addFirst()`, `addLast()`.

## 8. Performance Comparison (So sánh Hiệu năng Triển khai)

Lựa chọn Class nào để `implements List` phụ thuộc vào Big-O:

| Thao tác | `ArrayList` (Mảng) | `LinkedList` (Node) | `CopyOnWriteArrayList` |
| :--- | :--- | :--- | :--- |
| **`get(index)`** | **O(1)** (Nhanh vô địch) | O(N) (Chậm, phải dò dẫm) | O(1) |
| **`add(value)` (Cuối)**| Tương đương O(1) | O(1) | O(N) (Copy cả mảng) |
| **`add(index, val)`** | O(N) (Shift dữ liệu) | O(N) tìm + O(1) nối | O(N) (Copy cả mảng) |
| **`remove(index)`** | O(N) (Shift dữ liệu) | O(N) tìm + O(1) gỡ | O(N) (Copy cả mảng) |
| **CPU Cache Locality**| **Hoàn hảo (Cache Hit)**| Tệ hại (Cache Miss) | Hoàn hảo |

*Lưu ý:* CPU Cache Locality khiến `ArrayList` thực tế chạy nhanh hơn `LinkedList` trong 99% các bài toán CRUD thông thường, kể cả việc chèn ở giữa mảng.

## 9. Best Practices (Thực hành Tốt nhất)

- **Luôn lập trình hướng Interface (Code to Interface):**
  - TỐT: `List<String> names = new ArrayList<>();`
  - TỒI: `ArrayList<String> names = new ArrayList<>();` (Bạn sẽ mất khả năng chuyển đổi sang LinkedList hay CopyOnWrite dễ dàng sau này).
- **Ưu tiên `List.of()`:** Thay vì dùng `Arrays.asList()`, hãy dùng `List.of()` nếu bạn cần một List hằng số (Constants). `List.of()` tối ưu RAM hơn và an toàn tuyệt đối (Immutable).
- **Rule of Thumb:** Khởi tạo mặc định của bạn luôn luôn phải là `ArrayList`. Trừ khi bạn có một lý do cấu trúc dữ liệu RẤT CỤ THỂ, nếu không ĐỪNG dùng `LinkedList`.
- **Clear List cẩn thận:** Khi muốn làm sạch List để tái sử dụng, gọi `list.clear()` thay vì gán `list = new ArrayList<>()` để tránh bắt Garbage Collector làm việc quá sức.

## 10. Common Mistakes (Các lỗi Kinh điển)

- **Xóa phần tử số nguyên (Integer) bị nhầm lẫn:**
  ```java
  List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
  list.remove(1); // CẨN THẬN! 
  ```
  Lệnh này XÓA PHẦN TỬ Ở INDEX BẰNG 1 (Tức là xóa số 20). Nó KHÔNG xóa giá trị số 1. Nếu muốn xóa giá trị, phải ép kiểu: `list.remove(Integer.valueOf(1))`.

- **Thao tác trên `subList` gây rò rỉ bộ nhớ (Memory Leak):** 
  Như đã phân tích ở phần 4.3, việc giữ lại SubList sẽ cản trở JVM thu hồi List gốc. Hãy bọc nó lại thành mảng mới nếu muốn giữ lâu dài: `List<String> safeList = new ArrayList<>(list.subList(0, 10));`.

## 11. Interview Questions

**[Basic] Sự khác biệt giữa `List` và `Set` là gì?**
> *Gợi ý:* `List` có Index, bảo toàn thứ tự nhét vào và cho phép chứa dữ liệu trùng lặp (Duplicate). `Set` hoạt động dựa trên mã Băm (Hash), không có Index và từ chối dữ liệu trùng lặp.

**[Deep] Điểm khác biệt giữa `Arrays.asList()` và `List.of()` (Java 9)?**
> *Gợi ý:* 
> - `Arrays.asList()` trả về một List có kích thước cố định (Fixed-size). Không add/remove được, nhưng CÓ THỂ GHI ĐÈ (`set` được). Hơn nữa nó trỏ thẳng vào mảng gốc, sửa mảng gốc là List bị đổi theo. Nó cho phép null.
> - `List.of()` trả về List Bất biến hoàn toàn (Immutable). Không thể add/remove/set. Tách biệt với dữ liệu gốc. KHÔNG cho phép null (Bắn NullPointerException ngay lập tức).

**[Troubleshooting] Cho một `List<String> list = new ArrayList<>()`. Bạn viết vòng lặp `for(String s : list)` và gọi `list.remove(s)`. Chuyện gì xảy ra?**
> *Gợi ý:* Ứng dụng lập tức sập với lỗi `ConcurrentModificationException` do cơ chế Fail-fast của Iterator phát hiện List bị thay đổi kích thước ngầm.

**[Design] Hệ thống của bạn có 100 luồng đọc dữ liệu Cấu hình (Config) liên tục, nhưng chỉ thỉnh thoảng mới có 1 luồng cập nhật Config (Ghi). Bạn chọn triển khai `List` nào?**
> *Gợi ý:* `CopyOnWriteArrayList`. Vì thao tác Ghi ít nên chấp nhận chi phí O(N) để copy mảng. Bù lại 100 luồng đọc sẽ đạt được tốc độ O(1) Lock-free siêu việt mà không bị tranh chấp khóa (Lock Contention).

## 12. Exercises

- **Basic:** Khởi tạo một mảng bất biến chứa 5 ngôn ngữ lập trình bằng `List.of()`.
- **Implementation:** Viết hàm `removeBadWords(List<String> words)`. Duyệt qua List và xóa toàn bộ các từ bắt đầu bằng chữ "Bad" một cách an toàn (Sử dụng `ListIterator` hoặc hàm `removeIf`).
- **Debug:** Viết một đoạn code cố tình tạo ra lỗi `ConcurrentModificationException` trên một `ArrayList`. Sau đó sửa lỗi bằng cách dùng `Collections.synchronizedList`, chạy lại và giải thích tại sao lỗi vẫn còn (Gợi ý: synchronizedList vẫn ném CME nếu tự duyệt for-each mà không bọc khối `synchronized` bên ngoài).
- **Design:** Viết một Wrapper Class `LoggingList implements List<T>`. Bên trong nó ôm 1 cái `ArrayList` thực sự (Proxy Pattern). Hãy Ghi đè hàm `add()` sao cho mỗi lần thêm phần tử, nó sẽ `System.out.println("Đã thêm: " + element)` trước khi nhét vào mảng thật.

## 13. References & Cross References

- **See Also:** [55-ArrayList.md](55-ArrayList.md), [56-LinkedList.md](56-LinkedList.md), [192-CopyOnWriteArrayList.md](192-CopyOnWriteArrayList.md).
- **Prerequisites:** [53-Collection.md](53-Collection.md).
- **Next Chapters:** [55-ArrayList.md](55-ArrayList.md).
- **Official Documentation:** [Java 8 List API](https://docs.oracle.com/javase/8/docs/api/java/util/List.html).
- **Advanced Reading:** *Effective Java (Joshua Bloch)* - Item 62: Tương tác với Collections qua Interface.
