```yaml
Difficulty: Easy
Prerequisites:
  - 254-Java-Design-Principles
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Low (Quá đơn giản để hỏi thành một câu lớn)
Production Importance: High (Mẫu thiết kế được sử dụng nhiều nhất một cách vô thức)
Java Version:
  - All versions
```

# 268 - Bức Bình Phong (Facade Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mỗi buổi sáng khi bạn ra xe ô tô đi làm, bạn chỉ cần bấm nút "Start". Động cơ nổ máy, điều hòa tự bật, đài radio tự phát. Bạn KHÔNG CẦN BIẾT quá trình bơm xăng diễn ra thế nào, bugi đánh lửa ra sao, hệ thống điện làm việc thế nào. Cái nút "Start" đó chính là một **Facade (Bức bình phong / Mặt tiền)** che giấu đi sự phức tạp của hàng ngàn linh kiện cơ khí bên dưới.

Trong lập trình, **Facade Pattern** (Nhóm Cấu trúc - Structural) cung cấp một giao diện (Interface) cấp cao, đơn giản hóa việc giao tiếp với một hệ thống con (Subsystem) phức tạp chứa hàng tá các class rườm rà.

Kết thúc bài học, bạn sẽ biết cách áp dụng Facade để giảm Coupling (Sự phụ thuộc) giữa Client và các thư viện bên thứ 3.

---

## 2. Kẻ Địch: Thư Viện Phức Tạp

Giả sử bạn phải viết tính năng Xử lý Video (Chuyển đổi MP4 sang OGG). Bạn tải một thư viện `FFMpeg` khổng lồ về. Để convert 1 cái video, Client code của bạn phải làm thế này:

```java
// Client phải tự mò mẫm cách dùng thư viện (Quá phức tạp!)
public class App {
    public void convertVideo(String fileName) {
        VideoFile file = new VideoFile(fileName);
        Codec sourceCodec = CodecFactory.extract(file);
        Codec destinationCodec = new OggCompressionCodec();
        VideoBuffer buffer = BitrateReader.read(file, sourceCodec);
        VideoBuffer result = BitrateReader.convert(buffer, destinationCodec);
        AudioFixer.fix(result);
        new FileSaver().save(result, "output.ogg");
    }
}
```
**Vấn đề:** 
Lớp `App` của bạn bị dính chặt (Tight Coupling) vào 6 lớp khác nhau của thư viện `FFMpeg`. Lỡ ngày mai thư viện đó update phiên bản mới, đổi tên hàm, bạn sẽ phải lôi code của `App` ra sửa rất nhiều chỗ.

---

## 3. Triển Khai Facade

Tạo ra một lớp "Mặt tiền" (Facade) đứng ra bao bọc lấy sự phức tạp đó. Cung cấp ĐÚNG MỘT HÀM cực kỳ dễ xài cho Client.

```java
// Lớp Facade - Nơi chôn vùi sự phức tạp
public class VideoConverterFacade {
    
    // Client chỉ cần gọi hàm này, không cần quan tâm bên trong làm gì
    public File convertVideo(String fileName, String format) {
        System.out.println("VideoConverterFacade: conversion started.");
        
        // Bê nguyên đống code phức tạp vào đây
        VideoFile file = new VideoFile(fileName);
        Codec sourceCodec = CodecFactory.extract(file);
        Codec destinationCodec = (format.equals("mp4")) ? 
            new MPEG4CompressionCodec() : new OggCompressionCodec();
        
        VideoBuffer buffer = BitrateReader.read(file, sourceCodec);
        VideoBuffer result = BitrateReader.convert(buffer, destinationCodec);
        AudioFixer.fix(result);
        
        return new FileSaver().save(result, fileName + "." + format);
    }
}
```

**Client bây giờ nhàn hạ:**
```java
public class App {
    public void convertVideo(String fileName) {
        // Chỉ nói chuyện với 1 lớp duy nhất (Facade)
        VideoConverterFacade converter = new VideoConverterFacade();
        File oggVideo = converter.convertVideo(fileName, "ogg");
    }
}
```

**Lợi ích:**
- Ứng dụng của bạn (Client) được cách ly hoàn toàn khỏi thư viện bên dưới. Code siêu ngắn gọn.
- Nếu muốn đổi thư viện convert video khác, bạn chỉ cần sửa bên trong lớp `VideoConverterFacade`.

---

## 4. Facade Không Phải Là Độc Tài

Một sai lầm phổ biến là nghĩ rằng: Đã có Facade rồi thì Client KHÔNG ĐƯỢC PHÉP gọi trực tiếp vào các class con bên dưới nữa.

**KHÔNG PHẢI VẬY.** Facade chỉ cung cấp một "Lối tắt" (Shortcut) tiện lợi cho 90% nhu cầu phổ thông. 
Nếu một chuyên gia cần chỉnh tay thông số Bugi đánh lửa của ô tô, anh ta hoàn toàn có quyền mở mui xe lên và can thiệp trực tiếp (gọi thẳng vào các Subsystem classes). Facade không giấu (hide) các class đó đi, nó chỉ làm cho chúng dễ dùng hơn.

---

## 5. Interview Questions

**1. [Kiến Trúc] Phân biệt Facade Pattern, Adapter Pattern và Proxy Pattern? Cả ba đều là một lớp bọc lấy một hoặc nhiều lớp khác.**
- **Giải thích**: 
  - **Facade Pattern:** Bọc MỘT NHÓM CÁC CLASS (hệ thống con phức tạp) để cung cấp MỘT giao diện ĐƠN GIẢN HƠN. Mục đích: Tiện dụng và giảm Coupling.
  - **Adapter Pattern:** Bọc MỘT CLASS có sẵn để biến đổi giao diện (Interface) của nó thành một giao diện khác tương thích với hệ thống hiện tại. Mục đích: Chuyển đổi để tương thích.
  - **Proxy Pattern:** Bọc MỘT CLASS, cung cấp CÙNG MỘT GIAO DIỆN (Interface) y hệt như class gốc, nhưng lén lút kiểm soát việc truy cập (ví dụ check quyền, lazy load) trước khi đẩy lời gọi tới class thật. Mục đích: Kiểm soát truy cập.

**2. [Thiết Kế] Nếu tôi đưa toàn bộ các lệnh gọi API Database, API Thanh Toán, API Gửi Email vào chung một lớp `GodFacade`, điều này có đúng với tinh thần của Facade Pattern không?**
- **Giải thích**: KHÔNG. Bạn đang biến Facade thành một "God Object" (Lớp Chúa tể làm mọi thứ), vi phạm nghiêm trọng nguyên tắc SRP (Single Responsibility Principle). Nếu hệ thống con quá lớn, hãy tách nó ra thành nhiều Facade riêng biệt, ví dụ `PaymentFacade`, `NotificationFacade`. Mỗi Facade chỉ nên đại diện cho một mảng logic nghiệp vụ (Subsystem) nhất định. Một Facade quá béo sẽ trở thành thảm họa bảo trì.

---

## 6. References & Cross References
- **See Also**: [267-Adapter-Pattern.md](267-Adapter-Pattern.md), [269-Proxy-Pattern.md](269-Proxy-Pattern.md)
- **Concept**: Loose Coupling, Separation of Concerns (SoC).
