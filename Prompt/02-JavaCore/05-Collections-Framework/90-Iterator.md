# Iterator và ListIterator (`java.util.Iterator<E>`)

> **Mức độ:** Cơ bản đến Trung cấp | **Phiên bản Java:** Java 1.2+ (`forEachRemaining` từ Java 8, `removeIf` trên `Collection` từ Java 8)

---

## 1. Tổng quan và bài toán cốt lõi

Làm thế nào để viết một đoạn code duyệt qua mọi phần tử của một tập hợp mà **không cần biết bên dưới là mảng liên tiếp (`ArrayList`), danh sách liên kết (`LinkedList`), hay cây nhị phân (`TreeSet`)**? Nếu bắt người dùng tự dùng chỉ số `for (int i = 0; i < size; i++)`, cấu trúc không có chỉ số như `Set` sẽ bó tay, còn `LinkedList.get(i)` sẽ rơi vào thảm họa độ phức tạp $O(N^2)$!

**Iterator Pattern** (`java.util.Iterator<E>`) giải quyết bài toán này bằng cách đóng gói con trỏ và trạng thái duyệt vào một đối tượng thống nhất, cho phép duyệt tuần tự bất kỳ `Iterable<E>` nào với độ phức tạp $O(N)$, đồng thời hỗ trợ xóa phần tử an toàn ngay trong khi đang duyệt.

---

## 2. Cơ chế nội tại: Fail-Fast và `modCount`

Bên trong `ArrayList`, lớp nội `Itr implements Iterator<E>` duy trì ba biến trạng thái cốt lõi:

```java
private class Itr implements Iterator<E> {
    int cursor;       // Chỉ số phần tử tiếp theo sẽ trả về
    int lastRet = -1; // Chỉ số phần tử vừa trả về gần nhất (-1 nếu đã xóa)
    int expectedModCount = modCount; // Bản chụp bộ đếm sửa đổi tại lúc tạo Iterator
}
```

Cơ chế **Fail-Fast (phát hiện lỗi sớm)** hoạt động như sau:
1. Mỗi thao tác thay đổi cấu trúc danh sách gốc (`add`, `remove`, `clear`) làm tăng biến `protected transient int modCount` của `ArrayList` lên 1.
2. Khi `next()` hoặc `remove()` được gọi trên `Iterator`, phương thức `checkForComodification()` kiểm tra `if (modCount != expectedModCount)`. Nếu khác nhau (tức danh sách gốc đã bị sửa đổi từ bên ngoài Iterator trong lúc đang duyệt), Iterator lập tức ném **`ConcurrentModificationException`** thay vì đọc sai lệch vị trí hoặc bỏ sót phần tử âm thầm.
3. Khi gọi chính **`it.remove()`**, Iterator tự xóa phần tử tại `lastRet` và chủ động đồng bộ lại `expectedModCount = modCount`, nên không xảy ra xung đột.

---

## 3. Vòng lặp `for-each` và cách xóa phần tử an toàn

### 3.1. Vòng lặp `for-each` thực chất là cú pháp rút gọn của `Iterator`

Khi bạn viết vòng lặp nâng cao (`enhanced for loop`):
```java
for (String s : list) {
    if (s.startsWith("tmp")) {
        list.remove(s); // NGUY HIỂM: Ném ConcurrentModificationException!
    }
}
```
Trình biên dịch Java biên dịch đoạn code trên tương đương với:
```java
for (Iterator<String> it = list.iterator(); it.hasNext(); ) {
    String s = it.next();
    if (s.startsWith("tmp")) {
        list.remove(s); // Sửa trực tiếp list -> modCount tăng, nhưng it.expectedModCount không đổi!
    }
}
```
Ở lượt gọi `it.next()` tiếp theo, `modCount != expectedModCount` khiến `ConcurrentModificationException` nổ ra (ngoại trừ một trường hợp tình cờ bỏ sót khi xóa đúng phần tử áp chót của `ArrayList`, khi `cursor == size` làm `hasNext()` trả về `false` và thoát vòng lặp sớm!).

