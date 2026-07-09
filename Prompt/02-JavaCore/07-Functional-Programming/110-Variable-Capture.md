```yaml
Difficulty: Advanced
Prerequisites:
  - 107-Lambda-Expressions
  - 46-Anonymous-Classes
Estimated Reading Time: 40 min
Estimated Practice Time: 20 min
Interview Frequency: Extreme (Câu hỏi kinh điển "Tại sao Lambda chỉ dùng biến final?")
Production Importance: High (Ngăn chặn lỗi rò rỉ bộ nhớ và Race Condition khi chạy đa luồng)
Java Version:
  - Java 8
```

# 110 - Nắm Bắt Biến (Variable Capture & Effectively Final) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bạn viết một Biểu thức Lambda và muốn sử dụng một biến khai báo ngay bên ngoài nó, đôi khi Trình biên dịch sẽ báo lỗi đỏ rực một dòng chữ thần chú: *"Variable used in lambda expression should be final or effectively final"*.
Chuyện quái quỷ gì đang xảy ra? Tại sao Lambda lại "chảnh chọe" không cho phép bạn thay đổi giá trị của một biến bình thường?
Đây không phải là một lỗi ngẫu nhiên, mà là sự tính toán bảo mật cấp thấp nhất của Máy Ảo JVM. Kết thúc bài này, bạn sẽ hiểu được cơ chế **Closure (Bao đóng)** trong Java, sự khác biệt sống còn giữa Biến Cục Bộ (Stack) và Biến Thể Hiện (Heap), và cách giải quyết bài toán đếm số trong Lambda mà 99% Coder hay gặp.

## 2. Anatomy of Variable Capture (Sự Chiếm Đoạt Biến)

**Variable Capture** (Chiếm đoạt/Nắm bắt biến) là hành vi khi một hàm Lambda (hoặc Lớp Nặc Danh) sử dụng một biến được khai báo bên ngoài phạm vi của nó.

```java
public void doSomething() {
    int port = 8080; // Biến cục bộ (Bên ngoài Lambda)
    
    // Lambda "bắt" biến port vào bên trong nó
    Runnable r = () -> System.out.println("Listening on port: " + port); 
}
```

Có 3 loại biến mà Lambda có thể bắt:
1. Biến tĩnh (Static variables) - Sống ở Class.
2. Biến thể hiện (Instance variables) - Sống ở Heap.
3. **Biến cục bộ (Local variables)** - Sống ở Stack.

*Chỉ có Biến Cục Bộ (Local variables) là bị áp dụng lệnh cấm khắt khe "Effectively Final".*

## 3. Lời Nguyền "Effectively Final" Là Gì?

Trước Java 8, bạn BẮT BUỘC phải gõ thêm chữ `final` trước biến cục bộ nếu muốn đưa nó vào Lớp Nặc Danh.
Từ Java 8, các kỹ sư Java thấy mỏi tay quá, nên họ tạo ra khái niệm **Effectively Final (Thực Chất Là Final)**. 
- Nghĩa là: Bạn không cần gõ chữ `final`. Chỉ cần từ lúc khởi tạo đến lúc kết thúc hàm, bạn **CHƯA BAO GIỜ GÁN LẠI (Re-assign)** giá trị cho biến đó. Trình biên dịch sẽ tự ngầm hiểu nó là Final.

Nhưng nếu bạn lỡ tay sửa nó DÙ CHỈ MỘT LẦN:
```java
int count = 0; // Khởi tạo
count++; // ❌ VI PHẠM LUẬT! Biến không còn là "Effectively Final".

Runnable r = () -> System.out.println(count); 
// 💥 LỖI COMPILE NGAY DÒNG LAMBDA!
```

## 4. Giải Mã Bí Ẩn: Tại Sao Lại Cấm? (Vấn đề Kiến Trúc JVM)

Câu hỏi 1 triệu đô: **Tại sao Java lại hà khắc với Biến cục bộ như vậy?**

