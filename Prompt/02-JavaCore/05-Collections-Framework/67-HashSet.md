```yaml
Difficulty: Basic
Prerequisites:
  - HashMap
  - Set Interface
Estimated Reading Time: 45 min
Estimated Practice Time: 45 min
Interview Frequency: High
Production Importance: Critical (Sử dụng 90% khi cần làm việc với Set)
Java Version:
  - 1.2
```

# 67 - Bảng Băm Tập Hợp (HashSet) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.HashSet` là cấu trúc dữ liệu Set được dùng nhiều nhất, phổ biến nhất hành tinh Java.
**Động lực thiết kế:** Oracle muốn cung cấp một Tập hợp Toán học (Lọc trùng lặp) với tốc độ phi phàm **O(1)**.
Tuy nhiên, việc viết lại một thuật toán Băm (Hashing) từ đầu là cực kỳ tốn công sức và dễ sinh lỗi. Vậy tại sao không tận dụng lại siêu cỗ máy `HashMap` đã được viết sẵn?
Đó chính là thiết kế của `HashSet`. Bản chất `HashSet` là một cú lừa ngoạn mục. Nó chỉ là một lớp bọc (Wrapper/Facade) bên ngoài một đối tượng `HashMap`. Bất kỳ cái gì bạn ném vào `HashSet`, nó sẽ lén lút ném xuống làm **Key** của `HashMap`.

## 2. Inheritance Hierarchy & Interfaces

```java
public class HashSet<E> extends AbstractSet<E>
    implements Set<E>, Cloneable, java.io.Serializable
```
Mặc dù kế thừa `AbstractSet` nhưng nó không dùng thuật toán của cha. Mọi thứ được định tuyến (Delegate) thẳng vào `HashMap`.

## 3. Internal Data Structure & Memory Analysis

Kiến trúc bên trong kinh điển và rất hài hước:

```java
// Lõi vật lý thực sự là một cái HashMap!
private transient HashMap<E,Object> map;

// Một Dummy Value (Cục rác tĩnh) dùng để nhét vào cột Value của HashMap
private static final Object PRESENT = new Object();
```

**Memory Layout:**
Vì nó dùng HashMap, nên mỗi phần tử bạn nhét vào HashSet sẽ bị biến thành 1 `Node` khổng lồ (Gồm Key, Value, Next, Hash).
- **Key:** Chính là dữ liệu của bạn.
- **Value:** Trỏ về hằng số tĩnh `PRESENT`. Vì `PRESENT` là `static final`, nên dù bạn ném 1 triệu dữ liệu vào Set, cột Value của HashMap cũng chỉ trỏ về đúng 1 vùng nhớ tĩnh duy nhất, gần như không tốn thêm byte RAM nào cho cột Value.
- Tuy nhiên, việc chứa mảng băm con trỏ khiến HashSet vẫn cực kỳ ngốn RAM so với mảng ArrayList.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo mặc định
- **`new HashSet<>()`**
  - *Java Code Example:* `Set<String> set = new HashSet<>();`
  - Ngầm định gọi `new HashMap<>()`. Mảng băm trễ (Lazy), dung lượng mặc định 16, Load Factor 0.75.

### 4.2. Khởi tạo quy định sức chứa
- **`new HashSet<>(int initialCapacity)`**
  - *Java Code Example:* `Set<Integer> set = new HashSet<>(100);`
  - Vẫn tuân thủ luật ép dung lượng lên lũy thừa của 2 (Thành 128) do lõi HashMap thao túng. Khuyên dùng để tránh tốn O(N) dãn nở mảng.

### 4.3. Khởi tạo tẩy trùng mảng cũ
- **`new HashSet<>(Collection<? extends E> c)`**
  - Cực kỳ bá đạo. Quét sạch mảng cũ, Hashing từng phần tử. Tốc độ O(N).

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Chữ ký hoàn toàn lấy từ `Set`, nhưng cách nó hoạt động ẩn chứa ảo thuật.

### 5.1. Nhóm Hàm Cơ Bản (CRUD)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn dữ liệu vào Tập hợp. Đảm bảo tính độc nhất.
- **Parameters:** `e` (Phần tử, cho phép null).
- **Return Value:** `true` nếu nhét thành công, `false` nếu Đã Trùng Lặp (Bị văng ra).
- **Exceptions:** Không.
- **Time Complexity:** **O(1)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Kích hoạt HashMap đẻ ra Node.
- **Thread Safety:** KHÔNG. 2 Luồng Ghi vào cùng lúc sẽ vỡ nát lõi HashMap.
- **Execution Flow:** Gọi chìm `map.put(e, PRESENT)`. Bắt kết quả trả về của hàm put. Nếu kết quả trả về = `null` (Nghĩa là mảng băm chưa từng có Key này) ➔ Nhả ra `true`. Nếu kết quả trả về != `null` (Nghĩa là Key này đã có và vừa bị ghi đè) ➔ Nhả ra `false`.
- **Source Code Analysis:** 
  ```java
  public boolean add(E e) {
      return map.put(e, PRESENT) == null;
  }
  ```
  Nhờ mẹo này, hàm `add` hoạt động như một cỗ máy Lọc Trùng Lặp tối ưu mà không cần quét mảng tốn CPU.
