```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 137-Channel
  - 138-Buffer
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Trọng tâm kiến trúc Kafka, Page Cache, giới hạn 2GB và FFM MemorySegment)
Production Importance: High (Nền tảng của Kafka, Lucene/Elasticsearch, Chronicle Queue và DB Engines)
Java Version:
  - Java 1.4+ (MappedByteBuffer)
  - Java 22 / 25 LTS (FileChannel.map trả về MemorySegment với Arena - JEP 454)
```

# 141 - Ánh xạ tệp vào bộ nhớ (`Memory-Mapped File` & `MemorySegment`)

## 1. Mục tiêu học tập (Learning Objective)

Làm thế nào các hệ thống xử lý dữ liệu lớn như Apache Kafka hay Lucene/Elasticsearch đạt tốc độ đọc/ghi hàng trăm nghìn đến hàng triệu bản ghi mỗi giây trên đĩa cứng? Một trong những kỹ thuật cốt lõi đứng sau hiệu năng đó là **Memory-Mapped File (MMap)**.

Thay vì thực hiện liên tiếp hàng nghìn lời gọi hệ thống `read()`/`write()` để sao chép dữ liệu giữa **OS Page Cache** và **JVM Heap**, MMap ánh xạ trực tiếp một vùng của tệp trên đĩa vào không gian địa chỉ ảo (virtual address space) của tiến trình, cho phép đọc/ghi như truy cập thẳng bộ nhớ RAM.

Sau bài học này, bạn sẽ nắm vững:
- Cơ chế ánh xạ phân trang ảo (`mmap` / OS Page Cache) và 3 chế độ `MapMode`.
- Cách dùng `MappedByteBuffer` truyền thống, `force()`, và **hai hạn chế lớn** của nó (giới hạn 2 GB và giải phóng trễ theo GC).
- **Giải pháp hiện đại từ Java 22 / Java 25 LTS (JEP 454):** `FileChannel.map(..., Arena)` trả về **`MemorySegment`** cho phép ánh xạ tệp `> 2 GB` và **unmap tức thì có kiểm soát**.

---

## 2. Cơ chế ánh xạ bộ nhớ ảo (Virtual Memory Mapping)

Khi đọc/ghi tệp thông thường (`read`/`write` syscall), hệ điều hành sao chép dữ liệu từ đĩa vào **OS Page Cache**, rồi sao chép thêm một lần nữa từ Page Cache lên vùng nhớ **JVM Heap** (user-space).

Với **Memory-Mapped File**:
1. Tiến trình chỉ gọi một lần lời gọi hệ thống `mmap` để gắn phạm vi tệp `[offset, offset + size)` vào bảng phân trang ảo của tiến trình.
2. Khi mã Java truy cập lần đầu vào một địa chỉ chưa có trên RAM vật lý, CPU phát sinh **page fault**, nhân OS âm thầm nạp đúng trang (thường 4 KB) từ đĩa vào **OS Page Cache** — **không cần sao chép lên JVM Heap**.
3. Mọi lần đọc/ghi kế tiếp trên vùng đã nạp vào Page Cache diễn ra trực tiếp với tốc độ truy cập bộ nhớ, và OS chịu trách nhiệm đồng bộ các trang bẩn (dirty pages) xuống đĩa theo nền (hoặc ngay lập tức khi gọi `force()`).

---

## 3. Sử dụng `MappedByteBuffer` truyền thống (Java 1.4+)

```java
import java.io.IOException;
import java.nio.MappedByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

try (FileChannel channel = FileChannel.open(
        Path.of("database.dat"),
        StandardOpenOption.READ,
        StandardOpenOption.WRITE)) {

    long fileSize = channel.size(); // LƯU Ý: MappedByteBuffer chỉ nhận tối đa Integer.MAX_VALUE (~2 GB)
    MappedByteBuffer mapped = channel.map(FileChannel.MapMode.READ_WRITE, 0, fileSize);

    // Đọc và ghi trực tiếp trên vùng nhớ ánh xạ
    byte oldValue = mapped.get(500);
    mapped.put(500, (byte) 'Z');

    // Ép hệ điều hành xả các thay đổi xuống thiết bị lưu trữ vật lý ngay (fsync)
    mapped.force();
}
```

