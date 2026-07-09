```yaml
Difficulty: Basic
Prerequisites:
  - Collection Interface
  - Java Static Methods
  - Wrapper Pattern
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Medium
Production Importance: Extremely High (Tiện ích Gắn liền với Mọi thao tác List/Map)
Java Version:
  - 1.2
```

# 87 - Lớp Tiện Ích Thần Thánh (Collections Utility) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi thiết kế hệ sinh thái Collection. Có những thuật toán Mang Tính Cốt Lõi Toán Học, như: **Sắp Xếp (Sort), Đảo Ngược (Reverse), Trộn Ngẫu Nhiên (Shuffle), Chặt Nhị Phân (Binary Search)**. 
**Động lực thiết kế:** Oracle quyết định KHÔNG NHÉT các thuật toán này trực tiếp vào class `ArrayList` hay `LinkedList`. Vì nếu nhét, các Class con sẽ phải tự viết lại Code thuật toán, sinh ra mã lặp (Code Duplication) rác rưởi khổng lồ.
Thay vào đó, họ tạo ra **Một Lớp Kho Vũ Khí Tĩnh - `java.util.Collections`** (Chú ý có chữ 's'). Tất cả các hàm đều là `static`. Bạn quăng bất cứ cái List, Set, hay Map nào vào đó, Lớp tiện ích này sẽ xào nấu và nhả lại kết quả. Cực kỳ Đa Hình và Dùng Chung.

## 2. Inheritance Hierarchy & Interfaces

```java
public class Collections {
    // Kẻ nào dám New class này sẽ bị chém đầu!
    private Collections() {}
}
```
Thiết kế Design Pattern kinh điển: **Utility Class**. Không Kế thừa ai. Khóa Constructor thành `private`. Tràn ngập 100% `public static` methods. 

## 3. Internal Data Structure & Memory Analysis

Không có Cấu Trúc Dữ Liệu! Lớp này KHÔNG chứa Data (Không có biến state).
Tuy nhiên, nó chứa bên trong nó **Hàng Chục Cấu Trúc Lớp Bọc Ẩn (Hidden Wrapper Classes)** rất tàn nhẫn. Điển hình:
- `SynchronizedCollection`: Khóa bọc đa luồng.
- `UnmodifiableCollection`: Khóa bọc đóng băng Đọc Only.
Các class này bao bọc Collection gốc của bạn, thay đổi luồng thực thi hàm `add` (ví dụ văng Lỗi nếu gọi Add vào mảng Unmodifiable).

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

CẤM KHỞI TẠO.
- Lỗi biên dịch: `Collections c = new Collections();` (Văng lỗi Private Constructor).
- Cách dùng: Gọi Thẳng Tên Hàm: `Collections.sort(list);`

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Lớp này có Hơn 70 Hàm! Nhưng Deep Dive tập trung vào 5 Trụ Cột Tối Quan Trọng.

### 5.1. Nhóm Thuật Toán Toán Học Lõi (Algorithms)

#### 🔥 Deep Dive: `void sort(List<T> list)`
- **Signature:** `public static <T extends Comparable<? super T>> void sort(List<T> list)`
- **Purpose:** Sắp xếp Mảng Danh Sách tăng dần theo bảng chữ cái / con số.
- **Parameters:** `list` (Phải chứa phần tử đã cài Comparable, hoặc truyền thêm Comparator).
- **Return Value:** `void` (Nó sửa trực tiếp Tọa Độ trên cái list bạn đưa vào).
- **Exceptions:** `ClassCastException` (Nếu phần tử rác rưởi không so sánh được). `UnsupportedOperationException` (Nếu List bị Đóng Băng).
- **Time Complexity:** **O(N log N)**. (Thuật toán Timsort - Trộn lai giữa MergeSort và InsertionSort siêu đỉnh).
- **Space Complexity:** O(N) (Phải cấp mảng phụ để ghép mảng).
- **Memory Impact:** Tốn RAM tạm thời lúc đang Chạy Sort.
- **Thread Safety:** KHÔNG. Cấm luồng khác Đọc List lúc đang Sort.
- **Execution Flow:** 
  1. Trích xuất Array phẳng từ List gốc (Để chạy trên Array cho tốc độ O(1) Cache hit).
  2. Băm Array vào máy chém `Arrays.sort()`. (Thuật toán Timsort: Dò các Đoạn đã tự Sort Sẵn, Gom Khối, Trộn lồng vào nhau).
  3. Lặp ngược Array đẩy lại tọa độ cắm vào List gốc.
