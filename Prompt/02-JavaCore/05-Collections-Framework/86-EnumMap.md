```yaml
Difficulty: Basic
Prerequisites:
  - Enum Data Type
  - Map Interface
  - Array Indexing
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Low
Production Importance: High (Bắt buộc phải dùng thay HashMap nếu Key là Enum)
Java Version:
  - 1.5
```

# 86 - Bảng Băm Kiểu Liệt Kê (EnumMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Kiểu Enum (Kiểu liệt kê) được ra mắt hoành tráng ở Java 1.5. Nó là một danh sách đóng băng các hằng số tĩnh (VD: Ngày trong tuần: MONDAY, TUESDAY...).
**Động lực thiết kế:** Nếu bạn muốn lấy Thứ 2, Thứ 3 làm Chìa Khóa (Key). Lập trình viên theo thói quen tồi tệ sẽ khởi tạo `new HashMap<Day, String>()`. 
Điều này là 1 Tội Ác! `HashMap` phải hì hục chạy thuật toán Băm HashCode, hì hục giải quyết đụng độ mảng, đẻ ra hàng đống Cục Node Rác để làm gì? Trong khi Bộ Enum đã có sẵn Số Thứ Tự (Ordinal) tuyệt đẹp đếm từ 0 (MONDAY=0, TUESDAY=1...).
Tác giả JDK lập tức chế tạo `java.util.EnumMap`. Class này vứt bỏ hoàn toàn Băm Hash. Tuyên bố **dùng thẳng Số Thứ Tự Ordinal làm Tọa độ Mảng Phẳng**.

## 2. Inheritance Hierarchy & Interfaces

```java
public class EnumMap<K extends Enum<K>, V> extends AbstractMap<K, V>
    implements java.io.Serializable, Cloneable
```
Ràng buộc khắt khe nhất: Thằng Key KHÔNG THỂ LÀ STRING. Nó bắt buộc phải trói cứng `extends Enum<K>`.

## 3. Internal Data Structure & Memory Analysis

Kiến trúc siêu việt nhất về tốc độ trong toàn bộ vũ trụ Map Java. Chấp cả Mẹ Con nhà HashMap.

```java
// Ép cung Lớp Enum
private final Class<K> keyType;

// Mảng Key tĩnh (Lấy từ Enum.values())
private transient K[] keyUniverse;

// Mảng Value phẳng. Tuyệt đối không sinh Node, Cây hay Xích.
private transient Object[] vals;
```

**Memory Layout:**
Giả sử Enum có 7 ngày. Map tự động móc nối tạo mảng `vals = new Object[7]`.
Tuyệt Tác Không Rác (Zero Allocation): Khi `put(MONDAY, "Đi Học")`. Nó lấy `MONDAY.ordinal()` = 0. Nó nhét mẹ chữ "Đi Học" vào ô `vals[0]`. Xong! Chớp mắt! Không đẻ ra một hạt cát rác nào trên Heap.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Yêu Cầu Ép Kiểu Class Bắt Buộc
- **`new EnumMap<>(Class<K> keyType)`**
  - *Java Code Example:* `Map<Day, String> plan = new EnumMap<>(Day.class);`
  - Bạn không thể tạo rỗng. Bắt buộc truyền cái Lớp Enum (Class Reflection) vào bụng nó. Để Constructor của Map thò tay móc lấy mảng Danh Sách Trọn Bộ Enum chôn trước vào RAM.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Bí quyết nằm ở Ordinal Cứng.

### 5.1. Nhóm Hàm Cơ Bản (Siêu Cấp Tốc Độ)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn dữ liệu theo tọa độ Thứ tự Enum.
- **Parameters:** `key` (CẤM null).
- **Return Value:** Value Cũ nếu đè, `null` nếu mới.
- **Exceptions:** `NullPointerException` nếu truyền Key null (Văng ngay từ vòng gửi xe).
- **Time Complexity:** **O(1) THUẦN TÚY NHẤT VŨ TRỤ**. Nhanh Hơn HashMap vài chục lần.
- **Space Complexity:** O(1).
- **Memory Impact:** ZERO. Không đẻ bất cứ Object Node nào.
- **Thread Safety:** KHÔNG. (Tương tự HashMap).
- **Execution Flow:** 
  1. Ép kiểm tra Key có đúng chung Mẹ Sinh Ra không (`typeCheck`). 
  2. Rút Số Thứ Tự: `int index = key.ordinal();`.
  3. Lấy Value Cũ ở mảng: `Object oldValue = vals[index];`.
  4. Đè Lên Ô Đó: `vals[index] = maskNull(value);`. (Mẹo che giấu Value null thành Cục Dummy Object `NULL` để phân biệt với Ô Trống Chưa Khai Phá).
