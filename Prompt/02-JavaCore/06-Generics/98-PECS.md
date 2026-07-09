```yaml
Difficulty: Advanced
Prerequisites:
  - 97-Wildcards
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Câu hỏi kinh điển bậc nhất về thiết kế API)
Production Importance: High (Giúp viết thư viện mềm dẻo như JDK)
Java Version:
  - Java 5
```

# 98 - Nguyên Lý PECS (Producer Extends, Consumer Super) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bạn từng thắc mắc tại sao mã nguồn của thư viện `java.util.Collections` lại trông vô cùng kinh dị với hàng tá ký tự `? extends` và `? super` bay loạn xạ, thì bài học này chính là Chìa Khóa Vàng để giải mã toàn bộ bí ẩn đó.
**PECS (Producer Extends, Consumer Super)** là nguyên lý thiết kế API kinh điển nhất thế giới Java, được sáng tạo bởi Joshua Bloch (Tác giả cuốn Effective Java). 
Kết thúc bài này, bạn sẽ thoát khỏi sự bối rối khi đứng trước lựa chọn "Lúc nào thì nên dùng cái nào?". Bạn sẽ có tư duy của một Kiến trúc sư Thư viện (Library Architect), biết cách tạo ra các hàm vừa an toàn tuyệt đối (Type-Safe) vừa mềm dẻo tột độ.

## 2. Anatomy of PECS (Giải Phẫu Câu Thần Chú)

Câu thần chú 4 chữ PECS được tách làm 2 vế:
1. **Producer `Extends`:** Nếu tham số của bạn là một Nhà Sản Xuất (Nó CUNG CẤP dữ liệu cho bạn Đọc), hãy dùng `? extends T`.
2. **Consumer `Super`:** Nếu tham số của bạn là một Kẻ Tiêu Thụ (Nó NHẬN dữ liệu do bạn Ghi/Bỏ vào), hãy dùng `? super T`.

*Quy tắc Bổ sung:* Nếu cấu trúc dữ liệu vừa phải làm Producer, vừa phải làm Consumer (Bạn vừa muốn Ghi, vừa muốn Đọc), thì **ĐỪNG DÙNG Wildcard**. Hãy dùng kiểu chính xác `<T>`.

## 3. Core Concept (Hiểu Sâu Về Producer)

**Kịch bản:** Bạn muốn viết một hàm tính tổng các con số. Đầu vào là một List các con số. List này có nhiệm vụ "Cung cấp" (Produce) số cho bạn đọc ra.

```java
// DÙNG EXTENDS CHO NHÀ SẢN XUẤT
public double sum(List<? extends Number> producerList) {
    double total = 0;
    // BẠN ĐỌC DỮ LIỆU TỪ LIST (Hợp lệ)
    for (Number n : producerList) { 
        total += n.doubleValue();
    }
    
    // BẠN KHÔNG ĐƯỢC PHÉP GHI (Compiler chặn)
    // producerList.add(10); // ❌ LỖI COMPILE! An toàn tuyệt đối!
    return total;
}
```
*Phân tích:* `producerList` là Nhà Sản Xuất. Nhờ dùng `? extends Number`, hàm này linh hoạt đến mức chấp nhận được `List<Integer>`, `List<Double>`, `List<Float>`. Nó mở rộng cánh cửa Đa hình. Đồng thời, vì dùng `extends`, Java Compiler khóa vĩnh viễn quyền `add()`, triệt tiêu hoàn toàn rủi ro bạn vô tình làm hỏng mảng của người dùng.

## 4. Core Concept (Hiểu Sâu Về Consumer)

**Kịch bản:** Bạn muốn viết một hàm sinh ra ngẫu nhiên 5 số Integer, và GHI chúng vào một cái List rỗng do người dùng truyền vào. Cái List này đóng vai trò "Tiêu thụ" (Consume) dữ liệu.

