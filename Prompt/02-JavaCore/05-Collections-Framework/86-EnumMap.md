# EnumMap (`java.util.EnumMap<K extends Enum<K>, V>`)

> **Mức độ:** Cơ bản đến Trung cấp | **Phiên bản Java:** Java 5+ (tối ưu qua Java 8–21)

---

## 1. Tổng quan và bài toán cốt lõi

Trong ứng dụng thực tế, ta rất hay cần ánh xạ một tập hằng số `enum` cố định sang giá trị tương ứng (ví dụ: trạng thái đơn hàng sang mô tả, ngày trong tuần sang lịch làm việc, loại sự kiện sang bộ xử lý Strategy). Rất nhiều lập trình viên theo thói quen viết `new HashMap<OrderStatus, Handler>()` cho bài toán này.

Dù hoạt động đúng, `HashMap` cho key kiểu `enum` là một sự lãng phí đáng kể:
- Phải gọi `hashCode()`, tính toán chỉ mục bucket, tạo đối tượng `HashMap.Node<K, V>`, cấp phát mảng dư thừa theo load factor `0.75`, và xử lý nguy cơ đụng độ bucket.
- Trong khi đó, một `enum` tại thời điểm biên dịch/tải lớp đã có tập hằng số cố định và mỗi hằng số mang sẵn một chỉ số nguyên duy nhất tuần tự từ `0` đến `n - 1` qua `enumConst.ordinal()`.

`EnumMap` tận dụng triệt để đặc tính này để thay thế bảng băm bằng một **mảng phẳng đơn giản đánh chỉ mục trực tiếp theo `ordinal()`**, đạt hiệu năng truy xuất tiệm cận mảng thuần túy và cực kỳ tiết kiệm RAM.

---

## 2. Kiến trúc nội tại: Đánh chỉ mục trực tiếp theo `ordinal()`

Bên trong `EnumMap<K extends Enum<K>, V>`, dữ liệu được lưu trữ bằng ba trường cốt lõi gọn nhẹ:

```text
Enum Day { MON(0), TUE(1), WED(2), THU(3), FRI(4), SAT(5), SUN(6) }

keyType     = Day.class
keyUniverse = [MON, TUE, WED, THU, FRI, SAT, SUN]
vals[]      = [ "Đi làm", NULL_SENTINEL, null, "Họp", ... ]   (chiều dài cố định = 7)
index       =  0          1              2     3   ...
```

1. **`Class<K> keyType`:** Dùng kiểm tra kiểu lúc thực thi (`typeCheck`) để bảo đảm an toàn kiểu ngay cả khi truyền raw type.
2. **`K[] keyUniverse`:** Mảng tất cả các hằng số của `enum` (lấy qua `SharedSecrets` / `getEnumConstants()`).
3. **`Object[] vals`:** Mảng lưu giá trị có chiều dài **đúng bằng số lượng hằng số của enum**. Không có hàm băm, không có va chạm bucket, không có resize, không có wrapper `Node<K, V>`.
4. **Mặt nạ giá trị `null` (`NULL` sentinel):** Vì `EnumMap` **cho phép value là `null`** nhưng cũng phải phân biệt "chưa gán key vào map" (`vals[i] == null`) với "key đã gán và giá trị thực tế là `null`" (`vals[i] == NULL_OBJECT`), JDK dùng một đối tượng canh gác tĩnh `private static final Object NULL = new Object()` cùng cặp hàm `maskNull(value)` và `unmaskNull(val)`.

---

## 3. Khởi tạo và thao tác API

### 3.1. Khởi tạo (Bắt buộc cung cấp Class Token hoặc `EnumMap`/`Map` nguồn)

