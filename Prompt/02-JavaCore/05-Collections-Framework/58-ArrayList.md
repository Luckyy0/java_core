```yaml
Difficulty: Advanced
Prerequisites:
  - Arrays
  - List Interface
Estimated Reading Time: 120 min
Estimated Practice Time: 4 hours
Interview Frequency: Very High
Production Importance: Critical
Java Version:
  - 8
  - 11
  - 17
  - 21
```

# 55 - Mảng Động (ArrayList) (Bản Bách Khoa Toàn Thư Tuyệt Đối)

## 1. Purpose & Design Motivation
`java.util.ArrayList` là cấu trúc dữ liệu được sử dụng phổ biến nhất trong hệ sinh thái Java. Nó giải quyết khuyết điểm chí mạng của Mảng tĩnh (Raw Array): **Không thể thay đổi kích thước sau khi khởi tạo**.
Động lực thiết kế (Design Motivation) của ArrayList là tạo ra một cấu trúc dữ liệu mang khả năng **Tự động dãn nở (Dynamic Resizing)**, nhưng vẫn duy trì trọn vẹn ưu điểm của mảng tĩnh là: **Truy xuất ngẫu nhiên cực nhanh (O(1))** và **Tối ưu hóa CPU Cache Locality**. Sự đánh đổi ở đây là chi phí O(N) thỉnh thoảng xảy ra khi mảng bị đầy và phải cấp phát bộ nhớ mới.

## 2. Inheritance Hierarchy & Interfaces

```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```
- **`List<E>`**: Tuân thủ hợp đồng Danh sách có thứ tự.
- **`RandomAccess`**: Marker Interface (Giao diện rỗng) báo hiệu cho JVM biết class này hỗ trợ truy xuất ngẫu nhiên siêu tốc O(1).
- **`Cloneable` & `Serializable`**: Hỗ trợ Copy và Tuần tự hóa.

## 3. Internal Data Structure & Memory Analysis

Nội thất bên trong ArrayList:
```java
transient Object[] elementData; // Mảng vật lý chứa dữ liệu
private int size;               // Số lượng phần tử logic
```

**Memory Analysis (Phân tích bộ nhớ Heap):**
Một đối tượng `ArrayList` rỗng chiếm bao nhiêu byte trên RAM?
- **Object Header:** 12 bytes (JVM 64-bit + Compressed Oops).
- **`size` (int):** 4 bytes.
- **`modCount` (int):** 4 bytes (kế thừa từ `AbstractList`).
- **`elementData` (Reference):** 4 bytes.
- **Padding:** 0 bytes (24 bytes đã chia hết cho 8).
👉 Bản thân object `ArrayList` chiếm **24 bytes**.
Tuy nhiên, `elementData` lại trỏ tới một object mảng `Object[]`. Mảng rỗng là mảng dùng chung (Shared Empty Array) tốn 16 bytes. Khi mảng nở ra 10 ô, nó tốn thêm 16 bytes Header + 10 * 4 bytes (con trỏ) = 56 bytes.
Tổng cộng: 24 + 56 = **80 bytes** cho một ArrayList chứa 10 chỗ trống. Bản thân các giá trị String, User Object... lại nằm rải rác ở một vùng RAM khác.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Standard Constructors
- **`new ArrayList()`**
  - *Java Code Example:*
    ```java
    List<String> list = new ArrayList<>();
    ```
  - *Default Values:* `elementData` trỏ tới `DEFAULTCAPACITY_EMPTY_ELEMENTDATA` (Mảng rỗng dùng chung).
  - *Initialization Process:* Trì hoãn (Lazy Init). Không tốn RAM tạo mảng 10 ô ngay lập tức. Mảng chỉ vật lý nở ra 10 ô ở lệnh `add` đầu tiên.
  - *Memory Allocation:* 24 bytes cho đối tượng ArrayList, 0 byte cấp mới cho mảng.
  - *Typical Usage:* Dùng khi không biết trước số lượng phần tử.

- **`new ArrayList(int initialCapacity)`**
  - *Java Code Example:*
    ```java
    List<String> list = new ArrayList<>(10000);
    ```
  - *Initialization Process:* Cấp phát ngay lập tức một mảng `Object[]` đúng bằng kích thước `initialCapacity`.
  - *Parameter Validation:* Ném `IllegalArgumentException` nếu số âm.
  - *Best Practice:* NẾU BIẾT TRƯỚC SỐ LƯỢNG (Ví dụ đọc từ DB ra 10.000 user), **BẮT BUỘC** dùng cái này để triệt tiêu 13 lần dãn nở mảng O(N).

- **`new ArrayList(Collection<? extends E> c)`**
  - *Java Code Example:*
    ```java
    Set<String> set = Set.of("A", "B");
    List<String> list = new ArrayList<>(set);
    ```
  - *Initialization Process:* Gọi `c.toArray()` và gán thẳng vào `elementData`. Nếu mảng trả về không phải `Object[]`, nó dùng `Arrays.copyOf` ép kiểu mảng lại.

