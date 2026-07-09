# 10 - Môi trường Phát triển (Development Environment)

## 1. Purpose

Bạn đã học xong toàn bộ phần lý thuyết nền tảng (Foundation) về cách Java hoạt động. Giờ là lúc xắn tay áo lên và bắt đầu code!
Nhưng khoan đã, lập trình viên Java chuyên nghiệp KHÔNG viết code bằng Notepad và KHÔNG gõ lệnh `javac` bằng tay mỗi ngày. Họ sử dụng những cỗ máy hạng nặng. Chương này hướng dẫn bạn trang bị "Vũ khí" (IDE và Build Tools) chuẩn Enterprise trước khi bước vào Phần 2.

## 2. Prerequisite

- Hiểu khái niệm JDK, JRE (Đã học ở bài 03).

## 3. Overview

Hệ sinh thái công cụ của Java được đánh giá là số 1 thế giới về độ thông minh và trưởng thành. 
Để tạo ra một dự án Java, bạn cần 3 thứ:
1. **JDK (Nền tảng):** Nơi cung cấp trình biên dịch và JVM.
2. **IDE (Môi trường phát triển tích hợp):** Chỗ để bạn gõ code. Nó tự động báo lỗi cú pháp ngay khi bạn vừa gõ sai, gợi ý code, và tự động gọi JDK để biên dịch ngầm.
3. **Build Tool (Công cụ quản lý dự án):** Giúp bạn tải các thư viện của bên thứ 3 (như kết nối Database, xử lý Excel) từ Internet về máy một cách tự động, đồng thời chuẩn hóa cấu trúc thư mục.

## 4. Core Concept

**1. Chọn JDK (Java Development Kit)**
Như đã phân tích ở bài 02, tuyệt đối không dùng Oracle JDK cho mục đích thương mại.
Khuyên dùng: **Eclipse Adoptium (Temurin)** bản LTS (Java 17 hoặc Java 21).

**2. Chọn IDE (Vũ khí chính)**
- **IntelliJ IDEA:** Vị vua không ngai của thế giới Java hiện tại. Hơn 90% công ty công nghệ lớn sử dụng nó. Thông minh, mạnh mẽ, hỗ trợ Refactoring (tái cấu trúc code) tuyệt đỉnh. (Bạn có thể dùng bản Community miễn phí).
- **Eclipse:** Lão tướng cổ điển. Vẫn còn rất nhiều công ty tài chính, ngân hàng xài vì thói quen và nó hoàn toàn miễn phí. Giao diện hơi cũ.
- **VS Code:** Nhẹ, nhanh, phù hợp cho các dự án nhỏ hoặc Microservices, nhưng thiếu độ sâu về phân tích code so với IntelliJ.

**3. Chọn Build Tool (Quản lý thư viện)**
- **Maven:** Chuẩn mực quốc tế. Mọi dự án Java đều có thể dùng Maven. Nó quản lý thư viện qua file cấu hình `pom.xml` (viết bằng XML).
- **Gradle:** Hậu bối của Maven, tốc độ build nhanh hơn nhờ cơ chế Cache. Cấu hình bằng file `build.gradle` (viết bằng ngôn ngữ Groovy hoặc Kotlin). Được Android dùng làm chuẩn mặc định.

## 5. Internal Mechanism

**IDE hoạt động như thế nào?**
Khi bạn gõ code trong IntelliJ, nó không đợi bạn gõ xong mới kiểm tra lỗi. Nó tích hợp một trình biên dịch ngầm (Incremental Compiler). Mỗi ký tự bạn gõ, nó âm thầm dịch thử sang Bytecode. Nhờ vậy, nếu bạn quên dấu chấm phẩy `;`, nó gạch đít màu đỏ ngay lập tức. Tính năng này giúp tiết kiệm hàng ngàn giờ Debug.

**Cấu trúc thư mục chuẩn (Maven/Gradle Standard Layout):**
```text
my-project/
├── src/
│   ├── main/
│   │   ├── java/       <-- Nơi chứa code chính của bạn
│   │   └── resources/  <-- Nơi chứa file cấu hình, hình ảnh (.properties, .xml)
│   └── test/
│       ├── java/       <-- Nơi chứa code Kiểm thử (Unit Test)
│       └── resources/
├── pom.xml             <-- (Hoặc build.gradle) Khai báo thư viện
└── target/             <-- Nơi chứa các file .class sau khi biên dịch (Sẽ tự tạo)
```

## 6. Example

Một file `pom.xml` cơ bản của Maven để tải thư viện (Ví dụ tải thư viện Gson của Google để xử lý JSON):

