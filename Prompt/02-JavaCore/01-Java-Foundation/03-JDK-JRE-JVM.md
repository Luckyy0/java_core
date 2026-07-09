# 02 - JDK, JRE, và JVM

## 1. Purpose

Mục tiêu của chương này là giải phẫu ba thành phần cốt lõi tạo nên toàn bộ nền tảng Java: **JDK (Java Development Kit)**, **JRE (Java Runtime Environment)**, và **JVM (Java Virtual Machine)**. 

Thay vì chỉ định nghĩa chúng là gì, chúng ta sẽ xem xét vai trò chính xác của từng thành phần trong vòng đời phát triển phần mềm, mối quan hệ bao hàm giữa chúng, và cách áp dụng kiến thức này để đóng gói (packaging) ứng dụng hiệu quả trong môi trường Enterprise.

## 2. Prerequisite

- Đã đọc chương `01-Java-Ecosystem-Overview`.
- Có khái niệm cơ bản về sự khác biệt giữa viết code, biên dịch code, và chạy ứng dụng.

## 3. Overview

Bất kỳ ai làm việc với Java đều phải phân biệt rõ ràng 3 khái niệm này:
- **JVM (Trái tim - The Heart):** Là một máy ảo, trực tiếp nói chuyện với hệ điều hành (Operating System). Nhiệm vụ duy nhất của nó là nhận mã Bytecode và thực thi.
- **JRE (Môi trường - The Environment):** Bao gồm JVM và các thư viện (Standard Libraries) cần thiết để chương trình có thể chạy. JRE dành cho *người dùng cuối* hoặc *môi trường production*.
- **JDK (Bộ công cụ - The Toolkit):** Bao gồm JRE và các công cụ phát triển (Compiler, Debugger, Profiler). JDK dành cho *Lập trình viên*.

Ba thành phần này tạo thành một mô hình bao hàm (Nesting model): `JDK ⊃ JRE ⊃ JVM`.

## 4. Core Concept

### 4.1. JVM (Java Virtual Machine)
JVM là một phần mềm giả lập một cỗ máy tính. Nó cung cấp môi trường thực thi (runtime environment) cho mã Java Bytecode. 
- JVM không biết gì về ngôn ngữ lập trình Java (bạn có thể viết Kotlin, Scala, Groovy... biên dịch ra Bytecode và JVM vẫn chạy bình thường).
- JVM **phụ thuộc vào nền tảng (Platform Dependent)**. Có một JVM riêng cho Windows, một JVM riêng cho Linux, Mac. Nhờ có các JVM khác nhau này mà Java Bytecode trở nên **độc lập nền tảng (Platform Independent)**.

### 4.2. JRE (Java Runtime Environment)
Nếu chỉ có JVM, bạn không thể làm được gì vì JVM chỉ là một bộ động cơ. Nó cần các phụ tùng đi kèm như bánh xe, vô lăng (các thư viện cơ bản) để ứng dụng có thể chạy.
- JRE chứa JVM.
- JRE chứa **Java Class Libraries (JCL)**: Các file `.jar` hệ thống chứa thư viện cốt lõi như `java.lang.String`, `java.util.List`, `java.io.*`.
- JRE cung cấp lệnh `java` trên terminal để khởi chạy ứng dụng.

### 4.3. JDK (Java Development Kit)
Là môi trường đầy đủ để **phát triển** ứng dụng Java.
- JDK chứa JRE.
- JDK chứa **Development Tools**: 
  - `javac`: Trình biên dịch mã nguồn `.java` thành mã Bytecode `.class`.
  - `javadoc`: Công cụ sinh tài liệu HTML từ mã nguồn.
  - `jdb`: Công cụ gỡ lỗi (debugger).
  - `jlink`, `jmap`, `jstat`: Các công cụ tối ưu và phân tích.

## 5. Internal Mechanism

Luồng thực thi từ lúc viết code đến lúc chạy trên máy tính được phân chia vai trò rõ ràng cho JDK, JRE và JVM:

```
[Developer Machine - Cần cài JDK]
    HelloWorld.java  (Mã nguồn người đọc được)
           |
           v
       (javac - JDK Tool)
           |
           v
    HelloWorld.class (Mã Bytecode - Máy đọc được)
           |
--------------------------------------------------
[Production Machine - Chỉ cần JRE/JVM]
           |
           v
         (java - JRE Command khởi động JVM)
           |
           v
    +------------- JVM -------------+
    | Class Loader System           | (Tải file HelloWorld.class và các thư viện trong JRE)
    | Memory Area (Heap, Stack...)  | (Cấp phát bộ nhớ)
    | Execution Engine              | (Thông dịch/Biên dịch Bytecode thành mã máy OS)
    +-------------------------------+
           |
           v
    Operating System / Hardware
```

## 6. Example

Hãy thử hình dung bạn viết một API Backend bằng Spring Boot.

**Bước 1: Lập trình viên viết code trên máy cá nhân.**
Bạn cần cài đặt **JDK** (Ví dụ JDK 21). IDE (IntelliJ, Eclipse) sử dụng `javac` trong JDK để liên tục biên dịch lỗi cú pháp và đóng gói toàn bộ ứng dụng thành tệp `app.jar`.

**Bước 2: Chạy ứng dụng trên Cloud (Server/Docker).**
Server Linux trên AWS **không cần** `javac` hay bất kỳ công cụ phát triển nào. Do đó, trên Docker image, người ta thường chỉ cài đặt **JRE** (hoặc một phiên bản thu gọn của JRE) để chạy lệnh `java -jar app.jar`. Việc dùng JRE thay vì JDK trên Server giúp giảm kích thước container và tăng cường bảo mật (kẻ tấn công không có công cụ compile mã độc trên server).

