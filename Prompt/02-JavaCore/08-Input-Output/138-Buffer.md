```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 137-Channel
Estimated Reading Time: 40 min
Estimated Practice Time: 30 min
Interview Frequency: High (Bắt buộc nắm rõ flip(), compact(), và Direct vs Heap Buffer)
Production Importance: High (Nền tảng quản lý bộ nhớ trong NIO, Netty và các hệ thống low-latency)
Java Version:
  - Java 1.4+ (Buffer API)
  - Java 9+ (Covariant return types trên ByteBuffer)
  - Java 22 / 25 LTS (Tích hợp góc nhìn MemorySegment từ FFM API JEP 454)
```

# 138 - Bộ đệm dữ liệu (`Buffer` & `ByteBuffer`)

## 1. Mục tiêu học tập (Learning Objective)

Trong mô hình Java NIO, mọi dữ liệu vào ra một `Channel` đều phải đi qua một **`Buffer`** (phổ biến nhất là `ByteBuffer`). Khác với mảng `byte[]` đơn thuần, `Buffer` vừa là vùng nhớ chứa dữ liệu vừa tự quản lý trạng thái đọc/ghi bằng hệ thống con trỏ nội bộ, cho phép tái sử dụng liên tục vùng nhớ đã cấp phát.

Sau bài học này, bạn sẽ nắm vững:
- Bốn con trỏ trạng thái cốt lõi: `capacity`, `limit`, `position`, và `mark`.
- Vòng đời chuẩn xác khi chuyển đổi chế độ ghi/đọc (`flip`, `clear`, `compact`, `rewind`).
- So sánh **Heap Buffer** (`allocate`) với **Direct / Off-Heap Buffer** (`allocateDirect`).
- Cải tiến tương thích ngược từ Java 9+ (covariant return types) và góc nhìn hiện đại với **`MemorySegment` (JEP 454)**.

---

## 2. Cấu trúc nội tại: Bốn thuộc tính trạng thái

Một `Buffer` thực chất là vùng nhớ tuyến tính cố định được điều khiển bởi 4 chỉ số tuân theo bất biến:

$$0 \le \text{mark} \le \text{position} \le \text{limit} \le \text{capacity}$$

1. **`capacity`:** Tổng dung lượng tối đa tính theo đơn vị phần tử (byte với `ByteBuffer`). Cố định suốt vòng đời `Buffer`.
2. **`position`:** Chỉ số của phần tử kế tiếp sẽ được đọc hoặc ghi (tăng tự động sau mỗi lần `get`/`put`/`read`/`write`).
3. **`limit`:** Giới hạn không được vượt qua:
   - Ở **chế độ ghi (Write Mode):** `limit == capacity` (ghi được tới hết dung lượng đệm).
   - Ở **chế độ đọc (Read Mode):** `limit` bằng số lượng phần tử hợp lệ vừa ghi vào (chỉ đọc phần dữ liệu thực, không đọc phần rác thừa).
4. **`mark`:** Vị trí đánh dấu tạm bằng `mark()` để có thể nhảy quay lại sau bằng `reset()`.

---

## 3. Vòng đời thao tác chuẩn (`flip`, `clear`, `compact`, `rewind`)

```java
import java.nio.ByteBuffer;

// 1. Khởi tạo (Write Mode): position = 0, limit = 10, capacity = 10
ByteBuffer buffer = ByteBuffer.allocate(10);

// 2. Ghi dữ liệu vào Buffer (Write Mode): position tiến lên 4
buffer.put((byte) 'J').put((byte) 'A').put((byte) 'V').put((byte) 'A');

// 3. Chuyển từ Write Mode -> Read Mode:
// limit = position (4), position = 0, hủy mark
buffer.flip();

// 4. Đọc dữ liệu ra (Read Mode)
while (buffer.hasRemaining()) {
    System.out.print((char) buffer.get()); // Đọc đủ 4 byte rồi dừng tại limit = 4
}

// 5. Chuẩn bị tái sử dụng cho lượt ghi mới:
// - clear(): position = 0, limit = capacity (dữ liệu cũ trên RAM vẫn còn nhưng bị coi như ghi đè)
// - compact(): dồn các byte CHƯA ĐỌC (từ position đến limit) về đầu mảng rồi đặt position ngay sau chúng
buffer.clear();
```

### Tóm tắt 4 phương thức điều hướng quan trọng

