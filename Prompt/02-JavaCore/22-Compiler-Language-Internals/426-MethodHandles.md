```yaml
Difficulty: Hard
Prerequisites:
  - 146-Reflection
  - 425-invokedynamic
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: High (Nếu viết Framework siêu tốc độ)
Java Version:
  - Java 7+
```

# 426 - Phiên Bản Nâng Cấp Của Reflection (MethodHandles) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Reflection (`java.lang.reflect.Method`) (Bài 146) là một công cụ mạnh mẽ nhưng cũng là "Tội đồ hiệu năng" của Java. Khi bạn gọi `method.invoke(obj)`, JVM phải trải qua vô số bước kiểm tra mệt mỏi: Kiểm tra quyền truy cập (public/private), kiểm tra kiểu tham số, bọc/mở gói (autoboxing) tham số. Việc này diễn ra trên **MỖI LẦN GỌI HÀM**, làm Reflection chậm hơn hàm gọi trực tiếp từ 2-5 lần, và JIT Compiler không thể Inlining nó được.

Để hỗ trợ lệnh `invokedynamic`, Java 7 ra mắt API **`java.lang.invoke.MethodHandles`**. Nó được mệnh danh là **"Reflection với tốc độ ánh sáng"**.

Kết thúc bài học, bạn sẽ hiểu cấu tạo của MethodHandle, và sự khác biệt về triết lý Thiết kế Access Control giữa Reflection và MethodHandle.

---

## 2. MethodHandle Là Gì?

`MethodHandle` là một đối tượng ĐẠI DIỆN TRỰC TIẾP (Direct reference) cho một phương thức, một constructor, hoặc một biến (field) ở cấp độ Máy ảo JVM.
Nó giống như một con trỏ hàm (Function Pointer) trong C/C++.

**Cách tạo và gọi một MethodHandle:**
```java
import java.lang.invoke.*;

public class Demo {
    public void sayHello(String name) { System.out.println("Hello " + name); }

    public static void main(String[] args) throws Throwable {
        // 1. Tạo Lookup (Chìa khóa bảo mật)
        MethodHandles.Lookup lookup = MethodHandles.lookup();

        // 2. Định nghĩa Kiểu hàm (MethodType): (String) -> void
        MethodType mt = MethodType.methodType(void.class, String.class);

        // 3. Tìm MethodHandle (Chỉ tốn chi phí 1 lần duy nhất)
        MethodHandle mh = lookup.findVirtual(Demo.class, "sayHello", mt);

        // 4. Gọi hàm (Siêu tốc độ!)
        Demo obj = new Demo();
        mh.invokeExact(obj, "Lucky"); // Tham số đầu tiên phải là "this" (obj)
    }
}
```

---

## 3. Khác Biệt Sống Còn: Access Control (Kiểm soát truy cập)

Sự khác biệt lớn nhất giữa Reflection và MethodHandle không nằm ở cú pháp, mà nằm ở **Thời điểm kiểm tra quyền truy cập (Access Control Check)**.

**Với Reflection (Chậm & Không an toàn):**
Khi bạn tạo ra một cái `Method` object đại diện cho một hàm `private` của lớp `A`. Bạn có thể tuồn cái `Method` object đó cho một thằng `B` (Nằm ở một project khác, tít xa bên kia đại dương). 
Thằng `B` chỉ cần gọi `method.setAccessible(true)` là bẻ khóa thành công, nó tha hồ gọi hàm private đó.
Vì rủi ro này, MỖI LẦN `B` gọi `method.invoke()`, JVM phải DỪNG LẠI KIỂM TRA xem `B` có quyền không, biến tham số có đúng không.

**Với MethodHandles (Nhanh & An toàn tuyệt đối):**
Khi bạn gọi `MethodHandles.lookup()`, hệ thống sẽ trả về một cái **Chìa khóa (Lookup)** mang TẤT CẢ quyền truy cập của CHÍNH CÁI CLASS ĐANG ĐỨNG ĐÓ (Ví dụ là class `A`).
Lúc `A` dùng Chìa khóa này để rèn ra một cái **MethodHandle (Thanh Gươm)**, JVM kiểm tra quyền MỘT LẦN DUY NHẤT. "À, mày là A, mày được quyền đúc gươm gọi hàm private của A".
Khi thanh gươm (MethodHandle) đã đúc xong, nó ĐÃ THẤM ĐẪM QUYỀN TRUY CẬP TRONG MÌNH. Lúc này, `A` có đem thanh gươm đó đưa cho thằng `B` (Mọi lúc, mọi nơi), thằng `B` CỨ THẾ MÀ CHÉM (gọi hàm `invokeExact`). JVM KHÔNG CẦN KIỂM TRA LẠI LẦN 2, vì nó tin tưởng thằng đúc ra thanh gươm này.

