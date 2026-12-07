# Phần 1 - Java Foundation: 09 - Garbage Collection & Memory Management

**Mức độ quan trọng:** ★★★★★ Bắt buộc phải biết
**Lý do:** Garbage Collection (Thu gom rác) là trái tim tạo nên sự nhàn hạ của lập trình viên Java so với C/C++. Nhưng sự nhàn hạ đó có giá đắt. Lỗi phổ biến nhất, đáng sợ nhất ở Production (Memory Leak, CPU Spike 100%, Ứng dụng treo cứng STW) đều bắt nguồn từ việc thiếu hiểu biết về GC. Kỹ năng GC Tuning (Tinh chỉnh) là ranh giới phân biệt giữa một Backend Developer thông thường và một System Architect (Kiến trúc sư hệ thống).

---

## 1. Common Misconceptions (Những hiểu lầm phổ biến)
- **Hiểu lầm 1:** Có Garbage Collection nghĩa là ứng dụng Java KHÔNG BAO GIỜ bị Memory Leak (Rò rỉ bộ nhớ).
  - *Sự thật:* GC chỉ thu hồi các đối tượng KHÔNG CÒN ĐƯỢC CHỈ TỚI (Unreachable). Nếu bạn vô tình lưu đối tượng vào một `static List` và quên xóa nó đi, GC sẽ vĩnh viễn không thu hồi nó vì đối tượng đó vẫn "còn được chỉ tới". Đó chính là Memory Leak kiểu Java (Logical Leak).
- **Hiểu lầm 2:** Lệnh `System.gc()` sẽ dọn rác ngay lập tức.
  - *Sự thật:* Lệnh này chỉ mang tính chất **Gợi ý (Hint)** cho JVM. JVM có quyền phớt lờ lệnh này nếu nó thấy bộ nhớ vẫn còn rộng rãi hoặc đang bận rộn. Thậm chí nhiều Server cấu hình cờ `-XX:+DisableExplicitGC` để vô hiệu hóa hoàn toàn lệnh này nhằm tránh dev dùng sai làm treo hệ thống.
- **Hiểu lầm 3:** Bộ nhớ RAM bị đầy thì GC mới chạy.
  - *Sự thật:* GC chia Heap thành nhiều vùng nhỏ (VD: Eden, Survivor, Old Gen). Bất cứ khi nào vùng Eden đầy (dù tổng Heap vẫn trống rỗng), hệ thống sẽ lập tức chạy **Minor GC**. Do đó GC hoạt động liên tục ở cường độ cao ngay cả khi app đang nhàn rỗi.

## 2. Real Production Problems (Bài toán thực tế)
- **Vấn đề Pause Time (Thời gian chết Stop-The-World):** Một hệ thống API trả về kết quả trong 10ms. Bất ngờ lúc 10h sáng, tất cả request bị treo 3 giây, gây đứt kết nối (Timeout) diện rộng. Nguyên nhân: Thuật toán Parallel GC chạy **Full GC**. Trong quá trình dọn dẹp phân mảnh phân hệ Old Generation, nó phát tín hiệu Stop-The-World (STW), cấm mọi luồng ứng dụng hoạt động, đống băng toàn bộ hệ thống để di chuyển đối tượng trong RAM an toàn.
- **Vấn đề Thrashing (Chết đuối trong GC):** JVM tốn 98% CPU để dọn rác, nhưng chỉ thu hồi được chưa tới 2% RAM. Ứng dụng không sập ngay lập tức nhưng chậm rùa bò (Không phục vụ được HTTP). Cuối cùng JVM quăng ra lỗi huyền thoại: `OutOfMemoryError: GC overhead limit exceeded`.

## 3. Design Decision (Quyết định thiết kế)
- **Tại sao Java lại chọn GC tự động thay vì dùng Hàm `free()`/`delete` thủ công như C++?**
  - **Lý do bảo mật và bảo trì:** Trong C++, nếu gọi `delete` nhầm một con trỏ đang được chỗ khác dùng (Dangling pointer), hệ điều hành sẽ báo lỗi Segmentation Fault và giết chết chương trình ngay lập tức. Nếu quên gọi `delete`, RAM rò rỉ mãi mãi. Java chọn GC để giải phóng Lập trình viên khỏi cơn ác mộng quản lý bộ nhớ, dù phải trả giá bằng Overhead ở Runtime.
- **Tại sao GC lại phải "Stop-The-World" (STW)?**
  - Vì Heap là vùng nhớ Share (Dùng chung). Giả sử GC đang quét và chuẩn bị xóa Object A, nhưng đúng lúc đó Luồng ứng dụng lại gán Object A cho biến B. GC xóa nhầm A -> Lỗi cực kỳ nghiêm trọng. STW giúp GC có một bức tranh tĩnh (Snapshot) để tính toán đường đi của con trỏ chính xác nhất. (Mãi đến thế hệ ZGC ở Java 21, vấn đề này mới được giải quyết triệt để).

## 4. Official References
- **JVMS:** (Không quy định chi tiết thuật toán GC, chỉ quy định sự tồn tại của Heap).
- **Oracle Docs:** "HotSpot Virtual Machine Garbage Collection Tuning Guide" (Bản hướng dẫn chi tiết nhất của Oracle).
- **JEPs:** JEP 333 (ZGC), JEP 189 (Shenandoah), JEP 318 (Epsilon: A No-Op Garbage Collector).

