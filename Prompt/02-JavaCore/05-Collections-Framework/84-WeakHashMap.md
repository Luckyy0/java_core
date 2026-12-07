```yaml
Difficulty: Advanced
Prerequisites:
  - HashMap
  - Garbage Collector (GC)
  - Reference Types (Strong, Weak, Soft, Phantom)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High (Rất hay hỏi về chống Leak Memory)
Production Importance: High (Chuyên dùng làm Bộ nhớ Đệm / Cache chống sập RAM)
Java Version:
  - 1.2
```

# 84 - Bảng Băm Tham Chiếu Yếu (WeakHashMap) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Trong lập trình ứng dụng lớn, Hệ thống Lưu Bộ Đệm (Cache) là con dao 2 lưỡi. Bạn tạo một cái `HashMap` tĩnh để lưu Dữ liệu User cho truy xuất nhanh. Cứ mỗi User đăng nhập, bạn nhét `map.put(user, profile)`.
Khi User đó Đăng xuất, bạn **quên gọi lệnh `map.remove(user)`**.
Thảm họa xảy ra: Trình dọn rác (Garbage Collector - GC) KHÔNG DÁM HỦY đối tượng User đó khỏi RAM, vì cái `HashMap` chết tiệt vẫn đang ôm chặt lấy nó (Strong Reference). Cứ thế, bộ nhớ RAM phình to liên tục và cuối cùng Server vỡ tung vì **Memory Leak (Rò rỉ bộ nhớ)**.
**Động lực thiết kế:** `java.util.WeakHashMap` ra đời để cứu thế giới. Nó định nghĩa một luật lệ đặc biệt: **"Khi một Key (Chìa khóa) không còn ai bên ngoài thèm dùng tới nữa, thì bản thân cái WeakHashMap tự nguyện Buông Tay, cho phép GC ăn thịt cái Key đó, và sau đó nó cũng tự động Quét Sạch luôn cái Value đi kèm"**.

## 2. Inheritance Hierarchy & Interfaces

```java
public class WeakHashMap<K,V> extends AbstractMap<K,V>
    implements Map<K,V>
```
Lớp này KHÔNG phải là một Interface Concurrency. Nó Đơn Luồng (Thread-Unsafe) hệt như `HashMap`.

## 3. Internal Data Structure & Memory Analysis

Kiến trúc Lõi của nó là sự giao phối giữa Mảng Băm và Hàng Đợi Rác của JVM:

```java
// Mảng băm vật lý chứa Node (Giống HashMap cổ đại của Java 7)
Entry<K,V>[] table;

// Chìa khóa vàng: ReferenceQueue
private final ReferenceQueue<Object> queue = new ReferenceQueue<>();

// Node entry KHÔNG kế thừa Object thường, nó kế thừa WeakReference!
private static class Entry<K,V> extends WeakReference<Object> implements Map.Entry<K,V> {
    V value;
    final int hash;
    Entry<K,V> next;
    // ...
}
```

**Memory Layout:**
Khi bạn nhét Key vào, WeakHashMap lập tức giấu cái Key đó vào trong một chiếc Khóa Yếu `WeakReference`. Điều này báo cho Hệ Điều Hành biết: "Tôi chỉ ôm hờ cái Key này thôi. Nếu nó hết giá trị lợi dụng ở bên ngoài, HĐH cứ tự nhiên thu hồi nó nhé".
Đồng thời, nó móc cái Key đó vào một cái Thùng Rác Chờ (`ReferenceQueue`). Mỗi khi bạn gọi hàm `.get()` hay `.size()`, WeakHashMap sẽ len lén quay lưng ra sau, dòm vào cái Thùng Rác. Nếu thấy Key nào vừa bị GC xử bắn, nó lập tức gỡ luôn cục Value vứt đi để thu hồi RAM.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Kích thước Mặc định
- **`new WeakHashMap<>()`**
  - *Java Code Example:* `Map<User, Session> cache = new WeakHashMap<>();`
  - Khởi tạo Capacity 16, Load Factor 0.75 y hệt anh trai `HashMap`.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Tất cả các hàm đều bị tiêm một đoạn Mã Độc mang tên `expungeStaleEntries()` để dọn rác âm thầm.

