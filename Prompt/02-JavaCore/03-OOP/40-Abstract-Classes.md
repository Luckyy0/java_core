# 40 - Lớp Trừu tượng (Abstract Classes)

## 1. Purpose

Trong Lập trình Hướng đối tượng, có những lúc bạn thiết kế ra một Lớp Cha (Superclass) mang tính chất cực kỳ "Chung chung", ví dụ lớp `Animal`. Bạn biết rằng con vật nào cũng phải Phát ra tiếng kêu (Hành vi `makeSound()`). Nhưng bạn **không thể** viết code cho hàm `makeSound()` ở lớp `Animal` vì bạn không biết nó sẽ sủa "Gâu gâu" hay kêu "Meo meo". 
Giải pháp là biến hàm đó thành một **Hàm trừu tượng (Abstract Method)** - tức là ép các Lớp Con (Dog, Cat) phải tự đi mà viết code cho hành vi đó. Khi một lớp chứa hàm trừu tượng, nó trở thành **Lớp Trừu tượng (Abstract Class)** - Một bản thiết kế chưa hoàn thiện.

## 2. Prerequisite

- Đã đọc `35-Inheritance.md` (Tính kế thừa).
- Đã đọc `37-Abstraction.md` (Khái niệm Tính trừu tượng).

## 3. Overview

**Hai đặc điểm sinh tử của Abstract Class:**
1. **Tuyệt đối không thể dùng chữ `new`:** Bản thân Lớp trừu tượng là một bản thiết kế "bị lủng lỗ" (thiếu code ở các hàm trừu tượng), do đó JVM không cho phép bạn tạo ra một Object `new Animal()`. Ai đó phải kế thừa nó, lấp đầy các lỗ hổng đó, rồi mới được tạo Object từ lớp con.
2. **Có thể chứa BẤT CỨ THỨ GÌ:** Khác với Interface (chỉ thuần túy chứa hàm rỗng), Abstract Class cực kỳ linh hoạt. Nó có thể chứa các biến thông thường, các hàm đã được viết code đầy đủ (Concrete methods), và đan xen với các hàm rỗng (Abstract methods).

## 4. Core Concept

**Từ khóa `abstract`:**
- **Trên Method:** Hàm KHÔNG CÓ thân hàm (bỏ dấu ngoặc nhọn `{}`, thay bằng dấu `;`).
- **Trên Class:** Tuyên bố lớp này là Lớp trừu tượng. Bắt buộc phải có nếu lớp đó chứa dù chỉ 1 hàm `abstract`.

```java
public abstract class Animal {
    // Thuộc tính bình thường
    protected String name;

    // Hàm đã có code hoàn chỉnh (Lớp con sẽ dùng chung)
    public void sleep() {
        System.out.println("Zzz...");
    }

    // Hàm rỗng (Bắt lớp con phải tự định nghĩa)
    public abstract void makeSound(); 
}
```

## 5. Internal Mechanism

Khi trình biên dịch (Compiler) quét qua lớp con kế thừa từ Abstract Class:
`public class Dog extends Animal { }`
Nó sẽ kiểm tra xem lớp `Dog` đã viết code (Override) cho hàm `makeSound()` chưa. Nếu bạn lười nhác và chưa viết, Trình biên dịch sẽ **bắn lỗi ngay lập tức** và không cho phép chạy chương trình: *"Class 'Dog' must either be declared abstract or implement abstract method 'makeSound()' in 'Animal'"*. 
Đó là cách Java dùng "Bàn tay sắt" để ép buộc Thiết kế hệ thống phải đi đúng hướng.

## 6. Example

**Thiết kế hệ thống Tính lương Nhân viên:**

```java
// 1. Lớp trừu tượng Nhân viên
abstract class Employee {
    String name;
    
    public Employee(String name) {
        this.name = name;
    }
    
    // Mỗi loại nhân viên có cách tính lương khác nhau!
    public abstract double calculateSalary(); 
    
    // In biên lai (Dùng chung)
    public void printReceipt() {
        System.out.println("Nhân viên " + name + " nhận: " + calculateSalary() + "$");
    }
}

// 2. Lớp Nhân viên Toàn thời gian
class FullTimeEmployee extends Employee {
    double monthlySalary;

    public FullTimeEmployee(String name, double monthlySalary) {
        super(name);
        this.monthlySalary = monthlySalary;
    }

    @Override
    public double calculateSalary() {
        return monthlySalary; // Lương cố định
    }
}

// 3. Lớp Nhân viên Bán thời gian
class PartTimeEmployee extends Employee {
    double hourlyRate;
    int hoursWorked;

    public PartTimeEmployee(String name, double hourlyRate, int hoursWorked) {
        super(name);
        this.hourlyRate = hourlyRate;
        this.hoursWorked = hoursWorked;
    }

    @Override
    public double calculateSalary() {
        return hourlyRate * hoursWorked; // Lương theo giờ
    }
}

public class AbstractDemo {
    public static void main(String[] args) {
        // Employee e = new Employee("Alice"); // LỖI! Cấm dùng new.
        
        // Đa hình: Biến cha trỏ vào Object con
        Employee emp1 = new FullTimeEmployee("John", 5000);
        Employee emp2 = new PartTimeEmployee("Mary", 20, 100);
        
        emp1.printReceipt(); // In ra 5000
        emp2.printReceipt(); // In ra 2000
    }
}
```

