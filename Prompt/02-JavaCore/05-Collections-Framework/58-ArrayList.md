```yaml
Difficulty: Advanced
Prerequisites:
  - 57-List
  - 18-Arrays
Estimated Reading Time: 45 min
Estimated Practice Time: 45 min
Interview Frequency: Extreme (Câu hỏi kinh điển nhất lịch sử Java)
Production Importance: Extreme (Cấu trúc dữ liệu số 1 của Java)
Java Version:
  - Java 1.2 (Ra mắt ArrayList)
  - Java 9 (Thêm List.of)
```

# 58 - Mảng Động (ArrayList) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
`ArrayList` là "Vị Vua Không Ngai" của Java Collections Framework. Trong 90% thời gian code Java, khi bạn cần lưu trữ danh sách, bạn sẽ dùng nó. Nó giải quyết triệt để khuyết điểm chí mạng của Mảng tĩnh (Raw Array): **Không thể thay đổi kích thước sau khi khởi tạo**.
Động lực thiết kế của nó là tạo ra một cấu trúc có khả năng **Tự động dãn nở (Dynamic Resizing)**, nhưng vẫn giữ nguyên quyền năng Tối thượng của mảng tĩnh: **Truy xuất ngẫu nhiên siêu tốc O(1)** và **Tối ưu hóa CPU Cache**.
Kết thúc bài này, bạn sẽ thấu hiểu công thức bí ẩn `oldCapacity >> 1` (gấp rưỡi), sự khủng khiếp của hàm `System.arraycopy`, phân biệt được Kích thước Vật Lý (Capacity) và Logic (Size), và cách tránh bẫy sập Memory Leak.

## 2. Anatomy (Giải Phẫu Lớp)

**Chữ Ký (Signature):**
```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```
- **`List<E>`**: Tuân thủ hợp đồng Danh sách có thứ tự.
- **`RandomAccess`**: Giao diện đánh dấu (Marker Interface) báo hiệu với JVM: "Tôi là mảng liền kề, truy xuất vị trí bất kỳ với tốc độ ánh sáng".

## 3. Core Concept (Khái Niệm Cốt Lõi: Lõi Trái Đất)

Dưới vỏ bọc lớp Abstraction hào nhoáng, trái tim của ArrayList vô cùng thô sơ:

```java
transient Object[] elementData; // Mảng VẬT LÝ thực sự lưu trữ dữ liệu.
private int size;               // Kích thước LOGIC (số phần tử có ý nghĩa).
```
- **Capacity (Sức chứa vật lý):** Là chiều dài thực sự của `elementData` (`elementData.length`). Ví dụ: mảng có 10 ô trống.
- **Size (Kích thước logic):** Là số lượng phần tử thực sự bạn đã nhét vào. Ví dụ: bạn mới nhét 3 phần tử.
- 👉 **Công thức sống còn:** Khi `size == capacity`, Mảng BỊ ĐẦY. ArrayList sẽ tự động Đập đi Xây lại mảng mới to hơn.

## 4. Key Methods (Nhóm Phương Thức Cốt Lõi)

- **`boolean add(E e)`**: Thêm vào cuối mảng.
- **`void add(int index, E element)`**: Chèn vào giữa. Tất cả phần tử bên phải phải LÙI LẠI 1 BƯỚC.
- **`E remove(int index)`**: Xóa phần tử tại vị trí. Tất cả phần tử bên phải phải TIẾN LÊN 1 BƯỚC.
- **`void ensureCapacity(int minCapacity)`**: Mở rộng sẵn mảng vật lý ĐẠT ĐẾN sức chứa mong muốn ngay lập tức, ngăn ngừa quá trình dãn nở lắt nhắt từng chút một.
- **`void trimToSize()`**: Gọt bỏ các ô trống vật lý thừa mứa để tiết kiệm RAM.

## 5. Time & Space Complexity (Độ Phức Tạp & Big O)

| Thao Tác | Big O | Giải Thích Chi Tiết |
| :--- | :--- | :--- |
| **`get(index)`** | **O(1)** | Tính toán con trỏ bộ nhớ (BaseAddress + index * size) nhảy vọt cực nhanh. |
| **`set(index, val)`** | **O(1)** | Ghi đè ô nhớ tĩnh. |
| **`add(value)`** (Cuối) | O(1) Amortized | Bình thường là O(1). Lâu lâu bị khựng lại dãn nở mảng mất O(N). Gộp chung lại gọi là O(1) trung bình. |
| **`add(index, val)`** | O(N) | Dời (Shift Right) phần tử. |
| **`remove(index)`** | O(N) | Dời (Shift Left) phần tử. (Riêng xóa dòng cuối cùng là O(1)). |

## 6. Memory Impact (Tác Động Bộ Nhớ)

