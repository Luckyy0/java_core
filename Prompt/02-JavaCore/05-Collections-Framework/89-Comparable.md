```yaml
Difficulty: Medium
Prerequisites:
  - OOP Interfaces
  - Java Core Data Types
Estimated Reading Time: 30 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: High (Bắt buộc phải nhúng vào Entity để dùng được TreeSet / TreeMap)
Java Version:
  - 1.2
```

# 89 - Trật Tự Bản Ngã (Comparable Interface) (Bản Bách Khoa Toàn Thư)

## 1. Purpose & Design Motivation
Khi thiết kế một Ngôn ngữ lập trình, làm sao để chiếc Máy ảo JVM biết được `String "A"` nhỏ hơn `String "B"`? Làm sao biết `Integer 5` nhỏ hơn `Integer 10`?
**Động lực thiết kế:** Ngôn ngữ Java không muốn Viết Cứng Mã Trình Dịch (Hardcode) định nghĩa lớn nhỏ cho từng Data Type. Nó đặt ra một Tiêu Chuẩn Giao Tiếp Toàn Cầu: Bất cứ Class nào sinh ra trên cõi đời này, nếu muốn "Tự mình có khả năng phân biệt Lớn/Nhỏ với đồng loại", thì Hãy Cấy Ghép (Implement) cái Lõi `java.lang.Comparable` vào cơ thể.
Nhờ sự cấy ghép này, các Class cấu trúc dữ liệu như `TreeSet`, `TreeMap`, hay Thuật toán `Collections.sort()` có thể Sắp Xếp Nhắm Mắt (Blind Sorting) bất kỳ Tập hợp Object nào mà chả cần mướn Trọng Tài Ngoài (`Comparator`). Nó gọi là **Natural Ordering (Trật tự Tự nhiên / Bản ngã)**.

## 2. Inheritance Hierarchy & Interfaces

```java
public interface Comparable<T>
```
Lưu ý kỹ: Thằng này nằm ở Package Lõi Tối Thượng `java.lang` (Chung mâm với Object, String). Nó KHÔNG thuộc gói `java.util`. Bởi vì bản chất So sánh là một Năng lực Ngôn ngữ học chứ không phải là Cấu trúc Dữ liệu.
Đa số class của Oracle (String, Date, Time, File, Integer) đều Cấy ghép cái Lõi này Sẵn trong mã nguồn.

## 3. Internal Data Structure & Memory Analysis

Hoàn toàn Không Có Cấu Trúc Data. Nhưng Sự cấy ghép của nó Ảnh Hưởng Chí Mạng Lên Cấu Trúc Mảng.
Nếu bạn Khởi Tạo `TreeSet<Student>` nhưng Lớp Student KHÔNG Có Lõi `Comparable`. Bạn Không Bị Báo Lỗi Lúc Gõ Code Compile. NHƯNG Khi Lúc Chạy (Runtime), Chạm Mảng Nó Nổ Bức Văng Exception Chết Ngay.

---

## 4. Comprehensive Initialization Rules (Các cách khởi tạo)

Bạn không khởi tạo nó trực tiếp, bạn GẮN nó vào Lớp (Entity) của bạn.

### 4.1. Cấy Ghép Mã Lõi Vào Class
```java
public class Student implements Comparable<Student> {
    public int score;

    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.score, other.score);
    }
}
```

---

## 5. Exhaustive Method Coverage (Phân tích Chuyên Sâu Từng Hàm)

Tuyệt đối tuân thủ Khế Ước Toán Học Nhị Phân Ngược của Hàm Cốt Lõi Duy Nhất.

### 5.1. Hàm Phán Quyết Sinh Tử

#### 🔥 Deep Dive: `int compareTo(T o)`
- **Signature:** `int compareTo(T o)`
- **Purpose:** Tự Đặt Mình Lên Bàn Cân Với Kẻ Khác (Thằng `o`).
- **Return Value:** 
  - **Số ÂM (< 0):** Mình (`this`) BÉ HƠN Thằng Kia (`o`).
  - **Số KHÔNG (0):** Mình BẰNG Thằng Kia.
  - **Số DƯƠNG (> 0):** Mình LỚN HƠN Thằng Kia.
- **Exceptions:** `NullPointerException` (Nếu thằng kia là Null. Theo nguyên tắc, mọi Object đều Bự Hơn Null, nhưng thường So sánh Null sẽ quăng Đứt Luồng). `ClassCastException` (So sánh Gà với Vịt).
- **Time Complexity:** O(1) Cho một phép so sánh. (Trừ so String phải lướt từng chữ O(K)).
- **Execution Flow:** So Sánh Trực Tiếp Các Thuộc Tính Của Class. 
- **Source Code Analysis:** TUYỆT ĐỐI CẤM SỬ DỤNG PHÉP TRỪ `this.id - o.id`. Lỗi Tràn Số (Integer Overflow) giống hệt với `Comparator`. Hãy Dùng Hàm Lõi Đúc Chân Không `Integer.compare()`.
- **Java Code Example:**
  ```java
  "Apple".compareTo("Banana"); // Trả về số âm, vì A đứng trước B trên Bảng Chữ Cái.
  ```

