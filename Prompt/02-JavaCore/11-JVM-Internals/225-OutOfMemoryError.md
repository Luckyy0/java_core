# 02 - Vùng nhớ Heap (Heap Memory)

## 1. Purpose

Chương này đi sâu vào **Heap Memory** - vùng nhớ to lớn nhất, phức tạp nhất và cũng là "trái tim" của JVM. 
Mục tiêu là hiểu rõ kiến trúc phân chia thế hệ bên trong Heap (Eden, Survivor, Tenured), nắm được cách JVM chống lại sự phân mảnh bộ nhớ, và hiểu tại sao việc Tuning Heap lại là kỹ năng "hái ra tiền" của các Senior/DevOps Engineers khi vận hành hệ thống.

## 2. Prerequisite

- Đã đọc qua chương `04-Runtime-Data-Area` của Module 03 (Hiểu vị trí của Heap trong bức tranh tổng thể).
- Nắm vững khái niệm Khả năng chạm tới (Reachability) để biết khi nào một Đối tượng biến thành rác.

## 3. Overview

**Heap** là vùng nhớ dùng chung (Thread-Shared). Nghĩa là dù bạn có 1 Thread hay 1000 Threads, tất cả đều tạo Object và ném vào chung một cái Heap duy nhất. Do đó, truy cập Heap cần có cơ chế đồng bộ (Synchronization) khiến nó chậm hơn Stack một chút.
Mọi Đối tượng (Objects) sinh ra bởi từ khóa `new` và mọi Mảng (Arrays) đều sống trên Heap. Ngược lại với Stack (tự hủy ngay khi hàm kết thúc), các Object trên Heap sống rất dai. Chúng chỉ bị tiêu hủy khi **Garbage Collector (GC)** quét qua và xác nhận rằng chúng đã mất liên kết (trở thành rác).

## 4. Core Concept

Bên trong Heap không phải là một bãi đất trống lộn xộn. Nó được quy hoạch cực kỳ bài bản theo **Kiến trúc Phân thế hệ (Generational Heap Layout)**. Heap được chia thành 2 phần chính (Áp dụng cho các GC truyền thống như Parallel, CMS):

1. **Young Generation (Thế hệ trẻ):** Vùng đất dành cho lính mới. Vùng này lại được chia làm 3 ô nhỏ:
   - **Eden Space:** Mọi đối tượng vừa được `new` ra đều rớt xuống đây đầu tiên.
   - **Survivor 0 (S0) & Survivor 1 (S1):** Hai vùng lánh nạn dành cho những đối tượng "sống sót" (Survive) sau các đợt càn quét của GC ở Eden.
2. **Old Generation / Tenured Space (Thế hệ già):** Vùng đất dành cho các bão lão. Chứa những Object có tuổi thọ cao (Sống dai qua hàng chục lần càn quét ở vùng Trẻ) hoặc những Object có kích thước siêu to khổng lồ ngay từ lúc mới sinh ra.

Ngoài ra, nằm bên trong Heap còn có một khu vực đặc biệt tên là **String Pool (Hồ chứa chuỗi)** chuyên dùng để lưu trữ và tái sử dụng các chuỗi Hằng số (String Literals).

## 5. Internal Mechanism

### Vòng đời của một Object qua các thế hệ
Tại sao lại phải chia ra Eden, S0 và S1 rối rắm như vậy? Hãy xem cách JVM dọn rác (Minor GC) để hiểu thuật toán **Mark-and-Copy** (Đánh dấu và Sao chép):

