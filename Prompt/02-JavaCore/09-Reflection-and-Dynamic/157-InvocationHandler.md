```yaml
Difficulty: Medium
Prerequisites:
  - 156-Dynamic-Proxy
  - 149-Method-API
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Đi sâu vào chi tiết bẫy đệ quy vô hạn)
Production Importance: High (Viết ruột của bộ lọc Proxy)
Java Version:
  - Java 1.3
```

# 157 - Bộ não xử lý trung tâm (InvocationHandler API) (Bản bách khoa toàn thư)

## 1. Learning Objective (Mục tiêu học tập)
Ở bài trước, ta biết Dynamic Proxy đứng ra nhận mọi lời gọi hàm của client. Nhưng bản thân Proxy không tự biết phải xử lý như thế nào. Khi client gọi hàm `chuyenTien()`, Proxy không tự thực thi mà sẽ chuyển tiếp yêu cầu đến **bộ xử lý đứng sau nó**.
Bộ xử lý đó chính là **`java.lang.reflect.InvocationHandler`**.
Kết thúc bài học, bạn sẽ hiểu rõ cách xử lý tham số đầu vào của hàm `invoke`, nắm vững cách trích xuất thông tin phương thức, và đặc biệt là cách tránh lỗi đệ quy vô hạn (Infinite Recursion) mà nhiều lập trình viên mắc phải khi sử dụng API này.

## 2. Giải mã giao diện trung tâm (`invoke`)

Lớp `InvocationHandler` là một interface chỉ có duy nhất 1 phương thức. Dù client gọi hàm gì trên Proxy (`chuyenTien`, `rutTien`, `xemSoDu`), JVM cũng sẽ chuyển hướng tất cả về phương thức duy nhất này:

```java
public interface InvocationHandler {
    Object invoke(Object proxy, Method method, Object[] args) throws Throwable;
}
```

Bạn có thể coi đây là điểm đánh chặn (interceptor) mọi lời gọi hàm, nhận 3 tham số quan trọng:
1. **`Object proxy`:** Chính là đối tượng Proxy.
2. **`Method method`:** Đối tượng `Method` đại diện cho phương thức mà client đang gọi.
3. **`Object[] args`:** Mảng chứa các tham số mà client truyền vào phương thức đó.

## 3. Tự thiết kế một bộ xử lý (Logging Handler)

Hãy tạo một lớp cài đặt `InvocationHandler` cụ thể như sau:

```java
public class GhiHinhHandler implements InvocationHandler {
    
    // 1. Phải tham chiếu đến đối tượng thực (Real Subject)
    private final Object realSubject;

    public GhiHinhHandler(Object realSubject) {
        this.realSubject = realSubject;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        // TẦNG 1: XỬ LÝ TRƯỚC KHI GỌI PHƯƠNG THỨC (BEFORE ADVICE)
        System.out.println(">>> Bắt đầu gọi hàm: " + method.getName());
        
        // Kiểm tra tham số truyền vào
        if (args != null) {
            System.out.println(">>> Tham số truyền vào: " + Arrays.toString(args));
        }

        // TẦNG 2: CHUYỂN TIẾP LỜI GỌI ĐẾN ĐỐI TƯỢNG THỰC 
        // Sử dụng Reflection để gọi hàm trên đối tượng thực (realSubject)
        Object result = method.invoke(realSubject, args); 

        // TẦNG 3: XỬ LÝ SAU KHI GỌI PHƯƠNG THỨC (AFTER ADVICE)
        System.out.println("<<< Trả kết quả về client: Thực thi thành công!");
        return result; 
    }
}
```

Bất cứ lớp nào sử dụng bộ xử lý này đều sẽ tự động có thêm chức năng ghi log trước và sau khi thực thi phương thức mà không cần sửa đổi mã nguồn gốc của nghiệp vụ (Business logic). Đây chính là nền tảng của lập trình hướng khía cạnh (AOP - Aspect Oriented Programming).

## 4. Cạm bẫy: Đệ quy vô hạn (Infinite Recursion) gây lỗi bộ nhớ

Khi sử dụng 3 tham số truyền vào hàm `invoke`, hãy cẩn thận với tham số `proxy` (tham số đầu tiên). Lập trình viên mới rất hay mắc lỗi gây ra `StackOverflowError` như sau:

```java
public Object invoke(Object proxy, Method method, Object[] args) {
    // Vô tình gọi phương thức trên đối tượng proxy
    System.out.println("Đang xử lý: " + proxy.toString()); 
    // Lỗi đệ quy vô hạn xảy ra ở đây!
}
```

**Tại sao lại xảy ra lỗi đệ quy vô hạn `StackOverflowError`?**
Vì biến `proxy` chính là đối tượng Proxy. Khi bạn gọi phương thức `proxy.toString()`, lời gọi `toString()` đó sẽ **lập tức được chuyển tiếp lại cho phương thức `invoke()`** (vì mọi lời gọi trên Proxy đều đi qua `invoke`).
Quá trình này lặp lại liên tục: `invoke` -> gọi `toString` trên proxy -> quay về `invoke` -> lại gọi `toString`... dẫn đến cạn kiệt bộ nhớ stack.

