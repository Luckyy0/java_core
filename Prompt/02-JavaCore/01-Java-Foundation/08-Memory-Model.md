# 08 - Mô hình Bộ nhớ (Java Memory Model Basics)

## 1. Purpose

Chương này sẽ làm sáng tỏ cách Java quản lý bộ nhớ ở góc nhìn của Lập trình viên (Foundation Level). Mục tiêu là giúp bạn nắm chắc sự khác biệt giữa hai vùng nhớ quan trọng nhất: **Stack (Ngăn xếp)** và **Heap (Đống)**. Hiểu được điều này, bạn sẽ tránh được 90% các lỗi khó hiểu liên quan đến con trỏ (NullPointerException), truyền tham số sai lệch, và lỗi tràn bộ nhớ (OutOfMemoryError). 
*(Chi tiết về mô hình phần cứng đa luồng của JMM sẽ được trình bày ở Phần 10 - Concurrency).*

## 2. Prerequisite

- Đã đọc `07-JVM-Architecture.md`.
- Đã biết cách khởi tạo biến nguyên thủy (int, double) và đối tượng (bằng từ khóa `new`).

## 3. Overview

Khi chạy chương trình, Java giống như một thư viện lưu trữ khổng lồ. Mọi biến bạn khai báo và đối tượng bạn tạo ra đều phải có "chỗ ở" trong RAM. 
Để quản lý việc này, Java chia vùng không gian sống thành 2 khu nhà:
- **Stack:** Giống như một cái bàn làm việc tạm thời. Bạn để bút, thước lên đó làm việc xong thì vứt ngay. Nó rất nhanh, nhưng chật hẹp.
- **Heap:** Giống như một cái nhà kho khổng lồ. Nơi này được dùng để chứa các hàng hóa cồng kềnh (Các Đối tượng - Objects). Hàng hóa bỏ vào đây không tự biến mất, mà phải đợi bảo vệ (Garbage Collector) dọn dẹp.

## 4. Core Concept

**Sự khác biệt cốt lõi giữa Stack và Heap:**

| Tiêu chí | Stack (Ngăn xếp) | Heap (Đống) |
| :--- | :--- | :--- |
| **Bản chất** | Lưu trữ các hàm đang chạy và Biến cục bộ (Local variables). | Lưu trữ tất cả các Đối tượng (Objects) được tạo ra bởi từ khóa `new`. |
| **Quyền sở hữu** | Mỗi Luồng (Thread) sở hữu một Stack riêng. Riêng tư 100%. | Tất cả các Luồng xài chung một nhà kho Heap. Dễ xảy ra tranh chấp dữ liệu. |
| **Quản lý Vòng đời** | Tự động (Automatic). Hàm chạy xong, Stack chứa hàm đó tự động bị xóa sổ ngay lập tức. Cực kỳ nhanh! | Thủ công (bởi JVM). Khi mất dấu, Object phải nằm chờ Garbage Collector (GC) rảnh rỗi đi dọn. Quá trình dọn rác tốn CPU. |
| **Kích thước** | Rất nhỏ (thường vài Megabytes). Dễ bị đầy nếu đệ quy vô tận. | Rất lớn (Gigabytes). Chứa toàn bộ dữ liệu kinh doanh của ứng dụng. |

## 5. Internal Mechanism

**Cơ chế Tham chiếu (Reference): Sợi dây liên kết giữa Stack và Heap**
Trong Java, khi bạn viết `User u = new User("John");`, điều gì thực sự xảy ra trong bộ nhớ?
1. Lệnh `new User("John")` chạy vào nhà kho **Heap**, tạo ra một cục dữ liệu (đối tượng User) bự chảng, giả sử nó nằm ở số nhà `0x1A2B`.
2. Biến `u` được tạo ra trên **Stack**.
3. Nội dung của biến `u` không chứa đối tượng User, mà nó chỉ chứa "số nhà" `0x1A2B`.
-> Biến `u` được gọi là **Reference Variable (Biến tham chiếu)**. Nó giống như cái Điều khiển từ xa (nằm ở Stack) đang trỏ vào cái Tivi (nằm ở Heap).

## 6. Example

Đọc dòng code sau và tập hình dung bộ nhớ:

```java
public class MemoryDemo {
    public static void main(String[] args) {
        // Biến 'x' nằm ở Stack, chứa luôn giá trị 10.
        int x = 10; 
        
        // Biến 'name' nằm ở Stack, chứa địa chỉ trỏ vào Object "John" nằm trên Heap.
        String name = new String("John"); 
        
        // Biến 'u1' nằm ở Stack, trỏ vào Object User trên Heap
        User u1 = new User("Alice");
        
        // Biến 'u2' được tạo mới trên Stack, và COPY ĐỊA CHỈ từ 'u1'.
        // Lúc này có 2 điều khiển từ xa (u1, u2) cùng trỏ chung vào 1 cái Tivi (User "Alice")
        User u2 = u1; 
        
        // Dùng u2 đổi tên thành Bob
        u2.setName("Bob");
        
        // Gọi u1 in ra, kết quả sẽ là Bob! Vì cả 2 trỏ chung 1 object.
        System.out.println(u1.getName()); 
    }
}
```

