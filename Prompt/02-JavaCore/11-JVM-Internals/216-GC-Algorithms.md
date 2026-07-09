# 07 - Tối ưu hóa Gom rác (Garbage Collection Algorithms)

## 1. Purpose

Chào mừng bạn đến với chương cuối cùng của Module 04. Chương này đưa bạn vào đẳng cấp của một Senior Performance Engineer.
Bạn sẽ tìm hiểu sự tiến hóa của các Thuật toán dọn rác (GC Algorithms) trong Java: từ thuật toán cổ điển tới các "quái vật" công nghệ hiện đại như **G1 GC** và **ZGC**. Mục tiêu là giúp bạn biết cách chọn đúng loại vũ khí GC để trị căn bệnh Stop-The-World cho từng loại hệ thống khác nhau.

## 2. Prerequisite

- Đã hoàn thành chương `02-Heap` (Biết về Eden, Survivor, Old Gen).
- Nắm vững khái niệm Stop-The-World (STW) ở Module 03.

## 3. Overview

Khi Heap của ứng dụng lớn dần (từ 1GB lên 100GB), thuật toán Mark-and-Sweep (Đánh dấu và Quét) truyền thống bộc lộ điểm yếu chết người: Để quét sạch 100GB, GC phải "đóng băng" (Stop-The-World) toàn bộ ứng dụng trong vài phút. Không một hệ thống giao dịch chứng khoán hay game server nào có thể chịu đựng được việc bị đơ 1 phút.
Để giải quyết bài toán này, các kỹ sư thiết kế Java đã phải liên tục cải tiến và phát minh ra các Bộ thu gom rác (Garbage Collectors) mới mạnh mẽ hơn.

## 4. Core Concept

Có 3 bộ GC mà bạn nhất định phải biết khi làm việc thực tế:

1. **Parallel GC (Mặc định ở Java 8):**
   Thuật toán cổ điển. Nó chia Heap làm 3 cục khổng lồ (Young, Old). Khi dọn rác, nó huy động *nhiều luồng (multi-thread)* cùng dọn một lúc để dọn nhanh nhất có thể (Tối đa hóa Throughput). Tuy nhiên, trong suốt quá trình dọn, ứng dụng vẫn bị Stop-The-World.
2. **G1 GC (Garbage-First - Mặc định từ Java 9):**
   Đánh dấu một cuộc cách mạng về kiến trúc. Thay vì chia Heap thành 3 cục khổng lồ, G1 băm nát Heap thành **hàng ngàn ô vuông nhỏ (Regions)**. Mỗi Region có thể đóng vai trò là Eden, Survivor, hoặc Old linh hoạt. Khi rảnh rỗi, G1 sẽ ưu tiên dọn các ô *CHỨA NHIỀU RÁC NHẤT* (Garbage First) để giải phóng RAM nhanh nhất. 
3. **ZGC (Z Garbage Collector - Trình làng Java 11, ổn định ở 15):**
   Vũ khí tối thượng cho High-End Server. ZGC có thể quản lý cục Heap khổng lồ tới 16 Terabytes mà vẫn **ĐẢM BẢO thời gian Stop-The-World luôn DƯỚI 1 mili-giây**. ZGC làm được điều kỳ diệu này nhờ thuật toán chạy *Đồng thời (Concurrent)* 100% với ứng dụng.

## 5. Internal Mechanism

### Ma thuật của ZGC: Làm sao dọn rác mà không cần Stop-The-World?
Hãy tưởng tượng GC đang bê một Object từ vị trí A dời sang vị trí B (để chống phân mảnh). Đúng lúc đó, luồng Ứng dụng chạy tới và đọc vị trí A. Nếu không Stop-The-World, ứng dụng sẽ đọc nhầm vùng nhớ rác!
ZGC giải bài toán này bằng **Colored Pointers (Con trỏ nhuộm màu)** và **Load Barriers (Rào cản tải)**.
1. ZGC thay đổi các bit bên trong con trỏ để "nhuộm màu" (Đánh dấu Object này đang bị dời đi).
2. Khi Ứng dụng cố tình truy cập con trỏ, nó vấp phải một cái `Load Barrier` do JIT Compiler cài cắm sẵn.
3. Load Barrier thấy con trỏ bị "nhuộm màu", nó lập tức chặn ứng dụng lại trong một khoảnh khắc siêu ngắn, tra cứu bảng địa chỉ, và âm thầm bẻ lái (chuyển hướng) con trỏ của ứng dụng sang thẳng vị trí B mới tinh.
Mọi thứ diễn ra mượt mà, ứng dụng không hề nhận ra Object đã bị dọn đi chỗ khác!

## 6. Example

Cách kích hoạt các bộ GC trong Terminal:

- Chạy với G1 GC (Mặc định Java 9+):
  `java -XX:+UseG1GC -Xmx4g MyApp`
- Chạy với Parallel GC (Ưu tiên năng suất tính toán, không sợ lag):
  `java -XX:+UseParallelGC -Xmx4g MyApp`
- Chạy với quái vật ZGC (Ưu tiên độ trễ siêu thấp):
  `java -XX:+UseZGC -Xmx4g MyApp`

## 7. Common Mistakes

