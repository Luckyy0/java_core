```yaml
Difficulty: Medium
Prerequisites:
  - 56-Collection
  - 42-Interfaces
  - 92-Generics
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Very High (Câu hỏi ArrayList vs LinkedList, Arrays.asList vs List.of)
Production Importance: Extreme (90% cấu trúc dữ liệu bạn dùng hằng ngày là List)
Java Version:
  - Java 1.2 (Ra mắt List Interface)
  - Java 8 (Thêm sort, replaceAll)
  - Java 9 (Thêm List.of)
  - Java 21 (List implement SequencedCollection)
```

# 57 - Giao diện List (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Interface `Collection` (bài 56) cung cấp khả năng lưu trữ, nhưng nó **HOÀN TOÀN THIẾU vắng khái niệm về Vị trí (Position/Index)**. Bạn không thể nói với `Collection` rằng: *"Hãy lấy cho tôi phần tử thứ 5"*. 
`java.util.List<E>` ra đời để giải quyết bài toán đó. Nó mang đến Trục Tọa Độ Số Nguyên (Integer Index) chạy từ `0` đến `size() - 1`. Nhờ có Index, `List` không chỉ giữ nguyên Thứ Tự chèn vào, mà còn cho phép Truy cập Ngẫu nhiên (Random Access) siêu tốc, và đặc biệt là **CHO PHÉP CHỨA CÁC PHẦN TỬ TRÙNG LẶP**.
Kết thúc bài này, bạn sẽ thấu hiểu sức mạnh của `List`, phân biệt được sự nguy hiểm giữa `Arrays.asList` và `List.of`, thấu hiểu cái bẫy Memory Leak của hàm `subList`, và cách duyệt ngược danh sách bằng `ListIterator`.

## 2. Interface Anatomy (Giải Phẫu Giao Diện)

**Chữ Ký (Signature):**
```java
// Từ Java 21, List kế thừa thêm SequencedCollection
public interface List<E> extends Collection<E> {
    // 1. Positional Access (Truy xuất vị trí)
    E get(int index);
    E set(int index, E element);
    void add(int index, E element);
    E remove(int index);
    
    // 2. Search (Tìm kiếm)
    int indexOf(Object o);
    int lastIndexOf(Object o);
    
    // 3. Iteration (Duyệt)
    ListIterator<E> listIterator();
    ListIterator<E> listIterator(int index);
    
    // 4. View (Khung nhìn)
    List<E> subList(int fromIndex, int toIndex);
    
    // 5. Java 8+ Default Methods
    default void replaceAll(UnaryOperator<E> operator) { ... }
    default void sort(Comparator<? super E> c) { ... }
    
    // 6. Java 9+ Factory Methods (Static)
    static <E> List<E> of(E... elements) { ... }
}
```

**Mục Đích (Purpose):**
`List` là một Danh Sách Tuyến Tính (Linear Sequence). Nó là lớp trừu tượng thay thế cho Mảng Tĩnh (Raw Array), mang lại khả năng dãn nở kích thước động nhưng vẫn giữ được đặc tính truy cập O(1) qua Index. 

## 3. Core Concept (Khái Niệm Cốt Lõi)

Sự khác biệt cốt lõi nhất giữa `List` và các tập hợp khác:
- **Ordered (Có thứ tự):** Bạn chèn phần tử A trước, B sau. Khi in ra, chắc chắn A sẽ đứng trước B.
- **Indexed (Đánh chỉ mục):** Mỗi phần tử bị khóa chặt vào một con số nguyên `index`.
- **Duplicates Allowed (Cho phép trùng lặp):** Cùng một Object có thể xuất hiện ở Index 0, Index 5 và Index 100.
- **Null Allowed:** Hầu hết các implementation (trừ các List bất biến sinh ra từ `List.of`) đều cho phép chứa 1 hoặc nhiều giá trị `null`.

Các Implementation chính của `List`:
- `ArrayList`: Mảng dãn nở động (90% thời gian bạn sẽ dùng cái này).
- `LinkedList`: Danh sách liên kết kép (Dùng khi cần làm Queue/Stack).
- `Vector` / `Stack`: Mảng động an toàn đa luồng bằng khóa (Đồ cổ Legacy - CẤM DÙNG).
- `CopyOnWriteArrayList`: List an toàn đa luồng hiện đại, tối ưu cho Read-Heavy (Đã học ở Bài 201).

## 4. Key Methods (Phương Thức Đặc Quyền)

Vì đã kế thừa `Collection`, `List` có sẵn `add`, `remove`, `size`. Nhưng nó bổ sung thêm vũ khí hạng nặng:

- **`E get(int index)`**: Lấy giá trị tại vị trí index. Nếu vượt rào sẽ bị ăn vả `IndexOutOfBoundsException`.
- **`E set(int index, E element)`**: Ghi đè giá trị mới vào vị trí index, **TRẢ VỀ GIÁ TRỊ CŨ** (Rất tiện lợi để swap).
- **`void add(int index, E element)`**: Chèn một phần tử vào giữa, HẬU QUẢ: Tất cả các phần tử phía sau phải "Lùi Lại" (Shift Right) 1 bước để nhường chỗ.
- **`int indexOf(Object o)`**: Tìm con số index của phần tử `o` đầu tiên (Tính từ trái qua phải). 
- **`ListIterator<E> listIterator()`**: Trả về một con trỏ Duyệt Danh Sách Siêu Cấp (Có thể đi lùi).

## 5. Time & Space Complexity (Độ Phức Tạp)

> [!CAUTION]
> Tương tự Collection, Big O của `List` thay đổi 180 độ tùy vào Implementation!

| Phương Thức | `ArrayList` (Mảng) | `LinkedList` (Con Trỏ) | Phân Tích Kỹ Thuật |
| :--- | :--- | :--- | :--- |
| **`get(index)`** | **O(1)** (Chớp Mắt) | O(N) (Chậm Như Sên) | Nhờ toán học con trỏ bộ nhớ, ArrayList nhảy vọt thẳng đến Ô nhớ cần tìm. LinkedList phải dò từ đầu. |
| **`add(value)`** (Cuối) | O(1) Amortized | O(1) | ArrayList lâu lâu sẽ bị khựng lại O(N) để dãn nở mảng, còn LinkedList luôn mượt mà nối đuôi O(1). |
| **`add(index, val)`** | O(N) (Dịch Mảng) | O(N) Dò + O(1) Nối | Chèn vào vị trí 0 của ArrayList 1 triệu phần tử sẽ khiến nó phải dời chỗ 1 triệu Object! |
| **`remove(index)`** | O(N) (Dịch Mảng) | O(N) Dò + O(1) Bẻ | Xóa phần tử đầu của ArrayList cũng tốn O(N) để dồn toàn bộ mảng lên trước 1 bước. |
| **CPU Cache Locality**| **Hoàn Hảo (Cache Hit)** | Tệ Hại (Cache Miss) | Dữ liệu ArrayList nằm sát rạt nhau trên RAM nên CPU đọc cực nhanh. Dữ liệu LinkedList nằm rải rác tứ tung. |

## 6. Memory Impact & Bẫy Chết Người `subList`

Phương thức **`List<E> subList(int fromIndex, int toIndex)`** là một tính năng siêu việt để cắt lấy một khúc của mảng gốc. Tuy nhiên, nó chứa Độc Tánh (Memory Leak Trap).

*Tại sao có độc?*
Hàm `subList` KHÔNG HỀ sao chép dữ liệu ra một List mới. Nó trả về một `SubList Object` chỉ đơn giản là ôm lấy 2 con trỏ `offset` và `size`, rồi **TRỎ THẲNG** vào mảng gốc.
- **Tác Dụng:** Vô cùng tiết kiệm RAM và CPU (O(1)). Sửa Sublist là mảng gốc bị đổi theo.
- **HẬU QUẢ (Memory Leak):** Giả sử bạn có 1 ArrayList `BigData` 100GB (Chứa 1 triệu phần tử). Bạn gọi `subList(0, 10)` lấy ra 10 phần tử đầu tiên để xài, và vứt bỏ biến `BigData`. Bạn nghĩ Garbage Collector sẽ dọn 100GB đó? KHÔNG! Vì cái SubList 10 phần tử kia vẫn ngầm chứa Reference trỏ thẳng vào vùng nhớ 100GB, khiến JVM không dám xóa mảng khổng lồ đó!

👉 *Cách Hóa Giải:* Nếu muốn giữ lại khúc nhỏ, hãy dùng nó để bọc ra 1 List hoàn toàn mới (Đứt đuôi nòng nọc): 
`List<String> safeList = new ArrayList<>(bigList.subList(0, 10));`

## 7. Thread Safety & Bẫy Ép Kiểu Xóa

- Mặc định, `List` không hề an toàn đa luồng (Sẽ quăng `ConcurrentModificationException`).
- **Cạm Bẫy Hàm Remove(int) vs Remove(Object):**
  Lỗi kinh điển của lập trình viên khi làm việc với `List<Integer>`:
  ```java
  List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
  list.remove(1); // CẨN THẬN! Xóa phần tử số 20 (tại Index = 1), HAY xóa số 1?
  ```
  Trong Java, số nguyên `1` mặc định là kiểu `int`. Trình biên dịch sẽ gọi hàm `remove(int index)`. Lệnh này XÓA PHẦN TỬ Ở VỊ TRÍ INDEX BẰNG 1 (tức là xóa số 20).
  Nếu muốn xóa theo Giá Trị (Value), bạn bắt buộc phải ép kiểu thành Object: `list.remove(Integer.valueOf(1));`.