### 5.1. Nhóm Hàm Cơ Bản (Có Ma Thuật Dọn Rác)

#### 🔥 Deep Dive: `V put(K key, V value)`
- **Signature:** `public V put(K key, V value)`
- **Purpose:** Chèn dữ liệu, đồng thời rà soát dọn rác.
- **Parameters:** `key` (Bắt buộc phải là Object Reference. Cấm dùng primitive).
- **Return Value:** Value Cũ nếu đè, `null` nếu mới.
- **Exceptions:** Không.
- **Time Complexity:** **O(1)**.
- **Space Complexity:** O(1).
- **Memory Impact:** Sinh Cục Node WeakReference.
- **Thread Safety:** KHÔNG.
- **Execution Flow:** 
  1. Kích hoạt Hàm Hút Rác `expungeStaleEntries()`. Hàm này thò tay vào Hàng Đợi Queue xem có thằng Key nào vừa bị GC giết không. Nếu có ➔ Chặt đứt dây xích, giải phóng Value.
  2. Băm Key ra Hash.
  3. Tìm tọa độ Array. Nếu đụng độ, cắm vào đuôi Linked List.
  4. Đóng gói Key thành `new Entry<>(key, value, queue)`. Lệnh này bọc tham chiếu Yếu và gắn vào Máy Báo Tử (Queue).
- **Source Code Analysis:** Đây là điểm khiến WeakHashMap chậm hơn HashMap một chút. Mỗi lần `put`, nó đều tốn CPU để dọn dẹp Xác Chết (Stale Entries).
- **Java Code Example:**
  ```java
  Object image = new Object();
  map.put(image, "10MB_Data"); 
  ```

#### 🔥 Deep Dive: `V get(Object key)`
- **Signature:** `public V get(Object key)`
- **Purpose:** Lấy dữ liệu.
- **Time Complexity:** **O(1)**.
- **Execution Flow:** Lại gọi `expungeStaleEntries()`. Băm Key. Trả về Value. Nếu Key đang bị GC đưa vào máy chém nhưng chưa chết hẳn, nó có thể nhả `null`.

#### 🔥 Deep Dive: `int size()`
- **Signature:** `public int size()`
- **Purpose:** Đếm số lượng phần tử.
- **Execution Flow:** 
  Điều hài hước nhất của class này: Nếu mảng đang có 10 phần tử. Bạn gọi `map.size()` ra số 10. Đi uống cốc nước. Gọi `map.size()` lần nữa tự nhiên nó thụt xuống còn 7, dù KHÔNG CÓ BẤT CỨ LUỒNG NÀO GỌI LỆNH `REMOVE`.
  Lý do: Trong lúc bạn đi uống nước, HĐH chạy GC dọn rác, nó quét bay 3 cái Key của bạn. Lệnh `size()` kích hoạt dọn xác và báo lại còn 7.

---

### 5.2. Hàm Sát Thủ Nội Bộ (Private Expunge)

#### 🔥 Deep Dive: `void expungeStaleEntries()` (Hàm Ẩn)
- **Signature:** `private void expungeStaleEntries()`
- **Purpose:** Kẻ Dọn Rác Thầm Lặng.
- **Execution Flow:** 
  Vòng lặp `poll()` móc từng Xác Chết ra từ `ReferenceQueue`.
  Đối chiếu Xác đó với mảng Băm. Kéo đứt sợi xích liên kết `next`. Quan trọng nhất: Gán `e.value = null` để cục Value siêu to khổng lồ bị GC thu hồi ngay sau đó.

---

## 6. Internal Mechanism Rules (Quy Tắc Sinh Tử Của Chuỗi)

