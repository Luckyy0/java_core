# IdentityHashMap (`java.util.IdentityHashMap<K, V>`)

> **Mức độ:** Nâng cao | **Phiên bản Java:** Java 1.4+ (hiện đại hóa qua Java 8–21)

---

## 1. Tổng quan và bài toán cốt lõi

Thông thường, một `Map` xác định hai khóa `k1` và `k2` là trùng nhau khi `Objects.equals(k1, k2)` trả về `true`. Tuy nhiên, trong một số bài toán hạ tầng đặc thù, hai đối tượng có nội dung trường giống hệt nhau nhưng nằm ở **hai địa chỉ tham chiếu khác nhau** vẫn phải được coi là hai thực thể tách biệt:
- **Theo dõi đồ thị đối tượng (Object Graph Traversal / Serialization / Deep Copy):** Khi duyệt một cấu trúc có tham chiếu vòng (`A -> B -> A`), ta cần biết chính xác *thực thể tại địa chỉ bộ nhớ này* đã từng đi qua hay chưa bằng phép so sánh tham chiếu `k1 == k2`, chứ không dùng `equals()` (vốn có thể trả về `true` cho hai thực thể riêng biệt có dữ liệu giống nhau, hoặc bị viết sai/tốn kém chi phí đệ quy sâu).
- **Quản lý Proxy hoặc Metadata gắn theo từng instance:** Ánh xạ trạng thái vòng đời riêng của từng đối tượng được tạo ra bởi framework (ORM, DI container, reflection cache).

**Cảnh báo hợp đồng:** `IdentityHashMap` cài đặt interface `Map<K, V>` nhưng **cố ý vi phạm hợp đồng tổng quát của `Map`**, bởi đặc tả `Map` yêu cầu dùng `equals()` để so sánh khóa, trong khi `IdentityHashMap` luôn dùng toán tử `==`.

---

## 2. Kiến trúc nội tại: Mảng phẳng và Linear Probing

Khác với `HashMap` sử dụng mảng `Node<K, V>[] table` (mỗi entry bọc trong một object `Node` và giải quyết đụng độ bằng danh sách liên kết hoặc cây đỏ-đen), `IdentityHashMap` lưu trữ trực tiếp key và value xen kẽ trong **một mảng phẳng `Object[] table`**:

```text
table[]:  [  key0  |  val0  |  key1  |  val1  |  null  |  null  |  key2  |  val2  ]
index:        0        1        2        3        4        5        6        7
```

1. **Không tạo wrapper `Node<K, V>`:** Giúp giảm mạnh chi phí bộ nhớ (một object `Node` bình thường tốn thêm object header + con trỏ `next`/`hash`) và tăng **CPU cache locality** vì key và value nằm ngay cạnh nhau trong một mảng liên tiếp.
2. **Hàm băm danh tính (`System.identityHashCode(k)`):** Bỏ qua hoàn toàn phương thức `k.hashCode()` mà lớp đối tượng có thể đã override; thay vào đó luôn lấy mã băm danh tính từ JVM.
3. **Thăm dò tuyến tính (Linear Probing):** Nếu ô mục tiêu `table[i]` đã bị chiếm bởi khóa khác, thuật toán dịch sang `table[i + 2]` (tăng bước nhảy 2 vì một cặp chiếm 2 ô, xoay vòng theo chiều dài mảng) cho đến khi tìm thấy khóa `==` hoặc gặp ô trống `null`.
4. **Hằng số canh gác `NULL_KEY`:** `IdentityHashMap` cho phép khóa `null` (và giá trị `null`). Để phân biệt ô chứa khóa `null` với ô mảng thực sự trống chưa dùng, nó thay thế khóa `null` nội bộ bằng một đối tượng sentinel `static final Object NULL_KEY = new Object()`.

---

## 3. Khởi tạo và thao tác API

### 3.1. Khởi tạo với `expectedMaxSize`

