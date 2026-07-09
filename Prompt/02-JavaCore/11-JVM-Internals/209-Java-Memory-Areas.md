# 04 - Phân vùng bộ nhớ (Runtime Data Areas)

## 1. Purpose

Chương này bóc tách trái tim của hệ thống quản lý bộ nhớ trong Java: **Runtime Data Areas (RAM ảo của JVM)**.
Việc thấu hiểu 5 phân vùng bộ nhớ này là kiến thức SỐNG CÒN đối với bất kỳ Lập trình viên Enterprise nào. Nếu không nắm vững, bạn sẽ hoảng loạn khi ứng dụng sập (crash) vì các lỗi kinh điển như `OutOfMemoryError` hay `StackOverflowError` mà không biết phải cấu hình lại JVM như thế nào.

## 2. Prerequisite

- Nắm vững chương `01-JVM-Architecture` (Biết Runtime Data Area nằm ở đâu trong JVM).
- Đã hoàn thành Module 02 - OOP (Đặc biệt hiểu sự khác biệt giữa biến tham chiếu và đối tượng thực tế).

## 3. Overview

Khi khởi động, JVM xin hệ điều hành (Windows/Linux) một cục bộ nhớ RAM khổng lồ. Để tránh hỗn loạn, JVM chia cục RAM này thành **5 khu vực (Vùng nhớ)** chuyên biệt.
Một nguyên tắc cực kỳ quan trọng để phân loại 5 vùng nhớ này là:
- **Thread-Shared (Dùng chung):** Tất cả các luồng (Thread) trong ứng dụng đều có thể nhìn thấy và chạm vào dữ liệu ở đây. Do đó, nó KHÔNG AN TOÀN và phải được đồng bộ hóa (Synchronization/Khóa).
- **Thread-Private (Của riêng luồng):** Khi một luồng mới sinh ra, JVM sẽ cấp cho nó một vùng nhớ riêng độc lập. Các luồng khác không thể nhìn trộm hay can thiệp. Dữ liệu ở đây là an toàn tuyệt đối 100%.

## 4. Core Concept

Dưới đây là 5 vùng nhớ cấu thành Runtime Data Areas:

### A. Vùng nhớ Dùng chung (Thread-Shared)
1. **Method Area (Từ Java 8 gọi là Metaspace):** 
   - *Chứa gì?* Chứa "bản vẽ thiết kế". Khi ClassLoader nạp một file `.class` vào RAM, cấu trúc của class đó (tên class, tên hàm, mã lệnh bytecode của hàm, các biến `static`, các hằng số) sẽ được cất ở đây. 
2. **Heap Area (Vùng nhớ Heap):**
   - *Chứa gì?* Vùng nhớ siêu to khổng lồ này chứa **TOÀN BỘ các Đối tượng (Objects)** được sinh ra bởi từ khóa `new` và **tất cả các Mảng (Arrays)**. 
   - Đặc điểm: Đây là bãi chiến trường chính của bộ thu gom rác Garbage Collector (GC). GC liên tục đi dọn dẹp các đối tượng không còn ai xài ở đây để giải phóng RAM.

### B. Vùng nhớ Riêng tư (Thread-Private)
3. **Stack Area (Ngăn xếp của JVM):**
   - *Chứa gì?* Chứa các biến cục bộ (Local variables - như `int a = 5`), các biến tham chiếu (Reference variables - như `User u`), và lịch sử gọi hàm.
   - Đặc điểm: Cấu trúc LIFO (Vào sau ra trước). Cứ mỗi lần bạn gọi một hàm, JVM đẩy một khối dữ liệu gọi là **Stack Frame** vào Stack. Hàm chạy xong, Frame đó lập tức bị hủy bỏ (Pop). Truy cập Stack cực nhanh vì không cần khóa (lock) và cũng không cần GC dọn dẹp.
4. **PC Register (Bộ đếm chương trình):**
   - *Chứa gì?* Chứa địa chỉ của lệnh bytecode tiếp theo mà luồng này sẽ chạy (Ví dụ: Đang chạy ở dòng bytecode thứ 14). Giúp JVM biết đang chạy đến đâu nếu CPU bị ngắt để nhường chỗ cho luồng khác.