- **Source Code Analysis:** Chả có hàm băm (Hash) nào được gọi. Chả có vòng lặp Node nào cả. Lệnh thao tác trực tiếp mảng gốc 100% Assembly-like. Rất tàn bạo.
- **Java Code Example:**
  ```java
  map.put(Day.MONDAY, "Code Java");
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Trích xuất siêu tốc.
- **Time Complexity:** **O(1) Thuần túy**.
- **Execution Flow:** 
  Check null. Rút Ordinal. Đọc `vals[ordinal]`. Khử mặt nạ Null (unmaskNull). Trả về. 1 Nano Giây.

#### 🔥 Deep Dive: `boolean containsKey(Object key)`
- **Signature:** `public boolean containsKey(Object key)`
- **Purpose:** Dò tìm siêu việt.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** `return vals[key.ordinal()] != null;`. Nhanh gọn súc tích.

---

### 5.2. Nhóm Hàm Biến Hình Lặp Iterator

#### 🔥 Deep Dive: `Set<K> keySet()`
- **Signature:** `public Set<K> keySet()`
- **Purpose:** Trả về danh sách lặp Iterator.
- **Execution Flow:** 
  Lặp Iterator của `EnumMap` CỰC KỲ KHỦNG KHIẾP. Dù bạn có Cắm `MONDAY` trước, cắm `SUNDAY` sau, hay cắm lộn xộn. Vòng lặp Iterator luông luông nhả ra theo ĐÚNG THỨ TỰ TỪ TRÊN XUỐNG DƯỚI CỦA CLASS ENUM GỐC. (Mặc định nó là Iterator Đã Được Sắp Xếp Sẵn). Nhờ nó chạy thẳng For từ 0 đến N trên Array Mẹ.

---

## 6. Internal Mechanism Rules (Tuyệt Đỉnh Tối Ưu Size Ảo)

Mảng Mẹ `keyUniverse` lưu Toàn bộ Vạn Vật của Class Enum. (Vd 7 ngày). 
Mảng Con `vals` khai báo sẵn độ dài bằng 7 luôn. Ban đầu nhét toàn `null`.
Khi bạn gọi `map.size()`. Nó có trả về 7 không? KHÔNG. Thằng này có 1 Biến Đếm `size`. Cứ gọi `put` vào vị trí Rỗng, nó ++. Gọi `remove`, nó --.
Do đó, dù mảng vật lý đã cấp phát to bằng Trái Đất (1000 Hằng Số Enum). Nhưng nếu bạn cắm 2 Data vào, size() vẫn chỉ nhả ra 2. 

---

## 7. Performance Analysis Rules

| Tiêu chí | EnumMap | HashMap | TreeMap |
|----------|---------|---------|---------|
| Truy Xuất (put/get) | **O(1) Thần Thánh (Không Băm)** | O(1) Chậm hơn (Băm tính tốn CPU) | O(log N) Chậm |
| Cấu trúc Mảng | **Phẳng Lỳ Kín Đáy (Flat)**| Dây xích Node Rác lơ lửng | Cây Node Rác Khổng Lồ |
| RAM Tiêu Thụ | **Tuyệt Đỉnh Ít Nhất Hệ Mặt Trời**| Nặng Hơn | Ngốn Nhất |
| Thứ tự Lặp | **Sắp Xếp Cứng Trật Tự Ordinal** | Hỗn Loạn | Sắp xếp Động Bằng Cây |

---

## 8. Version Evolution Rules
- **JDK 1.5:** Đồng Hành cùng sự xuất hiện của Type `enum`. Oracle ra thông báo Yêu cầu Xóa bỏ lập tức toàn bộ HashMap dùng Enum làm Key chuyển sang Map này.

---

## 9. Interview Questions

**1. [Deep] Tại sao `EnumMap` không bao giờ gặp tình trạng Đụng Độ Băm (Hash Collision) như `HashMap`?**
- **Mục đích của câu hỏi:** Hiểu thuật toán Ordinal Map.
- **Giải thích / Trả lời:** Vì EnumMap KHÔNG CÓ HASH CODE. HashMap dựa trên mã số ngẫu nhiên nên sẽ có lúc 2 Chữ Cái băm ra cùng 1 Số ➔ Va chạm Đụng độ sinh ra Chaining (Dây xích đè lên nhau). EnumMap thì Không băm. Nó truy tìm Tọa Độ Dựa Trên SỐ THỨ TỰ CỦA ENUM (Ordinal). `MONDAY` luôn luôn mang số 0. `TUESDAY` luôn luôn mang số 1. Hai thằng MONDAY không thể song tồn để tự đụng độ nhau, và MONDAY không bao giờ trùng số với TUESDAY. Suy ra Cấu Trúc Bất Khả Đụng Độ.

**2. [System Design] Review code đồng nghiệp, thấy dòng chữ: `Map<Role, List<User>> roleMap = new HashMap<>()`. (Biết Role là Enum). Bạn phản ứng như thế nào?**
- **Mục đích của câu hỏi:** Optimization Best Practice.
- **Giải thích / Trả lời:** Chửi. HashMap đẻ ra Map Node Rác (Map.Entry) mỗi khi Put. Cắn RAM. Lập tức Yêu cầu đập bỏ chuyển thành `new EnumMap<>(Role.class)`. Mảng EnumMap phẳng, KHÔNG SINH OBJECT MỚI ở RAM khi put, Tốc độ tra cứu nhanh hơn 50-70% nhờ Cache L1 CPU, Giúp GC thảnh thơi nhàn nhã. 

**3. [Troubleshooting] Có ném giá trị `null` vào trong EnumMap làm Key được không?**
- **Mục đích của câu hỏi:** Constraint Key Null.
- **Giải thích / Trả lời:** KHÔNG. CẤM TIỆT (Văng NPE). Lý do siêu đơn giản: Nó dùng mã lệnh `key.ordinal()` để lấy số Tọa Độ Array. Gọi Hàm Lên 1 Thằng Bị Null ➔ Ăn Trọn NullPointerException từ máy ảo ngay bước đầu. 

**4. [Troubleshooting] Value của EnumMap có được nhét Null không? Mảng phẳng vals[] giải quyết cục null đó thế nào để không lầm với Ô Trống Khai Sơ?**
- **Mục đích của câu hỏi:** Masking Technique.
- **Giải thích / Trả lời:** Value thì lại được cho phép nhét `null`. Nhưng đây là 1 bài toán Đỉnh Cao. Khi bạn nhét Value Null vào ô TUESDAY (Ô số 1). Máy tính không thể gán `vals[1] = null`. Bởi vì nếu gán null, thì Hàm Tra Cứu sẽ hiểu lầm là Ô Này CHƯA TỪNG CÓ DATA, dẫn đến Sai Kích Thước. EnumMap dùng Kỹ Thuật Đắp Mặt Nạ Null (Masking). Nó tạo 1 Cục Object Rác `NULL = new Object()`. Nếu bạn nhét Value Null, nó nhét Cục Rác Mặt Nạ này vào thay thế. Khi Lấy Lên (`get`), Nó soi thấy cục Rác này thì Lập Tức Biến Hóa Lại Thành Null Trả Về Khách Hàng. Trí tuệ tuyệt đỉnh.

**5. [Basic] Vòng lặp `keySet()` của EnumMap in ra Thứ tự MONDAY, TUESDAY. Dù bạn có Cố tình Put Thằng TUESDAY vào đầu tiên. Lý do?**
- **Mục đích của câu hỏi:** Iterator Ordering.
- **Giải thích / Trả lời:** Iterator của Mảng Phẳng này lướt `for` (i = 0 đến length). Do MONDAY nắm giữ tọa độ 0, nên nó HỨNG CHỊU lệnh in đầu tiên. Vòng lặp vĩnh viễn bám theo Trật Tự Ordinal của Tập Lệnh Enum Khai Báo Ban Đầu (Natural Order). 

## 10. Exercises

- **Basic:** Code khai báo Enum `Season (XUÂN, HẠ, THU, ĐÔNG)`. Tạo `EnumMap`. Nhét ĐÔNG vào trước, nhét XUÂN vào sau. Dùng Iterator vòng lặp Foreach In ra màn hình. Khẳng Định nó In Ra "XUÂN" rồi mới In Ra "ĐÔNG". 
- **Implementation:** Viết một Hệ Thống Phân Quyền (`Role: ADMIN, USER, GUEST`). Dùng EnumMap Map Cứng các Danh Sách API được phép của mỗi Role. Khi Request bắn tới, tra cứu siêu tốc phân luồng Cổng (Gateway).
- **Refactoring:** Chuyển đổi mọi Config Settings dùng Enum làm Key sang EnumMap. Đo đạt Throughput Jmeter tăng thêm 3-5% tổng đài.

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md), [87-Collections-Utility.md](87-Collections-Utility.md).
- **Prerequisites:** [56-Collection.md](56-Collection.md).
- **Official Documentation:** [EnumMap Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/EnumMap.html).
