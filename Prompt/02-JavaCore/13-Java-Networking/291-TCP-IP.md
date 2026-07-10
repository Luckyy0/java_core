```yaml
Difficulty: Medium
Prerequisites:
  - 290-Networking-Overview
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Thuần lý thuyết)
Interview Frequency: High (Rất hay hỏi quá trình Bắt tay 3 bước)
Production Importance: High (Giúp giải quyết các lỗi Timeout, Connection Refused)
Java Version:
  - All versions
```

# 291 - Quý Ông TCP: Chậm Mà Chắc (TCP Protocol) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

TCP (Transmission Control Protocol) là xương sống của Internet. Mọi trang web bạn xem, mọi đoạn chat bạn nhắn tin (như Zalo, Facebook), mọi giao dịch ngân hàng bạn thực hiện đều chạy trên giao thức TCP.

Tại sao TCP lại quan trọng đến vậy? Bởi vì mạng Internet đầy rẫy sự hỗn loạn: Cáp mập cắn, Router quá tải làm mất gói tin, hoặc gói tin đến sai thứ tự. TCP đứng ra cam kết: **"Chỉ cần mạng không bị đứt hoàn toàn, tôi đảm bảo dữ liệu của anh sẽ đến nơi ĐÚNG THỨ TỰ và KHÔNG THIẾU MỘT BYTE NÀO"**.

Kết thúc bài học, bạn sẽ hiểu cơ chế Connection-Oriented của TCP, quá trình Bắt tay 3 bước (3-Way Handshake) kinh điển, và vì sao TCP lại bị chê là "Chậm".

---

## 2. Đặc Tính Của TCP

TCP là giao thức **Hướng kết nối (Connection-Oriented)** và **Đáng tin cậy (Reliable)**.

1. **Cam kết phân phối (Guaranteed Delivery):** Nếu TCP gửi đi 10 gói tin mà gói số 5 bị mất dọc đường do mạng lag, máy nhận sẽ hét lên: "Ê, tôi chưa nhận được gói số 5!". Máy gửi sẽ lập tức truyền lại riêng gói số 5 đó (Retransmission) cho đến khi thành công.
2. **Đúng thứ tự (In-Order):** Trên đường cao tốc Internet, gói tin gửi sau có thể đi đường tắt đến trước gói tin gửi trước. TCP đánh số thứ tự (Sequence Number) cho từng gói tin. Khi đến máy nhận, TCP sẽ chờ đủ mặt và xếp hàng lại đúng thứ tự rồi mới đẩy lên cho ứng dụng (Ví dụ: Trình duyệt web) đọc. Trình duyệt sẽ không bao giờ bị tình trạng đọc ra nội dung HTML bị lộn xộn.
3. **Kiểm soát luồng & Tắc nghẽn (Flow & Congestion Control):** Nếu máy gửi (Server mạnh) bơm dữ liệu quá nhanh trong khi máy nhận (Điện thoại cùi bắp) xử lý không kịp, TCP ở máy nhận sẽ bảo máy gửi: "Chậm lại, tôi nghẹn rồi!". Hoặc nếu mạng đang bị đứt cáp biển, TCP sẽ tự động giảm tốc độ gửi đi để không làm mạng sập thêm.

---

## 3. Bắt Tay 3 Bước (3-Way Handshake)

Vì là "Hướng kết nối", trước khi gửi một dữ liệu dù chỉ 1 Byte (Ví dụ gửi chữ "Hi"), hai máy TCP BẮT BUỘC phải thực hiện một nghi thức chào hỏi tốn thời gian gọi là Bắt tay 3 bước. Mục đích là để cả hai thống nhất được số Sequence Number ban đầu và khẳng định rằng cả hai đều đang "Sống".

Giả sử Client (Trình duyệt) muốn kết nối đến Server (Tomcat Java):
1. **Bước 1: Client -> Server (SYN)**. Client gửi cờ `SYN` (Synchronize) với nội dung: "Chào anh, tôi có số sê-ri là 100, kết nối nhé?".
2. **Bước 2: Server -> Client (SYN-ACK)**. Server nhận được. Mở cửa. Trả lời cờ `SYN + ACK` (Acknowledge): "Chào em, tôi xác nhận đã nhận được sê-ri 100 của em. Sê-ri của tôi là 500, kết nối nhé?".
3. **Bước 3: Client -> Server (ACK)**. Client nhận được. Trả lời cờ `ACK`: "Vâng, em xác nhận đã nhận được sê-ri 500 của anh".

Lúc này, MẠCH VÒNG VẬT LÝ ẢO mới được thiết lập. Từ đây, dữ liệu thực sự (Data) mới bắt đầu được truyền đi.

