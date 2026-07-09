```yaml
Difficulty: Medium
Prerequisites:
  - Tất cả các bài trước trong Chương 7
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Đánh giá mức độ Code Mùi - Code Smell của Ứng viên)
Production Importance: Extreme (Phân biệt giữa Senior viết code nghệ thuật và Junior viết code rác)
Java Version:
  - Java 8+
```

# 121 - Thực Hành Tốt Nhất Trong Lập Trình Hàm (Functional Programming Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Lập trình hàm (Functional Programming) là một con dao cực kỳ sắc bén. Trong tay một bậc thầy, nó cắt gọt những khối logic rườm rà thành vài dòng code thanh lịch như thơ. Nhưng trong tay một người mới học, nó biến thành một mớ bòng bong không thể Debug (Gỡ lỗi), ngốn sạch RAM, và đầy rẫy các Tác Dụng Phụ (Side-Effects) nguy hiểm.
Bài học cuối cùng của chương này sẽ đóng vai trò như một "Quyển sách Luật". 
Kết thúc bài học, bạn sẽ học được cách nhìn nhận Khi Nào KHÔNG NÊN xài Stream, tại sao phải kiềm chế việc nhét một đống code dài 50 dòng vào trong bụng một cái Lambda, và nghệ thuật xử lý Ngoại lệ (Exception) bị ném ra từ trong một đường ống Stream.

## 2. Quy Tắc Số 1: Đừng Nhét Mã Khổng Lồ Vào Bụng Lambda

Lambda sinh ra là để Rút Gọn. Nếu bạn viết một cái Lambda kéo dài hơn 3-5 dòng lệnh (Chứa cả if/else, vòng lặp nhỏ), bạn đang giết chết khả năng Đọc Hiểu (Readability) của đồng nghiệp.

❌ **Bad Code:**
```java
list.stream().map(s -> {
    if(s.startsWith("A")) {
        return s.toLowerCase().trim();
    } else {
        return s.toUpperCase().replaceAll("X", "");
    }
}).collect(Collectors.toList());
```
✅ **Best Practice:** Tách khối code đó thành một hàm `private` riêng biệt. Và gọi nó bằng **Method Reference**!
```java
// Trong Class
private String formatString(String s) {
    return s.startsWith("A") ? s.toLowerCase().trim() : s.toUpperCase().replaceAll("X", "");
}

// Lúc gọi: Nhìn cực kỳ SẠCH và RÕ NGHĨA!
list.stream().map(this::formatString).collect(Collectors.toList());
```

## 3. Quy Tắc Số 2: Cấm Tuyệt Đối Sự Đột Biến (No Side-Effects)

Lập trình hàm yêu cầu các hàm phải Thuần Túy (Pure Functions). Tuyệt đối Không Thay Đổi (Mutate) trạng thái của các biến bên ngoài, hoặc thay đổi chính Object trôi qua ống.

❌ **Bad Code (Dùng peek để thay đổi Object):**
```java
// Vừa duyệt vừa thay đổi Tên nhân viên (Thay đổi trạng thái gốc)
users.stream().peek(u -> u.setName("VIP: " + u.getName())).count();
```
✅ **Best Practice (Giữ tính Bất Biến):** Tạo ra Object MỚI mang trạng thái thay đổi.
```java
users.stream().map(u -> new User("VIP: " + u.getName(), u.getAge())).count();
```
*(Nếu muốn thay đổi danh sách cũ, hãy quay về dùng vòng lặp For truyền thống. Đừng lạm dụng Stream làm bình phong cho vòng For).*

## 4. Quy Tắc Số 3: Nỗi Đau Của Trình Bắt Lỗi (Exception Handling)

Stream API CĂM THÙ Exception. Các Functional Interface (`Function`, `Consumer`) được thiết kế KHÔNG chứa mệnh đề `throws`. Nghĩa là nếu bạn gọi một hàm Ném ra Checked Exception bên trong Lambda, Compile sẽ báo Lỗi Đỏ Chót!

