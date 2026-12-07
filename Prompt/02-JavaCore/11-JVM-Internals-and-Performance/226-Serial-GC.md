---
Difficulty: Basic
Prerequisites: 
  - GC Algorithms
Estimated Reading Time: 20 min
Interview Frequency: Low
Production Importance: Low
Java Version: 
  - 1.0 (Introduced)
  - 21 (Still available)
---

# Phần 11: JVM Internals & Performance
# 226 - Serial GC (Bộ dọn rác Đơn luồng)

**Mức độ quan trọng:** ★★☆☆☆ Hiểu biết nền tảng
**Lý do:** Serial GC là bộ dọn rác nguyên thủy nhất, đơn giản nhất, và cũng chậm nhất của Java. Trong Production không ai dùng nó cho Server (vì nó đóng băng ứng dụng quá lâu). Tuy nhiên, hiểu Serial GC là bước đệm để so sánh và đánh giá các bộ GC hiện đại hơn.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
**Serial GC** là bộ thu gom rác sử dụng đúng **1 Thread duy nhất** để thực hiện mọi tác vụ dọn rác (cả Young lẫn Old). Khi Serial GC chạy, toàn bộ các Thread xử lý nghiệp vụ của ứng dụng bị đóng băng hoàn toàn (Stop-The-World) cho đến khi con Thread dọn rác duy nhất đó làm xong.

### 1.2. Lịch sử & Tiến hóa
Serial GC ra đời cùng Java 1.0 (1995). Thời đó, máy tính cá nhân chỉ có 1 nhân CPU (Single-core). Dùng 1 Thread dọn rác là hợp lý vì chẳng có Core nào để chạy song song cả. Ngày nay, Server có 64-128 Cores, Serial GC trở nên hoàn toàn lỗi thời cho môi trường Server.

### 1.3. Common Misconceptions
- **Hiểu lầm:** "Serial GC vô dụng, không ai nên biết."
  - *Sự thật:* Serial GC cực kỳ phù hợp cho các ứng dụng nhỏ chạy trên thiết bị IoT, Container Docker cấp RAM dưới 100MB, hoặc các tiến trình Batch/Cronjob chạy vài giây rồi tắt. Vì nó không tốn RAM để quản lý các Thread GC phụ.

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Thuật toán áp dụng
- **Young Generation:** Thuật toán **Copying** (Eden -> Survivor 0 <-> Survivor 1).
- **Old Generation:** Thuật toán **Mark-Compact** (Đánh dấu -> Dồn nén).
- Cả 2 đều chạy bằng 1 Thread duy nhất trong trạng thái STW.

### 2.2. Sơ đồ hoạt động

```text
[ Application Threads ]   T1 ──────┐   T2 ──────┐   T3 ──────┐
                                    |             |             |
                            (STOP THE WORLD - Đóng băng tất cả)
                                    v             v             v
[ GC Thread ]              ════════ GC Thread Duy Nhất ════════
                            Young: Copy sống sót -> Survivor
                            Old:   Mark -> Compact
                            ═══════════════════════════════════
                                    |             |             |
                            (RESUME - Mở cửa cho app chạy tiếp)
                                    v             v             v
[ Application Threads ]   T1 ──────>   T2 ──────>   T3 ──────>
```

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Kích hoạt Serial GC
```bash
java -XX:+UseSerialGC -jar myapp.jar
```

### 3.2. Khi nào chọn Serial GC?
- Heap < 100MB.
- Container Docker chỉ được cấp 1 vCPU.
- Ứng dụng CLI chạy nhanh rồi tắt (không cần quan tâm Latency).

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Bẫy trên Kubernetes
Khi triển khai ứng dụng Java trên Kubernetes, nếu bạn giới hạn CPU của Pod là `cpu: "1"` (1 vCPU), JVM từ Java 10 trở lên sẽ tự phát hiện ra nó chỉ có 1 Core và **tự động chọn Serial GC** thay vì G1GC. Ứng dụng của bạn đột ngột bị STW kéo dài hàng giây mà không biết nguyên nhân. Best Practice: Luôn cấu hình cờ GC tường minh (`-XX:+UseG1GC`) trong Dockerfile để không bị JVM tự phán.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:**
- **Câu hỏi:** Serial GC sử dụng bao nhiêu Thread để dọn rác và thuật toán gì cho từng vùng?
- **Trả lời:** Đúng 1 Thread duy nhất cho toàn bộ quá trình. Young dùng Copying, Old dùng Mark-Compact. Mọi Application Thread bị đóng băng (STW) trong suốt thời gian GC chạy.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)
- Serial GC = 1 Thread, đơn giản, chậm, phù hợp cho hệ thống nhỏ.
- **Bài tiếp theo:** `227-Parallel-GC.md`. Cùng thuật toán, nhưng mở rộng lên nhiều Thread song song để tận dụng Multi-core.

===== HẾT FILE 226 =====
