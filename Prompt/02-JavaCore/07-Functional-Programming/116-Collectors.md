```yaml
Difficulty: Advanced
Prerequisites:
  - 115-Terminal-Operations
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: High (Tập trung vào Grouping và Partitioning)
Production Importance: Extreme (Kỹ năng bắt buộc để thao tác Report/Thống kê dữ liệu)
Java Version:
  - Java 8
  - Java 10 (toUnmodifiableList)
  - Java 16 (Stream.toList)
```

# 116 - Nghệ Thuật Thu Thập (Collectors) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Hàm `.reduce()` rất mạnh mẽ để cộng trừ nhân chia, nhưng nếu bạn dùng nó để Gom các phần tử vào một Mảng mới (ArrayList), bạn đang tự tay bóp nát hiệu năng của hệ thống vì phải liên tục tạo Mảng (Copy Mảng) ở mỗi vòng lặp.
Đó là lúc phép thuật **Mutable Reduction (Tích lũy Đột Biến)** của hàm `.collect()` tỏa sáng. Chữ "Đột Biến" (Mutable) nghĩa là nó chỉ khởi tạo đúng 1 cái ArrayList rỗng, và liều mạng nhồi nhét dữ liệu vào trong bụng cái List đó một cách cực kỳ tối ưu.
Lớp tiện ích `java.util.stream.Collectors` là kho vũ khí vĩ đại nhất của hàm này. 
Kết thúc bài học, bạn sẽ mô phỏng thành công câu lệnh `GROUP BY` thần thánh của SQL ngay trong RAM của Java, biết cách chẻ đôi mảng, nối chuỗi siêu tốc, và tính thống kê cực nhanh.

## 2. Nhóm 1: Đổ Khuôn Thành Collection Mới

Cách dùng cơ bản nhất là xả băng chuyền Stream thẳng vào một Mảng chứa.

- **`toList()`:** Đóng gói thành `List`. *(Java không hứa hẹn đây là ArrayList hay LinkedList, nhưng thực tế nó ngầm định dùng ArrayList).*
  ```java
  List<String> list = stream.collect(Collectors.toList());
  ```
  *(Từ Java 16, bạn có thể gọi siêu tắt: `stream.toList()`. Nó trả về mảng Bất biến - Immutable).*
- **`toSet()`:** Đóng gói thành `Set` (Loại bỏ các phần tử trùng lặp một cách tự nhiên).
- **`toCollection(Supplier)`:** Nếu bạn muốn CHỈ ĐỊNH ĐÍCH DANH loại Collection (Ví dụ ép nó phải là `LinkedList` hay `TreeSet`).
  ```java
  TreeSet<String> ts = stream.collect(Collectors.toCollection(TreeSet::new));
  ```

## 3. Nhóm 2: Nối Chuỗi (String Joining)

Quên `StringBuilder` hay vòng lặp cộng chuỗi cồng kềnh đi. `Collectors.joining` giải quyết gọn gàng.
Nó cực kỳ thông minh vì nó tự biết BỎ DẤU PHẨY Ở CUỐI CÙNG (Thứ mà vòng lặp for ngày xưa hay dính lỗi).

- **`joining()`:** Nối dính chùm: "ABC".
- **`joining(delimiter)`:** Nối có dấu phân cách: `Collectors.joining(", ")` -> "A, B, C".
- **`joining(delimiter, prefix, suffix)`:** Nối có bọc đầu đuôi: `Collectors.joining(", ", "[", "]")` -> "[A, B, C]".

## 4. Nhóm 3: Mô Phỏng GROUP BY của SQL (Grouping & Partitioning)

Đây là kỹ năng "Hái ra tiền" của Backend Developer khi làm tính năng Report (Báo cáo).

### 4.1. Phân mảnh (PartitioningBy)
Chia Stream thành CHÍNH XÁC 2 NHÓM (True và False) dựa trên 1 điều kiện.
*Ví dụ:* Chia nhân viên thành 2 nhóm: Trên 18 tuổi và Dưới 18. Trả về 1 cái `Map<Boolean, List<Employee>>`.
```java
Map<Boolean, List<Employee>> partitioned = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getAge() >= 18));
// Lấy nhóm người lớn: partitioned.get(true)
```

### 4.2. Gom nhóm theo Tiêu chí (GroupingBy)
Chia Stream thành vô số nhóm dựa trên 1 Đặc điểm nào đó.
*Ví dụ:* Gom nhóm Nhân viên theo Tên Phòng Ban (Department). Kết quả là `Map<String, List<Employee>>`. (Key là Tên phòng, Value là Danh sách NV phòng đó).
```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));
```