---

## 5. Giải thích chi tiết theo tiêu chí chuyên sâu (Cơ chế hoạt động)

### 5.1. Định nghĩa
Garbage Collection là tiến trình chạy ngầm (Daemon threads) trong JVM, có nhiệm vụ tìm kiếm các đối tượng không còn khả năng truy xuất (Unreachable Objects), giải phóng vùng RAM chúng chiếm dụng và đôi khi thu gom phân mảnh (Compaction) để chống lủng lỗ RAM.

### 5.2. Bài toán thực tế
Giả sử tạo 1 triệu đối tượng `String` trong một vòng lặp để nối chuỗi. Các chuỗi trung gian chỉ dùng đúng 1 lần rồi bỏ. Nếu không có GC, server 64GB RAM của bạn sẽ hết sạch trong vòng 10 giây chạy vòng lặp.

### 5.3. Vì sao Java sinh ra tính năng này
Để loại bỏ nhóm lỗi nguy hiểm nhất của Computer Science: Cấp phát/Giải phóng bộ nhớ (Memory Safety).

### 5.4. Lịch sử hình thành
- Ý tưởng GC có từ ngôn ngữ LISP (1959), Java mượn ý tưởng này và biến nó thành xu hướng công nghiệp. Thuật toán đầu tiên của Java là Mark-and-Sweep thô sơ.

### 5.5. Evolution qua các phiên bản (Các thế hệ GC)
- **Java 1-1.3:** Serial GC (1 Luồng, rất chậm).
- **Java 1.4-8:** Parallel GC (Mặc định ở Java 8 - Đa luồng nhưng vẫn dính STW dài) và CMS GC (Concurrent Mark Sweep - Giảm thời gian chờ nhưng hay bị phân mảnh).
- **Java 9-20:** G1 GC (Garbage-First) trở thành mặc định, cân bằng giữa Throughput và Pause Time (thường dưới 200ms).
- **Java 21:** Generational ZGC. Đỉnh cao công nghệ, Pause time cam kết < 1ms bất chấp Heap từ 8MB đến 16 Terabytes.

### 5.6. Design Rationale (Generational Hypothesis - Giả thuyết Thế Hệ)
Thuật toán GC của HotSpot dựa trên một giả thuyết thống kê (Generational Hypothesis):
1. **"Hầu hết các đối tượng sinh ra đều chết rất yểu"** (Sinh ra dùng 1 lần trong scope rồi vứt đi, VD biến trong vòng lặp).
2. **"Các đối tượng sống lâu thì sẽ sống rất lâu"** (VD: Connection Pool, Spring Beans).
Từ giả thuyết này, JVM chia Heap thành 2 thế hệ: **Young Generation (Tuổi Trẻ)** và **Old Generation (Tuổi Già)** để áp dụng 2 thuật toán dọn dẹp khác nhau.

### 5.7. JLS quy định gì
JLS không bắt buộc phải có GC. Nhưng JLS định nghĩa hàm `finalize()` (Đã deprecated từ Java 9) là cơ hội cuối cùng để đối tượng chạy code trước khi bị GC phá hủy.

### 5.8. JVMS quy định gì
Máy ảo là "Hộp đen", JVMS chỉ cần JVM cung cấp lệnh `new`, không cần biết JVM dọn lệnh `new` như thế nào.

### 5.9. Compiler xử lý thế nào
Compiler chèn các `StackMapTable` vào bytecode, một bản thiết kế giúp GC dễ dàng dò tìm đâu là Con trỏ (Reference) và đâu là Số liệu (Primitive) trên Stack. (Quá trình Precise GC).

### 5.10. Bytecode được sinh ra
Không có lệnh opcode nào tên là "thu gom rác". Bytecode chỉ liên tục tạo rác bằng lệnh `new`, còn GC là một tổ hợp C++ chạy song song bên cạnh cỗ máy Bytecode.

### 5.11. JVM xử lý (Thuật toán Mark-And-Sweep)
- Bước 1: **Mark (Đánh dấu)**. GC duyệt từ tập hợp **GC Roots** (Các biến tĩnh, biến cục bộ trên Stack). Bất kỳ Object nào nằm trên cây đồ thị trỏ ra từ GC Root sẽ bị tô màu đen (Đánh dấu Đang Sống).
- Bước 2: **Sweep (Quét)**. Duyệt toàn bộ Heap, Object nào không có màu sẽ bị xóa sổ.
- Bước 3: **Compact (Dồn)**. Dồn các Object sống sát lại nhau để ghép các khoảng trống RAM lại.

### 5.12. Runtime xử lý (Quy trình Tuổi trẻ)
- Object mới sinh nằm ở vùng **Eden** (Thuộc Young Gen).
- Khi Eden đầy, chạy **Minor GC**. Các đối tượng sống sót bị copy sang vùng **Survivor 0**.
- Vòng lặp tiếp theo, đối tượng sống từ Eden và Survivor 0 bị dồn sang **Survivor 1**. Số tuổi (Age) của object tăng lên 1.
- Khi Age đạt mốc (Tenuring Threshold, mặc định 15), object được "Thăng cấp" (Promoted) lên vùng **Old Gen**.

