# 01 - Ngăn xếp thực thi (Stack Memory)

## 1. Purpose

Chào mừng bạn đến với **Module 04 - Memory Management (Quản lý bộ nhớ)**.
Ở module trước, chúng ta đã có cái nhìn lướt qua về Runtime Data Areas. Trong module này, chúng ta sẽ cầm kính lúp soi chiếu cực kỳ chi tiết vào từng vùng nhớ, bắt đầu với **Stack Memory (Ngăn xếp JVM)**.
Mục tiêu của chương này là mổ xẻ cấu trúc bên trong của một Stack Frame, hiểu cách JVM lưu trữ biến cục bộ, và nhận thức được tại sao Stack lại là vùng nhớ an toàn tuyệt đối và có tốc độ xử lý nhanh nhất.

## 2. Prerequisite

- Nắm vững khái niệm về luồng (Thread) cơ bản.
- Đã đọc qua chương `04-Runtime-Data-Area` của Module 03 (Hiểu phân loại Thread-Shared và Thread-Private).

## 3. Overview

**Java Virtual Machine Stack (Ngăn xếp JVM)** là vùng nhớ được tạo ra riêng biệt cho từng Luồng (Thread) ngay tại thời điểm luồng đó ra đời.
Đúng như tên gọi của nó, Stack hoạt động theo cơ chế LIFO (Last-In-First-Out / Vào sau Ra trước). Nhiệm vụ sống còn của Stack là quản lý quá trình thực thi hàm (Method execution). Cứ mỗi lần bạn gọi một hàm, JVM đẩy một khối dữ liệu vào Stack. Khối dữ liệu đó được gọi là **Stack Frame**.

Đặc tính quan trọng nhất: **Thread-Private (Sở hữu riêng)**. Biến lưu trên Stack của luồng A thì luồng B tuyệt đối không thể nhìn thấy hay chạm vào. Do đó, vùng nhớ này "miễn nhiễm" với các lỗi đồng bộ hóa (Thread-safety).

## 4. Core Concept

Khi một hàm được gọi, một **Stack Frame** được đẩy (Push) vào Stack. Hãy xem bên trong một Frame chứa những gì:

1. **Mảng biến cục bộ (Local Variable Array):**
   Một mảng chứa tất cả các tham số truyền vào hàm và các biến cục bộ (local variables) khai báo bên trong hàm đó. Điều thú vị là kích thước của mảng này đã được Compiler tính toán chính xác từ lúc biên dịch ra bytecode, do đó JVM không mất thời gian dò tìm lúc chạy.
2. **Ngăn xếp toán hạng (Operand Stack):**
   Đây chính là cái "bàn làm việc" của hàm (đã học ở bài Bytecode). Bất cứ phép tính cộng trừ nhân chia nào cũng phải bốc dữ liệu từ Local Variable Array, ném lên Operand Stack, tính toán, rồi cất ngược lại.
3. **Dữ liệu khung (Frame Data):**
   Chứa các thông tin hỗ trợ như:
   - Tham chiếu tới *Runtime Constant Pool* của class hiện tại.
   - Giá trị trả về của hàm (Return value).
   - Bảng bắt lỗi (Exception Dispatch Table) để biết nếu có lỗi thì quăng vào khối `catch` nào.

## 5. Internal Mechanism

### Bí mật của từ khóa `this` trong Local Variable Array
Có một cơ chế ngầm cực kỳ thú vị bên trong Mảng biến cục bộ:
- Đối với **Hàm tĩnh (Static method):** Nếu hàm có tham số `int a`, thì tham số này được cất ở ô số `0` (Index 0) của mảng.
- Đối với **Hàm đối tượng (Instance method):** Nếu hàm có tham số `int a`, thì tham số này KHÔNG nằm ở ô số 0. Ô số `0` luôn luôn được JVM ngầm định giành trước để chứa từ khóa `this` (Biến trỏ đến chính object đang gọi hàm). Tham số `a` sẽ bị đẩy sang ô số `1`.

Đây là lý do tại sao bên trong hàm static, bạn không thể gọi `this`, bởi vì ô số 0 của hàm static không hề trỏ đến object nào cả!

## 6. Example

Vẽ sơ đồ Stack cho đoạn code sau:

```java
public void methodA() {
    int x = 10;
    methodB(x);
}

public void methodB(int param) {
    int y = 20;
    // Đang thực thi ở đây
}
```

*Trạng thái của JVM Stack lúc này:*
```text
|-------------------|  <-- Đỉnh Stack (Top)
|  Frame: methodB   |  
|  [this, param=10, y=20] (Local Var Array)
|-------------------|
|  Frame: methodA   |
|  [this, x=10]       (Local Var Array)
|-------------------|
|  Frame: main      |
|-------------------|  <-- Đáy Stack (Bottom)
```
Khi `methodB` chạy xong, Frame của nó lập tức bị Hủy (Pop). Khung `methodA` trở thành đỉnh mới và tiếp tục chạy. 

## 7. Common Mistakes

- **Lầm tưởng: "Mọi biến kiểu nguyên thủy (primitive) đều nằm trên Stack"**
  Rất nhiều tài liệu mạng viết lấp lửng câu này khiến Newbie hiểu lầm. Câu chính xác phải là: "Các biến NGUYÊN THỦY CỤC BỘ (khai báo trong hàm) thì nằm trên Stack". 
  Nếu bạn khai báo `private int age;` ở cấp độ Class (thuộc tính của Đối tượng). Dù `age` là kiểu nguyên thủy, nhưng nó là cấu phần của Đối tượng, nên nó NẰM TRÊN HEAP!
