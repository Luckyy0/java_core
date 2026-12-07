```yaml
Difficulty: Advanced
Prerequisites:
  - ConcurrentSkipListMap
  - TreeSet
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Low
Production Importance: Medium (Lọc trùng đa luồng có sort)
Java Version:
  - 1.6
```

# 77 - Tập Hợp Băm Nhảy (ConcurrentSkipListSet) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.concurrent.ConcurrentSkipListSet` là một tập hợp Toán Học sinh ra với tham vọng ôm trọn 3 tính năng mạnh nhất của Java:
1. Lọc trùng lặp phần tử (Tính chất của **Set**).
2. Tự động sắp xếp phần tử (Tính chất của **TreeSet**).
3. Hỗ trợ Đa luồng siêu tốc không dùng Khóa Lock (Tính chất của **Concurrent**).

**Động lực thiết kế:** Giống hệt mối quan hệ ký sinh kinh điển giữa `HashSet` và `HashMap`. `ConcurrentSkipListSet` được thiết kế cực kỳ lười biếng. Nó không tự code ra thuật toán Hashing nào cả, nó chỉ là lớp Vỏ Bọc (Wrapper) bọc lại sự vĩ đại của `ConcurrentSkipListMap`.

## 2. Inheritance Hierarchy & Interfaces

```java
public class ConcurrentSkipListSet<E> extends AbstractSet<E>
    implements NavigableSet<E>, Cloneable, java.io.Serializable
```
Nó implement `NavigableSet`. Nghĩa là nó có mọi quyền năng chọc ngoáy định vị lân cận y hệt `TreeSet`. 

## 3. Internal Data Structure & Memory Analysis

```java
// Một biến duy nhất! Ký sinh thẳng vào Map.
private final ConcurrentNavigableMap<E,Object> m;
```
**Memory Layout:**
Giống `HashSet`. Giá trị bạn nhét vào Set sẽ bị nhét vào cột **KEY** của cái Map lõi. Cột **VALUE** của cái Map sẽ được nhét bằng một viên bi Dummy kiểu `Boolean.TRUE` để phủ đầy mảng.
👉 Tiêu thụ RAM siêu lớn (Do mạng lưới Skip List nhiều tầng). Tránh dùng trên điện thoại (Android) nếu không thực sự cần đa luồng.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Sắp xếp Mặc định
- **`new ConcurrentSkipListSet<>()`**
  - *Java Code Example:* `Set<String> safeSet = new ConcurrentSkipListSet<>();`
  - Ngầm tiêm `new ConcurrentSkipListMap<>()` vào lõi m.

### 4.2. Khởi tạo Custom Comparator (Sắp xếp Lật ngược)
- **`new ConcurrentSkipListSet<>(Comparator<? super E> comparator)`**
  - Khởi tạo mảng có luồng sắp xếp tự chỉnh. Thường dùng lật lọng A-Z thành Z-A.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ khuôn mẫu Deep Dive. Dù các hàm giống TreeSet, nhưng Execution Flow của nó là CAS Atomic.

### 5.1. Nhóm Hàm Cơ Bản (CRUD Không Khóa)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn dữ liệu độc nhất vào Set. Tự đẩy về đúng vị trí đã được Sort.
- **Parameters:** `e` (Phần tử, CẤM null).
- **Return Value:** `true` nếu mảng chèn thành công. `false` nếu Đã Có Trùng.
- **Exceptions:** `NullPointerException`. `ClassCastException` (nếu quên Comparable).
- **Time Complexity:** **O(log N)**.
- **Space Complexity:** O(1) nhưng tốn nhiều Node.
- **Memory Impact:** Tăng size, đẻ Node ở nhiều Tầng Skip List ngẫu nhiên.
- **Thread Safety:** CÓ. Lock-free Atomic bằng CAS.
- **Execution Flow:** 
  Gọi `m.putIfAbsent(e, Boolean.TRUE)`. 
  Lưu ý nó dùng **`putIfAbsent`** chứ không phải `put` thường. Tránh việc đè dữ liệu vô ích tốn chu kỳ CPU nếu luồng khác đã nhét thằng đó vô rồi. Nếu hàm nhả ra `null`, tức là chưa ai nhét ➔ Lệnh `add` nhả `true`.
