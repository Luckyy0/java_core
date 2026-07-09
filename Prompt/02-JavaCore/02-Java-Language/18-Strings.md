# 01 - Chuỗi và Bộ nhớ đệm Chuỗi (String & String Pool)

## 1. Purpose

Chào mừng bạn đến với **Module 05 - Core Language Features**. Chúng ta sẽ tạm rời xa các khái niệm phần cứng khô khan của JVM để quay lại với tầng ngôn ngữ Java.
Chương này bóc tách `String` - Class được sử dụng nhiều nhất lịch sử Java. Mục tiêu là hiểu tại sao Java lại "thiên vị" String đến mức cung cấp toán tử riêng (`+`), hiểu sâu sắc hai khái niệm cốt lõi: Tính bất biến (Immutability) và Hồ chứa chuỗi (String Pool) để áp dụng vào tối ưu hóa bộ nhớ ứng dụng.

## 2. Prerequisite

- Đã hoàn thành Module 04 (Nắm vững Heap Memory và Constant Pool).
- Có kinh nghiệm cơ bản sử dụng String và phép nối chuỗi (`+`).

## 3. Overview

Trong Java, `String` không phải là kiểu nguyên thủy (primitive) như `int` hay `char`. Nó là một Object thực thụ.
Tuy nhiên, vì chuỗi văn bản được sử dụng quá nhiều trong lập trình (Ví dụ: lưu URL, JSON, XML, Tên người), các kỹ sư Oracle đã thiết kế String mang 2 đặc tính "độc nhất vô nhị":
1. **Immutability (Tính bất biến):** Một khi String được tạo ra, nội dung của nó KHÔNG THỂ BỊ THAY ĐỔI. Mọi phép toán như nối chuỗi (`concat`), cắt chuỗi (`substring`) thực chất không hề sửa chuỗi cũ, mà nó luôn tạo ra một Object String MỚI TINH trả về cho bạn.
2. **String Pool (Hồ chứa chuỗi):** Để tránh việc tạo ra hàng triệu chữ "Hello" giống hệt nhau gây ngập lụt Heap, Java cung cấp một bộ nhớ đệm (Cache) đặc biệt gọi là String Pool. Các chuỗi giống nhau sẽ tự động "dùng chung" một địa chỉ bộ nhớ!

## 4. Core Concept

Làm sao để đưa một chuỗi vào String Pool? Có 2 cách khai báo String:

- **Cách 1: Literal (Dùng ngoặc kép)**
  `String s1 = "Java";`
  Ngay lập tức, JVM chạy vào String Pool kiểm tra xem có chữ "Java" chưa. Nếu chưa, nó nhét chữ "Java" vào Pool. Trả về địa chỉ.
  Nếu bạn gõ tiếp `String s2 = "Java";`, JVM không tạo gì mới cả. Nó lấy đúng địa chỉ của `s1` gắn cho `s2`. (Lúc này `s1 == s2` trả về `true`).

- **Cách 2: Dùng từ khóa `new`**
  `String s3 = new String("Java");`
  Việc dùng chữ `new` là hành động cưỡng ép JVM: "Tôi không quan tâm Pool có hay chưa, hãy khởi tạo cho tôi một khoảng RAM mới tinh trên Heap".
  Hậu quả: Lệnh này tạo ra tới... 2 object (Nếu chữ "Java" chưa có trong Pool). Một cái ở Pool, và một cái vỏ bọc mới trên Heap! (Lúc này `s1 == s3` trả về `false`).

## 5. Internal Mechanism

### Bí mật đằng sau tính Bất biến
Từ Java 8 trở về trước, nội dung của String được cất giấu trong một mảng ký tự: `private final char[] value;`. Từ khóa `final` đảm bảo rằng cái mảng này không thể bị gán lại, và class String không cung cấp bất kỳ hàm setter nào để sửa mảng này. Do đó nó Bất biến.

### Tối ưu hóa: Compact Strings (Từ Java 9)
Nhận ra rằng hầu hết chuỗi trên thế giới chỉ dùng ký tự Latin (Bảng mã ASCII - tốn 1 byte), nhưng mảng `char[]` của Java (UTF-16) lại luôn ngốn 2 bytes cho mỗi ký tự. 
Từ Java 9, Oracle đã tung ra tính năng **Compact Strings**. Lõi của String được đổi từ `char[]` sang `byte[]`. Đi kèm là một biến `coder` để đánh dấu: Nếu chuỗi chỉ toàn tiếng Anh, JVM lưu bằng 1 byte/ký tự (Tiết kiệm 50% RAM!). Nếu có Tiếng Việt (Unicode), nó tự động đổi sang 2 bytes/ký tự. Động thái này giúp giải phóng hàng ngàn GB RAM cho các Server toàn cầu.

## 6. Example

Sức mạnh của hàm `.intern()`:

```java
public class StringPoolDemo {
    public static void main(String[] args) {
        String s1 = "Hello";                  // Chui vào String Pool
        String s2 = new String("Hello");      // Tạo trên Heap mới

        System.out.println(s1 == s2);         // Kết quả: false (Khác địa chỉ RAM)

        // Phép màu: Hàm intern()
        // Nó ép JVM lấy nội dung của s2 ("Hello") đi dò trong Pool.
        // Dò thấy Pool đã có sẵn, nó trả về địa chỉ của Pool!
        String s3 = s2.intern();              

        System.out.println(s1 == s3);         // Kết quả: true!
    }
}
```

## 7. Common Mistakes

