```yaml
Difficulty: Easy
Prerequisites:
  - 54-Collections-Overview
  - 42-Interfaces
  - 92-Generics
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Hỏi phân biệt Iterable và Iterator)
Production Importance: High (Chạm mặt hàng ngày với vòng lặp for-each)
Java Version:
  - Java 1.5 (Ra mắt Iterable & For-Each)
  - Java 8 (Thêm forEach() và spliterator())
```

# 55 - Giao diện Iterable (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn đã bao giờ thắc mắc tại sao mình có thể dùng cú pháp thanh lịch `for (String s : list)` cho `ArrayList` hay `HashSet`, nhưng lại bị báo lỗi đỏ chót nếu cố gắng dùng nó cho một Class tự viết chứa danh sách các nhân viên chưa?
Câu trả lời nằm ở **`java.lang.Iterable<T>`**. Đây là Giao diện Tối Cao, đứng trên cùng của đỉnh kim tự tháp Collections Framework (đứng trên cả `Collection`). Bất kỳ Class nào cài đặt `Iterable` đều đang phát đi thông điệp: *"Tôi chứa một tập hợp, và tôi cho phép bạn duyệt qua từng phần tử của tôi một cách an toàn"*.
Kết thúc bài này, bạn sẽ thấu hiểu nguyên lý biến hóa (Syntactic Sugar) đằng sau vòng lặp `for-each`, biết cách tự tạo ra các Class có khả năng duyệt qua, và nắm rõ cái bẫy chết người mang tên `ConcurrentModificationException`.

## 2. Interface Anatomy (Giải Phẫu Giao Diện)

**Chữ Ký (Signature):**
```java
public interface Iterable<T> {
    Iterator<T> iterator();
    
    // Java 8+ 
    default void forEach(Consumer<? super T> action) { ... }
    default Spliterator<T> spliterator() { ... }
}
```

**Mục Đích (Purpose):**
`Iterable` sinh ra với một mục đích duy nhất: **Cho phép một Object trở thành mục tiêu của cú pháp "For-Each" (`for (T item : iterable)`)**. Bất cứ cấu trúc dữ liệu nào muốn được duyệt bằng vòng lặp tiện lợi này đều bắt buộc phải gia nhập phả hệ của `Iterable`.

## 3. Core Concept (Khái Niệm Cốt Lõi)

**Sự Khác Biệt Giữa `Iterable` Và `Iterator` (Mối Quan Hệ Cậu Chủ - Kẻ Chỉ Đường):**
Đây là chỗ cực kỳ dễ nhầm lẫn.
- **`Iterable` (Khả Duyệt):** Là một *Đặc tính*. Khi một Class (ví dụ `DanhSachNhanVien`) implement `Iterable`, nó tuyên bố: "Tôi có thể bị lặp qua". Tuy nhiên, bản thân cái `DanhSachNhanVien` ĐÓ không biết lặp như thế nào. 
- **`Iterator` (Bộ Duyệt):** Là một *Công cụ/Ngưới Chỉ Đường*. Nó ghi nhớ vị trí con trỏ hiện tại đang đứng ở đâu (Index = 0 hay 1) và biết cách đi bước tiếp theo. 
👉 Do đó, `Iterable` bắt buộc phải có một phương thức `iterator()` để khi cần, nó sẽ "đẻ" ra một đối tượng `Iterator` làm nhiệm vụ chỉ đường.

## 4. Key Methods (Các Phương Thức Trọng Tâm)

- `Iterator<T> iterator()`: (Bắt buộc). Trả về một "Bộ duyệt" để đi qua các phần tử thuộc kiểu `T`.
- `default void forEach(Consumer<? super T> action)`: Trái tim của Lập trình Hàm (Functional Programming) từ Java 8. Chấp nhận một biểu thức Lambda để chạy cho TỪNG phần tử mà không cần viết vòng lặp `for` thủ công.
- `default Spliterator<T> spliterator()`: Trả về một "Bộ duyệt song song" (Split-Iterator) dùng trong Java Stream API để chia cắt công việc cho nhiều luồng (Threads) xử lý cùng lúc.

## 5. Time & Space Complexity (Độ Phức Tạp)

- **Time Complexity:** O(N). Việc duyệt qua các phần tử bằng `Iterable` (và ngầm gọi `Iterator`) luôn có độ phức tạp thời gian tuyến tính với số lượng phần tử N. Nó phải thăm từng phần tử một lần.
- **Space Complexity:** O(1) hoặc O(N) tùy thuộc vào Implementation của `Iterator`. Thông thường, `Iterator` của `ArrayList` chỉ tốn O(1) (vài byte để lưu biến `cursor`), nhưng nếu là một cây phức tạp cần lưu vết đường đi (như duyệt In-Order của Tree), nó có thể tốn không gian O(H) (H = chiều cao cây).

## 6. Memory Impact (Tác Động Bộ Nhớ)