**Hiểu lầm chết người nhất:** 
"Chỉ cần tôi nhét Object vào WeakHashMap là tự động nó bị xóa nếu không dùng."
**SỰ THẬT:** 
Key của bạn có một Sinh Mệnh (Strong Reference). 
Ví dụ:
`String k = new String("Tèo");`
`map.put(k, "Data");`
Bạn mong đợi nó biến mất? KHI VÀ CHỈ KHI Biến `k` ở hàm Main của bạn BỊ HỦY (Ví dụ `k = null` hoặc kết thúc Hàm). Chỉ khi nào Sợi Dây Trói Mạnh (Strong) bị cắt đứt, GC mới thấy cái Key này bơ vơ. Mặc dù WeakHashMap vẫn đang trói nó, nhưng đó là Dây Trói Yếu (Weak). GC khinh bỉ sợi dây Weak này, nhào vô chém rụng đầu cái Key ngay lập tức. Sau đó WeakHashMap khóc lóc gỡ cục Value quăng đi.

**LƯU Ý:** Đừng bao giờ dùng `String` nguyên thủy kiểu `String k = "Tèo"`. Chữ "Tèo" bị HĐH giam vĩnh viễn trong String Pool của Java. Nó không bao giờ bị dọn rác ➔ WeakHashMap mất hiệu lực hoàn toàn. Phải dùng từ khóa `new`.

---

## 7. Performance Analysis Rules

| Tiêu chí | WeakHashMap | HashMap | ConcurrentHashMap |
|----------|-------------|---------|-------------------|
| Memory Leak (Tràn RAM) | **Chống Chỉ Định Rò Rỉ** | Dễ Bị Sập RAM (Nếu quên Xóa) | Dễ Bị Sập RAM |
| Tốc độ Truy xuất | Khá Nhanh (O(1)) | **Rất Nhanh (O(1))** | Nhanh, Đa luồng |
| Hao tổn CPU | **Tốn CPU ẩn (expungeStaleEntries)**| Không Tốn | Tốn CAS |
| Thread Safe | Bọn này Đơn Luồng (Unsafe) | Unsafe | **An Toàn Tuyệt Đối** |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Ra đời cùng hệ sinh thái Reference (Soft, Weak, Phantom). Cứu rỗi hàng ngàn dự án bị Memory Leak thuở sơ khai.

---

## 9. Interview Questions

**1. [Deep] Trình bày cơ chế "Buông Tay" (Weak Reference) của WeakHashMap. Làm sao nó biết Key đã bị GC thu hồi để mà xóa Value?**
- **Mục đích của câu hỏi:** Trắc nghiệm Kiến Trúc Reference Queue.
- **Giải thích / Trả lời:** Khi bọc Key vào WeakReference, Map nối Key đó với một đường ống gọi là `ReferenceQueue`. Hệ thống Garbage Collector của JVM được lập trình sẵn một Đặc Quyền: Bất cứ khi nào nó tiêu diệt một Object thuộc dạng Weak/Soft Reference, nó sẽ Lẳng Lặng quăng cái "Xác" của đối tượng đó vào cái `ReferenceQueue` mà nó được đăng ký. Map chỉ việc kiểm tra cái Thùng Rác Queue đó thường xuyên (Bằng cách gọi `expungeStaleEntries()` trước mỗi thao tác get/put/size). Nếu thấy Xác nào nổi lên, nó tự động đi gỡ dây xích và tiêu hủy Value tương ứng để giải phóng RAM.

**2. [System Design] Có công ty dính 1 Bug Thảm Họa: Dùng WeakHashMap để Caching. Key là Tên User (`String user = "A";`). Khách hàng phàn nàn Server bị Treo Đơ và Tràn RAM. Mặc dù dùng đúng WeakHashMap. Tại sao Map không tự xóa Key rác?**
- **Mục đích của câu hỏi:** Lỗ hổng String Constant Pool.
- **Giải thích / Trả lời:** Đây là Bug kinh điển của Lập trình viên thiển cận. Chuỗi khai báo trực tiếp (Literal String) như `"A"` sẽ được Java ném vào một Vùng Nhớ Bất Tử gọi là `String Constant Pool`. Vùng nhớ này duy trì một Liên Kết Mạnh (Strong Reference) suốt vòng đời của Server. Vì Liên Kết Mạnh Không Thể Bị GC Giết Chết, Hạt nhân WeakReference hoàn toàn bị vô hiệu hóa. Chữ "A" kẹt lại vĩnh viễn. Để giải quyết: Yêu cầu tạo Object kiểu `new String("A")` hoặc bọc vào một Class `User(id, name)` riêng biệt để đưa nó ra Memory Heap thường.

