```yaml
Difficulty: Medium
Prerequisites:
  - 337-JVM-Memory-Areas
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min
Interview Frequency: High (Bắt buộc phải biết sự khác biệt giữa PermGen và Metaspace)
Production Importance: High (Chống lỗi OutOfMemoryError: Metaspace)
Java Version:
  - All versions (Đặc biệt chú ý cột mốc Java 8)
```

# 338 - Thư Viện Bản Thiết Kế (Method Area & Metaspace) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mỗi lần bạn gõ `new Customer()`, JVM phải biết "Customer" là cái gì, có những thuộc tính nào, để nó nặn ra Object cho đúng.
Nơi chứa cái "Bản thiết kế" (Metadata) đó chính là **Method Area (Khu vực Phương thức)**.

Đây là khu vực chịu sự thay đổi lịch sử rung chuyển nhất của Java: Sự sụp đổ của **PermGen (Java 7)** và sự lên ngôi của **Metaspace (Java 8)**.
Kết thúc bài học, bạn sẽ hiểu Method Area chứa những gì, và tại sao Oracle lại quyết định di dời nó ra khỏi Heap.

---

## 2. Method Area Chứa Những Gì?

Method Area là một khu vực **Dùng chung (Thread-shared)**. Nó được sinh ra ngay khi JVM khởi động.
Nó đóng vai trò như một Thư viện Bản thiết kế. Khi ClassLoader nạp file `.class` vào, nó sẽ bóc tách các thông tin sau và cất vào Method Area:

1. **Cấu trúc Class (Class Metadata):** Tên class, Tên class cha, danh sách các Interface nó implements.
2. **Thông tin Hàm (Method Code):** Tên hàm, Kiểu trả về, Kiểu tham số, và ĐẶC BIỆT LÀ phần Bytecode của hàm đó (Code thực sự của hàm).
3. **Biến Static:** Các biến được khai báo `static` sống ở đây (Vì chúng thuộc về Class, không thuộc về Object).
4. **Runtime Constant Pool (Hồ chứa hằng số):** Chứa các chuỗi String (String Pool), các con số Hằng, và các tham chiếu ký hiệu (Tên class/hàm ở dạng chữ).

---

## 3. Lịch Sử Đẫm Máu: PermGen (Java 7 trở xuống)

Trước Java 8, Oracle đặt Method Area nằm **BÊN TRONG HEAP AREA** (Là một phần của bộ nhớ Heap bị giới hạn). Họ gọi khu vực này là **PermGen (Permanent Generation - Thế hệ vĩnh cửu)**.

**Thảm họa xảy ra:** 
Vì PermGen nằm trong Heap, nên nó có kích thước Cố Định (Mặc định chỉ khoảng 64MB - 82MB).
Vào những năm 2010, các Framework như Spring, Hibernate phát triển bùng nổ. Chúng sử dụng công nghệ Reflection và CGLIB để **Tự động sinh ra hàng ngàn Class ảo (Proxy) lúc Runtime** (Tải động). 
Vì PermGen quá nhỏ, chứa không nổi lượng Class Metadata khổng lồ này, các ứng dụng Java thường xuyên bị chết ngang với dòng lỗi ám ảnh:
`java.lang.OutOfMemoryError: PermGen space`

Cách fix duy nhất lúc đó là Dev phải tự mò mẫm cấu hình cờ `-XX:MaxPermSize=512m` để nới rộng nó ra, rất phiền toái.

---

## 4. Cuộc Cách Mạng: Metaspace (Java 8 trở lên)

Rút kinh nghiệm đau thương, từ Java 8, Oracle đã **XÓA SỔ HOÀN TOÀN PermGen**.
Họ dời Method Area ra khỏi Heap, đặt nó vào một khu vực bộ nhớ mới tên là **Metaspace**.

**Đặc điểm Vĩ đại của Metaspace:**
Nó KHÔNG NẰM TRONG RAM của JVM nữa. Nó sử dụng **Native Memory (RAM vật lý của Hệ điều hành)**.
Nghĩa là: Máy tính của bạn có 16GB RAM, thì Metaspace có thể tự động phình to ra tới 16GB để chứa Class! Bạn không còn phải lo cấu hình `-XX:MaxPermSize` nữa. (Nó Auto-scale). Lỗi `OutOfMemoryError: PermGen` vĩnh viễn đi vào dĩ vãng.

*(Lưu ý nhỏ: String Pool không được chuyển theo sang Metaspace, mà bị ném xuống Heap).*

---

## 5. Interview Questions

**1. [Kiến Trúc] Nếu Metaspace sử dụng Native Memory và có thể phình to vô hạn, vậy tại sao trên các hệ thống Production (Microservices), DevOps lại thường xuyên gắn cờ `-XX:MaxMetaspaceSize=256m` để giới hạn nó lại? Chẳng phải để nó Auto-scale là tốt nhất sao?**
- **Giải thích**: 
Auto-scale rất tốt cho Dev, nhưng là THẢM HỌA cho Production.
- Giả sử code của bạn (Hoặc một thư viện 써 thứ 3 nào đó) bị lỗi **Memory Leak ClassLoader** (Tạo ra vô số class động mà không giải phóng).
- Nếu Metaspace không bị giới hạn, nó sẽ điên cuồng ăn Native Memory. Máy chủ Linux của bạn có 32GB RAM, nó ăn sạch 32GB. 
- Hậu quả: Hệ điều hành Linux sẽ bị hết RAM (OOM). Chức năng **OOM Killer** của Linux sẽ kích hoạt và BẮN CHẾT không thương tiếc process Java của bạn (Sập server đột ngột mà Java không kịp để lại file Log nào).
- Do đó, DevOps luôn set `MaxMetaspaceSize` (Vd: 256MB). Nếu App bị leak, nó sẽ văng lỗi `OutOfMemoryError: Metaspace` ở cấp độ Java (Server báo lỗi nhưng HĐH vẫn sống, và ta có file Log Heap Dump để điều tra).

**2. [Code] Sự khác biệt giữa `Method Area` và `Metaspace` là gì? Chúng là một hay là hai thứ khác nhau?**
- **Giải thích**: 
Đây là câu hỏi phân biệt Giữa **Đặc tả (Specification)** và **Cài đặt (Implementation)**.
- **Method Area** là một KHÁI NIỆM TRỪU TƯỢNG (Interface) được định nghĩa trong Sách Trắng JVM (JVM Specification). Cuốn sách bảo rằng: "Phải có một khu vực để chứa Class Metadata".
- **PermGen** (Java 7) và **Metaspace** (Java 8) là những CÁCH CÀI ĐẶT THỰC TẾ (Implementation) của Khái niệm Method Area đó. 
Vậy: Metaspace chính là Method Area ở các phiên bản Java hiện đại.

---

## 6. References & Cross References
- **See Also**: [339-Heap-Area.md](339-Heap-Area.md), [337-JVM-Memory-Areas.md](337-JVM-Memory-Areas.md).
- **Concept**: PermGen, Metaspace, Native Memory, OOM Killer.
