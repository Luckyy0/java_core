```yaml
Difficulty: Extreme
Prerequisites:
  - 176-ForkJoinPool
  - Cấu trúc dữ liệu Deque (Double-Ended Queue)
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: High (Câu hỏi chốt hạ để đạt rank Senior/Architect)
Production Importance: High (Thuật toán cốt lõi làm nên sức mạnh của Parallel Stream và CompletableFuture)
Java Version:
  - 1.7
```

# 177 - Thuật toán Work-Stealing (Đánh cắp công việc)

## 1. Mục tiêu học tập (Learning Objective)
Nếu bạn nghĩ `ForkJoinPool` chỉ là một Thread Pool thông thường thì đó là một thiếu sót lớn. Đằng sau nó là một thuật toán lập lịch rất hiệu quả: **Work-Stealing (Đánh cắp công việc)**. 
Kết thúc bài này, bạn sẽ hiểu được tại sao một luồng (Thread) lại cần lấy công việc của luồng khác, tại sao việc lấy công việc lại diễn ra ở cuối hàng đợi (tail) thay vì ở đầu (head), và cách cơ chế này giảm thiểu tranh chấp khóa (lock-free) để tối ưu hiệu suất. Nắm vững thuật toán này sẽ giúp bạn hiểu sâu hơn về thiết kế hệ thống xử lý đồng thời.

## 2. Nút thắt cổ chai của hàng đợi tập trung (The Bottleneck of Centralized Queue)

Hãy nhìn lại kiến trúc cổ điển của `ThreadPoolExecutor`:
- **Kiến trúc:** Hệ thống có nhiều luồng xử lý (worker threads), nhưng tất cả đều chia sẻ chung **một** hàng đợi công việc duy nhất (Centralized Queue).
- **Vấn đề:** Khi các luồng hoàn thành công việc và muốn lấy nhiệm vụ mới, tất cả phải truy cập vào cùng một hàng đợi này.
- **Tranh chấp khóa (Lock Contention):** Hàng đợi dùng chung yêu cầu cơ chế đồng bộ hóa để đảm bảo an toàn luồng (thread-safe). Điều này có nghĩa là tại một thời điểm, chỉ có một luồng được phép lấy công việc, các luồng khác phải chuyển sang trạng thái chờ (WAITING hoặc BLOCKED). Số lượng luồng càng lớn, mức độ tranh chấp khóa càng cao, dẫn đến lãng phí tài nguyên CPU chỉ để chờ đợi.

---

## 3. Kiến trúc của thuật toán Work-Stealing (The Work-Stealing Architecture)

Để giải quyết vấn đề tranh chấp, tác giả Doug Lea đã thiết kế lại cấu trúc hàng đợi. Thay vì dùng chung một hàng đợi trung tâm, **mỗi luồng làm việc (worker thread) sẽ sở hữu một hàng đợi công việc của riêng mình.**

Hàng đợi này được cài đặt dưới dạng **`Deque` (Double-Ended Queue - Hàng đợi hai đầu)**, cho phép thêm và lấy phần tử ở cả hai đầu: đỉnh (head) và đáy (tail).

### Cơ chế hoạt động của luồng với hàng đợi nội bộ:
1. **Khi tạo thêm công việc (Push):** Quá trình xử lý đệ quy chia nhỏ bài toán (fork). Luồng sẽ giữ lại một nửa để trực tiếp xử lý, và **đẩy nửa còn lại vào đỉnh (head)** của hàng đợi nội bộ. 
2. **Khi lấy công việc để xử lý (LIFO - Last In First Out):** Khi luồng hoàn thành công việc hiện tại, nó sẽ tự động lấy nhiệm vụ tiếp theo từ **đỉnh (head)** của hàng đợi nội bộ. Việc xử lý công việc vừa được thêm vào (LIFO) giúp luồng hoạt động mượt mà, độc lập với độ phức tạp O(1) mà không gặp phải tranh chấp với các luồng khác.

---

## 4. Logic đánh cắp công việc (The Stealing Logic)

**Điều gì sẽ xảy ra nếu một luồng xử lý xong toàn bộ công việc trong hàng đợi của nó?**

