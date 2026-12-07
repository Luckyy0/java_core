```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 137-Channel
Estimated Reading Time: 35 min
Estimated Practice Time: 15 min
Interview Frequency: High (Trọng tâm thiết kế hệ thống truyền tệp tốc độ cao & kiến trúc Kafka)
Production Importance: Extreme (Nền tảng hiệu năng của Kafka, Nginx/CDN và phục vụ tệp tĩnh)
Java Version:
  - Java 1.4+ (FileChannel.transferTo / Zero-Copy)
```

# 142 - Kỹ thuật truyền không sao chép qua không gian người dùng (`Zero-Copy`)

## 1. Mục tiêu học tập (Learning Objective)

Làm thế nào các máy chủ truyền thông đa phương tiện, CDN và Apache Kafka có thể đẩy lượng dữ liệu khổng lồ từ đĩa cứng ra thẻ mạng (NIC) với mức tiêu thụ CPU và bộ nhớ JVM cực thấp? Bí mật quan trọng nằm ở việc loại bỏ những bước sao chép trung gian không cần thiết giữa nhân hệ điều hành (Kernel Space) và vùng nhớ ứng dụng (User Space).

Sau bài học này, bạn sẽ nắm vững:
- Đường đi 4 lần copy của I/O truyền thống (`read` + `write`).
- Cơ chế **Zero-Copy** qua lời gọi hệ thống `sendfile()` và `FileChannel.transferTo()`.
- Cách viết vòng lặp `transferTo` an toàn cho tệp `> 2 GB` hoặc kênh non-blocking.
- Những tình huống kỹ thuật khiến Zero-Copy **không thể áp dụng** (TLS trong JVM, nén dữ liệu, biến đổi nội dung).

---

## 2. Quy trình truyền tải truyền thống (`read` -> `write`)

Giả sử ứng dụng Java đọc một tệp ảnh tĩnh `photo.jpg` từ đĩa và gửi qua socket mạng bằng `FileInputStream` + `Socket.getOutputStream()`:

```text
Đĩa cứng --(1. DMA Copy)--> Kernel Page Cache --(2. CPU Copy)--> JVM User Buffer
                                                                       |
Thẻ mạng <--(4. DMA Copy)-- Kernel Socket Buffer <--(3. CPU Copy)------+
```

Quá trình này phát sinh chi phí lớn:
1. **4 lần sao chép dữ liệu:** 2 lần bằng DMA phần cứng và 2 lần do CPU trực tiếp sao chép từng byte lên JVM Heap rồi lại đẩy xuống Kernel Socket Buffer.
2. **4 lần chuyển ngữ cảnh (Context Switch):** Qua lại giữa User Mode và Kernel Mode tại mỗi lời gọi `read()` và `write()`.
3. **Áp lực bộ nhớ & GC:** Mảng đệm trên Heap chiếm băng thông RAM và có thể kích hoạt GC khi lưu lượng cao.

---

## 3. Cơ chế Zero-Copy (`FileChannel.transferTo`)

Trong bài toán phục vụ tệp tĩnh hoặc gửi log nguyên trạng như Kafka, ứng dụng Java **không hề chỉnh sửa nội dung byte**. Nhờ `FileChannel.transferTo(position, count, targetChannel)`, JVM ủy quyền xuống lời gọi hệ thống **`sendfile()`** (trên Linux) hoặc **`TransmitFile`** (trên Windows):

```text
Đĩa cứng --(1. DMA Copy)--> Kernel Page Cache --(CPU chỉ truyền descriptor/gộp scatter-gather DMA)--> Thẻ mạng
```

- Với card mạng hỗ trợ **DMA Scatter-Gather** trên Linux hiện đại, dữ liệu từ **Kernel Page Cache** gần như đi thẳng ra NIC qua DMA mà **không cần CPU sao chép byte sang Socket Buffer** (và tuyệt đối **0 lần sao chép qua User Space / JVM Heap**).
- Số lần chuyển ngữ cảnh giảm một nửa, CPU rảnh tay để xử lý nghiệp vụ khác, và bộ nhớ JVM Heap tiêu thụ cho đường truyền gần như bằng 0.