5. **Native Method Stack (Ngăn xếp mã bản địa):**
   - *Chứa gì?* Hoạt động y hệt như JVM Stack, nhưng chuyên dùng để theo dõi lịch sử gọi các hàm viết bằng C/C++ (Native methods qua cổng JNI).

## 5. Internal Mechanism

### Sự sụp đổ của PermGen và sự trỗi dậy của Metaspace (Java 8+)
Trước Java 8, Method Area được cất chung bên trong vùng nhớ Heap (ở một khu vực có tên là **Permanent Generation - PermGen**). Vùng này có kích thước cố định. Hệ quả là khi các framework như Spring sử dụng công nghệ sinh code động (Reflection/CGLib) sinh ra quá nhiều class, PermGen bị đầy tràn, bắn ra lỗi ác mộng: `java.lang.OutOfMemoryError: PermGen space`.

Từ Java 8, các kỹ sư Oracle đã thẳng tay xóa sổ PermGen. Họ chuyển toàn bộ Method Area ra khỏi Heap, cất vào bộ nhớ vật lý của hệ điều hành (Native Memory) và đặt tên mới là **Metaspace**. Nhờ nằm trên Native Memory, Metaspace có thể tự động phình to (auto-resize) theo dung lượng RAM thực tế của máy chủ, giảm thiểu tối đa lỗi tràn bộ nhớ class.

## 6. Example

Hãy cùng phân tích một đoạn code Java xem dữ liệu nào đi về vùng nhớ nào:

```java
public class MemoryExample { // 1. Cấu trúc class MemoryExample -> Nằm ở Method Area (Metaspace)

    public static int counter = 100; // 2. Biến static -> Nằm ở Method Area

    public void doMath() { // 3. Mã lệnh bytecode của hàm doMath -> Nằm ở Method Area
        
        int x = 10; // 4. Biến cục bộ 'x' -> Nằm ở Stack (bên trong Frame của hàm doMath)
        
        // 5. 'u' là biến tham chiếu -> Nằm ở Stack
        // 6. Đối tượng thực sự 'new User("Nam")' -> Nằm ở Heap
        User u = new User("Nam"); 
        
        // 7. Chuỗi "Nam" là hằng số chuỗi (String Literal) -> Nằm ở String Pool (Bên trong Heap)
    }
}
```

## 7. Common Mistakes

- **Lầm tưởng chuỗi String nằm ở Stack:**
  Câu lệnh `String s = "Hello"`. Rất nhiều người nghĩ chữ "Hello" nằm ở Stack. Sự thật là biến tham chiếu `s` nằm ở Stack, nhưng đối tượng chuỗi `"Hello"` nằm ở một vùng đặc biệt gọi là **String Pool** (Hồ chứa chuỗi), và String Pool thì nằm trọn bên trong **Heap Area**.
- **Hiểu sai về biến đối tượng trong Heap:**
  Nếu class User có biến `int age;`. Mặc dù `age` là một biến kiểu nguyên thủy (primitive), nhưng vì nó là "cấu phần" của một Đối tượng User trên Heap, nên nó cũng được nằm trên Heap, chứ KHÔNG phải nằm trên Stack. Stack chỉ chứa biến *cục bộ* khai báo bên trong hàm.

## 8. Edge Cases

### Hai lỗi sập chương trình khét tiếng:
- **`StackOverflowError`:**
  - Vị trí: Vùng nhớ Stack.
  - Nguyên nhân: Kích thước Stack có hạn. Nếu bạn viết một hàm đệ quy (hàm A gọi lại hàm A) mà quên viết điều kiện dừng, JVM sẽ liên tục đẩy Stack Frame mới vào đến khi... kịch trần bộ nhớ Stack. JVM bắn lỗi sập app.
- **`OutOfMemoryError` (OOM):**
  - Vị trí: Vùng nhớ Heap.
  - Nguyên nhân: Bạn viết một vòng lặp vô hạn `while(true)` sinh ra hàng triệu đối tượng bằng lệnh `new` và nhét nó vào một `List` toàn cục. Garbage Collector không thể dọn dẹp (vì List vẫn đang trỏ tới chúng). Khi Heap đầy cứng không còn một byte nào, OOM xuất hiện.

