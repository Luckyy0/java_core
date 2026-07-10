```yaml
Difficulty: Medium
Prerequisites:
  - 295-DatagramSocket
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min
Interview Frequency: Low
Production Importance: Medium (Dùng trong Service Discovery, Livestream nội bộ)
Java Version:
  - All versions
```

# 296 - Loa Phường Băng Tần Rộng (MulticastSocket) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn cần truyền một trận bóng đá trực tiếp (Livestream) cho 1000 người xem. 
- Nếu dùng TCP (Unicast - 1-to-1), máy chủ của bạn phải nhân bản luồng Video làm 1000 bản và mở 1000 kết nối độc lập. Băng thông máy chủ sẽ sập ngay lập tức.
- Nếu dùng Broadcast (Phát thanh toàn mạng), mọi máy tính trong mạng đều nhận được luồng Video dù họ không muốn xem, làm tắc nghẽn toàn bộ mạng LAN công ty.

Giải pháp hoàn hảo là **Multicasting (Phát đa hướng)**: Một máy chủ phát Video ra đúng 1 lần. Mạng lưới (Router) sẽ tự động copy Video đó Gửi riêng cho những ai đã "Đăng ký" (Subscribe) vào nhóm xem.

Lớp `java.net.MulticastSocket` là một phiên bản mở rộng của UDP (`DatagramSocket`), cho phép bạn phát và nhận dữ liệu Multicast. Kết thúc bài học, bạn sẽ hiểu Dải IP hạng D và cách gia nhập (Join) vào một nhóm Multicast.

---

## 2. Nhóm IP Đa Hướng (Class D Multicast IP)

Trong thế giới IP, không phải IP nào cũng trỏ đến một máy tính cụ thể. 
Có một dải IP đặc biệt (Class D) bắt đầu từ `224.0.0.0` đến `239.255.255.255`. 
- Các IP này KHÔNG thuộc về một máy tính nào cả. 
- Nó đại diện cho một **Nhóm (Group)**.
- Giống như tần số FM 91.0 MHz của Đài tiếng nói VN. Bất kỳ đài radio nào (Client) chỉnh đúng tần số `224.1.1.1` đều sẽ nhận được tín hiệu âm thanh do Trạm phát (Server) phát ra trên dải đó.

---

## 3. Thực Hành: Phát và Nhận Multicast

### Bước 1: Người Nhận (Khán giả - Subscriber)
Khán giả tạo ra một cái Loa, chỉnh nó vào đúng tần số IP nhóm, và hóng dữ liệu rơi vào.

