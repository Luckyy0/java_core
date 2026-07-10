```yaml
Difficulty: Easy
Prerequisites:
  - 339-Heap-Area
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: High (Câu hỏi kinh điển về khác biệt giữa Java và C++)
Production Importance: High
Java Version:
  - All versions
```

# 347 - Quyền Năng Của Sự Lười Biếng (Garbage Collection Basics) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong ngôn ngữ C/C++, Lập trình viên giống như những ông bố bà mẹ tận tụy. Khi bạn sinh ra một đứa con (Cấp phát Object bằng lệnh `malloc`), bạn phải có trách nhiệm nuôi nó. Khi nó không còn tác dụng, bạn BẮT BUỘC phải tự tay giết nó (Dùng lệnh `free` hoặc `delete`) để trả lại RAM cho hệ điều hành. Nếu bạn quên, RAM máy tính sẽ cạn kiệt dần cho đến khi sập nguồn (Memory Leak).

Đến thời của Java, Lập trình viên trở nên "Lười biếng". Bạn cứ vô tư đẻ ra hàng triệu Object bằng lệnh `new`, rồi vứt chúng chỏng chơ trên Heap Area (Bài 339) mà không bao giờ thèm gọi lệnh xóa.
Bởi vì JVM đã thuê sẵn một đội công nhân vệ sinh mang tên **Garbage Collector (GC) - Bộ Dọn Rác**.

Kết thúc bài học, bạn sẽ hiểu cách GC định nghĩa "Thế nào là Rác", khái niệm Rễ cây (GC Roots) và cái giá phải trả khi dọn rác (Stop-The-World).

---

## 2. Thế Nào Là Rác? (Khái niệm Reachability)

Trong mắt của GC, mọi Object nằm trên Heap mặc định đều là "Nghi phạm là rác". Nó sẽ chỉ tha mạng cho một Object nếu chứng minh được Object đó **Vẫn còn Đang được sử dụng**.

Làm sao để biết một Object đang được sử dụng? GC dùng thuật toán **Mạng nhện (Reachability Graph)**.
- GC bắt đầu từ những điểm neo cực kỳ vững chắc, gọi là **GC Roots (Rễ cây)**. 
- Từ các Rễ này, nó dò theo các sợi tơ (Con trỏ / Tham chiếu) để lan tỏa ra các Object khác. Rồi từ Object đó lại dò tiếp sang Object khác.
- Mọi Object NẰM TRONG MẠNG NHỆN này được đánh dấu là **Alive (Đang sống)**.
- Những Object bị đứt dây, không có bất kỳ rễ cây nào chạm tới được, sẽ bị liệt vào sổ tử: **Garbage (Rác)**. Và sẽ bị tiêu diệt ở vòng quét tiếp theo.

---

## 3. GC Roots Gồm Những Gì?

Câu hỏi phỏng vấn kinh điển: "Cái gì được coi là Rễ (GC Roots) trong Java?"
Dưới đây là 4 loại rễ cây không thể bị lung lay:

1. **Biến Cục Bộ (Local Variables):** Nằm trong Stack Area của các Thread đang chạy (Bài 340). Nếu hàm chưa kết thúc, biến cục bộ trong hàm đó là Rễ.
2. **Biến Tĩnh (Static Variables):** Nằm trong Method Area (Bài 338). Vì nó sống cùng Class, nên nó luôn là Rễ (Rất cẩn thận khi dùng Hashmap static vì nó sẽ cắn RAM không bao giờ nhả).
3. **Luồng (Active Threads):** Chính cái bản thân Thread đang chạy cũng là một cái Rễ.
4. **Biến Native (JNI References):** Các con trỏ đang được dùng bởi mã C/C++ ở Native Method Stack.

---

## 4. Cái Giá Của Việc Dọn Rác (Stop-The-World)

Sự sung sướng nào cũng có cái giá của nó. Để đổi lấy việc Lập trình viên không phải quan tâm đến bộ nhớ, JVM phải trả một cái giá đắt bằng hiện tượng **Stop-The-World (STW)**.

