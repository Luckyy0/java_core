```yaml
Difficulty: Hard
Prerequisites:
  - 407-CPU-Cache
  - Hiểu về Volatile (Bài 108)
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Bản chất phần cứng)
Interview Frequency: Low (Phỏng vấn High-Performance System)
Production Importance: High (Giải thích hiện tượng chậm đột ngột trong Multi-threading)
Java Version:
  - Java 8+ (@Contended)
```

# 408 - Láng Giềng Kém Vui (Cache Line & False Sharing) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 407, chúng ta đã nhắc đến khái niệm **Cache Line (Đường băng bộ đệm)**. Nó là đơn vị trung chuyển nhỏ nhất giữa RAM và CPU Cache, thường có kích thước **64 Bytes**.

Nghĩa là, dù bạn chỉ yêu cầu CPU đọc một biến `boolean` (1 byte), CPU cũng phải xúc cả một "Xẻng" 64 bytes mang lên L1 Cache. 63 bytes còn lại là những biến ngẫu nhiên nằm cạnh biến `boolean` đó trên thanh RAM (Hàng xóm láng giềng).

Điều này rất tuyệt nếu hàng xóm là anh em một nhà (Ví dụ: Các phần tử tiếp theo của mảng). Nhưng nó sẽ tạo ra một cơn ác mộng kinh hoàng trong Lập trình Đa Luồng mang tên **False Sharing (Chia sẻ sai)**.

Kết thúc bài học, bạn sẽ hiểu rõ nguyên lý của False Sharing, tại sao nó làm giảm hiệu năng đa luồng xuống ngang bằng đơn luồng, và cách giải quyết bằng Annotation `@Contended`.

---

## 2. False Sharing Là Gì?

**Tình huống:** Bạn có một class lưu điểm số cho 2 Thread chạy song song:
```java
public class ScoreBoard {
    public volatile long thread1Score; // Nằm ở byte 0-7
    public volatile long thread2Score; // Nằm ở byte 8-15
}
```

**Kịch bản tử thần:**
1. Object `ScoreBoard` nằm trên RAM. `thread1Score` và `thread2Score` nằm SÁT RẠT NHAU, tổng cộng 16 bytes.
2. Cả 2 biến này nằm trọn trong **CÙNG 1 Cache Line (64 Bytes)**.
3. Thread 1 (Chạy trên CPU Core 1) muốn tăng `thread1Score`. Nó kéo nguyên Cache Line 64 bytes lên L1 Cache của Core 1.
4. Thread 2 (Chạy trên CPU Core 2) muốn tăng `thread2Score`. Nó CŨNG kéo nguyên Cache Line 64 bytes đó lên L1 Cache của Core 2.

*Mọi chuyện vẫn bình thường cho đến khi có sự thay đổi:*
5. Core 1 tăng `thread1Score = 1`. Vì biến này là `volatile`, Core 1 phải báo cho toàn thế giới biết nó đã thay đổi dữ liệu.
6. CPU dùng giao thức Cache Coherence (MESI) để broadcast tín hiệu: "Ê các Core khác, cái Cache Line chứa biến `thread1Score` đã bị cũ (Invalid) rồi nhé!".
7. Core 2 nhận được tín hiệu, nó buộc phải XÓA TOÀN BỘ cái Cache Line của nó đi. Mặc dù Core 2 chỉ quan tâm đến `thread2Score` (biến này không hề thay đổi), nhưng vì 2 biến nằm chung nhà (chung Cache Line), cháy nhà hàng xóm vạ lây mình!
8. Khi Core 2 muốn tăng `thread2Score`, nó nhận ra Cache Line đã bị xóa. Nó phải ĐI BỘ RA RAM (100ns) để kéo cái Cache Line mới về.
9. Sau khi Core 2 tăng `thread2Score = 1`, nó lại broadcast tín hiệu, ép Core 1 xóa Cache Line. Core 1 lại phải ra RAM tải về!

Hai luồng, thao tác trên 2 biến KHÁC NHAU, hoàn toàn ĐỘC LẬP, không bị lock. Nhưng vì chúng nằm quá gần nhau (chung Cache Line), chúng liên tục đánh nhau đập vỡ Cache của đối phương. Hiện tượng này gọi là **False Sharing (Chia sẻ giả)**. Hệ thống lúc này chậm hơn cả chạy 1 luồng!

---

## 3. Cách Khắc Phục: Cache Line Padding

