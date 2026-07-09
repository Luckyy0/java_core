```yaml
Difficulty: Medium
Prerequisites:
  - 105-Functional-Programming-Introduction
  - 107-Lambda-Expressions
  - 111-Built-in-Functional-Interfaces
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Câu hỏi kinh điển bậc nhất về Java 8)
Production Importance: Extreme (Thay thế hoàn toàn vòng lặp for trong 99% ứng dụng hiện đại)
Java Version:
  - Java 8
```

# 113 - Dòng Chảy Dữ Liệu (Stream API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước Java 8, việc lọc, sắp xếp và lấy ra danh sách tên của những học sinh thi trượt từ một Mảng (Collection) là một cơn ác mộng dài 10 dòng code (Tạo mảng rỗng -> For-loop -> If điều kiện -> Add mảng mới -> Sort). 
**Stream API** ra đời để quét sạch mớ Boilerplate đó, biến nó thành một câu lệnh trôi chảy như ngôn ngữ nói (Declarative Style).
Tuy nhiên, Stream KHÔNG PHẢI LÀ MỘT CẤU TRÚC DỮ LIỆU. Rất nhiều người nhầm lẫn nó với `List` hay `Set`. 
Kết thúc bài này, bạn sẽ hiểu thấu đáo Kiến trúc Đường ống (Pipeline) của Stream, phân biệt rạch ròi 3 giai đoạn (Nguồn - Trung Gian - Kết Thúc), nguyên lý Lười Biếng (Lazy Evaluation), và tại sao một Stream xài xong lại bị Bốc Hơi vĩnh viễn.

## 2. Anatomy of a Stream Pipeline (Giải Phẫu Đường Ống)

Stream API hoạt động giống như một **Dây chuyền sản xuất ở nhà máy**. Một hệ thống Stream luôn bao gồm ĐÚNG 3 GIAI ĐOẠN nối tiếp nhau:

```text
Nguồn (Source)  ----->  Nhiều Thao Tác Trung Gian (Intermediate)  ----->  1 Thao Tác Kết Thúc (Terminal)
```

1. **Khởi nguồn (Source):** Đưa nguyên vật liệu vào băng chuyền. (Ví dụ: Từ 1 `List`, 1 `Array`, hoặc từ hàm tạo ngẫu nhiên).
2. **Khâu Trung Gian (Intermediate Operations):** Là những trạm kiểm định. (Lọc `filter`, Biến đổi `map`, Cắt bớt `limit`). Đặc điểm: Các trạm này nhận Stream, và Trả Về Lại Chính Stream đó để truyền đi tiếp.
3. **Khâu Đóng Gói (Terminal Operation):** Nhấn nút kích hoạt cả dây chuyền chạy. Lấy sản phẩm cuối cùng ném ra ngoài (Thành 1 `List` mới, hoặc Đếm số lượng, hoặc In ra màn hình). Đặc điểm: Trả về kết quả thực tế (Non-stream).

## 3. Core Concept (Sự Khác Biệt Giữa Stream & Collection)

Đừng nhầm lẫn! Dù Stream thường được tạo ra từ List, nhưng:
- **Collection (Như List, Set):** Là kho chứa (Storage). Nó tập trung vào việc **Lưu trữ dữ liệu trong bộ nhớ (RAM)**.
- **Stream:** Là một công cụ Tính toán (Computation). Nó **KHÔNG LƯU GIỮ BẤT KỲ DỮ LIỆU NÀO**. Nó chỉ lấy dữ liệu từ Kho, đẩy qua Ống nước, xử lý, rồi cho ra ngoài.
- **Tính Bất Biến (Non-Mutating):** Gọi Stream không bao giờ làm thay đổi List gốc ban đầu. Nó luôn trả về 1 List kết quả mới.
- **Lặp Nội Bộ (Internal Iteration):** Ở List, bạn dùng vòng lặp `for` để tự lấy từng phần tử ra (External). Ở Stream, bạn chỉ đưa lệnh cho Stream, nó sẽ TỰ DUYỆT (Internal) và bạn không cần quan tâm nó duyệt ra sao (đây là tiền đề để nó có thể chia nhỏ dữ liệu chạy song song đa luồng).

## 4. Đặc Điểm Sống Còn: Sự Lười Biếng (Lazy Evaluation)

Đây là phép thuật mạnh nhất của Stream.
Các Thao Tác Trung Gian (như `.filter()`, `.map()`) có tính chất **Cực Kỳ Lười Biếng**. Khi bạn gọi chúng, CHÚNG KHÔNG LÀM GÌ CẢ. Chúng chỉ âm thầm "Ghi chép" lại các công thức toán học vào một quyển sổ.
Chỉ đến khi nào bạn gọi **Hàm Đóng Gói Cuối Cùng (Terminal Operation - như `.collect()` hay `.count()`)**, toàn bộ hệ thống mới bừng tỉnh, và dữ liệu bắt đầu bị hút qua đường ống.

