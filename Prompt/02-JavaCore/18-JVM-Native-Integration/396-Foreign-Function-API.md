```yaml
Difficulty: Hard
Prerequisites:
  - 395-Panama-Overview
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low (Kiến thức tiên phong)
Production Importance: High (Tương lai gần)
Java Version:
  - Java 22+ (Final)
```

# 396 - Gọi C Không Cần C (Foreign Function API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Foreign Function API là nửa đầu tiên của bộ đôi FFM (Foreign Function & Memory). Nó cho phép bạn gọi bất kỳ hàm nào từ thư viện Native (C, C++, Rust, Fortran) mà KHÔNG cần viết code JNI hay code C.

Kết thúc bài học, bạn sẽ hiểu 3 khái niệm cốt lõi: `Linker` (Bộ liên kết), `SymbolLookup` (Bảng tra cứu hàm), và `MethodHandle` (Tay cầm hàm).

---

## 2. Ba Khái Niệm Cốt Lõi

**1. `Linker` (Bộ Liên Kết)**
`Linker` là cầu nối giữa thế giới Java và thế giới C. Nó biết cách chuyển đổi (Marshal) kiểu dữ liệu Java sang kiểu C và ngược lại, theo đúng **Calling Convention** (Quy ước gọi hàm) của Hệ điều hành đang chạy.
```java
Linker linker = Linker.nativeLinker(); // Lấy Linker mặc định của HĐH hiện tại
```

**2. `SymbolLookup` (Bảng Tra Cứu Hàm)**
Trước khi gọi một hàm C, bạn phải tìm xem hàm đó nằm ở đâu trong bộ nhớ. `SymbolLookup` cho phép bạn tìm kiếm một hàm theo TÊN trong một thư viện cụ thể.
```java
// Tìm trong thư viện mặc định của HĐH (libc)
SymbolLookup stdlib = linker.defaultLookup();

// Hoặc Load một thư viện cụ thể (.so/.dll)
SymbolLookup myLib = SymbolLookup.libraryLookup("libmymath.so", arena);
```

**3. `FunctionDescriptor` + `MethodHandle` (Mô tả hàm + Tay cầm)**
`FunctionDescriptor` mô tả Chữ ký (Signature) của hàm C: Kiểu trả về là gì? Tham số là gì?
`MethodHandle` là một "Tay cầm" trỏ tới hàm C đã sẵn sàng để gọi.
```java
// Mô tả hàm C: long strlen(char* str)
FunctionDescriptor strlenDesc = FunctionDescriptor.of(
    ValueLayout.JAVA_LONG,    // Kiểu trả về: long
    ValueLayout.ADDRESS       // Tham số 1: con trỏ (char*)
);

// Tạo MethodHandle trỏ tới hàm strlen
MethodHandle strlen = linker.downcallHandle(
    stdlib.find("strlen").orElseThrow(), // Tìm địa chỉ hàm
    strlenDesc                           // Mô tả chữ ký
);

// Gọi hàm C
long result = (long) strlen.invoke(cString); // cString là MemorySegment
```

---

## 3. Gọi Hàm Từ Thư Viện Tùy Chỉnh

Giả sử bạn có một thư viện C tự viết `libmymath.so` chứa hàm `int add(int a, int b)`:

```java
try (Arena arena = Arena.ofConfined()) {
    // 1. Load thư viện
    SymbolLookup myMath = SymbolLookup.libraryLookup("libmymath.so", arena);
    
    // 2. Mô tả chữ ký: int add(int, int)
    FunctionDescriptor addDesc = FunctionDescriptor.of(
        ValueLayout.JAVA_INT,   // Return type: int
        ValueLayout.JAVA_INT,   // Param 1: int
        ValueLayout.JAVA_INT    // Param 2: int
    );
    
    // 3. Tạo tay cầm
    Linker linker = Linker.nativeLinker();
    MethodHandle add = linker.downcallHandle(myMath.find("add").orElseThrow(), addDesc);
    
    // 4. Gọi!
    int sum = (int) add.invoke(10, 20);
    System.out.println("10 + 20 = " + sum); // Output: 30
}
```

---

## 4. Upcall: Cho Phép C Gọi Ngược Lại Java

Đôi khi thư viện C yêu cầu bạn truyền vào một **Callback function** (Con trỏ hàm). Ví dụ: Hàm `qsort()` của C cần một hàm so sánh.

Panama hỗ trợ điều này qua cơ chế **Upcall Stub**: Bạn viết một hàm Java, Panama sẽ tạo ra một "Con trỏ hàm giả" (Function Pointer Stub) mà code C có thể gọi. Khi C gọi con trỏ đó, JVM sẽ tự động chuyển hướng (Route) sang hàm Java của bạn.

---

## 5. Interview Questions

**1. [Hiệu Năng] Tại sao Foreign Function API nhanh ngang JNI mà không cần viết code C?**
- **Giải thích**: 
Vì Panama FFM API được tích hợp trực tiếp vào lõi JVM (HotSpot). Khi bạn gọi `MethodHandle.invoke()`, JVM không đi vòng qua JNI hay qua bất kỳ thư viện ngoài nào (Khác với JNA phải qua libffi).
JVM sử dụng cơ chế **MethodHandle** (Đã được tối ưu bởi JIT Compiler từ Java 7). JIT có thể Inline cả đoạn Marshalling code (Chuyển đổi kiểu), biến lời gọi hàm Foreign thành gần như một lời gọi hàm C trực tiếp trên mã máy.
Kết quả: Benchmark cho thấy Panama FFM đạt **95-100% hiệu năng JNI**, trong khi JNA chỉ đạt ~80-90%.

---

## 6. References & Cross References
- **See Also**: [395-Panama-Overview.md](395-Panama-Overview.md), [397-Foreign-Memory-API.md](397-Foreign-Memory-API.md).
- **Concept**: Foreign Function API, Linker, SymbolLookup, MethodHandle, Downcall, Upcall.