**Kết luận:** Nhờ kiểm tra quyền 1 lần duy nhất lúc Khởi tạo (Lookup phase), hàm `invokeExact` chạy với tốc độ kinh hoàng, và JIT Compiler dễ dàng Inlining (Nội tuyến) nó y như một lời gọi hàm tĩnh!

---

## 4. Tại Sao Phải Dùng Lệnh Đặc Biệt Của JVM?

Nếu bạn nhìn vào hàm `invokeExact` trong thư viện JDK, bạn sẽ rụng rời:
```java
// Mã nguồn bên trong JDK (Chỉ chứa duy nhất 1 dòng văng lỗi???)
public final native @PolymorphicSignature Object invokeExact(Object... args) throws Throwable {
    throw new UnsupportedOperationException();
}
```

Tất nhiên hàm này KHÔNG chạy mã nguồn đó. Khởi đầu của từ khóa `@PolymorphicSignature` báo cho trình biên dịch `javac` và JVM biết: *"Ê, đây là ma thuật của tao. Tụi mày cấm được check kiểu tham số lúc compile, và cấm văng lỗi NoSuchMethod"*.
Khi JVM chạy lệnh `mh.invokeExact(a, b)`, JVM không dùng lệnh `invokevirtual` bình thường. Nó có những đường đi tắt (Intrinsics / Assembly code) nhúng sâu dưới đáy C++ để đâm thẳng vào địa chỉ bộ nhớ của hàm cần gọi.

---

## 5. Ứng Dụng Thực Tế

1. **invokedynamic (INDY):** Như đã học ở Bài 425, cấu trúc `CallSite` bắt buộc phải trả về một `MethodHandle`.
2. **Log4j2 / Frameworks:** Rất nhiều Framework tốc độ cao đang chuyển từ việc sinh mã CGLIB/Reflection sang dùng MethodHandles để gọi hàm động.
3. **Java 9+ VarHandles:** Phiên bản nâng cấp của `Unsafe` (Để thao tác trực tiếp lên bộ nhớ RAM/Con trỏ), hoạt động dựa trên cơ chế MethodHandle để đảm bảo tốc độ và độ an toàn.

---

## 6. Interview Questions

**1. [Hiệu Năng] Tôi vừa thử nghiệm vòng lặp `for` 1 triệu lần. Tôi thấy `MethodHandle.invoke()` CHẬM HƠN đáng kể so với Reflection `Method.invoke()`. Chẳng phải MethodHandle được quảng cáo là "Tốc độ ánh sáng" sao? Tại sao kết quả benchmark của tôi lại ngược lại?**
- **Giải thích**: 
Cái bẫy này (Pitfall) đã hạ gục vô số lập trình viên khi đo Benchmark!
Nguyên nhân nằm ở biến lưu trữ MethodHandle. Nếu bạn gán MethodHandle vào một biến Local hoặc biến Field bình thường:
```java
MethodHandle mh = ...; // Biến cục bộ
mh.invokeExact();
```
JIT Compiler không dám Inlining vì biến `mh` có thể bị thay đổi giá trị (Mutable). Nếu không Inlining, chi phí Overhead của cái Class MethodHandle còn NẶNG HƠN cả Reflection đã được C2 tối ưu (Reflection Inflation).
**ĐỂ ĐẠT TỐC ĐỘ ÁNH SÁNG:** Cái biến MethodHandle ĐÓ BẮT BUỘC phải được gán chữ `static final`!
```java
static final MethodHandle MH = ...; 
```
Khi JIT thấy `static final`, nó coi biến này là HẰNG SỐ (Constant Fold). Nó rã toàn bộ cấu trúc MethodHandle và nhúng thẳng hàm đích vào vòng lặp của bạn. Lúc này, tốc độ của nó là tuyệt đối, bằng 100% tốc độ gọi trực tiếp.

---

## 7. References & Cross References
- **See Also**: [146-Reflection.md](../09-Reflection-and-Dynamic/146-Reflection.md), [425-invokedynamic.md](425-invokedynamic.md).
- **Concept**: MethodHandle, MethodType, Lookup, @PolymorphicSignature, Reflection vs MethodHandle.