- **Java Code Example:**
  ```java
  List<Integer> ds = Arrays.asList(5, 1, 9);
  Collections.sort(ds); // Kết quả mảng gốc bị sửa thành: 1, 5, 9
  ```

#### 🔥 Deep Dive: `int binarySearch(List<? extends Comparable<? super T>> list, T key)`
- **Signature:** `public static int binarySearch(...)`
- **Purpose:** Thuật Toán Chặt Đôi Tìm Kiếm Nhanh. BẮT BUỘC MẢNG PHẢI ĐƯỢC SORT TRƯỚC!
- **Return Value:** `Vị trí Index` nếu Trúng. `SỐ ÂM (-(insertion point) - 1)` nếu Trượt.
- **Time Complexity:** 
  - **O(log N)**: Nếu List là `ArrayList` (Mảng thẳng). (Phần chia đôi nhảy cóc cực nhanh).
  - **O(N)**: Bẫy Sập! Nếu List là `LinkedList` (Xích Mềm). Phải bò lê bò lết từng sợi dây chuyền để lết tới Khúc Giữa, mất 1 vạn năm CPU. Thuật toán tự phát hiện List Khùng này và xài Linear lặp For.

#### 🔥 Deep Dive: `void reverse(List<?> list)`
- **Signature:** `public static void reverse(List<?> list)`
- **Purpose:** Đảo ngược Vị Trí Đầu-Đuôi mảng (Không phải Sort Z-A, mà lật ngược Khung Mảng).
- **Time Complexity:** **O(N)** (Chỉ mất nửa N/2 bước Swap hoán đổi vị trí đối xứng).

#### 🔥 Deep Dive: `void shuffle(List<?> list)`
- **Signature:** `public static void shuffle(List<?> list)`
- **Purpose:** Trộn bài, Xáo Trộn Ngẫu Nhiên Mảng (Hệ thống Xổ số / Cờ Bạc).
- **Time Complexity:** **O(N)**.
- **Execution Flow:** Xài cỗ máy Lấy Số Ngẫu Nhiên ảo (Fisher-Yates Shuffle). Bốc ngược từ Khúc Cuối, Đổi chỗ ngẫu nhiên với Khúc Đầu. Không sinh lỗi trùng rớt tỷ lệ. Đều tăm tắp.

---

### 5.2. Nhóm Bọc Khóa Băng Giáp (Wrappers)

Đây là Bí Mật của Java. Biến Hóa Khôn Lường.

#### 🔥 Deep Dive: `List<T> unmodifiableList(List<? extends T> list)`
- **Signature:** `public static List<T> unmodifiableList(List<? extends T> list)`
- **Purpose:** Mặc Áo Giáp Đóng Băng cho mảng. Chống bọn Phá Hoại.
- **Return Value:** Trả về Lớp Vỏ Mới.
- **Execution Flow:** 
  Hàm này trả về 1 Class ẩn tên là `UnmodifiableList`. Cái Class Ẩn này nó Ghi Đè (Override) Cắm Cờ Đỏ Lên Toàn Bộ Hàm `add()`, `remove()`, `set()`. 
  Cứ gọi là Ném Lỗi `UnsupportedOperationException`. CÒN Các Hàm Đọc `get()`, nó Trỏ Xuyên Tâm xuống List Gốc của Bố để lấy dữ liệu.
