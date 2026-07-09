# 09 - Nguyên lý SOLID (SOLID Principles)

## 1. Purpose

Chương này là đỉnh cao của Module OOP. Nó giới thiệu **SOLID** - bộ 5 nguyên lý thiết kế tối thượng do Robert C. Martin (Uncle Bob) đúc kết. 
Mục tiêu là giúp bạn chuyển từ việc "Biết viết code OOP" sang "Biết thiết kế hệ thống Enterprise". Nếu không có SOLID, các tính năng Kế thừa, Đa hình hay Interface mà chúng ta học ở các chương trước rất dễ bị lạm dụng, tạo ra một đống mã nguồn rối rắm, cứng nhắc (Rigid), dễ vỡ (Fragile) và không thể tái sử dụng (Immobile).

## 2. Prerequisite

- Đã hoàn thành tất cả các chương từ 01 đến 08 của Module `02-OOP`.
- Hiểu cực kỳ rõ về Đa hình (Polymorphism) và Interface.

## 3. Overview

SOLID là từ viết tắt của 5 nguyên lý:
1. **S** - Single Responsibility Principle (Đơn trách nhiệm).
2. **O** - Open/Closed Principle (Mở/Đóng).
3. **L** - Liskov Substitution Principle (Thay thế Liskov).
4. **I** - Interface Segregation Principle (Phân tách Interface).
5. **D** - Dependency Inversion Principle (Đảo ngược phụ thuộc).

SOLID không phải là một "công thức toán học" bắt buộc phải tuân theo 100%. Nó là **Kim chỉ nam (Guidelines)**. Áp dụng đúng, mã nguồn của bạn có thể chịu đựng được sự thay đổi yêu cầu liên tục từ khách hàng mà không bị sập (break).

## 4. Core Concept

### 4.1. S - Single Responsibility Principle (SRP)
*Nguyên lý:* **"Một Class chỉ nên có MỘT lý do duy nhất để thay đổi."**
*Nghĩa là:* Một Class chỉ nên đảm nhận đúng một trách nhiệm. Đừng tạo ra một `GodClass`. Nếu class `User` vừa giữ thông tin người dùng, vừa có hàm `saveToDatabase()`, vừa có hàm `sendEmail()`, nó đã vi phạm SRP. Khi thư viện email thay đổi, bạn phải sửa class `User`, khi database thay đổi, bạn cũng phải sửa class `User`.
*Giải pháp:* Tách ra thành `User`, `UserRepository`, và `EmailService`.

### 4.2. O - Open/Closed Principle (OCP)
*Nguyên lý:* **"Mở cho việc mở rộng (Extension), Đóng cho việc sửa đổi (Modification)."**
*Nghĩa là:* Khi có yêu cầu thêm tính năng mới, bạn KHÔNG ĐƯỢC sửa code cũ đã chạy ổn định. Bạn phải dùng Kế thừa và Đa hình để viết thêm code mới.
*Giải pháp:* Thay vì dùng một chuỗi `if-else` khổng lồ, hãy dùng Interface. Khi có tính năng mới, chỉ cần tạo Class mới implement Interface đó. (Xem ví dụ `PaymentMethod` ở chương Đa hình).

### 4.3. L - Liskov Substitution Principle (LSP)
*Nguyên lý:* **"Lớp con phải có khả năng thay thế hoàn toàn Lớp cha mà không làm thay đổi tính đúng đắn của chương trình."**
*Nghĩa là:* Khi bạn Override một hàm của lớp cha, bạn không được làm sai lệch logic ban đầu của nó hoặc ném ra những Exception vô lý.
*Vi phạm điển hình:* Class `HinhVuong` extends `HinhChuNhat`. Khi gọi `HinhVuong.setChieuRong(5)`, hàm này tự động sửa luôn Chiều Dài thành 5 (vì hình vuông 2 cạnh bằng nhau). Nhưng người dùng gọi nó thông qua biến kiểu cha `HinhChuNhat hcn = new HinhVuong()` sẽ bị sốc vì tại sao set chiều rộng lại làm thay đổi cả chiều dài!

