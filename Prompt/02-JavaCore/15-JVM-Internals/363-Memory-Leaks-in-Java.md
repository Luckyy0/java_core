```yaml
Difficulty: Hard
Prerequisites:
  - 347-Garbage-Collection-Basics
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: Extreme (Câu hỏi phân loại Senior)
Production Importance: Extreme (Lỗi chết người phổ biến nhất ở Production)
Java Version:
  - All versions
```

# 363 - Căn Bệnh Ung Thư (Memory Leaks trong Java) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

"Tại sao Java có Garbage Collector (GC) tự động dọn rác rồi mà vẫn bị Rò rỉ bộ nhớ (Memory Leak)?"
Đây là câu hỏi phỏng vấn kinh điển nhằm bóc trần những Lập trình viên chỉ biết cưỡi ngựa xem hoa.

GC không phải là Đấng toàn năng. Nó chỉ dọn những Object **Bị đứt liên lạc (Unreachable)**. Nhưng nếu bạn VÔ TÌNH giữ lại một sợi dây liên lạc tới Object đó, dù bạn CÓ CẢ ĐỜI CŨNG KHÔNG BAO GIỜ XÀI LẠI Object đó nữa, GC vẫn không dám xóa nó.
Đó chính là Căn bệnh ung thư Memory Leak của Java: **Dữ liệu vẫn còn Rễ cây, nhưng về mặt Logic thì đã là Rác**.

Kết thúc bài học, bạn sẽ nhận diện được 4 nguyên nhân kinh điển nhất gây ra rò rỉ bộ nhớ và cách phòng tránh chúng.

---

## 2. Thủ Phạm #1: Lạm dụng `static` Collection

Từ khóa `static` lưu biến vào Method Area (Metaspace), biến đó gắn liền với sự tồn tại của Class. Nó là một **GC Roots bất tử**.
- Giả sử bạn tạo một `public static List<Customer> cache = new ArrayList<>();` để làm bộ nhớ đệm tạm thời cho tốc độ đọc nhanh hơn.
- Mỗi lần User đăng nhập, bạn `cache.add(user)`.
- Khi User đăng xuất, bạn QUÊN xóa User đó khỏi cái List (Code thiếu `cache.remove(user)`).
- **Hậu quả:** Cái List `static` kia ngày càng phình to ra chứa hàng vạn User đã đăng xuất. GC không thể xóa các User đó vì chúng VẪN ĐANG BỊ TRỎ bởi cái List bất tử kia. Lâu ngày, Heap bị vỡ trận (OOM).
*Cách phòng tránh:* Không tự code Cache bằng List/Map. Hãy dùng thư viện Cache (Caffeine, Guava) có cơ chế **Eviction (Tự đuổi cổ dữ liệu cũ)** hoặc dùng WeakHashMap.

---

## 3. Thủ Phạm #2: Kết Nối Chưa Được Đóng (Unclosed Resources)

Khi bạn mở một kết nối (Connection) xuống Database, mở File để đọc, hoặc mở Network Socket.
Bạn tạo ra các Object trong RAM (Bao gồm vùng nhớ Java Heap và vùng nhớ C++ Native của Hệ điều hành).
- Nếu bạn xài xong mà quên gọi hàm `.close()`.
- Sợi dây liên kết vật lý (Socket/File handle) giữa Java và HĐH vẫn bị treo lơ lửng. GC của Java thấy vậy sẽ nghĩ rằng: *"À, HĐH vẫn đang giữ kết nối này, không được xóa"*.
- Lỗi này làm rò rỉ cả Heap lẫn Native Memory. Cực kỳ nghiêm trọng.
*Cách phòng tránh:* Bắt buộc dùng cú pháp **`try-with-resources`** (Có từ Java 7). Nó đảm bảo tự động gọi `.close()` 100% kể cả khi văng Exception.

---

## 4. Thủ Phạm #3: Sát Thủ Vô Hình `ThreadLocal`

