# 53 - Giao diện Collection (Cái túi đa năng)

## 1. Purpose

Nếu Giao diện `Iterable` (bài 52) cung cấp năng lực để **Duyệt (Lặp)**, thì Giao diện `Collection` chính là nơi định nghĩa các năng lực để **Thao tác (Add, Remove, Size)**.
Giao diện `java.util.Collection<E>` là gốc rễ của mọi Cấu trúc dữ liệu trong Java (ngoại trừ `Map`). Nó định nghĩa một "Bản hợp đồng" chuẩn mực quy định rằng: Bất cứ cái túi nào sinh ra để đựng đồ, đều phải tuân thủ những thao tác cơ bản nhất này.

## 2. Prerequisite

- Đã đọc `52-Iterable.md` (Vì `Collection` kế thừa từ `Iterable`).
- Hiểu về Generic `<E>` (Chữ E viết tắt của Element - Phần tử).

## 3. Overview

**Cấu trúc phả hệ:**
```
Iterable
   |
Collection <E>
   |--- List (Mảng động)
   |--- Set (Tập hợp không trùng)
   |--- Queue (Hàng đợi)
```

Interface `Collection` cung cấp hàng chục hàm khác nhau, nhưng chúng được chia làm 4 nhóm hành vi cốt lõi:
1. **Kiểm tra trạng thái:** Có bao nhiêu món đồ? Túi có trống không? Có chứa món đồ này không?
2. **Thêm phần tử:** Bỏ 1 món vào, bỏ 1 rổ vào.
3. **Xóa phần tử:** Lấy 1 món ra, lấy tất cả ra.
4. **Phép toán tập hợp (Bulk Operations):** Phép Giao (`retainAll`), Phép Trừ (`removeAll`).

## 4. Cách khởi tạo trong Code

Giống như mọi Interface, bạn **KHÔNG THỂ** khởi tạo `new Collection()`. 
Bạn phải gán nó cho một Object của Class thực thi (Implementations).

```java
// Đa hình: Lấy Interface hứng Object con
Collection<String> myBag = new ArrayList<>(); // Tạo cái túi dạng Mảng
Collection<String> mySet = new HashSet<>();   // Tạo cái túi dạng Tập hợp không trùng

// Khởi tạo các Collection bất biến (Từ Java 9) - Không thể add/remove
Collection<Integer> unmodifiableBag = List.of(1, 2, 3);
```

## 5. Các hàm cốt lõi (Methods)

- **`boolean add(E e)`**: Thêm phần tử `e`. Trả về true nếu cấu trúc thay đổi (Ví dụ Set từ chối thêm phần tử trùng thì sẽ trả về false).
- **`boolean remove(Object o)`**: Xóa phần tử `o` đầu tiên tìm thấy.
- **`int size()`**: Trả về số lượng phần tử.
- **`boolean isEmpty()`**: Kiểm tra túi có rỗng không. Nhanh hơn việc ghi `size() == 0`.
- **`boolean contains(Object o)`**: Kiểm tra xem phần tử có nằm trong túi không.
- **`void clear()`**: Dọn sạch sành sanh toàn bộ túi.
- **`boolean removeIf(Predicate filter)`** (Java 8): Xóa tất cả phần tử thỏa mãn điều kiện logic nào đó.
- **`Stream<E> stream()`** (Java 8): Biến cái túi thành một Dòng chảy dữ liệu (Stream API) để lập trình hàm.

## 6. Internal Mechanism

**Tại sao Java không cung cấp hàm `get(index)` trong giao diện Collection?**
Bạn có thắc mắc tại sao muốn lấy phần tử số 3, bạn không thể gọi `myBag.get(3)` không?
Bởi vì Giao diện `Collection` là thiết kế CHUNG cho cả `List` và `Set`. 
- `List` (ArrayList) xếp đồ theo thứ tự tuyến tính, nên nó có Index (Số thứ tự).
- `Set` (HashSet) ném đồ lộn xộn ngẫu nhiên vào các hộp băm (Buckets), nó **HOÀN TOÀN KHÔNG CÓ THỨ TỰ**. Việc gọi `get(3)` trên Set là vô nghĩa.
Đó là lý do hàm `get()` chỉ tồn tại ở interface con là `List`. Trên interface `Collection` cha, muốn lấy phần tử, BẮT BUỘC bạn phải dùng Vòng lặp For-Each.

## 7. Example

