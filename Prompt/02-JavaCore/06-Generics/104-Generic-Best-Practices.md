```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 98-PECS
Estimated Reading Time: 40 min
Estimated Practice Time: 30 min
Interview Frequency: High (Đánh giá tư duy Clean Code & API Design theo Effective Java)
Production Importance: Extreme (Bộ quy tắc thực chiến khi sử dụng Generics trong Production)
Java Version:
  - Java 5+ đến Java 21–25 LTS
```

# 104 - Thực hành tốt nhất về Generics (Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục tiêu học tập)

Generics giúp mã nguồn Java đạt độ an toàn kiểu cao lúc biên dịch, nhưng nếu sử dụng thiếu kỷ luật (như dùng Raw Type, trộn mảng với Generics, đặt `@SuppressWarnings` quá rộng, hoặc dùng `var` sai cách với `<>`), hệ thống vẫn phát sinh `ClassCastException` khó lường hoặc khiến API cứng nhắc khó mở rộng.

Bài tổng kết này hệ thống hóa các nguyên tắc cốt lõi từ *Effective Java (Chương 5)* kết hợp với các thực hành hiện đại của Java 10–25 LTS, giúp bạn viết mã an toàn kiểu, sạch và dễ bảo trì.

---

## 2. Rule 1: Tuyệt đối không dùng Raw Types trong code mới

Không khai báo biến hoặc tham số là `List`, `Set`, `Map` không có tham số kiểu. Dùng Raw Type đồng nghĩa với việc từ bỏ hoàn toàn lớp bảo vệ kiểu tĩnh của trình biên dịch và mở cửa cho Heap Pollution.

- **Sai:** `List names = new ArrayList();`
- **Đúng:** `List<String> names = new ArrayList<>();`
- **Khi chưa biết kiểu phần tử:** Dùng Unbounded Wildcard `List<?>` (khóa thao tác ghi không an toàn, chỉ cho phép `add(null)`), **không** dùng raw `List`.

---

## 3. Rule 2: Xử lý triệt để cảnh báo `unchecked` và thu hẹp `@SuppressWarnings`

Mỗi cảnh báo `unchecked cast` / `unchecked assignment` là một nguy cơ tiềm ẩn `ClassCastException` lúc runtime.
1. Luôn tìm cách tái cấu trúc để loại bỏ hoàn toàn cảnh báo trước tiên (ví dụ dùng `List<T>` thay cho `T[]`, dùng Wildcard Capture Helper, hoặc dùng `Class.cast()`).
2. Chỉ khi bạn chứng minh được tính an toàn kiểu 100%, mới dùng `@SuppressWarnings("unchecked")` tại **phạm vi hẹp nhất có thể** (trên biến cục bộ hoặc method cực ngắn — **tuyệt đối không gắn lên cả class**), kèm chú thích giải thích vì sao đoạn ép kiểu đó an toàn:

```java
@SuppressWarnings("unchecked")
T[] result = (T[]) Arrays.copyOf(elements, size, a.getClass());
// An toàn vì mảng mới có đúng runtime class với tham số mảng đầu vào `a` (kiểu T[])
```

---

## 4. Rule 3: Ưu tiên `List<T>` thay vì mảng `T[]` (Effective Java Item 28)

Mảng và Generics tuân theo hai nguyên lý xung đột nhau:
- **Mảng (Arrays):** Có tính **hiện thực hóa kiểu ở runtime (Reified)** (nhớ kiểu phần tử lúc chạy và ném `ArrayStoreException` nếu gán sai kiểu) và tính **Hiệp biến (Covariant)** (`String[]` là kiểu con của `Object[]`).
- **Generics:** Bị **Xóa kiểu (Erased)** ở runtime và mang tính **Bất biến (Invariant)** (`List<String>` không phải kiểu con của `List<Object>`).

