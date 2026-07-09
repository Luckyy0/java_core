# 09 - Thu gom Rác tự động (Garbage Collection Basics)

## 1. Purpose

Một trong những phát minh vĩ đại nhất của Java so với các ngôn ngữ đời đầu như C/C++ chính là **Garbage Collection (GC) - Trình thu gom rác tự động**. 
Ở C/C++, mỗi khi bạn tạo ra dữ liệu, bạn phải TỰ TAY gọi hàm dọn dẹp nó (ví dụ hàm `free()`). Nếu quên, bộ nhớ sẽ bị đầy và hệ điều hành sẽ "giết chết" phần mềm của bạn (lỗi rò rỉ bộ nhớ).
Chương này sẽ giúp bạn hiểu cơ bản về cách GC hoạt động trong Java: Một người anh hùng thầm lặng giúp lập trình viên rảnh tay, nhưng cũng có thể là kẻ thù gây ra hiện tượng giật lag nếu bị lạm dụng.

## 2. Prerequisite

- Đã đọc `08-Memory-Model.md`. Nắm vững khái niệm về vùng nhớ Heap và các Biến tham chiếu (Reference) nằm ở Stack.

## 3. Overview

**Rác (Garbage) là gì?**
Trong vùng nhớ Heap của Java, "Rác" được định nghĩa là **những Đối tượng (Objects) không còn bất kỳ một biến tham chiếu nào trỏ tới nó nữa**.
Khi một Object không còn ai "quan tâm" đến nó, nó trở thành vô dụng, chiếm diện tích.
**Garbage Collector (GC)** là một luồng chạy ngầm (Daemon Thread) cực kỳ tinh vi của JVM. Nhiệm vụ của nó là liên tục tuần tra vùng nhớ Heap, phát hiện những Object vô dụng này và phá hủy chúng để lấy lại dung lượng bộ nhớ (RAM) cho ứng dụng.

## 4. Core Concept

Thuật toán cơ bản nhất định hình nên mọi loại GC hiện đại là **Mark and Sweep (Đánh dấu và Quét dọn)**.
Quá trình này gồm 2 bước:
1. **Mark (Đánh dấu):** GC đi từ các điểm xuất phát (ví dụ các biến cục bộ đang nằm trong Stack). Nó dò theo các sợi dây tham chiếu. Object nào đang được nối dây, nó sẽ "đánh dấu" là **Còn sống (Alive)**. Những Object nào bị đứt dây (không ai trỏ tới) sẽ KHÔNG được đánh dấu.
2. **Sweep (Quét dọn):** Lượt thứ 2, GC đi càn quét toàn bộ Heap. Nó phá hủy toàn bộ các Object không được đánh dấu và thu hồi vùng nhớ trống.

*(Lưu ý: Để tránh bộ nhớ bị phân mảnh (thủng lỗ chỗ sau khi quét rác), GC thường có thêm bước thứ 3 là **Compact (Dồn nén)** - dồn các Object còn sống nằm sát lại với nhau).*

## 5. Internal Mechanism

**Cơn ác mộng: Stop-The-World (STW)**
Đây là khái niệm quan trọng nhất bạn phải nhớ về GC.
Khi người quét rác làm việc, họ phải yêu cầu mọi người đứng im, ngừng xả rác. JVM cũng vậy!
Mỗi khi GC thực hiện quá trình Mark and Sweep (đặc biệt là lúc dọn rác ở quy mô lớn), JVM bắt buộc phải **tạm dừng TẤT CẢ các luồng xử lý ứng dụng của bạn**. Khái niệm này gọi là **Stop-The-World (STW)**.
Trong thời gian STW (thường kéo dài vài mili-giây, hoặc tệ nhất là vài giây), ứng dụng Java của bạn sẽ hoàn toàn bị "đóng băng" (Freeze). Server không phản hồi, giao diện người dùng bị đứng. 

## 6. Example

Làm thế nào để tạo ra một đống rác trong Java?

```java
public class GCDemo {
    public static void main(String[] args) {
        // Tạo một Object mới trên Heap. Biến 'u1' ở Stack trỏ vào nó.
        User u1 = new User("Alice"); 
        
        // Cố tình cắt đứt sợi dây tham chiếu! 
        // Biến u1 bây giờ không trỏ vào đâu cả.
        u1 = null; 
        
        // Lúc này, Object User("Alice") cô đơn trên Heap.
        // Nó chính thức trở thành "RÁC". 
        // Chờ GC đến thu gom vào một lúc nào đó trong tương lai.

        // Bạn có thể gợi ý JVM đi dọn rác ngay (NHƯNG không nên làm thế này trong thực tế)
        System.gc(); 
    }
}
```

