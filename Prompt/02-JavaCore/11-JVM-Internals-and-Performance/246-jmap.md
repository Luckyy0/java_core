```yaml
Difficulty: Medium
Prerequisites:
  - 218-Java-Memory-Areas
  - 233-Memory-Leaks
  - 243-JVM-Diagnostics
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cặp bài trùng với câu hỏi Memory Leak)
Production Importance: High (Công cụ duy nhất để nhìn thấu bên trong RAM)
Java Version:
  - Java 5+
```

# 246 - Chụp X-Quang Bộ Nhớ (jmap & Heap Dumps) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `jstack` giúp bạn khám phá xem *hành vi* của ứng dụng đang làm gì (qua Threads), thì **`jmap`** giúp bạn chụp X-Quang xem *bên trong bụng* (RAM) ứng dụng đang chứa cái gì.

Khi ứng dụng ăn quá nhiều RAM, GC liên tục không giảm, hoặc bị OOM (Out Of Memory), `jmap` là vũ khí tối thượng để tìm ra Class nào đang gây Memory Leak.

Kết thúc bài học, bạn sẽ phân biệt được khi nào dùng Lệnh đếm (Histogram) và khi nào dùng Lệnh chụp (Dump), tác hại của lệnh Dump, và cách dùng Eclipse MAT để phân tích file.

---

## 2. Jmap Histogram: Chụp Nhanh (An Toàn)

Bạn muốn biết Object nào đang chiếm nhiều RAM nhất ngay bây giờ mà KHÔNG làm sập server? Dùng `histo`.

```bash
# In ra danh sách đếm số lượng object (nhanh, ít giật lag)
$ jmap -histo 12345 | head -n 20
# (Hoặc: jcmd 12345 GC.class_histogram)

# Kết quả:
 num     #instances         #bytes  class name
----------------------------------------------
   1:        150000       15000000  [B        (Mảng byte)
   2:        100000        2400000  java.lang.String
   3:         50000        1600000  java.util.HashMap$Node
   4:         20000         640000  com.example.ecommerce.CartItem  <-- Bất thường!
```

**Đặc điểm của `histo`:**
- Rất nhanh, chỉ quét lướt qua Heap.
- STW (Stop-The-World) cực ngắn (vài mili-giây).
- An toàn để chạy trên Production.
- Đọc ký hiệu: `[B` là mảng byte (`byte[]`), `[C` là mảng char (`char[]`), `[I` là `int[]`. Chúng thường đứng top 1 do String nội tại sử dụng chúng. Điều bạn cần tìm là các **Class Business** của bạn (ví dụ `CartItem`) nằm ở vị trí cao bất thường.

*Lưu ý: Bạn có thể dùng `jmap -histo:live 12345` để bắt JVM ép dọn rác (Full GC) trước khi đếm, chỉ để lại những kẻ cứng đầu. NHƯNG lệnh này có STW rất dài do ép GC!*

---

## 3. Jmap Dump: Chụp X-Quang Sâu (Cực Nguy Hiểm)

Bạn thấy `CartItem` có quá nhiều, nhưng bạn muốn biết **ĐOẠN CODE NÀO, CÁI GÌ ĐANG GIỮ CHÚNG** mà không chịu nhả ra (GC Root)? Bạn bắt buộc phải lấy Heap Dump.

```bash
# Lấy toàn bộ bộ nhớ RAM lưu thành file (định dạng nhị phân b)
$ jmap -dump:format=b,file=/tmp/heap.hprof 12345
# (Hoặc: jcmd 12345 GC.heap_dump /tmp/heap.hprof)
```

**THẢM HỌA CÓ THỂ XẢY RA TRÊN PRODUCTION:**
- Lệnh này đóng băng toàn bộ JVM (STW) để chụp ảnh. Quá trình copy 10GB RAM ra ổ cứng chậm chạp có thể mất **nhiều phút**.
- Trong thời gian đó, App của bạn bị "treo" (không timeout, không trả lời request). Load Balancer có thể nghĩ app đã chết và gỡ nó ra khỏi pool.
- Ổ cứng có thể bị hết sạch dung lượng (Disk Full).

**Quy tắc vàng:**
Chỉ dùng `jmap -dump` trên Production khi:
1. Đã tách node đó ra khỏi Load Balancer.
2. Hoặc cấu hình để tự động dump khi OOM (`-XX:+HeapDumpOnOutOfMemoryError`), lúc này app đằng nào cũng sập nên không sợ.

---

## 4. Phân Tích File HPROF (Heap Profile)

Có file `heap.hprof` dung lượng 2GB rồi, làm sao đọc? File này là nhị phân (binary). Đừng dùng Notepad! Hãy dùng **Eclipse MAT (Memory Analyzer Tool)** hoặc VisualVM.

