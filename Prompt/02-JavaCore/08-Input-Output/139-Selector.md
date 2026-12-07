```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 137-Channel
  - 138-Buffer
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: High (Trọng tâm kiến trúc Event Loop, selectedKeys.remove và OP_WRITE)
Production Importance: Extreme (Linh hồn của kiến trúc Reactor trong Netty và Web Server hiệu năng cao)
Java Version:
  - Java 1.4+ (Selector API)
  - Java 11+ (Selector.select(Consumer<SelectionKey>) giảm cấp phát Iterator)
```

# 139 - Bộ đa hợp sự kiện mạng (`java.nio.channels.Selector`)

## 1. Mục tiêu học tập (Learning Objective)

Để một hoặc một số ít luồng có thể xử lý hàng chục nghìn kết nối socket đồng thời mà không rơi vào vòng lặp kiểm tra liên tục ngốn 100% CPU (busy waiting), Java NIO cung cấp **`Selector`** — cơ chế ghép kênh I/O (I/O Multiplexing) ánh xạ trực tiếp xuống các lời gọi hệ thống như `epoll` (Linux), `kqueue` (macOS/BSD), hoặc IOCP/WSAPoll (Windows).

Sau bài học này, bạn sẽ nắm vững:
- Quy trình 4 bước vận hành một **Event Loop (Reactor Pattern)** chuẩn bằng `Selector`.
- Bốn loại cờ sự kiện `SelectionKey` (`OP_ACCEPT`, `OP_CONNECT`, `OP_READ`, `OP_WRITE`).
- Hai lỗi nghiêm trọng nhất trong thực tế: **quên `keyIterator.remove()`** và **đăng ký thừa `OP_WRITE` gây quay vòng 100% CPU**.
- Cách đánh thức `Selector` an toàn từ luồng khác (`selector.wakeup()`).

---

## 2. Quy trình 4 bước của mô hình Event Loop với `Selector`

**Lưu ý phạm vi:** `Selector` chỉ làm việc với `SelectableChannel` (các kênh mạng `SocketChannel`, `ServerSocketChannel`, `DatagramChannel`, `Pipe`), **không** hỗ trợ `FileChannel`.

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.SelectionKey;
import java.nio.channels.Selector;
import java.nio.channels.ServerSocketChannel;
import java.nio.channels.SocketChannel;
import java.util.Iterator;
import java.util.Set;