Để trả lời, ta phải nhìn vào bộ nhớ Máy Ảo (Memory Architecture).
1. Biến cục bộ (`count`) sống trên **Stack Memory**. Khi hàm chứa nó kết thúc, cái Stack đó BỊ TIÊU HỦY, biến `count` tan vào mây khói.
2. Lambda (`Runnable r`) lại là một Object, sống trên **Heap Memory**. Nó có thể được truyền cho một Thread khác chạy sau đó 5 tiếng đồng hồ.

**Điều kinh dị xảy ra nếu không cấm:**
Thread khác 5 tiếng sau tỉnh dậy, chạy cái Lambda. Lambda tìm biến `count` trên Stack để in ra. Nhưng Hàm cũ đã kết thúc, Stack đã nổ tung! Máy Ảo sẽ bị sập vì đọc vùng nhớ chết (Dangling Pointer).

**Giải pháp của Java (Lén lút sao chép):**
Để giải quyết, khi bạn truyền biến cục bộ vào Lambda, Java LÉN LÚT TẠO RA MỘT BẢN SAO (Copy) của biến đó và giấu vào bên trong bụng của Lambda Object. Cái mà Lambda in ra không phải `count` gốc, mà là `bản-sao-của-count`.

**Tại sao phải Final? (Sự đồng bộ):**
Vì nó là 1 bản sao, nếu Java cho phép bạn thay đổi bản gốc (`count++`), thì bản gốc mang giá trị 1, nhưng bản sao nằm trong Lambda vẫn mang giá trị 0. Dữ liệu sẽ BẤT ĐỒNG BỘ (Out of sync) dẫn đến Bug sai Logic không thể truy vết.
👉 *Đó là lý do các pháp sư Java quyết định CẤM thay đổi biến cục bộ để bảo vệ bạn khỏi sự điên loạn.*

## 5. Tại Sao Biến Thể Hiện (Instance Variables) Lại Chơi Tự Do?

```java
public class Server {
    private int count = 0; // Biến Instance (Trên Heap)

    public void start() {
        // HỢP LỆ! Dù count bị sửa đổi.
        Runnable r = () -> { count++; System.out.println(count); }; 
    }
}
```
Tại sao biến `count` ở đây sửa thoải mái mà không bị báo lỗi "Effectively Final"?
**Vì:** Biến `count` sống trên Heap (cùng nhà với cái Server Object). Hàm Lambda chỉ đơn giản là Lưu một Con Trỏ `this` trỏ về Server. Khi nó cần `count`, nó lội theo con trỏ `this` về nhà gọi `this.count`. Không hề có hành động Sao chép cục bộ nào ở đây cả. Do đó, Không sợ bất đồng bộ.

## 6. Memory Impact (Capturing vs Non-Capturing Lambda)

Sự phân hóa về Vùng Nhớ sinh ra hai loại Lambda:

1. **Non-capturing Lambda:** (Lambda không xài biến ngoài).
   - `Runnable r = () -> System.out.println("Hello");`
   - Nhờ không phụ thuộc vào ai, `LambdaMetafactory` sẽ TỐI ƯU HÓA nó thành MỘT ĐỐI TƯỢNG DUY NHẤT (Singleton). Dù bạn chạy vòng lặp 1 triệu lần, nó cũng chỉ sinh ra 1 Object. Cực kỳ tiết kiệm RAM.

2. **Capturing Lambda:** (Lambda có bắt biến cục bộ bên ngoài).
   - `int x = 5; Runnable r = () -> System.out.println(x);`
   - Vì nó phải bế theo (Bản sao của x) vào bụng, nên MỖI LẦN VÒNG LẶP CHẠY, `LambdaMetafactory` BẮT BUỘC PHẢI KHỞI TẠO MỘT OBJECT LAMBDA MỚI (New Object). Nếu lặp 1 triệu lần, bạn đẻ ra 1 triệu cái Lambda Objects. Máy dọn rác (GC) sẽ khóc thét.

