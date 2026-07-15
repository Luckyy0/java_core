```yaml
Difficulty: Extreme
Prerequisites:
  - Hiểu biết về Kiến trúc Máy tính (CPU Cache L1/L2/L3)
Estimated Reading Time: 35 min
Estimated Practice Time: 0 min (Thuần lý thuyết lõi)
Interview Frequency: Medium (Tuyệt kỹ phân loại Kỹ sư Senior và Kỹ sư thường)
Production Importance: High (Quy tắc cơ bản giải thích nguyên nhân gây ra các lỗi Concurrency)
Java Version:
  - JSR-133 (Java 5+)
```

# 195 - Mô hình bộ nhớ Java (Java Memory Model - JMM)

## 1. Learning Objective (Mục tiêu học tập)
Mã nguồn Java của bạn có thể chạy đúng trên máy Windows nhưng lại gặp lỗi trên Linux. Ứng dụng chạy đúng với 1 Thread nhưng khi có 2 Thread thì biến đếm bị sai số hoặc chương trình bị treo. Tại sao mã nguồn ở dòng 10 lại bị CPU chuyển xuống thực thi ở dòng 20? 
Để giải quyết sự khác biệt giữa nhiều loại kiến trúc CPU (Intel, AMD, ARM) với các cơ chế caching khác nhau, Java đã tạo ra **Java Memory Model (JMM)** - một đặc tả tiêu chuẩn mà mọi hệ thống phần cứng đều phải tuân thủ khi chạy ứng dụng Java. Sau bài học này, bạn sẽ hiểu rõ 3 nguyên tắc cốt lõi: **Visibility (Tính hiển thị)**, **Atomicity (Tính nguyên tử)**, và **Instruction Reordering (Đảo thứ tự lệnh)**.

## 2. JMM vs Hardware Memory Architecture (JMM và kiến trúc bộ nhớ phần cứng)

### Kiến trúc RAM phần cứng thực tế:
- Mỗi Core CPU đều có các vùng **Cache L1, L2** riêng biệt để tăng tốc độ truy cập dữ liệu.
- Khi Core 1 thay đổi giá trị biến `x = 10`, nó chưa lập tức ghi giá trị này xuống RAM. Giá trị mới tạm thời chỉ được lưu trong bộ nhớ L1 Cache của Core 1.
- Khi Core 2 đọc biến `x`, RAM vẫn trả về giá trị cũ là `0` vì chưa được cập nhật từ Core 1. Điều này dẫn đến lỗi Visibility (Tính hiển thị).

### Java Memory Model (Bản đặc tả trừu tượng):
JMM không phải là một thành phần phần cứng, mà là một bản đặc tả ngôn ngữ. JMM chia bộ nhớ làm hai thành phần chính:
1. **Main Memory (Bộ nhớ chính):** Nơi lưu trữ tất cả các biến (Instance Fields, Array Elements). Mọi Thread đều có thể truy cập vào vùng nhớ này.
2. **Local Memory (Bộ nhớ cục bộ của Thread):** Đây là sự trừu tượng hóa của CPU Cache (L1, L2, L3). Mỗi Thread sẽ có một vùng nhớ cục bộ riêng. Thread không thể trực tiếp thay đổi dữ liệu trong Main Memory. Thay vào đó, nó phải sao chép biến từ Main Memory về Local Memory, thay đổi giá trị, sau đó mới flush (đẩy) giá trị mới trở lại Main Memory.

---

## 3. The 3 Pillars of JMM (Ba nguyên tắc trụ cột của JMM)

JMM quy định tính chính xác của một chương trình đa luồng (multithreading) dựa trên 3 nguyên tắc sau:

### Trụ 1: Atomicity (Tính nguyên tử)
Tính nguyên tử đảm bảo một thao tác được thực hiện trọn vẹn và không bị gián đoạn.
- **Luật JMM:** Mọi thao tác đọc (Read) và ghi (Write) đối với các biến kiểu cơ bản (byte, short, int, float, char, boolean) và biến tham chiếu (Reference Object) đều là thao tác nguyên tử.
- **Lỗi 64-Bit Tearing:** Riêng đối với hai kiểu dữ liệu `long` và `double` (64-bit), trên kiến trúc hệ điều hành 32-bit, CPU có thể chia việc ghi dữ liệu thành hai lần (ghi 32-bit đầu tiên, sau đó ghi 32-bit còn lại). Điều này có thể gây ra lỗi dữ liệu bị xé rời (tearing bug) khi có nhiều Thread cùng truy cập. Để khắc phục, bạn cần sử dụng từ khóa `volatile` (ví dụ: `volatile long`) để ép tính nguyên tử cho biến đó.
- Thao tác `count++` bao gồm 3 bước lệnh riêng biệt (Đọc-Sửa-Ghi), do đó KHÔNG phải là thao tác nguyên tử.