### 3.2. Ba cách xóa phần tử an toàn khi đang duyệt

```java
List<String> items = new ArrayList<>(List.of("a", "tmp1", "b", "tmp2"));

// Cách 1 (KHUYẾN NGHỊ TỪ JAVA 8+): Collection.removeIf — ngắn gọn, an toàn và tối ưu O(N) cho ArrayList
items.removeIf(s -> s.startsWith("tmp"));

// Cách 2: Dùng tường minh Iterator.remove()
Iterator<String> it = items.iterator();
while (it.hasNext()) {
    if (it.next().startsWith("tmp")) {
        it.remove(); // Luôn xóa phần tử it.next() vừa trả về trước đó
    }
}
```

**Lưu ý tối ưu của `ArrayList.removeIf`:** Khác với `it.remove()` phải dịch mảng `System.arraycopy` mỗi lần xóa một phần tử (có thể lên tới $O(N^2)$ nếu xóa nhiều phần tử trong `ArrayList` lớn), `ArrayList.removeIf()` dùng `BitSet` dồn mảng **một lượt duy nhất**, đạt độ phức tạp $O(N)$ chuẩn xác!

---

## 4. `ListIterator` và so sánh các phương thức duyệt

`ListIterator<E>` kế thừa `Iterator<E>`, chỉ dành riêng cho các `List`, cho phép duyệt **hai chiều** và chỉnh sửa dữ liệu tại chỗ:

```java
List<String> names = new ArrayList<>(List.of("An", "Binh", "Cuong"));
ListIterator<String> lit = names.listIterator(names.size()); // Đặt con trỏ ở cuối danh sách

while (lit.hasPrevious()) {
    String current = lit.previous();
    if ("Binh".equals(current)) {
        lit.set("Binh (Updated)"); // Thay thế phần tử vừa đọc
        lit.add("Dung");           // Chèn phần tử mới tại vị trí hiện tại
    }
}
```

| Tiêu chí | `Iterator<E>` | `ListIterator<E>` | `Enumeration<E>` (Legacy JDK 1.0) |
| :--- | :--- | :--- | :--- |
| **Áp dụng cho** | Mọi `Collection` (`List`, `Set`, `Queue`) | Chỉ các lớp `List` | Các lớp cũ (`Vector`, `Hashtable`) |
| **Chiều duyệt** | Chỉ tiến về phía trước (`next`) | Hai chiều (`next` & `previous`) | Chỉ tiến về phía trước |
| **Thao tác sửa dữ liệu** | Chỉ xóa (`remove`) | Thêm (`add`), Sửa (`set`), Xóa (`remove`) | Chỉ đọc (không thể sửa) |
| **Truy vấn chỉ số** | Không | Có (`nextIndex()`, `previousIndex()`) | Không |
| **Chuyển đổi hiện đại** | Chuẩn hiện tại + `forEachRemaining` | Chuẩn hiện tại cho `List` | Có `enumeration.asIterator()` từ Java 9+ |

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Phân biệt `Iterator` và `ListIterator`? Khi nào bắt buộc dùng `ListIterator`?
- **Mục đích của câu hỏi:** Kiểm tra sự nắm rõ hợp đồng và giới hạn của từng bộ duyệt trong Collections Framework.
- **Giải thích / Trả lời:** `Iterator` hỗ trợ mọi `Collection` (kể cả `Set` và `Queue` không có chỉ số), chỉ duyệt tiến một chiều và chỉ hỗ trợ xóa (`remove()`). `ListIterator` kế thừa `Iterator` nhưng chỉ có trên `List`: cho phép đặt vị trí xuất phát bất kỳ (`listIterator(index)`), duyệt ngược từ cuối về đầu (`hasPrevious()`, `previous()`), biết chỉ số hiện tại (`nextIndex()`, `previousIndex()`), đồng thời cho phép thay thế (`set(e)`) và chèn thêm (`add(e)`) phần tử an toàn ngay trong khi duyệt.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `Set` cũng có `listIterator()` hoặc nghĩ `Iterator` có sẵn phương thức `add()`.
- **Điểm cộng:** Chỉ rõ `list.listIterator(list.size())` là cách sạch sẽ và $O(N)$ để duyệt ngược một `LinkedList` (thay vì vòng `for (int i = size - 1; i >= 0; i--)` dùng `get(i)` bị $O(N^2)$).

