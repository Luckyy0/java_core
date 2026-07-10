```yaml
Difficulty: Medium
Prerequisites:
  - 209-JVM-Overview
  - 234-OutOfMemoryError
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Thường hỏi kinh nghiệm thực chiến production)
Production Importance: Extreme (Kỹ năng sinh tồn khi server có sự cố)
Java Version:
  - Java 8+ (HotSpot JVM)
```

# 243 - Đồ Nghề Khám Bệnh (JVM Diagnostics Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Khi ứng dụng Java chạy trên Production gặp sự cố: CPU 100%, RAM cạn kiệt OOM, Server treo cứng (Deadlock), bạn không thể bật IDE lên để Debug từng dòng code được. Bạn phải dùng **JVM Diagnostics Tools** (Bộ công cụ chẩn đoán JVM).

JDK cung cấp sẵn một "hộp đồ nghề" (nằm trong thư mục `bin` của JDK) cực kỳ mạnh mẽ để "khám bệnh" cho JVM đang chạy.

Kết thúc bài học, bạn sẽ nắm được bức tranh tổng quan về các công cụ này: `jps`, `jcmd`, `jstack`, `jmap`, `jstat`, `jinfo` và biết khi nào thì rút món đồ nghề nào ra để giải quyết sự cố.

---

## 2. JPS: Bác Sĩ Lấy Số (Java Process Status)

Trước khi khám bệnh, bạn phải biết "bệnh nhân" là ai. Máy chủ có thể chạy nhiều ứng dụng Java cùng lúc.

**`jps`** giống như lệnh `ps` của Linux nhưng chỉ hiển thị các tiến trình (process) Java. Nó trả về **PID (Process ID)** - con số quan trọng nhất để dùng các công cụ khác.

```bash
# Xem danh sách các PID Java đang chạy
$ jps
12345 MyApplication
12389 Jps

# Xem kèm tham số truyền vào JVM (rất hữu ích để phân biệt)
$ jps -v
12345 MyApplication -Xmx4g -XX:+UseG1GC ...
```

---

## 3. Bức Tranh Tổng Quan Các Công Cụ

Sau khi có PID (ví dụ: `12345`), tùy vào triệu chứng bệnh, bạn sẽ rút các công cụ sau:

### Triệu chứng 1: CPU 100% hoặc Server treo không phản hồi
**Vấn đề nghi ngờ:** Deadlock, Infinite Loop, Blocked Threads.
**Công cụ:** **`jstack`** (Thread Dump).
**Hành động:** Chụp lại toàn bộ trạng thái của tất cả các luồng (Thread) xem luồng nào đang chạy vòng lặp, luồng nào đang chờ khóa (lock). (Chi tiết ở bài 245).

### Triệu chứng 2: RAM tăng liên tục, Full GC liên tục, OOM
**Vấn đề nghi ngờ:** Memory Leak, tạo quá nhiều Object.
**Công cụ:** **`jmap`** (Heap Dump / Histogram).
**Hành động:** 
- `jmap -histo`: Đếm xem Class nào đang có nhiều object nhất trên RAM.
- `jmap -dump`: Đổ toàn bộ RAM ra 1 file để mở bằng công cụ phân tích (MAT). (Chi tiết bài 246).

### Triệu chứng 3: Ứng dụng chạy chậm, nghi ngờ do GC giật lag
**Vấn đề nghi ngờ:** Cấu hình GC chưa tốt, Young Gen quá nhỏ.
**Công cụ:** **`jstat`** (GC Statistics).
**Hành động:** Theo dõi trực tiếp (Live monitor) dung lượng từng vùng nhớ và tần suất GC mỗi giây mà không cần khởi động lại app. (Chi tiết bài 247).

### Triệu chứng 4: Cần xem/sửa cấu hình JVM lúc Runtime
**Vấn đề nghi ngờ:** Quên bật cờ (flag) nào đó khi khởi động.
**Công cụ:** **`jinfo`** (Configuration Info).
**Hành động:** Xem tất cả các cờ JVM. Thậm chí bật/tắt một số cờ (như cờ in GC Log) ngay lúc app đang chạy. (Chi tiết bài 248).

---

## 4. JCMD: Con Dao Gầm Thụy Sĩ (Swiss Army Knife)