```java
// DÙNG SUPER CHO KẺ TIÊU THỤ
public void generateNumbers(List<? super Integer> consumerList) {
    for (int i = 0; i < 5; i++) {
        // BẠN GHI DỮ LIỆU VÀO LIST (Hợp lệ)
        consumerList.add(new Integer(i)); 
    }
    
    // BẠN MẤT QUYỀN ĐỌC ĐÚNG KIỂU (Đọc ra chỉ được Object)
    // Integer n = consumerList.get(0); // ❌ LỖI COMPILE!
    Object obj = consumerList.get(0);   // ✅ Trả về Object Vô dụng.
}
```
*Phân tích:* Nhờ dùng `? super Integer`, hàm này uyển chuyển đến mức bạn có thể truyền cho nó 1 túi `List<Integer>`, hoặc 1 túi `List<Number>`, hoặc 1 túi `List<Object>`. Tất cả các túi này đều có khả năng chứa Integer! Cánh cửa Đa hình lại mở ra.

## 5. Code Example (Siêu Phẩm Collections.copy)

Tuyệt tác nghệ thuật của PECS nằm gọn trong 1 hàm kinh điển của JDK: `java.util.Collections.copy()`.

Hàm này chép toàn bộ đồ vật từ Mảng Nguồn (Source) sang Mảng Đích (Destination).
- Nguồn (src) có nhiệm vụ Đưa đồ ra -> Nguồn là **Producer** -> Dùng `extends`.
- Đích (dest) có nhiệm vụ Nhận đồ vào -> Đích là **Consumer** -> Dùng `super`.

Mã nguồn JDK thực tế:
```java
// Chép dữ liệu từ src sang dest
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    // Ruột hàm copy
}
```
**Ứng dụng sức mạnh của nó:**
```java
List<Integer> intList = Arrays.asList(1, 2, 3);       // Mảng con (Integer)
List<Number> numList = new ArrayList<>(Arrays.asList(0,0,0)); // Mảng cha (Number)

// Chép từ Mảng Con (Integer) sang Mảng Cha (Number)
Collections.copy(numList, intList); // ✅ HỢP LỆ VÀ HOÀN HẢO!
```
Nếu Oracle không dùng PECS, mà ép chặt hàm thành `<T> void copy(List<T> dest, List<T> src)`, thì bạn **bắt buộc** phải chép từ Integer sang Integer, từ Number sang Number. Bạn sẽ mất hoàn toàn khả năng chép từ Lớp Con sang Lớp Cha!

## 6. Time & Space Complexity
- PECS không tác động đến độ phức tạp Runtime (Thời gian chạy và Bộ nhớ).
- Toàn bộ là luật chơi của **Compile-time**. Sau Type Erasure, các Wildcard bị xóa thành `Object` (với super) hoặc chặn trên (với extends).

## 7. Memory Impact (Triệt Tiêu Bug Tiềm Ẩn)
Quy tắc PECS giống như một chiếc Khóa An Toàn 1 chiều. Bằng cách khóa quyền Ghi trên Producer và làm mù quyền Đọc trên Consumer, nó giúp ngăn chặn từ trong trứng nước các thảm họa Memory Corruption (Sai lệch kiểu bộ nhớ) do lỗi con người (Human Error), loại bỏ 100% khả năng xảy ra `ClassCastException`.

## 8. Thread Safety (Không Liên Quan)
PECS bảo vệ an toàn Kiểu dữ liệu (Type-safety), không bảo vệ an toàn Đa luồng (Thread-safety).

## 9. Interview Questions

**1. [Kiến Trúc] Nguyên lý PECS trong Java Generics là gì? Hãy giải thích ngắn gọn.**
- **Mục đích:** Đánh giá hiểu biết sâu sắc về thiết kế API.
- **Giải thích / Trả lời:** PECS là viết tắt của "Producer Extends, Consumer Super". Nó là nguyên lý vàng khi thiết kế tham số cho phương thức Generics. Nếu Collection của bạn là Nhà cung cấp dữ liệu (chỉ đọc), hãy dùng `? extends T`. Nếu Collection của bạn là Kẻ tiêu thụ (chỉ ghi/thêm vào), hãy dùng `? super T`. Nếu vừa đọc vừa ghi, dùng chính xác `<T>`. Nó mang lại sự mềm dẻo đa hình cao nhất trong khi vẫn giữ an toàn Compile-time.

