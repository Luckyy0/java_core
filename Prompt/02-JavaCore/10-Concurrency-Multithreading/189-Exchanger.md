```yaml
Difficulty: Medium
Prerequisites:
  - JVM Thread Basics
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Khá hiếm gặp, chỉ hỏi để kiểm tra độ rộng kiến thức J.U.C)
Production Importance: Medium (Thiết kế Double-Buffering hoặc thuật toán Genetic Algorithm)
Java Version:
  - 1.5
```

# 189 - Exchanger

## 1. Learning Objective (Mục Tiêu Học Tập)
Tưởng tượng hai người hẹn nhau ở công viên để trao đổi đồ vật. Người A tới trước với vật phẩm của mình. Anh ta bắt buộc phải chờ ở điểm hẹn. Khi người B mang đồ tới, việc trao đổi diễn ra ngay lập tức: A nhận đồ của B và ra về, B nhận đồ của A và cũng rời đi.

Lớp **`java.util.concurrent.Exchanger`** trong JDK được thiết kế chính xác cho một mục đích duy nhất: **trao đổi dữ liệu giữa ĐÚNG 2 luồng (Thread) (2-Party Synchronization)**. Với cơ chế này, bạn có thể triển khai một pattern kinh điển: **Double-Buffering (Đệm kép)** hiệu quả hơn so với việc sử dụng hàng đợi (Queue).

## 2. The Exchange Point (Điểm Giao Dịch)

Khởi tạo một Exchanger cho kiểu dữ liệu String:
```java
Exchanger<String> phongGiaoDich = new Exchanger<>();
```

**Cách hoạt động:**
- Thread A có dữ liệu `String a = "Vali Đỏ";`. Nó gọi hàm `String ketQua = phongGiaoDich.exchange(a);`.
- Nếu Thread B chưa tới, Thread A sẽ bị chặn lại (trạng thái WAITING) và treo tại dòng này để chờ đối tác.
- Thread B có dữ liệu `String b = "Vali Đen";`. Nó gọi hàm `String ketQua2 = phongGiaoDich.exchange(b);`.
- Ngay tại thời điểm Thread B gọi, Exchanger khớp hai luồng lại và tráo đổi dữ liệu. 
- Thread A tỉnh lại và nhận được `ketQua = "Vali Đen"`. Thread B nhận `ketQua2 = "Vali Đỏ"`. Cả hai luồng tiếp tục thực thi.

---

## 3. The Double-Buffering Architecture (Kiến Trúc Đệm Kép)

Nếu dùng `BlockingQueue` (Bài 81), một luồng đưa phần tử vào (tốn khóa put), một luồng lấy ra (tốn khóa take). Chi phí xử lý vẫn lớn nếu dữ liệu được sinh ra với tốc độ rất nhanh.

Exchanger giải quyết vấn đề bằng cách **trao đổi trực tiếp một bộ đệm (buffer) dữ liệu hoàn chỉnh**.
- Luồng A đóng vai trò là Producer (người điền dữ liệu). Nó có một danh sách trống (Buffer-1). Nó liên tục thêm dữ liệu vào danh sách cho đến khi đầy.
- Luồng B đóng vai trò là Consumer (người lấy dữ liệu). Nó cầm một danh sách đã được xử lý xong và hiện đang trống (Buffer-2). 
- Khi danh sách của luồng A đầy và danh sách của luồng B trống, cả hai cùng gọi `Exchanger.exchange()`. Chúng đổi bộ đệm cho nhau. Luồng A nhận lại danh sách trống để tiếp tục điền dữ liệu. Luồng B nhận danh sách đầy để đi xử lý.

👉 Máy tính không cần sao chép từng phần tử một. Nó chỉ tráo đổi hai con trỏ (pointer) của bộ đệm cho nhau. Tốc độ xử lý hàng loạt cực kỳ nhanh (không sinh rác Garbage Collection).

```java
public class DoubleBuffering {
    Exchanger<List<Data>> exchanger = new Exchanger<>();

    // Luồng Producer
    void filler() throws InterruptedException {
        List<Data> myXo = new ArrayList<>();
        while(true) {
            myXo.add(new Data()); // Điền dữ liệu
            if (myXo.size() == 1000) { 
                // Khi bộ đệm đầy, đổi lấy bộ đệm trống từ luồng kia
                myXo = exchanger.exchange(myXo); 
            }
        }
    }

    // Luồng Consumer
    void emptier() throws InterruptedException {
        List<Data> myXo = new ArrayList<>(); // Bộ đệm ban đầu trống
        while(true) {
            myXo = exchanger.exchange(myXo); // Đổi lấy bộ đệm đầy
            for(Data d : myXo) d.process(); // Xử lý dữ liệu
            myXo.clear(); // Dọn sạch bộ đệm để chuẩn bị cho lần trao đổi tiếp theo
        }
    }
}
```

---

## 4. The 3-Thread Trap (Cạm Bẫy Khi Có Luồng Thứ 3)

