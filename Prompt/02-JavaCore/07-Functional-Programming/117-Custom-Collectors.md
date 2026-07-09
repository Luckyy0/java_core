```yaml
Difficulty: Expert
Prerequisites:
  - 116-Collectors
  - 119-Parallel-Streams (Khái niệm cơ bản)
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: Low (Chỉ dành cho phỏng vấn Senior/Architect)
Production Importance: Medium (Đa số dùng hàm có sẵn là đủ, nhưng khi cần tối ưu cực hạn thì phải tự viết)
Java Version:
  - Java 8
```

# 117 - Tự Tạo Bộ Thu Thập (Custom Collectors) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Lớp `Collectors` cung cấp cho bạn khoảng 40 hàm thu thập dữ liệu có sẵn. Vậy nếu Sếp yêu cầu bạn: *"Hãy gom nhóm tất cả nhân viên theo độ tuổi, sau đó đóng gói kết quả vào một cái `ImmutableMap` của thư viện Google Guava, đồng thời tính luôn độ lệch chuẩn (Standard Deviation) tiền lương của bọn họ trong quá trình gom"* thì bạn làm thế nào?
Đó là giới hạn của API có sẵn. Lúc này, bạn phải tự chế tạo vũ khí cho riêng mình.
Bằng cách implement giao diện `Collector<T, A, R>`, bạn sẽ tự tay ráp nối 4 cái bánh răng (Supplier, Accumulator, Combiner, Finisher).
Kết thúc bài học, bạn sẽ rũ bỏ được chiếc áo "người dùng API" để thăng cấp lên hàng "kiến trúc sư lõi", hiểu tường tận cách Máy Ảo Java đập vỡ Stream ra thành nhiều luồng và ráp lại như thế nào trong Parallel Stream.

## 2. Giải Phẫu Interface `Collector<T, A, R>`

Để chế tạo 1 Cỗ Máy Thu Thập, bạn cần định nghĩa 3 Kiểu Dữ Liệu:
- **`T` (Type):** Kiểu dữ liệu của các phần tử trôi vào đường ống (Vd: `String`).
- **`A` (Accumulator Type):** Chiếc túi Trung gian đựng dữ liệu tạm thời (Vd: `ArrayList` rỗng).
- **`R` (Result Type):** Món hàng Đóng Gói cuối cùng giao cho khách (Thường thì A và R giống nhau).

Cỗ Máy của bạn bắt buộc phải có 5 cái bánh răng (5 Methods):

### 2.1. `supplier()` - Xưởng cấp Túi Rỗng
- **Nhiệm vụ:** Tạo ra một Cấu Trúc Dữ Liệu TRỐNG để chứa đồ. Mỗi Thread khi chạy sẽ được phát 1 cái túi này.
- **Ví dụ trả về:** `() -> new ArrayList<>()`.

### 2.2. `accumulator()` - Cánh Tay Robot Nhồi Dữ Liệu
- **Nhiệm vụ:** Bắt lấy phần tử T từ Stream, và NHÉT NÓ (Đột biến) vào trong cái Túi A.
- **Ví dụ trả về:** `(list, item) -> list.add(item)`.

### 2.3. `combiner()` - Kẻ Hợp Thể (Chỉ dùng cho Đa Luồng)
- **Nhiệm vụ:** Nếu bạn chạy `parallelStream()`, Java sẽ tách ra làm 4 Thread xử lý, tạo ra 4 cái Túi. Bạn phải dạy Java cách Gom 4 cái Túi đó LẠI THÀNH 1 TÚI TO NHẤT.
- **Ví dụ trả về:** `(list1, list2) -> { list1.addAll(list2); return list1; }`.

### 2.4. `finisher()` - Dây Chuyền Sơn Phủ Cuối Cùng
- **Nhiệm vụ:** Nếu cái Túi trung gian A của bạn (Ví dụ StringBuffer) KHÁC VỚI kết quả khách muốn R (Ví dụ String), bạn phải đổi dạng nó ở bước cuối cùng này. Nếu A và R giống nhau, chỉ việc trả lại y nguyên (gọi là Identity).
- **Ví dụ trả về:** `buffer -> buffer.toString()`.

