# 33 - Đối tượng (Objects)

## 1. Purpose

Nếu Lớp (Class) là **Bản vẽ thiết kế** của một ngôi nhà, thì Đối tượng (Object) chính là **Ngôi nhà thật** được xây lên từ bản vẽ đó, chiếm diện tích đất thực sự (RAM), có màu sơn thực sự (Trạng thái) và có thể ở được (Hành vi).
Chương này giúp bạn hiểu tường tận quá trình một Object được sinh ra trong bộ nhớ, cách giao tiếp với nó, và tại sao nó lại là trung tâm của vũ trụ Lập trình Hướng đối tượng (OOP).

## 2. Prerequisite

- Đã đọc `32-Classes.md` (Hiểu cách viết một Class với Thuộc tính và Phương thức).
- Nắm vững vùng nhớ Stack và Heap (Bài `08-Memory-Model.md`).

## 3. Overview

**Đặc điểm của một Object:**
Mọi Object ngoài đời thực (Ví dụ: Con chó) đều có 2 đặc điểm cốt lõi:
1. **Trạng thái (State):** Tên là Milu, màu lông vàng, 2 tuổi. (Trong code, đây là các biến/thuộc tính - Fields).
2. **Hành vi (Behavior):** Sủa, Chạy, Vẫy đuôi. (Trong code, đây là các hàm - Methods).

Từ 1 Bản thiết kế `Dog.java`, bạn có thể tạo ra hàng triệu con chó khác nhau. Mỗi con chó là một Object Độc lập, có vùng nhớ riêng, không con nào liên quan đến con nào.

## 4. Core Concept

**Từ khóa `new` (Đấng sáng thế):**
Đây là từ khóa quyền lực bậc nhất trong Java. Khi bạn gõ chữ `new`, một Object mới tinh sẽ được sinh ra.

Cú pháp chuẩn: `ClassName variableName = new ClassName();`

Ví dụ: `Car myCar = new Car();`
Câu lệnh ngắn gọn này thực chất chia làm 3 bước rất rõ ràng:
1. `Car myCar`: Khai báo một biến tham chiếu nằm trên Stack. Biến này dùng để trỏ vào Object.
2. `new`: Xin JVM cấp phát một vùng đất trống trên vùng nhớ Heap.
3. `Car()`: Gọi thợ xây (Constructor) để khởi tạo các giá trị ban đầu cho Object đó.

## 5. Internal Mechanism

**Điều gì thực sự xảy ra trong RAM khi chạy lệnh `new User()`?**
1. **Tìm đất:** JVM tính toán xem một `User` cần bao nhiêu bytes (dựa vào số lượng biến int, double... khai báo trong Class). Sau đó nó tìm một vùng trống đủ lớn trên Heap.
2. **Zero-out (Dọn rác):** JVM dọn dẹp vùng nhớ đó, gán tất cả các thuộc tính về giá trị mặc định (`0` cho số, `false` cho boolean, `null` cho Object khác).
3. **Chạy Constructor:** JVM thực thi hàm khởi tạo `User()` do bạn viết để gắn giá trị thực sự (Ví dụ: Gắn tên là "Alice").
4. **Trả về địa chỉ:** Object sinh ra một địa chỉ bộ nhớ (Ví dụ `0x9999`). Địa chỉ này được ném về cho biến tham chiếu nằm ở Stack.
Từ lúc này, bạn có thể dùng toán tử Dấu chấm (`.`) để tương tác với Object: `myCar.run()`.

## 6. Example

**Tạo và tương tác với Object:**

```java
// Bản thiết kế
class Dog {
    String name;
    int age;

    void bark() {
        System.out.println(name + " đang sủa: Gâu gâu!");
    }
}

public class ObjectDemo {
    public static void main(String[] args) {
        // 1. Tạo Object thứ nhất
        Dog dog1 = new Dog(); 
        dog1.name = "Milu"; // Gắn trạng thái
        dog1.age = 2;
        
        // 2. Tạo Object thứ hai (Độc lập hoàn toàn)
        Dog dog2 = new Dog();
        dog2.name = "Husky";
        
        // 3. Gọi hành vi
        dog1.bark(); // In ra: Milu đang sủa...
        dog2.bark(); // In ra: Husky đang sủa...
    }
}
```

## 7. Common Mistakes