### 4.2. Static Factory Methods & Utilities
- **`Arrays.asList(T... a)`**
  - *Java Code Example:*
    ```java
    List<String> list = Arrays.asList("A", "B", "C");
    ```
  - *Return Value:* Trả về mảng CỐ ĐỊNH KÍCH THƯỚC (Fixed-size). Nó là một class nội bộ `Arrays$ArrayList`, KHÔNG PHẢI `java.util.ArrayList`.
  - *Memory Allocation:* Không tốn thêm bộ nhớ. Nó bọc trực tiếp mảng truyền vào (View over array).
  - *Edge Cases:* Gọi `add()` hoặc `remove()` sẽ văng `UnsupportedOperationException`. Sửa dữ liệu trong List sẽ CẬP NHẬT LUÔN mảng gốc.

- **`List.of(E... elements)` (Java 9+)**
  - *Java Code Example:*
    ```java
    List<String> list = List.of("A", "B", "C");
    ```
  - *Return Value:* Trả về mảng BẤT BIẾN (Immutable Collection).
  - *Edge Cases:* **Tuyệt đối cấm `null`**. Nếu truyền null, văng `NullPointerException` ngay lập tức. Cực kỳ tối ưu RAM cho danh sách hằng số.

- **`Stream.collect(Collectors.toList())` / `.toList()` (Java 16+)**
  - *Java Code Example:*
    ```java
    List<String> list = stream.filter(s -> s.startsWith("A")).toList();
    ```
  - `.collect` trả về một ArrayList tiêu chuẩn.
  - `.toList()` (Java 16) trả về một List Bất biến không cho phép chỉnh sửa.

### 4.3. Anti-Pattern: Double-Brace Initialization
```java
List<String> list = new ArrayList<String>() {{ add("A"); add("B"); }};
```
- **Rủi ro Memory Leak:** Lệnh này tạo ra một *Anonymous Inner Class* kế thừa ArrayList. Mọi Inner Class đều ngầm giữ một con trỏ (this$0) trỏ về lớp cha bên ngoài. Điều này khiến toàn bộ Class chứa nó không bao giờ bị Garbage Collected, gây tràn RAM nghiêm trọng. **Tuyệt đối không sử dụng trong môi trường Production.** Hãy thay bằng `List.of()`.

---

## 5. Exhaustive Method Coverage Rules

(Mọi method cốt lõi đều được Deep Dive với ví dụ cụ thể)

### Nhóm 1: Thêm Dữ Liệu (Insertion)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Thêm phần tử vào cuối mảng.
- **Parameters:** `e` (Phần tử cần thêm, có thể là null).
- **Return Value:** Luôn trả về `true`.
- **Exceptions:** Không.
- **Time Complexity:** O(1) trung bình (Amortized). Thỉnh thoảng mất O(N) khi dãn nở.
- **Space Complexity:** O(1) hoặc O(N) nếu phải dãn nở mảng.
- **Memory Impact:** Tăng `modCount++`. Cấp phát mảng mới nếu đầy.
- **Thread Safety:** KHÔNG. Cạnh tranh ghi đè phần tử ở đa luồng.
- **Execution Flow:** `ensureCapacityInternal(size + 1)` ➔ `grow(minCapacity)` ➔ gán giá trị ➔ tăng `size`.
- **Source Code Analysis:** Hàm `grow()` tính `newCap = oldCap + (oldCap >> 1)` (Gấp rưỡi). Lệnh thực thi copy là `Arrays.copyOf()`.
- **Java Code Example:** 
  ```java
  List<String> list = new ArrayList<>();
  list.add("Java"); // Trả về true
  ```
- **Edge Cases:** Vượt quá ngưỡng mảng Int (OOM).
- **Related Methods:** `addAll(Collection)`.
- **Best Practice:** Dùng `ensureCapacity` trước nếu định add số lượng rất lớn trong vòng lặp.

