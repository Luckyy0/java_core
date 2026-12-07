```yaml
Difficulty: Hard
Prerequisites:
  - 343-JVM-Architecture
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min
Interview Frequency: Low (Chỉ phỏng vấn chuyên gia ngôn ngữ / công cụ lập trình)
Production Importance: Medium (Giúp hiểu sâu lỗi biên dịch và viết Annotation Processor)
Java Version:
  - All versions
```

# 419 - Cỗ Máy Dịch Thuật (The `javac` Compiler Pipeline) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Suốt từ đầu chương trình, chúng ta đã nói rất nhiều về JIT Compiler (Biên dịch từ Byte-code sang Mã máy). 
Nhưng để có được Byte-code, ta phải dùng lệnh `javac Hello.java`. Trình biên dịch `javac` (Front-end Compiler) là người gác cổng đầu tiên, biến những dòng code Text thô kệch thành file `.class` có cấu trúc chặt chẽ.

Không giống như compiler của C++ (Cố gắng tối ưu mã máy cực sâu), nhiệm vụ chính của `javac` không phải là tối ưu hiệu năng. Nhiệm vụ của nó là **Kiểm tra tính hợp lệ (Validation)** và **Chuyển đổi cú pháp (Desugaring)**. 

Kết thúc bài học, bạn sẽ hiểu 3 giai đoạn chính của quy trình `javac` (Parse & Enter, Annotation Processing, Analyze & Generate), mở đường cho việc phân tích cú pháp (AST) ở bài tiếp theo.

---

## 2. Bức Tranh Toàn Cảnh (The Compilation Pipeline)

Khi bạn gõ `javac MyClass.java`, chương trình `javac` (được viết hoàn toàn bằng Java) sẽ chạy qua một "Đường ống" (Pipeline) gồm các bước sau:

```mermaid
graph LR
    A[Source Code .java] --> B(Parse)
    B --> C(Enter)
    C --> D{Annotation Processing}
    D -- Tạo file mới --> B
    D --> E(Analyze)
    E --> F(Generate)
    F --> G[Byte-code .class]
```

### Bước 1: Parse (Phân tích cú pháp)
`javac` đọc file `.java` như một chuỗi Text dài vô tận.
- **Lexical Analysis (Phân tích từ vựng):** Nó cắt chuỗi Text thành các từ (Tokens). (Ví dụ: `int`, `a`, `=`, `5`, `;`).
- **Syntax Analysis (Phân tích cú pháp):** Nó xếp các từ đó thành một Cây Cú Pháp Trừu Tượng (**AST - Abstract Syntax Tree**). Nếu bạn viết `int a = ;` (thiếu số 5), nó sẽ quăng lỗi `Syntax error` ngay tại đây vì không ráp thành hình cái cây được.

### Bước 2: Enter (Nhập liệu)
Nó duyệt qua cái cây AST vừa tạo để nhặt ra TẤT CẢ các định nghĩa: Tên Class, Tên Interface, Tên Biến, Tên Hàm.
Nó nhét tất cả tên này vào một "Cuốn từ điển" khổng lồ gọi là **Symbol Table (Bảng ký hiệu)**. Lúc này, nó chưa quan tâm xem nội dung bên trong hàm viết cái gì.

### Bước 3: Annotation Processing (Xử lý Chú thích)
Nếu code bạn có gắn `@Getter`, `@Setter` (Lombok) hoặc `@Mapper` (MapStruct), `javac` sẽ tạm dừng, gọi các plugin Annotation Processor tương ứng lên chạy.
Nếu các plugin này SINH RA THÊM FILE JAVA MỚI, `javac` sẽ phải **quay lại Bước 1** để đọc các file mới sinh ra đó. Đây là một vòng lặp (Round) cho đến khi không còn file nào mới được đẻ ra nữa.

