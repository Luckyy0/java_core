# 05 - Các loại Tham chiếu (Reference Types)

## 1. Purpose

Chương này đi sâu vào phân tích 4 loại tham chiếu (Reference) trong Java: **Strong, Soft, Weak, và Phantom**. 
Thông qua việc hiểu rõ các mức độ "níu kéo" đối tượng của từng loại tham chiếu, bạn sẽ nắm được bí quyết xây dựng các hệ thống Cache trong bộ nhớ (In-memory Cache) cực kỳ tối ưu, giúp ứng dụng tự động xả rác khi cạn kiệt RAM mà không bao giờ bị Crash (Sập nguồn).

## 2. Prerequisite

- Nắm vững khái niệm "Khả năng chạm tới" (Reachability) của Garbage Collector từ Module 03.
- Đã hoàn thành chương `02-Heap` và hiểu về lỗi `OutOfMemoryError` (OOM).

## 3. Overview

Khi chúng ta nói một Object biến thành rác khi nó "bị đứt liên kết" (Unreachable), đó là chúng ta đang nói về cấu hình mặc định.
Tuy nhiên, đôi khi chúng ta cần một cơ chế thông minh hơn: *"Tôi muốn giữ Object này lại làm Cache để lần sau đọc cho nhanh. Nhưng nếu Server sắp hết RAM và chuẩn bị nổ OOM, thì xin hãy cứ mạnh tay xóa Object này đi để cứu Server"*.
Để đáp ứng nhu cầu này, package `java.lang.ref` ra đời, chia độ ưu tiên sống còn của một Object thành 4 cấp độ tham chiếu khác nhau.

## 4. Core Concept

### Cấp độ 1: Strong Reference (Tham chiếu Mạnh)
Đây là cách mặc định mà chúng ta tạo biến hằng ngày.
`User u = new User();`
- **Thái độ của GC:** Tuyệt đối tôn trọng. Miễn là biến `u` (Strong Reference) còn trỏ tới Object, GC sẽ KHÔNG BAO GIỜ dám xóa Object đó. Thậm chí nếu Heap đã đầy 100%, JVM thà quăng lỗi `OutOfMemoryError` và tự sát, chứ quyết không xóa Object đang bị Strong Reference nắm giữ.

### Cấp độ 2: Soft Reference (Tham chiếu Mềm)
Được thiết kế sinh ra để làm Cache.
`SoftReference<User> softU = new SoftReference<>(new User());`
- **Thái độ của GC:** Cố gắng giữ lại càng lâu càng tốt. Nếu GC chạy qua và thấy Heap vẫn còn dư dả RAM, nó sẽ nhắm mắt làm ngơ cho Object này sống tiếp. Nó **CHỈ XÓA** Object này khi JVM thực sự bị dồn vào chân tường (sắp hết sạch RAM, chuẩn bị ném ra OOM).

### Cấp độ 3: Weak Reference (Tham chiếu Yếu)
Được thiết kế để lưu metadata hoặc mapping không ràng buộc.
`WeakReference<User> weakU = new WeakReference<>(new User());`
- **Thái độ của GC:** Cực kỳ tàn nhẫn. Bất cứ khi nào GC chạy qua và phát hiện Object này (không còn Strong Reference nào trỏ tới, chỉ còn Weak), nó lập tức HỦY DIỆT Object này không thương tiếc, bất kể Heap còn đầy RAM hay không.

### Cấp độ 4: Phantom Reference (Tham chiếu Ma)
Rất hiếm khi sử dụng ở cấp độ Application.
- **Đặc điểm:** Lệnh `phantom.get()` LUÔN LUÔN trả về `null`. Bạn không thể lấy lại Object từ Phantom Reference.
- **Mục đích:** Khi Object thực sự đã bị GC xóa sổ khỏi Heap, Phantom Reference của nó sẽ được tống vào một `ReferenceQueue`. Nó giống như một "Tờ giấy báo tử" để báo cho lập trình viên biết: "Object đó đã bị xóa rồi đấy, hãy dọn dẹp các tài nguyên Native (như file handle, socket) đi". Cơ chế này an toàn và linh hoạt hơn nhiều so với việc dùng hàm `finalize()` (hiện đã bị Deprecated).

## 5. Internal Mechanism

Hãy xem cách GC đánh giá mức độ ưu tiên của một Object khi có nhiều loại Reference cùng trỏ vào nó. GC luôn xếp hạng từ cao xuống thấp:
`Strongly Reachable -> Softly Reachable -> Weakly Reachable -> Phantom Reachable -> Unreachable`.

Ví dụ: Một Object đang có 1 biến Strong trỏ tới và 1 biến Weak trỏ tới. => Object đó được đánh giá là `Strongly Reachable`. Sẽ không bao giờ bị xóa.
Khi biến Strong bị set bằng `null`. => Object đó bị rớt hạng xuống thành `Weakly Reachable`. Ngay lập tức, nó trở thành mục tiêu tiêu diệt của đợt GC kế tiếp.

## 6. Example

Code minh họa vòng đời của Soft Reference (Dùng làm Cache):

```java
import java.lang.ref.SoftReference;

public class SoftCacheDemo {
    public static void main(String[] args) {
        // 1. Tạo Object bọc trong Soft Reference
        SoftReference<byte[]> imageCache = new SoftReference<>(new byte[10 * 1024 * 1024]); // Ảnh 10MB
        
        // 2. Lấy dữ liệu ra dùng
        byte[] image = imageCache.get();
        if (image != null) {
            System.out.println("Ảnh vẫn còn trong Cache!");
        } else {
            System.out.println("Ảnh đã bị GC âm thầm xóa mất (do hết RAM), hãy đọc lại từ Ổ cứng.");
            // Đọc lại file và đưa vào Cache...
        }
    }
}
```

