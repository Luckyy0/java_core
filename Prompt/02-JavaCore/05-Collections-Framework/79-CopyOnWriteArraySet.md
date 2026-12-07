```yaml
Difficulty: Advanced
Prerequisites:
  - CopyOnWriteArrayList
  - Set Interface
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Low
Production Importance: Medium (Dành cho Quản lý User Session, Listeners độc nhất)
Java Version:
  - 1.5
```

# 79 - Tập Hợp Nhân Bản Khởi Ghi (CopyOnWriteArraySet) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
`java.util.concurrent.CopyOnWriteArraySet` là anh em ruột với `CopyOnWriteArrayList`.
**Động lực thiết kế:** Nếu bạn muốn một Danh sách Đa luồng (Thread-safe) chuyên phục vụ ĐỌC MÀ KHÔNG BỊ CHẶN KHÓA (Read-mostly) ➔ Dùng `CopyOnWriteArrayList`.
Nhưng nếu bạn muốn Danh sách đó **CẤM TRÙNG LẶP (No Duplicates)** thì sao? ArrayList không có năng lực cản phá dữ liệu trùng.
Do đó, JDK tung ra lớp áo giáp `CopyOnWriteArraySet`. Nó mang bản chất của Tập hợp Toán Học (Set), nhưng lại vay mượn 100% công nghệ tàn bạo "Đánh tráo linh hồn" (Bản sao khi Ghi) của mảng phẳng.

## 2. Inheritance Hierarchy & Interfaces

```java
public class CopyOnWriteArraySet<E> extends AbstractSet<E>
    implements java.io.Serializable
```
Mặc dù là `Set`, nó không thèm kế thừa `HashSet` hay dùng thuật toán Hashing. Nó tự bứt phá đi một con đường riêng vô cùng cực đoan.

## 3. Internal Data Structure & Memory Analysis

```java
// Lõi vật lý là... một cái List! Bất ngờ chưa?
private final CopyOnWriteArrayList<E> al;
```

**Memory Layout:**
Bạn mong đợi một cấu trúc Băm như `HashSet`? Sai hoàn toàn. `CopyOnWriteArraySet` lừa dối người dùng. Nó nhét một cái **Mảng Phẳng `CopyOnWriteArrayList`** vào bụng nó.
Do đó, nó không có Hashing, không có Bucket Giỏ, Không có Cây. Nó là một mảng MỘT CHIỀU đúng nghĩa.
👉 Hệ quả kinh hoàng: Việc tra cứu đụng độ trùng lặp không còn là O(1). Nó trở thành **O(N)** rùa bò vì phải chạy bộ bằng vòng lặp For duyệt mảng.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Rỗng Mặc Định
- **`new CopyOnWriteArraySet<>()`**
  - *Java Code Example:* `Set<String> uniqueEmails = new CopyOnWriteArraySet<>();`
  - Đẻ ra một lõi `CopyOnWriteArrayList` trống không (length = 0).

### 4.2. Khởi tạo Nhúng Mảng Lọc Trùng
- **`new CopyOnWriteArraySet<>(Collection<? extends E> c)`**
  - Hút toàn bộ mảng cũ, tốn thời gian lọc đi những đứa lặp lại, và nhét thành mảng Snapshot vòng kín.

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối không rút gọn. Vì không dùng Băm Hash, API của class này hoạt động theo cách tốn kém nhất trong lịch sử Set.

### 5.1. Nhóm Hàm Cơ Bản (Lọc Trùng Tuyến Tính)

#### 🔥 Deep Dive: `boolean add(E e)`
- **Signature:** `public boolean add(E e)`
- **Purpose:** Chèn dữ liệu VÀ KIỂM TRA TRÙNG LẶP.
- **Parameters:** `e` (Cho phép null).
- **Return Value:** `true` nếu mảng chèn thành công. `false` nếu Đã Có Trùng.
- **Exceptions:** Không.
- **Time Complexity:** **O(N)**. CHẬM KHỦNG KHIẾP.
- **Space Complexity:** O(N) (Luôn phải vứt mảng cũ đẻ mảng mới).
- **Memory Impact:** Sinh mảng Clone, dọn GC.
- **Thread Safety:** CÓ. Bọc bằng `ReentrantLock` bên trong ArrayList lõi.
- **Execution Flow:** 
  Gọi thẳng xuống hàm API hiếm gặp của ArrayList: `al.addIfAbsent(e)`.
  1. `lock()`.
  2. Rút mảng Cũ (Snapshot) ra.
  3. Cày bừa vòng lặp **`indexOf(e)`** quét qua Toàn Bộ Mảng Cũ (Từ đầu đến cuối).
  4. Nếu tìm thấy giống nhau (`equals`) ➔ Nhả `false`, không ghi đè, `unlock()`.
  5. Nếu quét hết mảng mà Không Có ➔ Kích hoạt cỗ máy Clone, copy N phần tử sang Mảng Mới, nhét Thằng Mới vào đuôi, Đánh tráo Mảng, `unlock()`.
