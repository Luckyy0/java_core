```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 137-Channel
  - 138-Buffer
Estimated Reading Time: 45 min
Estimated Practice Time: 35 min
Interview Frequency: High (Tâm điểm kiến trúc Server Không Đồng Bộ)
Production Importance: Extreme (Linh hồn của mô hình Event Loop - Cột sống của Netty Server)
Java Version:
  - Java 1.4
```

# 139 - Người Soát Vé Khổng Lồ (Selector) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Kênh (Channel) là Mạng Lưới Ống Nước chằng chịt, thì Selector là một Vị Tổng Quản lý van nước vĩ đại.
Bạn không thể phung phí mở 10,000 cái Luồng (Thread) chỉ để canh gác 10,000 cái Ống Nước (Xem có nước chảy tới không). Bạn có một Lựa Chọn rẻ tiền và bá đạo hơn: Thuê đúng 1 Ông Lão (1 Thread Duy Nhất). Ông lão này có một khả năng Ngoại Cảm Nhìn Xuyên Tường 10,000 cái Ống cùng lúc. Ống nào Đang Có Nước chảy tới, ông Lão Báo Động, bạn chạy ra xách nước.
Đó chính là Cỗ Máy **Multiplexing (Ghép kênh)** đỉnh cao.
Kết thúc bài học, bạn sẽ biết cách thiết lập Kiến Trúc Event-Loop y hệt NodeJS, thao tác với Các Sự Kiện Đọc/Ghi, và xử lý Cạm Bẫy Quên Xóa Key Kinh Điển của Lập Trình Mạng.

## 2. Giải Phẫu Cỗ Máy Chọn Lọc

**`Selector`** chỉ làm việc với Kênh Mạng (Network). Nhắc lại Bài 134, File đĩa vật lý KHÔNG hỗ trợ chế độ Non-blocking nên cấm chỉ định xài với Selector!

Quá trình hoạt động gồm 4 Phân Đoạn Sinh Tử:

### Phân Đoạn 1: Mở Selector và Khởi Tạo Kênh Bất Đồng Bộ
```java
// 1. Tuyển dụng Ông Lão Giám Sát (Selector)
Selector selector = Selector.open();

// 2. Mở cổng Server chờ Hứng Khách
ServerSocketChannel serverChannel = ServerSocketChannel.open();
serverChannel.bind(new InetSocketAddress(8080)); // Mở cổng 8080

// BẮT BUỘC SỐNG CÒN: TẮT CHẾ ĐỘ NGHẼN CỔ CHAI (BLOCKING)
serverChannel.configureBlocking(false); 
```

### Phân Đoạn 2: Đăng Ký Chờ Sự Kiện (Register)
Ta không ném Ống Nước cho Ông Lão một cách thô bạo. Ta Đăng Ký (Gắn Chip Báo Động) vào Ống.
```java
// Đăng Ký Ống Nước vào Giám Sát. Lắp Chip Cảm Biến: CHỜ KHÁCH (OP_ACCEPT)
SelectionKey key = serverChannel.register(selector, SelectionKey.OP_ACCEPT);
```
**4 Loại Chip Cảm Biến (`SelectionKey.OP_...`):**
- `OP_ACCEPT`: Có 1 Thằng Khách (Client) Chui Vào Mạng Của Server (Dành riêng cho ServerChannel).
- `OP_CONNECT`: Client Báo Cáo Đã Bắt Tay Mạng Thành Công Tới Server (Dành cho ClientChannel).
- `OP_READ`: Ống Nước Đang Có DATA của Khách Gửi Tới. Mời Đọc!
- `OP_WRITE`: Kênh Mạng Đang Thông Thoáng (Không nghẽn). Mời Ghi Gửi Trả Khách!

