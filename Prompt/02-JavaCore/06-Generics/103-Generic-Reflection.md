```yaml
Difficulty: Extreme
Prerequisites:
  - 96-Type-Erasure
  - 146-Reflection
Estimated Reading Time: 45 min
Estimated Practice Time: 40 min
Interview Frequency: Medium (Câu hỏi phân loại Senior/Architect về cách Jackson/Spring đọc Generics)
Production Importance: Extreme (Nền tảng của Spring Data JPA, Jackson, Gson, Dependency Injection)
Java Version:
  - Java 5+ (`java.lang.reflect.Type` hierarchy)
  - Java 8+ (`AnnotatedType` cho Type-Use Annotations)
  - Java 9+ (Deprecated `Class.newInstance()`, khuyên dùng `getDeclaredConstructor().newInstance()`)
```

# 103 - Đọc thông tin Generics qua Reflection (Generic Reflection) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Qua bài Type Erasure, bạn đã biết thông tin `<String>` trên một instance như `new ArrayList<String>()` sẽ bị xóa bỏ ở runtime. Tuy nhiên, nếu điều đó xảy ra ở mọi nơi thì làm sao thư viện Jackson/Gson biết cách deserialize chuỗi JSON thành `List<User>`, hay Spring Data JPA biết `UserRepository extends JpaRepository<User, Long>` đang quản lý entity `User`?

Câu trả lời nằm ở **Metadata (`Signature` attribute)** trong file `.class`: trình biên dịch vẫn lưu lại đầy đủ cấu trúc tham số kiểu cho **khai báo lớp kế thừa, thuộc tính (field) và chữ ký phương thức (method)**, và gói `java.lang.reflect` cung cấp bộ giao diện **`Type`** để đọc ngược chúng lúc runtime. Kết thúc bài học này, bạn sẽ nắm trọn hệ phân cấp 4 sub-interfaces của `java.lang.reflect.Type`, cách trích xuất kiểu trong 3 kịch bản phổ biến, cùng **giới hạn thực tế của Super Type Token (`TypeReference<T>`)**.

---

## 2. Quy tắc vàng: Thông tin nào bị xóa vs thông tin nào được giữ lại?

1. **Bị xóa trên Instance (Object cụ thể):** Khi bạn tạo `List<String> list = new ArrayList<>();`, đối tượng trên Heap không giữ chữ `String`. Gọi `list.getClass()` chỉ trả về `ArrayList.class`.
2. **Được giữ lại trong `Signature` Attribute của File `.class`:** Mọi khai báo tĩnh thuộc cấu trúc class đều được `javac` lưu lại:
   - Khai báo lớp cha / interface kế thừa (`class UserRepo extends BaseRepo<User>`).
   - Khai báo Field (`public List<String> tags;`).
   - Khai báo Tham số và Kiểu trả về của Method/Constructor (`public Map<String, Integer> stats(...)`).

---

## 3. Hệ phân cấp đầy đủ của `java.lang.reflect.Type`

`Class<?>` chỉ là **một** nhánh con của interface gốc `java.lang.reflect.Type`. Khi đọc thông tin generic bằng Reflection, một đối tượng `Type` trả về có thể rơi vào một trong **5 dạng** sau (kèm `AnnotatedType` từ Java 8 nếu có Type-Use Annotations):

| Giao diện (`Type` subtype) | Đại diện cho cấu trúc gì? | Ví dụ & Phương thức cốt lõi |
| :--- | :--- | :--- |
| **`Class<?>`** | Kiểu thông thường, raw type, mảng không generic, primitive | `String.class`, `int[].class` |
| **`ParameterizedType`** | Kiểu có tham số generic cụ thể | `List<String>`, `Map<String, Integer>`. Hàm chính: `getActualTypeArguments()`, `getRawType()`, `getOwnerType()` |
| **`TypeVariable<D>`** | Biến tham số kiểu chưa gán cụ thể | `T` trong `class Box<T extends Number>`. Hàm chính: `getName()`, `getBounds()` (trả về mảng upper bounds) |
| **`WildcardType`** | Ký tự đại diện có hoặc không có ràng buộc | `? extends Number`, `? super Integer`. Hàm chính: `getUpperBounds()`, `getLowerBounds()` |
| **`GenericArrayType`** | Mảng có thành phần là `ParameterizedType` hoặc `TypeVariable` | `T[]`, `List<String>[]`. Hàm chính: `getGenericComponentType()` |

