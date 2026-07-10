```yaml
Difficulty: Hard
Prerequisites:
  - 224-Garbage-Collection-Overview
  - 225-GC-Algorithms
  - 229-G1GC
  - 230-ZGC
Estimated Reading Time: 35 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Câu hỏi production bắt buộc cho Senior/Lead Java Engineer)
Production Importance: Extreme (Mọi Java app production đều cần GC tuning)
Java Version:
  - Applicable to all Java versions
```

# 232 - Nghệ Thuật Luyện Rồng (GC Tuning) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Bạn đã học xong tất cả các loại GC. Nhưng kiến thức lý thuyết chỉ là 20% — 80% còn lại là **khả năng chẩn đoán và tinh chỉnh GC trong production**.

Module này tổng hợp toàn bộ kỹ năng GC Tuning thực chiến:
- Đọc và phân tích GC logs
- Nhận diện các vấn đề phổ biến (GC storm, promotion failure, humongous allocation)
- Chọn GC đúng cho từng workload
- Thiết lập baseline và điều chỉnh parameters
- Tư duy "không có one-size-fits-all"

---

## 2. Nguyên Tắc Vàng: Đo Trước, Tuning Sau

> **"Premature optimization is the root of all evil."** — Donald Knuth

Tuning GC mà không có data = mò mẫm trong bóng tối. **Quy trình bắt buộc**:

```
1. Establish Baseline
   ↓
2. Identify Bottleneck (đọc GC log, metrics)
   ↓
3. Form Hypothesis
   ↓
4. Make ONE Change at a time
   ↓
5. Measure Again
   ↓
6. Accept or Reject Change
   ↓
7. Document Everything
```

---

## 3. Bật và Đọc GC Logs (Bắt Buộc Trước Khi Tune)

### Java 9+ (Unified Logging)
```bash
java -Xlog:gc*:file=gc.log:time,uptime,pid,level,tags:filecount=10,filesize=50m \
     -XX:+PrintGCDetails \
     -XX:+PrintGCDateStamps \
     MyApp
```

### Phân Tích Log (Ví Dụ G1GC)
```
[2024-01-15T10:23:45.123+0000] GC(42) Pause Young (Normal) (G1 Evacuation Pause)
[2024-01-15T10:23:45.123+0000] GC(42) Heap before GC invocations=42:
[2024-01-15T10:23:45.123+0000] GC(42)  garbage-first heap total 4096M, used 3891M [0x...]
[2024-01-15T10:23:45.123+0000] GC(42)  Eden regions: 244->0(244)
[2024-01-15T10:23:45.123+0000] GC(42)  Survivor regions: 12->10(36)
[2024-01-15T10:23:45.123+0000] GC(42)  Old regions: 105->109
[2024-01-15T10:23:45.125+0000] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 3891M->890M(4096M) 2.234ms
```

**Các thông tin quan trọng cần đọc**:
- **Pause duration** (`2.234ms`): STW dài bao nhiêu?
- **Heap before/after** (`3891M->890M`): GC thu hồi được bao nhiêu?
- **Frequency**: GC xảy ra bao thường xuyên?
- **Type** (`Pause Young Normal` vs `Pause Full`): Đây là minor hay full GC?

### Tools Đọc GC Log
- **GCEasy.io**: Upload log, nhận phân tích chi tiết (free tier).
- **GCViewer**: Desktop tool open source.
- **jcmd**: Command-line real-time.

---

## 4. Bộ Tứ Thông Số Cốt Lõi Cần Hiểu

### Throughput
% thời gian app chạy thực sự (không bị STW):
```
Throughput = (Total Time - Total GC Pause Time) / Total Time × 100%
```
Target thông thường: **> 99%** (GC chiếm < 1% thời gian).

### Latency (Pause Time)
Thời gian mỗi STW pause. Cần theo dõi **P50, P99, P99.9, Max**.

### Footprint
Lượng bộ nhớ JVM sử dụng.

### Throughput vs Latency Trade-off
```
High Throughput ←————————————→ Low Latency
   (Parallel GC)                   (ZGC)
                    (G1GC)
```
Không thể có cả hai cùng lúc. Phải quyết định priority.

---

## 5. Chọn GC Đúng Cho Từng Workload

