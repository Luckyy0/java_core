```yaml
Difficulty: Medium
Prerequisites:
  - 113-Stream-API
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High (Đặc biệt là câu hỏi phân biệt map và flatMap)
Production Importance: Extreme (90% logic xử lý Data trong Java nằm ở đây)
Java Version:
  - Java 8
  - Java 9 (takeWhile, dropWhile)
```

# 114 - Thao Tác Trung Gian (Intermediate Operations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu ví Stream API là một nhà máy xử lý nước, thì các Thao tác Trung gian (Intermediate Operations) chính là những cái màng lọc, vòi chiết, và máy hâm nóng được đặt liên tiếp nhau trên đường ống. 
Đặc điểm chung lớn nhất của chúng là **Sự Lười Biếng (Lazy)** và luôn **Trả về một Stream Mới** để có thể kết nối liên hoàn (Chain).
Tuy nhiên, không phải máy móc nào cũng giống nhau. Một số máy rất nhẹ nhàng (Stateless), một số máy lại ngốn RAM khủng khiếp (Stateful). 
Kết thúc bài học này, bạn sẽ thuộc nằm lòng 5 nhóm thao tác trung gian cốt lõi, thấu hiểu bí kíp võ công "Làm phẳng" của `flatMap`, và biết cách tránh sập bộ nhớ (Out of Memory) khi dùng sai các thao tác lưu trạng thái.

## 2. Phân Loại Sống Còn: Stateless vs Stateful

Các thao tác trung gian được chia làm 2 trường phái đối nghịch nhau về mặt Kiến trúc Máy ảo (JVM):

1. **Stateless (Không trạng thái):** Ví dụ `.filter()`, `.map()`.
   - Hàm xử lý phần tử hiện tại mà KHÔNG CẦN QUAN TÂM phần tử đứng trước hoặc sau nó là gì.
   - Nó hoạt động như một cái phễu, nước chảy qua tự nhiên, bộ nhớ tốn `O(1)`. Phù hợp tuyệt đối với Đa luồng (Parallel).

2. **Stateful (Có lưu trạng thái):** Ví dụ `.sorted()`, `.distinct()`.
   - Để sắp xếp hoặc lọc trùng, Máy ảo BẮT BUỘC phải biết toàn bộ các phần tử khác. Nó hoạt động như một cái đập thủy điện: Chặn dòng nước lại, tích tụ đủ vào một hồ chứa (Buffer), xử lý xong mới xả ra.
   - Hệ lụy: Tốn RAM `O(N)`, là Kẻ thù số 1 của Infinite Stream (Stream vô hạn), làm giảm hiệu năng Đa luồng.

## 3. Nhóm 1: Lọc và Băm Nhỏ (Filtering & Slicing)

- **`filter(Predicate)` [Stateless]:** Kẻ gác cổng. Trả về `true` thì cho qua, `false` thì chặn lại.
- **`distinct()` [Stateful]:** Kẻ diệt bản sao. Chỉ cho các phần tử độc nhất đi qua (Dựa trên hàm `equals` và `hashCode` của Object). Nó phải duy trì 1 tập hợp `HashSet` ngầm để nhớ những ai đã đi qua.
- **`limit(n)` [Stateful - Short-circuiting]:** Máy chém. Chỉ cho đúng `n` phần tử đầu tiên đi qua. Xong là sập cửa đóng Stream (Cứu tinh của Infinite Stream).
- **`skip(n)` [Stateful]:** Máy nhảy cóc. Vứt bỏ `n` phần tử đầu tiên.
- **[Java 9] `takeWhile(Predicate)`:** Cửa tự sập. Cho đi qua CHỪNG NÀO ĐIỀU KIỆN CÒN ĐÚNG. Gặp thằng sai ĐẦU TIÊN là đóng luôn cửa (Nhanh hơn filter ở các mảng đã sort).
- **[Java 9] `dropWhile(Predicate)`:** Chặn chừng nào điều kiện còn đúng. Gặp thằng sai ĐẦU TIÊN thì mở cửa thả tự do toàn bộ phần còn lại.

## 4. Nhóm 2: Biến Hình & Làm Phẳng (Mapping)

Đây là chức năng quan trọng nhất của Stream: Biến A thành B.

- **`map(Function)` [Stateless]:** Một-Đổi-Một. 
  - *Ví dụ:* `users.stream().map(User::getName)` -> Đổi Stream User thành Stream String.
  - *Biến thể:* `mapToInt`, `mapToDouble` để ép về Primitive Stream nhằm tối ưu bộ nhớ.