*Ví dụ:*
```java
Stream<String> stream = list.stream().filter(s -> {
    System.out.println("Đang lọc: " + s); 
    return s.startsWith("A");
});
// Đến dòng này, MÀN HÌNH KHÔNG HỀ IN RA CÁI GÌ CẢ! (Sự Lười biếng)

long count = stream.count(); 
// ĐẾN ĐÂY, máy mới chạy và màn hình mới in ra.
```

## 5. Đặc Điểm Chết Người: Chỉ Được Dùng 1 Lần (Consumable)

Giống như dòng chảy của một con sông, nước đã chảy qua thì không thể chảy ngược lại. 
MỘT KHI BẠN ĐÃ GỌI HÀM TERMINAL (Hàm đóng gói kết thúc), Băng chuyền Stream bị XÉ BỎ. Bạn không thể sử dụng lại biến Stream đó nữa.

```java
Stream<String> stream = list.stream();

// Lần 1: Gọi hàm kết thúc
stream.forEach(System.out::println); 

// Lần 2: Cố tình gọi tiếp hàm kết thúc trên CÙNG 1 biến stream
long size = stream.count(); // 💥 BÙM! LỖI IllegalStateException!
```
*Thông báo lỗi văng ra sẽ là:* "Stream has already been operated upon or closed". (Stream đã bị đóng). Muốn đếm, phải khởi tạo `list.stream()` lại từ đầu!

## 6. Các Cách Khởi Tạo Stream (Source Generation)

Không chỉ `List.stream()` mới tạo được Stream.
- **Từ Mảng tĩnh:** `Arrays.stream(myArray)`
- **Từ Các phần tử rời rạc:** `Stream.of("A", "B", "C")`
- **Tự sinh vô hạn (Infinite Stream):**
  - Dùng Supplier: `Stream.generate(Math::random)` (Sinh số vô hạn).
  - Dùng Vòng lặp: `Stream.iterate(1, n -> n + 1)` (Tạo chuỗi 1, 2, 3, 4...).
  *(Lưu ý: Nếu tạo vô hạn, hãy nhớ gắn thêm hàm chặn `.limit(10)` để không bị tràn RAM).*
- **Primitive Stream:** Để chống tốn RAM tạo Hộp (Auto-boxing), luôn ưu tiên dùng `IntStream.range(1, 100)` thay vì `Stream<Integer>`.

## 7. Time & Space Complexity (Stream vs For-loop)

- **Time Complexity:** 
  - Về mặt thuật toán: Nếu dữ liệu Nhỏ (dưới 10.000 phần tử), Stream chạy **CHẬM HƠN** vòng lặp `for` thông thường khoảng 2-3 lần (Vì overhead của việc tạo đối tượng Pipeline, gọi Lambda invokedynamic). 
  - Nếu dữ liệu Rất lớn (hàng triệu) và dùng `parallelStream()`, Stream Nhanh Hơn vượt trội (Nhờ đa lõi).
- **Space Complexity:** Khá tốn kém so với For-loop. Việc tạo ra chuỗi pipeline tiêu tốn Object Reference. Hàm Terminal sẽ cấp phát một cấu trúc Collection mới (như List) để chứa kết quả. Tránh dùng Stream trong các Logic Game Real-time cần 60 FPS để chống giật lag do Garbage Collector.

## 8. Interview Questions

**1. [Kiến Trúc] Trong Java 8, Stream là gì? Nó khác biệt cơ bản nào với Collections (List/Set)?**
- **Mục đích:** Sàng lọc khái niệm cơ bản.
- **Giải thích / Trả lời:** Collections là Cấu trúc Lưu trữ (Storage), tập trung vào Quản lý bộ nhớ và cấp phát dữ liệu. Stream là Cấu trúc Xử lý Tính toán (Computation Pipeline), không lưu trữ bất kỳ dữ liệu nào. Collections dùng Lặp bên ngoài (External Iteration - For loop), Stream dùng Lặp nội bộ (Internal Iteration). Ngoài ra, Stream có tính lười biếng (Lazy evaluation) và chỉ được phép dùng 1 lần duy nhất (Consumable).

