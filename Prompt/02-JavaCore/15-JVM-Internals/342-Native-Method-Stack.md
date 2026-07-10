```yaml
Difficulty: Easy
Prerequisites:
  - 340-Stack-Area
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: Low (Trừ khi bạn làm việc với phần cứng, đồ họa, âm thanh qua JNI)
Java Version:
  - All versions
```

# 342 - Lãnh Sự Quán Của C/C++ (Native Method Stack) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Java là một ngôn ngữ bậc cao, chạy trong lồng kính của JVM. Tuy nhiên, có những việc mà cái lồng kính JVM đó "Lực bất tòng tâm":
- Đọc/Ghi tín hiệu card Mạng vật lý.
- Điều khiển Card đồ họa (GPU).
- Lấy thông tin nhiệt độ CPU của máy tính.

Để làm được những việc này, Java BẮT BUỘC phải nhờ vả các ngôn ngữ bậc thấp như C hoặc C++ (Những ngôn ngữ có quyền truy cập trực tiếp vào phần cứng). 
Công cụ để Java gọi hàm C/C++ được gọi là **JNI (Java Native Interface)**. (Bạn sẽ thấy từ khóa `native` xuất hiện rải rác trong mã nguồn JDK, ví dụ: `public native void start();` của lớp `Thread`).

Nhưng khi một Thread của Java nhảy sang chạy code C/C++, nó không thể dùng cái Bàn làm việc bình thường của nó (JVM Stack - Bài 340) được nữa. JVM phải trang bị cho Thread đó một cái bàn làm việc khác: **Native Method Stack (Ngăn xếp Phương thức Bản địa)**.

Kết thúc bài học, bạn sẽ hiểu vùng nhớ này dùng để làm gì và mối nguy hiểm của nó.

---

## 2. Đặc Điểm Của Native Method Stack

- **Thuộc sở hữu riêng tư (Thread-private):** Giống y hệt JVM Stack. Mỗi Thread sẽ có một Native Stack của riêng mình.
- **Nhiệm vụ:** Khi Thread gọi một hàm có chữ `native`, thay vì Push một cái Frame vào JVM Stack, nó sẽ Push một cái Frame vào Native Stack. Cái Frame này tuân thủ cấu trúc của C/C++ (Thường là C Stack).
- **Rủi ro tràn bộ nhớ:** Y hệt như JVM Stack. Nếu code C/C++ bị đệ quy vô hạn, nó cũng gây tràn và ném ra lỗi `StackOverflowError`. 

---

## 3. Lỗ Hổng Bảo Mật Chết Người (Lý do ít ai dùng JNI)

Cơ chế JNI (Và bộ nhớ Native Method Stack) là một thanh gươm sắc bén, nhưng nó CỰC KỲ NGUY HIỂM:

1. **Phá vỡ nguyên tắc WORA (Chạy mọi nơi):** Nếu bạn nhúng code C++ vào Java để thao tác với phần cứng Windows (file `.dll`). Phần mềm Java của bạn sẽ CHẾT NGAY LẬP TỨC khi mang sang Mac hoặc Linux (Do thư viện C++ không chạy chéo nền tảng được). Bạn phải tự tay biên dịch lại code C++ đó thành file `.so` trên Linux.
2. **Phá vỡ tấm khiên an ninh (Security):** Code Java chạy trong Sandbox của JVM, nên nếu code Java bị lỗi ngớ ngẩn (Chia cho 0, hoặc NullPointer), JVM sẽ bắt lại và quăng Exception, Server KHÔNG BỊ SẬP (Chỉ chết 1 Request). 
NHƯNG, code C/C++ chạy ở Native Stack KHÔNG CÓ SANDBOX! Nếu code C++ bị lỗi "Lỗi phân mảnh bộ nhớ - Segmentation Fault" (Thường do truy cập con trỏ rác), HỆ ĐIỀU HÀNH SẼ ĐÓNG BĂNG VÀ BẮN CHẾT TỨC KHẮC ỨNG DỤNG JAVA (JVM Crash). Bạn không có cơ hội gọi `try-catch` để cứu vãn. Server Spring Boot của bạn bốc hơi không để lại dấu vết.

=> *Lời khuyên:* Trừ khi bạn viết thư viện mã hóa lõi, xử lý Game 3D, hoặc làm Driver phần cứng. Trong 99.9% dự án Web Backend, ĐỪNG BAO GIỜ TỰ VIẾT HÀM NATIVE. Hãy dùng các thư viện đã được kiểm chứng.

---

## 4. Interview Questions

**1. [Kiến trúc] Tại sao gọi hàm Native (JNI) lại làm giảm hiệu năng (Chạy chậm đi) trong một số trường hợp, mặc dù ngôn ngữ C++ bản chất chạy nhanh hơn Java?**
- **Giải thích**: 
Mặc dù code C++ chạy nhanh, nhưng Quá trình **Băng qua biên giới (Boundary Crossing)** giữa thế giới JVM và thế giới C++ tốn RẤT NHIỀU CHI PHÍ CPU.
- JVM phải copy dữ liệu từ Java Heap sang định dạng mà C++ hiểu được (Marshalling).
- JIT Compiler (Trình biên dịch tức thời siêu tốc của JVM) không thể soi thấu vào bên trong code C++ để tối ưu hóa nó.
Do đó, nếu bạn gọi một hàm Native để làm những việc quá đơn giản (Ví dụ cộng 2 số), thời gian làm thủ tục "Vượt biên" còn lâu hơn thời gian tính toán thực tế. Dẫn đến hiệu năng tổng thể bị sụt giảm. Hàm Native chỉ thực sự tỏa sáng khi nó gánh một khối lượng công việc CỰC LỚN (Ví dụ xử lý 1GB Video).

---

## 5. References & Cross References
- **See Also**: [340-Stack-Area.md](340-Stack-Area.md), [341-PC-Register.md](341-PC-Register.md).
- **Concept**: JNI (Java Native Interface), C-Stack, Segmentation Fault.