Một quan ngại kinh điển: *"Mỗi lần chạy vòng lặp `for-each`, Java lại tốn CPU và RAM để `new Iterator()`. Nếu tôi chạy vòng lặp 1 triệu lần trong 1 giây, bộ nhớ sẽ bị quá tải (Garbage Collection Overhead)?"*

Câu trả lời là KHÔNG. Trong các máy ảo JVM hiện đại (HotSpot), nhờ vào thuật toán **Escape Analysis**, JVM đủ thông minh để nhận ra rằng Object `Iterator` này chỉ sống "một cách nhỏ bé" bên trong thân vòng lặp và không lọt ra ngoài phạm vi hàm. Do đó, JVM sẽ lưu nó trên **Stack Memory** (bộ nhớ tạm cực nhanh, tự hủy khi xong việc) thay vì nhét nó lên **Heap Memory**.
👉 Hiệu năng tạo `Iterator` gần như bằng 0 (Zero Overhead). Đừng sợ dùng For-Each!

## 7. Thread Safety (An Toàn Đa Luồng & Bẫy Chết Người)

Đây là nơi 99% Fresher rơi nước mắt: **Fail-Fast Behavior**.
Khi bạn đang duyệt một `Iterable` (ví dụ `ArrayList`) bằng vòng lặp `for-each`, mà có MỘT AI ĐÓ (Thread khác, hoặc thậm chí chính bạn viết dòng code ở dưới) sửa đổi cấu trúc của List (gọi `add()` hoặc `remove()`), `Iterator` sẽ phát hiện ra sự thay đổi này và lập tức ném ra quả bom **`ConcurrentModificationException`**.

*Code NGU (Sẽ Crash):*
```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (String item : list) { // Vòng lặp này đang ngầm tạo ra Iterator
    if (item.equals("B")) {
        list.remove(item); // CRASH! Bạn đang lén sửa cấu trúc List qua lưng Iterator
    }
}
```
*Cách sửa (Bài 78 sẽ học kỹ hơn):* Bạn phải dùng vòng lặp `for-i` bình thường, hoặc gọi hàm `remove()` của chính cái `Iterator` đó chứ không gọi hàm `remove()` của List.

## 8. Execution Flow (Dòng Chảy Thực Thi Ảo Thuật)

Vòng lặp `for-each` thực chất chỉ là "Syntactic Sugar" (Cú pháp kẹo ngọt để lừa mắt bạn). Khi Compiler (Javac) biên dịch code của bạn ra mã máy (Bytecode), nó lột sạch lớp vỏ đường đó!

**Code bạn gõ (Clean):**
```java
List<String> list = getList();
for (String s : list) {
    System.out.println(s);
}
```

**Sự thật phũ phàng dưới Bytecode (De-sugared):**
```java
List<String> list = getList();
Iterator<String> iterator = list.iterator(); // Cảnh 1: Lấy bộ chỉ đường
while (iterator.hasNext()) { // Cảnh 2: Hỏi xem còn bước nào để đi không?
    String s = iterator.next(); // Cảnh 3: Tiến một bước và lấy dữ liệu
    System.out.println(s);
}
```

## 9. Source Code Analysis (Mổ Xẻ Mã Nguồn)

Xem xét phương thức `forEach` bên trong `java.lang.Iterable` của JDK 8:

```java
default void forEach(Consumer<? super T> action) {
    Objects.requireNonNull(action); // Chống Null Lambda
    for (T t : this) { // "this" chính là đối tượng Iterable đang được duyệt
        action.accept(t); // Nhồi dữ liệu vào trong Lambda của bạn để thực thi
    }
}
```
Một sự thiết kế tuyệt vời! Bằng việc thêm hàm `default`, Oracle đã nâng cấp toàn bộ hệ sinh thái Java lên thế giới Functional Programming mà không làm chết bất kỳ hệ thống code cũ nào viết từ thời Java 1.4.

## 10. Code Example (Chế Tạo Lớp Duyệt Chuyên Dụng)

Ví dụ bạn tạo class `Team` chứa danh sách các cầu thủ. Bạn muốn người dùng có thể nhét trực tiếp cái `Team` đó vào vòng lặp `for-each` cho sành điệu:

```java
import java.util.Arrays;
import java.util.Iterator;
import java.util.List;

// 1. Dán nhãn Iterable cho Class của bạn
public class Team implements Iterable<String> {
    private List<String> players = Arrays.asList("Messi", "Ronaldo", "Neymar");

    // 2. Bắt buộc: Cung cấp "Người chỉ đường" 
    @Override
    public Iterator<String> iterator() {
        // Mượn luôn Iterator có sẵn của List cho lẹ!
        return players.iterator(); 
    }

    public static void main(String[] args) {
        Team myTeam = new Team();

        // 3. MAGIC! Nhét thẳng Class tự trồng vào vòng lặp chuẩn của Java!
        for (String player : myTeam) {
            System.out.println(player); // In ra Messi, Ronaldo, Neymar
        }
        
        // Cú pháp siêu ngắn từ Java 8
        myTeam.forEach(System.out::println); 
    }
}
```

