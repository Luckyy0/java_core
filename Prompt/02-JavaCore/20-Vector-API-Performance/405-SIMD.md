```yaml
Difficulty: Hard
Prerequisites:
  - Hiểu cơ bản về vòng lặp và mảng
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min (Bản chất phần cứng)
Interview Frequency: Low (Chỉ phỏng vấn HFT / Low Latency Systems)
Production Importance: High (Hiểu để tận dụng tối đa CPU)
Java Version:
  - All versions (Khái niệm lõi)
```

# 405 - Đa Nhiệm Mức Lệnh (SIMD - Single Instruction, Multiple Data) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử bạn có 2 mảng số nguyên A và B, mỗi mảng 4 phần tử. Bạn muốn cộng từng phần tử tương ứng lại (A[0]+B[0], A[1]+B[1]...).
Cách thông thường (SISD - Single Instruction, Single Data): CPU phải chạy 4 Lệnh Cộng (Add) lần lượt. Mất 4 chu kỳ đồng hồ.

Nhưng CPU hiện đại không ngu ngốc như vậy. Từ những năm 1990 (với MMX, SSE) cho đến nay (AVX-512), Intel và AMD đã bổ sung các thanh ghi siêu bự vào CPU. Thay vì cộng từng số, CPU có thể NHỒI cả 4 cặp số vào thanh ghi bự, và chạy **ĐÚNG MỘT LỆNH CỘNG DUY NHẤT** để ra 4 kết quả cùng lúc. 
Đó chính là **SIMD (Single Instruction, Multiple Data - Đơn Lệnh, Đa Dữ Liệu)**.

Kết thúc bài học, bạn sẽ hiểu bản chất của SIMD, các tập lệnh AVX của CPU, và cách JIT Compiler của Java bí mật biến code thường thành code SIMD (Auto-vectorization).

---

## 2. Kiến Trúc SISD vs SIMD

**1. SISD (Single Instruction, Single Data)**
- Là cách CPU hoạt động mặc định. Mỗi lệnh (Ví dụ: `ADD`) chỉ thao tác trên 1 cặp dữ liệu (Ví dụ: 1 số `int` 32-bit).
- Nếu vòng lặp chạy 1000 lần, CPU tốn 1000 lệnh.

**2. SIMD (Single Instruction, Multiple Data)**
- CPU có các **Thanh ghi Vector (Vector Registers)** rất rộng:
  - **SSE (Streaming SIMD Extensions):** Thanh ghi 128-bit (Chứa được 4 số `int` 32-bit hoặc 2 số `double` 64-bit).
  - **AVX / AVX2 (Advanced Vector Extensions):** Thanh ghi 256-bit (Chứa 8 số `int` hoặc 4 `double`).
  - **AVX-512:** Thanh ghi 512-bit (Chứa 16 số `int` hoặc 8 `double`).
- CPU thực thi Lệnh Vector (Ví dụ: `VPADDD` - Vector Packed Add Doubleword). Nó cộng song song toàn bộ các phần tử trong 2 thanh ghi Vector chỉ trong 1 chu kỳ máy.
- Nếu vòng lặp chạy 1000 lần, và CPU hỗ trợ AVX2 (8 `int`/lần), CPU chỉ tốn `1000 / 8 = 125` lệnh. **Tốc độ tính toán tăng gấp 8 lần!**

---

## 3. Java Tận Dụng SIMD Như Thế Nào? (Auto-Vectorization)

Lập trình viên C/C++ có thể tự tay viết mã Assembly AVX, hoặc dùng các hàm Intrinsics của trình biên dịch để ÉP CPU dùng SIMD.
Nhưng Java tự hào là ngôn ngữ "Viết một lần, Chạy mọi nơi". Nếu bạn viết mã ép dùng AVX-512, ứng dụng sẽ chết ngắc khi chạy trên chip ARM (Apple M1) vì ARM dùng tập lệnh SIMD khác (NEON).

Vậy Java giải quyết thế nào? Dựa vào **JIT Compiler (C2 Compiler / Graal)**.

