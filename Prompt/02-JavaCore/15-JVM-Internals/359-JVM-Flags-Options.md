```yaml
Difficulty: Medium
Prerequisites:
  - 358-GC-Tuning-Basics
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: High (Bắt buộc phải thuộc một số cờ cơ bản)
Production Importance: Extreme (Kỹ năng tối thiểu của người Deploy Java)
Java Version:
  - All versions
```

# 359 - Ngôn Ngữ Của Cờ (JVM Flags & Options) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Để điều khiển cỗ máy khổng lồ JVM, bạn không thể dùng code Java bên trong. Bạn phải ra lệnh cho nó từ BÊN NGOÀI, ngay tại thời điểm bạn gõ lệnh `java -jar`. Các mệnh lệnh này được gọi là **Flags (Cờ)** hoặc Options.

Có hàng ngàn cái cờ khác nhau, nếu không hiểu cú pháp, bạn sẽ thấy nó là một mớ bòng bong `-X`, `-XX`, `+`, `-`.
Kết thúc bài học, bạn sẽ nắm được ngữ pháp của các Cờ JVM, và bỏ túi bộ Cờ "Cứu mạng" phải có trên mọi Server Production.

---

## 2. Phân Loại 3 Cấp Độ Cờ JVM

Các cờ được chia làm 3 loại, dựa vào độ "Liều lĩnh" của chúng:

**Loại 1: Standard Options (Cờ chuẩn mực)**
- Dấu hiệu: Bắt đầu bằng 1 dấu trừ `-` và một chữ thường (Ví dụ: `-cp`, `-version`, `-help`, `-server`).
- Đặc điểm: Đây là các cờ an toàn nhất, được đảm bảo hỗ trợ MÃI MÃI trên mọi phiên bản Java và mọi nhà cung cấp JVM (Oracle, IBM, Azul).

**Loại 2: Non-Standard Options (Cờ không chuẩn mực)**
- Dấu hiệu: Bắt đầu bằng chữ `-X` (Ví dụ: `-Xms`, `-Xmx`, `-Xss`).
- Đặc điểm: Thường dùng để cấu hình Bộ nhớ. Gọi là "Không chuẩn" vì Oracle không hứa sẽ giữ chúng mãi mãi, nhưng thực tế thì chúng đã trở thành huyền thoại bất tử và được xài khắp mọi nơi.

**Loại 3: Advanced Options (Cờ nâng cao / Nguy hiểm)**
- Dấu hiệu: Bắt đầu bằng chữ `-XX` (Ví dụ: `-XX:+UseG1GC`, `-XX:MaxMetaspaceSize`).
- Đặc điểm: Đây là các cờ can thiệp SÂU vào lõi của JVM. Nó có thể thay đổi tùy phiên bản (Ví dụ cờ của Java 8 có thể bị lỗi văng App nếu chạy trên Java 11).

---

## 3. Cú Pháp Của Cờ `-XX` (Boolean vs Value)

Đây là chỗ nhiều người bối rối nhất. Cờ `-XX` có 2 kiểu viết:

**Kiểu 1: Cờ Boolean (Bật / Tắt)**
Dùng để Kích hoạt (Enable) hoặc Vô hiệu hóa (Disable) một tính năng.
- Cú pháp KÍCH HOẠT: Có dấu **`+`**. (Ví dụ: `-XX:+UseG1GC` -> Bật G1 GC. `-XX:+PrintGCDetails` -> Bật in Log GC).
- Cú pháp VÔ HIỆU HÓA: Có dấu **`-`**. (Ví dụ: `-XX:-UseParallelGC` -> Tắt Parallel GC. `-XX:-DisableExplicitGC` -> Tắt hàm System.gc).

**Kiểu 2: Cờ Gán Giá Trị (Key-Value)**
Dùng để gán một con số hoặc chuỗi.
- Cú pháp: Có dấu **`=`** ở giữa. (Ví dụ: `-XX:MaxGCPauseMillis=200`, `-XX:NewRatio=2`).
- Ký hiệu dung lượng: `k` (Kilo), `m` (Mega), `g` (Giga). Viết hoa viết thường đều được. (Ví dụ `256m`, `2g`).

---

## 4. Bộ Cờ Trấn Phái Dành Cho Production

Đừng bao giờ khởi động một Server Spring Boot trên Production chỉ với lệnh `java -jar app.jar`. Hãy trang bị tối thiểu bộ giáp sau:

**1. Bơm Máu (Bộ nhớ):**
`-Xms4g -Xmx4g` (Cố định Heap để tránh giật lag do Resize).
`-XX:MaxMetaspaceSize=256m` (Khóa Metaspace tránh OOM HĐH).

**2. Lựa Chọn Vũ Khí (GC):**
`-XX:+UseG1GC` (Dùng G1 cho độ trễ thấp).

**3. Mở Mắt (Ghi Log - Trên Java 8):**
`-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/var/log/app/gc.log` (Ghi lại mọi hoạt động của GC ra file để sau này có cái mà Debug).
*(Từ Java 9 trở đi, hệ thống Log thay đổi, dùng cờ: `-Xlog:gc*:file=/var/log/app/gc.log`)*

**4. Cứu Sinh (OOM Heap Dump):**
`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/app/`
Đây là CỜ QUAN TRỌNG NHẤT THẾ GIỚI. Nếu không có nó, khi App chết vì OOM, mọi bằng chứng trên RAM sẽ bốc hơi. Có cờ này, trước khi chết, JVM sẽ kịp "Chụp ảnh" (Dump) lại toàn bộ dung lượng RAM 4GB lưu ra ổ cứng thành 1 file `.hprof`. Bạn lấy file đó về phân tích sẽ biết chính xác dòng code nào gây rò rỉ bộ nhớ.

---

## 5. Interview Questions

**1. [Vận hành] Khi tôi khai báo `-Xms4g -Xmx4g`, liệu Server Java của tôi có chắc chắn không bao giờ vượt quá 4GB RAM của Hệ điều hành không?**
- **Giải thích**: 
Hoàn toàn SAI LẦM. 
`-Xmx4g` CHỈ GIỚI HẠN VÙNG NHỚ HEAP AREA. Nó KHÔNG giới hạn tổng lượng RAM mà JVM Process sử dụng của Hệ điều hành (Resident Set Size - RSS).
Tổng RAM của JVM = Heap Area (4GB) + Metaspace (Cấu hình riêng) + Code Cache (Của JIT Compiler) + JVM Stacks (Của hàng ngàn Threads) + Direct Memory/Native Memory.
Do đó, nếu bạn cấu hình Heap là 4GB, ứng dụng Java của bạn thực tế có thể ngốn 5GB - 6GB RAM của hệ điều hành. Nếu bạn chạy trên Docker Container cấp đúng 4GB RAM, HĐH Linux sẽ kích hoạt OOM Killer Bắn Chết Container của bạn ngay lập tức! (Rule of thumb: Luôn chừa cho HĐH ít nhất 20-30% RAM ngoài Heap).

---

## 6. References & Cross References
- **See Also**: [358-GC-Tuning-Basics.md](358-GC-Tuning-Basics.md), [364-OutOfMemoryError-Analysis.md](364-OutOfMemoryError-Analysis.md).
- **Concept**: JVM Options, Boolean Flags, HeapDumpOnOutOfMemoryError.
