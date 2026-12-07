```yaml
Difficulty: Expert
Prerequisites:
  - 113-Stream-API
  - 41-Iterable-and-Iterator
Estimated Reading Time: 40 min
Estimated Practice Time: 25 min
Interview Frequency: Low (Câu hỏi phân loại Senior/Architect)
Production Importance: Medium (Rất hiếm khi phải tự code, nhưng bắt buộc phải hiểu để bắt lỗi hiệu năng của Stream)
Java Version:
  - Java 8
```

# 118 - Bộ Duyệt Chẻ Nhánh (Spliterator) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Xuyên suốt chương Lập Trình Hàm, bạn chỉ toàn nghe về Stream, Lambda. Có bao giờ bạn tự hỏi: *Làm thế quái nào lệnh `parallelStream()` có thể chia nhỏ một danh sách 1 triệu phần tử ra cho 4 Thread cùng xử lý mà không bị đụng độ nhau? Ai là người đứng ra chặt cái Mảng đó làm tư?*
Câu trả lời chính là: **Spliterator (Splitable Iterator)**. Nó là người anh hùng thầm lặng đứng đằng sau chống lưng cho toàn bộ hệ sinh thái Stream.
Kết thúc bài học, bạn sẽ hiểu được cấu tạo của Cỗ máy Chẻ nhánh này, cách hàm `trySplit()` hoạt động, và tại sao ArrayList lại chạy đa luồng Stream "mượt mà" gấp hàng chục lần so với LinkedList.

## 2. Nỗi Bất Hạnh Của Kẻ Tiền Nhiệm (Iterator)

Từ Java 1.2, để duyệt danh sách, ta dùng **`Iterator`**. Nó có hàm `hasNext()` và `next()`.
- **Nhược điểm cốt tử:** Iterator là một con quái vật **Đơn luồng (Sequential)**. Nó bắt buộc bạn phải lấy từng cái một từ đầu đến cuối. Bạn không thể nói với Iterator rằng: *"Ê, lấy giùm tao nửa sau của mảng đi, để tao kêu thằng Thread khác xử lý nửa đầu!"*.
Nó mù tịt về vị trí và không thể chẻ đôi dữ liệu. Do đó, Java không thể dùng nó để xây dựng Parallel Stream. Thế là `Spliterator` ra đời.

## 3. Giải Phẫu Cỗ Máy Spliterator

Một `Spliterator<T>` có 4 vũ khí chính:

### 3.1. `tryAdvance(Consumer action)` - Nước Bước Của Kẻ Kế Nhiệm
Giống hệt `hasNext()` và `next()` gộp lại làm một.
Nếu mảng còn phần tử, nó lôi phần tử đó ra, ném vào `Consumer` xử lý, và trả về `true`. Nếu hết, trả về `false`.
*Ví dụ:* `spliterator.tryAdvance(System.out::println);`

### 3.2. `forEachRemaining(Consumer action)` - Vét Sạch
Nếu bạn lười gọi `tryAdvance` từng bước, hãy dùng hàm này. Nó sẽ duyệt sạch sành sanh những phần tử còn sót lại từ vị trí hiện tại đến cuối.

### 3.3. `trySplit()` - Nhát Kiếm Ma Thuật (Lõi của Cỗ máy)
Hàm đắt giá nhất tạo nên quyền năng của Spliterator.
- Khi bạn gọi `trySplit()`, nó cầm thanh kiếm chém Cục Dữ Liệu hiện tại ra làm đôi (Khoảng 50-50).
- Nó nhả ra 1 cái **Spliterator MỚI (Đại diện cho Nửa đầu)**.
- Cái **Spliterator CŨ sẽ thu nhỏ lại (Đại diện cho Nửa sau)**.
- Nếu cục dữ liệu đã quá nhỏ (không đáng để chẻ thêm) hoặc không thể chẻ được, nó ngậm ngùi trả về `null`.

