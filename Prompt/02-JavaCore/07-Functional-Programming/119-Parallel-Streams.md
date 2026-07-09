```yaml
Difficulty: Advanced
Prerequisites:
  - 113-Stream-API
  - 118-Spliterator
  - Kiến thức cơ bản về Thread
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Hỏi cực nhiều về các cạm bẫy - Pitfalls khi dùng nó)
Production Importance: High (Con dao hai lưỡi: Tăng tốc cực đỉnh hoặc Sập Server tức khắc)
Java Version:
  - Java 8
```

# 119 - Dòng Chảy Đa Luồng (Parallel Streams) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước Java 8, để viết một đoạn code Đa Luồng chạy phân tán dữ liệu, bạn phải là một chuyên gia về Concurrency (Khai báo ThreadPool, chia mảng, bắt lỗi Thread-safe, gộp mảng `CountDownLatch`). Rất mệt mỏi!
Java 8 mang đến một "Nút bấm Thần thánh": **`.parallelStream()`**. Chỉ với một thay đổi dài 14 ký tự, hệ thống tự động bốc toàn bộ danh sách ném cho 8 lõi CPU xử lý cùng lúc! Tốc độ tăng gấp 8 lần. Quá ảo diệu!
Nhưng khoan đã... Nếu dễ như thế, tại sao Oracle không cho nó làm mặc định?
Vì Parallel Stream là một "Quả bom nổ chậm". Nếu bạn không hiểu Cơ chế Hồ bơi dùng chung (Common ForkJoinPool), hoặc lỡ tay nhét Gọi API / Gọi Database vào bên trong nó, Server của bạn sẽ treo cứng (Deadlock) toàn hệ thống.
Kết thúc bài này, bạn sẽ làm chủ công thức `N x Q`, biết khi nào HÃY DÙNG và khi nào TUYỆT ĐỐI TRÁNH Parallel Stream.

## 2. Kích Hoạt Động Cơ Đa Lõi

Có 2 cách để hô biến một Stream bình thường thành Đa luồng:
1. Từ Collection: `list.parallelStream().forEach(...)`
2. Đổi giữa chừng từ Stream: `list.stream().filter(...).parallel().map(...)`
*(Lưu ý: Bạn gọi `.parallel()` hay `.sequential()` nhiều lần thì cái LỆNH CUỐI CÙNG sẽ quyết định toàn bộ đường ống là Đa luồng hay Luồng đơn).*

## 3. Kiến Trúc Hậu Trường (The Common ForkJoinPool)

Ai là người thực hiện công việc song song? Java không tự nhiên đẻ ra các luồng mới cho bạn.
Đằng sau màn nhung, Parallel Stream sử dụng một Hồ Bơi Đa Luồng Mặc Định của Máy Ảo có tên là **`ForkJoinPool.commonPool()`**. (ForkJoinPool sẽ được học sâu ở bài 120).

**Kích thước của Hồ bơi này bằng bao nhiêu?**
Mặc định: Số Lượng Luồng (Threads) = **Tổng số lõi CPU của máy tính - 1** (Trừ 1 luồng chính Main Thread).
Ví dụ máy chủ của bạn có 8 Core CPU. Nó sẽ có 7 Luồng làm việc mướn.
👉 *Điểm chết người:* CÁI HỒ BƠI NÀY LÀ DÙNG CHUNG CHO TOÀN BỘ ỨNG DỤNG JVM. Tức là nếu có 2 thằng user cùng ấn Nút Tải Data. Thằng số 1 dùng Parallel Stream ngốn hết 7 luồng. Thằng số 2 dù gọi parallelStream cũng phải NGỒI XẾP HÀNG CHỜ thằng 1 chạy xong mới có luồng để xài.

## 4. Luật Bất Thành Văn: Khi Nào KHÔNG NÊN Dùng?

Hầu hết lập trình viên lạm dụng Parallel Stream đều tự tay bóp chết hệ thống của mình. Hãy nhớ 3 Vùng Cấm Địa sau:

❌ **Cấm địa 1: I/O Blocking (Gọi Database, Gọi HTTP Network)**
- *Giải thích:* Lõi CPU đang chạy cái `.map(gọi_API_mất_10_giây)`. Luồng đó của ForkJoinPool bị Treo (Block) chờ kết nối mạng 10 giây. Với máy 8 Core, nếu bạn có 7 phần tử, CẢ 7 LUỒNG CỦA MÁY ẢO BỊ TREO CHỜ. Toàn bộ các Parallel Stream khác trong Server đều sập vì cạn kiệt luồng. Chấm hết!

