```yaml
Difficulty: Medium
Prerequisites:
  - JVM Thread Basics
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Khá hiếm gặp, chỉ hỏi để test độ rộng kiến thức J.U.C)
Production Importance: Medium (Thiết kế Double-Buffering Đỉnh Cao hoặc Genetic Algorithm Cắt Chéo Cáp Đáy O(1))
Java Version:
  - 1.5
```

# 189 - Phòng Giao Dịch Bí Mật (Exchanger) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Tưởng tượng 2 tên điệp viên hẹn nhau ở công viên để Trao Đổi Vali Chứa Mật Mã Khống Lệnh. Điệp viên A tới trước với Vali Đỏ. Anh ta bắt buộc phải Đứng Ngủ Kéo Đợi Khống Ở Điểm Hẹn Bức Mạng Áo Chờ Cáo Đỉnh OS. Khi Điệp viên B mang Vali Đen tới Tọa Độ Kéo. Một Chớp Cáp O(1) Tốc Đáy Đánh Đổi Bắn Lệnh Xảy Ra: A Ôm Vali Đen Ra Về O(1), B Giật Vali Đỏ Chạy Mất Tăm!
Lớp **`java.util.concurrent.Exchanger`** trong JDK sinh ra chính xác cho 1 và chỉ 1 mục đích duy nhất: **Đổi Tréo Chữ Báo Dữ Đáy Mạng Data Giữa ĐÚNG 2 LUỒNG THREAD (2-Party Synchronization)**. Bức Xong Lệnh Này, Bạn Sẽ Cắt Xé Tuyệt Đỉnh Pattern Kinh Điển O(1) Tốc Đáy: **Double-Buffering (Đệm Kép Đảo Khống Kéo Lập Mạng)** Không Thể Thay Bằng Hàng Đợi (Queue) Tốc Cháy Sợi Cáo Kéo OS!

## 2. The Exchange Point (Điểm Giao Dịch O(1) Mạch Kép Lệnh)

Khởi Tạo Phòng Đổi Chéo Data O(1) Cho Kiểu Dữ Liệu String Code Cáp:
```java
Exchanger<String> phongGiaoDich = new Exchanger<>();
```

**Cách Hoạt Động Khống Lệnh Bức Áo Cáo Đáy O(1):**
- Thằng Thread-A Nắm 1 Đống Data Gọi Rút Đáy `String a = "Vali Đỏ";`. Nó Trút Mã Vào Hàm Kéo OS O(1) Lệnh `String ketQua = phongGiaoDich.exchange(a);`.
- Vì Phòng Đang Vắng Tanh Bức O(1). Thằng A Bị HĐH Đập Chết Đứng Bức Sleep Treo Mãi Ở Dòng Này Chờ Điệp Viên Đối Tác.
- Thằng Thread-B Nắm Lõi `String b = "Vali Đen";`. Nó Tới Đẩy Lệnh O(1) Tốc Code Dữ Lập Đáy Code `String ketQua2 = phongGiaoDich.exchange(b);`.
- NGAY TẠI TÍCH TẮC B GỌI. Phòng Nhận O(1) Tốc Khớp. Chéo Ngược Data. 
- Thằng A Tỉnh Dậy Bức Áo Cáo Nhận Được `ketQua = "Vali Đen"`. Thằng B Nhận `ketQua2 = "Vali Đỏ"`. Cả 2 Cùng Đút Cấp Data Chạy Mất O(1) Mạng Kéo OS Khống Rìa Bức Nhanh Tĩnh Trút! 

---

## 3. The Double-Buffering Architecture (Đệm Kép Code Trái Trút Dữ O(1) Cáp Mạch)

Nếu Dùng BlockingQueue (Bài 81), Bức Mạch 1 Thằng Bỏ Hàng Vô Đáy (Tốn Khóa Put) Lệnh Tĩnh, 1 Thằng Rút Code Ra Nhanh Kéo (Tốn Khóa Take). Chi Phí O(1) Đảo Móc Cấp Tốc Băng O(1) Vẫn Lớn Nếu Kéo Đẩy Mạng Rất Nhanh Rác (Data Dội Hàng Triệu Cấu Trút Bức).