Hãy tưởng tượng bạn đang dọn phòng. Nếu những người trong phòng cứ liên tục quăng đồ đạc lung tung, bạn sẽ vĩnh viễn không bao giờ dọn xong. Bạn phải hét lên: *"Tất cả ĐỨNG IM!"*. Sau khi bạn quét xong, mọi người mới được hoạt động tiếp.

GC của Java cũng vậy. Khi RAM (Heap) sắp đầy, GC sẽ kích hoạt còi báo động:
- **TOÀN BỘ CÁC THREAD ĐANG CHẠY CỦA ỨNG DỤNG BỊ TẠM DỪNG HOÀN TOÀN.**
- Request của khách hàng lúc đó sẽ bị treo lơ lửng (Đóng băng thời gian).
- Đội quân GC ùa vào Heap quét dọn.
- Dọn xong, còi báo động tắt, các Thread chạy tiếp bình thường.

Nếu GC dọn rác tốn 2 giây. Khách hàng của bạn sẽ bị "Lag" giật cục 2 giây. Đó là lý do môn phái **GC Tuning (Tối ưu GC)** ra đời nhằm mục đích bóp ngắn thời gian STW này xuống mức nhỏ nhất (Dưới 10 mili-giây).

---

## 5. Interview Questions

**1. [Cơ chế] Bạn có thể ép JVM dọn rác ngay lập tức bằng cách gọi hàm `System.gc()` được không?**
- **Giải thích**: 
Tuyệt đối KHÔNG THỂ ép buộc.
Khi bạn gọi hàm `System.gc()`, bạn chỉ đang Gửi một LỜI GỢI Ý (Hint / Request) đến JVM rằng: "Này, dọn rác đi".
Quyền quyết định cuối cùng nằm ở JVM. Nếu JVM thấy Heap vẫn còn mênh mông, nó sẽ **Phớt lờ hoàn toàn** lời đề nghị của bạn. Hơn nữa, việc lạm dụng `System.gc()` trong code Production là một Đại Kỵ (Anti-pattern), vì nếu JVM nghe theo, nó sẽ kích hoạt Stop-The-World một cách vô tội vạ làm Server bị lag liên tục. (Nhiều DevOps thậm chí còn truyền cờ `-XX:+DisableExplicitGC` để vô hiệu hóa hoàn toàn hàm này).

**2. [Hack Não] Giả sử tôi có 2 Object A và B. A có một con trỏ trỏ tới B. B cũng có một con trỏ trỏ ngược lại A (Circular Reference - Tham chiếu vòng). Tuy nhiên, cả A và B đều không có Rễ (GC Roots) nào trỏ tới. Theo thuật toán "Đếm tham chiếu (Reference Counting)" của Python/PHP thì chúng không bao giờ chết vì biến đếm luôn = 1. Vậy GC của Java có xóa được chúng không?**
- **Giải thích**: 
GC của Java XÓA ĐƯỢC DỄ DÀNG!
Java KHÔNG SỬ DỤNG thuật toán Reference Counting thô sơ. Nó sử dụng thuật toán **Reachability (Khả năng chạm tới từ GC Roots)**.
Dù A và B có ôm chặt lấy nhau tạo thành vòng tròn, nhưng nếu đứng từ GC Roots, GC không thể nào tìm ra đường để chạm tới A hoặc B. Lập tức, cả khối A và B đều bị phán quyết là RÁC (Đảo hoang ngoài biển) và bị xóa sổ sạch sẽ. Đây là sức mạnh tuyệt đối của Java so với các ngôn ngữ đời cũ.

---

## 6. References & Cross References
- **See Also**: [339-Heap-Area.md](339-Heap-Area.md), [348-Mark-and-Sweep.md](348-Mark-and-Sweep.md) (Thuật toán dọn rác).
- **Concept**: Garbage Collection, Reachability, GC Roots, Stop-The-World, Circular Reference.
