```yaml
Difficulty: Easy
Prerequisites:
  - 292-UDP
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Chủ yếu dành cho lĩnh vực IoT, Game, System Admin)
Production Importance: Medium (Mã nguồn nền tảng của StatsD, Syslog)
Java Version:
  - All versions
```

# 295 - Kẻ Đưa Thư Lưỡng Tính (java.net.DatagramSocket) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong giao thức TCP (Bài 293, 294), chúng ta phân biệt rõ ràng: `ServerSocket` chuyên làm Server đón khách, và `Socket` chuyên làm Client gửi dữ liệu.

Tuy nhiên, với UDP, mọi thứ hỗn loạn hơn nhiều. Giao thức UDP là "Không kết nối" (Connectionless), không có khái niệm bắt tay, không phân biệt rạch ròi Server hay Client. Ai cũng có quyền ném dữ liệu vào mặt người khác.
Do đó, Java chỉ cung cấp MỘT LỚP DUY NHẤT để xử lý UDP: `DatagramSocket`. Nó vừa là người gửi, vừa là người nhận.

Kết thúc bài học, bạn sẽ biết cách đóng gói dữ liệu UDP vào `DatagramPacket`, cách ném nó đi (Fire and Forget), và cách tự tạo một Server nhận Log bắn bằng UDP.

---

## 2. Bản Chất Của `DatagramSocket`

- **Datagram (Bức thư):** Trong UDP, dữ liệu không phải là một luồng (Stream) chảy liên tục như dòng nước. Nó được đóng gói thành từng cục dữ liệu độc lập, gọi là Datagram (Gói tin). 
- **Socket (Hòm thư):** Lớp `DatagramSocket` giống như cái Hòm thư trước cổng nhà bạn.
  - Bạn viết một lá thư, nhét vào vỏ bao (gắn thêm địa chỉ IP + Port của người nhận), và thả vào Hòm thư để gửi đi.
  - Hòm thư cũng tự động nhận mọi lá thư từ bên ngoài ném vào, bất kể người gửi là ai.

---

## 3. Thực Hành: Viết Server & Client UDP

### Bước 1: Máy chủ nhận UDP (Log Server)
Vì không có kết nối, Server chỉ đơn giản là tạo ra cái Hòm thư (gắn vào Port 9090) và đứng chờ lá thư rơi vào.

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;

