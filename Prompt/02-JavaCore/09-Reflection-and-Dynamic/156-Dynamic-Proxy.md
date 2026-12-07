```yaml
Difficulty: Hard
Prerequisites:
  - 146-Reflection
  - 149-Method-API
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Extreme (Chìa khóa để trả lời câu hỏi "Spring AOP hoạt động thế nào?")
Production Importance: Extreme (Lõi của Spring AOP, Hibernate Lazy Loading, Feign Client)
Java Version:
  - Java 1.3
```

# 156 - Dynamic Proxy (Đại diện động)

## 1. Learning Objective (Mục tiêu học tập)
Làm thế nào mà Spring có thể biến một hàm lưu dữ liệu bình thường thành một hàm có khả năng tự động mở/đóng transaction (giao dịch) chỉ bằng cách thêm annotation `@Transactional`? Hàm của bạn không hề có dòng code mở transaction nào cả! 
Đó là nhờ cơ chế **Dynamic Proxy (Đại diện động)**. Spring không cho phép client gọi trực tiếp vào class của bạn nữa, mà nó cung cấp cho client một đối tượng proxy có giao diện (interface) y hệt. Mọi lời gọi hàm đều đi qua đối tượng proxy đó để được kiểm soát và xử lý thêm logic.
Kết thúc bài học, bạn sẽ hiểu được cơ chế sinh class động lúc runtime của `java.lang.reflect.Proxy`, nắm được nhược điểm của proxy mặc định trong Java, và hiểu rõ cốt lõi của Spring AOP (Aspect-Oriented Programming).

## 2. Proxy Pattern là gì?

Tưởng tượng bạn là một **ngôi sao điện ảnh** (Real Object). Bạn có hàm `kyTen()`.
Bạn thuê một **người quản lý** (Proxy).
Khách hàng muốn xin chữ ký không được gặp trực tiếp bạn. Khách hàng sẽ gọi: `nguoiQuanLy.kyTen()`.
Người quản lý sẽ thực hiện các bước sau:
1. Thu phí dịch vụ (Hành động xử lý trước - Before Advice).
2. Chuyển giấy cho ngôi sao thực sự ký tên (Gọi vào hàm của Real Object).
3. Đóng gói giấy đã ký (Hành động xử lý sau - After Advice).
4. Giao giấy cho khách hàng.

**Lợi ích lớn nhất:** Đối tượng thực (Real Object) không cần quan tâm đến các tác vụ phụ trợ (thu phí, đóng gói). Đối tượng thực chỉ tập trung vào logic cốt lõi (Business Logic) là ký tên. Các tác vụ chéo (Cross-cutting concerns) như mở transaction, kiểm tra phân quyền, ghi log sẽ do proxy đảm nhiệm toàn bộ.

## 3. Khởi tạo Dynamic Proxy lúc runtime (`Proxy.newProxyInstance`)

Để Java Virtual Machine (JVM) tạo ra một đối tượng proxy (không cần tồn tại file `.class` vật lý dưới đĩa), bạn bắt buộc phải chỉ định proxy đó sẽ triển khai **interface** nào.
*Lưu ý quan trọng: Java Dynamic Proxy mặc định chỉ có thể tạo proxy cho các interface, không thể tạo proxy trực tiếp từ một class!*

```java
// 1. Interface định nghĩa các phương thức
public interface NganHang {
    void chuyenTien();
}

// 2. Đối tượng thực tế xử lý logic cốt lõi (Real Subject)
public class NganHangThucTe implements NganHang {
    public void chuyenTien() { System.out.println("Đang xử lý chuyển tiền..."); }
}
```