- **Sai lầm kinh điển: So sánh chuỗi bằng toán tử `==`**
  Rất nhiều bạn từ C++ hay C# sang hay quen tay dùng `if (s1 == s2)`. Trong Java, `==` so sánh ĐỊA CHỈ BỘ NHỚ. Nó chỉ đúng nếu cả hai biến đều trỏ vào cùng một chuỗi trong String Pool. Nhưng nếu một chuỗi được nhập từ bàn phím (Scanner) hoặc nối bằng code, nó nằm ở vùng Heap khác. Bạn sẽ nhận kết quả `false` dù chữ cái giống hệt nhau!
  *Quy tắc Vàng:* LUÔN LUÔN dùng `s1.equals(s2)` để so sánh nội dung của String.
- **Nối chuỗi trong vòng lặp bằng toán tử `+`**
  ```java
  String s = "";
  for (int i = 0; i < 100_000; i++) {
      s += "A"; // LỖI THIẾT KẾ CỰC KỲ NGHIÊM TRỌNG!
  }
  ```
  Vì String là Bất biến, lệnh `s += "A"` tương đương với việc tạo ra 1 Object String mới chứa chuỗi cũ + "A", rồi ném Object cũ đi. 100,000 vòng lặp tạo ra 100,000 Object rác trên Heap, khiến Garbage Collector khóc thét và CPU quay 100%.

## 8. Edge Cases

- **Khi nào String Pool bị tràn?**
  Trước Java 7, String Pool nằm ở PermGen (Method Area). PermGen rất bé (64MB). Việc nhét bừa bãi dữ liệu vào Pool (thông qua hàm `.intern()`) sẽ gây lỗi `OutOfMemoryError: PermGen space` ngay lập tức.
  Từ Java 7, Oracle đã dời String Pool xuống Heap, hưởng sái không gian rộng lớn của Heap. Lỗi này hiếm khi xảy ra hơn, nhưng lạm dụng `.intern()` vẫn tạo ra rác cho Heap.

## 9. Performance Consideration

Tại sao String phải Bất biến? Có 3 lý do sống còn:
1. **Thread-Safe tuyệt đối:** Vì không ai sửa được String, bạn có thể quăng biến String cho hàng ngàn Thread xài chung mà không sợ Data Race. Không cần đồng bộ hóa (Synchronization).
2. **Bảo mật (Security):** Tên đăng nhập, Mật khẩu, URL kết nối Database đều là String. Nếu String có thể sửa, một thư viện bên thứ 3 có thể bí mật thay đổi URL Database của bạn trước khi nó được kết nối. Bất biến ngăn chặn lỗ hổng này.
3. **Caching / Hash:** Vì String không đổi, HashCode của nó cũng không bao giờ đổi. JVM lợi dụng điều này để tính HashCode *1 lần duy nhất* và lưu lại (Cache). Đó là lý do tại sao dùng String làm Key trong `HashMap` lại có tốc độ tìm kiếm nhanh vô địch.

## 10. Best Practices

- **Giải pháp nối chuỗi chuẩn Enterprise:**
  Khi phải nối chuỗi nhiều lần (như build truy vấn SQL hoặc nối dữ liệu trong vòng lặp), BẮT BUỘC phải dùng `StringBuilder`.
  ```java
  StringBuilder sb = new StringBuilder();
  for(int i = 0; i < 100_000; i++) {
      sb.append("A"); // Cực nhanh, chỉ dời con trỏ mảng, không tạo Object rác.
  }
  String result = sb.toString();
  ```
- **Sự khác biệt giữa `StringBuilder` và `StringBuffer`:**
  - `StringBuilder`: Tốc độ bàn thờ, nhưng KHÔNG Thread-Safe (Chỉ dùng khi xử lý đơn luồng hoặc khai báo cục bộ trong hàm).
  - `StringBuffer`: Chậm hơn vì mọi hàm đều bị khóa bằng `synchronized` (Thread-Safe). Hầu như không còn ai dùng trong code hiện đại.

## 11. Interview Questions

1. **Phân tích lệnh sau tạo ra bao nhiêu object? `String s = new String("JavaCore");`**
   *Gợi ý:* Gồm 2 Object. Object thứ nhất là chuỗi literal `"JavaCore"` được ném vào String Pool. Object thứ hai là một thể hiện (instance) của lớp String tạo trên vùng nhớ Heap thông thường bọc lấy giá trị đó.
2. **Tại sao Java lại thiết kế String là Immutable (Bất biến)?**
   *Gợi ý:* Để cho phép String Pool hoạt động (dùng chung dữ liệu), đảm bảo an toàn đa luồng (Thread-safe), tăng cường tính bảo mật (Tham số mạng/File không bị sửa lén), và giúp Caching HashCode hiệu quả (Làm Key cho HashMap).
3. **Nêu sự khác biệt giữa `String`, `StringBuilder` và `StringBuffer`.**
   *Gợi ý:* `String` bất biến (Immutable), chậm khi nối chuỗi. `StringBuilder` thay đổi được (Mutable), siêu nhanh, không an toàn đa luồng. `StringBuffer` thay đổi được, an toàn đa luồng (synchronized), tốc độ trung bình.

## 12. Exercises

**Cuộc thi đo tốc độ (Benchmark):**
1. Viết một hàm dùng vòng lặp `for` 100,000 lần, nối thêm chữ "A" bằng toán tử `+`. Dùng `System.currentTimeMillis()` đo thời gian. (Bạn sẽ thấy nó chạy tốn vài giây).
2. Viết một hàm tương tự, nhưng dùng `StringBuilder.append("A")`. Đo thời gian.
3. Chạy thử. Bạn sẽ sốc khi thấy `StringBuilder` chạy xong chỉ trong khoảng... vài mili-giây! Nhanh hơn cả ngàn lần. Đây là bài học Performance đầu tiên của một Senior.

## 13. References

- [Baeldung - The Java String Pool](https://www.baeldung.com/java-string-pool)
- [JEP 254: Compact Strings](https://openjdk.org/jeps/254)