- **Lầm tưởng: "ZGC xịn nhất nên tôi sẽ ép mọi Server dùng ZGC".**
  Sai lầm của sự ám ảnh công nghệ! Để chạy "Đồng thời" với ứng dụng (Concurrent), ZGC cần tiêu tốn một lượng CPU cực lớn và đòi hỏi Heap phải có nhiều khoảng trống để nó xoay sở. Nếu bạn chạy ZGC trên một Microservice nhỏ xíu (Heap 512MB, 1 core CPU), ZGC sẽ bóp nghẹt ứng dụng vì nó cướp hết CPU để chạy Load Barriers. Đối với app nhỏ, G1 hoặc thậm chí Serial GC lại là chân ái!
- **Over-Tuning (Tối ưu hóa quá đà) với G1 GC:**
  Nhiều Dev cũ có thói quen copy các cờ `-XX:NewRatio`, `-XX:SurvivorRatio` từ Java 8 gắn sang Java 11 (dùng G1). ĐIỀU NÀY PHÁ HỎNG G1. 
  Sức mạnh của G1 nằm ở cơ chế Machine Learning tự động thích ứng. Khi bạn cứng nhắc ép tỷ lệ các vùng, G1 bị phế võ công.

## 8. Edge Cases

- **Concurrent Mode Failure (Sự sụp đổ của thuật toán Đồng thời):**
  ZGC hoặc G1 đều cố dọn rác *song song* với ứng dụng. Nhưng điều gì xảy ra nếu "Ứng dụng xả rác NHANH HƠN tốc độ GC dọn dẹp"?
  Hậu quả: Heap bị lấp đầy hoàn toàn. Thuật toán Đồng thời đầu hàng (Concurrent Mode Failure). Ngay lập tức, JVM tự động kích hoạt "Kế hoạch B": Triệu hồi Full GC truyền thống, Stop-The-World toàn bộ hệ thống để dọn rác một cách cực đoan. Server của bạn sẽ treo đứng 10 giây!
  *Cách khắc phục:* Cấp thêm RAM, hoặc tăng số lượng luồng chạy đồng thời của GC (`-XX:ConcGCThreads`).

## 9. Performance Consideration

Nguyên tắc vàng khi chọn Bộ GC:
- **Throughput (Năng suất):** Bạn đang chạy thuật toán Render Video, xử lý Batch cuối ngày. Không có User tương tác. Bạn cần CPU tập trung 100% làm việc, không chia CPU cho GC chạy ngầm. -> **Chọn Parallel GC**.
- **Low Latency (Độ trễ thấp):** Ứng dụng chứng khoán, Game Server. Trễ 10ms là mất tiền. Máy chủ siêu to. -> **Chọn ZGC (hoặc Shenandoah)**.
- **Balance (Cân bằng):** Ứng dụng Web API bình thường (Spring Boot), cần cân bằng giữa năng suất và độ trễ. -> **Giữ nguyên mặc định G1 GC**.

## 10. Best Practices

- **Cách Tuning (Tinh chỉnh) G1 GC chuẩn nhất:**
  Tránh xa các cờ cấu hình chi tiết. Với G1, bạn chỉ cần ném cho nó 2 tham số duy nhất:
  1. Kích thước RAM: `-Xmx4g -Xms4g`
  2. Mục tiêu độ trễ: `-XX:MaxGCPauseMillis=200` (Bảo G1: "Mày làm sao thì làm, tao cho phép mày đóng băng ứng dụng tối đa 200 mili-giây mỗi lần thôi").
  G1 sẽ tự động điều chỉnh số lượng Region của Eden, Old để cố gắng thỏa mãn yêu cầu của bạn!

## 11. Interview Questions

1. **Sự khác biệt về kiến trúc vùng nhớ giữa Parallel GC và G1 GC?**
   *Gợi ý:* Parallel chia Heap làm 3 vùng khổng lồ. G1 băm Heap thành hàng ngàn ô nhỏ (Regions) kích thước bằng nhau, cho phép dọn dẹp cục bộ từng phần thay vì phải quét toàn bộ.
2. **Lệnh `-XX:MaxGCPauseMillis` có tác dụng gì trong G1 GC?**
   *Gợi ý:* Đặt mục tiêu mềm (Soft target) cho thời gian Stop-The-World tối đa. G1 sẽ điều chỉnh thuật toán (Tăng giảm kích thước Eden) để cố gắng không vượt quá giới hạn thời gian này.
3. **Làm sao ZGC có thể đạt được thời gian STW dưới 1 mili-giây?**
   *Gợi ý:* Thực hiện mọi công việc nặng (Mark, Relocate) một cách Concurrent (Đồng thời) với ứng dụng. Giải quyết bài toán xung đột dữ liệu bằng kỹ thuật Colored Pointers và Load Barriers.

## 12. Exercises

**Thực nghiệm hiệu năng G1 GC:**
1. Viết một chương trình tạo ra mảng rác liên tục để làm đầy RAM.
2. Chạy lần 1: `java -XX:+UseG1GC -Xmx100m -XX:MaxGCPauseMillis=500 -Xlog:gc* Demo` (Mục tiêu STW 500ms).
3. Chạy lần 2: Đổi mục tiêu thành 10ms (`-XX:MaxGCPauseMillis=10`).
4. Quan sát log. Bạn sẽ thấy ở lần 2, G1 chạy GC cực kỳ liên tục (chạy liên tọi) để dọn từng chút rác một hòng giữ thời gian đóng băng dưới 10ms. Bạn vừa ép G1 vắt kiệt sức lao động của CPU!

## 13. References

- [Oracle - Getting Started with the G1 Garbage Collector](https://www.oracle.com/technical-resources/articles/java/g1gc.html)
- [Baeldung - ZGC (The Z Garbage Collector)](https://www.baeldung.com/jvm-zgc-garbage-collector)
