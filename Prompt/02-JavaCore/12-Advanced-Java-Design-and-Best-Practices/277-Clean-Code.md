```yaml
Difficulty: Easy
Prerequisites:
  - 254-Java-Design-Principles
Estimated Reading Time: 20 min
Estimated Practice Time: Life-time
Interview Frequency: High (Ảnh hưởng đến kết quả vòng Code Interview/Take-home)
Production Importance: Extreme (Bạn sẽ bị sa thải nếu viết code rác rưởi)
Java Version:
  - All versions
```

# 277 - Nghệ Thuật Viết Code Sạch (Clean Code) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

*"Bất kỳ một thằng ngốc nào cũng có thể viết code cho máy tính hiểu. Chỉ có những lập trình viên giỏi mới viết code cho con người hiểu."* (Martin Fowler).

Bạn dành 90% thời gian để ĐỌC code cũ, và chỉ 10% thời gian để VIẾT code mới. Nếu bạn viết code mà nửa năm sau chính bạn đọc lại không hiểu mình viết gì, đó là mã rác (Bad Code).

**Clean Code (Mã sạch)**, theo triết lý của Uncle Bob (Robert C. Martin), là bộ quy tắc biến mã nguồn thành một cuốn văn xuôi dễ đọc, dễ hiểu và dễ mở rộng. 

Kết thúc bài học, bạn sẽ nắm vững 4 nhóm nguyên tắc tối thượng để viết code "sạch tươm" khiến đồng nghiệp nể phục.

---

## 2. Nghệ Thuật Đặt Tên (Naming)

Cái tên là thứ đầu tiên đập vào mắt người đọc. Một cái tên tồi tệ sẽ hủy hoại 100 dòng code xuất sắc.

### 1. Intention-Revealing (Bộc lộ rõ ý định)
Đừng bao giờ dùng `a`, `b`, `x`, `y`.
- Thối: `int d; // elapsed time in days` (Phải ghi comment mới hiểu).
- Sạch: `int elapsedTimeInDays;`

### 2. Avoid Disinformation (Tránh gây nhiễu thông tin)
- Không dùng từ `List` nếu nó không thực sự là đối tượng kiểu List (List là từ khóa đặc biệt ở Java). 
- Ví dụ thối: `Account[] accountList`. (Nó là mảng mà!). Hãy sửa thành `Account[] accounts`.

### 3. Pronounceable & Searchable (Dễ phát âm & Dễ tìm kiếm)
- Nếu bạn đặt tên biến là `genymdhms` (Generation Year Month Day Hour Min Sec), đồng nghiệp thảo luận bằng miệng sẽ gọi nó là "cái biến giê-ni-mờ-đờ-hát...". 
- Sạch: `generationTimestamp`.
- Dễ tìm kiếm: Đừng dùng các hằng số vô tri (Magic numbers) nằm rải rác.
- Thối: `if (state == 4) ...` (Số 4 là gì???)
- Sạch: `if (state == WORKER_STATE_READY) ...`

---

## 3. Nghệ Thuật Viết Hàm (Functions)

Hàm là động từ, Class là danh từ. Các hàm phải được thiết kế như những câu kể mạch lạc.

### 1. Small! (Hàm phải NHỎ)
Quy tắc vàng của hàm: (1) Nó phải nhỏ. (2) Nó phải NHỎ HƠN NỮA. (Uncle Bob đề nghị hàm không quá 20 dòng).

### 2. Do ONE Thing (Làm MỘT việc duy nhất - SRP)
Hàm chỉ nên làm 1 việc, làm việc đó thật tốt, và CHỈ LÀM DUY NHẤT việc đó. 
- Nếu hàm tên là `checkPassword()`, nhưng bên trong bạn lại lén lút gọi hàm `Session.initialize()`, đó là LỜI NÓI DỐI (Side Effect). Hãy đổi tên thành `checkPasswordAndInitializeSession()` hoặc gỡ logic khởi tạo ra.

### 3. One Level of Abstraction per Function (Cùng một mức độ Trừu tượng)
Đừng trộn lẫn các dòng code gọi API bậc cao (`getHtml()`) với các dòng code xử lý byte bậc thấp (`String.append("\n")`) trong cùng 1 hàm. Nó sẽ làm người đọc bối rối không biết hàm đang ở tầng (Layer) nào.

### 4. Bỏ qua cờ Boolean (Flag Arguments)
Hàm truyền tham số Boolean (`render(true)`) là bằng chứng cho việc hàm làm 2 chuyện khác nhau! Hãy tách thành 2 hàm: `renderForPremium()` và `renderForStandard()`.

---

## 4. Nghệ Thuật Ghi Chú (Comments)

Sự thật phũ phàng: **Comment là một sự thất bại.** Thất bại trong việc dùng Code để diễn tả ý định!

