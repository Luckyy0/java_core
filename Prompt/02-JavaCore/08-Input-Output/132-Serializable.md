```yaml
Difficulty: Medium
Prerequisites:
  - 130-Object-Serialization
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Tập trung vào luật kế thừa, trường transient và bảo mật deserialization)
Production Importance: High (Dễ gây lỗi tương thích phiên bản hoặc lỗ hổng bảo mật RCE nếu dùng sai)
Java Version:
  - Java 1.1+ (Marker Interface cơ bản)
  - Java 9 / 17 (ObjectInputFilter JEP 290/415 & Record deserialization)
```

# 132 - Giao diện đánh dấu `Serializable` và các quy tắc cốt lõi

## 1. Mục tiêu học tập (Learning Objective)

Trong ứng dụng thực tế, một đối tượng hiếm khi đứng độc lập mà thường kế thừa lớp cha hoặc lồng ghép nhiều đối tượng con khác. Giao diện `java.io.Serializable` đi kèm những quy tắc rất chặt chẽ về **thành phần lồng ghép (composition)**, **kế thừa (inheritance)** và **bảo mật khôi phục dữ liệu (deserialization)**.

Sau bài học này, bạn sẽ hiểu rõ:
- Bản chất của **Marker Interface** và lý do lịch sử của `Serializable`.
- Quy tắc kiểm tra đệ quy trên toàn bộ đồ thị đối tượng (object graph).
- Luật kế thừa và bẫy thiếu hàm khởi tạo không tham số (`no-arg constructor`) ở lớp cha.
- Khác biệt an toàn khi tuần tự hóa **Java `record`** (Java 16+) và bộ lọc bảo mật **`ObjectInputFilter`** (Java 9+/17+).

---

## 2. Marker Interface (Giao diện đánh dấu)

Nếu mở mã nguồn JDK của `java.io.Serializable`, giao diện này không khai báo bất kỳ phương thức nào:

```java
public interface Serializable {
}
```

Đây là **Marker Interface Pattern** từ thời Java 1.1 (khi ngôn ngữ chưa có Annotations như `@Override` hay `@Entity`). Việc một lớp triển khai `Serializable` đóng vai trò như một cờ xác nhận cho phép `ObjectOutputStream` thực hiện tuần tự hóa đối tượng đó. Nếu không đánh dấu `Serializable`, `ObjectOutputStream.writeObject(...)` sẽ kiểm tra kiểu và ném `NotSerializableException`.

*(Trong thiết kế API hiện đại, Annotation thường được ưu tiên hơn Marker Interface vì có thể mang theo siêu dữ liệu và không bị ràng buộc kế thừa xuống mọi lớp con; tuy vậy `Serializable` vẫn tồn tại để duy trì tương thích ngược.)*

---

## 3. Quy tắc thành phần đệ quy (Composition Rule)

Khi tuần tự hóa một đối tượng, `ObjectOutputStream` không chỉ ghi các trường nguyên thủy của đối tượng gốc mà còn **duyệt đệ quy toàn bộ các đối tượng tham chiếu bên trong** (trừ trường đánh dấu `transient` hoặc `static`):

```java
import java.io.Serializable;

public class Order implements Serializable {
    private static final long serialVersionUID = 1L;
    private String orderId;      // String đã implements Serializable sẵn trong JDK
    private Customer customer;   // Sẽ được kiểm tra đệ quy khi ghi!
}

public class Customer {          // Không implements Serializable
    private String name;
}
```

**Lỗi phát sinh:** Khi ghi `Order` xuống luồng bằng `writeObject(order)`, `ObjectOutputStream` chạm tới trường `customer`, phát hiện lớp `Customer` không triển khai `Serializable`, và lập tức ném **`java.io.NotSerializableException: Customer`**.

**Cách xử lý:** Hoặc cho `Customer implements Serializable` (nếu dữ liệu thực sự cần lưu), hoặc đánh dấu trường đó là **`transient`** (nếu không cần lưu hoặc tự xử lý tùy biến), hoặc chuyển sang định dạng trao đổi tường minh như JSON/Protobuf.

---

## 4. Quy tắc kế thừa (Inheritance Rules)