```xml
<project>
    <!-- Thông tin dự án của bạn -->
    <groupId>com.mycompany</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0</version>

    <dependencies>
        <!-- Khai báo thư viện bên thứ 3 muốn dùng -->
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.10.1</version>
        </dependency>
    </dependencies>
</project>
```
Khi bạn ấn nút "Reload", Maven sẽ tự động lên kho lưu trữ trung tâm (Maven Central), tải file `gson-2.10.1.jar` về cất vào máy của bạn và báo cho IntelliJ biết. Bạn không bao giờ phải đi tải file `.jar` bằng tay trên trình duyệt nữa!

## 7. Common Mistakes

- **Lỗi Newbie: Đưa các thư mục rác lên Git (Github/Gitlab)**
  Khi làm việc nhóm, bạn tuyệt đối KHÔNG ĐƯỢC commit thư mục `.idea`, `.settings`, hay `target/` lên Git. Đó là các thư mục cấu hình riêng của IDE trên máy cá nhân và các file `.class` biên dịch cục bộ. Đưa lên sẽ gây xung đột (Conflict) ngay lập tức với người khác.
  *Giải pháp:* Luôn tạo file `.gitignore` để chặn các thư mục này.

- **Thêm thư viện bằng tay thay vì dùng Maven:**
  Nhiều bạn tải file `.jar` từ mạng về rồi dán vào thư mục `lib/`. Cách này cực kỳ sai lầm, vì khi chuyển source code sang máy người khác, họ sẽ không có file jar đó và dự án báo lỗi mịt mù. Hãy để Maven/Gradle làm việc đó.

## 8. Edge Cases

- **Xung đột cấu hình JDK (Invalid source release):**
  Máy tính của bạn cài Java 17, nhưng dự án trong IntelliJ lại cấu hình "Language Level" là Java 8. Hoặc ngược lại. Kết quả là bạn code cú pháp mới của Java 17 nhưng khi build lại báo lỗi. Phải luôn đảm bảo Project JDK và Language Level trong IDE đồng nhất với nhau.

## 9. Performance Consideration

IntelliJ IDEA là một con quái vật ngốn RAM (vì nó phải liên tục phân tích cú pháp (Index) toàn bộ project của bạn để gợi ý code tức thì).
Để code Java mượt mà trên các IDE hiện đại, máy tính của bạn nên có tối thiểu 16GB RAM. Nếu chỉ có 8GB RAM, hãy cân nhắc xài VS Code hoặc dùng Eclipse nhẹ hơn.

## 10. Best Practices

- **Học phím tắt (Shortcuts):** Sức mạnh thực sự của IDE nằm ở phím tắt. 
  - `Shift + Shift`: Tìm kiếm mọi thứ.
  - `Alt + Enter`: Sửa lỗi nhanh / Gợi ý code.
  - `Ctrl + Alt + L`: Tự động format code cho đẹp.
  (Việc xài chuột quá nhiều trong IDE được coi là "nghiệp dư").
- **Cài đặt Plugin:** Hãy cài plugin **SonarLint** vào IDE. Nó đóng vai trò như một người thầy khó tính, sẽ nhắc nhở ngay lập tức nếu bạn viết code bẩn (Code smells) hoặc vi phạm best practices.

## 11. Interview Questions

1. **Sự khác biệt giữa Maven và Gradle là gì?**
   *Gợi ý:* Maven là chuẩn cũ, dùng XML cấu hình, rất chặt chẽ nhưng dài dòng. Gradle mới hơn, dùng Groovy/Kotlin, linh hoạt hơn và tốc độ build nhanh hơn nhiều nhờ cơ chế Build Cache và Incremental Build.
2. **Tại sao lại có hai thư mục `src/main` và `src/test` tách biệt?**
   *Gợi ý:* Để tách bạch hoàn toàn mã nguồn chạy thực tế (Production code) và mã kiểm thử (Test code). Khi Maven đóng gói ứng dụng (lệnh `mvn package`), nó chỉ lấy code trong thư mục `main`, giúp file đóng gói cuối cùng nhẹ gọn và không bị lẫn mã kiểm thử rác vào hệ thống thực.

## 12. Exercises

**Thực hành Cài đặt:**
1. Tải và cài đặt JDK (Eclipse Adoptium Temurin 17).
2. Tải và cài đặt IntelliJ IDEA Community.
3. Mở IntelliJ, chọn `New Project`. Tại phần Build system, chọn `Maven`. JDK chọn bản 17 vừa cài.
4. Xóa dòng code mẫu, tự gõ lại lệnh `System.out.println("Hello Java!");`. Chú ý xem IntelliJ gợi ý lệnh (Auto-complete) nhanh như thế nào.

## 13. References

- [JetBrains - Getting Started with IntelliJ IDEA](https://www.jetbrains.com/help/idea/getting-started.html)
- [Maven - In 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