**3. [Troubleshooting] Ứng dụng Server chạy 1 luồng Background (Thread) để dọn rác WeakHashMap. Tuy nhiên lâu lâu gọi `map.size()` vẫn thấy size Không Tụt, Mặc dù GC Đã Chạy Xong. Vì sao?**
- **Mục đích của câu hỏi:** Cơ chế Lười Biếng (Lazy Deletion).
- **Giải thích / Trả lời:** WeakHashMap **Không Hề** có Luồng Chạy Ngầm (Background Thread) tự động nào cả. Việc dọn rác của nó mang tính Lười Biếng (Lazy). Nó chỉ kích hoạt dọn rác khi và chỉ khi Có Một Luồng Nào Đó chọc vào nó (Bằng cách gọi `put`, `get`, `size`, `remove`). Nếu Hệ thống hoàn toàn Ngủ Im không ai gọi vào Map, thì dù GC đã xử bắn Key, cái Value Siêu Bự vẫn nằm phình ra chình ình trên RAM vĩnh viễn. 

**4. [Basic] Nếu tôi có Key bị GC Xóa, nhưng Value của tôi lại chứa một con trỏ chỉ ngược lại Cái Key Đó. Điều gì xảy ra?**
- **Mục đích của câu hỏi:** Bẫy Vòng Lặp Trói Tự Sát (Cyclic Reference).
- **Giải thích / Trả lời:** Thảm họa Tự Giam Cầm. Nếu Value Trỏ Ngược lại Key. Thì Key Sẽ Có 1 Dây Trói Mạnh (Strong Reference) đến từ Thằng Value. Dẫn đến GC lảng vảng tới, thấy Key vẫn có đứa Nắm Giữ ➔ GC không dám giết. Value cũng Nắm Giữ Key ➔ Vòng lặp vĩnh viễn. WeakHashMap vỡ trận. Đây là Lời Khuyên Ghi Bằng Máu Trong Docs của Oracle: Tuyệt đối cấm Value Trực Tiếp hoặc Gián Tiếp Nắm Đầu Key.

**5. [System Design] Điểm yếu của WeakHashMap khi chạy trong Môi trường Đa Luồng là gì?**
- **Mục đích của câu hỏi:** Concurrent Mutation.
- **Giải thích / Trả lời:** Nó Đơn Luồng (Giống HashMap). Nếu 1 Luồng gọi `put` (Rút rác ngầm), 1 Luồng gọi `get` (Cũng lôi rác ngầm ra dọn). 2 Luồng cùng lao vào chặt đứt Dây Xích Của Cùng 1 Cục Rác ➔ Hệ thống Crash văng `ConcurrentModificationException` hoặc đứt Liên kết Linked List làm vòng lặp chết Cứng Infinite Loop. Bắt buộc phải bọc bằng `Collections.synchronizedMap()`.

## 10. Exercises

- **Basic:** Tạo một Class `Image`. Nhét nó làm Key, Data 10MB làm Value vào WeakHashMap. Gán `image = null`. Chạy lệnh `System.gc()`. Thread.sleep(1 giây). In `map.size()` ra xem. Khẳng định số từ 1 tụt xuống 0 kỳ diệu. Thử lại với `HashMap` thường ➔ Vẫn ra 1.
- **Implementation:** Viết một Hệ Thống EventListener rò rỉ. Button `OnClick`. Người dùng mở Cửa sổ 1 triệu lần. Mỗi lần mở, add Listener vào. Khi đóng cửa sổ quên gỡ Listener. Xài WeakHashMap để lưu List Listener của Window. Đóng Window ➔ Cửa sổ bị GC ➔ Map tự gỡ Listener cứu hệ thống.
- **Design:** Viết một Class mô phỏng WeakReference. Override phương thức `finalize()` để Log ra màn hình lúc nó Bị HĐH chém đầu.

## 11. References & Cross References
- **See Also:** [71-HashMap.md](71-HashMap.md).
- **Prerequisites:** [56-Collection.md](56-Collection.md).
- **Official Documentation:** [WeakHashMap Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/WeakHashMap.html).