### Ba chế độ ánh xạ (`FileChannel.MapMode`)

- **`READ_ONLY`:** Chỉ cho phép đọc; mọi thao tác ghi sẽ ném `ReadOnlyBufferException`.
- **`READ_WRITE`:** Đọc và ghi; thay đổi trên bộ nhớ ánh xạ sẽ được OS phản chiếu xuống tệp thực tế (và có thể nhìn thấy bởi các tiến trình khác cùng map tệp đó).
- **`PRIVATE` (Copy-on-Write):** Khi có thao tác ghi vào một trang, OS tự tạo bản sao riêng (private copy) của trang đó trong RAM; **không ghi ngược xuống tệp gốc** và không chia sẻ sang tiến trình khác.

---

## 4. Hai hạn chế cố hữu của `MappedByteBuffer` và cách khắc phục

Mặc dù rất nhanh, `MappedByteBuffer` truyền thống tồn tại hai điểm đau nổi tiếng trong vận hành thực tế:

1. **Giới hạn kích thước 2 GB (`Integer.MAX_VALUE`):** Chỉ mục của `ByteBuffer` dùng kiểu `int` 32-bit có dấu, nên mỗi lần gọi `channel.map(...)` chỉ ánh xạ được tối đa khoảng 2 GB (`2^31 - 1` byte). Với tệp 10 GB, bạn buộc phải tự chia nhỏ thành nhiều lát `MappedByteBuffer` và quản lý danh sách cửa sổ trượt.
2. **Không có phương thức `unmap()` công khai (vấn đề GC & khóa tệp trên Windows):** Đóng `FileChannel` **không** giải phóng vùng ánh xạ `MappedByteBuffer`! Vùng ánh xạ chỉ được `unmap` khi đối tượng `MappedByteBuffer` bị Garbage Collector thu hồi thông qua cơ chế dọn dẹp nội bộ (`Cleaner`). Hệ quả là bộ nhớ ảo có thể bị giữ lâu dài, và trên Windows, tệp vẫn bị OS khóa cứng không thể xóa/ghi đè cho tới khi GC chạy xong. *(Trước Java 16, nhiều thư viện dùng reflection gọi hàm nội bộ `Unsafe.invokeCleaner`, nhưng kể từ Java 16–25 với strong encapsulation JEP 403/471, hướng tiếp cận reflection nội bộ bị chặn và không còn được khuyến nghị.)*

---

## 5. Giải pháp hiện đại: `MemorySegment` & `Arena` (Java 22 / Java 25 LTS — JEP 454)

Từ **Java 22 trở đi (và ổn định trong Java 25 LTS)**, **Foreign Function & Memory (FFM) API** giải quyết triệt để cả hai hạn chế trên ngay qua phương thức mở rộng của chính `FileChannel`:

```java
import java.io.IOException;
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.ValueLayout;
import java.nio.channels.FileChannel;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class ModernMMapExample {
    public static void main(String[] args) throws IOException {
        Path path = Path.of("large-storage.bin");

        // Arena xác định vòng đời giải phóng bộ nhớ ánh xạ một cách CHỦ ĐỘNG (deterministic)!
        try (FileChannel channel = FileChannel.open(path,
                StandardOpenOption.READ, StandardOpenOption.WRITE);
             Arena arena = Arena.ofConfined()) {

            long size = channel.size(); // Hỗ trợ kích thước 64-bit VƯỢT QUÁ 2 GB!
            MemorySegment mapped = channel.map(FileChannel.MapMode.READ_WRITE, 0L, size, arena);

            // Ghi giá trị long theo byte order chuẩn ở vị trí 64-bit
            mapped.set(ValueLayout.JAVA_LONG_UNALIGNED, 512L, 999_999L);

            // Ép xả thay đổi xuống đĩa khi cần bảo đảm độ bền (durability)
            mapped.force();
        }
        // Ngay khi thoát khỏi khối try-with-resources:
        // arena.close() tự động UNMAP ngay lập tức! Tệp không còn bị giữ khóa trên OS!
    }
}
```

