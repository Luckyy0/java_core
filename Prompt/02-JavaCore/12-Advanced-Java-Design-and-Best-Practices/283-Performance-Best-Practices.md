```yaml
Difficulty: Medium
Prerequisites:
  - 131-ArrayList-vs-LinkedList
  - 109-HashMap-Internals
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: High (Câu hỏi tổng hợp đánh giá kĩ năng Senior)
Production Importance: High (Chống Memory Leak và CPU Spikes)
Java Version:
  - All versions
```

# 283 - Nghệ Thuật Tối Ưu (Performance Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

*"Tối ưu hóa sớm (Premature optimization) là cội nguồn của mọi tội lỗi trong lập trình"* - Donald Knuth.

Đừng dành cả ngày để làm cho vòng lặp chạy nhanh hơn 1 mili-giây, trong khi bạn lại gọi API Database bên trong vòng lặp đó và làm chậm hệ thống đi 10 giây! Tối ưu hóa phải dựa trên công cụ đo đạc (Profiler) chứ không phải cảm tính.

Tuy nhiên, có những **Quy tắc thực hành tốt (Best Practices)** mà bạn CẦN PHẢI viết đúng ngay từ đầu để tránh hệ thống sụp đổ khi có tải lớn. Kết thúc bài học, bạn sẽ nắm được 5 quy tắc vàng giúp tối ưu hóa hiệu năng cấp mã nguồn (Code-level) trong Java.

---

## 2. Quy tắc 1: Đừng Tạo Đối Tượng Vô Ích

Tạo đối tượng (`new`) trong Java rất nhanh, nhưng Dọn Rác (Garbage Collection) thì rất chậm. Càng tạo nhiều đối tượng vô ích, GC càng phải dọn nhiều, gây ra hiện tượng Stop-The-World (Dừng cả thế giới - Ứng dụng bị đơ).

**1. Tái sử dụng các đối tượng "Đắt đỏ" (Expensive Objects)**
- *Tránh:* `Pattern.matches("[a-z]+", text)` bên trong vòng lặp. Hàm `matches` sẽ biên dịch chuỗi Regex thành một đối tượng `Pattern` (rất tốn CPU), dùng đúng 1 lần rồi ném đi.
- *Nên:* Khai báo `private static final Pattern p = Pattern.compile("[a-z]+");` và tái sử dụng nó.

**2. Autoboxing bừa bãi**
- *Tránh:* Khai báo `Long sum = 0L;` rồi chạy vòng lặp `for (long i = 0; i < Integer.MAX_VALUE; i++) { sum += i; }`. Vì `sum` là kiểu tham chiếu (`Long`), mỗi lần cộng nó sẽ ngầm tạo ra một Object `Long` mới. Đoạn code trên tạo ra hàng TỈ đối tượng rác!
- *Nên:* Dùng kiểu nguyên thủy `long sum = 0L;`.

---

## 3. Quy tắc 2: Tối Ưu Bộ Nhớ Khi Nối Chuỗi (String)

Chuỗi (`String`) là bất biến. Khi nối chuỗi bằng toán tử `+`, Java sẽ liên tục tạo ra các String mới và vứt String cũ đi.

- *Tránh:* Dùng `+` để nối chuỗi bên TRONG vòng lặp.
```java
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i; // Cực kì tốn RAM và chậm (Tạo 1000 object String mới)
}
```
- *Nên:* Dùng `StringBuilder` (cho single-thread).
```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i); // Nhanh gấp ngàn lần, chỉ thao tác trên mảng char nội bộ
}
String result = sb.toString();
```
*(Lưu ý: Nếu chỉ nối chuỗi đơn giản trên 1 DÒNG CODE `String s = "A" + "B" + "C";`, cứ dùng dấu `+` thoải mái, vì Java Compiler sẽ tự động chuyển nó thành `StringBuilder` tối ưu hóa cho bạn).*

---

## 4. Quy tắc 3: Định Cỡ Trước Cho Collections (Pre-sizing)

`ArrayList` và `HashMap` hoạt động dựa trên mảng nội bộ. Khi bị đầy, chúng phải "Nới Rộng" (Resize). Việc Resize cực kì tốn kém: Tạo mảng mới gấp đôi mảng cũ -> Copy toàn bộ dữ liệu sang -> Vứt mảng cũ đi.

Nếu bạn BIẾT TRƯỚC mình cần chứa bao nhiêu phần tử, hãy thiết lập kích thước (Capacity) ngay lúc khởi tạo.

