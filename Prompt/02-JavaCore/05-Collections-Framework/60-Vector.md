```yaml
Difficulty: Medium
Prerequisites:
  - 57-List
  - 58-ArrayList
  - 200-Thread-Safety-Basics
Estimated Reading Time: 40 min
Estimated Practice Time: 30 min
Interview Frequency: Medium (Thường dùng để so sánh với ArrayList)
Production Importance: Low (Đã bị coi là Legacy, rất ít dùng)
Java Version:
  - Java 1.0 (Khai sinh)
  - Java 1.2 (Lắp thêm List interface)
```

# 60 - Danh Sách Đồng Bộ Cổ Đại (Vector) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
`java.util.Vector` là một trong những "hóa thạch sống" lâu đời nhất của ngôn ngữ Java (ra mắt từ phiên bản 1.0, trước cả khi Collections Framework ra đời).
Bản chất của Vector hoàn toàn **Y HỆT như `ArrayList`**: Nó là một mảng động (Dynamic Array) tự động dãn nở. Điểm khác biệt chí mạng duy nhất nằm ở: **Thread-Safety Tuyệt Đối bằng khóa `synchronized` ốp lên mọi hàm**. 
Kết thúc bài này, bạn sẽ hiểu vì sao khóa "Coarse-grained" lại trở thành nút thắt cổ chai giết chết hiệu năng của Vector, sự khác biệt giữa thuật toán nới mảng x2 của nó so với x1.5 của ArrayList, và tại sao nó lại mang lại "ảo giác an toàn" trong môi trường đa luồng.

## 2. Anatomy (Giải Phẫu Lớp)

**Chữ Ký (Signature):**
```java
public class Vector<E>
    extends AbstractList<E>
    implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```
Vector hoàn toàn tương thích ngược với thế giới hiện đại:
- Bổ sung interface `List` vào JDK 1.2 để hội nhập JCF.
- Có marker interface `RandomAccess` chứng tỏ nó dùng mảng phẳng liên tục, hỗ trợ nhảy cóc O(1) giống hệt `ArrayList`.

## 3. Core Concept (Khái Niệm Cốt Lõi: Khóa Thô Gọn)

Cấu trúc bên trong y hệt `ArrayList` nhưng thêm một biến `capacityIncrement`:

```java
protected Object[] elementData; // Mảng vật lý
protected int elementCount;     // Số phần tử thực tế (size)
protected int capacityIncrement;// Bước nhảy khi dãn nở mảng (Khác biệt so với ArrayList)
```

**Khái niệm "Coarse-grained Locking" (Khóa thô gọn):**
Hầu như MỌI hàm trong Vector đều bị dán từ khóa `synchronized`:
```java
public synchronized boolean add(E e) { ... }
public synchronized E get(int index) { ... }
```
Nghĩa là khi Thread A đang gọi hàm Đọc (`get`), Thread B không thể gọi hàm Ghi (`add`), và ngược lại. Khóa này khóa trên cấp độ Object (`this`). Nếu bạn có 100 luồng cùng vào đọc một danh sách, 99 luồng sẽ phải xếp hàng chờ luồng 1 đọc xong! Gây tắc nghẽn giao thông cực độ.

## 4. Key Methods (Nhóm Phương Thức Cốt Lõi)

Vì xuất thân từ Java 1.0, Vector chứa cả Hàm chuẩn (List API) lẫn Hàm Cổ Đại (Legacy API). Chức năng thì y hệt nhau, chỉ là cái tên khác nhau.

**Nhóm List API Hiện Đại:**
- `add(E)`: Thêm vào cuối mảng (Có `synchronized`).
- `get(index)`: Truy xuất ngẫu nhiên (Có `synchronized`).
- `remove(index)`: Xóa phần tử (Có `synchronized`).

**Nhóm Legacy API (Đồ Cổ):**
- `addElement(E)`: Đỉnh cao của sự rườm rà. Y hệt `add(E)` nhưng trả về `void`.
- `elementAt(index)`: Y hệt `get(index)`.
- `elements()`: Trả về kiểu `Enumeration` thay vì `Iterator`. 

## 5. Time & Space Complexity (Độ Phức Tạp)

Về mặt Toán học, Big-O của Vector y hệt ArrayList:
- **`get(index)`**: O(1).
- **`add(value)`**: O(1) Amortized (Thỉnh thoảng O(N) vì dãn mảng).
- **`add(index, val)` / `remove(index)`**: O(N).

👉 *Nhưng thực tế:* Vector chậm hơn ArrayList rất nhiều lần vì thời gian **CPU Overhead** dành cho việc cấp/nhả khóa lock `synchronized` mỗi khi gọi hàm.

