```yaml
Difficulty: Easy
Prerequisites:
  - 337-JVM-Memory-Areas
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: Low (Kiến thức lõi, JVM tự quản lý hoàn toàn)
Java Version:
  - All versions
```

# 341 - Con Trỏ Dòng Lệnh (PC Register) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giả sử CPU máy tính của bạn chỉ có 4 nhân (Cores), nhưng Web Server của bạn đang phục vụ cùng lúc 1000 Threads (Luồng).
Rõ ràng 4 nhân CPU không thể chạy cùng lúc 1000 luồng. Hệ điều hành phải dùng chiến thuật **Chia Sẻ Thời Gian (Time Slicing)**: CPU sẽ cho Thread A chạy 1 mili-giây, sau đó bắt Thread A dừng lại (Ngủ), chuyển sang cho Thread B chạy 1 mili-giây, rồi lại quay về Thread A. Tốc độ chuyển đổi quá nhanh khiến người dùng lầm tưởng 1000 người đang chạy song song.

**Câu hỏi đặt ra:** Khi Thread A bị bắt đi ngủ giữa chừng (Ví dụ đang chạy ở dòng code số 45). Làm sao khi nó tỉnh dậy, nó biết phải chạy tiếp dòng số 46 mà không phải chạy lại từ đầu?
Câu trả lời chính là: **PC Register (Program Counter Register - Thanh ghi đếm chương trình)**.

Kết thúc bài học, bạn sẽ hiểu vùng nhớ siêu nhỏ này của JVM đóng vai trò như một cuốn sổ tay ghi chú để chống "Mất trí nhớ" cho các Thread.

---

## 2. Đặc Điểm Của PC Register

- **Thuộc sở hữu riêng tư (Thread-private):** Khi một Thread mới được tạo ra, JVM sẽ phát cho nó một cái PC Register của riêng nó. Thread nào xài cuốn sổ của Thread đó.
- **Kích thước Cực Nhỏ:** Khu vực bộ nhớ này bé đến mức nó là KHU VỰC DUY NHẤT TRONG BẢN ĐỒ JVM KHÔNG BAO GIỜ BỊ TRÀN BỘ NHỚ. (Bạn sẽ không bao giờ thấy lỗi `OutOfMemoryError` ở khu vực này theo đặc tả của JVM Specification).
- **Nội dung lưu trữ:** Rất đơn giản, nó chỉ lưu đúng 1 thứ: **Địa chỉ bộ nhớ của Câu Lệnh Bytecode tiếp theo** mà Execution Engine (CPU của JVM) chuẩn bị thực thi cho Thread đó.

---

## 3. Hoạt Động Lúc Gọi Hàm Native (C/C++)

Một điểm đặc biệt và rất hay được hỏi trong đề thi Chứng chỉ Java (OCA/OCP):
Nếu Thread đang chạy một hàm viết bằng mã Java thuần, thì PC Register sẽ trỏ đến dòng lệnh Bytecode.
Nhưng nếu Thread đó gọi một hàm viết bằng ngôn ngữ C/C++ (Hàm Native, ví dụ `Thread.sleep()`), thì CPU vật lý của Hệ điều hành sẽ giành quyền kiểm soát trực tiếp, bỏ qua Bytecode. LÚC NÀY, **PC Register của Thread đó sẽ trống rỗng (Undefined)**, vì địa chỉ bộ nhớ C/C++ không thuộc quyền quản lý của chiếc máy ảo JVM.

---

## 4. Interview Questions

**1. [Kiến trúc] Tại sao PC Register là khu vực duy nhất trong JVM không bị quy định lỗi `OutOfMemoryError`?**
- **Giải thích**: 
Bởi vì cấu trúc của nó đã được thiết kế "đóng băng" kích thước. 
Nó không làm nhiệm vụ cấp phát Object như Heap, cũng không nhồi nhét Khung gọi hàm liên tục như Stack. Nó chỉ làm đúng 1 việc là lưu trữ MỘT con số nguyên duy nhất (Địa chỉ bộ nhớ của dòng lệnh). Cứ mỗi lần chạy qua 1 lệnh Bytecode mới, con số đó bị XÓA và GHI ĐÈ bằng con số mới. Dung lượng của nó vĩnh viễn chỉ tốn khoảng 4 hoặc 8 Bytes (Tùy HĐH 32/64 bit). Không có sự gia tăng dữ liệu thì không thể có sự cố tràn bộ nhớ!

**2. [Mở rộng] Nếu PC Register ghi lại dòng lệnh Bytecode đang chạy, vậy có thể dùng API của Java để in cái PC Register này ra Console xem nó đang bằng bao nhiêu không?**
- **Giải thích**: 
Tuyệt đối Không. PC Register là bộ phận điều khiển Thấp cấp (Low-level control) nằm chìm sâu bên trong lõi của JVM. Ngôn ngữ Java hoàn toàn không cung cấp bất kỳ hàm nào trong `java.lang` để lập trình viên can thiệp hoặc nhìn trộm vào PC Register. Trách nhiệm đó thuộc về cỗ máy Thông dịch (Interpreter) của Execution Engine. (Tuy nhiên, các công cụ Debugging của IDE như IntelliJ có thể dùng Giao thức JDWP để móc nối vào JVM và nội suy ra dòng code đang chạy để bôi xanh lên màn hình cho bạn xem).

---

## 5. References & Cross References
- **See Also**: [337-JVM-Memory-Areas.md](337-JVM-Memory-Areas.md), [340-Stack-Area.md](340-Stack-Area.md).
- **Concept**: Time Slicing, Context Switching, Undefined PC for Native Methods.