### 4.4. I - Interface Segregation Principle (ISP)
*Nguyên lý:* **"Nhiều Interface cụ thể tốt hơn là một Interface đa năng."**
*Nghĩa là:* Đừng ép một class phải implement những phương thức mà nó không bao giờ dùng tới (Fat Interface).
*Giải pháp:* Thay vì `interface Machine { print(); scan(); fax(); }`, hãy tách thành 3 interface nhỏ `Printable`, `Scannable`, `Faxable`.

### 4.5. D - Dependency Inversion Principle (DIP)
*Nguyên lý:* **"Module cấp cao không được phụ thuộc Module cấp thấp. Cả hai phải phụ thuộc vào Abstraction (Interface)."**
*Nghĩa là:* Một class chứa logic nghiệp vụ (OrderService) không được khởi tạo trực tiếp (dùng chữ `new`) một class database cụ thể (MySQLDatabase). Vì nếu làm vậy, OrderService bị trói chặt vào MySQL.
*Giải pháp:* OrderService chỉ nên giao tiếp với một Interface `Database`. Bất kỳ ai thực thi interface đó (MySQL, Oracle, MongoDB) đều được truyền vào lúc Runtime.

## 5. Internal Mechanism

Các nguyên lý SOLID hoàn toàn không tồn tại dưới góc độ của máy ảo JVM. Bytecode không quan tâm bạn viết code đẹp hay xấu. SOLID là bộ quy tắc dành riêng cho con người (Software Engineers).
Tuy nhiên, việc tuân thủ SOLID thường sẽ tạo ra một kiến trúc gồm rất nhiều Class nhỏ (do SRP) và rất nhiều Interface (do DIP, ISP). Điều này dẫn đến mã nguồn được tối ưu hóa khả năng Đa hình (Polymorphism) và sự uyển chuyển của Heap Memory (Composition).

## 6. Example

Hãy xem cách refactor một hệ thống vi phạm DIP (Dependency Inversion):

**Mã nguồn vi phạm (Tightly Coupled):**
```java
// Class cấp thấp (Low-level module)
public class MySQLDatabase {
    public void save(String data) { System.out.println("Lưu vào MySQL"); }
}

// Class cấp cao (High-level module)
public class OrderService {
    // Phụ thuộc trực tiếp vào MySQL (Vi phạm DIP)
    private MySQLDatabase db = new MySQLDatabase(); 
    
    public void createOrder(String data) {
        db.save(data);
    }
}
```

**Mã nguồn tuân thủ SOLID (Loosely Coupled):**
```java
// 1. Tạo Abstraction (Interface)
public interface Database {
    void save(String data);
}

// 2. Low-level module implement Abstraction
public class MySQLDatabase implements Database {
    public void save(String data) { System.out.println("Lưu vào MySQL"); }
}
public class MongoDatabase implements Database {
    public void save(String data) { System.out.println("Lưu vào MongoDB"); }
}

// 3. High-level module chỉ phụ thuộc vào Abstraction
public class OrderService {
    private Database db; // Hoàn toàn không biết MySQL là gì

    // Constructor Injection (Đảo ngược phụ thuộc)
    public OrderService(Database db) {
        this.db = db; 
    }

    public void createOrder(String data) {
        db.save(data);
    }
}
```
Nhờ đó, muốn đổi Database, bạn không cần sửa 1 chữ nào trong class `OrderService` (Tuân thủ luôn cả nguyên lý OCP).

## 7. Common Mistakes

- **Hội chứng "Over-engineering" (Thiết kế quá đà):**
  Lập trình viên mới học SOLID thường áp dụng nó cho... mọi thứ. Ngay cả một đoạn script viết chơi dùng một lần cũng bị xẻ thành 10 Interfaces và 10 Classes. Điều này làm code trở nên cực kỳ khó đọc. SOLID sinh ra để giải quyết sự phức tạp của dự án lớn. Với dự án siêu nhỏ, hãy giữ mọi thứ đơn giản (KISS - Keep It Simple, Stupid).