- **Java Code Example:**
  ```java
  HashSet<String> set = new HashSet<>();
  set.add("VIP"); // true
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Tìm và Hủy diệt phần tử.
- **Parameters:** `o`.
- **Return Value:** `true` nếu xóa thành công.
- **Exceptions:** Không.
- **Time Complexity:** O(1).
- **Space Complexity:** O(1).
- **Memory Impact:** Thu hồi 1 Node.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Gọi `map.remove(o)`. So sánh kết quả trả về với `PRESENT`. (Nếu map báo là đã xóa được `PRESENT` thì tức là Xóa Thành Công).
- **Source Code Analysis:**
  ```java
  public boolean remove(Object o) {
      return map.remove(o) == PRESENT;
  }
  ```
- **Java Code Example:**
  ```java
  set.remove("VIP");
  ```

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Hàm Quan Trọng Nhất. Rà xem đã có dữ liệu này chưa.
- **Parameters:** `o`.
- **Return Value:** `true` hoặc `false`.
- **Exceptions:** Không.
- **Time Complexity:** **O(1)**. (Nhanh nhất thế giới).
- **Space Complexity:** O(1).
- **Memory Impact:** Không chạm RAM.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Đẩy lệnh sang `map.containsKey(o)`. Map tự lo việc Băm hash và đối chiếu equals.
- **Java Code Example:**
  ```java
  if (set.contains("VIP")) openDoor();
  ```

#### 🔥 Deep Dive: `void clear()`
- **Signature:** `public void clear()`
- **Purpose:** Quét sạch mọi bản ghi.
- **Parameters:** Không.
- **Return Value:** `void`.
- **Exceptions:** Không.
- **Time Complexity:** O(N) (Duyệt mảng gán null).
- **Space Complexity:** O(1).
- **Memory Impact:** Dọn Node, nhưng giữ nguyên size Mảng Table.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Gọi `map.clear()`.

#### 🔥 Deep Dive: `int size()` và `boolean isEmpty()`
- **Signature:** `public int size()` / `public boolean isEmpty()`
- **Purpose:** Truy xuất số lượng.
- **Time Complexity:** O(1). (Chỉ việc móc thuộc tính size của cha ra báo cáo).

---

### 5.2. Nhóm Hàm Duyệt Mảng (Iteration)

#### 🔥 Deep Dive: `Iterator<E> iterator()`
- **Signature:** `public Iterator<E> iterator()`
- **Purpose:** Quét sạch các phần tử ra để xử lý lặp.
- **Return Value:** Vòng lặp.
- **Time Complexity:** O(Capacity + Size). (Vì lõi HashMap bị rỗng rất nhiều, quét tốn thời gian hơn mảng ArrayList).
- **Execution Flow:** Gọi ngầm `map.keySet().iterator()`. Mọi phần tử quét ra hoàn toàn lộn xộn, bị mã Hash đảo lộn tung tóe không biết đường nào mà lần. Đừng bao giờ trông chờ HashSet giữ thứ tự chèn.

---

## 6. Internal Mechanism Rules (Chìa Khóa Sinh Tử: `equals` và `hashCode`)

Tại sao HashSet lại thần thánh thế?
Vì nó ủy quyền cho `HashMap`. Mà quy tắc của `HashMap` là cực kỳ cay nghiệt: "Tao chỉ chứa những đứa nào biết Băm".
Nếu bạn nhét Object tự đẻ (Custom Class) vào HashSet:
1. Nó gọi hàm `hashCode()` của bạn. Ép ra một con số Nhị phân, vứt vào Giỏ (Bucket).
2. Nếu Giỏ rỗng ➔ Gắn cái rụp.
3. Nếu Giỏ Có Nùi Người Cũ ở đó ➔ Nó gọi hàm `equals()` để săm soi mặt từng thằng xem có đúng mầy trùng khuôn mặt không. 
Nếu trùng ➔ Hất văng (Từ chối).
Nếu không trùng ➔ Nhét vào cành Cây Đỏ Đen hoặc Đuôi Danh sách.

---

## 7. Performance Analysis Rules

| Thao tác | HashSet (Dùng Array + Node) | ArrayList (Dùng Flat Array) |
|----------|-----------------------------|-----------------------------|
| Tốc độ Lọc Trùng (Thêm) | **O(1)** | O(N) (Chậm tê tái) |
| Tốc độ Kiểm tra `contains`| **O(1)** | O(N) |
| Tốc độ Vòng lặp Iterator | Chậm (Bị dính lỗ hổng Bucket rỗng) | Rất nhanh (Mảng liền kề) |
| Tốn RAM | Rất Đắt Cắt Cổ (48 Byte/Object) | Cực Rẻ (4 Byte/Object) |
| Giữ Thứ Tự (Index) | KHÔNG. Mất hết. | Có |

**Kết luận Bất Hủ:** Trừ khi bạn CẦN TÍNH CHẤT KHÔNG TRÙNG LẶP. Đừng xài Set. Còn nếu đã xài Set, hãy xài HashSet.

---

## 8. Version Evolution Rules
- **JDK 1.2:** Giới thiệu cấu trúc ngầm HashSet-HashMap.
- **JDK 8:** Nhờ HashMap được nâng cấp Cây Đỏ Đen (Treeify). HashSet tự nhiên được thơm lây. Từ đây trở đi, HashSet chịu tải được cả Tấn Công DoS (Đụng độ Hash Collision quy mô lớn) mà tốc độ vẫn không tụt xuống thấp hơn O(log N).

---

## 9. Interview Questions

**1. [Deep] Bạn hãy trình bày "Mánh khóe" vật lý đằng sau HashSet. Tại sao nó lại là Set mà trong Source Code nó lại có Value?**
- **Mục đích của câu hỏi:** Trắc nghiệm kiến trúc mã nguồn.
- **Giải thích / Trả lời:** HashSet không có tự code cấu trúc riêng. Nó thực chất là một lớp bọc (Facade) gọi thẳng API của HashMap. Khi người dùng gọi hàm `add(key)`, HashSet sẽ bí mật nhét vào `HashMap` dưới dạng 1 Entry: `map.put(key, PRESENT)`. Biến `PRESENT` là một Dummy Object rỗng được gán cờ `static final` dùng chung cho 100% mọi Node trong HashSet nhằm không làm tốn thêm RAM.
- **Sai lầm hay gặp (Điểm trừ):** Không biết điều này, nghĩ HashSet có cơ chế băm khác.

**2. [Troubleshooting] Hai Class A và B giống hệt nhau nội dung. Lập trình viên quên Override hàm `hashCode()`. Chuyện gì xảy ra nếu tôi ném A và B vào HashSet?**
- **Mục đích của câu hỏi:** Hashing Contract.
- **Giải thích / Trả lời:** HashSet sẽ chứa CẢ HAI OBJECT đó, gây ra lỗi Rò rỉ Trùng Lặp (Duplication Bug). Lý do vì hàm `hashCode` mặc định của Java (Trong `java.lang.Object`) sẽ băm ra địa chỉ vùng nhớ RAM. Hai Object A và B nằm ở 2 vùng RAM khác nhau ➔ băm ra 2 Giỏ khác nhau. HashSet không hề biết chúng là anh em sinh đôi vì nó băm ra khác giỏ thì nó không thèm so sánh `equals()` nữa.

**3. [Basic] HashSet có giữ thứ tự chèn vào không? Ví dụ tôi chèn 1, 3, 2, nó in ra thế nào?**
- **Mục đích của câu hỏi:** Order Concept.
- **Giải thích / Trả lời:** KHÔNG. Hoàn toàn lộn xộn và hên xui. Tùy thuộc vào con số HashCode của dữ liệu đó rơi vào Bucket nào trong mảng. Có thể in ra 2, 1, 3.

**4. [System Design] Có nên dùng `HashSet` trong hệ thống Web đa luồng không? Giải pháp?**
- **Mục đích của câu hỏi:** Multi-threading Safe.
- **Giải thích / Trả lời:** Không nên. 2 Luồng Ghi cùng lúc sẽ xé nát cái HashMap ngầm định bên dưới gây lỗi. Giải pháp chuẩn là dùng biến dị: `Set<Object> s = ConcurrentHashMap.newKeySet()`. Lệnh này đẻ ra một Set chống chịu được bão lửa 1000 Thread.

**5. [Basic] HashSet cho phép nhét `null` không?**
- **Mục đích của câu hỏi:** Edge case.
- **Giải thích / Trả lời:** CÓ. Đúng 1 phần tử `null`. HashMap ngầm sẽ đẩy `null` này an vị tại Bucket Giỏ Số 0 mà không cần băm.

## 10. Exercises

- **Basic:** Tạo `HashSet<String>`. Thêm "Java", "Python", "Java". Gọi vòng lặp in ra. Sẽ thấy "Java" chỉ hiện 1 lần, và thứ tự in có thể là Python-Java lộn xộn.
- **Implementation:** Viết class `Person(String CMND, String Name)`. Override `hashCode` và `equals` CHỈ DỰA VÀO CMND. Sau đó nhét 2 Object `Person("123", "Long")` và `Person("123", "Long 2")` vào Set. Thấy kết quả Set chỉ chứa người đầu tiên.
- **Design:** Viết hàm `void findDuplicates(List<Integer> list)`. Trong 1 triệu phần tử, chỉ in ra các phần tử bị lặp lại.
  *Gợi ý: Khởi tạo HashSet. Lặp qua List. Gọi `if (!set.add(i)) { in(i); }`. Một dòng gọn gàng, hiệu năng O(N) hoàn mỹ.*

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [66-Set.md](66-Set.md), [68-LinkedHashSet.md](68-LinkedHashSet.md).
- **Prerequisites:** [66-Set.md](66-Set.md), [48-Equals-HashCode.md](../03-OOP/45-Equals-HashCode.md).
- **Official Documentation:** [HashSet Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html).