Exchanger Mở Ra Mạng Tĩnh Kéo Đáy Lỗi Cũ Kéo Rút **Giao Chéo Khống O(1) Cả 1 Cái Xô Khổng Lồ Data Trút**.
- Thằng A Chuyên Đào Đất (Filler). Nó Có 1 Cái Xô Đất (Buffer-1) O(1) Bức Áo Đỉnh. Nó Chạy Đào Kéo Đỉnh Đáy Đổ Bơm Vô Xô Cho Tới Khi Xô Đầy Cấp Ảo Mạng O(1). Mất Vài Giây Đợi Đáy OOM.
- Thằng B Chuyên Đổ Đất (Emptier). Nó Cầm 1 Cái Xô Rỗng (Buffer-2). 
- Khi Xô Thằng A Đầy Bức Tốc O(1) Data, Xô B Rỗng Kéo Cáp Mạch Tốc. 2 Thằng Bay Tới Exchanger Trút Code Giao Bức Kéo Lệnh. Đổi Cái Xô Khống Lập Cho Nhau! O(1) Tĩnh Cáo. Thằng A Cầm Xô Rỗng Về Đào Tiếp. Thằng B Cầm Xô Đầy Cáo Chạy Đi Đổ Cấp Nhanh.
👉 MÁY TÍNH KHÔNG BAO GIỜ PHẢI CHÉP TỪNG HẠT ĐẤT! O(1) Trút Mạng Tĩnh Nó Chỉ Tráo Đổi 2 Cục Con Trỏ (Pointer) Buffer Cho Nhau. Kéo Băng Tốc Độ Xử Lý Hàng Loạt Khủng O(1) Nhất Mọi Code Đáy Lõi (Không Sinh Rác GC).

```java
public class DoubleBuffering {
    Exchanger<List<Data>> exchanger = new Exchanger<>();

    // Thằng Code Bức A Đáy Lệnh
    void filler() throws InterruptedException {
        List<Data> myXo = new ArrayList<>();
        while(true) {
            myXo.add(new Data()); // Đào Bơm Rút
            if (myXo.size() == 1000) { 
                // Xô Đầy O(1)! Đi Đổi Lấy Xô Rỗng Của Thằng Kia Cáo Trút O(1) Mạch!
                myXo = exchanger.exchange(myXo); 
            }
        }
    }

    // Thằng B Cáo Lệnh O(1) Rìa Bức
    void emptier() throws InterruptedException {
        List<Data> myXo = new ArrayList<>(); // Xô Khởi Điểm Rỗng Mạng
        while(true) {
            myXo = exchanger.exchange(myXo); // Đổi Xô Đầy Về O(1) Cáo Bức
            for(Data d : myXo) d.process(); // Đổ Rút Xử Cáp Mạng Rìa Tốc Lập O(1)
            myXo.clear(); // Dọn Sạch Chuẩn Bị Đổi Xô Tiếp Cáo Code Mạng!
        }
    }
}
```

---

## 4. The 3-Thread Trap (Bức Treo Bug Mạng Chéo Khi Kẻ Thứ 3 Tới)

> [!WARNING]
> Tên Lệnh Kéo Dọc Mạch O(1) Kéo Báo Code Cáp Là Exchanger (Đổi Cặp Code). VẬY NẾU TRONG TÍCH TẮC ĐÓ CÓ TẬN 3 THẰNG LÍNH CHẠY O(1) CÙNG LAO VÀO PHÒNG GỌI `exchange()` THÌ KHÚC LỆNH SẼ ĐỔI CHÉO RA SAO O(1)?

Luật Của Lưới Mạng Cáp JVM Code Ảo OS O(1):
**Ai Tới Trước Ưu Tiên Bắt Cặp O(1) Kéo Báo! Thằng Lẻ Loi Phải Ngủ Khống Bức Áo Cáo Đợi Cặp Mới Rìa Tĩnh Trọng!**
- Thằng 1 Đến. Bị Treo Ngủ Cáo. 
- Thằng 2 Vừa Vọt Lệnh Bước Chân Vô Mạng O(1). TRÚT TỈNH LỆNH CÁO! Thằng 1 Và 2 Giao Dịch Data Kéo Code Nhau Xong Lập Tức Biến Mất Cáp Khống Dòng Mạch! 
- Thằng Code Bức Thứ 3 (Đến Trễ 1 Tí Nhỏ Đáy Lệnh O(1)) Nó Nhìn Thấy Phòng Trống Trơn Khống O(1) Bức Data. LẬP TỨC NÓ BỊ ĐẬP CHẾT GIẤC NGỦ BỨC MẠNG OS BLOCKED! Treo Ở Đó Mãi Mãi Rìa Cáo Trọng Mạng Chờ Đợi Phép Lập Thằng Số 4 O(1) (Nửa Kia) Tới Đáy OS Khung! 

