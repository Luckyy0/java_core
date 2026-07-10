```yaml
Difficulty: Medium
Prerequisites:
  - 340-Stack-Area
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Medium
Production Importance: High (Chẩn đoán lỗi sập luồng)
Java Version:
  - All versions
```

# 365 - Bức Tường Đổ Sập (StackOverflowError Analysis) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `OutOfMemoryError` (OOM) là thảm họa tràn rác (Heap) làm chết cả Server, thì `StackOverflowError` (SOE) là tai nạn "Sập Bàn Làm Việc" (Stack Area). Lỗi này thường nhẹ hơn, nó chỉ giết chết cái Luồng (Thread) xui xẻo gọi trúng đoạn code đó, các luồng khác vẫn có thể sống sót, nhưng cái Request của khách hàng thì chắc chắn sẽ ăn quả HTTP 500.

Nguyên nhân của lỗi này 99.99% đều xuất phát từ tội lỗi Của Lập Trình Viên, không phải do hệ thống.
Kết thúc bài học, bạn sẽ bắt thóp được các mẫu mã (patterns) code kinh điển gây tràn ngăn xếp và cách khắc phục triệt để.

---

## 2. Bản Chất Sự Cố

Hãy nhớ lại Bài 340 (Stack Area).
- Mỗi Thread có 1 Ngăn Xếp (Stack) kích thước cố định (ví dụ 1MB).
- Mỗi khi Thread gọi 1 hàm, nó Push (đè) 1 cái Khung làm việc (Frame) lên Stack.
- Nếu một hàm gọi liên tục các hàm khác mà CHƯA THOÁT RA (Chưa Pop), các Frame sẽ đè lên nhau cao như tòa tháp.
- Khi tòa tháp đụng trần nhà 1MB, BÙM! `StackOverflowError` xuất hiện.

---

## 3. Ba Tội Đồ Gây Sập Tòa Tháp

**Tội đồ #1: Đệ quy vô tận (Infinite Recursion)**
Đây là lỗi sơ đẳng nhất của Dev khi học Đệ quy nhưng quên viết điều kiện dừng (Base case).
```java
public void sayHello() {
    System.out.println("Hello");
    sayHello(); // Gọi lại chính mình vĩnh viễn
}
```

**Tội đồ #2: Lỗi Tham Chiếu Vòng (Circular Reference) trong Serialization**
Đây là lỗi HAY GẶP NHẤT TRÊN SPRING BOOT.
Giả sử bạn có Entity `Author` (1-N) `Book`. 
- Trong Class `Author` có một `List<Book> books`. 
- Trong Class `Book` lại có một biến `Author author`.
Khi bạn trả Entity `Author` ra API, thư viện chuyển đổi JSON (Jackson) sẽ chạy:
- Đọc `Author` -> Đọc thấy List `Book` -> Chạy qua đọc `Book`.
- Mở `Book` ra -> Đọc thấy `Author` -> Lại chạy ngược về đọc `Author`.
Vòng lặp này đè Frame lên Stack hàng triệu lần chỉ trong 1 phần nghìn giây, kết quả là tung SOE đỏ rực màn hình console!
*(Cách Fix: Dùng annotation `@JsonIgnore` ở class Book, hoặc `@JsonManagedReference` / `@JsonBackReference`).*

**Tội đồ #3: Lỗi Regular Expression (Regex) thảm họa**
Nếu bạn viết một chuỗi Regex xử lý cực kỳ phức tạp trên một đoạn Text siêu dài, bộ máy dịch Regex của Java có thể thực hiện thuật toán Quay lui (Backtracking). Việc Quay lui đệ quy quá sâu cũng khiến tòa tháp Stack sụp đổ.

---

## 4. Cách Phân Tích Và Khắc Phục

Khác với OOM (Phải lấy Heap Dump siêu nặng). Lỗi SOE cực kỳ DỄ Fix.
Bởi vì khi tung lỗi, JVM sẽ tự động in ra **Toàn bộ Lịch sử các hàm chồng chéo (Stack Trace)** ngay trên Console hoặc File Log.

**Quy trình:**
1. Mở File Log lên. Bạn sẽ thấy dòng chữ `java.lang.StackOverflowError`.
2. Phía dưới dòng đó là HÀNG NGÀN DÒNG lặp đi lặp lại chỉ đúng 2-3 tên Hàm.
3. Ví dụ: 
```text
at com.lucky.Author.getBooks(Author.java:10)
at com.lucky.Book.getAuthor(Book.java:15)
at com.lucky.Author.getBooks(Author.java:10)
... (Lặp lại 1000 lần)
```
4. Chỉ cần nhìn vào 2 tên hàm bị lặp lại, bạn lập tức mở Source Code ngay dòng đó ra và cắt đứt vòng lặp.

**Có nên tăng `-Xss` không?**
Bạn có thể tăng kích thước Cột chống trời bằng lệnh `-Xss2m` (Tăng lên 2MB mỗi Thread). 
Nhưng tuyệt đối KHÔNG NÊN coi đây là giải pháp chính. Tăng cờ này chỉ giúp ứng dụng Cầm cự lâu hơn được vài mili-giây, còn thuật toán lặp vô tận thì kiểu gì cũng sẽ làm đụng trần. Chỉ dùng `-Xss` khi thuật toán đệ quy của bạn LÀ CÓ ĐIỂM DỪNG, nhưng do số lớn nên độ sâu tự nhiên của nó vượt quá 1MB.

---

## 5. Interview Questions

**1. [Kiến Trúc] Lỗi StackOverflowError có làm sập (Crash) toàn bộ ứng dụng Web (JVM Process) giống như OutOfMemoryError không?**
- **Giải thích**: 
Rất may mắn là KHÔNG (Trong đa số các trường hợp). 
Vì Stack Area thuộc **Sở hữu riêng tư (Thread-private)** của từng Luồng. 
Khi Luồng A (Phục vụ khách hàng A) tung SOE, chỉ cái Luồng A đó bị sập. JVM sẽ ném trả về cho khách hàng A lỗi HTTP 500 (Server Error). Còn cái Luồng B (Phục vụ khách hàng B) với cái Stack B hoàn toàn bình yên vô sự. Tuy nhiên, nếu Luồng A là Luồng Hệ Thống (Ví dụ Luồng chính Main Thread, hoặc Luồng GC), thì cả Server sẽ chết chìm.

---

## 6. References & Cross References
- **See Also**: [340-Stack-Area.md](340-Stack-Area.md), [364-OutOfMemoryError-Analysis.md](364-OutOfMemoryError-Analysis.md).
- **Concept**: StackOverflowError, Stack Trace, Infinite Recursion, Circular Reference JSON.