❌ **Cấm địa 2: Stateful & Ordered Operations (Lưu trạng thái và Bắt buộc thứ tự)**
- Nếu bạn xài `.sorted()`, `.limit(10)`, `.findFirst()`. Máy ảo tốn cực nhiều tài nguyên để Bắt ép các Luồng (đang chạy lộn xộn) phải liên lạc, đồng bộ hóa với nhau để giữ đúng Thứ tự lúc trả ra. Hiệu năng bị triệt tiêu, chạy Đa luồng còn CHẬM HƠN chạy Đơn luồng!

❌ **Cấm địa 3: Nguồn Dữ Liệu Khó Chẻ Nhánh (Poorly Splittable)**
- `ArrayList` chia đôi mất `O(1)`. Rất tuyệt để dùng Parallel.
- `LinkedList` hoặc `BufferedReader.lines()` chia đôi mất `O(N)`. Để chia nhỏ việc cho 8 thằng, Java phải chạy cong mông mới kiếm được chỗ chia. Đa luồng trở thành ác mộng.

## 5. Công Thức Kích Hoạt Vàng: N x Q

Theo Brian Goetz (Tác giả Java 8), Parallel Stream chỉ có tác dụng nếu thỏa mãn Công Thức `N * Q > 10.000`:
- **N (Number of elements):** Số lượng phần tử phải đủ lớn (Trên 10.000).
- **Q (Cost per element):** Chi phí xử lý 1 phần tử của bạn. Nếu 1 phần tử chỉ là `a + b` (nhanh mili-giây), hãy chạy luồng đơn. Nếu tính toán 1 phần tử cần Đào Hash Thuật toán mã hóa AES ngốn CPU (Lớn), thì 10 phần tử cũng nên bật Parallel.

Tóm lại: **Song Song chỉ giành cho Bài Toán Nặng về CPU (CPU-bound) tính toán số học trên Mảng Dữ Liệu lớn.** Đừng dùng cho bài toán Truyền Tải (I/O Bound).

## 6. Sát Nhân Race Condition

Chuyện gì xảy ra nếu bạn cho một biến ngoài vào Parallel Stream?
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> result = new ArrayList<>(); // 💣 Bom nổ chậm