**Thao tác với Phép toán Tập hợp (Bulk Operations):**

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

        // 1. Phép Giao Tập hợp (RetainAll): Chỉ giữ lại những ai CÓ MẶT ở cả 2 Team
        teamA.retainAll(teamB); 
        System.out.println("Giao nhau: " + teamA); // In ra: [Bob]
        
        // 2. Hàm mạnh mẽ của Java 8: Xóa theo điều kiện (removeIf)
        // Ví dụ: Xóa tất cả tên bắt đầu bằng chữ 'B'
        teamA.removeIf(name -> name.startsWith("B"));
        System.out.println("Sau khi xóa: " + teamA); // Rỗng []
    }
}
```

## 8. Lưu ý khi sử dụng (Caveats & Common Mistakes)

- **Lỗi kinh hoàng `UnsupportedOperationException`:**
  Interface `Collection` có quy định một "Lỗ hổng" thiết kế: Các Class con **được phép TỪ CHỐI** thực thi một vài hàm (thường là hàm sửa đổi).
  Ví dụ, nếu bạn dùng hàm `Arrays.asList("A", "B")`, Java sẽ sinh ra một Collection dạng *Cố định kích thước*. Nếu bạn gọi `myCollection.add("C")`, hệ thống lập tức sụp đổ vì văng ra lỗi `UnsupportedOperationException`. Hãy cực kỳ cẩn thận khi truyền các Collection bất biến vào các hàm có sử dụng lệnh Add/Remove.

## 9. Performance Consideration

(Lời khuyên vàng ngọc từ các Senior).
Đừng bao giờ gọi mù quáng hàm `.contains(obj)` trên biến mang kiểu khai báo là `Collection`. 
Tại sao? Bởi vì tốc độ của hàm này phụ thuộc vào Đứa con đẻ thực sự của nó trên Heap.
- Nếu Object thực sự là `ArrayList`: Lệnh `contains` sẽ phải chạy vòng lặp tìm từng đứa một từ đầu đến cuối mảng (Độ phức tạp **O(n)**). Chậm như sên nếu có 1 triệu phần tử.
- Nếu Object thực sự là `HashSet`: Lệnh `contains` chạy thuật toán băm (Hash), nhảy thẳng vào cái xô cần tìm (Độ phức tạp **O(1)**). Nhanh như ánh sáng.

## 10. Best Practices

**Nguyên tắc "Program to an interface, not an implementation":**
Khi bạn viết tham số cho một cái Hàm, HÃY LUÔN dùng Interface cao nhất có thể thay vì dùng Class cụ thể.
*Ví dụ xấu:*
`public void printAll(ArrayList<String> list)` -> Hàm này bị khóa chặt, ai truyền `LinkedList` hay `HashSet` vào đều bị báo lỗi.
*Ví dụ tốt:*
`public void printAll(Collection<String> items)` -> Hàm này đa năng vô cực. Truyền `List`, `Set`, `Queue` gì vào nó cũng in ra được hết!

## 11. Interview Questions

1. **Sự khác biệt giữa `Collection` và `Collections`?**
   *Gợi ý:* 
   - `Collection` (Không có 's'): Là một Interface, gốc rễ của hệ thống cấu trúc dữ liệu.
   - `Collections` (Có 's'): Là một Class tiện ích (Utility class) chứa các hàm `static` dùng chung (như hàm `sort()`, `shuffle()`, `binarySearch()`). Nó KHÔNG PHẢI là cấu trúc dữ liệu.
2. **Tại sao Interface `Map` (HashMap) không kế thừa từ `Collection`?**
   *Gợi ý:* Vì `Collection` thiết kế để chứa 1 danh sách các phần tử ĐƠN (Single elements). Còn `Map` thiết kế để chứa các cặp KHÓA-GIÁ TRỊ (Key-Value pairs). Bản chất thao tác của chúng (như `put(key, value)` vs `add(element)`) hoàn toàn khác biệt, nên Java tách Map ra thành một phả hệ riêng.

## 12. Exercises

1. Viết một hàm `public static void removeLongWords(Collection<String> words)`.
2. Bên trong hàm, sử dụng hàm `removeIf` (của Java 8) để xóa toàn bộ các từ nào có độ dài > 5 ký tự.
3. Ở hàm `main`, tạo một `ArrayList` chứa các chữ: "Apple", "Banana", "Cat", "Elephant". 
4. Truyền List đó vào hàm trên và in ra kết quả.

## 13. References

- [Oracle Tutorials - The Collection Interface](https://docs.oracle.com/javase/tutorial/collections/interfaces/collection.html)
- [Baeldung - Java Collection Interface](https://www.baeldung.com/java-collection-interface)