### Câu hỏi 2: Tại sao `Iterator.remove()` không nhận tham số phần tử cần xóa?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về trạng thái con trỏ bên trong Iterator (`cursor`, `lastRet`).
- **Giải thích / Trả lời:** `Iterator` đại diện cho một vị trí duyệt tuần tự cụ thể. Trong `Itr`, biến `lastRet` ghi nhớ chính xác chỉ số (hoặc node) của phần tử vừa được `next()` trả ra gần nhất. Khi gọi `it.remove()`, Iterator xóa ngay chính phần tử tại `lastRet` đó rồi đặt lại `lastRet = -1` để đánh dấu rằng phần tử hiện tại đã bị xóa. Không cần truyền tham số phần tử vì Iterator đã giữ trực tiếp vị trí con trỏ, giúp thao tác xóa trên `LinkedList` hay `HashMap.entrySet()` chỉ tốn $O(1)$ thay vì phải tìm kiếm lại từ đầu.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng chỉ vì cho tiện cú pháp.
- **Điểm cộng:** Nêu luôn hành vi khi gọi `it.remove()` trước `it.next()` hoặc gọi `it.remove()` hai lần liên tiếp: `lastRet == -1` sẽ khiến phương thức ném **`IllegalStateException`**.

### Câu hỏi 3: Điều gì xảy ra nếu gọi `it.remove()` mà chưa từng gọi `it.next()`, hoặc gọi `it.remove()` hai lần liên tiếp?
- **Mục đích của câu hỏi:** Kiểm tra khả năng đọc hiểu biên trạng thái (`lastRet`) của giao thức Iterator.
- **Giải thích / Trả lời:** Cả hai trường hợp đều ném `IllegalStateException`. Hợp đồng của `Iterator.remove()` quy định chỉ được phép xóa một lần cho mỗi lần gọi `next()`. Ban đầu `lastRet = -1`; chỉ sau khi `next()` chạy thành công, `lastRet` mới trỏ tới phần tử vừa trả về. Ngay sau khi `it.remove()` thực thi, `lastRet` bị reset về `-1`, nên gọi tiếp `it.remove()` mà chưa gọi `next()` sẽ lập tức bị từ chối bằng `IllegalStateException`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời nó ném `NoSuchElementException` hoặc `ConcurrentModificationException`.
- **Điểm cộng:** Nhấn mạnh thêm trên `ListIterator`: gọi `lit.set(e)` ngay sau `lit.remove()` hoặc `lit.add(e)` mà chưa gọi `next()`/`previous()` tiếp theo cũng sẽ ném `IllegalStateException` vì lý do y hệt (`lastRet == -1`).

### Câu hỏi 4: Kể ra 3 cách duyệt ngược một danh sách `List<T>` và chỉ ra rủi ro hiệu năng nếu dùng trên `LinkedList`?
- **Mục đích của câu hỏi:** Kiểm tra tư duy kết hợp cấu trúc dữ liệu với cơ chế duyệt.
- **Giải thích / Trả lời:**
  1. `ListIterator`: `var it = list.listIterator(list.size()); while (it.hasPrevious()) ...` — chạy $O(N)$ cho cả `ArrayList` lẫn `LinkedList`.
  2. Vòng lặp chỉ số ngược `for (int i = list.size() - 1; i >= 0; i--) list.get(i)` — đạt $O(N)$ trên `ArrayList`, nhưng **rơi xuống $O(N^2)$ thảm họa trên `LinkedList`** vì mỗi lần `get(i)` phải men theo con trỏ từ đầu hoặc cuối danh sách.
  3. Từ **Java 21 LTS (JEP 431)**: `for (T item : list.reversed())` — tạo góc nhìn đảo ngược chuẩn `SequencedCollection`, duyệt hai chiều $O(N)$ cho cả `ArrayList` và `LinkedList` mà không cần sao chép mảng mới!
