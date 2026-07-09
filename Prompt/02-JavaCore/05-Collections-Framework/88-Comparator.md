```yaml
Difficulty: Medium
Prerequisites:
  - OOP Interfaces
  - Lambda Expressions (JDK 8)
  - Method References
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: Extremely High
Production Importance: Critical (Xương sống của mọi thao tác Sắp Xếp / Lọc trong Stream API)
Java Version:
  - 1.2
  - 1.8 (Đại tu với Lambda và Default Methods)
```

# 88 - Bộ So Sánh Ngoài (Comparator Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi bạn gọi hàm `Collections.sort(list)`. Trình biên dịch bối rối: Nếu là số (1, 5, 9) thì nó biết xếp từ bé đến lớn. Nếu là Chữ (A, B, C) nó xếp ABC.
Nhưng nếu bạn đưa vào Một Danh Sách Lớp `Student` (Chứa Tên, Tuổi, Điểm)? Nó Không Thể Biết Nên Sắp Xếp Theo Tuổi Hay Theo Điểm.
**Động lực thiết kế:** Ngành Khoa Học Máy Tính định nghĩa Khái niệm **Bộ Trọng Tài Độc Lập**. `java.util.Comparator` là một Giao diện (Interface) đóng vai trò làm Trọng Tài Phán Xử. Nó đứng bên ngoài Object, nhận vào 2 Object, và phán xem Thằng Nào Lớn Hơn Thằng Nào. Nhờ Tách Rời Lớp Trọng Tài ra khỏi Lớp Object (Decoupling), bạn có thể Sắp Xếp 1 Danh Sách theo HÀNG TÁ CÁCH KHÁC NHAU (Vd: Nút Sort By Price, Nút Sort By Date trên Web) mà không cần phải sửa code của Class Object.

## 2. Inheritance Hierarchy & Interfaces

```java
@FunctionalInterface
public interface Comparator<T>
```
Nó là một `@FunctionalInterface` (Interface Chức Năng). Tức là nó chỉ có **Đúng 1 Hàm Trừu Tượng (Abstract Method) Duy Nhất** cần được triển khai. Điều này biến nó trở thành mồi ngon cho hệ thống Lambda Expression Siêu Ngắn của JDK 8.

## 3. Internal Data Structure & Memory Analysis

Không Phải Cấu Trúc Dữ Liệu Chứa Data. Nó Là Thuật Toán.
Tuy nhiên, trong RAM, 1 cái Comparator nếu Khai Báo Theo Cổ Điển (Anonymous Class) sẽ Đẻ Ra 1 Cục Object File `.class` ném lên Memory Heap.
Nếu khai báo bằng **Lambda**, JVM sẽ dùng cỗ máy `InvokeDynamic` biên dịch chớp nhoáng (Không đẻ Object File rác rưởi).
Nhờ đó, tốc độ tiêm Hàm So Sánh ở Java 8+ vượt rào C ++.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

### 4.1. Khởi tạo Cổ Điển (Anonymous Class - Bỏ Đi)
```java
Comparator<Student> byAge = new Comparator<Student>() {
    @Override
    public int compare(Student s1, Student s2) {
        return Integer.compare(s1.age, s2.age);
    }
};
```

### 4.2. Khởi tạo Kỷ Nguyên Lambda (Chuẩn Mực)
```java
Comparator<Student> byAge = (s1, s2) -> Integer.compare(s1.age, s2.age);
```

### 4.3. Khởi tạo Kỷ Nguyên Method Reference (Chuẩn Vàng Tuyệt Đối)
```java
Comparator<Student> byAge = Comparator.comparing(Student::getAge);
```

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Deep Dive. Class này là Vua của Default Methods.

### 5.1. Hàm Trừu Tượng Lõi (Trọng Tài Hạt Nhân)

#### 🔥 Deep Dive: `int compare(T o1, T o2)`
- **Signature:** `int compare(T o1, T o2)`
- **Purpose:** Đặt lên bàn cân 2 Object để phân cao thấp.
- **Return Value:** 
  - **SỐ ÂM (-1):** Thằng `o1` **BÉ HƠN** Thằng `o2` (Đứng Trái).
  - **SỐ KHÔNG (0):** Hai Thằng **BẰNG NHAU**.
  - **SỐ DƯƠNG (1):** Thằng `o1` **LỚN HƠN** Thằng `o2` (Đứng Phải).