- **Source Code Analysis:** Chú ý: Bất Bại chỉ là "Lớp Vỏ". Lõi Vật Lý Vẫn Là Mảng Gốc. Nếu Thằng Bố tự lấy Mảng Gốc chọc tay Sửa Data. Thì Thằng Thừa Kế Lớp Vỏ Đọc Kháng Cũng Bị Lây Sự Sửa Đổi Đó! (Read-Through). Bất biến giả cầy.

#### 🔥 Deep Dive: `List<T> synchronizedList(List<T> list)`
- **Signature:** `public static List<T> synchronizedList(List<T> list)`
- **Purpose:** Ép Khuôn Đa Luồng Toàn Cục. Biến ArrayList Yếu Nhớt thành Cỗ Tăng Tương Đương Vector Cổ Đại.
- **Execution Flow:** Trả về Class Ẩn `SynchronizedList`. Class này có 1 Cục Object tên là `mutex` (Chìa Khóa Ổ). Mọi hàm Get, Put đều bị trói bằng lệnh `synchronized(mutex)`. Tốc Độ Rớt Thê Thảm (Bottleneck thắt cổ chai) do Block Khóa Toàn Cục. Phế Vật Lịch Sử.

---

### 5.3. Nhóm Phân Thân Hư Không (Singletons & Empties)

#### 🔥 Deep Dive: `List<T> singletonList(T o)`
- **Signature:** `public static List<T> singletonList(T o)`
- **Purpose:** Đẻ ra Mảng Bất Biến CHỨA ĐÚNG 1 PHẦN TỬ DUY NHẤT.
- **Execution Flow:** Có cấu trúc `SingletonList`. Nó chả cấp phát Mảng băm Array gì cả. Nó chứa Gọn Gàng 1 biến Element Duy Nhất vào ngực. Gọi `get(0)` thì trả mảng đó. Rất Tiết Kiệm RAM khi bạn bị Khách Hàng Gọi Hàm API bắt đền Trả về 1 Danh Sách nhưng bạn chỉ có 1 data. Tốc độ ánh sáng O(1). 

#### 🔥 Deep Dive: `List<T> emptyList()`
- **Signature:** `public static List<T> emptyList()`
- **Purpose:** Đẻ ra Mảng Trắng Bất Biến (Rỗng Lốc). Không Tốn Bất Kỳ Cục RAM Nào. Tránh Quăng Trả Về Lỗi Null. Tuyệt Chiêu Clean Code vĩ đại.

---

## 6. Internal Mechanism Rules (Sự Hiểu Lầm Về Unmodifiable View)

**Bẫy Phản Nghịch (Backdoor Modification):**
```java
List<String> real = new ArrayList<>();
real.add("A");
List<String> fakeArmor = Collections.unmodifiableList(real); // FakeArmor bị đóng băng

// FakeArmor không sửa được
// fakeArmor.add("B"); // Bùm! Exception.

// NHƯNG, Đứa cầm Mảng Gốc đâm lén sau lưng!
real.add("C"); 

// Đọc FakeArmor VẪN THẤY "C". (Lớp vỏ bị xuyên thủng Read-Through).
System.out.println(fakeArmor); // In ra [A, C]
```
👉 Bài học Xương Máu: Hàm Unmodifiable Trả về "View" (Khung Nhìn Ống Kính). KHÔNG HỀ TẠO BẢN SAO CHÍNH XÁC (Clone Mảng Độc Lập). Nếu mảng Cũ Thằng Khác Sửa, Khung Nhìn của Mày cũng Bị Nhìn Thấy Đổi Đời Theo.

---

## 7. Performance Analysis Rules