```java
import java.net.DatagramPacket;
import java.net.InetAddress;
import java.net.MulticastSocket;

public class MulticastReceiver {
    public static void main(String[] args) {
        try {
            // Tần số nhóm (IP Hạng D) và Cổng (Port)
            InetAddress group = InetAddress.getByName("224.1.1.1");
            int port = 8888;

            // Tạo Loa phường lắng nghe ở Port 8888
            MulticastSocket socket = new MulticastSocket(port);
            
            // QUAN TRỌNG: Xin gia nhập Nhóm "224.1.1.1"
            socket.joinGroup(group);
            System.out.println("Đã vào phòng xem bóng đá, đang chờ tín hiệu...");

            byte[] buffer = new byte[1024];
            while (true) {
                DatagramPacket packet = new DatagramPacket(buffer, buffer.length);
                socket.receive(packet); // Đứng đợi dữ liệu

                String msg = new String(packet.getData(), 0, packet.getLength());
                System.out.println("Nhận được: " + msg);
                
                if (msg.equals("END")) break;
            }

            // Thoát khỏi phòng
            socket.leaveGroup(group);
            socket.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### Bước 2: Người Phát (Đài phát thanh - Publisher)
Đài phát thanh không cần gia nhập nhóm. Họ chỉ việc ném UDP Packet vào cái IP của nhóm đó là xong!

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

public class MulticastPublisher {
    public static void main(String[] args) {
        try {
            // Đài phát không cần MulticastSocket, chỉ cần DatagramSocket thường để ném thư
            DatagramSocket socket = new DatagramSocket();
            
            InetAddress group = InetAddress.getByName("224.1.1.1");
            String msg = "Việt Nam Vô Địch!!!";
            byte[] data = msg.getBytes();

            // Ném vào Địa chỉ Nhóm thay vì Địa chỉ của 1 máy tính
            DatagramPacket packet = new DatagramPacket(data, data.length, group, 8888);
            socket.send(packet);
            
            System.out.println("Đã phát sóng!");
            socket.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
*Bạn có thể bật 10 cửa sổ `MulticastReceiver`. Sau đó bật 1 cửa sổ `MulticastPublisher`. Cả 10 Receiver sẽ đồng loạt in ra chữ "Việt Nam Vô Địch!!!" cùng một lúc.*

---

## 4. Ứng Dụng Thực Tế (Service Discovery)

Bên ngoài việc Livestream nội bộ, Multicast được dùng rất nhiều trong **Service Discovery (Khám phá dịch vụ)** của IoT hoặc Microservices.

- **Vấn đề:** Bạn mua một cái bóng đèn thông minh (Smart Bulb) cắm vào WiFi. Làm sao App điện thoại tìm được IP của bóng đèn để tắt/bật nó (Vì IP bóng đèn do Router cấp ngẫu nhiên)? Bắt user tự gõ IP bóng đèn thì quá cùi bắp!
- **Giải quyết bằng Multicast:** 
  1. Bóng đèn sau khi nối WiFi sẽ tự động mở `MulticastSocket` tham gia vào nhóm `224.0.0.1`.
  2. App điện thoại (cùng mạng WiFi) ném một luồng UDP Multicast vào `224.0.0.1` với nội dung: "Có bóng đèn nào ở đây không? Khai báo IP mau!".
  3. Bóng đèn bắt được thư, lấy IP của cái điện thoại (Trong gói tin), và vứt trả lại 1 bức thư UDP bình thường (Unicast): "Tôi ở đây, IP của tôi là 192.168.1.55".
  4. Điện thoại nhận được, lưu IP lại. Vậy là hai bên đã biết nhau!

---

## 5. Interview Questions

**1. [Lý Thuyết] Khái niệm TTL (Time-To-Live) trong một gói tin Multicast là gì? Tại sao nó cực kì quan trọng khi dùng UDP Multicast?**
- **Giải thích**: 
Khi bạn phát một sóng Multicast, nếu không cẩn thận, sóng đó có thể truyền qua các Router, lan ra ngoài mạng Internet toàn cầu và gây bão mạng.
Mỗi gói tin IP có một thông số gọi là **TTL (Time-To-Live)**. Con số này đại diện cho *số lượng Router* tối đa mà gói tin được phép đi qua. Mỗi lần đi qua 1 cục Router, TTL bị trừ đi 1. Nếu TTL = 0, Router sẽ vứt bỏ gói tin đó đi.
Trong Java, khi gọi `socket.setTimeToLive(ttl)`:
- `TTL = 0`: Chỉ phát trong chính cái máy tính hiện tại (Localhost).
- `TTL = 1`: Chỉ phát trong mạng LAN (Mặc định). Bị cản lại bởi cục Router nhà bạn.
- `TTL = 32`: Phát sang được mạng nội bộ chi nhánh công ty khác.
- `TTL = 255`: Có khả năng đi vòng quanh thế giới.

**2. [Sự Cố Cấu Hình] Đoạn code `MulticastReceiver` chạy rất tốt trên máy Windows, nhưng khi đem lên Server Linux đám mây (AWS / Azure) thì lại không nhận được bất kỳ tin nhắn nào. Nguyên nhân do đâu?**
- **Giải thích**: Có hai nguyên nhân chính:
  (1) Các nhà cung cấp Cloud (AWS, Azure, GCP) hầu như **CHẶN MẶC ĐỊNH toàn bộ IP Multicast** ở cấp độ phần cứng (Switch/Router ảo) để tránh việc các máy ảo khách hàng phát tán bão mạng (Broadcast storm) làm hỏng hạ tầng của họ. UDP Multicast thường chỉ chạy được trên mạng LAN (On-premise) nội bộ vật lý.
  (2) Nếu ở LAN nội bộ Linux mà vẫn lỗi, thì do máy tính đó có quá nhiều Card mạng (Network Interfaces), Java sẽ chọn bừa 1 cái (Ví dụ card `docker0`) để join nhóm. Cần phải sửa code, gọi `socket.setNetworkInterface(...)` để trỏ đích danh vào Card mạng LAN chính (Ví dụ `eth0`).

---

## 6. References & Cross References
- **See Also**: [295-DatagramSocket.md](295-DatagramSocket.md)
- **Concept**: IGMP (Internet Group Management Protocol), Service Discovery.
