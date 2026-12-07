```yaml
Difficulty: Basic
Prerequisites:
  - Collection Interface
  - Hashing Concept
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Critical (Chống trùng lặp dữ liệu)
Java Version:
  - 1.2
  - 9 (Factory Methods)
```

# 66 - Tập Hợp (Set Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.Set` là một giao diện cốt lõi của Java Collections Framework, mô phỏng lại khái niệm **Tập Hợp Toán Học (Mathematical Set)**.
**Động lực thiết kế:** Rất nhiều bài toán thực tế yêu cầu tính Độc Nhất (Uniqueness) của dữ liệu. Nếu bạn có danh sách biển số xe, danh sách mã CCCD, danh sách Email khách hàng... bạn tuyệt đối không muốn hệ thống lưu 2 bản ghi giống hệt nhau. 
Đó là lý do `Set` ra đời. Mục đích duy nhất và quan trọng nhất của `Set` là: **Tuyệt đối không bao giờ chứa phần tử trùng lặp (No Duplicates)**.

Mặc dù nó sao chép 100% các hàm từ Interface cha `Collection`, nhưng nó thêm một Khế Ước (Contract) khắt khe: Nếu bạn cố nhét một thằng trùng lặp vào, Set sẽ lạnh lùng từ chối và vứt thằng đó đi.

## 2. Inheritance Hierarchy & Interfaces

```java
public interface Set<E> extends Collection<E>
```
Từ `Set`, Java tỏa ra 3 nhánh Implementation vĩ đại:
1. **`HashSet`**: Cấu trúc bảng băm, Vô Địch Tốc Độ O(1). Dữ liệu lộn xộn. (Được dùng 90% thời gian).
2. **`LinkedHashSet`**: Bảng băm có Dây xích kép. Tốc độ cao, Giữ nguyên Thứ tự chèn.
3. **`TreeSet`**: Cây Đỏ Đen. Chậm O(log N). Tự động sắp xếp A-Z hoặc Toán học. (Cực hiếm dùng trừ khi cần Sorting).

---

## 3. Comprehensive Initialization Rules (Các cách khởi tạo)

Vì `Set` là Interface, bạn phải gọi qua các class con hoặc dùng Factory method.

### 3.1. Khởi tạo Bảng băm (Nhanh nhất)
- **`new HashSet<>()`**
  - *Java Code Example:* `Set<String> uniqueEmails = new HashSet<>();`
  - Đảm bảo lọc sạch mọi sự trùng lặp bằng thuật toán băm (Hashing) siêu tốc độ.

### 3.2. Khởi tạo Bất Biến (Immutable Set - JDK 9+)
- **`Set.of(E... elements)`**
  - *Java Code Example:* `Set<String> roles = Set.of("ADMIN", "USER");`
  - Tạo ra một Set Đóng Băng. KHÔNG THỂ Thêm, KHÔNG THỂ Xóa.
  - *Đặc biệt lưu ý:* Nếu bạn vô tình ném 2 phần tử trùng nhau vào `Set.of("A", "A")`, chương trình sẽ BÙM văng Exception ngay lập tức (Khác với HashSet âm thầm bỏ qua).

### 3.3. Khởi tạo ép Mảng Lộn Xộn thành Set Độc Nhất
- **`new HashSet<>(Collection c)`**
  - Lệnh bài tẩy rửa thần thánh. Dùng để "Lọc Trùng" một mảng ArrayList đang chứa một nùi rác lộn xộn.

---

## 4. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Mặc dù lấy lại API từ Collection, nhưng ở tầng Interface `Set`, các hàm này bị thay đổi Bản Chất Pháp Lý (Contract).