---

## 4. Ba kịch bản đọc Generics qua Reflection

### Kịch bản 1: Đọc Generics từ một Field
```java
public class MyModel {
    public Map<String, List<Integer>> metrics;
}

Field field = MyModel.class.getField("metrics");
Type genericType = field.getGenericType();

if (genericType instanceof ParameterizedType pt) {
    Type[] args = pt.getActualTypeArguments();
    System.out.println("Key type: " + args[0]);   // class java.lang.String (Class<?>)
    System.out.println("Value type: " + args[1]); // java.util.List<java.lang.Integer> (ParameterizedType lồng nhau!)
}
```

### Kịch bản 2: Đọc Generics từ Lớp cha / Interface (`getGenericSuperclass()`)
Đây là cơ chế cốt lõi của Spring Data JPA và BaseDAO:
```java
public abstract class BaseRepo<T> {}
public class UserRepo extends BaseRepo<User> {}

Type superType = UserRepo.class.getGenericSuperclass();
if (superType instanceof ParameterizedType pt) {
    Class<?> entityClass = (Class<?>) pt.getActualTypeArguments()[0];
    System.out.println("Entity class: " + entityClass.getName()); // User
}
```

### Kịch bản 3: Pattern Super Type Token (`TypeReference<T>`) & Giới hạn quan trọng
Vì không thể viết `List<String>.class` trong Java, Neal Gafter đề xuất mẫu **Super Type Token** (dùng rộng rãi trong Jackson `TypeReference`, Gson `TypeToken`, Spring `ParameterizedTypeReference`):
```java
public abstract class TypeReference<T> {
    private final Type type;

    protected TypeReference() {
        Type superClass = getClass().getGenericSuperclass();
        if (superClass instanceof ParameterizedType pt) {
            this.type = pt.getActualTypeArguments()[0];
        } else {
            throw new IllegalArgumentException("Thiếu tham số kiểu cụ thể cho TypeReference!");
        }
    }

    public Type getType() { return this.type; }
}

// Tạo anonymous subclass kế thừa cụ thể -> ép trình biên dịch lưu List<String> vào Signature!
TypeReference<List<String>> ref = new TypeReference<>() {}; // Java 9+ hỗ trợ Diamond `<>` ở đây
System.out.println(ref.getType()); // java.util.List<java.lang.String>
```

> [!WARNING]
> **Giới hạn thực tế của Super Type Token:** Mẫu này **KHÔNG hoạt động** nếu bạn đặt `new TypeReference<List<T>>() {}` bên trong một phương thức generic `<T>`! Khi đó, đối số kiểu lưu trong file `.class` chỉ là đối tượng `TypeVariable("T")` chứ không phải kiểu thực tế như `User.class` tại lúc chạy. Để tạo kiểu động cho `<T>` trong hàm generic, phải tự xây dựng `ParameterizedType` bằng tay (ví dụ qua `TypeUtils` của thư viện hoặc tự implement `ParameterizedType` từ `Class<T>` truyền vào).

---

## 5. Time, Space & Thread Safety

- **Time Complexity:** Thao tác Reflection tra cứu và phân tích `Signature` attribute tốn nhiều chu kỳ CPU hơn truy cập trực tiếp (không có JIT devirtualization cho quá trình parse signature). Vì vậy các framework như Jackson/Spring chỉ phân tích 1 lần rồi lưu kết quả ánh xạ vào `ConcurrentHashMap<Type, ...>` cache.
- **Space Complexity:** Metadata `Signature` nằm gọn trong constant pool của `.class` trên vùng **Metaspace** (từ Java 8 trở đi; PermGen đã bị gỡ bỏ từ Java 8).
- **Thread Safety:** Đọc metadata qua Reflection là **read-only và thread-safe** (trừ khi cố tình sửa `setAccessible` ở môi trường đặc biệt; ngoài ra chú ý module encapsulation của JPMS từ Java 9+ có thể chặn đọc private fields nếu chưa `opens`).

---

## 6. Interview Questions