Trong lúc chạy, JIT Compiler sẽ phân tích vòng lặp của bạn. Nếu nó thấy vòng lặp:
1. Số lần lặp có thể đếm được (Counted Loop).
2. Các phép toán bên trong hoàn toàn độc lập với nhau (Không phụ thuộc vòng lặp trước).
3. CPU đang chạy hỗ trợ AVX/AVX2/AVX-512.

Nó sẽ **TỰ ĐỘNG** biên dịch vòng lặp đó thành mã máy chứa lệnh SIMD. Quá trình này gọi là **Auto-Vectorization (Tự động véc-tơ hóa)**. Bạn KHÔNG CẦN sửa 1 dòng code nào, Java tự làm cho bạn chạy nhanh gấp 4-8 lần.

---

## 4. Kẻ Thù Của Auto-Vectorization

JIT Compiler rất thông minh, nhưng nó cũng rất nhát gan. Nếu vòng lặp của bạn có chứa "Bom mìn", JIT sẽ từ chối vector hóa và quay về SISD chậm chạp.

**1. Data Dependency (Phụ thuộc dữ liệu)**
```java
// KHÔNG THỂ Vector hóa
for (int i = 1; i < arr.length; i++) {
    arr[i] = arr[i - 1] + 5; // Vòng lặp sau cần kết quả vòng lặp trước!
}
```

**2. Khối lệnh `if-else` phức tạp bên trong**
```java
// RẤT KHÓ Vector hóa (Tùy phiên bản JIT)
for (int i = 0; i < arr.length; i++) {
    if (arr[i] > 0) {
        result[i] = arr[i] * 2;
    } else {
        result[i] = arr[i] / 2;
    }
}
```
Lệnh CPU Vector ép buộc mọi lane (luồng con) phải thực thi CÙNG MỘT PHÉP TOÁN. Có `if-else` nghĩa là các lane muốn chạy phép toán khác nhau (Data Divergence) -> Bó tay.

**3. Vòng lặp thoát sớm (Break/Return)**
Nếu vòng lặp có `break`, JIT không biết khi nào vòng lặp dừng, nó không dám nhồi 8 phần tử vào thanh ghi 1 lần.

---

## 5. Interview Questions

**1. [Kiến Trúc] Tôi có một đoạn code Java `Arrays.sort()` chạy mất 5 giây trên CPU Intel Core i3 cũ. Khi chạy nguyên file JAR đó trên CPU Intel Core i9 mới nhất (hỗ trợ AVX-512), tốc độ giảm xuống còn 1 giây. Điều này là do Core i9 có nhiều nhân (Core) hơn đúng không?**
- **Giải thích**: 
**CHƯA CHẮC!** `Arrays.sort()` đối với mảng nguyên thủy chạy Đơn luồng (Single-thread), trừ khi bạn dùng `Arrays.parallelSort()`. Việc có 4 nhân hay 24 nhân không giúp 1 thread chạy nhanh hơn.
Tốc độ tăng vọt là nhờ 2 yếu tố:
1. Xung nhịp (Clock speed) của i9 cao hơn.
2. (Quan trọng nhất) Khi JVM khởi động trên máy i9, nó tự động phát hiện CPU hỗ trợ **AVX-512**. JIT Compiler sẽ biên dịch mã byte-code của `Arrays.sort()` thành mã máy dùng thanh ghi 512-bit (xử lý 16 số int cùng lúc). Trên máy i3 cũ, JIT chỉ dùng thanh ghi 128-bit (4 số int).
Sức mạnh của Java nằm ở chỗ: **Cùng 1 file byte-code, JVM sẽ sinh ra mã máy TỐI ƯU NHẤT tương ứng với phần cứng ĐANG CHẠY ngay tại thời điểm đó.** (Khác với C/C++ biên dịch tĩnh 1 lần).

---

## 6. References & Cross References
- **See Also**: [215-JIT-Compiler.md](../11-JVM-Internals-and-Performance/215-JIT-Compiler.md), [406-Vector-API.md](406-Vector-API.md).
- **Concept**: SIMD, SISD, Vectorization, Auto-Vectorization, AVX, SSE.