Khác với `HashMap` nhận trực tiếp `initialCapacity`, tham số constructor của `IdentityHashMap` là `expectedMaxSize`:

```java
import java.util.IdentityHashMap;
import java.util.Map;

// 1. Mặc định expectedMaxSize = 21 -> cấp phát mảng 64 phần tử (32 cặp key-value)
Map<Object, String> identityMap = new IdentityHashMap<>();

// 2. Truyền số lượng phần tử tối đa dự kiến; hệ số tải hiệu quả tối đa ~ 2/3 (resize khi vượt)
Map<Object, Object> visited = new IdentityHashMap<>(100);
```

### 3.2. Khác biệt hành vi rõ rệt so với `HashMap`

```java
Map<String, String> map = new IdentityHashMap<>();

String s1 = new String("java");
String s2 = new String("java");

map.put(s1, "Value 1");
map.put(s2, "Value 2");

System.out.println(map.size()); // 2 (vì s1 != s2 dù s1.equals(s2) == true)
System.out.println(map.get(new String("java"))); // null (tham chiếu mới hoàn toàn)
System.out.println(map.get(s1)); // "Value 1"

// Cẩn thận với String literal vì String Pool dùng chung tham chiếu!
String lit1 = "java";
String lit2 = "java";
map.put(lit1, "Literal A");
map.put(lit2, "Literal B"); // Ghi đè vì lit1 == lit2
```

**Lưu ý thêm với `containsValue(Object v)`:** Tương tự kiểm tra key, `IdentityHashMap.containsValue(v)` cũng so sánh giá trị bằng `v1 == v2` thay vì `equals()`, khác hẳn hành vi chuẩn của `HashMap`.

---

## 4. So sánh `IdentityHashMap` vs `HashMap`

| Tiêu chí | `IdentityHashMap` | `HashMap` |
| :--- | :--- | :--- |
| **Cách so sánh khóa** | Tham chiếu (`k1 == k2`) | Ngữ nghĩa (`Objects.equals(k1, k2)`) |
| **Hàm băm sử dụng** | `System.identityHashCode(k)` | `k.hashCode()` (kèm khuếch tán bit) |
| **So sánh `containsValue`** | Tham chiếu (`v1 == v2`) | Ngữ nghĩa (`Objects.equals(v1, v2)`) |
| **Cấu trúc lưu trữ** | Mảng phẳng `Object[]` xen kẽ `[key, val]` | Mảng `Node<K, V>[]` (Separate Chaining / TreeBin) |
| **Xử lý đụng độ** | Open Addressing (Linear Probing) | Separate Chaining + Red-Black Tree (từ Java 8) |
| **Tuân thủ hợp đồng `Map`** | Cố ý vi phạm để phục vụ định danh tham chiếu | Tuân thủ đầy đủ |
| **Bài toán tiêu biểu** | Deep copy đồ thị có chu trình, ORM/Serializer, theo dõi proxy | Tra cứu dữ liệu nghiệp vụ, cache thông thường |

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Vì sao `IdentityHashMap` lưu cả Key và Value chung trong một mảng `Object[]` phẳng thay vì dùng class `Entry`/`Node` như `HashMap`?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về tối ưu bộ nhớ (memory footprint) và tính cục bộ bộ nhớ đệm CPU (CPU cache locality).
- **Giải thích / Trả lời:** Trong `HashMap`, mỗi cặp `(K, V)` cần cấp phát thêm một đối tượng `Node<K, V>` tốn chi phí object header, các tham chiếu `key`, `value`, `next`, và trường `int hash`. Dùng mảng phẳng xen kẽ `table[2*k] = key`, `table[2*k + 1] = value` kết hợp Linear Probing giúp loại bỏ hoàn toàn đối tượng bao bọc, giảm áp lực cho Garbage Collector và tăng khả năng cặp key-value cùng nằm trên một cache line của CPU khi thăm dò tuần tự.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời "chỉ để cho code ngắn hơn" mà không thấy lợi ích về mức tiêu thụ bộ nhớ và cache locality.
- **Điểm cộng:** Chỉ ra rằng phương pháp này kéo theo một đánh đổi: khi có quá nhiều va chạm hoặc lúc `resize` (nhân đôi chiều dài mảng khi số phần tử vượt khoảng $2/3$ số slot cặp), mảng lớn hơn phải được duy trì thưa hơn để giữ hiệu suất Linear Probing.

