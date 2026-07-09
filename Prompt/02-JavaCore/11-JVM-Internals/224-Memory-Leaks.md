# 06 - Rò rỉ bộ nhớ (Memory Leak)

## 1. Purpose

Chương này giải mã cơn ác mộng lớn nhất của mọi Lập trình viên Java: **Memory Leak**. 
Mục tiêu là hiểu bản chất của rò rỉ bộ nhớ trong Java (hoàn toàn khác với C++), nhận diện 4 "kẻ thủ ác" phổ biến nhất trong code, và trang bị kỹ năng chuẩn Enterprise để săn lùng chúng bằng công cụ phân tích Heap Dump.

## 2. Prerequisite

- Đã hoàn thành chương `05-Reference`.
- Nắm vững khái niệm Khả năng chạm tới (Reachability) của GC.

## 3. Overview

Trong C/C++, Memory Leak xảy ra do sự bất cẩn: Bạn xin RAM bằng `malloc()`, dùng xong nhưng quên gọi `free()`. Miếng RAM đó biến mất khỏi tầm kiểm soát của ứng dụng mãi mãi.
Trong Java, chúng ta không có hàm `free()`. Mọi thứ đã có Garbage Collector (GC) lo liệu. Vậy tại sao Java vẫn bị Memory Leak?

> Định nghĩa Memory Leak trong Java: **"Một Object không còn được Ứng dụng sử dụng nữa, nhưng lập trình viên VÔ TÌNH ĐỂ LẠI một Strong Reference trỏ vào nó"**. 

Hậu quả: GC nhìn thấy Strong Reference, tưởng rằng ứng dụng vẫn đang cần Object này nên tuyệt đối không dám xóa. Rác tích tụ từng ngày, RAM cạn kiệt, và JVM tung ra đòn kết liễu: `java.lang.OutOfMemoryError: Java heap space`.

## 4. Core Concept

Triệu chứng của Memory Leak rất dễ nhận biết trên các công cụ giám sát (như Grafana, Prometheus, Datadog):
1. **Biểu đồ RAM hình Răng cưa hướng lên (Sawtooth Pattern):** Đáy của biểu đồ RAM sau mỗi đợt GC ngày càng dâng cao. Khởi động là 500MB, ngày hôm sau đáy là 800MB, hôm sau nữa là 1.2GB...
2. **CPU Usage vọt lên 100%:** Khi Heap gần đầy, JVM tuyệt vọng. Nó liên tục ra lệnh cho GC chạy (Full GC) để cố gắng tìm không gian trống. GC chạy liên tục chiếm hết CPU của máy chủ, khiến ứng dụng bị "treo" (Đóng băng hoàn toàn - Stop-The-World) trước khi thực sự sập do OOM.

## 5. Internal Mechanism

### 4 "Kẻ thủ ác" phổ biến gây rò rỉ bộ nhớ trong Java:

**Kẻ ác số 1: Static Collections (Cấu trúc dữ liệu Tĩnh)**
Đây là sát thủ số một. Biến `static` thuộc về Class (nằm ở Metaspace) và sống mãi mãi theo vòng đời của ứng dụng. Bất cứ thứ gì bạn nhét vào một List/Map static mà quên `remove()`, nó sẽ dính chặt ở đó và không bao giờ bị GC xóa.

**Kẻ ác số 2: Quên override `equals()` và `hashCode()`**
Nếu bạn dùng một Class tự định nghĩa làm **KEY** trong `HashMap`, nhưng quên override 2 hàm này. Khi bạn truy xuất hoặc cập nhật giá trị bằng một Key mới (dù có cùng dữ liệu bên trong), `HashMap` sẽ nghĩ đó là một Key khác hoàn toàn. Nó liên tục tạo ra các Entry mới thay vì ghi đè Entry cũ. Map phình to và nổ tung.

**Kẻ ác số 3: ThreadLocal trong Thread Pool**
Các Web Server như Tomcat/Spring Boot sử dụng Thread Pool. Các Thread trong Pool được tái sử dụng liên tục và không bao giờ chết. Nếu bạn dùng biến `ThreadLocal` để lưu thông tin User (Ví dụ: Authentication Context) nhưng quên gọi hàm `.remove()` ở khối `finally`. Dữ liệu của User đó sẽ bám chặt vào Thread mãi mãi, rò rỉ sang cả các Request tiếp theo.

**Kẻ ác số 4: Unclosed Resources (Quên đóng luồng)**
Mở một Connection tới Database, đọc File, hoặc mở Network Socket nhưng quên gọi hàm `close()`. Dù Object bị mất kết nối, nhưng các bộ đệm (Buffers) nằm bên dưới Native Memory của OS hoặc các Object quản lý luồng trong Heap vẫn bị kẹt lại. (Giải pháp: Luôn dùng `try-with-resources`).

## 6. Example

Code minh họa cái chết do quên Override `hashCode`:

```java
import java.util.Map;
import java.util.HashMap;

public class MapLeakDemo {
    
    // Class Key KHÔNG có equals() và hashCode()
    static class CustomKey {
        private String name;
        public CustomKey(String name) { this.name = name; }
    }

    public static void main(String[] args) {
        Map<CustomKey, Integer> map = new HashMap<>();
        
        while (true) {
            // Liên tục tạo Key "John" mới. 
            // Đáng lý Map chỉ chứa 1 phần tử (Ghi đè giá trị).
            // Nhưng vì thiếu hashCode, Map coi mỗi lệnh new là 1 Key khác biệt!
            map.put(new CustomKey("John"), 1);
            
            // Theo thời gian, Map chứa hàng triệu phần tử rác -> OutOfMemoryError!
        }
    }
}
```

