```yaml
Difficulty: Hard
Prerequisites:
  - 255-SOLID
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Low (Chủ yếu hỏi trong các dự án viết Compiler, IDE)
Production Importance: Medium (Rất hẹp, nhưng vô đối trong lĩnh vực của nó)
Java Version:
  - All versions
```

# 274 - Khách Viếng Thăm (Visitor Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn có một cấu trúc dữ liệu cực kì phức tạp (Ví dụ: Cây thư mục máy tính chứa File, ImageFile, VideoFile, Directory). 
Bạn muốn tính tổng dung lượng của cây. Nếu bạn sửa từng Class `File`, `ImageFile` để thêm hàm `tinhDungLuong()`, bạn sẽ vi phạm OCP (Open/Closed Principle) vì bạn liên tục phải mở mã nguồn cũ ra để sửa mỗi khi có yêu cầu mới (như `tinhTongThoiGianVideo()`, `timFileAn()`).

**Visitor Pattern (Mẫu Người Viếng Thăm)** thuộc nhóm Behavioral (Hành vi), cho phép bạn TÁCH RỜI thuật toán (hành vi) ra khỏi cấu trúc dữ liệu. Khi có thuật toán mới (Ví dụ: Tính dung lượng), bạn gói nó vào một class "Khách" (Visitor). Khách sẽ đi "viếng thăm" từng đối tượng trong hệ thống để thực hiện thuật toán.

Kết thúc bài học, bạn sẽ hiểu cơ chế **Double Dispatch (Điều phối kép)** - viên ngọc quý giá nhất của Visitor Pattern giúp khắc phục điểm yếu đa hình của ngôn ngữ Java.

---

## 2. Bài Toán Khó Của Java (Single Dispatch)

Tại sao ta không thể vứt mọi thứ vào 1 hàm Overload (Nạp chồng)?
```java
public class SizeCalculator {
    public void calculate(ImageFile f) { System.out.println("Tính size của Ảnh"); }
    public void calculate(VideoFile f) { System.out.println("Tính size của Video"); }
}

// Chạy thử:
Node f = new ImageFile(); // Kiểu khai báo là Node, kiểu thực tế (Runtime) là ImageFile
SizeCalculator calc = new SizeCalculator();
calc.calculate(f); // LỖI COMPILE! Không tìm thấy hàm calculate(Node)!
```
Java sử dụng **Single Dispatch**. Khi bạn gọi một hàm Overloaded, Java sẽ chọn hàm dựa trên kiểu khai báo lúc **Compile-time (Lúc biên dịch - tức là kiểu Node)**, chứ không thèm quan tâm lúc Runtime nó là `ImageFile`. Vì `SizeCalculator` không có hàm `calculate(Node)`, Java sẽ báo lỗi ngay lập tức.
Để giải quyết sự ngu ngốc này, ta phải dùng **Double Dispatch**.

---

## 3. Triển Khai Visitor Pattern (Double Dispatch)

Cơ chế Double Dispatch hoạt động theo quy tắc: **Thay vì Khách ép Chủ nhà mở cửa, hãy để Chủ nhà MỜI Khách vào.**

**Bước 1: Interface Người Viếng Thăm (Visitor)**
Có một hàm `visit` cho TỪNG LOẠI Chủ nhà.
```java
public interface Visitor {
    void visit(ImageFile imageFile);
    void visit(VideoFile videoFile);
}
```

**Bước 2: Các Thuật Toán Khách (Concrete Visitors)**
Bạn muốn chức năng gì, bạn tạo một Khách mang chức năng đó.
```java
public class SizeCalculatorVisitor implements Visitor {
    @Override
    public void visit(ImageFile img) { System.out.println("Cộng size của 1 bức ảnh"); }
    
    @Override
    public void visit(VideoFile vid) { System.out.println("Cộng size của 1 đoạn video"); }
}

public class ExtensionPrintVisitor implements Visitor {
    @Override
    public void visit(ImageFile img) { System.out.println("Đuôi ảnh là .png"); }
    
    @Override
    public void visit(VideoFile vid) { System.out.println("Đuôi video là .mp4"); }
}
```

**Bước 3: Chủ Nhà Biết Chào Đón Khách (Element)**
Mọi phần tử trong hệ thống Cấu trúc dữ liệu đều phải có 1 hàm `accept` (Chào đón).
```java
public interface Node {
    void accept(Visitor visitor); // Mở cửa mời khách vào
}

public class ImageFile implements Node {
    @Override
    public void accept(Visitor visitor) {
        // MA THUẬT NẰM Ở ĐÂY: Từ khóa 'this' lúc này chính xác là kiểu ImageFile
        visitor.visit(this); 
    }
}

public class VideoFile implements Node {
    @Override
    public void accept(Visitor visitor) {
        // Từ khóa 'this' ở class này mang kiểu VideoFile
        visitor.visit(this); 
    }
}
```