- **`flatMap(Function)` [Stateless]:** Một-Đổi-Nhiều (Làm phẳng ranh giới).
  - *Bài toán:* Bạn có 1 List các Trường Học. Mỗi Trường Học có 1 List các Lớp. Mỗi Lớp có 1 List các Học Sinh. Làm sao lấy được toàn bộ Học sinh của tất cả các trường thành 1 List duy nhất?
  - Nếu dùng `map(Trường -> Học Sinh)`, bạn sẽ nhận được `Stream<Stream<Student>>` (Rất rối rắm).
  - Dùng `flatMap`: Nó tự động "Đập vỡ" các Stream con, lôi toàn bộ ruột bên trong gộp lại thành 1 con sông lớn duy nhất `Stream<Student>`.

## 5. Nhóm 3: Sắp Xếp (Sorting)

- **`sorted()` [Stateful]:** Tự động chặn dòng nước, yêu cầu các Object BẮT BUỘC phải tự Implement interface `Comparable`. (Nếu không sẽ văng ClassCastException).
- **`sorted(Comparator)` [Stateful]:** Chặn dòng nước, sắp xếp theo Bộ So Sánh do bạn cung cấp.
*(Lưu ý: Không bao giờ gọi `.sorted()` trên Infinite Stream, máy sẽ treo vĩnh viễn vì nó chờ hoài không hết nước để sắp).*

## 6. Nhóm 4: Rình Mò (Peeking)

- **`peek(Consumer)` [Stateless]:** Tên gián điệp. Nó lén lút copy phần tử ra cho bạn xem (để `System.out.println` debug, sửa thuộc tính), rồi tự động Vứt nguyên gốc trả lại đường ống cho chảy đi tiếp.
*(Cảnh báo: Đừng dùng peek để thay đổi trạng thái gốc của Object, hãy tôn trọng nguyên tắc Non-Mutating của Lập trình Hàm).*

## 7. Execution Flow (Luật Gộp - Loop Fusion)

Đằng sau hậu trường, JVM làm một điều ma thuật: **Gộp Vòng Lặp**.
Dù bạn viết `.filter().map().filter()`, máy ảo KHÔNG tạo ra 3 vòng lặp. Nó GỘP (Fuse) 3 lệnh đó lại thành 1 hàm khổng lồ, và chỉ tốn ĐÚNG 1 VÒNG LẶP (1 Pass) để đẩy từng cục dữ liệu qua cả 3 trạm.
Nó gọi là **Xử lý theo Chiều Dọc (Vertical Execution)** chứ không phải chiều ngang (Horizontal). 

*Lợi ích:* Một phần tử khi lọt qua `filter` sẽ lập tức nhảy sang `map` rồi văng ra Terminal. Nếu Terminal cần 1 kết quả đầu tiên (`findFirst()`), đường ống sập ngay lập tức, các phần tử còn lại không hề bị tốn CPU để xét duyệt. Cực kỳ tối ưu!

## 8. Interview Questions

**1. [Kiến Trúc] Sự khác biệt cốt lõi giữa `map()` và `flatMap()`?**
- **Mục đích:** Sàng lọc Kiến trúc. (Câu hỏi kinh điển số 1 về Stream).
- **Giải thích / Trả lời:** `map()` áp dụng ánh xạ 1-1. Nghĩa là biến 1 Object thành 1 Object. Nếu trả về cấu trúc mảng, nó sẽ sinh ra mảng lồng mảng (VD: `Stream<List<T>>`). `flatMap()` áp dụng ánh xạ 1-N. Nó yêu cầu Hàm (Function) đầu vào phải TRẢ VỀ MỘT STREAM MỚI. Sau đó, nó tự động "Đập vỡ" (Flatten) cái Stream mới đó, hút toàn bộ các phần tử bên trong đổ chung vào Stream lớn đang chạy. Kết quả là làm phẳng cấu trúc lồng nhau (Biến `Stream<List<T>>` thành `Stream<T>`).

**2. [Mã Nguồn] Tại sao gọi hàm `.distinct()` lại được coi là nguy hiểm khi xử lý Stream vô hạn (Infinite Stream)?**
- **Mục đích:** Đánh giá hiểu biết Stateful Operation.
- **Giải thích / Trả lời:** Hàm `.distinct()` là một Stateful Operation (Lưu trạng thái). Để biết phần tử hiện tại có trùng với phần tử cũ không, đằng sau hậu trường, nó duy trì một cái `HashSet`. Đối với Stream vô hạn, số lượng phần tử lọt qua cổng cứ tăng mãi tăng mãi, cái HashSet cũng phình to ra vô hạn, cuối cùng hệ thống nổ tung vì cạn kiệt RAM (OutOfMemoryError). 