**Khởi tạo đối tượng proxy:**
```java
NganHangThucTe realObj = new NganHangThucTe();

// TẠO ĐỐI TƯỢNG PROXY (Có cùng interface với đối tượng thực)
NganHang proxyObj = (NganHang) Proxy.newProxyInstance(
    // 1. ClassLoader dùng để load class proxy
    NganHang.class.getClassLoader(), 
    
    // 2. Mảng các interface mà proxy cần triển khai
    new Class<?>[] { NganHang.class }, 
    
    // 3. InvocationHandler - Định nghĩa logic xử lý khi các phương thức trên proxy được gọi (Chi tiết ở bài 157)
    new InvocationHandler() {
        @Override
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            System.out.println("GHI LOG: Chuẩn bị chuyển tiền!"); // Xử lý trước (Before)
            Object result = method.invoke(realObj, args); // Gọi phương thức của đối tượng thực
            System.out.println("GHI LOG: Chuyển tiền thành công!"); // Xử lý sau (After)
            return result;
        }
    }
);

// Khi client gọi phương thức trên proxy, InvocationHandler sẽ can thiệp vào quá trình thực thi:
proxyObj.chuyenTien();
```

## 4. Hạn chế của Java Dynamic Proxy mặc định và giải pháp CGLIB / ByteBuddy

**Hạn chế lớn nhất của Java Dynamic Proxy mặc định là gì?**
Nó yêu cầu đối tượng thực phải triển khai ít nhất một interface. 
Nếu bạn định nghĩa một class `UserService` trực tiếp mà không có interface `IUserService` tương ứng, Java Dynamic Proxy không thể tạo ra đối tượng proxy cho class đó (có thể dẫn đến lỗi `ClassCastException` nếu cố gắng ép kiểu).

**Giải pháp của Spring (Sử dụng CGLIB / ByteBuddy):**
Để xử lý các proxy class không có interface, Spring sử dụng các thư viện như **CGLIB** hoặc **ByteBuddy**. 
Thay vì tạo ra một proxy triển khai cùng interface, CGLIB sẽ tự động sinh ra một lớp con (subclass) kế thừa trực tiếp từ class của bạn lúc runtime. Sau đó, nó ghi đè (override) các phương thức cần thiết để chèn logic xử lý chéo (như transaction, logging) trước khi gọi phương thức gốc thông qua `super`. Kỹ thuật này dựa trên việc sinh mã bytecode động.

*(Lưu ý: Nếu class hoặc phương thức của bạn được đánh dấu là `final`, CGLIB sẽ không thể kế thừa hoặc ghi đè được. Khi đó, các annotation như `@Transactional` sẽ không có tác dụng đối với phương thức này!)*

## 5. Ứng dụng thực tế: Cơ chế của Feign Client

Khi làm việc với Spring Cloud Feign, bạn chỉ cần khai báo một interface và gắn các annotation như `@GetMapping("/api/user")`. Bạn có thể gọi phương thức đó một cách bình thường mặc dù không hề có class nào thực sự implement interface này. Tại sao lại như vậy?

```java
@FeignClient(name = "user-service")
public interface UserClient {
    @GetMapping("/users/{id}")
    User getUser(@PathVariable("id") Long id);
}
```

Đó là vì framework tạo ra một đối tượng proxy động cho interface này. Bên trong `InvocationHandler` của đối tượng proxy, nó chứa logic xử lý như sau:
- Phương thức nào được gọi? (Ví dụ: `getUser`) 
- Tham số truyền vào là gì? (Ví dụ: id = `123`) 
- Annotation trên phương thức định nghĩa thông tin gì? (Ví dụ: `@GetMapping("/users/{id}")`)
-> `InvocationHandler` sẽ tự động đọc các metadata này thông qua Reflection, xây dựng một HTTP request đầy đủ (như `/users/123`), gửi request đi bằng RestTemplate hoặc các HTTP client khác, sau đó nhận JSON trả về và map thành đối tượng. Ở đây không hề có đối tượng thực (Real Object) nào, proxy tự động xử lý toàn bộ quá trình giao tiếp mạng.

## 6. Time & Space Complexity
- Quá trình gọi qua proxy mất thời gian xử lý lớn hơn khoảng 1.5 - 3 lần so với gọi trực tiếp, do phải đi qua cơ chế Reflection và `InvocationHandler`. Tuy nhiên, overhead này là rất nhỏ trong môi trường thực tế.
- Quá trình tạo class proxy diễn ra vào thời điểm ứng dụng khởi động (runtime bytecode generation) và các class sinh ra được lưu trong vùng nhớ Metaspace. Nếu lạm dụng việc tạo class động liên tục, có thể dẫn tới lỗi bộ nhớ `OutOfMemoryError: Metaspace`.