### 3.4. `characteristics()` và `estimateSize()` - Kẻ Chỉ Điểm
Stream API cần các thông số để tối ưu trước khi chạy.
- `estimateSize()`: Dự đoán xem tôi còn phải duyệt bao nhiêu phần tử nữa. (Giúp Máy ảo chuẩn bị sẵn kích cỡ RAM).
- `characteristics()`: Nó giơ lên các Tấm Biển Báo (Cờ) để máy ảo biết mà chọn đường đi. Ví dụ:
  - `SIZED`: Báo hiệu "Tôi biết chính xác 100% độ dài mảng".
  - `SORTED`: Báo hiệu "Danh sách này đã được sắp xếp, đừng gọi lệnh Sort làm gì cho tốn CPU!".
  - `ORDERED`: "Thứ tự các phần tử cực kỳ quan trọng, đừng làm xáo trộn!".

## 4. Execution Flow (Cách Java Dựng Lên Parallel Stream)

Khi bạn gõ `list.parallelStream().forEach(...)`. Sự kiện sau diễn ra ở tầng Hầm (JVM):
1. Hàm `parallelStream()` lập tức gọi `list.spliterator()` để sinh ra Spliterator số 1 (Chứa 1.000.000 phần tử).
2. Nó kiểm tra nếu chưa đủ 4 luồng, nó gọi nhát kiếm `trySplit()`.
   - Sinh ra Spliterator 2 (500.000 phần tử đầu).
   - Spliterator 1 teo lại (500.000 phần tử sau).
3. Nó đập tiếp `trySplit()` lên cả thằng 1 và 2. Sinh ra tổng cộng 4 thằng Spliterators, mỗi thằng 250.000 phần tử.
4. Java gọi `ForkJoinPool` (Hồ bơi Đa luồng), ném 4 thằng này cho 4 con CPU Core xử lý song song bằng hàm `forEachRemaining()`.
5. Cực kỳ hoàn hảo, không có bất kỳ rủi ro Race Condition nào vì dữ liệu đã bị cưa đứt đoạn, không ai giẫm đạp lên ai!

## 5. Cuộc Đụng Độ Kinh Điển: ArrayList vs LinkedList

Tại sao người ta nói: **"Tránh dùng Parallel Stream cho LinkedList"**?

- **ArrayList (Siêu tốc độ):** Nó dựa trên một Mảng liên tục (Array). Hàm `trySplit()` của nó cực kỳ đơn giản: `chia đôi = (startIndex + endIndex) / 2`. Time Complexity O(1). Mảng bị chẻ đôi tức khắc. Parallel Stream bay như một vị thần.
- **LinkedList (Sự vô vọng):** Nó là các Node móc xích vào nhau. Để tìm được ĐIỂM GIỮA, hàm `trySplit()` BẮT BUỘC phải duyệt từng Node từ đầu `node.next.next...` cho đến khi đến giữa. Time Complexity O(N). Việc "Chẻ Đôi" còn tốn nhiều CPU hơn cả việc Xử lý! Lợi ích đa luồng bị phá nát hoàn toàn.

## 6. Interview Questions

**1. [Kiến Trúc] Spliterator sinh ra để giải quyết khuyết điểm gì của Iterator?**
- **Mục đích:** Sàng lọc kiến trúc lõi của Java 8.
- **Giải thích / Trả lời:** Iterator chỉ được thiết kế cho việc Duyệt Tuần Tự Đơn Luồng (Sequential). Nó không có khả năng nhận biết vị trí và phân chia khối lượng công việc. Spliterator (Splitable Iterator) giải quyết bằng hàm `trySplit()`. Bằng cách phân chia đệ quy tập hợp thành các tập con nhỏ hơn mà không làm xáo trộn chúng, Spliterator cho phép luồng dữ liệu (Stream) được xử lý Song Song độc lập không đụng chạm bộ nhớ.