**1. [Architecture] Type Erasure xóa thông tin kiểu ở runtime, vậy làm sao Jackson/Gson có thể deserialize JSON thành đúng `List<User>` qua `TypeReference`?**
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu thấu đáo ranh giới giữa erasure trên instance và metadata trên classfile.
- **Giải thích / Trả lời:** Type Erasure chỉ xóa tham số kiểu trên instance bình thường (`new ArrayList<User>()`), nhưng trình biên dịch vẫn lưu tham số kiểu trên phần khai báo lớp cha/interface vào thuộc tính **`Signature`** của file `.class`. Bằng mẫu **Super Type Token** (`new TypeReference<List<User>>() {}`), ta tạo một anonymous subclass kế thừa `TypeReference` với đối số cụ thể `List<User>`. Thư viện chỉ việc gọi `getClass().getGenericSuperclass()`, ép kiểu về `ParameterizedType` và gọi `getActualTypeArguments()[0]` để thu hồi lại đầy đủ `List<User>`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai rằng "`new TypeReference<List<User>>(){}` giúp lưu kiểu vào biến instance trên Heap mà không cần tạo subclass mới".
- **Điểm cộng (Bonus / How to impress):** Chỉ ra nhược điểm của việc tạo anonymous class quá nhiều lần trong vòng lặp (mỗi vị trí `new TypeReference<>(){}` sinh ra 1 file `Outer$1.class` tăng Metaspace -> nên khai báo hằng số `static final` dùng lại!), và nhắc tới giới hạn thất bại khi bọc bên trong một phương thức generic `<T>`.

**2. [API] Ngoài `ParameterizedType`, giao diện `java.lang.reflect.Type` còn những kiểu con nào và chúng đại diện cho thành phần gì?**
- **Mục đích của câu hỏi:** Đánh giá nắm vững toàn diện Reflection Type API thay vì chỉ biết mỗi `ParameterizedType`.
- **Giải thích / Trả lời:** Ngoài `Class<?>` và `ParameterizedType` (như `List<String>`), còn có:
  - **`TypeVariable<D>`**: Đại diện cho biến kiểu chưa xác định như `T` (gọi `getBounds()` để lấy cận trên).
  - **`WildcardType`**: Đại diện cho `?`, `? extends Number`, `? super Integer` (gọi `getUpperBounds()` / `getLowerBounds()`).
  - **`GenericArrayType`**: Đại diện cho mảng có phần tử là parameterized type hoặc type variable như `List<String>[]` hoặc `T[]` (gọi `getGenericComponentType()`).
- **Sai lầm hay gặp (Điểm trừ):** Ép thẳng kết quả `getActualTypeArguments()[0]` sang `(Class<?>)` mà không kiểm tra `instanceof`, gây crash `ClassCastException` ngay khi gặp nested generic (`List<List<String>>` là `ParameterizedType`) hoặc wildcard (`List<?>` là `WildcardType`) hoặc type variable (`T` là `TypeVariable`).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới **`AnnotatedType`** (bổ sung từ Java 8 qua `getAnnotatedGenericComponentType()`, `getAnnotatedSuperclass()`, v.v.) dùng để đọc Type-Use Annotations như `List<@NotBlank String>` trong Bean Validation!

**3. [Gotcha] Chuyện gì xảy ra nếu viết một hàm tổng quát `<T> TypeReference<List<T>> listRef() { return new TypeReference<>() {}; }` rồi gọi `listRef()` với `User`?**
- **Mục đích của câu hỏi:** Kiểm tra giới hạn sâu nhất của Super Type Token trong thực tế.
- **Giải thích / Trả lời:** Nó sẽ **thất bại** trong việc thu hồi `User`! Do lớp ẩn danh được biên dịch cố định tại vị trí hàm `listRef()`, metadata ghi vào `.class` tại lúc biên dịch là `TypeReference<List<T>>` chứ không phải `User`. Lúc runtime, `getActualTypeArguments()[0]` trả về `ParameterizedType` chứa `TypeVariable("T")`, hoàn toàn không có thông tin gì về `User.class`.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng rằng Java 9+ Diamond operator hoặc Java 21 tự động giải quyết được trường hợp tạo `TypeReference<List<T>>` bên trong hàm generic.
- **Điểm cộng (Bonus / How to impress):** Đưa giải pháp đúng chuẩn trong thực tế: nhận vào `Class<T> elementType` và dựng kiểu qua factory như Jackson `mapper.getTypeFactory().constructCollectionType(List.class, elementType)` hoặc `ResolvableType.forClassWithGenerics(List.class, elementType)` của Spring.