## 11. Interview Questions

**1. [Kiến Trúc] Phân biệt `Iterable` và `Iterator`?**
- **Mục đích:** Kiểm tra độ hiểu biết cốt lõi về Interface.
- **Giải thích / Trả lời:** `Iterable` là Giao diện báo hiệu khả năng duyệt (Role/Tính năng). `Iterator` là Công cụ thực hiện việc duyệt đó (Công cụ). `Iterable` chứa hàm `iterator()` để sản sinh ra `Iterator`. 

**2. [Thực chiến] Class `HashMap` có implement `Iterable` không?**
- **Mục đích:** Rất nhiều Dev nhầm lẫn về kiến trúc của Map.
- **Giải thích / Trả lời:** KHÔNG. `HashMap` (thuộc dòng họ `Map`) độc lập hoàn toàn với `Collection` và `Iterable`. Bạn không thể đưa thẳng 1 cái Map vào vòng lặp `for-each`. Bạn phải lấy ra Tập hợp Khóa `map.keySet()` hoặc Tập hợp Cặp ánh xạ `map.entrySet()` (cả 2 đều trả về `Set` - là một phần của `Iterable`) rồi mới lặp qua chúng.

**3. [Hiệu năng] Dùng vòng lặp `for-each` (qua Iterable) hay vòng lặp `for (int i=0)` truyền thống thì cái nào nhanh hơn?**
- **Mục đích:** Hiểu sâu về cấu trúc dữ liệu.
- **Giải thích / Trả lời:** Tùy cấu trúc! Đối với mảng (Array) và `ArrayList`, `for(int i)` nhanh hơn 1 chút vì nó nhảy thẳng vùng nhớ O(1), không tốn chi phí gọi hàm của lớp `Iterator`. Tuy nhiên đối với `LinkedList`, `for(int i)` là MỘT THẢM HỌA vì hàm `.get(i)` phải dò từ đầu danh sách mất O(N), khiến toàn bộ vòng lặp biến thành O(N^2). Ngược lại, lặp bằng `Iterable` trên `LinkedList` luôn đảm bảo thời gian O(N). *Lời khuyên:* Hãy luôn dùng `for-each` để code an toàn và dễ đọc, CPU thừa sức lo chi phí nho nhỏ này.

**4. [Bẫy Lỗi] Giải thích lỗi `ConcurrentModificationException` khi dùng vòng lặp for-each?**
- **Mục đích:** Lỗi kinh điển 100% người dùng Java đều gặp.
- **Giải thích / Trả lời:** Lỗi này sinh ra bởi cơ chế Fail-fast của `Iterator`. Khi vòng lặp for-each đang chạy, ngầm định nó đang dùng `Iterator`. Nếu bạn gọi hàm `list.remove()` hoặc `list.add()`, bạn đã thay đổi biến số đếm nội bộ của `list` (`modCount`). Khi `Iterator` cố gắng đi bước tiếp theo, nó kiểm tra thấy `modCount` không khớp với những gì nó ghi nhớ ban đầu, nó sẽ báo lỗi ngay lập tức để tránh đọc sai dữ liệu rác.

**5. [Cú Pháp] Bạn muốn in tất cả phần tử của danh sách chỉ bằng 1 dòng code. Làm thế nào?**
- **Mục đích:** Kiểm tra kiến thức Java 8 Functional.
- **Giải thích / Trả lời:** Sử dụng hàm mặc định `forEach` của giao diện `Iterable` kết hợp với Method Reference: `list.forEach(System.out::println);`.

## 12. Exercises

- **Basic:** Tạo class `Sentence` chứa 1 chuỗi văn bản (VD: "Java Is Awesome"). Triển khai `Iterable<String>` sao cho vòng lặp `for-each` sẽ tự động cắt chuỗi này bằng dấu cách và duyệt qua từng từ ("Java", "Is", "Awesome"). *Gợi ý: Dùng `Arrays.asList(chuoi.split(" ")).iterator()`.*
- **Implementation (Khó):** Đừng ăn gian bằng cách dùng `iterator()` của List nữa. Hãy TỰ VIẾT một lớp nội bộ (Inner class) cài đặt `Iterator<String>`. Trong đó phải tự quản lý biến con trỏ `currentIndex`, tự cài đặt 2 hàm `hasNext()` và `next()`. Điều này sẽ giúp bạn hiểu rõ nguyên lý hoạt động tận cùng của Iterator!

## 13. References & Cross References
- **See Also:** [56-Collection.md](56-Collection.md), [90-Iterator.md](90-Iterator.md).
- **Prerequisites:** [92-Generics.md](../06-Generics/92-Generics.md).
- **Official Documentation:** [Interface Iterable (Oracle Documentation)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Iterable.html).