- **Source Code Analysis:** Đây là cái giá cực đắt của việc vứt bỏ `hashCode()`. Nó phải dò bằng tay tốn thời gian O(N). Kết hợp thêm thời gian Copy mảng O(N). Khi Map đạt 1 Triệu dữ liệu, một thao tác Add có thể kéo hệ thống rớt mạng.
- **Java Code Example:**
  ```java
  Set<Integer> cowSet = new CopyOnWriteArraySet<>();
  cowSet.add(10); // Cứ add 1 cái là Copy nguyên mảng 1 lần.
  ```

#### 🔥 Deep Dive: `boolean remove(Object o)`
- **Signature:** `public boolean remove(Object o)`
- **Purpose:** Xóa phần tử (O(N) quét tìm + O(N) cắt dán mảng).
- **Time Complexity:** **O(N)**.
- **Execution Flow:** Đẩy lệnh sang `al.remove(o)`. Lock ➔ Dò vị trí ➔ Cắt đôi mảng ghép lại bỏ lỗ thủng ➔ Tráo.

#### 🔥 Deep Dive: `boolean contains(Object o)`
- **Signature:** `public boolean contains(Object o)`
- **Purpose:** Tra cứu tốc độ chậm.
- **Time Complexity:** **O(N)**. Rất tệ cho một cấu trúc Set (Đáng lẽ phải là O(1)).
- **Execution Flow:** Lấy mảng Snapshot hiện tại ra (Không cần Khóa). Quét vòng lặp For `equals()` từ 0 đến Size. Thấy thì báo true.

---

### 5.2. Nhóm Hàm Duyệt Mảng (Iterator Bất Tử)

#### 🔥 Deep Dive: `Iterator<E> iterator()`
- **Signature:** `public Iterator<E> iterator()`
- **Purpose:** Quét sạch mảng, VÀ HỨA RẰNG KHÔNG BAO GIỜ VĂNG LỖI CONCURRENT.
- **Return Value:** Hàm lặp Snapshot (Chụp ảnh mảng Cũ).
- **Exceptions:** Tránh tuyệt đối `ConcurrentModificationException`. Cấm tiệt gọi `iterator.remove()`.
- **Time Complexity:** O(N).
- **Execution Flow:** 
  Cầm Luôn cái Tham Chiếu (Pointer) của Mảng CŨ. Luồng đọc hoàn toàn không bị ảnh hưởng bởi luồng Ghi. (Do mảng Mới đã được Tráo).

---

## 6. Internal Mechanism Rules (Sự Thất Bại của Khái Niệm Hashing)

Rất nhiều Junior lầm tưởng `CopyOnWriteArraySet` có tốc độ của `HashSet`. Lỗi này gây hậu quả thảm khốc.
Vì không có `HashMap` ở dưới, Object của bạn không hề được băm `hashCode()`. Hệ thống dồn toàn lực vào ép kiểu Gọi Vòng Lặp For + `equals()`.
Do đó, Set này chỉ Khuyên Dùng đối với Mảng Vô Cùng Nhỏ (List vài phần tử, dưới 100). Đừng mang nó đi chứa ID Hóa Đơn Database, máy chủ sẽ bốc cháy.

---

## 7. Performance Analysis Rules

| Tiêu chí | CopyOnWriteArraySet | ConcurrentSkipListSet | Collections.synchronizedSet |
|----------|---------------------|-----------------------|-----------------------------|
| Ghi (add/remove)| **O(N) Siêu Chậm + Bão GC**| O(log N) Tốt, Khá Nhanh | O(1) nhưng Khóa Chặn Mọi Luồng|
| Đọc Lặp (Iterator)| **O(1) Siêu Đỉnh Không Khóa**| Tốt | O(1) Bị Khóa Đọc Chặn |
| Chứa Trùng | **Bắt quét cả mảng (Dò tay)**| Tự động băm (Cây) | Tự động băm (HashMap) |

---

## 8. Version Evolution Rules
- **JDK 1.5:** Đồng sáng lập với `CopyOnWriteArrayList`.
- **JDK 1.8:** Nhận bộ API Lambda mới `removeIf`. Đáng chú ý, nếu dùng `removeIf`, mảng nó thông minh Giam Lại Khóa 1 Lần, chạy Lambda duyệt rác xong, xóa một nhát sạch bách, Copy 1 Lần Nhất. Giảm tải Copy lắt nhắt.

---

## 9. Interview Questions

**1. [Deep] Cấu trúc vật lý của `CopyOnWriteArraySet` khác biệt với `HashSet` như thế nào?**
- **Mục đích của câu hỏi:** Trắc nghiệm Kiến trúc Hệ Thống.
- **Giải thích / Trả lời:** `HashSet` là lớp vỏ bọc cho `HashMap` (Cấu trúc Mảng giỏ Băm kết hợp Danh sách liên kết/Cây). Tốc độ O(1). Còn `CopyOnWriteArraySet` là lớp vỏ bọc cho MỘT CHIẾC MẢNG PHẲNG `CopyOnWriteArrayList` (Object[]). Nó mất hoàn toàn khái niệm Hashing. Tốc độ kiểm tra và chèn là O(N) do phải cày vòng lặp bằng tay.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng nó bọc 1 cái Map bí mật nào đó.