## 7. Common Mistakes

- **Lỗi "javac is not recognized as an internal or external command":** Đây là lỗi kinh điển của người mới học. Nguyên nhân là do họ chỉ cài đặt JRE (hoặc chưa cấu hình biến môi trường `PATH` trỏ tới thư mục `bin` của JDK).
- **Cài đặt JDK trên môi trường Production:** Rất nhiều công ty cài đặt toàn bộ JDK (nặng hàng trăm MB) trên Server Production Linux. Dù ứng dụng vẫn chạy bình thường, điều này vi phạm nguyên tắc "Least Privilege" và lãng phí ổ cứng.

## 8. Edge Cases

- **"Tôi tải JDK 17, nhưng không thấy thư mục JRE đâu cả?"** 
  Từ phiên bản **Java 11**, Oracle (và dự án OpenJDK) đã **ngừng cung cấp bộ cài JRE riêng lẻ**. Khi bạn cài JDK 11+, thư mục con `jre/` bên trong JDK cũng không còn nữa. Điều này là do sự xuất hiện của **Java Platform Module System (JPMS)** ở Java 9. Thay vì cung cấp một JRE cồng kềnh với mọi thư viện, Java cho phép bạn dùng công cụ `jlink` (có trong JDK) để tự "lắp ráp" ra một JRE siêu nhỏ chỉ chứa đúng các thư viện mà ứng dụng của bạn cần.

## 9. Performance Consideration

Khi nói về hiệu năng (Performance) của ứng dụng Java:
- **JDK không quyết định hiệu năng lúc chạy.** Trình biên dịch `javac` chỉ đóng vai trò dịch cú pháp sang bytecode cơ bản, rất ít thực hiện việc tối ưu (optimization).
- **JVM quyết định hiệu năng thực sự.** Việc ứng dụng chạy nhanh hay chậm phụ thuộc hoàn toàn vào **Execution Engine** (đặc biệt là Just-In-Time Compiler - JIT) và **Garbage Collector** bên trong JVM. Hai JVM khác nhau (Ví dụ: HotSpot JVM và Eclipse OpenJ9 JVM) sẽ có tốc độ chạy mã khác hẳn nhau.

## 10. Best Practices

- **Sử dụng `jlink` cho Docker Image:** Đừng dùng các Base Image chứa toàn bộ JDK như `FROM eclipse-temurin:21-jdk` cho môi trường production. Hãy dùng quy trình Multi-stage Build trong Docker: Dùng JDK image để compile mã, sau đó dùng `jlink` tạo ra một custom JRE siêu nhỏ (có thể chỉ 30MB-40MB), và copy nó sang một alpine image mỏng nhẹ để chạy.
- **Biết mình đang dùng JVM nào:** Mặc định, bạn đang dùng **HotSpot JVM**. Nếu ứng dụng của bạn chạy trên thiết bị siêu nhỏ có RAM cực thấp, hãy cân nhắc tìm hiểu Eclipse OpenJ9 JVM.

## 11. Interview Questions

1. **Sự khác biệt giữa JVM, JRE và JDK là gì?**
   *Gợi ý:* JVM là máy ảo thực thi bytecode. JRE = JVM + Thư viện cốt lõi (Môi trường chạy). JDK = JRE + Development Tools (Môi trường phát triển).
2. **Một ứng dụng viết bằng Java có thể chạy trên mọi hệ điều hành (WORA), vậy JVM có độc lập với hệ điều hành không?**
   *Gợi ý:* Không. Mã Bytecode là độc lập, nhưng JVM là phụ thuộc nền tảng (Platform Dependent). Mỗi hệ điều hành (Windows, Linux, macOS) cần cài đặt một JVM riêng.
3. **Tại sao tôi không nên cài đặt JDK trên Production Server?**
   *Gợi ý:* Gây lãng phí tài nguyên (dung lượng) và tăng bề mặt tấn công (attack surface) vì JDK chứa các công cụ như trình biên dịch, công cụ phân tích bộ nhớ.
4. **Trình biên dịch (Compiler) nào tối ưu hóa hiệu năng chương trình Java: `javac` hay trình biên dịch bên trong JVM?**
   *Gợi ý:* JIT Compiler (bên trong JVM) tại thời điểm Runtime thực hiện tối ưu hóa sâu nhất. `javac` chỉ làm nhiệm vụ kiểm tra cú pháp và dịch thô ra bytecode.

## 12. Exercises

**Bài tập lý thuyết:**
1. Vẽ một sơ đồ Venn (sơ đồ tập hợp) thể hiện mối quan hệ giữa JDK, JRE, và JVM. Liệt kê ít nhất 2 thành phần con bên trong mỗi tập hợp.

**Bài tập thực hành (Nâng cao):**
2. Tìm hiểu về công cụ `jlink` trong Java 11+. Mở terminal, sử dụng lệnh `jlink` để tạo ra một custom JRE chỉ chứa duy nhất module `java.base`. So sánh dung lượng của custom JRE này so với thư mục JDK gốc của bạn. (Gợi ý lệnh: `jlink --add-modules java.base --output my-custom-jre`).

## 13. References

- [JEP 220: Modular Run-Time Images (Sự biến mất của JRE truyền thống)](https://openjdk.org/jeps/220)
- [JEP 282: jlink: The Java Linker](https://openjdk.org/jeps/282)
- [The Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html)