### 2.5. `characteristics()` - Khai Báo Tính Năng (Tối ưu hóa JVM)
- Báo cáo với Trình biên dịch xem Cỗ Máy của bạn có Đặc điểm gì để nó tối ưu:
  - `CONCURRENT`: Bộ tích lũy (Accumulator) có hỗ trợ gọi cùng lúc từ nhiều luồng (Ví dụ `ConcurrentHashMap`).
  - `UNORDERED`: Cỗ máy của tôi không quan tâm thứ tự phần tử trước sau.
  - `IDENTITY_FINISH`: Túi A chính là Kết quả R. (Trình biên dịch sẽ bỏ qua bước gọi hàm `finisher()`).

## 3. Chế Tạo Cỗ Máy Thực Tế (Bằng Factory `Collector.of()`)

Bạn KHÔNG CẦN phải tạo ra 1 Lớp (Class) mới implements `Collector`. Lớp API đã tặng cho bạn 1 hàm Factory `Collector.of()` tiện lợi để nhét Lambda vào.

*Bài toán: Gom String vào một cái Mảng Bất Biến (Guava ImmutableList)*

```java
Collector<String, List<String>, ImmutableList<String>> toImmutableList = Collector.of(
    // 1. Supplier (Cấp túi rỗng)
    ArrayList::new,
    
    // 2. Accumulator (Nhồi dữ liệu)
    List::add,
    
    // 3. Combiner (Gộp 2 túi lúc đa luồng)
    (left, right) -> { left.addAll(right); return left; },
    
    // 4. Finisher (Sơn vỏ: Chuyển ArrayList -> ImmutableList)
    ImmutableList::copyOf,
    
    // 5. Characteristics (KHÔNG có IDENTITY_FINISH vì R khác A)
    // Để trống
);

// SỬ DỤNG
ImmutableList<String> result = stream.collect(toImmutableList);
```

## 4. Execution Flow (Luồng Chạy Đa Luồng - Bí Ẩn Combiner)

Tại sao lại có hàm `combiner()`?
Khi bạn chạy luồng Đơn (`stream()`), Hàm Combiner KHÔNG BAO GIỜ bị gọi. Túi Supplier chỉ được sinh ra đúng 1 lần và truyền tay từ đầu đến cuối cho Accumulator nhét đồ.
Khi bạn chạy Đa luồng (`parallelStream()`), Dữ liệu (1000 phần tử) bị chẻ làm 4 mảng con.
- 4 Thread được bật lên.
- Gọi Supplier **4 LẦN** (Đẻ ra 4 cái Túi List độc lập).
- 4 Accumulator cắm đầu nhồi đồ vào 4 cái túi riêng biệt (Tránh đụng độ Race Condition ngầm).
- Khi 4 Thread làm xong, Máy ảo kích hoạt hàm **Combiner 3 LẦN** (Gộp 2 túi làm 1, rồi gộp tiếp làm 1) thành 1 CÁI TÚI DUY NHẤT.

## 5. Time & Space Complexity (Tối Ưu Qua Custom Collector)

Bằng cách viết Custom Collector, bạn có quyền kiểm soát 100% tài nguyên Hệ thống.
- **Space Complexity:** Bạn có thể tự cấp phát `ArrayList(10000)` trong Supplier nếu biết trước kích cỡ dữ liệu, chống lại hiện tượng Mảng tự động nở (Re-allocate) tốn RAM của lệnh `Collectors.toList()` mặc định. Cực kỳ tối ưu cho bộ nhớ cực lớn!
- **Time Complexity:** Bạn có thể tích hợp 3 tính toán (Vừa tìm Max, Vừa tính Tổng, Vừa phân nhóm) VÀO TRONG CÙNG 1 VÒNG ACCUMULATOR. Thời gian chạy giữ mức `O(N)` hoàn hảo thay vì phải duyệt stream nhiều lần.

## 6. Interview Questions

**1. [Kiến Trúc] Lớp `Collector` hoạt động dựa trên 3 Generic Types `<T, A, R>`. Hãy giải thích ý nghĩa của A và R, tại sao phải tách ra làm 2 cái riêng biệt?**
- **Mục đích:** Sàng lọc kiến trúc lõi.
- **Giải thích / Trả lời:** `A (Accumulator)` là kiểu dữ liệu vùng đệm, `R (Result)` là kiểu dữ liệu đầu ra cuối cùng. Bắt buộc phải tách ra vì nhiều trường hợp, cấu trúc xài ở hậu trường khác xa với kết quả khách muốn. Ví dụ khi bạn Nối Chuỗi (`joining`), A phải là `StringBuilder` (Vì nó Mutable, cộng chuỗi siêu nhanh, tốn O(N)), còn kết quả R khách hàng nhận được phải là `String` (Vì String là Immutable an toàn). Hàm Finisher sẽ đóng vai trò chuyển A -> R.