## 7. Common Mistakes

- **Lỗi thiếu chữ `abstract` trên Class:** Bạn viết một hàm `abstract void draw();` bên trong một class bình thường `public class Shape { }`. Java sẽ chửi ngay: Đã có hàm trừu tượng thì nguyên cái Class đó phải dán nhãn `abstract`.
- **Cố tình Override một hàm KHÔNG PHẢI abstract:** Abstract class cho phép có hàm thường. Nhiều khi lớp con không bắt buộc phải Override hàm thường đó, nhưng lập trình viên lại táy máy viết đè lên làm hỏng logic xài chung của Lớp cha.

## 8. Edge Cases

**Abstract Class KHÔNG CÓ hàm abstract nào:**
Java **hoàn toàn cho phép** điều này!
```java
public abstract class DatabaseConfig {
    public void connect() { System.out.println("Connected"); }
}
```
*Mục đích của việc này là gì?* Mặc dù không có hàm nào rỗng, nhưng tác giả cố tình dán nhãn `abstract` lên Class để **ngăn chặn** người khác dùng chữ `new DatabaseConfig()` tạo Object bừa bãi. Họ muốn người dùng phải tạo một Lớp con cụ thể kế thừa nó thì mới được xài.

## 9. Performance Consideration

Khi bạn gọi hàm `emp1.calculateSalary()`, vì kiểu khai báo là `Employee` (Lớp cha) nhưng bản chất là `FullTimeEmployee` (Lớp con), JVM không thể biết chính xác hàm nào sẽ chạy lúc Compile. Nó phải đợi đến lúc Runtime (Chạy thật), nhìn vào bộ nhớ Heap xem Object thực sự là gì để gọi đúng hàm. Cơ chế này gọi là **Dynamic Method Dispatch** (Nhờ bảng Virtual Table). Nó tốn kém thêm khoảng vài nano-giây so với việc gọi hàm bình thường (Static Binding), nhưng sự hi sinh này là hoàn toàn xứng đáng cho sự linh hoạt của OOP.

## 10. Best Practices

- **Sử dụng Mẫu thiết kế Template Method:** Đây là nơi Abstract Class tỏa sáng nhất. Bạn viết một hàm `public void doTask()` ở lớp cha, trong đó gọi theo thứ tự: `step1();`, `step2();`, `step3();`. Bạn viết code sẵn cho `step1` và `step3`, nhưng để `step2` là `abstract`. Lớp con kế thừa bắt buộc phải điền nốt chỗ trống `step2`. (Hàm `printReceipt()` trong Ví dụ ở Mục 6 chính là Template Method).
- **Tránh việc phình to Lớp cha:** Đừng tống tất cả mọi biến và hàm có thể nghĩ ra vào Abstract Class chỉ vì "tiện". Nếu một hành vi không thực sự thuộc về bản chất của mọi Lớp con, hãy tách nó ra thành Interface.

## 11. Interview Questions

1. **Có thể dùng lệnh `new` để khởi tạo một Abstract Class được không? Tại sao?**
   *Gợi ý:* Tuyệt đối không. Vì nó là một lớp chưa hoàn thiện (có thể chứa hàm không có body), nếu tạo Object rồi vô tình gọi vào cái hàm rỗng đó, hệ thống sẽ sập.
2. **Một Abstract Class có bắt buộc phải chứa hàm `abstract` không?**
   *Gợi ý:* Không bắt buộc. Nó có thể chỉ chứa các hàm bình thường, nhưng vẫn được đánh dấu `abstract` để ngăn chặn khởi tạo Object trực tiếp.
3. **Sự khác biệt lớn nhất giữa Abstract Class và Interface là gì?**
   *Gợi ý:* Abstract Class có thể chứa biến trạng thái (State) và Constructor, một lớp chỉ có thể kế thừa (extends) DUY NHẤT 1 Abstract class. Interface thì không lưu trạng thái (chỉ chứa hằng số), không có Constructor, nhưng một lớp có thể thực thi (implements) NHIỀU Interface cùng lúc. (Lưu ý từ Java 8+, Interface đã có thể chứa hàm có body bằng từ khóa `default`).

## 12. Exercises

1. Tạo một `abstract class Vehicle` có hàm thường `startEngine()` in ra "Engine started" và một hàm trừu tượng `abstract int getMaxSpeed();`.
2. Tạo 2 lớp con `Car` và `Bicycle` kế thừa `Vehicle`. Cài đặt hàm `getMaxSpeed()` trả về tốc độ khác nhau.
3. Chạy thử nghiệm trong hàm `main`.

## 13. References

- [Oracle Tutorials - Abstract Methods and Classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)
- [Baeldung - Interface vs Abstract Class in Java](https://www.baeldung.com/java-interface-vs-abstract-class)