| Tiêu chí Tiện ích | Thời gian xử lý CPU | Tốn Bộ Nhớ | Chú Thích Cảnh Báo |
|-------------------|---------------------|------------|--------------------|
| Sort Timsort | **O(N log N)** Tối Ưu | Tốn mảng Phụ O(N)| Cấm vừa lặp vừa Sort |
| Binary Search | **O(log N)** Nhanh | **O(1)** Kém | Ép Cứng Phải Sort Mảng Trước |
| Synchronized Map/List | Gọi hàm tốn Khóa O(1) | Không tốn thêm | **Cực Nghẽn Tắc Đa Luồng. Cấm Dùng. Nên Xài ConcurrentHashMap Lõi.** |
| EmptyList/Map | Chớp mắt (0 giây) | **0 Bytes. Bất Tử** | Dùng Mọi Lúc Để Chống Null |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Collections Utility Lên Sàn cùng Hệ Sinh Thái List/Map.
- **JDK 9:** Bổ sung API Bắn Súng Đỉnh Cao Nằm Ngay Trong Từng Interface con (`List.of()`, `Map.of()`). Chính thức tước quyền Độc Tôn Hóa của Bọn `Collections.unmodifiableList()`. Đưa Tốc Độ Không Rác Lên Khung Hình Mới. Lịch sử Lớp Tiện Ích Suy Giảm.

---

## 9. Interview Questions

**1. [Deep] Tại sao `Collections.sort()` tốn kém chi phí Bộ Nhớ Tạm (Extra Space Complexity = O(N))? Nó không Swap đổi chỗ Cục Node ngay trên Mảng Gốc được à?**
- **Mục đích của câu hỏi:** Hiểu thuật toán TimSort/MergeSort.
- **Giải thích / Trả lời:** Sắp xếp Trộn TimSort Đòi Hỏi Tính Ổn Định (Stable). Nghĩa là 2 Người Cùng Tuổi thì Không Bị Tráo Đảo Thứ Tự Vị Trí Gốc Của 2 Người Đó. Thuật Toán Trộn (Merge) Bắt Buộc Phải Bốc 2 Khúc Mảng Lên, Đập Chẻ Ra, So Sánh Nhẹ Nhàng Và Nhét Từ Từ Vào Một Cây Khay Mới (Mảng Tạm Chờ Tôn Trọng Trật Tự Cũ) Rồi Mới Gắn Trở Lại Đội Hình Phẳng Gốc. Nếu Hoán Đổi Cục Cằn Cục Bột In-Place Mảng Cũ Sẽ Phá Hỏng Khế Ước Ổn Định Đồ Thị Data O(N).

**2. [System Design] Khi hàm Giao Dịch Ngân Hàng `getHistory()` phát hiện Khách Hàng Này Chưa Giao Dịch Gì. Bạn Trả Về Cái Gì: (1) `null`, (2) `new ArrayList<>()`, hay (3) `Collections.emptyList()`?**
- **Mục đích của câu hỏi:** Clean Code Memory Management.
- **Giải thích / Trả lời:** Đáp Án Vàng là số (3) `Collections.emptyList()`. Tuyệt đối cấm (1) vì trả Null sẽ đẩy việc Quản Lý Rác Ngoại Lệ NullPointerException Lên Cổ Kẻ Gọi Hàm (Code Rất Thúi). Tuyệt đối cấm (2) Vì Tạo Một Mảng Chứa Không Data Chẳng Khác Nào Bơm Rác Vào Rốn Của GC. Thằng (3) Trả Về Khung Sắt Vô Thường Bất Diệt Mặc Định Khởi Tạo 1 Lần Trọn Đời Trong Lõi JVM, Lướt Nhanh Qua Mặt HĐH Đánh Lừa Tốc Độ. 

