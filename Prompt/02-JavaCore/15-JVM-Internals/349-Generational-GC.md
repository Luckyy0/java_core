```yaml
Difficulty: Hard
Prerequisites:
  - 348-Mark-and-Sweep
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min
Interview Frequency: Extreme (Hỏi 100% trong phỏng vấn Senior Backend)
Production Importance: Extreme (Nền tảng để hiểu và đọc log GC)
Java Version:
  - All versions
```

# 349 - Lời Nguyền Thế Hệ (Generational GC & Phân Lô Bán Nền) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi nghiên cứu thuật toán Mark-and-Sweep (Bài 348), các kỹ sư của Sun Microsystems nhận ra một sự thật cay đắng: Nếu mỗi lần dọn rác, GC phải quét qua TOÀN BỘ Heap (Ví dụ 4GB), thì thời gian đóng băng (Stop-The-World) sẽ lên tới hàng giây. Ứng dụng web sẽ bị đơ cứng liên tục.

Họ đã tiến hành thống kê hàng triệu dòng code Java và phát hiện ra một định lý vĩ đại mang tên **"Giả thuyết Thế hệ Yếu" (Weak Generational Hypothesis)**:
> **"98% Object được tạo ra sẽ CHẾT NGAY LẬP TỨC (chỉ sống trong vài mili-giây). Chỉ có 2% Object là sống dai dẳng."**

Dựa trên định lý này, họ quyết định "Phân lô bán nền" cái Heap ra làm các khu vực khác nhau để quét dọn cho tối ưu. 
Kết thúc bài học, bạn sẽ hiểu cấu trúc vòng đời 1 Object đi từ lồng ấp Eden, qua 2 phòng Survivor, và về hưu ở Old Gen.

---

## 2. Bản Đồ Phân Lô Của Heap

Vùng nhớ Heap (Bài 339) không phải là một bãi đất trống đồng nhất. Nó được vạch kẻ sơn chia làm 2 Thế hệ chính:

### Thế Hệ Trẻ (Young Generation)
Chiếm khoảng 1/3 diện tích Heap. Nơi đây là Lồng ấp, dọn rác cực kỳ thường xuyên và cực nhanh.
Nó lại được chia nhỏ làm 3 phòng:
1. **Phòng Eden (Vườn Địa Đàng):** Nơi tất cả Object mới `new` ra đời. (Rộng nhất).
2. **Phòng S0 (Survivor 0 - From):** Phòng cách ly số 0.
3. **Phòng S1 (Survivor 1 - To):** Phòng cách ly số 1.
*(Hai phòng Survivor luôn có diện tích Bằng Nhau, và tại một thời điểm, luôn có MỘT PHÒNG BỎ TRỐNG HOÀN TOÀN).*

### Thế Hệ Già (Old Generation / Tenured)
Chiếm 2/3 diện tích Heap còn lại. Đây là Viện dưỡng lão. Chứa các Object sống siêu thọ (Ví dụ: Các Spring Bean như `@Service`, `@Controller`, Khởi tạo 1 lần sống suốt đời).
Khu vực này RẤT ÍT KHI dọn rác. Nhưng một khi đã dọn, nó sẽ gây ra Stop-The-World rất lâu.

---

## 3. Hành Trình Trưởng Thành Của Một Object

Khi bạn gõ lệnh `Customer c = new Customer();`, đây là bộ phim hành động diễn ra trong Heap:

**BƯỚC 1: Ra đời ở Eden**
Object `c` được đẻ ra ở Vườn Địa Đàng (Eden). Bất cứ lúc nào bạn gõ `new`, Object đều vào đây. Dần dần Eden đầy nhóc.

**BƯỚC 2: Đại hồng thủy đầu tiên (Minor GC)**
- Khi Eden đầy, GC kích hoạt báo động dọn rác khu vực Trẻ (Minor GC).
- Nó thấy 98% Object ở Eden là rác. Nó quét sạch bách (Giết gọn).
- 2% Object còn sống sót (Trong đó có Object `c` của bạn). GC sẽ **BẾ** Object `c` ném vào phòng **S0**. 
- Đồng thời, GC đánh dấu Lên đầu Object `c` một biến tuổi: `Age = 1`.
- Vườn Eden lại trống trơn.

