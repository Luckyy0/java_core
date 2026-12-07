```yaml
Difficulty: Easy
Prerequisites:
  - 122-IO-Overview
Estimated Reading Time: 15 min
Estimated Practice Time: 5 min
Interview Frequency: Medium (Hỏi nhiều về TCP/IP và khái niệm Port/Socket)
Production Importance: High (Nền tảng của mọi hệ thống phân tán, Microservices)
Java Version:
  - All versions
```

# 290 - Bức Tranh Mạng Máy Tính (Java Networking Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Thế giới phần mềm hiện đại không thể tồn tại nếu các máy tính bị cô lập. Ứng dụng web, Game Online, App nhắn tin, hay kiến trúc Microservices đều dựa trên một khái niệm cốt lõi: **Networking (Mạng)**.

Java, ra đời năm 1995 với khẩu hiệu "Write Once, Run Anywhere", được thiết kế ngay từ đầu với khả năng kết nối mạng cực kì mạnh mẽ thông qua gói thư viện huyền thoại `java.net`.

Kết thúc bài học, bạn sẽ nắm được mô hình OSI rút gọn (TCP/IP), hiểu rõ bản chất của Địa chỉ IP, Port, và Socket - những mảnh ghép cơ bản nhất để hai máy tính có thể "nói chuyện" được với nhau bằng Java.

---

## 2. Mô hình TCP/IP (4 Lớp)

Trong thế giới mạng, làm sao một file ảnh ở máy A (Mỹ) có thể truyền nguyên vẹn sang máy B (Việt Nam) qua hàng ngàn bộ định tuyến (Router) và cáp quang biển? Người ta chia quá trình này thành 4 lớp (Layers):

1. **Lớp Ứng dụng (Application Layer):** Là nơi chương trình Java của bạn chạy. Nó sinh ra dữ liệu (Ví dụ: Một đoạn văn bản, một bức ảnh) theo các chuẩn như HTTP, FTP, SMTP.
2. **Lớp Giao vận (Transport Layer):** Đóng gói dữ liệu thành các cục nhỏ (Segment) và thêm thông tin về **Port (Cổng)**. Có 2 giao thức chính ở đây là **TCP** (Chậm nhưng chắc) và **UDP** (Nhanh nhưng ẩu).
3. **Lớp Mạng (Internet Layer):** Gắn thêm **Địa chỉ IP** của máy gửi và máy nhận vào từng cục dữ liệu (Lúc này gọi là Packet) để tìm đường đi trên bản đồ Internet.
4. **Lớp Liên kết dữ liệu (Network Access Layer):** Biến các Packet thành tín hiệu điện / ánh sáng bắn qua dây cáp mạng (MAC Address, Ethernet).

Là lập trình viên Java (Tầng Ứng dụng), bạn thường xuyên làm việc với Tầng Giao vận (TCP/UDP) và Tầng Mạng (IP). Gói `java.net` cung cấp sẵn các công cụ để bạn thao tác trực tiếp với chúng.

---

## 3. Bộ Ba Thần Thánh: IP - Port - Socket

Để gửi một lá thư, bạn cần biết **Đường (IP)**, số **Nhà (Port)**, và có một cái **Hòm thư (Socket)**.

### 1. Địa chỉ IP (IP Address)
- Là một dãy số định danh duy nhất cho một thiết bị trên Internet (Giống như tên Tỉnh/Thành phố/Đường).
- IPv4 (Ví dụ: `192.168.1.1`) và IPv6 (Ví dụ: `2001:0db8:85a3::8a2e:0370:7334`).
- `localhost` hoặc `127.0.0.1` là địa chỉ đặc biệt trỏ ngược lại chính máy tính của bạn (Loopback address).
- Java đại diện cho nó bằng class `java.net.InetAddress`.