**3. [Troubleshooting] 1 Lập Trình Viên Đã Gọi Khóa Mảng `Collections.synchronizedList()`. Sau Đó Duyệt Vòng Lặp For Kéo Xích Iterator Qua Thằng Mảng Đó. Đột Nhiên Dính `ConcurrentModificationException`. Đã Bọc Cốt Khóa RỒI Mà Sao Lại Dính?**
- **Mục đích của câu hỏi:** Lỗ hổng Synchronized Block Iterator.
- **Giải thích / Trả lời:** Bẫy Sinh Tử Của Lớp Wrapper. Nó chỉ Gắn Khóa Chặn (Mutex) Lên Các Hàm Nhỏ Lẻ Như `add()`, `get()`. CÒN KHI BẠN GỌI HÀM VÒNG LẶP ITERATOR, Cái Khóa Không Hề Bao Bọc Vòng Lặp. Vòng Lặp Kéo Dài 3 Giây Bị Lộ Trắng. Một Thằng Bố Khác Chọc Hàm Remove Chớp Nhoáng Cắm Thẳng Vào Giữa Trái Tim Của Mảng, Cắt Đứt Xích ➔ Vòng Lặp Đứt Dây Cương Bốc Đầu Văng Lỗi. BẮT BUỘC Phải Viết Code Thủ Công: `synchronized(list) { for (item : list) }` Khóa Trùm Khăn Lên Cả Vòng Lặp.

**4. [Basic] Hàm `binarySearch` chọt Vào ArrayList Tốn log N. Nếu Tôi Truyền Cục `LinkedList` Đã Sort, Nó Chạy Binary Mất Cấp Độ Gì?**
- **Mục đích của câu hỏi:** Big O Analysis Random Access.
- **Giải thích / Trả lời:** Mất Tốc Độ Tái Tạo **O(N)**. Thằng Lõi Collections Chụp X-Quang Bức Xạ Phát Hiện `LinkedList` Không Kế Thừa Huy Hiệu `RandomAccess` (Ép Chỉ Mục Phẳng O(1)). Nó Lặng Lẽ Vứt Thuật Toán Chặt Đôi Sang 1 Bên, Quay Sang Lướt Quét Bò For Trơn (Linear O(N)) Vì Nếu Cứ Cố Bắt LinkedList Nhảy Chặt Đôi, Lượt Kéo Xích Mò Tới Điểm Cắt Lại Gây Phình O(N^2).

**5. [System Design] Có Khuyến Cáo Dùng Bọn `Collections.synchronizedMap()` Làm Đa Luồng Nữa Không?**
- **Mục đích của câu hỏi:** Concurrency Epoch.
- **Giải thích / Trả lời:** CẤM SỬ DỤNG. Đó Dấu Tích Lịch Sử Thế Kỷ Trước Khóa Trói Chân O(1) Toàn Cục Trắng Xóa Gây Tắc Nghẽn Lò Đúc. Ngày Nay, Chúng Bị Thay Thế Trực Tiếp Bằng Quân Cờ Đỉnh Cao Bộ Hạt Nhân `ConcurrentHashMap` Và Băng Cướp Tàu Ngầm `CopyOnWriteArrayList` Nhanh Nhanh Gấp Trăm Trăm Cấp.

## 10. Exercises

- **Basic:** Tạo Mảng List 5 Người Yêu Cũ. Cắm Data. Gọi `Collections.shuffle()`. Vòng lặp For in Màn Hình Thấy Xáo Chộn Ngẫu Nhiên Vị Trí Tuyệt Vời Không Lập Trình Chức Năng. 
- **Implementation:** Viết Module Bảo Vệ Code 1 Lớp Giao Thức (Encapsulation). Có biến cục bộ mảng Data Gốc Tuyệt Mật. Thiết kế Getter `getDataList()`. Không trả về Data Trực Tiếp Kẻo Thằng Con Gọi `.remove()` Chặt Hỏng Data Cha. Bắt Buộc Getter Gọi Bọc `return Collections.unmodifiableList(data);` Cản Phá Rủi Ro.
- **Refactoring:** Chuyển Hóa Khúc Tìm Kiếm Tối Cổ O(N). Mảng Đã Sort Tăng. Có Lệnh Tìm `if (id == find)`. Đổi Sang API `Collections.binarySearch()`. Ép Load Test Ngàn Dòng Cắn Chót 1/100 Lượng Xử Lý.

## 11. References & Cross References
- **See Also:** [56-Collection.md](56-Collection.md), [55-ArrayList.md](55-ArrayList.md).
- **Prerequisites:** [81-BlockingQueue.md](81-BlockingQueue.md).
- **Official Documentation:** [Collections Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html).