| Phương thức | Hành động lên `position` & `limit` | Tình huống sử dụng |
| :--- | :--- | :--- |
| **`flip()`** | `limit = position; position = 0;` | Ngay sau khi ghi/đọc từ channel **vào** buffer, chuẩn bị lấy dữ liệu **ra** |
| **`rewind()`** | `position = 0;` (giữ nguyên `limit`) | Đọc lại từ đầu đúng phần dữ liệu đang có trong buffer |
| **`clear()`** | `position = 0; limit = capacity;` | Đã đọc hết hoàn toàn buffer, sẵn sàng nhận dữ liệu mới từ đầu |
| **`compact()`** | Chép dữ liệu từ `[position, limit)` về đầu `0`, đặt `position = remaining`, `limit = capacity` | Khi mới đọc/ghi được một phần (`channel.write` chỉ gửi được một nửa) và cần nhận tiếp phần dữ liệu mới nối đuôi |

---

## 4. Heap Buffer vs Direct Buffer (Off-Heap)

```java
// Heap ByteBuffer: cấp phát mảng byte[] bên trong JVM Heap
ByteBuffer heapBuf = ByteBuffer.allocate(4096);

// Direct ByteBuffer: cấp phát vùng nhớ native bên ngoài JVM Heap (Off-Heap)
ByteBuffer directBuf = ByteBuffer.allocateDirect(4096);
```

- **Tại sao `DirectByteBuffer` nhanh hơn trong I/O mạng/đĩa nặng?** Khi truyền một **Heap Buffer** xuống syscall hệ điều hành (như `SocketChannel.write` hay `FileChannel.read`), JVM phải sao chép dữ liệu sang một vùng nhớ native tạm thời (tránh GC di chuyển mảng `byte[]` giữa lúc OS DMA đang đọc/ghi!). Ngược lại, **Direct Buffer** nằm cố định ngoài tầm di dời của GC nên OS có thể thao tác trực tiếp, bỏ qua bước sao chép trung gian này.
- **Đánh đổi:** Chi phí tạo và giải phóng `allocateDirect()` cao hơn `allocate()` nhiều lần, và bộ nhớ Direct không thuộc tham số `-Xmx` (được giới hạn qua `-XX:MaxDirectMemorySize`). Vì vậy nên **tạo theo pool hoặc tái sử dụng** cho đường dẫn I/O nóng, không cấp phát Direct Buffer liên tục cho từng gói tin nhỏ.

### Lưu ý từ Java 9+ và góc nhìn Java 22–25 LTS (`MemorySegment`)

- **Java 9+ Covariant Return Types:** Ở Java 8, `buffer.flip()` trả về lớp cha `Buffer` chứ không phải `ByteBuffer`, nên bạn không thể chain `ByteBuffer.allocate(16).putInt(1).flip()` nếu cần ép kiểu về `ByteBuffer` (và từng gây lỗi `NoSuchMethodError` nổi tiếng khi biên dịch trên JDK 9+ rồi chạy trên JRE 8 mà thiếu `--release 8`!). Từ Java 9+, `ByteBuffer` ghi đè các hàm này để trả về trực tiếp `ByteBuffer`.
- **Java 22+ / 25 LTS (`MemorySegment` — JEP 454):** Với bài toán bộ nhớ off-heap hiệu năng cao kiểu mới, `MemorySegment` kết hợp `Arena` khắc phục hoàn toàn hai điểm yếu của `ByteBuffer`: hỗ trợ kích thước 64-bit (`> 2 GB`) và giải phóng vùng nhớ off-heap tức thời, xác định qua `try (Arena arena = Arena.ofConfined())` mà không cần chờ GC `Cleaner`, đồng thời chuyển đổi qua lại được bằng `segment.asByteBuffer()`.

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Nếu sau khi gọi `channel.read(buffer)` mà quên gọi `buffer.flip()`, chuyện gì sẽ xảy ra khi gọi tiếp `outChannel.write(buffer)`?
- **Mục đích của câu hỏi:** Kiểm tra sự thấu hiểu cơ chế con trỏ `position` và `limit` (lỗi kinh điển nhất khi mới dùng NIO).
- **Giải thích / Trả lời:** Khi `channel.read(buffer)` ghi 100 byte vào một buffer có `capacity = 1024`, lúc xong việc thì `position = 100` và `limit = 1024`. Nếu quên gọi `flip()`, khi truyền ngay sang `outChannel.write(buffer)`, channel sẽ đọc từ `position` (`100`) đến `limit` (`1024`): kết quả là **toàn bộ 100 byte dữ liệu hợp lệ bị bỏ qua**, và 924 byte rác/trống (toàn số `0`) ở phía sau lại bị ghi nhầm ra ngoài mà không hề ném bất kỳ ngoại lệ nào!
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ nó sẽ ném ngoại lệ `BufferUnderflowException` hoặc đọc lại 100 byte ban đầu.
- **Điểm cộng:** Biết mở rộng thêm chiều ngược lại: khi đọc chưa xong buffer và gọi `channel.read(buffer)` tiếp mà quên `clear()`/`compact()`, `position == limit` nên `read()` trả về `0` (nghẽn vô hạn).

