# 07 - Bộ thu gom rác (Garbage Collector)

## 1. Purpose

Chào mừng bạn đến với chương cuối cùng của Module 03. Chương này giải mã **Garbage Collector (GC) - Bộ thu gom rác**, người gác đổng thầm lặng của vùng nhớ Heap.
Mục tiêu là hiểu cơ chế tìm và diệt đối tượng rác của GC, nỗi khiếp sợ mang tên "Stop-The-World", và lý do tại sao Java lại tự tin lấy quản lý bộ nhớ tự động làm vũ khí tối thượng so với C/C++. Đây là kiến thức bắt buộc phải có để Tuning (tinh chỉnh hiệu năng) các hệ thống Java phân tán lớn.

## 2. Prerequisite

- Đã hoàn thành chương `04-Runtime-Data-Area` (Hiểu rõ vùng nhớ Heap, Stack, Metaspace).
- Phân biệt được Reference (Biến tham chiếu trên Stack) và Object (Đối tượng trên Heap).

## 3. Overview

Trong ngôn ngữ C/C++, khi bạn mượn bộ nhớ (dùng `malloc` hoặc `new`), bạn PHẢI tự tay trả lại bộ nhớ đó (dùng `free` hoặc `delete`). Nếu bạn quên, bộ nhớ sẽ bị rò rỉ (Memory Leak) cho đến khi sập máy.
Java ra đời với một triết lý khác: **"Lập trình viên chỉ việc dùng, dọn rác cứ để JVM lo"**. 
Garbage Collector là một tập hợp các luồng (Thread) chạy ngầm bên trong Execution Engine. Nhiệm vụ của nó là liên tục lùng sục vùng nhớ Heap, tìm những Đối tượng không còn ai sử dụng (Unreachable Objects) và tiêu hủy chúng để thu hồi lại dung lượng RAM.

## 4. Core Concept

### 4.1. Khả năng chạm tới (Reachability) & GC Roots
Làm sao GC biết một Object là "Rác" (Không còn được dùng)? Nó không đếm số lượng tham chiếu (Reference Counting) vì thuật toán đó dễ bị lỗi tham chiếu vòng (Circular reference). Thay vào đó, Java dùng thuật toán đồ thị.
Mọi thứ bắt đầu từ các **GC Roots (Rễ của đồ thị)**. GC Roots bao gồm:
- Các biến cục bộ (Local variables) đang sống trong Stack.
- Các biến `static` đang sống trong Metaspace.
- Các Thread đang chạy.

GC sẽ đi từ các Rễ này, lần theo các sợi dây tham chiếu (References) để đi vào Heap. Bất kỳ Đối tượng nào CÓ THỂ BỊ CHẠM TỚI (Reachable) từ Rễ thì được coi là **ĐANG SỐNG**. 
Ngược lại, nếu một Đối tượng bị đứt dây mạng, không có con đường nào từ Rễ dẫn đến nó (Unreachable), thì nó lập tức bị coi là **RÁC**.

### 4.2. Thuật toán Mark-and-Sweep (Đánh dấu và Quét)
Quá trình dọn rác cơ bản nhất diễn ra qua 3 bước:
1. **Mark (Đánh dấu):** Trườn theo đồ thị từ GC Roots, bôi màu xanh cho những Object còn sống.
2. **Sweep (Quét):** Duyệt qua toàn bộ Heap, những Object nào không có màu xanh sẽ bị xóa sổ, trả lại vùng trống.
3. **Compact (Dồn mảnh - Tùy chọn):** Sau khi quét, bộ nhớ Heap sẽ bị lủng lỗ rỗ (Phân mảnh - Fragmentation). Bỏ thêm một bước dồn các Object còn sống sát lại cạnh nhau để dễ dàng cấp phát Object to sau này.

## 5. Internal Mechanism

### Giả thuyết Thế hệ (Generational Hypothesis)
Dựa trên thống kê từ hàng ngàn phần mềm, các kỹ sư Oracle phát hiện ra một định luật: **"Hầu hết các Đối tượng sinh ra đều chết yểu rất nhanh"**. (Ví dụ: Các đối tượng được tạo ra trong một vòng lặp hoặc một hàm, hàm chạy xong là chúng thành rác ngay).
Để tối ưu tốc độ quét, GC chia Heap thành 2 thế hệ (Generations):

