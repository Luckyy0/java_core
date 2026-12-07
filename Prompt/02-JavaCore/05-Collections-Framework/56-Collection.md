```yaml
Difficulty: Easy
Prerequisites:
  - 55-Iterable
  - 42-Interfaces
  - 92-Generics
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Phân biệt Collection vs Collections, UnsupportedOperationException)
Production Importance: Extreme (Làm việc với mảng dữ liệu hằng ngày)
Java Version:
  - Java 1.2 (Ra mắt Collection Interface)
  - Java 8 (Thêm removeIf, stream, spliterator)
```

# 56 - Giao diện Collection (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `Iterable` (bài 55) chỉ cung cấp cho bạn một năng lực duy nhất là **"Lặp (Duyệt)"**, thì Giao diện `Collection` chính là nơi định nghĩa các năng lực để **"Thao Tác Dữ Liệu" (Thêm, Xóa, Đếm)**.
`java.util.Collection<E>` là Giao diện Gốc Rễ của mọi Cấu trúc dữ liệu trong Java (ngoại trừ nhánh `Map`). Nó thiết lập một "Bản Hợp Đồng" chuẩn mực quy định rằng: Bất cứ cái túi nào sinh ra để đựng đồ, đều phải biết cách nhét đồ vào, lấy đồ ra, và đếm xem có bao nhiêu món.
Kết thúc bài này, bạn sẽ nắm vững 4 nhóm phương thức cốt lõi của Collection, thành thạo các phép toán tập hợp (Bulk Operations) như Hợp/Giao/Trừ, và thoát khỏi cái bẫy chết người mang tên `UnsupportedOperationException`.

## 2. Interface Anatomy (Giải Phẫu Giao Diện)

**Chữ Ký (Signature):**
```java
public interface Collection<E> extends Iterable<E> {
    int size();
    boolean isEmpty();
    boolean contains(Object o);
    Iterator<E> iterator();
    Object[] toArray();
    <T> T[] toArray(T[] a);
    
    // Modification
    boolean add(E e);
    boolean remove(Object o);
    
    // Bulk Operations
    boolean containsAll(Collection<?> c);
    boolean addAll(Collection<? extends E> c);
    boolean removeAll(Collection<?> c);
    boolean retainAll(Collection<?> c);
    void clear();
    
    // Java 8+ Defaults
    default boolean removeIf(Predicate<? super E> filter) { ... }
    default Stream<E> stream() { ... }
}
```

**Mục Đích (Purpose):**
Là giao diện cha (Root interface) cho 3 nhóm cấu trúc dữ liệu chính: `List` (Danh sách), `Set` (Tập hợp) và `Queue` (Hàng đợi). Nó đảm bảo mọi tập hợp chứa Object Đơn Lẻ trong Java đều nói chung một ngôn ngữ API thống nhất.

## 3. Core Concept (Khái Niệm Cốt Lõi: Đa Hình Cấp Cao)

Nguyên tắc Lập trình Hướng Đối Tượng kinh điển nhất khi làm việc với Collection là: **"Code to an Interface" (Lập trình hướng giao diện)**.
Khi bạn viết một hàm nhận dữ liệu đầu vào, HÃY LUÔN để tham số là `Collection<E>` nếu bạn không thực sự cần đặc tính riêng của `List` hay `Set`.

*Ví dụ Tồi (Thiếu Tầm Nhìn):*
`public void printAll(ArrayList<String> items)` -> Hàm này bị trói buộc. Nếu đồng nghiệp truyền `HashSet` vào, code sẽ báo lỗi đỏ.

*Ví dụ Tốt (Đa Hình Vô Cực):*
`public void printAll(Collection<String> items)` -> Bất kỳ cái túi nào (List, Set, Queue) cũng truyền vào được.

## 4. Key Methods (Nhóm Phương Thức Cốt Lõi)