## 5. Nhóm 4: Siêu Gom Nhóm (Downstream Collectors)

Câu lệnh `groupingBy` ở trên có thể nhận THÊM một Collector thứ hai làm "Hành động tiếp theo" (Downstream). Nếu bạn không truyền gì, nó mặc định là `.toList()`.

Nhưng nếu bài toán là: **"Gom nhóm nhân viên theo Phòng Ban, NHƯNG TÔI KHÔNG CẦN DANH SÁCH NHÂN VIÊN, tôi chỉ cần ĐẾM SỐ LƯỢNG (Count) nhân viên của phòng đó thôi!"**

```java
// Ép kiểu Trả về thành Map<String, Long> (Key là Phòng, Value là Số Lượng)
Map<String, Long> headCount = employees.stream()
    .collect(
        Collectors.groupingBy(
            Employee::getDepartment,    // Tiêu chí gom nhóm
            Collectors.counting()       // Lệnh Hậu kỳ (Đếm)
        )
    );
```
*Các Lệnh Hậu kỳ đỉnh cao khác:*
- `summingInt(Employee::getSalary)`: Tổng quỹ lương của từng phòng.
- `averagingDouble(Employee::getAge)`: Trung bình tuổi từng phòng.
- `maxBy(Comparator)`: Lấy ra nhân viên Lương cao nhất của từng phòng.

## 6. Lệnh Đa Năng Bậc Nhất: Summarizing (Thống Kê Trọn Bộ)

Khách hàng muốn lấy Tổng quỹ lương, Lương trung bình, Lương cao nhất, Lương thấp nhất, Tổng số nhân viên... CÙNG MỘT LÚC! Chẳng lẽ phải duyệt Stream 5 lần?

Không, Java cung cấp lệnh **Thống Kê Sinh Tử (Summarizing)**. Nó duyệt Stream ĐÚNG 1 LẦN duy nhất và nhả ra đối tượng `IntSummaryStatistics`.
```java
IntSummaryStatistics stats = employees.stream()
    .collect(Collectors.summarizingInt(Employee::getSalary));

System.out.println("Cao nhất: " + stats.getMax());
System.out.println("Thấp nhất: " + stats.getMin());
System.out.println("Trung bình: " + stats.getAverage());
```

## 7. Execution Flow (Vì Sao Collect Gọi Là Tích Lũy Đột Biến?)

Khác với hàm `.reduce(0, (a,b) -> a+b)` mang tính Toán Học Thuần Túy (Không được thay đổi biến `a`, chỉ được tạo ra số mới).
Hàm `.collect()` là một ngoại lệ hiếm hoi của Lập trình Hàm: Nó **CỐ TÌNH ĐỘT BIẾN (Mutate)** trạng thái của hệ thống.
1. Nó tạo 1 cái Container (ví dụ ArrayList) ĐÚNG 1 LẦN.
2. Tại mỗi vòng lặp (Element), thay vì tạo ArrayList mới, nó gọi hàm `list.add(element)` để NHỒI DỮ LIỆU CƯỠNG BỨC vào cái túi đó.
3. Nhờ đột biến tại chỗ, nó xử lý hàng triệu Record mà không tạo ra rác bộ nhớ (No GC Overhead).

## 8. Interview Questions

**1. [Kiến Trúc] Khác biệt cốt lõi về Bộ Nhớ giữa `Stream.reduce()` và `Stream.collect()` khi áp dụng cho mảng String là gì?**
- **Mục đích:** Sàng lọc kỹ năng tối ưu Java.
- **Giải thích / Trả lời:** `reduce` được thiết kế để tạo ra các Đối tượng Bất biến (Immutable) mới. Nếu dùng `reduce` để nối 1 triệu chuỗi String, ở mỗi vòng lặp nó sẽ sinh ra một String MỚI (Immutable) phình to dần lên, ngốn sạch hàng GB RAM một cách lãng phí (O(N^2) time). Ngược lại, `collect` (như `joining`) dùng cơ chế Mutable Reduction. Nó khởi tạo đúng 1 đối tượng `StringBuilder`, và liên tục `.append()` dữ liệu vào đó (Đột biến tại chỗ). Chỉ tốn O(N) bộ nhớ, cực kỳ ưu việt.