## 6. Memory Impact (Tác Động Bộ Nhớ & Dãn Nở)

Điểm khác biệt thứ hai so với ArrayList là thuật toán dãn nở (Grow).
- **ArrayList:** Nở mảng gấp rưỡi (+50%).
- **Vector mặc định:** Nở mảng **GẤP ĐÔI (+100%)**. Nó tham lam RAM hơn rất nhiều.
- **Vector tùy chỉnh:** Bù lại, Vector cho phép bạn kiểm soát sức ăn của nó bằng biến `capacityIncrement`.

```java
// Tạo Vector sức chứa 10. Khi đầy, thay vì nở thành 20, nó chỉ nở thêm 3 (Thành 13).
Vector<String> v = new Vector<>(10, 3);
```
Tính năng này cứu rỗi RAM trên các thiết bị nhúng (Embedded/IoT) thời thập niên 90.

## 7. Thread Safety (Ảo Giác An Toàn Đa Luồng)

Khác với ArrayList, TỪNG PHƯƠNG THỨC ĐƠN LẺ của Vector là Thread-safe 100%. Không bao giờ có hiện tượng 2 thread cùng ghi đè lên chung 1 ô nhớ.
**NHƯNG**, sự an toàn này tạo ra một "Ảo Giác" chết người khi bạn GỘP nhiều hàm:

*Lỗi logic kinh điển:*
```java
// Thread 1 đang thực thi:
if (vector.size() > 0) { 
    // Ngay lúc này, khóa Lock được NHẢ RA. 
    // Thread 2 bất ngờ nhảy vào gọi vector.clear() !
    
    // Thread 1 chạy tiếp, lấy lại khóa Lock và gọi lệnh:
    System.out.println(vector.get(0)); // 💥 CRASH: ArrayIndexOutOfBoundsException!
}
```
Thread-safe của Vector chỉ bảo vệ một thao tác Đơn (như 1 cú chém). Chứ không bảo vệ một Chuỗi Hành Động (Compound Actions). Bạn vẫn BẮT BUỘC phải bọc khối đồng bộ hóa `synchronized (vector) { ... }` bên ngoài cụm code if-else kia! Vậy nếu đã phải tự bọc khóa tay, tại sao không dùng `ArrayList` cho nhẹ? Đó là lý do Vector đi vào dĩ vãng.

## 8. Execution Flow (Luồng Xử Lý Khóa)

Dòng chảy thực thi khi gọi `vector.add("A")`:
1. Thread xin cấp khóa Intrinsic Lock trên đối tượng `Vector` hiện tại (`this`).
2. Nếu khóa đang bị Thread khác giữ, Thread này bị đẩy vào trạng thái `BLOCKED`.
3. Khi có khóa, chui vào hàm. Kiểm tra `elementCount + 1 > elementData.length`.
4. Nếu đầy, gọi hàm `grow()`. Tạo mảng nhân đôi. Copy dữ liệu bằng `System.arraycopy`.
5. Gán `elementData[elementCount++] = "A"`.
6. Trả về kết quả và NHẢ KHÓA để Thread khác được dùng.

## 9. Source Code Analysis (Khác biệt Enumeration và Iterator)

Hàm cổ đại `elements()` trả về một `Enumeration` thay vì `Iterator`. Nó khác gì nhau?

```java
// JDK 1.0 Enumeration
Enumeration<E> e = v.elements();
while(e.hasMoreElements()) { 
    System.out.println(e.nextElement()); 
}
```
Khác biệt: 
- Dài dòng (Tên hàm siêu dài).
- **KHÔNG CÓ hàm remove():** Bạn không thể xóa phần tử khi đang lặp (Rất tù túng).
- **KHÔNG CÓ Fail-Fast:** `Enumeration` không theo dõi biến `modCount`. Nếu có Thread khác lén xóa mảng lúc đang lặp, Enumeration sẽ không văng `ConcurrentModificationException`, mà cứ ngây ngô chạy tiếp rồi văng lỗi Null/Out of bounds rác.

## 10. Code Example (Làm thế nào để thay thế Vector)

Từ JDK 1.5 trở đi, tuyệt đối không dùng Vector trong code mới.

```java
import java.util.*;
import java.util.concurrent.*;

public class VectorAlternative {
    public static void main(String[] args) {
        // CÁCH 1: Nếu ít khi sửa, đọc là chủ yếu -> Dùng JUC (Tuyệt Đỉnh)
        // Dùng cơ chế Lock-Free siêu tốc khi Đọc.
        List<String> list1 = new CopyOnWriteArrayList<>();
        
        // CÁCH 2: Nếu Thêm/Xóa/Đọc lẫn lộn -> Bọc ArrayList lại
        // Hàm này bọc ArrayList thành 1 object y hệt Vector nhưng chuẩn thiết kế mới.
        List<String> list2 = Collections.synchronizedList(new ArrayList<>());
    }
}
```