Trong `ThreadPoolExecutor` truyền thống, một luồng khi hết việc sẽ rơi vào trạng thái WAITING để chờ có nhiệm vụ mới được thêm vào, gây lãng phí tài nguyên CPU.
Nhưng trong `ForkJoinPool`, các luồng được thiết kế để tận dụng tối đa chu kỳ CPU. Khi một luồng hết việc, nó sẽ trở thành **kẻ đánh cắp (stealer)**:
- Nó sẽ kiểm tra ngẫu nhiên hàng đợi của các luồng khác xem có luồng nào đang bị quá tải (còn nhiều công việc chưa xử lý) hay không.
- Nếu tìm thấy, nó sẽ "đánh cắp" bớt công việc từ hàng đợi của luồng đó để xử lý, giúp cân bằng tải trên toàn hệ thống. 

> [!IMPORTANT]
> **Nguyên tắc cốt lõi của Work-Stealing:** Khi một luồng tiến hành đánh cắp công việc, nó luôn lấy từ **đáy (tail)** của hàng đợi của luồng khác, tuyệt đối không lấy từ đỉnh (head) - nơi mà luồng chủ đang liên tục đẩy và lấy công việc. Lúc này, luồng đánh cắp hoạt động theo cơ chế FIFO (First In First Out).

---

## 5. Tại sao lại lấy công việc từ đáy? (Why Steal From The Tail?)

Đây là một câu hỏi phỏng vấn quan trọng về thiết kế hệ thống phân tán và đồng thời: 
*Tại sao luồng chủ lấy công việc từ đỉnh (LIFO), nhưng luồng đánh cắp lại lấy công việc từ đáy (FIFO)?*

Có 2 lý do kỹ thuật vô cùng quan trọng:

1. **Giảm thiểu tranh chấp (Minimal Contention / Lock-Free):** Luồng chủ liên tục thao tác (push/pop) với công việc ở đầu (head) hàng đợi. Trong khi đó, luồng đánh cắp lại âm thầm lấy công việc ở cuối (tail) hàng đợi. Nhờ thao tác ở hai phía đối lập nhau của Deque, **cả hai luồng gần như không bao giờ xảy ra tranh chấp khóa** (ngoại trừ khi hàng đợi chỉ còn đúng 1 phần tử). Điều này giúp thiết kế có thể sử dụng các thao tác lock-free CAS (Compare-And-Swap) nhẹ nhàng thay vì dùng khóa chặn (blocking), duy trì hiệu năng tốt nhất.
2. **Kích thước khối công việc lớn nhất (Largest Chunk Heuristic):** Trong thuật toán chia để trị (Fork/Join), các nhiệm vụ bị đẩy vào đầu tiên (nằm ở đáy) là những khối công việc chưa bị chia nhỏ, mang khối lượng xử lý lớn nhất. Luồng đánh cắp lấy nhiệm vụ ở đáy đồng nghĩa với việc nó mang về một khối lượng công việc đủ lớn để tự nó tiếp tục chia nhỏ (fork) vào hàng đợi của chính nó. Nếu luồng đánh cắp lấy từ đỉnh (nơi các công việc đã bị chia nhỏ tới hạn), nó sẽ hoàn thành rất nhanh và phải liên tục đi tìm việc để đánh cắp, tạo ra overhead (chi phí quản lý hệ thống) cực kỳ lớn. 

---

## 6. Tính cục bộ của dữ liệu (Memory Locality)

Việc luồng chủ liên tục lấy công việc từ đỉnh hàng đợi của nó (LIFO) mang lại một lợi thế khổng lồ về mặt phần cứng:
**Tính cục bộ của bộ nhớ đệm (Data Cache Locality).** 

Dữ liệu của nhiệm vụ vừa được đẩy vào hàng đợi có xác suất rất cao vẫn còn lưu trên **bộ nhớ đệm L1/L2 Cache của CPU**. Việc luồng lấy lại nhiệm vụ đó ra ngay lập tức để thực thi giúp CPU có thể truy xuất dữ liệu một cách trực tiếp từ Cache với tốc độ cao, thay vì phải tìm kiếm dưới RAM hệ thống. Điều này tối ưu hóa tối đa chu kỳ xử lý của CPU. 

---

## 7. Câu hỏi phỏng vấn (Interview Questions)