Quan hệ kế thừa giữa lớp cha và lớp con quyết định rất rõ cách JVM lưu và khôi phục trạng thái:

### 4.1. Lớp cha `Serializable` -> Lớp con tự động `Serializable`

```java
public class Animal implements Serializable {
    private static final long serialVersionUID = 1L;
    protected int age;
}

public class Dog extends Animal { // Tự động thừa hưởng quyền Serializable
    private static final long serialVersionUID = 1L;
    private String breed;
}
```

Khi tuần tự hóa `Dog`, cả trường `age` của `Animal` và `breed` của `Dog` đều được ghi xuống luồng hợp lệ.

### 4.2. Lớp con `Serializable` -> Lớp cha không `Serializable`

```java
public class Animal { // Không implements Serializable
    public int age;

    // BẮT BUỘC phải có constructor không tham số có thể truy cập được (public hoặc protected)
    public Animal() {
        this.age = 0;
    }

    public Animal(int age) {
        this.age = age;
    }
}

public class Cat extends Animal implements Serializable {
    private static final long serialVersionUID = 1L;
    public String color;
}
```

- **Khi ghi (Serialize):** Thành công không báo lỗi; các trường của lớp cha `Animal` bị bỏ qua, chỉ dữ liệu của lớp con `Cat` được ghi lại.
- **Khi đọc (Deserialize):** Vì trạng thái của `Animal` không nằm trong luồng byte, `ObjectInputStream` **bắt buộc phải gọi constructor không tham số (no-arg constructor) của lớp cha gần nhất không implements `Serializable`** để khởi tạo phần nền `Animal`. Nếu `Animal` chỉ có `Animal(int age)` mà thiếu `Animal()`, quá trình đọc sẽ thất bại với **`InvalidClassException: no valid constructor`**.

---

## 5. Cảnh báo bảo mật và thiết kế trong Java hiện đại

Lạm dụng `implements Serializable` cho mọi lớp trong dự án là một sai lầm nghiêm trọng:

1. **Rủi ro bảo mật Deserialization (RCE / Gadget Chains):** Khi khôi phục lớp thông thường (`class`), `ObjectInputStream` tạo thực thể bằng cơ chế cấp phát cấp thấp (bỏ qua constructor và logic kiểm tra hợp lệ của đối tượng), đồng thời gọi tự động các hàm `readObject` lồng nhau — tạo cơ hội cho tấn công gadget chain nếu nhận dữ liệu từ nguồn không tin cậy.
2. **Bảo vệ bằng `ObjectInputFilter` (Java 9+ / JEP 290, JEP 415):** Luôn cấu hình danh sách cho phép (`allowlist`) các lớp hợp lệ trước khi deserialize từ nguồn ngoài mạng.
3. **Ưu thế của Java `record` (Java 16+):** Khác với `class` thường, khi tuần tự hóa và khôi phục một `record` (`record Point(int x, int y) implements Serializable {}`), `ObjectInputStream` **luôn gọi qua canonical constructor** của `record`, bảo đảm các quy tắc kiểm tra bất biến (invariant validation) vẫn được thực thi và không cho phép kẻ tấn công dựng nên một đối tượng sai trạng thái.
4. **Ràng buộc tương thích dài hạn:** Khi lớp đã `implements Serializable`, cấu trúc trường và `serialVersionUID` trở thành hợp đồng nhị phân công khai; sửa cấu trúc tùy tiện sẽ làm hỏng dữ liệu đã lưu trước đó. Ngoài ra, tuyệt đối không tuần tự hóa các đối tượng gắn chặt tài nguyên hệ điều hành (`Thread`, `Socket`, `Connection`).

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Sự khác biệt giữa Marker Interface (`Serializable`) và Annotation là gì? Vì sao thiết kế mới thường ưu tiên Annotation?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về lịch sử tiến hóa Java và mẫu thiết kế gắn siêu dữ liệu.
- **Giải thích / Trả lời:** `Serializable` là Marker Interface ra đời từ Java 1.1 khi Java chưa có Annotation; nó đánh dấu ở cấp độ kiểu (type level), cho phép kiểm tra qua `instanceof` và định nghĩa một kiểu tĩnh trong chữ ký hàm (ví dụ nhận tham số `Serializable`). Tuy nhiên Marker Interface không mang được tham số cấu hình và bị kế thừa ép buộc xuống mọi lớp con. Annotation (có từ Java 5) linh hoạt hơn nhiều: gắn được lên lớp, trường, hoặc phương thức, mang theo metadata (như `@JsonIgnore`, `@Entity`), và không làm ô nhiễm phân cấp kế thừa.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng Marker Interface hoàn toàn vô dụng hoặc quên ưu điểm định kiểu kiểm tra ở compile-time của Marker Interface so với Annotation.
- **Điểm cộng:** Biết phân biệt trường hợp hợp lệ ít ỏi của Marker Interface như `RandomAccess` (dùng trong `Collections.binarySearch` để tối ưu nhánh thuật toán bằng `instanceof`).

