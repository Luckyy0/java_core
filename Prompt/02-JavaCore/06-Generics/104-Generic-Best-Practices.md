```yaml
Difficulty: Advanced
Prerequisites:
  - 92-Generics
  - 98-PECS
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: High
Production Importance: Extreme (Bộ quy tắc Sống còn khi code Production)
Java Version:
  - Java 5+
```

# 104 - Thực Hành Tốt Nhất Về Generics (Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Generics là con dao hai lưỡi. Nếu dùng đúng, mã nguồn của bạn sẽ trở thành một pháo đài bất khả xâm phạm. Nếu lạm dụng, code của bạn sẽ biến thành một mớ hỗn độn của các ký hiệu `?`, `T`, `@SuppressWarnings` và những lỗi Runtime khó hiểu.
Bài học cuối cùng trong Module Generics này sẽ đúc kết lại toàn bộ tinh hoa của cuốn sách **"Effective Java"** (của Joshua Bloch) về Generics. 
Kết thúc bài này, bạn sẽ trang bị cho mình 6 Nguyên Tắc Vàng (Golden Rules) để tự tin viết mã chuẩn Senior, tối ưu hóa sự an toàn (Type Safety) và sự linh hoạt (Flexibility) cho dự án.

## 2. Rule 1: Tuyệt đối không dùng Kiểu Thô (Never use Raw Types)

**Luật:** Không bao giờ khai báo biến là `List`, `Set`, `Map` trần trụi.
**Lý do:** Dùng Raw Type nghĩa là bạn TỪ BỎ hoàn toàn tấm khiên bảo vệ của Trình biên dịch (Compiler). Bạn để ngỏ cửa cho Heap Pollution và `ClassCastException` xâm nhập.

- ❌ **Sai:** `List names = new ArrayList();`
- ✅ **Đúng:** `List<String> names = new ArrayList<>();`
- 💡 **Nếu không biết kiểu:** Dùng `List<?>`. Nó an toàn vì Compiler sẽ khóa quyền `add()`, không cho bạn nhét rác vào.

## 3. Rule 2: Tiêu diệt mọi Cảnh Báo "Unchecked" (Eliminate unchecked warnings)

**Luật:** Bằng mọi giá phải xóa sạch (fix) các vạch màu vàng mà IDE (Trình biên dịch) quăng ra. Nếu bạn chứng minh được code an toàn 100%, hãy dùng `@SuppressWarnings("unchecked")` ở PHẠM VI NHỎ NHẤT.
**Lý do:** Mỗi Warning là một quả bom nổ chậm về Heap Pollution. 

- ❌ **Sai:** Gắn bừa `@SuppressWarnings("unchecked")` trên Cả Một Class. Nếu có lỗi thật, nó sẽ bị giấu nhẹm đi.
- ✅ **Đúng:** Chỉ gắn trên đúng 1 Dòng Khai Báo Biến (Local Variable) sau khi đã thêm comment giải thích.
```java
// Bắt buộc phải ép kiểu vì đây là Generic Array
@SuppressWarnings("unchecked") 
T[] result = (T[]) Arrays.copyOf(elements, size, a.getClass());
```

## 4. Rule 3: Mảng (Arrays) và Generics Không Cùng Chung Đường

**Luật:** Hãy luôn ưu tiên dùng `List<T>` thay vì `T[]`.
**Lý do:** Mảng mang tính Bất biến (Reified) và Hiệp biến (Covariant). Generics bị Xóa kiểu (Erasured) và Bất biến (Invariant). Chúng sinh ra để chống lại nhau. Tạo mảng Generics luôn dẫn đến các lỗi kỳ cục và Warning không thể kiểm soát.

- ❌ **Sai:** Cố gắng khởi tạo mảng: `T[] array = (T[]) new Object[10];` (Chứa rủi ro Heap Pollution cao).
- ✅ **Đúng:** Dùng danh sách: `List<T> list = new ArrayList<>();` (An toàn tuyệt đối, hiệu năng gần như tương đương).

## 5. Rule 4: Ưu Tiên Generic Methods Thay Vì Generic Classes

**Luật:** Nếu một Lớp không cần duy trì Trạng Thái Generic (Generic State), đừng dán `<T>` lên Lớp. Hãy dán nó vào từng Phương thức tĩnh.
**Lý do:** Giúp việc sử dụng dễ dàng hơn (nhờ Type Inference - Tự động suy luận kiểu). Người gọi không cần phải tạo đối tượng `new Utils<String>()` dài dòng.

