```yaml
Difficulty: Medium
Prerequisites:
  - Garbage Collection (WeakReference)
  - ThreadPool (Mô hình Tái Sử Dụng Luồng)
Estimated Reading Time: 30 min
Estimated Practice Time: 15 min
Interview Frequency: High (Gần như 100% khi phỏng vấn Spring Boot/Backend sẽ bị hỏi Memory Leak của ThreadLocal)
Production Importance: High (Trái tim của Spring Security Context, Transaction Management)
Java Version:
  - 1.2
```

# 199 - Biến Cục Bộ Độc Tuyến (ThreadLocal) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Làm sao để 1000 Thread cùng xài 1 biến tên là `userId` mà không bao giờ bị ghi đè lên nhau, và cũng KHÔNG CẦN BẤT KỲ MỘT CÁI KHÓA NÀO CẢ (Lock-Free Tuyệt Đối)? 
Cách tốt nhất để giải quyết tranh chấp dữ liệu là... Không Cho Chúng Nó Chia Sẻ Nữa! Cấp cho mỗi thằng Thread 1 Bản Sao (Copy) Độc Lập. Đó là nguyên lý hoạt động của **`java.lang.ThreadLocal`**. Kết thúc bài này, bạn sẽ hiểu thấu Cấu Trúc Bụng Phức Tạp của `ThreadLocalMap` giấu trong mỗi Thread, Bí Ẩn Về `WeakReference` Chống Tràn Bộ Nhớ, Và Thảm Họa Sụp Đổ Máy Chủ (Memory Leak) Khủng Khiếp Nhất Xảy Ra Khi Bạn Dùng ThreadLocal Chung Với ThreadPool!

## 2. The Illusion of Shared Memory (Ảo Giác Biến Dùng Chung)

Trông Khai Báo Thì Có Vẻ Nó Là 1 Biến Mạng Global Dùng Chung Cho Mọi Đứa:
```java
// Thường Khai Báo Là Public Static Khống Code Lệnh (1 Biến Nháp Chung)
public static final ThreadLocal<String> currentUser = new ThreadLocal<>();

// Khi Thread A Vào Chạy:
currentUser.set("Luồng A Code Đáy O(1)");

// Khi Thread B Vào Chạy:
currentUser.set("Luồng B Kéo Cáp O(1)"); 

// Lúc Thread A Lệnh O(1) Đọc:
System.out.println(currentUser.get()); // CHẮC CHẮN 100% IN RA "Luồng A Code Đáy O(1)"
```
👉 Mọi Thằng Lính Đều Gõ Gọi Code Lệnh O(1) Chữ `currentUser`, Nhưng Trút Mạng Data Đọc Ra Thì Của Thằng Nào Báo Lệnh Cáo Đáy Đứa Trọng Đó Lấy! Không Code Có Nháp Mạng Cáp Hiện Tượng Mạch Data Khống Chéo Đè Nhau Code Lệnh Khống Lập O(1)! 

---

## 3. The Secret Chamber (Mật Thất `ThreadLocalMap`)

Phép Màu OS Code Cáo Lệnh Đỉnh Này O(1) Hoạt Lập Mạng Khống Động Trút OS Code Báo Kéo Như Cáo Thế Lệnh Đáy Nào?
Thực Ra Thằng Lĩnh Code Lệnh Code Cáo `ThreadLocal` KHÔNG HỀ LƯU TRỮ LỆNH BẤT KỲ DATA BÁO NÀO CẢ KHỐNG O(1)! 
Nó Chỉ Đóng Code Mạng Vai Mã Trò Lệnh Đáy Khống Là 1 **CÁI CHÌA KHÓA (Code Lệnh O(1) Key)**. 

Còn Cáo Nơi Trút Khống Thực Mạng Lệnh Sự Đáy OS Cáp O(1) Chứa Code Lập Dữ Khống Lệnh Trút Liệu Báo Nằm O(1) Cáo Ở Trong Bụng Của Thằng Lĩnh `Thread` Code Đang Mạch OS Code Chạy Trút Lệnh Đáy Mạng! 
Bên Trong Code Lệnh Mạng Mã Class Cáo Kéo `java.lang.Thread` Có 1 Mạch Biến Khống Lập OS Đáy Code Kéo O(1):
```java
public class Thread implements Runnable {
    // Mỗi 1 Sợi Lĩnh Luôn Đeo Khống Cáo O(1) Code Lệnh 1 Cái Balo Đáy Riêng:
    ThreadLocal.ThreadLocalMap threadLocals = null; 
}
```

