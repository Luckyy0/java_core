```yaml
Difficulty: Medium
Prerequisites:
  - 258-Defensive-Copying
  - 104-Exception-Handling-Best-Practices
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Đánh giá tư duy cẩn thận của Senior)
Production Importance: Extreme (Ngăn chặn lỗi tiền tỉ và rò rỉ dữ liệu)
Java Version:
  - All versions
```

# 278 - Tư Duy Phòng Thủ (Defensive Programming) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

"Anything that can go wrong will go wrong" (Định luật Murphy).
Người dùng sẽ nhập chữ cái vào ô Tuổi. API bên thứ 3 sẽ sập đúng lúc bạn gọi. File bạn cần đọc sẽ bị ai đó xóa mất.

**Defensive Programming (Lập trình phòng thủ)** là lối tư duy: "Đừng bao giờ tin tưởng bất kỳ ai, kể cả chính hệ thống của bạn". Phải luôn lường trước các tình huống tồi tệ nhất và bảo vệ hệ thống khỏi những dữ liệu độc hại hoặc sự kiện bất ngờ.

Kết thúc bài học, bạn sẽ hiểu 3 bước kiểm tra tính hợp lệ (Precondition, Postcondition, Invariant), phân biệt Fail-Fast và Fail-Safe, và cách dùng từ khóa `assert` đúng chỗ.

---

## 2. Thiết Kế Theo Hợp Đồng (Design by Contract)

Khi bạn viết một hàm, bạn đang ký một "Hợp đồng" với người gọi (Client). Để hợp đồng có hiệu lực, bạn phải ép Client tuân thủ 3 loại điều kiện sau:

### 1. Preconditions (Điều kiện tiên quyết)
Là những gì MÀ CLIENT PHẢI ĐẢM BẢO trước khi gọi hàm. Nếu Client vi phạm, đó là lỗi của Client, hàm của bạn CÓ QUYỀN NÉM LỖI và từ chối phục vụ.
- *Ví dụ:* Hàm `transferMoney(int amount)`. Precondition: `amount > 0`. Bạn phải đặt câu lệnh `if (amount <= 0) throw new IllegalArgumentException();` ở ngay dòng đầu tiên của hàm. (Đây gọi là kỹ thuật Fail-Fast).

### 2. Postconditions (Điều kiện hậu quyết)
Là những gì MÀ HÀM CỦA BẠN PHẢI ĐẢM BẢO sau khi chạy xong. Nếu hàm chạy xong mà Postcondition bị sai, đó là lỗi do bạn code ngu, không phải do Client.
- *Ví dụ:* Hàm `calculateTax(int amount)`. Chạy xong, kết quả tính thuế phải lớn hơn hoặc bằng 0.

### 3. Class Invariants (Bất biến của lớp)
Là những điều kiện LUÔN LUÔN ĐÚNG trong suốt vòng đời của Object, bất kể trước hay sau khi gọi hàm.
- *Ví dụ:* Lớp `BankAccount` có Invariant: `balance >= 0` (Số dư không bao giờ âm). Bất kỳ thao tác nạp/rút nào làm `balance < 0` đều vi phạm Invariant.

---

## 3. Triết Lý Fail-Fast (Sập Nhanh Còn Hơn Chạy Sai)

Nhiều lập trình viên sợ Ứng dụng bị Crash (sập), nên họ cố gắng "nuốt lỗi" để app tiếp tục chạy. Đó là thảm họa.

**Fail-Fast (Sập ngay lập tức)**: Ngay khi phát hiện dữ liệu có dấu hiệu bất thường (Vi phạm Precondition), hãy ném Exception và SẬP luồng đó ngay lập tức, KHÔNG ĐƯỢC CHẠY TIẾP.
- *Thối (Cố gắng chạy tiếp):* 
```java
public void processOrder(Order o) {
    if (o == null) {
        log.error("Order is null!");
        return; // NUỐT LỖI. Luồng chạy vẫn báo "Thành công" ra màn hình!
    }
    // ...
}
```
- *Sạch (Fail-Fast):* 
```java
public void processOrder(Order o) {
    Objects.requireNonNull(o, "Order must not be null"); // Ném NPE sập luôn!
    // ...
}
```
Tại sao Fail-Fast lại tốt? Vì nó ngăn chặn "Dữ liệu rác" chui sâu vào Database. Nếu bạn nuốt lỗi `Order = null`, hóa đơn in ra sẽ bị rỗng, doanh thu bị tính sai, hậu quả còn khủng khiếp hơn là báo lỗi sập luồng.