### Câu hỏi 2: Lớp cha không triển khai `Serializable`, lớp con lại triển khai `Serializable`. Điều gì xảy ra khi serialize và deserialize?
- **Mục đích của câu hỏi:** Kiểm tra quy tắc khôi phục trạng thái qua phân cấp kế thừa trong Java Serialization.
- **Giải thích / Trả lời:** Khi ghi (`writeObject`), quá trình chạy bình thường nhưng mọi trường của lớp cha không được lưu, chỉ trường của lớp con được ghi. Khi đọc (`readObject`), JVM phải khởi tạo phần khung của lớp cha chưa tuần tự hóa bằng cách gọi **constructor không tham số (có thể truy cập được từ lớp con, tức `public` hoặc `protected`)** của lớp cha gần nhất không `Serializable`. Nếu lớp cha chỉ định nghĩa constructor có tham số và không tự khai báo lại no-arg constructor, JVM ném `InvalidClassException: no valid constructor`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời cả lúc ghi lẫn lúc đọc đều tự động thất bại vì không kế thừa `Serializable`, hoặc quên điều kiện constructor của lớp cha phải truy cập được (nếu khác package thì `package-private` hoặc `private` đều lỗi).
- **Điểm cộng:** Nêu rõ mọi khởi tạo trong constructor của lớp cha vẫn được chạy lại khi deserialize, và giá trị trường của lớp cha sẽ quay về mặc định của constructor đó chứ không giữ giá trị lúc trước khi serialize.

### Câu hỏi 3: Một lớp `User implements Serializable` có chứa trường `private Thread workerThread`. Chuyện gì xảy ra khi tuần tự hóa `User` và cách khắc phục?
- **Mục đích của câu hỏi:** Kiểm tra quy tắc kiểm tra đệ quy (composition) và hiểu biết về từ khóa `transient`.
- **Giải thích / Trả lời:** Lệnh `writeObject(user)` sẽ ném `NotSerializableException: java.lang.Thread` trừ khi `workerThread` đang bằng `null`. Lý do là `ObjectOutputStream` kiểm tra đệ quy toàn bộ trường non-transient/non-static và `Thread` gắn chặt với ngữ cảnh thực thi của HĐH nên không thể tuần tự hóa. Cách khắc phục là khai báo `private transient Thread workerThread;` (hoặc thiết kế tách dữ liệu DTO thuần khỏi thành phần chạy nền).
- **Sai lầm hay gặp (Điểm trừ):** Không nhận ra rằng nếu tại thời điểm gọi `writeObject` trường `workerThread == null`, lỗi sẽ không xảy ra lúc đó (lỗi chỉ nổ khi trường giữ một đối tượng thực sự không `Serializable`!).
- **Điểm cộng:** Nhắc tới việc nếu dùng JSON (Jackson) hoặc lưu trữ trạng thái chuyên biệt, nên ưu tiên DTO bất biến (`record`) thay vì gắn `Serializable` trực tiếp lên các lớp chứa tài nguyên sống.

