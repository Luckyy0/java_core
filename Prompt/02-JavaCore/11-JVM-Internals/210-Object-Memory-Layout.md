# 03 - Vùng nhớ Phương thức (Method Area & Metaspace)

## 1. Purpose

Chương này khai phá vùng nhớ bí ẩn mang tên **Method Area** (hay **Metaspace** từ Java 8 trở đi). 
Mục tiêu là hiểu rõ vùng nhớ này dùng để lưu trữ cái gì, sự thay đổi mang tính lịch sử từ PermGen sang Metaspace đã cứu vớt vô số Server khỏi cảnh sập nguồn như thế nào, và cách cấu hình nó đúng chuẩn Enterprise.

## 2. Prerequisite

- Đã đọc qua chương `02-Class-Loader` (Biết cách JVM nạp file `.class`).
- Phân biệt được sự khác nhau giữa "Bản thiết kế" (Class) và "Thực thể" (Object/Instance).

## 3. Overview

Khi Class Loader đọc một file `.class` từ ổ cứng, dữ liệu nhị phân (Bytecode) của nó sẽ được tống vào đâu? Câu trả lời chính là **Method Area (Vùng nhớ Phương thức)**.
Hãy tưởng tượng Heap là một xưởng sản xuất, nơi sinh ra hàng ngàn đồ vật (Objects). Thì Method Area chính là **Phòng lưu trữ Bản thiết kế (Blueprints)**. Nó chứa toàn bộ cấu trúc của các Class, mã lệnh của các hàm, biến tĩnh (static) và các hằng số.

Method Area là vùng nhớ **Thread-Shared (Dùng chung)**. Tất cả các luồng trong JVM đều phải đọc chung "Bản thiết kế" từ đây để biết cách tạo ra Object.

## 4. Core Concept

Bên trong Method Area chứa những thành phần cực kỳ quan trọng sau:

1. **Class Metadata (Siêu dữ liệu Lớp):** Tên lớp, Tên lớp cha, các interfaces mà nó implements, và access modifiers (public, private...).
2. **Method Code (Mã lệnh Phương thức):** Từng dòng Bytecode của tất cả các hàm (methods) và cả các khối khởi tạo (constructors).
3. **Static Variables (Biến tĩnh):** Các biến được khai báo với từ khóa `static`. (Lưu ý: Kể từ Java 7, *bản thân Object* mà biến static trỏ tới đã được chuyển sang Heap, nhưng *cấu trúc/tham chiếu* của biến static đó vẫn quản lý bởi Class nằm ở Method Area).
4. **Runtime Constant Pool (Hồ chứa hằng số Runtime):** Đây là một bảng tra cứu (Symbol Table) khổng lồ của mỗi Class. Nó chứa các con số hằng, chữ cái hằng, và các tham chiếu tượng trưng (Ví dụ như tên của hàm, tên của field). Nhờ có bảng này, JVM không phải lưu lặp lại chuỗi "main" ở khắp mọi nơi.

## 5. Internal Mechanism

### Cuộc cách mạng: Từ PermGen đến Metaspace (Java 8)
*Method Area chỉ là một khái niệm (Specification).* Còn việc cài đặt nó nằm ở đâu trong thanh RAM thì tùy thuộc vào phiên bản Java.

- **Trước Java 8 (Kỷ nguyên PermGen):** 
  Method Area được đặt bên TONG vùng nhớ Heap, ở một khu vực cố định tên là **Permanent Generation (PermGen)**. Mặc định nó chỉ có 64MB (Rất nhỏ). Ở thời đại đó, các framework như Spring hoặc Hibernate sử dụng công nghệ sinh code động (Dynamic Proxy/Reflection) tạo ra hàng ngàn Class ảo lúc ứng dụng đang chạy. PermGen nhanh chóng bị nhét đầy các Class ảo này, và BÙM! Ứng dụng sập với lỗi kinh điển: `java.lang.OutOfMemoryError: PermGen space`.

- **Từ Java 8 trở đi (Kỷ nguyên Metaspace):** 
  Oracle quyết định xóa sổ PermGen. Họ chuyển toàn bộ Method Area ra khỏi Heap, cất vào vùng nhớ vật lý của hệ điều hành (Native Memory) và gọi nó là **Metaspace**.
  *Phép màu ở đây là:* Vì nằm trên Native Memory, Metaspace có khả năng **Tự động phình to (Auto-grow)** bằng cách mượn thêm RAM từ hệ điều hành. Nhờ đó, lỗi tràn bộ nhớ Class (PermGen) gần như bị tuyệt diệt.

## 6. Example

Phân tách các thành phần vào các vùng nhớ:

```java
public class MetaspaceDemo {              // 1. Cấu trúc class 'MetaspaceDemo' -> Nằm ở Metaspace
    
    private static final int MAX = 100;   // 2. Hằng số '100' -> Nằm ở Runtime Constant Pool (Metaspace)
    private static User globalUser = new User(); // 3. Biến 'globalUser' ở Metaspace, nhưng Object User ở Heap.
    
    public void run() {                   // 4. Lệnh bytecode của hàm 'run' -> Nằm ở Metaspace
        System.out.println(MAX);
    }
}
```

