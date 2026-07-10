```yaml
Difficulty: Medium
Prerequisites:
  - Toàn bộ Phase 21
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy quy trình)
Interview Frequency: High (Quy trình CI/CD và Migration)
Production Importance: Extreme (Kinh nghiệm thực chiến chuyển đổi GraalVM)
Java Version:
  - GraalVM 22+ / Spring Boot 3+
```

# 418 - Cẩm Nang Đổ Bộ (GraalVM Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sự hấp dẫn của việc giảm RAM từ 300MB xuống 30MB là quá lớn, khiến nhiều team "đâm đầu" vào build Native Image cho các dự án cũ và chuốc lấy thất bại ê chề. Chữ đỏ (Crash/ClassNotFound) văng mù mịt lúc Runtime.

Bài học này cung cấp 5 nguyên tắc vàng (Best Practices) để chuyển đổi dự án sang GraalVM Native Image an toàn, không rủi ro, và có thể rút lui nếu thất bại.

Kết thúc bài học, bạn sẽ biết cách thiết kế CI/CD cho GraalVM, và cách viết code "AOT-friendly" (Thân thiện với AOT).

---

## 2. Quy Tắc Vàng 1: Viết Code AOT-Friendly

Nếu bạn biết dự án của mình SẼ CÓ THỂ biên dịch sang Native Image, hãy thay đổi cách viết code ngay từ ngày 1.

- **TRÁNH Reflection không cần thiết:** Đừng viết những hàm Reflection chung chung kiểu `Object createInstance(String className)`. Hãy dùng Abstract Factory Pattern, Provider Pattern hoặc Enum.
- **TRÁNH Load Resource động:** Đừng quét nguyên thư mục `/resources/images` lúc Runtime. Hãy liệt kê tên các file cần đọc vào một file `.txt` hoặc Constant tĩnh.
- **HẠN CHẾ Load class bằng tên chuỗi:** Dùng `MyClass.class` thay vì `Class.forName("com.app.MyClass")`. Trình biên dịch AOT nhìn thấy chữ `.class` sẽ gom class đó vào (Compile-time known).
- **CHỌN Thư viện cẩn thận:** Nếu có 2 thư viện làm cùng một việc, hãy chọn thư viện nào quảng cáo "GraalVM Native Support" hoặc không lạm dụng CGLIB.

---

## 3. Quy Tắc Vàng 2: CI/CD "Hai Chân" (Dual Pipeline)

Quá trình `native-image` tốn rất nhiều CPU và RAM, có thể mất từ 5-15 phút tùy độ lớn dự án.
Nếu Developer mỗi lần sửa 1 dòng code phải chờ 15 phút để chạy lại App, họ sẽ nổi điên.

**Thiết kế CI/CD chuẩn cho dự án Native:**
1. **Lúc Code (Local Dev):** Mọi Developer VẪN CHẠY DỰ ÁN TRÊN JVM (HotSpot) bằng lệnh `mvn spring-boot:run`. Tốc độ khởi động tuy tốn 2s nhưng tốc độ Build lại nhanh chóng (2s). Việc hot-reload diễn ra tức thời.
2. **Lúc Unit Test (CI - Pull Request):** Vẫn chạy Unit Test trên JVM để feedback nhanh cho dev (Mất 2-3 phút).
3. **Lúc Build Native (CI/CD - Merge vào Main/Nightly):** Chỉ khi dev tạo Pull Request hoặc Merge code vào nhánh `main`, hệ thống CI/CD (GitHub Actions/Jenkins) mới kích hoạt lệnh build Native Image. Việc chờ 15 phút trên máy chủ CI là hoàn toàn chấp nhận được.
4. **Integration Test trên Native:** Sau khi sinh ra file `.exe`, BẮT BUỘC phải có một bộ Integration/E2E Test chạy đập trực tiếp vào file `.exe` đó để đảm bảo lúc chạy không bị `ClassNotFound` vì thiếu file Metadata JSON.

---

## 4. Quy Tắc Vàng 3: Làm Giàu Tập Dữ Liệu Metadata

