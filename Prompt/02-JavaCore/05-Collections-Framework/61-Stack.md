```yaml
Difficulty: Basic
Prerequisites:
  - Vector
  - LIFO Concept
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: Low (Legacy, Thay thế bằng ArrayDeque)
Java Version:
  - 1.0 (Legacy)
```

# 61 - Ngăn Xếp (Stack) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.Stack` là cấu trúc dữ liệu mô phỏng lại mô hình **LIFO (Last-In, First-Out - Vào sau, ra trước)** của đời thực (giống như việc xếp chồng đĩa ăn, chiếc đĩa nào đặt lên sau cùng sẽ được lấy ra đầu tiên).

**Động lực thiết kế ban đầu (JDK 1.0):** Cung cấp một cấu trúc tự động dãn nở để lưu trữ dữ liệu cần xử lý ngược (Undo/Redo, DFS - Tìm kiếm theo chiều sâu, Duyệt cây). 
**Tình trạng hiện tại:** `Stack` là một class Cổ đại (Legacy) và thiết kế của nó bị coi là **Thất bại/Lỗi thời (Anti-pattern)**. Lý do là nó kế thừa trực tiếp từ `Vector`, khiến nó gánh toàn bộ sự chậm chạp của khóa `synchronized` và vi phạm nguyên lý thiết kế (Một Stack đáng ra không được phép truy cập bằng chỉ số Index ngẫu nhiên, nhưng vì kế thừa Vector, nó thừa hưởng luôn hàm `get(index)`). 
👉 Oracle chính thức khuyên dùng **`ArrayDeque`** để thay thế.

## 2. Inheritance Hierarchy & Interfaces

```java
public class Stack<E> extends Vector<E>
```
Lưu ý: Không implement interface đặc biệt nào về Stack, nó chỉ kế thừa thẳng `Vector` và thừa hưởng lại `List<E>`, `Collection<E>`.

## 3. Internal Data Structure & Memory Analysis

```java
// KHÔNG CÓ BẤT KỲ BIẾN NÀO!
// Toàn bộ dữ liệu dựa dẫm 100% vào class cha Vector.
```
**Memory Layout:** 
Chính là cấu trúc mảng `Object[] elementData` của `Vector`. Khi bạn `push()`, nó nhét vào cuối mảng `elementData[size++]`.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo mặc định
- **`new Stack<>()`**
  - *Java Code Example:* `Stack<String> stack = new Stack<>();`
  - Nó gọi ngầm `super()` để gọi Constructor của `Vector`. Mảng `elementData` được cấp phát với kích thước mặc định là **10**. Khi đầy, nó x2 (dãn thành 20).

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Stack chỉ tự định nghĩa thêm đúng 5 hàm. Toàn bộ các hàm này gọi ngược về API của Vector.

#### 🔥 Deep Dive: `push(E item)`
- **Signature:** `public E push(E item)`
- **Purpose:** Đẩy một phần tử lên đỉnh của Ngăn xếp.
- **Parameters:** `item` (Phần tử cần thêm, có thể là null).
- **Return Value:** Trả về chính cái `item` vừa được đưa vào.
- **Exceptions:** Không.
- **Time Complexity:** O(1) trung bình (Amortized). Có thể mất O(N) nếu mảng cha bị đầy và cần `Arrays.copyOf()` để dãn nở.
- **Space Complexity:** O(1) hoặc O(N) khi dãn nở.
- **Memory Impact:** Tăng `modCount++` của cha. Có thể cấp phát mảng mới.
- **Thread Safety:** CÓ. Mặc dù hàm `push` không có từ khóa `synchronized`, nhưng bên trong nó gọi `addElement(item)` của Vector (một hàm `synchronized`). Tuy nhiên an toàn đa luồng kiểu này rất chậm.
- **Execution Flow:** `push(item)` ➔ `addElement(item)` (Vector) ➔ Kiểm tra dãn mảng ➔ Gán phần tử vào cuối mảng ➔ `elementCount++`.
- **Source Code Analysis:** Hàm này sinh ra chỉ để bọc hàm `addElement` cho đúng thuật ngữ toán học của cấu trúc LIFO.
- **Java Code Example:**
  ```java
  Stack<Integer> stack = new Stack<>();
  stack.push(100);
  stack.push(200);
  ```