- **Sai lầm hay gặp (Điểm trừ):** Quên bẫy `get(i)` $O(N^2)$ trên `LinkedList` hoặc tạo bản sao đảo ngược tốn bộ nhớ chỉ để đọc.
- **Điểm cộng:** Biết giới thiệu `list.reversed()` của **Java 21 LTS (Sequenced Collections)** như cách hiện đại, gọn và an toàn nhất.

### Câu hỏi 5: Cơ chế Fail-Fast của `ConcurrentModificationException` có đảm bảo an toàn đa luồng thực sự không?
- **Mục đích của câu hỏi:** Phân biệt *Fail-Fast trên nỗ lực tốt nhất (best-effort)* để phát hiện bug đơn luồng với cơ chế đồng bộ đa luồng thực sự.
- **Giải thích / Trả lời:** **Không tuyệt đối.** Javadoc của JDK nhấn mạnh hành vi Fail-Fast hoạt động trên cơ sở **best-effort** nhằm giúp phát hiện sớm lỗi lập trình (thường là tự sửa collection trong khi đang lặp, hoặc chia sẻ collection không đồng bộ giữa các luồng). Biến `modCount` không phải là `volatile`, nên trong môi trường đa luồng, một luồng đọc có thể nhìn thấy giá trị cũ do CPU cache mà không ném ngoại lệ ngay, hoặc ngược lại đọc phải dữ liệu hỏng trước khi `modCount` kịp cập nhật. Vì vậy tuyệt đối không dùng `try-catch (ConcurrentModificationException)` làm luồng điều khiển nghiệp vụ; với đa luồng hãy dùng collection an toàn (`ConcurrentHashMap`, `CopyOnWriteArrayList`) có **Weakly Consistent** hoặc **Snapshot Iterator**.
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng `ConcurrentModificationException` là cơ chế khóa an toàn đa luồng hoặc viết logic dựa vào `catch (ConcurrentModificationException)`.
- **Điểm cộng:** Giải thích đúng hiện tượng "lỗ hổng phần tử áp chót" ngay cả trong đơn luồng: xóa đúng phần tử ở vị trí `size - 2` bằng `list.remove(...)` trong vòng `for-each` trên `ArrayList` khiến `cursor == size`, `hasNext()` trả `false` và không ném `ConcurrentModificationException` dù danh sách vừa bị phá quy tắc!

---

## 6. Bài tập thực hành (Exercises)

1. **Thử nghiệm bẫy xóa phần tử trong vòng `for-each`:** Tạo `ArrayList<String>` chứa `["A", "B", "C", "D"]`. Thử xóa `"B"` (sẽ ném `ConcurrentModificationException`), rồi thử xóa `"C"` (phần tử áp chót!) để quan sát trường hợp ngoại lệ âm thầm bỏ qua phần tử `"D"`, sau đó viết lại bằng `removeIf` và `Iterator.remove()`.
2. **So sánh hiệu năng `ArrayList.removeIf` vs vòng lặp `it.remove()`:** Tạo danh sách 200.000 số nguyên, đo thời gian lọc bỏ toàn bộ số chẵn bằng `Iterator.remove()` so với `list.removeIf(n -> n % 2 == 0)` để quan sát ưu thế $O(N)$ của `removeIf`.
3. **Duyệt ngược với `ListIterator` và `SequencedCollection` (Java 21+):** Khởi tạo một `LinkedList<String>` 100.000 phần tử, thực hành duyệt ngược bằng cả `listIterator(size)` và `list.reversed()`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Iterator<E>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html)
- [Oracle JDK 21 Documentation: Interface ListIterator<E>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ListIterator.html)
- Xem thêm: [Iterable](55-Iterable.md), [ArrayList](58-ArrayList.md), [LinkedList](59-LinkedList.md)