## 7. Interview Questions

**1. [Kiến Trúc] Vấn đề gọi nội bộ trong Spring AOP (Self-Invocation Problem): Giả sử bạn có class `TaiKhoanService` chứa hai phương thức `hamA()` và `hamB()`. Cả hai đều được đánh dấu annotation `@Transactional`. Trong `hamA()`, bạn gọi `this.hamB()`. Khi client bên ngoài gọi `hamA()`, liệu logic transaction của `hamB()` có được áp dụng không? Giải thích tại sao?**
- **Mục đích:** Kiểm tra hiểu biết về cách Spring AOP proxy hoạt động và những giới hạn của proxy khi gọi phương thức nội bộ (self-invocation).
- **Giải thích / Trả lời:** Transaction của hàm B hoàn toàn không được kích hoạt! 
Khi client gọi `hamA()`, họ đang gọi thông qua đối tượng proxy, do đó proxy sẽ mở transaction cho `hamA()`. Tuy nhiên, proxy sau đó sẽ gọi vào đối tượng thực (Real Object). Khi đoạn code thực thi trong đối tượng thực tới dòng `this.hamB()`, nó đang sử dụng trực tiếp đối tượng thực để gọi hàm B và không đi qua proxy nữa. Do đó, các tác vụ AOP (như `@Transactional`) gắn trên hàm B sẽ bị bỏ qua. 
Để khắc phục, bạn có thể tách `hamB()` sang một service khác, hoặc tự inject chính proxy của `TaiKhoanService` vào bên trong nó thông qua `@Autowired` (mặc dù cách sau ít được khuyến khích vì thiết kế không tốt).

**2. [Mã Nguồn] Hạn chế của CGLIB proxy khi so sánh với interface-based proxy là gì? Những từ khóa nào trong Java sẽ làm CGLIB thất bại?**
- **Mục đích:** Kiểm tra sự hiểu biết sâu sắc về kỹ thuật kế thừa subclass trong CGLIB và các ràng buộc khi làm việc với class.
- **Giải thích / Trả lời:** Hạn chế lớn nhất của CGLIB đến từ việc nó dựa vào tính kế thừa (subclass) để ghi đè (override) các phương thức. Do đó:
  1. Từ khóa `final`: Nếu class hoặc phương thức được đánh dấu là `final`, CGLIB sẽ không thể kế thừa hoặc ghi đè, làm vô hiệu hóa AOP trên các phương thức này.
  2. Access modifier `private`: Các phương thức `private` chỉ có thể truy cập nội bộ, lớp con do CGLIB sinh ra không thể override các phương thức này. Các annotation như `@Transactional` sẽ không có tác dụng trên phương thức `private`.

## 8. Exercises

- **Tự động đo thời gian thực thi phương thức bằng Proxy:**
  1. Tạo lớp `ThuatToanTien` implement interface `TinhToan`. Trong phương thức tính toán, sử dụng `Thread.sleep(2000)` để mô phỏng một tác vụ xử lý tốn nhiều thời gian.
  2. Viết logic sử dụng `Proxy.newProxyInstance` để sinh ra đối tượng proxy cho interface `TinhToan`.
  3. Xây dựng logic bên trong `InvocationHandler`: Gọi `System.nanoTime()` hoặc `System.currentTimeMillis()` trước khi gọi `method.invoke(...)`, sau đó tính toán sự chênh lệch thời gian sau khi hàm hoàn tất và in ra console.
  4. Xác nhận rằng việc tính toán thời gian thực thi hoàn toàn tách rời khỏi logic kinh doanh cốt lõi bên trong lớp `ThuatToanTien`.

## 9. References & Cross References
- **See Also:** [157-InvocationHandler.md](157-InvocationHandler.md).
- **Prerequisites:** Nắm vững kiến thức về Reflection thông qua [149-Method-API.md](149-Method-API.md).
- **Official Documentation:** [Dynamic Proxy Classes (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Proxy.html).