Vì xung đột này, Java cấm khởi tạo `new List<String>[10]` hay `new T[10]`. Việc ép kiểu `(T[]) new Object[10]` cho API công khai dễ gây `ClassCastException` tại điểm gọi. Do đó, hãy ưu tiên `List<T>` thay cho mảng `T[]` trong thiết kế API (với dữ liệu số nguyên thủy hiệu năng cao thì dùng thẳng `int[]` / `double[]` để tránh boxing).

---

## 5. Rule 4: Tránh bẫy suy luận `var` + Diamond `<>` (Java 10+)

Từ Java 10, dùng `var` với toán tử kim cương `<>` sẽ xóa mất thông tin kiểu đích ở vế trái, khiến trình biên dịch suy luận thành `Object`:
```java
// Sai (suy luận thành ArrayList<Object>, mất an toàn kiểu!):
var items = new ArrayList<>();
items.add("Java");
items.add(123); // Biên dịch hợp lệ ngoài ý muốn!

// Đúng: luôn khai báo rõ tham số kiểu ở vế phải khi dùng `var`
var names = new ArrayList<String>();
```

---

## 6. Rule 5: Ưu tiên Generic Methods & PECS — Không trả về Bounded Wildcards

- **Ưu tiên Generic Methods (Item 30):** Với các hàm tiện ích không giữ trạng thái (stateless), đặt `<T>` lên static method thay vì biến cả class thành generic (xem Bài 94).
- **Áp dụng PECS cho tham số đầu vào (Item 31):** *Producer Extends (`? extends T`), Consumer Super (`? super T`)* để tối đa hóa khả năng tái sử dụng API (xem Bài 98).
- **Không dùng bounded wildcard làm kiểu trả về:** Tránh trả về `List<? extends Number>` vì buộc mọi bên gọi phải xử lý wildcard khó chịu — hãy trả về `List<Number>` hoặc `List<T>` cụ thể.

---

## 7. Rule 6: Typesafe Heterogeneous Container & Generic Records / Sealed ADTs

### 7.1. Typesafe Heterogeneous Container (Item 33)
Khi cần một container lưu nhiều kiểu giá trị khác nhau (như Spring Bean registry hoặc Context attributes) nhưng vẫn giữ an toàn kiểu lúc đọc ra, hãy tham số hóa **Key (`Class<T>`)** thay vì Value:

```java
public class Favorites {
    private final Map<Class<?>, Object> favorites = new HashMap<>();

    public <T> void putFavorite(Class<T> type, T instance) {
        favorites.put(Objects.requireNonNull(type), type.cast(instance));
    }

    public <T> T getFavorite(Class<T> type) {
        return type.cast(favorites.get(type));
    }
}
```
*(Lưu ý hạn chế: `Favorites` chỉ dùng được với kiểu reifiable như `String.class`, không phân biệt được `List<String>` và `List<Integer>` trừ khi dùng Super Type Token ở Bài 103).*

### 7.2. Generic Records & Sealed Interfaces (Java 16–21 LTS)
Thay vì trả về `Map<String, Object>` thiếu kiểm soát kiểu cho kết quả API nội bộ, hãy tận dụng **`record Result<T>(...)`** hoặc **`sealed interface Outcome<T>`** kết hợp Pattern Matching để đạt an toàn kiểu tuyệt đối và biểu đạt rõ ràng hợp đồng dữ liệu.

---

## 8. Interview Questions

**1. [Architecture] Tại sao Joshua Bloch khuyên "Prefer lists to arrays" (Effective Java Item 28)?**
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về xung đột Covariant/Reified của mảng vs Invariant/Erased của Generics.
- **Giải thích / Trả lời:** Mảng là **Covariant và Reified** (kiểm tra sai kiểu bằng `ArrayStoreException` lúc runtime), còn Generics là **Invariant và Erased** (phát hiện sai kiểu ngay lúc compile). Kết hợp mảng với Generics rất dễ dẫn tới lỗi ép kiểu `ClassCastException` ngầm hoặc phải dùng `@SuppressWarnings("unchecked")`, trong khi `List<T>` kiểm soát lỗi ngay tại thời điểm biên dịch và an toàn hơn hẳn.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai rằng "Mảng là bất biến (Invariant)" hoặc chỉ nêu lý do "List tự co giãn kích thước tiện hơn mảng".
- **Điểm cộng (Bonus / How to impress):** Chỉ ra ngoại lệ hợp lý khi vẫn nên ưu tiên mảng: các bài toán tính toán hiệu năng cực cao trên kiểu nguyên thủy (`double[]`, `int[]`, `byte[]`) để tránh boxing/pointer chasing của `List<Integer>`.