- **Sai lầm kinh điển: 2 biến, 1 Object**
  Nhiều người viết code thế này:
  ```java
  Dog d1 = new Dog();
  d1.name = "A";
  Dog d2 = d1; // Tưởng là tạo ra con chó mới!
  d2.name = "B";
  ```
  Sự thật: Lệnh `Dog d2 = d1;` KHÔNG HỀ TẠO RA OBJECT MỚI. Nó chỉ là Copy cái "Địa chỉ điều khiển tivi". Cả `d1` và `d2` đang trỏ chung vào 1 con chó duy nhất trên Heap. Khi bạn đổi tên `d2` thành "B", bạn in `d1.name` nó cũng ra chữ "B" (Vì chúng là một). (Pass-by-value of Reference).

- **Lỗi `NullPointerException` (NPE):**
  Lỗi phổ biến nhất lịch sử Java. Xảy ra khi bạn khai báo biến tham chiếu nhưng CHƯA dùng chữ `new` (Biến mang giá trị `null`), mà bạn lại dám gọi hàm của nó.
  `Dog d = null; d.bark();` -> Chương trình sập ngay lập tức! (Tivi chưa mua mà cứ bấm điều khiển).

## 8. Edge Cases

- **Object vô danh (Anonymous Object):**
  Bạn có quyền tạo Object mà không cần gán vào biến nào cả. 
  Ví dụ: `new Dog().bark();`. 
  Cái này rất tiện khi bạn chỉ muốn xài Object đúng 1 lần. Ngay sau khi chạy lệnh sủa xong, con chó vô danh này đứt dây tham chiếu và sẽ bị Garbage Collector (GC) tiêu diệt lập tức.

## 9. Performance Consideration

(Như đã nhắc ở Bài 08 - Memory Model).
Việc dùng lệnh `new` là một tác vụ nặng nề đối với hệ điều hành (Phải đi cấp phát bộ nhớ động, khởi tạo, theo dõi bằng GC).
Nghiêm cấm viết code tạo Object vô tội vạ bên trong các vòng lặp hàng triệu lần. 
*Ví dụ xấu:* `for(int i=0; i<1000000; i++) { Date d = new Date(); }`. Nó sẽ làm vùng Heap đầy siêu tốc, kích hoạt Stop-The-World của dọn rác, làm sập hệ thống.

## 10. Best Practices

- **Che giấu Trạng thái (Đóng gói - Encapsulation):**
  Tuyệt đối KHÔNG BAO GIỜ để thuộc tính của Object là `public` như ví dụ ở mục 6 (Để public ai cũng có thể thọc tay vào sửa tuổi con chó thành -5 tuổi). 
  Luôn luôn khai báo thuộc tính là `private`. Ai muốn tương tác phải gọi qua Hành vi (`public` methods - Getter/Setter).

## 11. Interview Questions

1. **Class và Object khác nhau ở điểm nào?**
   *Gợi ý:* Class là bản thiết kế mang tính logic, không chiếm RAM. Object là một thực thể vật lý sinh ra từ bản thiết kế đó, có cấp phát bộ nhớ trên Heap và chứa dữ liệu thực.
2. **Khi bạn gán `obj = null;`, Object gốc có bị xóa khỏi RAM ngay lập tức không?**
   *Gợi ý:* KHÔNG. `obj = null` chỉ là thao tác "cắt đứt sợi dây tham chiếu" ở Stack. Bản thân Object trên Heap biến thành "Rác", và nó sẽ nằm đó cho đến khi nào anh lao công (Garbage Collector) rảnh rỗi đi ngang qua mới thực sự tiêu hủy.

## 12. Exercises

1. Viết một Class `BankAccount` có thuộc tính: `accountNumber` (String), `balance` (double). Hàm `deposit(double amount)` để nạp tiền.
2. Tại class `Main`, dùng từ khóa `new` tạo ra 2 Object `BankAccount` khác nhau.
3. Nạp tiền cho Object thứ nhất 500$, nạp tiền cho Object thứ hai 1000$. In số dư của cả hai ra để chứng minh 2 Object này quản lý tiền hoàn toàn độc lập với nhau.

## 13. References

- [Oracle Java Tutorials - Objects](https://docs.oracle.com/javase/tutorial/java/concepts/object.html)
- [Baeldung - Java Objects](https://www.baeldung.com/java-classes-objects)