**2. [Mã Nguồn] Hàm `trySplit()` trả về cái gì? Chuyện gì xảy ra nếu tập dữ liệu không thể phân chia được nữa?**
- **Mục đích:** Phân tích thuật toán phân tách.
- **Giải thích / Trả lời:** Nó trả về một Spliterator mới chịu trách nhiệm cho các phần tử (thường là) Nửa Đầu của tập hợp. Spliterator gốc bị co lại và quản lý các phần tử (thường là) Nửa Sau. Nếu tập dữ liệu đã quá nhỏ gọn (Chi phí cắt lớn hơn chi phí xử lý đơn luồng), hoặc bản chất cấu trúc dữ liệu không hỗ trợ chẻ đôi (Ví dụ dòng đọc File tuần tự), `trySplit()` sẽ trả về `null`. Khi nhận được null, JVM sẽ ngưng cố gắng chia luồng và xử lý nốt phần còn lại bằng luồng hiện tại.

**3. [Thực Chiến] Tôi viết Custom Spliterator cho riêng mình. Trong hàm `characteristics()`, tôi có nên trả về cờ `SIZED` không nếu tôi đang đọc dữ liệu từ một File văn bản kéo từ mạng về (Stream lines)?**
- **Mục đích:** Hiểu ý nghĩa của Metadata (Đặc tả).
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG! Cờ `SIZED` báo cho Máy ảo biết rằng kích thước dữ liệu là Tuyệt đối chính xác và có thể tính được bằng O(1) thời gian. Dữ liệu kéo từ mạng dạng Stream không ai biết bao giờ nó kết thúc (Có thể ngắt kết nối giữa chừng). Nếu bạn nói dối Compiler bằng cờ `SIZED`, hàm `.toArray()` của Java sẽ gọi cấp phát RAM cố định sai bét, dẫn tới rác bộ nhớ hoặc lỗi IndexOutOfBound.

**4. [Hiệu Năng] `HashSet` được chia nhỏ (trySplit) như thế nào? Chậm hay nhanh?**
- **Mục đích:** Khảo sát cấu trúc dữ liệu liên quan.
- **Giải thích / Trả lời:** `HashSet` được back up bởi `HashMap` đằng sau hậu trường (Một mảng các Bucket Node). Hàm `trySplit()` của nó có thể tách mảng Bucket đó ra dễ dàng (Mỗi luồng duyệt 1 nửa số lượng Bucket). Do đó hiệu năng chẻ đôi của nó nằm giữa `ArrayList` (Rất nhanh) và `LinkedList` (Rất chậm), ở mức Chấp nhận được.

## 7. Exercises

- **Basic 1:** Tạo một `List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8);`. Lấy ra `Spliterator<Integer> s1 = list.spliterator()`. Lập tức gọi `Spliterator<Integer> s2 = s1.trySplit()`. Giờ hãy gọi `s1.forEachRemaining(System.out::print)` và làm tương tự với `s2`. Giải thích kết quả in ra màn hình. (Ai chạy nửa đầu? Ai nửa sau?).
- **Implementation (Thử thách viết Spliterator):** Hãy tự tạo một Lớp `RangeSpliterator` để đẻ ra các con số từ 1 đến 1.000.000 mà KHÔNG dùng Mảng. Constructor nhận `start` và `end`. Hàm `trySplit()` của bạn phải trả về một RangeSpliterator mới có khoảng `[start, mid]` và gán lại `start = mid + 1` cho chính mình. Trải nghiệm cảm giác được làm Kiến trúc sư xây dựng nên lõi của Máy ảo Java!

## 8. References & Cross References
- **See Also:** [113-Stream-API.md](113-Stream-API.md), [119-Parallel-Streams.md](119-Parallel-Streams.md).
- **Prerequisites:** [41-Iterable-and-Iterator.md](../05-Collections-Framework/55-Iterable.md).
- **Official Documentation:** [Interface Spliterator (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Spliterator.html).
