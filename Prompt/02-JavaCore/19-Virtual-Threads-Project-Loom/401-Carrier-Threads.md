```yaml
Difficulty: Hard
Prerequisites:
  - 400-Virtual-Threads
  - 125-ForkJoinPool
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Kiến thức lõi JVM)
Interview Frequency: High (Câu hỏi sâu về cơ chế hoạt động của Virtual Thread)
Production Importance: High (Tránh lỗi Pinning)
Java Version:
  - Java 21+
```

# 401 - Những Kẻ Cõng Lưng (Carrier Threads & Pinning) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Virtual Thread chỉ là một cấu trúc dữ liệu trên Heap. Bản thân nó KHÔNG THỂ thực thi bất kỳ dòng code máy nào trên CPU. Để thực sự chạy lệnh, một Virtual Thread phải "bám" vào một Platform Thread (Luồng Nền Tảng) và nhờ nó chạy hộ.

Platform Thread bị bám vào đó được gọi là **Carrier Thread (Luồng Phu Khuân Vác)**.

Kết thúc bài học, bạn sẽ hiểu cơ chế Mount/Unmount (Cưỡi lên / Nhảy xuống) giữa Virtual Thread và Carrier Thread, và hiện tượng "Luồng Ảo Bị Ghim" (Pinning) — cơn ác mộng lớn nhất khi dùng Project Loom.

---

## 2. Cơ Chế Mount và Unmount (Mounting & Unmounting)

**Carrier Thread** thực chất là các Platform Thread nằm trong một `ForkJoinPool` ẩn do JVM quản lý (gọi là *Virtual Thread Scheduler*). Số lượng Carrier Thread thường bằng số Core CPU (Ví dụ: CPU 8 nhân -> Có 8 Carrier Threads).

**Quy trình hoạt động (Mount/Unmount):**
1. Bạn có 1.000.000 Virtual Threads (VTs).
2. **Mount (Cưỡi lên):** JVM chọn VT #1, copy dữ liệu Stack của nó từ Heap dán lên Stack của Carrier Thread A. VT #1 bây giờ đang mượn Carrier Thread A để chạy các lệnh `System.out.println` hoặc tính toán.
3. **Blocking Operation:** VT #1 gặp lệnh `Thread.sleep(1s)` hoặc `jdbc.executeQuery()`. Nó biết nó sắp phải đợi (Block).
4. **Unmount (Nhảy xuống):** Trái tim của Loom nằm ở đây. Thay vì để Carrier Thread A ngủ (như mô hình cũ), JVM tự động đóng gói trạng thái của VT #1, cất nó lại vào Heap. 
5. Carrier Thread A bây giờ TRỐNG RỖNG. Nó quay lại `ForkJoinPool` và lập tức **Mount** VT #2 lên để chạy tiếp.
6. Khi Database trả kết quả, Hệ điều hành báo cho JVM. JVM tìm lại VT #1 trên Heap, và **Mount** nó lên một Carrier Thread bất kỳ đang rảnh (Có thể là Carrier B, không nhất thiết phải là A) để chạy tiếp phần còn lại của code.

**Nhờ cơ chế này, chỉ cần 8 Carrier Threads (8 OS Threads), JVM có thể luân phiên chạy 1.000.000 Virtual Threads mà CPU không bao giờ bị Block.**

---

## 3. Cơn Ác Mộng: Pinned Threads (Luồng Bị Ghim)

Cơ chế Unmount nghe rất kỳ diệu, nhưng nó CÓ THỂ BỊ TẮC NGHẼN. Có những tình huống mà Virtual Thread ĐANG MƯỢN Carrier Thread, gặp lệnh I/O (Blocking), nhưng nó KHÔNG THỂ nhảy xuống (Unmount) được.
Nó bị "Ghim" chặt vào Carrier Thread. Khi nó ngủ, Carrier Thread BỊ NGỦ THEO. Hiện tượng này gọi là **Pinning (Ghim luồng)**.