### Phân Đoạn 3: Vòng Lặp Vô Tận (The Event-Loop Core)
Đây là Vòng lặp Tim Đập của Mọi Server NodeJS/Netty trên thế giới: 1 Thread duy nhất xoay vòng.
```java
while (true) {
    // 1. Ông Lão Nhắm Mắt Ngồi Thiền. Hàm Này BLOCKING HỆ THỐNG cho đến khi có ÍT NHẤT 1 Chip Cảm Biến Rung Lên.
    // Nếu Không Có Khách -> Thread Đứng Ngủ Ngon Lành -> Tiết Kiệm 100% CPU.
    int readyChannels = selector.select(); 
    
    if (readyChannels == 0) continue;
    
    // 2. Chụp Lấy Tất Cả Những Cảm Biến Đang Rung (Có Thể Vài Trăm Khách Vô Cùng Lúc)
    Set<SelectionKey> selectedKeys = selector.selectedKeys();
    Iterator<SelectionKey> keyIterator = selectedKeys.iterator();
    
    while (keyIterator.hasNext()) {
        SelectionKey key = keyIterator.next();
        
        // --- 3. ĐIỀU HƯỚNG SỰ KIỆN TƯƠNG ỨNG ---
        if (key.isAcceptable()) {
            // Có Thằng Khách Chui Vào! Gọi lệnh Bắt Lấy Thằng Khách.
            // Bắt xong, Bẻ Ống Của Khách đó thành Non-Blocking, Lại Đăng Ký Ống Khách Cắm Vào Selector. Dán Chip OP_READ.
        } else if (key.isReadable()) {
            // Khách Đang Nhả Data! Ném Buffer ra mà Hút (channel.read(buffer))
        }
        
        // 4. LUẬT SINH TỬ: Rút cái Cảm Biến vừa xử lý xong Vứt Đi Không Nó Rung Quài!
        keyIterator.remove(); 
    }
}
```

## 3. Quả Bom Nổ Chậm Của Iterator Cũ Kỹ

Lệnh quan trọng nhất và Giết Chết nhiều Tester nhất nằm ở Dòng Cuối Cùng: **`keyIterator.remove()`**.
- Khi OS báo cáo Kênh X đang Có Nước (Rung Lên), Máy Ảo tự động Ném cái Cảm biến X đó vào Mảng `selectedKeys()`.
- Bạn Bốc cái Cảm Biến đó ra xử lý (Hút nước).
- Nhưng Máy Ảo **KHÔNG BAO GIỜ TỰ ĐỘNG XÓA** cái Cảm Biến X Khỏi Mảng Đó Cho Bạn. 
- Nếu Hút nước xong Bạn Quên Gõ Lệnh Chặt Tay (`remove`). Ở vòng xoay Tiếp Theo, cái Cảm Biến X Vẫn Còn Nằm Trong Mảng Selected (Dù Nước Đã Bị Hút Sạch Bách). Code Của Bạn Thấy Có Nằm Trong Danh Sách -> Vẫn Hút Tiếp -> Văng Lỗi Sụp Đổ Hệ Thống Bất Thình Lình Mặc Dù Code Nhìn Rất Đúng!

## 4. Giải Cứu Ông Lão Bị Thiền Đứng Hình (WakeUp)

Hàm `selector.select()` là Chặn Luồng (Blocking) Hoàn Toàn. Nếu 2 Tiếng Không Ai Nhắn Tin Cho Server, Ông Lão Đứng Bất Động 2 Tiếng!
Nếu Ở Máy Chủ Có Một Luồng Khác (VD: Nút Bấm Shutdown Admin) Muốn Ép Ông Lão Tỉnh Dậy Bỏ Thiền (Để Dọn Dẹp Đóng Server Chẳng Hạn).
Nó Đơn Giản Gọi Từ Một Thread Khác: **`selector.wakeup()`**.
Lập tức Hàm `select()` Dù Không Có Tí Khách Nào Cũng Trả Về `0` Và Ngay Lập Tức Thoát Ra Khỏi Trạng Thái Chặn! Quyền Năng Cắt Ngang Vô Cùng Thanh Lịch, Hay Hơn Việc Chém Chết Thread Rất Nhiều.