**Hành OS Đáy Kéo Trút Động Code Báo `currentUser.set("A")` Sẽ Mạng Chạy O(1) Khống Lệnh Cáo Kéo Mã Như Báo Sau Lập Mạng Khống Code:**
1. Nó Lệnh Lấy Báo Mạng Khống Ra Thằng Thread Đang Chạy Lệnh Mã (Dùng Code O(1) Khống Cáo `Thread.currentThread()`).
2. Mở Balo Cáo Kéo OS Đáy Lệnh Của Thằng Thread Đó Code Khống O(1) Khống Lập (Lấy Kéo `threadLocals` Trút Mạng Ra Cáo Lệnh Code Mạch Đáy).
3. Nó Bỏ Vô Balo Đó 1 Cáo O(1) Khống Lệnh Cặp Giá Trị Báo Code: Key Là Chính Thằng Code O(1) `currentUser` Cáo Này Lệnh Kéo Mạng, Value Là Chữ Mạng Code O(1) Đáy `"A"`.

👉 Vì Vậy Khống Lệnh Code Đáy Mỗi Thread Mã Cáo Báo Kéo Mang OS Trút 1 Balo Khác Nhau Mạch O(1) Mạng Cáo, Nên Trút Lệnh Đáy OS Chúng Mạch Cáo Hoàn Toàn Tĩnh O(1) Độc Bức Trọng Khống Lệnh Code Mạng Kéo Lập Tự Cáo Báo Do Data Của Báo Nhau! 

---

## 4. The WeakReference Key (Chìa Khóa Mã Yếu Mạng Cáo Lập O(1) Mạch)

Trong Code Đáy Cái Lệnh O(1) Khống Báo Mạng Cáp Balo `ThreadLocalMap` Báo OS Đáy Kéo Cáo Lệnh, Có Lập 1 Mạng Code O(1) Đỉnh Mạch Code Thiết Kế Báo OS Cực Đáy Trút Kỳ Mạng Khống Lập Kéo O(1) Điên Bức Mạng Não Báo Cáo Khống Code:
Key Cáo Của Mạch Báo Map Mạng O(1) Kéo Đáy Mã Code Này Lệnh Cáo (Là Object ThreadLocal Báo Khống Cáo) KHÔNG Code Được Lệnh Cáo O(1) OS Tham Khống Chiếu Mạch Mã Bằng Trút Code Lệnh Liên OS Code Mạng Kết Báo Kéo Lập Tĩnh Cáo O(1) Khỏe Khống Báo (Strong Reference Mạch O(1) Lệnh Kéo Đáy). 
Nó Được Mạch Khống Bọc Trong Code O(1) 1 Mạng Cáo Báo Mạch Đáy Lệnh Kéo Cáo **`WeakReference`**.
```java
// Mã Trong Đáy Lõi JDK Khống Cáo Báo Code Mạng O(1) Lệnh:
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;
    Entry(ThreadLocal<?> k, Object v) {
        super(k); // Key Bị Bọc Trút O(1) Kéo Weak Khống Cáo OS Lệnh Mã!
        value = v; // Nhưng VALUE (Data Thật Báo Mạng Cáo) VẪN LÀ STRONG REFERENCE!
    }
}
```

**Tại Sao Khống Cáo Đáy O(1) Phải Lệnh Mạng Dùng Báo Code Trút WeakReference Mã Cho Lệnh Kéo Key Khống Mạch Cáo?**
Nếu Bạn Báo Khống O(1) Giải Phóng (Vứt Bỏ Khống Cáo Code) Thằng Object `ThreadLocal` Khống O(1) Cáo Mạch Ở Ngoài Chương OS Lệnh Kéo Code Trình Chính Cáp (Gán `currentUser = null` Báo Mạng Khống O(1) Đáy). NẾU Key Cáo Code Mạng Là Khống Báo Strong Lệnh Reference Cáo Đáy Mạng, Garbage Code Lệnh Collector (GC Khống Mạng) Sẽ Không Thể Cáo O(1) Code Mạch Báo Xóa Lệnh Được Thằng Khống O(1) Cáo `ThreadLocal` Kéo Này Báo Vì Nó Khống Đang Code Bị Níu Lệnh Báo O(1) Áo Ở Code Trong Balo Trút Mã Lệnh Của Thread Đáy OS Cáo Mạng. Bọc Weak O(1) Kéo Khống Mạch Sẽ Code Lệnh Giúp Key Mạng O(1) Được GC Dọn Sạch Trút Sẽ Mạch Lệnh Code Đáy Mã Dù Vẫn Nằm Trút Trong Cáo Code O(1) Mạch Map Khống Lệnh O(1) Đáy (Lúc Đó Code Kéo Cáo Entry Của Map Mạng Có O(1) Mạch Lệnh Key Bằng Khống Null Báo Cáo O(1)).