Interface `Collection` có hàng chục hàm, nhưng chúng tập trung vào 4 nhóm hành vi:
1. **Truy Vấn (Query):** 
   - `size()`: Trả về số lượng phần tử. (Tối đa là `Integer.MAX_VALUE`).
   - `isEmpty()`: Kiểm tra túi rỗng. Luôn dùng hàm này thay cho `size() == 0` vì tùy cấu trúc, `isEmpty` thường nhanh hơn (O(1)).
   - `contains(Object o)`: Kiểm tra túi có chứa phần tử o hay không.
2. **Sửa Đổi (Modification):** 
   - `add(E e)`: Bỏ 1 món vào. Trả về `true` nếu cái túi thực sự thay đổi (VD: `Set` từ chối phần tử trùng thì sẽ trả về `false`).
   - `remove(Object o)`: Lấy món `o` đầu tiên tìm thấy ném ra ngoài.
3. **Mảng Hóa (Array Operations):** 
   - `toArray()`: Đổ đồ trong túi ra một mảng tĩnh `Object[]`.
4. **Phép Toán Khối (Bulk Operations):** 
   - `addAll`: Hợp 2 tập hợp (Union).
   - `removeAll`: Lấy tập A trừ tập B (Difference).
   - `retainAll`: Tìm phần giao nhau giữa tập A và tập B (Intersection).

## 5. Time & Space Complexity (Bẫy Hiệu Năng Đa Hình)

> [!CAUTION]
> Tốc độ thực thi của các phương thức trong `Collection` HOÀN TOÀN PHỤ THUỘC vào Đứa Con Cụ Thể (Implementation) mà bạn đang khởi tạo trên Heap. 

Ví dụ kinh điển với hàm `contains(Object o)`:
- Nếu Object thực sự là `ArrayList`: `contains` sẽ phải chạy vòng lặp tìm từng phần tử từ trái qua phải -> **Độ phức tạp O(N)**. Nếu túi có 10 triệu phần tử, server của bạn sẽ treo.
- Nếu Object thực sự là `HashSet`: `contains` chạy thuật toán băm (Hash), nhảy thẳng vào vị trí ô nhớ cần tìm -> **Độ phức tạp O(1)**. Nhanh như một cú chớp mắt.
👉 Không bao giờ mù quáng gọi hàm mà không biết Class thực sự phía dưới là gì!

## 6. Lỗ Hổng Thiết Kế & Bẫy `UnsupportedOperationException`

Interface `Collection` có một triết lý thiết kế gây tranh cãi: **Các Optional Operations (Thao tác tùy chọn)**.
Docs của Oracle quy định: Các Class con **được phép TỪ CHỐI** cài đặt các hàm sửa đổi (`add`, `remove`, `clear`). Nếu từ chối, chúng phải ném ra `UnsupportedOperationException`.

*Kịch bản vỡ đầu của Fresher:*
```java
// Arrays.asList() trả về một Collection CỐ ĐỊNH KÍCH THƯỚC (Fixed-size)
Collection<String> myBag = Arrays.asList("A", "B"); 
myBag.add("C"); // BOM NỔ! Quăng UnsupportedOperationException và App Crash ngay lập tức!
```
*Bài Học:* Hãy cẩn thận khi nhận một `Collection` từ một API bên ngoài. Đừng tự tiện gọi `add()` hay `remove()` nếu bạn không chắc chắn nó là dạng Mutable (có thể sửa đổi).

## 7. Thread Safety (An Toàn Đa Luồng)

Mặc định, 99% các Collection cơ bản (như `ArrayList`, `HashSet`) ĐỀU KHÔNG AN TOÀN TRONG ĐA LUỒNG (Not Thread-Safe).
Nếu nhiều Threads cùng `add` hoặc `remove` phần tử cùng lúc, dữ liệu sẽ bị hỏng, ghi đè, hoặc văng `ConcurrentModificationException`.

