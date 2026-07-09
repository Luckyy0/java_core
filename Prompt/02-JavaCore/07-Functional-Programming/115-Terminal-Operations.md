```yaml
Difficulty: Medium
Prerequisites:
  - 113-Stream-API
  - 114-Intermediate-Operations
  - 112-Optional
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Extreme (Kích hoạt toàn bộ hệ thống Stream)
Java Version:
  - Java 8
```

# 115 - Thao Tác Kết Thúc (Terminal Operations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Thao tác Trung gian (Intermediate) là những bản thiết kế nằm trên giấy, thì **Thao tác Kết thúc (Terminal Operation)** chính là Nút Nhấn Khởi Động Động Cơ. Không có nó, không một giọt nước nào chảy qua ống, không một dòng code nào được chạy.
Mọi Thao tác Kết thúc đều mang sứ mệnh Tự Sát: Khi nó chạy xong, nó xé toạc toàn bộ đường ống, đóng vĩnh viễn Stream, và ném ra kết quả cuối cùng (Có thể là 1 con số, 1 cái List, 1 đối tượng, hoặc chả ném ra gì cả).
Kết thúc bài học này, bạn sẽ nắm bắt toàn bộ các công cụ thống kê (Min, Max, Reduce), các công cụ ngắt mạch (Match, Find) và khởi động cho nghệ thuật Gom nhóm Dữ liệu (Collect).

## 2. Nhóm 1: Kiểm Tra Nhanh Ngắt Mạch (Matching - Short Circuiting)

Nhóm này không cần phải quét toàn bộ Stream. Nếu nó tìm thấy câu trả lời sớm, nó sẽ LẬP TỨC ĐÓNG CỬA (Ngắt mạch) để tiết kiệm CPU. Nó trả về `boolean`.

- **`anyMatch(Predicate)`:** "Có MỘT ĐỨA NÀO thỏa mãn không?". Gặp 1 đứa đúng -> Trả về True ngay lập tức.
- **`allMatch(Predicate)`:** "TẤT CẢ đều thỏa mãn chứ?". Gặp 1 đứa sai -> Trả về False ngay lập tức.
- **`noneMatch(Predicate)`:** "KHÔNG CÓ ĐỨA NÀO thỏa mãn chứ?". Gặp 1 đứa đúng -> Trả về False ngay lập tức.

*Ví dụ:* `boolean isAllVip = users.stream().allMatch(User::isVip);`

## 3. Nhóm 2: Tìm Kiếm (Finding - Short Circuiting)

Giống nhóm Match, tìm thấy là dừng. Vì kết quả có thể tìm không ra (Stream rỗng), nên nó luôn bọc trong chiếc hộp an toàn **`Optional<T>`**.

- **`findFirst()`:** Lấy phần tử ĐẦU TIÊN của Stream. Rất quan trọng khi Stream của bạn có tính Thứ tự (Ví dụ List).
- **`findAny()`:** Lấy phần tử BẤT KỲ. Trông có vẻ giống `findFirst`, nhưng nếu bạn bật Đa Luồng (`parallelStream`), `findAny` sẽ trả về bất cứ kết quả của Luồng nào tìm thấy trước. Tốc độ cực nhanh!

## 4. Nhóm 3: Tiêu Thụ Dữ Liệu (Consuming)

- **`forEach(Consumer)`:** Lặp qua mọi phần tử và thực hiện hành động. (Ví dụ in ra màn hình).
- **`forEachOrdered(Consumer)`:** Nếu dùng Đa Luồng (`parallel`), `forEach` sẽ in lung tung lộn xộn. `forEachOrdered` ép các luồng phải vứt kết quả ra màn hình ĐÚNG THEO THỨ TỰ ban đầu của mảng. Tốn chi phí đồng bộ bộ nhớ.

## 5. Nhóm 4: Bóp Dữ Liệu Thành 1 Cục (Reduction)

Đây là thao tác Toán học cốt lõi nhất của Lập trình Hàm. Bạn có 100 con số, bạn "Nấu (Reduce)" nó lại thành 1 con số duy nhất.