## 7. Giải Pháp Vượt Cấm (Hacking The Rule)

Thực tế đi làm, đôi lúc ta rất thèm đếm (Tăng biến `count`) bên trong 1 vòng lặp Stream `forEach`. Làm sao lách luật?

- **Cách Tà Đạo:** Bọc nó vào trong 1 cái mảng tĩnh 1 phần tử. Mảng là Object trên Heap, nên nội dung của mảng sửa vô tư.
  ```java
  int[] count = new int[1];
  list.forEach(item -> count[0]++); // ✅ Lách luật thành công!
  ```

- **Cách Chuẩn Chỉnh (Thread-Safe):** Sử dụng các Class chuyên trị đếm số trên Heap như `AtomicInteger`.
  ```java
  AtomicInteger count = new AtomicInteger(0);
  list.forEach(item -> count.incrementAndGet()); // ✅ An toàn Đa luồng 100%!
  ```

## 8. Interview Questions

**1. [Kiến Trúc] Effectively Final là gì? Tại sao Java không tự động thay đổi giá trị gốc và bản sao cùng lúc giống Javascript (Closure thực sự)?**
- **Mục đích:** Hiểu sâu về thiết kế.
- **Giải thích / Trả lời:** Effectively Final nghĩa là một biến cục bộ không được khai báo `final` nhưng lại chưa bao giờ bị thay đổi giá trị sau lần gán đầu tiên. Java ép buộc điều này trên Biến cục bộ khi dùng Lambda vì Biến cục bộ sống ở bộ nhớ Stack. Java tạo ra bản sao để chống lại việc Stack bị phá hủy khi hàm kết thúc. Nếu cho phép 2 biến tự đồng bộ hóa như JS, bộ máy JVM sẽ phải thay đổi thiết kế cực lớn (ví dụ đem các biến cục bộ đang bị capture đẩy lên bộ nhớ Heap thay vì Stack). Chi phí kiến trúc quá đắt và chậm, nên Java chọn cách cấm thay đổi.

**2. [Mã Nguồn] Tại sao tôi dùng biến toàn cục (Static variable) hoặc biến thành viên (Instance variable) trong Lambda thì thoải mái sửa đổi, mà không bị bắt lỗi Final?**
- **Mục đích:** Phân tích Scope và Memory Location.
- **Giải thích / Trả lời:** Vì Biến Tĩnh và Biến Thành Viên sống trên Heap (cùng bộ nhớ với Object). Lambda không phải sao chép giá trị của chúng, mà nó lưu giữ Con Trỏ Tham Chiếu (Reference Pointer) trỏ trực tiếp đến vùng nhớ Heap đó. Do chúng cùng đọc/ghi chung 1 vùng RAM vật lý, nó không bị lệch pha dữ liệu. (Dù vậy, bạn sẽ phải đối mặt với rủi ro Race Condition khi nhiều luồng cùng gọi tới).

**3. [Hiệu Năng] Sự khác biệt về hiệu năng (Performance) giữa Capturing Lambda và Non-capturing Lambda là gì? Làm sao để tối ưu?**
- **Mục đích:** Viết code Production tiết kiệm tài nguyên.
- **Giải thích / Trả lời:** Non-capturing (Không bắt biến) sẽ được JVM tối ưu hóa thành dạng Singleton Object, nó không tốn chi phí khởi tạo, không tạo ra rác, cực kỳ nhanh. Capturing (Bắt biến) bắt buộc phải gọi Constructor ngầm để nhồi biến cục bộ vào, tạo ra 1 Object mới liên tục trong mỗi lần chạy.
Cách tối ưu: Hạn chế tối đa truyền biến cục bộ vào Lambda. Nếu có thể, hãy truyền qua tham số hàm (ví dụ: dùng `BiFunction` thay vì `Function` bế theo 1 biến ngoài).