### Câu hỏi 2: Đoạn code sau in ra gì và vì sao đây là bẫy hay gặp khi dùng `IdentityHashMap`?
```java
Map<User, String> roles = new IdentityHashMap<>();
roles.put(new User(1L), "ADMIN");
System.out.println(roles.get(new User(1L)));
```
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết bản chất phép so sánh `==` so với `equals()` và trường hợp Wrapper/String Cache.
- **Giải thích / Trả lời:** Đoạn code in ra `null`. Cho dù lớp `User` đã override `equals()` và `hashCode()` theo `id = 1L`, hai lệnh `new User(1L)` vẫn cấp phát hai thực thể ở hai địa chỉ khác nhau trên Heap. `IdentityHashMap` chỉ kiểm tra `k1 == k2`, nên không tìm thấy. Bẫy tương tự xảy ra với `Integer.valueOf(127)` (nằm trong Integer Cache nên trùng tham chiếu) so với `Integer.valueOf(1000)` (hai đối tượng khác nhau, tra cứu thất bại!).
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng mọi `Map` trong Java đều dùng `equals()`/`hashCode()` miễn là class khóa có override hai hàm này.
- **Điểm cộng:** Liên hệ tới các trường hợp hay gây ngạc nhiên như String Pool (`"abc" == "abc"`) và `IntegerCache` (`-128..127`), chứng tỏ không nên dùng `String` hay primitive wrapper làm key trong `IdentityHashMap`.

### Câu hỏi 3: Nếu một lớp override `hashCode()` để luôn trả về `42`, `IdentityHashMap` có bị suy biến thành tìm kiếm tuyến tính không?
- **Mục đích của câu hỏi:** Phân biệt `Object.hashCode()` và `System.identityHashCode(Object)`.
- **Giải thích / Trả lời:** Không. `IdentityHashMap` không gọi `key.hashCode()` của lớp đối tượng mà gọi `System.identityHashCode(key)`. Phương thức này trả về mã băm danh tính gốc từ JVM (thường được sinh một lần và lưu trong Mark Word của object header khi cần) cho từng instance riêng biệt, hoàn toàn độc lập với phương thức `hashCode()` bị override (và tránh luôn lỗi nếu `hashCode()` tốn kém hoặc ném ngoại lệ khi đối tượng đang khởi tạo dở dang).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `IdentityHashMap` vẫn gọi `key.hashCode()` để chia bucket rồi mới so `==`.
- **Điểm cộng:** Giải thích rằng nhờ không gọi `hashCode()` và `equals()`, `IdentityHashMap` an toàn tuyệt đối khi dùng với các đối tượng đang thay đổi trạng thái hoặc có quan hệ tham chiếu vòng (nếu dùng `equals`/`hashCode` có thể gây `StackOverflowError` khi đệ quy trên đồ thị có chu trình).

### Câu hỏi 4: Khi xóa phần tử trong `IdentityHashMap` (Linear Probing), vì sao không thể chỉ đơn giản đặt hai ô `[key, val]` thành `null`?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức cấu trúc dữ liệu về Open Addressing / Linear Probing.
- **Giải thích / Trả lời:** Nếu đặt thẳng một slot đã bị xóa về `null`, chuỗi thăm dò (probe chain) của các khóa khác từng bị đụng độ và đặt ở các ô phía sau sẽ bị cắt đứt, khiến `get()` dừng sớm khi chạm ô `null` mới tạo và trả về kết quả sai (`null`). Thay vì dùng đánh dấu "mộ" (tombstone), `IdentityHashMap` dùng phương thức `closeDeletion` dịch chuyển ngược các phần tử nằm sai vị trí phía sau để lấp kín lỗ hổng một cách hợp lệ.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ việc xóa giống như gỡ node trong `LinkedList` hay đặt ô về `null` là xong.
- **Điểm cộng:** Nhắc được sự khác biệt giữa chiến lược dùng tombstone (làm bẩn bảng, cần rehash định kỳ) và chiến lược dịch ngược `closeDeletion` trong JDK giúp bảng luôn sạch.