#### 🔥 Deep Dive: `void add(int index, E element)`
- **Signature:** `public void add(int index, E element)`
- **Purpose:** Chèn phần tử vào vị trí bất kỳ, dồn các phần tử sau lùi lại 1 bước.
- **Parameters:** `index` (từ 0 đến `size`), `element`.
- **Return Value:** `void`.
- **Exceptions:** `IndexOutOfBoundsException` nếu index sai.
- **Time Complexity:** O(N).
- **Space Complexity:** O(1) hoặc O(N) khi dãn nở.
- **Memory Impact:** Không cấp phát Object mới, chỉ dời con trỏ mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** `rangeCheckForAdd(index)` ➔ dãn nở ➔ `System.arraycopy(elementData, index, elementData, index + 1, size - index)` ➔ gán giá trị ➔ tăng size.
- **Source Code Analysis:** Lệnh C++ Native `System.arraycopy` đắt đỏ nhất.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(List.of("A", "C"));
  list.add(1, "B"); // Kết quả: [A, B, C]
  ```
- **Edge Cases:** Chèn vào đầu danh sách liên tục cực kỳ chậm chạp.
- **Related Methods:** `add(E)`.
- **Best Practice:** Tránh vòng lặp chèn vào Index 0.

#### 🔥 Deep Dive: `boolean addAll(Collection<? extends E> c)`
- **Signature:** `public boolean addAll(Collection<? extends E> c)`
- **Purpose:** Nối toàn bộ phần tử của Collection khác vào cuối mảng.
- **Parameters:** `c` (Collection chứa phần tử).
- **Return Value:** `true` nếu mảng bị thay đổi.
- **Exceptions:** `NullPointerException` nếu `c` bị null.
- **Time Complexity:** O(N) với N là số lượng phần tử của `c`.
- **Space Complexity:** O(N) nếu phải dãn nở.
- **Memory Impact:** Dãn nở mảng chỉ 1 LẦN DUY NHẤT để gom tất cả.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Chuyển `c` thành array `a` ➔ check size ➔ dãn nở mảng gốc đủ sức chứa cả mảng `a` ➔ `System.arraycopy(a, 0, elementData, size, numNew)`.
- **Source Code Analysis:** Rất tối ưu vì tính toán dung lượng tổng cộng trước khi copy.
- **Java Code Example:**
  ```java
  List<String> l1 = new ArrayList<>(List.of("A"));
  List<String> l2 = List.of("B", "C");
  l1.addAll(l2); // Kết quả l1: [A, B, C]
  ```
- **Edge Cases:** Nếu `c` rỗng, trả về false, không làm gì cả.
- **Related Methods:** `addAll(int, Collection)`.
- **Best Practice:** Tối ưu hơn việc chạy vòng lặp và gọi `add(e)` từng phần tử.

#### 🔥 Deep Dive: `boolean addAll(int index, Collection<? extends E> c)`
- **Signature:** `public boolean addAll(int index, Collection<? extends E> c)`
- **Purpose:** Chèn toàn bộ Collection vào một vị trí cụ thể.
- **Parameters:** `index`, `c`.
- **Return Value:** `true` nếu List bị đổi.
- **Exceptions:** `IndexOutOfBoundsException`, `NullPointerException`.
- **Time Complexity:** O(N + M) (M là kích thước list gốc bị dời, N là kích thước c).
- **Space Complexity:** O(N).
- **Memory Impact:** Chỉ 1 lệnh `grow()` và 2 lệnh `System.arraycopy()`.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** `rangeCheckForAdd(index)` ➔ `c.toArray()` ➔ `grow()` ➔ Dời mảng gốc ra sau ➔ Copy mảng `c` vào khoảng trống.
- **Source Code Analysis:** Chứa tới 2 lần gọi `System.arraycopy`. Lần 1 để tạo khoảng trống, lần 2 để đắp dữ liệu vào.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("1", "4"));
  list.addAll(1, List.of("2", "3")); // list = [1, 2, 3, 4]
  ```
- **Edge Cases:** Chèn mảng rỗng thì bỏ qua.
- **Related Methods:** `addAll(Collection)`.
- **Best Practice:** Giống `addAll`, đừng dùng vòng lặp `add(int, E)`.

---

### Nhóm 2: Xóa Dữ Liệu (Deletion)

#### 🔥 Deep Dive: `E remove(int index)`
- **Signature:** `public E remove(int index)`
- **Purpose:** Xóa phần tử tại vị trí.
- **Parameters:** `index` (từ 0 đến size - 1).
- **Return Value:** Trả về Object vừa bị xóa.
- **Exceptions:** `IndexOutOfBoundsException`.
- **Time Complexity:** O(N). Trừ xóa phần tử CUỐI CÙNG là O(1) tinh khiết.
- **Space Complexity:** O(1).
- **Memory Impact:** BẮT BUỘC gán ô cuối cùng thành `null` để dọn rác.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** `rangeCheck(index)` ➔ Tính số phần tử dời ➔ Gọi `System.arraycopy` dồn về trái 1 ô ➔ Gán `elementData[--size] = null`.
- **Source Code Analysis:** Sự thông minh của việc gán null ở cuối mảng tránh Memory Leak.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
  String removed = list.remove(1); // Trả về "B", list còn [A, C]
  ```
- **Edge Cases:** Xóa trong vòng lặp for tiến làm trượt index.
- **Related Methods:** `remove(Object)`.
- **Best Practice:** Luôn lặp từ cuối lên đầu (`size - 1` về `0`) nếu muốn dùng vòng lặp for để gọi hàm này.

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Tìm và xóa phần tử xuất hiện ĐẦU TIÊN trùng với `o`.
- **Parameters:** `o` (Phần tử cần xóa).
- **Return Value:** `true` nếu xóa thành công.
- **Exceptions:** Không.
- **Time Complexity:** O(N) tìm kiếm + O(N) dời mảng = O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Tương tự `remove(int)`.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Kiểm tra `o == null` ➔ Vòng lặp `for` tìm vị trí ➔ Gọi `fastRemove(index)`.
- **Source Code Analysis:** `fastRemove(index)` y hệt `remove(int)` nhưng bỏ qua bước RangeCheck và không trả về giá trị cũ.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("A", "B", "A"));
  list.remove("A"); // list còn [B, A]
  ```
- **Edge Cases:** Nếu danh sách là `List<Integer>`, `list.remove(1)` sẽ gọi hàm `remove(int index)`. Bắt buộc ép kiểu `remove(Integer.valueOf(1))`.
- **Related Methods:** `remove(int)`.
- **Best Practice:** Hiểu rõ cơ chế xóa số nguyên để không dính bẫy.