*Giải pháp:* **Tuyệt đối không gọi bất cứ phương thức nào trên biến `proxy` ở trong nội bộ hàm `invoke` nếu bạn không thực sự hiểu rõ.** Thay vào đó, hãy gọi phương thức trên biến `realSubject` (đối tượng thực) nếu cần thiết.

## 5. Feign Client - Proxy không có đối tượng thực

Ở bài trước, ta đã thấy ứng dụng của việc tạo interface để gọi HTTP API (như Spring Cloud Feign). Trong trường hợp này, Proxy không hề có đối tượng thực đứng sau:

```java
// Bộ xử lý KHÔNG CÓ ĐỐI TƯỢNG THỰC!
public Object invoke(Object proxy, Method method, Object[] args) {
    // 1. Trích xuất thông tin từ các annotation trên method (ví dụ URL)
    String url = extractUrl(method);
    
    // 2. Không dùng method.invoke() vì không có đối tượng thực.
    // Thay vào đó, tự động khởi tạo HTTP Client để gọi mạng.
    String jsonResponse = HttpClient.post(url, args);
    
    // 3. Chuyển đổi dữ liệu JSON trả về thành đối tượng kết quả
    return convertXongDataJSON(jsonResponse);
}
```
Đây là ví dụ điển hình về việc dùng Proxy để tự động hóa việc gọi API, nơi mọi logic xử lý được tập trung vào hàm `invoke`.

## 6. Time & Space Complexity
- Hiệu suất phụ thuộc vào logic thực thi trong phương thức `invoke`.
- Gọi hàm qua phương thức `invoke` của `Method` (Reflection) có chi phí cao hơn so với gọi trực tiếp, nhưng với các JVM hiện đại, sự chênh lệch này là rất nhỏ O(1).
- Có thể phát sinh chi phí bộ nhớ do thao tác autoboxing đối với các kiểu nguyên thủy hoặc việc tạo mảng `Object[] args` trung gian.

## 7. Interview Questions

**1. [Kiến trúc] Khi đối tượng thực ném ra ngoại lệ (ví dụ `SQLException`), hàm `method.invoke()` trong `InvocationHandler` sẽ bọc ngoại lệ đó vào `InvocationTargetException`. Bạn sẽ xử lý thế nào để trả về đúng ngoại lệ gốc cho framework hoặc client?**
- **Mục đích:** Kiểm tra khả năng xử lý ngoại lệ khi dùng Reflection (đã học ở bài Method API).
- **Giải thích / Trả lời:** Rất quan trọng! Bạn cần ném lại ngoại lệ gốc bằng cách `catch (InvocationTargetException)`.
Mã tiêu chuẩn: `try { return method.invoke(realSubject, args); } catch (InvocationTargetException e) { throw e.getCause(); }`.
Điều này giúp loại bỏ lớp bọc `InvocationTargetException` của Reflection, trả về đúng `SQLException` hoặc ngoại lệ thực sự, giúp framework ở tầng trên (như Spring Controller) có thể bắt và xử lý chính xác.

**2. [Mã nguồn] Khi client gọi các phương thức mặc định của đối tượng `Object` như `.hashCode()`, `.equals()`, hay `.toString()` trên Proxy, `InvocationHandler` có chặn các phương thức này không?**
- **Mục đích:** Nắm rõ phạm vi hoạt động của Proxy đối với các phương thức cơ bản của JVM.
- **Giải thích / Trả lời:** Có! Trừ `wait()` và `notify()` (là native method), các phương thức như `hashCode()`, `equals()`, `toString()` đều bị chuyển hướng vào `invoke()`.
Nếu không xử lý cẩn thận, nó có thể dẫn đến lỗi. Cách xử lý tiêu chuẩn trong Proxy là kiểm tra xem hàm đó có thuộc lớp `Object` không:
`if (method.getDeclaringClass() == Object.class) { return method.invoke(this, args); }` (gọi hàm `equals`, `hashCode` của chính bộ xử lý thay vì của đối tượng proxy hay realSubject).

## 8. Exercises

- **Xây dựng bộ lọc bảo mật bằng Proxy chặn quyền truy cập hàm:**
  1. Tạo interface và lớp thực thi có 2 phương thức (ví dụ: in sao kê, và lấy mã bí mật).
  2. Tạo một custom annotation `@Secured` và đánh dấu trên phương thức lấy mã bí mật.
  3. Viết một `InvocationHandler`. Trong hàm `invoke()`, dùng reflection để kiểm tra: nếu `method.isAnnotationPresent(Secured.class)` là true, tiếp tục kiểm tra một biến trạng thái `username`. Nếu username là "Guest", lập tức ném ra exception "Truy cập bị từ chối" thay vì gọi `method.invoke()`.

## 9. References & Cross References
- **See Also:** [156-Dynamic-Proxy.md](156-Dynamic-Proxy.md).
- **Prerequisites:** OOP [149-Method-API.md](149-Method-API.md) (Xử lý hàm và ngoại lệ thông qua Reflection).
- **Official Documentation:** [InvocationHandler (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/InvocationHandler.html).
