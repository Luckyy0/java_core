```yaml
Difficulty: Medium
Prerequisites:
  - 275-Code-Smells
  - 082-JUnit-Basics (Cần biết viết Test)
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: High (Giúp làm bài thực hành Clean Code tốt hơn)
Production Importance: Extreme (Cách duy nhất để duy trì dự án sống sót qua nhiều năm)
Java Version:
  - All versions
```

# 276 - Nghệ Thuật Dọn Dẹp (Refactoring) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi đánh hơi thấy "Code Smell" (Bài 275), bạn phải làm gì tiếp theo? Đó là **Refactoring (Tái cấu trúc)**.

**Định nghĩa chuẩn:** Refactoring là quá trình thay đổi cấu trúc BÊN TRONG của mã nguồn để làm nó dễ đọc, dễ bảo trì hơn, **MÀ KHÔNG LÀM THAY ĐỔI HÀNH VI (Behavior)** quan sát được từ BÊN NGOÀI.

Khách hàng không bao giờ trả tiền cho việc bạn ngồi Refactor code, vì ứng dụng trước và sau khi refactor trông y hệt nhau. Nhưng nếu bạn không Refactor, ứng dụng sẽ dần trở thành đống rác và bạn không thể phát triển tính năng mới được nữa.

Kết thúc bài học, bạn sẽ hiểu 2 quy tắc sinh tồn khi Refactor (Không thay đổi tính năng + Phải có Test), và nắm được các kỹ thuật dọn rác cơ bản nhất bằng tính năng của IDE (IntelliJ/Eclipse).

---

## 2. Refactoring vs Rewriting (Tái cấu trúc vs Đập đi xây lại)

Rất nhiều người nhầm lẫn hai khái niệm này.

- **Rewriting (Đập đi xây lại):** Xóa toàn bộ file code cũ, viết lại từ đầu bằng công nghệ mới hoặc framework mới. Thường mất hàng tháng trời, làm ngưng trệ việc ra mắt tính năng mới. Nguy cơ tạo ra Bug mới rất cao.
- **Refactoring (Tái cấu trúc):** Chỉ sửa các đoạn mã nhỏ (Đổi tên biến, Tách hàm dài thành 2 hàm ngắn). Mỗi thay đổi kéo dài vài phút. Code luôn trong trạng thái có thể chạy được (Deployable) và vượt qua bài test.

**Quy tắc "Hai Chiếc Mũ" (Two Hats):**
Martin Fowler khuyên rằng, tại một thời điểm, bạn chỉ được đội 1 trong 2 chiếc mũ:
1. Mũ "Thêm tính năng": Chỉ viết tính năng mới, viết Test, đảm bảo nó chạy đúng. Tuyệt đối không dọn code cũ.
2. Mũ "Refactor": Chỉnh sửa code cho đẹp. Tuyệt đối không thêm bất kì tính năng nghiệp vụ nào mới.
Việc lẫn lộn 2 chiếc mũ (Vừa sửa code cũ cho đẹp, vừa chèn thêm tính năng mới) là nguyên nhân gây ra 90% lỗi hồi quy (Regression Bugs).

---

## 3. Điều Kiện Tiên Quyết: Unit Tests

Làm sao bạn chứng minh được việc "Tách hàm dài thành 2 hàm ngắn" KHÔNG LÀM THAY ĐỔI hành vi bên ngoài của hệ thống? Bằng niềm tin à?

Không! Bằng **Automated Tests (Kiểm thử tự động)**. 
Nếu bạn thấy một đoạn code bốc mùi thối nhưng dự án KHÔNG CÓ Unit Test cho đoạn đó, LỜI KHUYÊN DÀNH CHO BẠN LÀ: **ĐỪNG ĐỤNG VÀO NÓ!** Động vào là sập server đấy!
Hoặc là bạn phải tự tay viết Test cho đoạn code cũ đó, đảm bảo Test chạy xanh (Passed) 100%, sau đó bạn mới được quyền bôi đen đoạn code đó và Refactor.

---

## 4. Các Kỹ Thuật Refactor Cơ Bản Lập Trình Viên Cần Phải Biết

Bạn KHÔNG NÊN làm việc này bằng tay. Hãy dùng phím tắt của IDE (IntelliJ IDEA).

### 1. Rename (Đổi tên)
- Căn bệnh: `int d; // Thời gian trễ theo ngày`
- Thuốc chữa: Quét khối chữ `d`, ấn `Shift + F6` (IntelliJ), đổi thành `delayInDays`. IDE sẽ tự động đổi toàn bộ những chỗ xài biến `d` đó trong cả dự án một cách an toàn. (Đừng dùng Find & Replace của Notepad!).

### 2. Extract Method (Tách hàm)
- Căn bệnh: Một hàm `printInvoice()` dài 100 dòng, trong đó có 20 dòng chỉ để tính Thuế.
- Thuốc chữa: Bôi đen 20 dòng tính Thuế. Ấn `Ctrl + Alt + M`. Nhập tên hàm mới `calculateTax()`. IDE sẽ tự động vứt 20 dòng đó ra hàm riêng, tính toán các tham số đầu vào/ra cần thiết và để lại 1 dòng gọi hàm `calculateTax()` ở vị trí cũ.