#### 🔥 Deep Dive: `boolean removeAll(Collection<?> c)`
- **Signature:** `public boolean removeAll(Collection<?> c)`
- **Purpose:** Xóa tất cả các phần tử có mặt trong Collection `c`.
- **Parameters:** `c` (Danh sách các kẻ bị cấm).
- **Return Value:** `true` nếu mảng bị biến đổi.
- **Exceptions:** `NullPointerException`.
- **Time Complexity:** O(N * M) tồi tệ (Vì nó lặp qua `elementData` rồi gọi `c.contains()`).
- **Space Complexity:** O(1).
- **Memory Impact:** Dồn toàn bộ mảng lên sau khi quét xong.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Quét 1 vòng mảng ➔ Giữ lại những thằng không thuộc `c` ➔ Dồn mảng và xóa đuôi.
- **Source Code Analysis:** Sử dụng thuật toán 2 con trỏ (Two-pointer) trong hàm `batchRemove` để dồn mảng O(N).
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
  list.removeAll(List.of("A", "C")); // list còn [B]
  ```
- **Edge Cases:** Cẩn thận hiệu năng nếu `c` là một `List` lớn (O(N^2)). Đổi `c` thành `Set` thì chỉ còn O(N).
- **Related Methods:** `retainAll`.
- **Best Practice:** Nếu `c` rất lớn, hãy bọc nó vào `HashSet` trước khi gọi `removeAll(c)`.

#### 🔥 Deep Dive: `boolean retainAll(Collection<?> c)`
- **Signature:** `public boolean retainAll(Collection<?> c)`
- **Purpose:** Giao tập hợp (Intersection). Chỉ GIỮ LẠI phần tử xuất hiện trong `c`. Xóa phần còn lại.
- **Parameters:** `c`.
- **Return Value:** `true` nếu mảng biến đổi.
- **Exceptions:** `NullPointerException`.
- **Time Complexity:** O(N * M).
- **Space Complexity:** O(1).
- **Memory Impact:** Dồn mảng bằng 2 con trỏ.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Giống hệt `removeAll` nhưng đổi cờ `boolean complement`.
- **Source Code Analysis:** Tận dụng lại hàm `batchRemove`.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
  list.retainAll(List.of("B", "D")); // list còn [B]
  ```
- **Edge Cases:** Chú ý NullPointerException nếu `c` null.
- **Related Methods:** `removeAll`.
- **Best Practice:** Giống `removeAll`, hãy dùng `Set` cho biến `c`.

#### 🔥 Deep Dive: `boolean removeIf(Predicate<? super E> filter)` (Java 8)
- **Signature:** `public boolean removeIf(Predicate<? super E> filter)`
- **Purpose:** Xóa phần tử theo điều kiện Logic.
- **Parameters:** `filter` (Hàm Predicate đánh giá).
- **Return Value:** `true` nếu xóa được ít nhất 1.
- **Exceptions:** `NullPointerException`.
- **Time Complexity:** O(N).
- **Space Complexity:** O(N) cho mảng đánh dấu nội bộ (Tùy bản JDK, JDK 8 dùng BitSet nội bộ).
- **Memory Impact:** Rất tối ưu. Dồn mảng ĐÚNG 1 LẦN.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Quét 1 vòng dùng `filter.test()` ➔ Ghi nhận lỗi ➔ Dồn toàn bộ mảng lên đầu một lần.
- **Source Code Analysis:** Thông minh hơn Iterator. Iterator gọi remove 10 lần thì bị dời mảng 10 lần (O(N^2)). `removeIf` chỉ dời mảng 1 LẦN DUY NHẤT (O(N)).
- **Java Code Example:**
  ```java
  List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3, 4));
  list.removeIf(n -> n % 2 == 0); // Xóa chẵn, list còn [1, 3]
  ```
- **Edge Cases:** Tránh ngoại lệ văng ra từ hàm `filter`.
- **Related Methods:** `removeAll`.
- **Best Practice:** **LUÔN DÙNG HÀM NÀY** thay vì dùng `Iterator.remove()` trong mọi bài toán xóa theo điều kiện.

