```yaml
Difficulty: Medium
Prerequisites:
  - 254-Java-Design-Principles
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min
Interview Frequency: High (Câu hỏi tủ về cơ chế Filter của Spring/Servlet)
Production Importance: High (Nền tảng của Security, Logging và Middleware)
Java Version:
  - All versions
```

# 273 - Dây Chuyền Trách Nhiệm (Chain of Responsibility) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn gọi điện lên tổng đài xin hoàn tiền. 
Bạn gặp Nhân viên cấp 1, họ bảo: "Tôi chỉ được duyệt tối đa 100k, để tôi chuyển anh lên Quản lý".
Quản lý bảo: "Tôi chỉ duyệt tối đa 1 triệu, để tôi chuyển anh lên Giám đốc".
Giám đốc bảo: "Tôi duyệt!".

Đó chính là **Chain of Responsibility (Chuỗi trách nhiệm)**. Mẫu thiết kế Hành vi (Behavioral) này biến các bộ phận xử lý thành một Dây chuyền. Một yêu cầu (Request) sẽ được ném vào đầu dây chuyền. Từng mắt xích sẽ kiểm tra: Nếu xử lý được thì xử lý rồi dừng lại; Nếu không xử lý được thì ném sang mắt xích tiếp theo.

Kết thúc bài học, bạn sẽ hiểu cấu trúc của Chain, và nhận ra đây chính là linh hồn của `Servlet Filter` và `Spring SecurityFilterChain`.

---

## 2. Xây Dựng Dây Chuyền (The Chain)

**Bước 1: Tạo Interface / Abstract Class cho các mắt xích (Handler)**
Mỗi mắt xích cần có 1 con trỏ (Reference) trỏ tới mắt xích đứng ngay sau nó.
```java
public abstract class Approver {
    protected Approver nextApprover; // Con trỏ tới người tiếp theo
    
    // Hàm thiết lập dây chuyền
    public void setNext(Approver next) {
        this.nextApprover = next;
    }
    
    // Hàm xử lý Request
    public abstract void processRequest(int amount);
}
```

**Bước 2: Xây dựng các Mắt Xích Cụ Thể (Concrete Handlers)**
```java
public class Staff extends Approver {
    @Override
    public void processRequest(int amount) {
        if (amount <= 100) {
            System.out.println("Nhân viên duyệt hoàn tiền: " + amount + "k");
        } else if (nextApprover != null) { // Quá sức, đá quả bóng đi
            System.out.println("Nhân viên không đủ quyền, chuyển lên trên...");
            nextApprover.processRequest(amount);
        }
    }
}

public class Manager extends Approver {
    @Override
    public void processRequest(int amount) {
        if (amount <= 1000) {
            System.out.println("Quản lý duyệt hoàn tiền: " + amount + "k");
        } else if (nextApprover != null) {
            System.out.println("Quản lý không đủ quyền, chuyển lên Giám đốc...");
            nextApprover.processRequest(amount);
        }
    }
}

public class Director extends Approver {
    @Override
    public void processRequest(int amount) {
        System.out.println("Giám đốc CHỐT duyệt: " + amount + "k");
        // Đỉnh chuỗi rồi, không chuyển đi đâu nữa
    }
}
```

**Bước 3: Lắp ráp Dây Chuyền (Ở Client)**
```java
// 1. Tạo các mắt xích
Approver staff = new Staff();
Approver manager = new Manager();
Approver director = new Director();

// 2. Móc chúng lại với nhau thành Dây Chuyền
staff.setNext(manager);
manager.setNext(director);

// 3. Khách hàng ném Request vào ĐẦU dây chuyền
System.out.println("=== Yêu cầu 50k ===");
staff.processRequest(50); // Nhân viên tự xử

System.out.println("\n=== Yêu cầu 500k ===");
staff.processRequest(500); // Nhân viên đá lên Quản lý

System.out.println("\n=== Yêu cầu 5000k ===");
staff.processRequest(5000); // Chạy tuốt lên Giám đốc
```