Nếu máy bạn có 8 Carrier Threads, và bạn có 8 Virtual Threads cùng lúc gọi Database nhưng bị Pinning, TOÀN BỘ 8 CARRIER THREAD đều ngủ. 999.992 Virtual Threads còn lại sẽ CHẾT ĐỨNG vì không còn Carrier Thread nào rảnh để chạy! Ứng dụng sập.

**Hai nguyên nhân Gây Ra Pinning trong Java 21:**

**1. Khối `synchronized` (Kẻ thù số 1)**
Nếu một Virtual Thread đang chạy bên trong một khối `synchronized` hoặc gọi một hàm `synchronized`, nó **SẼ BỊ GHIM** vào Carrier Thread.
*Giải pháp:* Thay thế TẤT CẢ các khối `synchronized` bằng `ReentrantLock`. Project Loom hiểu `ReentrantLock` và có thể Unmount hoàn hảo. (Mặc dù Oracle hứa sẽ sửa vụ `synchronized` trong Java 23/24, nhưng ở Java 21 nó vẫn bị Pin).

**2. Gọi hàm Native (JNI)**
Nếu Virtual Thread đang chạy một hàm Native (C/C++ qua JNI, xem Bài 391), nó không thể Unmount được vì JVM không kiểm soát được Native Stack của C.
*Giải pháp:* Tránh gọi JNI dài hạn (long-running) trong Virtual Thread. Hoặc bao bọc nó bằng Platform Thread truyền thống.

---

## 4. Bác Sĩ Chẩn Đoán: Phát Hiện Lỗi Pinning

Làm sao để biết code cũ của dự án có chứa `synchronized` gây Pinning hay không?
Hãy thêm cờ (flag) này vào lúc khởi động JVM:
`-Djdk.tracePinnedThreads=full` (Hoặc `=short`).

Mỗi khi một Virtual Thread bị Pin và kéo theo Carrier Thread ngủ, JVM sẽ in ra log (Stack Trace) chỉ đích danh dòng code nào chứa `synchronized` gây ra vụ việc.
Bạn chỉ cần mở code ra và refactor nó sang `ReentrantLock`. Rất nhiều thư viện như HikariCP, MySQL Driver, Hibernate đã phải refactor hàng ngàn dòng code trong nội bộ của họ để loại bỏ `synchronized` đón đầu Loom.

---

## 5. Interview Questions

**1. [Bản Chất] Tôi có một đoạn code thực hiện vòng lặp `while(true)` và tính toán số nguyên tố (Tính toán thuần túy, 100% CPU bound, không gọi I/O hay Sleep). Nếu tôi chạy nó trên Virtual Thread, nó có Unmount được không?**
- **Giải thích**: 
KHÔNG! Virtual Thread của Java (Tính đến Java 21) là mô hình **Non-preemptive scheduling (Lập lịch không ưu tiên/Hợp tác)**. 
Nghĩa là JVM không tự động ngắt (kick) một Virtual Thread ra khỏi Carrier Thread giữa chừng nếu nó đang chạy tính toán CPU. Virtual Thread CHỈ Unmount khi nó chủ động gọi các hàm Blocking I/O (Network, File, Sleep, Lock).
Hậu quả: Nếu bạn chạy 8 Virtual Thread tính toán vòng lặp vô hạn trên CPU 8 nhân, chúng sẽ chiếm trọn 8 Carrier Threads. Các Virtual Thread khác sẽ bị chết đói (Starvation).
**Kết luận:** Virtual Threads CHỈ thiết kế cho tác vụ **I/O Bound** (Gọi API, gọi DB). Tuyệt đối KHÔNG dùng Virtual Thread cho tác vụ **CPU Bound** (Nén file, mã hóa, tính số Pi).

---

## 6. References & Cross References
- **See Also**: [400-Virtual-Threads.md](400-Virtual-Threads.md), [112-ReentrantLock.md](112-ReentrantLock.md).
- **Concept**: Carrier Thread, Mounting/Unmounting, Pinning, Pinned Thread, ReentrantLock vs Synchronized, Non-preemptive scheduling.