**2. [System Design] Bạn có một danh sách 5 IP bị Backlist. Hệ thống có 1 triệu Request/giây ùa vào kiểm tra xem "IP này có bị Block không". IP Block rất hiếm khi được thay đổi. Nên xài Class Set nào?**
- **Mục đích của câu hỏi:** Chọn vũ khí Concurrency 99% Read.
- **Giải thích / Trả lời:** Hoàn hảo nhất là `CopyOnWriteArraySet`. Tuyệt đối không dùng `Collections.synchronizedSet` vì 1 triệu Request sẽ bị nghẽn (Block) chờ ổ khóa. Tuyệt đối không dùng `ConcurrentSkipListSet` vì rất hao tốn RAM cấu trúc và O(log N). Ở đây 99% là lệnh Đọc (Kiểm tra IP), và size Set cực nhỏ (Có 5 cái IP). Tốc độ Quét Mảng phẳng 5 phần tử nhanh hơn ánh sáng nhờ CPU Cache Hit, hoàn toàn Lock-free không cản trở luồng nào.

**3. [Troubleshooting] Có ném giá trị `null` vào `CopyOnWriteArraySet` được không?**
- **Mục đích của câu hỏi:** Edge case đa luồng.
- **Giải thích / Trả lời:** CÓ. Hoàn toàn được (Khác biệt với đa số các class Concurrency khác hay bị cấm). Vì cấu trúc vật lý của nó là mảng `Object[]` bình thường của ArrayList, nó chấp nhận mảng đó chứa 1 giá trị rác null mà không làm hỏng thuật toán. Nhưng lưu ý chỉ được chứa 1 null (Vì Set bắt buộc Độc Nhất).

**4. [Basic] Hàm `addIfAbsent` (Nhét nếu chưa có) đóng vai trò gì trong sự tồn tại của class này?**
- **Mục đích của câu hỏi:** Cấu trúc Delegate.
- **Giải thích / Trả lời:** Nó là Trái Tim. Mảng Array List phẳng sinh ra vốn nhận mọi sự trùng lặp. Interface Set dùng Đa Hình ép lệnh `add` của List bẻ lái sang lệnh `addIfAbsent`. Lệnh này càn quét 1 vòng List xem có Trùng mặt không rồi mới cho qua ải Copy Mảng.

**5. [System Design] Có nên duyệt `Iterator` xong thấy thằng nào đáng ghét thì gọi `iterator.remove()` không?**
- **Mục đích của câu hỏi:** Constraint Iterator Snapshot.
- **Giải thích / Trả lời:** Không thể. Bị văng Exception Cấm Chơi. Vì bạn đang lướt trên Mảng Chụp Ảnh Cũ kỹ đã bị Máy chủ từ bỏ. Xóa rác trên Hố Rác không có ý nghĩa gì với Dữ Liệu Thực Tế. Phải dùng hàm remove của List Gốc.

## 10. Exercises

- **Basic:** Tạo `CopyOnWriteArraySet`. Khởi động 2 Thread cùng add phần tử 1, 2, 3 và 1 Thread duyệt `foreach` lặp vô tận. Nhìn log console in ra không bao giờ vỡ lỗi, và kết quả Set luôn Độc Nhất.
- **Implementation:** Xây dựng Class `SubscriberManager`. Quản lý Tập Hợp Nhạc Chuông Báo Thức của Khách hàng. Khách Hàng đăng ký nghe chuông (Add Listener). Hệ Thống gọi vòng lặp (Notify) liên tục. Sử dụng `CopyOnWriteArraySet` để hệ thống chuông không bị Lag/Delay ngay cả khi Khách Hàng đang đăng ký mới.
- **Design:** Viết thuật toán Phản biện Hashing. Cho 1 Class `Person(ID)`. Không Override `hashCode`. Add 2 người cùng ID 10 vào `HashSet` ➔ Trùng. Thử Add lại vào `CopyOnWriteArraySet` ➔ KHÔNG TRÙNG. (Lý do vì Set này KHÔNG XÀI HashCode. Hàm `equals` mặc định của Java đủ sức gạt bỏ trùng lặp nếu nó quét tay vòng lặp For).

## 11. References & Cross References
- **See Also:** [78-CopyOnWriteArrayList.md](78-CopyOnWriteArrayList.md), [66-Set.md](66-Set.md).
- **Prerequisites:** [55-ArrayList.md](58-ArrayList.md), [48-Equals-HashCode.md](../03-OOP/45-Equals-HashCode.md).
- **Official Documentation:** [CopyOnWriteArraySet Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArraySet.html).