| Workload | GC Khuyến Nghị | Lý Do |
| :--- | :--- | :--- |
| **Batch processing, ETL** | G1GC hoặc Parallel GC | Throughput ưu tiên, latency không quan trọng |
| **Web API (SLA < 100ms)** | G1GC | Cân bằng throughput và latency |
| **Real-time (SLA < 10ms)** | ZGC hoặc Shenandoah | Latency tối thượng |
| **Microservice nhỏ (< 1GB)** | SerialGC | Overhead thấp nhất |
| **Container (Kubernetes)** | ZGC với `-XX:+UseContainerSupport` | Adaptive theo container memory |
| **Trading/HFT** | ZGC, cần thêm `numactl`, CPU pinning | Extreme low-latency |

---

## 6. Các Vấn Đề Phổ Biến và Cách Chữa

### Vấn Đề 1: Full GC Storm
**Triệu chứng**: GC log toàn `Pause Full (...)`, mỗi lần 5-30 giây.
**Nguyên nhân thường gặp**:
- Heap quá nhỏ → không đủ chỗ → phải Full GC.
- Memory leak → Old Gen phình to → không thể minor GC.
- Humongous objects (G1GC) → objects > 50% Region size.

**Chẩn đoán**:
```bash
# Xem heap usage sau mỗi Full GC
grep "Pause Full" gc.log | awk '{print $8}' | sort -t'>' -k2 -n | tail
```

**Chữa**:
- Tăng heap: `-Xmx`
- Tìm memory leak (xem bài 233)
- Với G1GC: `-XX:G1HeapRegionSize=32m` để tăng region size, giảm humongous allocations

### Vấn Đề 2: Promotion Failure (G1GC)
**Triệu chứng**: `Evacuation Failure` trong GC log, dẫn đến Full GC.
**Nguyên nhân**: Old Gen không đủ chỗ để nhận objects promoted từ Young Gen.
**Chữa**:
```bash
# Giảm Old Gen occupancy trigger cho concurrent GC
-XX:InitiatingHeapOccupancyPercent=35  # default: 45, giảm để GC sớm hơn
# Tăng heap reserve
-XX:G1ReservePercent=20  # default: 10
```

### Vấn Đề 3: GC Quá Thường Xuyên (Minor GC Storm)
**Triệu chứng**: Minor GC xảy ra liên tục, app bị ngắt quãng.
**Nguyên nhân**: Eden quá nhỏ → nhanh đầy → GC liên tục.
**Chữa**:
```bash
# Tăng Young Gen ratio
-XX:NewRatio=1  # default: 2 (Old:Young = 2:1). Đặt 1 để Young = 50% heap
# Hoặc set trực tiếp
-XX:NewSize=2g -XX:MaxNewSize=2g
```

### Vấn Đề 4: GC Pause Dài Bất Thường
**Triệu chứng**: Pause thỉnh thoảng kéo dài > 500ms dù là G1GC.
**Nguyên nhân phổ biến**:
- **Safepoint bias**: JIT compilation làm một số code paths khó safepoint.
- **JNI calls**: Native code lâu mới đạt safepoint.
- **System.gc() bị gọi**: Ai đó gọi explicit GC!

**Chữa**:
```bash
-XX:+DisableExplicitGC  # Vô hiệu hóa System.gc()
-XX:+PrintSafepointStatistics  # Debug safepoint issues
```

---

## 7. Checklist GC Tuning Cho Production

```bash
# Baseline configuration cho G1GC (Java 11+):
java \
  -XX:+UseG1GC \
  -Xms8g -Xmx8g \                      # Bằng nhau để tránh resize
  -XX:MaxGCPauseMillis=200 \            # Target pause (không phải guarantee)
  -XX:G1HeapRegionSize=16m \            # Điều chỉnh theo object sizes
  -XX:InitiatingHeapOccupancyPercent=35 \ # Trigger concurrent GC sớm hơn
  -XX:+DisableExplicitGC \              # Tắt System.gc()
  -XX:+ParallelRefProcEnabled \         # Xử lý References song song
  -XX:+ExplicitGCInvokesConcurrent \    # Nếu không tắt được explicit GC
  -XX:+UseStringDeduplication \         # Tiết kiệm memory cho String duplicates
  -Xlog:gc*:file=gc-%p.log:time,uptime,pid:filecount=10,filesize=50m \
  MyApp
```

---

## 8. Time & Space Complexity của GC Tuning Decision