- **Lầm tưởng: "String là kiểu nguyên thủy nên nằm trên Stack"**
  String trong Java là một Object, không phải kiểu nguyên thủy. Câu lệnh `String s = "Hello"`, thì chỉ có **biến tham chiếu (con trỏ) `s`** nằm ở Stack, còn bản thân chuỗi "Hello" nằm trọn ở trên Heap.

## 8. Edge Cases

### StackOverflowError
- **Bản chất:** Xảy ra khi một Thread đẩy quá nhiều Frame vào Stack, vượt quá dung lượng tối đa mà hệ điều hành cấp cho Stack đó.
- **Nguyên nhân cốt lõi:** 99.9% là do lỗi lập trình viên viết hàm Đệ quy (Recursion) mà quên viết điều kiện dừng (Base case), hoặc hai hàm gọi chéo nhau liên tục (Circular invocation).
- Khác hoàn toàn với OutOfMemoryError (thiếu RAM). StackOverflow là lỗi lố chiều sâu.

## 9. Performance Consideration

Tại sao Lập trình viên giỏi luôn cố gắng khai báo biến cục bộ (Local variable) thay vì biến toàn cục (Global/Instance variable) nếu có thể?
1. **Tốc độ tia chớp:** Cấp phát bộ nhớ trên Stack thực chất chỉ là hành động "dịch chuyển một con trỏ" lên trên một chút. Tốc độ này nhanh hơn hàng ngàn lần so với việc tìm khoảng trống trên Heap.
2. **Dọn rác tự động bằng phần cứng:** Khi hàm kết thúc, con trỏ Stack tụt xuống, vùng nhớ tự động bị ghi đè. Cực kỳ sạch sẽ. Garbage Collector (GC) của JVM hoàn toàn không phải mất một chu kỳ CPU nào để dọn dẹp Stack. Dùng nhiều Stack = Giảm tải cho GC = Ứng dụng chạy mượt hơn.

## 10. Best Practices

- **Tuning JVM Stack Size (`-Xss`):**
  - Cờ `-Xss` dùng để định nghĩa kích thước của một Thread Stack (Mặc định trên hệ điều hành 64-bit thường là 1MB).
  - *Khi nào nên tăng?* Khi bạn có thuật toán đệ quy xử lý cây dữ liệu cực sâu, hoặc dùng parser XML sâu, báo lỗi StackOverflow. Chạy `java -Xss2m` để tăng lên 2MB.
  - *Khi nào nên giảm?* Trên server Microservice chỉ có 1GB RAM. Kích thước 1MB/Stack nghĩa là 1000 Threads sẽ ăn hết sạch 1GB RAM (chưa kể Heap). Nếu ứng dụng của bạn gọi hàm nông gọn gàng, giảm `-Xss256k` sẽ giúp Server tạo được lượng Thread lớn gấp 4 lần trên cùng mức RAM!

## 11. Interview Questions

1. **Bên trong một Stack Frame chứa những thông tin cốt lõi nào?**
   *Gợi ý:* Chứa 3 thứ chính: Local Variable Array (Lưu tham số và biến cục bộ), Operand Stack (Bàn làm việc tính toán), và Frame Data (Bảng ngoại lệ, giá trị trả về).
2. **Sự khác biệt về cách lưu trữ biến của hàm static và non-static trên Stack là gì?**
   *Gợi ý:* Hàm non-static ngầm định chiếm ô số 0 của Local Variable Array để lưu từ khóa `this`. Hàm static không có `this` nên ô số 0 được dùng cho tham số đầu tiên.
3. **Giải thích câu nói "Biến trên Stack là Thread-Safe".**
   *Gợi ý:* Mỗi luồng (Thread) có một vùng Stack riêng biệt vật lý. Không có luồng nào có thể xâm phạm Stack Frame của luồng khác, do đó dữ liệu bên trong không bao giờ bị tình trạng Data Race (chạy đua đa luồng).

## 12. Exercises

**Đo lường độ sâu của Stack:**
1. Hãy viết một class `StackDepth`:
   ```java
   public class StackDepth {
       private static int count = 0;
       public static void recursiveCall() {
           count++;
           recursiveCall();
       }
       public static void main(String[] args) {
           try {
               recursiveCall();
           } catch (Throwable e) { // Bắt Throwable vì StackOverflowError là Error chứ không phải Exception
               System.out.println("Độ sâu tối đa đạt được: " + count);
           }
       }
   }
   ```
2. Chạy chương trình với tham số mặc định và ghi lại con số (Ví dụ: ~10,000).
3. Chạy lại chương trình với lệnh `java -Xss256k StackDepth`. Ghi lại con số.
4. Chạy lại chương trình với lệnh `java -Xss2m StackDepth`. Bạn sẽ thấy số lượng hàm gọi lồng nhau tăng hay giảm tuyến tính theo kích thước `-Xss`.

## 13. References

- [JVM Specification - Chapter 2.5.2: Java Virtual Machine Stacks](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5.2)
- [Baeldung - JVM Stack and Heap](https://www.baeldung.com/java-stack-heap)