---

## 6. Internal Mechanism Rules (Quy Tắc Khế Ước Bộ Ba Ràng Buộc)

Viết hàm `compareTo()` rất dễ, nhưng nếu vi phạm **Hợp Đồng Toán Học**, Thuật Toán `Timsort` của Java sẽ nổi điên, ném Lỗi Đỏ Rực và Crash Sập Server.
1. **Phản Xứng (Symmetry):** Nếu A Cãi B là Bằng Nhau (`A.compareTo(B) == 0`), thì B Cãi A Cũng Phải Bằng Nhau (`B.compareTo(A) == 0`). NẾU A bảo A < B. Thì B phải nhận B > A. Chống chỉ định hàm viết ngáo đá phán B < A ngược.
2. **Bắc Cầu (Transitivity):** NẾU A > B VÀ B > C. THÌ HỆ QUẢ CHẮC CHẮN A > C. Nếu Coder code bậy bạ Phán A < C. Thuật toán Sort chạy Lẩn Quẩn Đâm Đầu Vào Đá.
3. **Đồng Bộ Dấu (Consistency):** NẾU A == B. THÌ A > C cũng có nghĩa B > C.

Đặc Biệt Bậc Nhất: **Khế Ước Đồng Cấp Equals**.
Quy Luật Hàng Đầu Của Coder Cứng: NẾU BẠN OVERRIDE `compareTo()` ĐỂ TRẢ VỀ `0` (Hòa Nhau). THÌ ĐỒNG THỜI HÀM `equals()` CŨNG PHẢI TRẢ VỀ `true`.
Tại sao? Bởi Vị Thần Chết Gọi Tên Bạn Ở `TreeSet`. HashSet bắt Trùng bằng `equals()`, nhưng TreeSet bắt Trùng bằng `compareTo()==0`. Nếu Hai Hàm Này Mâu Thuẫn Chỏi Nhau, Dữ liệu nhét vào 2 Lõi Set Sẽ Không Tương Thích Nhau ➔ Lỗi Bug Mịt Mù Khó Sửa Nhất.

---

## 7. Performance Analysis Rules

| Mức Độ Cấu Trúc | Cách So Sánh Tốc Độ CPU Khuyên Dùng |
|-----------------|-------------------------------------|
| Kiểu Nguyên Thủy Số Học (int, long)| `Integer.compare(this, o)` (Không dùng Trừ Ngang). **Rất Nhanh.** |
| Kiểu Số Thực Phân Nguyên (double) | `Double.compare(this, o)` (Chống Lỗi Âm Vô Cực -0.0). |
| Kiểu Chuỗi Chữ (String) | `this.name.compareTo(o.name)` (Rất Chậm Vì Phải Quét Hết Chữ Cái) |

---

## 8. Version Evolution Rules
- **JDK 1.2:** Bắt Đầu Kỷ Nguyên Generic Đóng Khuôn Đối Tượng `java.lang.Comparable`. Thổi Hồn Cho Lớp `Arrays.sort()`.

---

## 9. Interview Questions

**1. [Deep] Trình bày sự khác biệt giữa hai đối thủ `Comparable` (Bộ So Sánh Bản Ngã) và `Comparator` (Trọng Tài Ngoại Vi)? Tại sao Java lại cần tận 2 Giao diện?**
- **Mục đích của câu hỏi:** OOP Design Pattern Strategy.
- **Giải thích / Trả lời:** `Comparable` Cấy Lõi Vô Máu Thịt của Object. Quyết định Vận Mệnh Mặc Định 1 Đường Duy Nhất Của Thực Thể Đó (Natural Ordering). Khuyết Điểm Lớn Nhất là Nó Bắt Đóng Chết Mã Nguồn Lớp Gốc (Bắt sửa Code Class).
`Comparator` Là Lính Đánh Thuê Bên Ngoài (Strategy Pattern). Bạn Xây 1 Lớp Khác, Không Đụng 1 cọng Lông Class Gốc. Ưu Điểm Tuyệt Đỉnh Là Có Thể Chế Ra 100 Bộ Luật Sắp Xếp Khác Nhau Dùng Theo Ngữ Cảnh Bất Kỳ Mà Không Thay Đổi Bản Chất Data. Java cần Cả 2 Để Phục Vụ Logic Cốt Lõi Và Logic Ứng Dụng Động Dẻo.

**2. [System Design] Bạn code hệ thống Hẹn Hò Tinder Đẩy Học Sinh Giỏi Lên Đầu. Bạn Cắm `Comparable` Vô Bụng Học Sinh, Code: `return o.score - this.score` (Đổi Ngược Dấu Để Lên Top). Đi Code Review bị Senior Chửi Thấy Mặt. Lỗi Sai Bắt Nguồn Từ Đâu?**
- **Mục đích của câu hỏi:** Tràn Số Lõi.
- **Giải thích / Trả lời:** Trừ Ngu Nghếch Văng Lỗi Tràn Dấu Integer Overflow. Nếu Số Âm Phép Trừ Khủng Sẽ Chạm Mức Lùi Vô Hình Thành Số Dương! (VD 2 Tỷ Bị Trừ Gấp -2 Tỷ Ra Âm Thành Lộn Số). Để Phục Vụ Nhu Cầu Lật Lọng Từ To Tới Nhỏ. CODE CHUẨN: Dùng hàm An Toàn Mặc Định Trọng Tài: `return Integer.compare(o.score, this.score);` (Đảo Dấu Bến Kẻ). Đừng Sáng Tạo Toán Cấp 1!