- **Exceptions:** `ClassCastException` (So sánh bậy), `NullPointerException`.
- **Time Complexity:** O(1) Cho một phép so sánh. (Hàm này bị băm đi băm lại Hàng Vạn Lần trong thuật toán Sort).
- **Thread Safety:** CÓ. Miễn là nó Pure Function (Không dùng biến bên ngoài).
- **Execution Flow:** So Sánh Trực Tiếp Lõi. 
- **Source Code Analysis:** TUYỆT ĐỐI CẤM SỬ DỤNG PHÉP TRỪ `return o1.age - o2.age;`. Lỗi Tràn Số Nguyên (Integer Overflow) sẽ khiến Số Âm biến thành Dương Cực Đại, hệ thống Sắp Xếp sẽ Văng Tung Tóe! Phải Dùng `Integer.compare()`.
- **Java Code Example:**
  ```java
  int result = Integer.compare(5, 10); // Nhả ra -1. Nghĩa là 5 < 10.
  ```

---

### 5.2. Nhóm Hàm Tiện Ích Lambda Lắp Ghép (JDK 8 API)

Sự Thần Kỳ Của Interface Chứa Code Thực Thi.

#### 🔥 Deep Dive: `static <T,U> Comparator<T> comparing(Function keyExtractor)`
- **Signature:** `static <T, U extends Comparable<? super U>> Comparator<T> comparing(Function<? super T, ? extends U> keyExtractor)`
- **Purpose:** Chế Tạo Hàm So Sánh 1 Dòng Cực Sốc.
- **Return Value:** Một Trọng Tài Vô Hình.
- **Execution Flow:** Móc cái Máy Quét Lấy Biến (`getAge`). Nó tự động đẻ ra Hàm So sánh cái Biến Lấy Ra Đó. Không cần viết thủ công `o1, o2`. 
- **Java Code Example:**
  ```java
  list.sort(Comparator.comparing(Student::getName)); // Xếp Tên A-Z thần thánh!
  ```

#### 🔥 Deep Dive: `Comparator<T> reversed()`
- **Signature:** `default Comparator<T> reversed()`
- **Purpose:** Lật Lọng Trọng Tài.
- **Return Value:** Một Trọng Tài Ngược Đời. (Gặp Số Âm nó Lật Thành Dương).
- **Execution Flow:** 
  Áp dụng toán học Đảo Dấu. `return Collections.reverseOrder(this);`.
- **Java Code Example:**
  ```java
  // Sắp Xếp Lương Bọn Nó Từ Cáo Xuống Thấp Nhất!
  list.sort(Comparator.comparing(Student::getSalary).reversed());
  ```

#### 🔥 Deep Dive: `Comparator<T> thenComparing(Comparator other)`
- **Signature:** `default Comparator<T> thenComparing(Comparator<? super T> other)`
- **Purpose:** Giải quyết Đụng Độ (Tie-Breaker). Nếu Điểm Toán Bằng Nhau, Tao Phân Xử Bằng Điểm Văn.
- **Execution Flow:** Vô Cực Nối. Nó chạy Trọng Tài 1. NẾU Trọng tài 1 Trả về `0` (Hòa). Nó lập tức Đá Sang Trọng Tài 2 Đang Ngậm Dưới Đuôi.
- **Java Code Example:**
  ```java
  // Sắp Theo Tên. Cùng Tên Thì Đọ Tuổi Lớn.
  list.sort(Comparator.comparing(Student::getName)
            .thenComparing(Student::getAge));
  ```

#### 🔥 Deep Dive: `static <T> Comparator<T> nullsFirst(...)` và `nullsLast(...)`
- **Signature:** `static <T> Comparator<T> nullsFirst(Comparator<? super T> comparator)`
- **Purpose:** Giải quyết Chống Crash Null. (Thường Null nhảy vào Sẽ Văng Đỏ Lòe).
- **Execution Flow:** Mặc áo giáp cho Trọng Tài. Nếu thấy Object Null, Nó Tự Xét Là Nhỏ Nhất (First) hoặc Lớn Nhất (Last) Không Thèm Kêu Trọng Tài Lõi Xét Xử Để Tránh Trượt Khớp NPE.
- **Java Code Example:**
  ```java
  // Bọn Học Sinh Đóng Tiền Chậm (Salary Null) Tống Xuống Cuối Danh Sách.
  list.sort(Comparator.nullsLast(Comparator.comparing(Student::getSalary)));
  ```

---

## 6. Internal Mechanism Rules (Sự Hiểu Lầm Về Tràn Số Bậc Thấp)