---

## 4. Triển khai chuẩn trong Java NIO

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.channels.FileChannel;
import java.nio.channels.SocketChannel;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class ZeroCopySender {
    public static void sendFile(Path filePath, InetSocketAddress target) throws IOException {
        try (FileChannel fileChannel = FileChannel.open(filePath, StandardOpenOption.READ);
             SocketChannel socketChannel = SocketChannel.open(target)) {

            long size = fileChannel.size();
            long position = 0;

            // QUAN TRỌNG: Luôn bọc trong vòng lặp vì một lần gọi transferTo() có thể
            // chỉ truyền được một phần (do giới hạn ~2GB của sendfile trên Linux hoặc TCP buffer)
            while (position < size) {
                long transferred = fileChannel.transferTo(position, size - position, socketChannel);
                if (transferred <= 0) {
                    break;
                }
                position += transferred;
            }
        }
    }
}
```

---

## 5. Giới hạn: Khi nào Zero-Copy không thể áp dụng?

Zero-Copy chỉ hoạt động khi dữ liệu đầu ra **giống hệt byte đầu vào** nằm trong Page Cache. Phép tối ưu này bị vô hiệu hóa khi ứng dụng Java phải đọc hoặc biến đổi nội dung trên đường truyền:
- **Mã hóa TLS/SSL bên trong JVM (`SSLEngine`):** Để mã hóa HTTPS ở tầng ứng dụng Java, dữ liệu bắt buộc phải được đưa lên bộ nhớ user-space để CPU mã hóa rồi mới đẩy xuống socket. *(Lưu ý: trừ khi hạ tầng kết hợp offload TLS ở reverse proxy như Nginx/Envoy hoặc Linux kernel TLS `kTLS` hỗ trợ riêng.)*
- **Nén dữ liệu động (Gzip/Brotli), quét mã độc, hoặc biến đổi định dạng** ngay trong tiến trình JVM trước khi gửi.

Trong kiến trúc thực tế, các hệ thống thường tách vai trò: để reverse proxy/CDN xử lý TLS termination hoặc tệp tĩnh nén sẵn (`.gz`), còn phần lõi truyền tải (như Kafka broker khi client không bật SSL hoặc trong vùng mạng tin cậy nội bộ) tận dụng tối đa Zero-Copy.

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Trong thiết kế hệ thống của Apache Kafka, vì sao Kafka ghi dữ liệu xuống đĩa cứng nhưng tốc độ đọc đẩy ra Consumer vẫn có thể tiệm cận băng thông mạng và cạnh tranh với hệ thống lưu trên RAM?
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết kết hợp giữa **Sequential Disk I/O**, **OS Page Cache**, và **Zero-Copy (`sendfile`)**.
- **Giải thích / Trả lời:** Ba yếu tố cộng hưởng giúp Kafka đạt thông lượng rất cao:
  1. **Ghi/đọc tuần tự (Sequential I/O):** Trên cả HDD lẫn SSD hiện đại, truy cập tuần tự nhanh hơn truy cập ngẫu nhiên rất nhiều vì tránh được chi phí seek đầu đọc hoặc phân mảnh IOPS.
  2. **Tận dụng OS Page Cache:** Kafka không nhồi toàn bộ message vào JVM Heap Cache (tránh dừng GC dài) mà để nhân OS giữ các segment nóng trong Page Cache.
  3. **Zero-Copy (`FileChannel.transferTo` -> `sendfile`):** Khi Consumer đọc log không cần biến đổi (và không dùng SSL trong JVM), broker đẩy thẳng dữ liệu từ Page Cache sang socket mạng qua DMA, bỏ qua hoàn toàn copy lên JVM Heap và giảm chuyển ngữ cảnh CPU.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nhắc đến "Kafka dùng Zero-Copy" mà bỏ qua **Sequential I/O** và **OS Page Cache**, hoặc lầm tưởng Kafka vẫn nhanh bằng Zero-Copy kể cả khi bật SSL termination trực tiếp trên broker Java.
- **Điểm cộng:** Chỉ rõ sự đánh đổi khi bật mã hóa SSL trên Kafka broker: Java không dùng được `sendfile()` truyền thẳng từ Page Cache nữa mà phải kéo dữ liệu lên user-space qua `SSLEngine` để mã hóa.

### Câu hỏi 2: Tại sao khi phục vụ HTTPS trực tiếp từ một ứng dụng Java dùng JSSE thông thường, `FileChannel.transferTo()` mất tác dụng Zero-Copy?
- **Mục đích của câu hỏi:** Đánh giá khả năng nắm rõ ranh giới tầng User Space vs Kernel Space với giao thức mã hóa TLS.
- **Giải thích / Trả lời:** Lớp bảo mật TLS/SSL mặc định trong Java (`SSLEngine` / `SSLSocket`) chạy ở tầng ứng dụng **User Space** thuộc tiến trình JVM. Để mã hóa từng frame TLS, mã Java phải đọc trực tiếp các byte thô của tệp vào bộ nhớ mà nó nhìn thấy, chạy thuật toán mã hóa đối xứng (như AES-GCM), rồi mới ghi bản mã hóa (ciphertext) xuống Socket. Vì nhân OS `sendfile()` truyền thẳng từ Page Cache ra NIC mà không cho mã Java chỉnh sửa nội dung, nên không thể gửi thẳng dữ liệu chưa mã hóa qua kênh cần mã hóa ở tầng ứng dụng.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `SocketChannel` tự động áp dụng Zero-Copy ngay cả khi bọc dưới lớp TLS trong Java.
- **Điểm cộng:** Biết chiến lược kiến trúc phổ biến: đặt reverse proxy chuyên dụng (Nginx, Envoy, ALB) xử lý TLS ở biên hoặc dùng bản nén tĩnh, hoặc khai thác Linux `kTLS` nếu stack hạ tầng hỗ trợ.

### Câu hỏi 3: Vì sao khi truyền một tệp nặng 4 GB qua `fileChannel.transferTo(0, fileSize, sockChannel)` chỉ gọi đúng 1 lần không nằm trong vòng lặp lại thường bị thiếu dữ liệu?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực chiến về hành vi *partial transfer* của `FileChannel.transferTo` và giới hạn của OS syscall.
- **Giải thích / Trả lời:** Theo đặc tả Javadoc, `transferTo(position, count, target)` **không cam kết truyền hết toàn bộ `count` byte trong một lần gọi duy nhất**. Có hai nguyên nhân thường gặp:
  1. Trên Linux, lời gọi hệ thống `sendfile()` truyền thống giới hạn kích thước truyền tối đa mỗi lần ở mức `0x7ffff000` (~2.14 GB, khớp giới hạn an toàn của `ssize_t`/32-bit cũ).
  2. Nếu đích `SocketChannel` đang ở chế độ non-blocking hoặc bộ đệm gửi TCP của OS tạm đầy, `transferTo` chỉ gửi được phần byte vừa chỗ trống rồi trả về ngay con số nhỏ hơn `count`.
  Do đó luôn phải dùng vòng lặp `while (position < size)` cộng dồn số byte thực tế đã truyền được.
- **Sai lầm hay gặp (Điểm trừ):** Viết `fileChannel.transferTo(0, fileChannel.size(), dst)` một dòng đơn lẻ rồi tin rằng luôn sao chép đủ 100% với mọi kích thước tệp.
- **Điểm cộng:** Lưu ý thêm trường hợp `SocketChannel` non-blocking có thể trả về `0` khi TCP buffer đầy — khi đó cần phối hợp `SelectionKey.OP_WRITE` với `Selector` thay vì quay spin-loop 100% CPU!

### Câu hỏi 4: Sự khác biệt giữa **Zero-Copy (`transferTo`)** và **Memory-Mapped File (`MappedByteBuffer`/`MemorySegment`)** là gì? Khi nào chọn cái nào?
- **Mục đích của câu hỏi:** Phân biệt hai kỹ thuật tối ưu I/O hay bị nhầm lẫn là một.
- **Giải thích / Trả lời:**
  - **`transferTo()` (Zero-Copy):** Dùng để **di chuyển dữ liệu nguyên trạng từ nguồn sang đích** (đĩa -> socket hoặc đĩa -> đĩa) trong nhân OS mà chương trình Java không bao giờ cần chạm hay đọc byte đó. Không tốn virtual address space của tiến trình.
  - **Memory-Mapped (`mmap`):** Ánh xạ tệp vào không gian địa chỉ ảo để chương trình Java **trực tiếp đọc, tìm kiếm ngẫu nhiên, phân tích hoặc sửa đổi cấu trúc dữ liệu bên trong tệp** như mảng trên RAM mà không tốn syscall `read`/`write` hay copy sang Heap.
- **Sai lầm hay gặp (Điểm trừ):** Đánh đồng MMap chính là `transferTo()`, hoặc dùng MMap chỉ để gửi một tệp tĩnh nguyên vẹn ra socket mạng.
- **Điểm cộng:** Chỉ rõ có thể kết hợp cả hai: ví dụ ghi log/chỉ mục qua MMap (tiện cập nhật nhanh), và truyền nguyên segment log qua mạng bằng `transferTo()`!

### Câu hỏi 5: Nếu hệ điều hành hoặc phần cứng không hỗ trợ `sendfile()` giữa hai loại kênh cụ thể (ví dụ từ `FileChannel` sang một `WritableByteChannel` tự định nghĩa), `FileChannel.transferTo()` có báo lỗi không?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về cơ chế fallback bên trong triển khai JDK `FileChannelImpl`.
- **Giải thích / Trả lời:** Không báo lỗi! Bên trong JDK, `FileChannelImpl.transferTo` luôn thử đường nhanh cấp OS trước (`sendfile` hoặc mmap/direct kernel transfer tùy cặp kênh nguồn-đích). Nếu kênh đích là một `WritableByteChannel` tùy chỉnh của người dùng (không gắn trực tiếp tới file descriptor OS mà `sendfile` hỗ trợ), JDK tự động **fallback sang đường truyền tin cậy (`transferToArbitraryChannel`)** bằng cách dùng `DirectByteBuffer` tạm lặp `read`/`write`. Tức API vẫn đúng ngữ nghĩa 100%, chỉ khác ở tốc độ tối ưu của đường nhanh cấp kernel.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `transferTo()` ném `UnsupportedOperationException` nếu đích không phải `SocketChannel` hay `FileChannel`.
- **Điểm cộng:** Giải thích gọn cơ chế fallback dùng Direct ByteBuffer trong `sun.nio.ch.FileChannelImpl`.

---

## 7. Bài tập thực hành (Exercises)

1. **Đo tốc độ `FileChannel.transferTo` cho tệp lớn (> 2 GB hoặc vài trăm MB):** Tạo một tệp nhị phân thử nghiệm, so sánh thời gian sao chép bằng (a) `FileInputStream`/`FileOutputStream` với mảng đệm `byte[8192]`, và (b) `FileChannel.transferTo` kèm vòng lặp `while (position < size)`.
2. **Thử nghiệm Fallback Channel:** Tự tạo một lớp `CountingWritableChannel implements WritableByteChannel` chỉ đếm tổng số byte nhận được, rồi truyền nó làm tham số đích cho `fileChannel.transferTo(...)` để kiểm chứng cơ chế tương thích của JDK khi đích không phải socket/file OS.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: FileChannel.transferTo](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/FileChannel.html#transferTo(long,long,java.nio.channels.WritableByteChannel))
- [IBM Developer: Efficient data transfer through zero copy](https://developer.ibm.com/articles/j-zerocopy/)
- Xem thêm: [Channel](137-Channel.md), [Memory-Mapped File](141-Memory-Mapped-File.md), [NIO Overview](134-NIO-Overview.md)