**4. [API] Sự khác biệt giữa `Class.getSuperclass()` và `Class.getGenericSuperclass()` là gì?**
- **Mục đích của câu hỏi:** Phân biệt Reflection API cổ điển và Reflection API hỗ trợ Generics (Java 5+).
- **Giải thích / Trả lời:** `getSuperclass()` (từ Java 1.0) trả về `Class<? super T>` là kiểu thô (raw class) của lớp cha, bị mất mọi tham số kiểu (chỉ ra `BaseRepo.class`). `getGenericSuperclass()` (từ Java 5) trả về `Type`: nếu lớp cha có tham số kiểu cụ thể (ví dụ `extends BaseRepo<User>`), nó trả về một `ParameterizedType` giữ nguyên cả lớp cha lẫn `<User>`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `getGenericSuperclass()` luôn trả về `ParameterizedType` cho mọi class -> thực tế nếu lớp cha không phải generic (như `extends Object`) hoặc kế thừa raw (`extends BaseRepo`), nó vẫn trả về một `Class<?>`, nên luôn phải dùng `instanceof ParameterizedType`!
- **Điểm cộng (Bonus / How to impress):** Nêu cặp tương ứng cho interface và field/method: `getInterfaces()` vs `getGenericInterfaces()`, `getType()` vs `getGenericType()`, `getParameterTypes()` vs `getGenericParameterTypes()`.

**5. [Best Practice] Khi đọc `ParameterizedType` trong một BaseRepo để tự khởi tạo instance `T`, vì sao cần dùng `clazz.getDeclaredConstructor().newInstance()` thay vì `clazz.newInstance()`?**
- **Mục đích của câu hỏi:** Cập nhật API Reflection an toàn từ Java 9+.
- **Giải thích / Trả lời:** `Class.newInstance()` đã bị `@Deprecated` từ Java 9 vì nó âm thầm ném thẳng mọi checked exception phát sinh trong constructor mà không khai báo trong chữ ký hàm (phá vỡ kiểm tra checked exception lúc biên dịch). `clazz.getDeclaredConstructor().newInstance()` bọc các lỗi bên trong constructor vào `InvocationTargetException`, rõ ràng và an toàn hơn, đồng thời cho phép truyền tham số hoặc gọi constructor cụ thể nếu cần.
- **Sai lầm hay gặp (Điểm trừ):** Tiếp tục viết `clazz.newInstance()` trong code mới trên Java 17/21 hoặc quên xử lý `NoSuchMethodException` / `InvocationTargetException`.
- **Điểm cộng (Bonus / How to impress):** Lưu ý thêm tác động của **Java Platform Module System (JPMS)** từ Java 9+: nếu class nằm ở module khác không `opens` package cho module chứa framework reflection, `getDeclaredConstructor().setAccessible(true)` sẽ bị chặn (`InaccessibleObjectException`).

---

## 7. Exercises

- **Basic:** Tạo lớp `Sample { public Map<String, List<Double>> data; }`. Dùng Reflection (`Field.getGenericType()`) bóc tách hai lớp `ParameterizedType` lồng nhau để in ra lần lượt `String.class`, `List.class`, và `Double.class`.
- **Implementation (`BaseRepository` + `getDeclaredConstructor`):** Tạo lớp `abstract class BaseRepo<T>` có constructor hoặc phương thức `createEmptyEntity()` tự trích xuất `Class<T>` thông qua `getGenericSuperclass()` và khởi tạo bằng `getDeclaredConstructor().newInstance()`. Tạo `UserRepo extends BaseRepo<User>` để kiểm chứng.
- **Gotcha Lab (Super Type Token Failure):** Thử viết hàm `<T> Type captureBug() { return new TypeReference<List<T>>() {}.getType(); }` và in ra lớp của đối số bên trong `List<...>` (`sun.reflect.generics.reflectiveObjects.TypeVariableImpl` — không phải `Class` cụ thể!).

---

## 8. References & Cross References

- **See Also:** [156-Dynamic-Proxy.md](../09-Reflection-and-Dynamic/156-Dynamic-Proxy.md), [161-Modules-and-Reflection.md](../09-Reflection-and-Dynamic/161-Modules-and-Reflection.md), [147-Class-API.md](../09-Reflection-and-Dynamic/147-Class-API.md).
- **Prerequisites:** [96-Type-Erasure.md](96-Type-Erasure.md), [146-Reflection.md](../09-Reflection-and-Dynamic/146-Reflection.md).
- **Official Documentation:** [ParameterizedType (Oracle JDK 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/ParameterizedType.html)