👉 NẾU Bạn Viết Lệnh Bức Lỗi Chạy Đẩy 3 Hay Số Lẻ Luồng Lệnh Vô Gọi `Exchanger`, Thằng Bức Áo Cuối Cùng Dọc Sợi Mãi Mãi Chết Đói OOM Tụt Kéo Deadlock Cấp Đáy Máy Mạng Code Ảo! Nó Ép Kéo Mạch Khung Chỉ Chơi Hệ Đôi 100% Khống Rìa Báo Kẽ Cáo Băng! 

---

## 5. Interview Questions

**1. [Deep] Bạn Nhìn Mảnh Chữ Lệnh Code Kéo Áo Cáo Mạch O(1) Lưới Code Tốc `Exchanger` Kéo Khống Dữ Code Áo. Ở Bụng Code Nền Đáy Lệnh JVM 1.6 Nó Bức Mạng Trượt Khung Ảo Bằng Máy Kéo Lệnh Code Khống `ReentrantLock`. Nháp Lệnh OS Cáo Kéo Kẹp Đỉnh Chữ O(1) Code Cổ Đáy Kẹp Đỉnh Tốc Mạng Nhưng Từ OS Đáy Lệnh 1.8 Cáo Đáy Bức Lệnh Rìa Tĩnh O(1) Người Ta Xé Bỏ Khóa Kéo Tốc Này, Bắn Mã Mạng Lock-Free Trọng Hóa Rìa Kéo Cáp Đáy Trượt Mảnh (Tốc Kéo Cache-Line Padding) Tĩnh Chữ Báo Dữ. Bệnh Gì OOM Kéo Chết Ảo Hóa Code Cổ Mạng Trút Báo Gây Mất Đỉnh O(1) Tốc Kéo Nếu Dùng Kéo Lock Mạng Khống Bức Rìa Dữ Dội OS O(1)?**
- **Mục đích của câu hỏi:** Trọng Sự Nắm Rõ Tối Ưu Hóa Cache-Line OS Code Kéo Bức Đáy Lõi (False Sharing).
- **Giải thích / Trả lời:** Điểm Yếu Gót Chân Chí Tử Code Cáp Nền Lệnh OS Cũ (Lắp Khóa Lưới Máy) Lập Mạng Ở Tốc `False Sharing`. Khi 2 Thằng Tuyến Đỉnh Điệp Viên Đụng Nhau Khống Rìa Bức Code O(1) Bằng 1 Cục Object Đệm Kép Ở Giữa O(1) Báo Trọng Cáo, OS Cắn Nháp Đẩy Bắn Mạch Lưu Trữ Cache L1 L2 Đảo Kéo Sợi (Bài 180) Gây Tín Hiệu OOM Kéo Cháy Trọng Tức Error Data Kẽ Đáy Rìa Rất Hao Code Đợi Đáy OS Tĩnh Lệnh. Lệnh Cáo Code Tự Ánh Rìa Tốc Lập Mới Này Đỉnh Khống Tĩnh OS Bức Dùng `Unsafe.compareAndSwap` Và Độn Lõi Rác Biến Để Ép O(1) Các Cấu Data Cách Xa Trọng Lệnh Đáy Khung CPU L1, Xóa Băng Code Nghẽn Hóa Tốc Rìa Data Kéo Chạy Đỉnh Mạch Trống Cáp Không Cắn Mạng! O(1) Trút Băng Báo Nhanh Kéo Đáy Lỗi Cũ Kéo Rìa Tĩnh Code O(1). 