**4. [Bẫy Thực Chiến] Đoạn mã sau bị lỗi ở đâu?**
```java
for(int i = 0; i < 5; i++) {
    new Thread(() -> System.out.println(i)).start();
}
```
- **Mục đích:** Kinh nghiệm về vòng lặp và Closure.
- **Giải thích / Trả lời:** LỖI COMPILE NGAY LẬP TỨC! Biến `i` liên tục bị thay đổi sau mỗi vòng lặp `i++`. Nó đã mất tính "Effectively Final". Không thể đưa `i` vào Lambda được. Cách sửa kinh điển: Tạo 1 biến trung gian cục bộ bên trong vòng lặp. `int finalI = i; new Thread(() -> System.out.println(finalI)).start();`

**5. [Khái Niệm] Tôi có một biến đối tượng `List<String> list = new ArrayList<>()`. Bên trong Lambda tôi gọi `list.add("Hello")`. Tại sao nó không bị báo lỗi Effectively Final? Tôi vừa "thay đổi" nó mà?**
- **Mục đích:** Phân biệt Mutation (Sửa dữ liệu bên trong) và Re-assignment (Gán lại địa chỉ).
- **Giải thích / Trả lời:** Luật Effectively Final CHỈ cấm việc GÁN LẠI CON TRỎ (Re-assign). Nghĩa là bạn không được viết `list = new LinkedList<>()`. Việc gọi hàm `list.add()` là bạn đang thay đổi Trạng Thái Nội Bộ (Internal State) của cục dữ liệu trên Heap, chứ con trỏ `list` (địa chỉ thẻ nhớ) VẪN CỐ ĐỊNH TỪ ĐẦU ĐẾN CUỐI. Nên luật không cấm. Đây chính là cách người ta lợi dụng Mảng `int[]` để lách luật tăng bộ đếm số lượng.

## 9. Exercises

- **Basic 1:** Hãy viết thử đoạn code đẻ ra 10 cái Thread bằng vòng lặp `for(int i=0)`. Thử cố tình truyền trực tiếp `i` vào Thread xem báo lỗi gì. Sửa lỗi đó bằng cách tạo một biến trung gian.
- **Implementation:** Viết code khởi tạo 1 danh sách chuỗi, 1 biến `int maxLength = 5;`. Dùng `list.removeIf(s -> s.length() > maxLength)` để xóa chuỗi dài quá 5 kí tự. Tại sao `maxLength` hợp lệ (Không lỗi Compile)? Sau đó viết thêm 1 dòng code `maxLength = 10;` CŨNG Ở BÊN DƯỚI DÒNG LAMBDA, xem phép thuật Compiler đổi màu LỖI ĐỎ (Dù việc thay đổi xảy ra sau Lambda).
- **Architecture (Khó):** (Hacker mode). Biết rằng `Capturing Lambda` sẽ làm giảm hiệu năng. Hãy phân tích xem đoạn code sau dùng Lambda loại gì? 
  `Consumer<String> c = System.out::println;`
  Đáp án: Nó là Capturing Lambda! Bởi vì `System.out` là một đối tượng, Lambda đã phải "nắm bắt" (Capture) cái đối tượng `out` đó vào trong thân hàm. Bất kỳ Method Reference thuộc Nhóm 2 (Tham chiếu đối tượng cụ thể) đều gây tốn chi phí khởi tạo Object. Hãy cân nhắc nếu cho vào vòng lặp hàng tỷ lần.

## 10. References & Cross References
- **See Also:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md), [119-Parallel-Streams.md](119-Parallel-Streams.md).
- **Prerequisites:** [107-Lambda-Expressions.md](107-Lambda-Expressions.md).
- **Official Documentation:** [Local Classes - Variable Capture (Oracle)](https://docs.oracle.com/javase/tutorial/java/javaOO/localclasses.html).