## 7. Common Mistakes

- **Lầm tưởng: Truyền Đối tượng vào hàm thì hàm sẽ thay thế được Đối tượng gốc.**
  Đây là một nhầm lẫn kinh điển. Java LUÔN LUÔN truyền giá trị (Pass by Value). 
  Khi bạn truyền một Đối tượng vào hàm, Java không truyền bản thân Object, mà nó **copy giá trị của địa chỉ tham chiếu** ném vào hàm.
  Trong hàm, nếu bạn dùng `u.setName("Bob")` (bấm nút đổi kênh trên điều khiển), Object gốc trên Heap bị đổi. Nhưng nếu bạn gán `u = new User("Charlie")` (chĩa điều khiển sang một Tivi khác mới tinh), thì Tivi gốc trên Heap hoàn toàn KHÔNG ẢNH HƯỞNG.

## 8. Edge Cases

**Khi bộ nhớ cạn kiệt (Out of Memory & Stack Overflow):**
- **`StackOverflowError`:** Xảy ra khi bạn viết một hàm Đệ quy (Recursive) gọi chính nó không có điểm dừng. Cứ mỗi lần gọi, một khung nhỏ (Stack Frame) được đè lên Stack. Gọi mãi thì đụng trần nhà, JVM sẽ ném ra lỗi làm sập chương trình.
- **`OutOfMemoryError: Java heap space`:** Xảy ra khi bạn nhét một file quá bự (ví dụ File Excel 5GB) vào một List trên RAM, hoặc tạo liên tục Object bằng vòng lặp `while(true)`. Nhà kho Heap đầy cứng, lao công GC dọn không kịp, ứng dụng sụp đổ (Crash).

## 9. Performance Consideration

- **Ưu tiên Biến cục bộ (Local Variables):** Bất cứ khi nào có thể, hãy dùng biến cục bộ (nằm trên Stack) thay vì biến toàn cục (nằm trên Heap). Vì Stack sinh ra và chết đi cực kỳ nhanh chóng mà không làm phiền đến Garbage Collector. Tạo rác càng ít, ứng dụng càng mượt mà.

## 10. Best Practices

- Tránh việc khởi tạo hàng ngàn Đối tượng (bằng chữ `new`) bên trong các vòng lặp lớn (ví dụ xử lý 1 triệu dòng từ Database). Điều này sẽ làm đầy vùng Heap với tốc độ ánh sáng, kích hoạt tiến trình dọn rác (GC) liên tục, gây ra hiện tượng **"Stop-The-World"** - Toàn bộ ứng dụng bị khựng lại, người dùng bấm nút không ăn. (Lỗi hiệu năng cực kỳ phổ biến).

## 11. Interview Questions

1. **Trong Java, Object được lưu trữ ở đâu? Biến nguyên thủy (int, double) lưu ở đâu?**
   *Gợi ý:* Object lưu ở Heap. Biến nguyên thủy khai báo cục bộ trong hàm lưu ở Stack. (Nếu biến nguyên thủy là thuộc tính của một Object, nó sẽ lưu kèm với Object đó trên Heap).
2. **Java sử dụng tham trị (Pass by value) hay tham chiếu (Pass by reference) khi truyền đối tượng vào hàm?**
   *Gợi ý:* Java CHỈ SỬ DỤNG Pass by Value. Nhưng đối với Object, cái "Value" được truyền đi chính là bản copy của "Địa chỉ bộ nhớ" (Reference). Do đó, có thể sửa nội dung Object, nhưng không thể trỏ biến gốc sang Object khác.
3. **Làm thế nào để gây ra lỗi `StackOverflowError`?**
   *Gợi ý:* Viết một hàm đệ quy vô tận không có điều kiện dừng. Stack frame sẽ liên tục được nạp cho đến khi hết dung lượng Stack cấp phép.

## 12. Exercises

**Giải phẫu bộ nhớ trên giấy:**
Lấy giấy bút, vẽ 2 vùng Stack và Heap.
1. Khai báo `int x = 5;`. Hãy vẽ nó vào Stack.
2. Khai báo `String s = new String("Java");`. Hãy vẽ chữ "Java" vào Heap, biến `s` vào Stack, và nối một đường thẳng từ `s` sang "Java".
3. Khai báo `String s2 = s;`. Hãy vẽ biến `s2` vào Stack và nối đường thẳng tới chữ "Java" giống như `s` đang làm.
Bài tập này giúp trí não bạn liên kết mã nguồn (code) với vật lý (RAM).

## 13. References

- [Baeldung - Stack Memory and Heap Space in Java](https://www.baeldung.com/java-stack-heap)
- [Oracle Docs - The Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html)