**2. [Code Quality] Đánh giá đoạn code sau trong review PR: `@SuppressWarnings("unchecked") public class OrderService { ... }` (class dài 500 dòng).**
- **Mục đích của câu hỏi:** Kiểm tra kỷ luật kiểm soát cảnh báo trong codebase lớn.
- **Giải thích / Trả lời:** Đây là một anti-pattern nghiêm trọng. Đặt `@SuppressWarnings("unchecked")` ở cấp độ class hoặc method lớn sẽ che giấu luôn toàn bộ các cảnh báo mới phát sinh ở những đoạn code khác bên trong class đó, làm lọt lỗi Heap Pollution vào production. Luôn cô lập xuống phạm vi hẹp nhất (thường là một khai báo biến cục bộ) kèm comment giải thích lý do an toàn.
- **Sai lầm hay gặp (Điểm trừ):** Coi `@SuppressWarnings("unchecked")` chỉ là chú thích trang trí vô hại để IDE bớt gạch vàng.
- **Điểm cộng (Bonus / How to impress):** Khuyến nghị cấu hình compiler `-Xlint:unchecked -Werror` trong build CI và sử dụng `Class.cast()` / `Collections.checkedList()` để chứng minh an toàn runtime khi tương tác với API thô.

**3. [Design Pattern] Pattern Typesafe Heterogeneous Container (`Favorites`) hoạt động dựa trên cơ chế nào và có giới hạn gì?**
- **Mục đích của câu hỏi:** Hiểu ứng dụng nâng cao của `Class<T>` (Type Token).
- **Giải thích / Trả lời:** Pattern này tận dụng việc lớp `java.lang.Class<T>` bản thân nó đã được generic hóa (`String.class` có kiểu `Class<String>`). Bằng cách dùng `Class<?>` làm key trong `Map<Class<?>, Object>`, tham số `<T>` trong `putFavorite(Class<T>, T)` gắn kết kiểu giữa key và value lúc biên dịch, còn `type.cast(...)` kiểm tra an toàn runtime khi ghi lẫn khi đọc (kể cả trong trường hợp caller dùng raw `Class`). Giới hạn lớn nhất là nó **không hỗ trợ non-reifiable types** như `List<String>` vs `List<Integer>` vì cả hai đều dùng chung `List.class`.
- **Sai lầm hay gặp (Điểm trừ):** Quên gọi `type.cast(instance)` trong hàm `putFavorite`, khiến một caller dùng raw type `(Class) Integer.class` có thể chèn nhầm `String` vào key `Integer.class` gây hỏng invariant!
- **Điểm cộng (Bonus / How to impress):** Nêu cách mở rộng để hỗ trợ cả `List<String>` lẫn `List<Integer>` bằng cách dùng `Type` / **Super Type Token** (`TypeReference<T>` — Bài 103) làm key thay cho `Class<?>`.