#### 🔥 Deep Dive: `void clear()`
- **Signature:** `public void clear()`
- **Purpose:** Làm rỗng mảng.
- **Parameters:** Không.
- **Return Value:** `void`.
- **Exceptions:** Không.
- **Time Complexity:** O(N). Bất ngờ chưa! Mảng rỗng sao lại O(N)?
- **Space Complexity:** O(1).
- **Memory Impact:** Quét O(N) để gán `null` cho TẤT CẢ ô nhớ. Giúp dọn rác.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Vòng lặp `for` gán `elementData[i] = null` ➔ Gán `size = 0`.
- **Source Code Analysis:** Tại sao không gán `elementData = new Object[0]`? Vì muốn tái sử dụng sức chứa mảng hiện tại, tránh lần sau `add` lại phải dãn nở lại từ đầu.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("A", "B"));
  list.clear(); // list rỗng
  ```
- **Edge Cases:** Size về 0 nhưng Capacity vật lý vẫn giữ nguyên!
- **Related Methods:** `remove`.
- **Best Practice:** Gọi hàm này để tái sử dụng List (Object Pooling) tốt hơn là gán `list = new ArrayList<>()`.

---

### Nhóm 3: Truy Xuất & Cập Nhật (Access & Update)

#### 🔥 Deep Dive: `E get(int index)`
- **Signature:** `public E get(int index)`
- **Purpose:** Lấy phần tử.
- **Parameters:** `index`.
- **Return Value:** Phần tử lấy được.
- **Exceptions:** `IndexOutOfBoundsException`.
- **Time Complexity:** O(1) tuyệt đối.
- **Space Complexity:** O(1).
- **Memory Impact:** Đọc trực tiếp con trỏ, không sinh rác.
- **Thread Safety:** KHÔNG. (Dù chỉ là đọc, dữ liệu vẫn có thể bị null do luồng khác xóa).
- **Execution Flow:** `rangeCheck(index)` ➔ `return elementData[index]`.
- **Source Code Analysis:** Đơn giản và thuần túy, nhanh gọn.
- **Java Code Example:**
  ```java
  List<String> list = Arrays.asList("A", "B");
  String s = list.get(0); // "A"
  ```
- **Edge Cases:** Gây lỗi OOB.
- **Related Methods:** `set`.
- **Best Practice:** Vũ khí mạnh nhất của ArrayList. Khai thác nó tối đa!

#### 🔥 Deep Dive: `E set(int index, E element)`
- **Signature:** `public E set(int index, E element)`
- **Purpose:** Ghi đè (Thay thế) phần tử.
- **Parameters:** `index`, `element` mới.
- **Return Value:** Trả về Object CŨ.
- **Exceptions:** `IndexOutOfBoundsException`.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Ghi đè mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** `rangeCheck(index)` ➔ Lấy `oldValue` ➔ Cập nhật `elementData[index] = element` ➔ Trả về `oldValue`.
- **Source Code Analysis:** KHÔNG làm tăng `modCount` vì cấu trúc mảng không thay đổi kích thước.
- **Java Code Example:**
  ```java
  List<String> list = Arrays.asList("A", "B");
  String old = list.set(1, "X"); // old = "B", list = [A, X]
  ```
- **Edge Cases:** Dễ nhầm với hàm `add(index, element)`. Hàm set GHI ĐÈ, hàm add CHÈN VÀ DỒN MẢNG.
- **Related Methods:** `get`, `add(int, E)`.
- **Best Practice:** Đọc kỹ giá trị trả về (là giá trị cũ bị xóa đi).

#### 🔥 Deep Dive: `void replaceAll(UnaryOperator<E> operator)` (Java 8)
- **Signature:** `public void replaceAll(UnaryOperator<E> operator)`
- **Purpose:** Biến đổi toàn bộ các phần tử trong danh sách theo quy tắc.
- **Parameters:** Hàm `operator` định nghĩa luật biến đổi.
- **Return Value:** `void`.
- **Exceptions:** Tránh bắn lỗi từ hàm Lambda.
- **Time Complexity:** O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Ghi đè trực tiếp mảng, không tạo mảng mới.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Lặp qua mảng ➔ Gọi `operator.apply()` ➔ Gán ngược lại vị trí cũ.
- **Source Code Analysis:** Chặn đứng việc gọi các hàm làm đổi kích thước mảng (`expectedModCount`) ngay trong lúc chạy toán tử (Sẽ văng CME).
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("a", "b"));
  list.replaceAll(String::toUpperCase); // list = [A, B]
  ```
- **Edge Cases:** Đừng `add` hay `remove` bên trong hàm Lambda.
- **Related Methods:** `set`.
- **Best Practice:** Cực kỳ gọn gàng để In Hoa danh sách hoặc Trim() mọi chữ trong List.

---

### Nhóm 4: Khung Nhìn & Biến Đổi (Views & Transformations)

#### 🔥 Deep Dive: `Object[] toArray()` và `toArray(T[] a)`
- **Signature:** `public Object[] toArray()` & `public <T> T[] toArray(T[] a)`
- **Purpose:** Chuyển List thành Array nguyên thủy.
- **Parameters:** `a` (Mảng đích có kiểu xác định).
- **Return Value:** Mảng chứa dữ liệu.
- **Exceptions:** Không.
- **Time Complexity:** O(N).
- **Space Complexity:** O(N) vì cấp mảng mới.
- **Memory Impact:** Nhân đôi bộ nhớ tại thời điểm gọi.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Gọi `Arrays.copyOf()` từ `elementData`. Với mảng truyền vào, nếu mảng đủ sức chứa, sẽ dùng `System.arraycopy` nhét vào. Nếu không đủ, cấp mới.
- **Source Code Analysis:** Cơ chế mảng truyền vào rất thú vị. 
- **Java Code Example:**
  ```java
  List<String> list = Arrays.asList("A", "B");
  // Cách tiêu chuẩn (Java 8-)
  String[] arr1 = list.toArray(new String[0]); 
  // Cách hiện đại (Java 11+)
  String[] arr2 = list.toArray(String[]::new);
  ```
- **Edge Cases:** Truyền mảng quá lớn thì vị trí dư thừa cuối cùng bị gán null (Khá kỳ cục).
- **Related Methods:** Constructor khởi tạo từ mảng.
- **Best Practice:** LUÔN truyền mảng `new Type[0]` để JVM tối ưu tốc độ sinh mảng. Đừng truyền `new Type[list.size()]`.

#### 🔥 Deep Dive: `List<E> subList(int fromIndex, int toIndex)`
- **Signature:** `public List<E> subList(int fromIndex, int toIndex)`
- **Purpose:** Lấy một đoạn khung nhìn mảng.
- **Parameters:** Bắt đầu (Bao gồm), Kết thúc (Không bao gồm).
- **Return Value:** View `SubList`.
- **Exceptions:** `IndexOutOfBoundsException`, `IllegalArgumentException`.
- **Time Complexity:** O(1) (Không copy dữ liệu!).
- **Space Complexity:** O(1).
- **Memory Impact (Nguy Hiểm):** Memory Leak cực mạnh. Trình GC bị khóa mảng gốc.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Tạo và trả về Object class nội bộ `SubList` trỏ thẳng tham chiếu tới `elementData` của List cha.
- **Source Code Analysis:** Chỉnh sửa trên SubList (như gọi `set`) sẽ thay đổi trực tiếp mảng gốc.
- **Java Code Example:**
  ```java
  List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C", "D"));
  List<String> sub = list.subList(1, 3); // sub = [B, C]
  sub.set(0, "X"); // list gốc bị đổi thành [A, X, C, D]
  ```