**3. [Troubleshooting] 1 Coder Tạo Tập `TreeSet<Item>` Đẩy Vào. Nhưng Chạy Ứng Dụng Thì Nổ Băng 1 Dòng Exception Đỏ Máu `java.lang.ClassCastException: Item cannot be cast to java.lang.Comparable`. Dù Anh Ta Chả Viết Bất Kỳ Hàm So Sánh Nào Lên Object Lẫn Lên TreeSet Cả. Tại Sao Lại Phán Lỗi Đúc Khuôn Cast?**
- **Mục đích của câu hỏi:** Cơ Chế Blind Cast Ẩn Của Cây Đỏ Đen.
- **Giải thích / Trả lời:** Lõi của `TreeSet` Lúc Bạn Ném Đồ Vào (`add(e)`), Nó Bắt Buộc Phải Chạy Dò Đỉnh Cây Từ Gốc Root Rẽ Trái Hay Phải. Lúc Dò Nó Trơ Trẽn Bốc Ép (Cast Ngầm): `((Comparable<? super K>)k).compareTo(t.key)`. Lệnh Cast Này Dùng Lực Mạnh Ép Bạn Phải Có Lõi Sẵn, Nếu Bạn Không Cấy Lõi Comparable ➔ Sập Nổ Máy Ép, Quăng Lỗi Exception Bể Mặt! Khắc Phục Bằng Cách Gắn Lõi Vô Lớp Tự Sinh.

**4. [Basic] Hàm `compareTo()` của Class Enum Phán Lên Lớn Nhỏ Dựa Trọng Số Nào? Mã ASCII Chữ Cái Hay Gì Khác?**
- **Mục đích của câu hỏi:** Lõi Enum Hierarchy.
- **Giải thích / Trả lời:** Dựa Theo Thứ Tự Khai Báo Đầu Từ Trên Trực Chuyển Đuôi Bằng Bộ Chỉ Mục `ordinal()`. Ai Bị Khai Báo Viết Dòng Trước Cấp, Thằng Đó Nhỏ Hơn. MONDAY Nhỏ Hơn TUESDAY Khác Xa ASCII. Mọi Enum Được Lắp Sẵn `Comparable` Tận Cổ Họng Lúc Máy Ảo Gen Code.

**5. [System Design] Có Khuyến Cáo Sửa Đổi Khế Ước Bằng Nhau Giữa CompareTo Bị Lệch So Với Cân Bằng Của Equals Không?**
- **Mục đích của câu hỏi:** Tách Biệt Lọc Trùng.
- **Giải thích / Trả lời:** KHÔNG. Oracle khuyên Chữ Đỏ Cực Kì Khắt Khe. (strongly recommended, but not strictly required). Đã `x.compareTo(y) == 0` Thì Cắn Lưỡi Đảm Bảo Cho Tôi `x.equals(y) == true`. Bằng Lệnh Khác Đi, Cái Máng Lợn Của Mảng Dọn Băm HashMap Hoạt Động Điên Cuồng Khác Bọn Sắp Xếp Dây Chuyền Hủy Hoại Data Xếp Loại Logic Toán Ứng Dụng.

## 10. Exercises

- **Basic:** Tạo `Employee` (Age). Lắp lõi `implements Comparable<Employee>`. Ép Huyết Hàm Cân Code Phân Tích Tuổi Tuổi Thơ Bằng `Integer.compare()`.
- **Implementation:** Viết Hệ Thống Trọng Lực Kép (Sort Lồng Nhiều Tầng Xích). Trưởng Phòng Hơn Nông Dân, Cùng Cấp Bậc Thì Kèn Nhau Chấm Lương Tỷ Giá. Ở Hàm Cân Chỉ Cần Lắp Vòng Trả Trọng Trí: `int rs = Cấp.compare(); if (rs == 0) return Lương.compare(); return rs;` Lưới Sort Tuyệt Phẩm Xuyên Dọc Đáy Hàng.
- **Refactoring:** Chửi Đồng Nghiệp Đạp Thẳng Mặt Đem Object Nhúng Lỗi Tè Le Tràn Phép `return a.id - b.id;`. Ép Nó Gõ `Double.compare` Chuẩn Cắn Sắt.

## 11. References & Cross References
- **See Also:** [88-Comparator.md](88-Comparator.md), [69-TreeSet.md](69-TreeSet.md).
- **Prerequisites:** [48-Equals-HashCode.md](48-Equals-HashCode.md).
- **Official Documentation:** [Comparable Javadoc](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