**Sự Lãng Phí của "Primitive Wrappers" (Auto-boxing):**
Một điểm yếu chí mạng của ArrayList (và toàn bộ JCF) là nó KHÔNG THỂ chứa các kiểu nguyên thủy (`int`, `double`). Nó bắt buộc bạn dùng `Integer`, `Double`.
- Một mảng `int[]` chứa 1000 số nguyên tốn: 1000 x 4 bytes = 4KB.
- Một mảng `ArrayList<Integer>` 1000 số tốn: 4KB (con trỏ) + (1000 x 16 bytes (Object Header)) = Ít nhất 20KB. Nặng gấp 5 lần!

👉 **Memory Cache Locality (Lý do ArrayList là Vua):** 
Dữ liệu của ArrayList (`elementData`) nằm sát rạt nhau trên một dải RAM liên tục. Do đó, CPU có thể nạp toàn bộ danh sách lên **L1/L2 Cache** (Cache Hit 99%), khiến tốc độ đọc/lặp qua ArrayList nhanh hơn `LinkedList` hàng chục lần (LinkedList bị Cache Miss vì Node nằm rời rạc).

## 7. Thread Safety (Cảnh Báo Đa Luồng)

**`ArrayList` KHÔNG an toàn trong Đa Luồng (Not Thread-Safe).**
Nếu 2 Threads cùng gọi hàm `add()`, dữ liệu có thể bị ghi đè lên nhau, hoặc `size` bị tăng sai, mảng bị dãn nở lỗi.
*Lỗi kinh điển: `ConcurrentModificationException` (CME).* Bất cứ khi nào bạn dùng vòng lặp For-Each duyệt ArrayList mà cấu trúc bị thay đổi từ bên ngoài (hoặc dùng list.remove sai cách), cơ chế **Fail-Fast** sẽ phát nổ để bảo vệ bạn khỏi việc đọc dữ liệu rác.

## 8. Execution Flow (Cơ Chế Dãn Nở - Dynamic Growth)

Chuyện gì xảy ra trong hàm `add("A")` khi mảng 10 ô đã chứa đủ 10 chữ?
1. Xác nhận `size == elementData.length` (Đã Đầy!).
2. Cấp phát **một Mảng Vật Lý mới hoàn toàn** với công thức: `newCapacity = oldCapacity + (oldCapacity >> 1)` (Gấp rưỡi. 10 ➔ 15).
3. Gọi mã máy C++ (Native Code): `System.arraycopy(oldArray, newArray)` để copy 10 chữ cũ sang mảng mới.
4. Gán con trỏ `elementData = newArray`.
5. Đưa mảng 10 ô cũ cho Garbage Collector dọn dẹp (Sinh rác!).
6. Nhét chữ "A" vào ô thứ 11. `size++`.

## 9. Source Code Analysis (Nghệ thuật Dịch Bit)

Tại sao lại là `oldCapacity >> 1` (Dịch phải 1 bit) mà không phải là `oldCapacity / 2`?

```java
// Mã nguồn gốc của hàm grow()
int newCapacity = oldCapacity + (oldCapacity >> 1);
```
- Phép dịch bit (`>> 1`) tương đương với chia cho 2, nhưng tốn chỉ **1 CPU Cycle**, nhanh hơn rất nhiều so với phép chia `/` tốn hàng chục cycles. 
- Tại sao hệ số là 1.5? Nếu nới rộng x2 (như C++ Vector) thì mảng nở cực nhanh nhưng lãng phí RAM khủng khiếp. Nếu nới rộng 1.1 thì tiết kiệm RAM nhưng CPU lại liên tục khóc thét vì phải copy mảng. Hệ số 1.5 là sự đánh đổi hoàn hảo (Trade-off) giữa RAM và CPU.

## 10. Code Example (Kiểm Soát Sức Chứa Tuyệt Đối)

Nếu bạn phải nạp 1 triệu bản ghi từ Database vào RAM, đừng dùng `new ArrayList<>()` trống! Mảng sẽ phải dãn nở (copy 1.5x) khoảng... 35 lần (Tốn CPU và tạo ra 35 mảng rác).

```java
// CÁCH CHUẨN SENIOR:
List<User> users = new ArrayList<>(1_000_000); // Khởi tạo trước 1 triệu ô nhớ!
for(User u : dbUsers) {
    users.add(u); // Không bao giờ kích hoạt hàm grow(). Tốc độ bay như gió!
}

// Nếu sau này bạn xóa đi 900.000 User:
users.removeIf(u -> u.isBanned()); 
// Mảng vẫn chiếm RAM 1 triệu ô trống. Hãy gọi lệnh "gọt mảng":
((ArrayList<User>)users).trimToSize(); // Gọt vừa khít với số lượng logic hiện tại
```