- **Edge Cases:** List cha bị chỉnh sửa cấu trúc (add/remove) thì SubList gọi sẽ văng `ConcurrentModificationException`.
- **Related Methods:** Các hàm view.
- **Best Practice:** Gói nó vào hàm constructor mới `new ArrayList<>(list.subList(0,10))` để cứu rỗi mảng gốc bị giam hãm bộ nhớ.

#### 🔥 Deep Dive: `void sort(Comparator<? super E> c)` (Java 8)
- **Signature:** `public void sort(Comparator<? super E> c)`
- **Purpose:** Tự sắp xếp mảng tại chỗ.
- **Parameters:** Bộ so sánh `c`.
- **Return Value:** `void`.
- **Exceptions:** Bắt lỗi Comparable.
- **Time Complexity:** O(N log N).
- **Space Complexity:** O(N) (Vì TimSort cần không gian nhớ phụ).
- **Memory Impact:** Cấp phát mảng tạm bên dưới lòng TimSort.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Chuyển thẳng `Arrays.sort(elementData, 0, size, c)`.
- **Source Code Analysis:** Nhanh hơn gọi `Collections.sort(list)` do `Collections.sort` sẽ phải copy List sang mảng rồi copy lại.
- **Java Code Example:**
  ```java
  List<Integer> list = Arrays.asList(3, 1, 2);
  list.sort(Integer::compareTo); // [1, 2, 3]
  ```
- **Edge Cases:** Danh sách bị khóa (Arrays.asList) vẫn sort được vì kích thước không đổi.
- **Related Methods:** `Collections.sort`.
- **Best Practice:** Ưu tiên dùng trực tiếp `list.sort()` thay vì `Collections.sort()`.

#### 🔥 Deep Dive: `void trimToSize()`
- **Signature:** `public void trimToSize()`
- **Purpose:** Cắt bỏ ô nhớ vật lý thừa mứa.
- **Parameters:** Không.
- **Return Value:** `void`.
- **Exceptions:** Không.
- **Time Complexity:** O(N) (Copy mảng mới).
- **Space Complexity:** O(N)
- **Memory Impact:** TẠO MẢNG MỚI nhỏ hơn, vứt mảng to.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** So sánh `size < elementData.length` ➔ `Arrays.copyOf(elementData, size)`.
- **Source Code Analysis:** Một cơ chế thủ công để gc.
- **Java Code Example:**
  ```java
  ArrayList<String> list = new ArrayList<>(1000); // Mảng 1000 ô
  list.add("A");
  list.trimToSize(); // Mảng bị gọt lại đúng 1 ô
  ```
- **Edge Cases:** Chỉ có trên lớp `ArrayList`, Interface `List` không có hàm này! Phải ép kiểu.
- **Related Methods:** `ensureCapacity`.
- **Best Practice:** Dùng sau khi List trải qua cơn sóng gió xóa dữ liệu hàng loạt.

#### 🔥 Deep Dive: `void ensureCapacity(int minCapacity)`
- **Signature:** `public void ensureCapacity(int minCapacity)`
- **Purpose:** Kích hoạt dãn nở mảng ĐẠT ĐẾN sức chứa mong muốn ngay lập tức.
- **Parameters:** Số ô nhớ cần.
- **Return Value:** `void`.
- **Exceptions:** `OutOfMemoryError` nếu ngáo giá.
- **Time Complexity:** O(N).
- **Space Complexity:** O(N).
- **Memory Impact:** Dãn nở mảng.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Gọi hàm `grow(minCapacity)`.
- **Source Code Analysis:** Chặn chu kỳ dãn nở lắt nhắt từng chút một 1.5x.
- **Java Code Example:**
  ```java
  ArrayList<String> list = new ArrayList<>();
  list.ensureCapacity(10000); // Mở sẵn mảng 10.000 chỗ
  // Tiếp sau đó nhét 10,000 vòng lặp không bị resize!
  ```
- **Edge Cases:** Nếu mảng lớn hơn `minCapacity` thì không làm gì cả.
- **Related Methods:** Constructor có `initialCapacity`.
- **Best Practice:** Tuyệt kỹ tối ưu hiệu năng Bulk Data Load.

---

### Nhóm 5: Tìm Kiếm & Kiểm tra (Search & Query)

#### 🔥 Deep Dive: `int indexOf(Object o)` & `lastIndexOf(Object o)`
- **Signature:** `public int indexOf(Object o)`
- **Purpose:** Tìm vị trí xuất hiện (đầu tiên/cuối cùng).
- **Parameters:** Object `o`.
- **Return Value:** Index (0 đến size-1). Nếu không thấy trả về `-1`.
- **Exceptions:** Không.
- **Time Complexity:** O(N).
- **Space Complexity:** O(1).
- **Memory Impact:** Không đụng chạm bộ nhớ.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Kiểm tra `null` ➔ Dùng vòng lặp `for` (tiến hoặc lùi) gọi `equals()` từng phần tử.
- **Source Code Analysis:** Khẳng định ArrayList chấp nhận `null`.
- **Java Code Example:**
  ```java
  List<String> list = Arrays.asList("A", "B", "A");
  System.out.println(list.indexOf("A")); // In ra 0
  System.out.println(list.lastIndexOf("A")); // In ra 2
  ```