❌ **Bad Code (Bọc Try-Catch xấu xí bên trong ống):**
```java
list.stream().map(url -> {
    try {
        return new URL(url); // Hàm này ném MalformedURLException (Checked)
    } catch (Exception e) {
        throw new RuntimeException(e); // Ép thành Unchecked
    }
}).collect(Collectors.toList());
```
Đoạn code trên làm Pipeline phình to, xấu xí, phá nát kiến trúc Hàm.

✅ **Best Practice (Dùng Wrapper Method):**
Viết một hàm bọc tĩnh (Static Wrapper Method) để che giấu try-catch, hoặc dùng thư viện ngoài như VAVR (Try Monad).

## 5. Quy Tắc Số 4: Đừng Quên Nguyên Thủy (Primitive Streams)

Như đã đề cập ở Bài 111, Auto-boxing (Ép kiểu ngầm) sinh ra hàng triệu cục Object Integer trên Heap là tội ác tài nguyên.
✅ **Best Practice:**
Luôn sử dụng `mapToInt()`, `mapToDouble()`, `mapToLong()` bất cứ khi nào bạn tính toán số liệu Toán học. Nó sẽ trả về Primitive Stream (`IntStream`) chạy trên Stack, nhanh gấp 5-10 lần `Stream<Integer>` thông thường.

## 6. Quy Tắc Số 5: Trả Về Optional, Không Truyền Vào Optional

❌ **Bad Code:** Không bao giờ truyền `Optional` vào làm tham số của một hàm (Kẻ gọi sẽ bị ép tạo `Optional.of` rườm rà), cũng KHÔNG DÙNG làm Field của Class (Không Serializable).
✅ **Best Practice:** Chỉ dùng `Optional` làm **Kiểu Trả Về (Return Type)**.

## 7. Quy Tắc Sinh Tử: KHI NÀO KHÔNG DÙNG STREAM?

Stream không phải là liều thuốc chữa bách bệnh. Có những lúc Vòng lặp For truyền thống bóp nát Stream.

1. **Khi bạn cần từ khóa `break` hoặc `continue`:**
   - Stream KHÔNG CÓ `break`! (Java 9 mới có `takeWhile`, nhưng cực khó xài nếu điều kiện phức tạp). Vòng lặp For giải quyết bài toán ngắt sớm (Early exit) dễ hơn 100 lần.
2. **Khi bạn cần thao tác trên NHIỀU Biến Đồng Thời (Multi-variables):**
   - Vòng lặp For cho phép bạn duy trì 3-4 biến cục bộ đếm số cùng lúc. Stream ép bạn đóng gói chúng vào chung 1 cái mảng hoặc 1 class để chạy qua đường ống, rất phức tạp.
3. **Khi bạn cần truy cập CHỈ MỤC (Index):**
   - Vòng For có `i`. Bạn có thể lấy mảng `arr[i+1]` so sánh với `arr[i-1]`.
   - Stream không hề có khái niệm Index (Vì nó chỉ hút dữ liệu trôi qua ống một cách vô định).

## 8. Time & Space Complexity Trade-off
Sử dụng Functional Programming trong Java đôi khi là việc Đánh Đổi **Hiệu năng Bộ nhớ** lấy **Hiệu năng Đọc hiểu (Readability)**.
- Lambda sinh ra chi phí tạo `LambdaMetafactory`.
- Stream sinh ra chi phí khởi tạo chuỗi Pipeline.
- `Optional` sinh ra Object bọc làm hao tổn Heap (Space complexity).
Tuy nhiên, trừ khi bạn đang viết Game Engine cần tính bằng mili-giây, hoặc Hệ thống siêu tiết kiệm RAM nhúng (Embedded), hãy luôn ƯU TIÊN SỰ DỄ ĐỌC CỦA CODE bằng Functional Programming. Lập trình viên đọc code 1000 lần, Máy tính mới là kẻ biên dịch nó.

## 9. Interview Questions

**1. [Kiến Trúc] Lợi ích của việc dùng Method Reference (`this::doSomething`) thay cho Lambda Expression dài dòng là gì?**
- **Mục đích:** Sàng lọc kỹ năng Clean Code.
- **Giải thích / Trả lời:** Thứ nhất: Tăng tính Readability (Mã nguồn dễ đọc như tiếng anh). Thứ hai: Tái sử dụng (Reuse) được cái hàm đó ở nhiều chỗ khác. Thứ ba: Dễ dàng viết Unit Test cho riêng lẻ cái hàm `doSomething` đó thay vì phải Test nguyên cả 1 đường ống Stream đồ sộ. Thứ tư: Bóc tách ranh giới giữa Lỗi Runtime và Logic.