**Hàm `reduce()`** cần 2 tham số:
1. **Identity (Giá trị ban đầu):** Là con số lúc bắt đầu. (Cộng thì bằng 0, Nhân thì bằng 1).
2. **Accumulator (Hàm tích lũy - BinaryOperator):** Nhận 2 số, gộp thành 1 số.

*Ví dụ:* Tính tổng mảng:
```java
List<Integer> nums = Arrays.asList(1, 2, 3, 4);

// 0 là giá trị bắt đầu. (a, b) -> a + b là cách gộp
int sum = nums.stream().reduce(0, (a, b) -> a + b); // Kết quả 10
// Có thể viết gọn: nums.stream().reduce(0, Integer::sum);
```
*(Các hàm tiện ích sinh ra từ reduce: `count()`, `max(Comparator)`, `min(Comparator)`).*

## 6. Nhóm 5: Đóng Gói Và Xuất Xưởng (Collecting)

Thay vì bóp dữ liệu thành 1 con số Toán học (Reduce), ta bóp dữ liệu thành MỘT CẤU TRÚC DỮ LIỆU MỚI (Ví dụ: Chuyển Stream thành List, Set, Map).
- **`collect(Collector)`:** Hàm quyền năng nhất của Terminal.

*Ví dụ:*
```java
List<String> result = stream.collect(Collectors.toList());
```
*(Vì Collector vô cùng đồ sộ và ảo diệu, nó sẽ được tách ra dạy độc lập vào trọn vẹn Bài 116).*

## 7. Execution Flow (Tại Sao Gọi Là Terminal?)

Không có Terminal Operation, Trình Biên Dịch (Compiler) không hề sinh ra mã chạy cho Pipeline.
Mọi Thao tác Trung gian như `.map()` hay `.filter()` sẽ bị xóa xổ khỏi bộ nhớ nếu cuối dòng code không có `.collect()` hay `.forEach()`.
Terminal Operation trả về một KẾT QUẢ CỤ THỂ, làm đứt mạch nối dài (Fluent API) của Stream, ép chương trình quay lại với lập trình thông thường.

## 8. Time & Space Complexity
- **Time Complexity:** 
  - Các hàm ngắt mạch (`findFirst`, `anyMatch`) có độ phức tạp dao động từ `O(1)` đến `O(N)`. Cực kỳ tiết kiệm CPU.
  - Các hàm chạy hết (`reduce`, `count`, `forEach`) luôn mất `O(N)`.
- **Space Complexity:** 
  - `reduce` dùng biến tích lũy cục bộ nên tốn `O(1)` RAM. Tuyệt vời!
  - `collect` sẽ tạo ra một Collection mới nên tốn `O(N)` RAM. Tương đương kích cỡ dữ liệu đầu ra.

## 9. Interview Questions

**1. [Kiến Trúc] Trong Stream, làm sao để phân biệt giữa Thao Tác Trung Gian (Intermediate) và Thao Tác Kết Thúc (Terminal)?**
- **Mục đích:** Sàng lọc tư duy.
- **Giải thích / Trả lời:** Nhìn vào KIỂU TRẢ VỀ (Return Type). Tất cả các thao tác Trung gian LUÔN LUÔN trả về một đối tượng `Stream<T>` để cho phép Nối chuỗi tiếp (Chaining). Tất cả thao tác Kết thúc trả về các kiểu dữ liệu khác (như `void`, `boolean`, `Optional`, `List`, `long`...) và làm kết thúc chuỗi.

**2. [Mã Nguồn] Có sự khác biệt nào giữa `findFirst()` và `findAny()` không?**
- **Mục đích:** Hiểu về Đa luồng.
- **Giải thích / Trả lời:** Trong luồng đơn (Sequential Stream), cả hai hầu như giống hệt nhau (đều trả về phần tử đầu tiên). Tuy nhiên, trong Đa luồng (Parallel Stream), `findFirst()` bị ÉP BUỘC phải đồng bộ hóa các Thread để tìm ra chính xác phần tử đứng ở vị trí số 0 của mảng gốc. Rất chậm! Ngược lại, `findAny()` cho phép các Thread chạy tự do, Thread nào tìm thấy kết quả trước thì nó nhặt luôn kết quả đó (Kết quả là hên xui tùy Thread). Cực nhanh!

