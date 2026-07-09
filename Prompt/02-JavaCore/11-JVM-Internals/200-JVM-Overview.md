# 01 - Kiến trúc tổng quan JVM (JVM Architecture)

## 1. Purpose

Chào mừng bạn đến với **Module 03 - JVM and Runtime**. Ở các module trước, chúng ta chỉ quan tâm đến việc "viết code sao cho đúng cú pháp và nguyên lý". Từ chương này, chúng ta sẽ lặn sâu xuống tầng đáy của Java: Khám phá cách máy ảo thực sự chạy đoạn code đó.
Chương này cung cấp bức tranh toàn cảnh (Big Picture) về **Kiến trúc Máy ảo Java (JVM Architecture)**. Mục tiêu là giúp bạn nhớ được 3 khối thành phần lõi của JVM và luồng đi của mã nguồn từ ổ cứng lên tới CPU. 

## 2. Prerequisite

- Đã hoàn thành Module 01 (Đặc biệt hiểu rõ khái niệm Bytecode) và Module 02 (OOP).
- Phân biệt được sự khác nhau giữa File `.java` và File `.class`.

## 3. Overview

**JVM (Java Virtual Machine)** không phải là một cỗ máy vật lý bằng sắt thép. Nó là một chương trình phần mềm (software) giả lập một chiếc máy tính ảo.
Chiếc máy tính ảo này có RAM riêng, có "CPU" riêng (Execution Engine), và hệ thống nạp dữ liệu riêng (Class Loader).
Khi bạn gõ lệnh `java MainClass` trên Terminal, hệ điều hành (Windows/Linux) sẽ cấp phát một vùng nhớ và chạy một tiến trình (Process). Tiến trình đó chính là một thể hiện (Instance) của JVM.

## 4. Core Concept

Kiến trúc của JVM được thiết kế cực kỳ tinh xảo, chia làm 3 hệ thống con (Subsystems) chính:

1. **Class Loader Subsystem (Hệ thống nạp lớp):**
   Đóng vai trò như người thủ thư. Nó chịu trách nhiệm tìm file `.class` trên ổ cứng đĩa, đọc dữ liệu nhị phân (Bytecode), kiểm tra an toàn (Verify) và đẩy nó vào bộ nhớ RAM.
2. **Runtime Data Areas (Vùng nhớ lúc chạy):**
   Đây chính là "RAM ảo" của JVM. Không gian bộ nhớ này được chia nhỏ thành 5 khu vực chuyên biệt (Method Area, Heap, Stack, PC Register, Native Method Stack) để cất giữ đối tượng, biến, và lịch sử gọi hàm.
3. **Execution Engine (Bộ máy thực thi):**
   Đóng vai trò như "CPU ảo" của JVM. Nó lấy Bytecode từ vùng nhớ, dịch từng dòng sang Mã máy (Native code) của hệ điều hành thực tế (Windows/Mac) để phần cứng thực thi. Nó bao gồm Interpreter (Trình thông dịch), JIT Compiler (Trình biên dịch tức thời) và Garbage Collector (Bộ thu gom rác).

## 5. Internal Mechanism

### JVM Specification vs. JVM Implementation
- **JVM Specification (Đặc tả):** Là một tài liệu do hãng Sun (nay là Oracle) viết ra, quy định lý thuyết rạch ròi: "Bất kỳ ai làm ra JVM cũng phải có 3 bộ phận này, phải tuân thủ tập lệnh bytecode này...". Nó chỉ là lý thuyết, giống như bản vẽ thiết kế nhà.
- **JVM Implementation (Bản cài đặt):** Là đoạn code thực sự (thường viết bằng C/C++) được hiện thực hóa từ tài liệu trên. Khác với code Java, bản thân JVM phải được biên dịch cụ thể cho từng hệ điều hành. Bản cài đặt nổi tiếng nhất và mặc định của chúng ta hiện nay là **HotSpot JVM** (của Oracle). Ngoài ra còn có OpenJ9 (của IBM) hay GraalVM.

## 6. Example

Dưới đây là Sơ đồ tổng quan luồng đi của kiến trúc JVM:

```text
[Ổ đĩa C:]
    |
    | (1. File .class)
    v
+-----------------------------------------------------------+
|                      J V M   A R C H I T E C T U R E      |
|                                                           |
|  +-----------------------------------------------------+  |
|  |           1. CLASS LOADER SUBSYSTEM                 |  |
|  |  (Loading) -> (Linking / Verifying) -> (Init)       |  |
|  +-----------------------------------------------------+  |
|                            |                              |
|                            v (2. Đưa vào Memory)          |
|  +-----------------------------------------------------+  |
|  |           2. RUNTIME DATA AREAS (Memory)            |  |
|  |  [Method Area] [Heap] [Stack] [PC Reg] [Native]     |  |
|  +-----------------------------------------------------+  |
|                            |                              |
|                            v (3. Đọc và Chạy)             |
|  +-----------------------------------------------------+  |
|  |           3. EXECUTION ENGINE                       |  |
|  |  [Interpreter]  [JIT Compiler]  [Garbage Collector] |  |
|  +-----------------------------------------------------+  |
|                            |                              |
|                            v (4. JNI)                     |
+-----------------------------------------------------------+
                             |
    +-------------------------------------------------+
    |  NATIVE METHOD INTERFACE (JNI) & C/C++ LIBRARIES|
    +-------------------------------------------------+
```

