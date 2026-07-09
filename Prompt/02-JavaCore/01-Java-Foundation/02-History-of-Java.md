# 02 - Lịch sử Java (History of Java)

## 1. Purpose

Chương này sẽ đưa bạn ngược dòng thời gian về năm 1995 để hiểu tại sao Java lại được tạo ra. Mục tiêu là giúp bạn nắm bắt triết lý thiết kế cốt lõi của Java - **"Write Once, Run Anywhere"** (Viết một lần, chạy mọi nơi), và hiểu được các cột mốc phiên bản (Versions) định hình nên hệ sinh thái Java hiện đại, từ đó biết cách chọn phiên bản Java chuẩn cho dự án thực tế.

## 2. Prerequisite

- Đã đọc chương `01-Introduction.md`.

## 3. Overview

Vào đầu thập niên 1990, James Gosling cùng đội ngũ "Green Team" tại Sun Microsystems bắt tay vào dự án phát triển một ngôn ngữ cho các thiết bị điện tử gia dụng (như hộp truyền hình cáp). Ban đầu ngôn ngữ này được đặt tên là **Oak** (Cây sồi), sau đó đổi tên thành **Java** (Lấy cảm hứng từ hạt cà phê Java của Indonesia mà đội ngũ hay uống).
Sự bùng nổ của Internet (World Wide Web) vào năm 1995 đã thay đổi số phận của Java. Thay vì chạy trên tivi, Java trở thành ngôn ngữ thống trị trên Web (Applets), và sau đó thống trị mảng Backend (Enterprise Server) cho đến tận ngày nay.
Năm 2010, tập đoàn Oracle chính thức thâu tóm Sun Microsystems, đưa Java bước sang một kỷ nguyên mới.

## 4. Core Concept

**Các Cột Mốc Lịch Sử Lớn (Milestones):**
- **1996 - JDK 1.0:** Phiên bản đầu tiên, cực kỳ sơ khai.
- **2004 - Java 5 (J2SE 5.0):** Cột mốc thay đổi ngôn ngữ mạnh mẽ nhất thập kỷ đầu tiên với sự xuất hiện của *Generics*, *Annotations*, *Enums*, và *Autoboxing*.
- **2014 - Java 8:** **Vụ nổ Big Bang** của thế giới Java. Giới thiệu *Lambda Expressions* và *Stream API*, đưa tư duy Lập trình hàm (Functional Programming) vào Java. (Đây vẫn là phiên bản bị nhiều công ty "ôm khư khư" đến tận bây giờ).
- **2017 - Java 9:** Giới thiệu hệ thống Module (JPMS - Jigsaw) để module hóa bộ JDK cồng kềnh.
- **Java LTS (Long Term Support):** Các phiên bản được Oracle hỗ trợ dài hạn: **Java 11**, **Java 17**, và gần đây nhất là **Java 21** (2023 - Đột phá với Virtual Threads).

## 5. Internal Mechanism

Triết lý thiết kế định hình lịch sử Java: **WORA (Write Once, Run Anywhere)**.
Vào thập niên 90, nếu bạn viết code C/C++, bạn phải biên dịch nó ra mã máy riêng biệt cho Windows, sau đó sửa code và biên dịch lại cho Linux, cho Mac. Rất mệt mỏi!
James Gosling đã nảy ra ý tưởng: Thay vì dịch ra mã máy (Machine code), hãy dịch code Java ra một thứ mã trung gian gọi là **Bytecode**. Bytecode này KHÔNG CHẠY TRÊN BẤT CỨ HỆ ĐIỀU HÀNH NÀO, mà nó chạy trên một Cỗ máy ảo (Java Virtual Machine - JVM). 
Chỉ cần bạn cài JVM lên Windows, Linux hay Mac, cùng một file Bytecode đó sẽ chạy trơn tru ở mọi nơi.

## 6. Example

Đoạn code "Hello World" đã định hình toàn bộ thế giới Java suốt 3 thập kỷ:
```java
public class HelloWorld {
    // Hàm main: Điểm khởi đầu của mọi chương trình Java
    public static void main(String[] args) {
        System.out.println("Lịch sử bắt đầu từ đây!");
    }
}
```

## 7. Common Mistakes