## 7. Common Mistakes

- **Lầm tưởng hàm `System.gc()` có quyền uy tuyệt đối:**
  Rất nhiều bạn mới học nghĩ rằng gọi `System.gc()` là JVM sẽ dọn rác ngay lập tức. SỰ THẬT: Hàm này chỉ mang tính chất **"Gợi ý" (Hinting)**. Việc JVM có dọn rác hay không, và khi nào dọn, hoàn toàn là quyền tự quyết của JVM dựa trên các thuật toán tối ưu tài nguyên. Bạn không thể ra lệnh bắt ép nó.

## 8. Edge Cases

**Lỗi Rò rỉ bộ nhớ (Memory Leak) ngay cả khi có GC:**
Java có GC tự động, nhưng bạn vẫn có thể làm tràn bộ nhớ (OutOfMemoryError) nếu code ẩu.
Trường hợp kinh điển nhất: Bạn tạo ra các Object, nhét nó vào một mảng toàn cục (Ví dụ `static List<User> cache = new ArrayList<>()`).
Bạn cứ nhét vào nhưng không bao giờ gọi hàm `cache.remove()`.
Kết quả: Sợi dây tham chiếu từ biến static `cache` đến các Object là VĨNH VIỄN. GC đi ngang qua thấy Object vẫn đang được nối dây nên không dám xóa. Heap đầy dần lên qua từng ngày và cuối cùng Ứng dụng nổ tung.

## 9. Performance Consideration

(Xem lại phần Stop-The-World).
Để cải thiện hiệu năng (giảm thời gian STW xuống cực thấp), Java đã phát triển rất nhiều bộ GC tối tân qua từng năm. 
- Java 8 mặc định dùng **Parallel GC**.
- Java 11/17 mặc định dùng **G1 GC**.
- Java 21 trang bị **ZGC / Shenandoah GC** siêu hiện đại (thời gian STW chỉ tính bằng micro-giây, không thể cảm nhận được độ trễ).

## 10. Best Practices

- **LUÔN LUÔN tránh gọi `System.gc()`** bằng tay trong code thực tế. JVM thông minh hơn bạn gấp hàng ngàn lần. Việc bạn cố tình gọi sẽ gây ra hiện tượng STW không cần thiết, làm giảm hiệu năng hệ thống thê thảm.
- **Tránh tạo Đối tượng rác trong vòng lặp:**
  Ví dụ: `for(int i = 0; i < 1_000_000; i++) { String s = new String("Hi"); }`
  Đoạn code này tạo ra 1 triệu cái rác trong 1 giây, tạo áp lực kinh khủng lên vùng nhớ Heap, ép GC phải dọn dẹp liên tục, làm CPU máy chủ quá tải.

## 11. Interview Questions

1. **Garbage Collection (GC) trong Java là gì?**
   *Gợi ý:* Là tiến trình chạy ngầm tự động giải phóng bộ nhớ Heap bằng cách xóa các Object không còn được tham chiếu.
2. **Hiện tượng Stop-The-World (STW) là gì?**
   *Gợi ý:* Là khoảng thời gian JVM đóng băng toàn bộ các tiến trình của ứng dụng để GC thực hiện việc gom rác an toàn. Trong thời gian này, ứng dụng không thể phản hồi request.
3. **Java có tự động dọn rác, vậy Java có bị Memory Leak (rò rỉ bộ nhớ) không? Nếu có thì tại sao?**
   *Gợi ý:* CÓ. Khi lập trình viên lưu giữ các biến tĩnh (static) như HashMaps, Lists chứa các tham chiếu đến Object mà không bao giờ xóa chúng ra khỏi List, GC sẽ tưởng Object đó vẫn đang được xài và bỏ qua. Về lâu dài sẽ làm đầy RAM.

## 12. Exercises

(Phần này chỉ đọc để mường tượng)
Mở IDE, viết một đoạn code vòng lặp `while(true)` và liên tục tạo ra mảng byte lớn `byte[] arr = new byte[1048576];` (1MB). 
Hãy cấu hình JVM tham số `-Xmx50m` (giới hạn bộ nhớ tối đa chỉ 50MB).
Chạy đoạn code trên. Quan sát kết quả ở console, bạn sẽ được tận mắt chứng kiến cái chết kinh hoàng mang tên `java.lang.OutOfMemoryError: Java heap space`.

## 13. References

- [Baeldung - JVM Garbage Collectors](https://www.baeldung.com/jvm-garbage-collectors)
- [Oracle - Java Garbage Collection Basics](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html)