### 5.13. OpenJDK triển khai ra sao
Có hẳn một thư mục khổng lồ `src/hotspot/share/gc` chứa hàng trăm ngàn dòng C++. Tại đây có các sub-folder `g1`, `z`, `parallel`, thể hiện các bộ sưu tập thuật toán.

### 5.14. HotSpot xử lý thế nào (G1 GC)
G1 (Garbage First) băm nát bộ nhớ Heap thành 2048 Vùng nhỏ (Regions) bằng nhau. Vùng nào nhiều rác nhất (Garbage First) sẽ bị ưu tiên đem ra dọn trước. Giao diện này khắc phục hoàn toàn sự phân mảnh cứng nhắc của Old/Young cổ điển.

### 5.15. Memory thay đổi ra sao
Trạng thái RAM liên tục lặp lại hình "Lưỡi Cưa" (Sawtooth). Bộ nhớ tăng dần lên, đụng nóc (đầy Eden), tụt cái rụp xuống (GC dọn), rồi lại tiếp tục.

### 5.16. GC ảnh hưởng gì
Ảnh hưởng Throughput (Lưu lượng xử lý) và Latency (Độ trễ). Chọn GC sai có thể làm hệ thống chậm đi 50%.

### 5.17. Thread-safe hay không
Thuật toán **Parallel GC** dùng rất nhiều luồng OS để dọn dẹp cực nhanh. Thuật toán **CMS/G1/ZGC** dùng các luồng chạy Concurrent (Song song cùng lúc với luồng Ứng dụng) để hạn chế tối đa việc STW. JVM dùng "Write Barriers" (Cổng chặn ghi chép - Khác với Memory Barrier của JMM) để bắt dính mọi tham chiếu bị thay đổi khi luồng ứng dụng và luồng GC cùng chạy đua với nhau.

### 5.18. Immutable hay Mutable
Biến Immutable cực kỳ được GC yêu thích. Trạng thái không đổi giúp JIT và GC dự đoán dễ dàng, giảm độ phức tạp của đồ thị GC Root.

### 5.19. Hidden Cost
Việc khởi tạo quá nhiều object to (Large Objects - Vượt quá 1/2 kích thước 1 Region của G1) sẽ khiến đối tượng bỏ qua Young Gen, chui thẳng vào Old Gen (Vùng Humongous). Hậu quả: Old Gen đầy rất nhanh, kích hoạt Full GC STW khủng khiếp.

### 5.20. Time Complexity
Thuật toán Copying (Ở vùng Young Gen): O(Alive_Objects). Nếu ứng dụng tạo rác 99%, sống sót 1% thì Copying dọn siêu nhanh, vì nó phớt lờ rác (chỉ copy phần sống đi chỗ khác rồi clear vùng cũ đi).

### 5.21. Space Complexity
Thuật toán Mark-Compact (Ở vùng Old Gen) dùng O(1) space phụ trợ, dồn đối tượng trực tiếp đè lên vùng cũ.

### 5.22. CPU Cache ảnh hưởng
GC khi Copy đối tượng từ vùng này sang vùng khác đã làm thay đổi địa chỉ vật lý. Lệnh CPU phải cập nhật, làm Cache Miss diện rộng toàn hệ thống.

### 5.23. Cache Locality
Bù lại, pha Compaction dồn các object dính chùm vào nhau. Giúp các lần sau vòng lặp for duyệt Array sẽ lấy dữ liệu từ RAM chui vào L1 Cache mượt mà hơn rất nhiều (Tăng Cache Locality).

### 5.24. Branch Prediction
Không liên quan trực tiếp.

### 5.25. Escape Analysis
Nếu đối tượng lọt xuống Stack nhờ Escape Analysis, khi hàm xong, Stack Frame bị pop, Object bị xóa sổ ở cấp độ Assembly. Không có byte nào trên Heap được sinh ra -> Gánh nặng của GC bằng Zero.

### 5.26. JIT Optimization
Giới thiệu **TLAB (Thread Local Allocation Buffer)**: Ở vùng Eden, để tránh 1000 threads tranh giành nhau lấy RAM (Race condition), JIT cấp cho mỗi Thread một vùng RAM nhỏ riêng (TLAB). Thread dùng lệnh `new` chỉ việc cấp phát bên trong TLAB bằng phép tăng con trỏ đơn giản (`pointer bump`), không cần Lock (Zero contention). Rất nhanh!

### 5.27. Intrinsics
Không liên quan.

### 5.28. Vectorization
Không liên quan.

### 5.29. Performance
- Nếu ưu tiên Server Tính Toán Đám Mây (Batch Job / Data Processing) -> Cần Throughput lớn -> Dùng **Parallel GC**.
- Nếu ưu tiên Server Trực Tuyến (Web API / Game Backend) -> Cần Latency thấp (Không STW) -> Dùng **G1 GC** hoặc **ZGC**.

