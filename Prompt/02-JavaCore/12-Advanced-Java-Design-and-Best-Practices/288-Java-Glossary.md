```yaml
Difficulty: Easy
Prerequisites:
  - Tất cả các bài trước trong giáo trình
Estimated Reading Time: 15 min
Estimated Practice Time: Life-time
Interview Frequency: N/A
Production Importance: N/A
Java Version:
  - All versions
```

# 288 - Từ Điển Thuật Ngữ (Java Glossary) (Bản Bách Khoa Toàn Thư)

Đọc tài liệu tiếng Anh mà không hiểu thuật ngữ? Bảng từ vựng này sẽ là cứu cánh của bạn.

---

## 1. Môi Trường & Thực Thi (Environment & Execution)

- **JDK (Java Development Kit):** Bộ công cụ phát triển Java (Chứa JRE, Compiler `javac`, và các tool debug). Dành cho Coder.
- **JRE (Java Runtime Environment):** Môi trường chạy Java (Chứa JVM và thư viện chuẩn). Dành cho Người dùng cuối (User) chỉ muốn chạy App.
- **JVM (Java Virtual Machine):** Máy ảo Java. Nơi thực sự thông dịch mã Bytecode thành mã Máy, quản lý RAM và thu gom rác.
- **JIT (Just-In-Time Compiler):** Trình biên dịch siêu tốc nằm trong JVM. Khi app đang chạy, nó tự động tìm các đoạn code chạy nhiều lần (Hot-spot) và dịch sẵn chúng thành mã máy siêu tốc.
- **AOT (Ahead-Of-Time Compiler):** Công nghệ mới (GraalVM). Dịch code Java thẳng thành mã máy (Native image) TRƯỚC khi chạy (Giống C/C++), giúp khởi động trong 0.1 giây (Không cần JIT/JVM nữa). Thích hợp làm Microservices.

---

## 2. Kiến Trúc Lõi (Core Concepts)

- **Bytecode:** Mã trung gian của Java (File `.class`). Đọc được bởi mọi hệ điều hành miễn là có JVM ("Write Once, Run Anywhere").
- **API (Application Programming Interface):** Giao diện lập trình ứng dụng. Là cái menu cho phép 2 hệ thống (hoặc 2 class) nói chuyện với nhau mà không cần biết cách nấu nướng bên trong.
- **Library (Thư viện):** Tập hợp các class người khác viết sẵn để bạn gọi (Ví dụ: Thư viện Toán học `Math`, Thư viện JSON Jackson). *Bạn gọi Thư viện.*
- **Framework (Khung sườn):** Một hệ thống đồ sộ định nghĩa sẵn "luật chơi" và luồng chạy (Control Flow). Bạn nhét code của bạn vào khung, Framework sẽ tự động gọi code của bạn lúc cần. (Ví dụ: Spring). *Framework gọi Bạn.*
- **SDK (Software Development Kit):** Bộ công cụ toàn diện. (Thường bao gồm Library, API, Tài liệu, Tool dòng lệnh).

---

## 3. Bộ Nhớ & Đồng Bộ (Memory & Concurrency)

- **Heap:** Vùng nhớ dùng chung khổng lồ, nơi lưu trữ TẤT CẢ các đối tượng (`new Object()`). Được quản lý bởi Garbage Collector.
- **Stack:** Vùng nhớ cục bộ của TỪNG luồng (Thread). Lưu các biến nguyên thủy (int, boolean) và con trỏ trỏ ra Heap. Gọi hàm xong là tự động bị xóa, rất nhanh.
- **Garbage Collector (GC):** Anh lao công tự động dọn dẹp các đối tượng trên Heap không còn ai sử dụng (Không còn con trỏ trỏ tới).
- **Metaspace (Class Space):** Vùng nhớ (không nằm trong Heap, nằm ở RAM máy tính) chứa cấu trúc của các Class (Tên hàm, biến static) sau khi ClassLoader nạp vào. (Trước Java 8 gọi là PermGen).
- **Thread-safe (An toàn đa luồng):** Một class được gọi là Thread-safe nếu có hàng trăm Thread cùng gọi vào nó mà kết quả vẫn chính xác, không bị sập hay sai số.
- **Race Condition (Tình trạng tương tranh):** Lỗi xảy ra khi 2 Thread cùng tranh nhau sửa 1 biến cùng lúc, dẫn đến mất mát dữ liệu (Tính năng đếm view youtube hay bị lỗi này).

---

## 4. Đặc Tính Hướng Đối Tượng & Mã Nguồn

- **Mutability (Tính có thể thay đổi):** Đối tượng có hàm setter, cho phép sửa đổi dữ liệu sau khi tạo.
- **Immutability (Tính bất biến):** Đối tượng tạo ra xong là "chết cứng", không thể sửa (Ví dụ: `String`, `Integer`). Muốn sửa phải đẻ ra object mới.
- **Boilerplate Code (Mã rập khuôn):** Những đoạn code dài lê thê lặp đi lặp lại chỉ để thiết lập cấu trúc mà không có ý nghĩa nghiệp vụ (Ví dụ: Getter, Setter, Constructors). (Lombok ra đời để diệt trừ Boilerplate).
- **Serialization (Tuần tự hóa):** Biến một đối tượng trong RAM thành một luồng Bytes (hoặc chuỗi JSON) để lưu ra file hoặc ném qua mạng.
- **Deserialization (Giải tuần tự hóa):** Lấy luồng Bytes/JSON đọc lại và lắp ráp thành đối tượng trong RAM.
- **Reflection (Phản xạ):** "Phép thuật đen" của Java. Khả năng một class có thể soi gương và biết được cấu trúc của chính nó lúc đang chạy (Runtime). Giúp truy cập các biến `private` và khởi tạo động. (Spring dùng cái này rất nhiều).
- **Annotation (Chú thích):** Siêu dữ liệu (Metadata) gắn vào class/hàm bằng dấu `@`. Giúp báo hiệu cho Framework (như Spring) biết phải làm gì với class đó lúc khởi chạy. (Ví dụ: `@Override`, `@Service`).

---

## 5. Các Mẫu Thiết Kế (Design Patterns)

- **Creational (Nhóm Khởi tạo):** Cách tạo ra các đối tượng một cách tinh tế. (Singleton, Factory, Builder).
- **Structural (Nhóm Cấu trúc):** Cách lắp ráp các class lại với nhau để tạo cấu trúc lớn hơn. (Adapter, Decorator, Facade, Proxy).
- **Behavioral (Nhóm Hành vi):** Cách các đối tượng nói chuyện, ủy quyền và phối hợp xử lý thuật toán. (Strategy, Observer, State, Command, Chain of Responsibility, Template Method, Visitor).

*(Chúc mừng bạn đã hoàn thành giáo trình Java Core. Hãy lưu lại trang này!)*
