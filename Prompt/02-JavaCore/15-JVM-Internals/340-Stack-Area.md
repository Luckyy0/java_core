```yaml
Difficulty: Medium
Prerequisites:
  - 337-JVM-Memory-Areas
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Bản chất hệ thống)
Interview Frequency: High (Cơ chế hoạt động của Đệ quy và Lỗi StackOverflow)
Production Importance: High (Tuning -Xss để chạy nhiều luồng)
Java Version:
  - All versions
```

# 340 - Ngăn Xếp Việc Làm (Stack Area) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu Heap là cái Nhà kho bừa bộn chứa hàng triệu Object dùng chung, thì **Stack Area (Vùng Ngăn Xếp)** là cái Bàn làm việc siêu tốc và cực kỳ ngăn nắp của RIÊNG TỪNG THREAD.

Không có Stack, JVM không thể biết được nó đang đứng ở hàm nào, và chạy xong hàm này thì phải quay về đâu.
Kết thúc bài học, bạn sẽ hiểu cấu trúc của một Khung làm việc (Stack Frame), vì sao gọi hàm quá sâu lại bị tràn Stack, và cách điều chỉnh cấu hình `-Xss` để cân bằng giữa Độ sâu của Hàm và Số lượng Thread tối đa của Server.

---

## 2. Bản Chất Ngăn Xếp (LIFO)

1. **Sinh ra và Tan biến:** Mỗi khi có một Thread (Luồng) mới được sinh ra (Ví dụ: Một Request HTTP mới bay vào Tomcat), JVM sẽ LẬP TỨC cấp phát riêng cho Thread đó một cái Stack. Khi Thread chạy xong và chết đi, cái Stack đó bị Hủy Diệt hoàn toàn.
2. **Cấu trúc LIFO (Vào sau ra trước):** 
   - Khi Thread bắt đầu gọi hàm `A()`, nó tạo ra một **Stack Frame (Khung làm việc)** đại diện cho hàm A, và Đè (Push) cái Frame A đó vào Stack.
   - Bên trong hàm A, nếu nó gọi tiếp hàm `B()`, nó lại tạo ra Frame B và Đè (Push) lên trên đỉnh Stack. LÚC NÀY, hàm A TẠM DỪNG, nhường quyền tính toán cho hàm B ở trên đỉnh.
   - Khi hàm `B()` chạy xong (Gặp lệnh `return`), Frame B LẬP TỨC bị Bật ra (Pop) và Hủy Diệt. 
   - Lúc này Frame A lại lòi ra trên đỉnh, và hàm A tiếp tục chạy.
   - **Tất cả các biến cục bộ (Local variables) bên trong hàm B đều bay màu ngay khoảnh khắc Frame B bị Pop.** => ĐÂY LÀ LÝ DO STACK KHÔNG BAO GIỜ CẦN GARBAGE COLLECTOR ĐI DỌN RÁC!

---

## 3. Mổ Xẻ Một Stack Frame

Mỗi cái Khung làm việc (Frame) của 1 Hàm chứa 3 món đồ nghề chính:

1. **Mảng Biến Cục Bộ (Local Variable Array):** 
   - Một cái mảng chứa TẤT CẢ tham số truyền vào hàm và biến khai báo trong hàm.
   - *Lưu ý:* Nếu biến là kiểu nguyên thủy (`int`, `boolean`), giá trị của nó nằm THẲNG TRONG MẢNG NÀY. Nếu biến là kiểu Object (`Customer c = new Customer()`), cái mảng này chỉ chứa CON TRẢ (Địa chỉ RAM) chỉ thẳng ra ngoài bãi rác Heap Area.
2. **Ngăn xếp Toán hạng (Operand Stack):** 
   - Đây là cái Máy tính bỏ túi (Calculator) của hàm. 
   - Ví dụ gặp phép tính `a = 5 + 3`. JVM sẽ Bỏ (Push) số 5 vào Operand Stack, Push số 3 vào. Sau đó gọi lệnh `iadd` (Cộng 2 số nguyên), lấy 5 và 3 ra cộng, được số 8, rồi lại Push số 8 vào lại Operand Stack.