### 3 Chức Năng Số 1 Của MAT:
1. **Leak Suspects Report (Báo Cáo Nghi Phạm):** MAT tự động dùng AI phân tích và đưa ra vòng tròn biểu đồ chỉ đích danh: "Problem 1: Thread X đang giữ 1.5GB RAM do chứa 1 HashMap khổng lồ".
2. **Dominator Tree (Cây Thống Trị):** Liệt kê các Object to nhất. Nếu giết Object A, nó sẽ kéo theo giải phóng bao nhiêu MB của các Object con B, C. (Retained Size).
3. **Path to GC Roots (Truy Kì Nguồn Gốc):** Chọn một object `CartItem` bất kỳ, bấm chuột phải chọn "Path to GC Roots". MAT sẽ vẽ một đường dây liên kết: `CartItem` bị giữ bởi `ArrayList` bị giữ bởi biến static `cache` trong class `CartManager`. Bắt trúng thủ phạm!

---

## 5. Shallow Size vs Retained Size (Khái Niệm Cực Quan Trọng)

Khi dùng MAT, bạn sẽ thấy 2 cột:
- **Shallow Size:** Kích thước của BẢN THÂN object đó (ví dụ 1 object `HashMap` bản thân nó chỉ chứa vài con trỏ, tốn khoảng 48 bytes).
- **Retained Size:** Kích thước MÀ NÓ CHIẾM GIỮ (Bao gồm bản thân nó + TẤT CẢ các objects con bên trong cái Map đó, ví dụ 1.5GB). Đây là lượng RAM sẽ được giải phóng nếu object mẹ này bị GC.

→ **Luôn chú ý vào cột Retained Size** để tìm ra "Kẻ Thống Trị" dung lượng RAM.

---

## 6. Interview Questions

**1. [Thực Chiến] Bạn phát hiện bộ nhớ server tăng cao bất thường. Sếp yêu cầu bạn chạy `jmap -dump` ngay lập tức để lấy file về phân tích. Bạn có làm theo không? Tại sao?**
- **Giải thích**: Tuyệt đối **không chạy ngay lập tức** (trừ khi server đã OOM/treo hoàn toàn). Chạy lệnh `-dump` trên một heap lớn (vd 8GB+) có thể làm JVM STW (đứng hình) trong nhiều phút do phải serialize và ghi RAM ra đĩa. Điều này gây gián đoạn dịch vụ diện rộng (downtime).
Cách làm chuyên nghiệp: 
(1) Lấy node đó ra khỏi Load Balancer (để các request mới đi node khác). 
(2) Hoặc, sử dụng lệnh đếm nhẹ nhàng trước: `jmap -histo` để xem có thể chẩn đoán nhanh lỗi mà không cần dump không.
(3) Nếu bắt buộc phải dump, đảm bảo ổ cứng server còn đủ dung lượng bằng kích thước Heap, rồi mới thực thi lệnh, báo trước cho team về khoản downtime ngắn.

**2. [Kiến Trúc] Trong phân tích Heap Dump, sự khác nhau giữa "Shallow Size" và "Retained Size" là gì? Tại sao Shallow Size của một `ArrayList` có 1 triệu phần tử đôi khi chỉ báo là 24 bytes?**
- **Giải thích**: 
  - **Shallow Size** là bộ nhớ chỉ dùng để lưu trữ Object Header và các fields primitive/references trực tiếp bên trong đối tượng đó. Một `ArrayList` bản thân nó chỉ có Object Header (16 bytes), 1 field `int size` (4 bytes) và 1 reference trỏ tới mảng `Object[] elementData` (4 bytes) → Tổng cộng 24 bytes. Nó không bao gồm dung lượng của cái mảng `elementData` kia!
  - **Retained Size** là TỔNG bộ nhớ của Shallow Size CỘNG VỚI tất cả các đối tượng mà nó giữ tham chiếu độc quyền (tức là các đối tượng sẽ bị GC nếu ArrayList này bị GC). Trong trường hợp này, Retained Size sẽ bao gồm cả mảng `elementData` và hàng triệu object nằm trong đó (vài chục MB). Trong chẩn đoán Memory Leak, luôn luôn nhìn vào Retained Size.

**3. [Mã Nguồn] JVM Flag `-XX:+HeapDumpOnOutOfMemoryError` hoạt động như thế nào? Nó có bị dính vấn đề STW lâu như gõ lệnh thủ công không?**
- **Giải thích**: Flag này kích hoạt JVM tự động xả Heap Dump ra file ngay khi nó ném lỗi `java.lang.OutOfMemoryError` đầu tiên. Quá trình xả dump này **VẪN LÀM JVM BỊ TREO (STW)** như bình thường. Tuy nhiên, lúc này ứng dụng đằng nào cũng đã "sập" và chết (OOM), việc nó bị treo thêm vài phút để ghi file dump không làm tình hình tồi tệ hơn, mà trái lại còn cung cấp manh mối sinh tử cho developer. Đây là flag **bắt buộc phải có** trên mọi hệ thống Production.

---

## 7. References & Cross References
- **See Also**: [233-Memory-Leaks.md](233-Memory-Leaks.md), [244-jcmd.md](244-jcmd.md), [234-OutOfMemoryError.md](234-OutOfMemoryError.md)
- **Tools**: Eclipse Memory Analyzer (MAT), VisualVM, JProfiler.
