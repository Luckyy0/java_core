# 04 - Quá trình cấp phát Đối tượng (Object Allocation)

## 1. Purpose

Chương này bóc trần những bí mật nằm dưới gầm xe khi bạn gọi từ khóa `new`.
Bạn sẽ kinh ngạc khi biết quá trình tạo một Đối tượng không hề đơn giản. Bằng cách hiểu cơ chế **TLAB** (Cấp phát không cần Khóa) và **Escape Analysis** (Cấp phát trên Stack thay vì Heap), bạn sẽ giải đáp được câu hỏi muôn thuở: "Tại sao việc tạo Object trong Java lại nhanh ngang ngửa, thậm chí nhanh hơn cả hàm `malloc` của C++?".

## 2. Prerequisite

- Đã hoàn thành các chương 1, 2, 3 của Module này (Nắm vững Stack, Heap, Metaspace).
- Hiểu khái niệm Đa luồng (Multi-threading) và Khóa (Lock/Synchronization) cơ bản.

## 3. Overview

Nhiều người nghĩ lệnh `User u = new User();` chỉ đơn giản là "Xin hệ điều hành một cục RAM trên Heap". Thực tế phức tạp hơn nhiều. Quá trình cấp phát diễn ra qua 5 bước nghiêm ngặt:
1. **Kiểm tra Class Loading:** Có bản vẽ ở Metaspace chưa?
2. **Cấp phát bộ nhớ:** Lấy một mẩu đất trống trên Heap.
3. **Khởi tạo giá trị Zero:** Xóa sạch rác trong mẩu đất đó, gán mặc định (0, false, null).
4. **Gắn Object Header:** Đóng dấu "Chứng minh thư" cho Object.
5. **Gọi hàm `<init>`:** Thực thi Constructor do lập trình viên viết.

Điều đáng nói là ở **Bước 2**, JVM phải đối mặt với bài toán cực khó: Hàng ngàn Thread cùng muốn xin đất trên Heap cùng lúc.

## 4. Core Concept

### Bài toán Đa luồng khi Cấp phát (Thread Contention)
Vùng Eden (thuộc Young Gen) là vùng nhớ dùng chung (Thread-Shared). Giả sử có 1000 Thread cùng xông vào Eden xin cấp phát Object. Nếu không có cơ chế bảo vệ, Thread A có thể đè mất Object của Thread B. 
Cách giải quyết truyền thống là dùng **Khóa (Lock)**: Xếp hàng, thằng này xin xong mới tới thằng kia. Nhưng nếu làm vậy, Java sẽ CHẬM KINH KHỦNG.

### Giải pháp: TLAB (Thread-Local Allocation Buffer)
Các kỹ sư thiết kế JVM đã đưa ra một giải pháp thiên tài: **TLAB**.
Ngay khi một Thread ra đời, JVM tự động chia cho nó một miếng đất riêng (chiếm khoảng 1% vùng Eden). Miếng đất này là *bất khả xâm phạm* đối với các Thread khác.
Từ giờ trở đi, mỗi khi Thread gọi từ khóa `new`, nó không cần ra ngoài tranh giành nữa, nó tự lấy đất trong chính TLAB của nó ra xài. Hành động cấp phát lúc này chỉ đơn giản là đẩy một con trỏ (Bump-the-pointer) lên vài byte. Không cần Lock. Tốc độ cấp phát siêu thanh!
(Chỉ khi TLAB hết chỗ, Thread mới phải dùng Lock để đi xin một miếng TLAB mới từ Eden).

## 5. Internal Mechanism

### Object Header (Chứng minh thư của Đối tượng)
Mỗi Object khi nằm trên Heap không chỉ chứa các biến do bạn khai báo (như `age`, `name`), mà nó luôn luôn bị ép mang thêm một phần mào đầu gọi là **Object Header** (Mất khoảng 12 - 16 bytes). Header gồm:
1. **Mark Word (Từ đánh dấu):** Chứa HashCode, Tuổi của Object (để GC biết khi nào thì đẩy lên Old Gen), và trạng thái Lock (Dùng cho từ khóa `synchronized`).
2. **Klass Pointer (Con trỏ Lớp):** Con trỏ này chỉ thẳng về vùng Metaspace, giúp Object tự nhận thức được nó thuộc Class nào (`User` hay `Order`).

*Hệ quả:* Nếu bạn tạo hàng triệu Object rỗng (Không có thuộc tính nào), bạn vẫn bị mất một lượng RAM khổng lồ chỉ để chứa Object Header. Lãng phí!

## 6. Example

Sự kỳ diệu của **Escape Analysis (Phân tích Bỏ trốn)**.

Hãy xem đoạn code sau:
```java
public void calculate() {
    // Tạo Object trên Heap?
    Point p = new Point(10, 20); 
    int result = p.x + p.y;
    System.out.println(result);
}
```
Nhìn vào code, bạn sẽ thề rằng Object `Point` được tạo trên Heap. ĐÚNG THEO LÝ THUYẾT LÀ VẬY.
Nhưng thực tế, JIT Compiler của JVM cực kỳ thông minh. Nó quét hàm `calculate()` và nhận ra: "Ủa, cái Object `p` này sinh ra và chết đi ngay bên trong hàm này, nó không bị return ra ngoài, cũng không bị gán vào biến toàn cục nào". Nó gọi đây là trạng thái **Không bỏ trốn (No Escape)**.
JIT quyết định: "Tạo trên Heap rồi tốn công gọi GC đi dọn làm gì?". JIT tự động đập nát Object `Point` ra thành 2 biến nguyên thủy `int x=10, y=20` và nhét thẳng nó vào **STACK**. Khi hàm kết thúc, dữ liệu bốc hơi ngay lập tức. Tính năng này giúp các ứng dụng Java giảm tải cho Heap một cách khủng khiếp.