public class UdpLogServer {
    public static void main(String[] args) {
        // Tạo hòm thư UDP lắng nghe ở Port 9090
        try (DatagramSocket socket = new DatagramSocket(9090)) {
            System.out.println("UDP Server đang nghe ở Port 9090...");

            // Chuẩn bị 1 bộ đệm (Vỏ thư rỗng) để chứa dữ liệu bay tới
            byte[] buffer = new byte[1024];
            
            while (true) {
                DatagramPacket packet = new DatagramPacket(buffer, buffer.length);
                
                // Hàm receive sẽ BỊ TREO (Blocking) cho đến khi có gói tin bay vào hòm
                socket.receive(packet);

                // Mở thư ra xem
                String message = new String(packet.getData(), 0, packet.getLength());
                String senderIP = packet.getAddress().getHostAddress();
                int senderPort = packet.getPort();

                System.out.println("Nhận Log từ " + senderIP + ":" + senderPort + " -> " + message);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### Bước 2: Máy khách ném UDP (Log Client)
Client sẽ băm dữ liệu ra thành mảng Byte, ném vào vỏ bao thư, ghi địa chỉ Server và nhét vào hòm thư. Ném xong là xong, không quan tâm Server có đang bật hay không.

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

public class UdpLogClient {
    public static void main(String[] args) {
        // Tạo Hòm thư UDP (Không cần truyền Port, HĐH sẽ cấp phát Port ngẫu nhiên cho Client)
        try (DatagramSocket socket = new DatagramSocket()) {
            String logMsg = "CRITICAL: Database quá tải!";
            byte[] data = logMsg.getBytes();

            // Địa chỉ IP và Port của Server đích
            InetAddress serverIP = InetAddress.getByName("localhost");
            int serverPort = 9090;

            // Đóng gói lá thư hoàn chỉnh (Dữ liệu + Địa chỉ đích)
            DatagramPacket packet = new DatagramPacket(data, data.length, serverIP, serverPort);

            // Ném đi! (Tốc độ cực kì nhanh, dưới 1 mili-giây)
            socket.send(packet);
            System.out.println("Đã bắn Log thành công (Chẳng biết Server có nhận được không!)");

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
*Hãy thử tắt `UdpLogServer` đi, và chạy `UdpLogClient`. Client vẫn báo "Đã bắn Log thành công" và không hề văng lỗi (Exception) nào cả! Đó là sức mạnh của sự Vô Trách Nhiệm mang tên UDP.*

---

## 4. Kích Thước An Toàn Của Gói Tin UDP

Một gói tin UDP về lý thuyết có thể chứa đến **65,535 Bytes (64KB)** dữ liệu. 
TUY NHIÊN, khi gói tin đi qua các sợi dây mạng (Lớp Liên kết dữ liệu - Ethernet), chuẩn Ethernet quy định một khung dữ liệu (MTU - Maximum Transmission Unit) chỉ dài tối đa **1500 Bytes**.

Nếu bạn nhét 10,000 Bytes vào 1 cục UDP, khi xuống tầng HĐH, nó sẽ bị "Băm vằm" (IP Fragmentation) thành 7 mảnh nhỏ (Mỗi mảnh < 1500 byte) để truyền đi.
- **Thảm họa:** Giao thức UDP không có cam kết! Nếu 1 trong 7 mảnh đó bị rớt mạng, máy nhận sẽ hủy luôn cả 6 mảnh còn lại, khiến toàn bộ gói tin 10KB bị vứt sọt rác.
- **Best Practice:** Để chống rớt mạng, Dữ liệu nhét vào UDP (Payload) lý tưởng nhất không được vượt quá giới hạn an toàn **512 Bytes** hoặc **1472 Bytes** (1500 MTU - 20 IP Header - 8 UDP Header).

---

## 5. Interview Questions

**1. [Lý Thuyết] TCP bị treo (Block) ở hàm `accept()` để chờ kết nối. Còn UDP không có bắt tay kết nối, vậy `DatagramSocket` bị treo (Block) ở hàm nào?**
- **Giải thích**: `DatagramSocket` bị treo ở hàm `receive(DatagramPacket p)`. Hàm này sẽ chặn luồng (Thread) đang chạy và đứng chờ mòn mỏi cho đến khi có một gói tin (Packet) bất kỳ được đẩy từ Card mạng vào Port của ứng dụng. Cũng giống như TCP, chúng ta có thể gọi `socket.setSoTimeout(5000)` để ép hàm `receive()` ném Exception sau 5 giây nếu không nhận được gì, giúp luồng thoát khỏi trạng thái kẹt.

**2. [Kiến Trúc] "UDP Spoofing" (Giả mạo địa chỉ UDP) là kĩ thuật hack phổ biến lợi dụng thiết kế của giao thức UDP. Nó xảy ra như thế nào và tại sao TCP lại miễn nhiễm với trò này?**
- **Giải thích**: 
  - Trong UDP, gói tin chỉ là một cái "Phong bì thư" chứa địa chỉ Gửi và địa chỉ Nhận. Bất kì ai cũng có thể viết một phần mềm tự tạo phong bì (Raw socket) và **ghi giả mạo Địa chỉ người gửi (IP Spoofing)** bằng IP của người khác, rồi ném vào mạng. UDP Server nhận được sẽ tin tuyệt đối và lấy IP giả mạo đó ra xử lý (Hoặc trả phản hồi về IP giả mạo, gây ra kiểu tấn công Khuyếch đại DDoS).
  - Trái lại, TCP **miễn nhiễm** vì để truyền được dữ liệu, nó phải Bắt tay 3 bước. Nếu Hacker giả mạo IP nguồn là X để gửi cờ SYN, Server sẽ gửi SYN-ACK về IP X (chứ không gửi về Hacker). Hacker không nhận được SYN-ACK, không thể biết được số Sequence Number của Server để gửi gói ACK cuối cùng -> Quá trình bắt tay thất bại, không thể tạo kết nối TCP giả mạo.

---

## 6. References & Cross References
- **See Also**: [292-UDP.md](292-UDP.md) (Lý thuyết UDP), [293-Socket.md](293-Socket.md) (So sánh với TCP).
- **Tooling**: Các hệ thống ghi log như StatsD, Zipkin mặc định hỗ trợ đẩy dữ liệu qua cổng UDP.
