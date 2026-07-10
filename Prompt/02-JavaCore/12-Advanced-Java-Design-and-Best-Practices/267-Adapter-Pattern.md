```yaml
Difficulty: Easy
Prerequisites:
  - 255-SOLID
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Low (Thường hỏi lý thuyết phân biệt với Facade/Proxy)
Production Importance: High (Hữu ích khi tích hợp các thư viện bên thứ 3 cũ kĩ)
Java Version:
  - All versions
```

# 267 - Phích Cắm Chuyển Đổi (Adapter Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bạn mua một cái Laptop sạc bằng chuôi 3 chấu vuông (chuẩn Châu Âu). Nhưng ổ điện ở nhà bạn lại là ổ 2 chấu tròn (chuẩn Việt Nam). Bạn không thể cắm trực tiếp được, cũng không thể đập ổ điện xây lại. Bạn cần mua một **Cục chuyển đổi (Adapter)**.

Trong lập trình, **Adapter Pattern** (Nhóm Cấu trúc - Structural) làm đúng nhiệm vụ đó: Nó cho phép 2 lớp (Class) có Interface không tương thích có thể làm việc được với nhau.

Kết thúc bài học, bạn sẽ biết cách viết một Cục chuyển đổi bằng Java, và phân biệt giữa "Class Adapter" (dùng Kế thừa) và "Object Adapter" (dùng Composition).

---

## 2. Kẻ Địch: Giao Diện Không Tương Thích

Hệ thống của bạn đang kỳ vọng một Interface `LightningPhone` (Điện thoại cắm sạc cổng Lightning).
```java
// Target (Mục tiêu mà Client mong muốn)
public interface LightningPhone {
    void recharge();
    void useLightning();
}

public class IPhone implements LightningPhone {
    public void recharge() { System.out.println("Recharge started"); }
    public void useLightning() { System.out.println("Lightning connected"); }
}
```

Bây giờ sếp mua về một thư viện xịn xò của bên thứ 3 xử lý tính toán cực nhanh, nhưng nó lại là `MicroUsbPhone` (Android).
```java
// Adaptee (Kẻ cần được chuyển đổi)
public interface MicroUsbPhone {
    void recharge();
    void useMicroUsb(); // Không tương thích với useLightning!
}

public class Android implements MicroUsbPhone {
    public void recharge() { System.out.println("Recharge started"); }
    public void useMicroUsb() { System.out.println("MicroUsb connected"); }
}
```
Client (Code cũ của bạn) gọi hàm `rechargeLightning(LightningPhone phone)`. Bạn KHÔNG THỂ truyền cái điện thoại `Android` vào được. Sửa thư viện bên thứ 3 là bất khả thi (read-only). Sửa code Client thì đụng chạm quá nhiều chỗ (vi phạm OCP).

---

## 3. Triển Khai Object Adapter (Dùng Composition - Khuyên dùng)

Giải pháp là tạo ra một cục Adapter. Nó ĐÓNG GIẢ làm `LightningPhone`, nhưng bên trong cái vỏ bọc đó, nó NHÉT GỌN cái điện thoại `Android`.

```java
// Adapter PHẢI implements cái Interface mà Client đang cần (Target)
public class LightningToMicroUsbAdapter implements LightningPhone {
    
    // HAS-A: Chứa cái đối tượng bị lệch pha (Adaptee)
    private final MicroUsbPhone androidPhone;
    
    public LightningToMicroUsbAdapter(MicroUsbPhone androidPhone) {
        this.androidPhone = androidPhone;
    }

    @Override
    public void recharge() {
        // Ủy quyền (Delegate) cho Adaptee
        androidPhone.recharge();
    }

    @Override
    public void useLightning() {
        System.out.println("Adapter converts Lightning signal to MicroUsb...");
        // Dịch thuật từ ngôn ngữ Lightning sang ngôn ngữ MicroUSB
        androidPhone.useMicroUsb(); 
    }
}
```

**Sử dụng ở Client:**
```java
// 1. Có một con Android (Lệch chuẩn)
MicroUsbPhone android = new Android();

// 2. Mua cục Adapter, nhét Android vào
LightningPhone adapter = new LightningToMicroUsbAdapter(android);

// 3. Client vui vẻ sử dụng mà không hề hay biết bên trong là Android!
client.rechargeLightning(adapter); 
```

---