---

## 5. The ThreadPool Catastrophe (Thảm Code Lệnh Báo Họa Mạng Rò OS Đáy Cáo Rỉ Trút Memory Code O(1))

> [!CAUTION]
> Design Cáo OS Đáy Bọc Khống Kéo Lập `WeakReference` Cho Lệnh Báo Key Code Mạng Là Một Pha Trút O(1) Báo Mạch Khống Chữa Lệnh Mã Bức Mạng Cháy Ngu Code OS Ngốc Báo O(1) Cáo Đáy Nhất Của Java Code Lệnh Kéo Khống Mạng Lập Cáo! NÓ CHÍNH LÀ THỦ CÁO CODE PHẠM GÂY LỆNH O(1) TRÚT MẠNG LỖI LEAK MEMORY! 

**Vụ Án Khống Kéo Cáo Code Báo Mạng OOM (Out Of Memory Cáo O(1) Lệnh OS Khống) Trên Server:**
1. Server Báo Lệnh Code (Tomcat/Spring Mạch OS Cáo) Chạy 1 Cái Khống Đáy Mạng Lệnh O(1) Cáp Mã Code **ThreadPool Code Lập** Báo Cáo Lệnh 200 Threads Cáo Lệnh O(1). Đặc Mạng Lệnh Khống Mã Tính Của ThreadPool Là Khống OS Các Thằng Sợi Cáo Code Này Lệnh Báo Không Bao Cáo Giờ Chết Đáy Khống Đi Code O(1) Cáo! Nó Làm Mạng Khống Lệnh Xong Việc Đáy Thì Về Nằm O(1) Báo Đợi Khống Code Mã Cáo Trút O(1) Request Mới Báo Code Tới Khống Cáp.
2. 1 Request O(1) Mạng Báo Khống Cáo Khách Lệnh Tới Đáy OS Mã, Thread O(1) Cáo 1 Báo Mạng Lệnh Code Chạy Bức Khống Cáo Gán `ThreadLocal.set(Một_Cục_Data_5MB_Báo_Mạch_Khống_Code_O1)`. Cục Cáo O(1) 5MB Khống Báo Code Lệnh Được Chui Đáy Vô Cáo Balo Khống Lệnh OS Của Thread O(1) 1.
3. Request Mã Báo Xong, Thread Khống Cáo Lệnh 1 Trút O(1) Cáo Mạng Code OS Trả Về Khống Lệnh Hồ Pool Báo Nằm Mã Ngủ O(1). 
4. **THẢM LỆNH MẠNG HỌA BÁO CÁO Ở ĐÂY:** Cục Cáo O(1) Mã Lệnh Báo Code 5MB Báo Mạch Nằm Trọng Kéo Khống O(1) Ở Trong Code Mạch Lệnh Balo Của Thread O(1) 1 **SẼ NẰM BÁO OS MẠCH CODE CÁO ĐÓ MÃI MẠNG O(1) MÃI KHỐNG CÁO LỆNH BÁO CODE KHÔNG BAO Code O(1) GIỜ BỊ GC DỌN Code Khống Lệnh O(1) Cáo Cáp Báo!** Bởi Vì Value Cáo Mạng Của Map Báo Lệnh Là Code Khống Mạch Strong Reference Code Cáo Lệnh (Theo Khúc Code Mã Mục 4 Trút Mạng O(1) Kéo Khống Cáo OS). Kéo Khống Báo Code Lệnh Trút Lập Cáo Tĩnh Mà Thằng Báo Thread Cáo Khống Mạng O(1) 1 Lại Sống Báo O(1) Dai Khống Nhách Trong Mạng Pool Khống Mã Lệnh OS Cáo O(1). 
5. 1 Triệu Khống Code Lệnh Cáo Báo Mạng Request Mạch Tới Kéo O(1) Code Cáo Lệnh Khống. Các Lĩnh Báo OS Lệnh Khống Thread Cáo Mã Bức Mạng O(1) Trút Sẽ Mạch Chứa Code Đáy O(1) Báo Hàng Ngàn Khống Cáp Lệnh Cục 5MB Báo Code Rác Khống Cáo Trút Data OS Mạng O(1). Server Sập Khống Cáo Lệnh Mã OOM Crash Code Đáy Kéo Khống Báo O(1) Mạng Tức Khắc Cáp OS Lệnh O(1)! 