Từ Java 8, Oracle khuyến cáo **NGỪNG SỬ DỤNG** các công cụ lẻ tẻ (`jstack`, `jmap`, `jstat`, `jinfo`) nếu có thể.

Thay vào đó, họ ra mắt **`jcmd`** — một công cụ duy nhất **bao gồm tính năng của tất cả các công cụ trên**, bảo mật hơn và ít gây ảnh hưởng tới performance của JVM hơn.

```bash
# Gửi lệnh lấy Thread Dump (thay cho jstack)
$ jcmd 12345 Thread.print

# Gửi lệnh lấy Heap Dump (thay cho jmap)
$ jcmd 12345 GC.heap_dump /tmp/heap.hprof

# Xem danh sách các lệnh jcmd hỗ trợ cho PID đó
$ jcmd 12345 help
```
*(Chi tiết về siêu công cụ này ở bài 244).*

---

## 5. Môi Trường Container (Docker/Kubernetes)

Ngày nay, app Java thường chạy trong Docker. Chạy các lệnh này có chút khó khăn vì JDK thường không được cài trong production image (chỉ có JRE).

**Cách giải quyết:**
1. **Dùng jcmd từ bên ngoài host** thông qua socket (phức tạp).
2. **Alpine base image:** Cài đặt package `openjdk17-jdk` (tốn dung lượng image).
3. **Copy nhặt (Multi-stage build):** Chỉ copy `jcmd`, `jps` từ image JDK sang image JRE.
4. **Sử dụng APM / JMX / JFR:** (AppDynamics, NewRelic, Java Flight Recorder) để thu thập dữ liệu tự động thay vì gõ lệnh manual. (Chi tiết bài 249).

---

## 6. Interview Questions

**1. [Thực Chiến] Server Linux đang báo CPU 100% cho tiến trình Java. Bạn chỉ có quyền SSH vào server. Hãy nêu các bước bạn dùng công cụ dòng lệnh để tìm ra đúng DÒNG CODE Java nào đang ăn CPU?**
- **Giải thích**: 
  - Bước 1: Tìm PID của Java bằng `jps`. Giả sử PID = 1234.
  - Bước 2: Dùng lệnh Linux `top -H -p 1234` để xem danh sách các Threads của tiến trình 1234. Tìm Thread ID (TID) đang ăn CPU cao nhất. Giả sử TID = 1250.
  - Bước 3: Đổi TID từ hệ thập phân (1250) sang hệ thập lục phân (Hex). `1250 -> 0x4E2`.
  - Bước 4: Lấy Thread Dump bằng `jstack 1234 > dump.txt` (Hoặc `jcmd 1234 Thread.print > dump.txt`).
  - Bước 5: Tìm kiếm chuỗi `nid=0x4e2` trong file `dump.txt`. Stack trace ngay bên dưới dòng đó chính là đoạn code đang gây vòng lặp / tính toán nặng làm tốn 100% CPU.

**2. [Kiến Trúc] Tại sao Oracle lại khuyên dùng `jcmd` thay cho `jmap`, `jstack`, `jinfo`? Điểm khác biệt cốt lõi trong cơ chế hoạt động là gì?**
- **Giải thích**: Các công cụ cũ (`jmap`, `jstack`) sử dụng cơ chế Dynamic Attach mechanism. Khi chạy, chúng inject một đoạn mã (thường là qua signal/socket) vào JVM mục tiêu để bắt JVM dừng lại (safepoint) và lấy dữ liệu. Quá trình này đôi khi gây treo (hang) JVM mục tiêu nếu JVM đang ở trạng thái không ổn định.
Ngược lại, `jcmd` giao tiếp với JVM mục tiêu thông qua một cơ chế an toàn hơn là **Diagnostic Command Framework** (cùng cơ chế với JMX). Nó gửi request dạng text tới JVM, JVM sẽ tự lên lịch thực thi lệnh (ví dụ: lấy thread dump) vào thời điểm an toàn nhất, giảm rủi ro treo hệ thống và bảo mật tốt hơn.

---

## 7. References & Cross References
- **See Also**: [244-jcmd.md](244-jcmd.md), [245-jstack.md](245-jstack.md), [246-jmap.md](246-jmap.md)
- **Official Tools Guide**: [JDK Mission Control and Diagnostic Tools](https://docs.oracle.com/en/java/javase/17/troubleshoot/diagnostic-tools.html)