Để ngăn chặn 2 biến nằm chung 1 Cache Line, ta phải nhét thêm "Khoảng cách" (Padding) ở giữa chúng, sao cho tổng khoảng cách >= 64 bytes.

**Cách "Cổ đại" (Trước Java 8): Nhét biến vô nghĩa**
```java
public class ScoreBoard {
    public volatile long thread1Score;
    
    // Nhét 7 biến long = 7 * 8 = 56 bytes.
    // Cộng với thread1Score (8 bytes) = 64 bytes.
    // Đảm bảo thread2Score bị đẩy sang Cache Line tiếp theo!
    private long p1, p2, p3, p4, p5, p6, p7;
    
    public volatile long thread2Score;
}
```
Nhược điểm: Rất xấu, khó bảo trì, và đôi khi JVM thông minh quá sẽ tự động tối ưu hóa (Optimize out) các biến rác này đi!

**Cách "Hiện đại" (Từ Java 8): `@Contended`**
Java 8 giới thiệu Annotation `@sun.misc.Contended` (Java 9+ đổi thành `@jdk.internal.vm.annotation.Contended`).

```java
public class ScoreBoard {
    @Contended
    public volatile long thread1Score;
    
    @Contended
    public volatile long thread2Score;
}
```
Khi JVM khởi động (cần thêm cờ `-XX:-RestrictContended`), nó thấy annotation này, nó sẽ TỰ ĐỘNG chèn 128 bytes trống vào giữa 2 biến ở cấp độ bộ nhớ. Hai biến này chắc chắn nằm ở 2 Cache Line khác biệt xa tít mù tắp. False Sharing bị tiêu diệt hoàn toàn.

---

## 4. Bằng Chứng Sống: Lõi Của ConcurrentHashMap

Nếu bạn mở source code của class siêu sao `java.util.concurrent.ConcurrentHashMap` (Của đại ca Doug Lea), bạn sẽ thấy một inner class tên là `CounterCell`.
```java
@jdk.internal.vm.annotation.Contended 
static final class CounterCell {
    volatile long value;
    CounterCell(long x) { value = x; }
}
```
`ConcurrentHashMap` dùng một mảng các `CounterCell` để đếm tổng số phần tử. Mỗi luồng khi `put()` sẽ tăng một `CounterCell` khác nhau để tránh tranh chấp (Lock contention).
Và vì các `CounterCell` này được đánh dấu `@Contended`, chúng nằm tách biệt hoàn toàn trên các Cache Line khác nhau, đảm bảo hiệu năng đa luồng là tuyệt đối. Lớp mã nguồn này là tinh hoa của kỹ thuật Java!

---

## 5. Interview Questions

**1. [Kiến Trúc] Trong một dự án xử lý giao dịch chứng khoán (HFT), team thấy rằng mảng `volatile long[] accountBalances` khi được update song song bởi 8 threads bị chậm đi đáng kể so với 1 thread. Nguyên nhân là gì và giải quyết thế nào?**
- **Giải thích**: 
Mảng nguyên thủy `long[]` là cấu trúc dữ liệu liên tục nhất trên RAM. 1 Cache Line 64 bytes chứa được chính xác 8 số `long`. 
Nghĩa là `accountBalances[0]` đến `accountBalances[7]` luôn nằm chung 1 Cache Line.
Nếu 8 threads cùng lúc cập nhật 8 ô đầu tiên của mảng, chúng sẽ đụng độ False Sharing khốc liệt nhất (Cache Ping-Pong), ép các CPU Core liên tục Invalid Cache của nhau.
**Giải pháp:** 
Không thể dùng `@Contended` lên từng phần tử của mảng.
Thay vào đó, phải dùng kỹ thuật **Padding bằng tay (Stride)**. Thay vì cấp phát mảng bình thường, ta cấp phát mảng rộng hơn gấp 8 lần, và mỗi thread chỉ update phần tử cách nhau 8 vị trí: Thread 1 update `[0]`, Thread 2 update `[8]`, Thread 3 update `[16]`. Các ô xen giữa đóng vai trò là Dead Padding Space. Việc này tốn RAM hơn nhưng giải quyết dứt điểm False Sharing trên mảng.

---

## 6. References & Cross References
- **See Also**: [407-CPU-Cache.md](407-CPU-Cache.md), [118-ConcurrentHashMap.md](../05-Collections-Framework/75-ConcurrentHashMap.md).
- **Concept**: Cache Line, False Sharing, Cache Coherence (MESI protocol), @Contended, Padding.