### Trụ 2: Visibility (Tính hiển thị)
- **Vấn đề:** Khi Thread 1 thay đổi giá trị `flag = true` tại Local Memory của Core 1, Thread 2 chạy trên Core 2 đọc biến `flag` vẫn nhận được giá trị `false` do Thread 1 chưa flush dữ liệu xuống Main Memory.
- **Giải pháp của JMM:** Để đảm bảo tính hiển thị, bạn cần sử dụng từ khóa `volatile`, `synchronized`, hoặc các cơ chế Lock. Các cơ chế này buộc Thread phải đồng bộ giá trị với Main Memory (flush dữ liệu lập tức), đảm bảo các Thread khác luôn nhìn thấy giá trị mới nhất.

### Trụ 3: Ordering (Thứ tự thực thi lệnh)
Để tối ưu hóa hiệu suất, trình biên dịch (Compiler) và CPU được phép **thay đổi thứ tự thực thi của các dòng lệnh** (ví dụ: lệnh ở dòng 10 có thể được chạy trước lệnh ở dòng 5). 
Quá trình đảo lệnh này chỉ được phép xảy ra với điều kiện là kết quả thực thi trên môi trường đơn luồng (Single-Thread) không bị thay đổi. Quy tắc này trong JMM được gọi là **As-If-Serial Semantics (Giả định thực thi tuần tự)**.

---

## 4. The Reordering Nightmare (Vấn đề đảo thứ tự lệnh)

Hãy xem xét đoạn mã sau:
```java
int a = 0;
boolean flag = false;

// Thread 1 chạy:
public void writer() {
    a = 1;         // (1)
    flag = true;   // (2)
}

// Thread 2 chạy:
public void reader() {
    if (flag == true) { // (3)
        System.out.println(a); // (4) Sẽ in ra số mấy?
    }
}
```
**Lỗi đảo thứ tự lệnh (Instruction Reordering):**
- Theo logic thông thường: Dòng (1) chạy trước dòng (2). Do đó, nếu dòng (3) kiểm tra thấy `flag` là true thì dòng (4) chắc chắn sẽ in ra giá trị 1.
- Tuy nhiên, trong thực tế hệ thống: Compiler hoặc CPU nhận thấy biến `a` và `flag` không có sự phụ thuộc lẫn nhau về dữ liệu. Do đó, hệ thống có quyền đảo ngược thứ tự: chạy lệnh (2) trước lệnh (1).
- 👉 **Hệ quả:** Thread 1 thực thi xong dòng (2) `flag = true` nhưng bị hệ điều hành tạm dừng trước khi chạy dòng (1). Thread 2 bắt đầu thực thi, kiểm tra thấy `flag` bằng true nên tiến hành in biến `a`. Nhưng lúc này dòng (1) chưa được thực thi, nên kết quả in ra sẽ là: **0**!
- **Giải pháp:** Khai báo biến với từ khóa `volatile`: `volatile boolean flag`. (Sẽ tìm hiểu chi tiết ở bài 197 - Memory Barrier).

---

## 5. The Happens-Before Promise (Quy tắc Happens-Before)

Để ngăn chặn hệ thống đảo thứ tự lệnh một cách thiếu an toàn, JMM định nghĩa một khái niệm gọi là **Happens-Before** (sẽ được giải thích kỹ ở bài 196). Đây là một hợp đồng đồng bộ hóa để đảm bảo rằng kết quả từ các thao tác của lệnh A (xảy ra trước) sẽ được hiển thị đầy đủ và chính xác cho lệnh B (xảy ra sau).

---

## 6. Interview Questions