- *Tránh:*
```java
List<String> list = new ArrayList<>(); // Mặc định capacity = 10
for (int i = 0; i < 100000; i++) {
    list.add("A"); // Bị Resize hàng chục lần (Copy cực chậm)
}
```
- *Nên:*
```java
// Báo trước cho ArrayList: "Tôi cần chỗ cho 100.000 đứa"
List<String> list = new ArrayList<>(100000); 
```

Với `HashMap`, kích thước thật cần truyền vào là: `Số phần tử / Lc (Load factor 0.75) + 1`. Hoặc đơn giản là dùng `HashMap.newHashMap(size)` ở Java 19+.

---

## 5. Quy tắc 4: Chọn Sai Cấu Trúc Dữ Liệu (Algorithm)

Thuật toán quan trọng hơn mọi thủ thuật vi mô (Micro-optimization).

- **Tìm kiếm liên tục:** Đừng dùng `ArrayList.contains()`. Nó chạy vòng lặp tìm từng phần tử, độ phức tạp O(N). Hãy đổ list đó vào `HashSet` và gọi `set.contains()`. Độ phức tạp O(1) (Tìm ra ngay lập tức).
- **Thao tác ở đầu mảng:** Đừng dùng `ArrayList.remove(0)`. Nó sẽ xóa phần tử số 0, sau đó BÊ TOÀN BỘ 1 triệu phần tử đằng sau dịch sang trái 1 ô. Cực kì chậm. Hãy dùng `LinkedList` hoặc `ArrayDeque`.
- **Đồng bộ hóa thừa thãi:** Đừng dùng `Vector` hay `Hashtable`. Chúng khóa (Lock) mọi hàm làm nghẽn luồng. Hãy dùng `ArrayList` / `HashMap` nếu chạy đơn luồng, hoặc `ConcurrentHashMap` nếu chạy đa luồng.

---

## 6. Interview Questions

**1. [Lý Thuyết] Khái niệm "Premature Optimization" (Tối ưu hóa sớm) nghĩa là gì và tại sao nó lại bị chê trách?**
- **Giải thích**: Tối ưu hóa sớm là hành động lập trình viên làm phức tạp hóa mã nguồn (Dùng Bitwise, tránh cấp phát Object, phá vỡ nguyên lý Design Pattern) để nhằm giúp một module chạy nhanh hơn một chút xíu, TRƯỚC KHI thực sự chứng minh được module đó là nút thắt cổ chai (Bottleneck) của hệ thống. 
Nó bị chê trách vì 90% thời gian chạy của phần mềm chỉ nằm ở 10% đoạn code. Việc tối ưu mò mẫm (không dùng công cụ Profiler đo đạc) vừa không tăng đáng kể hiệu năng tổng thể, vừa làm đoạn code trở nên khó đọc, khó bảo trì và dễ sinh ra Bug. Lời khuyên là: Hãy code rõ ràng (Clean code) trước, rồi mới Profiling và tối ưu chỗ nào bị chậm.

**2. [Thực chiến] Bạn được giao tối ưu một phương thức mất tới 10 giây để trả về danh sách Đơn Hàng. Bạn sẽ tiến hành các bước điều tra (Troubleshooting) như thế nào?**
- **Giải thích**: Không bao giờ lao vào soi Source Code ngay. Phải làm theo quy trình:
  (1) **Xác định giới hạn (Boundary):** Thời gian 10s đó bị mất ở Network (do payload quá lớn), ở DB (Query chậm), hay ở CPU (Xử lý Java chậm)?
  (2) **Kiểm tra Database:** Bật log SQL, lấy câu query chạy trực tiếp trên SQL Editor (Dùng lệnh `EXPLAIN`). Xem bảng có thiếu Index không? Có bị tình trạng N+1 Select (trong Hibernate) gọi quá nhiều Query không?
  (3) **Kiểm tra Network/IO:** Xem hàm đó có gọi API bên thứ 3 nào không (Bị Timeout hoặc tốc độ đối tác chậm).
  (4) **Kiểm tra JVM (Code):** Nếu các bước trên đều nhanh, tức là lỗi ở Code Java. Dùng các công cụ Profiler (JProfiler, VisualVM) để xem hàm nào đang ngốn CPU (CPU Profiling) hoặc sinh quá nhiều đối tượng rác gây treo GC (Memory Profiling). Tìm ra đúng đoạn code (Bottleneck) đó và tối ưu.

---

## 7. References & Cross References
- **See Also**: [131-ArrayList-vs-LinkedList.md](../05-Collections-Framework/58-ArrayList.md), [135-String-Pool.md](../02-Java-Language/18-Strings.md)
- **Tools**: JFR, VisualVM, JProfiler (Bài 249, 252).