### 5.30. Khi nào nên dùng Epsilon GC?
Epsilon GC (Java 11) là "Trình thu gom rác không làm gì cả". Nó cho phép bạn cấp phát đến khi đầy RAM rồi sập luôn OOM. Phù hợp cực kỳ cho AWS Lambda function chạy trong 10ms. Nó loại bỏ 100% overhead của hệ thống theo dõi GC.

### 5.31. Khi nào không nên dùng (Tự viết Finalizer)
Tuyệt đối không dùng hàm `finalize()`. Khi có hàm này, Object chết sẽ được quăng vào hàng đợi F-Queue. Một luồng Finalizer sẽ từ từ chạy nó. Quá trình này quá chậm, làm Memory Leak ngược (vì GC không được quyền xóa khi hàm chưa chạy xong). Hãy dùng `try-with-resources` hoặc `Cleaner` (Java 9).

### 5.32. Sai lầm thường gặp
Dùng `List` tĩnh (`private static List<byte[]> cache = new ArrayList<>()`) làm bộ đệm tự chế. Theo thời gian, List giữ hàng triệu byte, nhưng vì nó là `static` (Nằm ở Metaspace) nên là GC Root, nó không bao giờ bị dọn rác. OOM sập server!
*Giải pháp: Dùng Ehcache, Caffeine, hoặc `WeakReference`.*

### 5.33. Best Practices
Nếu viết thư viện IO (đọc file, network), hãy đọc dữ liệu vào 1 mảng `byte[]` tái sử dụng, tránh việc mỗi lần đọc lại `new byte[1024]`. (Kỹ thuật Object Pool, áp dụng đúng chỗ mới xài, đừng lạm dụng pool cho String/nhỏ).

### 5.34. Anti-patterns
"GC Tuning by StackOverflow". Thấy lỗi OOM, tự động search Google và dán một đống cờ cấu hình GC kỳ quái `-XX:NewRatio=2 -XX:SurvivorRatio=8` vào dự án mà không hiểu gì. Cấu hình mặc định của JVM ngày nay (Ergonomics) đủ thông minh để thích ứng với 95% bài toán. Đừng sửa nó nếu bạn không rành.

### 5.35. Enterprise Usage
Các công ty chứng khoán (HFT) thường dùng ZGC (Java 21). Nhờ cơ chế Color Pointers (Nhuộm màu 4 bit trống trong con trỏ 64-bit) và Load Barriers. ZGC có thể dời chỗ đối tượng (Evacuation) ngay khi ứng dụng đang chạy. Nếu ứng dụng đọc trúng địa chỉ cũ, Load Barrier sẽ "Lừa" ứng dụng đọc sang địa chỉ mới bằng 1 lệnh Assembly cực lẹ. Đảm bảo STW siêu bé (Dưới 1 mili-giây).

---

## 6. Phân tích Code & Quá Trình "Sinh Tồn" Của Object

```java
public class GCWorkflow {
    
    // Static Variable -> Là GC Root
    private static Object globalCache = new Object();

    public static void main(String[] args) {
        
        // 'localCache' trên Stack -> Là GC Root thứ hai
        Object localCache = new Object();
        
        for (int i = 0; i < 1_000_000; i++) {
            // 'temp' trên Stack, trỏ tới đối tượng trên Heap (Vùng Eden)
            Object temp = new Object();
            
            // Cuối mỗi vòng lặp, biến 'temp' bị huỷ ở cấp độ Stack.
            // Đối tượng thực tế (new Object) trên Heap bị mất con trỏ.
            // => Nó trở thành "Rác" (Unreachable).
        }
        
        // Khi Minor GC chạy, 1_000_000 đối tượng rác bị dọn sạch.
        // Chỉ có globalCache và localCache sống sót qua Minor GC 
        // -> Chui vào vùng Survivor.
    }
}
```

**Phân tích Memory Leak tiềm ẩn:**
Giả sử ta thêm dòng `((List)globalCache).add(temp);` vào vòng lặp. Cây đồ thị lúc này có con trỏ nối từ Root (globalCache) xuống hàng triệu object `temp`. Cả triệu object này sẽ bám chặt vào Heap, vượt qua 15 lần Minor GC, thăng cấp lên Old Gen, làm đầy Old Gen, kích hoạt Full GC làm STW 5 giây (Treos server), và cuối cùng văng **OutOfMemoryError: Java heap space**.

---

## 7. Phần Internal
- **OpenJDK Source:** Khái niệm TLAB được định nghĩa C++ tại `src/hotspot/share/gc/shared/threadLocalAllocBuffer.cpp`. Thao tác xin RAM cực kỳ giản dị: `if (top + size <= end) return top;`. Cấp phát nhanh hơn cả hàm `malloc` thần thánh của C.

---

## 8. Sơ đồ ASCII Architecture (Bộ nhớ Heap Truyền Thống vs G1 GC)

**Kiến trúc Cổ Điển (Parallel / CMS)** - Phân mảnh cứng:
```text
  [ Young Generation ]            [ Old Generation (Tenured) ]
  +------+-------+-------+      +--------------------------------+
  | Eden | Sur 0 | Sur 1 |      | Các Object sống trên 15 tuổi   |
  | (Mới)|       |       |      | hoặc Object kích thước siêu to |
  +------+-------+-------+      +--------------------------------+
  (Minor GC - Nhanh)             (Full GC - STW Chậm Rì)
```