**BƯỚC 3: Ping-Pong giữa 2 phòng Survivor**
- Ứng dụng tiếp tục chạy. Một lát sau Eden lại đầy. Minor GC lại hú còi.
- Lần này GC sẽ quét CẢ phòng Eden VÀ phòng S0.
- Nó giết hết rác. Đối với những kẻ sống sót ở Eden và S0, nó **BẾ TẤT CẢ** dồn cục ném sang phòng **S1**.
- Tuổi của Object `c` được tăng lên: `Age = 2`.
- Lúc này, phòng S0 bị Trống Hoàn Toàn! Vai trò của S0 và S1 hoán đổi cho nhau.
- Các lần Minor GC tiếp theo, những Object sống sót cứ bị ném qua ném lại (Ping-Pong) giữa 2 phòng S0 và S1, mỗi lần qua lại tuổi tăng thêm 1.

**BƯỚC 4: Về hưu ở Viện Dưỡng Lão (Promotion)**
- Sau nhiều đợt sóng gió, Object `c` của bạn đã qua lại S0, S1 nhiều lần. Tuổi của nó đạt đến **Ngưỡng Về Hưu (MaxTenuringThreshold)**. (Thường mặc định là **15 tuổi** ở Java 8).
- Ở lần Minor GC thứ 15, thay vì ném Object `c` sang phòng Survivor kia, GC sẽ **BẾ NÓ NÉM THẲNG VÀO OLD GENERATION**. (Quá trình này gọi là Thăng cấp - Promotion).
- Ở Old Gen, Object `c` được sống yên bình, không bị quét rác liên tục nữa.

---

## 4. Interview Questions

**1. [Kiến Trúc] Tại sao Java lại bày vẽ ra tận 2 phòng Survivor (S0 và S1)? Chẳng phải chỉ cần 1 phòng Survivor là đủ để chứa các Object sống sót từ Eden sao?**
- **Giải thích**: 
Hai phòng Survivor là một kỹ thuật đỉnh cao để giải quyết lỗi **Phân mảnh bộ nhớ (Fragmentation)** ở Bài 348 mà không tốn quá nhiều chi phí.
- Nếu chỉ có 1 phòng Survivor: Khi Eden đổ Object sang Survivor, nó sẽ nằm lấp vào các lỗ hổng của Survivor, tạo ra một đống rác lởm chởm phân mảnh, không thể nhét Object bự vào được. Nếu muốn dồn mảnh (Compact) ngay tại chỗ thì tốn rất nhiều CPU.
- Thiết kế 2 phòng Survivor (Luôn có 1 phòng rỗng): Khi GC quét, nó lấy TẤT CẢ Object còn sống từ Eden và phòng Survivor hiện tại (Ví dụ S0). Nó chỉ việc **Copy nguyên xi và Nhét liền mạch (Xếp gạch)** sang cái phòng Survivor RỖNG kia (S1). 
- Kết quả: Cái phòng rỗng nhận đồ (S1) luôn luôn nằm khít rịt không kẽ hở (Auto Compact). Cái phòng vừa bị rút hết đồ (S0) thì trống trơn 100% để dành cho ván sau. Cơ chế Copy qua lại này Nhanh hơn gấp trăm lần so với việc dồn mảnh tại chỗ!

**2. [Vận hành] Nếu tôi gọi lệnh `new byte[100 * 1024 * 1024]` để tạo ra một cục bộ nhớ 100MB. Cục bộ nhớ này sẽ được lưu ở đâu? Có theo quy trình Eden -> S0 -> Old Gen không?**
- **Giải thích**: 
KHÔNG hề qua quy trình bình thường!
Khi Object quá KHỔNG LỒ (Lớn hơn cả kích thước của phòng Eden hoặc kích thước của phòng Survivor), bộ máy JVM sẽ tự động kích hoạt cơ chế **Pretenuring (Thăng cấp sớm)**. 
Nó sẽ bỏ qua hoàn toàn Vườn ươm Eden, mà NÉM THẲNG cục 100MB đó vào **Old Generation (Viện dưỡng lão)** ngay lúc vừa `new` ra. 
Lý do: GC hiểu rằng việc Copy cục 100MB qua lại giữa S0 và S1 hàng chục lần sẽ làm đơ toàn bộ Server, nên nó cho "nhập tịch" luôn vào Old Gen cho nhẹ nợ.

---

## 5. References & Cross References
- **See Also**: [348-Mark-and-Sweep.md](348-Mark-and-Sweep.md), [350-Minor-Major-Full-GC.md](350-Minor-Major-Full-GC.md).
- **Concept**: Weak Generational Hypothesis, Eden, Survivor S0/S1, Old Gen, Object Promotion, MaxTenuringThreshold.