## 11. Interview Questions

**1. [Cơ Bản] Nêu điểm giống và khác biệt mấu chốt giữa `Vector` và `ArrayList`?**
- **Mục đích:** So sánh kinh điển nhất trong các kỳ phỏng vấn Java.
- **Giải thích / Trả lời:** 
  - **Giống:** Đều quản lý mảng động `Object[]`, hỗ trợ RandomAccess O(1).
  - **Khác:** `Vector` là Thread-safe (mọi hàm đều bị bọc `synchronized`), hiệu năng rất chậm. Khi dãn mảng nó nới thêm 100% (nhân đôi). `ArrayList` KHÔNG Thread-safe, hiệu năng chớp mắt. Khi dãn mảng nó nới thêm 50% (nhân rưỡi).

**2. [Sâu Hơn] Nếu Vector nhân đôi mảng thì lãng phí quá, làm sao khắc phục?**
- **Mục đích:** Kiểm tra hiểu biết hàm khởi tạo.
- **Giải thích / Trả lời:** Gọi Constructor có tham số `capacityIncrement`: `new Vector(10, 5)`. Mỗi khi đầy nó chỉ cộng thêm chính xác 5 ô nhớ, giúp quản trị RAM ở mức cực đoan nhất.

**3. [Thực Chiến] Tại sao nói dùng Vector trong đa luồng vẫn có thể gây lỗi chương trình?**
- **Mục đích:** Hiểu về lỗi Compound Actions (Hành động tổ hợp).
- **Giải thích / Trả lời:** Khóa của Vector nằm ở từng function. Nếu ta kết hợp 2 function (ví dụ lấy `size()` rồi `get()`), giữa 2 thao tác đó luồng khác có thể lọt vào sửa dữ liệu, làm kết quả bị sai lệch (Lỗi Check-then-Act). Vẫn phải tự dùng khối `synchronized` bọc ngoài, khiến ưu điểm của Vector trở nên vô dụng.

**4. [Kiến Trúc] Sự khác nhau giữa `Enumeration` và `Iterator`?**
- **Mục đích:** Đánh giá độ sâu về lịch sử Java.
- **Giải thích / Trả lời:** `Enumeration` là bộ duyệt cổ đại (JDK 1.0), chỉ cho đọc tiến lên, KHÔNG hỗ trợ hàm xóa `remove()`, và KHÔNG có cơ chế Fail-fast bảo vệ dữ liệu. `Iterator` là chuẩn hiện đại (JDK 1.2), có hỗ trợ xóa trong lúc lặp một cách an toàn và có Fail-fast quăng bom CME bảo vệ dữ liệu.

**5. [Khái Niệm] Thay thế Vector bằng `CopyOnWriteArrayList` có phải luôn luôn tốt không?**
- **Mục đích:** Tư duy hệ thống Trade-off.
- **Giải thích / Trả lời:** Không! `CopyOnWriteArrayList` chỉ tốt khi tải cực nặng về phía Đọc (Read-Heavy). Nếu hệ thống gọi hàm Ghi (`add`, `remove`) liên tục, nó sẽ copy lại nguyên cả mảng liên tục, sinh rác O(N) và gây ngập lụt Heap khổng lồ. Lúc đó, dùng `Collections.synchronizedList()` hoặc `ConcurrentLinkedQueue` sẽ tốt hơn.

## 12. Exercises

- **Basic:** Tạo một Vector. Gắn thêm biến `capacityIncrement = 2`. Gọi vòng lặp thêm 5 phần tử. In ra hàm `.capacity()` để thấy nó không nhân đôi mà tăng theo tuyến tính.
- **Refactoring:** Chuyển bộ code dùng `Vector` của một dự án cũ sang `Collections.synchronizedList(new ArrayList<>())`. 
- **Debug:** Viết 2 Thread. Thread 1 chạy vòng lặp lùi từ `size-1` về 0 gọi `vector.get(i)`. Thread 2 chạy vòng lặp gọi `vector.clear()`. Bỏ qua khối khóa bên ngoài để xem lỗi `ArrayIndexOutOfBoundsException` bay vào mặt. Khắc phục bằng cách tự lấy lock `synchronized (vector)`.

## 13. References & Cross References
- **See Also:** [58-ArrayList.md](58-ArrayList.md), [192-CopyOnWriteArrayList.md](../10-Concurrency-Multithreading/192-CopyOnWriteArrayList.md).
- **Prerequisites:** [57-List.md](57-List.md).
- **Official Documentation:** [Vector (Oracle Documentation)](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html).
