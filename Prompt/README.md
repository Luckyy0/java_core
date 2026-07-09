# Java Core Book Generation Specification (JCBGS)

Version: 1.0.0

Status: Draft

Language: English (Specification) / Generated Content: Vietnamese (Default)

Target Java Version: Java SE 21 LTS

---

# 1. Overview

Java Core Book Generation Specification (JCBGS) là một bộ đặc tả (Software Specification) nhằm định nghĩa toàn bộ quy trình, tiêu chuẩn, quy tắc và kiến trúc để sinh ra một bộ giáo trình Java Core chất lượng Enterprise bằng Large Language Models (LLMs).

JCBGS không phải là Prompt.

JCBGS không phải là giáo trình.

JCBGS là bản thiết kế (Blueprint) dùng để xây dựng Prompt, từ đó Prompt sẽ sinh ra toàn bộ bộ sách Java Core.

Nói cách khác:

```
Specification
        ↓
Prompt Engine
        ↓
MASTER PROMPT
        ↓
Markdown Chapters
        ↓
Java Core Book
```

Mọi tài liệu trong dự án này đều hướng tới việc đảm bảo rằng kết quả cuối cùng có chất lượng ổn định, nhất quán, có khả năng mở rộng và có thể bảo trì trong thời gian dài.

---

# 2. Vision

Xây dựng một Software Specification đủ chặt chẽ để bất kỳ Large Language Model nào cũng có thể sinh ra một bộ giáo trình Java Core có chất lượng tương đương các tài liệu kỹ thuật chuyên nghiệp như:

- Oracle Java Documentation
- OpenJDK Documentation
- Java Language Specification (JLS)
- Java Virtual Machine Specification (JVMS)
- Effective Java
- O'Reilly
- Manning
- Addison-Wesley

Tài liệu được tạo ra phải đạt tiêu chuẩn kỹ thuật của một cuốn sách chuyên khảo, không phải tập hợp các câu trả lời rời rạc.

---

# 3. Objectives

JCBGS được xây dựng nhằm đạt các mục tiêu sau:

## 3.1 Standardization

Thiết lập một chuẩn thống nhất cho toàn bộ giáo trình.

Mọi chương đều có:

- Cùng cấu trúc.
- Cùng mức độ chi tiết.
- Cùng tiêu chuẩn chất lượng.
- Cùng quy tắc trình bày.

---

## 3.2 Accuracy

Ưu tiên tính chính xác tuyệt đối.

Mọi nội dung đều phải được phân biệt rõ giữa:

- Java Language Specification
- Java Virtual Machine Specification
- OpenJDK Implementation
- HotSpot Implementation
- Vendor-specific JVM

---

## 3.3 Maintainability

Specification phải có khả năng:

- Mở rộng.
- Phiên bản hóa.
- Bảo trì.
- Kiểm thử.

Mọi thay đổi đều phải được thực hiện trên Specification thay vì sửa trực tiếp Prompt.

---

## 3.4 Reusability

Specification phải đủ tổng quát để có thể tái sử dụng cho:

- Spring Framework
- Kafka
- Redis
- PostgreSQL
- Docker
- Kubernetes
- System Design

---

## 3.5 Enterprise Orientation

Toàn bộ giáo trình phải phản ánh cách Java được sử dụng trong các hệ thống Enterprise thay vì chỉ phục vụ mục đích học thuật.

---

# 4. Project Architecture

Dự án được chia thành hai lớp chính.

## Layer 1 — Prompt Engine

Định nghĩa cách AI hoạt động.

Bao gồm:

- AI Role
- Global Rules
- Chapter Lifecycle
- Writing Standards
- Markdown Standards
- Quality Rules

Layer này trả lời câu hỏi:

> AI phải viết như thế nào?

---

## Layer 2 — Book Specification

Định nghĩa nội dung của bộ sách.

Bao gồm:

- Danh sách chương.
- Metadata của từng chương.
- Blueprint của từng chương.
- Kiến thức tiên quyết.
- Kiến thức liên quan.
- Độ khó.
- Độ ưu tiên.
- Phạm vi nội dung.

Layer này trả lời câu hỏi:

> Bộ sách phải bao gồm những gì?

---

## Final Artifact

Khi Prompt Engine và Book Specification kết hợp với nhau sẽ sinh ra:

MASTER-PROMPT.md

MASTER PROMPT sẽ được sử dụng để tạo toàn bộ các chương Markdown.

---

# 5. Project Structure

```
Java-Core-Book-Generation-Specification/

README.md

00-Project/

01-Authoring/

02-Technical/

03-Book/

04-Chapter-Blueprints/

05-Quality/

06-Output/

MASTER-PROMPT.md
```

Chi tiết của từng thư mục được mô tả trong tài liệu tương ứng.

---

# 6. Deliverables

Sau khi hoàn thành, dự án sẽ tạo ra các thành phần sau:

## Software Specification

Tập hợp các tài liệu định nghĩa toàn bộ hệ thống.

---

## Book Specification

Định nghĩa toàn bộ cấu trúc của bộ giáo trình Java Core.

---

## Prompt Engine

Định nghĩa cách AI phải tạo tài liệu.

---

## MASTER PROMPT

Prompt hoàn chỉnh được sinh từ Specification.

---

## Java Core Book

Khoảng 450 chương Markdown được sinh tự động từ MASTER PROMPT.

---

# 7. Design Principles

Mọi tài liệu trong Specification đều phải tuân theo các nguyên tắc sau.

- Accuracy First
- Specification Before Implementation
- Explain The Why
- Enterprise First
- Consistency
- Progressive Learning
- Extensibility
- Maintainability

Các nguyên tắc này sẽ được mô tả chi tiết trong các tài liệu tiếp theo.

---

# 8. Project Lifecycle

```
Design Specification
        ↓
Review
        ↓
Approve
        ↓
Generate MASTER PROMPT
        ↓
Generate Markdown Chapters
        ↓
Review Chapters
        ↓
Publish
```

---

# 9. Versioning

Dự án áp dụng Semantic Versioning.

```
Major.Minor.Patch

1.0.0
```

- Major: Thay đổi kiến trúc hoặc quy tắc không tương thích.
- Minor: Thêm tính năng hoặc mở rộng Specification.
- Patch: Sửa lỗi hoặc làm rõ tài liệu.

---

# 10. Non-Goals

JCBGS không nhằm mục đích:

- Thay thế Java Language Specification.
- Thay thế Java Virtual Machine Specification.
- Thay thế Oracle Documentation.
- Thay thế OpenJDK Source Code.
- Dạy Java trực tiếp.

JCBGS chỉ định nghĩa cách xây dựng một bộ giáo trình Java Core chất lượng cao.

---

# 11. Success Criteria

Dự án được coi là thành công khi:

- Có thể sinh toàn bộ bộ sách từ Specification.
- Mọi chương đều tuân thủ cùng một tiêu chuẩn.
- Nội dung có tính nhất quán.
- Dễ dàng cập nhật khi Java phát hành phiên bản mới.
- Có thể tái sử dụng để xây dựng giáo trình cho các công nghệ khác.

---

# 12. Roadmap

Phase 1

Software Specification

↓

Phase 2

Book Specification

↓

Phase 3

Prompt Generation

↓

Phase 4

Book Generation

↓

Phase 5

Quality Review

↓

Phase 6

Publishing

---

# 13. Next Document

00-Project/01-Vision.md