## 5. Time & Space Complexity
- **Time Complexity:** 
  - Khám phá Sự kiện bằng `select()` dưới OS Tương Đương Lệnh `epoll` (Linux). Độ Phức Tạp Tuyệt Đối Tuyến Tính `O(M)` (M: Khách Tới Chơi) chứ không phải `O(N)` (Khách Đang Trực Tuyến Chờ Ở Đáy Biển). Nghĩa Là 1 Triệu Khách Cắm Ở Server Không Gây Lãng Phí Time. Chỉ Báo Động Với 3 Khách Đang Trò Chuyện. Tốc Độ Dã Man.
- **Space Complexity:** 
  - Đỉnh Cao Của Lập Trình Nhân Cầm Nhẹ Mực (Memory Footprint). 1 Thread. Tốn Thêm Khoảng Vài Kilobytes RAM Cho Danh Sách Cảm Biến Băm (Hash Set of Keys). Một Máy Raspberry Pi Nhỏ Bằng Nắm Tay Gánh Được 100,000 Kết Nối Tĩnh. Bằng 1/100 Lượng RAM So Với Java IO Cổ Đại.

## 6. Interview Questions

**1. [Kiến Trúc] NodeJS Được Rêu Rao Là Kiến Trúc Single-Threaded Event Loop. Bức Tranh Đó Có Ứng Dụng Được Vào Java Bằng NIO Selector Không? Chúng Khác Gì Nhau?**
- **Mục đích:** Sàng Lọc Tầm Nhìn Kiến Trúc Đa Ngôn Ngữ.
- **Giải thích / Trả lời:** Hàng Triệu NodeJS Đều Làm Vòng Lặp Vô Tận Cốt Lõi Bằng C thư viện `libuv`, Java Dùng Selector Lõi Của `epoll`. Về Bản Chất Là Đồng Quy (Identical Blueprint). Java NIO THẬM CHÍ CÒN ƯU VIỆT HƠN, Vì Bạn Có Thể Mở 8 CÁI Selector Tương Ứng Với 8 CÁI EVENT LOOP Trên Cùng 1 Máy Java (Nếu Có 8 Lõi CPU - Kiến Trúc Boss/Worker Của Netty). Còn NodeJS Đang Bị Trói Ở 1 Lõi Chết Cứng (Thường Phải Bật Cụm Cluster). Java Đỉnh Cao Ở Chỗ Vừa Tận Dụng Non-Blocking Rẻ Tiền, Lại Vừa Bào Tận Xương Mô Hình Đa Lõi Siêu Luồng. 

**2. [Mã Nguồn] SelectionKey.OP_WRITE Được Sử Dụng Rất Hiếm Gặp Ở Trong Phần Lớn Dự Án. Tại Sao Phải Đăng Ký Bắt Cảm Biến "Mời Ghi (Write)" Khi Mà Lúc Nào Thích Thì Ghi Lúc Đó (Gọi channel.write) Bất Chấp Non-blocking Mà Chả Được?**
- **Mục đích:** Kỹ năng Điều Phối Mạng Khó Hơn Cả Senior.
- **Giải thích / Trả lời:** Khi Kênh Ghi Có Chế Độ Non-Blocking. Bạn Xả Rác 1 Mảng Nặng 500MB Bằng Lệnh `channel.write(buffer)`. Rất Đau Buồn Là Cạc Mạng Bị Bội Thực Đệm Đầy (Buffer Full Ở Tầng TCP). Hàm `write()` đó sẽ Lập Tức Trả Về Số (VD: Trả Về Mới Chép Ghi Được 2MB Thôi. Trả Về Đất Mặt).
Đoạn Này Khủng Hoảng Gì Xảy Ra? Nếu Bỏ Qua, 498MB Còn Lại Mất Trắng Giữa Trời! Nếu Xài Vòng Lặp While Ép Ghi Bằng Được Đặng Tận Cùng TCP Trống. THÌ BẠN ĐANG LÀM CHẶN LUỒNG (BLOCKING) THREAD DUY NHẤT EVENT LOOP LẠI (Thread phải xoay mòng mòng Chờ Cạc Mạng Rút Dần)!
Giải Pháp Siêu Khó: Hủy Bỏ Xoay While Mòng Mòng Của Write. ĐĂNG KÝ VỚI SELECTOR CỜ CHIP `OP_WRITE`! Lệnh Đó Có Nghĩa Mách Với Ông Lão: "Khi Nào Cạc Mạng Dưới Gốc Trống Bụng (Có Thể Nhét Đồ Tiếp Đã Giải Phóng). Nhắc Tui Lại Đây Nhét Nốt 498 MB Kia Nhé". Đó Mới Thực Sự Là Đỉnh Cao Của Non-Blocking Không Cản Bước Đi Chơi.