> [!WARNING]
> Bản chất của `Exchanger` là trao đổi theo cặp. Vậy nếu tại cùng một thời điểm có 3 luồng cùng gọi `exchange()` thì điều gì sẽ xảy ra?

Nguyên lý của JVM:
**Hai luồng đến trước sẽ được ưu tiên bắt cặp. Luồng bị lẻ sẽ phải chờ cho đến khi có một luồng khác tới!**
- Luồng 1 đến và bị chặn chờ.
- Luồng 2 gọi hàm. Luồng 1 và 2 trao đổi dữ liệu cho nhau xong và tiếp tục chạy.
- Luồng 3 (đến trễ hơn một chút) thấy không có ai, nó lập tức bị chặn chờ (trạng thái WAITING). Nó sẽ bị treo ở đó mãi mãi để chờ luồng số 4 tới.

👉 NẾU bạn gọi `Exchanger` với số lượng luồng là số lẻ, luồng cuối cùng sẽ mãi mãi bị chặn chờ (có thể dẫn đến Deadlock). `Exchanger` chỉ hoạt động với mô hình đúng 2 luồng.

---

## 5. Interview Questions

**1. [Deep] Từ phiên bản Java 1.5, `Exchanger` sử dụng cấu trúc `ReentrantLock`. Nhưng đến các phiên bản sau này, người ta đã loại bỏ khóa và chuyển sang thuật toán Lock-Free (sử dụng padding để tránh cache-line). Vấn đề gì đã khiến cấu trúc cũ gây suy giảm hiệu năng khi sử dụng khóa trong môi trường nhiều luồng?**
- **Mục đích của câu hỏi:** Kiểm tra sự am hiểu về tối ưu hóa Cache-Line và hiện tượng False Sharing.
- **Giải thích / Trả lời:** Điểm yếu chí mạng của việc dùng khóa trong phiên bản cũ là hiện tượng `False Sharing`. Khi hai luồng tương tác thông qua một đối tượng dùng chung, bộ nhớ đệm (Cache L1, L2) của CPU phải liên tục cập nhật trạng thái (invalidation) gây hao tổn tài nguyên. Phiên bản mới đã loại bỏ khóa, thay vào đó dùng `Unsafe.compareAndSwap` và kỹ thuật đệm (padding) dữ liệu rác để ép các biến quan trọng cách xa nhau trên vùng nhớ Cache-Line của CPU L1. Điều này loại bỏ hoàn toàn sự tắc nghẽn, giúp tốc độ trao đổi dữ liệu rất nhanh.

**2. [System Design] Có nên dùng Exchanger để truyền dữ liệu từ dịch vụ A sang 3 dịch vụ B, C, D không (1 Publisher cho 3 Subscriber)? Hậu quả sẽ là gì?**
- **Mục đích của câu hỏi:** Hiểu giới hạn kiến trúc của Exchanger (One-to-One vs BroadCast).
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG ĐƯỢC PHÉP. Exchanger là kiến trúc trao đổi 1 đổi 1 (1-to-1). Nếu luồng A muốn trao đổi dữ liệu và B, C, D đều đang chờ, A sẽ bắt cặp ngẫu nhiên với luồng tới đầu tiên (ví dụ B). Khi đó B nhận được dữ liệu và rời đi, còn C và D sẽ bắt cặp lại với nhau và tự đổi dữ liệu rỗng cho nhau. Nếu số lượng luồng là lẻ, sẽ luôn có một luồng bị treo vĩnh viễn (WAITING). Để làm mô hình Broadcast, cần sử dụng `CountDownLatch`, `Phaser` hoặc các hệ thống Queue (Fan-out).

## 6. Exercises

- **Basic:** Tạo một `Exchanger<String>`. Viết Thread 1 gọi `exchange()` để gửi chuỗi "Dữ liệu từ Thread 1". Thread 2 gửi chuỗi "Dữ liệu từ Thread 2". In kết quả nhận được ra màn hình console. Cố tình cho Thread 1 `sleep()` 3 giây trước khi gọi hàm trao đổi. Bạn sẽ thấy Thread 2 in ra thông báo đang chờ và bị chặn (block) trong 3 giây cho đến khi Thread 1 đến khớp nối dữ liệu thì cả hai mới tiếp tục chạy.
- **Implementation:** Viết một lớp `DoubleBufferCode`. Tạo 2 luồng: `Filler` liên tục lấp đầy một danh sách List bằng 5 phần tử kiểu số nguyên rồi gọi `Exchanger` để trao đổi. `Emptier` gọi `Exchanger` để nhận danh sách đầy, dùng vòng lặp for in các số ra màn hình rồi gọi `clear()` dọn sạch. Thêm `sleep` ở `Emptier` để quan sát luồng `Filler` phải chờ cho đến khi bộ đệm trước đó xử lý xong.

## 7. References & Cross References
- **See Also:** [187-CyclicBarrier.md](187-CyclicBarrier.md), [188-Phaser.md](188-Phaser.md).
- **Prerequisites:** [Memory Allocation] (Quản lý bộ nhớ và Garbage Collection).
- **Official Documentation:** [Exchanger API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Exchanger.html).
