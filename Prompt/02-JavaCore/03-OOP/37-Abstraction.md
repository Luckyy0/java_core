# 06 - Tính trừu tượng (Abstraction)

## 1. Purpose

Chương này trình bày về **Tính trừu tượng (Abstraction)** - nghệ thuật của việc che giấu các chi tiết triển khai phức tạp bên dưới và chỉ phơi bày những gì cốt lõi nhất ra bên ngoài. 
Mục tiêu là giúp bạn hiểu lý do tồn tại của `abstract class` và `abstract method`. Trong thế giới Enterprise, Abstraction là công cụ tối thượng để phân tách các tầng kiến trúc (Layers), cho phép các nhóm lập trình viên (ví dụ: Team UI và Team Database) làm việc độc lập với nhau thông qua các "bản hợp đồng" trừu tượng.

## 2. Prerequisite

- Nắm vững `04-Inheritance` và `05-Polymorphism`.
- Hiểu khái niệm "Ghi đè" (Override) phương thức.

## 3. Overview

Từ "Trừu tượng" (Abstract) nghĩa là một ý tưởng chung chung, chưa cụ thể.
Khi bạn bấm nút "Phanh" trên xe hơi, bạn không cần biết bên dưới hệ thống phanh thủy lực, bố thắng, đĩa phanh hoạt động ma sát ra sao. Bạn chỉ cần biết một "khái niệm trừu tượng": Đạp phanh thì xe dừng.
- **Tính đóng gói (Encapsulation)** giấu đi *Dữ liệu*.
- **Tính trừu tượng (Abstraction)** giấu đi *Cách thức hoạt động (Logic/Implementation)*.

Trong Java, tính Trừu tượng được thể hiện qua **Abstract Class** (Lớp trừu tượng) và **Interface** (Giao diện - sẽ học ở chương sau).

## 4. Core Concept

### 4.1. Lớp trừu tượng (Abstract Class)
Được khai báo bằng từ khóa `abstract`. Nó là một lớp "chưa hoàn thiện".
- Bạn **KHÔNG THỂ** khởi tạo một đối tượng từ nó bằng từ khóa `new`. (Lệnh `new Animal()` sẽ bị lỗi biên dịch nếu Animal là abstract).
- Nó dùng làm bản thiết kế gốc (Template) cho các lớp con kế thừa.

### 4.2. Phương thức trừu tượng (Abstract Method)
Là một hàm chỉ có phần "khai báo" (chữ ký - signature), **không có phần thân `{}`**.
```java
public abstract void makeSound(); // Cú pháp kết thúc bằng dấu chấm phẩy
```
Ý nghĩa của nó là: *"Tôi biết mọi con vật đều phải phát ra tiếng kêu, nhưng kêu như thế nào thì tôi chưa biết. Các lớp con bắt buộc phải tự định nghĩa tiếng kêu của riêng mình!"*

### 4.3. Luật ép buộc triển khai (Implementation Force)
Nếu Lớp B kế thừa Lớp abstract A, Lớp B **bắt buộc** phải Ghi đè (Override) và viết code cho TẤT CẢ các abstract methods của Lớp A. Nếu không, trình biên dịch sẽ báo lỗi, trừ khi chính Lớp B cũng tự đánh dấu mình là `abstract`.

## 5. Internal Mechanism

Tại sao JVM cấm dùng từ khóa `new` với Abstract Class?
Hãy tưởng tượng nếu Java cho phép bạn tạo `Animal a = new Animal();` (với Animal là class abstract chứa hàm `abstract void makeSound();`).
Sau đó bạn gọi lệnh: `a.makeSound();`
JVM sẽ tìm đến vùng nhớ của `a`, lấy hàm `makeSound` ra chạy. Nhưng hàm này không có phần thân `{}` (không có mã lệnh nào bên trong). JVM sẽ bị "treo" hoặc crash vì không biết phải thực thi cái gì. 
Do đó, Trình biên dịch `javac` ngăn chặn từ trong trứng nước: Cấm khởi tạo Abstract Class.

Tuy nhiên, Abstract Class vẫn có bảng **Virtual Method Table (vtable)**. Các abstract methods trong bảng này sẽ được trỏ tới các hàm thực tế đã được Override nằm ở các lớp con (Runtime Polymorphism).

## 6. Example

Hệ thống tính lương (Payroll) của một công ty:

```java
// Lớp Trừu tượng
public abstract class Employee {
    protected String name;
    
    // Abstract Class CÓ THỂ có Constructor
    public Employee(String name) {
        this.name = name;
    }

    // Phương thức cụ thể (Concrete method): Dùng chung cho mọi nhân viên
    public void printBadge() {
        System.out.println("Thẻ nhân viên: " + this.name);
    }

    // Phương thức trừu tượng (Abstract method): Ép lớp con phải tự tính
    public abstract double calculateSalary();
}

// Lớp con 1: Nhân viên toàn thời gian
public class FullTimeEmployee extends Employee {
    private double monthlySalary;

    public FullTimeEmployee(String name, double monthlySalary) {
        super(name);
        this.monthlySalary = monthlySalary;
    }

    // BẮT BUỘC phải Override hàm này
    @Override
    public double calculateSalary() {
        return monthlySalary;
    }
}

// Lớp con 2: Nhân viên hợp đồng theo giờ
public class Contractor extends Employee {
    private double hourlyRate;
    private int hoursWorked;

    public Contractor(String name, double hourlyRate, int hoursWorked) {
        super(name);
        this.hourlyRate = hourlyRate;
        this.hoursWorked = hoursWorked;
    }

    // BẮT BUỘC phải Override hàm này
    @Override
    public double calculateSalary() {
        return hourlyRate * hoursWorked;
    }
}
```