**2. [Mã Nguồn] Trong các cỗ máy (Collector) mặc định, `Collectors.toList()` có Đặc tính (Characteristics) là `IDENTITY_FINISH` không? Nghĩa là gì?**
- **Mục đích:** Đánh giá hiểu biết sâu về Flag Tối ưu hóa.
- **Giải thích / Trả lời:** CÓ. Nghĩa là cái vùng đệm trung gian (ArrayList) cũng chính là món đồ sẽ nhả ra cho Khách (List Interface). Bằng cách khai báo cờ `IDENTITY_FINISH`, Máy ảo Java sẽ tối ưu hóa tốc độ bằng cách Bỏ Qua (Skip) bước gọi hàm Finisher ở cuối. Nó cầm luôn cái Túi A đập vào mặt Khách.

**3. [Đa Luồng] Tôi viết một Custom Collector. Tôi không hề viết hàm Combiner (hoặc để nó quăng lỗi Unsupported). Code của tôi chạy trơn tru. Nhưng đến 1 ngày code nổ tung đứt gãy. Tại sao?**
- **Mục đích:** Nhấn mạnh nguy cơ của việc bỏ quên Combiner.
- **Giải thích / Trả lời:** Chắc chắn đồng nghiệp của bạn vừa đổi từ `stream()` sang `parallelStream()`. Trên luồng đơn, hàm Combiner vĩnh viễn không bị gọi nên bạn chạy mượt mà. Đa luồng bật lên, hệ thống chia nhỏ mảng và cầu cứu Combiner để ráp tụi nó lại. Nếu bạn không implement nó đàng hoàng, Stream Đa Luồng của bạn sẽ sụp đổ hoàn toàn.

**4. [Hiệu Năng] Tôi xài Custom Collector và gắn cờ `CONCURRENT`. Thế là chỉ có 1 cái Túi (Supplier) được tạo ra chia sẻ chung cho mọi Thread. Có gì sai sót không?**
- **Mục đích:** Thread-safety nâng cao.
- **Giải thích / Trả lời:** Bạn sẽ GÂY RA RÒ RỈ DỮ LIỆU NGHIÊM TRỌNG nếu cái Túi (Supplier) của bạn chỉ là `ArrayList` bình thường. Cờ `CONCURRENT` yêu cầu JVM không tạo nhiều túi riêng, mà Đâm Đồng Thời nhiều Accumulator vào cùng 1 Túi. Để dùng được cờ này, Cấu trúc dữ liệu Túi bắt buộc phải là loại Thread-Safe (Ví dụ: `ConcurrentHashMap`). Nếu không, mất dữ liệu (Race Condition) là chuyện hiển nhiên.

## 7. Exercises

- **Basic 1:** Dùng `Collector.of()` chế tạo 1 Collector có chức năng y hệt hàm `joining()`. (Supplier: `StringBuilder::new`, Accumulator: `StringBuilder::append`, Finisher: `StringBuilder::toString`). Đừng quên `Combiner`.
- **Implementation (Khó):** Đề bài: "Từ 1 Danh sách các Sinh viên, tôi muốn Gom nhóm chúng vào Set, ĐỒNG THỜI tôi muốn biết TỔNG SỐ HỌC PHÍ của tất cả chúng nó". Nếu dùng API có sẵn, bạn chỉ có thể trả ra cái Set, chả biết nhét Tổng học phí vào đâu. Hãy tự thiết kế 1 Class `ResultPack { Set<Student> set; long totalFee; }`. Sau đó viết Custom Collector để tại cái `Accumulator`, mỗi khi Add vào Set, tiện tay cộng dồn học phí luôn. Trả ra 1 đối tượng `ResultPack` duy nhất!
- **Research:** Khám phá mã nguồn của Java JDK. Nhấn Ctrl+Click vào chữ `.toList()` trong hàm `Collectors.toList()`. Nhìn xem các kỹ sư của Java đã gọi 4 cái bánh răng Supplier, Accumulator... như thế nào để tạo ra nó.

## 8. References & Cross References
- **See Also:** [116-Collectors.md](116-Collectors.md), [119-Parallel-Streams.md](119-Parallel-Streams.md).
- **Prerequisites:** [116-Collectors.md](116-Collectors.md).
- **Official Documentation:** [Interface Collector (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collector.html).