### Câu hỏi 2: Tại sao `DirectByteBuffer` nhanh hơn trong I/O nhưng Java không dùng `allocateDirect` làm mặc định cho mọi nơi?
- **Mục đích của câu hỏi:** Đánh giá tư duy đánh đổi chi phí cấp phát, Garbage Collection và quản trị bộ nhớ OS.
- **Giải thích / Trả lời:** `DirectByteBuffer` có hai cái giá phải trả:
  1. **Chi phí cấp phát & thu hồi đắt đỏ:** Xin cấp phát bộ nhớ cấp OS (`malloc`/native) tốn nhiều chu kỳ CPU hơn rất nhiều so với cấp phát đối tượng trên JVM TLAB (Thread-Local Allocation Buffer) vốn chỉ là dịch một con trỏ.
  2. **Khó kiểm soát giải phóng (Risk of Native OOM):** Direct Buffer không nằm trong Heap GC chính; chỉ một vỏ đối tượng nhỏ `DirectByteBuffer` nằm trên Heap, khi GC thu hồi vỏ này thì `Cleaner` mới giải phóng vùng nhớ native off-heap. Nếu Heap còn rộng nên GC chưa chạy, bộ nhớ native có thể tích tụ tới ngưỡng `-XX:MaxDirectMemorySize` hoặc gây OOM toàn container (`OutOfMemoryError: Direct buffer memory`).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ "Direct Buffer không thuộc quyền dọn của JVM nên vĩnh viễn không bao giờ tự giải phóng" (thực tế vẫn được giải phóng qua `Cleaner`/`PhantomReference`, chỉ là **không xác định thời điểm**, dễ chậm trễ khi Heap ít áp lực).
- **Điểm cộng:** Giải thích được nguyên nhân cốt lõi tại sao Heap Buffer tốn double-copy khi gọi OS syscall (GC có thể di chuyển địa chỉ mảng `byte[]` trong lúc OS thực hiện I/O, nên JNI phải pin hoặc copy sang vùng nhớ tạm không dịch chuyển), và biết đến mô hình **Buffer Pool (như Netty `PooledByteBufAllocator`)** hoặc **`Arena` + `MemorySegment` (JEP 454)** để giải quyết triệt để.

### Câu hỏi 3: So sánh chính xác sự khác biệt giữa `clear()`, `compact()`, và `rewind()`?
- **Mục đích của câu hỏi:** Kiểm tra độ chính xác khi lập trình giao thức mạng phân mảnh (TCP fragmentation / partial writes).
- **Giải thích / Trả lời:**
  - `rewind()`: Đưa `position = 0` và **giữ nguyên `limit`**, xóa `mark` — dùng để đọc lại hoặc gửi lại đúng khối dữ liệu vừa rồi (ví dụ ghi bản sao sang kênh thứ hai).
  - `clear()`: Đưa `position = 0` và `limit = capacity` — dùng khi buffer đã được tiêu thụ hết hoàn toàn và sẵn sàng ghi dữ liệu mới từ đầu (mọi dữ liệu cũ chưa đọc sẽ bị coi như mất hiệu lực).
  - `compact()`: Chép các byte **còn sót chưa đọc** từ khoảng `[position, limit)` dồn về đầu buffer `[0, remaining)`, đặt `position = remaining`, `limit = capacity` — dùng cực kỳ quan trọng khi xử lý TCP stream bị cắt giữa chừng (frame chưa đầy đủ hoặc ghi non-blocking còn dư byte chưa gửi hết).
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn `clear()` xóa sạch toàn bộ byte trong mảng về `0` (nó không xóa bộ nhớ, chỉ reset 2 biến con trỏ!).
- **Điểm cộng:** Đưa ra đúng tình huống thực tế của `compact()` khi parse một message TCP có header độ dài bị rớt qua hai gói tin `read()` liên tiếp.

