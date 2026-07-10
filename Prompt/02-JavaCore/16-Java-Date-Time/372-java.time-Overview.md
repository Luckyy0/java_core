```yaml
Difficulty: Easy
Prerequisites:
  - 368-Date-Time-History
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min
Interview Frequency: Medium (Hỏi về đặc tính thiết kế của API mới)
Production Importance: Extreme (API mặc định cho mọi dự án hiện đại)
Java Version:
  - Java 8+
```

# 372 - Bình Minh Khai Sáng (java.time Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau những thập kỷ vật lộn với mớ hỗn độn `Date` và `Calendar`. Java 8 đã mang đến một sự giải thoát vĩ đại bằng gói `java.time` (Được tiêu chuẩn hóa qua JSR-310).

Kết thúc bài học, bạn sẽ nắm được "Bản đồ kiến trúc" của bộ API Thời gian mới này, và 3 nguyên tắc thiết kế cốt lõi giúp nó trở thành một trong những API tốt nhất từng được tạo ra trong hệ sinh thái Java.

---

## 2. 3 Nguyên Tắc Thiết Kế Cốt Lõi (Core Principles)

Khác với thiết kế chắp vá của thế hệ cũ, JSR-310 được thiết kế tuân thủ nghiêm ngặt 3 nguyên tắc (rất hay bị hỏi trong phỏng vấn):

**1. Immutability (Bất Biến & Thread-Safe):** 
Mọi Class trong gói `java.time` (như `LocalDate`, `Instant`) đều là các Object Bất biến (Giống hệt String). Một khi khởi tạo, bạn không thể thay đổi dữ liệu của nó. Mọi phép toán cộng trừ (`plusDays()`, `minusHours()`) ĐỀU TRẢ VỀ MỘT OBJECT MỚI.
Điều này giúp bạn vô tư vứt các Object thời gian qua lại giữa hàng trăm Thread mà không bao giờ lo bị Race Condition.

**2. Domain-Driven Design (Phân Rã Khái Niệm):**
Thời gian trước kia bị gộp chung vào 1 class `Date`. Giờ đây, chúng được tách bạch cực kỳ rõ ràng theo ngôn ngữ con người:
- Bạn chỉ quan tâm Ngày (Sinh nhật)? Dùng `LocalDate`.
- Bạn chỉ quan tâm Giờ (Giờ báo thức)? Dùng `LocalTime`.
- Bạn quan tâm cả hai (Lịch họp)? Dùng `LocalDateTime`.
- Lịch họp đó có đối tác nước ngoài? Dùng `ZonedDateTime`.

**3. Chronology (Hỗ Trợ Đa Hệ Lịch):**
Mặc dù 99% thời gian bạn dùng Lịch phương Tây (ISO-8601). API này cung cấp sẵn các gói `java.time.chrono` hỗ trợ lịch Hồi Giáo (Hijrah), Lịch Nhật Bản (Japanese), Lịch Thái Lan (ThaiBuddhist) một cách hoàn hảo.

---

## 3. Bản Đồ Phân Loại (The Map)

Để dễ học, hãy chia gói `java.time` thành 4 nhóm chính. Từ bài 373 trở đi, chúng ta sẽ đi sâu vào từng nhóm này.

**Nhóm 1: Thời Gian Con Người (Human Time)**
Là những khái niệm thời gian bạn có thể ghi lên tờ giấy lịch treo tường.
- `LocalDate`: Chứa Ngày, Tháng, Năm (2026-10-01).
- `LocalTime`: Chứa Giờ, Phút, Giây (14:30:00).
- `LocalDateTime`: Gộp 2 cái trên (2026-10-01T14:30:00).
- `ZonedDateTime`: Giống trên + Bơm thêm Múi Giờ (2026-10-01T14:30:00+07:00[Asia/Ho_Chi_Minh]).

**Nhóm 2: Thời Gian Máy Tính (Machine Time)**
Là thứ mà máy chủ hiểu được.
- `Instant`: Lưu đúng duy nhất một con số Nanoseconds tính từ Kỷ nguyên Unix. Bất chấp bạn ở Việt Nam hay Mỹ, Instant của cùng một khoảnh khắc là NHƯ NHAU. Tuyệt đối dùng cái này để lưu vào Database.

**Nhóm 3: Định Lượng Thời Gian (Amounts of Time)**
Là khoảng cách (độ dài) giữa hai mốc thời gian.
- `Period`: Đo bằng Đơn vị to (Năm, Tháng, Ngày). Ví dụ: "Cách nhau 2 năm 3 tháng".
- `Duration`: Đo bằng Đơn vị nhỏ (Giờ, Phút, Giây, Nano-giây). Ví dụ: "Cách nhau 3600 giây".

**Nhóm 4: In Ấn & Hiển Thị (Formatting)**
- `DateTimeFormatter`: Kẻ thay thế hoàn hảo cho `SimpleDateFormat` rác rưởi ngày xưa. Siêu nhanh và Thread-safe 100%.

---

## 4. Interview Questions

**1. [Kiến Trúc] Trong Java 8, tại sao có `LocalDate` rồi mà vẫn có `Instant`? Phân biệt mục đích sử dụng của hai Class này?**
- **Giải thích**: 
Hai Class này đại diện cho 2 góc nhìn đối lập về thời gian.
- `LocalDate` là "Thời gian của con người". Khi bạn nói "Ngày mai tôi sinh nhật (01/10/2026)", đó là LocalDate. Nó MÙ MÚI GIỜ (Time-zone agnostic). Nghĩa là Sinh nhật của bạn ở Việt Nam (01/10) có thể lúc đó ở Mỹ đang vẫn là ngày hôm qua (30/09). Nó dùng cho các logic Business tĩnh (Ngày nghỉ lễ, Lịch thi).
- `Instant` là "Thời gian của vũ trụ". Một tia sét đánh xuống đất, khoảnh khắc đó là Duy Nhất trong toàn vũ trụ, bất kể bạn gọi nó là mấy giờ theo múi giờ nào. Nó được dùng cho Logging, Timestamps trong Database, và các hệ thống phân tán đo lường Performance.

---

## 5. References & Cross References
- **See Also**: [373-LocalDate.md](373-LocalDate.md), [377-Instant.md](377-Instant.md).
- **Concept**: Java 8 Date Time API, JSR-310, Immutability.
