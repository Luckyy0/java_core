```yaml
Difficulty: Medium
Prerequisites:
  - 224-Garbage-Collection-Overview
  - 243-JVM-Diagnostics
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Ít hỏi lý thuyết, nhưng rất cần cho kỹ năng thực tế)
Production Importance: High (Theo dõi Memory Leak và GC giật lag theo thời gian thực)
Java Version:
  - Java 5+
```

# 247 - Trạm Kiểm Soát Nhịp Tim (jstat) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `jmap -dump` là một cuộc phẫu thuật lớn làm hệ thống STW, thì **`jstat` (JVM Statistics Monitoring Tool)** giống như một chiếc máy đo nhịp tim. Nó theo dõi sự thay đổi của bộ nhớ và Garbage Collection **theo thời gian thực (real-time)** mà hầu như không gây ra bất kỳ ảnh hưởng nào tới hiệu năng (Zero STW overhead).

Kết thúc bài học, bạn sẽ biết cách dùng `jstat` để theo dõi tốc độ sinh rác của ứng dụng, số lần GC xảy ra trong mỗi giây, và chẩn đoán nhanh Memory Leak mà không cần dump bộ nhớ.

---

## 2. Cách Sử Dụng Cơ Bản

Cú pháp chuẩn:
```bash
jstat -<option> <pid> <khoảng_thời_gian_ms> <số_lần_lặp>
```

**Ví dụ:** Theo dõi GC Utility của tiến trình `12345`, cứ **1000ms (1 giây)** in ra một dòng, lặp lại **10 lần**:
```bash
$ jstat -gcutil 12345 1000 10
```

---

## 3. Option Hữu Ích Nhất: `-gcutil`

Trong số các options của `jstat`, `-gcutil` (Garbage Collection Utilization) là hữu ích nhất vì nó hiển thị tỷ lệ % sử dụng của từng vùng nhớ.

```bash
$ jstat -gcutil 12345 1000 5
  S0     S1     E      O      M     CCS    YGC     YGCT    FGC    FGCT     GCT
  0.00  12.34  45.67  89.12  95.00  90.00    145    0.543     5    1.234    1.777
  0.00  12.34  60.12  89.12  95.00  90.00    145    0.543     5    1.234    1.777
  0.00  12.34  85.99  89.12  95.00  90.00    145    0.543     5    1.234    1.777
 15.11   0.00   5.12  89.55  95.00  90.00    146    0.550     5    1.234    1.784
 15.11   0.00  20.45  89.55  95.00  90.00    146    0.550     5    1.234    1.784
```

### Cách Đọc Bảng Chỉ Số:
**1. Các Vùng Nhớ (Tính bằng %):**
- **S0, S1 (Survivor 0/1):** Vùng sống sót. Trong ví dụ trên, ở dòng 4, S1 tụt xuống 0% và S0 tăng lên 15.11%. (GC vừa đảo hai vùng S0/S1).
- **E (Eden):** Nơi object mới sinh ra. Chú ý dòng 1-3, Eden tăng từ 45% -> 85%. Đến dòng 4 nó tụt xuống 5.12%. Rõ ràng một Minor GC vừa xảy ra!
- **O (Old Gen):** Vùng già. Chú ý ở dòng 4, sau khi Minor GC, Old tăng nhẹ từ 89.12% lên 89.55%. (Có vài object đã bị promoted từ Young lên Old).
- **M (Metaspace):** Lưu class metadata.

**2. Các Chỉ Số GC (Đếm số lần và Thời gian):**
- **YGC (Young GC count):** Số lần Minor GC đã xảy ra. (Tăng từ 145 lên 146 ở dòng 4).
- **YGCT (Young GC Time):** TỔNG thời gian tiêu tốn cho Minor GC từ lúc khởi động (đơn vị: giây).
- **FGC (Full GC count):** Số lần Full GC. (Nếu con số này tăng liên tục mỗi giây → Hệ thống đang chết đuối - Full GC Storm).
- **FGCT (Full GC Time):** Tổng thời gian Full GC.
- **GCT (Total GC Time):** YGCT + FGCT.

---

## 4. Chẩn Đoán Lỗi Bằng jstat

### Kịch bản 1: Memory Leak (Rò rỉ bộ nhớ)
**Dấu hiệu trên jstat:** 
Cột `O` (Old Gen) liên tục tăng qua thời gian (70% -> 80% -> 99%).
Cột `FGC` (Full GC) bắt đầu tăng vọt. Nhưng sau mỗi lần `FGC`, cột `O` không hề giảm (vẫn kẹt ở 99%).
→ **Kết luận:** Lỗi rò rỉ bộ nhớ (Object không thể thu hồi). Chuẩn bị tinh thần đón lỗi OOM.