- Không có O() notation cho tuning — đây là nghệ thuật kết hợp khoa học.
- **Rule of thumb**: Tăng heap thêm 20-30% nếu Full GC xảy ra, nhưng đừng tăng quá mức nếu ứng dụng chạy trong container (OOM kill).
- **Container rule**: Set `-Xmx` = 70-80% container memory limit để JVM không bị OOM killed.

---

## 9. Interview Questions

**1. [Thực Chiến] Trong production, bạn nhận được cảnh báo "P99 latency tăng từ 50ms lên 2 giây đột ngột". Bạn nghi ngờ GC. Quy trình chẩn đoán của bạn là gì?**
- **Giải thích**: Bước 1: Kiểm tra GC log tại thời điểm incident — tìm Full GC, Evacuation Failure. Bước 2: Kiểm tra heap usage trend — có pattern tăng dần không (dấu hiệu memory leak)? Bước 3: Kiểm tra GC throughput — tỉ lệ thời gian GC/total time. Bước 4: Xem object allocation rate (jstat -gcnew). Bước 5: Nếu nghi memory leak → heap dump (jmap -dump) → phân tích với MAT. Bước 6: Check system metrics — GC có liên quan đến swap/page fault không?

**2. [Kiến Trúc] Tại sao việc set `-Xms` = `-Xmx` (heap size cố định) lại là best practice trong production, trong khi development thường không làm vậy?**
- **Giải thích**: Khi `-Xms` < `-Xmx`, JVM sẽ resize heap khi cần → việc resize gây ra **Full GC** và tạm thời làm app pause. Trong production, đây là nguyên nhân gây latency spikes bất thường. Set bằng nhau: (1) Loại bỏ hoàn toàn heap resize overhead. (2) JVM "claim" toàn bộ memory ngay từ đầu → predictable memory footprint. (3) Giảm fragmentation. Trade-off: JVM chiếm nhiều RAM ngay từ đầu dù không dùng hết — nhưng trong production, điều này thường chấp nhận được.

**3. [Thực Chiến] `-XX:MaxGCPauseMillis=200` có đảm bảo GC pause KHÔNG BAO GIỜ vượt quá 200ms không?**
- **Giải thích**: **KHÔNG**. Đây là *target*, không phải *hard guarantee*. G1GC sẽ cố gắng đạt mục tiêu bằng cách điều chỉnh kích thước Young Gen (nhỏ hơn = GC nhanh hơn nhưng nhiều lần hơn). Nếu heap fragmentation cao, promotion failure, hoặc ứng dụng phân bổ objects quá nhanh, G1GC vẫn có thể pause lâu hơn. Nếu cần hard guarantee về latency → chỉ có ZGC hoặc Shenandoah mới gần tới được (< 10ms cho hầu hết cases).

**4. [System Design] Ứng dụng microservice của bạn chạy trong Docker container với `--memory=2g`. Bạn sẽ set JVM flags như thế nào để tránh bị OOM killed?**
- **Giải thích**: Phải dùng `-XX:+UseContainerSupport` (default Java 10+) để JVM đọc container memory limits thay vì host memory. Set `-Xmx1400m` (70% của 2GB) để có buffer cho non-heap memory (Metaspace, DirectBuffer, thread stacks). Hoặc dùng `-XX:MaxRAMPercentage=70.0` để set theo % container memory một cách dynamic. Thêm `-XX:MaxMetaspaceSize=256m` để tránh Metaspace growth không kiểm soát.

**5. [Thực Chiến] Khi nào nên dùng `-XX:+UseStringDeduplication` và tại sao nó chỉ hoạt động với G1GC?**
- **Giải thích**: Dùng khi app có nhiều String trùng lặp (ví dụ đọc nhiều JSON với cùng field names). String Deduplication cho G1GC scan Survivor/Old regions, phát hiện String objects có cùng char[], và cho chúng share cùng một char[] array → tiết kiệm memory. Chỉ G1GC vì feature này được implement sâu trong G1 GC internals và dùng G1's concurrent marking. ZGC có cơ chế tương tự nhưng khác implementation.

---

## 10. References & Cross References
- **See Also**: [233-Memory-Leaks.md](233-Memory-Leaks.md), [243-JVM-Diagnostics.md](243-JVM-Diagnostics.md), [249-JFR.md](249-JFR.md), [251-JMH.md](251-JMH.md)
- **Tools**: GCEasy.io, JFR, jcmd, jstat, GCViewer
- **Official**: [HotSpot JVM GC Tuning Guide](https://docs.oracle.com/en/java/javase/17/gctuning/)