## 4. Class Adapter (Dùng Kế thừa - Ít Dùng Trong Java)

Bên cạnh *Object Adapter* (sử dụng Composition như trên), còn có *Class Adapter* sử dụng Đa Kế Thừa (Multiple Inheritance). Nó bắt Adapter phải extends cả Target và Adaptee. 
Vì Java không cho phép Class extends nhiều class, nên Class Adapter trong Java chỉ thực hiện được nếu Target là một Interface.

```java
// Dùng extends (IS-A) thay vì chứa biến (HAS-A)
public class ClassAdapter extends Android implements LightningPhone {
    @Override
    public void useLightning() {
        System.out.println("Converting...");
        this.useMicroUsb(); // Gọi thẳng hàm của lớp cha Android
    }
}
```
**Nhược điểm chí mạng:** 
Do dùng `extends Android`, cái Adapter này bị trói cứng vào ĐÚNG MỘT class cụ thể là `Android`. Nếu ngày mai có một class `Samsung extends MicroUsbPhone`, bạn phải viết thêm một Adapter mới! 
Ngược lại, dùng Object Adapter (truyền interface `MicroUsbPhone` vào constructor), một cái Adapter có thể dùng cho mọi hãng điện thoại. Hãy luôn nhớ: **Favor Composition over Inheritance!**

---

## 5. Ứng Dụng Trong Thực Tế

Trong Java SDK, Adapter được dùng rất nhiều để biến đổi các chuẩn API cũ và mới.

Ví dụ: Đọc file Text bằng chuẩn `Reader` mới, nhưng thư viện I/O của OS lại trả về luồng Byte (`InputStream`) cũ kĩ.
```java
// InputStreamReader chính là một Adapter!
// Target: Reader
// Adaptee: InputStream (System.in)
Reader r = new InputStreamReader(System.in); 
```
Hoặc khi dùng thư viện `Arrays`, biến Mảng (Array) thành Danh sách (List):
```java
// Trả về một Adapter đóng giả làm List nhưng thao tác trên mảng gốc
List<String> list = Arrays.asList(new String[]{"a", "b"}); 
```

---

## 6. Interview Questions

**1. [Kiến Trúc] So sánh sự khác nhau về ý đồ sử dụng giữa Adapter Pattern và Decorator Pattern, dù cấu trúc code của chúng (Class A chứa một biến Class B bên trong) rất giống nhau?**
- **Giải thích**: 
  - **Adapter Pattern** dùng khi bạn có 2 interface (giao diện) **KHÔNG THỂ NÓI CHUYỆN VỚI NHAU**, và bạn muốn chuyển đổi interface này thành interface kia. Bạn dùng Adapter để "sửa chữa" sự không tương thích sau khi các class đó đã được thiết kế xong. (Mục đích: Chuyển đổi giao diện).
  - **Decorator Pattern** dùng khi bạn muốn **THÊM TÍNH NĂNG** (hoặc trách nhiệm) cho một đối tượng mà không thay đổi Interface của nó. Đối tượng Decorator và Đối tượng Bị bọc có CÙNG MỘT Interface. (Mục đích: Mở rộng hành vi).

**2. [Thiết kế] Nếu hệ thống của tôi liên tục phải dùng hàng tá Adapter để các module có thể nói chuyện được với nhau, điều này chỉ ra vấn đề gì trong thiết kế?**
- **Giải thích**: Adapter là một mẫu thiết kế "Chữa cháy" (Patching pattern). Nó tuyệt vời khi bạn phải tích hợp với thư viện của bên thứ 3 (Third-party library) hoặc mã nguồn Di sản (Legacy code) mà bạn không có quyền sửa. Tuy nhiên, nếu bạn phải viết Adapter cho chính các module nội bộ do team bạn viết ra, đó là dấu hiệu của **Thiết kế Tồi (Bad Design)**. Các module nội bộ đáng lẽ phải thống nhất về hợp đồng (Interface/API) ngay từ giai đoạn thiết kế kiến trúc hệ thống. Lạm dụng Adapter che đậy việc thiết kế thiếu nhất quán.

---

## 7. References & Cross References
- **See Also**: [256-Composition-vs-Inheritance.md](256-Composition-vs-Inheritance.md), [266-Decorator-Pattern.md](266-Decorator-Pattern.md)
- **Concept**: Legacy Code Integration.