- **Lầm tưởng kinh điển: "Java và JavaScript là họ hàng của nhau"**
  Hoàn toàn sai. JavaScript ban đầu có tên là Mocha, sau đổi thành LiveScript. Khi đó, Java đang cực kỳ "hot". Hãng Netscape đã quyết định đổi tên LiveScript thành **JavaScript** chỉ với mục đích marketing "ké" danh tiếng của Java. Bản chất hai ngôn ngữ này hoàn toàn khác biệt.
- **Lầm tưởng: "Java rất chậm"**
  Đây là định kiến từ những năm 2000. Ban đầu việc chạy Bytecode qua Máy ảo thực sự chậm hơn C++. Nhưng với sự ra đời của **JIT (Just-In-Time) Compiler** hiện đại, JVM có khả năng tự động tối ưu hóa mã byte thành mã máy ngay lúc Runtime, khiến hiệu năng Java hiện tại tiệm cận C/C++ và đè bẹp các ngôn ngữ kịch bản (Python, Ruby, Nodejs).

## 8. Edge Cases

- **Bản quyền: Oracle JDK vs OpenJDK**
  Năm 2018, Oracle tuyên bố thu phí bản quyền Oracle JDK cho mục đích thương mại. Sự kiện này từng gây chấn động cộng đồng. Rất may, mã nguồn của Java là mã nguồn mở (OpenJDK). Các công ty lớn như Amazon, Microsoft, Eclipse đã tự biên dịch và cung cấp các bản JDK miễn phí (như Amazon Corretto, Adoptium Temurin). Ngày nay, **90% dự án sử dụng OpenJDK** để tránh vấn đề bản quyền.

## 9. Performance Consideration

Trong thực tế doanh nghiệp hiện đại (kỷ nguyên Cloud và Docker), nếu bạn vẫn đang dùng **Java 8**, bạn đang lãng phí rất nhiều tiền cho Server. Java 8 không nhận diện tốt giới hạn RAM/CPU của Docker Container, dễ dẫn đến lỗi Out Of Memory bị Docker tự động kill.
Bắt đầu từ Java 11 (và tối ưu nhất ở Java 17/21), bộ JVM đã được tối ưu hóa cực tốt cho Cloud/Container (CGroup awareness), giúp tiết kiệm hàng đống RAM.

## 10. Best Practices

- **Enterprise Rule:** Tuyệt đối không dùng các phiên bản Non-LTS (ví dụ Java 10, 12, 16) cho môi trường Production (Chạy thực tế). Các bản này chỉ được hỗ trợ trong 6 tháng.
- Khi khởi tạo dự án mới, hãy luôn chọn **Java 17** hoặc **Java 21 (LTS)**. Hãy thuyết phục các công ty ngừng sử dụng Java 8.

## 11. Interview Questions

1. **Triết lý "Write Once, Run Anywhere" (WORA) hoạt động như thế nào?**
   *Gợi ý:* Compiler dịch source code ra Bytecode độc lập nền tảng. Sau đó, JVM ở mỗi hệ điều hành (Windows, Linux, Mac) sẽ đảm nhiệm việc đọc Bytecode và dịch nó thành mã máy tương ứng tại Runtime.
2. **Kể tên những tính năng đột phá xuất hiện trong Java 8?**
   *Gợi ý:* Lambda Expressions, Stream API, Optional, và java.time API.
3. **Tại sao bạn nên dùng OpenJDK thay vì Oracle JDK cho ứng dụng doanh nghiệp?**
   *Gợi ý:* Tránh rủi ro về mặt pháp lý và chi phí license bản quyền cực kỳ đắt đỏ của Oracle dành cho môi trường Production, trong khi OpenJDK hoàn toàn miễn phí và cấu trúc code bên trong là giống hệt nhau (100% TCK compliant).

## 12. Exercises

**Thực hành Lịch sử:**
1. Mở Terminal (CMD/PowerShell) trên máy của bạn.
2. Gõ lệnh: `java -version`.
3. Phân tích kết quả trả về. Nó báo là Oracle Corporation hay là Eclipse Adoptium? Phiên bản (version) là bao nhiêu? Nó có ghi chữ "LTS" không? (Nếu không có chữ LTS và version là một số lạ, hãy gỡ nó ra và cài lại một bản LTS tiêu chuẩn).

## 13. References

- [Oracle - The History of Java Technology](https://www.oracle.com/java/technologies/java-history.html)
- [Baeldung - Differences Between Oracle JDK and OpenJDK](https://www.baeldung.com/oracle-jdk-vs-openjdk)