## 8. Execution Flow: Quyền Năng Của `ListIterator`

`Collection` chỉ có `Iterator` (Chỉ biết đi tới `next()`). Nhưng `List` sở hữu `ListIterator<E>`. Nó là một con trỏ có thể đi 2 chiều (Bi-Directional).
- `hasNext()` / `next()`: Đi Tới.
- `hasPrevious()` / `previous()`: Đi Lùi (Duyệt ngược từ dưới lên trên).
- `add(E)`: Chèn ngay 1 phần tử vào Đằng Trước con trỏ hiện tại.
- `set(E)`: Ghi đè phần tử Vừa Mới Bị Bước Qua (Trả về bởi `next` hoặc `previous`).
Nhờ `ListIterator`, bạn có thể Thêm/Xóa/Sửa mảng TRONG LÚC ĐANG DUYỆT mà không bị quăng bom `ConcurrentModificationException`.

## 9. Source Code Analysis (Nâng Cấp Java 8)

Từ Java 8, `List` được bơm 2 hàm `default` để tiện cho Lập trình Hàm: `replaceAll` và `sort`. Mổ xẻ hàm `sort`:

```java
default void sort(Comparator<? super E> c) {
    // 1. Chuyển List thành Array tĩnh để thao tác cho nhanh (O(1) indexing)
    Object[] a = this.toArray(); 
    
    // 2. Chạy thuật toán Timsort (Siêu việt) của lớp Arrays
    Arrays.sort(a, (Comparator) c);
    
    // 3. Đổ ngược dữ liệu đã sắp xếp về lại List bằng ListIterator
    ListIterator<E> i = this.listIterator();
    for (Object e : a) {
        i.next(); // Tiến 1 bước
        i.set((E) e); // Ghi đè phần tử mới vào vị trí cũ
    }
}
```
Thiết kế này chứng minh: Thuật toán sắp xếp trong Array tĩnh Luôn Luôn Nhanh Hơn là cố gắng hoán vị các Node trong LinkedList hay ArrayList trực tiếp.

## 10. Code Example (Cuộc Chiến Chế Tạo List Bất Biến)

Sự khác biệt Một Trời Một Vực giữa Java 1.2 và Java 9:

```java
import java.util.Arrays;
import java.util.List;
import java.util.ArrayList;

public class ListCreationDemo {
    public static void main(String[] args) {
        // CÁCH 1: Arrays.asList (Legacy - Nửa Mùa)
        List<String> list1 = Arrays.asList("A", "B", null); 
        // ❌ Không thể add/remove (Size cố định)
        // ✅ CÓ THỂ set (Ghi đè): list1.set(0, "Z");
        // ✅ CÓ THỂ chứa giá trị null
        
        // CÁCH 2: List.of (Java 9 - Bất Biến Tuyệt Đối - Cực kỳ Nhẹ)
        List<String> list2 = List.of("A", "B"); 
        // ❌ Không thể add/remove. 
        // ❌ KHÔNG THỂ set. Nó là cục đá tảng (Immutable).
        // ❌ KHÔNG THỂ chứa null (Quăng NullPointerException ngay tắp lự).
        
        // CÁCH 3: Muốn có một ArrayList Mutable thật sự từ 1 mảng cho sẵn?
        // Bắt buộc phải BỌC (Wrap) cái List nửa mùa/bất biến vào Constructor:
        List<String> list3 = new ArrayList<>(List.of("A", "B"));
        list3.add("C"); // Xài vô tư!
    }
}
```

## 11. Interview Questions

**1. [Hiệu Năng] So sánh hiệu năng của `ArrayList` và `LinkedList`? Bạn nên ưu tiên dùng class nào?**
- **Mục đích:** Phân loại Junior và Mid-level (Hiểu về Memory & CPU Cache).
- **Giải thích / Trả lời:** `ArrayList` dùng mảng liên tục, truy cập O(1), chèn/xóa O(N). `LinkedList` dùng con trỏ Node rải rác, truy cập O(N), chèn/xóa O(1) (tại con trỏ). *Thực tế:* 99% trường hợp PHẢI dùng `ArrayList`. Vì kiến trúc RAM và CPU Cache cực kỳ yêu thích dữ liệu nằm kề nhau (Cache Locality). Việc `LinkedList` tạo Node mới (alloc memory) và trượt Cache Miss liên tục khiến nó thực thi chậm hơn cả việc `ArrayList` phải sao chép dời mảng O(N). Chỉ dùng LinkedList làm `Queue` thao tác ở 2 đầu.