**Anti-Pattern Chết Người Nhất Lịch Sử Sort:**
```java
public int compare(Item o1, Item o2) {
    return o1.price - o2.price; // Đỉnh Cao Ngu Ngốc
}
```
Tại sao sai? Nếu `o1.price = 2 Tỷ` (Dương). `o2.price = -1 Tỷ` (Âm).
Theo Lý Thuyết: `2 Tỷ - (-1 Tỷ) = 3 Tỷ`.
Theo Khoa Học Máy Tính: Kiểu `int` kịch trần là `2.1 Tỷ`. Khi Nó Chạm Số `3 Tỷ`, Hiện Tượng **Tràn Bit (Integer Overflow)** diễn ra. Biến Đổi Dấu Dương Khổng Lồ Đập Một Phát Sang Thành Số Âm Khủng Khiếp (`-1 Tỷ 2`).
Hàm Trọng Tài Vô Tình Phán: "2 Tỷ TRỪ (-1 Tỷ) BẰNG SỐ ÂM" ➔ Kết Luận Rằng: `2 Tỷ Nhỏ Hơn -1 Tỷ`!!!!! Mảng Sort nát bét toàn cục.
Quy Luật Bất Tử: **LUÔN DÙNG `Integer.compare(a, b)` / `Double.compare(a, b)`. Cấm Dùng Phép Trừ.**

---

## 7. Performance Analysis Rules

`Comparator` chả Tốn Miếng Thời Gian Nào. Thời Gian Nằm Ở Lõi HĐH Sort.
Tuy nhiên, có một Mẹo Tăng Tốc Xương Máu:

| Mã So Sánh | Hiện tượng | Kết quả Hiệu Năng |
|------------|------------|-------------------|
| `comparing(Student::getAge)` | Auto-Boxing (Sinh rác Object Integer) | Hơi Chậm |
| `comparingInt(Student::getAge)` | Unboxing (So Sánh Nguyên Thủy Primitive) | **Nhanh Hơn Chục Lần. Dọn Sạch GC.** |

Luôn Dùng `comparingInt`, `comparingDouble` thay cho bản chung chung Nếu Biến Đo Đó Là Biến Primitive!

---

## 8. Version Evolution Rules
- **JDK 1.2:** Giáng Thế. Mang Nặng Tính Interface truyền thống.
- **JDK 1.8:** Cuộc Cách Mạng Vĩ Đại. Doug Lea và Brian Goetz nhồi hàng loạt Default Method nối chuỗi (`thenComparing`, `reversed`). Biến Cấu trúc Rời Rạc Thành Thiết Kế Chảy (Fluent API) Đọc Như Thơ.

---

## 9. Interview Questions

**1. [Deep] Trình bày sự khác biệt triết học giữa Giao Diện `Comparable` (Bộ So Sánh Trong) và `Comparator` (Bộ So Sánh Ngoài)? Khi nào dùng cái nào?**
- **Mục đích của câu hỏi:** OOP Design Pattern Strategy.
- **Giải thích / Trả lời:** `Comparable` là Lõi Huyết Mạch (Natural Ordering). Nó Yêu Cầu Chính Cái Lớp Data (Ví Dụ Thằng Học Sinh) Phải Tự Code Vào Bụng Mình Hàm So Sánh (`compareTo`). 1 Lớp Chỉ Có Đúng 1 Kiểu So Sánh. (Vd Sinh Viên so bằng Mã SV).
Còn `Comparator` là Khách Thể Nhúng Lõi Trọng Tài (Strategy Pattern). Bạn Xây Dựng 1 Lớp Khác Hoàn Toàn, Không Đụng Chạm Lớp Cũ. Bạn Thích Tạo 100 Bộ Trọng Tài (Theo Tên, Theo Tuổi, Theo Quê Quán) Gắn Vào Button Tùy Ý Khách Hàng Bấm Trên Bảng (Table UI).
Dùng `Comparable` Khi Xác Lập Mã Định Danh Cứng Gốc. Dùng `Comparator` Cho Các Bảng Thống Kê Đa Chiều.

**2. [System Design] Có công ty dính Bug: Sắp xếp Danh Sách String Trả Về Lỗi `A, B, a, b`. Mặc dù Đáng Lẽ Phải là `A, a, B, b`. Tại Sao Lỗi Thuật Toán So Sánh Này Xảy Ra? Giải Quyết Cốt Lõi Bằng API JDK Nào?**
- **Mục đích của câu hỏi:** Trọng Âm Case Insensitive.
- **Giải thích / Trả lời:** Hàm `compareTo` Mặc định Của String So Sánh Dựa Trên Mã ASCII Toán Học Cứng Nhắc. Trong ASCII Chữ A Hoa Là Số 65, Còn Chữ 'a' Thường Là Số 97. Do Đó Toàn Bộ Vần Đội Hoa Xếp Trước Trơn, Cả Lũ Vần Thường Xếp Cuối. Cách Sửa Cực Chuẩn: Nhét `String.CASE_INSENSITIVE_ORDER` Vào Mồm Hàm Sắp Xếp Sort Đẩy Cái Trọng Tài Đã Được Bẻ Băng Mắt Đánh Lừa ASCII Vào.