#### 🔥 Deep Dive: `pop()`
- **Signature:** `public synchronized E pop()`
- **Purpose:** Bốc phần tử trên Đỉnh Ngăn Xếp ra khỏi mảng và XÓA nó.
- **Parameters:** Không.
- **Return Value:** Phần tử vừa bị bốc ra.
- **Exceptions:** `EmptyStackException` nếu Ngăn xếp đang rỗng.
- **Time Complexity:** O(1). Xóa ở cuối mảng Array là thao tác nhanh nhất, không cần dịch trái.
- **Space Complexity:** O(1).
- **Memory Impact:** Giải phóng vùng nhớ ô cuối (Gán `null`). Tăng `modCount++`.
- **Thread Safety:** CÓ. Hàm này bị bọc bởi khóa `synchronized`.
- **Execution Flow:** Lấy độ dài `len = size()` ➔ Gọi `peek()` lấy giá trị đỉnh ➔ Gọi `removeElementAt(len - 1)` (Xóa vật lý) ➔ Trả về giá trị.
- **Source Code Analysis:** Nhờ việc xóa ở cuối, `System.arraycopy` không bao giờ bị gọi. Rất nhẹ nhàng.
- **Java Code Example:**
  ```java
  Integer top = stack.pop(); // Lấy 200 ra và xóa khỏi Stack
  ```

