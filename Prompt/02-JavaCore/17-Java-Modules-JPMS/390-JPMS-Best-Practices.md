```yaml
Difficulty: Hard
Prerequisites:
  - Toàn bộ Phase 17 (382-389)
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Tư duy kiến trúc)
Interview Frequency: High (Câu hỏi tình huống Migration Java 8 -> 17)
Production Importance: Extreme (Kinh nghiệm xương máu khi nâng cấp phiên bản)
Java Version:
  - Java 9+
```

# 390 - Kinh Thánh Sinh Tồn (JPMS Best Practices) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Thực tế đáng buồn: Đa số dự án Java Enterprise (Spring Boot, Quarkus, Micronaut) hiện tại vẫn CHƯA chính thức áp dụng JPMS (Vẫn chạy ở chế độ Unnamed Module / Classpath mode).
Tuy nhiên, bạn BẮT BUỘC phải hiểu JPMS vì:
1. Bản thân JDK đã là Modular. Khi nâng cấp Java 8 → 11 → 17 → 21, bạn sẽ va phải hàng rào Module của JDK.
2. Các thư viện lớn (Jackson, Hibernate, Guava) đã bắt đầu ship `module-info.class` trong JAR.
3. Công cụ `jlink` giúp bạn tạo Docker Image siêu nhẹ (Tiết kiệm tiền Cloud).

Bài học này là bản tổng kết Sinh tồn giúp bạn giải quyết 90% vấn đề JPMS gặp trên thực tế.

---

## 2. Checklist Sinh Tồn

**1. Không Cần Vội Chuyển Toàn Bộ Dự Án Sang JPMS**
- Nếu dự án Spring Boot đang chạy ổn định trên Classpath mode, ĐỪNG TỐN THỜI GIAN viết `module-info.java` cho toàn bộ 200 Modules.
- JPMS phát huy tối đa sức mạnh ở CÁC THƯ VIỆN MÃ NGUỒN MỞ (Libraries) nơi bạn cần kiểm soát chặt API public. Đối với Application code (Code nghiệp vụ), lợi ích không đáng kể.
- **Quy tắc:** Nếu bạn viết Library → Nên có `module-info.java`. Nếu bạn viết Application → Tùy chọn.

**2. Thuộc Lòng Bộ Cờ Cứu Sinh (Khi Nâng Cấp Java)**
Khi nâng cấp từ Java 8 lên Java 11/17/21, bạn sẽ gặp 3 loại lỗi thường xuyên:

| Lỗi | Nguyên Nhân | Cờ Cứu Sinh |
|---|---|---|
| `InaccessibleObjectException` | Thư viện cũ dùng Reflection truy cập class nội bộ JDK | `--add-opens java.base/java.lang=ALL-UNNAMED` |
| `ClassNotFoundException` (Class từ JDK cũ bị xóa) | Ví dụ: `javax.xml.bind` (JAXB) bị loại khỏi JDK 11 | Thêm dependency Maven: `jakarta.xml.bind:jakarta.xml.bind-api` |
| `Package ... is accessible from more than one module` | 2 JAR cùng chứa Package trùng tên (Split Package) | Loại bỏ 1 trong 2 JAR, hoặc dùng `--patch-module` |

**3. Cẩn Thận Với "Split Package" (Package Bị Xẻ Đôi)**
Đây là lỗi KHÔNG THỂ xảy ra trước Java 9, nhưng LÀ CƠN ÁC MỘNG trên JPMS.
- JPMS quy định: Một Package CHỈ ĐƯỢC tồn tại trong ĐÚNG MỘT Module. 
- Nếu bạn có 2 JAR file, cả 2 đều chứa Package `com.google.common.base` (Ví dụ: Guava phiên bản cũ bị tách nhiều JAR), JVM sẽ từ chối khởi động.
- Giải pháp: Hợp nhất các JAR lại (Shade/Fat JAR), hoặc loại bỏ bản trùng.

**4. Sử Dụng `jdeps` Để Kiểm Tra Trước Khi Nâng Cấp**
JDK cung cấp sẵn công cụ dòng lệnh **`jdeps`** (Java Dependency Analyzer). 
Chạy lệnh:
`jdeps --jdk-internals myapp.jar`
Nó sẽ quét toàn bộ file JAR của bạn và liệt kê TẤT CẢ các class nội bộ JDK mà code (hoặc thư viện) của bạn đang lén lút sử dụng. (Ví dụ: `sun.misc.Unsafe`, `com.sun.org.apache.xerces`). Đây chính là những chỗ sẽ bị CHẶN khi bạn nâng cấp Java.

**5. Khai Thác `jlink` Cho Docker Image Siêu Nhẹ**
Nếu ứng dụng của bạn chỉ cần Module `java.base` và `java.sql`, bạn có thể dùng `jlink` để đóng gói một JRE tùy chỉnh (Custom JRE):
`jlink --module-path $JAVA_HOME/jmods --add-modules java.base,java.sql --output custom-jre`
Kết quả: Một thư mục `custom-jre` chỉ nặng ~30-40MB thay vì 200MB. Đẩy vào Docker sẽ giảm dung lượng Image cực kỳ đáng kể, tiết kiệm thời gian Pull/Deploy và tiền lưu trữ trên AWS ECR.

---

## 3. Bảng Tóm Tắt Toàn Bộ Từ Khóa JPMS

| Từ Khóa | Ví Dụ | Mục Đích |
|---|---|---|
| `module` | `module com.lucky.core { }` | Khai báo tên Module |
| `requires` | `requires java.sql;` | Phụ thuộc bắt buộc |
| `requires transitive` | `requires transitive com.lucky.api;` | Phụ thuộc bắc cầu |
| `requires static` | `requires static org.slf4j;` | Phụ thuộc tùy chọn (Compile-time) |
| `exports` | `exports com.lucky.core.api;` | Xuất khẩu Package |
| `exports ... to` | `exports com.lucky.internal to com.lucky.service;` | Xuất khẩu có chọn lọc |
| `opens` | `opens com.lucky.entity;` | Mở cửa Reflection |
| `opens ... to` | `opens com.lucky.dto to jackson.databind;` | Mở Reflection chọn lọc |
| `open module` | `open module com.lucky.app { }` | Mở toàn bộ Module cho Reflection |
| `uses` | `uses com.lucky.spi.PaymentGateway;` | Khai báo tiêu dùng Service |
| `provides ... with` | `provides PaymentGateway with VNPayImpl;` | Cung cấp Service Implementation |

---

## 4. Lời Kết Của Phase 17

Hệ thống Module (JPMS) là một bước tiến lớn trong lịch sử Java. Dù tốc độ áp dụng còn chậm ở tầng Application, nhưng ở tầng JDK và Library, nó đã trở thành hiện thực không thể đảo ngược. Mọi kỹ sư Java nghiêm túc đều cần hiểu JPMS để:
- Nâng cấp Java mà không sợ lỗi Reflection.
- Tối ưu Docker Image bằng `jlink`.
- Thiết kế thư viện chuyên nghiệp với API rõ ràng.

Chúc mừng bạn đã hoàn thành Phase 17!

---

## 5. References & Cross References
- **See Also**: Toàn bộ nội dung Phase 17 (382-389).
- **Concept**: JPMS Best Practices, jdeps, jlink, Split Package, Migration Guide.