*Giải pháp:*
1. (Kiểu cổ điển): Dùng `Collections.synchronizedCollection(myBag)` để bọc cái túi lại bằng khóa `synchronized`.
2. (Kiểu hiện đại & Tốt nhất): Dùng thẳng các cấu trúc dữ liệu trong gói `java.util.concurrent` (như `ConcurrentLinkedQueue`).

## 8. Nâng Cấp Java 8 (Source Code Analysis)

Sự bổ sung vĩ đại nhất của Java 8 cho Interface `Collection` là hàm `removeIf` và `stream()` thông qua từ khóa `default`.

```java
default boolean removeIf(Predicate<? super E> filter) {
    Objects.requireNonNull(filter);
    boolean removed = false;
    final Iterator<E> each = iterator(); // Lấy Iterator ra để duyệt an toàn
    while (each.hasNext()) {
        if (filter.test(each.next())) { // Chạy Lambda để test điều kiện
            each.remove(); // Dùng tính năng an toàn của Iterator để xóa
            removed = true;
        }
    }
    return removed;
}
```
Nhờ hàm `default` này, bạn có thể truyền thẳng một biểu thức Lambda vào để xóa hàng loạt dữ liệu siêu gọn, không cần viết vòng lặp `for-each` dễ bị lỗi như xưa.