**2. [Thực Chiến] Tôi viết một hàm đếm số phần tử trong List: `int count(List<? extends Object> list)`. Hàm này có theo chuẩn PECS không?**
- **Mục đích:** Ứng dụng PECS.
- **Giải thích / Trả lời:** Hàm này chỉ Đọc để đếm, tức là List đóng vai trò Producer. Do đó dùng `extends` là hoàn toàn chính xác theo PECS. Tuy nhiên, `? extends Object` là dư thừa, vì mọi thứ đều extends Object. Viết gọn lại thành `int count(List<?> list)` là tối ưu nhất.

**3. [Gotcha] Đoạn code `List<? super Integer> list = new ArrayList<Number>(); list.add(10.5);` tại sao lại báo lỗi ở hàm add? `Number` chứa được số thực (Double) mà?**
- **Mục đích:** Bẫy kinh điển của Consumer Super.
- **Giải thích / Trả lời:** Mặc dù biến `list` thực tế trỏ tới `ArrayList<Number>`, nhưng qua lăng kính của biến tham chiếu `List<? super Integer>`, Compiler chỉ biết một điều duy nhất: "Cái túi này CHẮC CHẮN chứa được Integer". Nó không hề biết cái túi gốc rộng đến mức nào. Do đó, Compiler chỉ mở cửa cho bạn `add` các đối tượng kiểu `Integer` (hoặc con cháu của Integer). Số `10.5` là Double, không phải Integer, nên bị Compiler thẳng tay đánh văng ra.

**4. [Thiết Kế] Tại sao không có từ khóa `? implements T` trong Java Wildcard?**
- **Mục đích:** Hiểu về cú pháp Generics.
- **Giải thích / Trả lời:** Trong Generics, từ khóa `extends` được dùng làm đại diện cho CẢ kế thừa Class (extends) LẪN kế thừa Interface (implements). Đây là sự đơn giản hóa cú pháp của cha đẻ Java để ngôn ngữ đỡ rườm rà. Do đó `? extends Runnable` có nghĩa là bất cứ Lớp nào implement interface Runnable. Không tồn tại cú pháp `? implements T`.

**5. [Khái Niệm] Joshua Bloch đã sử dụng PECS cho API nào nổi tiếng nhất trong Java?**
- **Mục đích:** Kết nối lý thuyết với thực tế JDK.
- **Giải thích / Trả lời:** Điển hình nhất là Collections Framework (API do chính ông thiết kế). Hàm `Collections.copy(dest, src)`, hàm `Collections.sort(List<T> list, Comparator<? super T> c)` (Nhận một Comparator của lớp cha để so sánh lớp con). API Stream (Java 8) cũng áp dụng mạnh mẽ: `Stream.map(Function<? super T, ? extends R> mapper)`.

## 10. Exercises

- **Basic:** Tạo class `Animal`, class `Dog extends Animal`, class `Cat extends Animal`. Viết một hàm `void feedAll(List<? extends Animal> animals)` lặp qua và gọi hàm `eat()`. Khởi tạo 1 mảng Dog, truyền vào hàm đó chạy thử.
- **Implementation:** Viết một hàm Generic `static <T> void merge(List<? super T> dest, List<? extends T> src1, List<? extends T> src2)`. Hàm này sẽ lặp qua lấy dữ liệu từ `src1` và `src2` đẩy hết vào `dest`. Test hàm bằng cách dùng `T` là `Number`, truyền vào 1 list `Integer` và 1 list `Double`.
- **Refactoring:** Hãy tìm hoặc tạo một hàm nhận vào `List<Number> numList` để tính trung bình cộng. Chuyển đổi nó thành chuẩn PECS để nó có thể nhận được cả `List<Integer>` mà không phải viết thêm hàm Overload.

## 11. References & Cross References
- **See Also:** [97-Wildcards.md](97-Wildcards.md), [113-Stream-API.md](../07-Functional-Programming/113-Stream-API.md).
- **Prerequisites:** [97-Wildcards.md](97-Wildcards.md).
- **Official Documentation:** [Wildcards (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html) & "Effective Java" book by Joshua Bloch (Item 31: Use bounded wildcards to increase API flexibility).