**1. [Deep] Tại sao từ khóa `synchronized` không những ngăn chặn được Race Condition (bằng cách khóa tài nguyên) mà còn giải quyết được cả 2 lỗi về Visibility và Instruction Reordering của JMM?**
- **Mục đích của câu hỏi:** Kiểm tra mức độ hiểu biết về cách Monitor Lock đáp ứng cả 3 trụ cột của JMM.
- **Giải thích / Trả lời:** Từ khóa `synchronized` là một công cụ toàn diện giúp đáp ứng đủ cả 3 tiêu chuẩn của JMM:
1. **Atomicity (Tính nguyên tử):** Các Thread khác bị chặn lại bên ngoài khối lệnh `synchronized`, do đó các thao tác bên trong được đảm bảo tính nguyên tử tuyệt đối do chỉ có một Thread được thực thi tại một thời điểm.
2. **Visibility (Tính hiển thị):** JMM quy định rằng hành động Unlock (Mở khóa) sẽ tự động flush dữ liệu từ Local Memory xuống Main Memory (RAM). Hành động Lock (Đóng khóa) sẽ làm mới (refresh) dữ liệu trong Local Cache bằng cách đọc dữ liệu mới nhất từ Main Memory. Điều này đảm bảo mọi Thread khi bước vào khối lệnh đều nhìn thấy giá trị thay đổi mới nhất.
3. **Ordering (Thứ tự thực thi lệnh):** CPU vẫn có quyền đảo lệnh bên trong nội bộ khối mã `synchronized` nhằm mục đích tối ưu hóa. Tuy nhiên, vì các Thread khác đều bị chặn đứng bên ngoài khối lệnh, nên chúng sẽ không bị ảnh hưởng bởi việc các lệnh bên trong có bị đảo hay không. Từ góc nhìn bên ngoài, hiệu ứng thực thi vẫn đảm bảo tuân thủ tính chất tuần tự (As-if-serial).

**2. [System Design] Có nên gắn từ khóa `volatile` cho các biến kiểu `double` trên kiến trúc hệ điều hành 32-bit để tránh lỗi 64-bit tearing không? Hậu quả là gì?**
- **Mục đích của câu hỏi:** Hiểu về tối ưu hóa và đảm bảo tính Atomicity khi sử dụng volatile trên các kiểu dữ liệu 64-bit.
- **Giải thích / Trả lời:** HOÀN TOÀN CHÍNH XÁC! Theo JMM, các thao tác đọc ghi trên các biến cơ bản là nguyên tử, ngoại trừ kiểu dữ liệu `long` và `double`. Trên các hệ thống 32-bit, để đảm bảo việc đọc ghi nguyên vẹn dữ liệu 64-bit không bị cắt đôi (tearing bug), bạn bắt buộc phải khai báo biến bằng `volatile` (ví dụ: `volatile double myData;`). Bắt đầu từ phiên bản Java 5 (JSR-133), JMM đảm bảo tính nguyên tử (Atomicity) đối với các thao tác đọc, ghi cho tất cả các biến khai báo bằng `volatile`, bao gồm cả dữ liệu kiểu `long` và `double`.

## 7. Exercises

- **Basic:** Tạo class `VisibilityTest` với một biến boolean tĩnh: `boolean stop = false;` (không dùng từ khóa `volatile`). Tạo Thread 1 chạy một vòng lặp `while(!stop) { // Không viết gì trong vòng lặp }`. Từ hàm Main (tương ứng với một Thread khác), hãy chờ khoảng 1 giây (Thread.sleep) rồi gán `stop = true;`. Chạy chương trình và quan sát: bạn sẽ thấy Thread 1 bị treo vĩnh viễn trong vòng lặp vô tận, bất chấp việc Main Thread đã thay đổi biến `stop`. Sau đó, hãy khắc phục vấn đề bằng cách thêm từ khóa `volatile` trước biến `stop` và quan sát Thread 1 dừng ngay lập tức khi biến thay đổi!
- **Implementation:** Viết một class `ReorderingTest`. Tạo một vòng lặp chạy hàng triệu lần. Trong mỗi lần lặp, cấp phát 4 biến: `a=0, b=0, x=0, y=0`. Thread 1 thực thi: `a=1; x=b;`. Thread 2 thực thi: `b=1; y=a;`. Đợi cả 2 thread chạy xong và kiểm tra điều kiện in ra màn hình nếu xảy ra trường hợp `x == 0 && y == 0`. (Trường hợp này rất hiếm khi xảy ra nhưng vẫn có thể bắt được. Đây chính là bằng chứng xác thực rằng CPU đã tự ý đảo ngược thứ tự lệnh - đưa dòng lệnh cập nhật giá trị xuống bên dưới dòng đọc giá trị).

## 8. References & Cross References
- **See Also:** [196-Happens-Before.md](196-Happens-Before.md), [197-Memory-Barriers.md](197-Memory-Barriers.md).
- **Prerequisites:** [80-Synchronizers].
- **Official Documentation:** [JSR-133: Java Memory Model and Thread Specification (JCP)](https://www.jcp.org/en/jsr/detail?id=133).
