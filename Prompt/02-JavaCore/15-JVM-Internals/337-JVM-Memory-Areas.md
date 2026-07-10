```yaml
Difficulty: Medium
Prerequisites:
  - 332-JVM-Architecture-Overview
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min (Bản đồ tư duy)
Interview Frequency: High (Bắt buộc phải thuộc lòng bản đồ bộ nhớ)
Production Importance: Extreme (Gốc rễ để Tuning JVM)
Java Version:
  - All versions
```

# 337 - Bản Đồ Lãnh Thổ (JVM Memory Areas) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Sau khi ClassLoader (Bài 333) tải các file Bytecode vào trong JVM, các dòng code đó cần một nơi để "Cư trú" và hoạt động.
JVM được Hệ điều hành (Windows/Linux) cấp cho một khu đất trống trên RAM vật lý. Lập tức, JVM sẽ vạch kẻ đường, chia khu đất này thành 5 phân khu chuyên biệt. Hệ thống này được gọi chung là **Runtime Data Areas (Khu vực dữ liệu thời gian thực)**.

Nếu bạn không thuộc nằm lòng bản đồ của 5 khu vực này, bạn sẽ mãi mãi không hiểu vì sao tạo biến String lại gây OutOfMemory, hay đệ quy lại gây StackOverflow.
Kết thúc bài học, bạn sẽ phân định được ranh giới rõ ràng: Khu vực nào dùng chung cho tất cả, khu vực nào là lãnh địa tư sản của riêng từng Thread.

---

## 2. Phân Chia Lãnh Thổ: Công Cộng vs Tư Hữu

Hãy tưởng tượng JVM là một Tòa nhà chung cư có rất nhiều người ở (Mỗi người là 1 **Thread**).

**Nhóm 1: Khu Vực Công Cộng (Thread-Shared)**
Được tạo ra MỘT LẦN DUY NHẤT khi JVM khởi động. Mọi người trong chung cư đều có quyền vào đây, ngắm nhìn và thay đổi đồ vật. Vì là đồ dùng chung, nếu 2 Thread cùng sửa 1 món đồ lúc, sẽ sinh ra lỗi **Thread-safety (Đồng bộ hóa)**.
- **Method Area (Khu chứa cấu trúc):** Chứa các bản thiết kế (Cấu trúc Class, Tên hàm, Biến Static). Giống như Thư viện của chung cư.
- **Heap Area (Bãi chứa đồ):** Chứa TẤT CẢ các Object được tạo ra bằng lệnh `new`. Đây là khu vực khổng lồ nhất, và là chiến trường chính của xe rác Garbage Collector. Giống như Nhà kho chung.

**Nhóm 2: Khu Vực Tư Hữu (Thread-Private)**
Khi một người (Thread mới) dọn vào chung cư, JVM sẽ cấp cho người đó 1 Căn hộ riêng. Đóng cửa cài then. Người này không thể nhìn thấy đồ đạc trong căn hộ của người khác. Khi người này dọn đi (Thread chết), căn hộ LẬP TỨC BỊ XÓA SỔ. Khu vực này **KHÔNG BAO GIỜ bị lỗi Thread-safety** (Không cần dùng synchronized).
- **Stack Area (Khu làm việc):** Nơi chứa các biến cục bộ (Local variables) nằm bên trong hàm (Ví dụ: `int a = 5`), và lịch sử các hàm đang gọi dở dang. Giống như bàn làm việc cá nhân.
- **PC Register (Sổ ghi chép):** Chứa địa chỉ dòng code Bytecode mà người đó đang chạy. Để lỡ có ngủ gật thì lúc tỉnh dậy biết phải chạy tiếp dòng nào.
- **Native Method Stack (Khu ngoại giao):** Một cái bàn làm việc riêng dành cho việc xử lý các hàm C/C++ (JNI).

---

## 3. Bức Tranh Tổng Thể (Sơ Đồ Trí Nhớ)

Bạn HÃY VẼ SƠ ĐỒ NÀY RA GIẤY và dán lên màn hình:

```text
========================================================================
|                       JVM RUNTIME DATA AREAS                         |
========================================================================
|    [KHU CÔNG CỘNG - Dành cho mọi Thread]     |                       |
|                                              |                       |
|  +--------------------+ +-----------------+  |   (Garbage Collector  |
|  |    METHOD AREA     | |    HEAP AREA    |  |    Chỉ hoạt động ở    |
|  |  (Class, Static)   | |  (Mọi Objects)  |  |      2 khu này!)      |
|  +--------------------+ +-----------------+  |                       |
------------------------------------------------------------------------
|    [KHU TƯ HỮU - Dành riêng cho Thread A]    | [Thread B, C, D...]   |
|                                              |                       |
|  +---------+ +-------------+ +------------+  | Tương tự như Thread A |
|  |   PC    | | JVM STACK   | | NATIVE STK |  | (Mỗi Thread sẽ có 1   |
|  | Register| | (Local Vars)| |  (C/C++)   |  | bộ 3 khu vực riêng)   |
|  +---------+ +-------------+ +------------+  |                       |
========================================================================
```

---

## 4. Rủi Ro Tràn Bộ Nhớ Ở Từng Khu Vực

Mỗi khu vực đều có một sức chứa giới hạn (Cấu hình qua cờ JVM lúc chạy). Nếu nhét đồ quá tay, JVM sẽ nổ tung và văng Error (Lưu ý, là Error chứ không phải Exception, không thể `catch` để cứu vãn).

- **Heap Area tràn:** Quăng `OutOfMemoryError: Java heap space`. Xảy ra khi bạn `new` quá nhiều Object (VD: Truy vấn 1 triệu dòng DB) mà không dọn dẹp.
- **Method Area tràn:** Quăng `OutOfMemoryError: Metaspace`. Xảy ra khi bạn Load quá nhiều Class mới vào hệ thống (Lỗi kinh điển của tự tạo Custom ClassLoader).
- **Stack Area tràn:** Quăng `StackOverflowError`. Xảy ra 99% do Lập trình viên viết hàm Đệ quy vô tận (Hàm A gọi Hàm A không có điểm dừng).
- **Native Stack tràn:** Quăng `OutOfMemoryError: unable to create new native thread`. HĐH không còn RAM để cấp thêm Căn hộ cho Thread mới. (Xảy ra khi tạo hàng ngàn Thread liên tục).

---

## 5. Interview Questions

**1. [Kiến Trúc] Lỗi bộ nhớ rò rỉ (Memory Leak) có thể xảy ra ở Stack Area không?**
- **Giải thích**: 
Hoàn toàn KHÔNG THỂ. 
Stack Area (Nơi chứa biến cục bộ) được quản lý một cách tự động và nghiêm ngặt theo chu kỳ của Hàm (Method). Khi một hàm bắt đầu chạy, Stack cấp phát 1 khung nhớ (Stack Frame) đưa vào. Khi hàm chạy xong lệnh `return`, cái khung nhớ đó LẬP TỨC BỊ HỦY (Pop) khỏi Stack, và mọi biến cục bộ bên trong bị xóa sổ sạch sẽ, trả lại RAM cho HĐH. 
Do đó, Memory Leak (Rác bộ nhớ không dọn được) CHỈ XẢY RA Ở HEAP AREA, nơi các Object vẫn tồn tại dai dẳng kể cả khi hàm đã chạy xong.

**2. [Code] Phân tích đoạn code sau, hãy chỉ đích danh các biến `a`, `b`, và `c` sẽ được lưu ở Khu vực bộ nhớ nào của JVM?**
```java
class Test {
    static int a = 1;
    
    void sayHello() {
        int b = 2;
        Customer c = new Customer();
    }
}
```
- **Giải thích**: 
  - Biến `a`: Là biến `static`. Nó thuộc về cấu trúc chung của Class `Test`. Sẽ được lưu ở **Method Area** (Từ Java 8 gọi là Metaspace).
  - Biến `b`: Là biến cục bộ (Local variable) kiểu nguyên thủy. Nó chỉ xuất hiện khi hàm `sayHello` được gọi. Nó được lưu thẳng vào **Stack Area** của Thread đang gọi hàm. Khi hàm xong, nó tan biến.
  - Cụm `Customer c = new Customer();`: Gồm 2 phần.
    - Phần tham chiếu (Con trỏ `c`): Là biến cục bộ, lưu trong **Stack Area**.
    - Phần cốt lõi (Cục thịt Object `new Customer()`): Được cấp phát trong **Heap Area**. Con trỏ `c` ở Stack sẽ nối dây chỉ tay vào cục thịt ở Heap.

---

## 6. References & Cross References
- **See Also**: [338-Method-Area.md](338-Method-Area.md), [339-Heap-Area.md](339-Heap-Area.md), [340-Stack-Area.md](340-Stack-Area.md).
- **Concept**: Thread-safe vs Thread-private, Metaspace, Memory Leak.