**3. [Thực Chiến] Tôi Đã Gắn `channel.configureBlocking(false)`, Đã Tạo Selector. Nhưng Chạy Ứng Dụng Lên, Quăng Lỗi Bắn Thẳng Màn Hình `IllegalBlockingModeException`. Tại Sao Lại Phản Lời Cáo Buộc Như Thế?**
- **Mục đích:** Mẹo Debug NIO Lặt Vặt (Thường Xuyên Gặp Của Lính Mới).
- **Giải thích / Trả lời:** Bạn Vừa Mắc Phải 1 Cú Đảo Lộn Ngược Ngạo. 
Lỗi Xảy Ra Vì BẠN GỌI ĐĂNG KÝ `channel.register(selector)` TRƯỚC KHI BẠN GỌI Tắt Nghẽn Cổ Chai `channel.configureBlocking(false)`. Luật Bất Biến Là Ống Nước BẮT BUỘC Phải Bẻ Qua Phía Bất Đồng Bộ Xong Xui Mới Cho Phép Nộp Mạng Vào Lực Lượng Giám Sát. Lật Ngược Khối Lệnh Của 2 Dòng Này Lại Lỗi Chết Trôi Sẽ Biến Mất!

## 7. Exercises

- **Build Your Own Node.js (Siêu Thử Thách Code Server TCP Thô Trong 1 Lớp Duy Nhất)**
  - Thử Mở 1 Trình IDE, Tạo 1 Main Xoay Theo Sườn 4 Bước Phân Đoạn Nêu Ở Bài Đọc.
  - Vòng Cặp Accept: Nếu Có Khách Server Chui Vào `(key.isAcceptable())`, Bạn Bốc `serverChannel.accept()`, Bạn Nhận Ra Được Thằng Client Vừa Nối Lại Mạng `SocketChannel client = ...`, Xong Cho Thằng Con Client Cấu Hình False, Dán Tem Cho Nó Báo Rung OP_READ, Cắm Nộp Selector Chung Vòng Xoay.
  - Vòng Cặp Read: `(key.isReadable())`, Bạn Hút Rỗng Thùng Chứa Text Lên Của Thằng Ống Nước Trả Kể Nó. In Lời Nhắn Nằm Trên Màn Hình Rất Kích Động `System.out.print()`. Bật Cmd Terminal Mở Chức Năng Cửa Sổ Máy Chủ Dành Chờ: Lệnh Bổ Sung Trò Chơi Kết Mạng Của Máy `telnet 127.0.0.1 8080`. Chờ Bàn Phím Đánh Chữ Enter Bắn Thành Lời Qua Mạng Bất Chấp 100 Tab Đen Telnet Đồng Phóng. Trải Nghiệm 1 Cái App Cả Chục Tab Telnet Tấn Công Giao Tiếp Kênh Lòng Nhau 1 Nút Chặn Thờ Chết Server Mà CPU Chỉ Hiện 1% Hoạt Động!

## 8. References & Cross References
- **See Also:** [137-Channel.md](137-Channel.md), [138-Buffer.md](138-Buffer.md), [212-Thread-Pools.md](../10-Concurrency/212-Thread-Pools.md).
- **Prerequisites:** Đọc và hiểu kỹ Vòng xoay Cấu Túc ở 3 phần Trước.
- **Official Documentation:** [Selector API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/nio/channels/Selector.html).
