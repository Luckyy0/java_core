---
Difficulty: Basic
Prerequisites: 
  - Serial GC
  - GC Algorithms
Estimated Reading Time: 25 min
Interview Frequency: Medium
Production Importance: Medium
Java Version: 
  - 8 (Default GC)
  - 17
---

# Phần 11: JVM Internals & Performance
# 227 - Parallel GC (Bộ dọn rác Song song - Throughput Collector)

**Mức độ quan trọng:** ★★★☆☆ Quan trọng
**Lý do:** Parallel GC là bộ GC mặc định của Java 8 (Phiên bản vẫn đang chiếm hơn 40% thị phần trong thế giới Enterprise). Nếu bạn đang chạy Java 8 trên Production mà chưa từng set cờ GC, bạn ĐANG dùng Parallel GC mà không hề biết.

---

## 1. KHỞI ĐỘNG (WARM-UP & CONTEXT)

### 1.1. Định nghĩa cốt lõi
**Parallel GC (ParallelGC / Throughput Collector)** hoạt động gần giống Serial GC nhưng thay vì dùng 1 Thread, nó huy động **nhiều Thread GC chạy song song** (mặc định bằng số lượng Core CPU) để dọn rác. Mục tiêu tối thượng của nó là **Throughput (Lượng xử lý tối đa)** — tức là tỷ lệ thời gian CPU dành cho xử lý nghiệp vụ chia cho tổng thời gian (nghiệp vụ + GC).

### 1.2. Lịch sử & Tiến hóa
- Java 1.4: Giới thiệu Parallel GC.
- **Java 8:** Parallel GC là bộ GC **MẶC ĐỊNH**.
- **Java 9+:** G1GC thay thế Parallel GC làm mặc định. Parallel GC vẫn tồn tại nhưng không còn là lựa chọn số 1.

### 1.3. Common Misconceptions
- **Hiểu lầm:** "Parallel GC không có Stop-The-World."
  - *Sự thật:* SAI HOÀN TOÀN. Parallel GC vẫn STW 100%. Sự khác biệt duy nhất so với Serial là trong khi ứng dụng bị đóng băng, nhiều Thread GC xúm vào dọn cùng lúc nên thời gian STW ngắn hơn Serial (Vì chia việc ra).

---

## 2. PHÂN TÍCH KỸ THUẬT (TECHNICAL DEEP-DIVE)

### 2.1. Thuật toán áp dụng
- **Young Generation:** Thuật toán **Copying** song song (ParNew-like). Nhiều Thread cùng copy Object sống từ Eden sang Survivor.
- **Old Generation:** Thuật toán **Mark-Compact** song song. Nhiều Thread cùng Mark, cùng Compact.

### 2.2. Sơ đồ hoạt động

```text
[ Application Threads ]   T1 ──┐  T2 ──┐  T3 ──┐  T4 ──┐
                                |       |       |       |
                          (STOP THE WORLD)
                                v       v       v       v
[ GC Threads ]            GC-1 ═══╗  GC-2 ═══╗  GC-3 ═══╗  GC-4 ═══╗
                          Chia nhau quét vùng Eden/Old song song
                          ════════════════════════════════════════════
                                |       |       |       |
                          (RESUME)
                                v       v       v       v
[ Application Threads ]   T1 ──>  T2 ──>  T3 ──>  T4 ──>
```

### 2.3. Ergonomics (Tự động điều chỉnh)
Parallel GC có tính năng **Adaptive Size Policy** (Chính sách kích thước tự thích ứng). JVM tự động co giãn tỷ lệ Eden/Survivor/Old dựa trên hành vi thực tế của ứng dụng. Nếu Survivor bị tràn nhiều, JVM tự bơm to Survivor lên mà không cần lập trình viên can thiệp. Bật bằng cờ `-XX:+UseAdaptiveSizePolicy` (Mặc định đã bật).

---

## 3. THỰC TIỄN & HIỆU NĂNG (PRAGMATICS & PERFORMANCE)

### 3.1. Kích hoạt Parallel GC
```bash
java -XX:+UseParallelGC -jar myapp.jar
```

### 3.2. Cờ tinh chỉnh quan trọng
- `-XX:ParallelGCThreads=N`: Số lượng Thread GC. Mặc định = số Core CPU. Trên Server 64 Core, bạn có thể giảm xuống 8-16 để tránh các Thread GC cướp CPU của App.
- `-XX:MaxGCPauseMillis=200`: Đặt mục tiêu STW dưới 200ms. JVM sẽ tự điều chỉnh Heap để cố gắng đạt mục tiêu (nhưng không đảm bảo tuyệt đối).
- `-XX:GCTimeRatio=19`: Đặt mục tiêu Throughput = 95% (tỷ lệ 19:1, tức 1 phần GC, 19 phần App).

### 3.3. Khi nào chọn Parallel GC?
- Ứng dụng Batch Processing (Xử lý hàng loạt data, ETL, Spark Job) cần Throughput cực đại và không quan tâm đến Latency (Độ trễ) vì không có User ngồi chờ.
- Heap 4GB - 8GB.

---

## 4. MÔI TRƯỜNG DOANH NGHIỆP (ENTERPRISE APPLICATION)

### 4.1. Parallel GC và Hệ thống Batch Processing
Các hệ thống xử lý dữ liệu hàng đêm (ETL Pipeline, Report Generation, Data Migration) không có người dùng (User) nào ngồi chờ. Tốc độ tổng thể (Throughput) là tất cả. Parallel GC với Adaptive Size Policy tự động tối ưu phân vùng Heap, giúp các tác vụ Batch hoàn thành nhanh nhất có thể mà không cần kỹ sư tinh chỉnh thủ công.

---

## 5. ÔN TẬP & ĐÁNH GIÁ (REVIEW & ASSESSMENT)

### 5.1. Câu hỏi phỏng vấn
**Câu 1:**
- **Câu hỏi:** So sánh Serial GC và Parallel GC?
- **Trả lời:** Cả 2 đều STW 100%. Cùng thuật toán (Copying cho Young, Mark-Compact cho Old). Khác biệt duy nhất: Serial dùng 1 Thread GC, Parallel dùng N Thread GC song song. Parallel phù hợp Server Multi-core vì chia việc giúp STW ngắn hơn. Serial phù hợp thiết bị nhỏ 1 Core.

**Câu 2:**
- **Câu hỏi:** Parallel GC tối ưu cho Throughput hay Latency?
- **Trả lời:** Throughput. Nó hy sinh Latency (mỗi lần STW vẫn có thể lên tới vài trăm mili-giây đến vài giây) để đổi lại tỷ lệ CPU dành cho ứng dụng là cao nhất (95%+). Nếu cần Latency thấp (Web API), phải chuyển sang G1GC hoặc ZGC.

---

## 6. TỔNG KẾT & LIÊN KẾT (SUMMARY)
- Parallel GC = Serial GC + Multi-threading. Vua Throughput.
- **Bài tiếp theo:** `228-CMS.md`. Nếu bạn muốn dọn rác mà KHÔNG dừng ứng dụng? CMS là nỗ lực đầu tiên của JVM để dọn rác song song với ứng dụng (Concurrent).

===== HẾT FILE 227 =====
