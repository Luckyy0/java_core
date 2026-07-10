```yaml
Difficulty: Easy
Prerequisites:
  - 107-Equals-and-HashCode
  - 178-Thread-Safety-Issues
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: High (Thường xuất hiện trong các bài test trắc nghiệm)
Production Importance: High (Những lỗi cơ bản nhưng gây hậu quả nghiêm trọng)
Java Version:
  - All versions
```

# 284 - Những Cái Bẫy Chết Người (Common Java Pitfalls) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Java là một ngôn ngữ chặt chẽ, nhưng nó vẫn chứa những "cái bẫy" (Pitfalls) do tính chất lịch sử để lại. Những lập trình viên Junior thường xuyên rơi vào những cái bẫy này, dẫn đến những con Bug cực kì ngớ ngẩn (nhưng khó tìm).

Kết thúc bài học, bạn sẽ nhận diện được 5 cái bẫy kinh điển nhất trong Java và cách phòng tránh chúng.

---

## 2. Bẫy Số 1: Toán Tử `==` vs Phương Thức `equals()`

Đây là lỗi phổ biến nhất của người mới học Java.
Trong Java, toán tử `==` so sánh **ĐỊA CHỈ Ô NHỚ (Reference/Identity)**. Nó chỉ đúng nếu hai biến trỏ vào CÙNG MỘT đối tượng trên Heap.
Phương thức `equals()` so sánh **GIÁ TRỊ (Value/State)** của hai đối tượng.

*Bẫy:*
```java
String a = new String("Java");
String b = new String("Java");
System.out.println(a == b); // FALSE! (Chết người ở đây)
System.out.println(a.equals(b)); // TRUE
```
*Đặc biệt nguy hiểm với Wrapper Classes (Integer Cache):*
```java
Integer x = 100;
Integer y = 100;
System.out.println(x == y); // TRUE (Do Integer Cache từ -128 đến 127)

Integer z = 200;
Integer w = 200;
System.out.println(z == w); // FALSE! (Khu vực ngoài Cache tạo Object mới)
```
**Quy tắc:** TUYỆT ĐỐI không dùng `==` để so sánh String hay bất kì Object nào. Chỉ dùng `==` cho các kiểu nguyên thủy (int, boolean, double).

---

## 3. Bẫy Số 2: Sai Lầm Tỉ Đô (NullPointerException)

Tony Hoare (người phát minh ra null) gọi nó là "Sai lầm tỉ đô" vì nó đã gây ra thiệt hại hàng tỷ USD cho ngành phần mềm.
Lỗi xảy ra khi bạn gọi hàm hoặc biến trên một con trỏ có giá trị `null`.

*Bẫy:*
```java
String status = getStatus(); // Có thể trả về null
if (status.equals("ACTIVE")) { ... } // BOOM! NullPointerException!
```
*Cách phòng tránh (Yoda Condition):*
Luôn đặt hằng số (Constant) lên trước. Hằng số không bao giờ null.
```java
if ("ACTIVE".equals(status)) { ... } // Rất an toàn, trả về false nếu status là null
```
*Hoặc dùng `Objects.equals(a, b)` ở Java 7+.*

---

## 4. Bẫy Số 3: Lỗi Sửa Đổi Đồng Thời (ConcurrentModificationException)

Lỗi này không nhất thiết phải do Multi-threading gây ra. Nó xảy ra khi bạn cố gắng THÊM hoặc XÓA phần tử của một Collection trong khi đang DUYỆT qua nó bằng vòng lặp `for-each`.

*Bẫy:*
```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (String s : list) {
    if (s.equals("B")) {
        list.remove(s); // BOOM! ConcurrentModificationException
    }
}
```
**Tại sao?** Vòng lặp `for-each` ngầm sử dụng `Iterator`. Nếu bạn gọi hàm `list.remove()` (của List), Iterator không hề hay biết cấu trúc đã bị đổi, nó phát hiện số lượng bị sai và ném Exception ngay lập tức (Fail-Fast).

*Cách phòng tránh:*
1. Dùng trực tiếp hàm xóa của Iterator:
```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("B")) it.remove(); // HỢP LỆ!
}
```
2. Dùng Java 8: `list.removeIf(s -> s.equals("B"));` (Cực kì ngắn gọn).

---

## 5. Bẫy Số 4: Nuốt Chửng Exception (Swallowing Exceptions)

Lập trình viên hay viết try-catch nhưng để trống phần catch, hoặc chỉ in ra console rồi đi tiếp.

*Bẫy:*
```java
try {
    saveToDatabase();
} catch (Exception e) {
    // Để trống (Nuốt lỗi)
    // Hoặc e.printStackTrace(); (Rác log)
}
System.out.println("Lưu thành công!"); // Lừa dối người dùng!
```
**Quy tắc:** 
- Đừng bao giờ bắt lỗi `Exception` chung chung. Hãy bắt lỗi cụ thể `SQLException`.
- Đừng bao giờ nuốt lỗi. Bét nhất phải ghi vào File Log (dùng `log.error("Lỗi: ", e)`). Nếu không xử lý được, hãy ném nó lên tầng trên (Rethrow).

---

## 6. Interview Questions

**1. [Lý Thuyết] Lỗi Rò rỉ bộ nhớ (Memory Leak) trong Java thường xảy ra do đâu, mặc dù Java đã có Garbage Collector (GC)?**
- **Giải thích**: Rò rỉ bộ nhớ xảy ra khi một đối tượng không còn cần thiết cho logic nghiệp vụ nữa, nhưng nó vẫn bị GIỮ LẠI (Referenced) bởi một object sống khác (thường là các mảng/Collections tĩnh `static`). Vì con trỏ vẫn còn, GC không dám xóa nó.
  - Các nguyên nhân kinh điển:
  (1) Nhét dữ liệu vào một `static HashMap` hoặc Caching vô thời hạn mà quên viết cơ chế xóa (Eviction).
  (2) Quên đóng (Close) các tài nguyên IO, Database Connection (Dù GC xóa object, nhưng Resource ở HĐH chưa giải phóng).
  (3) Dùng `ThreadLocal` trong môi trường ThreadPool (như Tomcat) nhưng quên gọi hàm `remove()` ở cuối request. Dữ liệu sẽ kẹt lại mãi mãi trên Thread đó.

**2. [Mã Nguồn] Tại sao bạn không bao giờ được dùng kiểu `double` hoặc `float` để lưu trữ số tiền (Tiền tệ)? Phải dùng kiểu gì thay thế?**
- **Giải thích**: Kiểu `double` và `float` lưu số dưới dạng dấu phẩy động (Floating-point) theo chuẩn IEEE 754. Máy tính dùng hệ nhị phân nên không thể biểu diễn chính xác hoàn toàn một số thập phân (Ví dụ 0.1). 
Nếu bạn tính: `System.out.println(1.03 - 0.42);`, kết quả in ra sẽ là `0.6100000000000001` chứ không phải `0.61`. Sai số tích lũy hàng nghìn giao dịch sẽ làm hụt mất tiền thật.
BẮT BUỘC phải dùng lớp `java.math.BigDecimal` cho mọi tính toán liên quan đến tiền bạc. (Hoặc nhân tiền lên 100 lần, lưu ở dạng số nguyên `long` (cents) rồi xử lý).

---

## 7. References & Cross References
- **See Also**: [104-Exception-Handling-Best-Practices.md](104-Exception-Handling-Best-Practices.md), [277-Clean-Code.md](277-Clean-Code.md)
- **Concept**: NPE, Memory Leaks.