1. **Vào đời:** Lập trình viên gọi lệnh `new User()`. Object rớt thẳng vào vùng **Eden**.
2. **Đợt càn quét 1 (Minor GC):** Khi Eden ĐẦY, GC lập tức phong tỏa vùng Young, quét qua Eden. Những ai là rác thì bị xóa. Những ai ĐANG SỐNG sẽ được **Copy** (Chép) sang vùng **S0**. Sau khi Copy xong, toàn bộ vùng Eden được xóa sạch bóng. Tuổi (Age) của Object được tăng lên 1.
3. **Đợt càn quét 2:** Eden lại ĐẦY. Lần này GC quét qua cả Eden và S0. Ai còn sống ở cả 2 khu vực này sẽ được **Copy** sang vùng **S1**. Sau đó, xóa sạch cả Eden và S0. Tuổi lại tăng lên 2.
4. **Đợt càn quét 3:** Tương tự, Copy những kẻ sống sót từ Eden và S1 về lại S0. 
5. **Thăng cấp (Promotion):** Khi một Object bị copy qua lại giữa S0 và S1 quá nhiều lần (Mặc định là **15 lần**, cấu hình qua cờ `-XX:MaxTenuringThreshold`), GC kết luận: "Tên này sống quá dai rồi". Nó quyết định nhấc bổng Object này ném qua vùng **Old Generation**. 

*Mục đích của việc Copy qua lại giữa S0 và S1 là gì?* Chống phân mảnh bộ nhớ (Fragmentation)! Nhờ việc bê nguyên cục các Object còn sống ném sang vùng kia, vùng nhớ mới luôn luôn xếp khít nhau gọn gàng, giúp tăng tốc độ cấp phát RAM sau này.

## 6. Example

Vẽ luồng đi của Object:

```text
[Từ khóa 'new'] 
      |
      v
+------------+       Minor GC      +-------------+
|   EDEN     |  -----------------> |  S0 / S1    |
+------------+       (Copy)        +-------------+
                                         |
                                         | Tuổi > 15
                                         v
                                   +-------------+
                                   |   OLD GEN   |
                                   +-------------+
                                         |
                                         | Cực kỳ lâu sau... (Full GC)
                                         v
                                     (Bị xóa)
```

## 7. Common Mistakes

- **Lầm tưởng: "Khi hàm kết thúc, các Object tạo trong hàm bị GC thu hồi ngay lập tức".**
  Sai. Lệnh thu hồi chỉ được kích hoạt khi **Eden Space bị ĐẦY**. Nếu RAM máy chủ của bạn quá to (Heap 100GB) mà bạn chỉ chạy một chương trình nhỏ bé, vòng lặp đời người của Object rác đó có thể kéo dài... cả tháng trời mà chả bị ai đụng đến.
- **Set Heap (-Xmx) to hết cỡ RAM vật lý:**
  Nếu máy chủ có 16GB RAM, newbie thường set `-Xmx14g`. Hậu quả: Khi Old Gen ĐẦY, JVM sẽ kích hoạt Full GC (Quét toàn bộ Heap 14GB). Thời gian Stop-The-World (ứng dụng bị đóng băng) có thể lên tới hàng phút! Ứng dụng dường như chết hoàn toàn trong mắt User. Đừng bao giờ set Heap to nếu không dùng các thuật toán GC hiện đại (như G1, ZGC).

## 8. Edge Cases

- **Object Khổng lồ (Humongous Object):**
  Điều gì xảy ra nếu bạn tạo một mảng `byte[] data = new byte[200 * 1024 * 1024];` (Dài 200MB)?
  Kích thước này có thể to hơn cả vùng Eden. Nó cũng không thể Copy qua lại giữa S0 và S1 vì quá to, quá tốn CPU. JVM đủ thông minh để bẻ luật: Nó ném thẳng mảng 200MB này vào vùng **Old Generation** ngay lập tức.
- **OutOfMemoryError (OOM):**
  Lỗi OOM xảy ra khi nào? Không phải ngay khi Heap báo đầy. Mà là khi Heap đầy -> JVM huy động GC dọn rác (Full GC) -> Nhưng dọn xong, đa phần Object toàn là đồ đang xài (reachable), không dọn được bao nhiêu -> Tiếp tục không đủ RAM để cấp phát. Tức là JVM đầu hàng, lúc này lỗi OOM mới bị bắn ra.

## 9. Performance Consideration