**2. [Mã Nguồn] "Sự lười biếng" (Lazy Evaluation) của Stream mang lại lợi ích Tối ưu hóa bộ nhớ như thế nào? (Short-circuiting)**
- **Mục đích:** Hiểu thuật toán dưới gầm.
- **Giải thích / Trả lời:** Nhờ trì hoãn thực thi đến phút chót, JVM có thể Gộp (Fusion) các trạm trung gian lại với nhau. Ví dụ: Nếu bạn có mảng 100 phần tử. Bạn gọi `.filter(điều kiện).map(biến đổi).findFirst()`.
Nếu là For-loop thông thường, người mới code có thể sẽ duyệt hết 100 cái (filter) -> ra mảng mới -> duyệt tiếp mảng mới (map) -> lấy cái đầu tiên.
Với Stream (Lazy), khi đụng hàm Terminal là `findFirst()`, nó giật ngược lại đường ống, nó kéo 1 phần tử qua màng lọc, nếu qua được, lập tức nó biến đổi map, và vứt ra luôn kết quả. Chấm dứt! 99 phần tử còn lại không hề bị chạm tới. Tiết kiệm tài nguyên tuyệt đối!

**3. [Bẫy] Tôi gọi biến `Stream<String> s = list.stream();`, tôi gọi `s.filter(...)`, sau đó `s.map(...)`, sau đó `s.count()`. Có bị lỗi "Stream closed" không? Tại sao?**
- **Mục đích:** Hiểu về Immutable Builder Pattern của Stream.
- **Giải thích / Trả lời:** SẼ BỊ LỖI! Dù filter và map là trung gian, nhưng mỗi lần gọi hàm trung gian, nó TRẢ VỀ MỘT OBJECT STREAM HOÀN TOÀN MỚI (để bọc cái cũ), và ĐÓNG cái Stream cũ lại. Khi bạn dùng cùng 1 biến `s` để gọi tiếp `s.map()`, bạn đang gọi trên cái `s` đã bị đóng.
Cách đúng là: Nối chuỗi trực tiếp (Chain method): `list.stream().filter().map().count()`. Hoặc gán biến đè lên nhau: `s = s.filter(); s = s.map();`.

**4. [Hiệu Năng] Tôi có một mảng 10 phần tử kiểu Số Nguyên. Tôi dùng `Stream<Integer>` để duyệt nó. Một lập trình viên kỳ cựu khuyên tôi đổi sang `IntStream`. Tại sao?**
- **Mục đích:** Kiểm tra ý thức quản lý Memory Heap.
- **Giải thích / Trả lời:** `Stream<Integer>` sử dụng Object Wrapper. Nghĩa là 10 phần tử nằm rải rác trên vùng nhớ Heap, tốn quá trình Unboxing/Boxing mỗi lần làm phép toán. `IntStream` là một Primitive Stream, nó xử lý trực tiếp mảng nguyên thủy `int[]` nằm trên cấu trúc liên tục của RAM, loại bỏ hoàn toàn chi phí Object, chạy nhanh và dọn rác ít hơn cực nhiều. 

**5. [Khái Niệm] Infinite Stream là gì? Làm sao để thoát khỏi nó mà không bị treo máy (Out of Memory)?**
- **Mục đích:** Kỹ năng Stream Factory.
- **Giải thích / Trả lời:** Infinite Stream là dòng chảy tạo ra dữ liệu vô hạn (bằng cách dùng hàm tĩnh `Stream.generate` hoặc `Stream.iterate`). Máy sẽ chạy mãi mãi. Để ngăn chặn treo máy, Java cung cấp một hàm Trung gian gọi là Short-circuit (Ngắt mạch). Kinh điển nhất là hàm `.limit(N)`. Khi gặp hàm ngắt mạch, Stream chỉ lấy đủ N phần tử rồi tự động đóng đập ngăn lũ lại.

## 9. Exercises

- **Basic 1:** Cho `List<String> list = Arrays.asList("a", "b", "c")`. Viết lệnh tạo stream, nối tiếp filter lấy các chữ khác "b", và gọi hàm `.count()` xem kết quả bằng mấy. Dễ dàng đúng không?
- **Implementation (Bẫy Consumable):** Bằng đoạn List ở bài 1, hãy gán `Stream<String> str = list.stream();`. Tách ra 2 dòng code riêng biệt. Dòng 1: Gọi `str.forEach(...)`. Dòng 2: Cũng gọi lại `str.forEach(...)`. Chạy thử và chiêm ngưỡng bãi rác `IllegalStateException`.
- **Performance:** Hãy tạo một List chứa 1 Triệu con số nguyên. Dùng `System.currentTimeMillis()` đo thời gian tính TỔNG các số đó bằng 3 cách: For-loop truyền thống, `Stream<Integer>`, và `IntStream` (bằng cách gọi `list.stream().mapToInt(Integer::intValue)`). Quan sát kết quả để thấy sức mạnh tối ưu của Primitive Stream.

## 10. References & Cross References
- **See Also:** [114-Intermediate-Operations.md](114-Intermediate-Operations.md), [115-Terminal-Operations.md](115-Terminal-Operations.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [111-Built-in-Functional-Interfaces.md](111-Built-in-Functional-Interfaces.md).
- **Official Documentation:** [Package java.util.stream (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html).
