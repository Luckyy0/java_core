```yaml
Difficulty: Medium
Prerequisites:
  - Tất cả các bài trước trong giáo trình
Estimated Reading Time: 20 min
Estimated Practice Time: Life-time
Interview Frequency: Extreme (Tài liệu bắt buộc mang theo khi đi xin việc)
Production Importance: High (Định hướng sự nghiệp)
Java Version:
  - All versions
```

# 286 - Cẩm Nang Sống Sót Qua Buổi Phỏng Vấn Java (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Phỏng vấn xin việc (Đặc biệt là Java Backend) là một nghệ thuật, không phải cứ code giỏi là qua. Rất nhiều ứng viên Senior trượt vỏ chuối vì không biết cách diễn đạt kiến thức rành mạch, hoặc bị hỏi vặn vào những góc khuất của JVM.

Bài cẩm nang này không đưa ra câu hỏi cụ thể (vì mỗi mục trong giáo trình đã có phần Interview Questions), mà nó cung cấp **Chiến thuật (Strategy)** để đối phó với 3 vòng phỏng vấn kinh điển của các Tập đoàn công nghệ lớn: Vòng Lý thuyết, Vòng Live-Coding, và Vòng System Design (Thiết kế hệ thống).

---

## 2. Các Chủ Điểm Lý Thuyết Bất Di Bất Dịch

Dù công nghệ có thay đổi từ Java 8 lên Java 21, thì 5 cụm kiến thức (Pillars) sau đây VĨNH VIỄN không bao giờ cũ. Người phỏng vấn sẽ xoáy sâu vào đây để phân loại Fresher - Mid - Senior.

1. **Java Collections Framework (Bài 106 - 131):**
   - Sự khác biệt giữa `HashMap`, `ConcurrentHashMap`, `HashTable`.
   - Cơ chế hoạt động nội bộ của `HashMap` (Mảng + Danh sách liên kết + Cây đỏ đen, Load Factor).
   - Phân biệt `ArrayList` và `LinkedList` (Khi nào dùng cái nào dựa trên độ phức tạp O(1) và O(N)).
2. **Concurrency & Multithreading (Bài 161 - 179):**
   - Vòng đời của Thread. `wait()` vs `sleep()`.
   - Khái niệm Race Condition và Deadlock. Xử lý bằng `synchronized` và `Lock`.
   - Bộ nhớ chia sẻ (Shared Memory) và từ khóa `volatile`.
   - ThreadPool (`ExecutorService`) hoạt động thế nào.
3. **JVM Internals & Garbage Collection (Bài 209 - 241):**
   - Phân biệt Heap và Stack. Dữ liệu nào nằm ở đâu?
   - Quy trình dọn rác (Mark & Sweep). Phân biệt Minor GC và Full GC. Thế hệ Young và Old.
   - Vấn đề Memory Leak trong Java.
4. **OOP & Design Patterns (Bài 254 - 274):**
   - 4 Tính chất OOP (Đóng gói, Kế thừa, Đa hình, Trừu tượng).
   - 5 Nguyên lý SOLID. "Favor composition over inheritance".
   - Singleton (Tại sao là Anti-pattern), Factory, Builder, Strategy, Observer.
5. **Spring Framework (Bonus):** (Vì 99% Java dev làm Spring).
   - Khái niệm Inversion of Control (IoC) và Dependency Injection (DI) (Bài 260).
   - Bean Lifecycle và các loại Scope (Singleton vs Prototype).
   - Hoạt động của `@Transactional` và Spring AOP (Bài 269).

---

## 3. Chiến Thuật Vòng Live-Coding / Whiteboarding

Thường bạn sẽ được đưa 1 bài LeetCode (Easy/Medium) hoặc 1 bài toán Logic. Yêu cầu viết code ra giấy, lên bảng trắng, hoặc code trực tiếp có màn hình chia sẻ (Screen share).

**Quy tắc sinh tồn:**
1. **Tuyệt đối KHÔNG cắm đầu vào code ngay lập tức.** Nếu bạn viết code ngay, bạn Tạch!
2. **Clarify (Làm rõ đề bài):** Hỏi lại Interviewer các trường hợp góc (Edge cases). (Ví dụ: "Mảng đầu vào có thể null không?", "Số có thể âm không?", "Độ dài tối đa là bao nhiêu?").
3. **Nghĩ To (Think Out Loud):** Vừa nghĩ vừa nói ra miệng để người phỏng vấn nghe được. (Ví dụ: "Đầu tiên em nghĩ tới giải pháp dùng vòng lặp for kép (Brute-force) độ phức tạp O(N^2), nhưng cách này chậm. Em đang tính dùng HashMap để lưu lại vết, giảm thời gian xuống O(N) nhưng tốn thêm RAM..."). Interviewer quan tâm đến TƯ DUY của bạn hơn là kết quả chạy đúng.
4. **Dry Run (Chạy thử bằng mồm):** Sau khi viết code xong, đừng vội nộp bài. Lấy một ví dụ cụ thể, chỉ ngón tay vào từng dòng code và nói xem biến này hiện đang mang giá trị mấy. Điều này chứng tỏ bạn rất cẩn thận.

