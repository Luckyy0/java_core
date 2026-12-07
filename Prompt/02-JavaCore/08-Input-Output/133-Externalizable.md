```yaml
Difficulty: Expert
Prerequisites:
  - 132-Serializable
  - 129-Data-Streams
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Câu hỏi phân biệt với Serializable rất phổ biến)
Production Importance: Medium (Hữu ích khi cần kiểm soát hoàn toàn định dạng nhị phân và giảm metadata)
Java Version:
  - Java 1.1+
```

# 133 - Tự quản lý tuần tự hóa (`java.io.Externalizable`)

## 1. Mục tiêu học tập (Learning Objective)

Cơ chế mặc định của `Serializable` dựa vào Reflection để tự động phân tích cấu trúc lớp và ghi kèm rất nhiều siêu dữ liệu (tên lớp, mô tả từng trường, phân cấp kế thừa), khiến kích thước dữ liệu phình to và tốc độ tuần tự hóa bị chậm đáng kể trong các hệ thống nhạy cảm về độ trễ hoặc băng thông.

Giao diện `java.io.Externalizable` trao lại **toàn quyền kiểm soát luồng byte nhị phân** cho lập trình viên. Sau bài học này, bạn sẽ nắm được:
- Hợp đồng `writeExternal` và `readExternal` cùng lợi ích giảm kích thước payload.
- Yêu cầu bắt buộc về `public` no-arg constructor khi khôi phục đối tượng `Externalizable`.
- Ảnh hưởng thực tế lên từ khóa `transient`, `serialVersionUID`, và thứ tự đọc/ghi nhị phân.

---

## 2. Cấu trúc của giao diện `Externalizable`

`Externalizable` kế thừa từ `Serializable`, nhưng không phải là Marker Interface mà bắt buộc lớp triển khai phải ghi đè 2 phương thức sau:

```java
public interface Externalizable extends Serializable {
    void writeExternal(ObjectOutput out) throws IOException;
    void readExternal(ObjectInput in) throws IOException, ClassNotFoundException;
}
```

Khi `ObjectOutputStream` gặp đối tượng `Externalizable`, nó không tự dùng Reflection quét trường nữa mà chỉ ghi thông tin định danh lớp, rồi ủy quyền hoàn toàn việc tuần tự hóa các trường cho `writeExternal(...)`.

---

## 3. Triển khai thực tế

```java
import java.io.Externalizable;
import java.io.IOException;
import java.io.ObjectInput;
import java.io.ObjectOutput;

public class FastUser implements Externalizable {
    private static final long serialVersionUID = 1L;

    private int id;
    private String name;
    private String internalCacheNote; // Không muốn ghi xuống đĩa

    // BẮT BUỘC phải là PUBLIC no-arg constructor!
    public FastUser() {
    }

    public FastUser(int id, String name, String internalCacheNote) {
        this.id = id;
        this.name = name;
        this.internalCacheNote = internalCacheNote;
    }

    @Override
    public void writeExternal(ObjectOutput out) throws IOException {
        // Tự chọn trường và thứ tự ghi nhị phân tối giản
        out.writeInt(id);
        out.writeUTF(name != null ? name : "");
        // Bỏ qua hoàn toàn internalCacheNote
    }

    @Override
    public void readExternal(ObjectInput in) throws IOException {
        // BẮT BUỘC đọc đúng chính xác thứ tự đã ghi ở writeExternal
        this.id = in.readInt();
        this.name = in.readUTF();
    }
}
```

**Lợi ích đạt được:**
- Dữ liệu trường không bị bọc kèm mô tả tên trường như `Serializable` mặc định, giúp dung lượng tệp/gói tin giảm mạnh.
- Không tốn chi phí Reflection duyệt cây phân cấp các trường tại runtime.

---

## 4. Quy tắc `public` no-arg constructor và số phận của `transient`

### 4.1. Khác biệt vòng đời khôi phục đối tượng

- **Với `Serializable`:** `ObjectInputStream` cấp phát bộ nhớ cấp thấp mà **không gọi** constructor của chính lớp `Serializable` (chỉ gọi no-arg constructor của lớp cha đầu tiên không `Serializable`).
- **Với `Externalizable`:** `ObjectInputStream` **bắt buộc gọi constructor không tham số có tầm nhìn `public`** của chính lớp đó để tạo một thực thể nền hợp lệ trước, sau đó mới gọi `readExternal(in)` trên thực thể vừa tạo để nạp dữ liệu vào các trường. Nếu lớp thiếu constructor này (hoặc đặt là `private`/`protected`), JVM lập tức ném **`InvalidClassException: no valid constructor`**.

### 4.2. Từ khóa `transient` không còn tác dụng tự động

Khi triển khai `Externalizable`, mọi quyết định trường nào được ghi và trường nào bị bỏ qua nằm hoàn toàn trong code của `writeExternal()`. Từ khóa `transient` bị cơ chế mặc định bỏ qua (trừ khi lập trình viên tự kiểm tra thủ công, vốn không cần thiết vì chỉ cần không ghi trường đó trong `writeExternal`).

---

## 5. So sánh `Serializable` và `Externalizable`