Tại sao lại có Tỉ lệ vàng (Ratios) giữa các phân vùng?
Theo mặc định, JVM cấu hình `-XX:NewRatio=2` (Old to GẤP ĐÔI Young). Và `-XX:SurvivorRatio=8` (Eden chiếm 80% vùng Young, S0 và S1 mỗi vùng 10%).
- *Tại sao Old lại to hơn Young?* Vì Full GC (dọn Old) cực kỳ chậm, tốn nhiều chi phí. Old to hơn để kéo dài thời gian giữa các lần Full GC, giúp Server chạy trơn tru lâu hơn.
- *Tại sao Eden to gấp 8 lần Survivor?* Trở lại "Giả thuyết thế hệ" ở chương trước: 98% đối tượng rớt vào Eden sẽ "chết yểu". Nên GC chỉ việc xóa trắng Eden là chính. Chỉ khoảng 2-5% sống sót để nhồi vào Survivor, nên Survivor không cần to, chỉ cần 10% là đủ chứa rồi.

## 10. Best Practices

- **Luôn cấu hình Xms BẰNG Xmx:**
  Nhắc lại nguyên tắc Vàng trên Production: `-Xms` (Khởi tạo) BẰNG `-Xmx` (Tối đa). 
  Tại sao? Nếu Xms nhỏ hơn Xmx, khi hệ thống quá tải, JVM sẽ phải giao tiếp với Hệ điều hành (Linux/Windows) để làm thủ tục "Xin thêm RAM". Quá trình giấy tờ này tốn thời gian, gây ra độ trễ (Latency) không đáng có. Cấp phát đủ một cục ngay từ giây phút khởi động là cách tốt nhất.
- **Lấy Heap Dump khi hệ thống sập:**
  Thêm cờ `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/java_heap_dump.hprof`. Khi Server sập vì OOM, nó sẽ tạo ra một file hprof. Tải file này về, mở bằng **Eclipse MAT** để phân tích nguyên nhân gốc (thường do Memory Leak).

## 11. Interview Questions

1. **Trình bày kiến trúc các phân vùng bên trong bộ nhớ Heap.**
   *Gợi ý:* Chia 2 thế hệ chính: Young Generation (Gồm Eden, Survivor 0, Survivor 1) và Old Generation. (Nhấn mạnh: Java 8+ không còn PermGen trong Heap nữa, nó thành Metaspace ở Native Memory).
2. **Tại sao Young Generation lại cần đến 2 vùng Survivor (S0 và S1)?**
   *Gợi ý:* Để thực hiện thuật toán Mark-and-Copy. Việc copy toàn bộ Object sống sót từ vùng này sang vùng kia giúp loại bỏ sự phân mảnh bộ nhớ (Fragmentation), giúp việc cấp phát Object sau đó nhanh như tốc độ của Stack.
3. **Quá trình Promotion (Thăng cấp) của một Object diễn ra khi nào?**
   *Gợi ý:* Khi Object sống sót qua nhiều đợt Minor GC, bộ đếm tuổi (Age) của nó vượt quá ngưỡng (MaxTenuringThreshold, thường là 15), nó sẽ được copy sang Old Generation. Hoặc khi Object quá khổng lồ (Humongous Object), nó sẽ bị đẩy thẳng sang Old Gen.

## 12. Exercises

**In ra cấu trúc chi tiết của Heap:**
1. Viết một đoạn code vô tri: `public class HeapDemo { public static void main(String[] args) { System.out.println("Hello"); } }`
2. Mở Terminal, biên dịch và chạy kèm tham số in chi tiết GC:
   - Java 8: `java -XX:+PrintGCDetails HeapDemo`
   - Java 9+: `java -Xlog:gc* HeapDemo`
3. Cuộn đến cuối Terminal, bạn sẽ thấy bảng báo cáo bộ nhớ chi tiết (Heap Configuration). Hãy tìm và ghi nhận kích thước của các vùng: `def new generation` (Young), `eden space`, `from space` (S0), `to space` (S1), và `tenured generation` (Old). So sánh dung lượng của chúng để thấy rõ tỉ lệ mặc định của JVM.

## 13. References

- [Oracle - HotSpot GC Tuning Guide](https://docs.oracle.com/en/java/javase/17/gctuning/introduction-garbage-collection-tuning.html)
- [Baeldung - Java Memory Management (Heap)](https://www.baeldung.com/java-memory-management)