**1. [Deep] Trong cơ chế Work-Stealing, có khả năng xảy ra tranh chấp (contention) giữa luồng chủ và luồng đánh cắp hay không? Hệ thống xử lý thế nào?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết về điểm tranh chấp duy nhất (Contention Endpoint) trên Deque.
- **Giải thích / Trả lời:** Hoàn toàn có thể. Tranh chấp xảy ra khi hàng đợi (Deque) chỉ còn đúng **một** nhiệm vụ duy nhất. Lúc này, luồng chủ lấy từ đỉnh (LIFO) và luồng đánh cắp lấy từ đáy (FIFO) sẽ cùng trỏ vào một mục tiêu. Để xử lý mà không làm giảm hiệu suất, `ForkJoinPool` không sử dụng từ khóa `synchronized` nặng nề của OS. Thay vào đó, nó sử dụng cơ chế so sánh đổi nguyên tử **CAS (Compare-And-Swap)** của CPU. Luồng nào thực hiện CAS thành công sẽ lấy được nhiệm vụ. Luồng thất bại (nhận kết quả null) sẽ hiểu rằng nhiệm vụ đã bị lấy đi, và lập tức chuyển qua hàng đợi của một luồng khác để đánh cắp công việc, nhờ vậy tránh được việc bị chặn chờ (Blocked). 

**2. [System Design] Có nên chia nhỏ công việc trong ForkJoinPool tới mức tối đa (ví dụ: xử lý đệ quy đến từng phần tử đơn lẻ của mảng) để các luồng phân chia việc càng chi tiết càng tốt không?**
- **Mục đích của câu hỏi:** Hiểu về tác dụng phụ khi chia tác vụ quá nhỏ (Over-Forking).
- **Giải thích / Trả lời:** Không, đây là một lỗi thiết kế nghiêm trọng. Cơ chế Work-Stealing vẫn đi kèm với chi phí quản lý (overhead) như chi phí cấp phát đối tượng tác vụ, quản lý hàng đợi, đồng bộ CAS... Nếu công việc cơ sở (base case) quá nhỏ, ví dụ chỉ mất vài phần triệu giây để hoàn thành, thì thời gian luồng tiêu tốn để phân chia đệ quy, tạo đối tượng và đi đánh cắp công việc sẽ lớn hơn rất nhiều so với thời gian thực sự xử lý logic. Để tối ưu hóa, ngưỡng dừng đệ quy (Base Case Threshold) cần đủ lớn (ví dụ: kích thước tối thiểu là 10,000 phần tử) để hiệu năng mang lại từ chạy song song bù đắp được chi phí quản lý overhead. 

## 8. Bài tập thực hành (Exercises)

- **Cơ bản (Basic):** Triển khai một chương trình sử dụng `ForkJoinPool` để chia nhỏ mảng. Bên trong hàm `compute()`, in ra tên luồng đang chạy bằng `Thread.currentThread().getName()` và in mã băm của đối tượng nhiệm vụ bằng `System.identityHashCode(this)`. Khi đối chiếu console log, bạn sẽ nhận ra một số nhiệm vụ được tạo ra bởi luồng này nhưng lại được in ra và thực thi bởi một luồng có tên hoàn toàn khác. Đây chính là minh chứng thực tế cho việc một luồng đã đánh cắp và thực thi thành công nhiệm vụ của luồng kia.
- **Triển khai (Implementation):** Viết một đoạn code dùng đệ quy để xử lý một mảng lớn (ví dụ: 10 triệu phần tử) nhưng cố ý **bỏ quên điều kiện dừng đệ quy (Base Case)**, hoặc thiết lập ngưỡng dừng bằng 1. Theo dõi hệ thống để thấy chương trình sẽ lỗi ngay lập tức vì đệ quy tràn bộ nhớ `StackOverflowError`, hoặc tiêu hao toàn bộ bộ nhớ do tạo ra hàng triệu đối tượng thừa `OutOfMemoryError`. Bài tập này minh họa sinh động hậu quả của việc lạm dụng chia cắt tác vụ (Over-Forking). 

## 9. Tham khảo (References & Cross References)
- **See Also:** [176-ForkJoinPool.md](176-ForkJoinPool.md).
- **Prerequisites:** [81-BlockingQueue.md](../05-Collections-Framework/81-BlockingQueue.md).
- **Official Documentation:** [ForkJoinPool API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html).
