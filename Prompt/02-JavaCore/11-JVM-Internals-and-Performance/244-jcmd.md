```yaml
Difficulty: Medium
Prerequisites:
  - 243-JVM-Diagnostics
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Biết dùng jcmd là điểm cộng cực lớn cho độ "pro")
Production Importance: Extreme (Công cụ chuẩn mực để khám bệnh JVM từ Java 8+)
Java Version:
  - Java 8+ (HotSpot JVM)
```

# 244 - Quyền Trượng Chỉ Huy (jcmd) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu bạn chỉ được phép mang **ĐÚNG MỘT CÔNG CỤ** lên server Production để cứu hộ một ứng dụng Java đang ngắc ngoải, hãy mang **`jcmd`**.

Oracle giới thiệu `jcmd` từ Java 8 với mục tiêu thay thế toàn bộ bộ công cụ cũ (`jstack`, `jmap`, `jstat`, `jinfo`). Nó an toàn hơn, nhẹ hơn, và giao tiếp trực tiếp với JVM qua một kênh đặc biệt (Diagnostic Command Framework).

Kết thúc bài học, bạn sẽ thuộc lòng các cú pháp `jcmd` quan trọng nhất để lấy Thread Dump, Heap Dump, kích hoạt GC, và xem cấu hình JVM.

---

## 2. Cú Pháp Cơ Bản

Cú pháp chuẩn của `jcmd`:
```bash
jcmd <PID_hoặc_Tên_App> <Command> [Options]
```
*Mẹo: Nếu bạn chạy `jcmd` không tham số, nó hoạt động y hệt lệnh `jps` — liệt kê tất cả Java PIDs.*

Để biết một JVM cụ thể hỗ trợ những lệnh gì (tùy version Java mà các lệnh có thể khác nhau):
```bash
$ jcmd 12345 help
12345:
The following commands are available:
JFR.stop
JFR.start
JFR.dump
JFR.check
VM.native_memory
VM.classloader_stats
Thread.print
GC.class_histogram
GC.heap_dump
GC.run
VM.uptime
VM.flags
VM.system_properties
VM.version
help
```

---

## 3. Top 5 Lệnh Trấn Phái Của jcmd

### 1. `Thread.print` (Thay thế jstack)
Lấy Thread Dump (toàn bộ trạng thái các luồng) để tìm Deadlock hoặc vòng lặp vô hạn gây 100% CPU.
```bash
# In ra màn hình
$ jcmd 12345 Thread.print

# Lưu vào file (Khuyên dùng)
$ jcmd 12345 Thread.print > /tmp/thread-dump.txt
```

### 2. `GC.heap_dump` (Thay thế jmap -dump)
Lấy Heap Dump (chụp ảnh toàn bộ bộ nhớ RAM) để tìm Memory Leak hoặc nguyên nhân OOM.
**Cảnh báo:** Lệnh này sẽ làm ứng dụng STW (đứng hình) vài giây đến vài phút tùy dung lượng RAM! Cực kỳ cẩn thận trên Production.
```bash
# Lưu file heap dump (.hprof)
$ jcmd 12345 GC.heap_dump /tmp/heapdump.hprof
```

### 3. `GC.class_histogram` (Thay thế jmap -histo)
Xem thống kê nhanh về số lượng Object đang có trên RAM mà **KHÔNG CẦN** lấy file Heap Dump khổng lồ.
```bash
$ jcmd 12345 GC.class_histogram

# Kết quả:
# num     #instances         #bytes  class name (module)
#-------------------------------------------------------
#   1:        123456       15000000  [B (java.base@17)
#   2:         50000        1200000  java.lang.String (java.base@17)
#   3:         10000         320000  com.example.MyEntity
```

### 4. `VM.flags` (Thay thế jinfo)
In ra toàn bộ các cờ (flags) JVM đang chạy. Rất hữu ích để kiểm tra xem flag bạn set ở file config (`-Xmx`, `-XX:+UseG1GC`) có thực sự ăn vào JVM chưa.
```bash
$ jcmd 12345 VM.flags
```

### 5. `GC.run`
Yêu cầu JVM thực hiện Full GC ngay lập tức (Giống như gọi `System.gc()`). Dùng để ép dọn rác trước khi lấy heap dump nếu bạn chỉ muốn xem các object "sống dai".
```bash
$ jcmd 12345 GC.run
```

---

## 4. Quản Lý JFR (Java Flight Recorder)

JFR (Bài 249) là công cụ ghi hình "hộp đen" cực mạnh của JVM. Jcmd là công cụ điều khiển JFR lý tưởng:
```bash
# Bắt đầu ghi hình trong 60 giây, lưu vào file
$ jcmd 12345 JFR.start duration=60s filename=/tmp/myrecording.jfr

# Kiểm tra trạng thái ghi hình
$ jcmd 12345 JFR.check

# Đổ dữ liệu đang ghi ra file (mà không dừng ghi hình)
$ jcmd 12345 JFR.dump filename=/tmp/dump_now.jfr
```

---

## 5. Interview Questions

**1. [Kiến Trúc] So sánh sự khác nhau về cơ chế hoạt động của `jcmd <pid> Thread.print` và lệnh `jstack <pid>` truyền thống?**
- **Giải thích**: 
  - `jstack` dùng cơ chế **Dynamic Attach API**. Nó tạo một kết nối Socket/Signal tới JVM mục tiêu, bơm một thread nhỏ vào JVM đó để ép nó thực hiện STW (safepoint) và lấy dữ liệu. Quá trình này có thể làm crash JVM mục tiêu nếu nó đang bị treo nặng.
  - `jcmd` dùng **Diagnostic Command Framework**. Nó gửi một message thuần văn bản (qua một unix domain socket / pipe riêng biệt) vào hàng đợi lệnh nội bộ của JVM mục tiêu. JVM mục tiêu sẽ TỰ MÌNH đọc lệnh, tự lên lịch tới safepoint an toàn, và trả dữ liệu về. Cách của `jcmd` an toàn, ít xâm lấn và ít rủi ro sập app hơn.

**2. [Thực Chiến] App của bạn đang bị rò rỉ bộ nhớ (memory leak). Nhưng nó đang giữ tới 16GB RAM. Nếu bạn dùng lệnh `jcmd <pid> GC.heap_dump`, điều tồi tệ gì có thể xảy ra trên hệ thống Production? Đâu là giải pháp thay thế tạm thời?**
- **Giải thích**: Điều tồi tệ là: (1) Quá trình ghi 16GB RAM ra ổ cứng sẽ mất rất lâu (có thể vài phút), trong lúc đó JVM bị **STW hoàn toàn**, app không phục vụ được request nào, gây rớt downtime. (2) Ổ cứng có thể hết dung lượng (Disk Full) dẫn tới server sập.
Giải pháp thay thế tạm thời: Thay vì dump toàn bộ 16GB ra file, sử dụng lệnh **`jcmd <pid> GC.class_histogram`**. Lệnh này chỉ duyệt qua heap và đếm số lượng class/object (tạo ra text output vài KB), tốn rất ít thời gian STW, mà vẫn đủ để bạn nhìn thấy Class nào đang phình to bất thường (ví dụ: thấy 10 triệu object `UserSession`).

---

## 6. References & Cross References
- **See Also**: [243-JVM-Diagnostics.md](243-JVM-Diagnostics.md), [249-JFR.md](249-JFR.md)
- **Official Docs**: [jcmd Utility](https://docs.oracle.com/en/java/javase/17/docs/specs/man/jcmd.html)