| Tiêu chí | `MappedByteBuffer` (Java 1.4+) | `MemorySegment` qua `Arena` (JEP 454 — Java 22+/25 LTS) |
| :--- | :--- | :--- |
| **Kích thước tối đa mỗi lần `map`** | ~2 GB (`int` 32-bit) | Lý thuyết 64-bit (`long`), ánh xạ thẳng tệp hàng chục GB |
| **Giải phóng (Unmap)** | Không xác định thời điểm (phụ thuộc GC / `Cleaner`) | **Xác định tức thì** khi `arena.close()` kết thúc (`try-with-resources`) |
| **Độ an toàn đa luồng** | Không đồng bộ vị trí con trỏ dùng chung | Hỗ trợ rõ `Arena.ofConfined()` (1 thread) vs `Arena.ofShared()` (đa thread an toàn) |
| **Truy cập từ `ByteBuffer` cũ** | Bản thân là `ByteBuffer` | Chuyển nhanh qua `segment.asByteBuffer()` (nếu lát `< 2 GB`) |

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Vì sao Apache Kafka hay các hệ thống lưu trữ hiệu năng cao tận dụng Memory-Mapped File / OS Page Cache thay vì tự quản lý một Cache khổng lồ trên JVM Heap?
- **Mục đích của câu hỏi:** Đánh giá kiến thức kiến trúc hệ thống (OS Page Cache, GC overhead, và Zero-Copy).
- **Giải thích / Trả lời:** Có 3 lợi ích lớn:
  1. **Tránh áp lực Garbage Collector:** Lưu hàng chục GB cache trên JVM Heap khiến GC phải quét đồ thị đối tượng khổng lồ, dễ gây pause dài hoặc chi phí CPU GC cao; đặt trong Page Cache / off-heap qua MMap giữ cho Heap nhỏ gọn.
  2. **Giảm sao chép dữ liệu & syscall:** Đọc/ghi trực tiếp qua trang ánh xạ OS loại bỏ bước copy thừa giữa kernel buffer và user-space buffer.
  3. **Cache vẫn sống sót sau khi khởi động lại tiến trình JVM:** Nếu tiến trình JVM khởi động lại mà OS chưa reboot, dữ liệu vẫn còn nóng trong **OS Page Cache**, giúp dịch vụ khôi phục tốc độ đọc ngay lập tức!
- **Sai lầm hay gặp (Điểm trừ):** Tưởng MMap lưu dữ liệu "bên trong RAM ảo của JVM" nên lúc khởi động lại JVM thì cache mất sạch (nhầm lẫn giữa JVM Heap và OS Page Cache!).
- **Điểm cộng:** Biết kết hợp thêm vai trò của `FileChannel.transferTo()` (`sendfile`) khi gửi dữ liệu đã nằm sẵn trong Page Cache ra `SocketChannel` mạng.