3. **Dữ liệu Khung (Frame Data):** 
   - Chứa thông tin để quay về hàm gọi trước đó (Return Address).
   - Chứa các tham chiếu để lấy các Hằng số từ Constant Pool (Method Area).
   - Bắt các Exception nếu xảy ra lỗi trong hàm.

---

## 4. Tùy Chỉnh Kích Thước Stack (-Xss)

Mỗi cái Stack được JVM cấp một mức dung lượng cố định Mặc định (Thường là `1MB` trên Linux 64-bit).
Bạn có thể cấu hình nó qua cờ `-Xss`. Ví dụ: `-Xss256k` (Cấp 256 Kilobytes cho mỗi Thread).

**Bài toán Đánh đổi (Trade-off) tử thần:**
Hệ điều hành của bạn có tổng cộng 2GB RAM trống.
- **Tình huống 1:** Bạn giữ nguyên mặc định `-Xss1m`. Mỗi Thread tốn 1MB. HĐH có thể tạo tối đa 2000 Threads (2000 người dùng đồng thời).
- **Tình huống 2:** Bạn bóp nhỏ Stack lại `-Xss256k`. Mỗi Thread chỉ tốn 0.25MB. HĐH có thể tạo TỐI ĐA 8000 Threads (Siêu chịu tải).
- **Nhưng... Rủi ro của Tình huống 2:** Vì cái Stack bị bóp quá nhỏ, nó chỉ chứa được khoảng 500 cái Stack Frames. Nếu code của bạn gọi hàm A -> B -> C quá sâu (Đặc biệt là đệ quy), đến Frame thứ 501 nó sẽ đụng nóc Stack và VĂNG LỖI `java.lang.StackOverflowError` làm chết luồng ngay lập tức.

---

## 5. Interview Questions

**1. [Bảo Mật / Đa luồng] Tại sao các biến Cục bộ (Local Variables) bên trong một Hàm lại tuyệt đối an toàn với đa luồng (Thread-safe) mà không cần dùng từ khóa `synchronized`?**
- **Giải thích**: 
Bởi vì cấu trúc vật lý của Stack. Stack Area là Lãnh địa Tư hữu (Thread-private). 
Khi Thread 1 và Thread 2 cùng gọi hàm `calculate()`, JVM sẽ tạo ra **2 cái Stack Frame HOÀN TOÀN TÁCH BIỆT** nằm trong 2 cái Stack Area khác nhau của 2 Thread. Biến `int x = 5` của Thread 1 nằm vật lý ở một nơi hoàn toàn khác với biến `int x = 5` của Thread 2. Chúng không bao giờ có thể ghi đè hay dẫm chân lên nhau. (Trừ khi biến cục bộ đó là một con trỏ trỏ ra ngoài Heap Area, lúc đó mới cần đồng bộ hóa ở cấp độ Heap).

**2. [Sự Cố] Tôi gọi một hàm Đệ quy tính giai thừa. Mã nguồn chạy tốt khi tính đến giai thừa của 5000. Nhưng khi tính giai thừa của 10,000, nó văng `StackOverflowError`. Có cách nào khắc phục mà không cần sửa cờ `-Xss` không?**
- **Giải thích**: 
Lỗi xảy ra vì Đệ quy liên tục Push các Stack Frame mới lên nhau mà chưa kịp Pop, dẫn đến đụng nóc `-Xss`.
Cách khắc phục triệt để không phải là tăng `-Xss` (Vì tăng kiểu gì cũng sẽ có lúc đụng nóc nếu số lớn hơn), mà là **Khử đệ quy**.
Hãy viết lại hàm tính giai thừa bằng **Vòng lặp (For/While)**. Vòng lặp `while` chỉ chạy lặp đi lặp lại bên trong MỘT Stack Frame duy nhất (Nó chỉ Push/Pop dữ liệu vào cái máy tính con Operand Stack của nó). Do đó, vòng lặp tỷ lần cũng KHÔNG BAO GIỜ GÂY TRÀN STACK!

---

## 6. References & Cross References
- **See Also**: [339-Heap-Area.md](339-Heap-Area.md), [365-StackOverflowError-Analysis.md](365-StackOverflowError-Analysis.md).
- **Concept**: LIFO, Stack Frame, Thread-Safety, Tail-Call Optimization (Lưu ý: Java không hỗ trợ tự động tối ưu hóa Đệ quy đuôi như Scala).
