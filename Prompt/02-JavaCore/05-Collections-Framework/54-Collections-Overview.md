# 01 - Kiến trúc Hệ thống tập hợp (Collection Architecture)

## 1. Purpose

Chào mừng bạn đến với **Module 06 - Java Collections Framework (JCF)**, một trong những kiến trúc vĩ đại nhất của ngôn ngữ Java do Joshua Bloch thiết kế. 
Chương này sẽ vẽ ra bức tranh toàn cảnh (Bird's-eye view) của hệ sinh thái JCF. Bạn sẽ nắm được hai cây gia phả lớn nhất là `Collection` và `Map`, từ đó không bao giờ bị bỡ ngỡ giữa hàng chục Class cấu trúc dữ liệu khác nhau trong Java.

## 2. Prerequisite

- Đã nắm vững khái niệm Interface, Tính Đa hình (Polymorphism) và Tính Kế thừa (Inheritance).
- Biết cách sử dụng mảng (Array) cơ bản trong Java.

## 3. Overview

Trước phiên bản Java 1.2, lập trình viên Java sống trong thời kỳ "đồ đá". Để lưu trữ danh sách, họ chỉ có 3 công cụ: 
1. Mảng tĩnh (`Array`) - Không thể tự co giãn kích thước.
2. `Vector` - Mảng động nhưng chậm chạp (do cơ chế khóa đồng bộ).
3. `Hashtable` - Bảng băm chậm chạp.

Việc thiếu vắng các Cấu trúc dữ liệu chuẩn (Data Structures) như Cây Nhị Phân (Binary Tree), Danh sách liên kết (Linked List), Hàng đợi (Queue) khiến việc code rất vất vả. Lập trình viên thường phải tự phát minh lại bánh xe.
Năm 1998, Java 1.2 ra mắt **Collections Framework**. Nó cung cấp sẵn một kho tàng các Cấu trúc dữ liệu và Thuật toán cực kỳ tối ưu, được thiết kế theo các Interface chuẩn mực, giúp toàn bộ hệ sinh thái Java nói chung một ngôn ngữ chung.

## 4. Core Concept

Hệ sinh thái JCF chia làm 2 cây gia phả (Hierarchy) hoàn toàn riêng biệt:

### Gia phả 1: Interface `java.util.Collection<E>`
Đây là cội nguồn của mọi tập hợp lưu trữ **một giá trị đơn lẻ**. Nó chia làm 3 nhánh chính:
- **`List` (Danh sách):** Có thứ tự (vào trước đứng trước), **CHO PHÉP** chứa các phần tử trùng lặp (Duplicate). 
  - *Ví dụ:* `ArrayList`, `LinkedList`.
- **`Set` (Tập hợp toán học):** Không quan tâm thứ tự, **TUYỆT ĐỐI KHÔNG** cho phép trùng lặp. 
  - *Ví dụ:* `HashSet`, `TreeSet`.
- **`Queue` (Hàng đợi):** Xếp hàng theo nguyên tắc Vào trước Ra trước (FIFO - First In First Out) hoặc theo Độ ưu tiên. 
  - *Ví dụ:* `PriorityQueue`.

*(Lưu ý: Mọi class thuộc nhánh này đều triển khai Interface `Iterable`, cho phép bạn dùng vòng lặp `for-each` siêu gọn gàng).*

### Gia phả 2: Interface `java.util.Map<K, V>`
Đây là cội nguồn của các tập hợp lưu trữ theo kiểu **Từ điển (Cặp Key-Value)**. Một Khóa (Key) tra ra một Giá trị (Value).
- Key là duy nhất (Giống Set), không được trùng lặp. Value có thể trùng.
- *Ví dụ:* `HashMap`, `TreeMap`.

## 5. Internal Mechanism

**Tại sao `Map` KHÔNG kế thừa từ `Collection`?**
Nhiều bạn thắc mắc tại sao Map không nằm chung cây gia phả với List hay Set. 
Bởi vì bản chất toán học của chúng hoàn toàn khác nhau! `Collection` sinh ra để chứa các Object ĐƠN LẺ. Các hàm chuẩn của nó là `add(Object e)`, `remove(Object e)`.
Trong khi đó, `Map` làm việc với một Cặp dữ liệu `(Key, Value)`. Nếu bắt Map phải kế thừa Collection, hàm `add(Object e)` sẽ hoàn toàn vô nghĩa và không thể thực thi đối với một từ điển (Vì từ điển cần cả Key lẫn Value, tức là phải gọi hàm `put(Key k, Value v)`).
Do đó, các Kỹ sư Oracle đã tách Map thành một gia phả độc lập để giữ cho thiết kế Interface được "Trong sáng" (Interface Segregation Principle).

## 6. Example

Lập trình hướng Giao diện (Code to an Interface) - Nguyên tắc vàng khi dùng JCF:

```java
import java.util.List;
import java.util.ArrayList;
import java.util.LinkedList;

public class ArchitectureDemo {
    public static void main(String[] args) {
        // TỐT: Khai báo bằng Interface (List), Khởi tạo bằng Implementation (ArrayList)
        List<String> names = new ArrayList<>();
        names.add("John");

        // Nhờ khai báo List, ngày mai sếp yêu cầu đổi sang LinkedList để chèn dữ liệu nhanh hơn
        // Ta chỉ cần sửa ĐÚNG 1 DÒNG CODE này, toàn bộ hàm bên dưới không bị ảnh hưởng!
        names = new LinkedList<>(); 
        
        // TỒI: Khai báo cứng bằng Implementation
        // ArrayList<String> badNames = new ArrayList<>(); 
    }
}
```

## 7. Common Mistakes

- **Tiếp tục sử dụng các Legacy Classes (Class cổ đại):**
  Nhiều trường Đại học (hoặc các giáo trình cũ) vẫn dạy sinh viên dùng `Vector` (thay vì ArrayList), `Hashtable` (thay vì HashMap), và `Stack` (thay vì Deque). 
  Đây là những Class xuất hiện từ Java 1.0. Nhược điểm lớn nhất của chúng là mọi hàm đều được gắn từ khóa `synchronized`. Điều này khiến chúng chậm chạp một cách kinh khủng (Chậm hơn ArrayList hàng chục lần ở môi trường đơn luồng). 
  *Lời khuyên:* Hãy quên chúng đi. Trong code hiện đại, tuyệt đối không dùng `Vector` hay `Hashtable`.

## 8. Edge Cases

- **Tập hợp Bất biến (Immutable Collections) từ Java 9:**
  Để tạo một List chứa 3 phần tử cố định một cách nhanh chóng, Java 9 cung cấp các Factory Methods tiện lợi: `List.of("A", "B", "C")` hoặc `Map.of("Key1", 1, "Key2", 2)`.
  *Lưu ý cạm bẫy:* Các tập hợp tạo ra từ hàm `of()` này là **Bất biến tuyệt đối**. Nếu bạn cố tình gọi lệnh `add()` hay `remove()` lên chúng, JVM sẽ ném thẳng vào mặt bạn lỗi `UnsupportedOperationException`.

## 9. Performance Consideration

Một Senior không bao giờ code theo cảm tính. Lựa chọn cấu trúc dữ liệu nào trong JCF phụ thuộc hoàn toàn vào bài toán (Độ phức tạp O lớn - Big O Notation):
- Cần **Tìm kiếm nhanh nhất** bằng 1 khóa? -> Dùng `HashMap` (O(1)).
- Cần **Loại bỏ phần tử trùng lặp** cực nhanh? -> Dùng `HashSet` (O(1)).
- Cần **Truy cập ngẫu nhiên (Random Access)** thông qua Index `list.get(500)`? -> Dùng `ArrayList` (O(1)).
- Cần **Duy trì thứ tự sắp xếp (Sorting)** tự động? -> Dùng `TreeSet` hoặc `TreeMap` (O(logN)).

## 10. Best Practices

- Luôn luôn nhớ và áp dụng khẩu quyết: **"Khai báo Interface, Khởi tạo Implementation"** (`Map<K,V> map = new HashMap<>()`).
- Khi khởi tạo một Collection, nếu bạn đã biết trước gần đúng số lượng phần tử sẽ nhét vào, HÃY KHAI BÁO SỨC CHỨA BAN ĐẦU (Initial Capacity) cho nó. Ví dụ: `List<User> users = new ArrayList<>(1000);`. Điều này giúp hệ thống không phải tốn CPU để tự động "copy-dãn nở" mảng nhiều lần ngầm bên dưới, tăng tốc độ chạy lên đáng kể.

## 11. Interview Questions

1. **Vẽ/Nêu lại cây gia phả chính của Java Collections Framework?**
   *Gợi ý:* Hai Interface đỉnh cao nhất là `Collection` và `Map`. Dưới `Collection` có 3 con là `List` (Thứ tự, Trùng lặp), `Set` (Không trùng lặp), `Queue` (Hàng đợi). Dưới `Map` là kiến trúc Key-Value.
2. **Tại sao `Map` không kế thừa từ Interface `Collection`?**
   *Gợi ý:* Vì sự không tương thích về kiến trúc. `Collection` thao tác với từng phần tử đơn lẻ (vd hàm `add(Object)`). `Map` thao tác với cặp ánh xạ Key-Value (vd hàm `put(Key, Value)`).
3. **Tại sao không nên sử dụng `Vector` và `Hashtable` trong các ứng dụng mới?**
   *Gợi ý:* Chúng là các Legacy Class từ Java 1.0, các hàm của chúng đều được đồng bộ hóa (synchronized) cứng, gây ra nút thắt cổ chai (bottleneck) về hiệu năng, chậm hơn rất nhiều so với `ArrayList` hay `HashMap`.

## 12. Exercises

**Thử nghiệm List Bất biến (Immutable List):**
1. Viết một hàm Main. Tạo một list: `List<String> fruits = List.of("Apple", "Banana");`.
2. In danh sách ra màn hình.
3. Thử thêm một quả mới: `fruits.add("Orange");`.
4. Chạy chương trình và quan sát cách Java quăng lỗi `UnsupportedOperationException`. (Bài học: List.of() không sinh ra ArrayList, nó sinh ra một class `ImmutableCollections$ListN` hoàn toàn không hỗ trợ hàm add).

## 13. References

- [Oracle Java Documentation - The Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/overview.html)
- [Baeldung - Java Collections Overview](https://www.baeldung.com/java-collections)