```java
import java.util.EnumMap;
import java.util.Map;

enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

// 1. Truyền Class<?> token tường minh (phổ biến nhất)
EnumMap<Day, String> schedule = new EnumMap<>(Day.class);

// 2. Tạo bản sao từ một EnumMap khác (kế thừa sẵn keyType và toàn bộ mảng vals)
EnumMap<Day, String> copySchedule = new EnumMap<>(schedule);

// 3. Tạo từ Map thường có ít nhất 1 phần tử (tự suy diễn keyType từ phần tử đầu tiên)
Map<Day, String> rawMap = Map.of(Day.MON, "Planning", Day.FRI, "Retro");
EnumMap<Day, String> fromMap = new EnumMap<>(rawMap);
```

### 3.2. Các thao tác CRUD và thứ tự duyệt

```java
schedule.put(Day.FRI, "Tổng kết tuần");
schedule.put(Day.MON, "Khởi động");
schedule.put(Day.WED, null); // Hợp lệ: được mask thành NULL sentinel nội bộ

String wedPlan = schedule.get(Day.WED);        // Trả về null
boolean hasWed = schedule.containsKey(Day.WED); // Trả về true (vì vals[2] != null)
boolean hasTue = schedule.containsKey(Day.TUE); // Trả về false (vì vals[1] == null)

// Thứ tự duyệt luôn theo thứ tự khai báo trong enum (MON -> WED -> FRI),
// hoàn toàn không phụ thuộc thứ tự gọi put()!
for (Map.Entry<Day, String> entry : schedule.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

---

## 4. So sánh `EnumMap` vs `HashMap<Enum, V>` vs `TreeMap<Enum, V>`

| Tiêu chí | `EnumMap` | `HashMap<MyEnum, V>` | `TreeMap<MyEnum, V>` |
| :--- | :--- | :--- | :--- |
| **Cấu trúc nội bộ** | Mảng phẳng `Object[universe.length]` | Mảng bucket + `Node<K, V>` | Cây đỏ-đen `Entry<K, V>` |
| **Độ phức tạp `get`/`put`** | $O(1)$ thực sự (truy cập mảng trực tiếp) | $O(1)$ trung bình (tính hash + đối chiếu bucket) | $O(\log N)$ |
| **Đụng độ băm (Collision)** | Không bao giờ xảy ra | Có thể xảy ra | Không dùng băm |
| **Bộ nhớ tiêu thụ** | Rất nhỏ (1 mảng `Object[]` kích thước cố định) | Lớn hơn (load factor 0.75 + object `Node` cho mỗi entry) | Lớn (mỗi entry một node cây) |
| **Thứ tự duyệt** | Thứ tự khai báo hằng số `enum` (`ordinal`) | Không đảm bảo thứ tự | Thứ tự khai báo `enum` (theo `Enum.compareTo`) |
| **Cho phép `null`** | Cấm Key `null`, cho phép Value `null` | Cho phép cả Key và Value `null` | Cấm Key `null`, cho phép Value `null` |
| **An toàn đa luồng** | Không (bọc ngoài nếu cần đồng bộ, hoặc copy immutable) | Không | Không |

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Vì sao `EnumMap` có hiệu năng vượt trội và không bao giờ gặp xung đột băm so với `HashMap`?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về cấu trúc nội bộ gắn liền với tính chất đặc thù của kiểu dữ liệu `enum`.
- **Giải thích / Trả lời:** Mọi hằng số `enum` đều được gán sẵn chỉ số `ordinal()` duy nhất liên tiếp từ `0` đến `N - 1`. `EnumMap` dùng trực tiếp `key.ordinal()` làm chỉ mục truy cập mảng `vals[ordinal]`. Nhờ ánh xạ 1–1 hoàn hảo này (perfect hash), không cần tính toán `hashCode()`, không có bước thăm dò hay duyệt danh sách/cây trong bucket, cũng không cần tạo thêm wrapper `Node<K, V>`.
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `EnumMap` cũng dùng bảng băm nhưng hàm băm viết khéo hơn nên ít đụng độ.
- **Điểm cộng:** Nhấn mạnh luôn tính định kích thước sẵn (`vals.length == keyUniverse.length`), hoàn toàn loại bỏ thao tác `resize()` / `rehash()` tốn kém trong suốt vòng đời map.

### Câu hỏi 2: Khi nào nên dùng `EnumMap` và khi nào có thể cân nhắc giải pháp khác nếu cần an toàn đa luồng?
- **Mục đích của câu hỏi:** Kiểm tra tư duy lựa chọn cấu trúc dữ liệu theo ngữ cảnh đồng thời và tính bất biến.
- **Giải thích / Trả lời:** Với bài toán ánh xạ cấu hình hoặc Strategy Map cho `enum`:
  - Nếu bản đồ được khởi tạo một lần lúc startup và chỉ đọc (read-only), dùng `new EnumMap<>(MyEnum.class)` nạp dữ liệu xong rồi bọc bằng `Collections.unmodifiableMap(...)` (lưu ý `EnumMap` cũng không tạo overhead lớn) hoặc giữ mảng bất biến. Việc đọc đồng thời trên `EnumMap` không bao giờ thay đổi sau khi xuất bản an toàn (safe publication) là hoàn toàn ổn định và nhanh hơn `ConcurrentHashMap`.
  - Nếu cần cập nhật liên tục từ nhiều luồng sau khi khởi tạo, `EnumMap` không an toàn đa luồng (thậm chí không hỗ trợ atomic `computeIfAbsent` đồng thời), lúc đó cần dùng `ConcurrentHashMap` hoặc bọc đồng bộ hóa phù hợp.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `ConcurrentHashMap` cho mọi bảng tra cứu `enum` tĩnh chỉ đọc dù không có thao tác ghi sau startup, hoặc ngược lại chia sẻ `EnumMap` đang bị chỉnh sửa qua lại giữa nhiều luồng.
- **Điểm cộng:** Hiểu rằng không nên lấy một công thức tĩnh áp đặt mà cần đánh giá tỉ lệ đọc/ghi và tính cố định của bộ khóa.

### Câu hỏi 3: Tại sao `EnumMap` cấm Key `null` nhưng lại cho phép Value `null`, và cơ chế phân biệt giữa "key không có" với "value là `null`" hoạt động thế nào?
- **Mục đích của câu hỏi:** Kiểm tra sự nắm rõ cơ chế Sentinel Object bên trong JDK.
- **Giải thích / Trả lời:** Key `null` không có `ordinal()` để đánh chỉ mục vào mảng `vals`, nên các thao tác với key `null` trong `put`/`remove` ném `NullPointerException` (trong khi `get(null)` hoặc `containsKey(null)` trả về `null`/`false` theo quy ước đọc an toàn của `EnumMap`). Với Value, mảng `vals` mặc định toàn `null` biểu thị các key chưa có trong map; nếu lưu trực tiếp `null` vào `vals[i]`, ta sẽ không phân biệt được `containsKey(k)` là `true` hay `false`. Vì vậy `EnumMap` dùng hằng số `NULL = new Object()` làm sentinel: khi `put(k, null)` nó lưu `vals[k.ordinal()] = NULL`, tăng `size`; khi `get(k)` hoặc `containsKey(k)` nó giải mã `NULL` trả về `null` cho người gọi nhưng vẫn biết key tồn tại.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `EnumMap` cấm cả Value `null` giống như `ConcurrentHashMap`.
- **Điểm cộng:** Nhận xét thêm chi tiết tinh tế: `containsKey(null)` trả về `false` chứ không ném NPE, khác với `put(null, v)` ném NPE.

### Câu hỏi 4: Thứ tự các phần tử khi duyệt `keySet()` hoặc `entrySet()` của `EnumMap` tuân theo quy tắc nào?
- **Mục đích của câu hỏi:** Kiểm tra sự nắm vững hợp đồng lặp của `EnumMap`.
- **Giải thích / Trả lời:** Các phần tử luôn được duyệt theo **thứ tự tự nhiên của enum** — chính là thứ tự các hằng số được khai báo trong định nghĩa `enum` (tương ứng `ordinal` từ `0` đến `N - 1`), hoàn toàn độc lập với thứ tự ta gọi `put()`. Điều này có được tự nhiên vì `EnumMapIterator` đơn giản quét chỉ mục `index` tăng dần từ `0` đến `vals.length - 1` và bỏ qua các slot có `vals[index] == null`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ nó giữ thứ tự chèn như `LinkedHashMap` hoặc ngẫu nhiên như `HashMap`.
- **Điểm cộng:** Chỉ ra chi phí duyệt qua toàn bộ `EnumMap` tỉ lệ với số lượng hằng số của `enum` (`vals.length`) chứ không chỉ số phần tử đang hiện diện (`size`), rất nhỏ với enum thực tế nhưng cần biết về mặt nguyên lý.

### Câu hỏi 5: Tại sao khi khởi tạo `new EnumMap<>(Day.class)` ta bắt buộc phải truyền `Day.class` dù đã khai báo generic `<Day, String>`?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về **Type Erasure** (xóa kiểu Generic) trong Java và cách vượt qua bằng Class Token.
- **Giải thích / Trả lời:** Do cơ chế Type Erasure, thông tin kiểu `<Day, String>` bị trình biên dịch xóa tại runtime; hàm tạo `EnumMap` chỉ thấy kiểu thô `EnumMap()`. Tuy nhiên, để cấp phát sẵn mảng `vals = new Object[keyUniverse.length]` và gán `keyUniverse = getKeyUniverse(keyType)` ngay khi khởi tạo (ngay cả lúc map còn rỗng chưa có phần tử nào), `EnumMap` bắt buộc phải biết lớp `enum` cụ thể qua đối tượng `Class<K>` truyền vào (gọi là Type Token pattern).
- **Sai lầm hay gặp (Điểm trừ):** Trả lời chung chung "do cú pháp Java bắt buộc vậy" mà không nhắc tới Type Erasure và nhu cầu biết chiều dài `keyUniverse` ngay lúc khởi tạo.
- **Điểm cộng:** Liên hệ tới trường hợp đặc biệt `new EnumMap<>(Map<K, ? extends V> m)`: nếu truyền vào một `Map` thường (không phải `EnumMap`) và map đó đang rỗng, constructor sẽ ném `IllegalArgumentException` vì không còn khóa nào để suy diễn ra `Class<K>` tại runtime!

---

## 6. Bài tập thực hành (Exercises)

1. **Strategy Pattern kết hợp `EnumMap`:** Xây dựng `enum PaymentMethod { CARD, MOMO, BANK_TRANSFER }` và một `EnumMap<PaymentMethod, PaymentProcessor>` để ánh xạ từng phương thức thanh toán tới bộ xử lý riêng, bọc qua `Collections.unmodifiableMap` khi khởi tạo xong.
2. **Đếm số lượng theo trạng thái (State Aggregation):** Cho danh sách 100.000 đơn hàng thuộc 5 `OrderStatus`. Sử dụng `EnumMap<OrderStatus, Long>` kết hợp `merge()` để thống kê tổng số đơn theo từng trạng thái, sau đó in kết quả và xác nhận thứ tự in khớp chính xác với thứ tự khai báo trong `enum`.
3. **Thí nghiệm `EnumMap(Map)` với Map rỗng:** Viết thử `new EnumMap<>(new HashMap<Day, String>())` và quan sát ngoại lệ runtime phát sinh, từ đó giải thích nguyên nhân gắn với Type Erasure.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class EnumMap<K,V>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumMap.html)
- Xem thêm: [Collection Interface](56-Collection.md), [HashMap](71-HashMap.md), [Collections Utility](87-Collections-Utility.md)
