```yaml
Difficulty: Extreme
Prerequisites:
  - 178-Synchronization
  - JVM Memory Model Basics
Estimated Reading Time: 35 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Dùng để loại ứng viên trung bình, chọn ứng viên Architect)
Production Importance: High (Hiểu cội nguồn độ trễ hệ thống do cơ chế khóa)
Java Version:
  - 1.6 (Bản cập nhật thay đổi hoàn toàn thuật toán khóa ở cấp độ lõi)
```

# 179 - Khóa nội tại và nâng cấp khóa (Intrinsic Locks & Lock Escalation)

## 1. Learning Objective (Mục tiêu học tập)
Ở chương 178, bạn đã biết từ khóa `synchronized` sử dụng một Object làm khóa. Nhưng đã bao giờ bạn tự hỏi: *Chính xác thì thông tin về khóa được lưu trữ ở đâu trên Object đó?* Và tại sao `synchronized` từng bị coi là rất chậm ở Java 1.5 nhưng lại được cải thiện hiệu suất đáng kể từ Java 1.6 trở đi?
Kết thúc chương này, bạn sẽ hiểu rõ kiến trúc **Object Header** của JVM. Tìm hiểu sự tiến hóa của các trạng thái khóa bao gồm **Khóa thiên vị (Biased Locking)**, **Khóa nhẹ (Lightweight Locking)** và **Khóa nặng (Heavyweight Locking)**. Đây là những kỹ thuật tối ưu hóa phần cứng ở mức độ bit giúp cải thiện hiệu suất của Java.

## 2. The Object Header (Nơi lưu trữ trạng thái khóa)

Bất kỳ một Object nào khi được khởi tạo bằng từ khóa `new` trong bộ nhớ (ví dụ `new Object()`), máy ảo HotSpot JVM không chỉ lưu trữ các trường dữ liệu của đối tượng đó mà còn tự động thêm vào một phần dữ liệu gọi là **Object Header**.
Header này bao gồm 2 phần chính:
1. **Klass Pointer:** Con trỏ tham chiếu đến metadata của class, xác định đối tượng thuộc về class nào.
2. **Mark Word:** Một không gian bộ nhớ 32-bit hoặc 64-bit chứa các thông tin trạng thái của đối tượng như HashCode, số thế hệ Garbage Collection, **và quan trọng nhất: các bit trạng thái khóa (Lock State Bits)**.

👉 Khi một Thread thực thi khối lệnh `synchronized(obj)`, nó không gọi xuống hệ điều hành ngay lập tức. Việc đầu tiên nó làm là kiểm tra **Mark Word** của đối tượng `obj` để xác định xem khóa đang ở trạng thái rảnh hay đang bị chiếm giữ bởi một Thread khác.

---

## 3. The 4 States of Intrinsic Locks (4 trạng thái của khóa nội tại)

Trước Java 6, việc sử dụng từ khóa `synchronized` luôn đi kèm với việc gọi trực tiếp xuống hệ điều hành thông qua Monitor Lock, gây ra chi phí hiệu năng rất lớn do phải chuyển đổi ngữ cảnh (context switch). Từ Java 6, JDK đã áp dụng cơ chế **Lock Escalation (Nâng cấp khóa)**. Trạng thái khóa giờ đây có thể chuyển đổi qua lại giữa 4 cấp độ được lưu trữ trực tiếp trong Mark Word của Object:

### Trạng thái 0: Không khóa (Unlocked / Lock-Free)
Mark Word ở trạng thái bình thường. Không có bất kỳ Thread nào đang giữ khóa thông qua lệnh `synchronized` trên Object này.

### Trạng thái 1: Khóa thiên vị (Biased Locking)
**Bối cảnh:** Thống kê cho thấy trong hầu hết các trường hợp sử dụng `synchronized`, thường chỉ có **một Thread duy nhất** truy cập vào khối mã đồng bộ hóa mà không hề có sự cạnh tranh.
**Cơ chế hoạt động:** 
Khi Thread-1 lần đầu tiên đi vào khối `synchronized`, JVM nhận thấy khóa đang trống. Thay vì sử dụng các chỉ thị phần cứng nặng nề như CAS hay gọi hệ điều hành, JVM chỉ cần ghi ID của Thread-1 vào Mark Word và đánh dấu trạng thái là "Biased" (Thiên vị).
Những lần sau, nếu Thread-1 tiếp tục truy cập vào khối lệnh `synchronized` này, JVM chỉ cần kiểm tra xem ID trong Mark Word có khớp với ID của Thread-1 hay không. Nếu khớp, Thread-1 được phép thực thi ngay lập tức mà không phải tốn thêm bất kỳ chi phí khóa nào, tốc độ truy cập gần như bằng với việc gọi một hàm bình thường.