### 2. Cổng (Port)
- Một máy chủ (IP) có thể chạy hàng trăm dịch vụ cùng lúc (Web, Email, Game). Nếu chỉ có IP, dữ liệu gửi đến máy chủ sẽ không biết chui vào ứng dụng nào!
- Port (Cổng) là một con số từ 0 đến 65535, đóng vai trò như số Phòng trong một tòa chung cư.
  - Port 80: HTTP (Web không bảo mật).
  - Port 443: HTTPS (Web bảo mật).
  - Port 3306: MySQL Database.
  - Port 8080: Tomcat Server mặc định.

### 3. Hốc cắm (Socket)
- Hãy tưởng tượng Socket giống như cái phích cắm điện (hoặc hòm thư). 
- Một **Socket = 1 Địa chỉ IP + 1 Port**.
- Để hai máy tính nói chuyện, máy A tạo một Socket, máy B tạo một Socket, và hệ điều hành sẽ kéo một "sợi dây cáp ảo" nối 2 Socket này lại với nhau. Sau đó, Java chỉ việc bơm Stream (InputStream / OutputStream - Bài 124, 125) vào cái Socket đó.

---

## 4. Gói `java.net` Cung Cấp Những Gì?

Gói `java.net` chia làm 2 cấp độ:

**Cấp độ thấp (Low-Level Networking):** Cho phép bạn thao tác trực tiếp với các dòng Bytes.
- `Socket` & `ServerSocket`: Dùng cho giao thức TCP (Đáng tin cậy).
- `DatagramSocket` & `DatagramPacket`: Dùng cho giao thức UDP (Gửi nhanh, mặc kệ sống chết).

**Cấp độ cao (High-Level Networking):** Ẩn giấu hoàn toàn TCP/IP, bạn chỉ làm việc với Resource (Tài nguyên web).
- `URL`, `URI`, `URLConnection`.
- `java.net.http.HttpClient` (Từ Java 11).

---

## 5. Interview Questions

**1. [Lý Thuyết] Lớp `InetAddress` trong Java có thể phân giải (Resolve) Tên miền (Domain Name) thành Địa chỉ IP không? Nó hoạt động như thế nào?**
- **Giải thích**: Có. Khi bạn gọi `InetAddress.getByName("www.google.com")`, Java không thể tự hiểu chữ "google" là gì. Nó sẽ ngầm gọi đến hệ điều hành, HĐH sẽ truy vấn đến hệ thống DNS (Domain Name System) để dịch tên miền đó thành một địa chỉ IP (ví dụ `142.250.190.4`). Quá trình này được gọi là DNS Resolution. Vì nó phải gọi qua mạng, hàm này có thể bị treo (block) một lúc và có thể ném ra `UnknownHostException` nếu rớt mạng hoặc tên miền sai.

**2. [Kiến Trúc] Trong mô hình TCP/IP, giao thức HTTP (của trình duyệt Web) nằm ở lớp nào, và nó dựa trên giao thức nào ở lớp Giao vận? Tại sao?**
- **Giải thích**: HTTP nằm ở Lớp trên cùng - **Lớp Ứng dụng (Application Layer)**. Nó ngầm dựa trên giao thức **TCP (Transmission Control Protocol)** của Lớp Giao vận (Transport Layer). Tại sao lại là TCP? Vì HTTP là giao thức truyền tải văn bản (HTML/JSON) và hình ảnh. Nó đòi hỏi độ chính xác tuyệt đối 100%. Nếu dùng UDP (có thể bị rớt gói tin dọc đường), trang web HTML tải về có thể bị mất một nửa thẻ `<body>` hoặc file JSON bị đứt gãy làm ứng dụng sụp đổ.

---

## 6. References & Cross References
- **See Also**: [122-IO-Overview.md](../08-Input-Output/122-IO-Overview.md) (Stream IO), [291-TCP-IP.md](291-TCP-IP.md), [293-Socket.md](293-Socket.md)
- **Concept**: OSI Model, TCP/IP Model.