- **Java Code Example:**
  ```java
  Set<Integer> css = new ConcurrentSkipListSet<>();
  css.add(99); css.add(1); // Mảng tự xếp thành 1, 99
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Truy tìm và Hủy diệt phần tử.
- **Time Complexity:** **O(log N)**.
- **Execution Flow:** Gọi `m.remove(o, Boolean.TRUE)`. Hàm remove 2 tham số này của Map là một hàm Atomic. Chỉ khi Key và Value khớp hoàn toàn nó mới gạch bỏ cờ (Mark as deleted). Đảm bảo tính nhất quán cao nhất.

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Quét tìm xem có tồn tại không.
- **Time Complexity:** **O(log N)**.
- **Execution Flow:** Gọi `m.containsKey(o)`. Rất nhanh nhờ lặn từ Tầng Cao của Skip List xuống.

---

### 5.2. Nhóm Hàm Navigable (Kẹp Tọa Độ)

Đây là điểm ăn tiền.

#### 🔥 Deep Dive: `E lower(E e)` và `E higher(E e)`
- **Signature:** `public E lower(E e)` / `public E higher(E e)`
- **Purpose:** Tìm thằng Lớn Nhất Nhỏ Hơn nó (lower) và Thằng Nhỏ Nhất Lớn Hơn nó (higher).
- **Exceptions:** Trả về null nếu không có.
- **Time Complexity:** **O(log N)**.

#### 🔥 Deep Dive: `E pollFirst()` và `E pollLast()`
- **Signature:** `public E pollFirst()` / `public E pollLast()`
- **Purpose:** Bốc Rút thằng Nhỏ Nhất và Lớn Nhất văng ra khỏi Set. (Thường dùng cho Lập lịch Task).
- **Time Complexity:** O(log N).

---

## 6. Internal Mechanism Rules (Sự Hiểu Lầm Về Size Đa Luồng)

Khác với `TreeSet`, khi bạn gọi hàm `size()` trên Set này, nó vô cùng Tệ Hại. 
Cấu trúc Lock-free SkipList bị trượt dốc (Slippery). Trong lúc vòng lặp của hàm `size()` cặm cụi đếm từ đầu đến cuối Tầng Đáy, các luồng khác vẫn cứ `add` và `remove` liên tục.
Kết quả `size()` nhả ra có thể bị Sai Số nghiêm trọng so với thực tế ở nano giây đó.
Chỉ dùng `size()` để gỡ lỗi (debug). Trong code Production, nếu muốn kiểm tra rỗng, HÃY DÙNG `isEmpty()` (Nhanh O(1) nhờ check con trỏ Head). Tuyệt đối không dùng `size() == 0`.

---

## 7. Performance Analysis Rules

| Tiêu chí | ConcurrentSkipListSet | TreeSet (Bọc Synchronized) | CopyOnWriteArraySet |
|----------|-----------------------|----------------------------|---------------------|
| Thêm/Xóa | **O(log N)** (Không khóa)| Chậm chạp do Khóa Toàn cục | O(N) Cực Kì Chậm (Copy toàn mảng)|
| Sắp xếp | **Có** | Có | Không |
| Iteration | Nhanh, Không văng lỗi | Phải khóa tay kẻo văng lỗi | Nhanh nhất vô địch |
| Khớp Cực Trị| Tốt nhất | Tốt nhưng bị khóa | Phế vật |

---

## 8. Version Evolution Rules
- **JDK 1.6:** Ra đời cùng đợt với SkipListMap. Hoàn thiện bộ sinh thái Concurrent Collection.
- **JDK 21:** Implement Interface `SequencedSet`, bổ sung `getFirst()` và `getLast()` hợp quy chuẩn API hiện đại.

---

## 9. Interview Questions

**1. [Deep] Bản chất của ConcurrentSkipListSet là gì? Tại sao nó không văng `ConcurrentModificationException` khi Iterator?**
- **Mục đích của câu hỏi:** Nguyên lý Fail-Safe Iterator.
- **Giải thích / Trả lời:** Bản chất là vỏ bọc của ConcurrentSkipListMap. Mảng này được thiết kế theo tư duy Lock-Free. Iterator của nó gọi là `Weakly Consistent Iterator` (Trạng thái yếu). Nó không đóng băng cấu trúc dữ liệu lúc lặp. Lúc Vòng lặp đang chạy tới Node 5, luồng khác xóa mất Node 10, Vòng lặp vẫn an nhiên đi tiếp mà không văng lỗi CME như HashSet thông thường.
- **Sai lầm hay gặp (Điểm trừ):** Nói rằng nó copy ra mảng mới để lặp giống CopyOnWrite. (Không phải).

**2. [System Design] Có nên dùng Set này thay cho HashSet để tránh lỗi đa luồng không?**
- **Mục đích của câu hỏi:** Chi phí Đa luồng (Trade-off).
- **Giải thích / Trả lời:** TUYỆT ĐỐI KHÔNG. Nếu bạn chỉ cần "Lọc Trùng Lặp + Đa Luồng", Hãy dùng: `Set<String> s = ConcurrentHashMap.newKeySet()`. Tốc độ của nó là O(1) kinh hoàng. Chỉ sử dụng `ConcurrentSkipListSet` NẾU VÀ CHỈ NẾU Khách hàng Gí Dao Vào Cổ Bắt Buộc Dữ Liệu Phải ĐƯỢC SẮP XẾP TĂNG DẦN liên tục. Đổi lại, bạn phải gánh chịu tốc độ O(log N) và bộ nhớ RAM hao tốn khổng lồ của SkipList.

**3. [Basic] Hàm `add()` của Set này ném Exception gì nếu tôi ném dữ liệu Null vào?**
- **Mục đích của câu hỏi:** Sentinel Concept.
- **Giải thích / Trả lời:** NPE (NullPointerException). Cấu trúc Concurrent Cấm Null. (Để chống lại sự mập mờ trong cơ chế dò tìm bằng CAS).

**4. [Troubleshooting] 2 Object cùng tuổi (20). `compareTo` trả về `0`. Tôi ném cả 2 vào ConcurrentSkipListSet. Map có lưu cả 2 không?**
- **Mục đích của câu hỏi:** Hợp đồng CompareTo.
- **Giải thích / Trả lời:** KHÔNG. Set này sử dụng hàm `compareTo` (Chứ không dùng `equals`) để phát hiện Trùng Lặp. Nếu bằng `0`, thằng thứ 2 sẽ bị hất văng (Từ chối `add`). Nhớ kĩ: TreeSet và con cháu của nó phân biệt vạn vật thông qua `compareTo`.

**5. [Basic] Hàm `floor(e)` làm nhiệm vụ gì? Khác gì `lower(e)`?**
- **Mục đích của câu hỏi:** Navigable API.
- **Giải thích / Trả lời:** `lower` là Dấu `<` (Nhỏ hơn sát vách). `floor` là Dấu `<=` (Nhỏ hơn hoặc Bằng sát vách). Giả sử trong mảng có số 5. `lower(5)` trả về 4. `floor(5)` trả về số 5 luôn.

## 10. Exercises

- **Basic:** Tạo `ConcurrentSkipListSet`. Tạo vòng lặp nhét các số ngẫu nhiên từ 1 đến 100 vào đó qua 5 Thread. Sau đó gọi `pollLast()` liên tục. Xác nhận in ra 100, 99, 98... xếp hạng hoàn hảo.
- **Implementation:** Viết Bảng Xếp Hạng Game. Cứ 1 giây lại In ra Top 3 người chơi Giỏi Nhất (Dùng vòng lặp và `pollLast`). Yêu cầu Hệ thống không bị treo khi hàng vạn người đang update điểm.
- **Refactoring:** Chuyển từ `Collections.synchronizedSet(new TreeSet<>())` sang `ConcurrentSkipListSet`.

## 11. References & Cross References
- **See Also:** [76-ConcurrentSkipListMap.md](76-ConcurrentSkipListMap.md), [69-TreeSet.md](69-TreeSet.md).
- **Prerequisites:** [66-Set.md](66-Set.md).
- **Official Documentation:** [ConcurrentSkipListSet Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentSkipListSet.html).
