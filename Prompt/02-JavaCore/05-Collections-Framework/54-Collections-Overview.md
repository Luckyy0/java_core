```yaml
Difficulty: Easy
Prerequisites:
  - 34-OOP-Concepts
  - 42-Interfaces
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: High (Câu hỏi tổng quan về cấu trúc Collection và Big O)
Production Importance: Extreme (Bạn sẽ dùng JCF trong 100% dự án Java)
Java Version:
  - Java 1.2 (Collections Framework ra mắt)
  - Java 9 (Immutable Collections `of()`)
```

# 54 - Kiến trúc Hệ Sinh Thái Tập Hợp (Collections Framework Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước Java 1.2, lập trình viên Java sống trong thời kỳ "đồ đá", chỉ có `Array`, `Vector` và `Hashtable` để lưu dữ liệu. Các cấu trúc này rời rạc, không có chung một tiêu chuẩn thiết kế, khiến việc học và sử dụng vô cùng cực khổ.
Năm 1998, Joshua Bloch mang đến **Java Collections Framework (JCF)** - một kiệt tác kiến trúc phần mềm thống nhất toàn bộ các Cấu Trúc Dữ Liệu dưới dạng các Interface và Abstract Class chuẩn mực.
Kết thúc bài này, bạn sẽ nhìn thấy "Bức tranh toàn cảnh" (Bird's-eye view) của JCF. Bạn sẽ phân biệt được 2 cây gia phả lớn nhất là `Collection` và `Map`, nắm được bảng xếp hạng độ phức tạp thời gian (Big O), và thấu hiểu nguyên lý "Code to an Interface" (Lập trình hướng Giao diện).

## 2. Anatomy of the Framework (Giải Phẫu Kiến Trúc JCF)

Hệ sinh thái JCF được thiết kế vô cùng tinh xảo, chia làm 2 Cây Gia Phả (Hierarchy) hoàn toàn độc lập với nhau, phục vụ 2 trường phái lưu trữ dữ liệu khác nhau:

### Gia Phả 1: Dòng họ `java.util.Collection<E>` (Lưu trữ Đối tượng Đơn Lẻ)
Cội nguồn của mọi tập hợp lưu trữ từng phần tử một. Mọi Class trong dòng họ này đều triển khai Interface `Iterable`, cho phép bạn duyệt qua chúng bằng vòng lặp `for-each` tiện lợi.
Dòng họ này chia làm 3 nhánh chính:
1. **`List` (Danh sách):** Lưu trữ có thứ tự (Order), **CHO PHÉP** chứa các phần tử trùng lặp (Duplicate). Giống như một mảng có khả năng co giãn.
   - *Đại diện:* `ArrayList`, `LinkedList`.
2. **`Set` (Tập hợp Toán học):** Không quan tâm đến thứ tự chèn vào, **TUYỆT ĐỐI KHÔNG** cho phép các phần tử trùng lặp. Giống như một cái túi chứa các quả bóng duy nhất.
   - *Đại diện:* `HashSet`, `TreeSet`.
3. **`Queue` (Hàng đợi):** Lưu trữ theo nguyên tắc xếp hàng chờ xử lý. Có thể là FIFO (First-In-First-Out) hoặc theo Mức độ Ưu tiên (Priority).
   - *Đại diện:* `PriorityQueue`, `ArrayDeque`.

### Gia Phả 2: Dòng họ `java.util.Map<K, V>` (Lưu trữ Cặp Key-Value)
Đây là dòng họ của "Từ Điển". Mỗi phần tử không phải là một Object đơn lẻ, mà là một cặp Ánh Xạ `(Khóa - Giá Trị)`.
- Khóa (`Key`) bắt buộc phải là Duy Nhất (không được trùng lặp, hoạt động hệt như một `Set`).
- Giá trị (`Value`) có thể trùng lặp thoải mái.
- Mỗi `Key` trỏ tới chính xác một `Value`.
- *Đại diện:* `HashMap`, `TreeMap`, `LinkedHashMap`.

---

## 3. Internal Mechanism: Tại sao Map KHÔNG kế thừa từ Collection?

Một trong những câu hỏi phỏng vấn phổ biến nhất: *"Cùng là tập hợp dữ liệu, tại sao Oracle lại tách Map ra thành một cây gia phả riêng biệt mà không cho nó kế thừa Interface Collection?"*

Câu trả lời nằm ở **Nguyên tắc Phân tách Interface (Interface Segregation Principle - chữ I trong SOLID)**. Bản chất toán học của chúng hoàn toàn khác nhau!
- `Collection` sinh ra để chứa các Object ĐƠN LẺ. Các hàm chuẩn của nó là `add(Object e)`, `remove(Object e)`, `contains(Object e)`.
- `Map` làm việc với Cặp dữ liệu `(Key, Value)`. Nếu bắt Map kế thừa Collection, hàm `add(Object e)` sẽ hoàn toàn vô nghĩa và không thể thực thi đối với một từ điển (Vì từ điển cần cả Key lẫn Value, tức là phải gọi hàm `put(Key k, Value v)`). Nếu ép Map triển khai `Collection`, Map sẽ phải ném ra `UnsupportedOperationException` cho hàng loạt các hàm không tương thích, phá vỡ hoàn toàn Liskov Substitution Principle.
Do đó, các Kỹ sư Oracle đã tách Map thành một gia phả độc lập để giữ cho thiết kế Interface được "Trong sáng".

---

## 4. Time & Space Complexity (Bảng Vàng Hiệu Năng Big O)

Một Senior không bao giờ chọn Cấu trúc dữ liệu theo cảm tính. Lựa chọn phải dựa vào bảng Độ phức tạp Big O:

| Data Structure | Get (Đọc) | Add (Thêm) | Remove (Xóa) | Contains (Tìm kiếm) | Khi nào nên dùng? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ArrayList`** | **O(1)** | O(1) cuối / O(N) chèn giữa | O(N) | O(N) | 90% các trường hợp. Tuyệt vời để Đọc nhiều, ít xóa giữa. |
| **`LinkedList`** | O(N) | **O(1)** (nếu có con trỏ) | **O(1)** (nếu có con trỏ) | O(N) | Cần chèn/xóa liên tục ở hai ĐẦU danh sách (Dùng làm Queue). |
| **`HashSet`** | N/A | **O(1)** | **O(1)** | **O(1)** | Cần loại bỏ phần tử trùng lặp cực nhanh. Tốc độ ánh sáng. |
| **`TreeSet`** | N/A | O(log N) | O(log N) | O(log N) | Giống HashSet nhưng cần TỰ ĐỘNG SẮP XẾP các phần tử. |
| **`HashMap`** | **O(1)** | **O(1)** | **O(1)** | **O(1)** (theo Key) | Cần tra cứu dữ liệu bằng Khóa (ID, Mã NV). King of Collections. |
| **`TreeMap`** | O(log N) | O(log N) | O(log N) | O(log N) | Từ điển nhưng các Khóa được tự động sắp xếp theo thứ tự. |

---

## 5. Thread Safety (Đa Luồng và Sự Chậm Chạp Của Quá Khứ)

Trong thời kỳ nguyên thủy (Java 1.0), chúng ta có `Vector` và `Hashtable`. Mọi phương thức của chúng đều bị đóng đinh từ khóa `synchronized`. Điều này khiến chúng đảm bảo Thread-Safe (An toàn đa luồng) nhưng lại **chậm chạp một cách kinh khủng** do Overhead của việc Khóa (Locking). Chậm hơn `ArrayList` hàng chục lần trong môi trường đơn luồng.

Đến Java 1.2, JCF thay đổi chiến thuật:
- **Tất cả các Class cơ bản (`ArrayList`, `HashMap`, `HashSet`) đều là KHÔNG Thread-Safe.** (Fast-fail, ưu tiên hiệu năng tối đa).
- Nếu cần dùng cho Đa luồng, hãy dùng gói `java.util.concurrent` (như `ConcurrentHashMap`, `CopyOnWriteArrayList` - đã học ở Bài 201).
> [!WARNING]
> Mọi dự án Java hiện đại ĐỀU CẤM sử dụng `Vector`, `Hashtable` và `Stack` (Stack kế thừa từ Vector). Hãy để chúng yên nghỉ trong bảo tàng!

---

## 6. Lập Trình Hướng Giao Diện (Code To An Interface)

Nguyên tắc tối thượng khi sử dụng Collections: **Khai báo bằng Interface, Khởi tạo bằng Implementation**.

```java
import java.util.List;
import java.util.ArrayList;
import java.util.LinkedList;

public class ArchitectureDemo {
    public static void main(String[] args) {
        // TỐT (Best Practice): Khai báo bằng Interface (List)
        List<String> names = new ArrayList<>();
        names.add("John");

        // Nhờ khai báo bằng Interface List, ngày mai sếp yêu cầu đổi sang LinkedList 
        // để tối ưu việc chèn dữ liệu. Ta chỉ cần sửa ĐÚNG 1 DÒNG CODE này.
        // Toàn bộ các hàm bên dưới nhận tham số List<String> không hề bị ảnh hưởng!
        names = new LinkedList<>(); 
        
        // TỒI (Bad Practice): Khai báo cứng bằng Implementation
        ArrayList<String> badNames = new ArrayList<>(); 
        // Nếu truyền badNames vào một hàm yêu cầu LinkedList, code sẽ báo lỗi ngay lập tức.
    }
}
```

---

## 7. Immutable Collections (Tập Hợp Bất Biến từ Java 9)

Để tạo một List cố định nhanh chóng, Java 9 cung cấp Factory Methods:

```java
List<String> immutableList = List.of("A", "B", "C");
Map<String, Integer> immutableMap = Map.of("Key1", 1, "Key2", 2);
```

> [!CAUTION]
> Các tập hợp tạo ra từ hàm `of()` này là **Bất biến tuyệt đối (Immutable)**. Chúng không phải là `ArrayList` hay `HashMap`. Dưới nền, Java dùng các class cực nhẹ được tối ưu hóa như `ImmutableCollections$ListN`.
> Nếu bạn cố tình gọi lệnh `immutableList.add("D")` hay `immutableList.remove("A")`, JVM sẽ ném thẳng vào mặt bạn lỗi `UnsupportedOperationException`! Dùng chúng cho các Config hoặc Data chỉ-đọc (Read-only).

---

## 8. Interview Questions

**1. [Cơ bản] Nêu sự khác biệt giữa `List`, `Set` và `Map`?**
- **Mục đích:** Kiểm tra kiến thức nền tảng về cấu trúc.
- **Giải thích / Trả lời:** `List` lưu theo thứ tự chèn, cho phép trùng lặp (ví dụ: danh sách tên). `Set` không quan tâm thứ tự (thường thế), từ chối lưu trùng lặp (ví dụ: tập hợp mã căn cước). `Map` lưu trữ theo dạng cặp Khóa-Giá Trị (Key-Value), trong đó Key giống như một Set (duy nhất), Value thì giống List (được trùng).

**2. [Kiến trúc] Tại sao `Map` không implement Interface `Collection`?**
- **Mục đích:** Đánh giá hiểu biết sâu về OOP và Interface Segregation Principle.
- **Giải thích / Trả lời:** `Collection` định nghĩa các hành vi cho tập hợp phần tử đơn lẻ (Single elements) qua các hàm như `add(Object)`, `iterator()`. `Map` quản lý các cặp (Key-Value) bằng hàm `put(Key, Value)`. Việc gộp chung sẽ dẫn đến thiết kế Interface cồng kềnh, các hàm của Collection áp dụng lên Map sẽ mất đi ngữ nghĩa và phải ném ra UnsupportedOperationException.

**3. [Hiệu năng] Khi nào thì nên dùng `LinkedList` thay cho `ArrayList`?**
- **Mục đích:** Kiểm tra hiểu biết về Big O và cấu trúc dữ liệu bên dưới.
- **Giải thích / Trả lời:** Trái với lời đồn đại, `LinkedList` gần như luôn chậm hơn `ArrayList` trong 99% các trường hợp thực tế (do overhead tạo Node và CPU Cache Miss). Chỉ nên dùng `LinkedList` khi yêu cầu thao tác CHÈN/XÓA CỰC KỲ NHIỀU Ở HAI ĐẦU của danh sách (Đóng vai trò như một Queue/Deque). Còn chèn giữa thì LinkedList vẫn chậm do phải tốn O(N) thời gian duyệt tới vị trí giữa.

**4. [Lịch sử / Đa luồng] Tại sao `Vector` và `Hashtable` lại bị hắt hủi trong Java hiện đại?**
- **Mục đích:** Phân biệt được các class Legacy và Modern Collections.
- **Giải thích / Trả lời:** Vì mọi phương thức của chúng đều bị "hard-code" với từ khóa `synchronized`. Việc khóa toàn bộ Object trên mỗi lệnh gọi hàm (Coarse-Grained Locking) gây thắt cổ chai hiệu năng khổng lồ. Ngày nay, lập trình viên dùng `ArrayList` / `HashMap` cho đơn luồng (cực nhanh), hoặc dùng `ConcurrentHashMap` / `CopyOnWriteArrayList` (Lock Striping / Lock-Free) cho đa luồng để có throughput cao hơn hàng chục lần.

**5. [Thực chiến] Bạn có một danh sách `List<User>` chứa 1 triệu nhân viên. Làm sao để tìm ra nhân viên có `id = 9999` nhanh nhất? Biết ID là duy nhất.**
- **Mục đích:** Kiểm tra tư duy chuyển đổi Cấu trúc dữ liệu để tối ưu Big O.
- **Giải thích / Trả lời:** Không dùng vòng lặp `for` để duyệt List (Độ phức tạp O(N), sẽ mất rất nhiều thời gian). Phải chuyển danh sách đó sang một `Map<Integer, User>` (với Key là ID, Value là User). Sau đó chỉ cần gọi `map.get(9999)`. Thao tác này mất thời gian O(1) - tốc độ ánh sáng bất chấp có 1 triệu hay 1 tỷ nhân viên!

---

## 9. Exercises

- **Basic:** Tạo một class `CollectionDemo`. Viết một hàm nhận vào tham số là `Collection<String>`. Trong hàm `main`, khởi tạo một `ArrayList`, một `HashSet`, một `LinkedList`. Lần lượt truyền cả 3 vào hàm vừa viết. (Bạn sẽ thấy Tính Đa Hình của OOP hoạt động hoàn hảo ra sao khi Code to an Interface).
- **Implementation:** Chạy thử nghiệm bẫy `UnsupportedOperationException`. Tạo một `List<String> configs = List.of("IP", "PORT");`. Sau đó thử dùng lệnh `configs.add("TIMEOUT")`. Chạy chương trình và quan sát log lỗi của Java. Hiểu được rằng List.of() không phải là ArrayList.

## 10. References & Cross References
- **See Also:** [57-List.md](57-List.md), [66-Set.md](66-Set.md), [70-Map.md](70-Map.md).
- **Prerequisites:** [34-OOP-Concepts.md](../03-OOP/34-OOP-Concepts.md), [42-Interfaces.md](../03-OOP/42-Interfaces.md).
- **Official Documentation:** [The Collections Framework (Oracle Java Tutorials)](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/overview.html).