## 7. Common Mistakes

- **Lầm tưởng: "Lệnh `new` là cách duy nhất tạo ra Object"**
  Sai. Lệnh `new` là cách phổ biến nhất. Nhưng bạn có thể tạo Object thông qua:
  1. Reflection (`Class.forName(...).newInstance()`)
  2. Clone (`object.clone()`)
  3. Deserialization (Đọc Object Stream từ File hoặc Mạng).
  Tất cả các cách này đều nhảy qua cấp phát Heap, và có cách bỏ qua cả việc gọi Constructor.
- **Lầm tưởng: "Mọi Object luôn luôn bị cấp phát trên Heap"**
  Cũng là một nhận định sai lầm. Nhờ có JIT Escape Analysis và Scalar Replacement, vô số Object ngắn hạn được ngầm định giáng cấp thành các biến nguyên thủy và cấp phát trên Stack để tăng tốc cực đại.

## 8. Edge Cases

- **Object Khổng lồ và TLAB:**
  Điều gì xảy ra nếu bạn gọi `new byte[100MB]`? Kích thước này to hơn rất nhiều lần so với bộ đệm TLAB nhỏ nhoi của Thread. JVM sẽ bỏ qua TLAB, bỏ qua luôn cả vùng Eden, mà mang mảng 100MB này cấp phát thẳng (Direct allocation) sang vùng Old Generation.

## 9. Performance Consideration

Tại sao nhiều cựu binh C++ khi chuyển sang Java lại bất ngờ vì tốc độ tạo Object của Java lại nhỉnh hơn gọi hàm `malloc` của C/C++?
Trong C++, sau một thời gian chạy, bộ nhớ Heap bị lủng lỗ (phân mảnh). Khi gọi `malloc`, Hệ điều hành phải dùng thuật toán tìm kiếm (Free-list) để bới lộn trong RAM xem có khoảng trống nào vừa vặn không. Quá trình này rất chậm.
Trong Java, nhờ Garbage Collector dồn mảnh (Compact) thường xuyên và kỹ thuật TLAB, vùng Eden luôn là một bãi đất phẳng lì liền mạch. Việc cấp phát `new` chỉ đơn giản là phép cộng (Cộng con trỏ lên N bytes). Thời gian cấp phát là O(1), không thể nhanh hơn được nữa.

## 10. Best Practices

- **Viết hàm có tính Đóng gói cao (Encapsulation):**
  Lý thuyết OOP khuyên bạn nên giới hạn tầm vực (scope) của biến càng hẹp càng tốt. Nếu có thể, hãy dùng biến cục bộ (local). Việc này không chỉ giúp Code dễ đọc, mà dưới con mắt của JVM, nó kích hoạt **Escape Analysis** thành công. Object sẽ được đẩy lên Stack, GC sẽ không bao giờ phải cất công đi dọn dẹp, ứng dụng của bạn sẽ mượt mà hơn. (Clean code = High Performance).

## 11. Interview Questions

1. **Trình bày ngắn gọn các bước tạo ra một Object trong Java.**
   *Gợi ý:* (1) Kiểm tra Class Metadata (Metaspace), (2) Cấp phát bộ nhớ Heap (qua TLAB nếu nhỏ, Old Gen nếu khổng lồ), (3) Gán giá trị 0/null cho vùng nhớ, (4) Thiết lập Object Header (Mark Word, Klass Pointer), (5) Chạy Constructor.
2. **TLAB (Thread-Local Allocation Buffer) sinh ra để giải quyết bài toán gì?**
   *Gợi ý:* Giải quyết bài toán Xung đột Đa luồng (Thread Contention) khi cấp phát Object trên Heap. Nó cho mỗi Thread một vùng đệm riêng, giúp Thread cấp phát siêu tốc bằng cách cộng con trỏ mà không cần dùng Lock.
3. **Escape Analysis là gì?**
   *Gợi ý:* Là kỹ thuật của JIT Compiler. Nếu phát hiện một Object không "trốn" ra khỏi một hàm, JIT sẽ xé nhỏ nó ra (Scalar Replacement) và đưa vào Stack thay vì Heap, triệt tiêu gánh nặng cho Garbage Collector.

## 12. Exercises

**In ra cấu trúc của một Object:**
(Dành cho Senior)
1. Thêm thư viện `JOL (Java Object Layout)` của OpenJDK vào project Maven.
2. Viết code: `System.out.println(ClassLayout.parseInstance(new Object()).toPrintable());`
3. Bạn sẽ tận mắt nhìn thấy cấu trúc Memory của Object rỗng. Bạn sẽ thấy dòng `OFFSET` và `SIZE`. Có 8 bytes cho Mark Word, 4 bytes cho Klass Pointer (nếu bật CompressedOops), và 4 bytes Padding (Đệm) để làm tròn thành 16 bytes. Bạn sẽ thực sự "chạm" vào cấp độ byte của JVM!

## 13. References

- [JVM Specification - Chapter 2.5: Runtime Data Areas](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html)
- [Baeldung - JIT Escape Analysis](https://www.baeldung.com/jvm-escape-analysis)