### Câu hỏi 4: Lỗi `java.lang.NoSuchMethodError: java.nio.ByteBuffer.flip()Ljava/nio/ByteBuffer;` khi chạy ứng dụng xuất phát từ đâu?
- **Mục đích của câu hỏi:** Kiểm tra kinh nghiệm nâng cấp/cross-compile JDK thực chiến giữa Java 8 và Java 11+.
- **Giải thích / Trả lời:** Trước Java 9, `ByteBuffer` không ghi đè `flip()`, `clear()`, `rewind()`, `limit(int)`, `position(int)`, nên trình biên dịch tạo bytecode gọi chữ ký `java/nio/Buffer.flip()Ljava/nio/Buffer;`. Từ Java 9+, `ByteBuffer` ghi đè các hàm này với kiểu trả về đồng biến (covariant return type) là `ByteBuffer`. Nếu bạn biên dịch code trên JDK 11+ nhắm tới target `-source 8 -target 8` mà **quên cờ `--release 8`**, `javac` liên kết với thư viện chuẩn JDK 11+ và sinh ra bytecode tham chiếu `ByteBuffer.flip()Ljava/nio/ByteBuffer;`, dẫn đến nổ `NoSuchMethodError` nếu chạy trên JRE 8!
- **Sai lầm hay gặp (Điểm trừ):** Không biết lý do hoặc đổ lỗi cho file JAR bị hỏng ngẫu nhiên.
- **Điểm cộng:** Nêu đúng cách phòng tránh chuẩn trong Maven/Gradle: luôn cấu hình **`<maven.compiler.release>8</maven.compiler.release>`** (hoặc dùng `--release`) thay cho cặp `-source`/`-target` lỗi thời.

### Câu hỏi 5: Các phương thức `slice()`, `duplicate()`, và `asReadOnlyBuffer()` có sao chép dữ liệu mảng nền không?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về Zero-Copy View Buffers trong NIO.
- **Giải thích / Trả lời:** Không! Cả ba đều tạo một đối tượng `ByteBuffer` mới có bộ con trỏ (`position`, `limit`, `capacity`, `mark`) **độc lập**, nhưng **dùng chung mảng dữ liệu gốc (shared backing storage)** nên tốn chi phí $O(1)$ không copy bộ nhớ:
  - `duplicate()`: Góc nhìn song song toàn bộ buffer gốc; thay đổi nội dung qua bản copy cũng hiện trên bản gốc.
  - `slice()`: Tạo cửa sổ con chỉ nhìn vào đoạn `[position, limit)` hiện tại của buffer gốc (đánh số lại từ `0` tới `remaining`), rất tiện để chia một `ByteBuffer` lớn thành các khung thông điệp nhỏ.
  - `asReadOnlyBuffer()`: Giống `duplicate()` nhưng ném `ReadOnlyBufferException` nếu có lệnh ghi.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `duplicate()` hoặc `slice()` thực hiện deep copy mảng dữ liệu.
- **Điểm cộng:** Biết thêm từ Java 13+, `buffer.slice(int index, int length)` cho phép cắt trực tiếp theo tọa độ chỉ định mà không cần sửa `position`/`limit` của buffer cha!

---

## 6. Bài tập thực hành (Exercises)

1. **Theo dõi chuyển dịch 4 con trỏ:** Viết hàm `logState(String step, ByteBuffer buf)` in ra `position`, `limit`, `capacity`, `remaining()`. Khởi tạo `ByteBuffer.allocate(10)`, ghi 4 byte, gọi `flip()`, đọc 2 byte, gọi `compact()`, ghi thêm 3 byte rồi gọi `flip()` và in toàn bộ tiến trình để nắm vững cơ chế con trỏ.
2. **Thực hành TCP message chưa trọn gói với `compact()`:** Mô phỏng hai lần đọc chunk bị cắt ngang giữa một thông điệp `Length (4 bytes) + Payload` vào `ByteBuffer`. Nếu số byte trong buffer chưa đủ độ dài payload, dùng `compact()` để giữ lại phần đầu và đợi chunk thứ hai ghép nối tiếp.
3. **So sánh `slice()` vs `duplicate()`:** Tạo một `ByteBuffer` kích thước 16 byte, ghi `"HELLO_NIO_BUFFER"`, di chuyển tới vị trí `"NIO"`, gọi `slice()` và thử sửa byte đầu của slice xem `ByteBuffer` gốc có thay đổi theo không.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class Buffer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/Buffer.html)
- [Oracle JDK 21 Documentation: Class ByteBuffer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/ByteBuffer.html)
- Xem thêm: [NIO Overview](134-NIO-Overview.md), [Channel](137-Channel.md), [Selector](139-Selector.md), [Memory-Mapped File](141-Memory-Mapped-File.md)