**Kiến trúc G1 GC (Mặc định từ Java 9)** - Bàn cờ chia ô (Regions):
```text
  +----+----+----+----+----+----+----+----+
  | E  | E  | O  | O  | S  | E  | O  | H  | (E=Eden, S=Survivor, 
  +----+----+----+----+----+----+----+----+  O=Old, H=Humongous)
  | S  | O  | E  | E  | O  | O  | H  | E  |
  +----+----+----+----+----+----+----+----+
  | E  | S  | E  | O  | E  | O  | E  | E  |
  +----+----+----+----+----+----+----+----+
```
Nhờ chia bàn cờ, G1 không cần dọn toàn bộ Old Gen 1 lần. Nó canh đồng hồ (Ví dụ bạn set cờ `-XX:MaxGCPauseMillis=200`), trong 200ms đó, nó gom được bao nhiêu ô O (nhiều rác nhất) thì gom, không cố quá thành quá cố. Giúp dự đoán Pause Time cực chuẩn xác.

---

## 9. Phân tích Các Loại Reference (Rất quan trọng khi tối ưu RAM)
Java Cung Cấp 4 cấp độ Reference (Sức mạnh con trỏ):
1. **Strong Reference (Mặc định):** `Object a = new Object();` GC không bao giờ dám xóa dù có sập RAM.
2. **Soft Reference:** `SoftReference<Object> sr = new ...` GC chỉ xóa nó khi JVM chuẩn bị văng OOM. Cực kỳ lý tưởng để viết In-memory Cache (VD: Bộ đệm ảnh đại diện).
3. **Weak Reference:** GC sẽ lập tức vứt bỏ nó vào lần quét tiếp theo bất kể RAM có rảnh hay không. Dùng trong `WeakHashMap` (Chống leak dữ liệu Session).
4. **Phantom Reference:** Rất dị, chỉ dùng để lắng nghe (Track) sự kiện khi Object bị đưa vào máy chém GC nhằm thay thế cho hàm `finalize()`.

---

## 10. JVM Internals (Phân loại Thu gom - Stop The World)
- **Minor GC / Young GC:** Thu gom vùng Eden. STW có xảy ra nhưng chỉ kéo dài 1-5ms vì thuật toán Copy rất lẹ, người dùng không nhận ra.
- **Major GC:** Chỉ thu gom Old Gen (Thường là CMS mới có phase này độc lập).
- **Full GC:** Cơn ác mộng. Thu gom toàn bộ Heap + Metaspace. Xảy ra khi Old Gen hết chỗ, hoặc System.gc() bị gọi, hoặc Metaspace đầy. App của bạn có thể bị treo (STW) từ vài giây đến... 5 phút (nếu Heap 64GB).

---

## 11. Edge Cases (Hội chứng Fragmentation - Phân mảnh)
CMS (Concurrent Mark Sweep) ra đời ở Java 1.4 để giảm STW bằng cách dọn rác mà không thèm STW. 
Nhưng vì luồng CMS dọn đồng thời cùng luồng app đang chạy (không có STW snapshot), nó KHÔNG THỂ "Dồn (Compact)" các ô nhớ lại sát nhau (vì sợ sai địa chỉ biến). Hệ quả: Old Gen xuất hiện hàng triệu khoảng hở RAM vụn vặt (Fragmentation). Khi có 1 Object to cần cấp phát, RAM dư 10GB nhưng không có mảng nào liền mạch đủ to -> CMS sụp đổ -> Bật Full GC STW (Concurrent Mode Failure). Do đó CMS đã bị xóa vĩnh viễn ở Java 14.

---

## 12. Interview Questions

### Junior
- **Câu hỏi:** Cờ `-Xms` và `-Xmx` khác nhau như thế nào?
- **Mục tiêu:** Hiểu cấu hình Heap cơ bản.
- **Đáp án:** `-Xms` là kích thước Heap Khởi điểm cấp phát lúc mới bật app. `-Xmx` là kích thước Tối đa (Max) cho phép. Thực tế, chuẩn mực DevOps là luôn set `Xms` bằng `Xmx` để JVM khỏi tốn công nở/thu Heap lúc runtime (Tránh Overhead ngớ ngẩn).

### Middle
- **Câu hỏi:** Kể tên các loại "Rễ" (GC Root) trong Java?
- **Mục tiêu:** Hiểu nguyên lý dò đồ thị Mark and Sweep.
- **Đáp án:** 
  1. Biến địa phương (Local Variables) đang nằm trên Stack Frame.
  2. Các Object được trỏ từ các biến `static` (Nằm ở Metaspace).
  3. Các JNI References (Biến C++ đang giữ luồng Java).
  4. Các thread sống.