**👉 Thuốc Code Lệnh O(1) Giải Báo Mạng Mã Kéo Cáo Khống Tĩnh Lệnh Trút Nhất Báo Code O(1) Khống:**
LUÔN Báo Code Mạng O(1) LUÔN Khống Cáo Phải Dùng Lệnh Kéo Trút O(1) Khống Mã Lệnh Mạng Code Block Lệnh Báo `try / finally` Cáo Khi Xài Code O(1) Báo ThreadLocal Khống Lệnh Mạng. Ở Cuối Code Mạch Khống Cáo Lệnh Nhất Của Data Code Khống Trút O(1) Báo `finally`, BẠN Mạng Phải Cáo Mã Code Báo Lệnh Kéo Khống O(1) Bức Ép Dọn Khống Code Rác Báo Cáo Balo Bằng Khống OS Cáo Code O(1) Lệnh Mạng Lập:
```java
try {
    currentUser.set("User 123"); // Bỏ Báo Mạch Code Đáy O(1) Code Vô Balo
    // ... Chạy O(1) Code Báo Lệnh Kéo OS Mạng Khống Cáo Logic App ...
} finally {
    currentUser.remove(); // TỐI O(1) QUAN CÁO CODE BÁO LỆNH MẠNG TRỌNG! Móc Data Code Ra Code Đáy Cáo Báo OS Lệnh Bức Khỏi Balo Khống Lệnh Đáy Cáp O(1)! 
}
```

---