### Trạng thái 2: Khóa nhẹ (Lightweight Locking)
**Bối cảnh:** Xuất hiện một Thread khác (Thread-2) truy cập vào khối `synchronized`. Thread-2 kiểm tra Mark Word và phát hiện khóa đang thiên vị Thread-1. Lúc này sự cạnh tranh bắt đầu xảy ra.
**Cơ chế nâng cấp khóa:**
1. Trạng thái Khóa thiên vị (Biased Locking) bị thu hồi (Revocation).
2. JVM nâng cấp khóa lên thành **Lightweight Lock** (Khóa nhẹ). Quá trình tranh chấp khóa giờ đây sử dụng kỹ thuật phần cứng `CAS (Compare-And-Swap)`.
3. Nếu Thread-2 thấy khóa đang bị chiếm giữ, nó không lập tức chuyển sang trạng thái chờ đợi (`BLOCKED`) của hệ điều hành. Thay vào đó, nó sẽ thực hiện **Spin-Lock (Khóa xoay vòng)**: Thread-2 chạy một vòng lặp liên tục kiểm tra xem khóa đã được giải phóng chưa.
👉 **Lợi thế:** Nếu khối mã đồng bộ hóa được thực thi rất nhanh, Thread-1 sẽ giải phóng khóa trong thời gian ngắn. Lúc này Thread-2 đang Spin-Lock sẽ nhận lấy khóa và chạy tiếp. Cách tiếp cận này giúp hệ thống tránh được chi phí Context Switch đắt đỏ do phải gọi hệ điều hành.

### Trạng thái 3: Khóa nặng (Heavyweight Locking)
**Bối cảnh:** Thread-2 thực hiện `Spin-Lock` vượt quá số vòng giới hạn mà vẫn chưa lấy được khóa (do Thread-1 giữ khóa quá lâu). 
**Cơ chế nâng cấp khóa cuối cùng:** 
Do việc quay vòng liên tục sẽ gây lãng phí CPU, JVM quyết định nâng cấp khóa lên mức cao nhất: **Heavyweight Lock (Khóa nặng - Monitor Lock)**.
1. JVM yêu cầu hệ điều hành can thiệp. Thread-2 sẽ bị hệ điều hành đưa vào trạng thái ngủ `BLOCKED`.
2. JVM cấu hình Object để liên kết với một cấu trúc Monitor của hệ điều hành, bao gồm hàng đợi (Queue) các Thread đang chờ khóa. Việc sử dụng Monitor gây ra chuyển đổi ngữ cảnh (Context Switch), làm giảm hiệu năng hệ thống nếu xảy ra quá thường xuyên.

---

## 4. One-Way Street Rule (Quy luật nâng cấp khóa một chiều)

> [!CAUTION]
> **Quy luật nâng cấp một chiều**: Trạng thái khóa có thể được JVM nâng cấp liên tục từ "Thiên vị" ➔ "Nhẹ" ➔ "Nặng" khi sự cạnh tranh gia tăng. 
> **Tuy nhiên, mức độ khóa sẽ không bao giờ được giảm cấp.** Nếu khóa trên một Object đã bị đẩy lên mức "Khóa nặng", nó sẽ duy trì ở mức này cho đến khi kết thúc vòng đời. Bất kỳ Thread nào truy cập sau này, dù không có cạnh tranh đi chăng nữa, cũng sẽ phải chịu chi phí của Khóa nặng.

👉 Lời khuyên tối ưu hiệu năng: Khối mã bên trong `synchronized` nên được giữ ngắn nhất có thể. Điều này giúp các Thread giải phóng khóa nhanh chóng, giảm thiểu tối đa khả năng xảy ra cạnh tranh dẫn đến việc JVM phải vĩnh viễn nâng cấp thành Khóa nặng.

---

## 5. Interview Questions