### Kịch bản 2: GC Storm (Bão GC) / Thrashing
**Dấu hiệu trên jstat:** 
Cột `FGC` tăng liên tục.
Lấy `GCT` (Tổng thời gian GC) chia cho Uptime của app, nếu lớn hơn 20% (nghĩa là JVM dành hơn 20% thời gian chỉ để dọn rác, không làm việc) → App sẽ bị giật lag kinh khủng, throughput giảm thê thảm.
→ **Giải pháp:** Tăng heap size (`-Xmx`) hoặc tìm nguyên nhân sinh rác quá nhanh.

### Kịch bản 3: Premature Promotion (Lão hóa sớm)
**Dấu hiệu trên jstat:** 
Eden (`E`) chưa đầy, `YGC` xảy ra, nhưng cột `O` tăng rất nhanh trong khi `S0/S1` lại rất trống.
→ **Nguyên nhân:** Survivor space quá nhỏ, object không kịp già đi đã bị tống thẳng lên Old Gen, gây đầy Old Gen nhanh chóng.
→ **Giải pháp:** Điều chỉnh tỉ lệ Young/Old Gen (ví dụ `-XX:NewRatio`) hoặc tăng Survivor space.

---

## 5. Phân Biệt jstat vs jmap -histo

Dù cả 2 đều nhẹ và an toàn cho Production, nhưng mục đích khác nhau:
- **`jstat`:** Nhìn thấy **BỨC TRANH CHUYỂN ĐỘNG (Trend)**. Thấy được rác đang được xả ra nhanh hay chậm, GC chạy có hiệu quả không.
- **`jmap -histo`:** Nhìn thấy **CHI TIẾT MẶT MŨI (Snapshot)**. Nó nói cho bạn biết "Cái gì đang chiếm chỗ", ví dụ: Class `UserSession` đang có 1 triệu object.

Thường kết hợp cả 2: Dùng `jstat` để xác nhận có Memory Leak (Trend tăng không giảm) → Dùng `jmap -histo` để khoanh vùng thủ phạm.

---

## 6. Interview Questions

**1. [Thực Chiến] Khi bạn chạy `jstat -gcutil` và thấy chỉ số `FGC` (Full GC count) là 0, nhưng hệ thống vẫn bị giật lag (STW pauses) thỉnh thoảng vài trăm milliseconds. Dựa vào jstat, bạn kiểm tra cột nào tiếp theo?**
- **Giải thích**: Cần kiểm tra cột **`YGC`** (số lần Young GC) và **`YGCT`** (Tổng thời gian Young GC). Nếu FGC không chạy, có thể Young GC (Minor GC) đang chạy quá chậm. Tính thời gian trung bình của 1 lần Minor GC = `YGCT / YGC`. Nếu con số này lớn (ví dụ > 50ms - 100ms) với một hệ thống low-latency, chứng tỏ Minor GC đang bị vấn đề (có thể do Survivor space bị quá tải, Object copy time cao). Ngoài ra, cần loại trừ nguyên nhân STW do Safepoint bias (Bài 242).

**2. [Công Cụ] Tại sao lệnh `jstat` lại có thể thu thập thông số GC một cách liên tục mà không gây ra hiệu ứng Stop-The-World đối với ứng dụng? Nó lấy số liệu từ đâu?**
- **Giải thích**: JVM duy trì một bộ đệm dữ liệu chia sẻ (Shared Memory segment) gọi là **PerfData (Performance Data)** được cập nhật liên tục bởi các luồng GC và runtime nội bộ của JVM bằng các thao tác ghi (write) rất nhẹ nhàng. Lệnh `jstat` chỉ đơn giản là gắn (attach) vào vùng Shared Memory đó và **ĐỌC** dữ liệu ra. Vì nó chỉ đọc từ một vùng nhớ ngoài luồng chạy chính, nó hoàn toàn không cần phải dừng bất cứ hoạt động nào của JVM, do đó Zero-STW. (Tính năng này có thể bị tắt bởi cờ `-XX:-UsePerfData`, khi đó jstat sẽ không hoạt động).

---

## 7. References & Cross References
- **See Also**: [246-jmap.md](246-jmap.md), [232-GC-Tuning.md](232-GC-Tuning.md)
- **Official Docs**: [jstat Command](https://docs.oracle.com/en/java/javase/17/docs/specs/man/jstat.html)