---

## 4. Chiến Thuật Vòng System Design (Thiết Kế Hệ Thống)

Vòng này dùng để ép giá lương của Senior/Tech Lead. Câu hỏi thường rất chung chung: "Hãy thiết kế hệ thống giống như Tiki/Shopee chịu tải 1 triệu user".

**Không bao giờ có đáp án ĐÚNG, chỉ có đáp án PHÙ HỢP với các Traded-off (Sự đánh đổi).**
Hãy luôn bắt đầu từ cục Server to (Monolith), rồi bẻ dần nó ra dựa trên câu hỏi của người phỏng vấn.

1. **Database:** Dùng SQL (MySQL/PostgreSQL) hay NoSQL (MongoDB/Redis)? Tại sao? (Nhớ mang ACID và Định lý CAP ra chém).
2. **Scale (Mở rộng):** Scale theo chiều dọc (Tăng RAM/CPU - Đắt đỏ, có giới hạn) hay chiều ngang (Mua thêm Server nhỏ, cài Load Balancer - Rẻ, không giới hạn).
3. **Caching:** Memcached/Redis. Cache ở tầng nào? (Trình duyệt, CDN, API Gateway, hay Database query?). Vấn đề Cache Invalidation (Hủy cache cũ) làm sao?
4. **Asynchronous (Bất đồng bộ):** Khi hệ thống quá tải, đừng bắt user chờ. Trả về HTTP 202 (Accepted), ném công việc vào Message Queue (Kafka/RabbitMQ) để Worker chạy nền xử lý sau.

---

## 5. Phương Pháp STAR Cho Các Câu Hỏi Hành Vi (Behavioral)

Phỏng vấn không chỉ hỏi kĩ thuật. Họ sẽ hỏi: "Hãy kể về một lần bạn gây ra lỗi làm sập hệ thống (Production issue) và cách bạn xử lý nó".

Hãy dùng cấu trúc **STAR** để kể chuyện:
- **S (Situation - Hoàn cảnh):** "Vào đợt Sale Black Friday năm ngoái..."
- **T (Task - Nhiệm vụ):** "Dự án yêu cầu phải xuất báo cáo doanh thu mỗi 5 phút một lần..."
- **A (Action - Hành động):** ĐÂY LÀ PHẦN QUAN TRỌNG NHẤT. Hãy dùng chữ "TÔI" thay vì "CHÚNG TÔI". "Tôi đã code một hàm SQL Join 3 bảng, nhưng quên đánh Index. Khi tải tăng, CPU DB lên 100%. Nhận ra lỗi, TÔI lập tức thông báo cho sếp, yêu cầu rollback code cũ. Sau đó tôi thêm Index và viết lại query dùng Cache."
- **R (Result - Kết quả):** "Hệ thống phục hồi sau 10 phút. Bài học tôi rút ra là luôn phải EXPLAIN query trước khi đẩy code và viết Unit Test cẩn thận." (HR cực kì thích những người dám nhận lỗi và rút ra bài học).

---

## 6. Lời Khuyên Cuối Cùng

Phỏng vấn là một cuộc "Khám điền thổ" lẫn nhau (Hai chiều).
Cuối buổi, khi họ hỏi "Bạn có câu hỏi nào cho chúng tôi không?". Đừng bao giờ nói "Không". 
Hãy hỏi ngược lại để chứng tỏ bạn rất quan tâm tới chất lượng kĩ thuật của công ty họ:
- "Quy trình CI/CD và Code Review của công ty diễn ra như thế nào?"
- "Công ty quản lý Technical Debt (Nợ kĩ thuật) ra sao?"
- "Vấn đề kĩ thuật lớn nhất mà team đang đau đầu hiện tại là gì?"

Chúc bạn may mắn trên con đường chinh phục vị trí Kĩ sư phần mềm Java!

---

## 7. References & Cross References
- **See Also**: [18-Java-Core-Curriculum.md](../../01-Authoring/18-Java-Core-Curriculum.md)
- **Books**: "Cracking the Coding Interview" (Gayle Laakmann McDowell), "Designing Data-Intensive Applications" (Martin Kleppmann).