**4. [Language Design] Nếu Raw Types dễ gây Heap Pollution và lỗi runtime, tại sao Java 21 / Java 25 vẫn không xóa bỏ Raw Types?**
- **Mục đích của câu hỏi:** Hiểu triết lý tiến hóa của ngôn ngữ Java.
- **Giải thích / Trả lời:** Để duy trì **tương thích ngược (Backward Compatibility)** với hệ sinh thái mã nguồn Java đã viết trước Java 5 (từ 1995–2004). Hàng loạt thư viện và ứng dụng lâu năm vẫn có thể biên dịch và chạy ổn định trên JVM mới mà không buộc phải viết lại đồng loạt. Tuy nhiên, trong mọi dự án hiện đại, các công cụ linter (Sonar, SpotBugs, IntelliJ) đều đánh dấu Raw Type là lỗi thiết kế cần sửa ngay.
- **Sai lầm hay gặp (Điểm trừ):** Nhầm lẫn Raw Type với `List<?>` (tưởng `List` và `List<?>` là một).
- **Điểm cộng (Bonus / How to impress):** Nhắc tới **Migration Compatibility**: ngay cả lớp mới cũng không nhất thiết bị từ chối khi gọi từ một caller cũ truyền Raw `List`, dù người viết mới luôn nên dùng Generics chuẩn.

**5. [Modern Java] Liệt kê 2 bẫy thực tế khi dùng Generics cùng `var` (Java 10+) hoặc `@SafeVarargs`?**
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm viết code Java hiện đại sạch lỗi.
- **Giải thích / Trả lời:** Bẫy 1: `var list = new ArrayList<>();` (hoặc `var opt = Optional.empty();`) suy luận thành `ArrayList<Object>` / `Optional<Object>` do thiếu kiểu đích vế trái -> luôn chỉ định `new ArrayList<String>()` hoặc `Optional.<String>empty()`. Bẫy 2: Gắn `@SafeVarargs` lên hàm vẫn để lộ mảng `T[]` ra ngoài (ví dụ `static <T> T[] toArray(T... a) { return a; }`!) — bản thân hàm trả về mảng varargs này là **không an toàn** và sẽ ném `ClassCastException` khi caller gán vào `String[]` nếu gọi gián tiếp qua một generic method khác trả về `Object[]`!
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng chỉ cần hàm không trực tiếp gán `a[0] = ...` là gắn `@SafeVarargs` luôn an toàn 100%, kể cả khi `return a;` ra ngoài!
- **Điểm cộng (Bonus / How to impress):** Lấy ví dụ nổi tiếng từ *Effective Java Item 32*: hàm `static <T> T[] pickTwo(T a, T b, T c) { return toArray(a, b); }` với `toArray(T... args) { return args; }` sẽ trả về runtime `Object[]`, khiến `String[] attrs = pickTwo("Good", "Fast", "Cheap");` nổ `ClassCastException` ngay tại điểm nhận!

---

## 9. Exercises

- **Refactoring (Raw Type -> Generics):** Viết một hàm legacy trả về Raw `List` chứa chuỗi và gọi thêm số `10` từ bên ngoài để quan sát `ClassCastException`, sau đó chuyển sang `List<String>` để compiler phát hiện lỗi ngay lúc biên dịch.
- **Implementation (`Favorites` + Type Safety Check):** Cài đặt lớp `Favorites` ở Mục 7, thử gọi thêm tình huống raw `(Class) Integer.class` với chuỗi `"abc"` khi **có** và **không có** `type.cast(instance)` trong `putFavorite` để thấy tác dụng kiểm tra fail-fast.
- **Modern Java (`var` & `Effective Java Item 32` Lab):**
  1. Thử nghiệm `var list = new ArrayList<>();` và sửa bằng `var list = new ArrayList<String>();`.
  2. Tái hiện lỗi `pickTwo` trả về `T[]` từ varargs (`@SafeVarargs` sai quy tắc) để hiểu lý do tại sao không bao giờ được để mảng varargs lọt ra ngoài hàm.

---

## 10. References & Cross References

- **See Also:** [102-Heap-Pollution.md](102-Heap-Pollution.md), [98-PECS.md](98-PECS.md), [103-Generic-Reflection.md](103-Generic-Reflection.md).
- **Prerequisites:** Toàn bộ chuyên đề `06-Generics`.
- **Official Documentation:** *Effective Java (3rd Edition)* — Joshua Bloch, Chapter 5: Generics (Items 26–33).