#### 🔥 Deep Dive: `peek()`
- **Signature:** `public synchronized E peek()`
- **Purpose:** Chỉ XEM (Nhìn lén) phần tử trên Đỉnh mà KHÔNG xóa nó.
- **Parameters:** Không.
- **Return Value:** Phần tử Đỉnh.
- **Exceptions:** `EmptyStackException` nếu rỗng.
- **Time Complexity:** O(1). Truy cập mảng thông qua index cuối.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ. Bị khóa Global.
- **Execution Flow:** Lấy độ dài ➔ Lấy `elementAt(len - 1)` ➔ Nhả kết quả.
- **Source Code Analysis:** Phương thức `peek()` được đánh dấu `synchronized`, kiểm tra `int len = size(); if (len == 0) throw new EmptyStackException();` rồi gọi `return elementAt(len - 1);` (tức lấy phần tử cuối của mảng `elementData[]` trong `Vector` mà không làm thay đổi `elementCount` hay `modCount`). Do `peek()` không thay đổi độ dài mảng nên chỉ tốn một lần chiếm monitor lock và truy cập chỉ số `O(1)`.
- **Java Code Example:**
  Integer top = stack.peek(); // Lấy 100, nhưng 100 vẫn nằm trong mảng
  ```

#### 🔥 Deep Dive: `empty()`
- **Signature:** `public boolean empty()`
- **Purpose:** Kiểm tra Stack có rỗng không.
- **Parameters:** Không.
- **Return Value:** `true` nếu rỗng.
- **Exceptions:** Không.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ (Gọi hàm `size()` của Vector đã được `synchronized`).
- **Execution Flow:** Lệnh thực thi: `return size() == 0;`.
- **Source Code Analysis:** Lập trình viên thiết kế ra `Stack` cố tình đẻ ra hàm `empty()` thay vì dùng lại hàm `isEmpty()` chuẩn mực của Collection. Điều này làm rối API.
- **Java Code Example:**
  ```java
  if (!stack.empty()) { stack.pop(); }
  ```

#### 🔥 Deep Dive: `search(Object o)`
- **Signature:** `public synchronized int search(Object o)`
- **Purpose:** Tìm vị trí khoảng cách của phần tử so với Đỉnh Stack.
- **Parameters:** `o` (Phần tử cần tìm).
- **Return Value:** Vị trí 1-based (Tính từ đỉnh trở xuống, Đỉnh = 1). Nếu không thấy trả về `-1`.
- **Exceptions:** Không.
- **Time Complexity:** O(N). Phải quét ngược từ cuối mảng lên đầu.
- **Space Complexity:** O(1).
- **Memory Impact:** Không.
- **Thread Safety:** CÓ.
- **Execution Flow:** Gọi hàm `lastIndexOf(o)` của Vector. Lấy độ dài mảng trừ đi Index tìm được.
- **Source Code Analysis:** Khác với mọi hàm Index thông thường (0-based). Hàm `search` này trả về **1-based** (Quy ước: Đỉnh cách Đỉnh 1 khoảng). Rất kỳ quái và dễ gây lỗi.
- **Java Code Example:**
  ```java
  stack.push("A"); stack.push("B");
  System.out.println(stack.search("B")); // Nhả ra 1 (B ở đỉnh)
  System.out.println(stack.search("A")); // Nhả ra 2 (A dưới B 1 bậc)
  ```

---

## 6. Internal Mechanism Rules (Lý Do Stack Trở Thành Anti-Pattern)

Mặc dù mang danh là "Ngăn xếp" (Chỉ được phép truy cập 1 đầu), nhưng vì `Stack` dùng từ khóa `extends Vector`, nó bị thủng phòng ngự hoàn toàn.
Bất kỳ ai cầm object `Stack` đều có thể gọi:
```java
stack.insertElementAt(0, "Hack"); // Đẩy vào đít Stack
stack.remove(1);                  // Rút trộm ruột Stack
```
Sự vi phạm trắng trợn tính Đóng Gói (Encapsulation) và LIFO Constraints này khiến kiến trúc sư trưởng của Java hối hận và khuyên mọi người nên dùng **`Deque` (ArrayDeque)** thay thế vì Deque đóng gói chuẩn mực hơn.

---

## 7. Performance Analysis Rules

| Tiêu chí | Stack (Legacy) | ArrayDeque (Khuyên dùng) |
|----------|----------------|--------------------------|
| Đa luồng | Có (Synchronized toàn cục) | Không (Nhanh vô cực ở Đơn luồng) |
| Tốc độ Push/Pop | O(1) nhưng dính Overhead Monitor Lock | O(1) tinh khiết siêu tốc |
| Cấu trúc bộ nhớ | Mảng phẳng (Dãn nở copy dữ liệu) | Mảng xoay vòng (Circular Array) |
| Tính Đóng gói | Thủng (Gọi được get, remove giữa mảng) | Chuẩn mực (Chỉ tác động 2 đầu) |

---

## 8. Version Evolution Rules
- **JDK 1.0:** Khai sinh. Là trụ cột của LIFO.
- **JDK 1.2:** Sửa API để implement `List`, làm lộ hết các hàm `get(index)` phá hỏng tính LIFO.
- **JDK 1.6:** Giới thiệu `Deque` (Double Ended Queue). Chính thức tuyên án tử cho `Stack`. Oracle viết thẳng vào Javadoc: *"Nên sử dụng Deque thay thế cho lớp này"*.

---

## 9. Interview Questions

**1. [Deep] Tại sao class Stack trong Java lại bị coi là thiết kế lỗi (Design Flaw) và Oracle khuyên ngừng sử dụng?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến thức Nguyên lý Thiết kế (Inheritance vs Composition).
- **Giải thích / Trả lời:** `Stack` mắc 2 lỗi trí mạng. Lỗi thứ nhất: Dùng `extends Vector` (Kế thừa) thay vì Composition (Chứa Vector). Điều này làm Stack phơi bày toàn bộ API của Vector ra ngoài (như `get(index)`, `insertElementAt`). Lập trình viên có thể chọc vào giữa mảng, phá vỡ hoàn toàn luật LIFO (Vào sau ra trước). Lỗi thứ hai: Nó dùng `synchronized` cấp độ phương thức, gây chậm chạp nghiêm trọng trong môi trường đơn luồng.
- **Sai lầm hay gặp (Điểm trừ):** Nói chung chung là "Nó cũ rồi".
- **Điểm cộng (Bonus):** Nêu được khái niệm "Composition over Inheritance" (Nên dùng Thành phần thay vì Kế thừa). Nếu Stack được thiết kế bằng cách BỌC một cái List ở trong private, thì nó đã hoàn hảo.

**2. [Basic] Thay vì dùng Stack, tôi nên dùng Collection nào để làm chức năng LIFO?**
- **Mục đích của câu hỏi:** Thay thế API hiện đại.
- **Giải thích / Trả lời:** Sử dụng Interface `Deque`. Class thực thi tốt nhất là `ArrayDeque`. Tốc độ nhanh hơn hàng chục lần vì không dính khóa. Khởi tạo: `Deque<Integer> stack = new ArrayDeque<>();`.

**3. [Troubleshooting] Hàm `search(Object o)` của Stack trả về vị trí tính từ đâu? Có phải index 0 không?**
- **Mục đích của câu hỏi:** Hiểu API quái dị của đồ cổ.
- **Giải thích / Trả lời:** KHÔNG. Hàm `search` sử dụng hệ đếm **1-based** (Bắt đầu từ 1, không phải 0). Và nó đếm từ ĐỈNH STACK trở xuống. Nếu phần tử nằm ngay trên đỉnh, nó trả về 1. Nếu không tìm thấy, nó trả về -1.

**4. [Basic] Việc `pop()` một Stack rỗng có bị trả về null giống HashMap get không?**
- **Mục đích của câu hỏi:** Xử lý ngoại lệ.
- **Giải thích / Trả lời:** Trái ngược hoàn toàn. `pop()` hoặc `peek()` trên Stack rỗng sẽ lập tức ném ra Exception `EmptyStackException`. Lập trình viên BẮT BUỘC phải dùng lệnh `if(!stack.isEmpty())` trước khi rút đồ.

**5. [System Design] Có nên dùng `Stack` để chia sẻ dữ liệu đa luồng vì nó có `synchronized` không?**
- **Mục đích của câu hỏi:** Concurrency Choice.
- **Giải thích / Trả lời:** KHÔNG. Mặc dù nó Thread-Safe, nhưng khóa Synchronized của nó là khóa chặn toàn cục (Global Lock). Tốc độ đa luồng rất tệ. Nếu cần Stack đa luồng, Java cung cấp `ConcurrentLinkedDeque` hoặc `LinkedBlockingDeque`.

## 10. Exercises

- **Basic:** Viết chương trình Đảo Ngược Chuỗi bằng Stack. Đẩy từng ký tự `c` của "JAVA" vào Stack. Sau đó vòng lặp `while(!stack.isEmpty()) pop()` và in ra. Quan sát chữ "AVAJ".
- **Implementation:** Viết hàm Kiểm tra Cặp Ngoặc Hợp Lệ (Parentheses Matching) kinh điển của LeetCode. `"{[()]}"`. Duyệt chuỗi. Gặp ngoặc mở thì push. Gặp ngoặc đóng thì `pop` ra xem có khớp kiểu ngoặc không. Dùng `ArrayDeque` thay vì `Stack`.
- **Refactoring:** Chuyển đổi mã cổ đại `Stack<String> s = new Stack<>(); s.push("A");` thành cấu trúc chuẩn JDK 1.6+ sử dụng `ArrayDeque`.

## 11. References & Cross References
- **See Also:** [64-ArrayDeque.md](64-ArrayDeque.md), [60-Vector.md](60-Vector.md).
- **Prerequisites:** [57-List.md](57-List.md).
- **Official Documentation:** [Stack Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html).