- ❌ **Sai:** 
  ```java
  class Utils<T> { 
      public T getFirst(List<T> list) { return list.get(0); } 
  }
  // Phải gọi: new Utils<String>().getFirst(list);
  ```
- ✅ **Đúng:** 
  ```java
  class Utils { 
      public static <T> T getFirst(List<T> list) { return list.get(0); } 
  }
  // Gọi mượt mà: Utils.getFirst(list);
  ```

## 6. Rule 5: Luôn Dùng PECS Để Tăng Tính Mềm Dẻo Cho API

**Luật:** Áp dụng chặt chẽ "Producer Extends, Consumer Super" khi viết Thư viện hoặc API dùng chung.
**Lý do:** Tối đa hóa khả năng Đa hình. Nếu bạn viết `List<T>`, user chỉ có thể truyền ĐÚNG `T`. Nếu viết `List<? extends T>`, user có thể truyền `T` và TẤT CẢ CON CHÁU của `T`.

- ❌ **Sai:** `public void pushAll(Iterable<E> src)` -> Chỉ nhận đúng mảng E.
- ✅ **Đúng:** `public void pushAll(Iterable<? extends E> src)` -> Nhận mảng E và mảng Lớp Con. Tuyệt vời!

## 7. Rule 6: Typesafe Heterogeneous Container (Túi Đựng Đa Năng An Toàn)

**Luật:** Nếu bạn cần một cấu trúc Map có thể chứa nhiều loại giá trị khác nhau (Heterogeneous), nhưng vẫn muốn An Toàn Kiểu (Typesafe), hãy biến KHÓA (Key) thành Generic thay vì Giá Trị (Value).
**Lý do:** `Map<String, Object>` cho phép nhét mọi thứ vào Value, nhưng khi lấy ra phải Ép Kiểu (Mất an toàn). Mẫu thiết kế dưới đây giải quyết triệt để.

```java
// MẪU THIẾT KẾ KINH ĐIỂN CỦA SPRING BÊN DƯỚI LỚP VỎ
public class Favorites {
    // Key là Type Token (Class<?>). Value là Object trần.
    private Map<Class<?>, Object> favorites = new HashMap<>();

    // Cài vào: Khóa <T> đồng bộ với Giá Trị <T>
    public <T> void putFavorite(Class<T> type, T instance) {
        // Dùng cast để khóa an toàn tuyệt đối
        favorites.put(Objects.requireNonNull(type), type.cast(instance));
    }

    // Lấy ra: Trả về đúng kiểu T mà không cần người dùng tự Ép kiểu
    public <T> T getFavorite(Class<T> type) {
        return type.cast(favorites.get(type));
    }
}

// CÁCH SỬ DỤNG:
Favorites f = new Favorites();
f.putFavorite(String.class, "Java");
f.putFavorite(Integer.class, 100);

// Không cần ép kiểu!
String s = f.getFavorite(String.class);
Integer i = f.getFavorite(Integer.class);
```

## 8. Interview Questions

**1. [Kiến Trúc] Trong cuốn Effective Java, Joshua Bloch khuyên "Prefer lists to arrays". Tại sao?**
- **Mục đích:** Kiểm tra hiểu biết cốt lõi về cấu trúc dữ liệu.
- **Giải thích / Trả lời:** Mảng (Array) có tính Covariant (Hiệp biến - Mảng String là mảng con của mảng Object) và tính Reified (Kiểm tra kiểu lúc Runtime). Do đó bạn ném số vào mảng chữ, nó sẽ nổ `ArrayStoreException`. Generics có tính Invariant (Bất biến) và tính Erasured (Xóa kiểu lúc Compile-time). Nếu kết hợp mảng với Generics, lỗ hổng Type Erasure sẽ phá vỡ sự bảo vệ của mảng, sinh ra ClassCastException bí ẩn (Heap pollution). Dùng List bắt lỗi lúc Compile an toàn hơn rất nhiều.