---

## 3. Biến Thể Middleware (Của Web Framework)

Trong mô hình ở mục 2, khi một mắt xích XỬ LÝ xong, dây chuyền sẽ DỪNG LẠI (Giám đốc duyệt xong thì thôi).
Nhưng trong Web Framework (ví dụ **Servlet Filter**), các mắt xích lại hoạt động theo kiểu: **Ai cũng được xử lý (Chặn trước và Chặn sau)**.

Tưởng tượng Request đi qua 3 lớp Filter: `AuthFilter` -> `LoggingFilter` -> `CacheFilter`.
```java
public class AuthFilter implements Filter {
    public void doFilter(Request req, Response res, FilterChain chain) {
        // 1. CHẶN TRƯỚC (Ví dụ: Kiểm tra Token)
        if (!checkToken(req)) {
            res.sendError("401"); 
            return; // DỪNG DÂY CHUYỀN NGAY LẬP TỨC!
        }
        
        // 2. Cho phép đi tiếp đến Filter tiếp theo
        chain.doFilter(req, res);
        
        // 3. CHẶN SAU (Sau khi Controller chạy xong, Response chui ngược ra đây)
        System.out.println("Thêm Security Headers vào Response");
    }
}
```
Mô hình "Middleware" này cực kì sức mạnh. Bạn có thể thêm bao nhiêu Filter tùy thích (Open/Closed Principle) mà không cần chạm vào Controller. Đây chính là cách **Spring Security** bảo vệ các API của bạn.

---

## 4. Interview Questions

**1. [Kiến Trúc] Lỗi phổ biến nhất (Pitfall) khi triển khai Chain of Responsibility Pattern là gì?**
- **Giải thích**: Đó là lỗi **"Đứt Gãy Dây Chuyền" (Broken Chain)** hoặc **"Không có ai xử lý" (Unhandled Request)**. 
  - Lỗi Đứt gãy: Xảy ra trong mô hình Middleware (Filter), lập trình viên quên gọi hàm `chain.doFilter(...)`. Hậu quả là Request bị tắc nghẽn vĩnh viễn ở mắt xích đó, không bao giờ tới được Controller.
  - Lỗi Không ai xử lý: Xảy ra khi Request chạy đến cuối dây chuyền mà không có mắt xích nào chịu trách nhiệm (Không thỏa mãn các lệnh if). Tốt nhất, mắt xích cuối cùng (Catch-all) phải luôn ném ra một Exception (Ví dụ: `UnsupportedOperationException`) để cảnh báo hệ thống thay vì nuốt chửng Request.

**2. [Mã Nguồn] Khối lệnh `try-catch` trong Java có phải là một dạng ứng dụng của Chain of Responsibility Pattern không? Hãy giải thích.**
- **Giải thích**: Đúng vậy! Cơ chế ném và bắt Exception (Exception Handling) của Java chính là một dây chuyền trách nhiệm được tích hợp sâu vào ngôn ngữ. Khi một Exception xảy ra, JVM sẽ kiểm tra khối `catch` gần nhất. Nếu `catch` đó không xử lý được (không khớp kiểu Exception), quả bóng sẽ được đẩy ngược lên hàm gọi nó (Caller method), và tiếp tục đẩy ngược lên theo Call Stack (Dây chuyền) cho đến khi tìm thấy khối `catch` phù hợp. Nếu đẩy đến tận hàm `main()` mà vẫn không ai xử lý (Đứt gãy dây chuyền), luồng (Thread) đó sẽ bị Crash.

---

## 5. References & Cross References
- **See Also**: [272-State-Pattern.md](272-State-Pattern.md), [254-Java-Design-Principles.md](254-Java-Design-Principles.md)
- **Frameworks**: Java EE Servlet Filters, Spring Security FilterChain.