**2. [Mã Nguồn] Trong Java 16, tại sao người ta lại khuyên dùng `stream.toList()` thay vì `stream.collect(Collectors.toList())`?**
- **Mục đích:** Đánh giá cập nhật công nghệ.
- **Giải thích / Trả lời:** `stream.toList()` không chỉ ngắn gọn hơn, mà nó còn tạo ra một Danh Sách Không Thể Sửa Đổi (Unmodifiable List). Nó rất tốt cho Thread-safety và triết lý Immutable. Nếu bạn cố gọi `.add()` vào mảng trả về đó, nó nổ `UnsupportedOperationException`. Trong khi `Collectors.toList()` lại lỏng lẻo hơn, trả về một `ArrayList` có thể bị người khác sửa đổi. Đồng thời, `toList()` mới cũng ít tốn RAM cấp phát bộ đệm hơn.

**3. [Thực Chiến] Tôi muốn chia Nhân viên thành 2 nhóm (Nam và Nữ). Tôi nên dùng `groupingBy(Gender)` hay `partitioningBy(isMale)`?**
- **Mục đích:** Khảo sát Phân mảnh vs Gom nhóm.
- **Giải thích / Trả lời:** Dùng CÁI NÀO CŨNG ĐƯỢC vì bài toán này tính chất nhị phân. Tuy nhiên, `partitioningBy` TỐI ƯU HIỆU NĂNG hơn. Bởi vì đằng sau hậu trường, `partitioningBy` không tạo ra HashMap tốn kém như `groupingBy`, nó luôn chỉ tạo đúng 1 mảng 2 phần tử (Một cho True, Một cho False). Truy xuất nhanh hơn và tốn ít RAM hơn.

**4. [Gotcha] Hàm `Collectors.toMap(keyMapper, valueMapper)` rất tiện. Nhưng nó sẽ văng lỗi gì nếu Mảng List gốc có chứa 2 nhân viên Trùng MÃ ID (Trùng Key)?**
- **Mục đích:** Bẫy cấu trúc dữ liệu Map.
- **Giải thích / Trả lời:** Nó sẽ văng `IllegalStateException: Duplicate key...`. Khi ép 2 phần tử có cùng Key vào 1 Map, Java không biết chọn thằng nào nên nó Nổ. Để khắc phục, bạn phải truyền vào Hàm trộn (Merge Function) tham số thứ 3: `.toMap(User::getId, u -> u, (oldValue, newValue) -> oldValue)`. Hàm này dạy Java cách hành xử: "Nếu đụng độ, giữ thằng Cũ, bỏ thằng Mới".

**5. [Cú Pháp] Ý nghĩa của Downstream Collector trong hàm `groupingBy`?**
- **Mục đích:** Tóm lược quyền năng đệ quy.
- **Giải thích / Trả lời:** Sau khi chia dữ liệu thành các "Nhóm nhỏ" (Ví dụ từng phòng ban), Downstream Collector cho phép bạn KHÔNG TRẢ VỀ CẢ CỤM LIST, mà tiếp tục Áp dụng các Phép biến đổi khác lên cái cụm List con đó (như đếm số lượng, tính tổng, lấy max). Sự kết hợp này mang sức mạnh ngang ngửa với mệnh đề Hậu SQL.

## 9. Exercises

- **Basic 1:** Cho `List<String> names = Arrays.asList("apple", "banana", "cat", "dog", "elephant")`. Dùng `groupingBy` gom các chữ cái theo "ĐỘ DÀI CỦA CHỮ" (Key là Chiều dài chữ, Value là List các chữ đó). In map ra để thấy kết quả.
- **Implementation:** Cho một mảng `List<Integer> list`. Bạn hãy chẻ đôi mảng (partitioningBy): Nhóm Số Chẵn và Nhóm Số Lẻ. Sau đó trên cái Downstream, hãy gọi hàm để TÍNH TỔNG các phần tử trong mỗi nhóm (summingInt). Cuối cùng bạn sẽ nhận được Map chứa 2 con số (Tổng chẵn, Tổng lẻ).
- **Debug:** Thử làm câu Trùng Key (Map) ở phần Phỏng vấn số 4. Tạo 2 User cố tình trùng ID là 1. Dùng `Collectors.toMap`. Thấy lỗi văng tung tóe. Cố gắng thêm biến `MergeFunction` vào tham số thứ 3 để giải quyết hòa bình xung đột.

## 10. References & Cross References
- **See Also:** [117-Custom-Collectors.md](117-Custom-Collectors.md), [115-Terminal-Operations.md](115-Terminal-Operations.md).
- **Prerequisites:** [113-Stream-API.md](113-Stream-API.md).
- **Official Documentation:** [Collectors (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html).