### Câu hỏi 2: Khi ghi vào `MappedByteBuffer` (chế độ `READ_WRITE`), dữ liệu có ngay lập tức nằm an toàn trên ổ đĩa cứng vật lý không? `force()` dùng để làm gì?
- **Mục đích của câu hỏi:** Kiểm tra nhận thức về **durability (tính bền vững)** khi mất điện đột ngột.
- **Giải thích / Trả lời:** **Không ngay lập tức.** Lệnh `mapped.put(...)` chỉ sửa đổi trang nhớ trong OS Page Cache (RAM hệ điều hành) và đánh dấu trang đó là *dirty*. Nếu hệ thống mất điện đột ngột trước khi kernel kịp flush định kỳ xuống đĩa, các thay đổi mới nhất có thể bị mất (dù tiến trình Java tự crash thì hệ điều hành vẫn tự xả trang dirty đó xuống đĩa an toàn!). Để ép OS xả toàn bộ trang dirty xuống thiết bị lưu trữ vật lý ngay, phải gọi **`mapped.force()`** (tương tự `fsync`). Tuy nhiên không nên gọi `force()` sau từng ghi nhỏ lẻ mà chỉ gọi theo batch hoặc checkpoint để không đánh mất tốc độ của MMap.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ chỉ cần gọi `channel.close()` là mọi dữ liệu `MappedByteBuffer` đã chắc chắn an toàn trước mất điện, hoặc tưởng tiến trình Java crash sẽ làm mất trang đang nằm trong Page Cache (thực chất kernel OS vẫn giữ Page Cache đó nếu máy chưa mất điện/kernel panic!).
- **Điểm cộng:** Phân biệt rạch ròi kịch bản **JVM process crash** (Page Cache của OS vẫn còn nguyên và tự ghi xuống đĩa) vs **OS / nguồn điện mất đột ngột** (chỉ dữ liệu đã `force()` mới đảm bảo).

### Câu hỏi 3: Vì sao đóng `FileChannel` xong nhưng trên Windows vẫn không xóa được tệp đã từng gọi `channel.map(...)`?
- **Mục đích của câu hỏi:** Kiểm tra sự thấu hiểu vòng đời ánh xạ bộ nhớ và vấn đề thiếu `unmap()` của `MappedByteBuffer`.
- **Giải thích / Trả lời:** Theo đặc tả của `FileChannel.map(...)`, vùng ánh xạ `MappedByteBuffer` tồn tại **độc lập với `FileChannel` gốc** sau khi đã được tạo; việc gọi `channel.close()` không hề unmap vùng nhớ ảo đó. Chỉ khi đối tượng `MappedByteBuffer` không còn tham chiếu sống và được GC thu hồi để kích hoạt `Cleaner`, hệ điều hành mới thực hiện unmap. Trong thời gian còn ánh xạ mở, Windows khóa quyền xóa/đổi tên tệp.
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng đặt `FileChannel` trong `try-with-resources` là đủ để tự động unmap `MappedByteBuffer`.
- **Điểm cộng:** Nêu được giải pháp chuẩn trong Java hiện đại: dùng **`FileChannel.map(..., arena)` với `MemorySegment` (JEP 454, Java 22+ / 25 LTS)** để `arena.close()` thực hiện unmap ngay lập tức và an toàn 100%, không cần đụng tới reflection hay `sun.misc.Unsafe`.

### Câu hỏi 4: Làm thế nào để ánh xạ một tệp dữ liệu lớn 10 GB bằng `MappedByteBuffer` truyền thống so với Java 22+ / 25 LTS?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về giới hạn 32-bit của `ByteBuffer` và cập nhật FFM API mới nhất.
- **Giải thích / Trả lời:** Vì chỉ mục của `MappedByteBuffer` là kiểu `int` có dấu, một `MappedByteBuffer` đơn lẻ chỉ quản lý tối đa `Integer.MAX_VALUE` (~2 GB). Với `MappedByteBuffer` cũ, bắt buộc phải chia nhỏ tệp 10 GB thành từng lát kích thước `<= 2 GB` (ví dụ mỗi lát 1 GB) rồi quản lý mảng các `MappedByteBuffer` theo offset tương ứng. Từ **Java 22 / Java 25 LTS (JEP 454)**, `FileChannel.map(MapMode, long offset, long size, Arena)` trả về **`MemorySegment`** sử dụng chỉ mục **`long` 64-bit**, cho phép ánh xạ gọn toàn bộ tệp 10 GB trong một `MemorySegment` duy nhất (trên hệ điều hành 64-bit).
- **Sai lầm hay gặp (Điểm trừ):** Truyền thẳng `10_000_000_000L` hoặc quên kiểm tra `IllegalArgumentException` do vượt `Integer.MAX_VALUE` khi gọi bản `channel.map` 3 tham số cũ.
- **Điểm cộng:** Chỉ rõ một điểm tinh tế khi làm việc với bản 3 tham số `channel.map` cũ: dù `size` truyền vào là `long`, Javadoc quy định rõ ném `IllegalArgumentException` nếu `size > Integer.MAX_VALUE`.