### Bước 4: Analyze (Phân tích ngữ nghĩa)
Đây là bước phức tạp nhất, nơi `javac` đóng vai "cảnh sát chính tả".
- **Attribute / Type Checking:** Kéo thông tin từ Symbol Table ra để kiểm tra kiểu dữ liệu. Bạn viết `int a = "Hello";`, bước 1 (Parse) vẫn cho qua (vì đúng ngữ pháp), nhưng bước 4 này sẽ quăng lỗi `Incompatible types` (Sai ngữ nghĩa).
- **Flow Analysis (Phân tích luồng):** Kiểm tra xem biến đã được gán giá trị trước khi dùng chưa? Các nhánh `if-else` có trả về giá trị không? Các Exception bị checked đã được bắt (`try-catch`) chưa?

### Bước 5: Generate (Sinh mã)
Sau khi đảm bảo cái cây AST hoàn hảo vô khuyết, `javac` bắt đầu "tỉa cành" (Desugaring - Bỏ đường hóa học). Nó biến các cú pháp ngắn gọn (`for-each`, `enum`, `try-with-resources`) thành các lệnh cơ bản (`for(int i=0)`, class thường, `try-catch-finally`).
Cuối cùng, nó duyệt cái cây AST đã bị biến hình đó để xuất ra từng Byte một, lưu thành file `.class`.

---

## 3. Tại Sao `javac` Không Tối Ưu Hóa?

Nếu bạn viết: `int a = 2 + 3;`
`javac` sẽ tính luôn `a = 5;` rồi ghi vào file `.class` (Đây gọi là **Constant Folding - Gấp hằng số**).

Nhưng ngoài cái đó ra, `javac` gần như **KHÔNG LÀM THÊM BẤT KỲ TỐI ƯU NÀO KHÁC** (Không Inlining, không Loop Unrolling, không Escape Analysis).
Tại sao?
1. **Dành việc cho JIT:** HotSpot JIT Compiler chạy lúc Runtime mới biết rõ phần cứng (CPU có hỗ trợ AVX không?) và cấu hình thực tế. Để JIT tối ưu sẽ có hiệu năng cao hơn ngàn lần so với `javac` tự đoán.
2. **Bảo toàn Cấu trúc:** File `.class` cần giữ nguyên logic của lập trình viên để các công cụ Debugging (Gắn breakpoint, xem biến cục bộ) hoạt động chính xác. Nếu `javac` trộn code lên để tối ưu, bạn sẽ không thể Debug được nữa.

---

## 4. Interview Questions

**1. [Ngôn Ngữ] Quá trình biên dịch của Java (`javac`) khác gì so với trình biên dịch của C/C++ (`gcc`)? Tại sao thiết kế này lại làm Java vượt trội trong kỷ nguyên Internet?**
- **Giải thích**: 
- **C/C++ (`gcc`):** Là trình biên dịch **AOT thuần túy (Ahead-Of-Time)**. Nó ôm đồm TẤT CẢ các bước: Từ Parse, Analyze, Tối ưu hóa cực sâu (O1, O2, O3), và sinh thẳng ra Mã Máy (Machine Code / `.exe`) của HĐH cụ thể (Windows/Linux). Nếu biên dịch trên Windows, đem file đó sang Mac sẽ không chạy được.
- **Java (`javac`):** Là trình biên dịch **Front-end (Chia nửa)**. Nó chỉ làm công việc kiểm tra ngữ pháp (Parse, Analyze) và sinh ra một dạng "Ngôn ngữ trung gian" (Byte-code). Phần "Tối ưu hóa sâu và sinh mã máy" bị dời lại lúc chạy (Runtime) do JIT Compiler đảm nhận.
- **Sự vượt trội:** Vào năm 1995 (kỷ nguyên Internet bùng nổ), thiết kế này giúp Java đạt được tiêu chí "Write Once, Run Anywhere". Bạn chỉ cần `javac` một lần để lấy file `.class`, rồi ném nó lên Web. Máy tính người dùng (Dù là Windows, Mac, Linux) tải file `.class` đó về, JVM nội bộ của họ sẽ tự dịch phần còn lại cho vừa khớp phần cứng.

---

## 5. References & Cross References
- **See Also**: [215-JIT-Compiler.md](../11-JVM-Internals-and-Performance/215-JIT-Compiler.md), [420-AST.md](420-AST.md), [429-Annotation-Processing.md](429-Annotation-Processing.md).
- **Concept**: Front-end compiler, javac, Pipeline, Parse, Enter, Analyze, Generate, Constant Folding.