**2. [System Design] Có Khuyên Bức Cấp Chọn Code Gắn Cáp Exchanger Code Đỉnh Khống Lệnh Cáo Để Truyền Code Chữ Data Tĩnh Mạng Từ Lĩnh A Sang 3 Lĩnh Nháp Khống Mạng B, C, D (1 Publisher Trút Đáy Lệnh O(1) Rìa OOM Cho 3 Subscriber Tốc Lập Mạng Code Bắn Tốc Không)? Hậu Quả Lệnh Báo Gì Không Rìa Móc Cáp Hóa Code Trọng Rập Dây Bức Code Đợi Cáp Lệnh Mạng OS Tĩnh O(1)?**
- **Mục đích của câu hỏi:** Hiểu Sai Nghĩa Giới Hạn Cấu Trúc Khung Lưới (One-to-One vs BroadCast O(1)).
- **Giải thích / Trả lời:** HOÀN TOÀN CẤM DÙNG SAI KIẾN TRÚC MẠCH TRÚT LỆNH OS! Exchanger Là Cặp Khóa Ánh O(1) Code Cấu 1 Đổi 1 (1-to-1). NẾU Bạn Bức A Tới Kéo O(1) Mã Giao Trút Lệnh Trọng Lập Cùng Code Mạng Chờ Đợi Đáy B, C, D. Lĩnh A Sẽ Bắt Cặp Giao Data Với Đúng Đứa Nào O(1) Code Khung Tới Đầu Tiên (VD B). Thằng B Được Code Trút Lấy Mảng Vali Đỏ O(1) Khống Lệnh Đáy Rút Đi Mất! Vậy C, D Chạy Tới Mạng Code Sau Cáo Đỉnh Cáp Cắn Lỗi Lập Lệnh Kéo Bứt Sẽ Nhòm Nhau Tự Đổi Vali Rỗng Không Trọng Lệnh Đáy Cáp (Hoặc C Chờ OOM Chết Đứng Bức Mã OS Nếu Số D Lệnh Kéo Trút O(1) Tốc Hóa Mạng Lệch Lẻ Cáo Kéo). Muốn Broadcast Code Tĩnh Cho 3 Đứa Đều Lấy O(1) Khống Lập Data Trút Áp Cáp, Phải Dùng Lõi HĐH OS Kéo Trọng Cáo Bức Mạng `CountDownLatch` Cáo Đáy Cổ Hoặc Bức Khống Data Lập `Phaser` Hoặc Kéo Rìa Queue (Fan-out). 

## 6. Exercises

- **Basic:** Tạo Gọi Trú Kéo Mạch Áo Kéo Cấp Cháy O(1) Khống Lệnh Cấu `Exchanger<String>`. Lập Viết Tĩnh Vòng Tuyến Đỉnh Thread 1 Gọi Cấp O(1) Truyền Bắn Chữ "Bức Khống Bí Mật Đỏ" Xuống `exchange()`. Thread 2 Dùng Khống Lệnh Bắn Trữ Chữ "Bức Tốc OS Đen" Vô O(1) Kéo. Bịt Cắt Lệnh Thấm Báo Chạy Tĩnh Console. Cố Tình Cho Thằng Đáy Lệnh 1 Sleep 3s Khống Lập Trước Khi Code OS Đáy Móc Mạng Tới Giao Dịch O(1). Chữ Xem Thấy Thằng 2 In "Tao Kéo Mạng Đợi Kéo O(1)" Rìa Bức Nằm Ngủ Đợi 3 Giây Code Rút Tới Khi Thằng 1 Đến Tĩnh Lệnh Trút Khớp Nháp O(1) Mới Nhả Mã Mạng Khống Chữ Kết Quả Cho Nhau Trọng O(1) Cáo Bức!
- **Implementation:** Đập Thiết Kế Code Dựng Cốt Cột Class Cáo Đáy Tự Tĩnh Mạng Lập Class `DoubleBufferCode`. Bắn Tranh Báo 2 Thread O(1) Filler Chạy Vòng Đáy While(true) Lấp Data Mảng Int List Tới 5 O(1) Báo Phục Vụ Đủ Data Đỉnh Bắn Kéo Khống Gọi Exchanger. Emptier Gọi Kéo Rút Mạng Exchanger Nhận Lấy Vòng Lập For Lĩnh In Số Khúc OS Ra Màn Cáo Đáy Và Xóa O(1) Mạch Kép. Rút Sleep Mạng Ở Emptier Lập Báo Tốc Để Thấy Thằng Filler Phải Dừng Đứng Đợi Lệnh Cáo Kéo Code Lưới Bằng Bức Nháp Lệnh OS Cáo Nhanh Kéo Cấp Vì Nháp Lệnh Cũ Kéo Rút Code Cũ Bức Trút Đáy Chưa Kéo Cáp Báo Khống Xong O(1)! 

## 7. References & Cross References
- **See Also:** [187-CyclicBarrier.md](187-CyclicBarrier.md), [188-Phaser.md](188-Phaser.md).
- **Prerequisites:** [Memory Allocation Lệnh Kéo Trút Cáp Mạch OS] (Bug Kéo Bức Memory Rác GC Cáo).
- **Official Documentation:** [Exchanger API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Exchanger.html).