### 4.1. Nhóm Hàm Cơ Bản (CRUD)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `boolean add(E e)`
- **Purpose:** Thêm một phần tử vào mảng. Lọc bỏ trùng lặp.
- **Parameters:** `e` (Phần tử, có thể null tùy Implementation).
- **Return Value:** `true` nếu mảng chèn thành công (Nghĩa là chưa có). Trả `false` nếu phát hiện trùng lặp (Từ chối nhét vào).
- **Exceptions:** `UnsupportedOperationException` (Nếu Set bất biến). `NullPointerException` (Nếu Set cấm null như TreeSet).
- **Time Complexity:** O(1) đối với HashSet, O(log N) đối với TreeSet.
- **Space Complexity:** O(1) (Thêm Node).
- **Memory Impact:** Tăng size, tạo Node ẩn, tăng modCount.
- **Thread Safety:** KHÔNG. 2 luồng cùng add sẽ phá vỡ cấu trúc rổ băm.
- **Execution Flow:** Gọi hàm Hashing (hoặc CompareTo). Kiểm tra xem Đã Có Chưa. Nếu Chưa ➔ Nhét vào. Nếu Có ➔ Bỏ qua.
- **Source Code Analysis:** Đây là hàm làm nên tên tuổi của Set. Nó giấu sự phức tạp của vòng lặp `if (!contains) add` xuống cấp độ lõi vật lý siêu tối ưu.
- **Java Code Example:**
  ```java
  Set<Integer> set = new HashSet<>();
  set.add(10); // Trả về true
  boolean isAdded = set.add(10); // Trả về false, mảng vẫn chỉ có 1 số 10.
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `boolean remove(Object o)`
- **Purpose:** Tìm và Hủy diệt phần tử ra khỏi Set.
- **Parameters:** `o` (Phần tử).
- **Return Value:** `true` nếu tìm thấy và giết thành công. `false` nếu tìm không ra.
- **Exceptions:** Tương tự `add`.
- **Time Complexity:** O(1) hoặc O(log N).
- **Space Complexity:** O(1).
- **Memory Impact:** Hủy con trỏ, dọn rác.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Băm object tìm giỏ, nếu thấy thì tháo khớp nối Node.
- **Java Code Example:**
  ```java
  set.remove(10);
  ```

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `boolean contains(Object o)`
- **Purpose:** Hàm Quan Trọng Nhất. Kiểm tra siêu tốc độ xem Object có tồn tại không.
- **Parameters:** `o`.
- **Return Value:** `true` hoặc `false`.
- **Exceptions:** ClassCastException (Nếu Object khác kiểu).
- **Time Complexity:** O(1) thần thánh trên HashSet.
- **Space Complexity:** O(1).
- **Memory Impact:** Không chạm vào Data.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** Băm `hash` nhảy vào giỏ, kiểm tra `equals`.
- **Java Code Example:**
  ```java
  if (set.contains("VIP")) openDoor();
  ```

---

### 4.2. Nhóm Hàm Tập Hợp Toán Học (Toán Rời Rạc)

Đây là các Siêu Hàm thường xuyên bị bỏ quên nhưng có sức mạnh xử lý khối lượng lớn dữ liệu cực kỳ kinh hoàng.

#### 🔥 Deep Dive: `boolean addAll(Collection<? extends E> c)` (Phép Hợp - Union)
- **Signature:** `boolean addAll(Collection<? extends E> c)`
- **Purpose:** Gom Biển Lớn. Bưng toàn bộ phần tử của mảng `c` nhét vào Set hiện tại. Các thằng nào trùng tự động bị loại bỏ đi.
- **Return Value:** `true` NẾU Set có sự thay đổi (Tức là mảng c có chứa ít nhất 1 thằng mới lạ). `false` nếu toàn đồ cũ.
- **Time Complexity:** O(M) với M là size của mảng `c`.
- **Java Code Example:**
  ```java
  Set<Integer> a = new HashSet<>(Arrays.asList(1, 2));
  Set<Integer> b = new HashSet<>(Arrays.asList(2, 3));
  a.addAll(b); // Set a biến thành Hợp [1, 2, 3]
  ```

#### 🔥 Deep Dive: `boolean retainAll(Collection<?> c)` (Phép Giao - Intersection)
- **Signature:** `boolean retainAll(Collection<?> c)`
- **Purpose:** Sự Thanh Trừng. Nó đi vòng quanh Set hiện tại. Thằng nào CÓ MẶT bên trong mảng `c` thì ĐƯỢC SỐNG. Thằng nào KHÔNG CÓ MẶT trong mảng `c` thì XÓA TỬ HÌNH.
- **Return Value:** `true` nếu Set bị bay màu mất ai đó.
- **Time Complexity:** Tùy thuộc vào bản chất của `c`. Nếu `c` là Set thì cực nhanh.
- **Java Code Example:**
  ```java
  // Lọc lấy những Nhân Viên có trong danh sách Thưởng
  nhanVienSet.retainAll(thuongSet); // Lúc này nhanVienSet chỉ còn những người ĐƯỢC THƯỞNG
  ```

#### 🔥 Deep Dive: `boolean removeAll(Collection<?> c)` (Phép Hiệu - Difference)
- **Signature:** `boolean removeAll(Collection<?> c)`
- **Purpose:** Khủng bố. Quét toàn bộ mảng `c`. Hễ thằng nào xuất hiện trong `c` thì LẬP TỨC TIÊU DIỆT nó khỏi Set hiện tại.
- **Return Value:** `true` nếu có án mạng.
- **Time Complexity:** Phụ thuộc vào Collection.
- **Java Code Example:**
  ```java
  // Bứng toàn bộ Khách hàng Đã Nợ Xấu ra khỏi danh sách Gửi SMS.
  smsSet.removeAll(noXauSet); 
  ```

---

## 5. Internal Mechanism Rules (Chìa Khóa Sinh Tử: `equals` và `hashCode`)

Tại sao Set lại biết cách phân biệt "Thằng này Có Trùng với Thằng kia không?"
Câu trả lời phụ thuộc 100% vào Implementation:
- **HashSet & LinkedHashSet:** Nó yêu cầu Object truyền vào PHẢI Override 2 hàm `equals()` và `hashCode()`. Nó băm `hashCode` ra số để nhảy vào Giỏ. Rồi nó dùng `equals()` để gạch mặt từng thằng trong giỏ xem có anh em sinh đôi không.
  👉 **Nỗi đau Junior:** Tạo 1 class `Employee` có ID và Name. Tự tin nhét 2 Object `new Employee(1, "A")` vào HashSet. Kết quả: Set chứa CẢ 2 THẰNG (Trùng lặp). Lý do vì quên Override `hashCode` và `equals`, dẫn đến Object.hashCode trỏ vào 2 vùng nhớ Heap khác nhau.
- **TreeSet:** Phớt lờ `hashCode` và `equals`. Nó quy định sự trùng lặp chỉ thông qua hàm `compareTo() == 0`.

---

## 6. Performance Analysis Rules

Mặc dù chỉ là Interface, bạn luôn phải nắm vững chi phí Performance khi thiết kế:

| Thao tác | HashSet (Siêu Nhanh) | LinkedHashSet (Nhanh) | TreeSet (Chậm) |
|----------|----------------------|-----------------------|----------------|
| `add` / `contains`| **O(1)** | O(1) (+ Overhead dây xích) | **O(log N)** |
| RAM (Memory) | Tốn Kém | Tốn Rất Đắt | Siêu Đắt Khủng Khiếp |
| Thứ tự (Order) | Lộn xộn ngẫu nhiên | **Giữ đúng thứ tự Add** | **Sort Tăng dần** |
| Nhét Null | 1 Key Null | 1 Key Null | **Cấm Tiệt (Văng lỗi)** |

---

## 7. Version Evolution Rules
- **JDK 1.2:** Giao diện `Set` ra mắt, đặt nền móng Toán học rời rạc cho Java.
- **JDK 9:** Tác giả thêm tính năng Factory Method siêu nhanh: `Set.of(a,b,c)`. Tạo ra Immutable Set (Cấm sửa) siêu nhẹ, tiết kiệm RAM kinh khủng. Dành riêng cho dữ liệu Config cứng.

---

## 8. Interview Questions

**1. [Deep] Phân biệt List và Set trong Java. Tại sao Set không có hàm `get(index)`?**
- **Mục đích của câu hỏi:** Trắc nghiệm hiểu biết Cấu trúc dữ liệu.
- **Giải thích / Trả lời:** `List` là cấu trúc mảng tuyến tính có trật tự, cho phép trùng lặp, truy cập bằng chỉ số (`get(index)`). Còn `Set` là Tập hợp Toán học. Bản chất Tập hợp là lộn xộn, không ai định nghĩa trước sau, không ai có chỉ số ghế ngồi. Quan trọng nhất là Set KHÔNG BAO GIỜ cho phép trùng lặp. Vì không có khái niệm trật tự mảng phẳng, Set bị vô hiệu hóa hàm `get(index)`. Muốn lấy dữ liệu ra, chỉ có 2 cách: Dùng Vòng lặp Iterator quét, hoặc Ép nó về List.
- **Sai lầm hay gặp (Điểm trừ):** Nói mập mờ "Set an toàn hơn".

**2. [Basic] Hàm `add()` của Set trả về cái gì? Tại sao lại cần nó trả về thay vì `void`?**
- **Mục đích của câu hỏi:** API usage.
- **Giải thích / Trả lời:** Trả về `boolean`. Cụ thể là `true` nếu nhét thành công, `false` nếu phát hiện Trùng Lặp và từ chối nhét. Nó cực kỳ hữu dụng để lập trình viên check xem "Hàng này đã tồn tại chưa" ngay trong lúc nhét, thay vì phải gọi tốn kém lệnh `if (!set.contains(o)) set.add(o)` (Tốn 2 lần Hashing dò mảng vô ích).
- **Điểm cộng (Bonus):** Nêu bật việc thiết kế này tận dụng tối đa chu kỳ CPU.

**3. [Troubleshooting] Mới vào dự án, bạn gọi lệnh `Set.of("Vang", "Bac", "Vang");`. Mã có biên dịch được không? Lúc chạy có văng lỗi không?**
- **Mục đích của câu hỏi:** Hiểu API JDK 9.
- **Giải thích / Trả lời:** Code BIÊN DỊCH BÌNH THƯỜNG (Compile-time OK). NHƯNG khi chạy (Runtime), nó sẽ văng thẳng **`IllegalArgumentException: duplicate element: Vang`**. Đội ngũ JDK 9 cố ý thiết kế cực kỳ bạo lực. Immutable Set sinh ra để chứa Constants Config. Nếu Config bạn gõ bằng tay mà còn trùng chữ thì chắc chắn bạn đang code ẩu, nên nó giết chết chương trình ngay lập tức.

**4. [System Design] Có một mảng ArrayList chứa 1 triệu dữ liệu ID lộn xộn. Có cách nào Lọc Trùng (Xóa bỏ những đứa giống nhau) một cách nhanh nhất với 1 dòng code không?**
- **Mục đích của câu hỏi:** Ứng dụng Constructor Hồi Tố.
- **Giải thích / Trả lời:** Gõ 1 dòng: `List<Integer> cleanList = new ArrayList<>(new HashSet<>(dirtyList));`. Đầu tiên, bọc mảng bẩn `dirtyList` vào `HashSet`. Constructor của HashSet chạy vòng lặp nhét từng đứa vào Giỏ Băm, Tự Động Lọc bay màu mấy thằng trùng trong vòng O(1). Mảng băm thu được là Sạch 100%. Sau đó bọc HashSet đó ngược lại vào Constructor của `ArrayList` để lấy lại khả năng `get(index)`. Tốc độ siêu việt, mất O(N).

**5. [Basic] Hàm `retainAll()` có chức năng Toán Học gì?**
- **Mục đích của câu hỏi:** Toán rời rạc.
- **Giải thích / Trả lời:** Phép GIAO (Intersection). Tìm và CHỈ GIỮ LẠI phần chung giữa 2 tập hợp. Phần dư thừa bị chém bỏ.

## 9. Exercises

- **Basic:** Tạo `HashSet`. Thêm chữ "Hello" 3 lần liên tiếp. Gọi hàm `size()` và in ra. Quan sát kết quả chắc chắn là 1.
- **Implementation:** Viết hàm so sánh mảng `boolean checkAnagram(String a, String b)`. Đưa "silent" và "listen" vào Set, đếm độ dài Set xem 2 mảng ký tự có mang bộ gen giống nhau không. (Cẩn thận trùng lặp ký tự nếu dùng Set thông thường, hãy nâng cấp dùng `merge` của HashMap hoặc Array).
- **Design:** Viết thuật toán Tìm Bạn Chung Trên Facebook (Mutual Friends). Set A là bạn của tôi. Set B là bạn của Crusk. Hãy dùng 1 dòng `A.retainAll(B);` để xuất ra danh sách bạn chung.

## 10. References & Cross References
- **See Also:** [67-HashSet.md](67-HashSet.md), [68-LinkedHashSet.md](68-LinkedHashSet.md), [69-TreeSet.md](69-TreeSet.md).
- **Prerequisites:** [56-Collection.md](56-Collection.md).
- **Official Documentation:** [Set Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html).