**2. [Code Quality] Đánh giá đoạn code sau: `@SuppressWarnings("unchecked") public void doWork() { ... }` (Hàm có 1000 dòng code).**
- **Mục đích:** Kỹ năng Clean Code.
- **Giải thích / Trả lời:** Rất tồi tệ (Anti-pattern). Chú thích `SuppressWarnings` nên được đặt ở phạm vi (scope) hẹp nhất có thể, lý tưởng nhất là trên một biến cục bộ (Local variable). Đặt trên toàn bộ hàm 1000 dòng sẽ che khuất mọi cảnh báo thực sự khác (nếu có) phát sinh sau này, khiến hệ thống chôn vùi những lỗi tiềm ẩn.

**3. [Thực Chiến] Kỹ thuật "Typesafe Heterogeneous Container" hoạt động dựa trên nguyên lý nào?**
- **Mục đích:** Design Pattern nâng cao.
- **Giải thích / Trả lời:** Nó hoạt động bằng cách sử dụng `Class<T>` làm Khóa (Key) của một Map. Bản thân lớp `Class` trong Java cũng được Generic hóa. Nhờ đó, khi ta truyền `String.class` (có kiểu `Class<String>`) vào hàm `put`, tham số `<T>` của hàm sẽ bị khóa thành `String`. Sau đó, ta dùng hàm `Class.cast(Object)` để ép kiểu động một cách an toàn lúc Runtime trước khi trả về cho người dùng.

**4. [Bẫy] Nếu Raw Types là thảm họa, tại sao Java không cấm luôn nó trong các phiên bản mới (như Java 11, 17)?**
- **Mục đích:** Hiểu triết lý thiết kế ngôn ngữ.
- **Giải thích / Trả lời:** Khả năng tương thích ngược (Backward Compatibility) là tôn chỉ số 1 của Java. Trọng trách của JDK là đảm bảo những tập đoàn lớn sở hữu hàng triệu dòng code viết từ năm 1999 (trước khi có Generics) vẫn biên dịch và chạy tốt trên Java 21 mà không cần sửa đổi. Cấm Raw Type sẽ giết chết sự tương thích này. Dev phải tự có ý thức không dùng nó trong dự án mới.

**5. [Khái Niệm] Varargs (`...`) kết hợp với Generics có thực sự đáng sợ không? Có nên cấm dùng?**
- **Mục đích:** Đánh giá sự linh hoạt.
- **Giải thích / Trả lời:** Nó nguy hiểm vì gây Heap Pollution, NHƯNG lại cực kỳ hữu ích (Như hàm `Arrays.asList()`). Không nên cấm, mà hãy tuân thủ luật: Chỉ dùng nó nếu hàm của bạn CHỈ ĐỌC từ mảng varargs, không bao giờ để tham chiếu mảng lọt ra ngoài, và không sửa đổi nội dung mảng. Nếu thỏa mãn, hãy tự tin dán `@SafeVarargs`.

## 9. Exercises

- **Refactoring 1:** Mở một dự án cũ của bạn (hoặc tạo file mới). Viết một phương thức trả về `List` (Raw type) chứa 2 String. Viết một hàm khác nhận List đó, add số `10` vào, sau đó in ra. Thấy Compiler Warning nhưng vẫn chạy. Sửa lại mã bằng cách đổi sang `List<String>`, thấy Compiler nổ lỗi đỏ chót, từ đó sửa lỗi tận gốc.
- **Implementation:** Viết lại toàn bộ Lớp `Favorites` ở Mục 7. Chạy thử nghiệm. Thử cố tình nhét `f.putFavorite(String.class, 123)` và xem Compiler IDE báo lỗi thông minh như thế nào.
- **Refactoring 2:** Tìm hiểu mã nguồn của phương thức `java.util.Collections.emptyList()`. Quan sát cách Oracle sử dụng `@SuppressWarnings("unchecked")` để ép kiểu một hằng số mảng rỗng `EMPTY_LIST` thành một Generic List. Phân tích tại sao hành động ép kiểu này lại AN TOÀN 100% (Gợi ý: Mảng rỗng thì làm gì có dữ liệu mà sợ ô nhiễm).

## 10. References & Cross References
- **See Also:** [102-Heap-Pollution.md](102-Heap-Pollution.md), [98-PECS.md](98-PECS.md).
- **Prerequisites:** [Toàn bộ Module Generics].
- **Official Documentation:** "Effective Java" book by Joshua Bloch (Chapter 5: Generics).