**1. [Deep] Tại sao ở Java 1.5 người ta thường khuyên tránh dùng `synchronized` mà chuyển sang dùng `ReentrantLock`, nhưng từ Java 1.6 trở đi, JDK lại khuyến khích sử dụng lại `synchronized`? Yếu tố nào trong cấu trúc JVM đã đem lại sự hồi sinh này?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về cơ chế Lock Escalation (Nâng cấp khóa) bên dưới JVM.
- **Giải thích / Trả lời:** Nguyên nhân chính nằm ở tính năng **Lock Escalation**. Trước Java 1.6, `synchronized` hoạt động bằng cách gọi trực tiếp hệ điều hành để sử dụng Monitor Lock (Khóa nặng), dẫn đến chi phí Context Switching rất cao. Do đó `ReentrantLock` với cơ chế sử dụng CAS và Spin-Lock mang lại hiệu suất vượt trội hơn.
Tuy nhiên, từ Java 1.6, JVM đã tích hợp cơ chế Khóa thiên vị (Biased Locking) và Khóa nhẹ (Lightweight Locking) dựa trên CAS trực tiếp vào nền tảng của `synchronized`. Khi không có cạnh tranh gay gắt, `synchronized` sẽ có tốc độ tương đương hoặc thậm chí vượt qua `ReentrantLock`. Hơn nữa, `synchronized` có ưu điểm vượt trội là không đòi hỏi lập trình viên phải gọi thủ công hàm `unlock()` trong khối `finally`, hạn chế lỗi rò rỉ khóa (lock leak). Vì vậy, `synchronized` được ưu tiên sử dụng trở lại trong các phiên bản Java hiện đại.

**2. [System Design] Có lỗi nghiêm trọng nào tiềm ẩn trong đoạn code sau không? `private Integer count = 0; public void d() { synchronized(count) { count++; } }`**
- **Mục đích của câu hỏi:** Kiểm tra kiến thức về tính bất biến (immutability) của đối tượng được dùng làm khóa.
- **Giải thích / Trả lời:** Đây là một lỗi nghiêm trọng làm mất đi sự an toàn đa luồng (Thread-Safe). Bạn đang dùng đối tượng `count` để làm khóa cho `synchronized`. Vấn đề nằm ở lệnh `count++`. Thực chất quá trình này được JVM dịch thành `count = Integer.valueOf(count.intValue() + 1);`. Lớp `Integer` là một lớp bất biến (immutable), nên mỗi phép toán thay đổi giá trị sẽ tạo ra một đối tượng `Integer` hoàn toàn mới trong bộ nhớ.
Hậu quả: 
Thread-1 sử dụng Object cũ mang giá trị 0 làm khóa. Sau khi Thread-1 thực hiện `count++`, biến tham chiếu `count` sẽ trỏ tới một Object mới mang giá trị 1. 
Khi Thread-2 tiếp cận, nó nhận thấy Object 1 chưa bị ai khóa nên lập tức truy cập vào. Cả hai Thread sẽ chạy song song đồng thời do đang giữ khóa trên 2 Object hoàn toàn khác nhau. Điều này khiến `synchronized` trở nên vô tác dụng và dẫn tới hiện tượng Data Race.

## 6. Exercises

- **Basic:** Sử dụng thư viện `JOL (Java Object Layout)`. Viết code khởi tạo một đối tượng bất kỳ và dùng `ClassLayout.parseInstance(obj).toPrintable()` để in ra cấu trúc bộ nhớ của đối tượng. Quan sát vùng nhớ Object Header, đặc biệt là Mark Word, để thấy các bit biểu diễn trạng thái khóa trong thực tế.
- **Implementation:** Viết một đoạn chương trình mô phỏng sự cạnh tranh khóa trên một Object. Bắt đầu với một Thread truy cập để đạt trạng thái Khóa thiên vị (Biased Locking). Sau đó chạy thêm Thread thứ hai và dùng hàm `Thread.sleep()` để ép Thread thứ nhất giữ khóa lâu hơn, tạo ra sự cạnh tranh (Contention). Theo dõi hiện tượng nâng cấp khóa từ Khóa thiên vị lên Khóa nhẹ (Lightweight) và cuối cùng là Khóa nặng (Heavyweight).

## 7. References & Cross References
- **See Also:** [178-Synchronization.md](178-Synchronization.md), [181-ReentrantLock.md](181-ReentrantLock.md).
- **Prerequisites:** [Memory Model Advanced] (JVM Architecture).
- **Official Documentation:** [HotSpot Synchronization Whitepaper (Oracle / OpenJDK)](https://wiki.openjdk.org/display/HotSpot/Synchronization).
