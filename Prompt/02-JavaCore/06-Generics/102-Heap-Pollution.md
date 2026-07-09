```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 96-Type-Erasure
Estimated Reading Time: 40 min
Estimated Practice Time: 20 min
Interview Frequency: Medium
Production Importance: High (Giúp hiểu và dọn dẹp các Warning "Unchecked" khó chịu)
Java Version:
  - Java 5
  - Java 7 (@SafeVarargs)
```

# 102 - Ô Nhiễm Bộ Nhớ Heap (Heap Pollution) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Generics hứa hẹn mang lại sự an toàn kiểu dữ liệu 100%. Tuy nhiên, vì thiết kế thỏa hiệp Type Erasure (Xóa Kiểu) để nhượng bộ các mã nguồn cổ đại, Java đã để ngỏ một lỗ hổng đáng sợ: **Ô Nhiễm Vùng Nhớ (Heap Pollution)**.
Căn bệnh này xảy ra khi một biến Generics (như `List<String>`) lại trỏ tới một vùng nhớ chứa những vật thể hoàn toàn sai lệch (như Số `Integer`). Và điều tồi tệ nhất là nó không hề nổ tung lúc bạn nhét dữ liệu vào, nó nằm im lìm chực chờ phát nổ lúc bạn đọc dữ liệu ra!
Kết thúc bài này, bạn sẽ học được cách trở thành một "Tội phạm" cố tình đầu độc Heap, từ đó hiểu rõ tại sao Compiler lại liên tục ném các cảnh báo (Warnings) màu vàng vào mặt bạn, và cách sử dụng lá chắn `@SafeVarargs` thần thánh.

## 2. Anatomy of Heap Pollution (Định Nghĩa Bệnh Căn)

Theo đặc tả của ngôn ngữ Java (JLS), **Heap Pollution** xảy ra khi một biến mang kiểu Generics Cụ thể (Parameterized Type) trỏ đến một Đối tượng không thuộc kiểu đó.

Nói một cách dân dã: Bạn có một cái Hộp được dán nhãn `<String>`. Bằng một thế lực hắc ám nào đó, bạn nhét được một quả táo `<Apple>` vào trong hộp. Cái hộp bị ô nhiễm!

## 3. Core Concept (Làm Thế Nào Để Đầu Độc Heap?)

Vì Compiler kiểm tra rất gắt gao, bạn không thể code `listString.add(10)`. Để đầu độc, bạn phải lợi dụng Lỗ hổng Tương Thích Ngược của Java: **Kiểu Thô (Raw Types)**.

```java
// 1. Tạo một cái hộp dán nhãn String
List<String> stringList = new ArrayList<>();

// 2. TỘI PHẠM XUẤT HIỆN: Biến Raw Type (Java 1.4)
// Gán hộp String vào biến Raw (Không có Generics). Compiler chỉ văng Cảnh Báo (Warning), không báo lỗi (Error)!
List rawList = stringList; 

// 3. ĐẦU ĐỘC: Dùng biến Raw nhét Số vào túi.
// Compiler báo warning: "Unchecked call to add". Nhưng VẪN CHO CHẠY!
rawList.add(99); 

// 4. KIỂM TRA HEAP:
System.out.println(stringList); // In ra: [99]. Hộp String đang chứa Số!
```

Vùng nhớ Heap đã chính thức bị Ô nhiễm. Một danh sách `String` giờ đây chứa một phần tử `Integer`. 

## 4. Execution Flow (Quả Bom Hẹn Giờ)

Điều thâm hiểm của Heap Pollution là nó **Không nổ ngay lúc Ghi**.
Tại sao? Vì sau Type Erasure, `ArrayList` biến thành `ArrayList<Object>`. Việc bạn gọi `rawList.add(99)` thực chất là `add((Object) 99)`. Máy ảo JVM thấy hợp lệ 100%.

Quả bom chỉ nổ khi bạn **ĐỌC DỮ LIỆU TỪ BIẾN GENERICS ĐÓ**.