1. **Young Generation (Thế hệ trẻ):** Nơi chứa các Object vừa mới `new` ra. Vì Object ở đây chết yểu nhiều, GC dọn dẹp khu vực này rất thường xuyên. Quá trình dọn ở đây gọi là **Minor GC** (Diễn ra cực kỳ nhanh).
2. **Old Generation (Thế hệ già):** Những Object nào sống sót (survive) qua nhiều đợt càn quét của Minor GC ở vùng Trẻ, nó sẽ được thăng cấp (Promote) và đẩy sang vùng Già. (Ví dụ: Các bộ Cache hoặc Object dùng chung toàn hệ thống). Khu vực này rất rộng và ít khi dọn dẹp. Khi nào vùng Già bị đầy, hệ thống sẽ kích hoạt **Major GC (hoặc Full GC)**. Quá trình này quét toàn bộ Heap nên cực kỳ chậm.

## 6. Example

Hãy xem cách một đối tượng trở thành rác:

```java
public class GCDemo {
    public static void main(String[] args) {
        // 'u1' là GC Root (Nằm trong Stack)
        // Nó đang giữ sợi dây trỏ tới Đối tượng "John" (Nằm trong Heap)
        User u1 = new User("John"); 
        
        // Cắt đứt sợi dây liên kết
        u1 = null; 
        
        // -> Lúc này, Đối tượng "John" trôi nổi vô định trong Heap. 
        // Không có cách nào từ GC Root (Stack/Metaspace) chạm tới nó.
        // -> "John" chính thức thành RÁC và sẽ bị bốc hơi ở chu kỳ GC tiếp theo.
    }
}
```

## 7. Common Mistakes

- **Lạm dụng lệnh `System.gc()`:**
  Rất nhiều người mới học cố tình gọi `System.gc()` trong code với hy vọng dọn sạch bộ nhớ ngay lập tức. CẦN TRÁNH XA! Lệnh này chỉ là một Lời đề nghị, JVM hoàn toàn có quyền phớt lờ nó. Tệ hại hơn, nếu JVM nghe lời bạn, nó sẽ kích hoạt quá trình **Full GC**, quét lại toàn bộ Heap thay vì chỉ quét vùng Young, làm cả hệ thống bị giật lag nghiêm trọng không cần thiết.
- **Có GC thì Java không bao giờ bị Memory Leak:**
  Lầm tưởng cực kỳ tai hại. Java vẫn bị rò rỉ bộ nhớ! Nếu bạn bỏ hàng ngàn đối tượng vào một biến danh sách toàn cục `public static List<Object> cache = new ArrayList<>();` và QUÊN không xóa chúng. Vì `cache` là biến static (Là một GC Root), tất cả đối tượng trong danh sách đều "Reachable". GC sẽ KHÔNG BAO GIỜ dám xóa chúng. Theo thời gian, Heap đầy và bạn sẽ bị `OutOfMemoryError`.

## 8. Edge Cases

### Nỗi khiếp sợ mang tên: Stop-The-World (STW)
Khi GC thực hiện bước **Mark (Đánh dấu)**, nó phải chắc chắn rằng các luồng (Thread) của ứng dụng không được phép tạo thêm hay thay đổi các mối liên kết của Object trong lúc nó đang duyệt đồ thị.
Vì thế, GC ra lệnh: **"Dừng toàn bộ mọi hoạt động của Ứng dụng lại!"**. Khoảnh khắc này gọi là Stop-The-World (STW). 
Trong lúc STW diễn ra, ứng dụng Java của bạn giống như bị "Đóng băng". Nó không phản hồi API, không click được UI, không ghi được log. Nếu STW kéo dài tới 5 giây (Do Full GC trên một vùng Heap quá lớn), người dùng sẽ thấy "Request timeout" và chửi bới. 
*Tối thiểu hóa thời gian STW (Pause Time) chính là mục tiêu tối thượng của nghề JVM Tuning.*

## 9. Performance Consideration