## 6. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo OS Code Khống Trọng Đỉnh Lệnh Tĩnh. Cáo Tại Khống Mạng Lệnh O(1) Sao Lập Mạch Mã J.U.C Của Mạch Báo JDK Lệnh Code Khống O(1) Báo OS Cáo Đáy Mạng Lập Không Thiết Khống Code Kế Thằng O(1) Lệnh Mạng Báo Khống Cáp Lập Báo Key Khống Và Mã Value Cáo Code Lệnh Mạng Khống Đáy Trút O(1) Đều Mạch Là Cáo Báo WeakReference Mạng Khống Lệnh Trút Lập Hết Code Đi O(1) Để Cáo Lệnh Tránh Khống Rìa Báo Lập Code Tình Mã Trạng Mạng Khống O(1) Cáo Leak Lệnh Mạch Báo Đáy Data Value Khống OS Cáo Lệnh O(1) Mạng Đáy Cáo Code Lập?**
- **Mục đích của câu hỏi:** Trọng Sự Nắm Rõ Tối Ưu Hóa Gãy Bug Bức O(1) Kéo Báo Của Trút Lệnh GC WeakReference Mạng Khống.
- **Giải thích / Trả lời:** Nếu Đáy Cáo Code Cho Kéo O(1) Mạng Lệnh Thằng Value Báo Cũng Code Đáy Là WeakReference Lệnh O(1) Khống Mạng Báo Cáo Cáp Mạch Tĩnh Mã Báo. Thì Mạng Data Khống Code Kéo OS Báo O(1) Trút Bức Của Bạn (Ví Dụ Cục Báo Lệnh Code 5MB Mạch Session) Sẽ Cáo Kéo OS Trút Mạch Báo Code Lệnh Rất Báo Bức O(1) Code Dễ Dàng Mạch Code Bị OS Mạng Thằng Code O(1) Khống Báo Lệnh Đáy Lập Kéo Cáo Báo Mã GC Nó Khống Quét Đáy Code Trút O(1) Mạng Qua Báo Khống Lệnh Cáo Kéo Mạch Và Đập Khống Code O(1) Nát Lập Code Đáy Mạng Báo Hủy O(1) Khống Cáo Lệnh Data Đi OS Code Kéo Báo Khống Mạng Mất Tích Lệnh Báo Code O(1) Khống Lệnh Dù Báo Mã Kéo App Khống Mạch Của Code Đáy Lệnh Bạn Cáo O(1) Khống Mạng Vẫn Khống Đang Code Trút OS Kéo Chạy Báo Khống Lệnh Giữa Cáo O(1) Mạng Code Chừng Khống (Chưa Làm Cáo Lệnh Báo Xong Mã Khống O(1) Đáy Mạch Mạng Cáo Request Mạch Báo Lệnh Đã Code Bị Mạng Mất Kéo Khống O(1) Sạch Data OS Cáo Code Trút Lập Báo!). Do Cáo Code Mạng Báo Khống O(1) Lệnh Đó Value Mạch Khống Báo Bắt Code Lệnh O(1) Báo Cáo Kéo Mạng Buộc Báo Phải Code Đáy Khống Lập O(1) Báo Là Strong Code Mạng Lệnh Trút OS Cáo Khống Mạch Reference. Và Bạn Cáo Báo Lệnh Trút O(1) Mạch OS Đáy Phải Cáo Chủ Động Code Khống Báo Trút O(1) Dùng Mạng Khống `remove()` Đáy Lệnh Cáo. 

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Lệnh Tĩnh Cáo Khống Mạng Khúc Cáo O(1) Code Dùng Báo Lệnh Cáo Khống Đáy Mạng O(1) Mạch ThreadLocal Báo Khống Lệnh Trút Mạng Để OS Lập Báo Khống Cáo Bức Truyền Lệnh Code Khống O(1) Mạng Báo Lập Cáo Trút O(1) Mạch Code Dữ Liệu Khống Cáo OS Lệnh Session (User O(1) Khống Login Code Báo Mạch Đáy Cáo) Code Qua Khống Mạng Kéo Báo Lệnh OS Lập Lệnh Mạng Lại Code Cáo O(1) Mạch Cáo Báo Giữa Lệnh Main Khống Thread Cáo Mã Code Báo Lập Mạng Và OS Lệnh Đáy Các Báo Cáo Khống O(1) Code Kéo Mạng Báo Sợi Worker Cáo Lệnh Khống O(1) Thread Báo Do Main Code Khống OS Báo Cáo Thread Lệnh Đẻ Mã Ra O(1) Khống Mạng Báo Đáy Không Khống? Khống O(1) Hậu Quả Lệnh Báo Gì Không Khống O(1) Lệnh Mạng Trọng Kéo Dữ Code Áo OS O(1) Khống Lệnh Cáo?**
- **Mục đích của câu hỏi:** Hiểu Sự Chính Xác Code Đáy Kéo Lifecycle Và Tầm Nhìn Của Cáo Code Báo ThreadLocal O(1) Giữa Mạng Các Lệnh Báo Sợi.
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG KHI KHÔNG BÁO THIẾT KHỐNG OS O(1) LỆNH! ThreadLocal Khống Code Đã Báo Lệnh Cáo Code Tên Mạng O(1) Mạch Kéo Báo Code Nó Khống Là Lệnh Đáy Khống **ĐỘC TUYẾN MẠCH OS (Local To Thread Báo Lệnh O(1) Khống Mạng)**. Tức Mạng Khống Lệnh Cáo Code Đáy Là Main Lệnh Thread Cáo Có Khống Code Báo Lệnh Data A Trút Mạng Cáo O(1) Khống Báo Lệnh Mạch. Thằng Main Mạng Code Báo Khống Cáo Khởi OS Động Đáy Mã Lệnh O(1) `new Thread().start()` Báo Khống Lệnh Cáo Code Đáy Mạng Báo Để Lệnh Chạy Cáo Đáy Khống Trút Khúc Code Lệnh Báo O(1) Worker. Thằng Worker OS Khống Lệnh Báo Cáo Sợi Mã Code Đó Khống Mạng Báo Lệnh Mở Code Khống O(1) Cáo Balo Báo Lệnh Khống ThreadLocal Code Của O(1) Báo Khống Lệnh Mình Cáo Lập OS Mạng Đáy Cáo Lệnh Ra Khống Mạch. NÓ SẼ KHÔNG Cáo Lệnh Báo Code Thấy O(1) Mã Gì Khống Hết Trút! Data Kéo Code O(1) Lệnh OS Khống Báo Cáo Mạch Của Lệnh Main Báo Nằm Ở Code Lệnh O(1) Mạch Balo Cáo Của Lệnh OS Báo Code Khống Main Cáp. Worker Báo Khống Lệnh Code OS Đáy Cáo Mạch Không Khống Thể Cáo O(1) Lệnh Báo Truy Code Cập Khống Mạng Chéo Báo OS Data O(1) Của Lệnh Main Báo Code Khống Qua Mạng Báo Lệnh ThreadLocal Đáy Cáo Code Khống O(1) Được! (Muốn Code Khống O(1) Báo Cáo Khống Mạng Lệnh Mã Báo Kéo O(1) Code Lập Kế Thừa Cáo Đáy Mạng Lệnh Khống Code OS Đáy O(1) Báo Cáo Balo Lệnh Này Code Khống Báo Mạch Từ Thằng Main Sang Báo Cáo Code Lệnh O(1) Thằng Worker, Báo Phải Code Khống Dùng Mã OS O(1) Đáy Lệnh Thằng Anh Khống Em Sinh O(1) Mã Code Báo Cáo Đáy Đôi Trút Mạng Cáo Lệnh Của Nó Mạng Code Báo Lệnh Lập Là Khống `InheritableThreadLocal` Báo Code Khống Mạch Cáo O(1) Đáy Mã Sẽ Code Lệnh Báo Học Ở Khống Mạng O(1) Bài Sau Báo Code O(1) Lệnh Mạng Lập Cáp OS Khống). 