## 7. Common Mistakes

- **Sai lầm kinh điển: "Khi Server bị OutOfMemory, hãy tăng RAM (-Xmx) để khắc phục".**
  Đây là phản xạ của một Junior. Việc tăng RAM từ 2GB lên 8GB KHÔNG GIẢI QUYẾT được Memory Leak. Nó chỉ giúp chiếc Server "sống thoi thóp" thêm được vài tiếng đồng hồ trước khi đầy rác trở lại. Tệ hại hơn, khi Heap 8GB bị đầy, thời gian GC chạy (Pause time) sẽ kéo dài cực kỳ lâu, làm ứng dụng bị treo cứng ngắc.
  *Cách đúng:* Phải tìm ra thủ phạm bằng Heap Dump.

## 8. Edge Cases

- **Khởi động lại (Restart) Server làm mất dấu tội phạm:**
  Khi Server báo lỗi giật lag, nhiều DevOps ngay lập tức gõ lệnh `systemctl restart`. Lúc này toàn bộ RAM bị xóa sạch, ứng dụng chạy mượt trở lại. Nhưng bạn đã TỰ TAY XÓA SẠCH HIỆN TRƯỜNG VỤ ÁN. Bạn sẽ không bao giờ biết Class nào đã gây ra rò rỉ, và tuần sau nó sẽ sập tiếp.

## 9. Performance Consideration

Làm sao để phá án Memory Leak chuẩn Enterprise?
Bắt buộc phải chụp lại **Heap Dump** (Bản sao toàn bộ dữ liệu trên RAM tại một thời điểm).
- **Chụp chủ động:** Dùng lệnh `jcmd <PID> GC.heap_dump /tmp/dump.hprof`.
- **Chụp bị động (BẮT BUỘC MỌI SERVER PHẢI CÓ):** Gắn cờ `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/heapdump.hprof` vào tham số khởi động của JVM. Khi hệ thống báo OOM, JVM sẽ tự động xuất cái file Dump này ra trước khi sập. 

## 10. Best Practices

Sau khi lấy được file `.hprof`, BẠN KHÔNG THỂ DÙNG MẮT THƯỜNG ĐỂ ĐỌC NÓ.
Hãy tải công cụ **Eclipse MAT (Memory Analyzer Tool)** - Bửu bối trấn phái của Senior Java.
Mở file hprof bằng Eclipse MAT. Bấm vào nút **"Leak Suspects Report"** (Báo cáo các nghi phạm rò rỉ). Phần mềm sẽ quét toàn bộ đồ thị RAM, phân tích và khoanh tròn đỏ báo cho bạn: *"Nghi phạm số 1: Một instance của `java.util.ArrayList` nằm trong class `CacheService` đang chiếm giữ 82% toàn bộ Heap"*.
Bingo! Mở class `CacheService` ra và bạn sẽ biết phải sửa dòng code nào.

## 11. Interview Questions

1. **Khái niệm Memory Leak trong Java khác gì so với C++?**
   *Gợi ý:* Trong C++, Leak là do quên giải phóng thủ công (forget to free). Trong Java, Leak là do vô tình duy trì Strong Reference đến Object không còn dùng, khiến Garbage Collector tưởng ứng dụng vẫn cần nên không dám xóa.
2. **Kể tên 3 nguyên nhân phổ biến gây Memory Leak trong Java.**
   *Gợi ý:* (1) Static Collections tích tụ dữ liệu. (2) Object làm Key trong Map nhưng không override equals/hashCode. (3) Dùng ThreadLocal trong ThreadPool nhưng quên gọi `remove()`.
3. **Khi ứng dụng trên Production bắn ra lỗi OutOfMemoryError, quy trình xử lý của bạn là gì?**
   *Gợi ý:* Tuyệt đối không vội vàng tăng `-Xmx`. Phải đảm bảo cờ `-XX:+HeapDumpOnOutOfMemoryError` đã được bật để có file Heap Dump. Lấy file `.hprof` đó về máy local, dùng Eclipse MAT để chạy Leak Suspects Report tìm ra class nào đang gây leak, sau đó sửa code.

## 12. Exercises

**Thực hành làm thám tử phân tích RAM:**
1. Hãy copy đoạn code `MapLeakDemo` ở phần Example.
2. Biên dịch và chạy nó với cờ: `java -Xmx20m -XX:+HeapDumpOnOutOfMemoryError MapLeakDemo`.
3. Tầm vài giây sau, ứng dụng sẽ sập và báo `java.lang.OutOfMemoryError: Java heap space`, đồng thời báo `Dumping heap to java_pidXXXX.hprof ...`.
4. Tải phần mềm [Eclipse MAT](https://eclipse.dev/mat/downloads.php) về (Hoàn toàn miễn phí).
5. Open file hprof bằng Eclipse MAT. Nhấp vào "Leak Suspects Report" và tự mình chứng kiến phần mềm "chỉ mặt điểm tên" class `CustomKey` và `HashMap` tội lỗi của bạn.

## 13. References

- [Baeldung - Memory Leaks in Java](https://www.baeldung.com/java-memory-leaks)
- [Eclipse Memory Analyzer (MAT)](https://eclipse.dev/mat/)