public class NioEchoServer {
    public static void main(String[] args) throws IOException {
        // Bước 1: Mở Selector và ServerSocketChannel ở chế độ NON-BLOCKING
        try (Selector selector = Selector.open();
             ServerSocketChannel serverChannel = ServerSocketChannel.open()) {

            serverChannel.bind(new InetSocketAddress(8080));
            serverChannel.configureBlocking(false); // BẮT BUỘC gọi trước khi register()

            // Bước 2: Đăng ký theo dõi sự kiện chấp nhận kết nối mới (OP_ACCEPT)
            serverChannel.register(selector, SelectionKey.OP_ACCEPT);

            ByteBuffer buffer = ByteBuffer.allocate(1024);

            // Bước 3: Event Loop chính
            while (true) {
                int readyCount = selector.select(); // Block cho tới khi có ít nhất 1 kênh sẵn sàng
                if (readyCount == 0) {
                    continue;
                }

                // Bước 4: Xử lý từng SelectionKey sẵn sàng và BẮT BUỘC remove() khỏi selectedKeys
                Set<SelectionKey> selectedKeys = selector.selectedKeys();
                Iterator<SelectionKey> it = selectedKeys.iterator();

                while (it.hasNext()) {
                    SelectionKey key = it.next();
                    it.remove(); // BẮT BUỘC xóa ngay để tránh lặp lại ở lượt select() kế tiếp

                    if (!key.isValid()) {
                        continue;
                    }

                    if (key.isAcceptable()) {
                        SocketChannel client = serverChannel.accept();
                        if (client != null) {
                            client.configureBlocking(false);
                            client.register(selector, SelectionKey.OP_READ);
                        }
                    } else if (key.isReadable()) {
                        SocketChannel client = (SocketChannel) key.channel();
                        buffer.clear();
                        int bytesRead = client.read(buffer);
                        if (bytesRead == -1) {
                            key.cancel();
                            client.close();
                        } else if (bytesRead > 0) {
                            buffer.flip();
                            client.write(buffer); // Với dữ liệu lớn cần quản lý partial write + OP_WRITE
                        }
                    }
                }
            }
        }
    }
}
```

### Bốn cờ quan tâm sự kiện (`SelectionKey.OP_*`)

| Cờ sự kiện | Kênh áp dụng | Ý nghĩa |
| :--- | :--- | :--- |
| **`SelectionKey.OP_ACCEPT`** | `ServerSocketChannel` | Có kết nối TCP mới từ client đang chờ `accept()` |
| **`SelectionKey.OP_CONNECT`** | `SocketChannel` (client) | Quá trình bắt tay TCP non-blocking vừa hoàn tất (`finishConnect()`) |
| **`SelectionKey.OP_READ`** | `SocketChannel`, `DatagramChannel` | Bộ đệm nhận của OS đang có dữ liệu sẵn sàng đọc |
| **`SelectionKey.OP_WRITE`** | `SocketChannel`, `DatagramChannel` | Bộ đệm gửi của OS còn chỗ trống để ghi tiếp dữ liệu |

---

## 3. Ba cạm bẫy kinh điển khi lập trình với `Selector`

### 3.1. Quên `it.remove()` khỏi `selector.selectedKeys()`

`Selector` quản lý hai tập hợp riêng biệt: `keys()` (tất cả kênh đang đăng ký) và `selectedKeys()` (các kênh vừa có sự kiện). `Selector` **chỉ tự thêm** key sẵn sàng vào `selectedKeys()`, nhưng **không bao giờ tự xóa** sau khi bạn xử lý xong! Nếu quên `it.remove()`, key đó vẫn nằm lì trong `selectedKeys()` ở vòng lặp kế tiếp: code tưởng kênh đang sẵn sàng `OP_ACCEPT` hoặc `OP_READ` nhưng thực tế `accept()` trả về `null` (gây `NullPointerException`) hoặc `read()` trả về `0`.

*(Mẹo từ Java 11+: có thể dùng `selector.select(key -> { ... });` — API mới tự quản lý xử lý và xóa key sau callback giúp tránh quên `it.remove()` và giảm cấp phát đối tượng `Iterator`!)*

### 3.2. Đăng ký thường trực `OP_WRITE` làm CPU vọt lên 100%

Trong 99% thời gian, bộ đệm gửi (TCP send buffer) của socket **luôn còn chỗ trống**, nên `OP_WRITE` gần như lúc nào cũng thỏa điều kiện sẵn sàng! Nếu bạn đăng ký sẵn `OP_READ | OP_WRITE` ngay từ đầu, `selector.select()` sẽ trả về ngay lập tức không ngừng nghỉ khiến Event Loop đốt 100% một lõi CPU.

**Cách dùng chuẩn:** Chỉ bật `OP_WRITE` khi gọi `channel.write(buf)` trả về một phần (vẫn còn `buf.hasRemaining()`, tức OS send buffer vừa đầy), và **gỡ ngay `OP_WRITE`** ngay khi đã đẩy hết dữ liệu còn lại trong hàng đợi ghi!

### 3.3. Gọi `register()` trước `configureBlocking(false)` hoặc gọi `register()` bị kẹt từ thread khác

- Phải gọi `channel.configureBlocking(false)` **trước** `channel.register(selector, ...)`, nếu không sẽ ném `IllegalBlockingModeException`.
- Trong khi Event Loop đang chặn ở `selector.select()`, các phương thức thay đổi bộ khóa (hoặc đánh thức dừng server từ thread khác) có thể bị nghẽn nếu giữ cùng khóa đồng bộ nội bộ của `Selector`. Để đánh thức luồng Event Loop dậy xử lý hàng đợi đăng ký mới hoặc tắt server êm ái, thread ngoài gọi **`selector.wakeup()`**.

---

## 4. Kiến trúc Reactor đa luồng (Boss / Worker) vs Virtual Threads

Một `Selector` đơn chạy trên 1 luồng không tận dụng được máy chủ nhiều nhân CPU và có thể bị chặn toàn bộ các kết nối khác nếu một tác vụ tính toán CPU nặng hoặc gọi JDBC chạy trực tiếp trong Event Loop! Vì vậy các framework như Netty triển khai mô hình **Multi-Reactor (Boss–Worker)**:
- **Boss EventLoop (1 thread / 1 Selector):** Chỉ làm nhiệm vụ nhẹ là nhận kết nối `OP_ACCEPT` rồi bàn giao `SocketChannel` mới cho Worker pool.
- **Worker EventLoops ($N$ threads / $N$ Selectors):** Mỗi nhân CPU gánh một `Selector` riêng xử lý đọc/ghi mạng; còn nghiệp vụ nặng/DB được đẩy sang Worker Thread Pool tách biệt (hoặc Virtual Threads).

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Phân biệt vai trò của `selector.keys()` và `selector.selectedKeys()`, và vì sao bắt buộc gọi `iterator.remove()`?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức trực tiếp về vòng lặp Reactor và bug hay gặp nhất của NIO `Selector`.
- **Giải thích / Trả lời:** `selector.keys()` là tập hợp toàn bộ kênh đã đăng ký theo dõi trên `Selector` (tập chỉ đọc trực tiếp, chỉ rút ra khi gọi `key.cancel()`). `selector.selectedKeys()` là tập con chứa những `SelectionKey` đã có ít nhất một sự kiện sẵn sàng từ các lượt `select()`. Bản thân `Selector` chỉ bổ sung key mới sẵn sàng vào `selectedKeys()` chứ không tự dọn sạch tập này trước lượt `select()` tiếp theo. Vì thế code xử lý bắt buộc phải gọi `it.remove()` sau khi lấy key ra; nếu quên, ở vòng lặp kế tiếp ta sẽ xử lý lại key cũ dù không hề có dữ liệu mới, gây `NullPointerException` ở `accept()` hoặc đọc rỗng lặp lại vô ích.
- **Sai lầm hay gặp (Điểm trừ):** Lo sợ rằng gọi `it.remove()` sẽ hủy đăng ký kênh khỏi `Selector` (đó là `key.cancel()`, không phải `it.remove()` trên `selectedKeys`!).
- **Điểm cộng:** Biết `selector.select(Consumer<SelectionKey>)` mới từ Java 11 vừa loại bỏ rủi ro quên `it.remove()` vừa tránh tạo rác `Iterator` ở mỗi nhịp Event Loop.

### Câu hỏi 2: Tại sao không bao giờ nên đăng ký `SelectionKey.OP_WRITE` liên tục như `OP_READ`? Quy trình xử lý ghi lớn đúng chuẩn là gì?
- **Mục đích của câu hỏi:** Kiểm tra kỹ năng xử lý mạng cấp Senior (backpressure và TCP send buffer).
- **Giải thích / Trả lời:** Khác với `OP_READ` (chỉ kích hoạt khi thực sự có dữ liệu từ mạng gửi tới), điều kiện của `OP_WRITE` là "OS socket send buffer còn chỗ trống để ghi thêm" — trạng thái này đúng trong hầu như mọi thời điểm socket đang rảnh! Nếu bật sẵn `OP_WRITE`, `select()` không bao giờ chặn chờ mà lập tức trả về liên tục làm Event Loop quay vòng đốt 100% CPU. Quy trình đúng: (1) Thử gọi thẳng `channel.write(buf)` trước; (2) Chỉ khi buffer còn dư (`hasRemaining()` — chứng tỏ OS send buffer vừa đầy), mới đưa phần dư vào hàng đợi của kết nối và cập nhật cờ `key.interestOps(key.interestOps() | SelectionKey.OP_WRITE)`; (3) Khi `OP_WRITE` kích hoạt và đã xả cạn hàng đợi, **tắt ngay cờ `OP_WRITE`** (`key.interestOps(ops & ~SelectionKey.OP_WRITE)`).
- **Sai lầm hay gặp (Điểm trừ):** Gọi `while (buf.hasRemaining()) channel.write(buf);` bên trong Event Loop non-blocking (biến vòng lặp event thành busy-wait làm đứng toàn bộ kết nối khác trên cùng Selector!).
- **Điểm cộng:** Hiểu cả bài toán điều tiết lưu lượng (`channel.isWritable()` trong Netty high/low watermark) để không làm tràn heap khi client đọc quá chậm.

### Câu hỏi 3: Nguyên nhân gây `IllegalBlockingModeException` khi đăng ký kênh vào `Selector` là gì?
- **Mục đích của câu hỏi:** Kiểm tra lỗi thứ tự cấu hình cơ bản nhưng rất hay gặp với `SelectableChannel`.
- **Giải thích / Trả lời:** `Selector` yêu cầu mọi kênh đăng ký phải ở chế độ non-blocking. Nếu bạn gọi `channel.register(selector, ...)` khi chưa gọi `channel.configureBlocking(false)` (vì mặc định khi `open()` mọi kênh đều ở chế độ blocking `true`), JDK lập tức ném `IllegalBlockingModeException`. Tương tự, cũng không được chuyển ngược lại `configureBlocking(true)` khi kênh đang còn đăng ký hợp lệ trên `Selector`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ lỗi này liên quan tới việc chọn sai loại `OP_*` (ví dụ gắn `OP_ACCEPT` cho `SocketChannel` sẽ ném `IllegalArgumentException`, không phải `IllegalBlockingModeException`).
- **Điểm cộng:** Phân biệt rõ: sai thứ tự `configureBlocking(false)` -> `IllegalBlockingModeException`; truyền `OP_ACCEPT` cho `SocketChannel` -> `IllegalArgumentException`; thử gắn `FileChannel` -> thậm chí không có phương thức `register` hay `configureBlocking` để gọi.

### Câu hỏi 4: Đang có một luồng đứng chặn ở `selector.select()`. Làm thế nào để luồng quản trị bên ngoài cập nhật `interestOps` hoặc tắt server sạch sẽ?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức điều phối đa luồng an toàn xung quanh `Selector`.
- **Giải thích / Trả lời:** Có 3 cách chuẩn:
  1. Nếu thread khác muốn đăng ký kênh mới hoặc đóng server, gọi **`selector.wakeup()`** để khiến `select()` lập tức thoát khỏi trạng thái chặn và trả về kiểm tra cờ dừng hoặc hàng đợi tác vụ đăng ký (Netty dùng mẫu `ConcurrentLinkedQueue<Runnable>` kết hợp `wakeup()` để mọi thay đổi `Selector` diễn ra trên đúng luồng Event Loop!).
  2. Dùng `selector.select(long timeout)` nếu cần chạy chu kỳ kiểm tra định kỳ (heartbeats, timeouts).
  3. Gọi `selector.close()` sẽ đánh thức mọi luồng đang chặn trên `select()`, hủy toàn bộ `SelectionKey`, và giải phóng tài nguyên `Selector` ở tầng OS.
- **Sai lầm hay gặp (Điểm trừ):** Tự tin gọi `newChannel.register(selector, ...)` trực tiếp từ một thread ngoài trong lúc Event Loop đang kẹt trong `selector.select()` — hai luồng tranh chấp monitor nội bộ `publicKeys`/`selectedKeys` khiến lời gọi `register()` bị treo chờ `select()` vô thời hạn!
- **Điểm cộng:** Nắm được quy tắc vàng của mô hình Reactor đa luồng: giữ mọi thao tác `register`/`interestOps`/`cancel` qua một task queue chạy ngay bên trong chính luồng Event Loop, kích hoạt bằng `selector.wakeup()`.

### Câu hỏi 5: Hiện tượng "Epoll 100% CPU busy-spin bug" nổi tiếng trong lịch sử Java NIO trên Linux là gì và được khắc phục ra sao?
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm thực chiến sản xuất với Java NIO Selector (từng ảnh hưởng cả Netty/Jetty/Kafka).
- **Giải thích / Trả lời:** Trên một số kernel Linux và bản JDK cũ, `selector.select()` đôi khi trả về sớm (`readyCount == 0` với `selectedKeys()` hoàn toàn rỗng!) trong một số điều kiện ngắt/reset kết nối TCP, nhưng lại không chờ nữa ở những lần gọi kế tiếp — khiến vòng `while (true) { if (select() == 0) continue; }` xoay tròn liên tục đốt 100% CPU. Cách phòng ngừa kinh điển của các thư viện như Netty là đếm số lần `select()` trả về `0` liên tiếp trong khoảng thời gian cực ngắn; nếu vượt ngưỡng (ví dụ 512 lần liên tiếp không có sự kiện), chủ động tạo `Selector` mới, chuyển toàn bộ `SelectableChannel` hợp lệ sang `Selector` mới và đóng `Selector` cũ.
- **Sai lầm hay gặp (Điểm trừ):** Không nhận ra tác hại của `while (true)` + `if (ready == 0) continue;` khi `select()` bị trả về sớm liên tục.
- **Điểm cộng:** Biết đây là lý do thực tế giải thích vì sao viết Event Loop bằng tay trên NIO thô cho production cực kỳ nhiều cạnh sắc (edge cases) so với dùng Netty hoặc Java 21+ Virtual Threads.

---

## 6. Bài tập thực hành (Exercises)

1. **Xây dựng Echo Server đơn giản bằng `Selector`:** Cài đặt lại ví dụ Echo Server ở mục 2 dùng API Java 11+ `selector.select(key -> ...)` hoặc `Iterator`, chạy kết nối thử từ 2–3 cửa sổ terminal (`nc localhost 8080` hoặc một client Java nhỏ) cùng lúc trên đúng 1 thread Event Loop.
2. **Xử lý Shutdown sạch với `wakeup()`:** Thêm biến `volatile boolean running = true` và một thread phụ sau 10 giây đặt `running = false; selector.wakeup();` để xác nhận Event Loop thoát êm ái mà không cần chờ kết nối mới.
3. **Thử nghiệm partial write & `OP_WRITE`:** Tạo một buffer dữ liệu lớn (ví dụ 5 MB) gửi qua `SocketChannel` non-blocking, kiểm tra giá trị trả về của `client.write(buf)` để phát hiện khi nào buffer còn `hasRemaining()` và chuyển sang bật/tắt `OP_WRITE` đúng cách.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class Selector](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/Selector.html)
- [Oracle JDK 21 Documentation: Class SelectionKey](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/SelectionKey.html)
- Xem thêm: [NIO Overview](134-NIO-Overview.md), [Channel](137-Channel.md), [Buffer](138-Buffer.md), [ThreadPoolExecutor](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md)