### Câu hỏi 4: Mảng (`int[]`, `String[]`, `Object[]`) trong Java có tuần tự hóa được không và điều kiện đi kèm là gì?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về mô hình đối tượng của mảng trong JVM.
- **Giải thích / Trả lời:** Mọi mảng trong Java (`int[]`, `Object[]`...) đều được JVM ngầm định triển khai `Serializable` và `Cloneable` (theo đặc tả JLS §10.7). Vì vậy ta có thể truyền trực tiếp mảng vào `writeObject()`. Tuy nhiên, với mảng tham chiếu (`Object[]`, `Customer[]`), toàn bộ phần tử khác `null` bên trong mảng vẫn phải tuân thủ quy tắc đệ quy — tức từng phần tử thực tế phải là `Serializable`, nếu không sẽ ném `NotSerializableException`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ chỉ `ArrayList` mới `Serializable` còn mảng thô `[]` thì không, hoặc tưởng mảng nguyên thủy `int[]` phải autoboxing trước khi ghi.
- **Điểm cộng:** Chỉ ra rằng các lớp như `ArrayList` đánh dấu mảng nội bộ `transient Object[] elementData` và tự cài đặt `writeObject`/`readObject` chỉ để ghi đúng `size` phần tử thay vì ghi cả các ô trống thừa cuối mảng!

### Câu hỏi 5: Tại sao Java `record` lại an toàn hơn `class` thông thường rất nhiều khi sử dụng `Serializable`?
- **Mục đích của câu hỏi:** Đánh giá khả năng cập nhật kiến thức Java 16–21 LTS và tư duy bảo mật Deserialization.
- **Giải thích / Trả lời:** Với `class` truyền thống, `ObjectInputStream` bỏ qua constructor và gán thẳng giá trị byte từ luồng vào các trường via Reflection/Unsafe, khiến tin tặc dễ tạo ra một instance vi phạm ràng buộc dữ liệu (ví dụ `age = -999`) hoặc kích hoạt `readObject` tùy chỉnh làm gadget chain. Ngược lại, theo thiết kế JEP 395, khi deserialize một `record`, JVM đọc các thành phần theo tên và **bắt buộc gọi qua canonical constructor của `record`** để khởi tạo thực thể mới — mọi lệnh kiểm tra `Objects.requireNonNull` hay điều kiện hợp lệ trong compact constructor luôn được thực thi và không hỗ trợ `readObject`/`writeObject` tùy biến ẩn.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `record` hoạt động y hệt POJO thông thường khi deserialize qua `ObjectInputStream`.
- **Điểm cộng:** Biết kết hợp thêm `ObjectInputFilter` (Java 9+ JEP 290 / Java 17 JEP 415) để giới hạn trắng danh sách lớp được phép deserialize trên luồng mạng.

---

## 7. Bài tập thực hành (Exercises)

1. **Thực hành quy tắc thành phần đệ quy:** Tạo lớp `Engine` (không `Serializable`) và lớp `Car implements Serializable` chứa trường `Engine`. Thực hiện `ObjectOutputStream.writeObject` với `engine != null` và `engine == null` để quan sát sự khác biệt, sau đó sửa bằng cách cho `Engine implements Serializable` hoặc đánh dấu `transient`.
2. **Thực hành quy tắc kế thừa & Constructor rỗng:** Tạo lớp `Parent` có trường `public int x` và duy nhất constructor `Parent(int x)`. Tạo lớp `Child extends Parent implements Serializable` có constructor `Child() { super(10); }`. Thực hiện serialize rồi deserialize `Child` để quan sát `InvalidClassException`, sau đó thêm `public Parent() {}` và kiểm tra giá trị `x` trước/sau khi khôi phục.
3. **Bảo vệ luồng đọc bằng `ObjectInputFilter`:** Khởi tạo một `ObjectInputStream` bọc `ByteArrayInputStream` và thiết lập `ois.setObjectInputFilter(...)` chỉ cho phép các lớp trong package bài tập của bạn (từ chối các lớp khác).

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Serializable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Serializable.html)
- [Oracle JDK 21 Documentation: Class ObjectInputFilter](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/ObjectInputFilter.html)
- Xem thêm: [Serialization Internals](131-Serialization-Internals.md), [Externalizable](133-Externalizable.md), [Object Serialization](130-Object-Serialization.md), [Inheritance](../03-OOP/35-Inheritance.md)