## 7. Common Mistakes

- **"Metaspace tự mở rộng vô hạn nên không bao giờ bị OutOfMemory"**
  Sai lầm chí mạng. Mặc dù Metaspace mượn RAM từ hệ điều hành, nhưng RAM máy chủ là có hạn (Ví dụ máy chỉ có 2GB RAM). Nếu bạn code lỗi (Memory Leak ở ClassLoader), Metaspace sẽ tiếp tục phình to cho đến khi... nó "ăn sạch" 2GB RAM của máy chủ Linux. Lúc này, Hệ điều hành (Linux OOM Killer) sẽ ra tay tàn sát (Kill) luôn tiến trình JVM của bạn mà không kịp báo trước một tiếng nào! Server sẽ tắt đột ngột.

## 8. Edge Cases

- **Tái tải cấu trúc (Hot Reloading / Class Unloading):**
  Trong các môi trường dev như Tomcat hoặc Spring Boot DevTools, khi bạn sửa code và lưu lại, ứng dụng sẽ reload ngay lập tức mà không cần tắt Server. Bản chất là nó tạo ra một ClassLoader mới, nạp lại toàn bộ Class mới vào Metaspace. Nếu các Class cũ không được Garbage Collector dọn dẹp (do ClassLoader cũ bị kẹt/leak reference), Metaspace sẽ bị rác lấp đầy rất nhanh.

## 9. Performance Consideration

Khi Metaspace bị phình to (Auto-grow), mỗi lần nó chạm đến các mốc (thresholds) nhất định, JVM bắt buộc phải kích hoạt một lệnh **Full GC** để cố gắng thu gom rác (xóa các Class không còn xài) hòng giải phóng Metaspace. 
Như đã học ở chương trước, Full GC sẽ gây ra **Stop-The-World (Đóng băng ứng dụng)**. Do đó, việc để Metaspace tự do co giãn liên tục sẽ làm hệ thống của bạn thường xuyên bị giật lag không rõ nguyên nhân.

## 10. Best Practices

- **Luôn đóng khóa (Cap) kích thước của Metaspace trên Production:**
  Dù Metaspace tự co giãn rất tiện cho lúc Dev, nhưng khi mang lên Server (Production), bạn BẮT BUỘC phải đặt giới hạn cứng cho nó để bảo vệ RAM máy chủ.
  Sử dụng cờ: `-XX:MaxMetaspaceSize=256m` (Thường 256MB là quá đủ cho hầu hết các ứng dụng Spring Boot lớn).
  Nếu ứng dụng thực sự bị lỗi rò rỉ Class, thà để nó báo `OutOfMemoryError: Metaspace` (JVM sập có kiểm soát và in log) còn hơn là để nó ăn hết RAM vật lý rồi bị Hệ điều hành "Bắn chết" không để lại dấu vết.

## 11. Interview Questions

1. **Sự khác biệt lớn nhất giữa PermGen (Java 7) và Metaspace (Java 8+) là gì?**
   *Gợi ý:* PermGen nằm TRONG Heap, có dung lượng giới hạn cứng và rất hay bị đầy. Metaspace nằm NGOÀI Heap (trong Native Memory), có thể tự động mở rộng (auto-resize) theo RAM của HĐH.
2. **Runtime Constant Pool là gì? Lợi ích của nó?**
   *Gợi ý:* Là bảng lưu trữ các hằng số, chuỗi, tên biến/hàm của một Class. Nó giúp JVM tiết kiệm bộ nhớ (bằng cách dùng lại các chuỗi/hằng số giống nhau) và thực hiện phân giải tham chiếu động lúc chạy.
3. **Tại sao tôi vẫn nên cấu hình `-XX:MaxMetaspaceSize` dù Metaspace có thể tự mở rộng?**
   *Gợi ý:* Để ngăn chặn nguy cơ ứng dụng bị rò rỉ (Memory Leak) làm phình to Metaspace ăn hết RAM hệ điều hành, dẫn đến việc tiến trình JVM bị hệ điều hành tàn sát (OOM Killer).

## 12. Exercises

**Giả lập sập nguồn Metaspace:**
1. Hãy tìm hoặc tải một thư viện như `CGLib` hoặc `ByteBuddy` (Thư viện chuyên sinh class động).
2. Viết một vòng lặp vô hạn liên tục dùng thư viện đó để tạo ra các Class ảo mới với tên gọi khác nhau.
3. Khởi chạy chương trình bằng Terminal với cờ khóa chặt giới hạn Metaspace rất nhỏ: `java -XX:MaxMetaspaceSize=15m MetaspaceKiller`
4. Ngắm nhìn màn hình. Chỉ trong nháy mắt, chương trình sẽ crash và in ra dòng log huyền thoại: `java.lang.OutOfMemoryError: Metaspace`. Bạn vừa hiểu được nỗi đau của các Senior Dev thời kỳ trước!

## 13. References

- [JEP 122: Remove the Permanent Generation](https://openjdk.org/jeps/122)
- [Baeldung - Metaspace in Java 8](https://www.baeldung.com/java-permgen-metaspace)