**2. [Bẫy] Đoạn code này đúng hay sai? `list.stream().forEach(x -> { if(x == 5) return; System.out.print(x); });` Từ khóa `return` ở đây đóng vai trò gì?**
- **Mục đích:** Bẫy kinh nghiệm chuyển giao giữa vòng for và Stream.
- **Giải thích / Trả lời:** Code hợp lệ. Nhưng từ khóa `return` trong Lambda KHÔNG ĐÓNG VAI TRÒ NHƯ LỆNH `break`. Nó đóng vai trò như lệnh `continue`! Khi nó gặp return, nó chỉ KẾT THÚC CÁI THÂN HÀM LAMBDA ĐÓ cho phần tử số 5 (Bỏ qua in ra số 5). Stream VẪN SẼ TIẾP TỤC QUÉT phần tử số 6, 7. Người mới học hay tưởng `return` là văng ra khỏi mảng, dẫn đến bug Logic cực lớn.

**3. [Thực Chiến] Tôi phải dùng Checked Exception trong Stream, nhưng bọc Try-Catch làm code quá bẩn. Có kỹ thuật nào cứu vãn không?**
- **Mục đích:** Đánh giá tầm vóc Senior.
- **Giải thích / Trả lời:** Kỹ thuật phổ biến nhất là tạo ra một "Unchecked Wrapper Interface". Bạn tự định nghĩa 1 `@FunctionalInterface` có chữ `throws Exception`. Sau đó, viết 1 hàm tĩnh (Static method) chuyên bọc Interface của bạn lại, tóm gọn Exception vào Catch và ném ra `RuntimeException`. Lúc này, trong Stream, bạn chỉ cần bọc hàm gốc qua cái Static Wrapper này. (Trong thực tế hay dùng Thư viện lén bắt Exception như SneakyThrows của Lombok).

**4. [Hiệu Năng] Tại sao thao tác gộp chuỗi bằng `Collectors.joining()` lại là Best Practice thay vì dùng `reduce((a,b) -> a+b)`?**
- **Mục đích:** Ghi nhớ bài học Cốt lõi về Mutability.
- **Giải thích / Trả lời:** Vì String trong Java là Immutable (Bất biến). Phép `reduce(a+b)` sẽ liên tục tạo ra hàng tá các Object String MỚI RÁC ở trong bộ nhớ Heap. Trong khi đó, `Collectors.joining()` dùng thuật toán Tích lũy Đột biến (Mutable Reduction). Nó khởi tạo ẩn 1 cái `StringBuilder` rỗng, và gọi hàm `.append()` tại chỗ lên đó. Nó tiết kiệm O(N) bộ nhớ và O(N) thời gian cấp phát.

## 10. Exercises

- **Refactoring (Làm sạch code):** Tìm một dự án cũ của bạn. Hãy tìm 1 hàm có chứa Vòng lặp `for` có dính đến `if` và `list.add(...)`. Hãy đập nó đi, viết lại bằng Stream API (`filter` và `collect`). Chụp ảnh so sánh số dòng code.
- **Architecture (Tư duy tranh biện):** Cho 1 list có 5 triệu User. Khách hàng muốn tìm ra vị trí Index (0, 1, 2...) của thằng User bị khóa tài khoản ĐẦU TIÊN để sửa trên giao diện Table. Liệu bạn có nên dùng Stream không? Tại sao? (Trả lời: Không. Stream giấu Index. Dùng vòng for thông thường với biến `i` và lệnh `break` sẽ tìm được trong tích tắc với chi phí O(1) RAM).

## 11. References & Cross References
- **See Also:** [113-Stream-API.md](113-Stream-API.md), [112-Optional.md](112-Optional.md).
- **Prerequisites:** Đọc toàn bộ các bài trong chương.
- **Official Documentation:** [Effective Java - Item 42-48 (Lambdas and Streams) by Joshua Bloch](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/).