**2. [Lỗ Hổng] Chuyện gì xảy ra nếu bạn gọi `list.remove(2)` trên một `List<Integer>` chứa các giá trị `[2, 3, 4]`?**
- **Mục đích:** Đánh giá độ cẩn thận với Auto-Boxing.
- **Giải thích / Trả lời:** Hàm sẽ xóa phần tử ở VỊ TRÍ INDEX 2 (tức là số `4`), chứ KHÔNG phải xóa số `2`. Vì Java mặc định số nguyên là `int`, nên nó gọi hàm `remove(int index)`. Muốn xóa Object `2`, phải gọi `list.remove(Integer.valueOf(2))`.

**3. [Kiến Trúc] Lớp `Vector` khác gì so với `ArrayList`? Tại sao không ai dùng `Vector` nữa?**
- **Mục đích:** Kiểm tra kiến thức Legacy Code.
- **Giải thích / Trả lời:** Điểm khác lớn nhất: `Vector` là Thread-Safe (An toàn đa luồng), còn `ArrayList` thì không. Không ai dùng Vector nữa vì nó dùng cơ chế Khóa Thô (Coarse-grained `synchronized` lock) dán lên TOÀN BỘ các hàm. Điều này bóp nghẹt hiệu năng khủng khiếp, làm hệ thống chậm rùa bò ngay cả khi chạy đơn luồng. Nếu cần đa luồng hiện nay, lập trình viên sẽ dùng `CopyOnWriteArrayList` hoặc `Collections.synchronizedList()`.

**4. [Nâng Cao] Kể tên 1 trường hợp mà `ArrayList` có thể gây lãng phí lớn (Memory Leak) và cách khắc phục?**
- **Mục đích:** Đánh giá hiểu biết sâu về hàm `subList()`.
- **Giải thích / Trả lời:** Đó là khi gọi hàm `subList` trên một ArrayList khổng lồ và lưu trữ cái SubList đó. Vì SubList chỉ là một Khung Nhìn (View) ôm tham chiếu trỏ thẳng vào mảng khổng lồ bên dưới, Garbage Collector sẽ không thể dọn dẹp mảng lớn, gây rò rỉ bộ nhớ. Cách khắc phục: Dùng SubList bọc lại để tạo thành 1 ArrayList mới hoàn toàn: `new ArrayList<>(bigList.subList(0, 10))`.

**5. [Khái Niệm] Spliterator của List có gì đặc biệt hơn so với Spliterator của Set?**
- **Mục đích:** Hiểu sâu về cấu trúc song song (Parallel Streams).
- **Giải thích / Trả lời:** Spliterator của `List` luôn mang thuộc tính `Spliterator.ORDERED` (Giữ nguyên thứ tự), `SIZED` và `SUBSIZED` (Có thể dự đoán chính xác được số lượng phần tử khi chặt đôi mảng). Điều này giúp quá trình Stream Song Song (Parallel Stream) trên List hoạt động cực kỳ mượt mà và chia để trị chính xác, trái ngược với `HashSet` (Không có Ordered, không tính toán nhanh được điểm cắt).

## 12. Exercises

- **Basic:** Tạo một `ArrayList` chứa các chữ cái từ A đến E. Dùng `ListIterator` lùi dần (dùng `hasPrevious`) để in mảng ngược lại ra màn hình.
- **Implementation:** Viết một đoạn mã chứng minh Memory Leak của `subList`. Tạo 1 List lớn 10 triệu Object. Lấy `subList(0, 5)`. Cố gắng quan sát RAM (hoặc dùng Runtime memory đo đạc) xem vùng nhớ có giảm không khi ta gọi `System.gc()`. Sau đó đổi sang bọc SubList bằng lệnh `new ArrayList<>()`, đo đạc lại để thấy sự khác biệt.
- **Architecture (Khó):** Nếu `List` cho phép thêm, xóa, lấy ngẫu nhiên theo chỉ mục. Hãy suy nghĩ và viết 1 bảng phân tích: Nếu ta DÙNG `ArrayList` để tạo ra một cấu trúc dữ liệu `Stack` (Vào Sau Ra Trước LIFO) bằng cách chỉ dùng hàm `add(value)` và `remove(size()-1)`, thì hiệu năng của Stack này (về Big O) có tốt không? Tại sao class `Stack` mặc định của Java lại bị hắt hủi (Gợi ý: Do nó kế thừa từ `Vector`)?

## 13. References & Cross References
- **See Also:** [58-ArrayList.md](58-ArrayList.md), [59-LinkedList.md](59-LinkedList.md), [201-Concurrent-Collections.md](../10-Concurrency-Multithreading/201-Concurrent-Collections.md).
- **Prerequisites:** [56-Collection.md](56-Collection.md).
- **Official Documentation:** [Interface List (Oracle Documentation)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html).