## 11. Interview Questions

**1. [Cơ Bản] Mảng `ArrayList` bắt đầu với kích thước mặc định là bao nhiêu?**
- **Mục đích:** Kiểm tra kiến thức gốc rễ.
- **Giải thích / Trả lời:** Trái với suy nghĩ phổ biến là 10, trong các phiên bản Java hiện đại, khi khởi tạo `new ArrayList<>()`, nó không tạo ra mảng 10 ô ngay, mà dùng chung mảng rỗng `DEFAULTCAPACITY_EMPTY_ELEMENTDATA` (Capacity = 0). Chỉ khi bạn gọi lệnh `.add()` đầu tiên, nó mới nở phình ra mảng 10 ô. Đây là tối ưu bộ nhớ Lazy Initialization (Khởi tạo trễ).

**2. [Kiến trúc] Điểm yếu lớn nhất của `ArrayList` là gì?**
- **Mục đích:** Hiểu về cấu trúc dữ liệu.
- **Giải thích / Trả lời:** (1) Xóa hoặc chèn phần tử ở đầu mảng (Index 0), vì nó bắt buộc phải chạy lệnh `System.arraycopy` dời toàn bộ phần tử còn lại (O(N)). (2) Quá trình dãn nở mảng mất thời gian copy (O(N)). (3) Không lưu được kiểu nguyên thủy, tốn RAM cho Object Header (Auto-boxing).

**3. [Mã Nguồn] `System.arraycopy` có độ phức tạp O(N), vậy tại sao hàm chèn giữa `add(index)` của ArrayList lại vẫn chạy cực kỳ nhanh trong thực tế?**
- **Mục đích:** Hiểu sâu về Low-Level Systems.
- **Giải thích / Trả lời:** Mặc dù Big O là O(N), nhưng hàm `System.arraycopy` không dùng vòng lặp `for` của Java. Nó là một hàm Native gọi thẳng xuống OS (Hệ điều hành), thực hiện một cú `Memmove` (Bốc dỡ nguyên tảng bộ nhớ) ở tầng vi mạch. Kết hợp với Cache Locality cực tốt, tốc độ dời mảng của ArrayList thực tế nhanh hơn hàng nghìn lần so với việc LinkedList tạo Node trỏ tay rải rác.

**4. [Gotcha] Phân biệt `capacity` (sức chứa) và `size` (kích thước) của `ArrayList`?**
- **Mục đích:** Hiểu phân vùng vật lý và logic.
- **Giải thích / Trả lời:** `Capacity` là chiều dài của mảng Vật lý (bao gồm các ô rỗng). `Size` là số lượng các ô đã thực sự có dữ liệu logic chứa bên trong. `Capacity` luôn lớn hơn hoặc bằng `Size`. 

**5. [Khắc Phục Lỗi] Làm thế nào để giải quyết lỗi `ConcurrentModificationException` khi xóa dữ liệu lúc đang lặp?**
- **Mục đích:** Giải bài toán CME.
- **Giải thích / Trả lời:** Đừng gọi hàm `list.remove()`. (1) Cách thủ công: Dùng `Iterator`, gọi hàm `iterator.remove()`. (2) Cách xịn của Java 8: Dùng lệnh `list.removeIf(Predicate)` để lọc dữ liệu chỉ trong 1 dòng.

## 12. Exercises

- **Basic:** Tạo một ArrayList với tham số `initialCapacity = 5`. Chèn 6 phần tử. Phân tích tại phần tử số 6, hàm `grow()` sẽ tạo ra mảng mới có kích thước bao nhiêu?
- **Implementation:** Viết một Benchmark Code (Đo thời gian chạy ngầm). Chèn 5 triệu phần tử vào 2 List: một List khởi tạo bằng `new ArrayList<>()`, một List dùng `new ArrayList<>(5_000_000)`. Dùng `System.nanoTime()` đo và in ra thời gian chênh lệch.
- **Debugging:** Khởi tạo một mảng chứa 4 số nguyên `[1, 2, 3, 4]`. Bạn gọi vòng lặp for tiến `for(int i = 0; i < size; i++)`. Trong vòng lặp, nếu số hiện tại là chẵn, bạn gọi `list.remove(i)`. Chạy code. Sẽ có số chẵn nào ĐI MẤT KHOẢNG MẮT (Bị bỏ sót không xóa được)? Tại sao? (Gợi ý: Index dịch chuyển, nhưng con trỏ `i` vẫn đi tới).

## 13. References & Cross References
- **See Also:** [57-List.md](57-List.md), [59-LinkedList.md](59-LinkedList.md).
- **Prerequisites:** [18-Arrays.md](../02-Java-Language/18-Arrays.md).
- **Official Documentation:** [Class ArrayList (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html).