| Tiêu chí | `Serializable` | `Externalizable` |
| :--- | :--- | :--- |
| **Bản chất giao diện** | Marker Interface (trống) | Interface gồm 2 phương thức `writeExternal` / `readExternal` |
| **Trách nhiệm thực thi** | JVM tự xử lý qua Reflection (hoặc `writeObject`/`readObject` tùy chỉnh) | Lập trình viên tự viết toàn bộ logic đọc/ghi |
| **Kích thước dữ liệu** | Lớn (chứa mô tả đầy đủ các trường & phả hệ) | Gọn nhẹ (chỉ lưu định danh lớp + dữ liệu thô tự chọn) |
| **Tốc độ tuần tự hóa** | Chậm hơn do Reflection và xử lý metadata | Nhanh hơn rõ rệt khi ghi nhị phân trực tiếp |
| **Yêu cầu Constructor** | Không cần no-arg constructor trên lớp `Serializable` | Bắt buộc có **`public` no-arg constructor** |
| **Từ khóa `transient`** | Tự động bỏ qua trường `transient` | Không có tác dụng; tự loại trừ trong `writeExternal` |
| **Kế thừa lớp cha** | Tự động tuần tự hóa trường của lớp cha nếu cha cũng `Serializable` | Lớp con phải tự gọi `super.writeExternal` / `super.readExternal` nếu cần lưu phần của cha |

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Sự khác biệt cốt lõi nhất giữa `Serializable` và `Externalizable` là gì?
- **Mục đích của câu hỏi:** Đánh giá khả năng nắm vững hai cơ chế tuần tự hóa chuẩn trong `java.io`.
- **Giải thích / Trả lời:** `Serializable` là Marker Interface trao toàn quyền cho JVM tự động duyệt đối tượng bằng Reflection, đổi lại dữ liệu nhiều metadata và chậm hơn. `Externalizable` kế thừa `Serializable` nhưng bắt buộc lập trình viên tự cài đặt `writeExternal` và `readExternal`, giúp loại bỏ metadata thừa của từng trường, kiểm soát thứ tự/nén dữ liệu, và cải thiện tốc độ đáng kể trong các hệ thống cần thông lượng cao (hoặc khi dùng với custom protocol như Kryo/Protobuf trước khi thay hẳn Java Serialization).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `Externalizable` không hề kế thừa `Serializable` hoặc dùng chung được mà không cần giữ thứ tự trường.
- **Điểm cộng:** Chỉ ra rằng ngay cả trong ứng dụng hiện đại, với bài toán hiệu năng cực cao giữa các tiến trình, ta thường ưu tiên Protobuf, Avro, FlatBuffers hoặc Kryo thay vì duy trì binary compatibility bằng tay với `Externalizable`.

### Câu hỏi 2: Vì sao `Externalizable` bắt buộc lớp triển khai phải có `public` no-arg constructor, còn `Serializable` thì không?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về luồng khôi phục thực thể bên trong `ObjectInputStream`.
- **Giải thích / Trả lời:** Với `Serializable`, `ObjectInputStream` tạo thực thể trực tiếp bằng cơ chế cấp phát nội bộ của JVM rồi điền giá trị vào từng trường qua Reflection, bỏ qua constructor của các lớp `Serializable`. Ngược lại, với `Externalizable`, vì lập trình viên tự viết phương thức thành viên `readExternal()` trên đối tượng, `ObjectInputStream` phải khởi tạo sẵn một đối tượng sống bằng cách gọi **`public` no-arg constructor** thông qua Reflection trước, rồi mới gọi `obj.readExternal(in)` để người dùng tự đổ dữ liệu vào. Thiếu constructor này hoặc để phạm vi `protected`/`private` sẽ gây `InvalidClassException`.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời sai phạm vi truy cập cho phép (cho rằng `protected` hay `package-private` cũng đủ như trường hợp lớp cha của `Serializable` — thực tế với `Externalizable`, `ObjectInputStream` yêu cầu **bắt buộc `public`**!).
- **Điểm cộng:** Lưu ý thêm với lớp kế thừa một lớp cha cũng `Externalizable`: trong `writeExternal`/`readExternal` của lớp con phải chủ động gọi `super.writeExternal(out)` và `super.readExternal(in)`, nếu không các trường lớp cha sẽ bị mất!

### Câu hỏi 3: Điều gì xảy ra nếu trong `writeExternal` ghi `out.writeUTF(name)` trước `out.writeInt(id)`, nhưng trong `readExternal` lại gọi `in.readInt()` trước `in.readUTF()`?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực hành khi thao tác với luồng nhị phân thô (`ObjectOutput` / `ObjectInput`).
- **Giải thích / Trả lời:** Trình biên dịch không thể kiểm tra lỗi này lúc compile. Tại runtime, luồng byte chỉ là một chuỗi nhị phân liên tiếp không tự mô tả tên trường: `in.readInt()` sẽ đọc nhầm 4 byte đầu tiên (bao gồm 2 byte độ dài UTF-8 của `writeUTF` và 2 byte ký tự đầu của `name`), chuyển đổi thành một con số nguyên sai lệch hoàn toàn; sau đó `in.readUTF()` đọc phần byte còn lại dẫn tới sai dữ liệu âm thầm (silent data corruption) hoặc `UTFDataFormatException` / `EOFException`. Lập trình viên phải bảo đảm thứ tự đọc khớp 100% với thứ tự ghi.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng `ObjectInput` tự đối chiếu theo tên biến hoặc kiểu dữ liệu như JSON/XML.
- **Điểm cộng:** Đề xuất cách đánh số phiên bản schema đầu luồng (`out.writeByte(VERSION)`) ngay trong `writeExternal` để có thể nâng cấp tương thích ngược an toàn khi lớp thay đổi trường trong tương lai.