- **Edge Cases:** Tìm null sẽ chạy vòng lặp so sánh `== null` thay vì `equals`.
- **Related Methods:** `contains`.
- **Best Practice:** Chú ý việc gọi Equals bị Overhead nếu Object thiết kế Equals đắt đỏ.

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Kiểm tra phần tử tồn tại.
- **Return Value:** `true/false`.
- **Time Complexity:** O(N).
- **Execution Flow:** `return indexOf(o) >= 0;`.
- **Java Code Example:**
  ```java
  List<String> list = Arrays.asList("A", "B");
  System.out.println(list.contains("X")); // false
  ```
- **Best Practice:** Trên `Set` là O(1), trên `List` là O(N). Đừng dùng `List` để làm danh sách cấm (Blacklist) nếu phải tra cứu hàng tỷ lần.

#### 🔥 Deep Dive: `int size()` và `boolean isEmpty()`
- **Time Complexity:** O(1) tinh khiết.
- **Execution Flow:** `return size;` và `return size == 0;`.
- **Java Code Example:**
  ```java
  System.out.println(list.size()); // Số phần tử
  System.out.println(list.isEmpty()); // list rỗng?
  ```
- **Best Practice:** Luôn dùng `isEmpty()` thay cho `size() == 0` cho hợp chuẩn Clean Code.

---

## 6. Internal Mechanism Rules (Sự cố Tràn số)

Chuyện gì xảy ra nếu mảng nở to quá giới hạn của `int` (Max = 2.14 tỷ)?
- Mã nguồn ArrayList quy định: `private static final int MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8;` (Trừ đi 8 bytes vì vài JVM cần bộ đệm ở đầu mảng vật lý).
- Trong hàm `hugeCapacity(int minCapacity)`, nếu số lượng tràn qua số này, ném lỗi `OutOfMemoryError: Requested array size exceeds VM limit`.

---

## 7. Performance Analysis Rules

- **Big-O Time Complexity:** Đã phân tích ở từng method (Truy cập O(1), Tìm kiếm O(N), Xóa chèn O(N)).
- **Resize Cost:** Cực kỳ đắt đỏ. Copy 1 mảng 1 triệu phần tử tốn CPU. Đó là lý do hàm `ensureCapacity(int)` tồn tại để bạn chủ động báo trước mức dãn nở trước khi vòng lặp `add` khổng lồ bắt đầu.

---

## 8. Version Evolution Rules

- **JDK 1.2:** Lần đầu ra mắt thay thế `Vector`.
- **JDK 7/8:** Tối ưu hóa bộ nhớ: Delay khởi tạo mảng (`DEFAULTCAPACITY_EMPTY_ELEMENTDATA`). Bổ sung Stream API và `removeIf()`.
- **JDK 9:** Bổ sung `List.of()`.
- **JDK 21:** Implements `SequencedCollection`, thêm các hàm như `getFirst()`, `removeLast()`.

---

## 9. Interview Questions

**1. [Basic] Sự khác biệt cơ bản giữa ArrayList và Vector là gì?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về các class cũ và kiến thức Thread-Safe cơ bản.
- **Giải thích / Trả lời:** `ArrayList` không thread-safe (không đồng bộ hóa), do đó chạy rất nhanh trong môi trường đơn luồng. `Vector` là class cổ từ Java 1.0, các method của nó đều được bọc bằng từ khóa `synchronized`, khiến nó bị "thắt cổ chai" (bottleneck) và chạy cực kỳ chậm trong đa luồng.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời rằng "nên dùng Vector khi code đa luồng". Sự thật là hiện nay không ai dùng Vector nữa.
- **Điểm cộng (Bonus):** Đề xuất giải pháp thay thế Vector trong thực tế: Dùng `Collections.synchronizedList()` hoặc `CopyOnWriteArrayList` nếu có nhiều luồng cùng đọc dữ liệu.

**2. [Basic] Chuyện gì sẽ xảy ra nếu bạn gọi `list.remove(2)` trên một `ArrayList<Integer>` chứa các số `[10, 20, 2, 30]`?**
- **Mục đích của câu hỏi:** Bẫy kinh điển (Gotcha) về Auto-boxing và Overloading Method trong Collection.
- **Giải thích / Trả lời:** Trình biên dịch sẽ gọi hàm `remove(int index)` thay vì `remove(Object o)`. Do đó, nó sẽ xóa phần tử ở VỊ TRÍ SỐ 2 (tức là số `2`). Để thực sự xóa giá trị số 2, phải viết: `list.remove(Integer.valueOf(2))`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời ngay lập tức là "nó xóa giá trị số 2" mà không nhận ra đây là lỗi xóa nhầm index.
- **Điểm cộng (Bonus):** Phân tích thêm rằng ở hàm `remove(Object)`, nó sẽ gọi hàm `equals()` để so sánh, nên có độ phức tạp O(N), còn `remove(index)` dời mảng cũng mất O(N).

