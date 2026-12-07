```yaml
Difficulty: Medium
Prerequisites:
  - 186-CountDownLatch
Estimated Reading Time: 25 min
Estimated Practice Time: 15 min
Interview Frequency: Medium (Hay bị vặn hỏi điểm giống và khác với CountDownLatch)
Production Importance: High (Chốt chặn cho các thuật toán tính toán chia nhỏ Map-Reduce hoặc xử lý batch định kỳ)
Java Version:
  - 1.5
```

# 187 - Rào cản chu kỳ đa tuyến (CyclicBarrier)

## 1. Learning Objective (Mục tiêu học tập)

Nếu `CountDownLatch` là một cơ chế đồng bộ chỉ sử dụng được 1 lần, thì **`CyclicBarrier`** giống như một điểm tập kết có thể tái sử dụng. Tưởng tượng một nhóm 5 người hẹn nhau; 4 người tới trước phải đứng chờ tại điểm hẹn. Khi người cuối cùng (thứ 5) tới nơi, rào cản sẽ mở ra để cả 5 người cùng tiếp tục đi tiếp. Điểm đặc biệt là sau khi mở, `CyclicBarrier` tự động đóng lại để sẵn sàng đón nhóm tiếp theo (dùng lại vô hạn lần).
Kết thúc bài này, bạn bắt buộc phải hiểu rõ `CyclicBarrier` khác biệt với `CountDownLatch` ở điểm nào, lệnh chờ `await()` hoạt động ra sao, cùng kỹ thuật viết **Barrier Action** (hành động được thực thi bởi thread đến cuối cùng trước khi rào cản được mở).

## 2. The Meeting Point (Điểm tập kết)

Khởi tạo một `CyclicBarrier`:
```java
// Tạo một rào cản yêu cầu đủ 5 thread tham gia mới mở ra.
CyclicBarrier barrier = new CyclicBarrier(5);
```

**Hoạt động cốt lõi:**
- **Không chia tách việc đếm và chờ:** Ở `CountDownLatch` có phương thức đếm lùi `countDown()` riêng và phương thức đứng chờ `await()` riêng. Còn ở `CyclicBarrier`, nó chỉ dùng đúng một lệnh duy nhất là **`barrier.await()`**.
- Khi thread thứ 1 gọi lệnh `barrier.await()`, lập tức nó bị blocked và chuyển sang trạng thái chờ tại rào cản.
- Các thread thứ 2, 3, 4 cũng gọi lệnh `barrier.await()` và chuyển sang trạng thái chờ.
- **Khi thread thứ 5 tới:** Thread này gọi lệnh `barrier.await()`. Rào cản mở ra, tất cả 5 thread đồng loạt được đánh thức và tiếp tục chạy đoạn code phía sau lệnh chờ.

---

## 3. The Reusable Magic (Khả năng tái sử dụng)

Hạn chế của `CountDownLatch` (Bài 186) nằm ở chỗ không thể reset lại giá trị đếm ban đầu. Nhưng với `CyclicBarrier`:
**Ngay khi nhóm 5 thread vừa vượt qua rào cản**, rào cản lập tức tự động đóng lại và số lượng đếm được khôi phục về đúng 5. Nó sẵn sàng đón nhóm thread tiếp theo tham gia chờ. Đặc tính này cực kỳ tối ưu cho các tiến trình xử lý công việc tuần hoàn (Cyclic Batch Processing).

---

## 4. The Barrier Action (Đặc quyền của thread đến muộn nhất)

Java cung cấp một tính năng cho phép thực thi một đoạn mã (Runnable) ngay khi rào cản bị phá vỡ. Đặc quyền này thuộc về thread đến cuối cùng.
Khởi tạo:
```java
Runnable action = () -> {
    System.out.println("Tôi là thread cuối cùng! Đợi tôi tổng hợp dữ liệu của 4 thread kia xong rồi tất cả cùng chạy tiếp.");
};
CyclicBarrier barrier = new CyclicBarrier(5, action);
```
- Khi thread 1, 2, 3, 4 gọi `await()`, chúng sẽ chờ mà không có mã bổ sung nào được chạy.
- Khi thread thứ 5 tới, TRƯỚC KHI rào cản đánh thức 4 thread kia, hệ điều hành sẽ yêu cầu thread thứ 5 thực thi khối lệnh `Runnable` này. Sau khi nó chạy xong việc tổng hợp dữ liệu, rào cản mới đánh thức 5 thread để cùng chạy tiếp. Ứng dụng phổ biến nhất là trong các thuật toán Map-Reduce, dùng để gom kết quả lại.

---

## 5. The Broken Barrier Exception (Hiệu ứng sập rào cản dây chuyền)

> [!CAUTION]
> 5 thread đang đứng chờ ở rào cản. Bỗng nhiên 1 thread gặp sự cố và kết thúc sớm (bị interrupted hoặc lỗi timeout). Chuyện gì sẽ xảy ra với 4 thread còn lại đang chờ?

Cơ chế của `CyclicBarrier` là: **Một thread thất bại, toàn bộ đều bị hủy bỏ.**
- Nó chuyển trạng thái rào cản thành lỗi (Broken).
- Toàn bộ 4 thread đang chờ sẽ bị đánh thức và ném ra ngoại lệ `BrokenBarrierException`. Bắt buộc tất cả đều phải hủy bỏ tác vụ hiện tại. Đây là cơ chế bảo vệ khắt khe nhưng giúp ngăn ngừa tình trạng treo vĩnh viễn (deadlock) khi một thread không thể hoàn thành nhiệm vụ để kích hoạt rào cản.