### Senior
- **Câu hỏi:** Giải thích khái niệm Card Table và TLAB trong HotSpot JVM. Chúng giải quyết bài toán hiệu năng nào?
- **Mục tiêu:** Hiểu sâu thuật toán tối ưu cấp phát & quét dọn.
- **Đáp án:** 
  - **TLAB (Thread-Local Allocation Buffer):** Cấp cho mỗi Thread 1 vùng RAM nhỏ trong Eden. Tránh nghẽn cổ chai (Lock contention) khi 1000 Thread cùng gõ lệnh `new` cấp RAM. (Phép toán Bump-the-pointer).
  - **Card Table:** Khi Minor GC chạy, nó chỉ quét Young Gen. Nhưng nếu có 1 Object ở Old Gen chứa con trỏ trỏ ngược xuống Object Young Gen thì sao? Nếu quét toàn bộ Old Gen để dò thì quá chậm. Card Table ra đời (Dạng Bitmap 512 bytes 1 ô), đánh dấu ô nào bên Old vừa được ghi đè con trỏ, Minor GC chỉ cần ngó vào các Card bẩn (Dirty Card) để tìm liên kết ngược. Giúp Minor GC chạy siêu tốc.

### Architect
- **Câu hỏi:** Hệ thống Core Banking của chúng ta có RAM Server 256GB. Tuy nhiên Kỹ thuật trưởng lại yêu cầu chia nhỏ ra làm 16 container nhỏ (mỗi con 16GB Heap) thay vì chạy 1 JVM bự ôm trọn 256GB. Theo bạn, rủi ro về mặt Garbage Collection nếu chạy 1 JVM 256GB bằng (Parallel/G1 GC) là gì? Hiện tại công nghệ JVM nào có thể vượt qua rủi ro đó?
- **Đáp án:** 
  - **Rủi ro:** Khi Heap 256GB bị phân mảnh hoặc đẩy sang Full GC (Bất khả kháng), G1 hay Parallel GC sẽ phát STW để dọn dẹp. Thời gian STW tỉ lệ thuận với kích thước Heap. Một Full GC trên Heap 256GB có thể giam lỏng (treo máy) hệ thống trong 2-3 PHÚT. Toàn bộ giao dịch ngân hàng sẽ Timeout, database chối bỏ kết nối. Chia làm 16 con nhỏ 16GB (Microservices) giúp nếu con này dính STW (chừng vài giây) thì Load Balancer điều hướng sang con kia, đảm bảo tính High Availability (HA).
  - **Công nghệ mới:** Nếu dùng Java 21+ với bộ thu ZGC hoặc Shenandoah, chúng ta HÒAN TOÀN CÓ THỂ chạy 1 JVM 256GB. ZGC được thiết kế chạy Concurrent Phase kể cả lúc dời Object (Relocation), duy trì STW dưới 1ms cho Heap lên đến 16TB. Lúc đó 1 siêu Server thay 16 con giúp tiết kiệm kiến trúc điều phối mạng khổng lồ.

---

## 13. Exercises (Bài tập)

**Cơ bản:**
1. Hãy tìm hiểu và kích hoạt tham số bật Log GC của Java 11/17 (Ví dụ: `-Xlog:gc*=info`).
2. Viết vòng lặp cấp phát bộ nhớ. Đọc file log sinh ra, tìm và giải nghĩa các từ khóa `Pause Young (Normal)`, `Pause Full`.

**Trung bình:**
1. Viết mã tạo Memory Leak bằng `static Map`.
2. Chạy ứng dụng bằng lệnh `java -Xmx32m`. Ứng dụng văng OOM.
3. Chạy lại nhưng thêm cờ `-XX:+HeapDumpOnOutOfMemoryError`. 
4. Lấy file `.hprof` được sinh ra sau cú sập, tải phần mềm "Eclipse MAT" (Memory Analyzer Tool) mở file dump đó ra. Dùng tính năng `Leak Suspects` để thấy chính xác 100% dòng code tạo ra cái `static Map` tai hại kia. Trải nghiệm thực tế khắc nghiệt của kỹ sư Backend.

**Nâng cao:**
1. Nghiên cứu `java.lang.ref.WeakReference`. Viết một Cache đơn giản (`Map<String, WeakReference<BigData>>`). Đẩy RAM cho phình to, rồi gọi `System.gc()`. Quan sát xem giá trị bên trong `WeakReference` có tự động biến thành `null` hay không.

---

## 14. Challenge Project
**Dự án:** Trình giả lập Mark-and-Sweep (GC Simulator).
- Tự viết bằng Java một cấu trúc dữ liệu `class ObjectNode { List<ObjectNode> children; boolean marked; }`.
- Tạo một biến mảng `ObjectNode[] HEAP = new ObjectNode[100];`
- Tạo một danh sách `List<ObjectNode> GC_ROOTS;`
- Viết hàm `allocate()` tạo node bỏ vào HEAP. Viết hàm tạo liên kết (add child).
- Cốt lõi: Viết hàm `runGC()`. Khởi chạy thuật toán DFS/BFS từ `GC_ROOTS` để lội tìm mọi Node và đổi `marked = true`. Sau đó dùng vòng lặp quét qua `HEAP`, Node nào `marked == false` thì in ra "Đã dọn rác Node X", đặt lại mảng ô đó thành null. Xóa cờ mark về false cho vòng lặp sau.
*(Hiểu thuật toán này, não bộ của bạn đã đồng bộ với bộ não của hệ thống JVM).*

---

