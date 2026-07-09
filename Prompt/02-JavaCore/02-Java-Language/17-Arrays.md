# 17 - Mảng (Arrays)

## 1. Purpose

Giả sử bạn cần quản lý điểm số của 100 học sinh. Viết code khai báo 100 biến `int diem1, diem2, ..., diem100` là một sự điên rồ. 
Chương này giới thiệu về **Mảng (Array)** - cấu trúc dữ liệu nền tảng nhất dùng để lưu trữ một danh sách các phần tử **cùng kiểu**. Mảng giúp bạn nhóm hàng ngàn dữ liệu lại dưới một cái tên duy nhất và truy xuất chúng với tốc độ ánh sáng, nhưng đi kèm với một nhược điểm chí mạng: Kích thước của mảng bị khóa chết ngay khi vừa sinh ra.

## 2. Prerequisite

- Đã đọc `13-Data-Types.md` (Hiểu kiểu nguyên thủy và tham chiếu).
- Đã đọc `08-Memory-Model.md` (Hiểu Heap và Stack).

## 3. Overview

Mảng trong Java có 3 đặc điểm bất di bất dịch:
1. **Cùng kiểu:** Một mảng `int` chỉ chứa được số nguyên. Tuyệt đối không nhét chữ (String) vào được.
2. **Kích thước cố định (Fixed size):** Khai báo mảng 5 chỗ, nó vĩnh viễn là 5 chỗ. Không thể phóng to hay thu nhỏ.
3. **Đánh chỉ mục (Zero-based Index):** Phần tử đầu tiên luôn bắt đầu bằng số `0`, và phần tử cuối cùng là `length - 1`.

## 4. Core Concept

**Các cách khai báo mảng:**
1. Khai báo độ dài trước, gán giá trị sau:
   ```java
   int[] numbers = new int[5]; // Tạo mảng chứa 5 số nguyên. Mặc định tất cả bằng 0.
   ```
2. Khai báo và gán giá trị ngay lập tức (Array Literal):
   ```java
   String[] names = {"Alice", "Bob", "Charlie"};
   ```

**Thuộc tính `.length`:**
Mảng cung cấp một biến nội tại tên là `length` để cho biết sức chứa của nó. (Lưu ý: Nó là biến, không phải hàm, nên không có dấu ngoặc tròn `()`).

## 5. Internal Mechanism

**Mảng là Object trên Heap (Vùng nhớ liền kề)**
Dù bạn tạo mảng kiểu nguyên thủy `int[]`, thì bản thân cái MẢNG ĐÓ cũng được coi là một **Đối tượng (Object)** nằm trên vùng nhớ Heap. 
- Biến tham chiếu `numbers` nằm ở Stack.
- Mảng thực tế gồm 5 ô liền kề nhau nằm ở Heap.
- **Bí mật Hiệu năng:** Vì các phần tử mảng nằm sát rạt nhau (Contiguous memory) trên RAM, khi CPU đi tìm phần tử thứ 0, nó tự động hốt luôn cả cụm từ 1 đến 4 vào Cache (Bộ nhớ đệm siêu tốc của CPU). Do đó, tốc độ duyệt mảng tĩnh (bằng vòng lặp for) là **Vô địch**, không một cấu trúc dữ liệu nào (kể cả List hay Set) có thể nhanh hơn mảng thuần túy.

## 6. Example

**Duyệt mảng và thao tác:**

```java
public class ArrayDemo {
    public static void main(String[] args) {
        String[] fruits = {"Apple", "Banana", "Cherry"};

        // Cách 1: Vòng lặp for truyền thống (Dùng khi cần biết vị trí index)
        for (int i = 0; i < fruits.length; i++) {
            System.out.println("Vị trí " + i + ": " + fruits[i]);
        }

        // Cách 2: Vòng lặp for-each (Nhanh gọn, dùng khi chỉ cần đọc dữ liệu)
        for (String fruit : fruits) {
            System.out.println("Tên quả: " + fruit);
        }

        // Mảng đa chiều (Ma trận 2 hàng, 3 cột)
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6}
        };
        System.out.println("Phần tử hàng 1 cột 2: " + matrix[1][2]); // Kết quả: 6
    }
}
```

## 7. Common Mistakes