**3. [Troubleshooting] 1 Lập Trình Viên Gọi Sort Bằng `Collections.sort(list, (a, b) -> a.val == b.val ? 0 : 1)`. Văng Lỗi Sập Máy Chủ Bằng Exception Rất Lạ: `Comparison method violates its general contract!`. Tại Sao?**
- **Mục đích của câu hỏi:** Khế Ước Bất Đẳng Thức Chéo.
- **Giải thích / Trả lời:** Thuật Toán Timsort Quét Tương Phản Nhị Ngược Cực Kỳ Khét Lẹt. Khế Ước Trọng Tài Cấm Mọi Dấu Hiệu Phản Trắc Logic. Bạn Trả Về Số `1` Bất Chấp Lớn Nhỏ ➔ Lúc Thuật Toán Đảo Chiều Đánh Lộn Ngược Để Xếp Ổn Định ➔ Nó Phán Đoán Thằng A Lớn Hơn B, Nhưng Thằng B Lại CŨNG Lớn Hơn A! Sự Phi Logic Não Bộ Xảy Ra ➔ JDK Cắm Cờ Phá Vỡ Hợp Đồng Toán Học, Ném Exception Cắt Đứt Luồng Chạy Phá Hủy Toàn Hệ Thống. Viết Hàm Luôn Đảm Bảo 3 Chiều: `-1, 0, 1` Đúng Nghĩa.

**4. [Basic] Hàm `thenComparing()` của Trọng Tài Giải Quyết Cốt Nhất Bài Toán Gì Hằng Ngày Của Giao Diện Bảng Lọc?**
- **Mục đích của câu hỏi:** Chaining API.
- **Giải thích / Trả lời:** Tie-Breaking (Phá Băng Đụng Độ Bằng Nhau). Sắp Xếp Người Bằng Họ. Trùng Họ Thì Bốc Ra Phân Xử Tiếp Bằng Tên.

**5. [System Design] Tại sao Bắt Buộc Dùng `comparingInt()` thay cho `comparing()` khi Chọc Vào Số Nguyên?**
- **Mục đích của câu hỏi:** Tránh Bơm Cát Rác GC Box.
- **Giải thích / Trả lời:** `comparing()` Văng Hàm Trả Về Lớp Vỏ Wrapper `Integer`. Quét Mảng 1 Triệu Học Sinh Mất 1 Triệu Cục Object Rác Lướt Màn Hình Chậm Hết Nút. `comparingInt()` Giữ Nguyên Chất Primitive Số, Tốc Độ Tính Toán Nhị Phân Lướt Bay Lên Tiên.

## 10. Exercises

- **Basic:** Tạo `List<String> list = Arrays.asList("Tuấn", "Lan", "Anh");`. Lệnh 1 Dòng Code: Ép Danh Sách Xếp Tên Bằng Bảng Chữ Cái Và Lật Đảo Chiều Cắm Phập Z-A Cùng Lúc. (Sử Dụng `.sort(Comparator.naturalOrder().reversed())`). 
- **Implementation:** Xây Dựng 1 Giao Diện Lọc Đơn Hàng. Có Hàm Nhét Trọng Tài Bằng Tay. Cấu Hình Nút Sort `Price_Desc_Date_Asc`. Gắn Chuỗi `.comparingDouble(o->o.price).reversed().thenComparing(o->o.date)`.
- **Refactoring:** Chửi Đồng Nghiệp Viết Đoạn If Else 30 Dòng Code Khổ Sở Trả Về Âm Dương `-1 1 0` Và Xóa Bằng Sức Lực Ép Trọng Tài 1 Dòng Siêu Mỏng Đẹp Gọn Của Java 8.

## 11. References & Cross References
- **See Also:** [87-Collections-Utility.md](87-Collections-Utility.md).
- **Prerequisites:** [89-Comparable.md](89-Comparable.md), [73-TreeMap.md](73-TreeMap.md).
- **Official Documentation:** [Comparator Javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html).