*(Lưu ý: Fail-Fast không có nghĩa là để cho toàn bộ Server sập, mà là ném Exception lên cho Filter/Controller bắt lại và trả về mã lỗi HTTP 400 hoặc 500 cho Client ngay tức khắc).*

---

## 4. Assertion vs Exception

Java cung cấp từ khóa `assert` để kiểm tra điều kiện.
```java
public void calculate(int x) {
    assert x > 0 : "X phải dương"; // Nếu X <= 0, ném AssertionError
}
```
Tuy nhiên, `assert` BỊ TẮT MẶC ĐỊNH trên môi trường Production (Bạn phải truyền cờ `-ea` vào JVM để bật nó lên). Vì vậy, JVM coi `assert` giống như một câu Comment.

**Quy tắc:**
- **Tuyệt đối KHÔNG DÙNG `assert` để kiểm tra đầu vào (Preconditions) của các hàm Public.** Người dùng nhập x=0 vào, nhưng trên Production `assert` bị tắt, hệ thống sẽ bỏ qua câu lệnh đó và chạy tiếp -> Sai logic! (Hãy dùng `if... throw new IllegalArgumentException()`).
- **Chỉ dùng `assert` để kiểm tra Code của chính bạn (Internal Invariants / Postconditions).** Ví dụ: kiểm tra xem thuật toán sắp xếp private của bạn có thực sự chạy đúng không.

---

## 5. Interview Questions

**1. [Kiến Trúc] Phân biệt Fail-Fast và Fail-Safe? Lấy ví dụ minh họa trong Java Collections.**
- **Giải thích**: 
  - **Fail-Fast**: Cố gắng tìm ra lỗi càng sớm càng tốt và ném Exception ngay lập tức để ngăn chặn sự lây lan của lỗi.
    *Ví dụ:* `ArrayList` trong Java là Fail-Fast. Nếu một Thread đang dùng vòng lặp (Iterator) duyệt qua List, mà một Thread khác chen ngang thêm/xóa phần tử vào List đó, Iterator sẽ ném ngay `ConcurrentModificationException` và dừng vòng lặp lại, không cho phép bạn thao tác trên một dữ liệu đang mất đồng bộ.
  - **Fail-Safe (Sống sót qua lỗi):** Cố gắng che giấu lỗi, hoặc làm việc trên một bản sao để tránh xung đột, đảm bảo tiến trình không bị gián đoạn.
    *Ví dụ:* `CopyOnWriteArrayList` hoặc `ConcurrentHashMap` sử dụng Fail-Safe Iterator. Khi có Thread khác thêm/xóa phần tử, Iterator vẫn lặng lẽ duyệt qua bản sao cũ của List mà không ném ra bất kỳ Exception nào. Đổi lại, dữ liệu bạn đọc được có thể là "dữ liệu cũ" (Stale data).

**2. [Thực chiến] Bạn có một hàm `updatePassword(String newPassword)`. Theo tư duy Defensive Programming, bạn sẽ thiết lập những lá chắn bảo vệ (Defenses) nào trước khi thực sự ghi mật khẩu xuống Database?**
- **Giải thích**: Lập trình viên phòng thủ sẽ không bao giờ tin tưởng tham số truyền vào, dù nó đến từ UI của chính hệ thống:
  (1) **Null/Empty Check:** Quăng lỗi nếu `newPassword` là null hoặc chuỗi rỗng.
  (2) **Length Check:** Ngăn chặn lỗi tràn bộ đệm (Buffer Overflow) hoặc DoS bằng cách check độ dài tối đa (vd: không quá 100 kí tự).
  (3) **Complexity Validation:** Kiểm tra Regex (Chứa chữ, số, kí tự đặc biệt).
  (4) **Bảo mật (No Plaintext):** Hàm không được phép lưu chuỗi `newPassword` trực tiếp xuống DB. Bắt buộc phải băm (Hash) nó bằng BCrypt/Argon2.
  (5) **Ghi Log an toàn:** Khi báo lỗi, tuyệt đối không được in `newPassword` ra file Log (Tránh lộ mật khẩu của user vào tay dev đọc log).

---

## 6. References & Cross References
- **See Also**: [258-Defensive-Copying.md](258-Defensive-Copying.md), [104-Exception-Handling-Best-Practices.md](104-Exception-Handling-Best-Practices.md)
- **Concept**: Design by Contract (Bertrand Meyer).