// CHẠY ĐA LUỒNG
list.parallelStream().forEach(result::add); // Văng lỗi hoặc Sai Size
```
Vì ArrayList không phải là Thread-safe, 4 luồng cùng lúc gọi `.add()` sẽ gây ra **Race Condition** đè vỡ dữ liệu, ném ra `IndexOutOfBoundsException` hoặc mảng bị thiếu phần tử.
✅ **Cách sửa:** Không được biến đổi biến cục bộ. Hãy DÙNG `Collectors`: `list.parallelStream().collect(Collectors.toList());`. Java tự lo vụ Thread-safe lúc gom kết quả!

## 7. Time & Space Complexity
- **Time Complexity:** Nếu dùng đúng bài, Time Complexity giảm gần tương ứng với số lõi CPU: `O(N / Threads)`.
- **Space Complexity:** Có chi phí ngầm (Overhead) trong việc khởi tạo Thread, gọi `trySplit()` và gộp kết quả `combiner()`. Do đó mảng nhỏ luôn bị thiệt về RAM và CPU.

## 8. Interview Questions

**1. [Kiến Trúc] Trong một Web Server (như Spring Boot), tôi có nên đặt `parallelStream()` vào trong Controller để lấy dữ liệu từ Client xử lý nhanh hơn không?**
- **Mục đích:** Sàng lọc kỹ năng thiết kế Server Scale-able.
- **Giải thích / Trả lời:** TUYỆT ĐỐI KHÔNG! Web Server như Tomcat đã được thiết kế kiến trúc "1 Request = 1 Thread". Nghĩa là nếu có 100 User gửi Request, hệ thống đã chạy 100 Luồng Song Song (Đa luồng trên diện rộng) rồi. Nếu bên trong 1 cái Request đó bạn lại gọi `parallelStream()`, bạn đang bào mòn nốt 7 cái luồng của `Common ForkJoinPool`. Kết quả là 1 User chiếm hết CPU của máy, 99 User còn lại chết treo chờ tài nguyên. Chỉ xài Parallel cho Batch Job (Chạy tác vụ độc lập chạy nền vào ban đêm).

**2. [Mã Nguồn] `ForkJoinPool.commonPool()` có bao nhiêu Thread mặc định? Tôi có thể thay đổi số lượng đó được không?**
- **Mục đích:** Khảo sát System Configuration.
- **Giải thích / Trả lời:** Mặc định nó lấy `Số Lõi CPU - 1`. RẤT NGUY HIỂM vì nó dùng chung toàn hệ thống JVM. Bạn CÓ THỂ đổi kích thước của nó bằng cách set biến môi trường khi chạy JVM: `-Djava.util.concurrent.ForkJoinPool.common.parallelism=20`. Tuy nhiên việc này ảnh hưởng đến MỌI nơi trong App có dùng Parallel. Cách chuẩn nhất nếu muốn dùng nhiều luồng là tự khởi tạo 1 cái ForkJoinPool riêng cho mình (Bài 120).

**3. [Thực Chiến] Tôi chạy `parallelStream().forEach(System.out::print)` trên mảng `[A, B, C, D]`. Kết quả in ra luôn bị lộn xộn (VD: C, B, D, A). Làm sao để Ép nó in ra chuẩn thứ tự ABCD trên Đa Luồng?**
- **Mục đích:** Hiểu về đánh đổi Hiệu năng vs Đồng bộ.
- **Giải thích / Trả lời:** Thay vì gọi `forEach`, hãy gọi `forEachOrdered(System.out::print)`. Nó báo với Máy Ảo rằng: "Các anh cứ xử lý tính toán song song đi, nhưng đến khúc Xuất Kết Quả thì phải Xếp hàng chờ thằng số 1 xuất xong mới cho thằng số 2 xuất". Tuy giữ được thứ tự, nhưng nó làm giảm hiệu năng đa luồng.

**4. [Bẫy] Nếu tôi viết `.parallel().filter().sequential().map()`. Thì luồng này chạy Song Song hay Tuần Tự?**
- **Mục đích:** Hiểu kiến trúc chuyển đổi Luồng.
- **Giải thích / Trả lời:** Chạy TUẦN TỰ (Sequential). Trong Stream API, bạn không thể bật tắt Đa Luồng cho TỪNG Trạm (Stage) riêng lẻ. Cờ Parallelism áp dụng cho TOÀN BỘ ĐƯỜNG ỐNG, và Máy Ảo chỉ nghe theo Cờ (Khai báo) CUỐI CÙNG được gọi trong chuỗi. Do đó `.sequential()` sẽ đánh gục cờ `.parallel()` trước đó.

## 9. Exercises

- **Performance Test (Bắt Buộc):** 
  Viết 1 hàm vòng lặp tạo ra mảng chứa 1 Triệu con số nguyên ngẫu nhiên (Từ 1-100).
  Yêu cầu 1: Lọc ra các số chia hết cho 2 và in ra Tổng số lượng. (Tính bằng `.stream()`).
  Yêu cầu 2: Làm y chang nhưng tính bằng `.parallelStream()`.
  (Gợi ý: Dùng `System.currentTimeMillis()` bọc đầu cuối để đo thời gian). Mở Task Manager (Windows) xem CPU nhảy lên 100% khi chạy. So sánh số Mili-giây để thấy uy lực của Parallel (Nó sẽ nhanh gấp 4-8 lần).
- **Deadlock Trap:** Tạo một Parallel Stream 100 phần tử. Bỏ vào ruột `map` 1 lệnh `Thread.sleep(1000)` (Giả lập gọi API I/O chậm 1 giây). Chạy thử và đo xem tổng cộng nó tốn bao nhiêu giây! Chắc chắn nó sẽ lớn hơn 1 giây vì số lượng luồng bị giới hạn, các phần tử dư phải xếp hàng chờ luồng trống.

## 10. References & Cross References
- **See Also:** [120-ForkJoinPool.md](120-ForkJoinPool.md), [118-Spliterator.md](118-Spliterator.md).
- **Prerequisites:** [113-Stream-API.md](113-Stream-API.md).
- **Official Documentation:** [Parallelism (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/collections/streams/parallelism.html).