---

## 6. Interview Questions

**1. [Deep] Hãy so sánh sự khác biệt cốt lõi giữa `CountDownLatch` và `CyclicBarrier`. Điểm khác biệt quan trọng nhất về cơ chế hoạt động là gì?**
- **Mục đích của câu hỏi:** Đánh giá mức độ hiểu biết về 3 sự khác biệt lớn nhất giữa hai cơ chế đồng bộ.
- **Giải thích / Trả lời:** Có 3 điểm khác biệt chính:
    1. **Khả năng tái sử dụng (Reusability):** `CountDownLatch` dùng đúng 1 lần khi bộ đếm về 0 là không thể dùng lại. `CyclicBarrier` sẽ tự động reset bộ đếm khi rào cản mở để phục vụ chu kỳ tiếp theo.
    2. **Ai đợi ai (Who waits):** `CountDownLatch` thường dùng cho mô hình "1 thread chính chờ N thread phụ hoàn thành công việc" (1 đợi N). Còn `CyclicBarrier` là "N thread cùng đứng chờ nhau, đủ N thread thì cùng đi tiếp" (N đợi đủ N).
    3. **Trạng thái lỗi (Broken State):** Với `CountDownLatch`, nếu 1 thread chết, thread đang đứng chờ sẽ không bị ảnh hưởng (mặc dù có thể bị treo vĩnh viễn nếu đếm không về 0). `CyclicBarrier` nếu 1 thread gặp lỗi, các thread khác đang chờ sẽ lập tức bị ném ngoại lệ `BrokenBarrierException` và hủy bỏ công việc.

**2. [System Design] Có nên chọn `CyclicBarrier` để làm cơ chế cho thread chính (main thread) chờ một tác vụ nền chạy xong không? Giống như mô hình nhạc trưởng trong `CountDownLatch`?**
- **Mục đích của câu hỏi:** Tránh việc hiểu sai và áp dụng sai kiến trúc của `CyclicBarrier`.
- **Giải thích / Trả lời:** Hoàn toàn không nên. Nếu bạn thiết kế 1 thread chính chờ 3 thread khác chạy xong và sử dụng `CyclicBarrier(4)`, thread chính sẽ phải gọi `await()`. Nếu thread chính gọi `await()` trước, nó sẽ bị block. Điều này không phù hợp với mục đích của `CyclicBarrier`. `CyclicBarrier` nên được dành riêng cho mô hình "các thread cùng tham gia xử lý độc lập, chạy đến điểm giao cắt thì đợi nhau, rồi lại cùng chạy tiếp". `CountDownLatch` mới là sự lựa chọn hợp lý nhất cho việc một server chờ các dịch vụ chạy xong ở giai đoạn khởi động (bootstrap).

**3. [Basic] Khi sử dụng phương thức `barrier.await(2, TimeUnit.SECONDS)`. Chuyện gì xảy ra nếu 1 thread phải chờ quá 2 giây mà bộ đếm chưa đủ số lượng yêu cầu (ví dụ thiếu 1 thread)? OS sẽ ném ra lỗi gì và các thread đang chờ khác sẽ bị ảnh hưởng ra sao?**
- **Mục đích của câu hỏi:** Hiểu cơ chế timeout và trạng thái Broken của rào cản.
- **Giải thích / Trả lời:** Khác hoàn toàn với `CountDownLatch` (chỉ trả về `false` khi timeout). Khi một thread chờ tại rào cản bị hết thời gian (timeout), nó sẽ bị ném ngoại lệ `TimeoutException`.
Cơ chế hủy dây chuyền cũng lập tức được kích hoạt: các thread khác đang chờ (dù không set timeout hoặc thời gian timeout chưa hết) cũng sẽ bị đánh thức và ném ngoại lệ `BrokenBarrierException`. Rào cản chuyển sang trạng thái bị phá vỡ (Broken) và tất cả hủy bỏ việc chờ đợi.

## 8. Exercises

- **Basic:** Tạo `CyclicBarrier(3)`. Viết vòng lặp for khởi tạo 3 thread. Bên trong mỗi thread gọi `Thread.sleep()` ngẫu nhiên để mô phỏng thời gian chạy. Khi chạy xong, mỗi thread in ra console "Thread X tới điểm tập kết" và gọi `await()`. Sau rào cản, in ra "Tiếp tục chạy phần code phía sau". Quan sát console để thấy cả 3 thread đều in ra kết quả chờ, và khi thread thứ 3 gọi `await()` thì cả 3 cùng đồng loạt thực thi tiếp.
- **Implementation:** Viết chương trình mô phỏng cơ chế ném `BrokenBarrierException`. Tạo `CyclicBarrier(4)`. Cho 3 thread gọi `await()` và chờ. Ở thread chính (main thread), chờ 2 giây sau đó cố tình gọi `thread1.interrupt()` để ngắt thread 1. Quan sát console để thấy thread 1 ném lỗi `InterruptedException`, còn 2 thread đang chờ kia sẽ bị đánh thức và ném lỗi `BrokenBarrierException`. Điều này chứng minh hiệu ứng sập rào cản dây chuyền (domino) của `CyclicBarrier`.

## 9. References & Cross References
- **See Also:** [186-CountDownLatch.md](186-CountDownLatch.md).
- **Prerequisites:** Tư duy lập trình Map-Reduce và xử lý theo đợt (Batch Processing).
- **Official Documentation:** [CyclicBarrier API (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CyclicBarrier.html).