Trong Spring Boot hoặc các hệ thống Web (Tomcat), người ta dùng **Thread Pool** (Hồ chứa Luồng). Các Thread (Luồng) KHÔNG bị chết đi sau khi phục vụ xong Request, mà chúng được TRẢ VỀ HỒ để phục vụ khách tiếp theo.

- Nếu bạn dùng biến `ThreadLocal<User>` để cất dữ liệu của khách hàng A vào cái Thread số 1 (Để khỏi truyền biến qua lại giữa các hàm).
- Khi khách hàng A về nhà, bạn QUÊN gọi `ThreadLocal.remove()`.
- Thread số 1 quay về Hồ nghỉ ngơi, mang theo cả dữ liệu của khách hàng A cất sâu trong túi áo của nó.
- Thread 1 là GC Roots đang sống -> Dữ liệu của khách A nằm trong túi nó cũng không thể bị GC xóa.
- Hàng vạn Request đi qua Hồ Thread, túi áo của các Thread ngày càng to ra. (Thậm chí khi khách B dùng trúng Thread 1, khách B lại xài nhầm thông tin của khách A gây lộ lọt bảo mật).
*Cách phòng tránh:* Bất cứ khi nào xài `ThreadLocal`, BẮT BUỘC phải gọi hàm `.remove()` trong khối `finally` trước khi kết thúc Request (Thường đặt ở Filter hoặc Interceptor).

---

## 5. Interview Questions

**1. [Lý thuyết] "Memory Leak" trong Java khác gì so với "Memory Leak" trong C/C++?**
- **Giải thích**: 
- Trong C/C++: Memory Leak là những vùng nhớ mồ côi **HOÀN TOÀN KHÔNG THỂ CHẠM TỚI (Unreachable)**. Bạn cấp phát mảng 10MB, rồi bạn vô tình vứt bỏ (gán Null) con trỏ duy nhất trỏ tới mảng đó mà quên gọi lệnh `free()`. Cục 10MB đó bơ vơ mãi mãi trong RAM.
- Trong Java: Vùng nhớ Unreachable sẽ bị GC hốt sạch sẽ trong 1 nốt nhạc. Memory Leak trong Java là những vùng nhớ **VẪN CÓ THỂ CHẠM TỚI (Reachable)** bằng một con trỏ nào đó (Tức là chưa bị đứt dây khỏi GC Roots), nhưng về mặt Logic (Business) thì ứng dụng không bao giờ xài tới nó nữa. Sự khác biệt này cho thấy GC của Java giải quyết được rò rỉ vật lý, nhưng không giải quyết được rò rỉ do logic code tồi.

**2. [Code] Lớp `WeakHashMap` của Java giải quyết bài toán Memory Leak cho hệ thống Cache như thế nào?**
- **Giải thích**: 
Trong một `HashMap` bình thường (Strong Reference), nếu bạn vứt 1 Object Key vào Map, Map sẽ giữ chặt cái Key đó. GC không thể xóa cái Key.
`WeakHashMap` sử dụng một loại tham chiếu đặc biệt gọi là **WeakReference (Tham chiếu yếu)** cho các Key. 
Điều đó có nghĩa là, nếu cái Key đó KHÔNG CÒN BẤT KỲ MỘT BIẾN NÀO TRONG TOÀN BỘ ỨNG DỤNG trỏ tới (Ngoại trừ bản thân cái Map), thì GC sẽ coi cái Key đó là Rác và Xóa không thương tiếc. Khi Key bị xóa, `WeakHashMap` sẽ tự động phát hiện và Xóa nốt cái Value tương ứng để dọn sạch bộ nhớ. 
Đây là giải pháp kinh điển để làm Cache thông minh: Dữ liệu tự bốc hơi nếu không ai dùng nữa.

---

## 6. References & Cross References
- **See Also**: [347-Garbage-Collection-Basics.md](347-Garbage-Collection-Basics.md) (Khái niệm Reachability), [364-OutOfMemoryError-Analysis.md](364-OutOfMemoryError-Analysis.md).
- **Concept**: Memory Leak, Unintentional Object Retention, ThreadLocal Leak, WeakReference, try-with-resources.