### Câu hỏi 5: Khi hai tiến trình độc lập muốn dùng `MemorySegment` / `MappedByteBuffer` trên cùng một tệp để trao đổi dữ liệu (IPC), cần chú ý yếu tố đồng bộ nào?
- **Mục đích của câu hỏi:** Đánh giá tư duy concurrency ở mức shared memory (bộ nhớ chia sẻ liên tiến trình).
- **Giải thích / Trả lời:** Java `synchronized` hoặc `ReentrantLock` chỉ có tác dụng trong **cùng một JVM**, hoàn toàn vô hiệu giữa hai tiến trình OS khác nhau! Nếu hai tiến trình cùng đọc/ghi `READ_WRITE` lên một tệp MMap, có thể xảy ra torn reads/writes hoặc thấy dữ liệu chưa hoàn chỉnh do tối ưu bộ nhớ CPU. Khi thiết kế IPC qua MMap (như Chronicle Queue), cần kết hợp các chiến lược như: ghi theo mẫu dữ liệu nguyên tử căn chỉnh địa chỉ (atomic memory access qua `VarHandle` / `MemorySegment`), hoặc dùng `FileLock` cấp OS ở vùng điều phối, hoặc áp dụng mô hình single-writer / multiple-readers với chỉ số tiến trình đơn điệu (monotonically increasing sequence/header).
- **Sai lầm hay gặp (Điểm trừ):** Tưởng MMap mặc định tự an toàn đa luồng hoặc đa tiến trình cho cấu trúc dữ liệu phức tạp.
- **Điểm cộng:** Nhắc tới tính năng `VarHandle` hoặc phép truy cập `volatile` trên `MemorySegment` để bảo đảm thứ tự hiển thị (memory ordering) giữa các CPU core.

---

## 7. Bài tập thực hành (Exercises)

1. **Sửa đổi tệp tại chỗ qua MMap:** Tạo tệp `target.txt` chứa `"AAAAAAAAAA"`. Dùng `FileChannel.map(MapMode.READ_WRITE, 0, size)` để sửa byte thứ 5 thành `'Z'`, gọi `force()`, rồi mở tệp kiểm tra kết quả.
2. **Thử nghiệm `MapMode.PRIVATE` (Copy-on-Write):** Ánh xạ chính tệp trên bằng `FileChannel.MapMode.PRIVATE`, sửa byte đầu thành `'X'`, đọc lại trực tiếp từ buffer để thấy `'X'`, sau đó mở tệp vật lý trên đĩa bằng `Files.readString(...)` để chứng minh tệp gốc không hề bị thay đổi.
3. **Nâng cấp lên `MemorySegment` & `Arena` (nếu dùng JDK 22+ / 25 LTS):** Viết lại bài 1 bằng `Arena.ofConfined()` và `channel.map(MapMode.READ_WRITE, 0, size, arena)`, sau đó thử xóa tệp ngay sau khối `try-with-resources` trên Windows/Linux để xác nhận `MemorySegment` đã được unmap ngay lập tức.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class MappedByteBuffer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/MappedByteBuffer.html)
- [Oracle JDK 25 Documentation: Interface MemorySegment (JEP 454)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/MemorySegment.html)
- Xem thêm: [NIO Overview](134-NIO-Overview.md), [Channel](137-Channel.md), [Buffer](138-Buffer.md), [Zero-Copy](142-Zero-Copy.md)