## 15. FAQ
- **Có cách nào tắt hoàn toàn GC không?**
  - Có. Java 11 cung cấp **Epsilon GC** (`-XX:+UseEpsilonGC`). Cỗ máy này chỉ cấp RAM mà không bao giờ dọn dẹp. Dùng cho việc test vi kiến trúc (Microbenchmarking) khi bạn muốn loại bỏ nhiễu do GC dọn nền, hoặc các Serverless script vòng đời siêu ngắn (5ms) tự sập tự chết, tiết kiệm CPU tối đa.
- **Tại sao tôi dùng G1 GC, set Max Pause Time là 10ms, mà lâu lâu log vẫn báo STW mất 2 giây?**
  - Cờ `-XX:MaxGCPauseMillis` chỉ là **MỤC TIÊU (Soft Target)**. Nó không phải hợp đồng pháp lý. Nếu rác sinh ra (Allocation Rate) tốc độ nhanh gấp 10 lần tốc độ thu gom, G1 sẽ vỡ kế hoạch, từ chối mục tiêu mềm và quất luôn STW dài hạn (Evacuation Failure) để giải quyết cục nợ. Đó là lý do bạn cần Tuning cẩn thận, không phải set bừa là được.

---

## 16. Bảng so sánh 4 Đời Thuật Toán GC Đỉnh Cao

| Tiêu chí | Parallel GC (Java 8 mặc định)| CMS (Bị Xóa) | G1 GC (Java 9+ mặc định)| ZGC (Tương lai - Java 21) |
| :--- | :--- | :--- | :--- | :--- |
| **Mục tiêu chính** | Throughput (Ăn trọn CPU xử lý)| Low Latency | Cân bằng (Throughput + Latency)| Siêu Low Latency (<1ms) |
| **Kiến trúc Heap** | 3 vùng cố định (Eden,Surv,Old) | 3 vùng cố định | Băm thành hàng ngàn Regions | Băm thành ZPages cực linh động|
| **Cơ chế thu gom**| STW toàn bộ | Concurrent (Dính rác vụn) | Concurrent + Dồn STW ngắn | Concurrent toàn bộ (Dồn 1ms) |
| **Thích hợp cho** | Hadoop, Batch Processing, Spark | Bỏ sọt rác | Web API, Microservices tiêu chuẩn| Trading, HFT, Cache Server RAM khổng lồ |

---

## 17. Sơ đồ ASCII Architecture (Quá trình sống sót của đối tượng - Survivor Space)

```text
       (New Object)
            |
            v
 +-----------------------+       [ Minor GC Kích Hoạt ]
 |     VÙNG EDEN (Mới)   | ----> (Sống sót? Đưa vào S0. Tuổi = 1)
 | o o x x o x x (Đầy)   |               |
 +-----------------------+               v
                                +-------------------+
 +-----------------------+      | VÙNG SURVIVOR 0   |
 |     VÙNG OLD GEN      |      | o o (Đang dùng)   |
 | (Kho báu sống lâu)    |      +-------------------+
 | o o o                 |               |
 +-----------------------+               v
            ^                   (Lần Minor GC tiếp theo)
            |                   (Sống sót? Dồn Eden & S0 vào S1)
            |                            |
    [ Nếu Tuổi > 15 ]                    v
 (Hoặc kích thước to)           +-------------------+
                                | VÙNG SURVIVOR 1   |
                                | o o o (Tuổi = 2)  |
                                +-------------------+
```
*Tại sao phải có tận 2 vùng Survivor?*
Để dọn dẹp phân mảnh. Vùng S0 đầy lỗ hổng (do có rác). Minor GC copy các chấm `o` (sống sót) ở S0 nén cục bộ sang S1. Sau đó "Xóa trắng" toàn bộ S0 siêu nhanh. Vai trò của S0 và S1 cứ thế đảo vòng sau mỗi lần GC. Cơ chế Ping-Pong này giải quyết phân mảnh cực đỉnh ở tốc độ cao.

---

## 18. Liên kết kiến thức

### Kiến thức tiên quyết
- `07-JVM-Architecture.md`: Kiến trúc tổng (Heap phân biệt với Metaspace).
- Cấu trúc bộ nhớ Máy tính: RAM, Phân trang (Paging).

### Kiến thức đã sử dụng
- Object Graph (Cây đồ thị), Allocation, Memory Leak, STW, JIT (TLAB).

### Kiến thức sẽ học tiếp
- `10-Development-Environment.md`: Dùng IDE để cấu hình cờ `-Xmx`.
- Nhóm `Collections Framework` (Chương 50+): Rất nhiều bài toán GC bùng nổ khi dùng `HashMap` khổng lồ không đúng cách (Rò rỉ reference).

### Liên hệ với Java Enterprise / Spring Boot
Khi một HTTP Request gửi đến Spring Boot MVC, Spring sẽ nặn ra hàng chục Object liên đới: `HttpServletRequest`, chuỗi JSON con, các Object DAO/DTO tạm thời. Mọi thứ này tồn tại trong khoảng 10-20ms xử lý Request rồi biến thành rác. Đây là minh chứng hùng hồn nhất cho nguyên lý `Generational Hypothesis` (Rác chết yểu), Minor GC sẽ càn quét sạch sẽ chúng sau mỗi chu kỳ mà không ảnh hưởng một giọt RAM nào xuống hệ thống Old Gen.