## 7. Common Mistakes

- **Nhốt Abstract Method trong Class bình thường:**
  Nếu một Class chứa dù chỉ 1 phương thức `abstract`, bản thân Class đó **bắt buộc** phải thêm từ khóa `abstract`. Trình biên dịch sẽ báo lỗi nếu bạn quên.
- **Xung đột từ khóa `abstract` với `private` hoặc `final`:**
  - `private abstract void doTask();` -> LỖI. (Vì `private` không cho lớp con nhìn thấy, trong khi `abstract` lại bắt lớp con phải Override).
  - `final abstract void doTask();` -> LỖI. (Vì `final` cấm Override, còn `abstract` bắt buộc Override).

## 8. Edge Cases

- **Abstract Class không chứa Abstract Method nào:**
  Java hoàn toàn cho phép bạn tạo một `abstract class` mà bên trong toàn là các hàm bình thường (có thân hàm). Mục đích duy nhất của kỹ thuật này là: **Muốn ngăn lập trình viên khác dùng từ khóa `new` để tạo đối tượng từ class này**, bắt họ phải kế thừa rồi mới được dùng.
- **Constructor trong Abstract Class:**
  Mặc dù không thể gọi trực tiếp `new AbstractClass()`, nhưng nó vẫn cần Constructor. Constructor này được gọi một cách gián tiếp thông qua lệnh `super()` nằm trong Constructor của các Lớp con, để khởi tạo các thuộc tính chung (như biến `name` ở ví dụ trên).

## 9. Performance Consideration

Việc khai báo class là `abstract` hoàn toàn không ảnh hưởng đến hiệu năng (Performance) lúc Runtime. Quá trình gọi hàm abstract thông qua lớp con giống hệt như cơ chế Đa hình (Polymorphism) sử dụng `invokevirtual` mà chúng ta đã học. JVM hiện đại tối ưu hóa nó rất tốt. Trừu tượng hóa là công cụ để tổ chức mã nguồn (Code Organization), không phải thứ để tối ưu tốc độ CPU.

## 10. Best Practices

- **Mẫu thiết kế Template Method Pattern:**
  Đây là một ứng dụng kinh điển của Abstract Class trong Enterprise. Class cha định nghĩa một phương thức `public` (bộ khung thuật toán), trong đó gọi đến các `abstract` methods. Các lớp con chỉ việc điền logic vào các `abstract` methods đó.
  ```java
  public abstract class DataMiner {
      // Template method - Khung thuật toán cố định
      public final void mineData() {
          openFile();
          extractData(); // Abstract step
          closeFile();
      }
      protected abstract void extractData(); // Lớp con tự điền vào
  }
  ```

## 11. Interview Questions

1. **Một Abstract Class có thể có Constructor không? Nếu có thì để làm gì trong khi không thể dùng từ khóa `new` với nó?**
   *Gợi ý:* Có. Dùng để khởi tạo các trạng thái (fields) chung của lớp cha, được gọi gián tiếp thông qua `super()` từ các lớp con.
2. **Tôi có thể định nghĩa một phương thức là `abstract` và `static` cùng lúc không?**
   *Gợi ý:* KHÔNG. `static` thuộc về bản thân Class (không liên quan đến Object) và không thể bị Override. `abstract` lại bắt buộc Object của Lớp con phải Override. Hai khái niệm này triệt tiêu nhau.
3. **Sự khác biệt giữa Encapsulation (Đóng gói) và Abstraction (Trừu tượng) là gì?**
   *Gợi ý:* Đóng gói là giấu đi **Trạng thái / Dữ liệu** (bằng `private`). Trừu tượng là giấu đi **Cách thức hoạt động / Logic chi tiết** (bằng `abstract`), chỉ cho người dùng thấy giao diện bên ngoài.

## 12. Exercises

**Bài tập thiết kế Template:**
1. Hãy tạo một `abstract class` tên là `Beverage` (Đồ uống).
2. Tạo một hàm template `public final void prepareRecipe()` bao gồm các bước: `boilWater()`, `brew()`, `pourInCup()`, `addCondiments()`.
3. Hàm `boilWater` và `pourInCup` là hàm có sẵn thân hàm (in ra text). Hàm `brew` và `addCondiments` là `abstract`.
4. Tạo 2 class `Coffee` và `Tea` kế thừa `Beverage`. Bắt buộc phải triển khai `brew` và `addCondiments` theo cách riêng của Trà và Cà phê. Chạy thử `prepareRecipe()` từ hàm `main`.

## 13. References

- [JLS - Chapter 8.1.1.1: abstract Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.1.1.1)
- [Template Method Design Pattern (Refactoring Guru)](https://refactoring.guru/design-patterns/template-method)