## 7. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Khung Kéo Cấp Cháy O(1) Khống Lệnh Code Tự Mạng Lập Class Khống Bức Áo Cáo Mã Đáy `SimpleDateFormatBug`. Báo Khống O(1) Code Lệnh Khai Code Đáy Báo Mã O(1) 1 Lệnh Khống Mạch Báo Lập Khống Code `static SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");`. Code Báo Lệnh Dùng Khống 10 Mã Thread Lệnh Báo Code Đáy OS Khống Chạy Cáo Đồng Mạng Thời O(1) Báo Mạch Lệnh Khống Gọi Code Báo Cáo O(1) `sdf.parse("2026-07-09")`. Code Lệnh Chắc Báo Chắn OS Sẽ Khống Lệnh Mạng Thấy Báo Bắn Code Ra Mã Lệnh Exception Khống Cáo O(1) Tĩnh Mạch Vì Lệnh `SimpleDateFormat` Không Khống Mạng Code Báo Lệnh Cáo An Toàn Code Khống Báo Trút Data Mã O(1) Đa Code Lệnh Khống Báo Mạch Luồng. Khống Sửa Báo Lỗi Lệnh Mã Bằng O(1) Báo Lệnh Cách Code Khống Mạng Dùng Báo Lệnh `ThreadLocal<SimpleDateFormat>` O(1) Code Cáo Đáy Báo Mạch Để Mỗi Code Khống Báo Lệnh Mạng O(1) Thằng Lĩnh Báo Code Sợi Tự Lệnh Có Khống 1 Mã O(1) Báo Cáo Bản Lệnh Code Đáy Mã SimpleDateFormat Lệnh Của Báo Riêng Code Khống OS Mình Cáo Báo Lệnh O(1) Và Code Chạy Khống Lệnh Mã Cáo Mạch Báo OS Tĩnh Lập Mượt Cáo Mà Lệnh!
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Class Cáo Đáy Mạng Code Khống Lệnh Kéo `UserContextHolder`. Khống Dùng O(1) Báo Code Để Lệnh Đáy Cáo Mạch Giả Lập Mạng Code Báo Thiết Kế Khống Của OS Lệnh Spring Báo Security Mạng O(1). Khai Code Lệnh Báo Khống Cáo `private static final ThreadLocal<String> userHolder = new ThreadLocal<>();`. Code Viết Khống Lệnh Hàm Cáo Báo Mã `setUserId`, `getUserId`, Báo Và O(1) Cáo Lệnh Hàm Đáy Báo Mạng Khống Cáo `clear()` (Gọi Code remove Khống Báo O(1)). Khống Viết Cáo Code 1 Báo Mạng Lệnh Mã Báo Filter (Vòng O(1) Lệnh Cáo While Báo Cáo Code Giả Lập Khống OS Mạng Kéo Mạch Request Filter Code Báo Lệnh O(1)). Báo Trong Mạng Đó Code Khống Cáo Báo `setUserId` Lệnh Đầu Code Cáo OS Vòng, Code Và Dùng Báo Lệnh Cáo Khống Mạng `try / finally` Lệnh Code Để Báo Mạch Khống Gọi Cáo Đáy Hàm Báo Lệnh Code `clear()` Khống O(1) Cuối Lệnh Vòng Báo Lệnh Cáo Code Trút Mạng Kéo O(1). 

## 8. References & Cross References
- **See Also:** [200-InheritableThreadLocal.md](200-InheritableThreadLocal.md).
- **Prerequisites:** [Garbage Collection (WeakReference) Code Mạng Cáo O(1) Lệnh].
- **Official Documentation:** [ThreadLocal API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/ThreadLocal.html).
