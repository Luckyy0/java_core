```yaml
Difficulty: Medium
Prerequisites:
  - 337-JVM-Memory-Areas
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: Extreme (Câu hỏi kinh điển về quản lý bộ nhớ)
Production Importance: Extreme (Khu vực xảy ra 99% lỗi bộ nhớ và nghẽn hiệu năng)
Java Version:
  - All versions
```

# 339 - Bãi Rác Khổng Lồ (Heap Area) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Heap Area (Vùng nhớ Heap) là trái tim vật lý của Java. Khi bạn phàn nàn "Java ngốn RAM quá", là bạn đang nói về Heap.
MỌI Object bạn tạo ra bằng từ khóa `new`, từ một cái String cỏn con đến một mảng 1 triệu phần tử, đều BẮT BUỘC phải nằm ở Heap. Không có ngoại lệ (trừ trường hợp cực hiếm của Escape Analysis).

Kết thúc bài học, bạn sẽ hiểu cấu trúc của Heap, cách JVM cấp phát bộ nhớ cho Heap bằng cờ `-Xms` và `-Xmx`, và tại sao Heap lại là "Bãi săn" của xe rác Garbage Collector.

---

## 2. Đặc Điểm Của Heap

1. **Dùng chung (Thread-shared):** Tất cả các Thread trong JVM đều xài chung 1 cái Heap. Nếu Thread A tạo 1 Object ở Heap, Thread B hoàn toàn có thể trỏ tới và sửa Data của Object đó -> Gây lỗi Race Condition. Đó là lý do bạn phải dùng `synchronized` để bảo vệ các Object trên Heap.
2. **Kích thước thay đổi được:** Heap có thể phình to hoặc thu nhỏ tùy theo lượng Object đang sống.
3. **Tuổi thọ của Object:** Object sống trên Heap không tự biến mất khi hàm kết thúc (Khác với Stack). Nó chỉ bị tiêu diệt khi **Garbage Collector (GC)** đi dọn dẹp.

---

## 3. Cấu Trúc Bãi Săn (Young & Old Generation)

Để dọn rác cho nhanh, thuật toán Garbage Collector chia Heap ra làm 2 Phân khu chính (Sẽ học cực sâu ở Bài 349):

- **Young Generation (Khu Trẻ):** Nơi các Object vừa mới được đẻ ra (`new`) sẽ nằm ở đây. Khu vực này dọn rác cực kỳ thường xuyên và nhanh.
- **Old Generation (Khu Già / Tenured):** Các Object sống dai (Sống sót qua nhiều đợt quét rác ở Khu Trẻ) sẽ được thăng cấp chuyển sang Khu Già. Việc quét rác ở đây tốn rất nhiều thời gian và gây "Đứng hình" (Stop-The-World) toàn bộ ứng dụng.

*Lưu ý:* Trước Java 8, Heap có khu thứ 3 là PermGen (Chứa Class). Từ Java 8, PermGen bị đuổi khỏi Heap sang Native Memory (Metaspace). Tuy nhiên, **String Pool** (Hồ chứa chuỗi) lại bị di dời TỪ PermGen XUỐNG Heap. (Nên hiện nay String nằm trong Heap).

---

## 4. Tùy Chỉnh Kích Thước Heap (-Xms và -Xmx)

Mặc định, JVM tự bói toán dung lượng Heap (Thường lấy 1/4 tổng RAM vật lý làm Max Heap). Nhưng trên Production, Lập trình viên LUÔN LUÔN phải tự cấu hình lại thông qua 2 lá cờ (Flags) thần thánh khi chạy lệnh `java`:

- `-Xms` (Memory Start): Kích thước Heap ban đầu khi JVM vừa bật lên.
- `-Xmx` (Memory Max): Kích thước Heap TỐI ĐA được phép phình ra.

Ví dụ: Chạy Spring Boot cấp RAM khởi điểm 512MB, tối đa 2GB:
`java -Xms512m -Xmx2g -jar myapp.jar`

**Lỗi Tử Thần:** Nếu chương trình sinh ra Object quá nhanh (Ví dụ Export Excel 1 triệu dòng), đầy 2GB, mà GC quét không kịp (Hoặc Object bị giữ chặt không cho xóa). JVM sẽ ném ra lỗi **`java.lang.OutOfMemoryError: Java heap space`** và sập ngay lập tức.

---

## 5. Interview Questions

**1. [Vận hành] Khi cấu hình Production, các DevOps giỏi thường set thông số `-Xms` BẰNG ĐÚNG với `-Xmx` (Ví dụ: `-Xms4g -Xmx4g`). Tại sao họ lại làm vậy? Chẳng phải để JVM tự phình to từ từ sẽ tiết kiệm RAM cho Hệ điều hành hơn sao?**
- **Giải thích**: 
Đúng là để nó tự phình to sẽ tiết kiệm RAM ở thời điểm ban đầu. Nhưng đổi lại, mỗi lần Heap bị đầy và cần "Phình to" (Resizing), JVM phải xin hệ điều hành cấp thêm RAM, cập nhật lại bảng tham chiếu bộ nhớ. Quá trình Resizing này tốn rất nhiều CPU và gây ra những pha "Giật lag" (Latency Spikes) tồi tệ cho người dùng lúc ứng dụng đang chịu tải cao.
Trên Production Server chuyên dụng, cái Server đó vốn dĩ sinh ra CHỈ ĐỂ CHẠY JAVA. Không có lý do gì phải "tiết kiệm RAM" nhường cho ứng dụng khác cả. Do đó, người ta set `-Xms = -Xmx` để JVM **Xí phần (Pre-allocate)** toàn bộ RAM ngay từ giây phút khởi động. Ứng dụng sẽ chạy với hiệu năng tối đa, mượt mà và không bao giờ bị lag do phải Resize Heap.

**2. [Code] String Pool nằm ở đâu trong JVM (Java 8+)? Nếu tôi gọi lệnh `for (int i=0; i<1_000_000; i++) { ("A" + i).intern(); }`, tôi sẽ bị tràn bộ nhớ ở Metaspace hay ở Heap?**
- **Giải thích**: 
Trước Java 7, String Pool nằm trong PermGen (Method Area). Việc tạo String điên cuồng sẽ làm tràn PermGen.
Từ Java 7 trở đi (Bao gồm Java 8+), Oracle đã **Dời String Pool sang Heap Area**.
Do đó, nếu bạn gọi lệnh `.intern()` liên tục 1 triệu lần để ép các String mới vào String Pool, bạn sẽ bị tràn Heap, và nhận được lỗi `OutOfMemoryError: Java heap space`. Việc dời String Pool sang Heap giúp nó được dọn dẹp rác (Garbage Collected) thường xuyên và hiệu quả hơn so với nằm ở PermGen.

---

## 6. References & Cross References
- **See Also**: [349-Generational-GC.md](349-Generational-GC.md) (Chi tiết Young/Old Gen), [338-Method-Area.md](338-Method-Area.md).
- **Concept**: OutOfMemoryError, Heap Sizing, Stop-The-World, Memory Leak.