## 7. Common Mistakes

- **Lầm tưởng: Tự build In-memory Cache bằng `HashMap` thông thường.**
  `Map<String, byte[]> cache = new HashMap<>();`
  Rất nhiều bạn Newbie tự làm Cache bằng cách nhét dữ liệu vào HashMap (`cache.put("img1", data)`). Hậu quả: Vì HashMap lưu trữ Key và Value bằng **Strong Reference**, GC sẽ không bao giờ xóa được dữ liệu bên trong Map. Theo thời gian, Cache bành trướng, nuốt trọn Heap và ứng dụng sẽ văng `OutOfMemoryError`.

## 8. Edge Cases

### Bảo bối `WeakHashMap`
Để giải quyết bài toán Memory Leak ở trên, Java cung cấp sẵn một cấu trúc dữ liệu cực kỳ lợi hại: `WeakHashMap`.
Bên trong `WeakHashMap`, các KEY được bọc trong một **Weak Reference**. 
Điều kỳ diệu: Giả sử bạn lưu `map.put(user1, "Da Nang")`. Nếu ở bên ngoài ứng dụng, biến `user1` bị set thành `null` (không còn ai xài tới User này nữa). Kế tiếp GC chạy qua, nó phát hiện Key `user1` trong Map chỉ còn là Weakly Reachable. GC sẽ xóa Key `user1` này.
Đồng thời, `WeakHashMap` có cơ chế tự động theo dõi, khi Key bị xóa, nó sẽ TỰ ĐỘNG XÓA luôn Value `"Da Nang"` tương ứng ra khỏi Map. Cache tự động co rập mà không bao giờ bị Leak!

## 9. Performance Consideration

Khi hệ thống gặp áp lực RAM (Memory Pressure), nếu bạn dùng Soft Reference cho hàng ngàn bức ảnh Cache, JVM sẽ phải tốn một chút CPU để tính toán xem nên giữ lại ảnh nào và xóa ảnh nào (Thường JVM sẽ xóa các Soft Reference lâu không được truy cập nhất - LRU algorithm). 
Mặc dù tránh được OOM, việc lạm dụng Soft Reference quá mức có thể khiến GC hoạt động vất vả hơn, tăng thời gian Stop-The-World (Pause time).

## 10. Best Practices

- **Đừng tự phát minh lại Bánh xe:** 
  Mặc dù hiểu Soft/Weak Reference là rất tốt để phỏng vấn, nhưng trên môi trường Enterprise, tuyệt đối KHÔNG NÊN tự viết Cache bằng tay. Hãy sử dụng các thư viện Cache đã trưởng thành và được tối ưu hóa cực kỳ tốt như **Caffeine Cache** hoặc **Guava Cache**. Chúng ngầm sử dụng Soft/Weak Reference bên dưới, kết hợp với các giới hạn kích thước (Maximum size) và thời gian sống (TTL - Time to live) để quản lý RAM một cách hoàn hảo nhất.

## 11. Interview Questions

1. **Sự khác biệt cốt lõi giữa Soft Reference và Weak Reference là gì?**
   *Gợi ý:* Soft Reference cố gắng bảo vệ Object khỏi GC, chỉ chấp nhận bị xóa khi JVM sắp hết RAM (Thích hợp làm Cache). Weak Reference hoàn toàn không bảo vệ Object, bị GC xóa không thương tiếc ngay trong đợt quét kế tiếp (Thích hợp làm Metadata mapping).
2. **WeakHashMap hoạt động như thế nào?**
   *Gợi ý:* Key của Map được lưu dưới dạng Weak Reference. Khi Key không còn bị Strong Reference nào tham chiếu, Key sẽ bị GC thu hồi. Map sẽ phát hiện và tự động xóa bỏ Entry (Cả Key và Value) đó khỏi bộ nhớ, giúp tránh Memory Leak.
3. **Tại sao Phantom Reference lại an toàn hơn hàm `finalize()`?**
   *Gợi ý:* Hàm `finalize()` cực kỳ khó đoán, bị ảnh hưởng bởi timing của GC và có thể vô tình làm Object sống lại (Resurrection). Phantom Reference kết hợp với ReferenceQueue mang lại cơ chế thông báo rõ ràng, an toàn sau khi Object ĐÃ THỰC SỰ CHẾT, thích hợp cho việc giải phóng Native Memory.

## 12. Exercises

**Chứng kiến sức mạnh của Soft Reference:**
1. Viết một vòng lặp `while(true)`, mỗi vòng lặp tạo ra một mảng `byte[1MB]`, bọc nó vào `SoftReference` và add vào một `List`.
2. Khởi chạy JVM với dung lượng Heap cực nhỏ: `java -Xmx10m SoftDemo`.
3. Quan sát kết quả: Ứng dụng chạy mãi mãi mà KHÔNG BỊ `OutOfMemoryError`! Mỗi khi Heap đạt mốc 10MB, JVM tự động cắn rứt xóa các SoftReference cũ ở đầu List đi để nhường chỗ cho mảng 1MB mới.

## 13. References

- [Baeldung - Weak, Soft, and Phantom References in Java](https://www.baeldung.com/java-soft-weak-phantom-references)
- [Java Platform, Standard Edition 17 API Specification - java.lang.ref](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/package-summary.html)