**3. [Thực Chiến] Bạn có một File danh bạ chứa hàng triệu SĐT. Bạn cần in ra Log 10 số điện thoại đầu tiên thỏa mãn điều kiện bắt đầu bằng "090". Bạn nên viết `stream.limit(10).filter(s -> s.startsWith("090"))` hay ngược lại `stream.filter(...).limit(10)`?**
- **Mục đích:** Hiểu thứ tự Pipeline tác động đến Short-circuiting.
- **Giải thích / Trả lời:** PHẢI viết ngược lại: `filter().limit(10)`. Nếu bạn gọi `limit(10)` trước, Stream sẽ lấy mù quáng 10 dòng đầu tiên của File, và lỡ 10 dòng đó toàn số "098", thì qua filter bạn trắng tay. Bằng cách gọi `filter` trước, rồi chặn `limit(10)` sau, Stream sẽ lọc cho đến khi gom ĐỦ 10 số, lập tức nó Gửi Tín Hiệu Ngắt Mạch (Short-circuit). Quá trình đọc File dừng ngay lập tức. Dù file có tỷ dòng, ta cũng chỉ tốn 1 mili-giây. Sức mạnh của Pipeline!

**4. [Gotcha] Trong Java 9, tại sao lại phải đẻ thêm `takeWhile` khi đã có `filter`?**
- **Mục đích:** Hiểu tiến trình phát triển Java.
- **Giải thích / Trả lời:** `filter` RẤT NGU ngốc với các Danh sách đã được sắp xếp (Sorted). Ví dụ List chứa số [1, 2, 3, 4, 100]. Lọc bé hơn 5. `filter` lấy 1, 2, 3, 4. Khi gặp số 100, nó từ chối, nhưng nó VẪN QUÉT TIẾP hàng ngàn số đằng sau xem lỡ có ai nhỏ hơn 5 không (Tốn CPU). `takeWhile` sinh ra cho mảng đã sort. Gặp số 100 sai điều kiện? NÓ NGẮT MẠCH ĐƯỜNG ỐNG VÀ DỪNG LUÔN, không quét những đứa đằng sau nữa. Tốc độ tăng gấp ngàn lần.

**5. [Khái Niệm] Hàm `.peek()` nên được dùng để làm gì? Có nên dùng nó để sửa thuộc tính Object (ví dụ: `user.setName()`) không?**
- **Mục đích:** Tôn trọng triết lý Lập trình Hàm.
- **Giải thích / Trả lời:** `peek()` được tạo ra với mục đích duy nhất là DEBUG (Dòng lệnh in log Console để xem trước/sau khi Map thì Object ra hình gì). KHÔNG NÊN dùng nó để biến đổi State (sửa thuộc tính object). Nếu muốn sửa, hãy dùng `.map()` để tạo ra một Bản Sao (Clone) Object mới với thuộc tính mới, nhằm giữ nguyên tính Bất biến (Immutability) và Không gây Tác dụng phụ (Side Effect) của Stream.

## 9. Exercises

- **Basic 1:** Cho `List<String> names = Arrays.asList("a", "b", "c", "d", "e");`. Dùng Stream để vứt đi 1 phần tử đầu, lấy 2 phần tử tiếp theo, in hoa chúng lên, rồi gọi `forEach` in ra. 
- **Implementation (Thử thách FlatMap):** Tạo 1 lớp `Department` chứa `List<Employee>`. Tạo 3 phòng ban và đưa vào 1 danh sách. Viết 1 dòng Stream API dùng `flatMap` hút hết tất cả Employee của 3 phòng ban, sau đó dùng `map` để lôi ra Lương (Salary), và in các mức lương đó ra.
- **Tối ưu hóa:** Bạn có 1 triệu chuỗi String. Viết Pipeline lôi ra **độ dài (length)** của các chuỗi. Dùng `map(String::length)` rồi so sánh với `mapToInt(String::length)`. Bằng kiến thức về Unboxing/Boxing, hãy giải thích tại sao cách số 2 lại được ưu tiên.

## 10. References & Cross References
- **See Also:** [113-Stream-API.md](113-Stream-API.md), [115-Terminal-Operations.md](115-Terminal-Operations.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [Stream API - Intermediate Operations (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html).