- **Lỗi `ArrayIndexOutOfBoundsException`:**
  Lỗi "tràn viền" kinh điển nhất thế giới Java.
  Xảy ra khi mảng có 5 phần tử (từ 0 đến 4), nhưng bạn cố tình gọi phần tử thứ 5: `int a = arr[5];`.
  Chương trình sẽ chết ngay lập tức (Crash). Hãy luôn dùng `< arr.length` trong vòng lặp for, đừng dùng `<=`.
- **Nhầm lẫn giữa `.length` và `.length()`:**
  Muốn lấy độ dài của Mảng, dùng `arr.length` (Là thuộc tính).
  Muốn lấy độ dài của Chuỗi (String), dùng `str.length()` (Là một hàm, có ngoặc tròn).

## 8. Edge Cases

**Làm sao để thêm phần tử vào mảng đã đầy?**
Bởi vì mảng tĩnh không thể co giãn, nếu bạn khai báo mảng 5 chỗ và muốn thêm người thứ 6, bạn không có cách nào nhét trực tiếp. Bạn BẮT BUỘC phải làm 3 bước rất tốn kém:
1. Xin cấp phát một mảng mới hoàn toàn có 6 chỗ.
2. Sao chép (Copy) thủ công 5 người từ mảng cũ sang mảng mới.
3. Chèn người thứ 6 vào vị trí cuối cùng của mảng mới.
*(Trong thực tế, bạn không phải viết tay những bước này. Java cung cấp class `ArrayList` (đã học ở module Collections) để tự động hóa toàn bộ công việc nới rộng cực khổ này).*

## 9. Performance Consideration

Hãy cực kỳ cẩn thận nếu bạn tự viết thuật toán nới rộng mảng (như vừa nói ở phần 8). Việc nạp/xả mảng liên tục sẽ tốn CPU cho việc copy dữ liệu và tạo ra một đống "Rác" (mảng cũ) trên vùng Heap, ép Garbage Collector phải hoạt động cật lực để dọn dẹp. Luôn cố gắng dự đoán trước số lượng phần tử để khai báo mảng với kích thước đủ lớn ngay từ đầu.

## 10. Best Practices

- **Trả về mảng rỗng thay vì `null`:**
  Khi viết một hàm trả về mảng, nếu không tìm thấy dữ liệu, hãy `return new int[0];` thay vì `return null;`. Nếu trả về null, người gọi hàm của bạn sẽ phải viết thêm lệnh `if (arr != null)` ở khắp mọi nơi để tránh lỗi `NullPointerException`. Trả về mảng rỗng giúp code an toàn và sạch sẽ hơn.
- Luôn ưu tiên dùng vòng lặp **for-each** nếu bạn không thực sự cần biết "đang đứng ở phần tử thứ mấy". Vòng lặp for-each không bao giờ vướng lỗi tràn viền (OutOfBounds).

## 11. Interview Questions

1. **Mảng trong Java được lưu ở bộ nhớ nào?**
   *Gợi ý:* Lưu trên vùng nhớ Heap, vì bản chất Mảng là một Object.
2. **Sự khác biệt giữa Array (mảng tĩnh) và ArrayList (mảng động) là gì?**
   *Gợi ý:* Mảng tĩnh khóa cứng kích thước, thao tác lấy phần tử cực nhanh, có thể chứa biến nguyên thủy (int, double). ArrayList là một Lớp bọc bên ngoài mảng tĩnh, tự động nới rộng khi đầy, nhưng chỉ chứa được Object (Integer, Double) chứ không chứa biến nguyên thủy.
3. **Mảng đa chiều (ví dụ `int[][]`) thực chất là gì?**
   *Gợi ý:* Là mảng của các mảng. Mỗi phần tử trong mảng cha lại chứa một biến tham chiếu trỏ sang một mảng con khác trên Heap.

## 12. Exercises

1. Khai báo một mảng số nguyên gồm 10 phần tử. Gán cho nó các giá trị ngẫu nhiên từ 1 đến 100.
2. Viết vòng lặp tìm và in ra số Lớn nhất trong mảng đó.
3. Thử dùng hàm `Arrays.sort(arr)` (của thư viện `java.util.Arrays`) để sắp xếp mảng, và in lại mảng để xem nó đã thay đổi như thế nào.

## 13. References

- [Oracle Java Tutorials - Arrays](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)