**Hoạt động (Double Dispatch):**
```java
Node node = new ImageFile(); // Trình biên dịch chỉ biết nó là Node
Visitor calc = new SizeCalculatorVisitor();

// 1st Dispatch: Gọi đa hình (Polymorphism) trên Node. 
// Lúc Runtime, Java sẽ nhảy đúng vào hàm accept() của lớp con ImageFile.
node.accept(calc); 
// Bên trong accept(), ImageFile gọi: calc.visit(this);
// 2nd Dispatch: Trình biên dịch thấy 'this' là ImageFile, nên nó gọi trúng phóc 
// hàm visit(ImageFile) của SizeCalculatorVisitor!
```
Bây giờ, nếu bạn muốn viết tính năng "Gom nhóm file", bạn CHỈ CẦN tạo 1 class `GroupVisitor`. Bạn không cần đụng 1 ngón tay nào vào code của `ImageFile` hay `VideoFile` nữa! Tuân thủ 100% OCP.

---

## 4. Điểm Yếu Trí Mạng

Mọi Design Pattern đều có cái giá của nó. Visitor Pattern chỉ thực sự phát huy sức mạnh nếu **Cấu trúc dữ liệu (Tập hợp các lớp Node) LÀ ỔN ĐỊNH và hiếm khi thay đổi**.

Nếu bạn thường xuyên phải thêm các thuật toán (Chức năng mới), Visitor là vô địch (Tạo file Visitor mới).
Nhưng nếu bạn thêm một `class PdfFile implements Node`, bạn sẽ VỠ MẶT. Bạn bắt buộc phải mở Interface `Visitor` ra và thêm `void visit(PdfFile pdf)`. Điều này sẽ làm Gãy toàn bộ các file Khách hiện tại (`SizeCalculatorVisitor`, `ExtensionPrintVisitor`) vì chúng bị buộc phải Override cái hàm vừa mới thêm vào.

Vì vậy, Visitor Pattern thường chỉ áp dụng trong việc phát triển **Trình Biên Dịch (Compiler)** hoặc **Phân tích cú pháp (AST - Abstract Syntax Tree)** nơi mà các Thành phần (Từ khóa for, while, if, biến) là ổn định hàng chục năm không đổi, nhưng các phép kiểm tra cú pháp (Visitor) thì bổ sung liên tục.

---

## 5. Interview Questions

**1. [Kiến Trúc] Trong Java, cơ chế Overload (Nạp chồng) là tĩnh (Static Binding/Compile-time) hay động (Dynamic Binding/Run-time)? Cơ chế Override (Ghi đè) là tĩnh hay động? Điều này ảnh hưởng gì đến sự ra đời của Visitor Pattern?**
- **Giải thích**: 
  - Overload (Nạp chồng hàm): Là **Tĩnh (Compile-time)**. Java chọn hàm Overload dựa trên kiểu khai báo của biến (Reference type), không phải kiểu thực tế của đối tượng.
  - Override (Ghi đè hàm): Là **Động (Run-time)**. Java chọn hàm dựa trên kiểu thực tế của đối tượng trong bộ nhớ (Object type).
Vì sự ngớ ngẩn của Overload (như trình bày ở Mục 2), khi bạn truyền một mảng đa hình `Node[]` vào một vòng lặp, Java không thể dùng Overload để gọi đúng hàm `calculate(Image)` hay `calculate(Video)`. Visitor Pattern khắc phục bằng cách sử dụng **Double Dispatch**: Kết hợp cả Override (qua hàm `accept`) và Overload (qua hàm `visit(this)`) để lừa Trình biên dịch chạy đúng hàm trong lúc Runtime.

**2. [Thiết Kế] Tại sao trong Visitor Pattern, hàm `accept(Visitor v)` bắt buộc phải được cài đặt (Override) lại ở TỪNG LỚP CON (Concrete Element), dù mã nguồn bên trong hoàn toàn giống hệt nhau là `v.visit(this)`? Không thể nhét nó chung vào Lớp cha được sao?**
- **Giải thích**: KHÔNG THỂ vứt chung vào Lớp cha (Base Class). Nếu bạn vứt `v.visit(this)` vào Lớp cha (ví dụ lớp `Node`), lúc trình biên dịch biên dịch hàm đó, kiểu của từ khóa `this` sẽ bị hiểu cứng (Static Binding) là kiểu `Node`. Kết quả là nó sẽ chỉ gọi cái hàm `visit(Node node)` của Visitor (Gây lỗi Compile hoặc lỗi Logic). 
Khi bạn copy-paste hàm đó xuống lớp `ImageFile`, từ khóa `this` mang kiểu `ImageFile`. Lúc này trình biên dịch mới map nó đúng vào hàm `visit(ImageFile)` của Visitor. Đây là nguyên tắc cốt lõi của Double Dispatch.

---

## 6. References & Cross References
- **See Also**: [255-SOLID.md](255-SOLID.md) (OCP), [264-Strategy-Pattern.md](264-Strategy-Pattern.md)
- **Concept**: Double Dispatch, AST (Abstract Syntax Tree).
