```yaml
Difficulty: Hard
Prerequisites:
  - 413-GraalVM-Overview
  - 415-Native-Image
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Medium (So sánh hiệu năng)
Production Importance: High (Ra quyết định kiến trúc)
Java Version:
  - GraalVM 22+
```

# 417 - Đánh Đổi Lợi Ích (GraalVM Performance: JIT vs AOT) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi tìm hiểu về GraalVM JIT (Khởi động chậm, chạy siêu nhanh) và Native Image AOT (Khởi động siêu nhanh, chạy ổn), một câu hỏi lớn được đặt ra: **Vậy cuối cùng tôi nên chọn cái nào cho dự án của mình?**

Trong ngành Kỹ thuật Phần mềm (Software Engineering), không có "Viên đạn bạc" (Silver Bullet) nào giải quyết được mọi bề. Tất cả đều là sự Đánh đổi (Trade-offs).

Kết thúc bài học, bạn sẽ phân tích được các chỉ số hiệu năng (Metrics) quan trọng, hiểu rõ bức tranh So sánh hiệu năng toàn diện giữa JIT và AOT, và đưa ra quyết định đúng đắn dựa trên Workload (Loại tải) của hệ thống.

---

## 2. Các Chỉ Số Hiệu Năng (Performance Metrics)

Khi đánh giá một hệ thống Java, chúng ta không chỉ nói "nhanh" hay "chậm". Cần định lượng qua 4 chỉ số (Cân bằng lại tùy nghiệp vụ):

1. **Startup Time (Thời gian khởi động):** Từ lúc ấn chạy đến lúc nhận Request đầu tiên.
2. **Warm-up Time (Thời gian làm nóng):** Thời gian ứng dụng chạy "chậm" trước khi JIT tối ưu hóa xong để đạt tốc độ tối đa.
3. **Peak Throughput (Thông lượng đỉnh):** Khi đã chạy ổn định, số Request xử lý được trong 1 giây là bao nhiêu (Req/s)? Càng cao càng tốt.
4. **Memory Footprint (Dấu chân bộ nhớ):** Ứng dụng ngốn bao nhiêu RAM để duy trì hoạt động? (Rất quan trọng khi chạy trên Cloud vì RAM là tiền).

---

## 3. Trận Chiến Kinh Điển: JVM (JIT) vs Native Image (AOT)

Hãy so sánh trực diện 2 chế độ này trên một ứng dụng Spring Boot điển hình.

| Tiêu Chí | JVM (HotSpot / Graal JIT) | Native Image (Substrate VM AOT) | Kẻ Chiến Thắng |
| :--- | :--- | :--- | :--- |
| **Startup Time** | Chậm (Vài giây đến chục giây). Phải tải class, nạp JVM, chạy static init. | Siêu Nhanh (10ms - 50ms). Dữ liệu đã được nung sẵn vào file `.exe`. | 🏆 **Native Image** |
| **Warm-up Time** | Dài. Phải mất vài chục phút chạy liên tục để JIT thu thập đủ Profiling và biên dịch mã C2. | KHÔNG CÓ Warm-up. Nhanh ngay từ mili-giây đầu tiên vì mã đã biên dịch sẵn từ lúc Build. | 🏆 **Native Image** |
| **Memory Footprint** | Rất nặng (~300MB - 1GB). Tốn RAM chứa bộ máy JVM, JIT Compiler, Metaspace. | Siêu nhẹ (~20MB - 50MB). Chỉ chứa Code và dữ liệu thực tế. | 🏆 **Native Image** |
| **Peak Throughput** | TỐT NHẤT. Sau khi warm-up, JIT hiểu rõ dữ liệu Runtime (Dynamic Profiling) và tối ưu hóa cực sâu (Method Inlining triệt để). | Thấp hơn 10% - 20%. AOT dịch tĩnh (Static), không biết Runtime thế nào nên chỉ dám tối ưu hóa bảo thủ (Conservative). | 🏆 **JVM (JIT)** |
| **Max Latency (GC Pause)** | Rất thấp (Dưới 1ms nếu dùng ZGC/Shenandoah). JVM hỗ trợ các thuật toán dọn rác tối tân nhất. | Thường cao hơn. Native (Bản Free CE) chỉ dùng Serial GC. Tải cao sẽ gây Pause dài (Phải mua bản GraalVM EE mới có G1 GC). | 🏆 **JVM (JIT)** |
| **Thời gian Build** | Cực nhanh (Vài giây với Maven/Gradle). Chế độ Dev rất thoải mái. | Cực chậm (Vài phút đến chục phút) và ngốn nhiều RAM (Cần máy > 8GB RAM để build). Chế độ Dev đau khổ. | 🏆 **JVM (JIT)** |