### Đừng Comment Code Rác, Hãy Viết Lại Code
- Thối: 
```java
// Check to see if the employee is eligible for full benefits
if ((employee.flags & HOURLY_FLAG) && (employee.age > 65))
```
- Sạch (Không cần comment, vì code tự giải thích được):
```java
if (employee.isEligibleForFullBenefits())
```

### Đừng bao giờ có "Mã chết bị cmt lại" (Commented-Out Code)
Trong dự án, rất hay gặp những dòng code bị comment (// `callOldApi()`). Người đi sau không dám xóa vì sợ, cứ thế để chục năm.
- Sự thật: Hệ thống quản lý mã nguồn (Git) đã lưu lại tất cả lịch sử. MẠNH DẠN XÓA TẤT CẢ CODE BỊ COMMENT. Cần thì vào Git lấy lại.

---

## 5. Xử Lý Lỗi (Error Handling)

Xử lý lỗi là cần thiết, nhưng xử lý lỗi KHÔNG ĐƯỢC làm che khuất luồng Logic chính.

### 1. Dùng Exception thay vì Trả về Mã Lỗi (Return Code)
- Thối: 
```java
DeviceHandle handle = getHandle(dev);
if (handle != DeviceHandle.INVALID) {
    if (handle.pause() != DeviceHandle.SUCCESS) {
        log.error("Pause fail");
    }
}
```
- Sạch (Luồng logic sáng sủa, lỗi đẩy xuống catch):
```java
try {
    pauseDevice();
} catch (DeviceException e) {
    log.error("Pause fail", e);
}
```

### 2. Don't Return Null (Tuyệt đối không trả về null)
Nếu bạn trả về `null`, người gọi sẽ phải nhét một tỉ câu lệnh `if (obj != null)` vào code. Hãy trả về Danh sách rỗng (`Collections.emptyList()`), hoặc ném Exception, hoặc áp dụng Null Object Pattern (hoặc `Optional` trong Java 8).

### 3. Don't Pass Null (Không truyền Null vào đối số)
Nếu bạn truyền null vào hàm, hàm đó sẽ phải check null ở đầu vào. Nếu nó quên, ứng dụng sập `NullPointerException`. Đừng bao giờ truyền null.

---

## 6. Interview Questions

**1. [Lý Thuyết] Thế nào là một cái tên biến "Mang theo cả ngữ cảnh" (Add Meaningful Context) theo chuẩn Clean Code?**
- **Giải thích**: Một cái tên đôi khi đúng ngữ pháp nhưng vô nghĩa nếu đứng một mình. Ví dụ bạn có 3 biến: `firstName`, `lastName`, `state`. Hai chữ đầu quá rõ là thông tin người dùng, nhưng chữ `state` có thể hiểu là "Trạng thái đơn hàng" hoặc "Bang (địa lý)". Bạn phải thêm ngữ cảnh cho nó (Ví dụ gắn nó vào struct/class `Address`, hoặc đổi tên thành `addrState` để người đọc hiểu ngay lập tức). Tuy nhiên, cẩn thận Đừng thêm ngữ cảnh dư thừa (Don't add gratuitous context): Ví dụ dự án tên là "Gas Station Deluxe" (GSD), bạn lại đi đặt tên mọi class là `GSDAccount`, `GSDUser`. Chữ GSD hoàn toàn dư thừa và gây rác mắt khi ấn phím tắt tìm kiếm IDE.

**2. [Thực Chiến] Bạn nghĩ sao về việc chia Cấu trúc file chuẩn Java (Order / Formatting)? Lớp cha nằm trước hay lớp con nằm trước? Biến tĩnh (Static) nằm ở đâu?**
- **Giải thích**: Theo chuẩn mã sạch (Clean Code formatting), một file code giống như bài báo tường thuật. 
  - Khai báo biến (Variables) phải nằm ở TRÊN CÙNG của class. Biến `static public` đặt trước, rồi đến `static private`, rồi đến biến thể hiện (instance variables).
  - Khai báo hàm (Functions) theo nguyên tắc Cấp Bậc Trừu Tượng (Stepdown Rule): Hàm công khai (public) quan trọng nhất nằm trên cùng. Ngay dưới nó PHẢI LÀ các hàm private (chi tiết cấp thấp hơn) mà nó gọi đến. Người đọc có thể đọc từ trên xuống dưới một cách trơn tru như đang đọc sách, không phải cuộn nhảy loạn xạ lên xuống để tìm định nghĩa hàm.

---

## 7. References & Cross References
- **See Also**: [275-Code-Smells.md](275-Code-Smells.md), [276-Refactoring.md](276-Refactoring.md)
- **Books**: "Clean Code: A Handbook of Agile Software Craftsmanship" by Robert C. Martin (Uncle Bob).