Như đã nói ở Bài 416, Agent chỉ ghi lại file JSON đối với những hàm/class MÀ NÓ THẤY BẠN GỌI.
Nếu bạn bật Agent lên, bấm bấm vài tính năng, rồi tắt Agent lấy file JSON mang đi Build, hệ thống sẽ chứa vô vàn BƠM HẸN GIỜ. Những tính năng bạn quên chưa test lúc bật Agent sẽ SẬP lúc lên Production vì thiếu cấu hình Reflection.

**Làm sao để đảm bảo Metadata đủ 100%?**
Không dựa vào việc test tay (Manual testing).
Hãy **Chạy Agent kết hợp với bộ Unit Test/Integration Test**. Cấu hình Maven/Gradle để khi chạy lệnh `mvn test`, nó tự động đính kèm Tracing Agent.
Chỉ cần bộ Test của bạn bao phủ (Code Coverage) 90-100% các nhánh code, Agent sẽ hứng được 100% các class Reflection cần thiết.

---

## 5. Quy Tắc Vàng 4: Theo Dõi RAM (Memory Leak Monitor)

Đừng nghĩ rằng Native Image nhẹ 30MB thì không bao giờ bị Tràn RAM (OOM).
Khi bạn nhét Native Image vào Docker Container, bạn hay cấu hình tham số `-m 100m` (Giới hạn RAM Container là 100MB để tiết kiệm tiền).
Tuy nhiên, Serial GC (Mặc định của bản miễn phí) thu gom rác rất cục súc. Khi có traffic cao tạt qua, RAM vọt lên 120MB, Linux OOM Killer sẽ "bắn chết" Container của bạn lập tức.

**Giải pháp:**
Luôn cấu hình cờ `-Xmx` (Max Heap Size) khi chạy file Native (Ví dụ: `./myapp -Xmx80m`). Dù là file `.exe`, nó VẪN NHẬN các tham số `-Xmx` quen thuộc của Java. Việc này ép Substrate VM phải dọn rác trước khi chạm ngưỡng 100MB của Docker.

---

## 6. Interview Questions

**1. [Kiến Trúc/Chiến Lược] Khi nào thì TUYỆT ĐỐI KHÔNG NÊN dùng GraalVM Native Image?**
- **Giải thích**: 
Bỏ qua sự cường điệu của truyền thông (Hype), Native Image là một công cụ hẹp (Niche tool). TUYỆT ĐỐI KHÔNG dùng trong các trường hợp sau:
1. **Dự án Legacy khổng lồ:** Chạy Java 8, dùng Spring XML, EJB, hoặc Struts. Lượng code Reflection khổng lồ và không có bộ Unit Test tốt. Nếu chuyển sang Native, bạn sẽ tốn 1 năm viết file JSON mà chưa chắc chạy đúng.
2. **Ứng dụng Desktop (Swing/JavaFX):** GUI Java lệ thuộc rất nặng vào hệ điều hành (AWT, JNI). Build Native Image rất đau khổ và không mang lại ích lợi gì vì máy tính user cá nhân không thiếu 100MB RAM.
3. **Ứng dụng phụ thuộc Dynamic Code Gen:** Bất cứ thứ gì cần tải Plugins lúc chạy (Ví dụ IDE, Tomcat, JBoss) hoặc gọi Groovy Script/JavaScript `eval()` lúc chạy. (Trừ khi dùng kèm tính năng Polyglot của Graal, nhưng setup cực kỳ phức tạp).
4. **Hệ thống đòi hỏi Peak Performance cực hạn (Ví dụ: Game Server, HFT):** Việc vứt bỏ JIT Compiler làm mất cơ hội tối ưu hóa Runtime, khiến thông lượng tổng thể bị sụt giảm.

---

## 7. References & Cross References
- **See Also**: [413-GraalVM-Overview.md](413-GraalVM-Overview.md), [416-AOT.md](416-AOT.md).
- **Concept**: AOT-Friendly, Dual Pipeline, Tracing Agent, Max Heap in Native Image.