Qua từng phiên bản Java, các Kỹ sư đã liên tục phát minh ra các Bộ thu gom rác (Garbage Collectors) mới mạnh mẽ hơn để giảm thiểu STW:
- **Serial GC:** Chạy bằng 1 luồng duy nhất. Dành cho máy siêu yếu (Chỉ còn dùng trong Microservices cực nhỏ).
- **Parallel GC:** Dùng nhiều luồng dọn rác cùng lúc để tăng Throughput. (Mặc định ở Java 8).
- **G1 GC (Garbage First):** Mặc định từ Java 9 trở đi. Phù hợp nhất cho Backend Server. Nó chia Heap ra hàng ngàn ô nhỏ (Regions) và có thể dự đoán/kiểm soát được thời gian Stop-The-World (Ví dụ: Bạn cấu hình `-XX:MaxGCPauseMillis=200`, G1 sẽ cố gắng dọn rác sao cho app không bao giờ bị đứng hình quá 200ms).
- **ZGC / Shenandoah (Java 15+):** Đỉnh cao công nghệ hiện tại. Có khả năng dọn rác trên vùng Heap dung lượng hàng ngàn Gigabytes (Terabytes) mà thời gian Stop-The-World không bao giờ vượt quá **1 mili-giây**.

## 10. Best Practices

- **Đừng vội tăng RAM khi bị OutOfMemoryError:**
  Khi Server sập vì thiếu RAM, phản xạ của Junior là sửa `-Xmx` từ 2GB lên 4GB. Thao tác này CHỈ LÀM CHẬM QUÁ TRÌNH CHẾT, vì nếu có Memory Leak, đằng nào cũng đầy. Hơn thế nữa, Heap càng to, lúc Full GC chạy thì thời gian Stop-The-World càng lâu (từ đơ 3 giây thành đơ 10 giây).
  *Giải pháp chuẩn Enterprise:* Kích hoạt cờ `-XX:+HeapDumpOnOutOfMemoryError`. Khi Server sập, nó sẽ in ra một file `.hprof` chứa toàn bộ tình trạng RAM lúc chết. Bạn tải file đó về, dùng công cụ **Eclipse MAT (Memory Analyzer Tool)** để mở ra, nó sẽ chỉ đích danh Dòng code / Class nào đang giữ rác mà không nhả.

## 11. Interview Questions

1. **Garbage Collector xác định rác bằng cơ chế nào?**
   *Gợi ý:* Dựa trên thuật toán Khả năng chạm tới (Reachability) từ các GC Roots (Biến cục bộ Stack, biến Static). Không có đường dẫn tới Root thì là Rác.
2. **Stop-The-World (STW) là gì? Hậu quả của nó?**
   *Gợi ý:* Là khoảnh khắc JVM tạm ngưng mọi Thread của ứng dụng để GC thực hiện dọn dẹp. Gây ra độ trễ (Latency/Pause Time) cho người dùng.
3. **Mục đích của việc chia Heap thành Young Generation và Old Generation là gì?**
   *Gợi ý:* Tối ưu hiệu năng dọn dẹp. Lợi dụng giả thuyết "Hầu hết object chết rất nhanh", GC tập trung dọn vùng Young (Minor GC) liên tục với tốc độ cao mà không cần quét toàn bộ Heap (Full GC) vốn rất tốn thời gian.

## 12. Exercises

**Bật màn hình theo dõi Garbage Collector:**
Hãy tạo một chương trình Java liên tục tạo Object vô nghĩa rồi để nó thành rác.
Chạy file đó qua Terminal với cờ in log của GC:
- Nếu bạn dùng Java 8: `java -Xmx50m -XX:+PrintGCDetails GCDemo`
- Nếu bạn dùng Java 9+: `java -Xmx50m -Xlog:gc* GCDemo`
Bạn sẽ thấy màn hình Terminal liên tục hiển thị thời điểm diễn ra GC, phân loại là Minor GC hay Full GC, đã giải phóng được bao nhiêu MB, và thời gian Stop-The-World tốn bao nhiêu giây!

## 13. References

- [Oracle - Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/17/gctuning/introduction-garbage-collection-tuning.html)
- [Baeldung - JVM Garbage Collectors](https://www.baeldung.com/jvm-garbage-collectors)