---

## 4. Công Nghệ Lai (PGO - Profile-Guided Optimization)

Native Image thua Peak Throughput vì nó "mù thông tin" lúc Build. 
Để vá lỗ hổng này, Oracle GraalVM (Bản EE hoặc Oracle JDK) cung cấp tính năng **PGO (Tối ưu hóa có định hướng cấu hình)**.

**Quy trình:**
1. Build một bản Native Image ĐẶC BIỆT (Có nhúng công cụ thu thập log).
2. Chạy bản đó lên, dùng Tool nã 1 triệu Request giả lập vào. Hệ thống sẽ ghi lại file `default.iprof` (Kể lại cho compiler nghe: Hàm A chạy 90%, nhánh B chạy 10%).
3. Mang file `default.iprof` đó Build lại lần thứ 2: `native-image --pgo=default.iprof -jar app.jar`

Kết quả: Trình biên dịch AOT bây giờ ĐÃ CÓ THÔNG TIN (Dù là thông tin thu trước). Bản Build lần 2 sẽ có Peak Throughput **Gần bằng hoặc ngang ngửa** JVM JIT! 
*(Nhưng quá trình CI/CD sẽ cực kỳ phức tạp và kéo dài).*

---

## 5. Interview Questions

**1. [Kiến Trúc] Sếp giao cho bạn 2 dự án mới: (A) Một hệ thống AI nhận diện khuôn mặt chạy background 24/7. (B) Một AWS Lambda API thu thập click chuột của User (Chỉ gọi khi có click, có thể 1 tiếng mới gọi 1 lần). Bạn sẽ chọn JVM hay Native Image cho từng dự án?**
- **Giải thích**: 
Dựa vào Workload, ta đưa ra quyết định:
- **Dự án A (Long-running, Compute Intensive): Chọn JVM (Graal JIT).** Vì chạy 24/7, thời gian khởi động (Startup) chênh nhau 10 giây không là gì cả. Nhưng 10% Peak Throughput mà JIT mang lại sẽ giúp hệ thống xử lý được nhiều ảnh hơn mỗi giây, tối đa hóa công suất CPU máy chủ. (Tất nhiên nên kết hợp ZGC để giảm giật lag).
- **Dự án B (Serverless / Event-Driven): Chọn Native Image.** Môi trường AWS Lambda tính tiền theo RAM và ms chạy. Nếu 1 tiếng mới có khách gọi, Lambda container của Amazon sẽ bị "ngủ đông" (Scale to zero). Khi khách nhấn Click, container bật lại (Cold Start). Nếu dùng JVM mất 3s bật, User sẽ thấy app bị đơ 3s. Native Image bật trong 0.05s, chạy hàm trong 0.01s và tắt luôn. User thấy siêu nhanh, và tiền trả cho AWS cực kỳ rẻ (Chỉ trả tiền cho 0.06s và 128MB RAM).

---

## 6. References & Cross References
- **See Also**: [413-GraalVM-Overview.md](413-GraalVM-Overview.md), [414-Graal-JIT.md](414-Graal-JIT.md).
- **Concept**: Startup Time, Warm-up, Peak Throughput, Memory Footprint, PGO (Profile-Guided Optimization).