```java
// Đọc dữ liệu ra từ hộp bị ô nhiễm
String s = stringList.get(0); // 💥 CRASH: ClassCastException
```
Tại sao lúc này mới nổ?
Vì Compiler lén chèn ép kiểu: `String s = (String) stringList.get(0);`
Số `99` bị lôi ra, ép thành `String`, và quả bom `ClassCastException` phát nổ banh xác ứng dụng của bạn.

## 5. Mối Nguy Hại Khủng Khiếp Của Varargs (Tham Số Động)

Có một cách thứ hai để đầu độc Heap mà không cần xài đến Raw Type. Đó là sự kết hợp chết người giữa Tham số động (Varargs `...`) và Generics.

Nhắc lại: Generics cấm tạo mảng (Không thể `new T[]`).
NHƯNG, Varargs (`T... args`) bản chất lại tạo ra một mảng ngầm định đằng sau hậu trường. Khi bạn kết hợp chúng, Compiler bị mâu thuẫn và đành phải tạo ra một mảng `Object[]`. 

```java
public class VarargsPollution {
    
    // Hàm nhận vào N cái List String.
    public static void doPollute(List<String>... stringLists) {
        // stringLists thực chất là một mảng Object[] do Erasure.
        Object[] objectArray = stringLists;
        
        // Tạo một list số
        List<Integer> intList = Arrays.asList(42);
        
        // Nhét list số vào mảng object. HỢP LỆ THEO ARRAY!
        objectArray[0] = intList; 
        
        // Bom nổ khi có người dùng:
        String s = stringLists[0].get(0); // 💥 ClassCastException
    }
}
```
*Hệ quả:* Bất cứ khi nào bạn viết hàm `void test(T... args)`, Trình biên dịch sẽ luôn ném 1 cái Cảnh báo Vàng chói lọi: `"Possible heap pollution from parameterized vararg type"`.

## 6. Time & Space Complexity
Heap Pollution không ảnh hưởng thuật toán. Nó là vấn đề **Type Safety** ở Runtime. Việc Compiler cố gắng cảnh báo cho bạn chỉ tốn chút xíu thời gian Compile-time.

## 7. Giải Pháp Ngăn Chặn Bệnh Dịch

### Cách 1: Nói KHÔNG với Raw Types
Tuyệt đối không dùng `List`, `Map` trần trụi. Nếu không biết kiểu, hãy dùng Wildcard `List<?>`. Với `List<?>`, Compiler sẽ khóa chức năng `add()`, chặn đứng âm mưu đầu độc Heap.

### Cách 2: Vắc-xin `@SafeVarargs` (Từ Java 7)
Nếu bạn viết một hàm Varargs Generics (như hàm `Arrays.asList(T... a)`). Bạn biết chắc chắn 100% rằng bên trong hàm bạn KHÔNG gán bậy bạ gì vào mảng `a` đó (Không đầu độc). 
Làm sao để bảo Compiler im miệng và tắt cái Cảnh báo Vàng kia đi?
Hãy dán nhãn `@SafeVarargs` lên đầu hàm.

```java
// Tôi cam kết hàm này an toàn, không có Heap Pollution!
@SafeVarargs
public static <T> List<T> asList(T... a) {
    return new ArrayList<>(a);
}
```
*Lưu ý:* Cờ hiệu này chỉ được dán lên hàm `static`, `final`, hoặc `private`.

## 8. Thread Safety (Không Liên Quan)
Heap Pollution là sự ô nhiễm Kiểu Dữ Liệu. Không liên quan đến Data Race của Đa luồng.

## 9. Interview Questions

**1. [Kiến Trúc] Heap Pollution trong Java là gì? Nguyên nhân gốc rễ?**
- **Mục đích:** Hiểu biết về mặt trái của Generics.
- **Giải thích / Trả lời:** Heap pollution là tình trạng một biến có kiểu Parameterized (Ví dụ: `List<String>`) lại trỏ đến một vùng nhớ chứa các thành phần không khớp kiểu (Ví dụ chứa Integer). Nguyên nhân gốc rễ là do cơ chế **Type Erasure** (Xóa kiểu thành Object lúc Runtime) và tính Tương thích ngược cho phép sử dụng **Raw Types**. Do JVM không kiểm tra kiểu lúc Ghi, nên dữ liệu bẩn lọt được vào danh sách. Nó chỉ phát nổ bằng `ClassCastException` khi bị ép kiểu lúc Đọc ra.

