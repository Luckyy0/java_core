```yaml
Difficulty: Easy
Prerequisites:
  - 243-JVM-Diagnostics
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Low
Production Importance: Medium (Chữa cháy cấu hình trên Production)
Java Version:
  - Java 6+
```

# 248 - Chìa Khóa Hệ Thống (jinfo) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bạn khởi động một ứng dụng Java trên Server. App chạy được một lúc thì có dấu hiệu lạ. Bạn nghi ngờ lúc nãy mình gõ lệnh khởi động quên truyền tham số cấu hình bộ nhớ (`-Xmx`), hoặc quên bật cờ in Log GC (`-XX:+PrintGCDetails`).

Làm sao để biết chính xác JVM đang chạy với những tham số (flags) nào? Nếu thực sự quên bật cờ in Log GC, bạn có thể **bật nó lên ngay lập tức** mà không cần khởi động lại ứng dụng không?

Công cụ **`jinfo`** chính là chìa khóa giải quyết vấn đề này.

Kết thúc bài học, bạn sẽ biết cách xem cấu hình JVM Runtime và kỹ thuật thay đổi cờ động (Dynamic Flag Modification) mà không gây downtime.

---

## 2. Jinfo Cơ Bản: Khám Cấu Hình (View)

Lệnh `jinfo` cho phép bạn in ra hai thứ quan trọng nhất cấu thành nên môi trường chạy của Java:

### 1. In JVM Flags (Cờ khởi động)
```bash
# In ra tất cả các cờ JVM của tiến trình 12345
$ jinfo -flags 12345
# Hoặc thay bằng jcmd: $ jcmd 12345 VM.flags

# Kết quả:
Attaching to process ID 12345, please wait...
Debugger attached successfully.
VM Flags:
-XX:CICompilerCount=4 -XX:InitialHeapSize=536870912 -XX:MaxHeapSize=4294967296 
-XX:MaxNewSize=1431306240 -XX:MinHeapDeltaBytes=524288 -XX:NewSize=178782208 
-XX:OldSize=358088704 -XX:+UseCompressedClassPointers -XX:+UseCompressedOops 
-XX:+UseG1GC
```
*Lưu ý: Mặc dù bạn không truyền `-XX:+UseG1GC` lúc khởi động, nhưng nếu bạn đang dùng Java 11+, G1GC là mặc định. `jinfo` sẽ in ra mọi cờ (cả cờ bạn gán lẫn cờ mặc định do JVM tự tính toán dựa trên RAM của máy).*

### 2. In System Properties (Biến môi trường Java)
```bash
# In ra tất cả các System Properties (các biến gán bằng tham số -D, vd: -Dspring.profiles.active=prod)
$ jinfo -sysprops 12345
# Hoặc thay bằng jcmd: $ jcmd 12345 VM.system_properties
```

---

## 3. Quyền Năng Sửa Đổi Lúc Runtime (Manageable Flags)

Hầu hết các cờ JVM là **Read-only** (Chỉ đọc). Nếu bạn muốn đổi Heap size (`-Xmx`) hay đổi thuật toán GC (`UseZGC`), bạn BẮT BUỘC phải khởi động lại JVM.

Tuy nhiên, có một số lượng nhỏ các cờ được JVM đánh dấu là **Manageable (Có thể quản lý/sửa đổi)**. Với các cờ này, bạn có thể dùng `jinfo` để bật/tắt (Toggle) ngay trong lúc ứng dụng đang chạy, tác dụng tức thì!

### Làm sao biết cờ nào là Manageable?
Chạy lệnh sau trên OS (Linux/Mac) để liệt kê tất cả các cờ Manageable của phiên bản Java hiện tại:
```bash
$ java -XX:+PrintFlagsFinal -version | grep manageable
```

Các cờ Manageable phổ biến nhất bạn có thể đổi lúc runtime:
- `HeapDumpOnOutOfMemoryError` (Tự động dump Heap khi bị OOM)
- `HeapDumpPath` (Đường dẫn lưu file OOM Heap dump)
- `PrintGC` / `PrintGCDetails` (Bật/tắt in log GC - Hữu ích nhất khi cần debug đột xuất)

### Cách Bật / Tắt bằng jinfo:
```bash
# Bật cờ (Thêm dấu + đằng trước cờ)
$ jinfo -flag +HeapDumpOnOutOfMemoryError 12345

# Tắt cờ (Thêm dấu - đằng trước cờ)
$ jinfo -flag -PrintGCDetails 12345

# Gán giá trị (Dùng dấu =)
$ jinfo -flag HeapDumpPath=/tmp/oom_dump.hprof 12345
```

Tính năng thay đổi cờ Runtime này cực kỳ vô giá trên Production khi bạn đang đối mặt với một sự cố và cần JVM phun ra nhiều thông tin hơn (Log GC) để chẩn đoán, nhưng không thể khởi động lại app vì sẽ làm mất trạng thái lỗi.

---

## 4. Interview Questions

**1. [Thực Chiến] Một service Spring Boot trên Production đang bị rò rỉ bộ nhớ nghiêm trọng và nguy cơ sập (OOM) trong vài giờ tới. Bạn vào server và nhận ra team Ops khi deploy đã quên cấu hình lệnh xả Heap Dump. Làm sao để xả file Heap Dump TỰ ĐỘNG khi app sập mà KHÔNG được restart lại service?**
- **Giải thích**: Không được dùng lệnh `jmap -dump` vì thao tác này có thể làm app bị STW và treo luôn lập tức trước khi nó xả xong. Giải pháp chuẩn xác là bật tính năng bắt OOM tự động lúc runtime:
  - Bật cờ: `jinfo -flag +HeapDumpOnOutOfMemoryError <pid>`
  - Trỏ đường dẫn: `jinfo -flag HeapDumpPath=/var/log/heap.hprof <pid>`
Sau khi cấu hình xong, cứ để ứng dụng chạy bình thường. Khi nó đạt tới ngưỡng OOM, JVM sẽ tự động xả 1 file hprof hoàn hảo và exit an toàn.

**2. [Kiến Trúc] Lệnh `jinfo -flags <pid>` và `jcmd <pid> VM.flags` có chức năng tương đương nhau. Theo tài liệu của Oracle, đâu là lựa chọn được khuyến nghị và tại sao?**
- **Giải thích**: Oracle khuyến nghị sử dụng **`jcmd`**. Lý do:
  - `jinfo` (cũng như `jmap`, `jstack`) sử dụng công nghệ Attach API cũ, tạo một kết nối socket, đính kèm thẳng vào tiến trình JVM đang chạy. Điều này có độ rủi ro cao nếu JVM mục tiêu đang trong trạng thái lỗi nặng hoặc hết tài nguyên, có thể gây treo app (hang).
  - `jcmd` sử dụng cơ chế Diagnostic Command, gửi tín hiệu vào một hàng đợi an toàn. JVM mục tiêu sẽ xử lý tín hiệu này khi nó đến được một Safepoint (Điểm an toàn), giảm thiểu rủi ro làm crash ứng dụng đang chạy.

---

## 5. References & Cross References
- **See Also**: [244-jcmd.md](244-jcmd.md), [232-GC-Tuning.md](232-GC-Tuning.md)