### Câu hỏi 4: Một lớp `Serializable` có cài đặt `private void writeObject` và `private void readObject` tùy chỉnh có đạt được kích thước và tốc độ tương đương `Externalizable` không?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết sâu về chi phí khung metadata của `ObjectOutputStream`.
- **Giải thích / Trả lời:** Rất gần nhưng vẫn có khác biệt nhỏ về khởi tạo và mô tả lớp. Khi dùng `writeObject`/`readObject` trên `Serializable`, JVM vẫn ghi đầy đủ bản mô tả lớp (`ObjectStreamClass` gồm tên các trường non-transient trừ khi dùng `defaultWriteObject` cẩn thận, hoặc ít nhất mô tả cấu trúc class) nếu lớp có các trường mặc định, trừ phi đánh dấu hết trường là `transient` và tự ghi hoàn toàn. Tuy vậy với `Serializable`, bạn tránh được ràng buộc phải phơi bày `public` no-arg constructor (giữ được các `final` field hoặc validation tốt hơn khi tự kiểm soát trong `readObject`), trong khi `Externalizable` ép buộc các trường có thể gán lại trong `readExternal` (không thể gán cho biến `final`!).
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `Externalizable` vẫn gán được trực tiếp vào trường `private final` trong `readExternal()` (không thể, vì `readExternal` là phương thức bình thường được gọi *sau* constructor!).
- **Điểm cộng:** Chỉ rõ đánh đổi then chốt giữa `final`/bất biến và `Externalizable`: các trường được khôi phục trong `readExternal` không thể khai báo `final`.

### Câu hỏi 5: Nếu giữ `Externalizable` trong ứng dụng cần nhận dữ liệu qua mạng từ nguồn bên ngoài, cần phòng vệ rủi ro gì?
- **Mục đích của câu hỏi:** Kiểm tra nhận thức bảo mật Deserialization (không chỉ dừng ở tốc độ).
- **Giải thích / Trả lời:** Trước khi `readExternal` kịp chạy, attacker vẫn có thể gửi tên một lớp nguy hiểm khác có sẵn trên classpath để gây tấn công gadget chain ngay trong quá trình giải mã cấu trúc đối tượng, hoặc gửi độ dài mảng/chuỗi khổng lồ khiến `readExternal` cấp phát bộ nhớ gây OutOfMemoryError (DoS). Vì vậy luôn phải áp dụng `ObjectInputFilter` (Java 9+/17+) để whitelist lớp được phép giải mã và kiểm tra biên kích thước (`in.readInt()` giới hạn độ dài tối đa trước khi cấp phát mảng) trong `readExternal`.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ dùng `Externalizable` tự viết code thì hoàn toàn miễn nhiễm với lỗ hổng Java Deserialization.
- **Điểm cộng:** Biết khuyến nghị chuẩn trong kiến trúc microservice hiện đại: chỉ dùng Java Serialization/Externalizable ở lớp hạ tầng nội bộ tin cậy cao hoặc thay bằng định dạng an toàn không thực thi mã tùy ý (JSON, Protobuf).

---

## 7. Bài tập thực hành (Exercises)

1. **So sánh kích thước và thời gian (`Serializable` vs `Externalizable`):**
   - Tạo lớp `SlowData implements Serializable` và `FastData implements Externalizable` cùng có `long id` và `String payload`.
   - Ghi 100.000 thực thể của mỗi loại ra tệp `slow.ser` và `fast.ser` (sử dụng `System.nanoTime()` với một lượt warm-up ngắn trước khi đo để giảm nhiễu JIT). So sánh dung lượng tệp trên đĩa và thời gian thực thi.
2. **Thử nghiệm bẫy `public` no-arg constructor:** Đổi constructor `FastData()` từ `public` sang `protected` hoặc xóa bỏ nó, sau đó chạy bước đọc `ObjectInputStream.readObject()` để quan sát `InvalidClassException`.
3. **Thử nghiệm kế thừa `Externalizable`:** Tạo `BaseEntity implements Externalizable` và `OrderEntity extends BaseEntity`, cố ý quên gọi `super.writeExternal(out)` để quan sát dữ liệu lớp cha bị mất, sau đó bổ sung đầy đủ để khắc phục.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Externalizable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Externalizable.html)
- Xem thêm: [Serializable](132-Serializable.md), [Serialization Internals](131-Serialization-Internals.md), [Data Streams](129-Data-Streams.md)