## 9. Performance Consideration

Tại sao chúng ta nên ưu tiên sử dụng biến cục bộ (chạy trên Stack) thay vì biến toàn cục (chạy trên Heap)?
1. **Tốc độ:** Stack hoạt động theo cơ chế LIFO (con trỏ dời lên dời xuống để đẩy/rút), không bị phân mảnh, tốc độ cấp phát siêu thanh. Heap cần thuật toán phức tạp để tìm khoảng trống.
2. **Không tốn chi phí dọn dẹp:** Hàm chạy xong là Stack Frame tự hủy. Heap phải trông chờ vào Garbage Collector đi dọn, quá trình dọn này có thể làm khựng toàn bộ ứng dụng (Stop-the-world).
3. **Luôn an toàn trong đa luồng (Thread-safe):** Biến trong Stack là của riêng Thread đó, không cần dùng từ khóa `synchronized` (Khóa) để bảo vệ, giúp code chạy song song cực nhanh.

## 10. Best Practices

- **Sử dụng các tham số khởi chạy JVM (JVM Flags) để điều chỉnh bộ nhớ:**
  Trên môi trường Production (như server Tomcat, Spring Boot), đừng bao giờ để bộ nhớ JVM mặc định. Hãy luôn tinh chỉnh:
  - `-Xms`: Cấu hình Heap Size ban đầu (Initial Heap Size).
  - `-Xmx`: Cấu hình Heap Size tối đa (Max Heap Size).
  - `-Xss`: Kích thước của mỗi Stack riêng lẻ.
  *Kinh nghiệm Vàng:* Luôn cấu hình **`-Xms` BẰNG `-Xmx`**. Ví dụ: `java -Xms4G -Xmx4G Main`. 
  Vì nếu Xms nhỏ hơn Xmx, khi app chạy nặng, JVM sẽ liên tục phải "xin" thêm RAM từ hệ điều hành để phình to ra, làm ứng dụng giật lag nghiêm trọng (Pause time). Cấp đủ dung lượng tối đa ngay từ đầu là chiến lược tốt nhất cho Server.

## 11. Interview Questions

1. **Kể tên 5 vùng nhớ của Runtime Data Areas. Vùng nào dùng chung, vùng nào dùng riêng?**
   *Gợi ý:* Dùng chung (Thread-Shared): Method Area (Metaspace), Heap. Dùng riêng (Thread-Private): Stack, PC Register, Native Method Stack.
2. **OutOfMemoryError và StackOverflowError thường xảy ra ở vùng nhớ nào và nguyên nhân gốc là gì?**
   *Gợi ý:* OOM xảy ra ở Heap (do tạo quá nhiều Object mà GC không dọn được, vd: memory leak). StackOverflow xảy ra ở Stack (do gọi hàm quá sâu, điển hình là đệ quy vô tận).
3. **Từ Java 8, Method Area có gì thay đổi lớn về mặt kiến trúc?**
   *Gợi ý:* Bỏ vùng PermGen nằm trong Heap. Chuyển cấu trúc class sang Metaspace nằm ở Native Memory (RAM của hệ điều hành), giúp tự động phình to và triệt tiêu lỗi PermGen Space.

## 12. Exercises

**Thực hành tái hiện lỗi kinh điển:**
1. Mở IDE hoặc viết một file `OOMExample.java`:
   ```java
   public class OOMExample {
       public static void main(String[] args) {
           java.util.List<byte[]> list = new java.util.ArrayList<>();
           while (true) {
               list.add(new byte[1048576]); // Liên tục tạo ra Object 1MB và bỏ vào List
           }
       }
   }
   ```
2. Mở Terminal, biên dịch và ép JVM chạy với vùng nhớ Heap SIÊU NHỎ (chỉ 10MB) bằng flag: 
   `java -Xmx10m OOMExample`
3. Quan sát Terminal sập ngay lập tức và in ra thông báo màu đỏ: `java.lang.OutOfMemoryError: Java heap space`. Bạn vừa giả lập thành công một vụ sập server vì quá tải bộ nhớ!

## 13. References

- [JLS - Chapter 2.5: Run-Time Data Areas](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5)
- [Baeldung - JVM Memory Management](https://www.baeldung.com/java-memory-management)
