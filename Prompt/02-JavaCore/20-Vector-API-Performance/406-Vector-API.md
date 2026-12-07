```yaml
Difficulty: Hard
Prerequisites:
  - 405-SIMD
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: High (Dùng cho AI, Data Processing, Math Libraries)
Java Version:
  - Java 16+ (Incubating)
```

# 406 - Khẩu Súng Ngắm SIMD (Vector API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 405, chúng ta biết rằng JIT Compiler có thể Tự Động Vector Hóa (Auto-Vectorization) code vòng lặp bình thường thành lệnh SIMD siêu tốc.
Nhưng JIT Compiler hoạt động như một "Hộp đen". Nó chỉ vector hóa khi nó THẤY AN TOÀN. Nếu vòng lặp hơi phức tạp một chút, JIT sẽ từ chối và chạy SISD chậm chạp. Lập trình viên hoàn toàn không có cách nào CHỈ ĐỊNH hoặc ÉP BUỘC JIT phải dùng SIMD.

**Vector API (JEP 338+)** ra đời để trao quyền điều khiển thanh ghi SIMD trực tiếp vào tay Lập trình viên Java. 

Kết thúc bài học, bạn sẽ hiểu cách viết code Vector API để BẢO ĐẢM 100% ứng dụng của bạn sẽ chạy trên thanh ghi SIMD của CPU, đem lại hiệu suất tối thượng cho các phép toán ma trận, AI và đồ họa.

---

## 2. Cách Viết Code Vector API

Vector API cung cấp các class `IntVector`, `FloatVector`, `DoubleVector` đại diện cho một thanh ghi (Register) của CPU.

**Bài toán:** Cộng 2 mảng `int` a và b, lưu vào mảng c.

**Code Java truyền thống:**
```java
for (int i = 0; i < a.length; i++) {
    c[i] = a[i] + b[i];
}
```

**Code Java dùng Vector API:**
```java
import jdk.incubator.vector.IntVector;
import jdk.incubator.vector.VectorSpecies;

// 1. Khai báo "Độ rộng" của thanh ghi. 
// SPECIES_PREFERRED: JVM tự tìm thanh ghi lớn nhất mà máy hỗ trợ (VD: 256-bit AVX2)
static final VectorSpecies<Integer> SPECIES = IntVector.SPECIES_PREFERRED;

public void addArrays(int[] a, int[] b, int[] c) {
    int i = 0;
    // upperBound: Tính giới hạn chia hết cho độ rộng thanh ghi
    int upperBound = SPECIES.loopBound(a.length);
    
    // Vòng lặp chính: Nhảy vọt một lúc bằng độ dài của Vector (Ví dụ 8 phần tử một lúc)
    for (; i < upperBound; i += SPECIES.length()) {
        // Load 8 phần tử từ mảng a vào Thanh ghi 1
        IntVector va = IntVector.fromArray(SPECIES, a, i);
        // Load 8 phần tử từ mảng b vào Thanh ghi 2
        IntVector vb = IntVector.fromArray(SPECIES, b, i);
        // Cộng 2 thanh ghi! Chỉ tốn 1 LỆNH MÁY DUY NHẤT cho 8 số!
        IntVector vc = va.add(vb);
        // Lưu kết quả lại mảng c
        vc.intoArray(c, i);
    }
    
    // Vòng lặp rác (Tail loop): Xử lý vài phần tử cuối cùng bị lẻ (không đủ nhét đầy 1 Vector)
    for (; i < a.length; i++) {
        c[i] = a[i] + b[i];
    }
}
```

---

## 3. Tại Sao Phải "Làm Khổ Bản Thân" Như Vậy?

Đoạn code Vector API dài gấp 4 lần code thường. Vậy tại sao phải dùng?

**1. Hiệu Năng Khủng Khiếp, Độ Ổn Định 100%**
Với Auto-vectorization, hôm nay JIT hứng lên thì nó tối ưu, ngày mai bạn thêm 1 dòng log vào vòng lặp, JIT dỗi nó không tối ưu nữa. Code chậm đi 5 lần mà bạn không hiểu tại sao.
Với Vector API, bạn BẢO ĐẢM rằng lệnh SIMD `VPADDD` sẽ được sinh ra ở tầng Assembly. Hiệu năng luôn là tối đa và dễ đoán (Predictable).

**2. Hỗ Trợ Đa Nền Tảng (Cross-Platform)**
Nếu bạn dùng C++, bạn phải viết 2 phiên bản: một cho Intel AVX, một cho ARM NEON.
Với Java Vector API, bạn viết MỘT LẦN. JVM sẽ tự động biên dịch `va.add(vb)` thành lệnh `VPADDD` nếu chạy trên Intel, hoặc lệnh `VADD` nếu chạy trên Apple M1. Bạn không cần bận tâm phần cứng.

**3. Khả Năng Masking (Mặt nạ)**
Đây là thứ JIT Auto-Vectorization sợ nhất: Mệnh đề `if-else` trong vòng lặp.
Vector API hỗ trợ khái niệm `VectorMask`. Nó cho phép bạn "che" một số lane lại (không thực thi phép toán trên lane đó) trong cùng 1 lệnh SIMD. Nhờ đó, bạn có thể thực hiện `if-else` trên hàng loạt dữ liệu song song (Data-parallel condition).

---

## 4. Ứng Dụng Thực Tế Của Vector API

- **Apache Lucene / Elasticsearch:** Tính toán độ tương đồng Vector (Cosine Similarity) để tìm kiếm Semantic Search (AI Search). Vector API giúp tăng tốc độ tìm kiếm hàng tỷ tài liệu.
- **Xử lý đồ họa / Ảnh (Image Processing):** Chuyển đổi bộ lọc màu pixel (Mỗi pixel gồm 4 kênh RGBA).
- **Mã hóa (Cryptography):** Tính toán hàng loạt khối Hash song song.

---

## 5. Interview Questions

**1. [Kiến Trúc] JIT Compiler đã có chức năng Auto-Vectorization. Vậy tại sao Oracle lại phải tốn công đẻ ra Project Panama - Vector API? Có phải Auto-Vectorization là thất bại?**
- **Giải thích**: 
Auto-Vectorization KHÔNG thất bại, nó phục vụ cho 90% Lập trình viên thông thường. Nếu bạn viết một vòng lặp `for` đơn giản, JIT lo liệu rất tốt.
NHƯNG với 10% các Framework chuyên sâu (AI, Data Analytics, HFT), Auto-Vectorization là không đủ vì tính Bất định (Heuristic) của JIT. Các nhà phát triển thư viện lớn yêu cầu Oracle cung cấp cho họ một "API tường minh" (Explicit API) để điều khiển phần cứng SIMD, vắt kiệt từng Nano-giây.
Project Panama tạo ra Vector API không phải để thay thế Auto-Vectorization, mà để Cung cấp một bộ công cụ cấp thấp (Low-level tool) cho các nhà phát triển Thư Viện (Library authors). Nhờ đó, người dùng cuối sẽ hưởng lợi khi dùng các thư viện đó.

---

## 6. References & Cross References
- **See Also**: [405-SIMD.md](405-SIMD.md), [215-JIT-Compiler.md](../11-JVM-Internals-and-Performance/215-JIT-Compiler.md).
- **Concept**: Vector API, IntVector, VectorSpecies, Masking, Explicit SIMD.