### Liên hệ với Kafka / Caching (Redis in Java)
Khi hệ thống đòi hỏi một lượng RAM dùng lâu dài (Ví dụ: 10GB RAM để Cache User session bằng `HashMap` tĩnh), đống RAM đó lập tức chui vào Old Gen. Mỗi lần Old Gen đầy, CMS/G1 sẽ quét cả cái `HashMap` 10GB này (hàng triệu entry = hàng chục triệu con trỏ pointer), làm hệ thống lag chập chờn liên tục.
Kỹ thuật sửa: Đưa Cache ra ngoài luồng (Off-heap) bằng thư viện Chronicle Map, hoặc băm nhỏ đối tượng, hoặc cài Redis rời thay vì dùng Java Heap làm Cache!

---

## 19. Evolution
Garbage Collection chính là lý do khiến 90% ngân hàng, viễn thông trung thành với Java chứ không phải C/C++. Sự tiến hoá của GC là minh chứng cho trí tuệ tập thể tinh túy nhất của giới Computer Science. Việc ra mắt ZGC (bởi Oracle) và Shenandoah GC (bởi RedHat) là cái tát vào mặt các lời chế giễu "Java chạy giật cục", đưa Java quay trở lại mảng System Programming (Lập trình hệ thống) vốn chỉ có Rust và C++ làm chủ.

## 20. Source Code Walkthrough
Nếu bạn đam mê thuật toán, hãy đọc file OpenJDK C++: `src/hotspot/share/gc/z/zPage.cpp`. ZGC sử dụng một thuật toán mang tính cách mạng là **Colored Pointers**. ZGC sử dụng 4 bit trong con trỏ 64-bit của CPU để cất thông tin trạng thái của GC (Đang đánh dấu, đang dời chỗ) trực tiếp ngay trên chính địa chỉ bộ nhớ! Vì CPU 64-bit thực tế chỉ dùng 42 bit đến 44 bit cho địa chỉ vật lý, ZGC chọc thẳng vào phần bit dư thừa này. Mã nguồn C++ này phải viết những thủ thuật che dấu bit (Bitmasking) siêu việt để lừa hệ điều hành truy cập đúng địa chỉ RAM dù có chèn thêm cờ màu.

## 21. Hands-on Lab
- **Lab Profile Memory (In-Depth):**
  1. Tải công cụ **JMC (Java Mission Control)**, kèm theo **JFR (Java Flight Recorder)**.
  2. Bật ứng dụng Spring Boot bất kỳ thêm cờ `-XX:StartFlightRecording=duration=60s,filename=myrecording.jfr`.
  3. Lệnh này không làm chậm máy như Profiler truyền thống (Overhead < 1%).
  4. Mở file `.jfr` sinh ra bằng JMC. Tại mục Memory -> Garbage Collection, bạn sẽ thấy đồ thị "Lưỡi Cưa" (Sawtooth) của biểu đồ dọn rác Eden siêu đẹp mắt. Thậm chí nó chỉ cho bạn class nào sinh ra tỷ lệ rác (Allocation Rate) khủng nhất mỗi giây để bạn sửa code. Kỹ sư 1000$ khác biệt 500$ ở khả năng dùng JFR.

## 22. Enterprise Case Study
**Sự Kiện "Black Friday" sập server giỏ hàng:** Một trang TMĐT chạy Java trên K8s bị treo máy lúc 0h00 đêm Black Friday.
Lịch sử log ghi nhận: Hệ thống đẩy 5000 request/giây tạo Giỏ hàng (Cart). Biến Cart là Object bự (nhiều ArrayList con). Vì request kẹt Database 2 giây, Object Cart sống quá lâu trong vùng Eden (Không chết yểu). Minor GC quét thấy nó vẫn sống, bưng nó qua Survivor. Survivor quá nhỏ, nổ bục! JVM phải nâng cấp sớm toàn bộ Cart lên Old Gen (Premature Promotion). Chỉ trong 10 giây, Old Gen 4GB bị tống đầy rác. G1 kích hoạt Full GC, cấm mọi luồng HTTP. Toàn bộ Pod K8s đứt Timeout Health Check (Liveness Probe). K8s tức giận bắn chết sạch Container vì tưởng app treo. Hệ thống đi đứt toàn bộ.
**Bài học:** Giải quyết rác không phải bằng đổi thuật toán, mà bằng Code. Kiến trúc sư thêm Redis để giảm tải Database, thời gian request từ 2 giây giảm còn 20ms, Cart chết lại nhanh, rác tự tiêu ở Eden, Server thoát chết. Đôi khi Memory Tuning phải đến từ Database Tuning!

## 23. Knowledge Graph
*(Cây kỹ năng)*
`JVM Architecture (Heap)`
  --> **`09-Garbage Collection`**
     --> `Generational Hypothesis (Young/Old)`
     --> `Mark-and-Sweep / Stop-the-world`
     --> `G1 / ZGC Algorithms`
     --> `Memory Leak Diagnostics (MAT)`

===== HẾT FILE 09 =====