## 7. Common Mistakes

- **Lầm tưởng JVM là một "Phần cứng":**
  Nhiều người mới nghe "Máy ảo" (Virtual Machine) lại tưởng nhầm nó giống như VMWare hay VirtualBox (giả lập cả hệ điều hành). Không, JVM là *Application/Process Virtual Machine*. Nó chỉ nằm trên tầng Ứng dụng, và một khi ứng dụng Java kết thúc, cái máy ảo này cũng bốc hơi.
- **Nhầm lẫn giữa Java và C++ về bộ nhớ:**
  Trong C++, lập trình viên phải trực tiếp xin hệ điều hành cấp RAM (hàm `malloc`). Trong Java, lập trình viên không bao giờ đụng tay tới hệ điều hành. Chúng ta chỉ "xin" JVM (từ khóa `new`), và JVM sẽ đứng ra xin hệ điều hành một cục RAM bự (Heap) rồi tự chia nhỏ cho chúng ta dùng.

## 8. Edge Cases

### JNI - Cánh cửa giao tiếp với hệ điều hành (Native Method Interface)
Bạn có bao giờ thắc mắc: "Java chạy trên máy ảo, vậy làm sao lệnh `System.out.println()` lại có thể hiển thị chữ lên màn hình Terminal vật lý? Làm sao Java đọc được đồng hồ của máy tính?".
Bởi vì JVM không thể tự làm chuyện đó. Dưới đáy của kiến trúc JVM, có một cổng kết nối gọi là **JNI (Java Native Interface)**. Cổng này cho phép Execution Engine gọi thẳng vào các thư viện `C/C++ (.dll trên Windows hoặc .so trên Linux)` do hệ điều hành cung cấp để thao tác với phần cứng vật lý.

## 9. Performance Consideration

- **Nút thắt cổ chai ở Execution Engine:**
  Ban đầu, Java mang tiếng là "chậm như sên". Lý do là bộ Interpreter (Trình thông dịch) của Execution Engine dịch bytecode theo kiểu *dịch đến đâu chạy đến đó* từng dòng một, lặp đi lặp lại rất tốn thời gian.
  Tuy nhiên, nhờ sự xuất hiện của **JIT (Just-In-Time) Compiler**, nó có khả năng "đánh hơi" (profiling) những đoạn code chạy lặp lại nhiều lần (Hot spots) và dịch cứng nó sang mã máy chỉ 1 lần duy nhất, rồi lưu vào cache. Nhờ thế, HotSpot JVM hiện đại có tốc độ đuổi sát nút C/C++.

## 10. Best Practices

- **Có tư duy Tầng đáy (Low-level thinking):**
  Trong Enterprise, khi ứng dụng bị sập với lỗi huyền thoại `OutOfMemoryError`, bạn không thể giải quyết bằng cách ngồi dò từng dòng code Java. Lúc này, bạn phải nhớ ngay đến sơ đồ kiến trúc ở trên: "Nó đang bị đầy ở vùng nhớ nào? Heap hay Method Area?". Từ đó dùng các tham số cấu hình JVM (`-Xmx`, `-Xms`) để giải quyết. Kiến trúc JVM là chìa khóa để trở thành Senior Developer.

## 11. Interview Questions

1. **JVM Architecture bao gồm những thành phần cốt lõi nào?**
   *Gợi ý:* 3 thành phần cốt lõi: Class Loader (Nạp class), Runtime Data Areas (Vùng nhớ RAM ảo), và Execution Engine (Thực thi lệnh). Kèm theo đó là JNI để gọi thư viện C/C++.
2. **Sự khác biệt giữa JVM Specification và HotSpot là gì?**
   *Gợi ý:* Specification là bản đặc tả kỹ thuật/lý thuyết (Quy định JVM phải làm gì). HotSpot là một Implementation thực tế viết bằng C++ (Hiện thực hóa cách làm điều đó như thế nào).
3. **Khi một tiến trình Java kết thúc, vùng nhớ của JVM sẽ ra sao?**
   *Gợi ý:* Vì JVM cũng chỉ là một Process của Hệ điều hành. Khi nó kết thúc (chủ động qua `System.exit()` hoặc chạy xong), hệ điều hành sẽ thu hồi lại toàn bộ RAM mà nó đã cấp cho JVM.

## 12. Exercises

**Khám phá HotSpot JVM trên máy tính của bạn:**
1. Viết một file `Main.java` có một vòng lặp vô hạn đơn giản: `while(true) { Thread.sleep(1000); }`. Biên dịch và chạy nó trên Terminal.
2. Mở một cửa sổ Terminal mới (không tắt cái cũ), gõ lệnh `jps` (Java Virtual Machine Process Status Tool). Bạn sẽ thấy danh sách các JVM Process đang chạy cùng với mã PID của chúng. Tìm PID của file Main vừa chạy.
3. Gõ lệnh `java -version` và quan sát kết quả in ra. Bạn sẽ thấy dòng chữ xác nhận bạn đang dùng Implementation nào (Ví dụ: `Java HotSpot(TM) 64-Bit Server VM`).

## 13. References

- [The Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html)
- [Baeldung - JVM Architecture](https://www.baeldung.com/jvm-architecture)