**3. [Deep] Bạn hiểu gì về hằng số 1.5 trong cơ chế grow() của ArrayList? Tại sao không phải là x2 hay x1.1?**
- **Mục đích của câu hỏi:** Kiểm tra mức độ đọc sâu mã nguồn (Source Code Analysis) và hiểu biết về Trade-off bộ nhớ.
- **Giải thích / Trả lời:** Mã nguồn `grow()` tính công thức: `oldCapacity + (oldCapacity >> 1)`, tức là gấp rưỡi (1.5). Đây là sự cân bằng (Trade-off). Nếu hệ số là 2 (như C++ Vector) thì mảng nới rộng nhanh, ít phải copy, nhưng lãng phí RAM rất nhiều. Nếu là 1.1 thì tiết kiệm RAM nhưng lại phải gọi `System.arraycopy` liên tục gây treo CPU. Mốc 1.5 cân bằng hoàn hảo giữa Time và Space Complexity.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai hệ số (thường nhầm thành x2) hoặc không biết đến cơ chế dịch bit `>> 1`.
- **Điểm cộng (Bonus):** Phân tích rằng phép toán dịch bit (`>> 1`) tốn rất ít chu kỳ CPU (CPU cycles) so với phép chia (`/ 2`), thể hiện sự tối ưu đến từng nanosecond của các kỹ sư Oracle.

**4. [Troubleshooting] Khi duyệt ArrayList bằng vòng lặp `for-each` và xóa một phần tử, tại sao ứng dụng lại bị văng `ConcurrentModificationException`? Cách khắc phục?**
- **Mục đích của câu hỏi:** Kiểm tra sự am hiểu về cơ chế Fail-Fast và sự khác biệt giữa cấu trúc nội tại so với View/Iterator.
- **Giải thích / Trả lời:** Vòng lặp `for-each` bản chất là dùng `Iterator`. Iterator lưu lại một biến `expectedModCount` lúc bắt đầu. Nếu ta gọi `list.remove(e)` từ bên ngoài, biến `modCount` của ArrayList tăng lên. Khi Iterator gọi `next()`, nó thấy hai biến này lệch nhau nên lập tức "tự sát" bằng lỗi CME để ngăn chặn dữ liệu bị sai lệch.
- **Sai lầm hay gặp (Điểm trừ):** Không nhắc được đến 2 biến cốt lõi là `modCount` và `expectedModCount`.
- **Điểm cộng (Bonus):** Trình bày luôn cách khắc phục tốt nhất ở Java 8+ là sử dụng method `removeIf(Predicate)`, nó dồn mảng O(N) 1 lần duy nhất thay vì dời mảng O(N^2) như dùng `Iterator.remove()`.

**5. [System Design] Tại sao `System.arraycopy` trong hàm `add(index, element)` lại có khả năng chạy nhanh đến vậy mặc dù độ phức tạp của nó vẫn là O(N)? Tại sao ArrayList lại thực tế chạy nhanh hơn LinkedList kể cả khi chèn ở giữa?**
- **Mục đích của câu hỏi:** Đánh giá tầm hiểu biết hệ thống cấp thấp (Low-level System) và Tối ưu hóa hiệu năng (Performance Optimization).
- **Giải thích / Trả lời:** `System.arraycopy` là một hàm Native được viết bằng C/C++ giao tiếp thẳng với Hệ điều hành, nó copy cả một block bộ nhớ (Memmove) thay vì lặp qua từng ô. Ngoài ra, vì ArrayList là mảng liền kề (Contiguous Memory), nó tận dụng tối đa **CPU Cache Locality**. Khi truy xuất, hàng ngàn phần tử được nạp sẵn vào L1/L2 Cache, giúp tốc độ siêu nhanh (Cache Hit). LinkedList nằm rải rác trên RAM nên liên tục bị Cache Miss.
- **Sai lầm hay gặp (Điểm trừ):** Mang lý thuyết sách giáo khoa ra khẳng định LinkedList chèn nhanh hơn ArrayList vì là O(1) con trỏ, mà quên mất LinkedList tốn O(N) dò dẫm và chi phí Allocation rác.
- **Điểm cộng (Bonus):** Đề cập thêm đến **Escape Analysis** và **Allocation Cost** trên Heap: LinkedList tốn thời gian cực lớn để khởi tạo `Object Header` cho các thẻ Node mới so với việc dịch mảng của ArrayList.

## 10. Exercises

- **Basic:** Tạo `ArrayList`, thêm 5 phần tử, dùng `List.of()` để tạo mảng so sánh.
- **Implementation:** Hãy viết lệnh tạo ArrayList có sức chứa ban đầu 1,000,000. Dùng hàm `ensureCapacity(2000000)` trước khi vòng lặp chạy. Đo tốc độ chênh lệch so với ArrayList tự dãn nở.
- **Debug:** Khởi tạo `List<Integer> list = new ArrayList<>(List.of(1, 2, 3));`. Gọi lệnh `list.remove(1)`. Sau đó debug để xem danh sách còn số mấy? Giải thích tại sao số `2` bị mất mà không phải số `1`.
- **Design:** Viết một lớp `IntArrayList` CHỈ LƯU số nguyên thủy `int[]` thay vì `Object[]`. So sánh Memory Layout với `ArrayList<Integer>` gốc của Java để thấy sự khủng khiếp của Auto-boxing.

## 11. References & Cross References
- **See Also:** [56-LinkedList.md](56-LinkedList.md) (Đối thủ So sánh), [18-Arrays.md](../02-Java-Language/18-Arrays.md).
- **Prerequisites:** [54-List.md](54-List.md).
- **Official Documentation:** [ArrayList Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html).
