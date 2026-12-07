```yaml
Difficulty: Medium
Prerequisites:
  - 141-Generics
  - 419-javac-Compiler
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min
Interview Frequency: High (Bản chất hoạt động của Generics)
Production Importance: High (Tránh các lỗi ClassCastException ngớ ngẩn do mất thông tin kiểu)
Java Version:
  - Java 5+
```

# 423 - Cục Tẩy Khổng Lồ (Type Erasure Internals) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Generics (Các kiểu dữ liệu có tham số như `List<String>`) được giới thiệu trong Java 5 để giúp lập trình viên tránh phải Ép kiểu (Casting) bằng tay và bắt lỗi sai kiểu ngay lúc biên dịch.

NHƯNG, có một bí mật khủng khiếp: **Máy ảo JVM KHÔNG HỀ BIẾT `List<String>` là cái gì!** Trong mắt JVM, chỉ có một thứ tồn tại, đó là `List` (Nguyên thủy - Raw Type).

Quá trình "xóa sổ" thông tin `<String>` khỏi file `.class` được gọi là **Type Erasure (Xóa kiểu)**, do compiler `javac` thực hiện.

Kết thúc bài học, bạn sẽ hiểu tại sao Java lại chọn thiết kế kỳ quặc này, compiler dùng "Thủ thuật vứt bỏ" như thế nào, và hậu quả của nó là hiện tượng Heap Pollution (Ô nhiễm bộ nhớ).

---

## 2. Bức Tranh Trước Và Sau Lớp Màn

Hãy xem `javac` (Bước 5 Generate) đã biến hóa code Generics của bạn thành cái gì.

**Code bạn viết (Tự động ép kiểu, kiểm tra chặt chẽ):**
```java
List<String> names = new ArrayList<String>();
names.add("Lucky");
// names.add(123); -> LỖI BIÊN DỊCH ngay! (Compiler bắt lỗi)
String first = names.get(0);
```

**Mã Byte-code mà `javac` sinh ra (Hoàn toàn biến mất `<String>`):**
```java
// KHÔNG CÒN <String> nữa. Chỉ còn ArrayList nguyên thủy chứa toàn Object.
List names = new ArrayList();
names.add("Lucky");

// javac ÂM THẦM chèn thêm lệnh ÉP KIỂU (String) vào chỗ hàm get()
String first = (String) names.get(0);
```

**Thủ thuật của `javac` là:**
1. Ở Bước 4 (Analyze), nó đọc cấu trúc AST và Symbol Table. Nó biết chính xác mảng này chỉ được phép chứa `String`. Ai nhét số `123` vào, nó văng lỗi biên dịch ngay.
2. Sang Bước 5 (Generate), sau khi đã CHẮC CHẮN 100% người lập trình không làm bậy, nó cầm **Cục tẩy** xóa sạch mọi chữ `<String>` trên bản vẽ. Nó thay `T` bằng `Object`.
3. Để đảm bảo code chạy không bị lỗi `Type mismatch` (Vì hàm `get()` bây giờ trả về `Object`), compiler TỰ ĐỘNG chèn cú pháp ép kiểu `(String)` vào mọi nơi lấy dữ liệu ra.

---

## 3. Tại Sao Lại Phải Xóa Đi? (Backward Compatibility)

Ngôn ngữ **C# (C Sharp)** của Microsoft cũng có Generics (`List<string>`). Nhưng C# thông minh hơn nhiều. Máy ảo .NET LƯU GIỮ thông tin `string` đó xuống tận mã máy (Reified Generics). Một `List<string>` chiếm cấu trúc bộ nhớ khác hẳn `List<int>`.

**Tại sao Java (Sun Microsystems hồi đó) lại hèn nhát chọn Type Erasure?**
Lý do duy nhất: **TƯƠNG THÍCH NGƯỢC (Backward Compatibility).**

Java 5 ra mắt năm 2004. Lúc đó, hàng triệu ngân hàng, hệ thống doanh nghiệp đang chạy code cũ bằng Java 1.4 (Sử dụng Raw Type `List list = new ArrayList()`).
Nếu Oracle tạo ra một class `List_String` hoàn toàn mới ở tầng máy ảo, những thư viện cũ (Ví dụ Hibernate 1.0) nhận vào tham số là `List` thường sẽ KHÔNG THỂ gọi và trao đổi dữ liệu với `List_String` mới được (Bị nứt gãy hệ sinh thái).

Bằng cách dùng cục tẩy xóa sạch `<String>`, file `.class` biên dịch từ Java 5 trông Y HỆT như file `.class` từ Java 1.4. Code cũ gọi code mới, code mới truyền dữ liệu cho code cũ trơn tru mượt mà. Đổi lại, ta phải ôm một đống rắc rối (Limitations).

---

## 4. Những Rắc Rối (Limitations) Của Type Erasure

Do lúc Runtime (Lúc chạy), thông tin kiểu bị mất hết, bạn sẽ bị cấm làm những trò sau:

**1. Không thể `instanceof` với tham số Generics**
```java
// LỖI: Lúc chạy làm gì có <String> mà kiểm tra! Trong RAM nó chỉ là một cái ArrayList thô.
if (obj instanceof ArrayList<String>) { ... } 

// Cách đúng (Kiểm tra kiểu thô)
if (obj instanceof ArrayList<?>) { ... }
```

**2. Không thể `new` một mảng của Generics**
```java
// LỖI: Mảng của Java là cấu trúc Reified (Giữ chặt kiểu lúc Runtime để kiểm tra).
// Nếu tạo mảng T, nó bị tẩy thành mảng Object[]. Nếu ai nhét Integer vào thì mảng không bắt được lỗi ArrayStoreException lúc Runtime!
T[] arr = new T[10]; 

// Cách đúng (Hack bằng Reflection, truyền class type vào)
T[] arr = (T[]) Array.newInstance(type, 10);
```

**3. Khủng hoảng Hàm Nạp chồng (Method Overloading)**
```java
// LỖI BIÊN DỊCH: "Both methods have same erasure"
public void print(List<String> list) {}
public void print(List<Integer> list) {}
```
Bởi vì sau khi "tẩy", cả 2 hàm đều biến thành `public void print(List list) {}`. Cú pháp Java không cho phép 2 hàm có tham số trùng y hệt nhau.

---

## 5. Heap Pollution (Ô Nhiễm Vùng Nhớ)

Đây là hiệu ứng phụ nguy hiểm nhất khi trộn lẫn Code CŨ (Raw Type) và Code MỚI (Generics).

```java
// Lập trình viên lười biếng xài Raw Type (Bị compiler warning nhưng vẫn cố tình bỏ qua)
List rawList = new ArrayList<String>(); 

// Lập trình viên tồi nhét Số nguyên vào Danh sách CHUỖI! 
// Compiler CŨ (Chạy trên Raw Type) KHÔNG BÁO LỖI. Lệnh này THÀNH CÔNG!
rawList.add(123); 

// Ai đó lấy Danh sách này gán lại cho Generics Type (Bị compiler warning)
List<String> stringList = rawList; 

// CHẾT TẠI ĐÂY LÚC RUNTIME!
// Compiler đã âm thầm chèn lệnh (String) vào. 
// Lệnh trở thành: String s = (String) 123; -> ClassCastException!
String s = stringList.get(0); 
```

Hiện tượng nhét dữ liệu sai kiểu vào trong một cấu trúc dữ liệu bị ép mất kiểu gọi là **Heap Pollution (Ô nhiễm bộ nhớ Heap)**. Quả bom nổ chậm này sẽ không phát nổ ngay lúc nhét dữ liệu vào, mà nó nổ lúc ai đó gọi hàm `.get()` lấy dữ liệu ra ở một nơi xa tít tắp, làm việc debug cực kỳ đau khổ.

*(Mẹo: Hãy để ý các cảnh báo màu vàng Warning của IntelliJ. Đừng bao giờ làm ngơ các cảnh báo `Unchecked cast` hoặc `Raw use of parameterized class`).*

---

## 6. Interview Questions

**1. [Ngôn Ngữ] Nếu thông tin kiểu Generics bị XÓA HOÀN TOÀN lúc biên dịch, tại sao các thư viện như Jackson hay Gson lại CÓ THỂ dùng Reflection (như `TypeToken`) để ép kiểu dữ liệu JSON lấy từ mạng vào đúng `List<User>` được? Từ đâu chúng có được chữ `User`?**
- **Giải thích**: 
Mệnh đề "Thông tin Generics bị xóa HOÀN TOÀN" là chưa chính xác 100%. 
`javac` xóa thông tin kiểu ở phần **Thân hàm (Lệnh thực thi)**, nhưng nó **VẪN GIỮ LẠI** thông tin cấu trúc (Signatures) trong phần Metadata của file `.class`.
Nghĩa là, nếu `List<String>` được định nghĩa làm **Biến của Class (Field)**, hoặc làm **Tham số của Hàm / Kiểu trả về (Method Signature)**, hoặc **Kế thừa Class**, chữ `<String>` vẫn được khắc vĩnh viễn vào file byte-code (Bên trong thuộc tính `Signature Attribute`).
Chỉ có các biến tạo Cục bộ (Local Variable) nằm TRONG vòng lặp hoặc hàm là bị xóa vĩnh viễn.
Các thư viện Jackson/Gson sử dụng class nặc danh (Anonymous Class) kế thừa từ `TypeToken<List<User>> {}`. Nhờ việc KẾ THỪA này, chữ `List<User>` biến thành cấu trúc Class (Metadata), nên Jackson có thể dùng Reflection `getGenericSuperclass()` để lôi chữ `User` ra lúc Runtime. Đây là một mẹo Hack kinh điển của Java (Super Type Token).

---

## 7. References & Cross References
- **See Also**: [141-Generics.md](../06-Generics/92-Generics.md), [146-Reflection.md](../09-Reflection-and-Dynamic/146-Reflection.md).
- **Concept**: Type Erasure, Reified Types, Raw Types, Heap Pollution, Super Type Token.