## 9. Code Example (Bulk Operations & Default Methods)

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionDemo {
    public static void main(String[] args) {
        Collection<String> teamA = new ArrayList<>();
        teamA.add("Alice");
        teamA.add("Bob");
        teamA.add("Charlie");

        Collection<String> teamB = new ArrayList<>();
        teamB.add("Bob");
        teamB.add("David");

        // 1. Phép Giao Tập hợp (Intersection): Tìm người nằm trong cả 2 team
        teamA.retainAll(teamB); 
        System.out.println("Cả 2 team đều có: " + teamA); // In ra: [Bob]
        
        // Reset lại dữ liệu
        teamA.clear(); teamA.add("Alice"); teamA.add("Bob"); teamA.add("Charlie");

        // 2. Phép Trừ Tập hợp (Difference): Xóa những người có mặt trong teamB ra khỏi teamA
        teamA.removeAll(teamB);
        System.out.println("Team A (đã lọc team B): " + teamA); // In ra: [Alice, Charlie]

        // 3. Ứng dụng Java 8: Xóa bằng Predicate Lambda
        // Xóa tất cả tên có số ký tự > 5
        teamA.removeIf(name -> name.length() > 5);
        System.out.println("Sau khi cắt giảm biên chế: " + teamA); // Rỗng []
    }
}
```

## 10. Interview Questions

**1. [Kiến Trúc] Tại sao Interface `Collection` không có phương thức `get(int index)`?**
- **Mục đích:** Kiểm tra hiểu biết về sự phân nhánh List vs Set.
- **Giải thích / Trả lời:** Vì Giao diện `Collection` là thiết kế CHUNG cho cả `List` và `Set`. `List` (Mảng) xếp đồ theo thứ tự tuyến tính, nên nó có Số thứ tự (Index). `Set` (Tập hợp) như Hash ném đồ lộn xộn ngẫu nhiên vào các hộp băm (Buckets), nó HOÀN TOÀN KHÔNG CÓ THỨ TỰ. Việc gọi `get(3)` trên Set là bất khả thi và vô nghĩa. Do đó hàm `get()` chỉ tồn tại ở interface con là `List`.

**2. [Sự khác biệt] Phân biệt `Collection` và `Collections`?**
- **Mục đích:** Câu hỏi kinh điển nhất của Fresher.
- **Giải thích / Trả lời:** 
  - `Collection` (Không 's'): Là một Interface, gốc rễ của Cấu trúc dữ liệu chứa phần tử (Cha của List, Set).
  - `Collections` (Có 's'): Là một Lớp tiện ích (Utility Class) chứa toàn bộ các hàm `static` dùng chung (như hàm `sort()`, `shuffle()`, `binarySearch()`). Nó là tập hợp các thuật toán thao tác LÊN các Interface Collection, chứ bản thân nó KHÔNG PHẢI là chỗ để lưu trữ.

**3. [Bẫy Lỗi] Chuyện gì xảy ra nếu bạn gọi lệnh `myCollection.add()` trên kết quả trả về của hàm `Arrays.asList()` hoặc `List.of()`?**
- **Mục đích:** Đánh giá kinh nghiệm thực chiến xử lý Exception.
- **Giải thích / Trả lời:** Nó sẽ văng ra Exception `UnsupportedOperationException`. Hàm `Arrays.asList()` trả về một List ảo bọc lấy mảng nguyên thủy (Cố định kích thước). Hàm `List.of()` trả về một Immutable Collection (Bất biến tuyệt đối). Cả hai đều không cho phép tăng/giảm kích thước.

**4. [Hiệu Năng] Bạn viết một hàm nhận tham số là `Collection<String>`. Bên trong hàm, bạn duyệt qua nó và liên tục gọi lệnh `.contains(item)`. Có nguy hiểm gì không?**
- **Mục đích:** Tư duy tối ưu hóa hiệu suất (Big O).
- **Giải thích / Trả lời:** CỰC KỲ NGUY HIỂM. Nếu user truyền vào một `ArrayList` khổng lồ (vài triệu dòng), lệnh `contains()` sẽ chạy thuật toán O(N) tìm kiếm tuyến tính. Tổng vòng lặp sẽ trở thành thuật toán thảm họa O(N^2) làm sập hệ thống. Tốt nhất là ép toàn bộ `Collection` truyền vào sang `HashSet` (mất O(N) 1 lần duy nhất) rồi mới kiểm tra `contains` với tốc độ O(1) để có thuật toán O(N) siêu tốc.

**5. [Khái Niệm] Hàm `removeIf` trong Collection hoạt động ngầm bằng cách nào để không bị văng lỗi ConcurrentModificationException?**
- **Mục đích:** Đánh giá hiểu biết sâu về Collection Java 8.
- **Giải thích / Trả lời:** Hàm `removeIf` sử dụng cơ chế an toàn của `Iterator`. Bên trong (source code), nó sinh ra một `Iterator` duyệt qua danh sách, gọi lệnh `filter.test()` thông qua Lambda. Nếu đúng, nó SẼ GỌI HÀM `iterator.remove()` thay vì gọi hàm `remove` của Class bên ngoài. Điều này giúp bộ đếm `modCount` được đồng bộ, tránh văng lỗi Fail-Fast.

## 11. Exercises

- **Basic:** Tạo một `ArrayList` chứa các số Integer từ 1 đến 10. Chuyển kiểu khai báo của biến về `Collection<Integer>`. Sử dụng hàm `removeIf` của Java 8 và Lambda Expression để xóa toàn bộ các số CHẴN ra khỏi tập hợp. In kết quả.
- **Implementation (Khó):** (Ứng dụng Set Operation). Bạn có 2 mảng UserID đăng nhập trong hệ thống. Mảng 1: Ngày hôm qua (1, 2, 3, 4, 5). Mảng 2: Ngày hôm nay (4, 5, 6, 7). Bằng cách dùng các hàm `Bulk Operations` của Interface Collection, hãy in ra danh sách: (A) Những User chỉ đăng nhập hôm qua mà nay không vào. (B) Những User đăng nhập cả 2 ngày liên tục. 

## 12. References & Cross References
- **See Also:** [57-List.md](57-List.md), [66-Set.md](66-Set.md), [87-Collections-Utility.md](87-Collections-Utility.md).
- **Prerequisites:** [55-Iterable.md](55-Iterable.md).
- **Official Documentation:** [Interface Collection (Oracle Documentation)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html).