*(Hệ quả: Bạn mất đứt 1,5 vòng thời gian (RTT) chỉ để chào hỏi. Nếu mạng ping là 200ms, bạn mất đứt 300ms chỉ để tạo kết nối. Đây là lý do TCP bị chê là chậm. HTTP/3 ra đời đã vứt bỏ TCP để dùng UDP nhằm tối ưu tốc độ này).*

---

## 4. Quá Trình Chia Tay 4 Bước (4-Way Teardown)

Khi truyền xong dữ liệu, kết nối TCP không tự biến mất. Nó tốn thêm 4 bước để nói lời chia tay lịch sự (để đảm bảo gói tin cuối cùng không bị rơi rụng).

1. Client: "Tôi gửi cờ FIN. Tôi không còn gì để nói nữa, mình chia tay nhé!".
2. Server: "Tôi gửi cờ ACK. Xác nhận đã nghe thấy yêu cầu chia tay. Nhưng chờ chút, tôi nói nốt câu cuối...".
3. Server: "Tôi gửi cờ FIN. Tôi nói xong rồi. Tạm biệt!".
4. Client: "Tôi gửi cờ ACK. Tạm biệt!". 

Sau bước 4, Client chưa đóng kết nối ngay mà rơi vào trạng thái `TIME_WAIT` (chờ khoảng 2 phút) đề phòng trường hợp cục `ACK` cuối cùng bị rớt mạng để còn gửi lại.

*(Sự cố Production thường gặp: Lập trình viên Java mở Socket hoặc HTTP Connection, nhưng quên gọi hàm `close()`. Mở quá nhiều sẽ làm tràn cạn kiệt Port của hệ điều hành, gây ra lỗi "Too many open files" hoặc "Connection Refused").*

---

## 5. Interview Questions

**1. [Lý Thuyết] Hiện tượng "Head-of-line blocking" (Tắc nghẽn đầu hàng) trong TCP là gì? Nó ảnh hưởng thế nào đến giao thức HTTP/1.1 và HTTP/2?**
- **Giải thích**: 
TCP đảm bảo dữ liệu lên ứng dụng ĐÚNG THỨ TỰ. Nếu bạn gửi 3 file A, B, C trên cùng 1 kết nối TCP. TCP cắt chúng ra thành các gói tin 1, 2, 3 (của A), 4, 5 (của B). 
Giả sử gói số 2 bị mất mạng. Gói 3, 4, 5 đã đến nơi. Nhưng TCP **sẽ cất gói 3, 4, 5 vào trong bộ đệm (Buffer)** và BẮT ỨNG DỤNG ĐỢI, không cho ứng dụng đọc. Nó chờ cho đến khi gói 2 được gửi lại thành công, rồi mới đưa cả 2, 3, 4, 5 lên cho ứng dụng đọc một mạch.
Hiện tượng gói số 2 bị tắc, làm cho các gói phía sau (4, 5 thuộc file B) dù đã tới nơi cũng không được xử lý gọi là **Head-of-line blocking**. Nó làm chậm HTTP/1.1 và HTTP/2 (dù dùng Multiplexing). Đó là lý do HTTP/3 (QUIC) phải bỏ TCP để chuyển sang dùng UDP nhằm giải quyết triệt để vấn đề này.

**2. [Sự Cố Cấu Hình] Trên Server Linux chạy ứng dụng Java, đôi khi thấy rất nhiều kết nối (Connections) bị kẹt ở trạng thái `CLOSE_WAIT`. Điều này có nghĩa là gì và lỗi do ai?**
- **Giải thích**: Trạng thái `CLOSE_WAIT` xảy ra ở Bước 2 của quá trình Chia tay 4 bước.
Điều này có nghĩa là: Client đã gửi yêu cầu đóng kết nối (FIN), Hệ điều hành Server đã nhận được và tự động trả lời (ACK), chuyển sang trạng thái `CLOSE_WAIT`. BÂY GIỜ LÀ LÚC ỨNG DỤNG JAVA (Mã nguồn của bạn) PHẢI GỌI HÀM `socket.close()` ĐỂ ĐI TỚI BƯỚC 3 (Gửi cờ FIN đi).
Nhưng vì mã nguồn Java của bạn bị lỗi logic (nuốt Exception, không có khối `finally`, hoặc Thread xử lý bị treo chết), hàm `socket.close()` KHÔNG BAO GIỜ được gọi. 
Do đó, kết nối bị kẹt mãi mãi ở `CLOSE_WAIT`. Nếu tích tụ quá nhiều, Server sẽ cạn Port và sập. **Lỗi 100% thuộc về Coder Java (Thiếu quản lý tài nguyên).**

---

## 6. References & Cross References
- **See Also**: [290-Networking-Overview.md](290-Networking-Overview.md), [293-Socket.md](293-Socket.md) (Thực hành code TCP).
- **Concepts**: TCP Congestion Control, 3-Way Handshake, TIME_WAIT.