### Câu hỏi 5: Vì sao Javadoc của `IdentityHashMap` ghi rõ đây là cấu trúc cố ý vi phạm hợp đồng `Map`? Khi nào sự vi phạm này gây lỗi nếu truyền nhầm vào hàm dùng chung?
- **Mục đích của câu hỏi:** Kiểm tra tư duy thiết kế API và nguyên lý thay thế Liskov (LSP) ở mức thực tế.
- **Giải thích / Trả lời:** Hợp đồng chung của `java.util.Map` phát biểu rằng hai `Map` bằng nhau (`m1.equals(m2)`) nếu chúng chứa các ánh xạ bằng nhau theo `equals()`, và `containsKey(k)` tìm khóa sao cho `(k==null ? k2==null : k.equals(k2))`. `IdentityHashMap` dùng `==` ở cả hai đầu, thậm chí hàm `m1.equals(m2)` của nó cũng yêu cầu so sánh khóa/giá trị theo tham chiếu. Nếu một thư viện nhận tham số kiểu `Map<String, Object>` với kỳ vọng truyền chuỗi khóa đọc từ file cấu hình vào `get("timeout")` rồi đối chiếu, mà ta lại truyền một `IdentityHashMap`, mọi tra cứu bằng chuỗi mới đọc từ I/O sẽ thất bại âm thầm. Vì vậy chỉ nên dùng `IdentityHashMap` ở phạm vi nội bộ nơi người gọi biết rõ ngữ nghĩa danh tính tham chiếu.
- **Sai lầm hay gặp (Điểm trừ):** Không nhận thấy rủi ro khi truyền `IdentityHashMap` qua signature `Map<K, V>` vào các API bên thứ ba.
- **Điểm cộng:** Biết thêm một đặc thù nhỏ của `IdentityHashMap`: hàm `equals` trên `EntrySet` và `IdentityHashMap.equals` cũng đối chiếu theo tham chiếu `==` thay vì `.equals()`.

---

## 6. Bài tập thực hành (Exercises)

1. **Deep Copy đồ thị đối tượng có chu trình:** Tạo lớp `GraphNode` có `String name` và `List<GraphNode> neighbors`. Viết hàm `GraphNode deepCopy(GraphNode root, Map<GraphNode, GraphNode> visited)` sử dụng `IdentityHashMap` để sao chép đồ thị có chu trình `A -> B -> A` (kể cả khi hai node khác nhau có trùng `name`) mà không bị đệ quy vô hạn.
2. **Thí nghiệm `String` và `IntegerCache`:** Thử đưa `Integer.valueOf(100)` và `Integer.valueOf(500)` vào `IdentityHashMap` rồi tra cứu lại bằng giá trị tương đương lấy từ `Integer.parseInt(...)` để chứng minh sự ảnh hưởng của cơ chế cache trong JVM đối với tham chiếu `==`.
3. **So sánh tài nguyên bộ nhớ:** Ghi chú sự khác biệt khi lưu 100.000 đối tượng đơn giản làm khóa trong `HashMap` so với `IdentityHashMap` (quan sát kích thước bảng hoặc phân tích số lượng đối tượng `Node` tạo ra).

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class IdentityHashMap<K,V>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/IdentityHashMap.html)
- Xem thêm: [equals() và hashCode()](../03-OOP/45-Equals-HashCode.md), [HashMap](71-HashMap.md)