- **Hiểu sai nguyên lý OCP:**
  "Mở cho việc mở rộng, Đóng cho việc sửa đổi" không có nghĩa là bạn không bao giờ được phép sửa code cũ. Nếu code cũ có Bug, bạn PHẢI sửa nó. OCP chỉ áp dụng cho việc **Thêm tính năng mới (New features)**.

## 8. Edge Cases

- **Dependency Inversion (DIP) vs Dependency Injection (DI):**
  Rất hay bị nhầm lẫn. 
  - DIP (chữ D trong SOLID) là một **Nguyên lý thiết kế (Principle)**.
  - DI là một **Kỹ thuật (Pattern/Technique)** để thực hiện nguyên lý DIP (thường qua Constructor Injection như ví dụ mục 6).
  - IoC Container (như Spring Framework) là một **Công cụ tự động hóa** quá trình DI, tự động gắp các Interface và các Implementation ráp lại với nhau lúc ứng dụng khởi động.

## 9. Performance Consideration

Code tuân thủ SOLID chắc chắn sẽ sinh ra nhiều số lượng file `.class` hơn, tốn nhiều Object Header trên Heap hơn (do tách class theo SRP), và tốn thêm vài lệnh `invokeinterface` (do dùng ISP và DIP).
Nhưng lặp lại lần nữa: Trong Enterprise Java, chi phí cho bảo trì (Maintenance Cost) đắt đỏ hơn chi phí phần cứng hàng vạn lần. Thời gian của lập trình viên đắt hơn RAM. Đừng bao giờ phá vỡ kiến trúc tốt chỉ để tiết kiệm một vài Kilobytes bộ nhớ, trừ khi bạn đang viết code nhúng cho máy khoan nhiệt.

## 10. Best Practices

- **Refactoring (Tái cấu trúc) thay vì Big Design Up Front:**
  Đừng cố gắng thiết kế một hệ thống SOLID hoàn hảo ngay từ ngày đầu tiên. Hãy viết code sao cho nó chạy đúng nghiệp vụ trước (Make it work). Khi yêu cầu thay đổi, và bạn bắt đầu nhận thấy các "Code Smells" (như class dài 2000 dòng, hoặc 1 chuỗi 20 cái `if-else`), đó là lúc áp dụng SOLID để cấu trúc lại (Refactor).
- Ghi nhớ: SOLID được hưởng lợi tối đa khi bạn tuân thủ **"Favor Composition over Inheritance"** (Chương 08).

## 11. Interview Questions

1. **Giải thích chữ L trong SOLID?**
   *Gợi ý:* Liskov Substitution Principle. Lớp con phải có thể thay thế lớp cha mà không làm hỏng tính đúng đắn của ứng dụng. Tránh việc Override một phương thức rồi để nó ném ra Exception không hỗ trợ.
2. **Sự khác biệt giữa DIP và DI?**
   *Gợi ý:* DIP là nguyên lý (High-level không phụ thuộc Low-level, cả hai phụ thuộc Abstraction). DI là cách hiện thực hóa DIP bằng cách truyền (inject) object vào thay vì tự `new`.
3. **Làm sao để giải quyết một chuỗi `if-else` khổng lồ trong mã nguồn?**
   *Gợi ý:* Áp dụng nguyên lý OCP bằng Đa hình (Polymorphism) hoặc sử dụng Strategy Pattern / Factory Pattern.

## 12. Exercises

**Bài tập Refactoring "God Class":**
Cho một đoạn code vi phạm nghiêm trọng SRP:
```java
public class UserSettings {
    public void changePassword(String newPass) { /* logic */ }
    public void generateReport() { /* kết xuất file PDF */ }
    public void connectToDatabase() { /* jdbc connection */ }
}
```
*Yêu cầu:* Hãy tách class này thành 3 class độc lập (tuân thủ SRP), đặt tên cho chúng và tưởng tượng cách chúng sẽ liên kết với nhau bằng Interface (tuân thủ DIP).

## 13. References

- [Clean Architecture by Robert C. Martin (Uncle Bob)](#)
- [Baeldung - A Solid Guide to SOLID Principles](https://www.baeldung.com/solid-principles)