**2. [Mã Nguồn] Tại sao Java lại cấm tạo mảng Generics `new T[10]`?**
- **Mục đích:** Liên kết Heap Pollution và Array.
- **Giải thích / Trả lời:** Chính là để ngăn chặn Heap Pollution một cách cực đoan! Mảng trong Java có tính chất Bất biến (Reified), nó nhớ kiểu của nó lúc Runtime. Nhưng Generics lại mất kiểu (Erasured). Nếu cho phép `T[]`, Type erasure sẽ biến nó thành `Object[]`. Người ta có thể dùng biến `Object[]` đó nhét số, nhét chữ vào (vì mảng cho phép tính đa hình), gây ra Heap Pollution không thể kiểm soát.

**3. [Thực Chiến] Annotation `@SafeVarargs` dùng để làm gì?**
- **Mục đích:** Ứng dụng thực tiễn của Java 7.
- **Giải thích / Trả lời:** Khi bạn dùng Varargs với Generics (ví dụ `T... args`), Java bắt buộc phải tạo mảng ngầm định, vi phạm quy tắc cấm mảng Generics và có nguy cơ sinh ra Heap Pollution. Trình biên dịch sẽ ném Warning. Nếu là người viết hàm, bạn ĐẢM BẢO rằng bạn không hề sửa đổi cái mảng `args` đó (chỉ đọc), bạn dán cờ `@SafeVarargs` để ép Compiler im lặng, không làm phiền người gọi hàm nữa.

**4. [Gotcha] Đoạn code sau có gây Heap Pollution không? `List<?> list = new ArrayList<String>(); list.add(null);`**
- **Mục đích:** Hiểu về Wildcard.
- **Giải thích / Trả lời:** Không! Đây là đoạn code an toàn. `List<?>` khóa chặt quyền thêm mới phần tử, bạn chỉ có thể add `null`. Mà `null` thì hợp lệ với mọi kiểu dữ liệu, nên nó không bao giờ đầu độc được Heap.

**5. [Khái Niệm] Làm sao để bắt Trình Biên Dịch cảnh báo tôi mọi rủi ro có thể có về Heap Pollution?**
- **Mục đích:** Tooling.
- **Giải thích / Trả lời:** Sử dụng cờ (Flag) khi biên dịch code: `javac -Xlint:unchecked`. Nó sẽ quét qua tất cả các thao tác tương tác giữa Raw Types và Generics để ném ra cảnh báo. Bạn cũng có thể xem kỹ các dòng kẻ vàng dưới code trong các IDE hiện đại như IntelliJ.

## 10. Exercises

- **Basic:** Tự tay gây ra một thảm họa Heap Pollution. Khởi tạo `List<Double> doubles`. Gán nó cho 1 biến Raw Type. Dùng biến Raw đó nhét số `String "Hack"` vào. Cuối cùng dùng vòng lặp for-each `for(Double d : doubles)` để chiêm ngưỡng cú sập hệ thống `ClassCastException`.
- **Implementation:** Viết hàm `static <T> void pushAll(List<T> list, T... elements)`. Nhìn thấy cảnh báo của IDE báo có khả năng gây Heap Pollution. Phân tích xem hàm của bạn chỉ lấy `elements` thêm vào `list` hay có sửa đổi cái mảng `elements` không? Nếu không, dán `@SafeVarargs` lên đầu hàm.
- **Debug:** Nếu thay `List raw` bằng `List<Object> objList` trong ví dụ đầu bài, đoạn code có còn lỗi lúc Runtime không? (Trả lời: Bạn thậm chí sẽ không thể Compile được mã nguồn, vì `List<String>` không thể gán vào `List<Object>`. Generics đã chặn đứng thảm họa từ trong trứng nước!).

## 11. References & Cross References
- **See Also:** [92-Generics.md](92-Generics.md), [20-Arrays.md](../02-Java-Language/20-Arrays.md).
- **Prerequisites:** [96-Type-Erasure.md](96-Type-Erasure.md).
- **Official Documentation:** [Heap Pollution (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/nonReifiableVarargsType.html).