**3. [Thực Chiến] Tại sao hàm `max()` và `min()` của Stream lại trả về `Optional` thay vì trả về luôn giá trị?**
- **Mục đích:** Hiểu về sự an toàn (Type Safety).
- **Giải thích / Trả lời:** Vì Stream CÓ THỂ RỖNG. Nếu mảng đầu vào không có gì, hoặc bị `filter()` chém rụng hết phần tử, Stream sẽ rỗng. Lúc này máy không thể biết giá trị Lớn nhất của một tập hợp không tồn tại là số mấy (Nếu tự trả về 0 sẽ sai logic Toán học). Trả về `Optional.empty()` là cách phản ánh toán học chân thực nhất, ép Developer phải xử lý trường hợp rỗng.

**4. [Gotcha] Đoạn code này in ra gì? Tại sao?**
```java
List<String> list = Arrays.asList("A", "B", "C");
list.stream().peek(System.out::print);
```
- **Mục đích:** Bẫy lười biếng.
- **Giải thích / Trả lời:** KHÔNG IN RA BẤT CỨ THỨ GÌ! `peek` là hàm Trung gian. Code này THIẾU hàm Kết thúc (Terminal Operation). Vì thiếu Nút bấm, Băng chuyền không hoạt động. Sự lười biếng của Stream đã dọn dẹp dòng lệnh này. Phải thêm `.count()` hoặc đổi `peek` thành `forEach`.

**5. [Khái Niệm] Hàm `reduce(0, (a,b) -> a+b)` hoạt động theo cơ chế nào? Biến `a` và `b` đại diện cho cái gì?**
- **Mục đích:** Thử thách khả năng tự viết vòng lặp tích lũy.
- **Giải thích / Trả lời:** Khởi đầu, `a` chính là Identity (0). Nó nhận phần tử đầu tiên của Stream làm `b`. Sau đó cộng lại ra kết quả mới. Ở các vòng lặp tiếp theo, **`a` biến thành CỤC TÍCH LŨY (Kết quả của lần cộng trước đó)**, còn `b` tiếp tục nhận phần tử tiếp theo của Stream. Quá trình tiếp diễn nhồi nhét đến khi Stream cạn kiệt. Cuối cùng nhả ra cục `a` siêu to khổng lồ.

## 10. Exercises

- **Basic 1:** Cho 1 mảng số nguyên. Hãy viết hàm `anyMatch` kiểm tra xem có số nào chia hết cho 5 không (Trả về boolean). In ra.
- **Implementation (Reduce nâng cao):** Cho `List<String> words = Arrays.asList("Java", "Stream", "API");`. Hãy dùng lệnh `reduce` để nối 3 từ này thành 1 câu hoàn chỉnh cách nhau bởi dấu phẩy `"Java, Stream, API"`. (Gợi ý: Dùng quá tải 1 tham số `.reduce((a, b) -> a + ", " + b)` và nhớ nó sẽ trả về `Optional<String>`).
- **Short-Circuit Test:** Cố tình tạo 1 Infinite Stream (Dòng vô hạn) bằng lệnh `Stream.iterate(1, n -> n+1)`. Đừng gọi `limit`. Hãy thử gọi hàm `findFirst()` lên Stream vô hạn này. Nó có bị treo máy không? (Trả lời: KHÔNG. Vì `findFirst` ngắt mạch siêu tốc, nó chỉ lấy số 1 rồi sập nguồn Stream luôn).

## 11. References & Cross References
- **See Also:** [114-Intermediate-Operations.md](114-Intermediate-Operations.md), [116-Collectors.md](116-Collectors.md).
- **Prerequisites:** [113-Stream-API.md](113-Stream-API.md), [112-Optional.md](112-Optional.md).
- **Official Documentation:** [Stream API - Terminal Operations (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html).