### 3. Inline Method (Gộp hàm)
- Ngược lại với Tách hàm. 
- Căn bệnh: `boolean isAdult(int a) { return a >= 18; }` và được gọi ở chỗ khác `if (isAdult(user.age))`. Hàm này quá đơn giản, tách ra làm code khó đọc.
- Thuốc chữa: Bôi đen chữ `isAdult`, ấn `Ctrl + Alt + N`. IDE sẽ vứt cái hàm đó đi và tự thay vào bằng `if (user.age >= 18)`.

### 4. Extract Variable (Tách biến tạm)
- Căn bệnh: Biểu thức quá dài: `if (platform.toUpperCase().indexOf("MAC") > -1 && browser.toUpperCase().indexOf("IE") > -1) { ... }`
- Thuốc chữa: Tách nó ra thành biến có ý nghĩa. Ấn `Ctrl + Alt + V`.
```java
boolean isMacOs = platform.toUpperCase().indexOf("MAC") > -1;
boolean isIEBrowser = browser.toUpperCase().indexOf("IE") > -1;
if (isMacOs && isIEBrowser) { ... }
```

### 5. Introduce Parameter Object (Gom nhóm tham số)
- Căn bệnh: Code Smell "Long Parameter List" (Bài 275). `void bookFlight(String name, Date start, Date end)`
- Thuốc chữa: Biến `start` và `end` thành class `DateRange`. `void bookFlight(String name, DateRange range)`.

---

## 5. Quy Tắc Trại Đạo (The Boy Scout Rule)

Khi nào nên Refactor? Có nên xin sếp nghỉ 1 tuần chỉ để Refactor dự án không? (Không sếp nào cho đâu).

Hãy áp dụng The Boy Scout Rule: **"Hãy để lại khu cắm trại sạch sẽ hơn lúc bạn mới đến"**.
Bất cứ khi nào bạn mở một file lên để fix bug hay thêm tính năng, nếu thấy một biến sai tên, một hàm quá dài, hãy mất thêm 5 phút Refactor đoạn nhỏ đó (nhớ đội "Mũ Refactor"). Dần dần, cả dự án sẽ sạch lên mỗi ngày mà không tốn chi phí cố định.

---

## 6. Interview Questions

**1. [Thực chiến] Bạn được giao bảo trì một hệ thống (Legacy System) tuổi đời 10 năm, code dài hàng ngàn dòng, không hề có một dòng Unit Test nào. Đồng nghiệp khuyên bạn nên đập đi xây lại (Rewrite) từ đầu. Đứng ở góc độ một kĩ sư phần mềm (Software Engineer), bạn chọn Refactoring hay Rewriting? Tại sao?**
- **Giải thích**: Không bao giờ được Đập đi xây lại (Rewrite) trừ khi kiến trúc cũ cản trở hoàn toàn sự tồn vong của doanh nghiệp. Rewriting đối với Legacy code là một thảm họa vì những lý do sau:
  (1) Hệ thống 10 năm chứa hàng ngàn cái Bug đã được "fix chắp vá" theo năm tháng mà không có tài liệu ghi chép. Việc viết lại từ đầu bằng Framework mới sẽ khiến tất cả các Bug đó hồi sinh trở lại, và hệ thống sẽ sụp đổ.
  (2) Khách hàng không trả tiền để chờ 1 năm không có tính năng mới.
  - Phải chọn **Refactoring** một cách thông minh, kết hợp với Strangler Fig Pattern (Cắt xén từ từ):
  - Bước 1: Viết Integration Test bao bọc quanh hệ thống cũ để "khoanh vùng an toàn" hành vi hệ thống.
  - Bước 2: Viết tính năng mới bằng kiến trúc mới ở một Module riêng biệt.
  - Bước 3: Dần dần cấu trúc lại (Refactor) các phần nhỏ râu ria của hệ thống cũ và chuyển nó sang Module mới. (Dọn dẹp dần từng bãi rác nhỏ).

**2. [IDE Tool] Tại sao chúng ta tuyệt đối không nên dùng tính năng "Find and Replace" (Tìm và Thay thế bằng chữ) của Text Editor để đổi tên một biến hoặc một Class trong dự án Java?**
- **Giải thích**: "Find and Replace" chỉ dựa trên Text Match (Khớp văn bản thuần túy). Giả sử bạn muốn đổi tên biến `user` thành `customer`. Nếu dùng Text Editor, nó sẽ vô tình đổi luôn cả chuỗi log `log.info("user logged in")` thành `log.info("customer logged in")` (Làm hỏng log), hoặc thay đổi các Class/Method khác có chứa chữ "user" mà không liên quan đến biến đó. Trình biên dịch Java IDE sử dụng tính năng **Refactor -> Rename** dựa trên Cây Cú Pháp Trừu Tượng (AST - Abstract Syntax Tree). Nó HIỂU được ngữ nghĩa của mã nguồn, biết được con trỏ nào thực sự trỏ tới biến đó, và chỉ thay thế những vị trí trỏ tham chiếu đúng, hoàn toàn an toàn và không làm hỏng chuỗi Text hay Comment.

---

## 7. References & Cross References
- **See Also**: [275-Code-Smells.md](275-Code-Smells.md), [277-Clean-Code.md](277-Clean-Code.md)
- **Books**: "Refactoring: Improving the Design of Existing Code" by Martin Fowler.
